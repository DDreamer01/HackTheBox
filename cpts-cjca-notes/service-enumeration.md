# Service Enumeration & Networking Commands

> **Path:** CJCA / CPTS  
> **Scope:** Local socket checks, network service footprinting, and protocol interaction

---

## Local Port & Socket Inspection

```bash
sudo lsof -i :<PORT>
sudo ss -tulpn | grep :<PORT>
sudo netstat -antp | grep :<PORT>
```

---

## TLS / HTTPS Inspection

Confirm a TLS 1.3 handshake:

```bash
curl -vI https://<TARGET> --tlsv1.3
```

---

## Network Poisoning (`Responder`)

```bash
responder -I tun0
```

---

## FTP (`21/tcp`)

Mirror all accessible files recursively (anonymous login):

```bash
wget -m --no-passive ftp://anonymous:anonymous@<TARGET_IP>
```

---

## Rsync (`873/tcp`)

List available modules/shares:

```bash
rsync --list-only <TARGET_IP>::public/
```

Download files locally:

```bash
sudo rsync -avzP <TARGET_IP>::public/flag.txt .
```

---

## SMB (`139/tcp`, `445/tcp`)

- `smbclient` flags: `-N` (no password), `-L` (list shares)

```bash
# List shares anonymously
smbclient -N -L //<TARGET_IP>

# Enumerate share permissions
smbmap -H <TARGET_IP>

# Interactive RPC enumeration
rpcclient -U "" -N <TARGET_IP>

# CrackMapExec (SMB / service enumeration & attacks)
crackmapexec <service> <TARGET_IP>
```

---

## NFS (`111/tcp`, `2049/tcp`)

Check exported shares and mount locally:

```bash
# Check manpage / summary
whatis showmount

# List available NFS shares
showmount -e <TARGET_IP>

# Mount share locally
mkdir target-NFS
sudo mount -t nfs <TARGET_IP>:/ ./target-NFS/ -o nolock
cd target-NFS && ls -la
```

---

## Mail Services (`SMTP`, `POP3`, `IMAP`)

- **SMTP (`25/tcp`):** `smtp-user-enum` — enumerate valid users.
- **POP3 (`110`, `995`):** `110` is plaintext; `995` (`pop3s`) uses TLS/SSL.
- **IMAP (`143`, `993`):** `143` is plaintext; `993` (`imaps`) uses TLS/SSL.

Connect over TLS with OpenSSL:

```bash
# POP3S
openssl s_client -connect <TARGET_IP>:pop3s

# IMAPS
openssl s_client -connect <TARGET_IP>:imaps
```

Interactive IMAP commands once connected:

```text
1 login <user> <pass>
1 list "" *
2 select "INBOX"
```

---

## SNMP (`161/udp`, `162/udp`)

```bash
# Footprinting / MIB enumeration
snmpwalk -v2c -c public <TARGET_IP>
```

---

## MySQL (`3306/tcp`)

- Default port: `3306`
