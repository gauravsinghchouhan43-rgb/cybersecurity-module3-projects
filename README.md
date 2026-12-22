# Module 3 — Vulnerability Assessment, System Security & Post-Exploitation

**Name:** Gaurav Singh Chouhan  
**Program:** Sure ProEd (SURE TRUST) — Cybersecurity & Ethical Hacking (VAPT) Internship  
**Batch:** G17-CS  
**Date:** December 2026  

---

## Overview

In Module 3, I moved from **finding vulnerabilities** to **checking system baselines** and finally **prioritizing what to fix first**. All testing was performed inside an isolated Oracle VM VirtualBox lab (`192.168.56.x` Host-Only network) using simple, class-aligned commands.

---

## Lab Environment

| Role | System | Network / IP |
| :--- | :--- | :--- |
| **Scanner / Attacker** | Kali Linux VM | `192.168.56.104` (Host-Only) |
| **Legacy Linux Target** | Metasploitable 2 | `192.168.56.103` (Host-Only) |
| **Windows Host** | Windows 10 Home (`GAURAV-SINGH`, Build `19045`) | `192.168.56.1` (Host-Only) / `10.241.97.65` (Wi-Fi) |

---

## Projects Included

### 1. Mini Project 7: Vulnerability Assessment of a Controlled Network
Scanned Metasploitable 2 (`192.168.56.103`) from Kali Linux using **Nmap** and **Nikto** (switching to CLI tools after hitting plugin/feed startup issues in Nessus Essentials and OpenVAS).
* **Key Findings:**
  * `vsftpd 2.3.4` backdoor (`CVE-2011-2523`) confirmed via Nmap.
  * Outdated `Apache/2.2.8` & `PHP/5.2.4` web stack.
  * Exposed `phpinfo.php` and browsable `/icons/` & `/doc/` directories.
  * `TRACE` method enabled and missing HTTP security headers.

### 2. Mini Project 8: Windows / Linux Security Assessment
Compared the security baseline of Metasploitable 2 against my Windows 10 Home laptop across **all 8 key examination points** using class-level commands and GUI checks:
* **User Account Security:** Shell-enabled Linux accounts (`grep -E 'sh$' /etc/passwd`) vs. clean 5-account Windows list (`net user`).
* **Password Policies:** Linux `/etc/login.defs` (`PASS_MAX_DAYS 99999`, min length unset) vs. Windows `net accounts` (max age 42 days, min length 0, lockout threshold Never).
* **Firewall Configurations:** Linux `Firewall not loaded` vs. Windows Defender Firewall ON across Domain, Private (active), and Public profiles.
* **Running Services:** Broad legacy Linux stack (`ss -tulnp`) vs. cleaner Windows RPC/SMB + lab listeners (`netstat -ano | findstr LISTENING`, including `8834`).
* **File Permissions:** Standard Unix permissions (`/etc/passwd` `644`, `/etc/shadow` `640`) vs. Windows NTFS ACLs (`icacls C:\Users`).
* **Security Updates:** Frozen 2008 Linux kernel (`2.6.24-16-server`) vs. Windows 10 Build `19045` with 18 KB updates listed (`systeminfo | findstr KB`; main support ended Oct 2025).
* **Audit Logs:** Linux `/var/log/auth.log` (`sudo`, `CRON`, `sshd`) vs. Windows Event Viewer Security log (28,189 events, Event ID `5379`).
* **Antivirus & Endpoint Protection:** No AV on Metasploitable (`which clamav` empty) vs. active Windows Security (0 threats, definitions updated Dec 21, 2026).

### 3. Mini Project 9: AI-Assisted Vulnerability Prioritisation Dashboard
Turned the raw findings from Mini Projects 7 and 8 into an action-first dashboard (`P1`–`P4`) ranked by real-world risk (severity, exposure, and the role of each machine):
* **P1 — Immediate / Isolate (1):** `vsftpd 2.3.4` backdoor (`CVE-2011-2523`) — keep strictly isolated on Host-Only.
* **P2 — High / Next Cycle (3):** Unloaded Linux firewall, outdated `Apache/2.2.8` & `PHP/5.2.4` stack, and Windows 10 Build `19045` lifecycle/ESU planning.
* **P3 — Medium / Harden (2):** Exposed `phpinfo.php` & browsable `/icons/`, `/doc/`; `TRACE`/missing headers and reviewing local/lab listeners like `8834`.
* **P4 — Low / Routine (1):** Periodic account reviews (shell-enabled Linux users; keeping `Guest` disabled on Windows).

---

## Tools & Commands Used
* **Network & Web Scanning:** Nmap, Nikto, Nessus Essentials *(troubleshooting)*, OpenVAS / Greenbone *(troubleshooting)*
* **Linux Baseline:** SSH, `uname -a`, `ss -tulnp`, `grep`, `sudo ufw status`, `iptables`, `/etc/login.defs`, `ls -l`, `sudo tail /var/log/auth.log`, `which clamav`
* **Windows Baseline:** PowerShell (`hostname`, `whoami`, `systeminfo`, `ipconfig`, `netstat -ano`, `net user`, `net accounts`, `icacls`), Event Viewer, Windows Security

---

## Key Takeaways
* Finding alerts is only half the job—real security work is about **deciding what to isolate or fix first**.
* Metasploitable 2 needs strict Host-Only isolation due to its known backdoor and missing firewall.
* Even a modern consumer Windows 10 host needs basic hygiene: stronger password/lockout rules, turning off unused lab listeners, and planning for long-term OS support.

---

## Repository Structure
```text
├── Mini-Project-7-Vulnerability-Assessment/
├── Mini-Project-8-Windows-Linux-Security-Assessment/
├── Mini-Project-9-Vulnerability-Prioritisation-Dashboard/
└── README.md
```
