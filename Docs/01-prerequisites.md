# 01 – Prerequisites and Lab Preparation

## 1. Purpose

This document describes the hardware, software, network design, and preparation required before installing the Home SOC Lab.

The lab uses:

- VirtualBox
- OPNsense
- Ubuntu Server
- Wazuh
- Kali Linux
- Windows 11

## 2. Hardware Requirements

### Recommended configuration

| Component | Requirement |
|---|---|
| Processor | Intel or AMD 64-bit processor |
| RAM | 24 GB or more recommended |
| Storage | 100 GB or more free |
| Virtualization | Intel VT-x or AMD-V |
| Host OS | Windows 11 |
| Hypervisor | VirtualBox |

The lab can run on lower-resource hardware, but you may need to reduce the number of simultaneously running VMs.

### Example VM allocation

| Virtual Machine | RAM | CPU |
|---|---:|---:|
| Ubuntu + Wazuh | 8 GB | 3 |
| OPNsense | 2 GB | 2 |
| Kali Linux | 4 GB | 2 |
| Windows 11 VM (optional) | 4–6 GB | 2 |

Do not allocate all available memory to VMs. Windows must retain enough RAM to operate smoothly.

## 3. Software Requirements

Download software only from official sources.

| Software | Download |
|---|---|
| VirtualBox | https://www.virtualbox.org/wiki/Downloads |
| OPNsense | https://opnsense.org/download/ |
| Ubuntu Server | https://ubuntu.com/download/server |
| Kali Linux | https://www.kali.org/get-kali/ |
| Windows 11 | https://www.microsoft.com/software-download/windows11 |
| Wazuh | https://documentation.wazuh.com/ |

Record the exact versions downloaded.

## 4. Virtualization Preparation

### Step 1: Enable Hardware Virtualization

Restart the computer and enter BIOS/UEFI settings.

Look for:

- Intel Virtualization Technology (VT-x), or
- AMD SVM Mode / AMD-V.

Enable the relevant option and save the settings.

The exact menu depends on the motherboard or laptop manufacturer.

### Step 2: Verify Virtualization in Windows

Open Task Manager:

1. Press `Ctrl + Shift + Esc`.
2. Select Performance.
3. Select CPU.
4. Check the Virtualization status.

Expected:

`Virtualization: Enabled`

### Step 3: Check Available Resources

Open PowerShell:

```powershell
systeminfo
```

Check available memory:

```powershell
Get-CimInstance Win32_OperatingSystem |
Select-Object TotalVisibleMemorySize, FreePhysicalMemory
```

Check processor information:
```powershell
Get-CimInstance Win32_Processor |
Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

## 5. Lab Network Design

The lab uses three network segments.

| Network | Purpose | Address |
|---|---|---|
| NAT | Internet connectivity | VirtualBox-managed |
| SOC-Lab | Ubuntu and Wazuh network | 192.168.1.0/24 |
| WAN-LAB | Kali testing network | 172.16.50.0/24 |

### Planned IP allocation

| Device | Address |
|---|---|
| OPNsense LAN | 192.168.1.1 |
| Ubuntu SOC-Lab interface | 192.168.1.132 |
| OPNsense OPT1 | 172.16.50.1 |

## 6. Security Preparation

Before starting:

- Keep the lab isolated from production networks.
- Use dedicated test accounts.
- Do not expose Wazuh or SSH to the public internet.
- Do not publish passwords, keys, or credentials.
- Back up VM configurations before major changes.
- Use firewall rules that allow only the traffic required for each test.

## 7. Preparation Checklist

- [ ] Hardware virtualization enabled.
- [ ] VirtualBox installed.
- [ ] Sufficient free RAM available.
- [ ] Sufficient storage available.
- [ ] OPNsense ISO downloaded.
- [ ] Ubuntu Server ISO downloaded.
- [ ] Kali ISO downloaded.
- [ ] Windows 11 installation media available if using a separate Windows VM.
- [ ] Network architecture reviewed.
- [ ] Lab IP allocation documented.

Once these steps are complete, proceed to `02-virtualbox-setup.md`.| Kali | 172.16.50.10 |

The Ubuntu NAT address is assigned dynamically and must be checked after installation.

