# Lab 1: Replacing Insecure Telnet with SSH

**Author:** Ismael Arias Rosa
**Date:** December 31, 2026
**Type:** Guided exercise in my own isolated lab

## Summary

The practice server allowed remote administration over Telnet, a protocol that does not encrypt data. I captured a session and read the username and password in plain text. I disabled Telnet, confirmed that SSH worked as a replacement, and verified the change with a new scan.

## Environment

| Machine | Role | IP |
|---|---|---|
| Kali Linux 2026.3 | Analysis | 192.168.56.103 |
| Metasploitable2 | Vulnerable practice server | 192.168.56.101 |

Both virtual machines run in VirtualBox on a host-only network with no internet access.

**Tools:** Nmap, Wireshark, Telnet, OpenSSH

## 1. Discovery

```bash
sudo nmap -n -sV -p 23 192.168.56.101
```

**Result:** port 23 (Telnet) was `open`.

## 2. Evidence

I captured traffic in Wireshark with the filter `tcp.port == 23` while logging in over Telnet. Using *Follow TCP Stream*, I could read the username and password in plain text.

<!-- Screenshot: ![Password visible in Telnet traffic](telnet.png) -->

**Impact:** anyone able to capture traffic between the client and the server can steal the credentials. This affects confidentiality.

## 3. Remediation

First, I confirmed that SSH worked. In the port 22 capture, the algorithm negotiation is readable, but authentication is encrypted.

Then I disabled Telnet on the server:

```bash
sudo cp /etc/inetd.conf /etc/inetd.conf.bak
sudo sed -i 's/^telnet/#telnet/' /etc/inetd.conf
sudo /etc/init.d/xinetd restart
```

## 4. Verification

```bash
sudo nmap -n -sV -p 22,23 192.168.56.101
telnet 192.168.56.101
```

| Test | Before | After |
|---|---|---|
| Port 23 (Telnet) | `open` | `closed` |
| Telnet connection | Allowed | `Connection refused` |

Port 22 (SSH) remains `open` for remote administration.

<!-- Screenshot: ![Port 23 closed](verificacion.png) -->

## 5. Residual Risk and Recommendations

- **Weak passwords:** the password is the same as the username. It should be changed to a strong one and, where possible, replaced with SSH keys.
- **OpenSSH 4.7p1:** this is a very old version. The system should be upgraded to a supported release.

## What I Learned

- An open port is not a problem by itself. What matters is which service is running and how it protects data.
- Test the replacement before turning a service off.
- A fix is not complete until it has been verified.
- Nmap failed on the isolated network with a DNS resolution error. I solved it with the `-n` option.
