# 09 – OPNsense Syslog Integration with Wazuh

## 1. Purpose

This guide documents the configuration used to forward OPNsense system logs to Ubuntu and make the log file available to Wazuh.

The integration has three separate stages:

1. OPNsense sends syslog messages.
2. Ubuntu receives and stores the messages using rsyslog.
3. Wazuh monitors the stored log file.

Receiving syslog packets does not automatically mean Wazuh has generated security alerts from those messages.

## 2. Lab Architecture

```text
+---------------------------+
|       OPNsense            |
|                           |
| LAN: 192.168.1.1          |
|                           |
| Remote Syslog             |
| UDP / 514                 |
+-------------+-------------+
              |
              | UDP 514
              v
+---------------------------+
|       Ubuntu Server       |
|                           |
| IP: 192.168.1.132         |
