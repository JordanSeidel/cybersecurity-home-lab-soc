# References

Every standard, framework, and source this lab relies on, with a plain-English
explainer for each. Findings and write-ups cite these by ID (for example
**[R-01]**) so any claim can be traced back to its source. IDs are permanent and
never reused, so gaps in the numbering are intentional.

## Reference Index

### Scoring & Vulnerability Data
| ID | Reference | What it is | Used for in this lab | Who uses it |
|---|---|---|---|---|
| [R&#8209;01](#r-01-cvss) | CVSS v3.1 & v4.0 (FIRST) | Scoring system for vulnerability severity | Rating every finding | Security teams, vendors, NVD, PCI |
| [R&#8209;03](#r-03-nist-nvd) | NIST NVD | U.S. government database of known vulnerabilities | Looking up CVEs and their scores | Everyone in vulnerability management |

### Security Control Frameworks
| ID | Reference | What it is | Used for in this lab | Who uses it |
|---|---|---|---|---|
| [R&#8209;04](#r-04-nist-sp-800-53) | NIST SP 800-53 Rev. 5 | Catalog of security controls | Mapping findings to controls | U.S. federal agencies, contractors, many companies |
| [R&#8209;05](#r-05-cis-controls-v8) | CIS Controls v8 | Prioritized list of security safeguards | Mapping findings to practical defenses | Small and mid-sized organizations |

### Supporting Sources
| ID | Reference | What it is | Used for in this lab | Who uses it |
|---|---|---|---|---|
| [R&#8209;06](#r-06-sophos-on-cvss) | Sophos: CVSS deep dive | Industry analysis of CVSS | Version adoption and CVSS limitations | Security practitioners |
| [R&#8209;07](#r-07-nist-nvd-operations-update) | NIST: NVD Operations Update (April 2026) | NIST's announcement changing how the NVD analyzes CVEs | Explaining why some CVEs have no NVD score | Anyone relying on NVD data |

---

## Explainers

### R-01: CVSS
**Source:** FIRST, Common Vulnerability Scoring System, https://www.first.org/cvss/

**In plain English:** A standardized way to score how serious a security weakness
is, from 0 to 10. You answer a set of questions (Can it be reached from the
internet? Does the attacker need a password? What could they do?) and the
calculator produces the score. Because the questions are fixed, two people
scoring the same issue should get roughly the same result.

**Why I use it:** So severity in this lab is based on a public method anyone can
check, not my opinion. I score findings in both v3.1 (still the most widely used)
and v4.0 (the newest version), since the industry is moving between them slowly.

### R-03: NIST NVD
**Source:** NIST, National Vulnerability Database, https://nvd.nist.gov/

**In plain English:** The U.S. government's public database of known
vulnerabilities, run by NIST. When a vulnerability gets a CVE ID, the NVD adds
details to it: a CVSS score, the type of weakness, and which products and
versions are affected. It's where most security tools, including vulnerability
scanners, get their information about CVEs.

**Why I use it:** To look up CVEs found in my lab, check their scores, and back up
definitions in this repo with an official source.

### R-04: NIST SP 800-53
**Source:** NIST, Special Publication 800-53 Rev. 5, Security and Privacy Controls
for Information Systems and Organizations, https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final

**In plain English:** A giant catalog of security controls (protections an
organization should have), grouped into families like Access Control (AC) and
System and Communications Protection (SC). U.S. federal systems are required to
use it, and many companies use it as their baseline. Each control has an ID, like
SC-7 (Boundary Protection), so you can point to exactly which protection failed.

**Why I use it:** To map each finding to the specific control it violated, the
same way a professional assessment report would.

### R-05: CIS Controls v8
**Source:** Center for Internet Security, CIS Critical Security Controls,
https://www.cisecurity.org/controls

**In plain English:** A prioritized list of 18 security controls, written to be
practical rather than exhaustive. Where NIST 800-53 is the full encyclopedia, CIS
Controls is the "start here" checklist, split into Implementation Groups so smaller
organizations know what to do first. Examples: Control 4 (Secure Configuration)
and Control 12 (Network Infrastructure Management).

**Why I use it:** It's the framework closest to the size and reality of my lab,
and of the small businesses I may assess, so it maps findings to practical fixes.

### R-06: Sophos on CVSS
**Source:** Sophos, "Prioritizing patching: A deep dive into frameworks and tools,
Part 1: CVSS," https://www.sophos.com/en-us/blog/prioritizing-patching-a-deep-dive-into-frameworks-and-tools-part-1-cvss

**In plain English:** An industry analysis of how CVSS works, how widely it's
used, and where it falls short. It covers which versions organizations actually
use and summarizes research showing CVSS scores alone are a weak predictor of
which vulnerabilities will be exploited.

**Why I use it:** To back up my choice of CVSS versions and to document CVSS's
limitations honestly.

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
