### **AIM:**

To demonstrate and exploit SQL Injection vulnerability in the **DVWA (Damn Vulnerable Web Application)** running on **Metasploitable2** to extract sensitive user data from the backend database using malicious SQL payloads.

---

### **PROCEDURE:**

#### **Step 1: Start the Target Machine (Metasploitable2)**

1. Launch **Metasploitable2** virtual machine in **VirtualBox**.
    
2. Log in with default credentials (`msfadmin:msfadmin`).
    
3. Run the following command to find the IP address of Metasploitable2:
    
    ```bash
    ifconfig
    ```
    
    Note the IP address (e.g., `192.168.200.232`).
    

---

#### **Step 2: Access DVWA from Kali Linux**

1. In Kali Linux, open **Firefox**.
    
2. Enter the target’s IP in the browser (e.g., `http://192.168.200.232/dvwa`).
    
3. Log in using DVWA default credentials:
    
    - Username: `admin`
        
    - Password: `password`
        
4. Go to **DVWA Security** tab and set **Security Level to Low** to make the SQL injection possible.
    

---

#### **Step 3: Testing for SQL Injection Vulnerability**

1. Go to **DVWA → SQL Injection** section.
    
2. In the input box (which normally asks for user ID), enter the following **payload**:
    
    ```
    ' OR '1'='1
    ```
    
3. Backend query interpretation:
    
    ```sql
    SELECT first_name, last_name FROM users WHERE id = '' OR '1'='1';
    ```
    
    - The condition `'1'='1'` always evaluates to **TRUE**, so the server returns **all user records** instead of a single record.
        
4. This confirms the **presence of an SQL injection vulnerability**.
    

🖼️ _Fig 6.1_ – Using `' OR '1'='1` payload causes all user records to display.  
🖼️ _Fig 6.2_ – The server returns multiple user details due to SQL logic manipulation.

---

#### **Step 4: Extracting Data Using UNION SELECT**

1. Next, try to extract sensitive data (like usernames and password hashes) using a **UNION-based SQL Injection** payload:
    
    ```
    1' UNION SELECT user, password FROM users #
    ```
    
2. Backend interpretation:
    
    ```sql
    SELECT first_name, last_name FROM users WHERE id = '1'
    UNION
    SELECT user, password FROM users;
    ```
    
    - The `UNION` operator merges results from two queries.
        
    - If the column count and types match, the database displays additional data from the second query.
        
3. This payload retrieves **usernames and password hashes** stored in the database.
    

🖼️ _Fig 6.3_ – UNION SELECT payload entered to fetch credentials.  
🖼️ _Fig 6.4_ – Usernames and password hashes retrieved successfully.

---

### **COMMANDS / PAYLOADS USED:**

|**Step**|**Command / Payload**|**Description**|
|---|---|---|
|1|`ifconfig`|Displays Metasploitable2 IP address|
|2|`http://<target_IP>/dvwa`|Access DVWA web application|
|3|`' OR '1'='1`|Basic SQL Injection payload to bypass authentication|
|4|`1' UNION SELECT user, password FROM users #`|Advanced SQL Injection payload to extract credentials|

---

### **OUTPUT:**

- After injecting `' OR '1'='1`, all user records were displayed on the page.
    
- After injecting `1' UNION SELECT user, password FROM users #`, the usernames and password hashes from the database were exposed.
    

This confirms that **DVWA (Low Security Level)** is vulnerable to **SQL Injection attacks** due to improper input sanitization.

---

### **RESULT:**

The experiment successfully demonstrated how a malicious SQL injection payload can manipulate a database query to reveal sensitive data such as usernames and password hashes.  
It highlights the importance of **input validation**, **parameterized queries**, and **proper security configurations** to prevent SQL injection vulnerabilities.
