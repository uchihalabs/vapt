### AIM

Recover weak passwords from deliberately created **sha512-crypt** hashes using **John the Ripper** and a custom wordlist in an isolated lab environment.

# PROCEDURE (steps & exact commands executed)

**Install tools (already done earlier):**

```bash
sudo apt update
sudo apt install john openssl -y
```

**1. Create three test sha512-crypt hashes and save to file**

```bash
echo "user1:$(echo -n 'Passw0rd'  | openssl passwd -6 -stdin)" > ~/lab_hashes.txt
echo "user2:$(echo -n '123456'    | openssl passwd -6 -stdin)" >> ~/lab_hashes.txt
echo "user3:$(echo -n 'secret123' | openssl passwd -6 -stdin)" >> ~/lab_hashes.txt
```

- `openssl passwd -6 -stdin` generates a SHA-512-crypt (`$6$...`) hash from stdin.
    

**2. Verify the file**

```bash
cat -n ~/lab_hashes.txt
```

**3. Create a small custom wordlist for testing**

```bash
echo -e "Passw0rd\n123456\nsecret123\npassword\nadmin" > ~/mywords.txt
```

**4. Run john using the custom wordlist**

```bash
john --format=sha512crypt --wordlist=~/mywords.txt ~/lab_hashes.txt
```

**5. Display cracked passwords**

```bash
john --show ~/lab_hashes.txt
```

---

# OUTPUT (sample / reproduced)

**`cat -n ~/lab_hashes.txt`** (abbreviated example)

```
1  user1:$6$gb.KcpbihC5FohgP$pDlGnSf9...
2  user2:$6$7X2FiGl6rhHvvaJP$pzvYn7X7...
3  user3:$6$w4h3/.37jsPj2iYg$l/pWm8Jx...
```

**`john` cracking run** (example terminal output)

```
Using default input encoding: UTF-8
Loaded 3 password hashes with 3 different salts (sha512crypt ...)
Cost 1 (iteration count) is 5000 for all loaded hashes
Will run 2 OpenMP threads
Press 'q' or Ctrl-C to abort, almost any other key for status
Warning: Only 5 candidates left, minimum 8 needed for performance.
123456           (user2)
Passw0rd         (user1)
secret123        (user3)
3g 0:00:00:00 DONE ... 60.00g/s ...
Session completed.
```

**`john --show ~/lab_hashes.txt`**

```
user1:Passw0rd
user2:123456
user3:secret123

3 password hashes cracked, 0 left
```

---

# OBSERVATIONS

- All three test hashes were cracked quickly because their plaintexts were present in the small custom wordlist.
    
- SHA-512-crypt is computationally slower than legacy DES, but weak/commonly-used passwords remain trivially crackable when present in wordlists.
    
- The effectiveness of cracking depends on (a) password strength, (b) hash algorithm and cost, and (c) the quality/size of the wordlist.
    

---

# RESULT / CONCLUSION

The exercise successfully demonstrated offline password recovery of sha512-crypt hashes using John with a custom wordlist. This highlights that even modern hash schemes cannot protect weak passwords from dictionary attacks.

