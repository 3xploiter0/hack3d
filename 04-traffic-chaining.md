# Traffic Chaining — VPN Through Tor & Tor Through VPN

## Overview

Chaining creates defense in depth. Two common configurations:

- **Tor → VPN** (Tor first, then VPN): VPN hides Tor usage from your ISP. You appear to come from the VPN IP. Trust VPN provider.
- **VPN → Tor** (VPN first, then Tor): VPN hides your real IP from the Tor entry node. You appear to come from a Tor exit node. Trust Tor.

---

## 1. Tor → VPN (VPN over Tor)

Your traffic: `You → Tor → VPN → Internet`

**Pros:** ISP sees only encrypted VPN traffic (hides Tor usage). Sites see VPN IP.
**Cons:** VPN provider can see you're using Tor (if they log).

### Setup

```bash
# 1. Start Tor on port 9050
sudo systemctl start tor

# 2. Configure your VPN client to use Tor as a SOCKS proxy
# Most VPN clients don't support this natively.
# Instead, use a VM or Docker container:

# Option A: Run VPN inside a VM that routes through Tor
# Install QEMU/VirtualBox, set VM gateway to host's Tor proxy

# Option B: Use proxychains to force VPN through Tor
sudo apt install -y proxychains4

# Edit /etc/proxychains4.conf:
# socks4 127.0.0.1 9050

# Launch VPN client through proxychains
proxychains4 protonvpn connect
# or
proxychains4 openvpn --config /path/to/config.ovpn
```

### Verify

```bash
curl ifconfig.me
# Should show VPN IP

# Check if Tor is being used
curl https://check.torproject.org/api/ip
# Should show {"IsTor": false, "IP": "VPN_IP"}
```

---

## 2. VPN → Tor (Tor over VPN)

Your traffic: `You → VPN → Tor → Internet`

**Pros:** VPN hides your real IP from Tor entry node. Sites see Tor exit IP.
**Cons:** VPN provider knows you use Tor (sees connection to Tor nodes).

### Setup — Method A: System Tor over VPN

```bash
# 1. Connect VPN first
sudo wg-quick up yourvps   # or your VPN client

# 2. Verify VPN is active
curl ifconfig.me
# → should show VPN IP

# 3. Start Tor
sudo systemctl start tor

# 4. Route your browser/app through Tor
# Set SOCKS5 proxy to 127.0.0.1:9050 in browser/app settings
# Or use proxychains
proxychains4 firefox
```

### Setup — Method B: Isolated VM/Container

Better isolation — Tor runs in a container connected to the host via a VPN-only interface.

```bash
# 1. Connect VPN on host
sudo wg-quick up yourvps

# 2. Run Tor inside a Docker container
docker run -d \
  --name tor-proxy \
  --network host \
  dperson/torproxy

# 3. Route app through container
proxychains4 curl ifconfig.me
# → Tor exit IP
```

### Verify

```bash
curl ifconfig.me
# → Tor exit IP

curl https://check.torproject.org/api/ip
# → {"IsTor": true, "IP": "EXIT_NODE_IP"}
```

---

## 3. Traffic Fail-Safe — Kill Switch

Critical: if VPN drops while chaining, your real IP leaks. Add firewall rules:

```bash
# Allow traffic only through VPN interface (wg0)
sudo iptables -P INPUT DROP
sudo iptables -P OUTPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -A OUTPUT -o wg0 -j ACCEPT
sudo iptables -A INPUT -i wg0 -j ACCEPT

# Allow Tor (runs locally)
sudo iptables -A OUTPUT -o lo -j ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT

# Allow established connections
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Allow DNS over Tor
sudo iptables -A OUTPUT -o lo -p udp --dport 53 -j ACCEPT
```

---

## 4. Chaining Comparison

| Config | Hides Tor from ISP | Hides IP from Tor | Hides IP from sites |
|---|---|---|---|
| Tor only | No | N/A | Yes |
| VPN only | Yes (encrypted) | No | No (shows VPN IP) |
| Tor → VPN | Yes | No (VPN sees Tor) | No (shows VPN IP) |
| VPN → Tor | Yes | Yes (hides from entry node) | Yes (shows Tor exit) |

---

## 5. Bridging — Tor Bridges through VPN

Combine VPN + Tor bridges for maximum censorship circumvention:

```bash
# Get bridge addresses from https://bridges.torproject.org/
echo "Bridge 1.2.3.4:443 AAAAABBBBBCCCCDDDD..." >> /etc/tor/torrc
echo "UseBridges 1" >> /etc/tor/torrc
sudo systemctl restart tor
```

Your ISP sees: `VPN → some server on 443` (looks like HTTPS)
Even your VPN doesn't know it's a Tor bridge unless they deep-packet-inspect.

---

## 6. Tools for Chaining

### Whonix Gateway (recommended)

Whonix is a desktop OS designed for Tor chaining:

```bash
# Download Whonix Gateway + Workstation VMs
# Gateway acts as Tor proxy
# Workstation routes all traffic through Gateway
# All leaks impossible at the network level
```

https://www.whonix.org

### Anonym8

```bash
sudo apt install -y anonym8
anonym8 start  # transparent Tor proxy
anonym8 tor2vpn start  # Tor → VPN chain
```

---

## Security Notes

- **VPN → Tor** is generally preferred: your real IP never touches Tor network
- **Chaining does NOT make you bulletproof** — behavior, cookies, and logins still deanonymize you
- Each hop adds latency (expect 2-3x slower than Tor alone)
- Both VPN and Tor providers can log. Choose VPNs that don't log (Mullvad, ProtonVPN)
- For maximum anonymity: **Whonix** (isolates by design) or **Tails** (amnesic by design)
