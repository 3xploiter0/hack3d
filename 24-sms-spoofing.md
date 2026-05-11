# SMS Spoofing — Local Lab

## Overview

SMS spoofing is sending a text message that appears to come from someone else's number. This lab covers several methods, all to be used on your **own phone only**.

**WARNING: SMS spoofing to trick others is illegal. Test on yourself only.**

---

## 1. How SMS Spoofing Works

SMS sender IDs (the "From" field) are not cryptographically authenticated by the SS7 protocol. The SMS gateway decides what sender ID to put. If you control the gateway, you can put anything.

Modern networks have some protections, but these methods still work:

1. **Email-to-SMS gateways** — carriers let you email a phone number as an SMS
2. **SMSC / SS7 abuse** — directly connect to a carrier's SMS center
3. **Online gateways** — API-based services (Twilio, etc.) — require verification
4. **GSM modem + custom firmware** — spoof the sender ID at the hardware level

---

## 2. Method 1 — Email-to-SMS Gateway

Carriers provide email addresses that forward to SMS. You can spoof the sender by forging the email's From header.

### Carrier gateway formats

| Carrier | Email-to-SMS address |
|---|---|
| T-Mobile | `number@tmomail.net` |
| Verizon | `number@vtext.com` |
| AT&T | `number@txt.att.net` |
| Sprint | `number@messaging.sprintpcs.com` |

### Send a spoofed SMS via email

```bash
# Install sendmail or use swaks
sudo apt install -y swaks

# Send SMS that appears to come from "Mom"
swaks --to 5551234567@tmomail.net \
      --from "mom@gmail.com" \
      --header "Subject: " \
      --body "Hey honey, pick up milk"

# Send from a fake name
swaks --to 5551234567@vtext.com \
      --from "boss@company.com" \
      --header "Subject: " \
      --body "Meeting moved to 3pm"
```

The recipient sees: "From: Mom" or "From: Boss" depending on carrier.

### Send via Python

```python
import smtplib
from email.mime.text import MIMEText

carrier_gateways = {
    "tmobile": "tmomail.net",
    "verizon": "vtext.com",
    "att": "txt.att.net",
}

def send_spoofed_sms(number, carrier, spoofed_from, message):
    gateway = f"{number}@{carrier_gateways[carrier]}"
    msg = MIMEText(message)
    msg["From"] = spoofed_from
    msg["To"] = gateway
    msg["Subject"] = ""

    with smtplib.SMTP("localhost", 25) as server:
        server.sendmail(spoofed_from, [gateway], msg.as_string())

send_spoofed_sms("5551234567", "verizon", "boss@company.com", "Meeting at 3pm")
```

---

## 3. Method 2 — Twilio (Legitimate API)

Twilio verifies sender numbers but you can use your own verified number to send to yourself.

```bash
pip install twilio
```

```python
from twilio.rest import Client

account_sid = "your_sid"
auth_token = "your_token"
client = Client(account_sid, auth_token)

message = client.messages.create(
    body="This is a test",
    from_="+15551234567",  # Your Twilio verified number
    to="+15559876543"      # Your phone
)
```

This is for learning how SMS APIs work — not true spoofing since the sender is your real number.

---

## 4. Method 3 — GSM Modem + AT Commands

With a USB GSM modem (SIM800L, Huawei E3372, etc.) and a SIM card, you can send SMS via AT commands.

```bash
# Connect modem
sudo apt install -y minicom picocom

# Check modem device
ls /dev/ttyUSB*

# Open serial connection
sudo picocom -b 9600 /dev/ttyUSB0
```

### AT commands to send SMS

```
AT+CMGF=1                    # Set SMS mode to text
AT+CMGS="+15551234567"      # Set recipient number
> Hello from my modem        # Message body
<Ctrl+Z>                     # Send (ASCII 26)
```

### Spoof the sender with a custom SMSC number

Some modems allow setting a custom SMSC number before sending:

```
AT+CSCA="+15559876543",145  # Set custom SMSC (spoofed sender)
AT+CMGF=1
AT+CMGS="+15551234567"
> Spoofed message
<Ctrl+Z>
```

This only works if the carrier allows SMSC override (most don't anymore on modern networks).

### Automate with Python

```python
import serial

ser = serial.Serial("/dev/ttyUSB0", 9600, timeout=1)

def send_sms(number, message):
    ser.write(b"AT+CMGF=1\r")
    ser.write(f'AT+CMGS="{number}"\r'.encode())
    ser.write(message.encode() + b"\x1A")

send_sms("+15551234567", "Hello from Python modem")
```

---

## 5. Method 4 — Online SMS Gateways (Unverified)

Several online services allow SMS sending with custom sender IDs (often used for marketing). These are typically paid and may require verification:

- https://www.bulksms.com
- https://www.clickatell.com
- https://www.smsglobal.com

They accept API calls and let you set an alphanumeric sender ID:

```bash
curl -X POST https://api.bulksms.com/v1/messages \
  -u "username:password" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "+15551234567",
    "body": "This is a spoofed message",
    "from": "BankAlert"
  }'
```

The recipient sees "From: BankAlert."

---

## 6. Method 5 — SS7 Attack (Advanced, Requires Carrier Access)

SS7 is the protocol telephone networks use to route SMS. If you can reach an SS7 node, you can:

- Send SMS with any sender ID
- Intercept SMS (2FA codes)
- Track phone location

This requires:
- A connection to an SS7 network (via SIGTRAN or leased line)
- An SS7 stack library
- A carrier that hasn't properly secured their SS7 gateway

This is what real attackers do. Not reproducible at home without significant resources.

---

## 7. Full Lab — Spoof SMS to Yourself

```bash
#!/bin/bash
# SMS spoofing lab - test on yourself only

RECIPIENT="5551234567"
CARRIER="tmobile"  # tmobile, verizon, att, sprint
SPOOFED_FROM="mom@email.com"
MESSAGE="Pick up milk on your way home"

# Get carrier gateway
case $CARRIER in
    tmobile) GATEWAY="tmomail.net" ;;
    verizon) GATEWAY="vtext.com" ;;
    att)     GATEWAY="txt.att.net" ;;
    sprint)  GATEWAY="messaging.sprintpcs.com" ;;
esac

# Send
swaks --to "$RECIPIENT@$GATEWAY" \
      --from "$SPOOFED_FROM" \
      --header "Subject: " \
      --body "$MESSAGE"

echo "Sent! Check your phone."
```

---

## 8. Defense Against SMS Spoofing

- **Don't trust SMS for authentication** — 2FA via SMS is better than nothing, but apps (TOTP, Push) are safer
- **If you get a suspicious SMS from your "bank," call them back on their official number**
- **Signal/WhatsApp/Telegram** verify sender identity cryptographically
- **RCS (Rich Communication Services)** authenticates sender identity better than SMS
- **Carrier-level blocking** — some carriers offer spam/Spoofed SMS filtering

---

## Tools Summary

| Tool | Method | Notes |
|---|---|---|
| `swaks` | Email-to-SMS | Spoof email From header |
| Python + smtplib | Email-to-SMS | Programmatic |
| Twilio | Legitimate API | Verified numbers only |
| AT commands | GSM modem | Hardware needed |
| BulkSMS/Clickatell | Online gateway | Paid, may require verification |
| SS7 access | Carrier-level | Not reproducible at home |

---

## Security Notes

- **Email-to-SMS** is the easiest to test on yourself
- Most carriers have blocked true SMSC-level spoofing
- **SMS is not secure** — don't rely on it for sensitive auth
- Test on yourself only. Sending spoofed messages to others is fraud
- After the lab, understand why you should use authenticator apps, not SMS, for 2FA
