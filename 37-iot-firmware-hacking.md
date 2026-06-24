# IoT & Firmware Hacking — Lab

## Overview

IoT devices are everywhere and often have minimal security. Dump firmware, extract filesystems, find hardcoded secrets, identify debug interfaces (UART/JTAG), and reverse engineer the boot process. All against **your own devices**.

---

## 1. Firmware Extraction

### Acquiring firmware

```bash
# From vendor website (download the update file)
wget https://downloads.vendor.com/firmware/v2.5.1.bin

# From the device itself (if you have shell access)
cat /proc/mtd           # List MTD partitions
dd if=/dev/mtd0 of=firmware_mtd0.bin
dd if=/dev/mtdblock0 of=rootfs.bin

# From snmp / tftp (older devices)
# Some devices expose firmware via TFTP on boot
```

### Analyze firmware with binwalk

```bash
# Install
sudo apt install -y binwalk

# Basic analysis — identify file signatures inside firmware
binwalk firmware.bin

# Example output shows offsets and file types:
# 0          0x0      TRX firmware header
# 128        0x80     LZMA compressed data
# 1048576    0x100000 Squashfs filesystem

# Extract all embedded files
binwalk -Me firmware.bin
# Creates _firmware.bin.extracted/ with all found components

# Recursive extraction (extract within extracted)
binwalk -Mre firmware.bin
```

### Manual extraction with dd

```bash
# When binwalk shows the offset, use dd to extract manually
# e.g., squashfs at offset 0x100000 (1048576 decimal)
dd if=firmware.bin of=rootfs.squashfs bs=1 skip=1048576

# Verify
file rootfs.squashfs
# rootfs.squashfs: Squashfs filesystem, little endian, version 4.0

# Extract squashfs
unsquashfs rootfs.squashfs
# Creates squashfs-root/ directory

# Mount it (read-only)
mkdir mnt
sudo mount -t squashfs -o loop rootfs.squashfs mnt/
ls mnt/
```

### Common firmware formats

```bash
# TRX (Broadcom routers):
dd if=firmware.bin skip=1 of=fs.bin bs=1048576
binwalk fs.bin

# uImage (Linux kernel in many embedded devices):
# Header at offset 0, then kernel, then rootfs
binwalk firmware.bin
# Look for "uImage header" then "Squashfs" or "JFFS2"

# FIT (Flattened Image Tree — newer U-Boot):
# Contains multiple components: kernel, dtb, ramdisk
# binwalk identifies .its (Image Tree Source) in FIT images

# Encrypted/obfuscated firmware:
# binwalk won't find known signatures
# Check entropy with:
binwalk -E firmware.bin
# High entropy = encrypted or compressed
# Look for keys in GPL source code published by vendor
```

---

## 2. Filesystem Analysis

### Explore the extracted filesystem

```bash
cd squashfs-root/
ls -la

# Critical files to examine
cat etc/passwd
cat etc/shadow         # Crack hashes with john/hashcat
cat etc/inittab        # Init process
cat etc/rc.d/rcS       # Boot script
cat etc/init.d/*       # All init scripts

# Find binaries of interest
find . -name "*.cgi" -o -name "*.sh" -o -name "lua" -o -name "*.lua" | head -20
find . -name "httpd" -o -name "mini_httpd" -o -name "lighttpd" -o -name "uhttpd"
find . -name "telnetd" -o -name "dropbear" -o -name "sshd"
```

### Search for hardcoded secrets

```bash
# Credentials
grep -rI "password\s*=" . 2>/dev/null
grep -rI "passwd" . 2>/dev/null
grep -rI "admin" --include="*.conf" --include="*.cfg" . 2>/dev/null
grep -rI "root" --include="*.conf" --include="*.cfg" . 2>/dev/null

# API keys and tokens
grep -rIE "api[_-]?key|token|secret|auth" . 2>/dev/null

# Private keys and certificates
find . \( -name "*.key" -o -name "*.pem" -o -name "*.cer" -o -name "*.crt" -o -name "*.p12" \) 2>/dev/null
find . -name "id_rsa" -o -name "id_dsa" 2>/dev/null

# URLs and IPs
grep -rohE "https?://[^\s\"']+" . 2>/dev/null | sort -u | head -30
grep -rohE "\b([0-9]{1,3}\.){3}[0-9]{1,3}\b" . 2>/dev/null | sort -u | head -20

# Hardcoded database credentials
grep -rI "jdbc\|mysql\|postgres\|mongodb" . 2>/dev/null

# AWS/Azure/GCP keys
grep -rIE "AKIA[0-9A-Z]{16}" . 2>/dev/null                     # AWS access keys
grep -rIE "AIza[0-9A-Za-z\-_]{35}" . 2>/dev/null                # GCP API keys
```

### Analyze web server

```bash
# Find web root
find . -name "www" -o -name "html" -o -name "htdocs" -o -name "web" | head -5

# Look for CGI scripts
find . -path "*/cgi-bin/*" 2>/dev/null
file ./www/cgi-bin/* 2>/dev/null
strings ./www/cgi-bin/admin.cgi | grep -E "system|popen|exec|eval"

# Look for command injection patterns
grep -rI "system\|popen\|exec\|passthru\|shell_exec\|backtick" . 2>/dev/null

# Common vulnerable pattern in C CGI:
# sprintf(buf, "ping %s", user_input); system(buf);
# Found in many router firmwares
```

### Using firmwalker

```bash
# Automated firmware analysis
git clone https://github.com/craigz28/firmwalker.git
cd firmwalker
./firmwalker.sh /path/to/squashfs-root/ output.txt

# Checks for:
# - /etc/shadow, /etc/passwd
# - SSL/TLS keys and certs
# - Configuration files
# - Database files
# - Scripts (sh, py, pl, php)
# - Binaries with suid
# - URLs, email addresses, IP addresses
# - Shell accounts
# - Web servers
```

---

## 3. SPI Flash Dumping

For when you can't extract firmware via software — read the flash chip directly.

```bash
# Identify the flash chip on the board
# Common: Winbond W25Qxx, Gigadevice GD25Qxx, Macronix MX25Lxx
# Usually 8-pin SOIC or SOP package

# Connect with CH341A programmer (cheap USB programmer)
sudo apt install -y flashrom

# Detect the chip
sudo flashrom -p ch341a_spi

# Read the full flash
sudo flashrom -p ch341a_spi -r firmware_dump.bin

# Verify the dump reads consistently
sudo flashrom -p ch341a_spi -v firmware_dump.bin

# Write modified firmware BACK:
# THIS CAN BRICK THE DEVICE PERMANENTLY
sudo flashrom -p ch341a_spi -w modified_firmware.bin
```

### Pinout for CH341A

```
CH341A      Flash Chip (8-pin SOIC)
------      -----------------------
3.3V    ->  VCC  (Pin 8)
GND     ->  GND  (Pin 4)
MOSI    ->  MOSI/Pin 5 (SI/IO0)
MISO    ->  MISO/Pin 2 (SO/IO1)
SCLK    ->  CLK  (Pin 6)
CS      ->  CS   (Pin 1)
```

### Raspberry Pi as SPI programmer

```bash
# Enable SPI on Raspberry Pi
sudo raspi-config  # Interface Options -> SPI -> Enable

# Check SPI device
ls /dev/spidev*

# Connect: Pi 3.3V -> Chip VCC, Pi GND -> Chip GND
# Pi MOSI (GPIO10) -> Chip MOSI
# Pi MISO (GPIO9)  -> Chip MISO
# Pi SCLK (GPIO11) -> Chip CLK
# Pi CE0 (GPIO8)   -> Chip CS

# Read flash
sudo flashrom -p linux_spi:dev=/dev/spidev0.0,spispeed=2000 -r dump.bin

# Verify
sudo flashrom -p linux_spi:dev=/dev/spidev0.0,spispeed=2000 -v dump.bin
```

---

## 4. UART — Serial Console Access

UART is the most common debug interface on IoT devices. 3-4 pins on the PCB, often labeled or unpopulated.

### Identify UART pins (without specialized hardware)

```bash
# Visual clues:
# - 3 or 4 pins in a row, often labeled TX/RX/GND/VCC
# - Square pad = Pin 1 (usually VCC)
# - Often near the SoC or at the board edge

# With a multimeter:
# - Find GND: continuity to ground plane / shielding
# - Find VCC: steady 3.3V (NOT 5V — 5V will kill most SoCs)
# - Find TX: fluctuating voltage, idle high (~3.3V)
# - Find RX: similar voltage, usually next to TX

# During boot, TX toggles rapidly (boot messages)
# Tie RX to GND through a 1k resistor if you don't have a logic analyzer
```

### Connect with USB-to-UART adapter

```bash
# Hardware: FTDI FT232, CP2102, CH340G, PL2303 — all ~$5 on AliExpress
# Connection: GND->GND, TX->RX, RX->TX (crossover)
# Important: use 3.3V adapter, NOT 5V

# On Linux, find the device
ls /dev/ttyUSB*
ls /dev/ttyACM*

# Connect with screen (most reliable)
sudo screen /dev/ttyUSB0 115200
# Try other baud rates: 9600, 19200, 38400, 57600, 115200, 230400, 460800

# Or with picocom
picocom -b 115200 /dev/ttyUSB0
# Exit: Ctrl+A then Ctrl+X

# Or with minicom
sudo minicom -D /dev/ttyUSB0 -b 115200
# Exit: Ctrl+A then Q
```

### Python baud rate auto-detect

```python
#!/usr/bin/env python3
"""Auto-detect UART baud rate by looking for bootloader strings."""
import serial, sys

bauds = [9600, 19200, 38400, 57600, 115200, 230400, 460800, 921600]
device = sys.argv[1] if len(sys.argv) > 1 else "/dev/ttyUSB0"

for baud in bauds:
    try:
        ser = serial.Serial(device, baud, timeout=2)
        data = ser.read(512)
        ser.close()
        if data:
            text = data.decode("utf-8", errors="ignore")
            if any(kw in text for kw in ["U-Boot", "Linux", "Boot", "login", "busybox", "Kernel"]):
                print(f"[+] Found boot console at {baud} baud")
                print(text[:200])
                break
            print(f"[ ] {baud}: {len(data)} bytes (no boot strings)")
    except Exception as e:
        print(f"[!] {baud}: {e}")
```

### Interrupt U-Boot bootloader

```bash
# Watch the serial output during boot
# When you see "Hit any key to stop autoboot" — hit a key immediately
# Common interrupt keys: Space, Enter, Ctrl+C, Esc

# Once in U-Boot prompt:
=> printenv                        # Show all environment variables
=> printenv bootargs               # Kernel command line
=> printenv bootcmd                # Boot sequence

# Get a root shell by modifying bootargs
=> setenv bootargs console=ttyS0,115200 init=/bin/sh
=> boot

# If that doesn't work, use init=/bin/bash or single-user
=> setenv bootargs single init=/bin/sh
=> boot

# Permanently save changed environment:
=> saveenv                         # Write to flash (careful!)
```

---

## 5. JTAG / SWD — Debug Interface

JTAG (5-pin: TMS, TCK, TDI, TDO, TRST) and SWD (2-pin: SWDIO, SWCLK) give full debug control: halt CPU, read/write memory and flash, set breakpoints.

### Identify JTAG pins

```bash
# JTAGulator — hardware device that automatically identifies JTAG/SWD/UART pins
# Open source: https://github.com/grandideastudio/jtagulator

# Manual approach with multimeter:
# - TMS, TDI: typically pulled HIGH through resistor (measure ~3.3V)
# - TCK: may show clock signal
# - TDO: HIGH-Z when not active
# - TRST: optional, pulled high

# Common pin arrangements: 2x5, 2x7, or single row of 4-5 pins
# ARM Cortex headers often follow 10-pin (0.05") or 20-pin (0.1") Cortex debug connector
```

### OpenOCD — connect and debug

```bash
sudo apt install -y openocd

# List available interface configs
ls /usr/share/openocd/scripts/interface/

# List available target configs
ls /usr/share/openocd/scripts/target/

# Connect with common setup (FTDI + STM32):
openocd -f interface/ftdi/jtagkey.cfg -f target/stm32f4x.cfg

# Connect with J-Link debug probe:
openocd -f interface/jlink.cfg -f target/stm32f1x.cfg

# Connect with SWD (2-wire, ARM Cortex-M):
openocd -f interface/stlink-v2.cfg -f target/stm32f1x.cfg

# OpenOCD starts a telnet server on port 4444
telnet localhost 4444
```

### OpenOCD commands (via telnet)

```
# In telnet session:
> halt                            # Halt the CPU
> reg                             # Dump all registers
> flash banks                     # List flash banks
> flash read_bank 0 firmware.bin 0 0x100000    # Read flash to file
> dump_image firmware.bin 0x08000000 0x100000   # Alternative dump
> mdw 0x08000000 64               # Memory display word (64 words from flash)
> mdw 0x20000000 64               # Display RAM
> resume                          # Resume execution
> shutdown                        # Exit OpenOCD
```

### JTAG/SWD pinout (ARM Cortex 10-pin debug connector)

```
Pin 1:  VCC (3.3V target supply — read only)
Pin 2:  SWDIO / TMS
Pin 3:  GND
Pin 4:  SWCLK / TCK
Pin 5:  GND
Pin 6:  SWO / TDO
Pin 7:  KEY (not connected)
Pin 8:  NC / TDI
Pin 9:  GNDDetect
Pin 10: nRESET
```

---

## 6. Firmware Modification & Repacking

### Modify filesystem contents

```bash
# Extract
binwalk -Me firmware.bin
unsquashfs _firmware.bin.extracted/root.squashfs

# Make changes
# e.g., add a root user with no password
echo 'root::0:0:root:/root:/bin/sh' >> squashfs-root/etc/passwd

# Or add a backdoor init script
echo '#!/bin/sh' > squashfs-root/etc/init.d/backdoor
echo 'telnetd -l /bin/sh -p 2323' >> squashfs-root/etc/init.d/backdoor
chmod +x squashfs-root/etc/init.d/backdoor

# Repack squashfs (must match original compression)
# Check original: file root.squashfs
mksquashfs squashfs-root/ modified_root.squashfs -comp xz -noappend

# Note: mksquashfs includes all file metadata, so hash changes
# Modern devices may verify firmware signatures — this won't work on those
```

### Reassemble firmware

```bash
# This varies per device. Example for a simple layout:
# [bootloader][kernel][squashfs]
# Known original offsets from binwalk:
#   bootloader: 0x000000 - 0x040000
#   kernel:     0x040000 - 0x200000
#   rootfs:     0x200000 - end

# Extract original pieces
dd if=original.bin of=boot.bin bs=1 count=262144      # First 0x40000
dd if=original.bin of=kernel.bin bs=1 skip=262144 count=1835008  # kernel section

# Combine with modified rootfs
cat boot.bin kernel.bin modified_root.squashfs > custom_firmware.bin

# Pad to original size
SIZE=$(wc -c < original.bin)
truncate -s $SIZE custom_firmware.bin

# Flash it back (SPI programmer or via device update)
sudo flashrom -p ch341a_spi -w custom_firmware.bin
```

---

## 7. Lab Script

```bash
#!/bin/bash
# IoT firmware hacking lab
# Usage: ./firmware_lab.sh firmware_image.bin

FIRMWARE="${1}"
if [ -z "$FIRMWARE" ]; then
    echo "Usage: $0 firmware.bin"
    echo "Get sample firmware from:"
    echo "  https://github.com/danielmiessler/firmware"
    echo "  https://github.com/firmianay/IoT-vulhub"
    exit 1
fi

echo "========================================="
echo "IoT Firmware Hacking Lab"
echo "Target: $FIRMWARE"
echo "========================================="

echo -e "\n[1] File information:"
file "$FIRMWARE"
echo "Size: $(du -h "$FIRMWARE" | cut -f1)"
echo "Entropy:"
ent -b "$FIRMWARE" 2>/dev/null || echo "  (install 'ent' for entropy analysis)"

echo -e "\n[2] Strings (first 30 human-readable):"
strings "$FIRMWARE" | grep -E '.{8,}' | head -30

echo -e "\n[3] Binwalk scan:"
binwalk "$FIRMWARE" 2>/dev/null | head -40

echo -e "\n[4] Extracting with binwalk..."
binwalk -Me "$FIRMWARE" 2>/dev/null
EXTRACTED="_${FIRMWARE}.extracted"
if [ -d "$EXTRACTED" ]; then
    echo "  Extracted to: $EXTRACTED/"
    find "$EXTRACTED" -type f | head -30

    echo -e "\n[5] Searching for filesystems:"
    find "$EXTRACTED" \( -name "*.squashfs" -o -name "*.cpio" -o -name "*.jffs2" -o -name "*.ext4" -o -name "*.cramfs" \) 2>/dev/null

    echo -e "\n[6] Hardcoded credentials:"
    grep -rIE "password|passwd|username|login" "$EXTRACTED" 2>/dev/null | grep -iv "node_modules\|copyright\|license" | head -20

    echo -e "\n[7] URLs found:"
    grep -rohE "https?://[^\s\"'>]+" "$EXTRACTED" 2>/dev/null | sort -u | head -20

    echo -e "\n[8] Private keys:"
    find "$EXTRACTED" \( -name "*.key" -o -name "*.pem" -o -name "*.crt" -o -name "id_rsa" \) 2>/dev/null

    echo -e "\n[9] Shadow file:"
    find "$EXTRACTED" -name "shadow" -exec cat {} \; 2>/dev/null

    echo -e "\n[10] Init scripts:"
    find "$EXTRACTED" -path "*/init.d/*" -o -name "inittab" -o -name "rcS" 2>/dev/null
else
    echo "  Extraction produced no output directory"
fi

echo -e "\n[+] Lab complete."
```

---

## Tools Summary

| Tool | Purpose |
|---|---|
| `binwalk` | Firmware analysis, file signature detection, extraction |
| `unsquashfs` / `mksquashfs` | SquashFS extraction and creation |
| `jefferson` | JFFS2 filesystem extraction |
| `flashrom` | SPI flash chip read/write |
| `OpenOCD` | JTAG/SWD debug interface |
| `screen` / `picocom` / `minicom` | UART serial console |
| `firmwalker` | Automated IoT firmware secret scanner |
| `FACT` (Firmware Analysis and Comparison Toolkit) | Large-scale automated firmware analysis |
| `EMBA` (EMBedded Analyzer) | Comprehensive firmware security analysis |
| `strings` | Extracting readable text from binaries |

---

## Security Notes

- **Opening devices voids warranty** — know before you desolder
- **Always back up original firmware** with flashrom before modifying — one wrong bit bricks the device
- **Use 3.3V levels** — 5V on a 3.3V chip destroys the SoC instantly
- **Firmware signing** — modern devices (2020+) often verify signatures; unsigned firmware won't flash
- **Practice on old routers** — thrift store hardware is cheap and no one cares if you brick it
- **SPI clips exist** — you don't always need to desolder the chip (use a SOIC-8 test clip)
- After this lab: dump your home router's firmware and look for how many hardcoded passwords you find
