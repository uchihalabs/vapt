### AIM

To identify open ports and running services on a target (IP or domain), determine service versions and OS where possible, and check basic firewall rules that may affect connectivity.

---

### PROCEDURE

1. **Basic discovery (top 1000 ports):** Run a default Nmap scan to quickly locate commonly-open ports.
    
2. **Service/version detection:** Re-scan open ports with service/version detection to identify applications and versions (`-sV`).
    
3. **Aggressive scan:** Use `-A` to run OS detection, traceroute and default NSE scripts to gather richer host information (only on authorized targets).
    
4. **Firewall rules probing:** Use TCP ACK scan (`-sA`) to infer firewall/ACL behavior (shows whether packets are filtered or unfiltered).
    
5. **Stealth Scan:** The nmap -sS command is used to perform a SYN scan, also known as a stealth scan or half-open scan. This is Nmap's default and most popular scan type when run with sufficient privileges (root/administrator access).


---

### COMMANDS

```bash
# Basic scan (top 1000 ports)
nmap <target-IP-or-domain>

# Service and version detection
nmap -sV <target-IP-or-domain>

# Aggressive scan (OS detection, traceroute, NSE scripts)
nmap -A <target-IP-or-domain>

# Firewall rules probing (TCP ACK scan)
nmap -sA <target-IP-or-domain>

# On local Linux machine (requires root) — inspect firewall rules
sudo iptables -L -n -v
# or for nftables:
sudo nft list ruleset
```

---

### OUTPUT (example snippets & explanation)

#### 1) `nmap 192.0.2.10`

```
Starting Nmap 7.93 ( https://nmap.org ) at 2025-11-03 19:00 IST
Nmap scan report for 192.0.2.10
Host is up (0.0020s latency).
Not shown: 997 closed ports
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
443/tcp  open  https
```

**Interpretation:** Ports 22, 80, 443 are reachable (open). Most other common ports closed.

#### 2) `nmap -sV 192.0.2.10`

```
PORT    STATE SERVICE  VERSION
22/tcp  open  ssh      OpenSSH 8.4p1 Debian 5 (protocol 2.0)
80/tcp  open  http     nginx 1.18.0
443/tcp open  https    nginx 1.18.0 (TLS1.2)
```

**Interpretation:** Service detection reveals server software and versions — useful for vulnerability mapping.

#### 3) `nmap -A 192.0.2.10`

```
OS details: Linux 4.X
TRACEROUTE (using port 80)
Host script results:
|_http-server-header: nginx/1.18.0
|_ftp-anon: Anonymous FTP login allowed (if found)
```

**Interpretation:** OS fingerprint + NSE scripts provide additional metadata (HTTP server header, potential misconfigurations).

#### 4) `nmap -sA 192.0.2.10`

```
PORT    STATE    SERVICE
80/tcp  unfiltered http
443/tcp unfiltered https
22/tcp  filtered   ssh
```

**Interpretation:** ACK scan results:

- `unfiltered` — firewall allows ACK through (no stateful drop), or host responded;
    
- `filtered` — firewall likely drops or blocks these packets (no response).  
    This helps infer firewall rules and whether a stateful firewall is in use.
    

#### 5) `sudo iptables -L -n -v` (on local Linux target)

```
Chain INPUT (policy DROP  packets)
pkts bytes target     prot opt in   out  source     destination
1000  80K ACCEPT     tcp  --  *    *    0.0.0.0/0  0.0.0.0/0    tcp dpt:22
500   30K ACCEPT     tcp  --  *    *    0.0.0.0/0  0.0.0.0/0    tcp dpt:80
200   20K ACCEPT     tcp  --  *    *    0.0.0.0/0  0.0.0.0/0    tcp dpt:443
```

**Interpretation:** Policy drops by default; only ports 22, 80, 443 explicitly ACCEPTed.

---

### RESULT
 The scans identified open ports (example: 22/ssh, 80/http, 443/https) and service versions (e.g., OpenSSH 8.4, nginx 1.18.0).
        
