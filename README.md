<p align="center"><img src="docs/cover.svg" alt="Odin Linux host defense research cover" width="100%"></p>

**Visual guide:** The cover is an editorial project graphic. The architecture and sample log below describe the available evidence. A new real demo will be added when fresh footage is available.

# 🛡️ Odin — Autonomous Linux Host Defense & EDR Sentinel

[![Rust](https://img.shields.io/badge/Language-Rust-orange?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/Platform-Linux%20x86__64-blue?style=for-the-badge&logo=linux&logoColor=white)](https://www.kernel.org/)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-Mapped-red?style=for-the-badge)](https://attack.mitre.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> [!NOTE]
> **Repository Scope:** This repository hosts the **architecture, detection design, telemetry demos, and PoC logs** for **Odin** (and its successor behavioral EDR architecture). Source code is maintained privately.

**Odin** is a Linux host defense and Endpoint Detection & Response (EDR) sentinel engineered in **Rust**. It inspects `/proc` process trees, socket file descriptors, anonymous memory mappings, and Linux persistence surfaces with **confidence-tiered scoring (LOW → MEDIUM → HIGH → CONFIRMED)** to detect reverse shells, memory injection, and anomalous network beacons in real time.

---

## ⚡ Core Detection & Response Capabilities

- **Reverse Shell Detection:** Audits `/proc/<pid>/fd` and `/proc/net/tcp` to detect shell interpreters and non-interpreter binaries wired to active external sockets, while filtering legitimate `systemd` socket-activated and CGI workloads.
- **Memory & Process Anomaly Auditing:** Scans `/proc/<pid>/maps` for anonymous `rwxp` executable regions, `memfd_create` in-memory execution, and masqueraded command lines.
- **Shannon Entropy Exfiltration Checks:** Evaluates DNS/CLI entropy levels to flag encoded C2 payloads and tunneling activity.
- **Persistence Integrity Monitoring:** Audits `systemd` units, user/system crontabs, shell startup scripts, and `ld.so.preload` hooks.
- **Graded Mitigation Policy:** Supports audit-only monitoring, `cgroup v2` process freezing, kernel socket severing (`ss -K`), and external-IP firewall blocking based on confidence thresholds.

---

## 🏗️ Detection Pipeline

```mermaid
flowchart TD
    A["Linux Host Telemetry (/proc, sockets, netlink)"] --> B["Process & Socket Correlator"]
    B --> C["Confidence-Tiered Scoring Engine (0–99)"]
    C -->|"LOW / MEDIUM"| D["Structured Alert & Triage Log"]
    C -->|"HIGH / CONFIRMED"| E["Policy-Gated Containment (cgroup freeze / socket sever)"]
    D --> F["Interactive Terminal UI & Audit Export"]
    E --> F
```

---

## Detection Evidence

The [sample threat sweep log](poc/sample_execution.log) is available as text. The new video will follow one complete detection from observed process and socket evidence to a clearly explained finding.

---

## ⚖️ License & Disclaimer

Distributed under the MIT License. Engineered for defensive security research, blue-team validation, and Linux endpoint hardening.

**Author:** Prince Gaur ([LinkedIn](https://www.linkedin.com/in/mr-n1ck/) · [GitHub](https://github.com/Mr-N1ck))
