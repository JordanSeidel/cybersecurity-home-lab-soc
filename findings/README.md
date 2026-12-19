# Findings

This folder contains findings from vulnerability scans, routine network work, SOC monitoring, and troubleshooting. Each finding has its own file. This README explains how I structure, rate, and track them.

## How Findings Are Structured
Each finding's header includes its **number, name, date found, severity, and status**. The body covers:
- **Summary:** what was wrong
- **How I found it**
- **Impact:** what could have happened
- **Fix:** what I changed
- **Verification:** how I proved the fix worked
- **Lessons learned**
- **References:** standards and sources that back the finding

## How Findings Are Rated
**Severity:** I wanted severity grounded in measurable criteria, and industry standards. I use
the Common Vulnerability Scoring System (CVSS) v3.1 & V4.0 base score. I knew CVSS because CVSS is an open
framework maintained by FIRST and used by NIST's National Vulnerability Database to score publicly known
vulnerabilities. I use BOTH v3.1 v4.0 because the transition is happening but not complete. It rates a weakness on how
it can be reached, how hard it is to exploit, and what an attacker could do with it. 
[calculator v3.1](https://www.first.org/cvss/calculator/3.1) 
[calculator v4.0](https://www.first.org/cvss/calculator/4.0) 

**Limitations:** CVSS rates *severity*, not *risk*. A high score doesn't always
mean something is likely to be exploited, and analysts can score the same issue
differently[^4]. That's why each finding also notes compensating controls and
real-world context.

| CVSS Score | Severity |
|---|---|
| 0.1 – 3.9 | Low |
| 4.0 – 6.9 | Medium |
| 7.0 – 8.9 | High |
| 9.0 – 10.0 | Critical |

**Framework mapping:** Most findings here are misconfigurations, not software bugs,
so they don't have CVEs. Instead, each one is mapped to the security control it
violated in **NIST SP 800-53** and **CIS Controls v8**.

**Compensating controls:** When another layer of defense reduced the real-world
risk, I note it. The CVSS score rates the weakness itself; the compensating
control explains why the actual risk may be lower.

## Index
| # | Finding | Date Found | Severity | Status |
|---|---|---|---|---|
| 001 | [Guest VLAN firewall rule had the wrong source](001-guest-firewall-rule.md) | Nov 4, 2026 | Medium (5.4) | ✅ Fixed |
