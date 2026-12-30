# Ubuntu Home Server

Documentation, configuration files, and scripts for my self-hosted Ubuntu home server.

## Hardware

* **Machine:** HP EliteDesk 800 G6 Mini
* **CPU:** Intel Core i5-10500T (6 Cores / 12 Threads, 2.3 GHz Base, 35W TDP)
* **GPU:** Integrated Intel UHD Graphics 630 (with Intel Quick Sync Video for hardware transcoding)
* **RAM:** 16 GB DDR4 @2667 MHz
* **Storage:** 512 GB Western Digital PC SN810 NVMe M.2 SSD (`SDCPNRY-512G-1006`)
* **Networking:** Integrated Gigabit Ethernet (RJ45) connected via a **Sodola 5-Port Managed Network Switch**
* **OS:** Ubuntu Server 26.04 LTS

## Hosted Services

**Game Server Management:** CubeCoders AMP (Application Management Panel)

* **Minecraft:** Cobblemon Fabric Server 1.8.4
* **Minecraft:** Java Edition 26.3
* **Media:** Jellyfin

**Security & SIEM Stack:**

* **Wazuh SIEM (Docker):** Centralized security event management, threat hunting, and log dashboard (`wazuh.manager`, `wazuh.indexer`, and `wazuh.dashboard`) — See [03-wazuh-siem-soc/README.md](./03-wazuh-siem-soc/README.md)
* **Suricata IDS & CrowdSec IPS:** Real-time network packet inspection (`eno1`) paired with automated behavioral threat blocking — See [02-suricata-crowdsec-ips/README.md](./02-suricata-crowdsec-ips/README.md)

## Setup & Maintenance

* **Remote Management:** Administration via SSH and Webmin
* **External Tunneling:** playit.gg agent for public game server access without router port forwarding or exposing home IP
* **Remote VPN Access:** Self-hosted bare-metal WireGuard VPN for encrypted remote administration (SSH, AMP Panel, & Wazuh Dashboard)
* **Automated Intrusion Prevention:** CrowdSec `nftables` firewall bouncer enforcing automated IP bans from Suricata alerts and community threat intelligence (CAPI), with custom whitelisting for local LAN (`192.168.4.0/22`) and WireGuard (`10.8.0.0/24`) subnets
* **Centralized Log Aggregation:** Docker Engine & Docker Compose hosting the Wazuh stack, ingesting Suricata JSON (`eve.json`), CrowdSec decisions, and Ubuntu host telemetry
* **Network Switching & Documentation:** Traffic segmentation and port management via the Sodola 5-Port Managed Switch; see [NETWORKING.md](./NETWORKING.md) for full WireGuard and playit.gg configuration details

| # | Project | Focus Area | Key Technologies |
| :--- | :--- | :--- | :--- |
| 01 | [Automated Ubuntu Server CIS Hardening](./ubuntu-cis-hardening.md) | Host Hardening & Auditing | `ufw`, `ssh`, `auditd`, `aide`, `lynis` |
| 02 | [Suricata IDS + CrowdSec IPS](./suricata-crowdsec-ids.md) | Network Detection & Automated Blocking | `suricata`, `crowdsec`, `nftables`, `jq` |

### [01. Automated Ubuntu Server CIS Hardening (Ansible + Lynis)](./ubuntu-cis-hardening.md)
* **Overview:** Automated CIS-aligned security hardening orchestrated from a Kali Linux control node against an Ubuntu 26.04 server.
* **Key Controls:** Deployed `auditd`, `fail2ban`, `aide` (file integrity monitoring), hardened `sshd_config`, restricted cron/sudoers permissions, and applied `sysctl` kernel protections while preserving active tunnel routing.
* **Result:** Increased Lynis Hardening Index from **58** to **70** (+12.1%).

### [02. Network Intrusion Detection & Automated Blocking (Suricata + CrowdSec)](./suricata-crowdsec-ids.md)
* **Overview:** Real-time packet inspection and automated kernel-level threat mitigation on physical interface `eno1`.
* **Key Controls:** Configured **Suricata 8.0.8** (`af-packet` mode) with Emerging Threats rules feeding `eve.json` alerts into **CrowdSec**, paired with custom LAN/WireGuard CIDR whitelisting and **`crowdsec-firewall-bouncer-nftables`**.
* **Result:** Resolved LAPI port collisions alongside hosted game services and validated end-to-end detection (`ET USER_AGENTS`) and automated `nftables` set injection.

## 🛡️ Security Operations & Defense Stack

To build hands-on Blue Team detection and response capabilities, this home server runs an integrated **IDS/IPS and SIEM pipeline**:

* **[02 - Intrusion Detection & Automated Firewall Blocking (Suricata + CrowdSec)](suricata-crowdsec-ips.md):** Real-time network packet inspection paired with automated behavioral log analysis and kernel-level `nftables` IP banning. Validated against simulated Nmap SYN reconnaissance from an isolated Kali Linux VM.
* **[03 - Centralized SIEM & Log Monitoring (Wazuh)](wazuh-siem-soc.md):** Self-hosted Wazuh SIEM stack (Manager, Indexer, and Dashboard) deployed via Docker Compose. Aggregates Suricata JSON intrusion alerts, CrowdSec ban decisions, and Ubuntu host telemetry into a centralized threat-hunting dashboard.
