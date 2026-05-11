# WireGuard VPN Self-Hosted Setup

## Overview

Set up a personal WireGuard VPN server on a Linux VPS to tunnel all traffic and hide your home IP from websites.

## Prerequisites

- A Linux VPS (Ubuntu/Debian) with root SSH access
- Your local Linux machine
- Basic familiarity with the terminal

---

## Server Setup (run on VPS)

### 1. Install WireGuard

```bash
sudo apt update && sudo apt install -y wireguard
```

### 2. Generate keys

```bash
wg genkey | tee /etc/wireguard/server.key | wg pubkey > /etc/wireguard/server.pub
chmod 600 /etc/wireguard/server.key

wg genkey | tee /etc/wireguard/client.key | wg pubkey > /etc/wireguard/client.pub
chmod 600 /etc/wireguard/client.key
```

### 3. Create server config

```bash
sudo tee /etc/wireguard/wg0.conf <<EOF
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = $(sudo cat /etc/wireguard/server.key)

PostUp = sysctl -w net.ipv4.ip_forward=1
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT
PostUp = iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT
PostDown = iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]
PublicKey = $(sudo cat /etc/wireguard/client.pub)
AllowedIPs = 10.0.0.2/32
EOF
```

> Note: If your public network interface isn't `eth0`, replace it (check with `ip route | grep default`).

### 4. Enable IP forwarding (persistent)

```bash
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

### 5. Start WireGuard

```bash
sudo systemctl enable --now wg-quick@wg0
```

### 6. Configure firewall (allow WireGuard port)

```bash
sudo ufw allow 51820/udp
```

---

## Client Setup (run on your local Linux machine)

### 1. Install WireGuard

```bash
sudo apt update && sudo apt install -y wireguard
```

### 2. Generate client keys (if not already done locally)

```bash
wg genkey | tee /etc/wireguard/client.key | wg pubkey > /etc/wireguard/client.pub
chmod 600 /etc/wireguard/client.key
```

### 3. Create client config

Get the server's public key from the VPS:

```bash
# Run this on the VPS
sudo cat /etc/wireguard/server.pub
```

Create config on your local machine:

```bash
sudo tee /etc/wireguard/yourvps.conf <<EOF
[Interface]
Address = 10.0.0.2/24
PrivateKey = $(cat /etc/wireguard/client.key)
DNS = 1.1.1.1

[Peer]
PublicKey = <SERVER_PUB_KEY>
Endpoint = <VPS_IP_ADDRESS>:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
EOF
```

Replace `<SERVER_PUB_KEY>` and `<VPS_IP_ADDRESS>` with actual values.

### 4. Connect

```bash
sudo wg-quick up yourvps
```

### 5. Verify

```bash
curl ifconfig.me
```

Your public IP should now show your VPS IP address.

### 6. Disconnect

```bash
sudo wg-quick down yourvps
```

---

## Privacy Notes

- Your VPS provider can see all your traffic and knows you're using a VPN
- For stronger anonymity, pay for the VPS with cryptocurrency and use a provider that doesn't require personal info
- This setup hides your home IP from websites and encrypts traffic on untrusted networks (e.g., public Wi-Fi)
- WireGuard does not hide your traffic from your VPS provider — use Tor on top if you need stronger anonymity
