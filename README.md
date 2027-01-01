# HackTheBox Writeups & Notes

<p align="center">
  <img src="./screenshots/hackthebox-banner.png" alt="HackTheBox" width="600" />
</p>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Hack%20The%20Box-9FEF00.svg?logo=hackthebox&logoColor=white)
![CJCA](https://img.shields.io/badge/CJCA%20Path-92%25-blue.svg)
![CPTS](https://img.shields.io/badge/CPTS%20Path-35%25-orange.svg)
[![Web Showcase](https://img.shields.io/badge/Web%20Writeups-imagitech.online-0ea5e9.svg)](https://imagitech.online/writeups)

> **Disclaimer:** All writeups, scripts, and notes in this repository are for educational purposes and authorized security research only. Only **retired** Hack The Box machines and public Starting Point tracks are documented here—never active machines, Academy Skills Assessment answers, or exam material.

---

## About

Personal archive of **Hack The Box** machine walkthroughs, Starting Point labs, exploit notes, and penetration testing cheatsheets maintained by [**DDreamer01**](https://github.com/DDreamer01) (`†hε drεαmεr`) as part of **CJCA** and **CPTS** preparation.

- **Readable Web Showcase:** [imagitech.online/writeups](https://imagitech.online/writeups)
- **GitHub Profile:** [github.com/DDreamer01](https://github.com/DDreamer01)

---

## Machines

### Linux

| Machine | Difficulty | Key Attack Path | Writeup | Web |
| :--- | :--- | :--- | :--- | :--- |
| **Cap** | Easy | IDOR on `/data/<id>` PCAP leak → FTP/SSH creds → `python3.8` `cap_setuid` | [cap.md](./machines/linux/easy/cap.md) | [Web](https://imagitech.online/writeups/hackthebox/cap) |
| **OpenAdmin** | Easy | OpenNetAdmin 18.1.1 RCE (`CVE-2019-25065`) → SSH port forward → `john` key crack → `sudo nano` | [openadmin.md](./machines/linux/easy/openadmin.md) | [Web](https://imagitech.online/writeups/hackthebox/openadmin) |
| **Soccer** | Easy | Tiny File Manager RCE (`CVE-2021-45010`) → WebSocket blind SQLi → `doas` `dstat` Python plugin | [soccer.md](./machines/linux/easy/soccer.md) | [Web](https://imagitech.online/writeups/hackthebox/soccer) |
| **Format** | Easy | Nginx→Redis Unix socket SSRF → PHP directory traversal RCE → Redis creds → Python `str.format()` injection | [format.md](./machines/linux/easy/format.md) | [Web](https://imagitech.online/writeups/hackthebox/format) |
| **Busqueda** | Easy | Searchor 2.4.0 command injection → leaked git remote creds → relative-path `sudo` Python script | [busqueda.md](./machines/linux/easy/busqueda.md) | [Web](https://imagitech.online/writeups/hackthebox/busqueda) |
| **Photobomb** | Easy | Credentials in JS → blind command injection in `filetype` → `PATH` hijack via `sudo` | [photobomb.md](./machines/linux/easy/photobomb.md) | [Web](https://imagitech.online/writeups/hackthebox/photobomb) |
| **Sau** | Easy | Request-Baskets SSRF (`CVE-2023-27163`) → Maltrail RCE → `systemctl` (`CVE-2023-26604`) | [sau.md](./machines/linux/easy/sau.md) | [Web](https://imagitech.online/writeups/hackthebox/sau) |
| **Secret** | Easy | `/download/files.zip` `.git` `TOKEN_SECRET` leak → JWT forgery → `/api/logs` RCE → `/opt/count` core dump | [secret.md](./machines/linux/easy/secret.md) | [Web](https://imagitech.online/writeups/hackthebox/secret) |
| **Pilgrimage** | Medium | Exposed `.git` → ImageMagick `CVE-2022-44268` SQLite read → `CVE-2022-4510` `binwalk` RCE | [pilgrimage.md](./machines/linux/medium/pilgrimage.md) | [Web](https://imagitech.online/writeups/hackthebox/pilgrimage) |
| **Topology** | Medium | LaTeX `\lstinputlisting` LFI → `.htpasswd` crack → `gnuplot` `.plt` cron job | [topology.md](./machines/linux/medium/topology.md) | [Web](https://imagitech.online/writeups/hackthebox/topology) |

### Windows

| Machine | Difficulty | Key Attack Path | Writeup | Web |
| :--- | :--- | :--- | :--- | :--- |
| **Return** | Easy | Printer admin panel → LDAP server passback capture → `Server Operators` binary hijack | [return.md](./machines/windows/easy/return.md) | [Web](https://imagitech.online/writeups/hackthebox/return) |
| **Sauna** | Easy | `kerbrute` user enum → AS-REP Roasting (`fsmith`) → AutoLogon creds (`svc_loanmanager`) → DCSync + Pass-the-Hash | [sauna.md](./machines/windows/easy/sauna.md) | [Web](https://imagitech.online/writeups/hackthebox/sauna) |
| **Active** | Easy | Anonymous SMB `Replication` → GPP `Groups.xml` `cpassword` decrypt (`SVC_TGS`) → Kerberoasting (`Administrator`) | [active.md](./machines/windows/easy/active.md) | [Web](https://imagitech.online/writeups/hackthebox/active) |
| **Forest** | Easy | `rpcclient` enum → AS-REP Roasting (`svc-alfresco`) → `Account Operators` → `Exchange Windows Permissions` `WriteDACL` → `DCSync` + PtH | [forest.md](./machines/windows/easy/forest.md) | [Web](https://imagitech.online/writeups/hackthebox/forest) |
| **Escape** | Medium | Guest SMB `Public` PDF creds → MSSQL `xp_dirtree` NTLM coercion → `ERRORLOG.BAK` creds → ADCS `ESC1` (`UserAuthentication`) → PtH | [escape.md](./machines/windows/medium/escape.md) | [Web](https://imagitech.online/writeups/hackthebox/escape) |
| **Authority** | Medium | Unauthenticated SMB Ansible Vault → PWM LDAP bind leak → ADCS `CorpVPN` via machine account → `LDAPS` shell `grant_control` → `DCSync` + PtH | [authority.md](./machines/windows/medium/authority.md) | [Web](https://imagitech.online/writeups/hackthebox/authority) |
| **Manager** | Medium | RID cycling + password spray (`operator`) → MSSQL `xp_dirtree` backup `.old-conf.xml` (`raven`) → AD CS `ESC7` (`ManageCA` → `SubCA`) → PKINIT + PtH | [manager.md](./machines/windows/medium/manager.md) | [Web](https://imagitech.online/writeups/hackthebox/manager) |
| **Intelligence** | Medium | PDF scrape + metadata enum (`PyPDF2`) → default password spray (`tiffany.molina`) → `dnstool.py` + `downdetector.ps1` coercion (`ted.graves`) → `gMSADumper` (`svc_int$`) → Constrained Delegation (`S4U2`) + `wmiexec.py -k` | [intelligence.md](./machines/windows/medium/intelligence.md) | [Web](https://imagitech.online/writeups/hackthebox/intelligence) |

---

## Starting Point

| Tier | Machines Covered | Key Services & Techniques | Index | Web |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 0** | Explosion, Preignition, Mongod, Synced | RDP empty pass, Gobuster + default creds, unauthenticated MongoDB, anonymous Rsync | [tier-0/README.md](./starting-point/tier-0/README.md) | [Web](https://imagitech.online/writeups/hackthebox/starting-point-tier-0) |
| **Tier 1** | Funnel, Pennyworth | Anonymous FTP, SSH local port forwarding (`-L`), PostgreSQL, Jenkins Groovy Script Console RCE | [tier-1/README.md](./starting-point/tier-1/README.md) | [Web](https://imagitech.online/writeups/hackthebox/starting-point-tier-1) |
| **Tier 2** | Unified, Markup, Base | Log4Shell (`CVE-2021-44228`), MongoDB hash overwrite, Apache XXE → SSH key → `job.bat`, PHP `strcmp()` bypass | [tier-2/README.md](./starting-point/tier-2/README.md) | [Web](https://imagitech.online/writeups/hackthebox/starting-point-tier-2) |

---

## CJCA & CPTS Study Notes

Methodology-first notes, command references, and service checklists for **HTB CJCA** (92%) and **CPTS** (35%) preparation—focused on repeatable pentesting workflows rather than module answer keys.

- [CJCA & CPTS Notes Index](./cpts-cjca-notes/README.md)
  - [Service Enumeration & Networking Commands](./cpts-cjca-notes/service-enumeration.md)
  - [Tcpdump Cheatsheet](./cpts-cjca-notes/tcpdump-cheatsheet.md)
  - [Recon Tools, Privilege Escalation & Cracking](./cpts-cjca-notes/recon-tools-and-cracking.md)
- [Machine Writeup Template](./machines/TEMPLATE.md)

---

## Repository Structure

```text
HackTheBox/
├── machines/
│   ├── TEMPLATE.md
│   ├── linux/{easy,medium}/
│   └── windows/{easy,medium}/
├── starting-point/
│   ├── README.md
│   ├── tier-0/   # Explosion, Preignition, Mongod, Synced
│   ├── tier-1/   # Funnel, Pennyworth
│   └── tier-2/   # Unified, Markup, Base
├── cpts-cjca-notes/
│   ├── README.md
│   ├── TEMPLATE.md
│   ├── service-enumeration.md
│   ├── tcpdump-cheatsheet.md
│   └── recon-tools-and-cracking.md
└── screenshots/
```
