# Hack The Box — Cap

**Platform:** Hack The Box  
**Machine:** Cap  
**Difficulty:** Easy  
**OS:** Linux  
**Status:** Retired  
**Category:** Infrastructure / Penetration Testing  

## Summary

Cap is a Linux machine focused on basic network enumeration, traffic analysis, credential discovery, SSH access, and Linux privilege escalation through capabilities.

The initial enumeration revealed several open TCP ports, including HTTP and SSH. The web application exposed downloadable packet captures. After analyzing one of the `.pcap` files in Wireshark, FTP credentials were discovered. These credentials were reused for SSH access. Privilege escalation was performed by abusing a suspicious Linux capability assigned to a binary.

## Enumeration

First, I started with a basic TCP port scan using Nmap.

```bash
nmap -sC -sV <target-ip>
```

The scan showed that several TCP ports were open:

```text
21/tcp open  ftp
22/tcp open  ssh
80/tcp open  http
```

![Nmap scan](/assets/cap/11.png)

Since port `80` was open, I opened the web service in a browser.

```text
http://<target-ip>
```

The website displayed a dashboard with several sections, including network status and packet capture-related pages.

![HTTP dashboard](/assets/cap/12.png)

## Web Enumeration

The web application allowed access to different scan results by changing the `scan` parameter.

Examples:

```text
/data/1
/data/2
```

Different values returned different packet capture data.

![Scan parameter 1](/assets/cap/13.png)

![Scan parameter 2](/assets/cap/14.png)

After checking the available captures, I downloaded the `0.pcap` file for further analysis.

## Packet Capture Analysis

I opened the downloaded packet capture in Wireshark.

![Wireshark analysis](/assets/cap/15.png)

During the analysis, FTP traffic immediately looked interesting. FTP is a plaintext protocol, so credentials can often be recovered directly from captured packets.

Inside the FTP stream, I found valid credentials.


## Initial Access

Since SSH was open on port `22`, I tried to reuse the discovered FTP credentials for SSH authentication.

```bash
ssh <user>@<target-ip>
```

The login was successful.

![SSH access](/assets/cap/16.png)

After getting a shell, I searched for the user flag.

```bash
ls
cat user.txt
```


User flag obtained.

## Privilege Escalation

To look for privilege escalation vectors, I ran LinPEAS.

```bash
./linpeas.sh
```

![LinPEAS execution](/assets/cap/18.png)

LinPEAS highlighted suspicious Linux capabilities. Capabilities are a Linux mechanism that allows specific binaries to perform privileged operations without giving full root permissions.

I checked the capabilities manually:

```bash
getcap -r / 2>/dev/null
```

![Capabilities search](/assets/cap/19.png)

A binary with dangerous capabilities was found. This allowed me to abuse it and obtain elevated privileges.

![Binary exploitation](/assets/cap/20.png)

After exploiting the misconfigured capability, I obtained root access and read the root flag.

```bash
cat /root/root.txt
```

Root flag obtained.

## Why It Worked

The machine was vulnerable because sensitive credentials were exposed in a packet capture file. Since FTP transmits credentials in plaintext, they could be recovered from the traffic. The same credentials were valid for SSH, which provided initial access.

Privilege escalation was possible because a binary had a dangerous Linux capability assigned to it. This allowed the binary to perform privileged actions and ultimately led to root access.

## Tools Used

- Nmap
- Browser
- Wireshark
- SSH
- LinPEAS
- getcap

## Lessons Learned

- Always check web applications for exposed files and downloadable artifacts.
- Packet captures may contain sensitive information, especially when plaintext protocols are used.
- FTP credentials can be recovered from network traffic if encryption is not used.
- Credential reuse between services can lead to initial access.
- Linux capabilities should always be reviewed during privilege escalation.