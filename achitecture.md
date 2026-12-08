# Home SOC Lab – Security Monitoring Architecture

*Centralized Log Collection, Detection and Investigation using Wazuh*

![SOC Architecture Diagram](home-soc-lab-security-monitoring-architecture.png)

## Environment
Windows 11 (physical host) → Oracle VirtualBox 7.2 → OPNsense VM, Ubuntu Server VM (`ubuntu-wazuh`, 192.168.1.132), Kali Linux VM (172.16.50.10).
Wazuh Manager, Indexer and Dashboard run on the Ubuntu Server VM.

## Data flow
| Stage | Component | Role |
|---|---|---|
| 1. Data sources | Ubuntu Server | Linux/SSH authentication events written to `/var/log/auth.log` |
| | OPNsense | Firewall/system logs forwarded by remote syslog, UDP 514 → 192.168.1.132 |
| | Kali Linux | Controlled SSH authentication test traffic, 172.16.50.10 → 192.168.1.132, TCP 22 |
| | Windows 11 | **Planned – Not Yet Verified** (Wazuh Windows Agent, Windows event monitoring) |
| 2. Collection | rsyslog (Ubuntu service, not a Wazuh component) | Receives OPNsense syslog and writes `/var/log/opnsense.log` |
| | Wazuh logcollector | Monitors `/var/log/auth.log` and `/var/log/opnsense.log` |
| 3. Processing | Wazuh Manager | Decoders → Rules → Security Alerts |
| 4. Storage | Wazuh Indexer | Alert storage and searching |
| 5. Visualization | Wazuh Dashboard | Four SSH failed-login visualizations; analyst investigation |

## Demonstrated detection (lab only)
Kali → controlled failed SSH login → Ubuntu SSH service → `/var/log/auth.log` → Wazuh logcollector → Wazuh Manager → Rule 5760 → Wazuh Indexer → Wazuh Dashboard → SOC analyst.

| Field | Value |
|---|---|
| Rule ID | 5760 |
| Description | sshd: authentication failed |
| Rule level | 5 |
| Username | soc-test |
| Source IP | 172.16.50.10 |
| Destination host | ubuntu-wazuh |
