# Document 06 — Threat Hunting and Log Analysis

**Objective:** Use Wireshark and Linux logs together to independently reconstruct a timeline of what actually happened during scanning and testing — not relying on any single source.

## What this demonstrates
- Cross-referencing three independent evidence sources (packet capture, Apache `access.log`, `auth.log`) to the same second
- Building a timeline from first principles rather than trusting one tool's self-reported output
- Recognizing what a log or packet *cannot* prove on its own

## Method
1. Recorded Kali's and the target's clocks in UTC first, so all timestamps could be compared directly.
2. Re-ran `nmap -sV -p 21 192.168.56.20` and `curl -I http://192.168.56.20` to generate fresh, recognizable traffic.
3. Captured the traffic in Wireshark, then pulled the same window from Apache's `access.log` and `auth.log` on the target.

## Cross-correlation result
| Source | Evidence | Time (UTC) |
|---|---|---|
| Wireshark | Packet #2589, HTTP request 192.168.56.10 → 192.168.56.20 | 06:53:25.24 |
| curl's own output | `Date:` header in the HTTP response | 06:53:24 |
| Apache `access.log` | `"HEAD / HTTP/1.1" 200 ... "curl/8.21.0"` | 06:53:24 (-0500 local) |

Three independent sources agree to within one second — this is the kind of corroboration a real investigation needs before treating a timeline as solid.

Separately, the Nmap scan's own HTTP probes (`Nmap Scripting Engine` user-agent) left a fingerprint in `access.log` about 4 minutes earlier, and its SSH/rlogin version-detection noise appeared in `auth.log` — but **`auth.log` contained no entry at all referencing port 21 or FTP**, confirming that some logs simply don't record certain backdoor attempts.

## Reflection
- **What happened first:** the Nmap scan (auth.log noise at 06:49 UTC), followed ~4 minutes later by the deliberate `curl` request — confirmed by matching all three sources above.
- **What a packet alone cannot prove:** that a connection and request occurred, and what was requested — but not intent (benign check vs. reconnaissance) or whether exploitation followed.
- **What's still needed to confirm exploitation:** direct evidence of the actual attack payload — a capture of the real port 21 → 4444 backdoor trigger, or a host-side artifact (unexpected shell process, unfamiliar listening port) — none of which plain access/auth logs capture. This is exactly the gap closed later in the vsftpd backdoor finding (see Document 09).

## Checklist
- [x] `DSA_06_hunt.pcapng` saved
- [x] One packet annotated (#2589)
- [x] One relevant log line / limitation recorded
- [x] Short timeline completed
