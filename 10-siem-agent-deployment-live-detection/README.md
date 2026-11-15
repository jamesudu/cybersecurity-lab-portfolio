# Document 10 — SIEM Agent Deployment and Live Detection

**Follow-on to Document 08.** Moves from offline rule-testing (`wazuh-logtest` on one pasted line) to a genuinely live Wazuh agent shipping real events to the manager, with real end-to-end alert generation.

## Environment
| | |
|---|---|
| Manager | DSA-WAZUH01 (Wazuh v4.14.10 OVA), 192.168.56.30, isolated DSA-LAB network |
| Monitored endpoint | Kali Linux (192.168.56.10), re-purposed as the monitored agent host |
| Host RAM budget | 8 GB total; Wazuh appliance capped at 4096 MB / 2 vCPU |

## Four real issues diagnosed and fixed independently

### 1 — Manager service timing out on boot
`systemctl status wazuh-manager` showed `Active: failed (Result: timeout)`. **Diagnosis:** `wazuh-indexer` alone was consuming 2.4 GB of the VM's 4 GB RAM — the all-in-one OVA was trying to boot manager + indexer + dashboard simultaneously, starving the manager past systemd's startup timeout.
```
$ sudo systemctl stop wazuh-indexer
$ sudo systemctl disable wazuh-indexer
$ sudo systemctl restart wazuh-manager
$ sudo systemctl status wazuh-manager
Active: active (running) — Memory: 700.6M
```
Dashboard/indexer were intentionally left disabled; alerts were read directly from `alerts.log` instead.

### 2 — Agent enrollment failing silently
Installed the agent package on Kali (not on the Wazuh VM, which has no internet route by design):
```
$ sudo WAZUH_MANAGER='192.168.56.30' dpkg -i ./wazuh-agent.deb
```
**Diagnosis:** a typo in the env var name during install (`WAZU_MANAGER`, missing the H) meant the manager address was never substituted into `ossec.conf` — it was still the literal placeholder `<address>MANAGER_IP</address>`. Fixed manually in `nano`.

### 3 — Enrollment unreachable (network layer)
With the config fixed, `agent-auth` still failed: `ERROR (1208): Unable to connect to enrollment service`. **Diagnosis:** the manager's static IP, originally assigned manually in Document 08 via a one-time `ip addr add`, hadn't persisted across a VM reboot — `ip -br addr` showed only a link-local IPv6 address. Re-running `sudo ip addr add 192.168.56.30/24 dev eth0` restored connectivity (confirmed via ping, 0% loss).

### 4 — Duplicate agent name on enrollment
Once reachable, enrollment returned `ERROR: Duplicate agent name: kali` — a stale registration from an earlier failed attempt, visible only via `manage_agents -l` (not `agent_control -l`). Removed it:
```
$ sudo /var/ossec/bin/manage_agents -r 001
```
The still-running agent on Kali auto re-enrolled itself on its next retry cycle, registering fresh as **ID 002, Active**.

## Live detection test
Deliberately failed authentication against a real local account:
```
$ su kali   # wrong password, repeated intentionally
```
*(Note: an earlier attempt with `su nonexistentuser` produced no usable log line — the shell rejects it before PAM ever runs, so no authentication check is logged. Only failures that reach PAM get captured.)*

**Real alerts captured via `tail -f /var/ossec/logs/alerts/alerts.log`:**
```
** Alert — Rule: 5301 (level 5) -> 'User missed the password to change UID (user id).'
Nov 13 21:04:53 kali su[58055]: FAILED SU (to kali) kali on pts/0

** Alert — Rule: 5557 (level 5) -> 'unix_chkpwd: Password check failed.'
Nov 13 21:05:04 kali unix_chkpwd[58195]: password check failed for user (kali)

** Alert — Rule: 5503 (level 5) -> 'PAM: User login failed.'
Nov 13 21:05:04 kali su[58131]: pam_unix(su:auth): authentication failure; logname=kali uid=1000 euid=0 ...
```

Each alert carried automatic **compliance-framework tags** (not MITRE IDs this time): PCI DSS 10.2.4/10.2.5, GDPR IV.35.7.d/IV.32.2, HIPAA 164.312.b, NIST 800-53 AU.14/AC.7, TSC CC6.1/CC6.8/CC7.2/CC7.3 — the same underlying concept as Document 08's MITRE auto-tagging, just mapped to the standards a real incident report would need to cite.

## Checklist
- [x] Agent enrolled and **Active** (not just installed)
- [x] Live alerts captured via `tail -f`, not `logtest`
- [x] Four distinct real-world troubleshooting issues diagnosed and resolved independently

## Reflection
Document 08 answered "does the rule engine work?" This project answers the harder, more realistic question: "does the whole pipeline work, under the kind of messy conditions a real deployment actually has?" — constrained hardware, a typo, non-persistent network config, and stale state from earlier failed attempts. Every failure here was diagnosed from first principles (reading the actual error text and logs) rather than guessed at — the core skill a SOC/sysadmin role actually tests for.
