# Tor Setup for Anonymous Browsing

## Overview

Tor (The Onion Router) bounces your traffic through three encrypted relays, hiding your IP from websites and hiding which sites you visit from your ISP.

---

## Install Tor Browser (simplest)

### Linux

```bash
# Download the latest Tor Browser
wget https://www.torproject.org/dist/torbrowser/14.0/tor-browser-linux-x86_64-14.0.tar.xz

# Extract
tar -xf tor-browser-linux-x86_64-14.0.tar.xz

# Run
./tor-browser/start-tor-browser.desktop
```

Or install via package manager:

```bash
# Debian/Ubuntu
sudo apt install -y torbrowser-launcher
torbrowser-launcher
```

### macOS / Windows

Download from https://www.torproject.org/download/

---

## Install Tor System-Wide (route all apps through Tor)

### Install

```bash
# Debian/Ubuntu
sudo apt update && sudo apt install -y tor

# Fedora
sudo dnf install -y tor
```

### Configure

Edit `/etc/tor/torrc`:

```
SOCKSPort 9050
ControlPort 9051
```

### Start Tor

```bash
sudo systemctl enable --now tor
```

Verify it's running:

```bash
curl --socks5-hostname localhost:9050 https://check.torproject.org/api/ip
```

Should return `"IsTor": true`.

---

## Route specific apps through Tor

### Proxychains (route any command through Tor)

```bash
sudo apt install -y proxychains4

# Use it
proxychains4 curl ifconfig.me
proxychains4 firefox  # launches Firefox through Tor
```

### Terminal proxy

```bash
export http_proxy=socks5://127.0.0.1:9050
export https_proxy=socks5://127.0.0.1:9050
curl ifconfig.me  # goes through Tor
```

---

## Tor Bridges (if Tor is blocked by your ISP)

1. Get bridge addresses: https://bridges.torproject.org/
2. Open Tor Browser → Connection settings → "Use a bridge"
3. Paste the bridge address

---

## Security Tips

- **Don't maximize the Tor Browser window** — website can detect screen size to fingerprint you
- **Don't install browser extensions** — they can deanonymize you
- **Use HTTPS-only mode** (enabled by default in Tor Browser)
- **Don't torrent over Tor** — it bypasses Tor's anonymity
- **Don't log into personal accounts** (email, social media) while using Tor
- **Clear your browser data** between sessions (Tor Browser does this automatically)

---

## Control + Relay (advanced — run a Tor relay)

Contribute to the network and improve anonymity for everyone:

```bash
sudo apt install -y tor

# Edit /etc/tor/torrc and uncomment/add:
# ORPort 443
# ExitRelay 0
# Nickname myRelay
# ContactInfo your@email.com

sudo systemctl restart tor
```

---

## Privacy Notes

- Tor hides your IP from destination websites
- Tor hides your browsing from your ISP
- Your traffic is encrypted between relays, but the exit node can see unencrypted traffic (use HTTPS)
- Tor is slower than a VPN due to multi-hop routing
- For maximum anonymity, use Tor + Tails OS (boots from USB, leaves no traces)
