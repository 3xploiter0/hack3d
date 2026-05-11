# Physical Security — RFID & Lock Picking — Lab

## Overview

Physical security is the last line of defense — once someone has physical access, all digital security is irrelevant. This lab covers RFID badge cloning and lock picking fundamentals. All against your **own locks and badges**.

---

## 1. RFID Badge Cloning

### Types of RFID cards

| Frequency | Type | Common Use | Cloneable? |
|---|---|---|---|
| 125 kHz | Low Frequency (LF) | Old access control, HID Prox, EM4102 | Yes — read/write |
| 13.56 MHz | High Frequency (HF) | Mifare Classic, DESFire, iCLASS | Yes (Classic), No (DESFire) |
| 860-960 MHz | UHF | Long-range, vehicle access | Yes |
| NFC | 13.56 MHz subset | Phone-based access, payments | Yes (some) |

### Hardware needed

```bash
# Proxmark 3 — universal RFID tool ($150-300)
# Flipper Zero — multipurpose hacker tool ($169)
# Chameleon Ultra — RFID emulator ($60)
# RC522 + Arduino — cheap 13.56MHz ($5)
```

### Clone a 125kHz HID card with Proxmark

```bash
# Read the card
lf search

# Save the tag data
lf hid read
# Output: HID Prox, 26-bit, Facility Code 123, Card Number 4567

# Clone to a writable T5577 tag
lf hid clone -f 123 -c 4567

# Or write to Proxmark for emulation
lf hid sim -f 123 -c 4567
```

### Clone Mifare Classic with Flipper Zero

```bash
# Read the card
# Flipper → NFC → Read
# Flipper will attempt to read all sectors using default keys

# If fully readable:
# Save → Emulate (Flipper acts as the badge)
# Or Save → Write to blank Mifare tag
```

### Brute force Mifare keys

```bash
# Mifare Classic uses 48-bit keys per sector
# Default keys are known:
#   FFFFFFFFFFFF
#   A0A1A2A3A4A5
#   B0B1B2B3B4B5

# With Proxmark:
hf mf mifare  # Nested authentication attack
# If one sector key is known, all others can be derived

# With Flipper:
# NFC → Detect Reader → Flipper acts as card, captures auth attempts
# NFC → Mifare Classic → Nested Attack
```

---

## 2. Lock Picking Fundamentals

### Required tools

```bash
# Tension wrench (torsion tool) — applies rotational force
# Hook pick — lifts pins one by one
# Rake pick — sets multiple pins at once
# City rake — jiggles pins quickly
# Half-diamond — general purpose
# Snake rake — rapid pin setting
```

### The binding order principle

```
1. Insert tension wrench at bottom of keyway, apply light torque
2. Insert hook pick, feel for the first binding pin
3. Lift the binding pin until you hear/feel a click
4. The core rotates slightly, next pin binds
5. Repeat until all pins are set
6. Core rotates fully — lock opens
```

### Common lock types

| Lock Type | Skill Level | Time to Pick |
|---|---|---|
| **Master Lock #3** (padlock) | Beginner | 30s-5min |
| **Kwickset pin tumbler** | Beginner | 1-10min |
| **Schlage pin tumbler** | Intermediate | 5-20min |
| **Abus padlock** | Intermediate | 5-30min |
| **American 1100** | Advanced | 10min-1hr |
| **Medeco** (high security) | Expert | Hours+ |
| **Disc detainer** | Specialized tool | Needs special pick |
| **Wafer lock** | Beginner | 30s-2min |

### Pin positions

```
                     ---
                    |   |  <-- Driver pins (spring-loaded)
                    |   |
Pin 5  ------------|   |------------
Pin 4  ------------|   |------------
Pin 3  ------------|   |------------
Pin 2  ------------|   |------------
Pin 1  ------------|   |------------
                    |   |  <-- Key pins (varying lengths)
                     ---
                         <-- Shear line (where plug rotates)
```

### Picking technique

```bash
# Step-by-step:
# 1. Light tension — enough to bind pins but light enough they can move
# 2. Find binding pin — the one that resists movement most
# 3. Push up until click — the driver pin passes the shear line
# 4. Release pressure slightly — check if another pin binds
# 5. Repeat — set each pin in order of binding
# 6. Open — core turns freely

# Raking (faster, less precise):
# 1. Medium tension
# 2. Insert rake, rapidly jiggle in and out
# 3. Pins set randomly until open
# 4. Works on cheap locks, rarely on quality ones
```

---

## 3. Practice with a Clear Lock

```bash
# Buy a "practice clear padlock" ($10-15 on Amazon)
# It's transparent so you can see pins moving
# Start with this before real locks

# Progressive pin locks (remove pins to make easier)
# Start with 3 pins, then 4, then 5, then 6
```

---

## 4. Bypass Techniques (No Picking)

### Bumping

```bash
# Insert a "bump key" (key cut to maximum depth on all positions)
# Strike the key with a hammer while applying tension
# The impact forces all pins above the shear line
# Works on many residential locks
```

### Shimming

```bash
# Use a thin piece of metal (shim) between latch and strike plate
# Slides past the locking mechanism without retracting the latch
# Works on spring-loaded latches, not deadbolts
```

### Credit card attacks

```bash
# Slide a flexible card between the door and the frame
# Push the latch bolt back
# Works on spring latches with gaps > 1mm
```

### Lock bypass tools

```bash
# "Jiggler keys" — pre-cut keys that fit many locks
# "Lishi tools" — 2-in-1 decoder/pick
# "Combo picks" — automated pick guns ($20)
# "Electric pick guns" — rapid vibration ($30-50)
```

---

## 5. Full Lab Script

```bash
#!/bin/bash
# Physical security lab

echo "========================================="
echo "Physical Security Lab"
echo "========================================="

# 1. RFID equipment check
echo ""
echo "[1] RFID tools:"
echo "  Proxmark 3:     https://proxmark.com"
echo "  Flipper Zero:   https://flipperzero.one"
echo "  Chameleon Ultra: https://github.com/RfidResearchGroup/ChameleonUltra"
echo "  RC522 reader:   $5 on AliExpress"
echo ""

# 2. Lock picking equipment
echo "[2] Lock picking tools:"
echo "  Beginner set:    Sparrows Kick Start ($30)"
echo "  Full set:        Sparrows Tuxedo ($50)"
echo "  Practice locks:  Sparrows Progressive ($20)"
echo "  Clear lock:      Amazon $10"
echo ""

# 3. Test RFID reader
echo "[3] Checking for NFC/RFID reader..."
if lsusb | grep -qi "nfc\|rfid\|proxmark\|flipper\|acr122"; then
    echo "  USB RFID reader detected"
    # Try to read if Proxmark
    if command -v pm3 &>/dev/null; then
        echo "  Proxmark3 detected"
        echo "  Run: pm3 -> lf search (125kHz) or hf search (13.56MHz)"
    fi
else
    echo "  No NFC/RFID reader detected"
    echo "  Flipper Zero can work standalone"
fi

# 4. Lock picking tutorial
echo ""
echo "[4] Pin tumbler anatomy:"
cat << 'EOF'
Position:    5  4  3  2  1
Spring:     |  |  |  |  |
Driver pin: |  |  |  |  |
Key pin:    |  |  |  |  |
             ------------
               Shear line
               Keyway
EOF

echo ""
echo "[5] Practice steps:"
echo "  1. Buy a clear practice lock"
echo "  2. Start with 3 pins inserted"
echo "  3. Light tension, set pins in binding order"
echo "  4. Progress to 4, 5, 6 pins"
echo "  5. Try real locks (your own, not others')"

echo ""
echo "[+] Lab complete."
```

---

## Tools & Cost Summary

| Tool | Purpose | Cost |
|---|---|---|
| **Proxmark 3** | Read/clone/emulate all RFID | $150-300 |
| **Flipper Zero** | RFID, NFC, IR, GPIO, iButton | $169 |
| **Chameleon Ultra** | RFID emulation (13.56MHz) | $60 |
| **RC522 + Arduino** | Basic 13.56MHz reader | $5 |
| **Lock pick set** | Picking tools | $20-50 |
| **Clear practice lock** | Learn picking | $10 |
| **Bump hammer** | Lock bumping | $10 |
| **Lishi tools** | Wafer/disc decoder picks | $30-60 |

---

## Defense Against Physical Attacks

| Defense | Stops |
|---|---|
| **Mifare DESFire / iCLASS SE** | RFID cloning (encrypted) |
| **Multi-factor auth** (PIN + badge) | Stolen badge alone not enough |
| **Bump-resistant cylinders** | Lock bumping |
| **Medeco / Mul-T-Lock** | Picking (not impossible, but very slow) |
| **Deadbolts** (not spring latches) | Credit card / shim attacks |
| **Electric strikes with REX sensors** | Tailgating detection |
| **Access logs** | Detect after-hours access |
| **Tamper-evident seals** | Detect physical tampering |

---

## Legal & Security Notes

- **Practicing on your own locks is legal** in most jurisdictions
- **Possessing lock picks** is legal in most places (intent matters — don't carry with burglary tools)
- **RFID cloning of badges you own** is fine; cloning access badges to buildings you don't own is a crime
- **Lock picking is a skill, not a crime** — locksmiths, pentesters, and hobbyists all do it legally
- **Never pick a lock that you don't own** or don't have written permission to pick
- After this lab: buy a clear lock and a basic pick set — 10 minutes of practice teaches more than 100 pages of theory
