# 03 – OPNsense Installation and Configuration

## 1. Purpose

This guide explains how to install and configure OPNsense as the firewall and router for the Home SOC Lab.

OPNsense will manage three network interfaces:

| Interface | Role | Network |
|---|---|---|
| em0 | WAN | VirtualBox NAT |
| em1 | LAN | SOC-Lab |
| em2 | OPT1 / WAN1 | WAN-LAB |

**Important:** Interface names depend on the virtual hardware and driver detection. The names above represent the mapping used in this lab. Always verify the mapping before assigning addresses.

## 2. Prerequisites

Before starting, confirm:

- VirtualBox is installed.
- The OPNsense VM has been created.
- Three network adapters are enabled.
- Adapter 1 is attached to NAT.
- Adapter 2 is attached to `SOC-Lab`.
- Adapter 3 is attached to `WAN-LAB`.
- The OPNsense installation ISO is downloaded.

Suggested VM resources:

| Resource | Allocation |
|---|---|
| RAM | 2 GB |
| CPU | 2 cores |
| Disk | 20 GB |
| Network adapters | 3 |

## 3. Start the OPNsense Installer

1. Open VirtualBox.
2. Select the OPNsense VM.
3. Start the VM.
4. Boot from the attached installation ISO.
5. Wait for the installer environment to load.

Follow the installer prompts.

Use the installation account and credentials specified by the installer documentation for the selected release.

Install OPNsense to the VM's virtual disk.

After installation:

1. Shut down or reboot as instructed.
2. Remove the ISO from the virtual optical drive.
3. Start the VM again.
