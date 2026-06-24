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
# ACR122U — USB NFC reader/writer ($40)
```

### Clone a 125kHz HID card with Proxmark

```bash
# Connect Proxmark, start client
pm3

# Read the card
lf search
# Auto-detects card type and displays data

# Read HID Prox card details
lf hid read
# Output: HID Prox, 26-bit, Facility Code 123, Card Number 4567

# Clone to a writable T5577 tag
lf hid clone -f 123 -c 4567

# Or emulate the card from Proxmark (no tag needed)
lf hid sim -f 123 -c 4567

# Write to T5577 card manually
lf t55xx writeblock 0 00148040
```

### Clone Mifare Classic with Proxmark

```bash
pm3

# Detect card
hf search

# Read UID
hf mf info

# Check default keys
hf mf chk --1k --mini -f default_keys.dic

# Nested authentication attack (if one sector key is known)
hf mf nested --1k --blk 0 -a -k FFFFFFFFFFFF

# Dump all sectors
hf mf dump --1k

# Write to a magic card (UID-changeable)
hf mf csetuid -u 04A1B2C3
hf mf restore --1k -f dumpdata.bin
```

### Clone Mifare Classic with Flipper Zero

```
Flipper Zero workflow:
1. Main Menu -> NFC
2. Read Card (hold card against Flipper)
3. Flipper attempts to read all sectors using default keys
4. If successful:
   - Save -> Emulate (Flipper acts as the badge)
   - Save -> Write to blank Mifare tag
5. If keys unknown:
   - NFC -> Detect Reader -> Flipper acts as card, captures auth attempts
   - NFC -> Mifare Classic -> Nested Attack
```

### Brute force Mifare keys

```bash
# Mifare Classic uses 48-bit keys per sector
# Default keys — try these first:
#   FFFFFFFFFFFF  (most common default)
#   A0A1A2A3A4A5  (Mifare Application Directory default B)
#   B0B1B2B3B4B5  (transport configuration)
#   000000000000  (blank)
#   D3F7D3F7D3F7  (NDEF default)

# Proxmark:
hf mf chk --1k -f default_keys.dic
# Nested attack derives all keys from one known key:
hf mf nested --1k --blk 0 -a -k <known_key>

# Flipper Zero:
# Install "MFKey32" app for brute force of recovered nonces
```

### Read RFID with cheap Arduino + RC522

```cpp
// Arduino RC522 — Basic Mifare reader
#include <SPI.h>
#include <MFRC522.h>

#define RST_PIN  9
#define SS_PIN   10

MFRC522 mfrc522(SS_PIN, RST_PIN);

void setup() {
    Serial.begin(115200);
    SPI.begin();
    mfrc522.PCD_Init();
    Serial.println("Mifare Reader Ready");
}

void loop() {
    if (!mfrc522.PICC_IsNewCardPresent()) return;
    if (!mfrc522.PICC_ReadCardSerial()) return;

    Serial.print("Card UID: ");
    for (byte i = 0; i < mfrc522.uid.size; i++) {
        Serial.print(mfrc522.uid.uidByte[i] < 0x10 ? " 0" : " ");
        Serial.print(mfrc522.uid.uidByte[i], HEX);
    }
    Serial.println();

    MFRC522::MIFARE_Key key;
    for (byte i = 0; i < 6; i++) key.keyByte[i] = 0xFF;

    byte trailerBlock = 3;
    byte buffer[18];
    byte size = sizeof(buffer);

    if (mfrc522.PCD_Authenticate(MFRC522::PICC_CMD_MF_AUTH_KEY_A, trailerBlock, &key, &(mfrc522.uid)) == MFRC522::STATUS_OK) {
        Serial.println("Auth OK — default key used!");
        if (mfrc522.MIFARE_Read(0, buffer, &size) == MFRC522::STATUS_OK) {
            Serial.print("Block 0: ");
            for (byte i = 0; i < 16; i++) {
                Serial.print(buffer[i] < 0x10 ? " 0" : " ");
                Serial.print(buffer[i], HEX);
            }
            Serial.println();
        }
    } else {
        Serial.println("Auth failed — custom key");
    }

    mfrc522.PICC_HaltA();
    mfrc522.PCD_StopCrypto1();
    delay(2000);
}
```

---

## 2. Lock Picking Fundamentals

### Required tools

```
Tension wrench (torsion tool) — applies rotational force to the plug
Hook pick — lifts individual pins one at a time
Rake pick — sets multiple pins simultaneously through rapid motion
City rake — jiggles pins quickly (L-rake or W-rake)
Half-diamond — general purpose, good for single pin picking
Snake rake — rapid pin setting on cheaper locks
```

### The binding order principle

```
1. Insert tension wrench at bottom of keyway, apply light torque (like holding a pencil)
2. Insert hook pick, feel each pin stack for resistance
3. The pin that resists most (doesn't spring back) is "binding" — lift it
4. Lift the binding pin until you hear/feel a click (driver pin clears shear line)
5. The core rotates slightly (~1 degree), next pin binds
6. Repeat steps 3-5 until all pins are set
7. Core rotates fully — lock opens
```

### Common lock types

| Lock Type | Skill Level | Time to Pick |
|---|---|---|
| **Master Lock #3** (padlock) | Beginner | 30s-5min |
| **Kwickset pin tumbler** | Beginner | 1-10min |
| **Schlage pin tumbler** | Intermediate | 5-20min |
| **Abus padlock** | Intermediate | 5-30min |
| **American 1100** (serrated/spool) | Advanced | 10min-1hr |
| **Medeco** (high security, sidebar) | Expert | Hours+ |
| **Disc detainer** (bike locks, Abloy) | Specialized tool | Needs special pick |
| **Wafer lock** (cabinets, older cars) | Beginner | 30s-2min |
| **Tubular lock** (vending machines) | Needs tubular pick | 1-5min |

### Pin positions — Anatomy of a pin tumbler lock

```
                     Spring
                       |
                     Driver pin
                       |
           ------ Shear line ------
                       |
                     Key pin
                       |
        _________Plug bottom_________
        |                           |
        |         Keyway            |
        |___________________________|
```

Without key: driver pins cross shear line (locked)
With correct key: all key pins align at shear line (unlocked)

### Picking technique — detailed steps

```
1. TENSION: Insert tension wrench, apply pressure like holding a water droplet
   - Too much: pins bind too hard, can't lift them
   - Too little: no binding, can't find the binding pin

2. FIND BINDING PIN: Insert hook, slide to back, lift each pin in sequence
   - Binding pin feels stiff (no spring give)
   - Non-binding pins feel springy (push up and bounce back)

3. SET THE PIN: Slowly increase pressure until click
   - If you hear a "click" and the core moves slightly -> pin is set
   - If you hear multiple clicks -> overset (release tension, start over)

4. MOVE TO NEXT: After each click, slightly adjust tension
   - Release pressure momentarily if no pin binds (anti-pick spool pin)
   - Repeat binding pin search

5. OPEN: When all pins are set, the plug rotates freely

Raking (faster, less precise):
1. Light-to-medium tension
2. Insert rake to back of keyway
3. Rapidly jiggle in and out while varying angle
4. Pins set randomly until open
5. Works on cheap locks (Master #3), rarely on security pins
```

### Dealing with security pins

```
Spool pins: Counterfeit click, core counter-rotates
  -> Release tension slightly when you feel counter-rotation
  -> Let core rotate back, then continue lifting

Serrated pins: Multiple small clicks per pin
  -> Set one click at a time, count clicks carefully
  -> True set click: core moves slightly. Serration click: core doesn't move.

Mushroom pins: Similar to spool but more pronounced
  -> Very light tension, let pin guide you
```

---

## 3. Practice with a Clear Lock

```
Recommended practice setup:
1. Buy a "practice clear padlock" ($10-15)
   -> Transparent, see all pins moving
2. Buy a progressive pin set (Sparrows Progressive Locks)
   -> Start with 2 pins, progress to 6
3. Buy a repinnable lock (Sparrows Revolver)
   -> Change pin configurations, practice security pins

Progression:
  Day 1: 2 standard pins in clear lock
  Day 2: 3 standard pins
  Day 3: 4 standard pins
  Day 4: 5 standard pins + 1 spool
  Day 5: All security pins (spools + serrated)
```

---

## 4. Bypass Techniques (No Picking)

### Bumping

```
1. Obtain a "bump key" cut to maximum depth (99999) for target keyway
2. Insert bump key, pull back one pin position
3. Apply moderate rotational tension
4. Strike the key head sharply with a bump hammer
5. Impact forces all driver pins above shear line momentarily
6. Plug rotates freely during the moment pins are above shear line
Works on: Most residential non-bump-resistant locks
```

### Shimming

```
1. Use a thin metal shim (cut from a soda can or feeler gauge)
2. Insert between latch bolt and strike plate in door gap
3. Slide down until you contact the latch
4. Push the latch bolt back into the door
5. Door opens without retracting the dead latch
Works on: Spring latches without deadlocking plunger, not deadbolts
```

### Credit card / plastic bypass

```
1. Slide a flexible but sturdy card between door and frame at latch height
2. Angle card toward the latch bolt (curved side faces you)
3. Push card against the angled face of the latch
4. Latch retracts into the door
Works on: Spring latches with >1mm gap, inward-opening doors only
Requires: Gap between door and frame large enough for the card
```

### Bypass tools reference

```
"Jiggler keys" — Pre-cut keys that fit many warded/pin tumbler locks
"Lishi tools" — 2-in-1 decoder + pick (brand-specific: SC1, KW1, etc.)
"Snap guns" — Spring-loaded pick that strikes all pins simultaneously
"Electric pick guns" — Rapid vibration (battery powered)
"Plug spinner" — Rotates plug even if picked in wrong direction
"Under door tool" — Reach under door, pull interior handle
```

---

## 5. Full Lab Script

```bash
#!/bin/bash
# physical_security_lab.sh

echo "========================================="
echo "Physical Security Lab"
echo "========================================="

# 1. RFID equipment check
echo ""
echo "[1] RFID tools:"
echo "  Proxmark 3:     https://proxmark.com"
echo "  Flipper Zero:   https://flipperzero.one"
echo "  Chameleon Ultra: https://github.com/RfidResearchGroup/ChameleonUltra"
echo "  RC522 reader:   ~$5 on AliExpress (Arduino required)"
echo "  ACR122U:        ~$40 (USB NFC reader/writer)"
echo ""

# 2. Detect connected RFID hardware
echo "[2] Connected RFID readers:"
if lsusb 2>/dev/null | grep -qi "nfc\|rfid\|proxmark\|flipper\|acr122\|pn532"; then
    lsusb 2>/dev/null | grep -i "nfc\|rfid\|proxmark\|flipper\|acr122\|pn532"
else
    echo "  No USB RFID reader detected"
fi

if command -v pm3 &>/dev/null; then
    echo "  pm3 client found — Proxmark 3 ready"
elif command -v proxmark3 &>/dev/null; then
    echo "  proxmark3 found — Proxmark 3 ready"
fi

# 3. Lock picking equipment guide
echo ""
echo "[3] Lock picking tools:"
echo "  Beginner:   Sparrows Kick Start ($30)"
echo "  Full kit:   Sparrows Tuxedo ($50)"
echo "  Practice:   Sparrows Progressive Locks ($20 each)"
echo "  Clear lock: Amazon/Covert Instruments ($10-15)"
echo "  Advanced:   Peterson Hooks, Multipick ($80+)"
echo ""

# 4. Online resources
echo "[4] Learning resources:"
echo "  LockPickingLawyer (YouTube)   — Expert picks, tool reviews"
echo "  BosnianBill (YouTube)         — Educational lock picking"
echo "  /r/lockpicking (Reddit)       — Community, belt ranking system"
echo "  Toool.us (The Open Organisation Of Lockpickers)"
echo ""

# 5. Pin tumbler anatomy diagram
echo "[5] Pin tumbler anatomy:"
echo ""
echo "        BIBLE (top of lock housing)"
echo "        ==========================="
echo "        |  S  |  S  |  S  |  S  |  S   <-- Springs"
echo "        | [D] | [D] | [D] | [D] | [D]  <-- Driver pins"
echo "        ====== SHEAR LINE ============"
echo "        | [K] | [K] | [K] | [K] | [K]  <-- Key pins"
echo "        ====== PLUG =================="
echo "        |         K E Y W A Y         |"
echo "        =============================="
echo ""
echo "  With correct key: All pins align at shear line -> plug rotates free"
echo "  Without key:     Driver pins block rotation -> locked"
echo "  Pin 1 (tip) = first to enter keyway, Pin 5 (bow) = closest to key handle"
echo ""

# 6. Practice steps
echo "[6] Practice steps (do these in order):"
echo "  1. Buy a clear practice padlock ($10-15)"
echo "  2. Start with 2-3 pins inserted only"
echo "  3. Light tension (~weight of a coin), find binding pin, lift until click"
echo "  4. Progress to 4, 5, 6 standard pins"
echo "  5. Add security pins (spool first, then serrated)"
echo "  6. Try real locks — only your own!"
echo ""
echo "  RULE: Never pick a lock you don't own or lack written permission"
echo "  RULE: Never pick a lock you rely on (you might damage it)"
echo "  RULE: Check local laws on lock pick possession"
echo ""
echo "[+] Lab complete. Buy a clear lock and a basic pick set."
```

---

## Tools & Cost Summary

| Tool | Purpose | Approx Cost |
|---|---|---|
| **Proxmark 3 Easy** | Read/clone/emulate LF+HF RFID | $60-100 (clone) |
| **Proxmark 3 RDV4** | Premium RFID tool | $150-300 |
| **Flipper Zero** | RFID, NFC, IR, GPIO, iButton, Sub-GHz | $169 |
| **Chameleon Ultra** | RFID emulation (13.56MHz) | $60 |
| **RC522 + Arduino Nano** | Basic 13.56MHz reader/writer | $8-12 total |
| **ACR122U** | USB NFC reader/writer | $35-45 |
| **T5577 writable tags** | LF clone tags | $0.50-2 each |
| **Magic Mifare cards** | UID-changeable HF tags | $1-3 each |
| **Lock pick set** | Picking tools (beginner) | $20-50 |
| **Clear practice lock** | Learn picking visually | $10-15 |
| **Bump hammer** | Lock bumping | $10-20 |
| **Lishi tools** | Wafer/disc decoder picks | $30-60 each |

---

## Defense Against Physical Attacks

| Defense | Stops |
|---|---|
| **Mifare DESFire / iCLASS SE** | RFID cloning (encrypted, mutual auth) |
| **Multi-factor auth** (PIN + badge) | Stolen badge alone not enough |
| **Bump-resistant cylinders** (sidebars) | Lock bumping |
| **Medeco / Mul-T-Lock / ASSA** | Picking (not impossible, but very slow) |
| **Deadbolts** (not spring latches) | Credit card / shim attacks |
| **Anti-shim plates / dead latch plunger** | Shimming |
| **Electric strikes with REX sensors** | Tailgating detection |
| **Access logs + alerts** | Detect after-hours access |
| **Tamper-evident seals** | Detect physical tampering |
| **Motion-sensor cameras** | Deterrence + evidence |

---

## Legal & Security Notes

- **Practicing on your own locks is legal** in most jurisdictions
- **Possessing lock picks** is legal in most places (intent matters — don't carry with burglary tools)
- **RFID cloning of badges you own** is fine; cloning access badges to buildings you don't own is a crime
- **Lock picking is a skill, not a crime** — locksmiths, pentesters, and hobbyists all do it legally
- **Never pick a lock that you don't own** or don't have written permission to pick
- After this lab: buy a clear lock and a basic pick set — 10 minutes of practice teaches more than 100 pages of theory
