# REQON Desktop Suite

**High-Performance HTTP/HTTPS Intercepting Proxy, Mobile Security Lab & Autonomous Multi-Agent Pentest Suite**

[![Release](https://img.shields.io/github/v/release/mzguardit/reqon?style=flat-square)](https://github.com/mzguardit/reqon/releases)
[![Version](https://img.shields.io/badge/Version-v3.0.1%20Native-00e676?style=flat-square)](https://exploitfinder.com/en/reqon.html)
[![Platform](https://img.shields.io/badge/Platform-Windows%20(x64)%20%7C%20Linux%20(.deb%20%C2%B7%20AppImage)-orange?style=flat-square)](#installation)
[![Privacy](https://img.shields.io/badge/Traffic%20Telemetry-Zero%20%7C%20100%25%20Local%20SQLite-blueviolet?style=flat-square)](#7-local-first-privacy--zero-traffic-telemetry)

**REQON** is a native, local-first offensive security desktop suite built for authorized penetration testing, AppSec engineering, mobile reverse engineering, and bug bounty research. Powered by a **Rust/Tauri native shell** and a **Go MITM proxy**, REQON unifies deterministic **OS process attribution (PID)**, **HTTPQL**, **Repeater / Fuzzer / Sequencer**, **passive & active YARA/Nuclei/OWASP scanning**, a full **Mobile Security Lab with Dedicated Multi-Emulator Runtime**, and **Autonomous Multi-Agent AI Pentesting** (Bring Your Own AI Key or local LLMs).

- **Official Product Page & Downloads:** [exploitfinder.com/en/reqon.html](https://exploitfinder.com/en/reqon.html)
- **Homepage:** [exploitfinder.com](https://exploitfinder.com)
- **GitHub Releases:** [github.com/mzguardit/reqon/releases](https://github.com/mzguardit/reqon/releases)

#### OWASP Report Demo
[REQON_OWASP-2021_pentest-ground.com_2026-12-19.pdf](https://github.com/user-attachments/files/36599233/REQON_OWASP-2021_pentest-ground.com_2026-12-19.pdf)

<img width="1372" height="956" alt="reqon" src="https://github.com/user-attachments/assets/f6ec387d-7452-4cf9-9728-7a4953f41b34" />

---

## Architecture & Key Capabilities

Engineered for operational precision and proof-driven security validation: every HTTP/HTTPS request, WebSocket frame, mobile binary artifact, and runtime finding is stored locally in SQLite and backed by reproducible evidence.

### 1. Live Interception, HTTPQL & Tampering
Halt outbound and inbound HTTP/HTTPS and WebSocket traffic in real time. Inspect and modify headers, query parameters, JSON/Protobuf payloads, and raw bytes across **Raw**, **Pretty**, **Headers**, and **Hex dump** views, paired with **HTTPQL** filtering, **Active Intercept** queues, and single-click *Forward All*.

### 2. Deterministic OS Process Attribution (PID)
Stop guessing which background binary or service triggered a network call. REQON correlates socket states directly with OS process tables, tagging every flow with **PID**, **executable name**, and **parent path** (e.g., `chrome.exe`, `msedgewebview2.exe`), alongside dynamic MIME filtering (`API`, `HTML`, `JS`, `JSON`, `XML`, `CSS`, `IMG`) and calibrated HTTP status indicators.

### 3. Targeted Fuzzing, Repeater & Sequencer
Craft and replay requests with **Repeater**, automate payload permutations with **Fuzzer** (injection markers, response variance, and anomaly detection), and evaluate token randomness with **Sequencer** — plus built-in **Interactsh** OOB callbacks, **Plugins**, and **Workflows**.

### 4. Passive & Active Scanner (YARA / OWASP / Nuclei)
Real-time passive inspection detects exposed bearer tokens, leaked cloud credentials (**AWS**, **GCP**, **Azure**), PII exposure, and **OWASP Top 10** issues without touching target availability, complemented by integrated active checks and Nuclei templates.

<img width="1372" height="956" alt="REQON Scanner & Findings" src="https://github.com/user-attachments/assets/a21af9f3-a74d-4dae-9dfb-b9d4a86b0f50" />

### 5. Mobile Security Lab & Dedicated Multi-Emulator Runtime
Full Android & iOS reverse engineering and live dynamic instrumentation directly inside REQON:
- **Multi-Format Triage & Decompilation:** Upload `.apk`, `.xapk`, `.aab`, or `.ipa` for automated split unpacking, `AndroidManifest.xml` / exported component & deep-link mapping, APKiD anti-VM/packer fingerprinting, fast DEX index + **JADX Java decompilation**, **Flutter Dart AOT (`libapp.so`)** & **React Native Hermes** extraction, and **Native `.so` C decompilation (`r2ghidra`)** + **ARM64/ARM32 Unicorn CPU emulation**.
- **Strict 1 App = 1 Dedicated Emulator:** Analyze multiple mobile applications in parallel with isolated Android emulator instances (dedicated ADB console & native gRPC framebuffer ports, lightweight per-slot AVDs, per-serial **Frida** and **Logcat Live** sessions, and low-latency interactive screen control).
- **1-Click `Launch Dedicated + TLS Unpin`:** Automatically boots a dedicated emulator, bridges REQON MITM Proxy + CA certificate, installs the APK, auto-bootstraps matching `frida-server`, and spawns the app with Universal TLS/Cert-Pinning + Anti-Root/Anti-Debug bypass (including Flutter BoringSSL).

### 6. Autonomous Multi-Agent AI Pentest & PoC Workbench
Proof-driven multi-agent orchestration for both **Web/API** and **Mobile (OWASP MASVS v2)** targets, running locally with your own AI provider API keys or local LLMs:
- **Planner + Parallel Specialist Workers + Skeptic:** Maps attack surfaces, investigates IDOR/BOLA, auth bypass, injection, WebView/deep-link abuse, native binary flaws, and business logic chains strictly within authorized scope.
- **Standalone Executable PoC Workbench:** Agents generate, execute, and verify reproducible Python/shell PoC artifacts (with 1-click re-run, copy, and download), supported by interactive `Investigate` context actions and live human steering.
- **Client-Ready Reporting:** Export verified findings and reproducible evidence to **PDF**, **HTML**, or **Markdown**.

<img width="1372" height="956" alt="AI-PENTESTING" src="https://github.com/user-attachments/assets/3eb0c868-db7c-4c63-958f-d0bbdc29a40e" />

### 7. Local-First Privacy & Zero Traffic Telemetry
- **Offline-First Storage:** All captured traffic, projects, mobile artifacts, and findings stay exclusively in local **SQLite** databases on your workstation.
- **Zero Traffic Telemetry:** REQON never uploads captured HTTP requests, payloads, source code, or findings to any external REQON server. AI requests go directly from your machine to the LLM provider you configure (**Bring Your Own Key** or local model).
- **Signed & Verifiable Binaries:** Native Rust/Tauri desktop performance — Windows installers are **Authenticode signed** (`CN=Open Source Developer Vincenzo Chieppa`), and all releases include verified `SHA256SUMS.txt`.

---

## Editions & Licensing

REQON's core manual proxy and inspection suite is **Free forever**. Advanced autonomous AI modules, dynamic Mobile Lab orchestration, and client report export include a **14-day free trial** (email-verified OTP) and optional **Pro / Enterprise** licenses — verified natively in Rust via Ed25519 signatures.

| Capability | Free Forever | 14-Day Trial | Pro (`1 PC` · €99/yr) | Enterprise (`5 PCs` · €499/yr) |
|---|:---:|:---:|:---:|:---:|
| Native Go MITM Proxy, PID Attribution, HTTPQL, WebSockets | ✅ | ✅ | ✅ | ✅ |
| Repeater, Sequencer, Fuzzer, Passive/Active Scanner, YARA, Nuclei, Interactsh | ✅ | ✅ | ✅ | ✅ |
| Mobile Static Viewer (Upload, Stage 0 Triage, JADX, Search) | ✅ | ✅ | ✅ | ✅ |
| Full read access to all saved projects & historical findings | ✅ | ✅ | ✅ | ✅ |
| Autonomous AI Pentest & AI Chat (BYOK / Local LLM) | — | ✅ | ✅ | ✅ |
| Mobile Security Lab Dynamic (Multi-Emulator, Frida, Native `.so` r2ghidra, Mobile AI) | — | ✅ | ✅ | ✅ |
| Client Report Export (PDF / HTML / Markdown) | — | ✅ | ✅ | ✅ |
| 1-Click PC Transfer (`Deactivate PC`) | — | — | ✅ | ✅ |
| Extended Offline / Air-Gapped Signed Lease (up to 90 days) | — | — | — | ✅ |

> Activate your 14-day free trial or upgrade anytime inside the app under **Settings → License & Trial**.

---

## Installation

Download the latest **v3.0.1** release from [GitHub Releases](https://github.com/mzguardit/reqon/releases) or [exploitfinder.com/en/reqon.html](https://exploitfinder.com/en/reqon.html).

### Windows (x64) — Authenticode Signed Installer

1. Download **`REQON-V2-3.0.1-Setup-x64.exe`** from [GitHub Releases](https://github.com/mzguardit/reqon/releases/tag/v3.0.1).
2. *(Optional)* Verify the digital signature and SHA-256 checksum in PowerShell:
```powershell
Get-AuthenticodeSignature .\REQON-V2-3.0.1-Setup-x64.exe
Get-FileHash .\REQON-V2-3.0.1-Setup-x64.exe -Algorithm SHA256
```
3. Run the installer and launch **REQON**.

### Linux (Ubuntu / Debian / WSL2 — x64)

#### Option 1: Debian / Ubuntu (`.deb` package) — Recommended
```bash
wget https://github.com/mzguardit/reqon/releases/download/v3.0.1/REQON-V2-3.0.1-amd64.deb
sudo apt update
sudo apt install -y ./REQON-V2-3.0.1-amd64.deb
```

#### Option 2: Portable `AppImage` (Any x64 Linux distro)
```bash
wget https://github.com/mzguardit/reqon/releases/download/v3.0.1/REQON-V2-3.0.1-x86_64.AppImage
chmod +x REQON-V2-3.0.1-x86_64.AppImage
./REQON-V2-3.0.1-x86_64.AppImage
```

### Verify Release Checksums (`v3.0.1`)
```bash
wget https://github.com/mzguardit/reqon/releases/download/v3.0.1/SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
```

```text
c41903b75fd1cc31b6f0504480d20b42129f9ab293668ed73fd3737124437b06  REQON-V2-3.0.1-Setup-x64.exe
b6047d71c74642f4586e9189fff2f18eedb2ef2da577fc12d9cdd390f47341bd  REQON-V2-3.0.1-amd64.deb
ecc3ddfe88875da671dba6c38d4e5524088ceeaee2c3398c7908b5d5d40c6e6f  REQON-V2-3.0.1-x86_64.AppImage
```

---

## Disclaimer

REQON is built strictly for **authorized security testing**, defensive AppSec engineering, mobile reverse engineering, and bug bounty research. Users are solely responsible for ensuring they have explicit authorization before testing any system, network, or application.
