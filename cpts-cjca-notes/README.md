# CJCA & CPTS Methodology Notes

Personal command cheatsheets and phase-by-phase pentesting workflows built while studying the **HTB CJCA (92%)** and **CPTS (35%)** Academy paths.

> [!IMPORTANT]
> Per Hack The Box Academy Terms of Service, this directory contains **methodology notes, tool syntax, and personal checklists only**—no verbatim Academy questions, flags, or Skills Assessment answers.

## Notes & Cheatsheets

- [Service Enumeration & Networking Commands](./service-enumeration.md) — `lsof`/`ss`/`netstat`, Responder, FTP, Rsync, SMB (`smbclient`/`smbmap`/`rpcclient`/`crackmapexec`), NFS, SMTP/POP3/IMAP, SNMP, MySQL
- [Tcpdump Cheatsheet](./tcpdump-cheatsheet.md) — Capture flags (`-D`, `-i`, `-n`, `-e`, `-X`/`-XX`, `-r`/`-w`) and BPF packet filter reference
- [Recon Tools, Privilege Escalation & Cracking](./recon-tools-and-cracking.md) — `censys.io`, `git-dumper`, `searchsploit --json | jq`, GTFOBins, Hashcat

## Planned Modules

- **Pivoting, Tunneling & Port Forwarding** (`ssh -L/-D`, `chisel`, `ligolo-ng`)
- **Active Directory Enumeration & Attacks** (`BloodHound`, `ldapsearch`, Kerberoasting, AS-REP Roasting, ADCS)
- **Linux & Windows Privilege Escalation Checklists**
- **Web Exploitation** (SQLi, XSS, LFI/RFI, File Upload, Command Injection, SSTI, SSRF)

---

- Use [TEMPLATE.md](./TEMPLATE.md) when adding a new topic cheatsheet.
