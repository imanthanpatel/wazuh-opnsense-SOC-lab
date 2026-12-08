# 02 – VirtualBox Installation and Network Setup

## 1. Purpose

This guide explains how to prepare VirtualBox for the Home SOC Lab.

It covers:

- VirtualBox installation
- Internal network creation
- VM creation
- VM resource allocation
- Network adapter configuration
- Network verification

## 2. Install VirtualBox

Download VirtualBox:

https://www.virtualbox.org/wiki/Downloads

1. Download the Windows host installer.
2. Run the installer.
3. Follow the installation wizard.
4. Allow required network driver installation.
5. Restart Windows if requested.
6. Open VirtualBox.

Record the installed version:

`Help → About VirtualBox`

## 3. Create Internal Networks

Two internal networks are required.

### Network 1: SOC-Lab

Purpose: Internal network for Ubuntu/Wazuh.
Configuration:

```text
Network Type: Internal Network
Name: SOC-Lab
```

### Network 2: WAN-LAB

Purpose: Isolated testing network for Kali Linux.

Configuration:

```text
Network Type: Internal Network
Name: WAN-LAB
```

### Important

Internal Network names are case-sensitive in practice for matching adapter configurations.

Use exactly:

- `SOC-Lab`
- `WAN-LAB`


Select:

`New → Virtual Machine`

Suggested configuration:

| Setting | Value |
|---|---|
| Name | OPNsense |
| Type | BSD |
| Version | FreeBSD 64-bit, if available |
| RAM | 2048 MB |
| CPU | 2 |
| Disk | 20 GB |
| Disk type | VDI |
| Allocation | Dynamically allocated |

Attach the OPNsense installation ISO.

### OPNsense Network Adapters

Open:

`OPNsense → Settings → Network`

Configure:

| Adapter | Attached To | Network |
|---|---|---|
| Adapter 1 | NAT | Default NAT |
| Adapter 2 | Internal Network | SOC-Lab |
| Adapter 3 | Internal Network | WAN-LAB |

Enable all three adapters.

The intended mapping is:

- Adapter 1 → OPNsense WAN
- Adapter 2 → OPNsense LAN
- Adapter 3 → OPNsense OPT1

The actual interface names will be confirmed during OPNsense installation.

## 5. Create the Ubuntu Server Virtual Machine

Select:

`New → Virtual Machine`

Suggested configuration:

| Setting | Value |
|---|---|
| Name | Ubuntu-Wazuh |
| RAM | 8192 MB |
| CPU | 3 |
| Disk | 80 GB or more |
| Disk type | VDI |
| Allocation | Dynamically allocated |

Attach the Ubuntu Server ISO.

### Ubuntu Network Adapters

Open:

`Ubuntu-Wazuh → Settings → Network`

Configure:

| Adapter | Attached To | Network |
|---|---|---|
| Adapter 1 | NAT | Default NAT |
| Adapter 2 | Internal Network | SOC-Lab |

Enable both adapters.

The intended interface roles are:

- Adapter 1 → Internet access and updates.
- Adapter 2 → Internal SOC-Lab communication.

## 6. Create the Kali Linux Virtual Machine

Suggested configuration:

| Setting | Value |
|---|---|
| Name | Kali-Linux |
| RAM | 4096–6144 MB |
| CPU | 2 |
| Disk | 40 GB or more |
| Disk type | VDI |
| Allocation | Dynamically allocated |

Attach the Kali installation ISO.

### Kali Network Adapter

Open:

`Kali-Linux → Settings → Network`

Configure:

| Adapter | Attached To | Network |
|---|---|---|
| Adapter 1 | Internal Network | WAN-LAB |

Do not accidentally create `SOC-LAN`, `WAN_LAB`, or similarly named networks.

## 4. Create the OPNsense Virtual Machine
Enable Adapter 1.

Keep unused adapters disabled unless a specific, documented requirement exists.

## 7. Windows 11 Endpoint

There are two possible arrangements.

### Option A: Physical Windows 11 Host

If Windows 11 is the physical computer running VirtualBox, it is not automatically connected to VirtualBox Internal Networks.

A separate, deliberate network design is needed before installing an agent that must communicate with Wazuh.

### Option B: Windows 11 Virtual Machine


If Windows 11 is a separate VM, configure its adapter according to the endpoint-monitoring design.

Do not attach it to multiple networks without understanding the routing and isolation consequences.

Windows agent communication will be configured in a later guide.

## 8. Verify VM Adapter Settings

Before starting the VMs, review:

### OPNsense


- [ ] Adapter 1: NAT.
- [ ] Adapter 2: Internal Network – SOC-Lab.
- [ ] Adapter 3: Internal Network – WAN-LAB.

### Ubuntu

- [ ] Adapter 1: NAT.
- [ ] Adapter 2: Internal Network – SOC-Lab.

### Kali

- [ ] Adapter 1: Internal Network – WAN-LAB.
- [ ] Unused adapters disabled.

## 9. Recommended VM Startup Order

When starting the lab:

1. Start OPNsense.
2. Start Ubuntu-Wazuh.
3. Start Kali Linux.
4. Start the Windows endpoint, if it is a separate VM.

Allow OPNsense and Ubuntu to finish booting before running connectivity tests.


## 10. Network Verification

After installing the operating systems, verify the interfaces from inside each VM.

### Ubuntu

```bash
ip -br addr
ip route
```

### Kali

```bash
ip -br addr
ip route
```

### OPNsense

Check interface assignments and addresses from its console.

Do not proceed with firewall and routing configuration until the adapter-to-interface mapping is confirmed.

## 11. Troubleshooting

### Problem: VM has no network connection

Check:

1. Is the adapter enabled?
2. Is the correct attachment type selected?
3. Is the internal network name correct?
4. Is the other VM connected to the same internal network?
5. Is the guest operating system interface enabled?

### Problem: Internal network does not appear in a VM

Open the VM settings and select:

`Network → Attached to → Internal Network`

Enter the network name manually if needed.

### Problem: VirtualBox reports a virtualization error

Check:

- BIOS/UEFI virtualization settings.
- Windows virtualization features.
- VirtualBox version and compatibility.
- Any Hyper-V or Windows hypervisor conflicts.

Do not disable Windows security or virtualization features blindly. Investigate the specific error first.

### Problem: Host becomes slow

Reduce the number of simultaneously running VMs.

Check host memory and CPU usage before increasing VM allocations.

## 12. Final Verification Checklist

- [ ] VirtualBox installed.
- [ ] SOC-Lab network created.
- [ ] WAN-LAB network created.
- [ ] OPNsense VM created.
- [ ] Ubuntu-Wazuh VM created.
- [ ] Kali VM created.
- [ ] VM resource allocations reviewed.
- [ ] OPNsense adapters assigned.
- [ ] Ubuntu adapters assigned.
- [ ] Kali adapter assigned.
- [ ] Windows endpoint arrangement decided.

Proceed to `03-opnsense-installation.md` after completing this guide.
