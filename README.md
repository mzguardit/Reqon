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
Craft and replay requests with **Repeater**, automate payload permutations with **Fuzzer** (injection markers, response variance, and anomaly detection), and evaluate token randomness with **Sequencer**, plus built-in **Interactsh** OOB callbacks, **Plugins**, and **Workflows**.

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
