# Project 02: Intrusion Detection & Automated Firewall Blocking (Suricata + CrowdSec)

## 📌 Overview
This project implements real-time network intrusion detection (IDS) and automated intrusion prevention (IPS) on the Ubuntu home server (`castroserver`). **Suricata** inspects live network traffic on the primary interface (`eno1`), while **CrowdSec** parses Suricata's JSON alerts and dynamically enforces kernel-level IP bans via `nftables`.

---

## 🏗️ Architecture & Data Flow

```text
[Network Traffic / Kali VM]
           │
           ▼
   [Interface: eno1]
           │
           ▼
    [Suricata IDS] ──► Logs structured alerts to /var/log/suricata/eve.json
           │
           ▼
   [CrowdSec Engine] ──► Evaluates alerts against scenarios & whitelists
           │
           ▼
[nftables Firewall Bouncer] ──► Automatically drops packets from malicious IPs
```

---

## ⚙️ Key Configurations

### 1. Suricata IDS (`suricata.yaml` & `local.rules`)
* **Monitored Interface:** `eno1` via `af-packet`
* **Protected Network (`HOME_NET`):** `[192.168.4.0/22, 10.8.0.0/24]`
* **Custom Detection Rule (`/etc/suricata/rules/local.rules`):** Added a custom high-priority rule (`sid:1000001`) to detect internal or external TCP SYN reconnaissance scans:
  ```suricata
  alert tcp any any -> \$HOME_NET any (msg:"LOCAL POTENTIAL NMAP SYN SCAN"; flags:S,12; threshold: type threshold, track by_src, count 50, seconds 10; classtype:attempted-recon; priority:1; sid:1000001; rev:4;)
  ```

### 2. CrowdSec IPS & Whitelisting
* **Collections & Scenarios:** Installed `crowdsecurity/suricata` (`crowdsecurity/suricata-major-severity`) alongside community blocklists (CAPI).
* **Local Whitelist (`/etc/crowdsec/parsers/s02-enrich/my-whitelist.yaml`):** Configured to prevent administrative lockout across trusted local LAN and WireGuard VPN ranges:
  ```yaml
  name: my/local-whitelist
  description: "Whitelist local /22 LAN and WireGuard VPN subnets"
  whitelist:
    reason: "Trusted local and VPN networks"
    cidr:
      - "192.168.4.0/22"
      - "10.8.0.0/24"
  ```
* **Enforcement:** `crowdsec-firewall-bouncer-nftables` actively enforces bans at the Linux firewall level.

---

## 🧪 Purple Team Validation (Kali Linux Simulation)
To verify end-to-end detection and automated mitigation:
1. Temporarily narrowed the CrowdSec whitelist to protect only the primary workstation while leaving a bridged **Kali Linux VM** (`192.168.4.250`) unexempted.
2. Executed a TCP SYN stealth scan from Kali against the server:
   ```bash
   sudo nmap -sS -T4 -p 1-2000 192.168.4.204
   ```
3. **Result:** Suricata immediately flagged `sid:1000001` (`Priority: 1`) in `eve.json`. CrowdSec ingested the alert, triggered `crowdsecurity/suricata-major-severity`, and automatically issued a 4-hour `ban` decision in `cscli decisions list`, dropping all subsequent packets from Kali.
