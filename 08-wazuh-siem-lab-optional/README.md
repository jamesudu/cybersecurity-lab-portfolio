# Document 08 — Wazuh SIEM Lab (Optional)

**Objective:** Stand up a free SIEM appliance in the isolated lab and test its decoder/rule engine offline, without touching the vulnerable target.

## What this demonstrates
- Deploying a real SIEM appliance (Wazuh v4.14.10 OVA) under hardware constraints (8 GB host RAM)
- Diagnosing and fixing a network-isolation misconfiguration
- Using `wazuh-logtest` to understand how raw logs become decoded fields, rules, and alerts

## Setup issue caught and fixed
The appliance's network adapter was initially attached to an internal network literally named "DSA-WAZUH01 VM" instead of "DSA-LAB" — a one-character-looking mismatch that actually gave the VM a DHCP-assigned address and a default route, breaking the lab's isolation requirement. Renaming the internal network to exactly match `DSA-LAB` fixed it; afterward the appliance showed only the isolated `192.168.56.0/24` route with no default gateway.

```
$ sudo ip addr add 192.168.56.30/24 dev eth0
$ ip route
192.168.56.0/24 dev eth0 proto kernel scope link src 192.168.56.30
```

## Rule-engine test
Fed a sample SSH log line into the offline tester:
```
$ sudo /var/ossec/bin/wazuh-logtest
Oct 15 21:07:00 dsa-target sshd[29205]: Invalid user demo from 192.0.2.55 port 48928
```

**Result:** Rule ID 5710 (level 5) — "sshd: Attempt to login using a non-existent user." Wazuh correctly parsed `program_name` (sshd), `hostname`, `srcip` (192.0.2.55), `srcport`, and `srcuser`, and auto-tagged the event with **MITRE ATT&CK T1110.001 (Password Guessing)** and **T1021.004 (SSH)** — a real-world confirmation of the same kind of technique mapping done by hand in Document 05.

## Honest limitation recorded
This test only proves the decoder/rule engine correctly parses and classifies *one pasted log line* — it says nothing about whether Wazuh is receiving live logs from a real monitored host. No agent was installed anywhere in this exercise, so no genuine endpoint was actually being watched. **This exact gap is what Document 10 goes on to close** with a real, live agent deployment.

## Checklist
- [x] Appliance isolated (DSA-LAB network, no default route)
- [x] Rule-test screenshot captured
- [x] Short explanation of decoder and rule
