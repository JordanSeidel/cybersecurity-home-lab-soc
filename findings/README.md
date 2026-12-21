# Findings

This folder contains findings from vulnerability scans, routine network work, SOC
monitoring, and troubleshooting. Each finding has its own file. This README
explains how I structure, rate, and track them.

## How Findings Are Structured
Each finding's header includes its **number, name, date found, severity, and
status**. The body covers:
- **Summary:** what was wrong
- **How I found it**
- **Impact:** what could have happened
- **Fix:** what I changed
- **Verification:** how I proved the fix worked
- **Lessons learned**
- **References:** standards and sources that back the finding

## How Findings Are Rated
**Severity:** I wanted severity grounded in measurable criteria and industry
standards, so I use the Common Vulnerability Scoring System (CVSS)
[[R-01]](../references/README.md#r-01-cvss). CVSS is an open framework maintained
by FIRST and used by NIST's National Vulnerability Database to score publicly known
vulnerabilities [[R-03]](../references/README.md#r-03-nist-nvd). It rates a
weakness on how it can be reached, how hard it is to exploit, and what an attacker
could do with it, so anyone can recalculate my scores and check my work:
[v3.1 calculator](https://www.first.org/cvss/calculator/3.1) ·
[v4.0 calculator](https://www.first.org/cvss/calculator/4.0)

**Why both versions:** I score in both v3.1 and v4.0 because the industry is moving
to v4.0, but most sources, including the NVD, still predominantly use v3.1
[[R-06]](../references/README.md#r-06-sophos-on-cvss).

| CVSS Score | Severity |
|---|---|
| 0.1 – 3.9 | Low |
| 4.0 – 6.9 | Medium |
| 7.0 – 8.9 | High |
| 9.0 – 10.0 | Critical |

**When I use each score:** Fixed findings are scored with the CVSS Base score only,
which records how serious the issue was. Accepted risks also get a full CVSS-BTE
score (v4.0), since Threat and Environmental metrics document why the remaining
risk is acceptable in my environment.

**Limitations:** CVSS rates *severity*, not *risk*. A high score doesn't always mean
something is likely to be exploited, and analysts can score the same issue
differently [[R-06]](../references/README.md#r-06-sophos-on-cvss). That's why each
finding also notes compensating controls and real-world context.

**Compensating controls:** When another layer of defense reduced the real-world
risk, I note it. The CVSS score rates the weakness itself; the compensating control
explains why the actual risk may be lower.

**Why most findings have no CVE:** CVEs identify flaws in specific products. Most
findings here are misconfigurations in my own setup, so they're scored with CVSS
but have no CVE.

## Index
| # | Finding | Date Found | Severity | Status |
|---|---|---|---|---|
| 001 | [Guest VLAN firewall rule had the wrong source](001-guest-firewall-rule.md) | Nov 4, 2026 | Medium | ✅ Fixed |
