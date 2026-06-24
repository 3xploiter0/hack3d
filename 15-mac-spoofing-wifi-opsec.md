# MAC Spoofing & Wi-Fi OpSec

## Overview

Your Wi-Fi adapter has a permanent hardware MAC address burned into it. Every network logs this MAC, and nearby devices can see it in probe requests. Spoofing prevents tracking across networks and locations.

**NOTE: MAC spoofing hides your hardware identity at Layer 2 only. Higher-layer tracking (IP, browser fingerprint, cookies) still works.**

---

## 1. Check Your Current MAC

```bash
ip link show wlan0
# Look for: link/ether XX:XX:XX:XX:XX:XX

# Or with macchanger
macchanger -s wlan0

# Or check all interfaces
for iface in $(ls /sys/class/net/); do
    ip link show "$iface" | grep -oP 'link/ether \K\S+'
done
```

---

## 2. Spoof Your MAC Address

### Install

```bash
sudo apt install -y macchanger
```

### Random MAC

```bash
sudo ip link set wlan0 down
sudo macchanger -r wlan0
sudo ip link set wlan0 up

# Verify
macchanger -s wlan0
```

### Specific MAC (e.g., impersonate a vendor)

```bash
sudo ip link set wlan0 down
sudo macchanger -m 00:11:22:33:44:55 wlan0
sudo ip link set wlan0 up
```

### Restore permanent hardware MAC

```bash
sudo ip link set wlan0 down
sudo macchanger -p wlan0
sudo ip link set wlan0 up
```

### Verify spoof took effect

```bash
# Before/after comparison
sudo macchanger -s wlan0
# "Permanent MAC" shows the burned-in address
# "Current MAC" shows the spoofed address
```

---

## 3. Automate on Boot (systemd)

```bash
sudo tee /etc/systemd/system/macspoof@.service <<'EOF'
[Unit]
Description=MAC spoof on %I
Before=network.target
Wants=network.target

[Service]
Type=oneshot
ExecStart=/usr/bin/macchanger -r %I
ExecStop=/usr/bin/macchanger -p %I
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

# Enable for your interface
sudo systemctl enable macspoof@wlan0
sudo systemctl start macspoof@wlan0

# Verify after reboot
systemctl status macspoof@wlan0
```

---

## 4. NetworkManager Mac Randomization

NetworkManager can randomize your MAC per connection and during Wi-Fi scanning.

```bash
# Create config
sudo tee /etc/NetworkManager/conf.d/mac-randomization.conf <<'EOF'
[connection]
wifi.cloned-mac-address=random

[device]
wifi.scan-rand-mac-address=yes

[device-mac-randomization]
wifi.scan-rand-mac-address=yes
EOF

# Restart NetworkManager
sudo systemctl restart NetworkManager

# Verify
nmcli general status
nmcli device show wlan0 | grep -i mac
```

### Per-connection MAC

```bash
# Set a specific spoofed MAC for one SSID
nmcli connection modify "YourSSID" wifi.cloned-mac-address random

# Or set to a fixed spoofed MAC
nmcli connection modify "YourSSID" wifi.cloned-mac-address 00:11:22:33:44:55

# Check connection details
nmcli connection show "YourSSID" | grep mac
```

---

## 5. Probe Request Sniffing — See What Devices Leak

Even when not connected, your device broadcasts probe requests containing:
- Your MAC address
- Names of previously connected networks (SSIDs)

### Enable monitor mode

```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up

# Verify
iw dev wlan0 info
# Type should be: monitor
```

### Capture probe requests

```bash
# See all probe requests from nearby devices
sudo tcpdump -i wlan0 -e -n -s 256 'type mgt subtype probe-req'

# Extract only SSIDs being requested
sudo tcpdump -i wlan0 -e -n -s 256 'type mgt subtype probe-req' 2>/dev/null | \
  grep -oP 'Probe Request \(.*\)' | sort -u
```

### Return to managed mode

```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type managed
sudo ip link set wlan0 up
```

---

## 6. Disable Probe Requests (Reduce Leakage)

### Linux / NetworkManager

```bash
# Prevent auto-connection to known networks (reduces probe broadcasts)
nmcli connection modify "YourSSID" connection.autoconnect no

# Remove all saved networks to stop broadcasting their SSIDs
nmcli --fields UUID connection show | tail -n +2 | while read uuid; do
    nmcli connection delete uuid "$uuid"
done
```

### Android

Settings → Wi-Fi → gear icon → **MAC address type** → **Use randomized MAC**

### iOS

Settings → Wi-Fi → info (i) icon next to each network → **Private Wi-Fi Address** → ON

### Avoid leaking SSIDs

```bash
# Never auto-connect to any network — manually connect each time
# Delete all remembered Wi-Fi networks
# Use randomized MAC (per connection, not just per scan)
```

---

## 7. Evil Twin Detection

A rogue AP impersonates a legitimate one (same SSID). Detect it:

```bash
# Scan and look for duplicate SSIDs with different BSSIDs (MACs)
sudo iw dev wlan0 scan | grep -E "SSID:|BSS " | paste - - | sort | uniq -D

# Or with airodump-ng (from aircrack-ng suite)
sudo airodump-ng --band abg wlan0

# Two APs with same SSID but different BSSID = suspicious
```

---

## 8. Full OpSec Wi-Fi Connection Workflow

```bash
#!/bin/bash
# Secure Wi-Fi connection — spoof MAC, connect, VPN

SSID="$1"
PASS="$2"

if [ -z "$SSID" ] || [ -z "$PASS" ]; then
    echo "Usage: $0 <SSID> <password>"
    exit 1
fi

# 1. Bring interface down
sudo ip link set wlan0 down

# 2. Spoof MAC
echo "[*] Spoofing MAC..."
sudo macchanger -r wlan0

# 3. Bring interface up
sudo ip link set wlan0 up

# 4. Scan and connect
echo "[*] Connecting to $SSID..."
sudo nmcli dev wifi connect "$SSID" password "$PASS" 2>/dev/null

# 5. Verify new MAC used for connection
ip link show wlan0 | grep -oP 'link/ether \K\S+'

# 6. Verify IP and connectivity
echo "[*] Public IP: $(curl -s ifconfig.me)"

# 7. Start VPN (optional — WireGuard example)
# sudo wg-quick up wg0

# 8. Verify VPN IP
# curl -s ifconfig.me
```

---

## 9. Hardware Considerations

| Adapter | Monitor mode | Packet injection | Notes |
|---|---|---|---|
| Alfa AWUS036ACH | Yes | Yes | Best overall, dual-band |
| Panda PAU09 | Yes | Yes | Budget, 2.4GHz only |
| Alfa AWUS036NHA | Yes | Yes | Older, stable, 2.4GHz |
| Intel internal (most laptops) | Limited | No | Monitor mode limited on newer kernels |
| Raspberry Pi built-in | Yes | No | Good for recon, not injection |

- macOS restricts MAC spoofing significantly — use Linux for this
- USB dongles are ideal: portable, replaceable, full capabilities
- A Raspberry Pi + USB dongle = portable opsec scanning device

---

## Wi-Fi Tracking Defense Matrix

| Threat | Defense |
|---|---|
| Network logs your MAC | Spoof every session |
| Probe requests leak past SSIDs | Forget all networks, disable auto-connect |
| Location tracking via known networks | Never auto-connect, delete saved networks |
| Evil twin / rogue AP | Verify BSSID matches expected AP, use VPN |
| Deauth attack (force reconnect) | Enable 802.11w (Protected Management Frames) |
| Signal triangulation | Disable Wi-Fi when not in use, move frequently |

---

## Security Notes

- MAC spoofing hides your hardware at Layer 2 **only**
- IP tracking, browser fingerprinting, cookies, and accounts still identify you
- Some enterprise 802.1X networks tie access to registered MAC — spoofing won't bypass
- Connecting to a known SSID with a new MAC may trigger security alerts
- A VPN **after** connecting to Wi-Fi does NOT hide your MAC from the AP
- Always spoof before connecting, then VPN — in that order
