### **AIM:**

To perform DNS reconnaissance and local network discovery on an authorized target domain (e.g., `example.com`) or IP address, in order to gather publicly available DNS information and identify active hosts in the local network.

---

### **PROCEDURE:**

#### **Part A: DNS Information Gathering**

1. **Objective:**  
    To collect DNS-related information such as IP addresses, mail servers, name servers, and DNS records of the target domain.
    
2. **Steps:**
    
    - Use `nslookup` to get the IP address and name server information.
        
    - Use `dig` to query DNS records.
        
    - Use `dig ANY` to retrieve all available DNS records.
        
    - Use `dnsenum` and `dnsrecon` for advanced DNS enumeration to discover subdomains, mail servers, and other DNS details.
        

#### **Part B: Local Network Discovery**

1. **Objective:**  
    To identify the local network configuration, routing information, and active hosts within the local subnet.
    
2. **Steps:**
	    
    - Use `ifconfig` to find your local IP address, MAC address, and interface information.
        
    - Use `ip route` to check the default gateway and routing paths.
        
    - Use `nmap -sn <IP-range>` to perform a ping scan for discovering live hosts on the local network.
        

---

### **COMMANDS:**

#### **DNS Information Gathering:**

```bash
nslookup example.com
dig example.com
dig example.com ANY
dnsenum example.com
dnsrecon -d example.com
```

#### **Local Network Discovery:**

```bash
ifconfig
ip route
nmap -sn 192.168.1.0/24
```

---

### **OUTPUT (Sample / Expected):**

#### **DNS Reconnaissance Output:**

- `nslookup` displays:
    
    ```
    Server:  8.8.8.8
    Address: 8.8.8.8#53
    Name:    example.com
    Address: 93.184.216.34
    ```
    
- `dig example.com ANY` may show:
    
    ```
    example.com.   3600  IN  A      93.184.216.34
    example.com.   3600  IN  NS     a.iana-servers.net.
    example.com.   3600  IN  MX     mail.example.com.
    ```
    
- `dnsenum` / `dnsrecon` results display subdomains, mail servers, and zone transfer attempts.
    

#### **Local Network Discovery Output:**

- `ifconfig` shows interface (e.g., `eth0`) details, IP, and MAC.
    
- `ip route` shows default gateway.
    
- `nmap -sn` results:
    
    ```
    Starting Nmap 7.93 ( https://nmap.org )
    Nmap scan report for 192.168.1.1
    Host is up (0.0040s latency).
    Nmap scan report for 192.168.1.10
    Host is up (0.0030s latency).
    ```
    

---

### **RESULT:**

DNS reconnaissance successfully gathered the DNS records, subdomains, and mail servers of the target domain.  
Local network discovery identified the system’s network configuration and detected active hosts on the local subnet.  
Hence, the reconnaissance and discovery phase was completed successfully.

