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
/var/log/audit/        # Auditd logs (detailed syscalls)
journalctl             # systemd journal (everything in one place)
```

### Detect brute force SSH

```bash
# Count failed login attempts per IP
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head -10

# More precise: extract IPs from failed SSH (IPv4 and IPv6)
grep "Failed password" /var/log/auth.log | grep -oP 'from \K[0-9a-f:.]+' | sort | uniq -c | sort -rn | head -10

# Top 10 attacking IPs with first and last seen time
grep "Failed password" /var/log/auth.log | awk '{ip=$(NF-3); if($1$2 ~ /^[A-Z][a-z]{2}[0-9]{1,2}/) print ip}' | sort | uniq -c | sort -rn | head -10

# Count by unique username attempted (password spraying detection)
grep "Failed password" /var/log/auth.log | grep -oP 'for \K\S+' | sort | uniq -c | sort -rn | head -10

# Successful logins from unusual IPs
grep "Accepted password" /var/log/auth.log

# Successful logins in last 24 hours
grep "$(date -d 'yesterday' '+%b %e')" /var/log/auth.log | grep "Accepted"

# Find invalid users (username enumeration)
grep "Invalid user" /var/log/auth.log | awk '{print $8}' | sort | uniq -c | sort -rn | head -10
```

### Detect suspicious sudo usage

```bash
# All sudo commands run
grep "sudo" /var/log/auth.log | grep "COMMAND=" | tail -20

# Sudo by non-root users
grep "sudo" /var/log/auth.log | grep -v "USER=root" | head -20

# Failed sudo attempts (bad password or unauthorized)
grep "sudo.*authentication failure" /var/log/auth.log

# Sudo commands run by specific user
grep "sudo.*USER=www-data" /var/log/auth.log
```

### Detect web attacks from Apache/Nginx logs

```bash
# SQL injection attempts
grep -iE "union.*select|select.*from|drop table|--\+|1=1|OR '1.*'1" /var/log/apache2/access.log | head -10

# LFI / Path traversal attempts
grep -iE "\.\./\.\.|/etc/passwd|/etc/shadow|php://filter|file://|/proc/self" /var/log/apache2/access.log | head -10

# XSS attempts
grep -iE "<script|<img|onerror=|onload=|javascript:|alert\(" /var/log/apache2/access.log | head -10

# Command injection attempts
grep -iE ";id;|;whoami;|;cat |;ls |;wget |;curl |\|\|id|&&id|\`id\`" /var/log/apache2/access.log | head -10

# Shellshock attempts
grep -iE '\(\)\s*\{' /var/log/apache2/access.log | head -10

# Top requesting IPs
awk '{print $1}' /var/log/apache2/access.log | sort | uniq -c | sort -rn | head -10

# Suspicious user agents
awk -F'"' '{print $6}' /var/log/apache2/access.log | sort | uniq -c | sort -rn | head -10

# HTTP methods (detect PUT/DELETE abuse)
awk '{print $6}' /var/log/apache2/access.log | tr -d '"' | sort | uniq -c | sort -rn

# Requests by hour (detect automated scanning)
awk '{print $4}' /var/log/apache2/access.log | awk -F: '{print $2}' | sort | uniq -c | sort -rn

# 4xx/5xx error rates by IP
awk '{if($9 ~ /^[45]/) print $1}' /var/log/apache2/access.log | sort | uniq -c | sort -rn | head -10

# Non-200 requests that send data (potential exfiltration)
awk '{if($9 ~ /^[45]/ && $10 > 1000) print $1, $7, $9, $10}' /var/log/apache2/access.log | head -10
```

### Real-time log monitoring

```bash
# Watch log in real-time
tail -f /var/log/auth.log

# Multi-log view (install: sudo apt install multitail)
multitail /var/log/auth.log /var/log/apache2/access.log

# Real-time alert on SSH brute force
tail -f /var/log/auth.log | while read line; do
    if echo "$line" | grep -q "Failed password"; then
        IP=$(echo "$line" | grep -oP 'from \K[0-9.]+')
        USER=$(echo "$line" | grep -oP 'for \K\S+')
        echo "[ALERT] $(date): SSH brute force from $IP (user: $USER)"
    fi
done

# Count connections per IP in real-time
ss -tan state established | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort -rn
```

### journalctl — systemd log viewer

```bash
# View logs since boot
journalctl -b

# View SSH service logs
journalctl -u ssh --since "1 hour ago"

# View kernel messages
journalctl -k

# View logs with priority (0=emerg, 3=error, 4=warning)
journalctl -p 3 -b  # All errors since boot

# Follow logs in real-time (like tail -f)
journalctl -f

# View logs by user
journalctl _UID=1000

# Export logs for analysis
journalctl --since "2024-01-01" --until "2024-01-02" > /tmp/logs_jan1.txt

# Search for specific events
journalctl | grep -i "segfault\|oom\|panic\|error"
```

---

## 2. Windows Event Log Analysis

### Key Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Logoff |
| 4648 | Logon with explicit credentials (runas) |
| 4672 | Admin logon (special privileges assigned) |
| 4688 | Process creation (command line auditing) |
| 4689 | Process termination |
| 4697 | Service installed |
| 4700 | Scheduled task enabled |
| 4719 | Audit policy change (attacker disabling logging) |
| 4720 | User account created |
| 4728 | User added to security-enabled global group |
| 4732 | User added to security-enabled local group |
| 4768 | Kerberos TGT requested (AS-REQ) |
| 4769 | Kerberos service ticket requested (TGS-REQ) |
| 4776 | NTLM authentication |
| 4771 | Kerberos pre-auth failed (AS-REP roasting) |
| 5140 | Network share accessed |
| 5145 | Network share object accessed |
| 7045 | Service installed (System log) |

### Detect brute force (Event 4625)

```powershell
# Count failed logins by IP in last 24 hours
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625; StartTime=(Get-Date).AddHours(-24)} |
  ForEach-Object {
    $ip = $_.Properties[18].Value
    [PSCustomObject]@{IP=$ip; Time=$_.TimeCreated}
  } | Group-Object IP | Sort-Object Count -Descending | Select-Object -First 10 Count, Name

# Failed logins by hour (detect automated attacks)
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625; StartTime=(Get-Date).AddHours(-24)} |
  Group-Object { $_.TimeCreated.Hour } |
  Select Name, Count | Sort Name

# Failed logins by username (password spraying)
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625} -MaxEvents 1000 |
  ForEach-Object { $_.Properties[5].Value } |
  Group-Object | Sort-Object Count -Descending | Select -First 10
```

### Detect suspicious process creation (Event 4688)

```powershell
# PowerShell spawned by Office (macro attack)
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4688} -MaxEvents 1000 |
  Where-Object {
    ($_.Properties[5].Value -match "powershell|cmd") -and
    ($_.Properties[5].Value -match "WINWORD|EXCEL|OUTLOOK|POWERPNT")
  }

# Processes run from suspicious locations
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4688} -MaxEvents 1000 |
  Where-Object {
    $_.Properties[5].Value -match "\\\\AppData\\\\Local\\\\Temp|\\\\Windows\\\\Temp|\\\\Public\\\\"
  } | Select-Object TimeCreated,
    @{n='Process';e={$_.Properties[5].Value}},
    @{n='Parent';e={$_.Properties[13].Value}}

# LOLBins (Living Off the Land Binaries)
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4688} -MaxEvents 1000 |
  Where-Object {
    $_.Properties[5].Value -match "rundll32|regsvr32|mshta|cscript|wscript|certutil|msbuild"
  }
```

### Detect Kerberoasting (Event 4769)

```powershell
# Multiple TGS requests with RC4 encryption in short time
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4769} |
  Where-Object { $_.Properties[6].Value -eq "0x17" } |  # 0x17 = RC4-HMAC
  Group-Object { $_.Properties[1].Value } |              # Service name
  Sort-Object Count -Descending | Select -First 10
```

---

## 3. SIEM Rules (Sigma Format)

Sigma is the open standard for SIEM detection rules. Convert to Splunk, ELK, QRadar with `sigma-cli`.

### Rule: SSH Brute Force Detection

```yaml
title: Linux SSH Brute Force
id: a1b2c3d4-e5f6-7890-abcd-ef1234567890
status: stable
description: Detects multiple failed SSH login attempts from same source
author: security_team
date: 2024/01/01

logsource:
  product: linux
  service: auth

detection:
  selection:
    message|contains: 'Failed password'
  timeframe: 5m
  condition: selection | count() by source_ip > 10

level: medium

falsepositives:
  - Legitimate users forgetting passwords
  - Automated configuration management tools

tags:
  - attack.credential_access
  - attack.t1110
```

### Rule: Reverse Shell Detection

```yaml
title: Reverse Shell Established
id: b2c3d4e5-f6a7-8901-bcde-f12345678901
status: stable
description: Detects reverse shell connections via common techniques

logsource:
  category: process_creation
  product: linux

detection:
  selection:
    CommandLine|contains:
      - '/dev/tcp/'
      - '/dev/udp/'
      - 'bash -i >&'
      - 'nc -e /bin/sh'
      - 'nc -e /bin/bash'
      - 'ncat -e'
      - 'python -c *socket*'
      - 'python3 -c *socket*'
      - 'perl -e *socket*'
      - 'ruby -e *socket*'
      - 'php -r *fsockopen*'

  condition: selection

level: high

tags:
  - attack.execution
  - attack.t1059
```

### Rule: Mimikatz Detection (Windows)

```yaml
title: Mimikatz Usage Detected
id: c3d4e5f6-a7b8-9012-cdef-123456789012
status: stable
description: Detects Mimikatz via process access, command line, or loaded DLL

logsource:
  product: windows
  service: security

detection:
  selection_access:
    EventID: 4663
    ObjectName|endswith: '\lsass.exe'
    AccessMask: '0x1010'

  selection_cmdline:
    EventID: 4688
    CommandLine|contains:
      - 'mimikatz'
      - 'sekurlsa::'
      - 'lsadump::'
      - 'privilege::debug'
      - 'Invoke-Mimikatz'

  selection_dll:
    EventID: 7  # Sysmon: Image loaded
    ImageLoaded|endswith: '\mimilib.dll'

  condition: 1 of selection_*

level: high

falsepositives:
  - Legitimate credential management tools (CyberArk, Thycotic)

tags:
  - attack.credential_access
  - attack.t1003
```

### Rule: Web Application Attack Detection

```yaml
title: Web Attack Pattern Detection
id: d4e5f6a7-b8c9-0123-defa-234567890123
status: experimental
description: Detects common web attack patterns in access logs

logsource:
  category: webserver

detection:
  sql_injection:
    cs-method: GET
    cs-uri-query|contains:
      - 'UNION SELECT'
      - "OR '1'='1"
      - "OR 1=1"
      - 'DROP TABLE'
      - 'information_schema'

  path_traversal:
    cs-uri|contains:
      - '../'
      - '..\\'
      - '/etc/passwd'
      - '/etc/shadow'
      - '/proc/self/environ'

  xss:
    cs-uri-query|contains:
      - '<script>'
      - 'javascript:'
      - 'onerror='
      - 'onload='
      - 'alert('

  command_injection:
    cs-uri-query|re: '(;|\||\|\||&|&&)\s*(whoami|id|cat|ls|uname|wget|curl)'

  condition: 1 of them

level: medium
```

---

## 4. ELK Stack Quick Setup (Docker)

```bash
#!/bin/bash
# elk_stack_setup.sh — Single-node ELK for log analysis

# Create Docker network
docker network create elk-net 2>/dev/null

# Elasticsearch (single node)
docker run -d --name elasticsearch --net elk-net \
  -p 9200:9200 -p 9300:9300 \
  -e "discovery.type=single-node" \
  -e "xpack.security.enabled=false" \
  -e "ES_JAVA_OPTS=-Xms1g -Xmx1g" \
  docker.elastic.co/elasticsearch/elasticsearch:8.12.0

# Kibana
docker run -d --name kibana --net elk-net \
  -p 5601:5601 \
  -e "ELASTICSEARCH_HOSTS=http://elasticsearch:9200" \
  docker.elastic.co/kibana/kibana:8.12.0

# Wait for services
echo "[*] Waiting for Elasticsearch..."
until curl -s http://localhost:9200 &>/dev/null; do sleep 5; done
echo "[+] Elasticsearch ready"

echo "[*] Waiting for Kibana..."
until curl -s http://localhost:5601 &>/dev/null; do sleep 5; done
echo "[+] Kibana ready at http://localhost:5601"

# Install and configure Filebeat to ship logs
echo "[*] Setting up Filebeat..."
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-8.12.0-amd64.deb
sudo dpkg -i filebeat-8.12.0-amd64.deb 2>/dev/null

sudo filebeat modules enable system nginx apache
sudo filebeat setup -e \
  -E output.elasticsearch.hosts='["localhost:9200"]' \
  -E setup.kibana.host=localhost:5601
sudo systemctl start filebeat

echo "[+] ELK stack running!"
echo "    Elasticsearch: http://localhost:9200"
echo "    Kibana:        http://localhost:5601"
echo "    Filebeat:      shipping system logs"
```

### Quick Log Visualization with ELK

```
1. Open http://localhost:5601
2. Kibana -> Discover -> Create data view -> filebeat-*
3. Search: "Failed password" — see all SSH brute force attempts
4. Filter: auth.log AND "Invalid user" — detect username enumeration
5. Visualize: Create bar chart of failed logins by IP over time
```

---

## 5. Practical Detection Lab

```bash
#!/bin/bash
# detection_lab.sh — Simulate and detect attacks in logs

echo "========================================="
echo "Log Analysis & Detection Lab"
echo "========================================="
LAB_MARKER="DETECTION_LAB_$(date +%s)"

# 1. SSH brute force simulation (safely)
echo ""
echo "[1] Checking existing SSH brute force attempts:"
FAILED_COUNT=$(grep "Failed password" /var/log/auth.log 2>/dev/null | wc -l || echo "0")
echo "  Total failed attempts: $FAILED_COUNT"

echo ""
echo "  Top attacking IPs:"
grep "Failed password" /var/log/auth.log 2>/dev/null | \
  grep -oP 'from \K[0-9.]+' | sort | uniq -c | sort -rn | head -5

# 2. Check sudo usage
echo ""
echo "[2] Recent sudo commands:"
grep "sudo.*COMMAND=" /var/log/auth.log 2>/dev/null | tail -10 | \
  sed 's/.*COMMAND=/  sudo /'

# 3. Check web server logs (if running)
echo ""
echo "[3] Web server security scan:"
if systemctl is-active --quiet apache2 2>/dev/null || \
   systemctl is-active --quiet nginx 2>/dev/null; then

    LOGFILE=""
    [ -f /var/log/apache2/access.log ] && LOGFILE=/var/log/apache2/access.log
    [ -f /var/log/nginx/access.log ] && LOGFILE=/var/log/nginx/access.log

    if [ -n "$LOGFILE" ]; then
        echo "  Log file: $LOGFILE"
        echo ""

        # SQL injection probes
        SQLI=$(grep -ciE "union.*select|select.*from|1=1|drop table" "$LOGFILE" 2>/dev/null)
        echo "  SQL injection attempts:  $SQLI"

        # LFI attempts
        LFI=$(grep -ciE "\.\./\.\.|/etc/passwd" "$LOGFILE" 2>/dev/null)
        echo "  Path traversal attempts: $LFI"

        # XSS attempts
        XSS=$(grep -ciE "<script|javascript:|onerror=" "$LOGFILE" 2>/dev/null)
        echo "  XSS attempts:            $XSS"

        # Top IPs
        echo ""
        echo "  Top 5 IPs:"
        awk '{print $1}' "$LOGFILE" 2>/dev/null | sort | uniq -c | sort -rn | head -5

        # 404 errors (scanning)
        echo ""
        echo "  Recent 404s:"
        grep " 404 " "$LOGFILE" 2>/dev/null | tail -5 | awk '{print $1, $7}'
    fi
else
    echo "  No web server running (install apache2 or nginx for this test)"
fi

# 4. Check kernel log for OOM/panic
echo ""
echo "[4] Kernel anomalies:"
dmesg 2>/dev/null | grep -iE "segfault|oom|panic|bug|call trace" | tail -5 || \
  journalctl -k -p 3 --since "1 day ago" 2>/dev/null | tail -5

# 5. Failed systemd services
echo ""
echo "[5] Failed systemd services:"
systemctl --failed 2>/dev/null | head -10 || echo "  systemctl not available"

# 6. Current established connections
echo ""
echo "[6] Current established connections:"
ss -tunap state established 2>/dev/null | head -20 || \
  netstat -tunap 2>/dev/null | grep ESTABLISHED | head -15

# 7. Recently modified files in /tmp and /dev/shm
echo ""
echo "[7] Suspicious temp files (last 1 hour):"
find /tmp /dev/shm /var/tmp -type f -mmin -60 -ls 2>/dev/null | head -15

# 8. Check audit log (if auditd installed)
echo ""
echo "[8] Audit log check:"
if [ -f /var/log/audit/audit.log ]; then
    echo "  Recent execve calls:"
    grep "type=SYSCALL.*execve" /var/log/audit/audit.log 2>/dev/null | tail -5 | \
      sed 's/.*exe="/  /' | sed 's/"//g'
fi

echo ""
echo "[+] Lab complete. Review the data above for attack patterns."
```

---

## 6. Sigma Rule Converter (sigma-cli)

```bash
# Install sigma-cli
pip install sigma-cli

# Convert Sigma rule to Elasticsearch query
sigma convert -t es-query -p ecs_windows rules/windows_process_creation_mimikatz.yml

# Convert to Splunk SPL
sigma convert -t splunk rules/linux_auth_ssh_bruteforce.yml

# Convert to Kibana query
sigma convert -t lucene rules/web_attack_patterns.yml

# List all available backends
sigma list targets
```

---

## Tools Summary

| Tool | Purpose |
|---|---|
| `journalctl` | systemd log viewer — query any service's logs |
| `grep` / `awk` / `sed` | Text-based log analysis (the fundamentals) |
| `lnav` | Log file navigator with syntax highlighting and SQL queries |
| `GoAccess` | Real-time web log analyzer (terminal and HTML) |
| `ELK Stack` (Elasticsearch + Logstash + Kibana) | Centralized logging + SIEM |
| `Sigma` | Universal detection rule format (sigma-cli to convert) |
| `Hayabusa` | Windows event log fast triage (Rust, handles huge EVTX files) |
| `Zircolite` | EVTX to SIGMA detection without full SIEM |
| `Wazuh` | Open-source SIEM + XDR (fork of OSSEC) |
| `auditd` | Linux kernel-level auditing framework |
| `fail2ban` | Automatically ban IPs that show malicious signs |

---

## Defense Notes

- **Log everything** — you can't detect what you don't log (enable auditd, Sysmon, PowerShell logging)
- **Centralize logs** — attacker deletes local logs; SIEM still has a copy (ship to ELK/Splunk in real-time)
- **Immutable logging** — write-once-read-many (WORM) storage prevents log tampering
- **Monitor EventID 4719 (Windows)** — audit policy change = attacker disabling logging before attack
- **Correlate across sources** — single log line is noise; auth failure + process creation + network outbound = signal
- **Set up alerts** — don't just collect logs; alert on high-fidelity Sigma rules
- **Test your detection** — run simulated attacks and verify they appear in your SIEM
- After this lab: run `journalctl -u ssh --since "1 hour ago"` and see who's attacking your server right now
