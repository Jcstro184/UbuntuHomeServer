# Network Intrusion Detection & Automated Blocking (Suricata IDS + CrowdSec IPS)

A network-layer intrusion detection and automated response pipeline deployed on Ubuntu Server (`castroserver`). **Suricata IDS** inspects live traffic on physical interface `eno1`, writes structured alerts to `eve.json`, and feeds **CrowdSec** to dynamically enforce kernel-level IP bans via **`nftables`**.

## Architecture

```text
[Network Traffic (eno1)] ──> [Suricata 8.0.8 IDS] ──(eve.json)──> [CrowdSec Engine (:8888)] ──> [nftables Bouncer Drop]
```

* **Packet Capture & Inspection:** Suricata 8.0.8 (`af-packet` mode on `eno1`) running Emerging Threats (ET Open) signatures.
* **Log Ingestion & Enrichment:** CrowdSec Security Engine parsing `/var/log/suricata/eve.json` via `crowdsecurity/suricata-evelogs` alongside custom CIDR whitelisting (`my/local-whitelist`).
* **Automated Enforcement:** `crowdsec-firewall-bouncer-nftables` managing `table ip crowdsec` and `table ip6 crowdsec6` in the Linux kernel firewall.

## Implementation & Tuning Highlights
1. **Scoped `HOME_NET` & Interface Binding:** Configured `HOME_NET` to cover the local `/22` LAN and WireGuard (`wg0`) tunnel subnet while binding `af-packet` capture directly to `eno1`.
2. **False-Positive Mitigation:** Built a custom CrowdSec enrichment parser (`my-whitelist.yaml`) exempting trusted internal LAN and VPN CIDRs from automated bans.
3. **APT Repository Pinning (Ubuntu 26.04 `resolute`):** Configured `/etc/apt/preferences.d/crowdsec` (`Pin-Priority: 1001`) so the CrowdSec Security Engine and `nftables` bouncer installed from the official upstream repository at matching versions.

## Troubleshooting & Remediation Notes
* **LAPI Port Collision Resolution (`8080`/`8081` → `8888`):** Because AMP game server services already occupied `127.0.0.1:8080` and `127.0.0.1:8081`, CrowdSec's Local API (`LAPI`) failed to bind on startup and left the firewall bouncer with an uninitialized `<API_KEY>` placeholder. Reassigned LAPI across `config.yaml`, `local_api_credentials.yaml`, and `crowdsec-firewall-bouncer.yaml` to free port `127.0.0.1:8888` and generated a fresh bouncer token via `cscli bouncers add`.

## Verification Summary
* **Suricata Engine:** `sudo suricata -T` validated config syntax cleanly; service active on `eno1`.
* **CrowdSec Pipeline (`cscli metrics`):** Confirmed active ingestion of `/var/log/suricata/eve.json` (`crowdsecurity/suricata-evelogs`) and bouncer polling on `/v1/decisions/stream`.
* **Kernel Enforcement (`nft list tables`):** Verified `table ip crowdsec` and `table ip6 crowdsec6` actively enforcing decision sets.

