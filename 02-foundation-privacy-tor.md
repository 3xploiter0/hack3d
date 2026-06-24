# Tor Setup — Anonymous Browsing & Routing

## Overview

Tor (The Onion Router) routes traffic through three encrypted relays, hiding your IP from websites and hiding which sites you visit from your ISP. This guide covers the Tor daemon, `torsocks`, `proxychains`, stream isolation, and bridges.

---

## Warning

Do NOT use Tor for torrenting, do NOT log into personal accounts (email, bank, social media), and do NOT install browser extensions in Tor Browser. These actions deanonymize you.

---

## 1. Install Tor Daemon (system-wide SOCKS proxy)

### Install

```bash
# Debian/Ubuntu
sudo apt update && sudo apt install -y tor

# Fedora
sudo dnf install -y tor
```

### Verify installation

```bash
tor --version
which tor
```

### Start & enable

```bash
sudo systemctl enable --now tor
sudo systemctl status tor
```

### Test the SOCKS proxy

```bash
curl --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
```

Expected output includes `"IsTor": true` and `"IP"` showing a Tor exit node address.

---

## 2. torsocks — Transparently Tor-ify Any Command

`torsocks` intercepts `connect()` calls via `LD_PRELOAD` and routes them through Tor. No application configuration needed.

### Install

```bash
sudo apt install -y torsocks
```

### Usage

```bash
# Tor-ify curl
torsocks curl -s ifconfig.me

# Tor-ify SSH
torsocks ssh user@example.onion

# Tor-ify git
torsocks git clone http://example.onion/repo.git

# Tor-ify wget
torsocks wget -qO- ifconfig.me

# Tor-ify nmap (TCP connect scan only)
torsocks nmap -sT -Pn target.onion
```

### Verify torsocks is routing through Tor

```bash
torsocks curl -s https://check.torproject.org/api/ip | python3 -m json.tool
```

### Important limitations of torsocks

- Only works with dynamically linked applications
- UDP is NOT supported (Tor is TCP-only)
- Some applications (ping, nc -u) will fail
- For UDP needs, use a VPN layered with Tor

---

## 3. proxychains — TCP Chaining Through Tor

`proxychains` forces TCP connections through a proxy. More flexible than `torsocks` — supports chaining multiple proxies.

### Install

```bash
sudo apt install -y proxychains4
```

### Configure

Verify the config points at Tor:

```bash
grep -E '^socks' /etc/proxychains4.conf
```

Default should show:
```
socks4 127.0.0.1 9050
```

If not present, add it:

```bash
echo "socks5 127.0.0.1 9050" | sudo tee -a /etc/proxychains4.conf
```

### Usage

```bash
# Tor-ify a command
proxychains4 curl -s ifconfig.me

# Tor-ify Firefox (launches browser through Tor)
proxychains4 firefox

# Tor-ify nmap
proxychains4 nmap -sT -Pn scanme.nmap.org
```

### Quiet mode (less output noise)

```bash
proxychains4 -q curl -s ifconfig.me
```

---

## 4. Stream Isolation — Different Circuits Per Destination

By default, all Tor traffic shares one circuit. Stream isolation assigns different circuits to different ports, preventing cross-site correlation.

### Configure multiple SocksPorts in `/etc/tor/torrc`

```bash
sudo tee -a /etc/tor/torrc > /dev/null <<'EOF'

## Stream Isolation Setup
# Each SocksPort gets its own circuit by default

# Port 9050 — default (all traffic shares one circuit)
SOCKSPort 9050

# Port 9052 — isolated for browsing
SOCKSPort 9052 IsolateDestAddr

# Port 9053 — isolated per destination address AND port
SOCKSPort 9053 IsolateDestAddr IsolateDestPort

# Port 9054 — isolated per client authentication
SOCKSPort 9054 IsolateClientAddr

# Control port (for arm/nyx monitoring)
ControlPort 9051
CookieAuthentication 1
EOF
```

### Reload Tor

```bash
sudo systemctl reload tor
```

### Test stream isolation

```bash
# Terminal 1 — uses port 9052 circuit
curl --socks5-hostname 127.0.0.1:9052 https://check.torproject.org/api/ip

# Terminal 2 — uses port 9053 circuit (different circuit)
curl --socks5-hostname 127.0.0.1:9053 https://check.torproject.org/api/ip
```

Both should return `"IsTor": true` but different exit node IPs (proof of separate circuits).

### Use with proxychains

Edit `/etc/proxychains4.conf` to point to a specific SocksPort:

```
socks5 127.0.0.1 9052
```

---

## 5. Tor Bridges — Circumvent Censorship

If your ISP blocks Tor, bridges hide the fact you're connecting to the Tor network.

### Get bridges

Visit https://bridges.torproject.org/options and complete the CAPTCHA. You'll receive bridge lines like:

```
Bridge obfs4 1.2.3.4:443 AAAAAAAA... cert=BBBBBB... iat-mode=0
```

### Install obfs4proxy (for obfs4 bridges)

```bash
sudo apt install -y obfs4proxy
```

### Configure bridges

```bash
sudo tee -a /etc/tor/torrc > /dev/null <<'EOF'

# Bridge configuration
ClientTransportPlugin obfs4 exec /usr/bin/obfs4proxy
UseBridges 1
Bridge obfs4 1.2.3.4:443 AAAA... cert=BBB... iat-mode=0
Bridge obfs4 5.6.7.8:8080 CCCC... cert=DDD... iat-mode=0
EOF

sudo systemctl restart tor
```

### Verify bridges are working

```bash
sudo journalctl -u tor -f | grep -E "Bootstrapped|bridge"
```

Wait for: `Bootstrapped 100% (done): Done`

---

## 6. Tor Browser — Isolated Browsing

Tor Browser is a hardened Firefox with Tor built-in, no-log disk mode, and anti-fingerprinting.

### Install via torbrowser-launcher (recommended)

```bash
sudo apt install -y torbrowser-launcher
torbrowser-launcher
```

The launcher downloads, verifies, and installs the latest Tor Browser automatically.

### Manual download (if launcher not available)

```bash
wget -qO- https://www.torproject.org/download/ | grep -oP 'tor-browser-linux-x86_64-\K[0-9.]+' | head -1
```

Download and extract:

```bash
VERSION="14.0.7"  # check current version at torproject.org/download
wget "https://www.torproject.org/dist/torbrowser/$VERSION/tor-browser-linux-x86_64-$VERSION.tar.xz"
wget "https://www.torproject.org/dist/torbrowser/$VERSION/tor-browser-linux-x86_64-$VERSION.tar.xz.asc"
gpg --keyserver hkps://keys.openpgp.org --recv-key EF6E286DDA85EA2A4BA7DE684E2C6E8793298290
gpg --verify "tor-browser-linux-x86_64-$VERSION.tar.xz.asc"
tar -xf "tor-browser-linux-x86_64-$VERSION.tar.xz"
./tor-browser/start-tor-browser.desktop
```

---

## 7. Monitor Tor Circuits

### nyx (Tor relay monitor)

```bash
sudo apt install -y nyx
sudo -u debian-tor nyx
```

Shows bandwidth, circuits, connections, and relay fingerprint.

### View current circuit from command line

```bash
curl --socks5-hostname 127.0.0.1:9050 -s https://check.torproject.org/api/ip | python3 -m json.tool
```

---

## 8. Verify Tor Is Working (Full Test)

```bash
#!/bin/bash
echo "=== Test 1: Tor daemon status ==="
systemctl is-active tor

echo "=== Test 2: SOCKS proxy reachable ==="
nc -z 127.0.0.1 9050 && echo "Port 9050 open" || echo "Port 9050 NOT open"

echo "=== Test 3: Tor circuit active ==="
curl --socks5-hostname 127.0.0.1:9050 -s https://check.torproject.org/api/ip | python3 -c "import sys,json; d=json.load(sys.stdin); print('IsTor:', d['IsTor'], '| IP:', d.get('IP','N/A'))"

echo "=== Test 4: torsocks working ==="
torsocks curl -s check.torproject.org 2>/dev/null | grep -q "Congratulations" && echo "torsocks OK" || echo "torsocks FAILED"

echo "=== Test 5: Direct connection still works (no Tor) ==="
curl -s --max-time 5 ifconfig.me && echo "Direct OK" || echo "Direct FAILED (expected if behind kill-switch)"
```

---

## Defense Notes

- Tor hides your IP from websites, but the **exit node** can see unencrypted traffic (HTTP). Always use **HTTPS**.
- Do NOT torrent over Tor — BitTorrent leaks your real IP to the swarm.
- Do NOT open documents (PDF, DOC) downloaded over Tor while online — they may phone home.
- Tor Browser is the safest option; system-wide Tor daemon requires careful configuration to avoid leaks.
- Combine Tor with a VPN for defense-in-depth: VPN → Tor hides Tor usage from ISP; Tor → VPN hides traffic from VPN provider.
- For maximum anonymity, use **Tails OS** (03-foundation-privacy-tails.md) or **Whonix**.

---

## Legal Warning

Using Tor is legal in most jurisdictions. Running a Tor exit node may draw law enforcement attention — consult a lawyer before operating one. Tor does NOT make illegal activity legal.
