# Containerization & Sandboxing

## Overview

Isolate apps and browsing sessions so a compromise in one doesn't leak data from another. Each session gets a fresh, isolated environment with no access to your real system.

---

## 1. Firejail — Lightweight App Sandboxing

Firejail uses Linux namespaces to sandbox applications with minimal overhead.

### Install

```bash
sudo apt install -y firejail firejail-profiles
```

### Basic Usage

```bash
# Run Firefox isolated
firejail firefox

# Run with a custom profile (no network, no home access)
firejail --net=none firefox

# Run without network, no /home access, no /tmp
firejail --net=none --noroot firefox

# Completely disposable browser
firejail --private firefox
# Creates a temporary home directory — nothing persists
```

### Network Isolation

```bash
# Run with no network access at all
firejail --net=none some-app

# Run through Tor (SOCKS proxy)
firejail --net=eth0 --dns=127.0.0.1 --tor firefox

# Run in isolated network namespace
firejail --net=eth0 --ip=10.10.10.10 firefox
```

### File System Restrictions

```bash
# Read-only home
firejail --read-only=~ firefox

# Block specific directories
firejail --blacklist=~/.ssh firefox

# Only allow specific directories
firejail --whitelist=~/Downloads firefox

# Private home (empty, temporary)
firejail --private=~/sandbox-home firefox
```

### Persistent Profiles

```bash
# Copy default profile
cp /etc/firejail/firefox.profile ~/.config/firejail/

# Edit and customize
# Example additions:
# readonly ${HOME}
# netfilter /etc/firejail/nonet.net
# private
# caps.drop all
```

### Browser Profiles

```bash
# Different Firefox profiles for different contexts
firejail --profile=work firefox -P work -no-remote
firejail --profile=personal firefox -P personal -no-remote
firejail --profile=banking firefox -P banking -no-remote
```

---

## 2. Docker — Full Container Isolation

### Install

```bash
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
# Log out and back in
```

### Run a disposable browser

```bash
# Pull a browser image
docker run -d \
  --name disposable-browser \
  --rm \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  jlesage/firefox

# Access at http://localhost:5800
```

### Run through Tor

```bash
# Start Tor container
docker run -d --name tor-proxy dperson/torproxy

# Run app through Tor
docker run --rm \
  --net container:tor-proxy \
  alpine sh -c "apk add curl && curl --socks5 tor-proxy:9050 ifconfig.me"
```

### Run with no network at all

```bash
docker run --rm --network none alpine sh
```

### Persistent isolated environments

```bash
# Create a dedicated Docker volume for each container
docker volume create work-env
docker run -it --mount source=work-env,target=/home/user ubuntu bash
```

---

## 3. Systemd-nspawn — Lightweight Container

No Docker daemon needed, uses kernel namespaces directly.

```bash
# Install
sudo apt install -y systemd-container

# Create a minimal Debian container
sudo debootstrap stable /var/lib/machines/debian

# Boot it
sudo systemd-nspawn -D /var/lib/machines/debian

# With networking and X11
sudo systemd-nspawn \
  --bind=/tmp/.X11-unix \
  --setenv=DISPLAY=$DISPLAY \
  -D /var/lib/machines/debian
```

---

## 4. Virtual Machines — Strongest Isolation

Heavier, but complete isolation at the hardware level.

### QEMU/KVM (Linux)

```bash
sudo apt install -y qemu-kvm libvirt-daemon virt-manager

# Create a VM with virt-manager (GUI)
virt-manager

# Or CLI (lightweight)
qemu-system-x86_64 -enable-kvm -m 2048 -cdrom tails.iso
```

### Vagrant (repeatable VMs)

```bash
vagrant init ubuntu/focal64
vagrant up
vagrant ssh
# Destroy when done
vagrant destroy -f
```

---

## 5. Qubes OS — Security by Compartmentalization

Not a tool but an entire OS built on Xen hypervisor. Each app runs in its own VM (called a "qube").

- Dedicated qube for banking, one for work, one for personal browsing
- Copy/paste and file sharing require explicit action
- Networking qube routes traffic through Tor/VPN

https://www.qubes-os.org

---

## 6. Per-Session Strategies

### Ephemeral Browser Profiles

```bash
#!/bin/bash
# Create a fresh Firefox profile per session
PROFILE_DIR=$(mktemp -d /tmp/firefox-XXXXXX)
firefox -no-remote -profile "$PROFILE_DIR"
rm -rf "$PROFILE_DIR"
```

### Firejail + Tor per Tab

```bash
# Each tab in a separate sandbox
firejail --private --net=eth0 --tor firefox -new-tab "https://example.com"
```

### Docker + RAM Disk (no traces)

```bash
# Everything in RAM, wiped on shutdown
docker run --rm --tmpfs /tmp:size=100M alpine sh
```

---

## 7. Quick Reference

| Tool | Isolation level | Overhead | Persistence | Use case |
|---|---|---|---|---|
| Firejail | Process namespace | Very low | Optional | Quick browser sandbox |
| Docker | Container | Low | Configurable | App isolation, dev envs |
| systemd-nspawn | Container | Low | Configurable | Lightweight full OS |
| KVM/QEMU | Hardware VM | High | Configurable | Max isolation, Tails |
| Qubes | Hypervisor | High | By design | Ultimate compartmentalization |

---

## Security Notes

- **No sandbox replaces operational security** — behavior still matters
- Firejail can be escaped by privileged processes — use VMs for high-risk activities
- Docker containers share the host kernel — a kernel exploit breaks isolation
- VMs are the strongest isolation without dedicated hardware
- **Config file extraction:** if you store keys/configs on the host, sandboxed apps can still read them if bind-mounted
- **Clipboard sharing** leaks data between sandboxes — disable shared clipboards
