# Hypervisor Enumeration & VM Detection — Lab

## Overview

Before attempting any hypervisor exploit, you must identify your virtualization layer. This lab covers hypervisor detection, VM enumeration, attack surface mapping, and hardening checks — all using real, working commands. **Hypervisor escapes are rare, highly targeted, and require deep vulnerability research.** What you CAN do: identify the hypervisor, enumerate the attack surface, check patch levels, and know which CVEs apply.

---

## 1. Hypervisor Types

```
Type 1 (Bare metal): ESXi, Hyper-V, Xen, KVM (operates directly on hardware)
Type 2 (Hosted):     VirtualBox, VMware Workstation/Fusion (runs on host OS)
```

### Attack surface model

```
  Guest VM  -->  Hypervisor  -->  Host OS / Bare Metal
      ↑
  Virtual devices: e1000, VMXNET3, rtl8139, NVMe, virtio-blk,
  USB (EHCI/XHCI), SVGA/QXL graphics, floppy controller
  PV drivers: VMware Tools, Xen PV, virtio
  Comm interfaces: VMCI (VMware), VMBus (Hyper-V), XenStore (Xen)
  Shared features: clipboard, DnD, shared folders (HGFS), KVP
```

---

## 2. Detecting the Hypervisor from Inside a Linux VM

### systemd-detect-virt (most reliable)

```bash
systemd-detect-virt
# Returns: kvm, qemu, vmware, oracle, microsoft, xen, none

systemd-detect-virt --vm
systemd-detect-virt --container  # distinguish VM vs container
```

### dmidecode — BIOS/system information

```bash
sudo dmidecode -s system-manufacturer
# VMware:    "VMware, Inc."
# QEMU/KVM:  "QEMU"
# VirtualBox:"innotek GmbH"
# Hyper-V:   "Microsoft Corporation"
# Xen:       "Xen"

sudo dmidecode -s system-product-name
# VMware:    "VMware Virtual Platform" / "VMware7,1"
# QEMU/KVM:  "Standard PC (Q35 + ICH9, 2009)" / "KVM"
# VirtualBox:"VirtualBox"
# Hyper-V:   "Virtual Machine"
# Xen:       "HVM domU"

sudo dmidecode -t system | grep -E "Manufacturer|Product|Version|Serial"
```

### /sys and /proc checks

```bash
# Xen specific
cat /sys/hypervisor/type 2>/dev/null         # "xen" if Xen PV
cat /sys/hypervisor/uuid 2>/dev/null
cat /proc/xen/capabilities 2>/dev/null
ls /dev/xen/ 2>/dev/null

# KVM specific
cat /sys/class/dmi/id/product_name 2>/dev/null  # "KVM" on KVM guests

# Generic DMI (no root needed)
cat /sys/class/dmi/id/product_name 2>/dev/null
cat /sys/class/dmi/id/sys_vendor 2>/dev/null
cat /sys/class/dmi/id/product_version 2>/dev/null
cat /sys/class/dmi/id/chassis_vendor 2>/dev/null
```

### CPU detection

```bash
lscpu | grep -i hypervisor
# "Hypervisor vendor: KVM" or "Hypervisor vendor: VMware"

cat /proc/cpuinfo | grep hypervisor | head -1

lscpu | grep "Model name"
# QEMU:  "QEMU Virtual CPU version ..."
# VMware/Hyper-V: presents a real Intel/AMD CPU model

# CPU topology (suspicious if all vCPUs are same core)
lscpu -e
# QEMU/KVM often puts all vCPUs on socket 0, core 0
```

### dmesg — kernel messages

```bash
dmesg | grep -iE "hypervisor|vmware|vbox|kvm|xen|hyper-v|virtual" | head -20

# VMware:
#   "VMware hypervisor detected"
#   "vmw_vmci 0000:00:07.7: Found VMCI PCI device"
# KVM:
#   "KVM/CPU: features"
#   "virtio-pci 0000:00:03.0: PCI->APIC IRQ"
# VirtualBox:
#   "vboxguest: major 0, IRQ 20"
# Hyper-V:
#   "Hyper-V: HvFlushGuestPhysicalAddressSpace"
```

---

## 3. Kernel Modules — Loaded Virtualization Drivers

```bash
lsmod | grep -E "vmw|vbox|vmbus|xen|kvm|virtio"

# VMware drivers:
#   vmw_vmci    - VMware Communication Interface
#   vmxnet3     - VMware paravirtualized NIC
#   vmw_balloon - VMware memory ballooning
#   vmwgfx      - VMware SVGA graphics
#   vmw_pvscsi  - VMware PVSCSI storage

# VirtualBox drivers:
#   vboxguest   - VirtualBox Guest Additions
#   vboxsf      - VirtualBox Shared Folders
#   vboxvideo   - VirtualBox video

# KVM/QEMU drivers:
#   virtio, virtio_pci, virtio_blk, virtio_net, virtio_scsi
#   kvm, kvm_intel, kvm_amd (may not appear in guest)

# Hyper-V drivers:
#   hv_vmbus, hv_netvsc, hv_storvsc, hv_utils, hid_hyperv

# Xen drivers:
#   xen_blkfront, xen_netfront, xenfs, xen_privcmd
```

---

## 4. PCI Devices — Virtual Hardware Enumeration

```bash
lspci | grep -iE "vmware|virtio|xen|virtual|qemu|vbox"

# VMware:
#   00:07.7 System peripheral: VMware VMCI Bus Device
#   00:0f.0 VGA compatible controller: VMware SVGA II Adapter
#   02:00.0 Ethernet controller: VMware VMXNET3

# VirtualBox:
#   00:02.0 VGA compatible controller: InnoTek ... VirtualBox Graphics Adapter
#   00:04.0 System peripheral: InnoTek ... VirtualBox Guest Service

# QEMU/KVM:
#   00:02.0 VGA compatible controller: Device 1234:1111 (QEMU Standard VGA)
#   00:03.0 Ethernet controller: Red Hat, Inc. Virtio network device

# Hyper-V:
#   Synthetic devices via VMBus — not visible via lspci
```

### PCI vendor IDs

| Vendor ID | Manufacturer |
|---|---|
| 0x15ad | VMware |
| 0x1af4 | Red Hat VirtIO |
| 0x80ee | VirtualBox (InnoTek) |
| 0x5853 | Xen |

```bash
lspci -d 15ad:        # VMware devices only
lspci -d 1af4:        # VirtIO devices only
lspci -d 80ee:        # VirtualBox devices only
```

---

## 5. MAC Address Prefix Detection

```bash
ip link show | grep -E "link/ether"

# Known OUI prefixes:
# 00:05:69  - VMware ESX
# 00:0C:29  - VMware (Workstation/Fusion, most common)
# 00:50:56  - VMware
# 00:1C:14  - VMware
# 00:15:5D  - Microsoft/Hyper-V
# 08:00:27  - Oracle VirtualBox
# 0A:00:27  - Oracle VirtualBox
# 52:54:00  - QEMU/KVM (libvirt default)
# 00:16:3E  - Xen
# 00:1C:42  - Parallels

# Automated check:
MAC=$(ip link show | grep -m1 ether | awk '{print $2}' | cut -d: -f1-3)
case "$MAC" in
    "00:05:69"|"00:0c:29"|"00:50:56"|"00:1c:14") echo "VMware" ;;
    "00:15:5d") echo "Hyper-V" ;;
    "08:00:27"|"0a:00:27") echo "VirtualBox" ;;
    "52:54:00") echo "QEMU/KVM (libvirt)" ;;
    "00:16:3e") echo "Xen" ;;
    "00:1c:42") echo "Parallels" ;;
esac
```

---

## 6. VMware-Specific Enumeration

### VMware Tools version

```bash
vmware-toolbox-cmd --version 2>/dev/null || vmtoolsd --version 2>/dev/null
dpkg -l | grep open-vm-tools 2>/dev/null     # Debian/Ubuntu
rpm -qa | grep open-vm-tools 2>/dev/null       # RHEL/CentOS
cat /etc/vmware-tools/manifest.txt 2>/dev/null
vmware-checkvm -h 2>/dev/null
```

### VMCI (Virtual Machine Communication Interface)

VMCI allows guest-to-host and guest-to-guest communication. It has been the vector for multiple VMware CVEs.

```bash
ls -la /dev/vmci 2>/dev/null
ls -la /dev/vsock 2>/dev/null

# Check VMCI PCI device
lspci -d 15ad:0740
# 00:07.7 System peripheral: VMware VMCI Bus Device

# Check VMCI kernel module
lsmod | grep vmw_vmci

# VMCI version from dmesg
dmesg | grep -i vmci
# "VMware Virtual Machine Communication Interface, version 1.1.8.0"

# VMCI socket connections
ss -lx | grep vsock 2>/dev/null

# Processes using VMCI
lsof /dev/vmci 2>/dev/null
```

### VMware RPCI / shared folders (HGFS)

```bash
# Shared folders (HGFS — attack surface for CVE-2019-5521, CVE-2020-3976)
mount | grep vmhgfs
ls -la /mnt/hgfs/ 2>/dev/null

# Memory balloon
lsmod | grep vmmemctl
```

### VMware comprehensive check script

```bash
#!/bin/bash
echo "=== VMware Detection ==="
echo "[1] Manufacturer:"
sudo dmidecode -s system-manufacturer 2>/dev/null || cat /sys/class/dmi/id/sys_vendor 2>/dev/null
echo "[2] Product name:"
sudo dmidecode -s system-product-name 2>/dev/null || cat /sys/class/dmi/id/product_name 2>/dev/null
echo "[3] VMware Tools:"
vmware-toolbox-cmd --version 2>/dev/null || echo "Not installed"
echo "[4] VMCI device:"
ls -la /dev/vmci 2>/dev/null || echo "Not present"
echo "[5] VMCI PCI:"
lspci -d 15ad:0740 2>/dev/null || echo "Not present"
echo "[6] VMware modules:"
lsmod | grep -E "vmw|vmxnet|vsock" 2>/dev/null || echo "None loaded"
echo "[7] VMware PCI:"
lspci | grep -i vmware 2>/dev/null || echo "None found"
echo "[8] MAC address:"
ip link show | grep ether | awk '{print $2}' | head -1
echo "[9] Shared folders:"
mount | grep vmhgfs 2>/dev/null || echo "None mounted"
echo "[10] /sys DMI:"
for f in product_name sys_vendor product_version; do
    cat /sys/class/dmi/id/$f 2>/dev/null
done
```

---

## 7. QEMU/KVM-Specific Enumeration

```bash
echo "=== QEMU/KVM Detection ==="

# CPU info
lscpu | grep -E "Vendor ID|Model name"
grep -o "kvm_[a-z_]*" /proc/cpuinfo | sort -u

# KVM paravirtualization messages
dmesg | grep -i "kvm\|paravirtualized" | head -5

# DMI product name
cat /sys/class/dmi/id/product_name 2>/dev/null

# VirtIO devices
lspci | grep -i virtio
ls -la /dev/vd[a-z]* 2>/dev/null  # VirtIO block devices

# QEMU Guest Agent
systemctl status qemu-guest-agent 2>/dev/null
which qemu-ga 2>/dev/null

# Check QEMU version from DMI
cat /sys/class/dmi/id/product_version 2>/dev/null
```

---

## 8. Hyper-V-Specific Enumeration

```bash
# On Linux guest on Hyper-V:
echo "=== Hyper-V Detection ==="

sudo dmidecode -s system-manufacturer 2>/dev/null  # "Microsoft Corporation"
sudo dmidecode -s system-product-name 2>/dev/null   # "Virtual Machine"
lscpu | grep hypervisor

# Hyper-V kernel modules
lsmod | grep -E "hv_|hyperv"
# hv_vmbus, hv_netvsc, hv_storvsc, hv_utils, hv_balloon

# VMBus devices
ls -la /sys/bus/vmbus/devices/ 2>/dev/null
ls /sys/class/vmbus/ 2>/dev/null

# KVP (Key-Value Pair exchange — host-guest comm)
ls -la /var/lib/hyperv/ 2>/dev/null
cat /var/lib/hyperv/.kvp_pool_* 2>/dev/null

# Linux Integration Services version
modinfo hv_vmbus | grep version 2>/dev/null
dmesg | grep -i "hv_vmbus\|hyperv" | head -5
```

### Hyper-V from Windows guest (PowerShell)

```powershell
Get-WmiObject Win32_ComputerSystem | Select Manufacturer, Model
# Manufacturer: Microsoft Corporation, Model: Virtual Machine

Get-Service | Where-Object {$_.Name -like "*hyper*" -or $_.Name -like "*vmbus*"}
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Virtual Machine\Guest\Parameters"
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Virtualization"
```

---

## 9. VirtualBox-Specific Enumeration

```bash
echo "=== VirtualBox Detection ==="

sudo dmidecode -s system-manufacturer 2>/dev/null  # "innotek GmbH"
sudo dmidecode -s system-product-name 2>/dev/null   # "VirtualBox"

lsmod | grep -E "vboxguest|vboxsf|vboxvideo"
VBoxControl --version 2>/dev/null
ls -la /opt/VBoxGuestAdditions-*/ 2>/dev/null

lspci | grep -i "innotek\|virtualbox\|vbox"
mount | grep vboxsf
```

---

## 10. Xen-Specific Enumeration

```bash
echo "=== Xen Detection ==="

ls /proc/xen/ 2>/dev/null
cat /proc/xen/capabilities 2>/dev/null
ls /dev/xen/ 2>/dev/null

cat /sys/hypervisor/type 2>/dev/null             # "xen"
cat /sys/hypervisor/version/major 2>/dev/null
cat /sys/hypervisor/version/minor 2>/dev/null

sudo dmidecode -s system-manufacturer 2>/dev/null  # "Xen"
sudo dmidecode -s system-product-name 2>/dev/null   # "HVM domU"

lsmod | grep -E "xen_blk|xen_net|xenfs|xen_pcifront"
ls -la /dev/xvd[a-z]* 2>/dev/null

# HVM vs PV check
dmesg | grep -i "xen.*hvm\|xen.*pv"
# "Booting paravirtualized kernel on Xen HVM" = HVM with PV drivers
# "Booting paravirtualized kernel on Xen" = Full PV

xenstore-read name 2>/dev/null
xenstore-ls 2>/dev/null
```

---

## 11. Comprehensive VM Detection Script

This script aggregates all detection methods into one output:

```bash
#!/bin/bash
# detect-hypervisor.sh — comprehensive hypervisor identification

cat << 'BANNER'
===========================================
  Hypervisor / VM Detection Script
===========================================
BANNER

HYPERVISOR="Unknown/Bare Metal"
DETAILS=()

# Method 1: systemd-detect-virt
VIRT=$(systemd-detect-virt 2>/dev/null)
[ -n "$VIRT" ] && [ "$VIRT" != "none" ] && DETAILS+=("systemd-detect-virt: $VIRT")

# Method 2: DMI/SMBIOS
if command -v dmidecode &>/dev/null; then
    MFR=$(sudo dmidecode -s system-manufacturer 2>/dev/null ||
          cat /sys/class/dmi/id/sys_vendor 2>/dev/null)
    PROD=$(sudo dmidecode -s system-product-name 2>/dev/null ||
           cat /sys/class/dmi/id/product_name 2>/dev/null)

    case "${MFR,,}" in
        *vmware*)   HYPERVISOR="VMware"; DETAILS+=("DMI: $MFR") ;;
        *innotek*|*oracle*|*virtualbox*)
                    HYPERVISOR="VirtualBox"; DETAILS+=("DMI: $MFR") ;;
        *qemu*)     HYPERVISOR="QEMU/KVM"; DETAILS+=("DMI: $MFR") ;;
        *microsoft*) HYPERVISOR="Hyper-V"; DETAILS+=("DMI: $MFR") ;;
        *xen*)      HYPERVISOR="Xen"; DETAILS+=("DMI: $MFR") ;;
        *parallels*) HYPERVISOR="Parallels"; DETAILS+=("DMI: $MFR") ;;
    esac
    [ -n "$PROD" ] && DETAILS+=("Product: $PROD")
fi

# Method 3: CPU flags
CPU_HV=$(lscpu 2>/dev/null | grep "Hypervisor vendor" | awk -F: '{print $2}' | tr -d ' ')
[ -n "$CPU_HV" ] && DETAILS+=("CPU hypervisor: $CPU_HV")

# Method 4: MAC address prefix
MAC=$(ip link show 2>/dev/null | grep -m1 "link/ether" | awk '{print $2}' | cut -d: -f1-3)
case "$MAC" in
    "00:0c:29"|"00:50:56"|"00:1c:14"|"00:05:69")
        DETAILS+=("MAC: $MAC (VMware)") ;;
    "00:15:5d") DETAILS+=("MAC: $MAC (Hyper-V)") ;;
    "08:00:27"|"0a:00:27")
        DETAILS+=("MAC: $MAC (VirtualBox)") ;;
    "52:54:00") DETAILS+=("MAC: $MAC (QEMU/KVM)") ;;
    "00:16:3e") DETAILS+=("MAC: $MAC (Xen)") ;;
    "00:1c:42") DETAILS+=("MAC: $MAC (Parallels)") ;;
esac

# Method 5: Kernel modules
for mod in vmw_vmci vmxnet3 vboxguest vboxsf virtio_blk hv_vmbus xen_blkfront; do
    if lsmod 2>/dev/null | grep -q "$mod"; then
        DETAILS+=("Module: $mod")
    fi
done

# Method 6: PCI devices
lspci 2>/dev/null | grep -qi vmware && DETAILS+=("PCI: VMware devices found")
lspci 2>/dev/null | grep -qi "innotek\|virtualbox" && DETAILS+=("PCI: VirtualBox devices found")
lspci 2>/dev/null | grep -qi virtio && DETAILS+=("PCI: VirtIO devices found")

# Method 7: Tooling
vmware-toolbox-cmd --version 2>/dev/null && DETAILS+=("VMware Tools: $(vmware-toolbox-cmd --version 2>/dev/null)")
VBoxControl --version 2>/dev/null && DETAILS+=("VBox Additions: $(VBoxControl --version 2>/dev/null)")

# Method 8: Xen-specific
[ -d /proc/xen ] && DETAILS+=("Xen: /proc/xen present")
[ -f /sys/hypervisor/type ] && DETAILS+=("Xen: /sys/hypervisor/type = $(cat /sys/hypervisor/type)")

# Method 9: Device files
[ -c /dev/vmci ] && DETAILS+=("Device: /dev/vmci exists (VMCI)")
[ -c /dev/vsock ] && DETAILS+=("Device: /dev/vsock exists")

echo ""
echo "Detected: $HYPERVISOR"
echo ""
echo "=== Evidence ==="
for d in "${DETAILS[@]}"; do echo "  [*] $d"; done
echo ""
echo "=== Attack Surface ==="
case "$HYPERVISOR" in
    VMware*)
        echo "  VMCI     — guest-to-host communication (CVEs: 2017-4901, 2019-5514)"
        echo "  HGFS     — shared folders (CVEs: 2019-5521, 2020-3976)"
        echo "  SVGA     — 3D/video acceleration (CVEs: 2019-5522, 2020-3947)"
        echo "  DnD      — drag-and-drop (CVE-2017-4901)" ;;
    QEMU*|KVM*)
        echo "  VirtIO   — paravirtualized devices"
        echo "  e1000    — NIC emulation (most CVEs: 2015-5165, 2016-3710, 2021-20255)"
        echo "  FDC      — floppy controller (CVE-2015-3456 VENOM)"
        echo "  NVMe     — storage emulation (CVE-2017-2630)" ;;
    VirtualBox*)
        echo "  GuestAdd — shared folders, clipboard, DnD"
        echo "  E1000    — legacy NIC emulation" ;;
    Hyper-V*)
        echo "  VMBus    — synthetic devices"
        echo "  KVP      — Key-Value Pair exchange"
        echo "  vSwitch  — virtual switch (CVE-2021-28476, CVSS 9.9)" ;;
    Xen*)
        echo "  XenStore — inter-domain communication"
        echo "  PV blk/net frontend drivers" ;;
esac
```

---

## 12. Notable Hypervisor Escape CVEs (Real References)

These are REAL CVEs with verified references. Where a public PoC exists, it requires specific unpatched versions and expert-level exploitation skill.

| CVE | Hypervisor | Year | Type | PoC |
|---|---|---|---|---|
| **CVE-2015-3456** | QEMU/KVM | 2015 | Floppy controller BO (VENOM) | Public |
| **CVE-2015-5165** | QEMU | 2015 | RTL8139 NIC memory leak to RCE | Public |
| **CVE-2016-3710** | QEMU | 2016 | VGA emulation heap overflow | Public |
| **CVE-2017-4901** | VMware | 2017 | Tools drag-and-drop function | Public |
| **CVE-2017-2630** | QEMU | 2017 | NVMe emulation buffer overflow | Private |
| **CVE-2019-5514** | VMware | 2019 | Tools directory traversal | Public |
| **CVE-2019-5522** | VMware | 2019 | SVGA out-of-bounds write | Public |
| **CVE-2019-14378** | QEMU | 2019 | SLiRP networking heap overflow | Public |
| **CVE-2020-3947** | VMware | 2020 | SVGA use-after-free | Public |
| **CVE-2020-3956** | VMware | 2020 | Cloud Director RCE | Public |
| **CVE-2020-17095** | Hyper-V | 2020 | Privilege escalation | Private |
| **CVE-2021-21974** | ESXi | 2021 | OpenSLP heap overflow (no auth) | Public |
| **CVE-2021-21985** | vCenter | 2021 | vSAN plugin RCE | Public |
| **CVE-2021-28476** | Hyper-V | 2021 | vSwitch RCE (CVSS 9.9, wormable) | APT only |
| **CVE-2021-20255** | QEMU | 2021 | e1000e use-after-free | Public |
| **CVE-2021-3545** | QEMU | 2021 | TPM emulation use-after-free | Public |

**Legend**: "Public" = PoC available on GitHub/ExploitDB. "Private" = no public code. "APT only" = exploited in wild by advanced groups, no public code.

---

## 13. VM Hardening Quick Check

```bash
#!/bin/bash
echo "=== VM Hardening Quick Check ==="

FAILS=0

echo ""
echo "--- VMware ---"
if [ -c /dev/vmci ]; then
    echo "  [FAIL] VMCI device exists — disable via vmx: vmci0.present = \"FALSE\""
    FAILS=$((FAILS+1))
fi
if mount | grep -q vmhgfs; then
    echo "  [FAIL] Shared folders enabled — disable in VM settings"
    FAILS=$((FAILS+1))
fi
if lsmod | grep -q vmwgfx; then
    echo "  [WARN] 3D acceleration enabled (SVGA attack surface)"
fi

echo ""
echo "--- QEMU/KVM ---"
if lspci 2>/dev/null | grep -qi "rtl8139\|e1000"; then
    echo "  [FAIL] Legacy NIC (rtl8139/e1000) — use virtio-net instead"
    FAILS=$((FAILS+1))
fi

echo ""
echo "--- Generic ---"
VMVERSION=$(systemd-detect-virt 2>/dev/null)
echo "  Hypervisor: ${VMVERSION:-unknown}"

echo ""
echo "Result: $FAILS issues found"
if [ $FAILS -eq 0 ]; then
    echo "[PASS] No obvious attack surface issues detected"
else
    echo "[FAIL] $FAILS attack surface issues to review"
fi
```

---

## Defense Notes

- **Keep hypervisor patched** — most escapes are fixed CVEs; apply patches within 48 hours
- **Reduce device attack surface** — disable unused virtual devices: sound, USB controller, serial ports, floppy controller
- **Disable VMCI** if not needed (VMware): `vmci0.present = "FALSE"` in VMX
- **Disable HGFS/shared folders** — responsible for multiple VMware escapes
- **Disable drag-and-drop** and clipboard sharing (VMware)
- **Use virtio devices** instead of legacy emulated devices (e1000, rtl8139) on KVM
- **No 3D acceleration** — VMware SVGA has had multiple critical CVEs
- **Apply micro-segmentation** — even if a VM escapes, network segmentation limits lateral movement
- **Monitor ESXi/vCenter logs** for unusual guest-to-host operations
- After this lab: identify your hypervisor, check its version against the CVE table above, and audit your VMX/libvirt XML for unnecessary devices
