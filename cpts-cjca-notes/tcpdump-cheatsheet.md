# Tcpdump Cheatsheet

> **Path:** CJCA / CPTS  
> **Scope:** Interface selection, packet capture switches, and BPF filtering

---

## Basic Capture

List available capture interfaces:

```bash
sudo tcpdump -D
```

Capture traffic on the HTB VPN interface (`tun0`):

```bash
sudo tcpdump -i tun0
```

---

## Switches Reference

| Switch | Effect |
| :--- | :--- |
| `-D` | Display all interfaces available to capture from |
| `-i <iface>` | Select interface to capture from (e.g., `-i eth0`, `-i tun0`) |
| `-n` | Do not resolve hostnames or port names |
| `-e` | Grab the Ethernet header along with upper-layer data |
| `-X` | Print packet contents in hex and ASCII |
| `-XX` | Same as `-X`, also includes Ethernet headers (like `-Xe`) |
| `-v`, `-vv`, `-vvv` | Increase verbosity of captured output |
| `-c <count>` | Capture a specific number of packets, then exit |
| `-s <bytes>` | Define snapshot length (how much of each packet to capture) |
| `-S` | Print absolute TCP sequence numbers instead of relative ones |
| `-q` | Quiet output (less protocol detail) |
| `-r <file.pcap>` | Read packets from a `.pcap` file |
| `-w <file.pcap>` | Write captured packets to a `.pcap` file |

---

## Packet Filtering

| Filter | Description |
| :--- | :--- |
| `host <ip>` | Match traffic involving the designated host (bi-directional) |
| `src` / `dest` | Modifiers to specify source or destination host/port |
| `net <cidr>` | Match traffic to/from a network range using CIDR (`/`) notation |
| `proto <name>` | Filter for a specific protocol (`ether`, `tcp`, `udp`, `icmp`, etc.) |
| `port <num>` | Match traffic with the specified port as source or destination |
| `portrange <a-b>` | Match a range of ports (e.g., `portrange 0-1024`) |
| `less` / `greater` (`<` `>`) | Filter packets by specific byte length |
| `and` / `&&` | Combine conditions (e.g., `src host <ip> and port 80`) |
| `or` | Match either of two conditions |
| `not` | Negate a condition (e.g., `not udp`) |
