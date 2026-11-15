# Document 09 — Final Assessment: Two Evidence-Based Security Findings

**Lab:** Kali Linux (192.168.56.10) → Metasploitable2 (192.168.56.20)
**Tools:** Nmap, Metasploit Framework, Wireshark, NVD/Red Hat CVE research

This was the capstone exercise pulling together reconnaissance, exploitation, MITRE ATT&CK mapping, packet evidence, and threat-intel enrichment from earlier modules into two short, evidence-based findings — written the way a real investigation report would be, including what the evidence does **not** prove.

---

## Finding 1 — Unauthenticated Root Bindshell (TCP/1524)

| Field | Detail |
|---|---|
| Target | 192.168.56.20, TCP/1524, service identified by Nmap as `bindshell` |
| Vulnerability class | No formal CVE — an intentionally planted backdoor (documented as part of the Metasploitable2 training image, simulating a prior compromise) |
| Severity | No official CVSS; functionally equivalent to CVSS 10.0 (Critical) by manual scoring — Network/Low complexity/No privileges/No interaction, full C/I/A impact |
| Validation | `nc 192.168.56.20 1524` returned an interactive root shell immediately, no credentials requested. `whoami` → `root`; `id`, `cat /etc/shadow`, `uname -a` all succeeded with full root privileges |
| MITRE ATT&CK | T1133 – External Remote Services (Initial Access); T1059 – Command and Scripting Interpreter (Execution) |
| Packet evidence | Wireshark capture on `eth1`, filtered `ip.addr==192.168.56.20 && tcp.port==1524` — TCP three-way handshake, then Follow TCP Stream reconstruction showing the literal plaintext session: prompt `root@metasploitable:/#`, command `whoami`, response `root` |
| What it does NOT prove | Only shows this specific session from Kali's vantage point — doesn't prove whether others have connected previously, or how the backdoor was originally installed (would need filesystem/log forensics) |
| Mitigation | Immediate host isolation (active compromise indicator, not a patch-later issue); identify and kill the bound process, remove the binary and any persistence mechanism; standing prevention via scheduled port audits, least-services principle, default-deny host firewalls |

**Screenshots:** `screenshots/02-wireshark-capture-eth1-tcp1524.png`, `03-wireshark-filter-ip-and-port.png`, `04-wireshark-follow-tcp-stream-whoami-root.png`

---

## Finding 2 — vsftpd 2.3.4 Backdoor, CVE-2011-2523 (TCP/21)

| Field | Detail |
|---|---|
| Target | 192.168.56.20, port 21/tcp, vsftpd 2.3.4 |
| CVE | CVE-2011-2523 — a supply-chain compromise: the publicly distributed vsftpd 2.3.4 binary was tampered with on a download mirror for a ~3-day window in 2011, inserting a backdoor triggered by a `:)` smiley in the FTP username field. Not a code flaw — a maliciously modified binary |
| Severity | NVD CVSS v3: 9.8 (Critical). Red Hat's independent reassessment: 8.1 (High) — the two disagree on Attack Complexity, a reminder to default to the more conservative estimate when sources differ |
| Validation | Metasploit `exploit/unix/ftp/vsftpd_234_backdoor`, payload `cmd/unix/bind_netcat`. Module auto-checked the FTP banner (`220 (vsFTPd 2.3.4)`) before exploiting — verification-before-exploitation. Result: "Backdoor has been spawned!", shell opened 192.168.56.10:44525 → 192.168.56.20:4444; `whoami`/`id` confirmed `uid=0(root) gid=0(root)` |
| MITRE ATT&CK | T1190 – Exploit Public-Facing Application (Initial Access); T1059 – Command and Scripting Interpreter (Execution) — distinguished from Finding 1's T1133 because this required exploiting a specific vulnerability rather than just connecting to an already-exposed service |
| Evidence limit | Metasploit's console log only confirms what Metasploit itself observed from Kali's side; a packet capture of the actual FTP login carrying the `:)` trigger was not collected for this finding (unlike Finding 1, which has a full Wireshark capture) |
| Mitigation | Replace the compromised binary with a verified clean build; root-cause fix is verifying package checksums/GPG signatures before install and sourcing only from trusted repos (this was a supply-chain attack, not a bug); standing prevention via file-integrity monitoring (AIDE/Tripwire) and a software/version inventory |

**Screenshot:** `screenshots/01-metasploit-vsftpd-backdoor-module.png`

---

## Key takeaway
Both findings reach full unauthenticated root compromise, but for different underlying reasons — one is an already-exposed backdoor requiring no exploitation at all (T1133), the other requires actively triggering a specific vulnerability (T1190). Distinguishing "an open door" from "picking a lock" is exactly the kind of nuance a real incident report has to get right, and each finding explicitly states what the evidence collected does *not* prove — which is as important as what it does.
