# Document 07 — Threat Intelligence and Enrichment

**Objective:** Add context to lab evidence using public threat-intelligence sources, and learn the limits of indicator-based enrichment.

## What this demonstrates
- Enriching a CVE with multiple independent public sources (AlienVault/LevelBlue OTX, NVD, Red Hat)
- Recognizing when an indicator (a private IP) is *not* meaningful to enrich
- Calculating a file hash (SHA-256) as a basic IOC exercise
- Understanding why "low detection count" ≠ "safe"

## Enrichment example — CVE-2011-2523
| Field | Value |
|---|---|
| Source | AlienVault/LevelBlue OTX — entry linked to 4 pulses, 49 documented exploits, 4 targeted products |
| OTX CVSS (v2) | 10.0 |
| NVD CVSS (v3) | 9.8 |
| Red Hat CVSS (v3) | 8.1 |
| Confidence | High — corroborated across three independent sources plus hands-on exploitation confirmed directly in this lab |

**Note caught during research:** OTX's listed score (10.0) is CVSS **v2**, not v3 — so it's not a direct apples-to-apples comparison with the other two v3 scores. A reminder that the CVSS *version* has to be checked before comparing severity numbers across sources.

## False-positive check — AbuseIPDB on 1.1.1.1 (Cloudflare)
Abuse Confidence Score: **0% (Low Risk)**, flagged "Whitelisted IP" — yet it still carries 236 reports from 62 reporters, the latest only 4 hours old. A textbook example of heavily-used legitimate infrastructure accumulating a constant trickle of noise reports, correctly discounted by reputation logic.

## Hash exercise
```
$ echo 'DSA sample' > DSA_07_sample.txt
$ sha256sum DSA_07_sample.txt
07a4664472caab77adafc081ffbd85f8f9fee167dfeb464368c2a22d6ba21d3a  DSA_07_sample.txt
```

## Reflection
- **IOC vs. TTP:** an IOC (IP, hash, domain) is a concrete static artifact — easy to collect but changes instantly; a TTP describes adversary *behavior*, harder to observe but far more durable since methodology changes slowly.
- **Why a private lab IP is meaningless in public reputation databases:** RFC 1918 addresses (like 192.168.56.10) are reused by millions of unrelated networks worldwide — only public, internet-routable IPs accumulate a real reputation history.
- **Does a low detection count prove safety?** No — proven directly by the 1.1.1.1 result (236 reports, 0% confidence). The reverse is also true: a brand-new indicator can show zero reports simply because nobody has encountered it yet, not because it's safe. Detection/report counts reflect visibility, not innocence.
