# Tails OS — Amnesic Incognito Live System

## Overview

Tails is a Debian-based live OS that forces all traffic through Tor and leaves no trace on the host machine. It boots from a USB drive, runs entirely in RAM, and wipes memory on shutdown. Built-in tools include Tor Browser, Thunderbird, KeePassXC, Electrum, and OnionShare.

---

## Warning

Tails provides strong anonymity but is not magic. Logging into personal accounts, opening untrusted documents, or installing additional software can deanonymize you. Tails is an **amnesic** system — you lose everything on reboot unless you use Persistent Storage.

---

## Requirements

- A USB drive: **8 GB minimum, 16+ GB recommended**
- A computer that supports USB boot (Intel/AMD; Apple Silicon is limited)
- An internet connection to download the image
- **All data on the USB will be destroyed**

---

## Step 1 — Download & Verify the ISO

### Get the latest version number

```bash
curl -s https://tails.net/install/v2/Tails/stable.json | python3 -c "import sys,json; d=json.load(sys.stdin); print(d['version'])"
```

### Download ISO and signature

```bash
VERSION="6.12"  # replace with current version from command above
wget "https://tails.net/tails/stable/tails-amd64-$VERSION/tails-amd64-$VERSION.img"
wget "https://tails.net/tails/stable/tails-amd64-$VERSION/tails-amd64-$VERSION.img.sig"
```

### Import Tails signing key and verify

```bash
# Import the official Tails signing key
gpg --keyserver hkps://keys.openpgp.org --recv-key "58ACD84F"
# Alternative if keyserver is slow:
# curl -s https://tails.net/tails-signing.key | gpg --import

# Verify the image signature
gpg --verify "tails-amd64-$VERSION.img.sig" "tails-amd64-$VERSION.img"
```

Expected output:
```
gpg: Good signature from "Tails developers (offline long-term identity key) <tails@boum.org>"
```

If you see `WARNING: This key is not certified with a trusted signature!`, that is normal unless you have personally signed the Tails key in the web of trust. The important part is `Good signature`.

### Verify checksum manually (additional check)

```bash
sha256sum "tails-amd64-$VERSION.img"
# Compare against the published hash at https://tails.net/install/download/
```

---

## Step 2 — Write to USB (from Linux)

### Identify your USB device

```bash
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,MODEL
```

Look for your USB drive by size (e.g., `sdb`, `sdc`). Verify carefully — writing to the wrong device will destroy data.

### Write the image

Replace `/dev/sdX` with your USB device (**not** a partition like `sdb1`):

```bash
sudo dd if="tails-amd64-$VERSION.img" of=/dev/sdX bs=4M status=progress conv=fsync
```

This takes 2-5 minutes. The `conv=fsync` ensures all data is flushed before dd exits.

### Sync and eject

```bash
sync
sudo eject /dev/sdX
```

---

## Step 2 (Alternative) — Write to USB from macOS

```bash
diskutil list
# Identify USB disk (e.g., disk2)

diskutil unmountDisk /dev/disk2
sudo dd if="tails-amd64-$VERSION.img" of=/dev/disk2 bs=4m status=progress
sync
diskutil eject /dev/disk2
```

---

## Step 3 — Boot Tails

1. Insert the USB drive and reboot the computer.
2. Enter the boot menu during startup:
   - **F12** — most PCs (Dell, Lenovo, Acer)
   - **F2 / Del** — many ASUS, Gigabyte
   - **Option (Alt)** — Mac
   - **Esc** — HP, some laptops
3. Select the USB drive from the boot menu.
4. At the **Tails Greeter**:
   - Select language and keyboard layout
   - Click **Start Tails**

---

## Step 4 — Connect to Network & Tor

Tails connects to the Tor network automatically once you have internet access.

### Wi-Fi

Click the network icon (top-right), select your network, enter the password.

### Wired (Ethernet)

Plug in the cable — Tails auto-connects via DHCP.

### Bridged / Censored Networks

If Tor is blocked, set up a bridge at the Greeter screen before starting Tails:
- Click **Configure a Tor bridge**
- Select **Use a bridge** or **Request a bridge from torproject.org**

### Verify Tor is working

Open Tor Browser and visit:
```
https://check.torproject.org
```

It should display "Congratulations. This browser is configured to use Tor."

---

## Step 5 — Persistent Storage Setup

Persistent Storage saves files, settings, and software across reboots. It is encrypted with LUKS and unlocked at the Greeter each time you boot.

### Create Persistent Storage

1. From the Tails desktop: **Applications → Tails → Configure persistent volume**
2. Click **Create Persistent Volume**
3. Enter a **strong passphrase** (long, unique, memorable)
4. Wait for creation to complete (creates an encrypted partition on the USB)

### Enable features to persist

In the Persistent Storage settings, toggle ON what you want saved:

| Feature | What it persists |
|---------|-----------------|
| Personal Files | Files in `/home/amnesia/Persistent/` |
| Network Connections | Wi-Fi passwords and network configs |
| Browser Bookmarks | Tor Browser bookmarks |
| Thunderbird | Email account config and messages |
| GnuPG | OpenPGP keys (Kleopatra) |
| Bitcoin Client | Electrum wallet data |
| Pidgin | OTR/OMEMO chat accounts |
| SSH Client | `~/.ssh/` keys and known_hosts |
| Dotfiles | Custom configs in `/live/persistence/*/` |
| Additional Software | Packages installed via `apt` (survives reboot) |
| Printers | Printer configuration |

### Access persistent files

```bash
# From Tails terminal:
cd /home/amnesia/Persistent/
ls -la
```

### Check persistent volume from command line

```bash
lsblk -f | grep -i tails
sudo cryptsetup status TailsData_unlocked
df -h /live/persistence/TailsData_unlocked/
```

---

## Step 6 — Update Tails

Tails checks for updates automatically on boot. When an update is available:

1. Click the notification: "Tails upgrade available"
2. Choose **Upgrade now** (automatic, keeps persistent storage)
3. Wait for download and installation

### Manual update (re-flash USB)

If automatic upgrade fails, download the new image and re-flash:

```bash
# On a separate Linux machine:
wget "https://tails.net/tails/stable/tails-amd64-$NEW_VERSION/tails-amd64-$NEW_VERSION.img"
sudo dd if="tails-amd64-$NEW_VERSION.img" of=/dev/sdX bs=4M status=progress
```

Your Persistent Storage survives re-flashing — the encrypted partition is preserved.

---

## Step 7 — Shut Down Securely

```bash
# From terminal:
sudo poweroff
# Or use the system menu: Tails → Shut Down
```

Tails wipes RAM on shutdown (passes `wipe_memory=1` to the kernel). This prevents cold boot attacks. The process adds 5-30 seconds to shutdown time — do NOT force power off.

---

## Verification Checklist

| Check | How | Expected |
|-------|-----|----------|
| ISO signature | `gpg --verify *.img.sig` | Good signature from Tails developers |
| USB boots | Reboot, select USB | Tails Greeter appears |
| Tor working | Visit check.torproject.org | "Congratulations" page |
| Persistent volume | `lsblk -f \| grep TailsData` | Shows LUKS encrypted partition |
| No traces on host | Boot back to host OS, check browser history | Empty — host was never touched |
| MAC spoofing | `ip link show` in Tails | MAC is different from physical MAC |

---

## Built-in Tools

| Application | Purpose |
|------------|---------|
| Tor Browser | Anonymous web browsing |
| Thunderbird | Encrypted email over Tor |
| Kleopatra | OpenPGP key management and encryption |
| KeePassXC | Password manager |
| Electrum | Bitcoin wallet over Tor |
| OnionShare | Share files securely via Tor hidden service |
| LibreOffice | Document editing |
| GIMP | Image editing |
| MAT (Metadata Anonymization Toolkit) | Strip EXIF/metadata from files |

---

## Defense Notes

- Tails is the strongest consumer-level anonymity tool available. All traffic is forced through Tor — no leaks at the OS level.
- Persistent Storage is LUKS-encrypted. A stolen USB gives no data without the passphrase.
- RAM is wiped on shutdown (protection against cold boot attacks).
- Tails spoofs your MAC address by default on every boot (network interface MAC changes).
- Do NOT install unsanctioned software or browser extensions — they may bypass Tor.
- If your adversary is a nation-state, use Tails on a device you don't own and never access accounts tied to your real identity from it.
- Tor is slow. Expect 1-5 Mbps throughput.
- Combine with a bridge if Tor access is blocked in your region.

---

## Legal Warning

Tails is legal software. Using Tails for illegal activities remains illegal — Tor hides your IP, not the legality of your actions. Journalists, whistleblowers, and privacy-conscious individuals use Tails legally every day.
