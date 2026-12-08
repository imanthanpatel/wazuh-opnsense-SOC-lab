# 06 – Wazuh All-in-One Installation

## 1. Purpose

This guide explains how to install the three Wazuh central components on one Ubuntu Server.

The installation includes:

1. Wazuh Manager / Server
2. Wazuh Indexer
3. Wazuh Dashboard

This is an all-in-one deployment suitable for a small home SOC lab.

## 2. Architecture

```text
              Ubuntu Server
             192.168.1.132
                    |
       +------------+------------+
       |            |            |
       v            v            v
   Wazuh         Wazuh        Wazuh
   Manager       Indexer      Dashboard
       |            |            |
       |            |            |
       +------------+------------+
                    |
              SOC Monitoring
```

## 3. Prerequisites

