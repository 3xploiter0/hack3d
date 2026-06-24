# Reverse Engineering — PE/ELF Analysis & Unpacking

## Overview

Reverse engineering binaries to understand malware, find vulnerabilities, and extract secrets. Analysis of Windows PE and Linux ELF formats. Against your **own compiled programs or open-source malware samples**.

---

## 1. PE (Portable Executable) — Windows

### PE Structure

```
DOS Header → DOS Stub → PE Header → Section Headers → Sections (.text, .data, .rdata, .rsrc)
```

### Tools

```bash
sudo apt install -y binutils pev upx radare2
pip install pefile capstone
```

### Analyze a PE file

```bash
# Basic info
file malware.exe
peinfo malware.exe
exiftool malware.exe

# Headers
pecheck malware.exe
readpe malware.exe | head -80

# Section list
readpe -S malware.exe
```

### Full PE Analysis with pefile

```python
#!/usr/bin/env python3
# pe_analyzer.py — Full PE analysis script
import pefile
import sys
import hashlib
import os

if len(sys.argv) < 2:
    print(f"Usage: {sys.argv[0]} <malware.exe>")
    sys.exit(1)

target = sys.argv[1]
pe = pefile.PE(target)

# Hash
with open(target, "rb") as f:
    data = f.read()
    print(f"SHA256: {hashlib.sha256(data).hexdigest()}")
    print(f"MD5:    {hashlib.md5(data).hexdigest()}")

# Compilation timestamp
print(f"Compiled: {pe.FILE_HEADER.TimeDateStamp}")

# Sections with entropy
print(f"\n{'Section':<12} {'VA':>12} {'Size':>10} {'Entropy':>8} {'Packed?':>10}")
print("-" * 55)
for section in pe.sections:
    name = section.Name.decode().rstrip('\x00')
    va = section.VirtualAddress
    size = section.Misc_VirtualSize
    entropy = section.get_entropy()
    packed = "** YES **" if entropy > 7.0 else ""
    print(f"{name:<12} 0x{va:08x} {size:>10} {entropy:>7.2f} {packed:>10}")

# Imports
print("\n\nIMPORTS:")
for entry in pe.DIRECTORY_ENTRY_IMPORT:
    print(f"\n  {entry.dll.decode()}")
    for imp in entry.imports[:8]:
        name = imp.name.decode() if imp.name else f"ordinal({imp.ordinal})"
        print(f"    {name}")
    if len(entry.imports) > 8:
        print(f"    ... and {len(entry.imports) - 8} more")

# Exports
if hasattr(pe, 'DIRECTORY_ENTRY_EXPORT'):
    print("\n\nEXPORTS:")
    for exp in pe.DIRECTORY_ENTRY_EXPORT.symbols[:20]:
        print(f"  {exp.name.decode() if exp.name else f'ordinal({exp.ordinal})'}")

# Detect known packers by section names
print("\n\nPACKER DETECTION:")
packers = {
    "UPX": ["UPX0", "UPX1"],
    "MPRESS": [".mackt", ".adata"],
    "ASPack": [".aspack", ".adata", ".aspack."],
    "Themida": [".themida"],
    "VMProtect": [".vmp0", ".vmp1"],
}
sections = [s.Name.decode().rstrip('\x00') for s in pe.sections]
found = False
for packer, secs in packers.items():
    if any(s in sections for s in secs):
        print(f"  ** Detected: {packer} **")
        found = True
if not found:
    print("  No known packer signatures in section names")
```

### Detect packed PE

High entropy (>7.0) in any section = likely packed.

```bash
# Quick entropy check with ent
ent malware.exe

# Or with binwalk
binwalk -E malware.exe
```

---

## 2. ELF (Executable and Linkable Format) — Linux

### ELF Structure

```
ELF Header → Program Headers → Section Headers → Sections (.text, .data, .rodata, .bss, .plt, .got)
```

### Analyze an ELF binary

```bash
# Basic info
file binary.elf

# Full header dump
readelf -h binary.elf    # ELF Header
readelf -l binary.elf    # Program Headers (segments — what the loader sees)
readelf -S binary.elf    # Section Headers
readelf -s binary.elf    # Symbol Table (functions, globals)
readelf -d binary.elf    # Dynamic Section (shared lib info, RPATH, NEEDED)
readelf -r binary.elf    # Relocations (GOT entries)
readelf -n binary.elf    # Notes (build ID, ABI)

# Dependencies
ldd binary.elf
readelf -d binary.elf | grep NEEDED

# Exported functions
nm -D binary.elf | grep " T "
objdump -T binary.elf | head -30

# Extract strings and secrets
strings binary.elf | grep -E "http|https|api|key|password|token|secret|flag|CTF"
strings binary.elf | grep -E "[a-zA-Z0-9+/]{20,}" | head -10  # Base64 candidates
```

### Disassemble with objdump

```bash
# Intel syntax, full disassembly
objdump -d -M intel binary.elf  > disasm.txt

# Show specific function
objdump -d -M intel binary.elf | grep -A50 "<main>:"

# With source interleaved (if compiled with -g)
objdump -S -M intel binary.elf | grep -A30 "<main>:"
```

### radare2/rizin Analysis

```bash
# Quick analysis
r2 binary.elf
> aaaa             # Analyze all (auto-analysis)
> afl              # List all functions
> s main           # Seek to main
> pdf              # Print disassembly of current function
> VV               # Visual mode (graph view)
> iz               # List strings
> ii               # List imports
> iS               # List sections with entropy
> iE               # Entrypoint
> ?v sym.imp.puts  # Get address of imported puts

# Or non-interactive:
r2 -q -c "aaaa; afl" binary.elf
r2 -q -c "aaaa; pdf @ main" binary.elf
```

---

## 3. Unpacking UPX

### Detect UPX

```bash
strings packed.exe | grep -i "UPX\|UPX!"
# Or check section names: UPX0, UPX1
```

### Unpack

```bash
# Standard unpack
upx -d packed.exe -o unpacked.exe

# Check if it worked
file unpacked.exe

# If UPX reports "CantUnpackException: file is modified/hacked — unpack failed"
# It's been modified or has a custom signature. Use manual unpacking below.
```

### Manual UPX Unpacking (Dump + Rebuild)

```bash
# UPX stub pattern:
# 1. pushad / popad (save/restore all registers)
# 2. Decompression loop
# 3. Jump to OEP (Original Entry Point)

# Find OEP with radare2:
r2 packed.exe
> aaaa
> /c popad       # Search for popad (end of UPX stub)
> s <popad_addr>  # Seek to popad
> pdf @ $$+10     # Look for jump right after popad — that's OEP

# Dump process from memory (use Scylla/x64dbg on Windows, or GDB on Linux ELF):
# Linux UPX unpacking:
upx -d binary.elf -o unpacked.elf

# OR manually with GDB:
gdb -q ./packed.elf
> starti                   # Stop at first instruction
> break *0x<OEP_address>   # Break at OEP (find from radare2)
> continue
# At OEP: dump memory to file with GDB's dump command
> dump binary memory /tmp/unpacked.bin <start_addr> <end_addr>
```

---

## 4. Dynamic Analysis

### strace — System call tracing

```bash
# Trace all syscalls to file
strace -o trace.log ./suspicious_binary

# Filter for network/file operations
strace -e trace=open,openat,read,write,connect,sendto,sendmsg ./suspicious_binary

# Trace with absolute timestamps
strace -ttt -T ./suspicious_binary 2>&1 | tee /tmp/strace_output.txt

# Trace child processes
strace -f -o full_trace.log ./suspicious_binary

# Summary of syscalls
strace -c ./suspicious_binary  # Print summary on exit

# Detect anti-debug (ptrace check)
strace -e trace=ptrace ./suspicious_binary
```

### ltrace — Library call tracing

```bash
# Trace all library calls
ltrace ./suspicious_binary

# Filter specific functions
ltrace -e "strcmp+strcpy+strlen+malloc+free+system+execve" ./suspicious_binary

# With timestamps
ltrace -ttt ./suspicious_binary

# Show call depth
ltrace -n 2 ./suspicious_binary
```

### GDB debugging session

```bash
gdb -q ./suspicious_binary
> starti                         # Stop at _start (first instruction)
> info files                     # Show memory layout
> break main                     # Break at main
> run arg1 arg2                  # Run with arguments
> info registers                 # Show registers
> x/20i $rip                     # Disassemble 20 instructions at RIP
> x/20gx $rsp                    # Examine stack (20 quadwords hex)
> stepi                          # Step one instruction
> nexti                          # Step over call
> finish                         # Run until function returns
> catch syscall                  # Break on any syscall
> watch *0xdeadbeef              # Watch memory address for writes
> info sharedlibrary             # Show loaded libs
> set follow-fork-mode child     # Follow child process on fork
```

---

## 5. String Decryption — Common Algorithms

Malware often encrypts strings. Find the decryption routine.

```python
#!/usr/bin/env python3
# decrypt_strings.py — Common string decryption patterns
import struct

def xor_single_byte(data, key):
    return bytes([b ^ key for b in data])

def xor_multi_byte(data, key):
    return bytes([b ^ key[i % len(key)] for i, b in enumerate(data)])

def xor_rolling(data, key):
    """XOR with key plus previous plaintext byte"""
    result = bytearray()
    prev = 0
    for i, b in enumerate(data):
        k = key[i % len(key)]
        plain = b ^ k ^ prev
        result.append(plain)
        prev = b  # Sometimes previous ciphertext, sometimes plaintext
    return bytes(result)

def add_sub_256(data, key):
    """Simple ADD 0x?? or SUB 0x?? each byte"""
    return bytes([(b + key) & 0xFF for b in data])

def rc4_crypt(data, key):
    """RC4 decryption — common in malware"""
    S = list(range(256))
    j = 0
    for i in range(256):
        j = (j + S[i] + key[i % len(key)]) % 256
        S[i], S[j] = S[j], S[i]
    i = j = 0
    result = bytearray()
    for byte in data:
        i = (i + 1) % 256
        j = (j + S[i]) % 256
        S[i], S[j] = S[j], S[i]
        result.append(byte ^ S[(S[i] + S[j]) % 256])
    return bytes(result)

# Usage examples
encrypted = bytes.fromhex("1a2b3c4d5e6f708192a3b4c5d6e7f8")
print(f"Single-byte XOR 0x55: {xor_single_byte(encrypted, 0x55)}")
print(f"Multi-byte XOR 'KEY': {xor_multi_byte(encrypted, b'KEY')}")
print(f"ADD 128 each byte:    {add_sub_256(encrypted, 128)}")

# Detecting: look for loops in disassembly that XOR/ADD each byte
# strace often reveals decrypted strings via write/send syscalls
```

---

## 6. Full Lab Script

```bash
#!/bin/bash
# reverse_engineering_lab.sh — Full RE lab automation

BINARY=$1
if [ -z "$BINARY" ]; then
    echo "Usage: $0 <sample.exe or sample.elf>"
    echo "  (point to your own compiled binary)"
    exit 1
fi

echo "========================================="
echo "Reverse Engineering Lab"
echo "Target: $BINARY"
echo "========================================="

# 1. File fingerprint
echo ""
echo "[1] File info:"
file "$BINARY"
echo ""
ls -lh "$BINARY"
sha256sum "$BINARY"

# 2. Strings extraction
echo ""
echo "[2] Interesting strings:"
echo "  --- URLs & IPs ---"
strings "$BINARY" | grep -iE "https?://[a-zA-Z0-9._-]+" | head -10
echo "  --- Secrets ---"
strings "$BINARY" | grep -iE "api.?key|password|token|secret|flag|KEY" | head -10
echo "  --- C2 / Commands ---"
strings "$BINARY" | grep -iE "c2|command|beacon|rat|shell|connect|download" | head -10
echo "  --- Paths ---"
strings "$BINARY" | grep -E "^/(etc|home|tmp|var|proc|dev|sys)/" | head -10

# 3. Entropy check (packed detection)
echo ""
echo "[3] Entropy analysis:"
if strings "$BINARY" | grep -q "PE\|MZ"; then
    python3 << PEOF
import pefile
try:
    pe = pefile.PE("$BINARY")
    for s in pe.sections:
        name = s.Name.decode().rstrip('\\x00')
        e = s.get_entropy()
        flag = '** PACKED **' if e > 7.0 else '** SUSPICIOUS **' if e > 6.5 else ''
        print(f"  {name:12s} entropy={e:.2f} {flag}")
except Exception as ex:
    print(f"  Error: {ex}")
PEOF
elif file "$BINARY" | grep -q "ELF"; then
    readelf -S "$BINARY" 2>/dev/null | grep -E "\.text|\.rodata|\.data|PROGBITS" | while read line; do
        echo "  $line"
    done
else
    # Generic entropy
    ent "$BINARY" 2>/dev/null | head -5 || echo "  Install: sudo apt install ent"
fi

# 4. Symbols
echo ""
echo "[4] Symbols & Imports:"
if strings "$BINARY" | grep -q "PE\|MZ"; then
    python3 << PEOF
import pefile
pe = pefile.PE("$BINARY")
if hasattr(pe, 'DIRECTORY_ENTRY_IMPORT'):
    for entry in pe.DIRECTORY_ENTRY_IMPORT:
        print(f"  {entry.dll.decode()}")
        for imp in entry.imports[:5]:
            name = imp.name.decode() if imp.name else f"ordinal({imp.ordinal})"
            print(f"    {name}")
PEOF
else
    echo "  Exported functions:"
    nm -D "$BINARY" 2>/dev/null | grep " T " | head -15
    echo ""
    echo "  Dynamic dependencies:"
    readelf -d "$BINARY" 2>/dev/null | grep NEEDED | sed 's/.*\[//' | sed 's/\]//' | head -15
fi

# 5. Disassembly (main function)
echo ""
echo "[5] Disassembly (main):"
if file "$BINARY" | grep -q "ELF"; then
    objdump -d -M intel "$BINARY" 2>/dev/null | grep -A40 "<main>:" | head -40
elif command -v r2 &>/dev/null; then
    r2 -q -c "aaaa; pdf @ main" "$BINARY" 2>/dev/null | head -40
fi

# 6. Packer detection
echo ""
echo "[6] Packer detection:"
strings "$BINARY" | grep -iE "UPX!|ASPack|Themida|VMProtect|Enigma|MPRESS|themida|WinUpack|PECompact" | head -5 || echo "  No known packer strings found"

echo ""
echo "[+] Lab complete."
```

---

## Tools Summary

| Tool | Purpose |
|---|---|
| `file` / `exiftool` / `peinfo` | File identification |
| `readelf` / `objdump` | ELF/PE static analysis |
| `strings` | Extract readable strings |
| `radare2` / `rizin` | Full reverse engineering framework (CLI) |
| `Ghidra` | Decompiler (Java-based, free, NSA) |
| `x64dbg` | Windows debugger |
| `GDB` / `pwndbg` / `gef` | Linux debugger |
| `strace` / `ltrace` | Dynamic system/library call tracing |
| `UPX` | Packer/unpacker |
| `pefile` (Python) | Programmatic PE analysis |
| `ent` / `binwalk` | Entropy analysis |
| `PeStudio` | Windows malware triage (free) |

---

## Disassembly Reading Quick Reference

| Instruction | Meaning |
|---|---|
| `push rbp; mov rbp, rsp` | Function prologue |
| `pop rbp; ret` | Function epilogue |
| `call 0xADDR` | Function call |
| `jmp 0xADDR` | Unconditional jump |
| `je/jne/jg/jl/jge/jle` | Conditional jumps (equal/not equal/greater/less/gte/lte) |
| `lea rdi, [rip+0x1234]` | Load address of global variable/string |
| `mov rax, [rbp-0x8]` | Access local variable |
| `cmp rax, rbx` | Compare (sets flags for conditional jump) |
| `xor eax, eax` | Clear register to zero (common x86_64) |
| `test rax, rax` | Check if register is zero |
| `syscall` | System call (Linux x86_64) |
| `int 0x80` | System call (Linux x86 - 32-bit) |
| `nop` / `0x90` | No operation (often used in NOP sleds) |

---

## Defense Notes

- **Obfuscation is not security** — it slows analysis, doesn't stop it
- **Packed malware** has high entropy — measure section entropy in all your files
- **Dynamic analysis** bypasses most packing — run in a sandbox and watch behavior
- **All secrets in binaries can be extracted** — no amount of obfuscation makes a client-side secret safe
- After this lab: run `strings` on any binary you download and see what it reveals about itself
