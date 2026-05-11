# Log Analysis & SIEM Detection — Lab

## Overview

Understanding how attacks appear in logs is critical — both for defenders and for attackers who need to evade detection. This lab covers reading logs, detecting common attacks, and writing SIEM rules. All against your **own systems**.

---

## 1. Linux Log Analysis

### Key log files

```bash
/var/log/syslog        # System events
/var/log/auth.log      # Authentication (logins, sudo)
/var/log/kern.log      # Kernel messages
/var/log/apache2/      # Apache access/error logs
/var/log/nginx/        # Nginx access/error logs
/var/log/mail.log      # Mail server
/var/log/fail2ban.log  # Fail2ban blocks
journalctl             # systemd journal
```

### Detect brute force SSH

```bash
# Count failed login attempts
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn

# Top 10 attacking IPs
grep "Failed password" /var/log/auth.log | grep -oP 'from \K[0-9.]+' | sort | uniq -c | sort -rn | head -10

# Successful logins from unusual IPs
grep "Accepted password" /var/log/auth.log
```

### Detect suspicious sudo usage

```bash
# All sudo commands
cat /var/log/auth.log | grep sudo | grep -oP 'COMMAND=\K.*'

# sudo by non-standard users
grep "sudo" /var/log/auth.log | grep -v "sudo:.*USER=root"

# Failed sudo attempts
grep "sudo.*authentication failure" /var/log/auth.log
```

### Detect web attacks from Apache logs

```bash
# SQL injection attempts
grep -i "union\|select\|drop\|--\|1=1" /var/log/apache2/access.log

# LFI attempts
grep -i "\.\.\/\|etc/passwd\|php://" /var/log/apache2/access.log

# Scan/XSS probes
grep -i "<script\|alert(" /var/log/apache2/access.log

# Suspicious user agents
awk -F'"' '{print $6}' /var/log/apache2/access.log | sort | uniq -c | sort -rn | head -10

# Top IPs
awk '{print $1}' /var/log/apache2/access.log | sort | uniq -c | sort -rn | head -10

# Requests by time (hourly)
awk '{print $4}' /var/log/apache2/access.log | awk -F: '{print $2}' | sort | uniq -c | sort -rn
```

### Real-time log monitoring

```bash
# Watch logs in real-time
tail -f /var/log/auth.log
tail -f /var/log/apache2/access.log

# Multi-log view
multitail /var/log/auth.log /var/log/apache2/access.log

# Alert on keywords
tail -f /var/log/auth.log | while read line; do
    if echo "$line" | grep -q "Failed password"; then
        IP=$(echo "$line" | grep -oP 'from \K[0-9.]+')
        echo "[ALERT] SSH brute force from $IP"
    fi
done
```

---

## 2. Windows Event Log Analysis

### Key Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Logoff |
| 4648 | Logon with explicit credentials |
| 4672 | Admin logon (special privileges assigned) |
| 4688 | Process creation |
| 4697 | Service installation |
| 4700 | Scheduled task enabled |
| 4719 | Audit policy change |
| 4720 | User account created |
| 4732 | User added to group |
| 4768 | Kerberos TGT requested |
| 4769 | Kerberos service ticket requested |
| 4776 | NTLM authentication |
| 7045 | Service installed |

### Detect brute force (Event 4625)

```powershell
# Count failed logins by IP
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625} |
  Select-Object @{n='IP';e={$_.Properties[18].Value}} |
  Group-Object IP | Sort-Object Count -Descending | Select -First 10

# Failed logins over time
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625; StartTime=(Get-Date).AddHours(-24)} |
  Group-Object { $_.TimeCreated.Hour } |
  Select Name, Count | Sort Name
```

### Detect suspicious process creation (Event 4688)

```powershell
# PowerShell spawned by Office (macro attack)
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4688} |
  Where-Object { $_.Properties[2].Value -match "powershell|cmd" -and
                 $_.Properties[4].Value -match "WINWORD|EXCEL|OUTLOOK" }

# Suspicious process run from temp
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4688} |
  Where-Object { $_.Properties[5].Value -match "\\\\AppData\\\\Local\\\\Temp" }

# Rundll32, regsvr32, mshta (LOLBins)
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4688} |
  Where-Object { $_.Properties[2].Value -match "rundll32|regsvr32|mshta|cscript|wscript" }
```

### Detect Kerberoasting (Event 4769)

```powershell
# Multiple TGS requests with RC4 encryption
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4769} |
  Where-Object { $_.Properties[6].Value -eq "0x17" } |  # RC4
  Group-Object { $_.Properties[1].Value } |
  Where-Object Count -gt 10  # Threshold
```

### Detect Pass-the-Hash (Event 4624 + 4672)

```powershell
# Logon with NTLM from a different machine than usual
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4624} |
  Where-Object { $_.Properties[9].Value -eq 3 -and  # Network logon
                 $_.Properties[11].Value -eq "NTLM" }  # NTLM auth
```

---

## 3. SIEM Rules (Sigma Format)

Sigma is the open standard for SIEM detection rules. A Sigma rule converts to Splunk, ELK, QRadar, etc.

### Example — Detecting Mimikatz

```yaml
title: Mimikatz Detection
id: a5f8e9d6-8c7b-4a3e-9f2d-1e4b5c6a7d8e
status: experimental
description: Detects Mimikatz in process access (Event 4663 with specific access mask)

logsource:
  product: windows
  service: security
  category: process_access

detection:
  selection:
    EventID: 4663
    ProcessName|endswith: '\lsass.exe'
    AccessMask: '0x1010'  # PROCESS_QUERY_INFORMATION | PROCESS_VM_READ
  
  condition: selection

level: high

falsepositives:
  - Legitimate admin tools

tags:
  - attack.credential_accessing
  - attack.T1003.001
```

### Detecting Reverse Shell

```yaml
title: Reverse Shell via Network Connection
id: b6e7f8a9-1d2c-3b4e-5f6a-7b8c9d0e1f2a
status: experimental

logsource:
  category: process_creation
  product: windows

detection:
  selection:
    Image|endswith: 'cmd.exe' or 'powershell.exe' or 'sh' or 'bash'
    CommandLine|contains: 
      - '/dev/tcp/'
      - '/dev/udp/'
      - 'New-Object Net.Sockets.TCPClient'
      - 'bash -i >&'
      - 'nc -e'
      - 'ncat -e'
      - 'invoke-expression'
  
  condition: selection

level: high
```

### Detecting LLMNR Poisoning

```yaml
title: LLMNR/NBT-NS Poisoning via Responder
id: c7d8e9f0-2a3b-4c5d-6e7f-8a9b0c1d2e3f

logsource:
  product: windows
  service: security

detection:
  selection:
    EventID: 4697  # Service installed
    ServiceName: 'Responder'
  
  condition: selection

level: medium
```

---

## 4. Practical Detection — Attack Chain

```bash
#!/bin/bash
# Detection lab — Simulate and detect attacks

echo "========================================="
echo "Log Analysis & Detection Lab"
echo "========================================="

# 1. Simulate SSH brute force (locally)
echo ""
echo "[1] Simulating SSH brute force..."
for i in $(seq 1 5); do
    sshpass -p "wrongpass" ssh -o StrictHostKeyChecking=no \
      -o ConnectTimeout=3 localhost "whoami" 2>/dev/null
done

echo ""
echo "[2] Checking auth.log for failed attempts:"
grep "Failed password" /var/log/auth.log | tail -5

# 3. Simulate sudo abuse
echo ""
echo "[3] Checking sudo usage:"
sudo -l 2>/dev/null
grep "sudo" /var/log/auth.log | tail -5

# 4. Web attack detection (requires web server)
if systemctl is-active apache2 &>/dev/null || systemctl is-active nginx &>/dev/null; then
    echo ""
    echo "[4] Testing web attack detection..."
    curl -s "http://localhost/?id=1'%20OR%201=1--" -o /dev/null
    curl -s "http://localhost/?file=../../../etc/passwd" -o /dev/null
    
    echo ""
    echo "[5] Checking web logs for attacks:"
    grep -i "union\|\.\.\/\|etc/passwd" /var/log/apache2/access.log 2>/dev/null || \
      echo "  No web server logs found"
fi

# 6. Check current SSH attacks from internet
echo ""
echo "[6] Current brute force attempts against this server:"
if [ -f /var/log/auth.log ]; then
    COUNT=$(grep "Failed password" /var/log/auth.log | wc -l)
    echo "  $COUNT total failed attempts"
    TOP_IPS=$(grep "Failed password" /var/log/auth.log | \
      grep -oP 'from \K[0-9.]+' | sort | uniq -c | sort -rn | head -5)
    echo "  Top attackers:"
    echo "$TOP_IPS"
fi

echo ""
echo "[+] Lab complete. Review the detection rules above."
```

---

## 5. ELK Stack Quick Setup

```bash
# Elasticsearch + Kibana + Filebeat for centralized logging
docker run -d --name elasticsearch -p 9200:9200 \
  -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:8.5.0

docker run -d --name kibana -p 5601:5601 \
  -e "ELASTICSEARCH_HOSTS=http://elasticsearch:9200" \
  docker.elastic.co/kibana/kibana:8.5.0

# Ship Linux logs
sudo apt install -y filebeat
sudo filebeat modules enable system
sudo filebeat setup
sudo systemctl start filebeat
```

---

## Tools Summary

| Tool | Purpose |
|---|---|
| `journalctl` | systemd log viewer |
| `grep` / `awk` | Text-based log analysis |
| `lnav` | Log file navigator (GUI) |
| `GoAccess` | Real-time web log analyzer |
| `ELK Stack` | Centralized logging + SIEM |
| `Sigma` | Universal detection rule format |
| `Hayabusa` | Windows event log fast triage |
| `Zircolite` | EVTX to SIGMA detection |

---

## Defense Notes

- **Log everything** — you can't detect what you don't log
- **Centralize logs** — attacker deletes local logs, SIEM still has a copy
- **Immutable logging** — write-once-read-many storage prevents tampering
- **Monitor EventID 4719** — audit policy change (attacker disabling logging)
- **Correlate across sources** — single log is noise; multiple logs are signal
- After this lab: run `journalctl -u ssh --since "1 hour ago"` and see who's attacking your server right now
