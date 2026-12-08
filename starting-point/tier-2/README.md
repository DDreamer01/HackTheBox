# Starting Point — Tier 2

> 🌐 **Full consolidated web walkthrough:** [imagitech.online/writeups/hackthebox/starting-point-tier-2](https://imagitech.online/writeups/hackthebox/starting-point-tier-2)

## Overview

| # | Machine | Platform | Core vulnerability | Result |
|---|---|---|---|---|
| 1 | **Unified** | Linux / Ubiquiti UniFi Network 6.4.54 | Log4Shell (CVE-2021-44228) in the login `remember` field | Reverse shell as `unifi` → rewrite admin hash in MongoDB → SSH as root |
| 2 | **Markup** | Windows Server / XAMPP (Apache 2.4.41, PHP 7.2.28) | XXE in `POST /process.php` | Read `id_rsa` → SSH as Daniel → overwrite `job.bat` → SYSTEM shell |
| 3 | **Base** | Ubuntu 18.04 / Apache 2.4.29 | Vim swap file leak → `strcmp()` type juggling → unrestricted upload | PHP webshell → shell as `www-data` → credentials in `config.php` → SSH as john → `find -exec` to root |

Unified is a full machine writeup; Markup and Base are the guided labs that closed out the path.

---

## Machines in this Tier

- [Unified](./unified.md)
- [Markup](./markup.md)
- [Base](./base.md)
