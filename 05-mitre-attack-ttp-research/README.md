# Document 05 — MITRE ATT&CK and TTP Research

**Objective:** Use the MITRE ATT&CK framework to explain lab behavior observed against Metasploitable2, and understand the difference between a technique's textbook scope and its real-world mechanism.

## What this demonstrates
- Mapping observed lab activity to ATT&CK tactics/techniques, not just quoting IDs
- Understanding the tactic vs. technique distinction (the "why" vs. the "how")
- Recognizing when a mapping is a reasonable technical analogue rather than a literal match

## Mapping

| Lab behavior | Technique | Tactic |
|---|---|---|
| `nmap -sV 192.168.56.20` → found `21/tcp open ftp vsFTPd 2.3.4` | T1046 – Network Service Discovery; T1595.002 – Active Scanning: Vulnerability Scanning | Discovery / Reconnaissance |
| Ran `exploit/unix/ftp/vsftpd_234_backdoor`, spawned a root shell on 4444/tcp | T1190 – Exploit Public-Facing Application | Initial Access |

**Evidence:** Nmap output showing the vsftpd version banner; Metasploit console log confirming the automatic banner check followed by "Backdoor has been spawned!" and the shell session open event.

## Important distinction caught during this exercise
ATT&CK's T1190 describes exploitation of an **internet-facing** application. This lab's vulnerable service sits on an isolated internal network with no route out — so the mapping is a reasonable technical analogue (same exploitation mechanism against an exposed, vulnerable service) but it would be inaccurate to claim it literally satisfies ATT&CK's "internet-facing" condition. Catching the difference between a technique's *mechanism* and its *literal scope* is the kind of nuance a real analyst has to check rather than assume.

## Reflection
- **Tactic vs. technique:** a tactic is the adversary's goal (~14 total across the Enterprise matrix, e.g. Initial Access); a technique is the specific method used to reach that goal (hundreds exist, and several techniques can serve the same tactic).
- **Why a scan alone doesn't prove malicious intent:** port/version scanning is routine for sysadmins, vulnerability management tools, and authorized pentesters alike — intent can only be inferred from context (authorization) or from what happens next (e.g. a scan immediately followed by exploitation of the discovered weakness, as happened here).
- **Why packet evidence strengthens a mapping:** console logs only show what the attacking tool self-reported; a packet capture independently verifies the technique occurred on the wire, which makes a mapping far more defensible in an incident report.

## Detection idea
Per T1190's own detection guidance (DET0080): a host-based EDR/Sysmon rule flagging a service process (here, vsftpd) spawning a child shell process immediately after an inbound request would have caught this in real time.
