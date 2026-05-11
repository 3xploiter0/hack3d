# MITM on Your Own Phone — Traffic Interception Lab

## Overview

Route your phone's traffic through your laptop so you can see every request, every API call, every image, and every unencrypted piece of data your phone sends and receives.

---

## Setup Overview

```
Phone → Laptop (MITM proxy) → Internet
```

Your phone uses your laptop as a gateway. All traffic flows through mitmproxy/Wireshark where you can inspect it.

---

## 1. Find Your Laptop's IP

```bash
ip addr show | grep "inet "
# Look for something like: 192.168.1.5/24
```

Your laptop's IP is something like `192.168.1.5`.

---

## 2. Start mitmproxy

```bash
sudo apt install -y mitmproxy

# Start the proxy
mitmproxy --listen-port 8080 --mode transparent
```

Or use the web interface (easier to browse):

```bash
mitmweb --listen-port 8080 --mode transparent
# Opens a web UI at http://localhost:8081
```

---

## 3. Configure Your Phone to Use Your Laptop as Proxy

### Android

1. Go to **Settings → Wi-Fi**
2. Long-press your connected network → **Modify network**
3. **Advanced options → Proxy → Manual**
4. Enter:
   - **Hostname**: your laptop's IP (e.g., `192.168.1.5`)
   - **Port**: `8080`
5. Save

### iOS

1. **Settings → Wi-Fi**
2. Tap the (i) icon next to your network
3. Scroll to **HTTP Proxy → Configure Proxy → Manual**
4. Enter the same IP and port
5. Save

### Alternative — Route ALL phone traffic through laptop (no proxy config)

If your phone doesn't support proxy config (some apps ignore it), use this:

```bash
# On your laptop, share your internet connection
# Enable IP forwarding
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward

# Redirect HTTP/HTTPS to mitmproxy
sudo iptables -t nat -A PREROUTING -i wlan0 -p tcp --dport 80 -j REDIRECT --to-port 8080
sudo iptables -t nat -A PREROUTING -i wlan0 -p tcp --dport 443 -j REDIRECT --to-port 8080
```

Then set your phone's **gateway** to your laptop's IP (manual IP config on phone → set gateway to laptop IP, DNS to `1.1.1.1`).

---

## 4. Install mitmproxy CA Certificate on Your Phone

To inspect HTTPS traffic, your phone must trust the mitmproxy certificate.

### Android

1. Open `http://mitm.it` in your phone's browser **while proxy is active**
2. Download the Android certificate
3. Install it:
   - **Settings → Security → Encryption & credentials → Install a certificate → CA certificate**
   - Select the downloaded file

**Note:** Android 14+ restricts CA installation. You may need to use a rooted phone or Android emulator. Alternatively, use `adb` to push the cert as a system cert (requires root).

### iOS

1. Open `http://mitm.it` in Safari
2. Download the iOS profile
3. **Settings → General → VPN & Device Management → Install profile**
4. Then go to **Settings → General → About → Certificate Trust Settings → Enable mitmproxy**

---

## 5. Now Browse on Your Phone — Watch the Traffic

Open apps, visit websites, and watch the flow appear in mitmproxy.

### What you'll see

```bash
# From the mitmproxy interface:
# - Every HTTP request with full URL, headers, body
# - HTTPS requests with decrypted content (after cert installed)
# - API calls from apps (Instagram, TikTok, YouTube, games)
# - Images, JSON responses, cookies, tokens
# - Analytics pings (Google, Facebook, Amplitude)
# - Ad requests
```

### Examples of things you can find

- **API endpoints** your apps call
- **Authentication tokens** sent in headers or body
- **Analytics data** being sent to third parties
- **Location data** being transmitted
- **Tracking pixels** embedded in emails and pages
- **App telemetry** (device model, OS version, app version, usage stats)

---

## 6. Filtering Specific Traffic

### mitmproxy filters

Press `f` in mitmproxy to set a filter:

```
# Show only Instagram traffic
~u instagram

# Show only POST requests
~m POST

# Show only JSON responses
~h content-type.*application/json

# Show only requests to a specific domain
~d api.example.com
```

### Wireshark alongside mitmproxy

```bash
sudo tcpdump -i any port 8080 -w phone-traffic.pcap
# Open in Wireshark for deep protocol analysis
```

---

## 7. Advanced — Modify Traffic in Real-Time

mitmproxy allows you to intercept and modify requests/responses on the fly.

```bash
# Start with intercept mode
mitmproxy --listen-port 8080 --mode transparent --set block_global=false

# Press 'i' to set an intercept pattern:
# ~u instagram => intercept all requests containing "instagram"
# Then press 'a' to accept or 'e' to edit before forwarding
```

### Example: Modify a request

1. App sends: `{"username": "real_user"}`
2. Intercept, edit to: `{"username": "test_user"}`
3. Forward the modified request
4. Server responds as if "test_user" made the request

### Example: Replace an image

```bash
# Set up a local server with a fake image
python3 -m http.server 9999 &
echo '<img src="http://192.168.1.5:9999/fake.jpg">' > /tmp/replace.html

# In mitmproxy, replace the response body with your content
```

---

## 8. Full Lab Script

```bash
#!/bin/bash
# Phone traffic interception lab

INTERFACE="wlan0"  # Change to your interface
LAPTOP_IP=$(ip addr show $INTERFACE | grep "inet " | awk '{print $2}' | cut -d/ -f1)

echo "====================================="
echo "Phone MITM Lab"
echo "Laptop IP: $LAPTOP_IP"
echo "Proxy port: 8080"
echo "====================================="

# Enable IP forwarding
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward

# Redirect HTTP/HTTPS to mitmproxy
sudo iptables -t nat -F PREROUTING
sudo iptables -t nat -A PREROUTING -i $INTERFACE -p tcp --dport 80 -j REDIRECT --to-port 8080
sudo iptables -t nat -A PREROUTING -i $INTERFACE -p tcp --dport 443 -j REDIRECT --to-port 8080

echo "Configure your phone:"
echo "  - Set Wi-Fi proxy to $LAPTOP_IP:8080"
echo "  - Or set gateway to $LAPTOP_IP"
echo "  - Visit http://mitm.it to install CA cert"
echo ""

# Start mitmproxy
mitmweb --listen-port 8080 --mode transparent
```

---

## What You'll Learn

- **How many apps phone home** — you'll be shocked by the analytics pings
- **What data apps collect** — device info, location, contacts, installed apps
- **Which apps use HTTPS** — any app sending plaintext HTTP is vulnerable
- **API structure** — see how mobile apps talk to their servers
- **Tracking networks** — Facebook, Google, and ad networks track you across apps

---

## Security Notes

- This is for **your own phone only** — intercepting others' traffic is illegal
- After the lab, **remove the proxy config and CA cert** from your phone
- Some apps use **certificate pinning** and won't work with the MITM (they detect the proxy)
- Enterprise apps (banking, corporate) will refuse to connect through a proxy
- For full app traffic: use **Android emulator with proxy** or **rooted phone**
