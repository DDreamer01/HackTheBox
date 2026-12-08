# Recon Tools, Privilege Escalation & Cracking

> **Path:** CJCA / CPTS  
> **Scope:** Passive/active recon utilities, CVE lookup, privesc references, and password cracking

---

## Recon & Discovery

- **[Censys](https://censys.io/)** — Discover exposed hosts, certificates, and open ports on target domains.
- **[git-dumper](https://github.com/arthaud/git-dumper)** — Dump exposed `.git` repositories from misconfigured web servers.

---

## Exploit & CVE Lookup (`searchsploit`)

Query Exploit-DB in JSON and format titles alongside CVE/EDB codes with `jq`:

```bash
searchsploit --json <software> <version> | jq -r '.RESULTS_EXPLOIT[] | "\(.Title) -> \(.Codes)"'
```

---

## Privilege Escalation References

- **[GTFOBins](https://gtfobins.org/)** — Curated list of Unix binaries that can be abused to bypass local security restrictions (`sudo`, SUID, capabilities, file read/write).

---

## Password Cracking (`Hashcat`)

Crack Apache `$apr1$` MD5 hashes (e.g., `.htpasswd`, mode `1600`) with `rockyou.txt`:

```bash
hashcat -m 1600 -a 0 ./hash.txt /usr/share/wordlists/rockyou.txt
```
