# Hack The Box — Facts

**Platform:** Hack The Box  
**Machine:** Facts  
**Difficulty:** Easy  
**OS:** Linux  
**Status:** Retired  
**Category:** Infrastructure / Web / Privilege Escalation  

## Summary

Facts is a Linux machine that combines web enumeration, virtual host discovery, privilege escalation inside a web application, cloud storage access, SSH key recovery, passphrase cracking, and local privilege escalation through a misconfigured `sudo` rule.

The attack path started with Nmap enumeration and web discovery. After adding the domain to `/etc/hosts`, I discovered an admin panel. A weak role-handling mechanism allowed me to escalate the web account to administrator by modifying a password change request in Burp Suite. From the admin panel, I found storage credentials and accessed a MinIO bucket. Inside the storage, I discovered a protected SSH private key. After cracking its passphrase with John the Ripper, I used it to SSH into the machine. Finally, root access was obtained by abusing a `sudo` misconfiguration involving `/usr/bin/facter`.

## Enumeration

I started with a full TCP port scan using Nmap.

```bash
nmap -p- --min-rate 5000 -T4 -oN ports.txt <target-ip>
```

The `-p-` option scans all 65535 TCP ports. The `--min-rate 5000` option increases the minimum packet sending rate, and `-T4` makes the scan faster.

![Full port scan](/assets/facts/22.png)

After identifying the open ports, I performed a more detailed scan against them.

```bash
nmap -sC -sV -oN detailed.txt -p <ports> <target-ip>
```

The `-sC` option runs default NSE scripts, while `-sV` detects service versions.

![Detailed Nmap scan](/assets/facts/23.png)

## Web Enumeration

Before opening the website, I added the discovered domain to `/etc/hosts`.

```bash
sudo nano /etc/hosts
```

Example entry:

```text
<target-ip> facts.htb
```

![Hosts file](/assets/facts/24.png)

Then I opened the website in the browser.

```text
http://facts.htb
```

![Main page](/assets/facts/25.png)

Next, I searched for subdomains and hidden locations using Gobuster.

```bash
gobuster vhost -u http://facts.htb -w <wordlist>
```

![Gobuster subdomain search](/assets/facts/26.png)

The scan revealed an interesting admin endpoint:

```text
http://facts.htb/admin/login
```

## Admin Panel Access

Opening the discovered endpoint showed a login page.

![Login page](/assets/facts/27.png)

I created a new account and logged in. After authentication, I reached the admin panel, but the dashboard did not provide much information at first.

![Admin dashboard](/assets/facts/28.png)

However, the application allowed changing the account password.

![Password change request](/assets/facts/29.png)

## Web Privilege Escalation

I intercepted the password change request using Burp Suite.

![Burp Suite request](/assets/facts/30.png)

By modifying the request body, I added an extra parameter:

```text
password[role]=admin
```

After sending the modified request, logging out, and logging back in, the account received administrator privileges.

![Admin privileges](/assets/facts/31.png)

## Access to Storage

With administrator privileges, I checked the file system settings in the web interface. There I found credentials related to object storage.

Using these credentials, I configured access to the storage service and listed the files.

![MinIO storage search](/assets/facts/32.png)

During the search, I found an SSH private key:

```text
id_ed25519
```

However, the key was protected with a passphrase.

## Cracking the SSH Key Passphrase

To crack the SSH key passphrase, I first converted the key into a format supported by John the Ripper.

```bash
ssh2john id_ed25519 > hash.txt
```

Then I used the `rockyou.txt` wordlist.

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

![John the Ripper result](/assets/facts/33.png)

After recovering the passphrase, I used the SSH key to identify and access the user account.

![Found user](/assets/facts/34.png)

## Initial Access

I connected to the machine using the recovered SSH key and passphrase.

```bash
ssh -i id_ed25519 <user>@<target-ip>
```

After logging in, I read the user flag.

```bash
cat user.txt
```

User flag obtained.

## Privilege Escalation

To check sudo permissions, I ran:

```bash
sudo -l
```

The output showed that the user could run `/usr/bin/facter` as root without a password:

```text
(ALL) NOPASSWD: /usr/bin/facter
```

This was dangerous because `facter` can load custom facts. I abused this behavior by creating a Ruby script that set the SUID bit on `/bin/bash`.

After running `facter` with sudo, the script was executed as root. Then I used the SUID-enabled Bash binary to obtain a root shell.

![Root access and root flag](/assets/facts/36.png)

Root flag obtained.

## Why It Worked

The web application incorrectly handled user-controlled parameters during the password change process. By adding the `password[role]=admin` parameter, it was possible to modify the user role and gain administrator privileges.

The administrator interface exposed storage credentials. These credentials gave access to a MinIO storage bucket containing a protected SSH private key. After cracking the key passphrase, SSH access became possible.

Privilege escalation worked because the user was allowed to run `/usr/bin/facter` as root without a password. Since `facter` supports custom facts, it was possible to execute Ruby code as root and modify `/bin/bash` permissions.

## Tools Used

- Nmap
- Gobuster
- Browser
- Burp Suite
- AWS CLI / MinIO client
- John the Ripper
- SSH
- sudo
- facter