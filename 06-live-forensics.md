# Live Forensics — What Your OS Leaks in Real-Time

## Overview

Your OS constantly phones home and leaks data through DNS queries, NTP syncs, ICMP packets, ARP broadcasts, and background services. This is independent of what you do in the browser.

---

## 1. Monitor Live Connections

### All active connections (TCP/UDP)

```bash
# Show all active connections with process info
sudo ss -tupna

# Continuous monitoring
watch -n 1 'ss -tupna | grep ESTAB'

# Show listening services
sudo ss -tulpn
```

### Raw packet capture

```bash
# Monitor all traffic in real-time
sudo tcpdump -ni any

# Filter by port (e.g., DNS queries on port 53)
sudo tcpdump -ni any port 53

# Show HTTP requests (unencrypted only)
sudo tcpdump -ni any port 80 -A

# Save to file for later analysis
sudo tcpdump -ni any -w capture.pcap
```

### Monitor with nethogs (per-process bandwidth)

```bash
sudo apt install -y nethogs
sudo nethogs
```

---

## 2. DNS Leaks — The Biggest Privacy Hole

### Watch live DNS queries

```bash
# Bind9 query logging
sudo rndc querylog

# tcpdump DNS
sudo tcpdump -ni any port 53

# systemd-resolved monitor
sudo resolvectl monitor
```

### See exactly what your system is resolving

```bash
# Install dnstop
sudo apt install -y dnstop
sudo dnstop -i any
```

### Check if your DNS leaks outside VPN/Tor tunnel

```bash
# While connected to VPN, run:
sudo tcpdump -ni any port 53

# If any queries go to your ISP's DNS server instead of your VPN's → leak
```

### Fix DNS leaks

```bash
# Use dnscrypt-proxy (encrypted DNS)
sudo apt install -y dnscrypt-proxy
sudo systemctl enable --now dnscrypt-proxy

# Or force all DNS over Tor
echo "nameserver 127.0.0.1" | sudo tee /etc/resolv.conf
# Run Tor on port 53 (requires disabling systemd-resolved)
```

---

## 3. NTP (Network Time) Leaks

Your system syncs time via NTP, revealing your real location/IP:

```bash
# See configured NTP servers
timedatectl show-timesync

# Monitor NTP traffic
sudo tcpdump -ni any port 123

# Force NTP through Tor (add to torrc):
# DNSPort 5353
# Use Tor's SOCKS for NTP

# Or use a privacy NTP pool
sudo timedatectl set-ntp false
# Manually set time using Tor + ntpdate
```

---

## 4. ICMP & Network Discovery Leaks

### Ping / ICMP

```bash
# Monitor ICMP packets
sudo tcpdump -ni any icmp
```

Systems ping gateways, check connectivity, and do path MTU discovery — all revealing your real network.

### ARP (local network discovery)

```bash
# Watch ARP requests (reveals you're on the network)
sudo tcpdump -ni any arp
```

Every device on a local network sees your ARP requests — your MAC and IP are exposed to LAN peers even through VPN/Tor.

---

## 5. System Service Leaks

### Background services phoning home

```bash
# Ubuntu/Debian: apt update checks, popularity contest
# Check what's contacting the internet:
sudo lsof -i

# Disable popularity contest
sudo dpkg-reconfigure popularity-contest
# → select "No"

# Check for cloud/telemetry services
systemctl list-units | grep -E "(ubuntu|snap|whoopsie|apport)"
```

### Snap packages

Snap auto-updates bypass your proxy settings and phone Canonical's servers:

```bash
# See snap connections
snap connections

# Block snap traffic
sudo ufw deny out to api.snapcraft.io
```

### System telemetry (Ubuntu)

```bash
# Check whoopsie (crash reporting)
systemctl status whoopsie
sudo systemctl disable whoopsie
```

---

## 6. Check All Current System Connections

One-liner overview:

```bash
# Show all processes with network connections
for pid in $(ls /proc | grep -E '^[0-9]+$'); do
  if [ -r /proc/$pid/fd ]; then
    sockets=$(ls -l /proc/$pid/fd 2>/dev/null | grep socket | wc -l)
    if [ "$sockets" -gt 0 ]; then
      name=$(cat /proc/$pid/comm 2>/dev/null)
      echo "$pid ($name): $sockets socket(s)"
    fi
  fi
done
```

### Real-time process traffic

```bash
sudo apt install -y iftop
sudo iftop -i any
```

---

## 7. Log Files — What's Being Recorded

```bash
# System auth logs (who logged in, when)
sudo journalctl -u sshd

# All system logs related to connections
journalctl -f | grep -E "(connection|DNS|resolve|network)"

# Browser history (Firefox)
cat ~/.mozilla/firefox/*.default/places.sqlite | sqlite3

# Bash history
cat ~/.bash_history

# Last login times
last -a
```

---

## 8. Live Forensics Checklist

Run this sequence to audit a live system:

```bash
# 1. Active connections
echo "=== ACTIVE CONNECTIONS ==="
ss -tupna

# 2. DNS queries (while you browse)
echo "=== DNS MONITOR (10s) ==="
sudo timeout 10 tcpdump -ni any port 53 2>/dev/null

# 3. Listening services
echo "=== LISTENING SERVICES ==="
ss -tulpn

# 4. Background phoning home
echo "=== BACKGROUND INTERNET PROCS ==="
lsof -i

# 5. ARP table
echo "=== ARP TABLE ==="
arp -a

# 6. Routing table
echo "=== ROUTING TABLE ==="
ip route

# 7. Check if Tor/VPN is actually routing
echo "=== EXTERNAL IP ==="
curl -s ifconfig.me
```

---

## Privacy Notes

- Most distributions (Ubuntu, Windows, macOS) phone home for updates, telemetry, NTP, DNS
- Default Firefox/Chrome make pre-emptive connections (safebrowsing, auto-update, extension pings)
- Background traffic can leak your real IP even while Tor/VPN is connected
- The cleanest approach: **Tails OS** (no persistent background services, all forced through Tor)
- Second best: **custom firewall rules** that block everything except your VPN/Tor interface
