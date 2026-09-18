# 🛡️ SENTRIX: Autonomous Linux Kernel EDR Sentinel

> **Next-Generation Endpoint Detection & Response, In-Kernel Threat Hunting, and Autonomic Strike-Back Platform**  
> *Engineered from scratch in high-performance Rust for Linux.*

---

## ⚡ What is Sentrix?

**Sentrix** is an enterprise-grade, military-spec behavioral EDR and host-defense sentinel designed for high-value Linux infrastructure, developer workstations, and cloud instances. 

Operating directly with kernel-level precision, Sentrix continuously correlates system calls, process lineage trees, network sockets, file modifications, and memory mappings in real time (< 0.05 milliseconds latency) with **under 1% CPU utilization**.

---

## 🚀 Key Capabilities

* **Sub-Millisecond Reverse-Shell Interception**: Walks process file descriptors (`/proc/<pid>/fd/0,1,2`) to identify shell interpreters (`bash`, `sh`, `python`, `socat`, etc.) whose standard input/output are wired to external TCP/UDP sockets—regardless of command obfuscation or binary renaming.
* **Anonymous Memory & Fileless Hunter**: Inspects `/proc/<pid>/maps` for executable memory allocations without backing disk inodes (`00:00` device with `r-xp` / `rwxp`, `memfd_create`, `/dev/shm`), trapping fileless Trojans and in-memory injection.
* **Shannon-Entropy DNS Tunneling Analyzer**: Computes mathematical entropy ($H(X) = -\sum P(x) \log_2 P(x)$) over active domain queries and command arguments to detect encrypted C2 data exfiltration channels.
* **Surgical Persistence Sanitizer**: Audits cron tables, systemd units, startup profiles (`~/.bashrc`, `/etc/profile`), and SSH `authorized_keys`. Deploys regex-targeted scrubbing to eliminate backdoor commands while preserving legitimate user aliases and environment variables.
* **Autonomic Countermeasures & Strike-Back**:
  * **Cgroups v2 Stasis Freeze**: Puts the attacker's entire process tree into suspended animation in milliseconds.
  * **Kernel TCP Socket Severing**: Forces kernel TCP RST and drops conntrack sessions.
  * **Recursive SIGKILL**: Eradicates malicious process trees.
  * **Dynamic Kernel Firewall Drops**: Injects attacker IPs into `nftables` drop chains.
  * **Quarantine Vault**: Isolates malicious droppers and strips all permissions (`chmod 000`).
* **Dual User Interface**:
  * **Cyberpunk TUI**: Ultra-responsive, interactive terminal dashboard with real-time CPU/RAM meters, attack radar, and one-key response actions.
  * **Daemon Mode**: Headless systemd service emitting SIEM-compatible structured JSON events.

---

## 🏗️ Architecture

```
+-------------------------------------------------------------------------------+
|                                SENTRIX ENGINE                                 |
|                                                                               |
|  +-------------------------------------------------------------------------+  |
|  | KERNEL & SYSTEM OBSERVERS                                               |  |
|  |  * Socket Tracker: /proc/net/tcp, tcp6, udp, udp6 inode resolution      |  |
|  |  * Process DAG: In-memory Parent -> Child causality lineage tree       |  |
|  |  * Memory Maps Auditor: /proc/<pid>/maps anonymous executable hunter    |  |
|  +-------------------------------------------------------------------------+  |
|                                     │                                         |
|                                     ▼                                         |
|  +-------------------------------------------------------------------------+  |
|  | BEHAVIORAL EVALUATOR & SIGMA SCORING                                    |  |
|  |  * Socket-bound Stdio Reverse Shell Classifier                          |  |
|  |  * Shannon-Entropy Exfiltration Tunneling Analyzer                      |  |
|  |  * Surgical Persistence & Backdoor Pattern Matcher                      |  |
|  +-------------------------------------------------------------------------+  |
|                                     │                                         |
|                                     ▼ (Risk Score >= 70)                      |
|  +-------------------------------------------------------------------------+  |
|  | ACTIVE CONTAINMENT & REMEDIATION                                        |  |
|  |  * Cgroup v2 Process Freeze (Stasis Field)                              |  |
|  |  * Kernel TCP RST Socket Severing (ss -K)                               |  |
|  |  * Hardware / Kernel Firewall IP Drops (nftables / iptables)            |  |
|  |  * Cryptographic File Isolation Vault (chmod 000)                       |  |
|  +-------------------------------------------------------------------------+  |
+-------------------------------------------------------------------------------+
```

---

## 💻 Installation & Usage

### 1. Building from Source
Requires Rust 1.80+ installed:

```bash
cd sentrix
cargo build --release
```

### 2. Launching Interactive Cyberpunk TUI
Launch the full interactive command console with live meters and attack radar:

```bash
sudo ./target/release/sentrix-agent
```

### 3. CLI Command Options

```bash
# Run a synchronous system threat sweep and print findings
sudo ./target/release/sentrix-agent --scan

# Check current defense status and configuration
sudo ./target/release/sentrix-agent --status

# Block an attacker IP in the kernel firewall
sudo ./target/release/sentrix-agent --block 185.220.101.5

# Unblock an IP address
sudo ./target/release/sentrix-agent --unblock 185.220.101.5

# Run headlessly as a background service daemon
sudo ./target/release/sentrix-agent --daemon
```

### 4. Uninstallation
To completely remove Sentrix EDR from your host (stopping and removing systemd services, binaries, and configurations):

```bash
# Using the uninstallation script
sudo ./uninstall.sh

# Or directly using the CLI flag
sudo sentrix --uninstall

# To completely purge all quarantined files and forensic baselines as well:
sudo ./uninstall.sh --purge
```

---

## 🛡️ MITRE ATT&CK Matrix Coverage

| Technique ID | Technique Name | Sentrix Defensive Detection |
| :--- | :--- | :--- |
| **T1059.004** | Command and Scripting Interpreter: Unix Shell | Behavioral FD-to-Socket Reverse Shell Match |
| **T1071.004** | Application Layer Protocol: DNS | Shannon-Entropy Exfiltration Tunneling Detector |
| **T1055** | Process Injection | Anonymous Executable Mapping (`r-xp` on `00:00`) |
| **T1053.003** | Scheduled Task/Job: Cron | Surgical Crontab Backdoor Sanitizer |
| **T1546.004** | Event Triggered Execution: .bashrc | Shell Profile Backdoor Stripper |
| **T1049** | System Network Connections Discovery | Kernel Inode Socket Auditor |
| **T1070** | Indicator Removal on Host | Cgroup v2 Freeze & Evidence Vault |

---

## 📜 License
Sentrix is released under the **MIT License**.

---

## 👤 Author & Connect

* **Developer:** **Prince Gaur** (`@Mr-N1ck`)
* **Role:** Cybersecurity Professional & Security Tool Developer
* **LinkedIn:** [linkedin.com/in/mr-n1ck](https://linkedin.com/in/mr-n1ck/)
* **GitHub:** [@Mr-N1ck](https://github.com/Mr-N1ck)
* **Email:** `princegaur00001@gmail.com`
