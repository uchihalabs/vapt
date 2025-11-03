### AIM

To capture and analyze unencrypted HTTP traffic with **Wireshark** and demonstrate how sensitive data (for example, login credentials) can be intercepted in plaintext when a website uses plain HTTP. **Only perform this in an isolated, authorized lab or on an intentionally vulnerable test site.** Do **not** eavesdrop on real third-party sites.

---

### ETHICS / SAFETY

- Perform this **only** on lab hosts you control or explicitly authorized test sites (DVWA, intentionally vulnerable lab VMs, or a local webapp).
    
- Never intercept traffic from services or users without informed consent.
    
- After the demo, securely delete capture files if they contain real credentials.
    

---

### PROCEDURE / ALGORITHM (step-by-step)

1. **Start Wireshark**
    
    - Open Wireshark and choose the active network interface (e.g., `eth0`, `wlan0`).
        
2. **(Optional) Apply a capture or display filter**
    
    - Capture-only HTTP traffic: use a **display** filter after capture or a capture filter `tcp port 80` to reduce captured volume (capture filters are set before capture).
        
    - Common capture filter (set in Capture → Options):
        
        ```
        tcp port 80
        ```
        
    - Or begin capture without filters and use display filters later:
        
        ```
        http
        ```
        
    
    > Note: `http` is a **display** filter (filters what you _see_ after capture). Capture filters use BPF syntax like `tcp port 80`.
    
3. **Begin packet capture**
    
    - Click the shark-fin (Start Capturing) on Wireshark.
        
4. **Generate HTTP traffic**
    
    - On the same host or another host on your lab network, open a browser and navigate to the vulnerable HTTP site (lab-only, e.g., `http://vulnerable-lab/login` or an intentionally vulnerable demo like DVWA set to HTTP).
        
    - Perform a login using test credentials (e.g., `username=testuser`, `password=testpass`).
        
    
    _(Optional CLI alternative to generate a sample HTTP POST for demo):_
    
    ```bash
    curl -d "username=testuser&password=testpass" -X POST http://<lab-webserver>/login
    ```
    
5. **Stop the capture**
    
    - After performing the login, stop capture (red square).
        
6. **Locate the HTTP POST request**
    
    - In Wireshark’s display filter bar enter:
        
        ```
        http.request.method == "POST"
        ```
        
    - Look for packets whose Info column contains `POST /... HTTP/1.1`.
        
7. **Inspect the POST packet**
    
    - Click the POST packet; expand **Hypertext Transfer Protocol** in the middle pane.
        
    - Expand **Line-based text data** or **Form URL Encoded** sections to view the POST body.
        
    - You should see the plaintext form data similar to:
        
        ```
        username=testuser&password=testpass
        ```
        
    - If `Content-Type: application/x-www-form-urlencoded`, the body will be visible in plaintext.
        
8. **Verify captured credentials**
    
    - Confirm the presence of the submitted username/password in the packet details and in the lower hex/ASCII pane.
        
9. **Save the capture**
    
    - `File → Save As` → `http_eavesdrop_demo.pcapng`.
        
10. **End session**
    
    - Close Wireshark and, if the capture contains sensitive data, delete or securely store the `.pcapng`.
        

---

### COMMANDS / QUICK EXAMPLES

- Start a simple HTTP POST from terminal (lab-only demo):
    

```bash
curl -d "username=testuser&password=testpass" -X POST http://192.168.56.101/login
```

- Use `tshark` to capture only HTTP traffic to a file (lab machine):
    

```bash
sudo tshark -i eth0 -f "tcp port 80" -w http_demo.pcapng
# Ctrl-C to stop
```

- Filter for HTTP POST requests in Wireshark (display filter):
    

```
http.request.method == "POST"
```

- Filter for packets containing the literal string `password`:
    

```
frame contains "password"
```

---

### EXPECTED OUTPUT / EXAMPLES

**Example HTTP POST packet (in Wireshark middle pane):**

```
POST /login HTTP/1.1
Host: vulnerable-lab
User-Agent: Mozilla/5.0...
Content-Type: application/x-www-form-urlencoded
Content-Length: 29

username=testuser&password=testpass
```

### Result:
analyze unencrypted HTTP traffic with **Wireshark** and demonstrate how sensitive data (for example, login credentials) can be intercepted in plaintext when a website uses plain HTTP was successfully captured