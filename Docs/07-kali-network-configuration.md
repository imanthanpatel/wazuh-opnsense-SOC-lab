# 07 – Kali Linux Network Configuration

## 1. Purpose

Kali Linux is used as a testing machine in the isolated SOC lab. It generates controlled network traffic and SSH authentication events that can be monitored by Ubuntu and Wazuh.

Kali is connected to the OPNsense WAN-LAB interface, not directly to the Ubuntu SOC-Lab network.

## 2. Lab Network Topology

```text
                 VirtualBox
                     |
             +---------------+
             |   OPNsense    |
             |               |
             | LAN: em1      |
             | 192.168.1.1   |
             |               |
             | OPT1: em2     |
             | 172.16.50.1   |
             +-------+-------+
                     |
               WAN-LAB Network
                     |
               +-----+-----+
               |           |
             Kali       OPNsense
          172.16.50.10  172.16.50.1
               |
               |
        Route through OPNsense
               |
          SOC-Lab Network
