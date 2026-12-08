# 11 – SOC Lab Progress and Verification

## 1. Project Overview

This repository documents a home SOC lab built using VirtualBox, OPNsense, Ubuntu Server, Wazuh and Kali Linux.

The purpose is to understand how network traffic, operating-system logs and security events can be collected and investigated using a SIEM platform.

## 2. Current Lab IP Address Plan

| Component | Interface | IP address |
|---|---|---|
| OPNsense | WAN | DHCP |
| OPNsense | LAN | 192.168.1.1/24 |
| OPNsense | OPT1 / WAN-LAB | 172.16.50.1/24 |
| Ubuntu Wazuh | NAT | DHCP |
| Ubuntu Wazuh | SOC-Lab | 192.168.1.132/24 |
| Kali Linux | WAN-LAB | 172.16.50.10/24 |

The Ubuntu NAT address can change. Always check it using:

```bash
ip -br addr
```

## 3. Completed and Verified Work

### Virtualization and network infrastructure

- VirtualBox environment configured.
- OPNsense VM installed.
