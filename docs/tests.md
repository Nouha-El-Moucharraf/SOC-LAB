# Reproducing the detections

Run these only on a disposable, snapshotted lab VM. Restore the service or snapshot after each test.

| Rule | Action on the monitored Linux agent | Restore |
|---|---|---|
| 100020 | `sudo whoami` | none |
| 100030 | Change a file watched by FIM, for example add a file in `/etc/finacards` | delete the file |
| 100040 | `sudo systemctl stop auditd` (some distributions refuse a manual stop) | `sudo systemctl start auditd` |
| 100041 | `sudo ufw disable` | `sudo ufw enable` |
| 100042 | `sudo systemctl stop wazuh-agent` | `sudo systemctl start wazuh-agent` |

Check the result in the Wazuh dashboard by filtering on `rule.id`.
