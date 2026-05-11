# Steganography — Hiding Data in Plain Sight

## Overview

Steganography hides data inside other data (images, audio, video, text) so the message appears to be something innocent. Unlike encryption which screams "I'm hiding something," steganography conceals the very existence of the message.

---

## 1. Image Steganography

### LSB (Least Significant Bit) — Basic

Hides data in the least significant bits of pixel color values. Human eye can't detect the change.

### Using steghide

```bash
sudo apt install -y steghide
```

**Embed a message in an image:**

```bash
steghide embed -cf cover.jpg -ef secret.txt -p passphrase
# -cf = cover file (image)
# -ef = embed file (message)
# -p  = passphrase
```

**Extract a message from an image:**

```bash
steghide extract -sf stego.jpg -p passphrase
```

**Check if a file has embedded data (no passphrase needed):**

```bash
steghide info file.jpg
```

### Using steghide with encryption

```bash
# steghide automatically encrypts with 128-bit AES before embedding
steghide embed -cf cover.jpg -ef message.txt -p "strong password"
```

### Steganography with zsteg (PNG/BMP)

```bash
sudo apt install -y ruby
gem install zsteg

# Detect hidden data in PNG/BMP
zsteg image.png

# Extract LSB data
zsteg -E b1,rgb,lsb image.png
```

### Using stegsolve (GUI)

```bash
# Java-based GUI tool for visual steganalysis
wget http://www.caesum.com/handbook/Stegsolve.jar
java -jar Stegsolve.jar
```

### Text in images with outguess

```bash
sudo apt install -y outguess

# Embed
outguess -d message.txt cover.jpg stego.jpg

# Extract
outguess -r stego.jpg output.txt
```

---

## 2. Audio Steganography

### Using SoX (hide data in WAV)

```bash
sudo apt install -y sox

# Embed (combines audio with data)
sox cover.wav -t wav -e signed-integer stego.wav delay 0 0

# Or use a dedicated tool
sudo apt install -y audacity
# Open WAV → Effects → Steganography (plugin required)
```

### Using SilentEye

```bash
# GUI tool for audio/image
sudo apt install -y silenteye
```

### DeepSound

- Windows tool for hiding data in lossless audio (FLAC, WAV, APE)
- Supports AES-256 encryption before embedding

---

## 3. Video Steganography

### Using ffmpeg

```bash
# Hide a zip archive inside video metadata
ffmpeg -i original.mp4 -i secret.zip -codec copy -map 0 -map 1 output.mp4

# Extract the hidden data
ffmpeg -i output.mp4 -codec copy -map 0:1 extracted.zip
```

### Frame-based hiding

```bash
# Extract frames from video
ffmpeg -i video.mp4 frames/frame_%04d.png

# Hide data in one or more frames using steghide
steghide embed -cf frames/frame_0001.png -ef secret.txt

# Rebuild video with steganographic frames
ffmpeg -i frames/frame_%04d.png -i audio.mp3 -c:v libx264 stego_video.mp4
```

---

## 4. Text Steganography

### Whitespace steganography

Spaces and tabs encode binary data. Invisible to readers.

```bash
# Encode
cat <<'SCRIPT' > hide.py
import sys

def encode(message, cover):
    binary = ''.join(format(ord(c), '08b') for c in message)
    bits = iter(binary)
    result = []
    for char in cover:
        if char == ' ' and next(bits, None) == '1':
            result.append('\t')
        else:
            result.append(char)
    return ''.join(result)

message = sys.argv[1]
with open('cover.txt') as f:
    cover = f.read()
with open('stego.txt', 'w') as f:
    f.write(encode(message, cover))
SCRIPT

python3 hide.py "secret message" < cover.txt > stego.txt
```

### Zero-width characters

Uses zero-width space (U+200B) and zero-width non-joiner (U+200C) to embed data invisibly.

```python
# Encode data as zero-width chars
text = "Hello world"
hidden = "secret"
bits = ''.join(format(ord(c), '08b') for c in hidden)
zwsp = '\u200b'
zwnj = '\u200c'
result = text + ''.join(zwsp if b == '0' else zwnj for b in bits)

# Save to file
with open('stego.txt', 'w') as f:
    f.write(result)
```

---

## 5. Network Steganography

### Hide data in TCP/IP headers

```bash
# Using covert channel tools
sudo apt install -y covert

# Hide data in TCP sequence numbers
covert -d data.txt -r receiver_ip -p 80
```

### DNS tunneling

```bash
# Use dnscat2
git clone https://github.com/iagox86/dnscat2.git
cd dnscat2/server
sudo gem install bundler
bundle install
ruby dnscat2.rb

# Client side (runs commands over DNS queries)
git clone https://github.com/lukebaggett/dnscat2-powershell.git
```

### ICMP tunneling

```bash
# Ping tunnel
sudo apt install -y ptunnel

# Server
sudo ptunnel -p server_ip -lp 22 -da target_ip -dp 22

# Client
sudo ptunnel -p server_ip -lp 8000 -da target_ip -dp 22
```

---

## 6. Detection — Steganalysis

### Detect LSB manipulation

```bash
# Install stegdetect
sudo apt install -y stegdetect

# Analyze image
stegdetect image.jpg
```

### Visual inspection

```bash
# Use stegsolve to view bit planes
java -jar Stegsolve.jar
# Open image → Browse bit planes → Look for patterns in LSB

# Use GIMP
# Open image → Colors → Decompose → RGB
# Look at each channel's least significant bits
```

### Statistical analysis

```bash
# Install stegbreak
sudo apt install -y stegbreak

# Brute force passphrase on steghide
stegbreak -r rules.txt -t 2 stego.jpg
```

---

## 7. Combined OpSec Workflow

```bash
#!/bin/bash
# 1. Encrypt message
gpg --symmetric --cipher-algo AES256 message.txt
# Output: message.txt.gpg

# 2. Embed encrypted blob in image
steghide embed -cf vacation.jpg -ef message.txt.gpg -p "$(openssl rand -base64 16)"

# 3. Upload stego image (looks like a normal vacation photo)
# Upload to imgur, social media, email, etc.

# On the receiving end:
# 4. Download image
# 5. Extract
steghide extract -sf vacation.jpg -p passphrase

# 6. Decrypt
gpg --decrypt message.txt.gpg
```

---

## Tools Summary

| Tool | Media | Purpose |
|---|---|---|
| `steghide` | JPEG, BMP, WAV | Embed/extract with AES encryption |
| `zsteg` | PNG, BMP | Detect/extract LSB data |
| `outguess` | JPEG | Embed/extract with random bit dispersal |
| `stegsolve` | Images | Visual steganalysis (bit planes) |
| `stegdetect` | Images | Statistical detection of stego |
| `SoX` | WAV | Audio manipulation |
| `ffmpeg` | Video | Frame/metadata hiding |
| `silenteye` | Image/Audio | GUI steganography |
| `covert` | Network | TCP/IP header hiding |

---

## Security Notes

- **Steganography is not encryption** — embed encrypted data, not plaintext
- Known stego tools leave detectable signatures (file size changes, statistical anomalies)
- **Cover selection matters** — a high-res photo with noise is better cover than a simple logo
- Never reuse passphrases between embedding sessions
- Anti-forensics: re-compress the image after embedding (may damage hidden data)
- **Steganography + encryption** = best defense. Encryption hides the content, stego hides its existence
