# Steganography — Hiding Data in Plain Sight

## Overview

Steganography conceals data within innocent-looking carrier files (images, audio, video, text). Unlike encryption — which announces "I'm hiding something" — steganography hides the very existence of the message. Combined with encryption, it provides both secrecy and deniability.

---

## Warning

Steganography is not encryption. Always encrypt data BEFORE embedding it. Never embed plaintext. Known stego tools leave detectable signatures — assume sophisticated adversaries can detect the use of these tools, even if they cannot extract the content without the passphrase.

---

## 1. steghide — Image & Audio Embedding (JPEG, BMP, WAV)

steghide embeds data in the least significant bits of image or audio files and encrypts with AES-128 before embedding.

### Install

```bash
sudo apt update && sudo apt install -y steghide
```

### Embed a file into an image

```bash
steghide embed -cf cover.jpg -ef secret.txt -p "your-passphrase"
```
- `-cf` = cover file (the innocent image)
- `-ef` = embed file (the secret you want to hide)
- `-p`  = passphrase (steghide encrypts with AES-128 using this)

The output filename is automatically the same as the cover file. To specify a different output file:

```bash
steghide embed -cf cover.jpg -ef secret.txt -p "pass" -sf stego.jpg
```
- `-sf` = stego file (output filename)

### Extract hidden data

```bash
steghide extract -sf stego.jpg -p "your-passphrase"
```

Without `-xf`, it extracts to the original filename. To specify output:

```bash
steghide extract -sf stego.jpg -p "pass" -xf extracted.txt
```

### Check if a file contains embedded data

```bash
steghide info cover.jpg
steghide info stego.jpg   # Shows if data is embedded (but not what)
```

### Capacity test — how much can an image hold?

```bash
steghide info cover.jpg
# Output shows: "capacity: 15.3 KB" — the maximum embeddable payload size
```

### Embed with a randomly generated passphrase

```bash
PASSPHRASE=$(openssl rand -base64 24)
echo "$PASSPHRASE"  # Save this — you need it to extract
steghide embed -cf cover.jpg -ef secret.txt -p "$PASSPHRASE"
```

### GnuPG + steghide workflow (encrypt before hiding)

```bash
# 1. Encrypt message symmetrically with AES256
gpg --symmetric --cipher-algo AES256 --output secret.txt.gpg secret.txt

# 2. Embed the encrypted blob
steghide embed -cf vacation.jpg -ef secret.txt.gpg -p "embed-pass"

# 3. On the receiving end:
steghide extract -sf vacation.jpg -p "embed-pass" -xf secret.txt.gpg
gpg --decrypt --output restored.txt secret.txt.gpg
```

---

## 2. zsteg — PNG/BMP Steganalysis & Detection

zsteg detects and extracts LSB-steganography from PNG and BMP images. It scans all possible bit planes and color channels.

### Install

```bash
sudo apt install -y ruby
gem install zsteg --user-install
```

After install, run from `~/.local/share/gem/ruby/*/bin/zsteg` or add to PATH:

```bash
export PATH="$HOME/.local/share/gem/ruby/$(ruby -e 'print RbConfig::CONFIG["ruby_version"]')/bin:$PATH"
```

### Detect hidden data in a PNG

```bash
zsteg image.png
```

Scans for LSB, MSB, all bit positions, and color planes. Output shows findings with byte offsets.

### Extract specific bit plane

```bash
zsteg -E b1,rgb,lsb,xy image.png > extracted.bin
```
- `b1` = bit 1 (LSB), `rgb` = all color channels, `lsb` = least significant bit first

### Check all bit planes at once

```bash
zsteg -a image.png
```

### Pipe to strings for human-readable data

```bash
zsteg -E b1,rgb,lsb,xy image.png | strings -n 4
```

---

## 3. binwalk — Embedded File Extraction & Firmware Analysis

binwalk scans binary files for embedded files, compressed data, and magic byte signatures. Useful for extracting hidden archives from images.

### Install

```bash
sudo apt install -y binwalk
```

### Scan an image for embedded data

```bash
binwalk image.jpg
```

### Extract all embedded files

```bash
binwalk -e image.jpg
# Creates a _image.jpg.extracted/ directory with all found files
```

### List extracted contents

```bash
ls -la _image.jpg.extracted/
```

### Example: Extract a ZIP hidden inside a JPEG

```bash
# Hide: cat cover.jpg secret.zip > combined.jpg
# The combined file is a valid JPEG (viewers only read to the JPEG end marker)

# Detect:
binwalk combined.jpg
# Shows: JPEG image data + Zip archive data

# Extract:
binwalk -e combined.jpg
# Extracts the ZIP to _combined.jpg.extracted/
```

### Scan recursively

```bash
binwalk -Me combined.jpg
```
- `-M` = matryoshka (recursively scan extracted files)
- `-e` = extract

---

## 4. outguess — JPEG Steganography with Statistical Preservation

outguess embeds data while attempting to preserve the statistical properties of the JPEG, making it harder to detect with chi-square analysis.

### Install

```bash
sudo apt install -y outguess
```

### Embed data

```bash
outguess -d secret.txt cover.jpg stego.jpg
```
- `-d` = data file to embed

### Extract data

```bash
outguess -r stego.jpg extracted.txt
```
- `-r` = retrieve

### Check if a JPEG has outguess data

```bash
outguess -c stego.jpg
# Reports compression/embedding statistics
```

### Specify a passphrase

```bash
outguess -k "mykey" -d secret.txt cover.jpg stego.jpg
outguess -k "mykey" -r stego.jpg extracted.txt
```

---

## 5. Video Steganography with ffmpeg

### Hide a ZIP inside video metadata stream

```bash
ffmpeg -i original.mp4 -i secret.zip -codec copy -map 0 -map 1 output.mp4
```

### Extract the hidden stream

```bash
ffmpeg -i output.mp4 -codec copy -map 0:1 -f rawvideo extracted.bin
# Rename to .zip if it was a ZIP file
```

### List all streams in a video file

```bash
ffprobe -v error -show_streams output.mp4 | grep -E "index|codec_name|codec_type"
```

Extra streams that don't match video/audio are likely steganographic attachments.

### Frame-by-frame approach

```bash
# Extract frames
mkdir frames && ffmpeg -i video.mp4 frames/frame_%04d.png

# Embed in a specific frame
steghide embed -cf frames/frame_0050.png -ef data.txt -p "pass"

# Rebuild video (lossless on the stego frame, but noticeable if isolated)
```

---

## 6. Text Steganography — Whitespace Encoding

Hiding data in whitespace (spaces vs tabs, trailing spaces) is invisible to readers.

### Encode via spaces/tabs (Python)

```bash
python3 << 'PYEOF'
import sys

def whitespace_encode(secret: str, cover_text: str) -> str:
    bits = ''.join(format(ord(c), '08b') for c in secret)
    result = []
    bit_idx = 0
    for line in cover_text.split('\n'):
        out = line.rstrip()
        if bit_idx < len(bits):
            # Append trailing tabs for 1-bits, spaces for 0-bits
            for b in bits[bit_idx:]:
                out += '\t' if b == '1' else ' '
                bit_idx += 1
            break
        result.append(out)
    return '\n'.join(result)

secret = "hideme"
with open('cover.txt') as f:
    cover = f.read()
with open('stego.txt', 'w') as f:
    f.write(whitespace_encode(secret, cover))
print("Encoded to stego.txt")
PYEOF
```

### Decode

```bash
python3 << 'PYEOF'
with open('stego.txt') as f:
    lines = f.readlines()

for line in lines:
    stripped = line.rstrip('\n')
    trailing = line[len(stripped):]
    if '\t' in trailing or (trailing.endswith(' ') and len(trailing) > 2):
        bits = ''.join('1' if c == '\t' else '0' for c in trailing)
        chars = [chr(int(bits[i:i+8], 2)) for i in range(0, len(bits) & ~7, 8)]
        print(''.join(chars))
        break
PYEOF
```

---

## 7. Detection — Manual Steps

### Visual inspection of bit planes

```bash
# Use Python PIL to view bit planes
python3 << 'PYEOF'
from PIL import Image
img = Image.open('suspicious.png')
# Extract LSB plane (bit 0)
pixels = list(img.getdata())
lsb = [(p[0] & 1) * 255 for p in pixels]  # Red channel LSB
lsb_img = Image.new('L', img.size)
lsb_img.putdata(lsb)
lsb_img.save('lsb_plane.png')
print("Saved LSB plane to lsb_plane.png — look for patterns")
PYEOF
```

### Size comparison (original vs modified)

```bash
ls -la cover.jpg stego.jpg
# steghide typically adds < 5% size increase on JPEG
# Large differences suggest heavy embedding
```

### File signature verification

```bash
file suspicious.jpg
binwalk suspicious.jpg
```

If `file` says "JPEG image data" but `binwalk` finds ZIP/RAR/PGP headers trailing after the JPEG EOI marker, data is appended.

---

## Tool Summary

| Tool | Media | Purpose | Install |
|---|---|---|---|
| `steghide` | JPEG, BMP, WAV | AES-encrypted embedding | `apt install steghide` |
| `zsteg` | PNG, BMP | LSB detection/extraction | `gem install zsteg` |
| `binwalk` | Any binary | Embedded file extraction | `apt install binwalk` |
| `outguess` | JPEG | Statistical-preserving embedding | `apt install outguess` |
| `ffmpeg` | Video | Stream attachment | `apt install ffmpeg` |
| `exiftool` | Any | Metadata inspection | `apt install libimage-exiftool-perl` |
| `strings` | Any | Extract readable text | Built-in |
| `xxd` / `hexdump` | Any | Raw hex view | Built-in |

---

## Defense Notes

- **Always encrypt before embedding.** Stego without encryption is easily detected by statistical analysis.
- Cover selection matters: high-resolution photos with complex textures and noise hide data better than simple logos or solid-color images.
- JPEG is lossy — re-compressing after embedding may destroy the hidden data. Use PNG for exact recovery.
- Steganography tools leave signatures: file size increase, statistical anomalies in LSB distribution, entropy differences.
- Anti-forensics: after embedding, slightly resize or recompress the image (may damage the payload).
- **Network steganography** — hiding data in TCP sequence numbers, DNS query timing, or ICMP payloads — is detectable by IDS/IPS with traffic analysis.
- The best defense against steganography detection is a combination of: encryption (hides content) + steganography (hides existence) + plausible deniability (innocent carrier file).

---

## Legal Warning

Steganography is legal for personal privacy use. Using it to exfiltrate data without authorization or to conceal illegal content is a crime. In some jurisdictions, possession of steganography tools combined with encrypted data may be used as evidence of intent. Know your local laws.
