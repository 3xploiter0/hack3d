# IoT & Firmware Hacking — Lab

## Overview

IoT devices are everywhere and often have minimal security. Dump firmware, extract filesystems, find hardcoded secrets, identify debug interfaces, and reverse engineer the boot process. All against **your own devices**.

---

## 1. Firmware Extraction

### From firmware update files

```bash
# Download firmware from vendor website
wget http://vendor.com/firmware/fw_version.bin

# Check file type
file fw_version.bin
binwalk fw_version.bin

# Extract filesystem
binwalk -e fw_version.bin

# Browse the extracted filesystem
ls _fw_version.bin.extracted/
cat _fw_version.bin.extracted/etc/passwd 2>/dev/null
cat _fw_version.bin.extracted/etc/shadow 2>/dev/null
```

### Common firmware formats

```bash
# TRX (Broadcom routers)
binwalk -e firmware.trx

# CHK (OpenWrt)
binwalk -e firmware.chk

# Encrypted firmware — look for keys in other files
# The encryption key might be in GPL source code
```

### Manual extraction with dd

```bash
# Find offset of filesystem in firmware
binwalk firmware.bin

# Skip header and extract
dd if=firmware.bin of=rootfs.squashfs bs=1 skip=OFFSET

# Mount squashfs
unsquashfs rootfs.squashfs
```

---

## 2. UART — Serial Console Access

UART is the most common debug interface on IoT devices.

### Identify UART pins

```bash
# Visual inspection: 3-4 pins near the SoC
# Pinout typically: VCC, GND, TX, RX
# Use a multimeter:
#   - VCC: 3.3V constant
#   - GND: 0V (ground plane)
#   - TX: 3.3V fluctuating (idle high)
#   - RX: 3.3V (input)
```

### Connect to UART

```bash
# Hardware: USB-to-UART adapter (FTDI, CP2102, CH340G)
# Connect: GND→GND, TX→RX, RX→TX (cross over)

# Find the serial device
ls /dev/ttyUSB*

# Connect at common baud rates
sudo screen /dev/ttyUSB0 115200
# Try: 9600, 19200, 38400, 57600, 115200
```

### Baud rate detection

```bash
# Auto-detect baud rate
python3 << 'EOF'
import serial

for baud in [9600, 19200, 38400, 57600, 115200, 230400]:
    try:
        ser = serial.Serial("/dev/ttyUSB0", baud, timeout=1)
        data = ser.read(100)
        if len(data) > 0 and b"Boot" in data or b"U-Boot" in data:
            print(f"Found: {baud}")
        ser.close()
    except:
        pass
EOF
```

### Interrupt bootloader

```bash
# When connected via UART, press keys during boot
# Common interrupts: Enter, Space, Ctrl+C, Esc
# If you interrupt U-Boot:
#   => printenv (show environment variables)
#   => setenv bootargs init=/bin/sh
#   => boot (get root shell)
```

---

## 3. SPI Flash — Direct Memory Access

For reading firmware when software dumping isn't possible.

```bash
# Hardware: SPI programmer (CH341A, Raspberry Pi)

# Detect the flash chip
sudo flashrom -p ch341a_spi

# Read firmware
sudo flashrom -p ch341a_spi -r firmware_dump.bin

# Write firmware (modified)
sudo flashrom -p ch341a_spi -w modified_firmware.bin
```

### Raspberry Pi as SPI programmer

```bash
# Connect: Pi GPIO → Flash chip
# 3.3V → VCC, GND → GND, MOSI → MOSI, MISO → MISO, SCLK → CLK, CE0 → CS

# Enable SPI
sudo raspi-config
# Interface Options → SPI → Enable

# Read flash
sudo flashrom -p linux_spi:dev=/dev/spidev0.0 -r dump.bin
```

---

## 4. JTAG/SWD — Debug Interface

JTAG gives full control over the CPU — debug, halt, read/write memory.

### Identify JTAG pins

```bash
# Common pinouts: TMS, TCK, TDI, TDO, GND, VCC
# Use JTAGulator or a multimeter + logic analyzer

# Probe with a multimeter:
# TMS — pulled up to VCC through resistor
# TCK — clock signal
# TDO — outputs data (catch with logic analyzer)
```

### OpenOCD — debug via JTAG

```bash
# Install OpenOCD
sudo apt install -y openocd

# Connect and debug
openocd -f interface/ftdi/jtagkey.cfg -f target/stm32f4x.cfg

# In telnet (localhost:4444):
# halt
# flash read_bank 0 firmware.bin 0 0x100000
# dump_image firmware.bin 0x08000000 0x100000
```

### SWD (Serial Wire Debug)

```bash
# Only needs SWDIO + SWCLK (2 pins instead of 5)
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg
```

---

## 5. Filesystem Analysis

### Extract and explore

```bash
# After extracting firmware with binwalk
cd _firmware.bin.extracted/

# Look for squashfs filesystems
find . -name "*.squashfs" -exec unsquashfs -d /tmp/rootfs {} \;

# Explore the filesystem
cd /tmp/rootfs
ls -la
cat /tmp/rootfs/etc/shadow
cat /tmp/rootfs/etc/passwd
```

### Find hardcoded secrets

```bash
# Search for credentials
grep -r "password" /tmp/rootfs/ 2>/dev/null
grep -r "admin" /tmp/rootfs/ 2>/dev/null
grep -r "token" /tmp/rootfs/ 2>/dev/null
grep -r "api_key" /tmp/rootfs/ 2>/dev/null
grep -r "secret" /tmp/rootfs/ 2>/dev/null

# Search for private keys
find /tmp/rootfs -name "*.key" -o -name "*.pem" -o -name "id_rsa" 2>/dev/null

# Search for hardcoded IPs/domains
grep -rohE "([0-9]{1,3}\.){3}[0-9]{1,3}" /tmp/rootfs/ 2>/dev/null | sort -u
grep -rohE "https?://[^\"']+" /tmp/rootfs/ 2>/dev/null | sort -u
```

### Check init scripts

```bash
cat /tmp/rootfs/etc/inittab
cat /tmp/rootfs/etc/init.d/rcS
cat /tmp/rootfs/etc/init.d/boot
ls -la /tmp/rootfs/etc/init.d/
```

---

## 6. Firmware Modification & Repacking

### Modify a configuration

```bash
# Extract, modify, repack
binwalk -e firmware.bin
unsquashfs _firmware.bin.extracted/root.squashfs

# Modify the filesystem
echo "root::0:0:root:/root:/bin/sh" >> squashfs-root/etc/passwd

# Repack squashfs
mksquashfs squashfs-root modified_root.squashfs -comp xz

# Rebuild firmware
# Combine bootloader + kernel + new rootfs
cat boot.bin kernel.bin modified_root.squashfs > modified_firmware.bin
```

### Flashing modified firmware

```bash
# Via web interface (if no signature check)
# Upload modified_firmware.bin through admin panel

# Via SPI programmer
sudo flashrom -p ch341a_spi -w modified_firmware.bin

# Via U-Boot (TFTP)
# setenv serverip 192.168.1.5
# setenv ipaddr 192.168.1.10
# tftp 0x82000000 modified_firmware.bin
# flash write 0x9F000000 ${fileaddr} ${filesize}
```

---

## 7. Exploiting Common IoT Vulnerabilities

### Default credentials

```bash
# Common IoT default creds
# admin/admin, admin/1234, root/root
# root/123456, admin/password
# Check routerpwn.com for device-specific defaults
```

### Command injection

```bash
# IoT web interfaces often pass user input to system()
# Test these parameters:
curl "http://device/admin/ping?addr=127.0.0.1;id"
curl "http://device/admin/traceroute?addr=127.0.0.1|cat /etc/shadow"
```

### No authentication on APIs

```bash
# Many IoT devices expose APIs without auth
curl http://device/reboot
curl http://device/restore_factory
curl http://device/update_firmware
```

---

## 8. Full Lab Script

```bash
#!/bin/bash
# IoT firmware hacking lab

FIRMWARE=$1
if [ -z "$FIRMWARE" ]; then
    echo "Usage: $0 firmware.bin"
    echo "Get sample firmware from: https://github.com/danielmiessler/firmware"
    exit 1
fi

echo "========================================="
echo "IoT Firmware Hacking Lab"
echo "Firmware: $FIRMWARE"
echo "========================================="

# 1. File analysis
echo ""
echo "[1] File info:"
file $FIRMWARE

# 2. Binwalk
echo ""
echo "[2] Binwalk scan:"
binwalk $FIRMWARE 2>/dev/null | head -30

# 3. Extract
echo ""
echo "[3] Extracting..."
binwalk -e $FIRMWARE 2>/dev/null
EXTRACTED="_${FIRMWARE}.extracted"
if [ -d "$EXTRACTED" ]; then
    echo "[+] Files extracted to $EXTRACTED"
    ls -la $EXTRACTED/
fi

# 4. Find squashfs
echo ""
echo "[4] Searching for filesystems..."
find $EXTRACTED -name "*.squashfs" -o -name "*.cpio" -o -name "*.jffs2" 2>/dev/null

# 5. Search for secrets
echo ""
echo "[5] Searching for hardcoded secrets..."
if [ -d "$EXTRACTED" ]; then
    grep -r "password\|admin\|root\|secret\|token" $EXTRACTED/ 2>/dev/null | head -20
    
    echo ""
    echo "[6] Found URLs:"
    grep -rohE "https?://[^\"']+" $EXTRACTED/ 2>/dev/null | sort -u | head -20
    
    echo ""
    echo "[7] Found IPs:"
    grep -rohE "([0-9]{1,3}\.){3}[0-9]{1,3}" $EXTRACTED/ 2>/dev/null | sort -u | head -20
    
    echo ""
    echo "[8] SSL keys:"
    find $EXTRACTED -name "*.key" -o -name "*.pem" -o -name "*.crt" 2>/dev/null
fi

echo ""
echo "[+] Lab complete."
```

---

## Tools Summary

| Tool | Purpose |
|---|---|
| `binwalk` | Firmware analysis and extraction |
| `unsquashfs` / `mksquashfs` | Squashfs filesystem manipulation |
| `flashrom` | SPI flash read/write |
| `OpenOCD` | JTAG/SWD debugging |
| `screen` / `picocom` | UART serial console |
| `strings` | Extract readable strings from binaries |
| `firmware-mod-kit` | Extract and rebuild firmware |
| `JTAGulator` | Identify JTAG/SWD/UART pinouts |

---

## Security Notes

- **Opening devices voids warranty** — be aware before desoldering
- **SPI flashing can brick devices** — back up original firmware first
- **Firmware modification** may fail signature checks on modern devices
- **Always practice on old/disposable devices** — routers from thrift stores are perfect
- After this lab: audit your home IoT devices for default credentials and exposed debug interfaces
