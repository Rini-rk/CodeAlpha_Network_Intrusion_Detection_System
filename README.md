# 🛡️ Task 4: Network Intrusion Detection System (NIDS)

## Overview
A fully functional Network Intrusion Detection System built using **Snort 3** on **Parrot OS / Kali Linux**, capable of detecting real-time network threats including port scans, SSH brute force, DNS queries, and more.

---

## 🔧 Tools Used
- **Snort++ 3.1.82.0** — Open-source NIDS engine
- **Parrot OS** — Debian-based security Linux distribution
- **iptables** — Firewall for response mechanisms
- **Nmap** — Used to generate and test port scan alerts

---

## 📁 Project Structure

nids-project/
├── snort.conf          # Main Snort 3 configuration (Lua syntax)
├── local.rules         # Custom detection rules
├── screenshots/        # Terminal screenshots of alerts
└── README.md           # Project documentation

---

## ⚙️ Configuration

### Network Details
- Interface: `wlp2s0` / `eth0`
- Home Network: `10.64.86.0/24`
- Snort Mode: Network IDS (passive monitoring)

### snort.conf (Snort 3 / Lua Syntax)
```lua
HOME_NET = "10.64.86.0/24"
EXTERNAL_NET = "!10.64.86.0/24"

ips =
{
    enable_builtin_rules = true,
    rules = [[
        include /etc/snort/rules/local.rules
    ]]
}

alert_fast = { file = true, packet = false }
output = { logdir = "/var/log/snort" }
```

---

## 📋 Detection Rules

| SID | Rule Name | Protocol | Port | Severity |
|-----|-----------|----------|------|----------|
| 1000001 | ICMP Ping Detection | ICMP | ANY | Low |
| 1000002 | SSH Brute Force | TCP | 22 | Critical |
| 1000003 | Port Scan (SYN) | TCP | ANY | High |
| 1000005 | HTTP Traffic Monitor | TCP | 80 | Low |
| 1000006 | DNS Query Detection | UDP | 53 | Low |
| 1000007 | RDP Connection Attempt | TCP | 3389 | High |
| 1000008 | FTP Connection Attempt | TCP | 21 | Medium |
| 1000009 | Telnet Connection Attempt | TCP | 23 | High |

---

## 🚀 How to Run

### 1. Install Snort
```bash
sudo apt update && sudo apt install snort -y
```

### 2. Configure
```bash
sudo cp snort.conf /etc/snort/snort.conf
sudo cp local.rules /etc/snort/rules/local.rules
```

### 3. Validate
```bash
sudo snort -T -c /etc/snort/snort.conf
```

### 4. Enable Promiscuous Mode
```bash
sudo ip link set eth0 promisc on
```

### 5. Run NIDS
```bash
sudo snort -c /etc/snort/snort.conf -i eth0 -A alert_fast
```

### 6. Monitor Alerts
```bash
sudo tail -f /var/log/snort/alert_fast.txt
```

---

## 🔍 Test & Generate Alerts

```bash
# ICMP test
ping <your-ip>

# Port scan test
sudo nmap -sS <your-ip>

# HTTP test
curl http://<your-ip>
```

---

## 🛡️ Response Mechanisms

### Block attacker IP
```bash
sudo iptables -A INPUT -s <attacker-ip> -j DROP
```

### Auto-block script
```bash
tail -f /var/log/snort/alert_fast.txt | while read line; do
  IP=$(echo $line | grep -oP '\d+\.\d+\.\d+\.\d+' | head -1)
  [ ! -z "$IP" ] && sudo iptables -A INPUT -s $IP -j DROP
done
```

### Run as daemon
```bash
sudo snort -D -c /etc/snort/snort.conf -i eth0 -l /var/log/snort/
```

---

## ✅ Results

- 631 rules loaded (7 custom + 624 builtin)
- Live traffic captured and matched in real-time
- Alerts fired successfully on actual network activity
- Configuration validated with 0 warnings

---

## 📸 Screenshots
> See `/screenshots` folder for terminal output and live alert captures.

---

## 👤 Author
**Your Name**
- LinkedIn: [your-linkedin-url]
- GitHub: [your-github-url]
