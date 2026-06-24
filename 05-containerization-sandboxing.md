# Containerization & Sandboxing — Isolated Execution Environments

## Overview

Isolate applications so a compromise in one doesn't expose everything else. Each tool provides progressively stronger isolation at increasing overhead cost: Firejail (lightweight) → Bubblewrap → Docker → systemd-nspawn → KVM/QEMU (full VM).

---

## 1. Firejail — Application Sandbox (Kernel Namespaces)

Firejail wraps existing applications in Linux namespaces with zero configuration for most apps.

### Install

```bash
sudo apt update && sudo apt install -y firejail firejail-profiles
```

### Quick start

```bash
# Sandbox Firefox — private home, no access to real files
firejail --private firefox

# Sandbox any program
firejail --private vlc
firejail --private libreoffice
```

### Network control

```bash
# No network access at all
firejail --net=none evince document.pdf

# Route through specific interface (VPN)
firejail --net=wg0 firefox

# Route through Tor (requires tor daemon running on port 9050)
firejail --net=eth0 --dns=127.0.0.1 --tor firefox

# Custom bridge IP
firejail --net=eth0 --ip=10.10.20.30 firefox
```

### Filesystem hardening

```bash
# Read-only home (can't modify or delete files)
firejail --read-only=~/ firefox

# Read-only entire /home
firejail --read-only=/home firefox

# Blacklist directories (invisible to process)
firejail --blacklist=~/.ssh --blacklist=~/.gnupg firefox

# Whitelist mode (only specific paths visible)
firejail --whitelist=~/Downloads --whitelist=/tmp firefox

# Private tmp directory
firejail --private-tmp firefox

# Full private mode (empty temporary home, wiped on exit)
firejail --private firefox
```

### Custom profiles

```bash
# Copy default profile and customize
mkdir -p ~/.config/firejail
cp /etc/firejail/firefox.profile ~/.config/firejail/firefox.local

# Edit to add restrictions
echo "net none" >> ~/.config/firejail/firefox.local
echo "blacklist \${HOME}/.mozilla" >> ~/.config/firejail/firefox.local
```

### List running sandboxes

```bash
firejail --list
firejail --tree
```

### Join a running sandbox

```bash
# Open a shell inside an existing sandbox
firejail --join=PID
```

---

## 2. Bubblewrap (bwrap) — Minimal, Unprivileged Sandbox

Bubblewrap creates Linux namespaces without root. Used by Flatpak internally. No daemon, no setuid, minimal attack surface.

### Install

```bash
sudo apt install -y bubblewrap
```

### Basic usage

```bash
# Sandbox with a new root filesystem
bwrap \
  --ro-bind /usr /usr \
  --ro-bind /bin /bin \
  --ro-bind /lib /lib \
  --ro-bind /lib64 /lib64 \
  --ro-bind /etc /etc \
  --proc /proc \
  --dev /dev \
  --tmpfs /tmp \
  --unshare-all \
  --die-with-parent \
  bash

# Inside this shell: no /home, no network, no /sys, no PID visibility
```

### Network isolation

```bash
bwrap \
  --ro-bind /usr /usr \
  --ro-bind /lib /lib \
  --ro-bind /lib64 /lib64 \
  --ro-bind /bin /bin \
  --proc /proc \
  --unshare-net \
  --unshare-all \
  bash

# ping, curl, and any network tool will fail — no network namespace
```

### Shared directory (private copy)

```bash
bwrap \
  --bind /usr /usr \
  --bind /lib /lib \
  --bind /bin /bin \
  --proc /proc \
  --tmpfs /home \
  --bind ~/sandbox-data /home/user \
  bash
```

### Bubblewrap as a disposable browser launcher

```bash
#!/bin/bash
# Ephemeral Firefox via bubblewrap
mkdir -p /tmp/ephemeral-firefox

bwrap \
  --bind / / \
  --tmpfs /home \
  --tmpfs /tmp \
  --bind /tmp/ephemeral-firefox /home/user \
  --unshare-ipc \
  --unshare-pid \
  --dev /dev \
  --proc /proc \
  --die-with-parent \
  firefox --no-remote

rm -rf /tmp/ephemeral-firefox
```

---

## 3. Docker — Full Container Isolation

### Install

```bash
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
# Log out and back in for group change
```

### Disposable browser via Docker

```bash
docker run -d \
  --name=firefox \
  --rm \
  -p 5800:5800 \
  -v /tmp/.X11-unix:/tmp/.X11-unix:ro \
  -e DISPLAY="$DISPLAY" \
  lscr.io/linuxserver/firefox:latest

# Access at http://localhost:5800 (web-based VNC interface)
```

### Run app isolated with no network

```bash
docker run --rm --network none alpine:latest ash -c "ping google.com"
# Returns: ping: bad address — network is blocked
```

### Route container through Tor

```bash
# Start Tor proxy container
docker run -d --name tor-socks -p 9050:9050 dperson/torproxy

# Run a command proxied through Tor
docker run --rm \
  --network host \
  alpine:latest ash -c "apk add curl && curl --socks5 127.0.0.1:9050 https://check.torproject.org/api/ip"
```

### Persistent isolated workspace

```bash
docker volume create work-vol
docker run -it --rm \
  --mount source=work-vol,target=/workspace \
  ubuntu:latest bash
# Files in /workspace persist across container runs
```

### RAM-only container (no disk writes)

```bash
docker run --rm --tmpfs /tmp:size=256M --tmpfs /run:size=64M alpine:latest ash
```

### Stop and remove all containers

```bash
docker stop $(docker ps -aq) 2>/dev/null
docker rm $(docker ps -aq) 2>/dev/null
```

---

## 4. systemd-nspawn — Lightweight System Containers

systemd-nspawn creates a full OS container without a Docker daemon. Uses kernel namespaces directly.

### Install

```bash
sudo apt install -y systemd-container debootstrap
```

### Create a minimal Debian container

```bash
sudo debootstrap --include=systemd,dbus stable /var/lib/machines/debian-base
```

### Boot the container

```bash
sudo systemd-nspawn -D /var/lib/machines/debian-base -b
```

This boots a full init system inside the container. Log in as `root` (no password initially).

### Boot with networking (macvlan)

```bash
sudo systemd-nspawn \
  -D /var/lib/machines/debian-base \
  --network-macvlan=eth0 \
  --boot
```

### Boot with X11 sharing

```bash
sudo systemd-nspawn \
  -D /var/lib/machines/debian-base \
  --bind=/tmp/.X11-unix \
  --setenv=DISPLAY="$DISPLAY" \
  --boot
```

### Register as a systemd machine (manage via machinectl)

```bash
# List machines
sudo machinectl list

# Start registered container
sudo machinectl start debian-base

# Get a shell inside
sudo machinectl shell debian-base

# Power off
sudo machinectl poweroff debian-base
```

### Isolated network (virtual ethernet pair)

```bash
sudo systemd-nspawn \
  -D /var/lib/machines/debian-base \
  --network-veth \
  --boot
```

---

## 5. KVM/QEMU — Full Virtual Machine (Hardware-Level Isolation)

Strongest isolation. Each VM has its own kernel, no shared memory with host.

### Install

```bash
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients virt-manager bridge-utils
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt "$USER"
# Log out and back in
```

### Launch a live ISO (Tails, Kali)

```bash
qemu-system-x86_64 \
  -enable-kvm \
  -m 4096 \
  -smp 2 \
  -cdrom tails-amd64-6.12.img \
  -boot d \
  -netdev user,id=net0 -device e1000,netdev=net0 \
  -vga virtio \
  -display gtk
```

### Create and boot a VM from disk image

```bash
# Create disk image
qemu-img create -f qcow2 vm-disk.qcow2 20G

# Boot with disk
qemu-system-x86_64 \
  -enable-kvm \
  -m 4096 \
  -smp 4 \
  -drive file=vm-disk.qcow2,format=qcow2 \
  -cdrom ubuntu.iso \
  -boot d \
  -netdev user,id=net0 -device e1000,netdev=net0
```

### Snapshot and rollback (no persistent changes)

```bash
qemu-system-x86_64 \
  -enable-kvm \
  -m 4096 \
  -drive file=vm-disk.qcow2,format=qcow2 \
  -snapshot
# With -snapshot, ALL changes are discarded on exit
```

---

## 6. Quick Reference

| Tool | Isolation Level | Overhead | Privileges Required | Use Case |
|---|---|---|---|---|
| Firejail | Process namespace | Very low | setuid (root-installed) | Quick browser sandbox |
| Bubblewrap | User namespace | Very low | None (unprivileged) | Script sandboxing |
| Docker | Container | Low | Root (or docker group) | Service isolation |
| systemd-nspawn | Container | Low | Root | Full OS in container |
| KVM/QEMU | Hardware VM | High | Root / KVM group | Maximum security |

---

## Defense Notes

- **No sandbox replaces operational security.** A sandboxed browser that logs into Facebook still identifies you.
- Firejail and bubblewrap share the host kernel — a kernel exploit may escape the sandbox.
- Docker containers share the host kernel. Use VMs for untrusted code execution.
- systemd-nspawn provides weaker isolation than Docker on some metrics (fewer seccomp filters by default).
- KVM/QEMU is the gold standard — separate kernel, separate memory space, hardware-enforced isolation.
- **Clipboard sharing** between sandbox and host leaks data. Disable shared clipboards.
- **Bind mounts** to the host filesystem allow a sandboxed process to read/write real files. Only mount what's necessary.
- **X11 sharing** allows keylogging and screen capture from sandbox to host. Use Wayland or disable X11 forwarding for untrusted apps.

---

## Ephemeral Session Script (Firejail)

```bash
#!/bin/bash
# Launch Firefox with a completely disposable profile
# Nothing persists after closing
PROFILE=$(mktemp -d)
firejail --private="$PROFILE" --private-tmp --net=none firefox -no-remote
rm -rf "$PROFILE"

# Or even simpler:
firejail --private firefox
```

---

## Legal Warning

Sandboxing is a security tool. Using it to contain malware analysis, exploit development, or security research is legal. Using it to bypass corporate security controls or conduct unauthorized access is not.
