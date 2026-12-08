# 05 – Ubuntu Network Configuration

## 1. Purpose

This guide configures Ubuntu with two network interfaces:

- NAT for internet access and software updates.
- SOC-Lab for communication with OPNsense and internal lab systems.

It also configures a route to the Kali network through OPNsense.

## 2. Network Design

| Interface | Network | Configuration |
|---|---|---|
| enp0s3 | VirtualBox NAT | DHCP |
| enp0s8 | SOC-Lab | Static |
| OPNsense LAN | SOC-Lab | 192.168.1.1/24 |
| Ubuntu SOC-Lab | SOC-Lab | 192.168.1.132/24 |
| Kali | WAN-LAB | 172.16.50.10/24 |
| OPNsense OPT1 | WAN-LAB | 172.16.50.1/24 |

Interface names are examples from the lab. Identify the actual names before editing configuration.

## 3. Identify Interfaces

On Ubuntu:

```bash
ip -br addr
```

Example expected result:

```text
lo       UNKNOWN  127.0.0.1/8
enp0s3   UP       <NAT-DHCP-ADDRESS>
enp0s8   UP
```

Check the routing table:

```bash
ip route
```

## 4. Locate Netplan Configuration

List the configuration files:

```bash
ls -l /etc/netplan/
```
