# Layn-C2 — Security Review & Modernization Recommendations

> Red Team educational review — Analysis of current architecture, weaknesses, and modernization path.

---

## 1. Current Architecture: Fundamental Issues

### Discord as C2 Channel — Problems in 2026

| Problem | Impact |
|---------|--------|
| **Aggressive rate limiting** | Discord limits bots to ~50 req/sec. With 10+ agents, the C2 chokes. |
| **Third-party dependency** | Discord bans malicious bots quickly. One report = entire infra dead. |
| **No custom encryption** | All traffic depends on Discord's HTTPS. Metadata (guild ID, channel ID, bot token) is exposed in the binary. |
| **File size limit** | 25MB (free) / 50MB (Nitro). Large data exfiltration is limited. |
| **Trivial fingerprinting** | Modern EDRs (CrowdStrike, SentinelOne) already have signatures for Discord C2 traffic patterns. |
| **Plaintext token** | Hardcoded bot token (`main.py:48`) is the single point of failure. Leaked = game over. |
| **No operator authentication** | Anyone with Discord server access controls all agents. |

---

## 2. Code-Level Issues

### 2.1 Zero OPSEC — Hardcoded credentials

```python
# main.py:44-48 — Everything in plaintext
GUILD = discord.Object(id = "ID GRUPO")
CHANNEL = ID CANAL
KEYLOGGER_WEBHOOK = "WEBHOOK DISCORD"
BOT_TOKEN = "COLOQUE_SEU_TOKEN_AQUI"
```

In a serious C2, credentials never live in the binary. They're resolved at runtime via encrypted config or derived from environment keys.

### 2.2 Fragile agent identification

```python
# layn.py:198 — ID is a random int 1-10000
ID = random.randint(1, 10000)
```

With 10k possibilities, collisions are inevitable with just a few agents. Should use UUID4 or hardware-derived hash.

### 2.3 Superficial evasion (vmsai.py)

- Static DLL/process list is outdated
- `click_tracker()` at line 77 is **blocking** — freezes the entire agent until 10 clicks
- Doesn't detect modern sandboxes (Windows Sandbox, Hyper-V, QEMU/KVM)
- No timing attack checks (sleep skipping detection)
- No VM MAC address range checking
- 50GB disk size threshold is too low (modern VMs have 100GB+)

### 2.4 Predictable persistence (p333s1st3nt.py)

```python
# Startup folder + Registry Run key = the 2 most monitored locations
startup_folder = os.path.join(os.getenv('APPDATA'),
    'Microsoft\\Windows\\Start Menu\\Programs\\Startup')
```

Every AV and EDR monitors Startup folder and `HKCU\...\Run`. It's the first thing checked in forensics.

### 2.5 Weak obfuscation

- Leetspeak names (`v3tudo`, `d11sc00rdgrrr4b`) don't fool anyone — trivial pattern matching
- The crypter generates a stub with `exec()` — this is signature #1 that AVs look for
- No polymorphism, no metamorphism, no runtime string encryption

### 2.6 Technical bugs

- `main.py:1` has an unresolved merge conflict marker (`<<<<<<< HEAD`)
- `p333s1st3nt.py:129` has two consecutive `except` blocks (Python syntax error)
- `layn.py:405`: `path.startswith("http" or "https")` evaluates as `path.startswith("http")` always — never checks "https" separately
- `sh33lr3vs()` downloads netcat from a public GitHub repo — trivial to block and detect
- No cleanup of temporary files (`%temp%\s.png`, `%temp%\p.png`, etc.)

---

## 3. Modernization Recommendations

### 3.1 C2 Channel: Replace Discord

**Modern options ranked:**

| Channel | Pros | Cons | Difficulty |
|---------|------|------|------------|
| **HTTPS with Domain Fronting** | Looks like legitimate CDN traffic (Cloudflare, AWS) | CDNs are blocking domain fronting | High |
| **DNS over HTTPS (DoH)** | Passes through almost all firewalls, looks like normal DNS | Limited bandwidth, high latency | Medium |
| **WebSocket over HTTPS** | Bidirectional, persistent, looks like normal web traffic | Needs own server | Medium |
| **Slack/Teams API** | Blends with legitimate corporate traffic | Same Discord problems (ban, rate limit) | Low |
| **Custom HTTPS C2** | Full control, flexible | Needs infrastructure | Medium |

**Recommendation:** Custom HTTPS C2 with malleable profiles (like Cobalt Strike). The agent polls via normal GET requests to a legitimate-looking domain. Responses come in custom headers or payloads that look like normal API JSON.

### 3.2 Proposed Architecture

```
┌──────────────────────────────────────────────────┐
│              Operator Interface                    │
│  (Web UI or CLI with mTLS authentication)         │
└────────────────────┬─────────────────────────────┘
                     │ gRPC/WebSocket (encrypted)
┌────────────────────▼─────────────────────────────┐
│              Team Server                           │
│  - Multi-operator with RBAC                       │
│  - Operation logging                              │
│  - Per-agent task queue                           │
│  - On-demand payload generation                   │
└────────────────────┬─────────────────────────────┘
                     │
         ┌───────────┼───────────────┐
         │           │               │
    ┌────▼──┐   ┌────▼──┐      ┌────▼──┐
    │Listener│   │Listener│      │Listener│
    │HTTPS   │   │DNS    │      │SMB    │
    └────┬──┘   └────┬──┘      └────┬──┘
         │           │               │
    ┌────▼───────────▼───────────────▼──┐
    │         Agents (Implants)          │
    │  - Sleep jitter                    │
    │  - Encrypted comms (AES-GCM)       │
    │  - Multiple C2 profiles            │
    │  - Fallback channels               │
    └───────────────────────────────────┘
```

### 3.3 Module-Specific Improvements

#### Communication
- Implement sleep jitter (variable beacon interval, e.g., 30s ± 20%)
- End-to-end AES-256-GCM encryption with ECDH-derived keys (key exchange on first connection)
- Fallback channels: if HTTPS fails, try DNS, then SMB named pipes
- Kill date: agent self-destructs after date X

#### Evasion
- Replace static lists with heuristics: timing checks (RDTSC), CPUID leaf checks, firmware table queries
- ntdll.dll unhooking (read from disk, remap in memory to bypass EDR hooks)
- Direct syscalls instead of Windows APIs (avoid userland hooking)
- AMSI bypass before any PowerShell execution
- ETW patching to disable telemetry

#### Persistence
- COM hijacking (substitute orphaned CLSIDs)
- Scheduled tasks with event triggers (not time-based)
- WMI event subscriptions
- DLL search order hijacking in legitimate applications
- Completely abandon Startup folder and Registry Run

#### Obfuscation/Payload
- Abandon PyInstaller — detected by static signature by all AVs
- Rewrite agent in Go or Rust:
  - Native compilation (no Python runtime)
  - Smaller binaries
  - Trivial cross-compilation
  - Go is what Sliver, Mythic agents, and most modern C2s use
- If keeping Python: use Cython to compile to .pyd, or Nuitka for native binary
- Shellcode injection instead of standalone executable
- String encryption with rotating XOR keys or AES decrypted at runtime

#### Agent Identification
```python
# Instead of random.randint(1, 10000):
import uuid, hashlib, platform
agent_id = hashlib.sha256(
    f"{uuid.getnode()}-{platform.node()}-{os.getlogin()}".encode()
).hexdigest()[:12]
```

---

## 4. Web UI vs Webhook vs CLI

**For a modern C2, the answer is: Web UI + Team Server.**

| Approach | Verdict |
|----------|---------|
| **Discord/Webhook** | Amateur. Good for PoC, terrible for real operations. Rate limited, easily banned, no operator auth. |
| **Pure CLI** | Functional but limited for multi-operator. One operator at a time, no session visualization. |
| **Web UI** | Industry standard. Cobalt Strike, Mythic, Havoc, Sliver all have web UIs. |

**Why Web UI:**
- Dashboard with all agents in real time
- Simultaneous multi-operator (entire team working together)
- Graphical visualization of tasks, outputs, files
- Filters, search, session organization
- Graph view for pivoting/lateral movement
- Audit logs (who executed what, when)

**Recommended stack:**
- Backend: Go (like Sliver/Mythic) or Python with FastAPI
- Frontend: React/Vue with WebSocket for real-time updates
- Operator<->server communication: gRPC with mTLS
- DB: SQLite for simple ops, PostgreSQL for larger teams

---

## 5. Reference — Modern C2 Frameworks to Study

Open-source frameworks that define the current state of the art:

- **Mythic** (Go/Python) — Most modular, plugin-based, best for learning C2 architecture
- **Sliver** (Go) — Best OPSEC, Go implants, multi-protocol support
- **Havoc** (C/C++) — Closest to Cobalt Strike, demon agent with advanced evasion
- **Villain** (Python) — Simple but functional, good example of Python C2 done right

---

## 6. Priority Roadmap

If refactoring this project, the order should be:

1. **Remove Discord** → Implement custom HTTPS C2 with beacon/polling
2. **Rewrite agent in Go** → Native binary, no Python runtime
3. **E2E encryption** → AES-256-GCM with ECDH key exchange
4. **Web UI for operators** → FastAPI + React with WebSocket
5. **Modern evasion** → Direct syscalls, unhooking, AMSI bypass, ETW patch
6. **Varied persistence** → COM hijack, WMI, scheduled tasks
7. **Multi-listener** → HTTPS, DNS, SMB, TCP
8. **Hardware-hash agent ID** → Eliminate collisions
9. **Kill date + clean self-destruct** → Cleanup all artifacts
10. **Operation logging** → Full audit trail for the team
