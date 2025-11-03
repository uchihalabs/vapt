### AIM

To discover active (live) hosts on a local Ethernet subnet quickly and reliably by using `arp-scan`, which sends ARP requests to identify machines that respond on the LAN.

---

### PROCEDURE (step-by-step)

1. **Install `arp-scan` (if needed)**
    
    ```bash
    sudo apt update
    sudo apt install arp-scan -y
    ```
    
2. **Identify the network interface you will scan on**
    
    ```bash
    ip a
    ```
    
    Note the interface name that has an IP in the subnet you want to scan (e.g., `eth0`, `enp0s3`, `wlan0`).
    
3. **Run `arp-scan` against the subnet**  
    Replace `eth0` and the CIDR with your interface and subnet:
    
    ```bash
    sudo arp-scan --interface=eth0 192.168.1.0/24
    ```
    
    - `--interface=eth0` binds the scan to a specific interface.
        
    - `192.168.1.0/24` is the target subnet — change to match your LAN.
        
4. **(Optional) Use vendor lookups**  
    `arp-scan` includes vendor info by default if local OUI db present. To update OUI DB:
    
    ```bash
    sudo arp-scan --localnet --update
    ```
    
5. **(Optional) Save results to a file**
    
    ```bash
    sudo arp-scan --interface=eth0 192.168.1.0/24 > arp_scan_results.txt
    ```
    

---

### COMMANDS (concise)

```bash
sudo apt install arp-scan -y
ip a
sudo arp-scan --interface=eth0 192.168.1.0/24
sudo arp-scan --interface=eth0 192.168.1.0/24 > ~/arp_scan_results.txt
```

---

### EXPECTED OUTPUT (example)

A typical `arp-scan` output looks like:

```
Interface: eth0, datalink type: EN10MB (Ethernet)
Starting arp-scan 1.9 with 256 hosts (https://github.com/royhills/arp-scan)

192.168.1.1    00:11:22:33:44:55    Cisco Systems, Inc
192.168.1.10   66:77:88:99:aa:bb    Dell Inc.
192.168.1.23   aa:bb:cc:dd:ee:ff    Raspberry Pi Foundation
192.168.1.100  12:34:56:78:9a:bc    Unknown

4 packets received by filter, 0 packets dropped by kernel
Ending arp-scan 1.9: 256 hosts scanned in 2.123 seconds (120.58 hosts/sec). 4 responded
```

**How to read it:**

- Column 1: IP address of responding host.
    
- Column 2: MAC address (hardware address).
    
- Column 3: OUI vendor lookup (manufacturer inferred from MAC).
    
- The summary shows number of hosts scanned, responses, and scan rate.
    

---

### RESULT (what this gives you)

- A fast inventory of live devices on the local subnet (ARP responses only — works on local L2 segment).
    
- MAC addresses let you identify device vendor and sometimes device type.
    
- Helps create a baseline of devices on the LAN for further scanning (Nmap, asset inventory) or to spot unauthorized hosts.
    
