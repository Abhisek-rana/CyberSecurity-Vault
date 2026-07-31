
#  Users, Groups, & Core System Files 🧑‍💻🔐

In Linux, security is built entirely around **Users** and **Groups**. Every file, process, and program is owned by someone. As a penetration tester, your ultimate goal is usually to go from a standard user (UID 1000) to the superuser `root` (UID 0).

---

## 1. Where Does Linux Store User Data?

Linux doesn't use a magical database for users; everything is stored in plain text files. 

### A. `/etc/passwd` (The User Roster)
This file contains information about every user on the system. **It is readable by everyone**, which makes it a goldmine for enumeration.

* **View it:** `cat /etc/passwd`
* **Format Breakdown:** Let's look at a standard line:
  `root:x:0:0:root:/root:/bin/bash`
  1. `root`: Username.
  2. `x`: Password placeholder (The 'x' means the actual password hash is hidden in `/etc/shadow`).
  3. `0`: User ID (UID). `0` always means root. Standard users usually start at `1000`.
  4. `0`: Group ID (GID).
  5. `root`: Description/Comment (Usually full name).
  6. `/root`: The user's home directory.
  7. `/bin/bash`: The default shell. (If this is `/bin/false` or `/usr/sbin/nologin`, the user cannot log in to a terminal).

### B. `/etc/shadow` (The Password Vault)
This file contains the actual hashed passwords of the users. **It is only readable by the `root` user.**

* **Format Breakdown:** 
  `user:$6$xyz123$abc...:18000:0:99999:7:::`
  1. `user`: Username.
  2. `$6$...`: The hashed password. The `$6$` indicates it is a SHA-512 hash (`$1$` is MD5). If this field has a `*` or `!`, the account is locked.
* **VAPT Tip:** If you manage to read `/etc/shadow` as a normal user (due to bad permissions), you can copy the hashes and crack them offline using tools like `John the Ripper` or `Hashcat`.

### C. `/etc/group` (The Group Roster)
Stores all group information and shows which users belong to which groups.
* **View it:** `cat /etc/group`

---

## 2. User & Group Management (The Admin Commands)

When you want to create persistence (a backdoor account) or just understand how admins manage the system, you need these commands.

### Creating & Deleting Users
* **`useradd` vs `adduser`:**
  * `useradd <name>`: The low-level, silent command. It creates the user but doesn't set up a home directory or prompt for a password by default.
  * `adduser <name>`: The high-level, interactive command (Debian/Ubuntu). It asks for a password, creates the `/home/user` folder, and sets everything up perfectly.
* **`userdel`:**
  * `userdel <name>`: Deletes the user.
  * `userdel -r <name>`: Deletes the user AND their home directory.

### Managing Groups
* **`groupadd <name>`:** Creates a new group.
* **`groupdel <name>`:** Deletes a group.

### Modifying Users (`usermod`)
This is crucial. You use `usermod` to change user properties, most importantly, adding them to groups.
* **Add user to a group:** `usermod -aG <group> <user>`
  * `-a` (Append): Crucial! If you don't use `-a`, the user is removed from all their current groups and only added to the new one.
  * `-G` (Group): Specifies the group name (e.g., `sudo`, `docker`).
* **VAPT Tip:** If you compromise an account and want root access, try to add your user to the `sudo` or `wheel` group using `usermod -aG sudo hacker`.

---

## 3. Ownership (`chown` and `chgrp`)

Every file has an **Owner** and a **Group**. You can change who owns a file.

* **`chown` (Change Owner):**
  * `chown <user> <file>`: Makes the user the owner of the file.
  * `chown <user>:<group> <file>`: Changes both the owner and the group at the same time. (e.g., `chown root:www-data web_config.php`).
  * `chown -R <user> <folder>`: The `-R` (Recursive) flag changes the owner for the folder and *everything* inside it.

* **`chgrp` (Change Group):**
  * `chgrp <group> <file>`: Changes only the group ownership of a file.

---

## 4. The `/etc/hosts` File (Local DNS)

The `/etc/hosts` file acts as a local DNS (Domain Name System) resolver. Before your computer asks the internet (like Google's `8.8.8.8`) where `www.example.com` is, it checks the `/etc/hosts` file first.

* **View it:** `cat /etc/hosts`
* **Format:** `<IP_Address>    <Hostname>`
  ```text
  127.0.0.1       localhost
  10.10.10.25     corp.internal
  ```

### 🎯 Why is `/etc/hosts` critical for Pentesters (Pro Concept)?

When playing CTFs (like HackTheBox or TryHackMe) or doing real-world pentesting, you will often find web servers that use **Virtual Routing (VHosts)**.

A single IP address (e.g., `10.10.10.50`) might host three different websites:

1. `site.com`
    
2. `admin.site.com`
    
3. `dev.site.com`
    

If you just type `http://10.10.10.50` into your browser, the server doesn't know which of the three websites you want, so it gives you a default error page.

**The Fix:** You must edit your Kali Linux `/etc/hosts` file and map the IP to the domain names.

Bash

```
# Add this line to your /etc/hosts using nano or echo
echo "10.10.10.50   site.com admin.site.com dev.site.com" | sudo tee -a /etc/hosts
```

Now, when you type `admin.site.com` in your browser, your computer routes it exactly to `10.10.10.50`, and the target server reads the hostname and serves you the hidden Admin panel !

## 5. Pro-Tip: The `/etc/sudoers` File

While `/etc/passwd` dictates who exists, `/etc/sudoers` dictates **who is allowed to run commands as root**.

- Never edit this file with `nano` directly. Always use the command `sudo visudo`. It checks for syntax errors before saving. If you break this file by typing a typo, you can permanently lock yourself out of root access!
 