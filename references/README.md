# References

Every standard, framework, and source this lab relies on, with a plain-English
explainer for each. Findings and write-ups cite these by ID (for example
**[R-01]**) so any claim can be traced back to its source.

## Reference Index

### Scoring & Vulnerability Data
| ID | Reference | What it is | Used for in this lab | Who uses it |
|---|---|---|---|---|
| [R&#8209;01](#r-01-cvss) | CVSS v3.1 (FIRST) | Scoring system for vulnerability severity | Rating every finding | Security teams, vendors, NVD, PCI |
| [R&#8209;02](#r-02-itu-t-x1521) | ITU-T X.1521 | International standard version of CVSS | Backing CVSS as a standard | International standards bodies |
| [R&#8209;03](#r-03-nist-nvd) | NIST NVD | U.S. government database of known vulnerabilities | Looking up CVEs and their scores | Everyone in vulnerability management |

### Security Control Frameworks
| ID | Reference | What it is | Used for in this lab | Who uses it |
|---|---|---|---|---|
| [R&#8209;04](#r-04-nist-sp-800-53) | NIST SP 800-53 Rev. 5 | Catalog of security controls | Mapping findings to controls | U.S. federal agencies, contractors, many companies |
| [R-05](#r-05-cis-controls-v8) | CIS Controls v8 | Prioritized list of security safeguards | Mapping findings to practical defenses | Small and mid-sized organizations |

### Supporting Sources
| ID | Reference | What it is | Used for in this lab | Who uses it |
|---|---|---|---|---|
| [R&#8209;06](#r-06-sophos-on-cvss) | Sophos: CVSS deep dive | Industry analysis of CVSS | Why v3.1, and its limitations | Security practitioners |
| [R&#8209;07](#r-07-nist-nvd-operations-update) | NIST: NVD Operations Update (April 2026) | NIST's announcement changing how the NVD analyzes CVEs | Explaining why some CVEs have no NVD score | Anyone relying on NVD data |

---

## Explainers

### R-01: CVSS
**Source:** FIRST, Common Vulnerability Scoring System v3.1, https://www.first.org/cvss/

**In plain English:** A standardized way to score how serious a security weakness
is, from 0 to 10. You answer a set of questions (Can it be reached from the
internet? Does the attacker need a password? What could they do?) and the
calculator produces the score. Because the questions are fixed, two people
scoring the same issue should get roughly the same result.

**Why I use it:** So severity in this lab is based on a public method anyone can
check, not my opinion.

### R-07: NIST NVD Operations Update
**Source:** NIST, "NIST Updates NVD Operations to Address Record CVE Growth"
(April 2026), https://www.nist.gov/news-events/news/2026/04/nist-updates-nvd-operations-address-record-cve-growth

**In plain English:** CVE submissions grew 263% between 2020 and 2025, faster than
NIST could keep up with. So in April 2026, NIST stopped trying to fully analyze
every CVE. It now prioritizes the highest-risk ones, like vulnerabilities on
CISA's Known Exploited Vulnerabilities list. The rest are still listed, but marked
"lowest priority" and may not get a CVSS score from NIST.

**Why I use it:** It explains why a CVE in my scan results might have no NVD score,
and why I don't rely on any single source for severity.
