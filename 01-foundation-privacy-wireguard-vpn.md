# WireGuard VPN Self-Hosted Setup

## Overview

Deploy a personal WireGuard VPN server on a Linux VPS. All client traffic tunnels through the VPS, hiding your home IP from destination websites. WireGuard is fast, modern, and runs in the kernel.

---

## Prerequisites

- A Linux VPS (Ubuntu 22.04/24.04 or Debian 12) with root SSH access
- Your local Linux machine (client)
- A public IP on the VPS

---

## Server Setup (run on VPS)

### 1. Install WireGuard

```bash
sudo apt update && sudo apt install -y wireguard wireguard-tools
```

### 2. Generate keys with restricted permissions

```bash
umask 077
wg genkey | tee /etc/wireguard/server.key | wg pubkey > /etc/wireguard/server.pub
wg genkey | tee /etc/wireguard/client.key | wg pubkey > /etc/wireguard/client.pub
```

### 3. Determine the public network interface

```bash
ip route get 1.1.1.1 | awk '{print $5; exit}'
```

Save the output — this is your public interface (e.g., `eth0`, `ens3`). Replace `$IFACE` below with the actual value.

### 4. Create server config

```bash
IFACE=$(ip route get 1.1.1.1 | awk '{print $5; exit}')

sudo tee /etc/wireguard/wg0.conf > /dev/null <<EOF
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = $(cat /etc/wireguard/server.key)

PostUp   = sysctl -w net.ipv4.ip_forward=1
PostUp   = iptables -A FORWARD -i wg0 -j ACCEPT
PostUp   = iptables -t nat -A POSTROUTING -o $IFACE -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT
PostDown = iptables -t nat -D POSTROUTING -o $IFACE -j MASQUERADE

[Peer]
PublicKey  = $(cat /etc/wireguard/client.pub)
AllowedIPs = 10.0.0.2/32
EOF
```

### 5. Enable IP forwarding persistently

```bash
echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.d/99-wireguard.conf
sudo sysctl --system
```

### 6. Start WireGuard

```bash
sudo systemctl enable --now wg-quick@wg0
```

### 7. Open the WireGuard port

```bash
sudo ufw allow 51820/udp comment 'WireGuard'
sudo ufw --force enable
```

If using iptables directly instead of ufw:

```bash
sudo iptables -A INPUT -p udp --dport 51820 -j ACCEPT
sudo apt install -y iptables-persistent
sudo netfilter-persistent save
```

### 8. Verify server is listening

```bash
sudo ss -tulpn | grep 51820
sudo wg show
```

---

## Client Setup (run on your local machine)

### 1. Install WireGuard

```bash
sudo apt update && sudo apt install -y wireguard wireguard-tools resolvconf
```

### 2. Generate client keys

```bash
umask 077
wg genkey | tee /etc/wireguard/client.key | wg pubkey > /etc/wireguard/client.pub
```

### 3. Get the server public key

Run this **on the VPS**:

```bash
sudo cat /etc/wireguard/server.pub
```

### 4. Create client config

Replace `VPS_IP` with your server's public IP and `SERVER_PUBKEY` with the server's public key from step 3.

```bash
sudo tee /etc/wireguard/wg0.conf > /dev/null <<EOF
[Interface]
Address    = 10.0.0.2/24
PrivateKey = $(cat /etc/wireguard/client.key)
DNS        = 1.1.1.1, 9.9.9.9

[Peer]
PublicKey           = SERVER_PUBKEY
Endpoint            = VPS_IP:51820
AllowedIPs          = 0.0.0.0/0
PersistentKeepalive = 25
EOF
```

### 5. Connect

```bash
sudo wg-quick up wg0
```

### 6. Verify tunnel

```bash
curl -s ifconfig.me
```

Your IP should now show your VPS address.

### 7. Verify no DNS leaks

```bash
curl -s https://dnsleaktest.com/results.json | python3 -m json.tool 2>/dev/null
# All DNS servers listed should belong to Cloudflare/Quad9, not your ISP
```

### 8. Check WireGuard status

```bash
sudo wg show
# Look for: latest handshake, transfer, peer endpoint
```

### 9. Disconnect

```bash
sudo wg-quick down wg0
```

---

## Kill-Switch (iptables leak prevention)

If the VPN drops, traffic must NOT fall back to your real IP. These iptables rules enforce this.

Replace `VPS_IP` below with your actual server IP address.

```bash
#!/bin/bash
# VPN Kill-Switch — run AFTER connecting to wg0
# Must be run as root

VPS_IP="1.2.3.4"                     # <-- CHANGE THIS
WG_PORT="51820"
PHYS_IFACE=$(ip route get "$VPS_IP" | awk '{print $5; exit}')

# Flush existing rules
iptables -F
iptables -X

# Default policy: drop everything
iptables -P INPUT   DROP
iptables -P OUTPUT  DROP
iptables -P FORWARD DROP

# Allow loopback (required for local services, DNS resolution)
iptables -A INPUT  -i lo -j ACCEPT
iptables -A OUTPUT -o lo -j ACCEPT

# Allow WireGuard tunnel traffic
iptables -A INPUT  -i wg0 -j ACCEPT
iptables -A OUTPUT -o wg0 -j ACCEPT

# Allow WireGuard handshake to the VPS (outbound UDP to VPS:51820)
iptables -A OUTPUT -o "$PHYS_IFACE" -d "$VPS_IP" -p udp --dport "$WG_PORT" -j ACCEPT
iptables -A INPUT  -i "$PHYS_IFACE" -s "$VPS_IP" -p udp --sport "$WG_PORT" -j ACCEPT

# Allow already-established connections (for return traffic during handshake)
iptables -A INPUT  -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

echo "[+] Kill-switch active — only VPN traffic allowed"
```

Save as `/usr/local/bin/vpn-killswitch.sh` and run:

```bash
sudo bash /usr/local/bin/vpn-killswitch.sh
```

### Test the kill-switch

```bash
# While kill-switch is active, drop the VPN
sudo wg-quick down wg0

# Try any outbound connection — it MUST fail
curl -m 5 ifconfig.me
# Expected: curl timeout or "Network is unreachable"
```

### Remove kill-switch (restore normal traffic)

```bash
sudo iptables -P INPUT   ACCEPT
sudo iptables -P OUTPUT  ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -F
sudo iptables -X
```

Or just reboot (iptables rules are non-persistent by default).

---

## IPv6 Leak Prevention

WireGuard tunnels only IPv4 by default. Disable IPv6 to prevent leaks:

```bash
sudo tee /etc/sysctl.d/99-disable-ipv6.conf > /dev/null <<EOF
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
EOF

sudo sysctl --system
```

Verify:

```bash
curl -6 ifconfig.me 2>/dev/null
# Should hang or fail — no IPv6 connectivity
```

---

## DNS Leak Fix

WireGuard client config sets DNS via `DNS =` line. If systemd-resolved or dhclient overrides, lock it:

```bash
sudo apt install -y resolvconf
echo "nameserver 1.1.1.1" | sudo tee /etc/resolvconf/resolv.conf.d/head
sudo resolvconf -u
```

Verify only VPN DNS is used:

```bash
sudo resolvectl status wg0
```

---

## Persistent Kill-Switch (systemd service)

```bash
sudo tee /etc/systemd/system/vpn-killswitch.service > /dev/null <<'EOF'
[Unit]
Description=VPN Kill-Switch Firewall Rules
After=wg-quick@wg0.service
Requires=wg-quick@wg0.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/bin/vpn-killswitch.sh
ExecStop=/sbin/iptables -P INPUT ACCEPT && /sbin/iptables -P OUTPUT ACCEPT && /sbin/iptables -F

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now vpn-killswitch.service
```

---

## Verification Checklist

| Check | Command | Expected |
|-------|---------|----------|
| WG interface up | `ip link show wg0` | `state UNKNOWN` (normal for WireGuard) |
| Public IP is VPS | `curl -s ifconfig.me` | Your VPS public IP |
| DNS not leaking | `curl -s https://1.1.1.1/cdn-cgi/trace \| grep ip` | VPS IP |
| WG handshake | `sudo wg show` | Shows bytes transferred, latest handshake |
| IPv6 disabled | `curl -6 ifconfig.me` | Timeout/failure |
| Kill-switch works | Drop wg0, try `curl ifconfig.me` | Connection refused / timeout |

---

## Defense Notes

- Your VPS provider sees all traffic. This is a **privacy** setup, not **anonymity**.
- For stronger privacy: pay for the VPS with Monero (cryptocurrency) and use a provider that accepts crypto without KYC.
- WireGuard uses static IPs — if your VPS IP changes, update the client `Endpoint` field.
- Combine with Tor (02-foundation-privacy-tor.md) for layered anonymity.
- The kernel keeps no WireGuard connection logs by default, but your VPS provider logs IP allocations and bandwidth.
- Regularly check for WireGuard updates: `sudo apt update && sudo apt upgrade wireguard`.

---

## Legal Warning

Using a VPN to bypass geo-restrictions may violate service terms. Using a VPN for illegal activities remains illegal — a VPN only hides your IP, not your identity from law enforcement with a warrant to your VPS provider.
