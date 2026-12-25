# PCI DSS SOC Lab: from network segmentation to TheHive case

**An open-source Security Operations Center built for a payment environment.** pfSense segments, Suricata watches the perimeter, Wazuh detects, Shuffle orchestrates, Cortex enriches and TheHive tracks each alert as a case.

Built during my summer 2026 internship at **FINACARDS** (card personalisation and payments, Casablanca) and published with the company's permission. Lab only: no real cardholder data.

> **Résumé (FR)** : SOC en laboratoire pour un environnement monétique : segmentation réseau, détection alignée sur PCI DSS v4.0.1, puis enrichissement, création de cas et notification automatisés.

[Architecture](#architecture) · [Workflow](#alert-handling-workflow) · [Detections](#detections) · [Tests](#tested-scenarios) · [Screenshots](#screenshots)

## Architecture

pfSense and Suricata run in a VM (VMware Workstation); Wazuh, TheHive, Cortex and Shuffle run in Docker.

```mermaid
flowchart TB
  NET((Internet)) --- FW["pfSense VM<br/>+ Suricata (IDS)<br/>+ OpenVPN 10.60.60.0/24"]
  FW --- SFTP["SFTP zone 10.10.10.0/24"]
  FW --- SOC["SOC zone 10.30.30.0/24<br/>Wazuh, Shuffle, TheHive, Cortex"]
  FW --- TR["Transit 10.40.40.0/24"]
  TR --- INT["Internal 10.50.50.0/24<br/>app server, database, workstations"]
```

## Alert handling workflow

![Shuffle workflow](docs/screenshots/shuffle-workflow.png)

Wazuh webhook → IOC extraction → Cortex analysis and report → TheHive case → Slack notification.

## Detections

| Rule | Detects | MITRE ATT&CK | PCI DSS | Validation |
|---|---|---|---|---|
| 100010 | Off-hours SSH access to the CDE | T1078 | 7.2, 10.2 | Live SSH test |
| 100050 | Shell script executed from `/tmp` | T1059.004 | n/a | Atomic Red Team |
| 100020 | Successful sudo to root | T1548.003 | 7.2, 10.2 | Live agent |
| 100030 | Change to a critical file | T1565.001 | 10.2, 11.5.2 | Live agent |
| 100040 | auditd stopped | T1562.001 | 10.2, 10.4.2 | Live agent |
| 100041 | ufw firewall disabled | T1562.004 | 1.3, 10.2 | Live agent |
| 100042 | Wazuh agent stopped | T1562.001 | 10.2, 10.4.2 | Live agent |

[Rules](wazuh/local_rules.xml) · [FIM configuration](wazuh/shared/cde/agent.conf) · [How to reproduce](docs/tests.md)

## Tested scenarios

### 1. Unix shell execution (Atomic Red Team, T1059.004)

The test creates and runs `/tmp/art.sh` on the SFTP server. Wazuh raises rule 100050 (level 8) and a case is opened in TheHive. Qualified as a controlled true positive.

![Atomic Red Team test](docs/screenshots/atomic-t1059-004.png)

![Wazuh detection](docs/screenshots/wazuh-t1059-004.png)

![TheHive cases](docs/screenshots/thehive-cases-tests.png)

### 2. Off-hours SSH login

An SSH login from 10.30.30.10 to the SFTP server (10.10.10.10) outside working hours triggers rule 100010 (level 8). Shuffle extracts both IP addresses, sends them to Cortex, creates the TheHive case and notifies Slack. Qualified as a controlled true positive.

![Wazuh alert](docs/screenshots/wazuh-ssh-offhours.png)

![IOC extraction](docs/screenshots/shuffle-ioc.png)

![TheHive case](docs/screenshots/thehive-ssh-case.png)

Other simulations run during the project: local account creation (T1136.001), process discovery (T1057), file changes and Suricata network detections.

## Screenshots

**Suricata alerts on pfSense**

![Suricata alerts on pfSense](docs/screenshots/suricata-alerts.png)

**OpenVPN server**

![OpenVPN server](docs/screenshots/pfsense-openvpn.png)

**Cortex analyzers**

![Cortex analyzers](docs/screenshots/cortex-analyzers.png)

## Author

Nouha El Moucharraf, cybersecurity engineering student at EMSI Casablanca. [GitHub](https://github.com/Nouha-El-Moucharraf)
