# Cybersecurity Knowledge Base — 51 Labs

A comprehensive, structured collection of cybersecurity labs covering the entire security landscape. Each numbered file is a self-contained lab with practical commands, code, and explanations.

**⚠️ WARNING: All labs are for educational purposes only. Only test against your own systems, devices, and authorized targets. Unauthorized access is illegal.**

---

## Structure — Learning Path

The 51 files are numbered sequentially by topic area. Start from 01 and work through:

### Phase 1: Foundation & Privacy (01-09)
| # | Lab | Description |
|---|---|---|
| 01 | WireGuard VPN | Set up your own VPN server on a VPS |
| 02 | Tor Setup | Anonymous browsing with Tor |
| 03 | Tails OS | Privacy-focused OS that leaves no trace |
| 04 | Traffic Chaining | Route through VPN → Tor / Tor → VPN |
| 05 | Containerization | Isolate apps with Firejail, Docker, VMs |
| 06 | Live Forensics | Monitor what your OS leaks in real-time |
| 07 | OSINT | Discover your own digital footprint |
| 08 | Steganography | Hide data in images, audio, video, text |
| 09 | Cryptography | Hash cracking, length extension, padding oracle, ECB |

### Phase 2: Network Attacks (10-18)
| # | Lab | Description |
|---|---|---|
| 10 | Network Sniffing | Capture and analyze your own traffic |
| 11 | ARP Poisoning | MITM + credential harvesting pipeline |
| 12 | Password Spraying | Hydra, Medusa, Crowbar, wordlist generation |
| 13 | Reverse Shells | Bind shells, reverse shells, encrypted shells |
| 14 | DNS Tunneling | Exfiltrate data over DNS queries |
| 15 | MAC Spoofing | Wi-Fi tracking defense, probe requests |
| 16 | Wireless Attacks | WPA2 cracking, evil twin, deauth |
| 17 | Bluetooth Recon | Scan, enumerate, fingerprint devices |
| 18 | VoIP Hacking | SIP scanning, extension brute force, call interception |

### Phase 3: Web, API & Mobile (19-26)
| # | Lab | Description |
|---|---|---|
| 19 | Full Pentest Methodology | Complete workflow: recon → exploit → report |
| 20 | Web Shell Persistence | Stealth shells, backdoors, log poisoning |
| 21 | API Hacking | IDOR, GraphQL, JWT attacks, rate limiting |
| 22 | Remote Shell Phone | ADB, Wireless ADB, reverse shell, SSH |
| 23 | MITM Phone Traffic | Intercept all phone traffic through your laptop |
| 24 | SMS Spoofing | Email-to-SMS, GSM modem, SS7 concepts |
| 25 | Mobile App Pentesting | APK decompilation, SSL bypass, Frida |
| 26 | Social Engineering | Phishing, SET, EvilGinx, Gophish, USB drops |

### Phase 4: Post-Exploitation (27-33)
| # | Lab | Description |
|---|---|---|
| 27 | Linux Priv Esc | SUID, sudo, cron, kernel exploits, capabilities |
| 28 | Windows AD | Kerberoasting, Pass-the-Hash, Golden Ticket |
| 29 | Container Escape | Privileged containers, docker socket, K8s |
| 30 | Hypervisor Escape | VMware, QEMU, Hyper-V, Xen breakout |
| 31 | C2 Frameworks | Sliver, Havoc, Cobalt Strike concepts |
| 32 | Botnet Simulation | C2 server, bot agents, admin panel |
| 33 | AV/EDR Evasion | Shellcode encryption, AMSI bypass, syscalls |

### Phase 5: Cloud (34-36)
| # | Lab | Description |
|---|---|---|
| 34 | AWS Hacking | S3 enum, IAM escalation, metadata service |
| 35 | Azure Hacking | Entra ID, Key Vault, Managed Identity |
| 36 | GCP Hacking | Cloud Storage, IAM, Compute Engine |

### Phase 6: Specialized Domains (37-41)
| # | Lab | Description |
|---|---|---|
| 37 | IoT Firmware | Extract, analyze, modify firmware |
| 38 | Car Hacking | CAN bus injection, UDS, replay attacks |
| 39 | SCADA/ICS | Modbus, PLC manipulation, industrial protocols |
| 40 | Drone Hacking | MAVLink hijacking, GPS spoofing, deauth |
| 41 | WebAssembly & Electron | ASAR extraction, IPC abuse, WASM reversing |

### Phase 7: Application Security (42-46)
| # | Lab | Description |
|---|---|---|
| 42 | Buffer Overflow | Ret2win, ret2libc, ROP chains, shellcode |
| 43 | Reverse Engineering | PE/ELF analysis, unpacking, dynamic analysis |
| 44 | Ransomware Simulation | File encryptor/decryptor, C2 key exchange |
| 45 | Supply Chain Attacks | Typosquatting, dependency confusion |
| 46 | Hardware Side-Channel | Timing attacks, power analysis, Rowhammer |

### Phase 8: Hardware, Physical & Advanced (47-51)
| # | Lab | Description |
|---|---|---|
| 47 | Physical Security | RFID cloning, lock picking, bypass techniques |
| 48 | USB HID Attacks | Rubber Ducky, Arduino HID, payload injection |
| 49 | Blockchain Hacking | Reentrancy, flash loans, oracle manipulation |
| 50 | ML/AI Security | Adversarial examples, prompt injection |
| 51 | Log Analysis & SIEM | Detect attacks, Sigma rules, ELK stack |

---

## Getting Started

1. **Set up a lab environment**: Virtual machines, Docker containers, or disposable VPS
2. **Start with 01-03**: Build your foundation (VPN/Tor/Tails)
3. **Progress through the phases**: Each builds on previous concepts
4. **Only target your own systems**: Use local VMs, test accounts, and disposable environments

### Recommended Lab Targets

- Metasploitable 2 (easy, full-stack vulnerable VM)
- DVWA / Juice Shop (web application practice)
- HackTheBox / TryHackMe (guided pentesting)
- CloudGoat / Flaws.cloud (AWS practice)
- Your own VMs and containers

---

## Tooling

Most labs use built-in Linux tools or `apt`-installable packages. Key tools:

- **Network**: `nmap`, `tcpdump`, `wireshark`, `bettercap`
- **Web**: `curl`, `gobuster`, `ffuf`, `sqlmap`, `burpsuite`
- **Exploitation**: `metasploit`, `hydra`, `john`, `hashcat`
- **Mobile**: `adb`, `apktool`, `jadx`, `frida`
- **Cloud**: `aws-cli`, `az-cli`, `gcloud`, `gsutil`
- **Specialized**: `binwalk`, `candump`, `slither`, `pymavlink`

---

## Legal Disclaimer

This repository is for **educational purposes only**. The techniques and tools described should only be used:

- On your own systems and devices
- On systems you have explicit written permission to test
- In controlled lab environments

Unauthorized access to computer systems is illegal under the Computer Fraud and Abuse Act (CFAA) in the US and similar laws worldwide. The author is not responsible for misuse of this information.
