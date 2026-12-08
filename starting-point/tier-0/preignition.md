# Preignition — HackTheBox Starting Point

> 🌐 **Web version (formatted with diagrams):** [imagitech.online/writeups/hackthebox/starting-point-tier-0](https://imagitech.online/writeups/hackthebox/starting-point-tier-0)

Preignition highlights web application directory discovery and the danger of leaving exposed administrative panels protected only by factory-default credentials.

- **Target service:** HTTP (`80/tcp`)
- **Key vulnerability:** An administrative portal is discoverable via directory enumeration and accessible with common default credentials (`admin:admin`).

## Enumeration

Begin with an initial port scan to verify web services:

```bash
nmap -sV -sC <TARGET_IP>
```

Enumerate hidden directories and web resources using Gobuster:

```bash
gobuster dir -u http://<TARGET_IP>/ -w /usr/share/wordlists/dirb/common.txt
```

To search for specific file extensions along with directories:

```bash
gobuster dir -u http://<TARGET_IP>/ -w /usr/share/wordlists/dirb/common.txt -x php,html,txt
```

Inspect the results for administrative endpoints (e.g. `/admin`, `/login`, or `/admin.php`).

## Exploitation

1. Navigate to the discovered administrative login URL in your browser.
2. Supply default administrative credentials:

```text
Username: admin
Password: admin
```

3. Authenticate and retrieve the flag from the dashboard.

> [!NOTE]
> **Key Observations**
> - Gobuster performs high-speed directory and file brute-forcing against web servers.
> - HTTP status codes (`200 OK`, `301/302 Redirect`, `403 Forbidden`) pinpoint accessible and hidden pages.
> - Default credentials remain one of the most widespread initial access vectors in corporate and embedded systems.

![Preignition Pwned, 150 XP Earned](../../screenshots/preignition-solved.png)
