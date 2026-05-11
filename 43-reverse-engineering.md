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
pdf --exe malware.exe  # View with pefile
python3 << 'EOF'
import pefile
pe = pefile.PE("malware.exe")

# Sections
for section in pe.sections:
    print(f"{section.Name.decode().strip()}: "
          f"VA=0x{section.VirtualAddress:x} "
          f"Size=0x{section.Misc_VirtualSize:x} "
          f"Entropy={section.get_entropy():.2f}")

# Imports
print("\nIMPORTS:")
for entry in pe.DIRECTORY_ENTRY_IMPORT:
    print(f"  {entry.dll.decode()}")
    for imp in entry.imports:
        print(f"    {imp.name.decode() if imp.name else hex(imp.address)}")

# Exports (if any)
if hasattr(pe, 'DIRECTORY_ENTRY_EXPORT'):
    print("\nEXPORTS:")
    for exp in pe.DIRECTORY_ENTRY_EXPORT.symbols:
        print(f"  {exp.name.decode()}")
EOF
```

### Detect packed PE

High entropy (>7.0) in any section = likely packed.

```bash
# Check entropy per section
python3 << 'EOF'
import pefile
pe = pefile.PE("malware.exe")
for s in pe.sections:
    name = s.Name.decode().strip()
    entropy = s.get_entropy()
    print(f"{name}: entropy={entropy:.2f}")
    if entropy > 7.0:
        print(f"  ** LIKELY PACKED **")
EOF
```

### Detect common packers

```bash
# UPX packer signature
strings malware.exe | grep -i "UPX\|ASPack\|Themida\|VMProtect\|Enigma"

# Section names of known packers
python3 << 'EOF'
import pefile
pe = pefile.PE("malware.exe")
packers = {
    "UPX": ["UPX0", "UPX1"],
    "MPRESS": [".mackt", ".adata"],
    "ASPack": [".aspack"],
    "Themida": [".themida"],
    "VMProtect": [".vmp0", ".vmp1"],
}
sections = [s.Name.decode().strip() for s in pe.sections]
for packer, secs in packers.items():
    if any(s in sections for s in secs):
        print(f"Packer: {packer}")
EOF
```

---

## 2. ELF (Executable and Linkable Format) — Linux

### ELF Structure

```
ELF Header → Program Headers → Section Headers → Sections (.text, .data, .rodata, .bss)
```

### Analyze an ELF binary

```bash
# Basic info
file binary.elf
readelf -h binary.elf  # Header
readelf -l binary.elf  # Program headers
readelf -S binary.elf  # Section headers
readelf -s binary.elf  # Symbol table
readelf -d binary.elf  # Dynamic section

# Dependencies
ldd binary.elf

# Strings
strings binary.elf | head -50
strings binary.elf | grep -E "http|https|api|key|password|token|secret"
```

### Disassemble with objdump

```bash
# Intel syntax
objdump -d -M intel binary.elf

# Show specific function
objdump -d -M intel binary.elf | grep -A50 "<main>:"

# With source (if compiled with -g)
objdump -S -M intel binary.elf | grep -A30 "<main>:"
```

---

## 3. Unpacking UPX

### Detect UPX

```bash
strings packed.exe | grep UPX
# Or: "UPX!" appears in the file
```

### Unpack

```bash
# Standard unpack (if UPX)
upx -d packed.exe -o unpacked.exe

# Manual unpack (if UPX modified or custom signature)
# 1. Run in debugger until OEP (Original Entry Point)
# 2. Dump process memory
# 3. Rebuild import table with Scylla/ImpRec
```

### OEP finding

```bash
# In x64dbg or Radare2:
# UPX uses pushad/popad pattern
# Break at: popad -> jump to OEP
# OEP typically has a normal function prologue: push ebp; mov ebp, esp

# Radare2 approach
r2 packed.exe
> aaaa  # Analyze all
> afl  # List functions (OEP should stand out)
> s sym.main  # Seek to main
```

---

## 4. Dynamic Analysis

### strace (system call tracing)

```bash
# Trace all syscalls
strace -o trace.log ./suspicious_binary

# Filter for network/file operations
strace -e trace=open,openat,read,write,connect,sendto ./suspicious_binary

# Trace with timing
strace -ttt -T ./suspicious_binary
```

### ltrace (library call tracing)

```bash
# Trace library calls
ltrace ./suspicious_binary

# filter
ltrace -e strcmp+strcpy+strlen ./suspicious_binary
```

### GDB debugging

```bash
# Set breakpoints and examine
gdb -q ./suspicious_binary
> break main
> run
> info registers
> disassemble
> x/10gx $rsp  # Examine stack
> continue

# Catch execution of functions
> catch exec
> catch syscall

# Watch memory writes
> watch *0xADDRESS
```

---

## 5. String Decryption

Malware often encrypts strings. Find the decryption routine.

```python
#!/usr/bin/env python3
# Common XOR decryption
def xor_decrypt(data, key):
    return bytes([b ^ key[i % len(key)] for i, b in enumerate(data)])

def rolling_xor(data, key):
    result = []
    for i, b in enumerate(data):
        k = key[i % len(key)]
        result.append(b ^ k ^ (data[i-1] if i > 0 else 0))
    return bytes(result)

# Examples
encrypted = bytes.fromhex("1a2b3c4d5e6f")
print(f"XOR with 0xAB: {xor_decrypt(encrypted, b'\xab')}")

# Multi-byte XOR
print(f"XOR with 'key': {xor_decrypt(encrypted, b'keyy')}")

# RAX-based (detect via strace of strcmp)
# Look for the decryption loop in disassembly
```

---

## 6. Full Lab Script

```bash
#!/bin/bash
# Reverse engineering lab

BINARY=$1
if [ -z "$BINARY" ]; then
    echo "Usage: $0 sample.exe or sample.elf"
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
file $BINARY

# 2. Strings extraction
echo ""
echo "[2] Interesting strings:"
strings $BINARY | grep -E "http|https|api|key|password|secret|token|c2|command|\\\\" | head -20

# 3. Entropy check
echo ""
echo "[3] Entropy (packing detection):"
if echo "$BINARY" | grep -qi "\.exe$" || strings "$BINARY" | grep -q "PE"; then
    python3 -c "
import pefile
try:
    pe = pefile.PE('$BINARY')
    for s in pe.sections:
        e = s.get_entropy()
        flag = '** PACKED **' if e > 7.0 else ''
        print(f'  {s.Name.decode().strip():10s} entropy={e:.2f} {flag}')
except:
    print('  Not a valid PE')
" 2>/dev/null
else
    echo "  Use binwalk or ent $BINARY for entropy analysis"
fi

# 4. Symbols
echo ""
echo "[4] Exported/imported symbols:"
if echo "$BINARY" | grep -qi "\.exe$"; then
    python3 -c "
import pefile
pe = pefile.PE('$BINARY')
if hasattr(pe, 'DIRECTORY_ENTRY_IMPORT'):
    for entry in pe.DIRECTORY_ENTRY_IMPORT:
        print(f'  {entry.dll.decode()}')
        for imp in entry.imports[:5]:
            print(f'    {imp.name.decode() if imp.name else \"N/A\"}')
" 2>/dev/null
else
    readelf -s $BINARY 2>/dev/null | grep -E "FUNC|OBJECT" | head -20
fi

# 5. Disassemble main
echo ""
echo "[5] Disassembly (main function):"
if file "$BINARY" | grep -q "ELF"; then
    objdump -d -M intel "$BINARY" 2>/dev/null | grep -A30 "<main>:" | head -30
fi

# 6. Check for known packers
echo ""
echo "[6] Packer detection:"
strings "$BINARY" | grep -iE "upx|aspack|themida|vmprotect|mpress|enigma" | head -5 || echo "  None detected"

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
| `radare2` / `rizin` | Full reverse engineering framework |
| `Ghidra` | Decompiler (Java-based, free) |
| `x64dbg` | Windows debugger |
| `GDB` / `pwndbg` | Linux debugger |
| `strace` / `ltrace` | Dynamic system call tracing |
| `UPX` | Packer/unpacker |
| `PeStudio` | Windows malware analysis (free) |

---

## Disassembly Reading Quick Reference

| Instruction | Meaning |
|---|---|
| `push rbp; mov rbp, rsp` | Function prologue |
| `pop rbp; ret` | Function epilogue |
| `call 0xADDR` | Function call |
| `jmp 0xADDR` | Unconditional jump |
| `je/jne/jg/jl` | Conditional jumps |
| `lea rdi, [rip+0x1234]` | Load address of global variable |
| `mov rdi, [rbp-0x8]` | Access local variable |
| `cmp rax, rbx` | Compare |
| `xor eax, eax` | Set to zero (common) |
| `int 0x80` / `syscall` | System call (make request to kernel) |

---

## Defense Notes

- **Obfuscation is not security** — it slows analysis, doesn't stop it
- **Packed malware** has high entropy — measure section entropy in all your files
- **Dynamic analysis** bypasses most packing — run in a sandbox and watch behavior
- **All secrets in binaries can be extracted** — no amount of obfuscation makes a client-side secret safe
- After this lab: run `strings` on any binary you download and see what it reveals about itself
