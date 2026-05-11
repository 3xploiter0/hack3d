# MAC Spoofing & Wi-Fi OpSec

## Overview

Your Wi-Fi adapter has a permanent hardware MAC address burned into it. Every network you connect to logs this MAC, and nearby devices can see it. Spoofing it prevents tracking across networks and locations.

---

## 1. Check Your Current MAC

```bash
ip link show wlan0
# Look for: link/ether XX:XX:XX:XX:XX:XX
```

Or:

```bash
macchanger -s wlan0
```

---

## 2. Spoof MAC Address (Random)

### Install tools

```bash
sudo apt install -y macchanger
```

### Spoof to a random MAC

```bash
sudo ifconfig wlan0 down
sudo macchanger -r wlan0
sudo ifconfig wlan0 up
```

### Spoof to a specific MAC

```bash
sudo ifconfig wlan0 down
sudo macchanger -m 00:11:22:33:44:55 wlan0
sudo ifconfig wlan0 up
```

### Restore original permanent MAC

```bash
sudo ifconfig wlan0 down
sudo macchanger -p wlan0
sudo ifconfig wlan0 up
```

---

## 3. Automate on Boot (systemd)

### Create a systemd service

```bash
sudo tee /etc/systemd/system/macspoof@.service <<EOF
[Unit]
Description=MAC spoof %I
Before=network.target

[Service]
Type=oneshot
ExecStart=/usr/bin/macchanger -r %I
ExecStop=/usr/bin/macchanger -p %I
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF
```

### Enable for your interface

```bash
sudo systemctl enable macspoof@wlan0
sudo systemctl start macspoof@wlan0
```

---

## 4. NetworkManager Integration

NetworkManager can randomize MAC per connection:

```bash
# Randomize for all connections
sudo tee /etc/NetworkManager/conf.d/mac-randomization.conf <<EOF
[connection]
wifi.mac-address-randomization=1

[device]
wifi.scan-rand-mac-address=yes
EOF

sudo systemctl restart NetworkManager
```

---

## 5. Probe Requests — Your Phone is Broadcasting

Even when not connected to Wi-Fi, your device sends probe requests containing:
- Your real MAC address
- Names of previously connected networks (SSIDs)

### See what your device is broadcasting

```bash
# Monitor mode (requires compatible adapter)
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up

# Capture probe requests
sudo tcpdump -i wlan0 -e -n -v 'type mgt subtype probe-req'

# Check if your device is leaking past SSIDs
sudo tcpdump -i wlan0 -e -s 256 'type mgt subtype probe-req'
```

### Disable probe requests (Linux)

```bash
# NetworkManager
nmcli general status
nmcli connection modify "YourSSID" connection.auth-retries 0
```

### Disable on Android

Settings → Wi-Fi → Advanced → "MAC address type" → **Randomized MAC**

### Disable on iOS

Settings → Wi-Fi → enable "Private Wi-Fi Address"

---

## 6. Wi-Fi Tracking Defense Matrix

| Threat | How to defend |
|---|---|
| Network logs your MAC | Spoof every session |
| Probe requests leak past SSIDs | Disable probe requests, use randomized MAC |
| Location tracking via known networks | Forget all networks, never auto-connect |
| Evil twin / rogue AP | Verify AP certificate, use VPN as backup |
| Deauth attack (force reconnect) | Use 802.11w (protected management frames) |
| Packet injection detection | Use Tor/VPN over Wi-Fi |
| Physical location via signal triangulation | Move. Disable Wi-Fi when not in use. |

---

## 7. Evil Twin — Rogue AP Detection

A malicious AP impersonates a legitimate one. Detect it:

```bash
# List APs and check for clones
sudo iw dev wlan0 scan | grep -E "(SSID|signal|freq)"

# Use wifite or airodump-ng (install aircrack-ng)
sudo airodump-ng wlan0

# Look for two APs with same SSID but different BSSID (MAC)
```

---

## 8. Full OpSec Wi-Fi Workflow

```bash
#!/bin/bash
# Secure Wi-Fi connection script

# 1. Spoof MAC
sudo ifconfig wlan0 down
sudo macchanger -r wlan0
sudo ifconfig wlan0 up

# 2. Scan networks (avoid connecting to known SSIDs that leak identity)
sudo iwlist wlan0 scan | grep ESSID

# 3. Connect to a trusted network
sudo nmcli dev wifi connect "SSID" password "password"

# 4. Connect VPN/Tor
sudo wg-quick up yourvps

# 5. Verify no leaks
curl ifconfig.me
curl https://check.torproject.org/api/ip
```

---

## 9. Connect Without Association (Undetectable)

Most Wi-Fi adapters can inject frames without associating. This is useful only for specialized tools (aircrack-ng, bettercap) — not for normal internet access.

```bash
# Set monitor mode
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up

# Inject packet without associating
sudo aireplay-ng -0 1 -a TARGET_BSSID wlan0
```

Note: without association, you cannot route TCP/IP traffic. This is purely for packet injection/recon.

---

## 10. Hardware Considerations

- **USB Wi-Fi dongles** (Alfa AWUS036ACH, Panda PAU09) support monitor mode and injection
- **Internal laptop cards** (Intel) usually don't support full monitor mode
- **macOS** restricts MAC spoofing significantly — use Linux for this
- **Raspberry Pi with USB Wi-Fi** makes a good portable opsec device

---

## Security Notes

- MAC spoofing hides your hardware identity from **Layer 2** (local network) only
- Higher-layer tracking still works: IP, browser fingerprint, cookies, accounts
- Some enterprise networks (802.1X) tie access to real MAC via authentication — spoofing won't bypass
- If you reconnect to a known SSID with a new MAC, the network may flag it as suspicious
- **Real MAC + Tor/VPN = still tracked** by the AP. Always spoof before connecting
