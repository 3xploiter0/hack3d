# Tails OS Setup

## Overview

Tails (The Amnesic Incognito Live System) is a privacy-focused OS that boots from a USB stick. It forces all traffic through Tor, leaves no trace on the host machine, and comes with built-in encrypted storage, messaging, and office tools.

---

## Requirements

- A USB drive (8 GB minimum, 16 GB recommended) — **all data on it will be erased**
- A computer that can boot from USB
- Another computer or OS to create the USB (Windows, macOS, or Linux)

---

## Download & Verify

### 1. Download the image

```bash
wget https://tails.net/tails/stable/tails-amd64-6.12/tails-amd64-6.12.iso
```

> Check https://tails.net/install/download/ for the latest version number.

### 2. Download the signature

```bash
wget https://tails.net/tails/stable/tails-amd64-6.12/tails-amd64-6.12.iso.sig
```

### 3. Import the signing key & verify

```bash
gpg --keyserver hkps://keys.openpgp.org --recv-key 0x58ACD84F
gpg --verify tails-amd64-6.12.iso.sig tails-amd64-6.12.iso
```

Output should say **"Good signature"** with the Tails signing key fingerprint.

---

## Install to USB

### From Linux

```bash
# Find your USB device
lsblk

# Write image (replace /dev/sdX with your USB device, NOT a partition)
sudo dd if=tails-amd64-6.12.iso of=/dev/sdX bs=4M status=progress
```

### From Windows

Use **balenaEtcher** (https://etcher.io) or **Rufus** in DD Image mode.

### From macOS

```bash
# Find USB device
diskutil list

# Unmount (not eject)
diskutil unmountDisk /dev/disk2

# Write image
sudo dd if=tails-amd64-6.12.iso of=/dev/disk2 bs=4m status=progress
```

---

## First Boot

1. Insert the USB and reboot
2. Enter boot menu (usually F12, F2, Esc, or Del during startup)
3. Select the USB drive
4. **Tails Greeter** appears:
   - Language & keyboard layout
   - Click **Start Tails**

---

## Persistent Storage (optional — saves files across reboots)

1. Boot Tails, go to **Applications → Tails → Configure persistent volume**
2. Set a strong passphrase
3. Choose what to persist (Wi-Fi passwords, documents, browser bookmarks, etc.)

---

## Connecting to Wi-Fi

1. Click the network icon in the top-right corner
2. Select your network
3. For hidden networks or WPA2-Enterprise (e.g., university), go to **Settings → Wi-Fi**

Tor starts automatically once you're connected. Tor Browser opens on boot.

---

## Useful built-in apps

| App | Purpose |
|---|---|
| Tor Browser | Anonymous browsing |
| Kleopatra | Encrypted email (OpenPGP) |
| Thunderbird | Email client (configure with Tor) |
| KeePassXC | Password manager |
| Electrum | Bitcoin wallet |
| LibreOffice | Document editing |
| GIMP | Image editing |
| OnionShare | Share files securely over Tor |

---

## Security Tips

- **Never log into personal accounts** — Tails is for anonymity, not convenience
- **Don't plug in external drives** — they may contain malware that breaks anonymity
- **Don't install additional software** — it could leak your IP
- **Shutdown completely when done** — RAM clears, leaving no trace
- **If you need persistent storage**, use a strong passphrase and encrypt it

---

## Updating Tails

Tails notifies you when an update is available. Click the notification and follow the prompts. It does an automatic upgrade in-place.

To manually update:

```bash
# From within Tails, use the Upgrader
# Or redownload and reflash the USB
```

---

## Privacy Notes

- Tails is the strongest consumer-level anonymity setup
- All traffic goes through Tor — no leaks possible at the OS level
- Leaves zero traces on the host machine (RAM is wiped on shutdown)
- Persistent storage is encrypted with LUKS
- If your threat model includes advanced adversaries (state-level), use Tails on a computer you don't own and never connect to accounts tied to your identity
