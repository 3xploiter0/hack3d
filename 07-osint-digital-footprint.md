# OSINT & Digital Footprint Reconnaissance

## Overview

OSINT (Open Source Intelligence) is gathering publicly available information. When applied to yourself, it reveals what data leaks about you — so you can plug the holes.

---

## 1. IP & Connection Leaks

### Check what your browser exposes

Visit these sites (use Tor or a clean browser):

- https://browserleaks.com — everything: IP, WebRTC, DNS, canvas fingerprint
- https://ipleak.net — IP and DNS leak test
- https://ipinfo.io — geolocation, ISP, ASN

### WebRTC leak test

WebRTC can bypass your VPN/Tor and reveal your real IP:

```bash
# Disable WebRTC in Firefox:
# about:config → media.peerconnection.enabled → false
```

### Check for IPv6 leaks

```bash
curl -6 ifconfig.me
```

If your VPN doesn't support IPv6, disable it:

```bash
# /etc/sysctl.conf
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
```

---

## 2. DNS Reconnaissance

### Enumerate DNS records for a domain

```bash
# A, AAAA, MX, NS, TXT records
dig example.com ANY +short

# Subdomain brute-force
for sub in $(cat subdomains.txt); do
  host $sub.example.com | grep "has address"
done

# Reverse DNS lookup on an IP
dig -x 1.2.3.4 +short
```

### Passive DNS (historical records)

Use services like:
- https://securitytrails.com
- https://crt.sh (SSL certificate transparency logs)
- https://haveibeenpwned.com (check if your email was in a breach)

### Certificate Transparency logs

```bash
curl -s "https://crt.sh/?q=example.com&output=json" | jq .
```

Shows all subdomains ever issued SSL certs for a domain.

---

## 3. Email & Username Recon

### Check email breaches

```bash
curl -s "https://haveibeenpwned.com/api/v3/breachedaccount/test@example.com"
```

### Username search

Tools to check if a username exists across hundreds of platforms:

- https://whatsmyname.app
- https://sherlock-project.github.io — CLI tool

```bash
# Install Sherlock
git clone https://github.com/sherlock-project/sherlock.git
cd sherlock && pip install -r requirements.txt

# Search a username
python3 sherlock username123
```

### Email → Social media lookup

- https://epieos.com — email reverse lookup
- https://holehe.herokuapp.com — check which services an email is registered on

---

## 4. Geolocation & Physical Recon

### Extract metadata from media

```bash
# Install exiftool
sudo apt install -y libimage-exiftool-perl

# Extract ALL metadata
exiftool photo.jpg

# Check GPS coordinates
exiftool -gpslatitude -gpslongitude photo.jpg
```

### Reverse image search

- https://tineye.com
- https://images.google.com
- https://yandex.com/images (often best results)

### Check if your address/phone is leaked

- https://www.spokeo.com
- https://www.whitepages.com
- https://www.truepeoplesearch.com/optout (opt-out page)

---

## 5. Network Reconnaissance (scan your own network)

```bash
# Install nmap
sudo apt install -y nmap

# Scan your own local network
nmap -sn 192.168.1.0/24

# Scan open ports on your VPS from outside
nmap -sV -sC your-vps-ip

# Check if ports leak your service
nmap -p 51820 your-vps-ip  # WireGuard port visible?
nmap -p 80,443 your-vps-ip # HTTP leaking?
```

### Check firewall rules

```bash
sudo iptables -L -n -v  # Current rules
sudo nmap localhost      # What's open locally?
```

---

## 6. Browser Fingerprinting

### What sites see about you

- https://coveryourtracks.eff.org
- https://amiunique.org

### Check your fingerprint entropy

Every unique combination of:
- Screen resolution, color depth
- Installed fonts
- GPU renderer
- Timezone, language
- HTTP headers (User-Agent, Accept-Language)
- Canvas fingerprint (GPU-drawn image hash)

With default Chrome/Firefox, you're likely **1 in millions**. Tor Browser aims for **1 in thousands** with identical fingerprints.

---

## 7. Shodan — The Internet Device Search Engine

Search for your own IP or devices:

```bash
# CLI query
curl -s "https://api.shodan.io/shodan/host/YOUR_IP?key=API_KEY"
```

https://www.shodan.io — search for exposed services, webcams, routers, IoT. Check if any of your devices are publicly exposed.

---

## 8. Cleaning Up

| Leak type | Fix |
|---|---|
| Email in breach | Use aliases (SimpleLogin, AnonAddy), unique per service |
| Real IP exposed | VPN + Tor; never browse without one |
| EXIF in photos | Strip before uploading: `exiftool -all= photo.jpg` |
| DNS leaks | Use encrypted DNS (DNSCrypt, dnscrypt-proxy) |
| Browser fingerprint | Use Tor Browser or Brave with fingerprinting protection |
| Social media footprint | Delete unused accounts; check https://justdeleteme.xyz |
| Phone number leaked | Use burner number (Google Voice, MySudo) for non-critical |
| Physical address leaked | PO box or virtual mailbox |

---

## Tools Summary

| Tool | Purpose |
|---|---|
| `nmap` | Network/port scanning |
| `dig` / `host` | DNS enumeration |
| `exiftool` | Media metadata extraction |
| `sherlock` | Username search across platforms |
| `curl` (crt.sh) | Certificate transparency logs |
| `browserleaks.com` | IP/WebRTC/DNS leak tests |
| `haveibeenpwned.com` | Email breach check |
| `shodan.io` | Internet device search |
| `ctfr` / `subfinder` | Subdomain enumeration |

---

## Ethical Warning

These techniques should only be used against **your own infrastructure** or systems you have **explicit written permission** to test. Unauthorized scanning is illegal in most jurisdictions.
