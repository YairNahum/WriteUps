# OWASP Top 10 2025: Application Design Flaws

**Platform:** TryHackMe<br>
**Difficulty:** Easy<br>
**Date:** February 2026<br>
**Room:** [OWASP Top 10 2025: Application Design Flaws](https://tryhackme.com/room/owasptopten2025two)

---

## What I Practiced
Core vulnerabilities from the OWASP Top 10 (2025) list stemming from architecture, configuration, and dependency weaknesses: Security Misconfiguration, Software Supply Chain Failures, Insecure Design, and Mishandling of Exceptional Conditions.

## Tools Used
- Browser
- Browser Developer Tools
- Linux Terminal

## What I Did
**A02 - Security Misconfiguration:**
Enumerated the target application and identified misconfigured settings and exposed secrets, including a hardcoded key, that compromised the application's security.

**A03 - Software Supply Chain Failures:**
Identified a vulnerable third-party component integrated into the application and leveraged the weakness to demonstrate the impact of unverified dependencies.

**A06 - Insecure Design:**
Analyzed the application's business logic rather than looking for a pure code bug. Exploited flawed design assumptions and missing architectural controls to abuse an intended workflow and retrieve the flag.

**A10 - Mishandling of Exceptional Conditions:**
Triggered unexpected input and edge-case errors to observe how the application failed. Exploited verbose error messages that leaked sensitive internal data.

## Flags
| Task | Flag |
|------|------|
| A02 - Security Misconfiguration | `THM{CRYPTO_FAILURE_H4RDCOD3D_K3Y}` |
| A03 - Software Supply Chain Failures | `THM{SUPPLY_CH41N_VULN3R4B1L1TY}` |
| A06 - Insecure Design | `THM{1NS3CUR3_D35IGN_4SSUMPT10N}` |
| A10 - Mishandling of Exceptional Conditions | `THM{V3RB0S3_3RR0R_L34K}` |

## Key Takeaway
Security cannot be patched in as an afterthought—hardened configurations, vetted dependencies, resilient business logic, and safe fail-closed error handling must be built into the application from day one.
