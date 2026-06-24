# OSINT — Digital Footprint Reconnaissance

## Overview

OSINT (Open Source Intelligence) is the collection and analysis of publicly available information. Applied to yourself, it reveals what data you leak online — email addresses, usernames, exposed services, leaked credentials, and metadata. Use this to audit your own exposure and plug the holes.

---

## Warning

Only use these techniques against your own accounts, infrastructure, or targets you have **explicit written permission** to investigate. Unauthorized scanning, scraping, or reconnaissance is illegal in most jurisdictions.

---

## 1. theHarvester — Email, Domain, and Subdomain Enumeration

theHarvester queries multiple public sources (search engines, Shodan, certificate transparency) to gather emails, names, subdomains, IPs, and URLs associated with a domain.

### Install

```bash
sudo apt update && sudo apt install -y theharvester
```

### Basic usage

```bash
# Gather emails and subdomains for a domain
theHarvester -d example.com -b google,bing,yahoo,baidu

# Include Shodan and crt.sh
theHarvester -d example.com -b google,shodan,crt

# Output to HTML report
theHarvester -d example.com -b google,bing -f report.html

# Limit results
theHarvester -d example.com -b google -l 200
```

### Common data source flags

| Flag | Source | What it finds |
|---|---|---|
| `-b google` | Google search | Emails, subdomains |
| `-b bing` | Bing search | Emails, subdomains |
| `-b crt` | crt.sh certificate transparency | All subdomains with SSL certs |
| `-b linkedin` | LinkedIn | Employee names |
| `-b shodan` | Shodan search engine | Open ports, banners |
| `-b dnsdumpster` | DNSDumpster | DNS records |

### Verify your own domain exposure

```bash
theHarvester -d yourdomain.com -b google,bing,crt,shodan
```

Review the output: unexpected subdomains, exposed internal email addresses, or services you didn't know were public.

---

## 2. Sherlock — Username Search Across 300+ Platforms

Sherlock checks whether a username exists on hundreds of social media sites, forums, and platforms.

### Install

```bash
git clone https://github.com/sherlock-project/sherlock.git
cd sherlock
pip install -r requirements.txt --break-system-packages
```

### Usage

```bash
# Search a single username
python3 sherlock --timeout 10 username123

# Search and save to CSV
python3 sherlock --timeout 10 --csv output.csv username123

# Search and output only found accounts
python3 sherlock --timeout 10 --print-found username123

# Search multiple usernames
python3 sherlock --timeout 10 username123 anotheruser456

# Use Tor proxy (Tor daemon must be running)
python3 sherlock --proxy socks5://127.0.0.1:9050 username123
```

### Output interpretation

- `[+]` with green link = account found on that platform
- `[-]` = no account found
- `[?]` = rate-limited or blocked by platform

### Clean up your footprint

For each account you no longer use, visit the platform and delete or deactivate it. Check https://justdeleteme.xyz for deletion instructions per platform.

---

## 3. Holehe — Check If an Email Is Registered on Services

Holehe determines whether an email address has accounts on various online services (without needing the password).

### Install

```bash
pip install holehe --break-system-packages
```

### Usage

```bash
# Check a single email
holehe user@example.com

# Check with Tor proxy
holehe --tor user@example.com

# Output only registered services
holehe user@example.com --only-used
```

### What holehe reveals

Each service response indicates:
- `[+]` = email is registered on this service
- `[-]` = email is NOT registered
- `[x]` = rate-limited or service blocked the check

Common findings: email registered on adult sites, old forums, shopping platforms you forgot about — all linkable to your identity.

---

## 4. Email Breach Check (Have I Been Pwned)

### Check if an email was in a known data breach

```bash
curl -s "https://haveibeenpwned.com/api/v3/breachedaccount/user@example.com" \
  -H "hibp-api-key: YOUR_API_KEY" | python3 -m json.tool
```

Note: the v3 API requires a key (free at https://haveibeenpwned.com/API/Key). Alternative:

```bash
# Browser-based check (manual)
firefox "https://haveibeenpwned.com/account/user@example.com"
```

### Check if a password has been leaked

```bash
# HIBP k-anonymity password check (doesn't send the full password)
HASH=$(echo -n "yourpassword" | sha1sum | awk '{print toupper($1)}')
PREFIX=${HASH:0:5}
curl -s "https://api.pwnedpasswords.com/range/$PREFIX" | grep -i "${HASH:5}"
# If found: this password appears in breach databases
```

---

## 5. ExifTool — Metadata Extraction

Images, PDFs, and office documents often contain GPS coordinates, camera model, timestamps, and authorship info.

### Install

```bash
sudo apt install -y libimage-exiftool-perl
```

### Extract all metadata from a file

```bash
exiftool photo.jpg
exiftool document.pdf
exiftool recording.wav
```

### Extract GPS coordinates

```bash
exiftool -gpslatitude -gpslongitude -gpsaltitude photo.jpg
```

### Strip ALL metadata (anonymize a file)

```bash
exiftool -all= -overwrite_original photo.jpg
```

### Strip everything EXCEPT orientation tag (preserve rotation)

```bash
exiftool -all= --exif:orientation -overwrite_original photo.jpg
```

### Batch-strip metadata from every image in a directory

```bash
exiftool -all= -overwrite_original -r ~/Pictures/
```

---

## 6. DNS Reconnaissance

### All DNS records for a domain

```bash
dig example.com ANY +short
```

### Specific record types

```bash
dig example.com A +short       # IPv4
dig example.com AAAA +short    # IPv6
dig example.com MX +short      # Mail servers
dig example.com NS +short      # Nameservers
dig example.com TXT +short     # SPF, DKIM, verification tokens
dig example.com CNAME +short   # Aliases
dig example.com SOA +short     # Zone authority
```

### Reverse DNS (IP to hostname)

```bash
dig -x 1.2.3.4 +short
```

### Zone transfer attempt (misconfiguration test)

```bash
dig @ns1.example.com example.com AXFR
```

### Certificate Transparency log subdomain enumeration

```bash
curl -s "https://crt.sh/?q=%25.example.com&output=json" | python3 -c "
import sys,json
data = json.load(sys.stdin)
names = set()
for entry in data:
    n = entry.get('name_value','')
    for name in n.split('\n'):
        names.add(name.strip())
for name in sorted(names):
    print(name)
"
```

This reveals EVERY subdomain that ever had an SSL certificate issued — including internal, staging, and forgotten subdomains.

---

## 7. Network Scanning (self-audit)

### Install nmap

```bash
sudo apt install -y nmap
```

### Scan your own public IP

```bash
nmap -sV -sC -p- your-public-ip
```

### Scan your local network

```bash
nmap -sn 192.168.1.0/24
```

### Scan specific ports

```bash
nmap -sV -p 22,80,443,51820 your-public-ip
```

### Check if your VPN port is visible

```bash
nmap -sU -p 51820 your-vps-ip
# Open = visible to world, Filtered = firewall is working
```

### Check Shodan for your IP

```bash
curl -s "https://internetdb.shodan.io/YOUR_IP" | python3 -m json.tool
```

Shows open ports, CVEs, hostnames, and tags without needing an API key.

---

## 8. Browser Fingerprinting Audit

### Check what your browser exposes

Visit these sites (preferably from different browsers):

- https://coveryourtracks.eff.org — EFF's fingerprint test (checks uniqueness)
- https://browserleaks.com — full leak suite (IP, WebRTC, DNS, canvas, fonts)
- https://amiunique.org — fingerprint entropy analysis
- https://ipleak.net — WebRTC leak test

### What constitutes your fingerprint

- User-Agent string (browser, OS, version)
- Screen resolution, color depth
- Installed fonts (hundreds of unique font lists)
- WebGL / Canvas fingerprint (GPU-drawn image hash)
- AudioContext fingerprint
- Timezone, language, keyboard layout
- HTTP headers (Accept-Language, Accept-Encoding)

With default Chrome or Firefox, you are likely **1 in millions**. Tor Browser standardizes all these to make every user look identical.

### WebRTC leak fix (Firefox)

```bash
# Non-GUI approach: edit prefs.js
PROFILE=$(find ~/.mozilla/firefox -maxdepth 2 -name "*.default*" -type d | head -1)
echo 'user_pref("media.peerconnection.enabled", false);' >> "$PROFILE/prefs.js"
```

---

## 9. Cleanup Checklist

| Leak Type | Tool / Action |
|---|---|
| Email in breach | Use unique email aliases per service (SimpleLogin, AnonAddy) |
| Username across platforms | Delete unused accounts; use different usernames per service |
| EXIF in uploaded files | `exiftool -all= -overwrite_original file.jpg` |
| DNS queries to ISP | Use encrypted DNS (dnscrypt-proxy) or tunnel through VPN |
| Browser fingerprint | Tor Browser or Brave with fingerprint protection |
| WebRTC IP leak | Disable WebRTC (`media.peerconnection.enabled = false`) |
| IPv6 leak | Disable IPv6 if VPN doesn't support it |
| Physical address in whois | Use domain privacy / WHOIS protection |
| Phone number leaked | Use VOIP/burner numbers for non-critical accounts |

---

## Tool Summary

| Tool | Purpose | Install |
|---|---|---|
| `theHarvester` | Email/subdomain enumeration | `apt install theharvester` |
| `sherlock` | Username search (300+ sites) | `git clone` + `pip install` |
| `holehe` | Email-to-service mapping | `pip install holehe` |
| `exiftool` | Metadata extraction and stripping | `apt install libimage-exiftool-perl` |
| `nmap` | Network/port scanning | `apt install nmap` |
| `dig` | DNS record enumeration | `apt install dnsutils` |
| `curl` + crt.sh | Certificate transparency enumeration | Already installed |

---

## Defense Notes

- Audit yourself before someone else does. Run theHarvester and Sherlock on your own info monthly.
- Every online account creates a data breadcrumb. Assume everything you post publicly is permanent and searchable.
- Use different usernames across platforms to prevent cross-site correlation.
- Use unique email aliases (SimpleLogin, AnonAddy, or `+` tags) to identify who sells your data.
- Strip EXIF from every photo before uploading anywhere.
- Register your domain with WHOIS privacy to hide your name and address.
- Check https://haveibeenpwned.com regularly — set up domain monitoring if you own a domain.

---

## Legal Warning

These tools query publicly available information. Using them against your own accounts and systems is legal. Using them against third parties without consent may violate CFAA (US), Computer Misuse Act (UK), or equivalent laws in your jurisdiction. Scanning services you don't own is illegal in most countries. Always obtain explicit written authorization before testing any system you do not own.
