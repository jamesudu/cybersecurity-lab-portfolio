# Cybersecurity Lab Portfolio — James Udu Ebah

400-level IT student, Federal University Dutse, Faculty of Computing. Hands-on cybersecurity operations training built in a real, self-hosted VirtualBox lab — not a cloud sandbox — following the **DSA Cybersecurity Lab** workbook series plus ThinkCloudly ethical hacking modules.

## Lab environment
- **Kali Linux** (192.168.56.10) — attacker workstation
- **Metasploitable2** (192.168.56.20) — intentionally vulnerable target, `DSA-TARGET01`
- **Wazuh SIEM appliance** (192.168.56.30) — `DSA-WAZUH01`
- All three isolated on a VirtualBox Internal Network (`DSA-LAB`), no route to the outside

## What's in this repo

| Module | Skills demonstrated |
|---|---|
| [05 — MITRE ATT&CK & TTP Research](./05-mitre-attack-ttp-research) | Technique/tactic mapping, recognizing mapping scope vs. mechanism |
| [06 — Threat Hunting & Log Analysis](./06-threat-hunting-log-analysis) | Cross-source timeline reconstruction (Wireshark + Apache + auth logs) |
| [07 — Threat Intelligence & Enrichment](./07-threat-intelligence-enrichment) | IOC enrichment (OTX/NVD/Red Hat/AbuseIPDB), false-positive reasoning |
| [08 — Wazuh SIEM Lab (Optional)](./08-wazuh-siem-lab-optional) | SIEM appliance deployment, isolated network config, offline rule testing |
| [09 — Final Assessment: Two Security Findings](./09-final-assessment-findings) | End-to-end exploitation (Metasploit), packet-level verification (Wireshark), CVE/CVSS research, mitigation planning |
| [10 — SIEM Agent Deployment & Live Detection](./10-siem-agent-deployment-live-detection) | Live SIEM pipeline troubleshooting, systemd/network/enrollment diagnostics, real alert capture |

Each module folder has its own README with the actual commands run, real output captured, and — where available — screenshots.

## Why this lab is structured the way it is
Every exercise follows the same discipline: state what you did, show the actual evidence (packet capture, log line, console output), and **explicitly say what that evidence does and does not prove.** Several modules (06, 08 → 10) are deliberately two-stage: an earlier exercise exposes a real gap (e.g. "this only proves the rule engine works, not that anything is actually being monitored"), and a later one closes it with a harder, more realistic version of the same task. That progression — and the troubleshooting involved in getting there (resource contention, config typos, network persistence, stale state) — is the part of this portfolio most worth reading.

## Supervision
Coursework supervised by Mr. Abba Dauda, Federal University Dutse.
