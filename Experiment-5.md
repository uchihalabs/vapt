### AIM

To demonstrate offline password cracking of Linux user hashes from the `/etc/shadow` file using **John the Ripper** and a wordlist, in an authorized lab environment, and to show typical workflows and defenses.

---

### PROCEDURE (step-by-step)

1. **Gain appropriate privileges and copy the shadow file to a working directory**
    
    ```bash
    cd /etc
    sudo cp shadow /home/kali
    sudo cp passwd /home/kali    # optional but recommended for unshadow
    sudo chown $(whoami):$(whoami) /home/kali/shadow /home/kali/passwd
    cd ~
    ls -l shadow passwd
    ```
    
2. **(Recommended) Create an `unshadow` file**  
    John works best when you combine `/etc/passwd` and `/etc/shadow` into a single file using `unshadow`:
    
    ```bash
    # combine passwd + shadow into a john-readable file
    unshadow passwd shadow > mypasswd_unshadowed.txt
    ls -l mypasswd_unshadowed.txt
    ```
    
    _If you only have `shadow`, John can still try to detect formats, but `unshadow` is the usual safe workflow._
    
3. **Run John the Ripper with a wordlist**
    
    ```bash
    # Basic usage (auto-detect format)
    sudo john --wordlist=/usr/share/wordlists/john.lst mypasswd_unshadowed.txt
    
    # If you know the hash format (common modern Linux: sha512crypt)
    sudo john --format=sha512crypt --wordlist=/usr/share/wordlists/john.lst mypasswd_unshadowed.txt
    ```
    
4. **Monitor progress and view cracked passwords**
    
    ```bash
    # Show current cracked passwords
    sudo john --show mypasswd_unshadowed.txt
    
    # To resume an interrupted crack
    sudo john --restore
    ```
    
5. **Cleanup**
    
    ```bash
    rm ~/shadow ~/passwd ~/mypasswd_unshadowed.txt
    shred -u ~/shadow ~/passwd        # secure deletion in lab if required
    ```
    

---

### COMMANDS (summary)

```bash
# copy files (requires sudo)
cd /etc
sudo cp shadow /home/kali
sudo cp passwd /home/kali
sudo chown $(whoami):$(whoami) /home/kali/shadow /home/kali/passwd
cd ~

# create john input
unshadow passwd shadow > mypasswd_unshadowed.txt

# run john (auto-detect)
sudo john --wordlist=/usr/share/wordlists/john.lst mypasswd_unshadowed.txt

# or specify format explicitly (modern linux often uses sha512crypt)
sudo john --format=sha512crypt --wordlist=/usr/share/wordlists/john.lst mypasswd_unshadowed.txt

# show cracked results
sudo john --show mypasswd_unshadowed.txt

# cleanup
rm ~/shadow ~/passwd ~/mypasswd_unshadowed.txt
shred -u ~/shadow ~/passwd
```

---

### OUTPUT (sample / expected)

**John runtime output (example)**

```
Using default input encoding: UTF-8
Loaded 3 password hashes with 3 different salts (sha512crypt, crypt(3) $6$ [SHA512 256/256 AVX-512])
Cost 1 (iteration count) is 5000 for all loaded hashes
Press 'q' or Ctrl-C to quit, almost any other key for status
guessed: password123      (user1)
123456                  (user2)
1g 0:00:05:12 DONE (2025-11-03 19:10) 0.003123g/s 5000p/s ...
Use the --show option to display all of the cracked passwords reliably
```

**Show cracked results**

```
$ sudo john --show mypasswd_unshadowed.txt
user1:password123
user2:123456
2 password hashes cracked, 1 left
```

**Notes on formats:** Modern distributions use `SHA-512`-based hashes (`$6$...`), not the old DES `crypt`. John usually auto-detects; use `--format=sha512crypt` if detection fails or to optimize cracking.

---

### RESULT 

- The `/etc/shadow` hashes were successfully copied (in the lab) and combined with `/etc/passwd` using `unshadow`.
    
- John the Ripper ran against the combined file and cracked weak passwords from the provided wordlist (example: `password123`, `123456`).
    
- Effectiveness depends on the wordlist quality, hashing algorithm, and password strength. Modern slow hashes and strong passwords significantly raise cracking cost/time.
    
