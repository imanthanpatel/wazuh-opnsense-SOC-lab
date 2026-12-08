# 04 – Ubuntu Server Installation

## 1. Purpose

This guide explains how to install Ubuntu Server in VirtualBox. Ubuntu will host the Wazuh central components and receive OPNsense syslog messages.

## 2. Prerequisites

- Ubuntu Server ISO.
- VirtualBox installed.
- Ubuntu VM created.
- Two network adapters configured:
  - Adapter 1: NAT
  - Adapter 2: Internal Network – SOC-Lab

### Suggested VM configuration

| Setting | Value |
|---|---|
| VM name | Ubuntu-Wazuh |
| RAM | 8 GB |
| CPU | 3–4 cores |
| Disk | 80 GB or more |
| Adapter 1 | NAT |
| Adapter 2 | SOC-Lab |

Wazuh's current quickstart recommends 4 vCPU, 8 GiB RAM and 50 GB storage for a small deployment of 1–25 agents. If your host resources are limited, 3 vCPUs can be used as a lab compromise, but performance may be lower.

## 3. Start the Ubuntu Installer

1. Open VirtualBox.
2. Select `Ubuntu-Wazuh`.
3. Open Settings → Storage.
4. Attach the Ubuntu Server ISO.
5. Start the VM.
6. Select the installation option.

## 4. Complete the Installation

Follow the Ubuntu installer.

