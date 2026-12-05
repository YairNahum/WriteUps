# OWASP Top 10 2025: IAAA Failures

**Platform:** TryHackMe<br>
**Difficulty:** Easy<br>
**Date:** February 2026<br>
**Room:** [OWASP Top 10 2025: IAAA Failures](https://tryhackme.com/room/owasptopten2025one)

---

## What I Practiced
Three vulnerabilities from the OWASP Top 10 (2025) list related to Identification, Authentication, Authorization, and Accountability (IAAA): Broken Access Control, Authentication Failures, and Security Logging and Alerting Failures.

## Tools Used
- Browser
- Browser Developer Tools
- Linux Terminal

## What I Did
**A01 - Broken Access Control:**
Inspected how the web application handled user permissions and object references. Manipulated request parameters to bypass authorization checks and access restricted resources belonging to another user.

**A07 - Authentication Failures:**
Analyzed the login and session handling mechanism for weaknesses in credential validation and account handling. Exploited the account confusion flaw to gain unauthorized access to a protected account.

**A09 - Security Logging and Alerting Failures:**
Reviewed application logs and monitoring behavior to identify blind spots and uncovered the hidden `/supersecretadminstuff` endpoint, demonstrating how weak logging and alerting allow unauthorized activity to go undetected.

## Flags
| Task | Flag / Answer |
|------|---------------|
| A01 - Broken Access Control | `THM{Found.the.Millionare!}` |
| A07 - Authentication Failures | `THM{Account.confusion.FTW!}` |
| A09 - Security Logging and Alerting Failures | `/supersecretadminstuff` |

## Key Takeaway
Enforcing strict server-side authorization on every request, securing authentication flows, and maintaining meaningful security logs are essential—without them, attackers can escalate privileges and operate undetected.
