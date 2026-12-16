# Day 5: Networking basics (IP, ports, DNS, Nmap, CVE)

**Date:** 15-16 Dec 2026
**Environment:** Kali Linux in VirtualBox (my own VM)

## What I learned

### 1. IP address
- An IP address gets data to the right **machine**. It is four numbers with dots, like `10.0.2.15`.
- Every device on a network has its own address.

| Type | Example | Who can reach it |
|---|---|---|
| Private | `192.168.1.20`, `10.0.2.15` | only devices on the same local network |
| Public | `8.8.8.8` | anyone on the internet |
| Localhost | `127.0.0.1` | this machine only |

Analogy: the public IP is the building's street address, and the private IP is the flat number inside.

- `ip a` shows my network details. Example line: `inet 10.0.2.15/24 ... eth0`
  - `10.0.2` is the **network** (the street) and `15` is the **device** (the house)
  - `eth0` is my (virtual) network card
  - `dynamic` means the address was assigned automatically
- `ping -c 3 127.0.0.1` sends 3 test messages to my own machine. 3 replies and 0% packet loss means the network software works.

### 2. Ports
- The IP address picks the **machine**. The **port** picks the **service** (the door number).
- Written as `address:port`, for example `10.0.2.15:22`.

| Port | Service |
|---|---|
| 22 | SSH |
| 53 | DNS |
| 80 | websites (HTTP) |
| 443 | secure websites (HTTPS) |

- `ss -tln` lists listening ports. `t` = TCP, `l` = listening, `n` = numbers.
- With SSH stopped, port 22 was not listed. After `sudo systemctl start ssh`, it appeared.

| Listening on | Who can connect |
|---|---|
| `127.0.0.1:631` | only this machine |
| `0.0.0.0:22` | anyone who can reach this machine (exposed) |

- Close what I don't use. Every open port is a door an attacker can try (smaller attack surface).

### 3. DNS
- DNS is the internet's phone book. It turns a **name** (`overthewire.org`) into an **IP address**.
- `nslookup overthewire.org`: the first `Address` (ending in `#53`) is the DNS server. The second one is the answer.
- DNS servers listen on **port 53**.
- Steps when I type a name: my computer asks DNS for the IP, DNS replies, then my computer connects to that IP on the chosen port.

### 4. Nmap (port scanner)
- `ss -tln` checks my doors from the inside. Nmap checks them like a visitor.
- Only scan my **own** machines or legal practice targets.

| Command | What it does |
|---|---|
| `nmap localhost` | scans the 1000 most common ports |
| `nmap -p- localhost` | scans all 65,535 ports |
| `nmap -p 22 localhost` | scans only port 22 |
| `nmap -sV -p 22 localhost` | also finds the service version |

| STATE | Meaning |
|---|---|
| `open` | a service answered |
| `closed` | machine answered, nothing is listening |
| `filtered` | no answer, often a firewall |

### 5. CVE
- A CVE (Common Vulnerabilities and Exposures) is a public ID for a known flaw, like `CVE-2024-12345`.
- A version number is a **clue, not proof**. Distributions like Debian patch a flaw and keep the main version number, adding their own build number. Check the distribution's security notes before saying a machine is vulnerable.
- Defender habit: scan my own systems and update old software.

## Lab done
- `ip a` showed my VM's private address and `eth0`
- `ping -c 3 127.0.0.1`: 3 received, 0% packet loss
- `ss -tln` before and after starting SSH, and watched port 22 appear
- `nslookup overthewire.org`, then `ping`, and the addresses matched
- `nmap localhost` with SSH on: `22/tcp open ssh`. With SSH off: all ports closed.
- `nmap -sV -p 22 localhost` showed the SSH version

## Mistakes and fixes
- Thought an IP address is only private. Fix: it can be public too.
- Picked the `#53` line in `nslookup` as the answer. Fix: that is the DNS server. The second Address is the answer.
- Mixed up what a port tells a computer. Fix: the IP picks the machine, the port picks the service.
