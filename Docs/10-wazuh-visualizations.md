# 10 – Wazuh SSH Monitoring Visualizations

## 1. Purpose

This guide documents the Wazuh visualizations created from the SSH authentication failure events generated during the lab.

The visualizations use the Wazuh alerts index pattern:

```text
wazuh-alerts-*
```

The main filter used for the experiment:

```text
rule.id: 5760
```

This filter selects the observed SSH authentication failure events.

## 2. Open the Visualization Interface

1. Open the Wazuh Dashboard.
2. Navigate to the visualization or dashboard application.
3. Select the visualization creation option.
4. Choose the `wazuh-alerts-*` index pattern.
5. Configure the required metric and bucket aggregations.

The exact navigation labels can vary between Wazuh Dashboard releases.

## 3. Visualization 1 – SSH Failed Login Attempts Over Time

### Objective

Show the number of failed SSH authentication events over time.

### Configuration

| Setting | Value |
|---|---|
| Visualization | Line |
| Index pattern | wazuh-alerts-* |
| Y-axis aggregation | Count |
| Metric custom label | Failed SSH Attempts |
