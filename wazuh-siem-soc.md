# Centralized SIEM & Log Monitoring Stack (Wazuh)

## 📌 Overview
This project deploys a self-hosted **Wazuh SIEM** stack using Docker Compose on the Ubuntu home server (`castroserver`). It centralizes host security telemetry, file integrity monitoring (FIM), vulnerability detection, and network intrusion logs from **Suricata** and **CrowdSec** into a single web-based SOC dashboard.

---

## 🏗️ Architecture & Log Pipeline

```text
┌────────────────────────────────────────────────────────┐
│                 Ubuntu Host (castroserver)             │
│                                                        │
│  /var/log/suricata/eve.json  ──┐                       │
│  /var/log/crowdsec.log       ──┼──► (Read-Only Mounts) │
│  System / Auth / Audit Logs  ──┘           │           │
└────────────────────────────────────────────┼───────────┘
                                             ▼
┌────────────────────────────────────────────────────────┐
│               Wazuh Docker Stack (Single-Node)         │
│                                                        │
│  [wazuh.manager] ──► Decodes & evaluates SIEM rules    │
│         │                                              │
│         ▼                                              │
│  [wazuh.indexer] ──► Stores & indexes security events  │
│         │                                              │
│         ▼                                              │
│  [wazuh.dashboard] ──► HTTPS Web UI (Port 443)         │
└────────────────────────────────────────────────────────┘
```

---

## ⚙️ Deployment & Configuration Details

### 1. Host Tuning & Container Stack
* **Kernel Tuning:** Configured `vm.max_map_count=262144` in `/etc/sysctl.conf` to support OpenSearch memory mapping requirements.
* **Services Deployed (`wazuh-docker` v4.11.2):**
  * `wazuh.manager`: Log analysis engine, rule evaluation, and alert generation.
  * `wazuh.indexer`: OpenSearch-based search and analytics engine secured with internal TLS certificates.
  * `wazuh.dashboard`: Web interface accessible over HTTPS for threat hunting, compliance auditing, and alert triage.

### 2. Suricata & CrowdSec Log Ingestion
To correlate network-level attacks with host events without duplicating agents, host log paths were mounted read-only into `wazuh.manager` via `docker-compose.yml`:
```yaml
volumes:
  - /var/log/suricata:/var/log/suricata:ro
  - /var/log/crowdsec.log:/var/log/crowdsec.log:ro
```
Configured `<localfile>` log collectors inside `/var/ossec/etc/ossec.conf`:
```xml
<ossec_config>
  <localfile>
    <log_format>json</log_format>
    <location>/var/log/suricata/eve.json</location>
  </localfile>
  <localfile>
    <log_format>syslog</log_format>
    <location>/var/log/crowdsec.log</location>
  </localfile>
</ossec_config>
```

---

## 🔍 Security Capabilities Enabled
* **Network & Host Correlation:** Suricata JSON alerts are automatically decoded by Wazuh's built-in Suricata ruleset and displayed under **Threat Hunting**.
* **File Integrity Monitoring (FIM):** Tracks unauthorized modifications to critical Linux system binaries and configuration files.
* **Security Configuration Assessment (SCA):** Continuously audits the Ubuntu server against CIS hardening benchmarks.
