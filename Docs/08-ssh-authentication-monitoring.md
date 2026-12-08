# 08 – SSH Authentication Monitoring with Wazuh

## 1. Purpose

This guide documents the SSH authentication monitoring experiment performed in the SOC lab.

The objective was to generate controlled failed SSH login attempts from Kali and detect them through Wazuh on Ubuntu.

## 2. Lab Architecture

```text
+---------------------------+
|       Kali Linux          |
|                           |
| IP: 172.16.50.10          |
|                           |
| Controlled SSH attempts   |
+-------------+-------------+
              |
              | SSH / TCP 22
              |
              v
+---------------------------+
|       OPNsense            |
|                           |
| OPT1: 172.16.50.1         |
| LAN : 192.168.1.1         |
+-------------+-------------+
              |
              v
+---------------------------+
|       Ubuntu Server       |
|                           |
| IP: 192.168.1.132         |
| SSH server                |
| /var/log/auth.log         |
+-------------+-------------+
              |
              v
+---------------------------+
|       Wazuh Manager       |
|                           |
| SSH authentication rules  |
+---------------------------+
```

## 3. Prepare Ubuntu SSH Server

Run on the Ubuntu Wazuh VM:

```bash
sudo apt update
sudo apt install openssh-server -y
```

Enable SSH:

```bash
sudo systemctl enable --now ssh
```

