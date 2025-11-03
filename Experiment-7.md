### AIM

Capture network traffic from a host and analyze common protocols (HTTP, TCP, ICMP, DNS) to observe protocol behavior and understand how requests/responses are formed and correlated.

### PROCEDURE (step-by-step)

1. **Start Wireshark & choose interface**
    
    - Open Wireshark and select the active network interface (e.g., `eth0`, `wlan0`, `enp0s3`).
        
    - Click the shark-fin icon (or double-click the interface) to begin capture.
        
2. **Generate traffic**
    
    - In a browser, visit `http://example.com` (creates HTTP over TCP traffic).
        
    - In a terminal / CMD, run:
        
        ```
        ping -c 4 google.com      # Linux/macOS
        ping -n 4 google.com      # Windows
        ```
        
        (Creates ICMP Echo Request/Reply)
        
    - In terminal, run:
        
        ```
        nslookup wikipedia.org    # or dig wikipedia.org
        ```
        
        (Creates DNS query/response)
        
3. **Stop capture**
    
    - Return to Wireshark and click the red square to stop capturing.
        
    - Save capture: `File → Save As → capture.pcapng`.
        
4. **Apply display filters (one at a time)**
    
    - HTTP filter:
        
        ```
        http
        ```
        
    - TCP filter:
        
        ```
        tcp
        ```
        
    - ICMP filter:
        
        ```
        icmp
        ```
        
    - DNS filter:
        
        ```
        dns
        ```
        
    - Use combined filters if needed, e.g., `http && ip.addr == 93.184.216.34`
        
5. **Inspect packets & protocol flows**
    
    - Click a packet to view the middle pane (protocol tree) and bottom pane (byte/hex view).
        
    - For TCP flows: right-click a TCP packet → **Follow → TCP Stream** to reassemble the conversation.
        
    - For HTTP: right-click an HTTP packet → **Follow → HTTP Stream** to view full request/response.
        
    - For DNS: inspect `Query` and `Answer` sections in the packet details.
        
    - For ICMP: inspect `Echo (ping) request` and `Echo (ping) reply` pairs, check `Identifier` and `Sequence number`.
        
6. **Save selected packets or export objects**
    
    - `File → Export Specified Packets` to save a subset.
        
    - `File → Export Objects → HTTP` to save fetched files (images, HTML) from capture.
        

---

### COMMANDS / QUICK CLI ALTERNATIVES

- Capture with `tshark` to file:
    
    ```bash
    sudo tshark -i eth0 -w capture.pcapng
    # stop with Ctrl-C
    ```
    
- Read capture with tshark and filter:
    
    ```bash
    tshark -r capture.pcapng -Y http
    tshark -r capture.pcapng -Y "icmp || dns"
    ```
    
- Print top talkers (by IP) with tshark:
    
    ```bash
    tshark -r capture.pcapng -q -z io,stat,0,ip.src==ip.addr
    ```
    

---

### DISPLAY FILTERS & WHAT YOU’LL SEE

- `http`  
    Shows HTTP request and response packets. Look for lines like:
    
    ```
    GET / HTTP/1.1
    Host: example.com
    HTTP/1.1 200 OK
    Content-Type: text/html; charset=UTF-8
    ```
    
    Use **Follow → HTTP Stream** to see entire exchange.
    
- `tcp`  
    Shows every TCP segment. Key fields: `Flags` (SYN, ACK, FIN, RST), `Seq`, `Ack`, `Window`. Look for TCP 3-way handshake:
    
    ```
    1) client → server: [SYN] Seq=x
    2) server → client: [SYN,ACK] Seq=y Ack=x+1
    3) client → server: [ACK] Ack=y+1
    ```
    
- `icmp`  
    Look for:
    
    ```
    Echo (ping) request id=0x1234 seq=1
    Echo (ping) reply id=0x1234 seq=1
    ```
    
    Check RTT by comparing timestamp of request and corresponding reply.
    
- `dns`  
    Shows DNS queries and responses. Example:
    
    ```
    Standard query 0x1a2b A example.com
    Standard query response 0x1a2b A 93.184.216.34
    ```
    
    Inspect Answer section to find resolved IP addresses.
    

---

### EXAMPLE INTERPRETATIONS (what to look for)

- **HTTP GET/Response**
    
    - Confirm the request line (`GET / HTTP/1.1`) and headers (`Host`, `User-Agent`, `Accept`).
        
    - Response status (200 OK, 301 Moved Permanently, 404 Not Found).
        
    - Response payload size and content-type.
        
- **TCP 3-way handshake**
    
    - Ensure SYN → SYN/ACK → ACK sequence exists before data transfer.
        
    - Inspect retransmissions (repeated SYN/ACKs) or out-of-order packets (indicate network issues).
        
- **HTTP over TLS (HTTPS)**
    
    - If you visit `https://` sites, content is encrypted; you will see `TLS`/`SSL` packets rather than readable HTTP. You can still observe TCP TLS handshake (ClientHello / ServerHello / Certificate).
        
- **ICMP ping**
    
    - Verify matching Identifier and Sequence numbers between request and reply.
        
    - Note `Time to live` (TTL) values and round-trip time (latency).
        
- **DNS**
    
    - Check whether queries used UDP or TCP (large responses fallback to TCP).
        
    - Observe caching behavior (repeat queries may not leave the client if cached locally).
        

---

### COMMON TROUBLESHOOTING / TIPS

- If capture shows no traffic: check you selected the correct interface and that you have permission (may require sudo).
    
- Use `Capture Options → Enable promiscuous mode` to see traffic not directed to your host (on some networks).
    
- On switched networks, you might only see your host’s traffic unless running on the gateway or using port mirroring.
    
- For HTTPS analysis, you can only decrypt traffic if you control the server or have the server private key / use browser SSL key logging (only for lab/demo).
    

---

### SAMPLE OUTPUT SNIPPETS (what Wireshark lists in the packet list pane)

- HTTP packet:
    
    ```
    No.  Time     Source         Destination    Protocol Length Info
    45   0.12345  192.168.1.10   93.184.216.34  HTTP     512    GET / HTTP/1.1
    ```
    
- TCP handshake:
    
    ```
    No.  Time     Source         Destination    Protocol Length Info
    10   0.00123  192.168.1.10   93.184.216.34  TCP      74     12345 → 80 [SYN] Seq=0 Win=64240 Len=0 MSS=1460
    11   0.00144  93.184.216.34  192.168.1.10   TCP      74     80 → 12345 [SYN, ACK] Seq=0 Ack=1 Win=28960 Len=0
    12   0.00155  192.168.1.10   93.184.216.34  TCP      66     12345 → 80 [ACK] Seq=1 Ack=1 Win=64384 Len=0
    ```
    
- ICMP ping:
    
    ```
    No.  Time     Source         Destination    Protocol Length Info
    20   0.50000  192.168.1.10   8.8.8.8        ICMP     98     Echo (ping) request id=0x1 seq=1
    21   0.50012  8.8.8.8        192.168.1.10   ICMP     98     Echo (ping) reply id=0x1 seq=1
    ```
    
- DNS:
    
    ```
    No.  Time     Source         Destination    Protocol Length Info
    5    0.01000  192.168.1.10   192.168.1.1    DNS      84     Standard query 0x1a2b A wikipedia.org
    6    0.01010  192.168.1.1    192.168.1.10   DNS      120    Standard query response 0x1a2b A 208.80.154.224
    ```
    

---

### RESULT / LEARNING OUTCOMES

- You will observe and correlate protocol-level behavior: how HTTP requests are transported by TCP (after the 3-way handshake), how ICMP echo works, and how DNS resolves hostnames to IPs.
    
- You’ll gain practical skills: using Wireshark filters, following streams, exporting objects, and interpreting packet fields (flags, seq/ack, TTL, response codes).
    
- Saved `.pcapng` can be used later for offline analysis, teaching, or demonstrating protocol behaviors.
    
