# Live Forensics — OS Leak Detection & Monitoring

## Overview

Your operating system leaks data constantly: DNS queries, NTP syncs, background service telemetry, ARP broadcasts, and connection keep-alives. This is independent of what you do in the browser. Monitoring these leaks is essential to verify your privacy setup works.

---

## 1. Active Network Connections

### View all established connections with process info

```bash
sudo ss -tupna
```
- `-t` = TCP, `-u` = UDP, `-p` = show process, `-n` = numeric (no DNS), `-a` = all states

### View listening services

```bash
sudo ss -tulpn
```
- Shows which services are listening for connections and on what ports.

### Real-time connection watch

```bash
watch -n 0.5 'sudo ss -tupna | grep -E "ESTAB|SYN"'
```

### Per-process network usage

```bash
sudo apt install -y nethogs
sudo nethogs
```
- Interactive, shows KB/s per process. Press `m` to cycle display modes.

### Per-host bandwidth

```bash
sudo apt install -y iftop
sudo iftop -i any -P
```
- `-P` shows ports. Shows bandwidth usage by remote host in real-time.

---

## 2. Raw Packet Capture

### Capture all traffic

```bash
sudo tcpdump -ni any
```

### Capture DNS only (port 53)

```bash
sudo tcpdump -ni any port 53
```

### Capture HTTP requests (unencrypted only)

```bash
sudo tcpdump -ni any 'port 80' -A
```

### Capture and save to file for analysis

```bash
sudo tcpdump -ni any -w capture.pcap -c 10000
```
- `-c 10000` stops after 10,000 packets. Analyze with Wireshark later: `wireshark capture.pcap`

### Filter by destination IP (spot connections to specific hosts)

```bash
sudo tcpdump -ni any host 1.2.3.4
```

### Detect outbound connections on non-standard ports (potential C2)

```bash
sudo tcpdump -ni any 'tcp[tcpflags] & (tcp-syn) != 0' and not port 80 and not port 443
```
- Shows SYN packets to non-HTTP ports (possible data exfiltration).

---

## 3. DNS Leak Detection (Critical)

### Monitor all DNS queries in real time

```bash
sudo tcpdump -ni any port 53
```

### Check which DNS server your system is using

```bash
resolvectl status
```

Shows DNS servers per interface. Verify they match your VPN/Tor configuration.

### DNS query monitoring with dnstop

```bash
sudo apt install -y dnstop
sudo dnstop -l 4 wg0   # Replace wg0 with your active interface
```

### Check if DNS is leaking outside VPN tunnel

```bash
# Terminal 1: Monitor DNS
sudo tcpdump -ni any port 53

# Terminal 2: Trigger a query
nslookup google.com

# If ANY query appears on your physical interface (not wg0), you have a DNS leak
```

### DNS leak fix — lock DNS to VPN

```bash
# Force resolv.conf to use VPN DNS
echo "nameserver 1.1.1.1" | sudo tee /etc/resolv.conf
sudo chattr +i /etc/resolv.conf  # Immutable — prevents overwrite by DHCP
# To undo: sudo chattr -i /etc/resolv.conf
```

---

## 4. Process-Level Connection Audit

### All processes with network connections

```bash
sudo lsof -i -P -n
```

### Filter by connection state

```bash
sudo lsof -i -P -n | grep ESTABLISHED | awk '{print $1, $3, $9}' | sort -u
```
- Shows: process name, user, and remote address for each established connection.

### List processes with the most open sockets

```bash
sudo ss -tupna | awk '{print $7}' | sort | uniq -c | sort -rn | head -20
```

### Find processes connecting to a specific IP

```bash
sudo lsof -i -P -n | grep "1.2.3.4"
```

---

## 5. Background Service Telemetry Leaks

### Check for phoning-home services (Ubuntu)

```bash
# Crash reporting
systemctl status whoopsie 2>/dev/null && echo "whoopsie is RUNNING" || echo "whoopsie not found"

# Unattended-upgrades
systemctl status unattended-upgrades 2>/dev/null

# Snap auto-refresh
snap refresh --time 2>/dev/null

# PackageKit (auto-checks updates)
systemctl status packagekit 2>/dev/null
```

### Disable telemetry

```bash
# Disable crash reporting (whoopsie)
sudo systemctl disable --now whoopsie 2>/dev/null

# Disable popularity-contest (package usage stats)
echo "popularity-contest popularity-contest/participate boolean false" | sudo debconf-set-selections
sudo dpkg-reconfigure -f noninteractive popularity-contest 2>/dev/null

# Block snap auto-refresh connections
sudo ufw deny out to api.snapcraft.io 2>/dev/null
```

### Check for hidden network activity

```bash
# Every 5 seconds, list all NEW connections
watch -n 5 'sudo cat /proc/net/tcp /proc/net/udp | awk "{print \$2}" | sort -u'
```

---

## 6. NTP (Time Sync) Leaks

NTP queries reveal your real IP and geographic region.

### Check current NTP config

```bash
timedatectl show-timesync
cat /etc/systemd/timesyncd.conf
```

### Monitor NTP traffic

```bash
sudo tcpdump -ni any port 123
```

### Disable automatic NTP

```bash
sudo timedatectl set-ntp false
sudo systemctl disable --now systemd-timesyncd 2>/dev/null
```

### Manual time set (no network leak)

```bash
sudo date -s "2026-06-24 14:30:00"
sudo hwclock --systohc
```

---

## 7. ARP and ICMP Leaks

### Monitor ARP traffic (MAC address exposure to LAN)

```bash
sudo tcpdump -ni any arp
```

Every device on your local network sees your ARP requests — your MAC and IP are exposed to LAN peers even through VPN/Tor.

### View ARP table

```bash
arp -a
ip neigh show
```

### Monitor ICMP (ping, network discovery)

```bash
sudo tcpdump -ni any icmp
```

### Block ICMP (disable ping response)

```bash
echo "net.ipv4.icmp_echo_ignore_all = 1" | sudo tee -a /etc/sysctl.d/99-icmp.conf
sudo sysctl --system
```

---

## 8. Log File Inspection

### Who logged in and when

```bash
last -a -n 20
lastlog
```

### SSH authentication logs

```bash
sudo journalctl -u ssh --no-pager -n 50
```

### System logs with network-related entries

```bash
sudo journalctl -f | grep -iE "network|dns|resolve|connect|dhcp"
```

### Check bash history

```bash
history
cat ~/.bash_history
```

### Firefox browsing history (SQLite)

```bash
find ~/.mozilla/firefox -name "places.sqlite" -exec sqlite3 {} "SELECT url, datetime(last_visit_date/1000000,'unixepoch') FROM moz_places ORDER BY last_visit_date DESC LIMIT 20;" \;
```

---

## 9. Full Live Forensics Checklist

Run this script to audit your live system:

```bash
#!/bin/bash
# Live Forensics Snapshot
# Run: bash forensics-snapshot.sh

echo "==========================================="
echo " LIVE FORENSICS SNAPSHOT — $(date)"
echo "==========================================="

echo -e "\n[1] ACTIVE CONNECTIONS (ESTABLISHED)"
sudo ss -tupna state established 2>/dev/null | head -30

echo -e "\n[2] LISTENING SERVICES"
sudo ss -tulpn | head -20

echo -e "\n[3] DNS QUERIES (last 5 sec)"
sudo timeout 5 tcpdump -ni any port 53 -c 20 2>/dev/null

echo -e "\n[4] BACKGROUND PROCESSES WITH NETWORK"
sudo lsof -i -P -n 2>/dev/null | awk '{print $1, $3, $9}' | sort -u | head -20

echo -e "\n[5] ARP TABLE (LAN peers)"
arp -a 2>/dev/null

echo -e "\n[6] ROUTING TABLE"
ip route show

echo -e "\n[7] DNS SERVERS IN USE"
resolvectl status 2>/dev/null | grep "DNS Server\|Current DNS" | head -10

echo -e "\n[8] EXTERNAL IP"
curl -s ifconfig.me 2>/dev/null && echo

echo -e "\n[9] NTP STATUS"
timedatectl show-timesync 2>/dev/null | grep -E "ServerName|PollInterval"

echo -e "\n[10] RECENT USER ACTIVITY"
last -a -n 5

echo -e "\n==========================================="
echo " SNAPSHOT COMPLETE"
echo "==========================================="
```

Save as `forensics-snapshot.sh` and run:

```bash
chmod +x forensics-snapshot.sh
sudo bash forensics-snapshot.sh
```

---

## Defense Notes

- **DNS leaks are the #1 privacy failure.** Always verify DNS traffic is tunneled through your VPN/Tor.
- Ubuntu and Fedora phone home for updates, telemetry, connectivity checks, and time sync — all exposing your real IP.
- Snaps auto-update and bypass proxy settings. Prefer apt/deb packages for privacy-sensitive systems.
- Firefox makes pre-emptive connections: SafeBrowsing, auto-update, extension pings, captive portal detection.
- Use **Tails OS** for guaranteed zero-leak operation — all traffic forced through Tor at the kernel level.
- Second-best: custom iptables rules blocking everything except VPN/Tor interfaces.
- Check regularly: `sudo lsof -i -P -n` and `sudo tcpdump -ni any port 53`. You'll be surprised what's phoning home.

---

## Legal Warning

Monitoring your own network traffic is legal and essential for security. Monitoring traffic on networks you do not own may violate wiretapping laws. Only use tcpdump and packet capture on systems and networks you own or have explicit written permission to audit.
