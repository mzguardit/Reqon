# REQON Desktop Suite

**High-Performance HTTP/HTTPS Intercepting Proxy, Vulnerability Scanner & Local Agentic Security Suite**

[![Release](https://img.shields.io/github/v/release/mzguardit/reqon?style=flat-square)](https://github.com/mzguardit/reqon/releases)
[![Version](https://img.shields.io/badge/Version-v1.1.0%20Native-00e676?style=flat-square)](https://exploitfinder.com/en/reqon.html)
[![Platform](https://img.shields.io/badge/Platform-Windows%20(x64)%20%7C%20Linux%20(AppImage%20%C2%B7%20.deb%20%C2%B7%20.tar.gz)-orange?style=flat-square)](#installation)
[![Privacy](https://img.shields.io/badge/Telemetry-Zero%20%7C%20100%25%20Local%20SQLite-blueviolet?style=flat-square)](#100-local--zero-telemetry)

**REQON** is a professional, 100% local desktop suite designed to intercept, inspect, and modify HTTP/HTTPS traffic in real time. Built for authorized penetration testing, AppSec engineering, bug bounty hunting, and web/API debugging, REQON combines deterministic **OS process attribution (PID)**, continuous passive **YARA/OWASP scanning**, targeted **fuzzing & replay**, and **local agentic security research** — with **zero external telemetry** and **no account required**.

- **Official Product Page & Downloads:** [exploitfinder.com/en/reqon.html](https://exploitfinder.com/en/reqon.html)
- **Homepage:** [exploitfinder.com](https://exploitfinder.com)

<p align="center">
  <!-- Sostituisci con l'URL dello screenshot "Pure Black + Neon Matrix" da exploitfinder.com/en/reqon.html se diverso -->
  <img src="https://exploitfinder.com/assets/reqon-hero.webp" alt="REQON Desktop Suite — Pure Black + Neon Matrix Interface" width="100%">
</p>

---

## Architecture & Key Capabilities

Engineered for operational precision and full local control: every HTTP/HTTPS connection is captured, attributed to its originating process, and verifiable without any data ever leaving your workstation.

### 1. Live Interception & Tampering
Halt outbound and inbound HTTP/HTTPS requests before they leave your machine. Inspect and modify query parameters, authentication headers, and payloads on the fly using bidirectional **Raw**, **Pretty**, **Headers**, and **Hex dump** views, with **Active Intercept** queue indicators and single-click *Forward All*.

<p align="center">
  <!-- Sostituisci / aggiungi qui gli URL degli screenshot "Active Intercept" e "Live Notification Banner" da exploitfinder.com/en/reqon.html -->
  <img src="https://exploitfinder.com/assets/reqon-intercept.webp" alt="REQON Live HTTP/HTTPS Interception & Tampering" width="100%">
</p>

### 2. Deterministic OS Process Attribution (PID)
Stop guessing which background binary or service triggered a network call. REQON directly correlates socket states with OS process tables, tagging every packet with **PID**, **executable name**, and **parent path** (e.g., `chrome.exe`, `msedgewebview2.exe`), paired with Burp-parity dynamic MIME filtering (`API`, `HTML`, `JS`, `JSON`, `XML`, `CSS`, `IMG`) and calibrated HTTP status pills.

<p align="center">
  <!-- INCOLLA QUI l'URL della foto "Traffic table and process attribution zoom" presa da exploitfinder.com/en/reqon.html -->
  <!-- <img src="URL_IMMAGINE_PID_ATTRIBUTION" alt="REQON OS Process Attribution & MIME Filters" width="100%"> -->
</p>

### 3. Targeted Fuzzing & Replay
Dispatch payload permutations through the built-in **Repeater** and **Fuzzer** using dynamic injection markers, response variance calculations, and statistical anomaly detection.

### 4. Passive Scanner & YARA Signatures
Zero-impact real-time passive inspection engine: automatically detects exposed bearer tokens, leaked cloud API keys (**AWS**, **GCP**, **Azure**), PII leaks, and **OWASP Top 10** security findings.

### 5. Local Agentic Security Research
Multi-agent orchestration engine running locally on your desktop (connecting to local LLMs or custom API keys, with optimized LLM prefix caching). Agents map attack surfaces, formulate targeted hypotheses (IDOR/BOLA, SQLi, business logic flaws), and validate findings strictly within your authorized scope via reproducible deterministic proofs.

<p align="center">
  <img src="https://github.com/mzguardit/reqon/blob/main/REQON1.1.Agent-Pentest.png?raw=true" alt="REQON Agentic Security Assessment" width="100%">
</p>

<p align="center">
  <img src="https://github.com/mzguardit/reqon/blob/main/REQON_AGENT_PENTEST.png?raw=true" alt="REQON Agentic Pentest Workflow" width="100%">
</p>

### 6. 100% Local & Zero Telemetry
- **Offline-First Storage:** All sessions, traffic logs, and payloads reside exclusively in a local **SQLite** database on your machine.
- **Privacy & Compliance Ready:** Zero analytics or telemetry sent to third-party clouds, supporting **GDPR** and **NIS2** operational requirements.
- **Native Performance:** Fast native desktop experience without heavy legacy runtimes, distributed **free for the cybersecurity community** (`SHA256` verified).

---

## Installation

Download the latest native **v1.1.0** release from [GitHub Releases](https://github.com/mzguardit/reqon/releases) or [exploitfinder.com/en/reqon.html](https://exploitfinder.com/en/reqon.html).

### Linux (Ubuntu / Debian / WSL2 — x64)

#### Option 1: Debian / Ubuntu (`.deb` package) — Recommended
```bash
wget https://github.com/mzguardit/reqon/releases/download/v1.1.0/reqon_1.1.0_amd64.deb
sudo apt update
sudo apt install -y ./reqon_1.1.0_amd64.deb
