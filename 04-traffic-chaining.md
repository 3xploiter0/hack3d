# Traffic Chaining — VPN + Tor Layered Routing

## Overview

Chaining VPN and Tor creates defense in depth. If one layer fails or is compromised, the other still protects you. Two configurations are practical:

- **VPN → Tor** (VPN first, then Tor): VPN hides your real IP from the Tor entry guard. Sites see a Tor exit IP.
- **Tor → VPN** (Tor first, then VPN): ISP sees encrypted traffic only. Sites see the VPN exit IP.

Neither is universally "better." Choose based on your threat model.

---

## Warning

Chaining does not make you bulletproof. Browser fingerprinting, cookies, logins, and application-level leaks still identify you. These setups only protect network-layer IP exposure.

---

## 1. Configuration A — VPN → Tor (Tor over VPN)

Traffic path: `You → VPN Server → Tor Entry Guard → Tor Middle → Tor Exit → Internet`

**Use when**: You want to hide from your ISP AND hide your real IP from the Tor network.

### Prerequisites

- Working WireGuard VPN (see 01-foundation-privacy-wireguard-vpn.md)
- Tor daemon installed (see 02-foundation-privacy-tor.md)

### Setup Steps

```bash
# Step 1: Connect VPN FIRST
sudo wg-quick up wg0

# Step 2: Verify VPN is active — must show VPN IP, NOT your home IP
curl -s ifconfig.me

# Step 3: Restart Tor so it picks up the VPN tunnel as its outbound path
sudo systemctl restart tor

# Step 4: Wait for Tor bootstrap
sudo journalctl -u tor -f | grep -m1 "Bootstrapped 100%"
# Press Ctrl+C once you see 100%

# Step 5: Verify Tor is using VPN circuit
curl --socks5-hostname 127.0.0.1:9050 -s https://check.torproject.org/api/ip
# Should return {"IsTor": true, "IP": "<some_tor_exit_ip>"}
```

### Verify the chain

```bash
# Terminal 1: Direct connection (should be VPN IP)
curl -s ifconfig.me

# Terminal 2: Through Tor (should be Tor exit IP, DIFFERENT from VPN IP)
torsocks curl -s ifconfig.me

# Terminal 3: Confirm Tor is working
curl --socks5-hostname 127.0.0.1:9050 -s https://check.torproject.org/api/ip
```

### Route all system traffic through Tor after VPN

Create a transparent Tor proxy:

```bash
sudo tee -a /etc/tor/torrc > /dev/null <<'EOF'

# Transparent proxy
VirtualAddrNetworkIPv4 10.192.0.0/10
AutomapHostsOnResolve 1
TransPort 9040
DNSPort 5353
EOF

sudo systemctl restart tor
```

Then use iptables to redirect all traffic through Tor:

```bash
#!/bin/bash
# Redirect all outbound TCP to Tor's TransPort
# DNS to Tor's DNSPort
# Run AFTER VPN is connected

iptables -t nat -A OUTPUT -p tcp --syn -j REDIRECT --to-ports 9040
iptables -t nat -A OUTPUT -p udp --dport 53 -j REDIRECT --to-ports 5353
iptables -t nat -A OUTPUT -d 127.0.0.0/8 -j RETURN
iptables -t nat -A OUTPUT -d 10.0.0.0/8 -j RETURN
iptables -t nat -A OUTPUT -d 172.16.0.0/12 -j RETURN
iptables -t nat -A OUTPUT -d 192.168.0.0/16 -j RETURN
```

Remove the redirect:

```bash
sudo iptables -t nat -F
```

---

## 2. Configuration B — Tor → VPN (VPN over Tor)

Traffic path: `You → Tor Entry → Tor Middle → Tor Exit → VPN Server → Internet`

**Use when**: You want to access .onion sites AND reach clearnet sites that block Tor exits. Sites see your VPN IP, not a Tor exit.

### Setup

This is harder because your VPN client must connect THROUGH Tor to reach the VPN server.

```bash
# Step 1: Start Tor FIRST
sudo systemctl start tor

# Step 2: Route VPN traffic through Tor
# Method: Use proxychains to tunnel the VPN connection
sudo apt install -y proxychains4

# Step 3: Connect VPN through Tor using proxychains
sudo proxychains4 wg-quick up wg0
# This tunnels WireGuard's handshake through Tor SOCKS proxy
```

**Important**: WireGuard uses UDP. proxychains only proxies TCP. This setup requires an **OpenVPN** (TCP mode) or **Outline** VPN for full functionality.

### Alternative — Docker container approach

Run the VPN client inside a Docker container whose outbound network goes through Tor:

```bash
# 1. Start Tor SOCKS proxy on host
sudo systemctl start tor

# 2. Run a container with network via Tor
docker run -d \
  --name tor-gateway \
  --network host \
  dperson/torproxy

# 3. VPN client connects via the Tor-gateway container
# This requires custom routing within the container
```

### Verify Tor → VPN chain

```bash
curl -s ifconfig.me
# Should show VPN IP (traffic exits VPN, not a Tor exit)

curl -s https://check.torproject.org/api/ip
# Should show {"IsTor": false}
```

---

## 3. Kill-Switch for Chained Setups

A kill-switch is critical: if VPN drops, traffic must NOT leak to your real IP or bypass Tor.

### VPN → Tor kill-switch

Allow traffic ONLY to VPN server, then Tor runs on top:

```bash
#!/bin/bash
# VPN-to-Tor Kill-Switch
# Replace with your actual values
VPS_IP="1.2.3.4"
WG_PORT="51820"
PHYS_IFACE=$(ip route get "$VPS_IP" | awk '{print $5; exit}')

iptables -F
iptables -X
iptables -P INPUT DROP
iptables -P OUTPUT DROP
iptables -P FORWARD DROP

# Allow loopback (Tor runs locally and needs this)
iptables -A INPUT  -i lo -j ACCEPT
iptables -A OUTPUT -o lo -j ACCEPT

# Allow VPN tunnel
iptables -A INPUT  -i wg0 -j ACCEPT
iptables -A OUTPUT -o wg0 -j ACCEPT

# WireGuard handshake to VPS (only outbound path allowed)
iptables -A OUTPUT -o "$PHYS_IFACE" -d "$VPS_IP" -p udp --dport "$WG_PORT" -j ACCEPT
iptables -A INPUT  -i "$PHYS_IFACE" -s "$VPS_IP" -p udp --sport "$WG_PORT" -j ACCEPT

# Allow established/related (needed for Tor circuit maintenance)
iptables -A INPUT  -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

echo "[+] VPN→Tor kill-switch active"
```

### Test the kill-switch

```bash
# 1. Activate kill-switch (run script above)
# 2. Connect VPN
sudo wg-quick up wg0

# 3. Start Tor (should work through VPN)
sudo systemctl start tor
curl --socks5-hostname 127.0.0.1:9050 -s https://check.torproject.org/api/ip
# Should return Tor exit IP - kill-switch allows VPN + Tor

# 4. Drop VPN (simulate failure)
sudo wg-quick down wg0

# 5. Try any connection — MUST fail
curl -m 5 ifconfig.me
# Result: timeout or "Network is unreachable"
```

---

## 4. IPTables Kill-Switch Persistence

Save rules to survive reboots:

```bash
# Install iptables-persistent
echo iptables-persistent iptables-persistent/autosave_v4 boolean true | sudo debconf-set-selections
echo iptables-persistent iptables-persistent/autosave_v6 boolean true | sudo debconf-set-selections
sudo apt install -y iptables-persistent

# Save current rules
sudo netfilter-persistent save

# Verify rules survive
sudo iptables -L -n -v
```

---

## 5. Whonix — Purpose-Built Chaining OS

Whonix uses two VMs:
- **Whonix-Gateway**: routes ALL traffic through Tor (enforced at network level)
- **Whonix-Workstation**: isolated desktop that can only reach internet through the Gateway

This is the strongest software-level chaining. Combine with a host VPN for VPN → Tor:

```bash
# 1. Connect host VPN
sudo wg-quick up wg0

# 2. Start Whonix VMs (their outbound goes through host VPN → Tor)
# Download from: https://www.whonix.org/wiki/VirtualBox

# 3. Workstation has NO direct internet access. All leaks impossible.
```

---

## 6. Tor Bridges + VPN Chain (Maximum Circumvention)

```bash
# VPN is active
sudo wg-quick up wg0

# Get bridges from https://bridges.torproject.org/
# Add to /etc/tor/torrc:
sudo tee -a /etc/tor/torrc > /dev/null <<'EOF'
ClientTransportPlugin obfs4 exec /usr/bin/obfs4proxy
UseBridges 1
Bridge obfs4 1.2.3.4:443 AAAA... cert=BBB... iat-mode=0
EOF

# Install obfs4proxy if needed
sudo apt install -y obfs4proxy

# Restart Tor
sudo systemctl restart tor
```

ISP sees: `VPN → random server on port 443` (indistinguishable from HTTPS).

---

## Quick Reference — Which Chain When?

| Threat Model | Configuration | What ISP Sees | What Sites See |
|---|---|---|---|
| Hide browsing from ISP | VPN → Tor | Encrypted to VPN | Tor exit IP |
| Hide Tor usage from ISP | Tor → VPN (bridge) | Random HTTPS (bridge) | VPN IP |
| Hide IP from Tor network | VPN → Tor | Encrypted to VPN | Tor exit IP |
| Access .onion sites | Tor only or VPN → Tor | Depends on config | Tor exit IP |
| Bypass Tor exit blocks | Tor → VPN | Encrypted to VPN | VPN IP |

---

## Defense Notes

- VPN → Tor is the standard recommendation: your real IP never touches the Tor network.
- Chaining adds ~2-3x latency over Tor alone. Test throughput before assuming it's usable.
- Both VPN and Tor can log. Choose a no-logs VPN (Mullvad, IVPN, ProtonVPN) paid anonymously.
- Do NOT use the same identity (email, logins, cookies) in chained vs. non-chained sessions — correlation defeats the chain.
- For maximum isolation: Whonix (network-level enforcement) or Tails (amnesic, forced Tor).
- Regularly test for leaks: `curl -s ifconfig.me`, `torsocks curl -s ifconfig.me`, and `tcpdump -ni any port 53`.

---

## Legal Warning

Chaining VPN and Tor is legal. Using this for illegal activity is not. Both VPN and Tor providers may be compelled to provide logs by law enforcement with proper legal process. Always research your VPN provider's jurisdiction and logging policy before trusting them with sensitive activity.
