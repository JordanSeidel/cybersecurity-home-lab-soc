# References

## Reference Index

IDs are permanent and never reused, so gaps in the numbering are intentional.

### Vulnerability Scoring & Data
| ID | Reference | Type | What it is | Used for in this lab | Source |
|---|---|---|---|---|---|
| [R&#8209;01](#r-01-cvss) | CVSS v3.1 & v4.0 (FIRST) | Standard | Scoring system for vulnerability severity | Rating every finding | [Link](https://www.first.org/cvss/) |
| [R&#8209;03](#r-03-nist-nvd) | NIST NVD | Official | U.S. government database of known vulnerabilities | Looking up CVEs and their scores | [Link](https://nvd.nist.gov/) |
| [R&#8209;06](#r-06-sophos-on-cvss) | Sophos: CVSS deep dive | Analysis | Industry analysis of CVSS | Version adoption and CVSS limitations | [Link](https://www.sophos.com/en-us/blog/prioritizing-patching-a-deep-dive-into-frameworks-and-tools-part-1-cvss) |
| [R&#8209;07](#r-07-nist-nvd-operations-update) | NIST: NVD Operations Update (Apr 2026) | Official | NIST's change to how the NVD analyzes CVEs | Why some CVEs have no NVD score | [Link](https://www.nist.gov/news-events/news/2026/04/nist-updates-nvd-operations-address-record-cve-growth) |

### Security Control Frameworks
| ID | Reference | Type | What it is | Used for in this lab | Source |
|---|---|---|---|---|---|
| [R&#8209;04](#r-04-nist-sp-800-53) | NIST SP 800-53 Rev. 5 | Standard | Catalog of security controls | Mapping findings to controls | [Link](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) |
| [R&#8209;05](#r-05-cis-controls-v8) | CIS Controls v8 | Standard | Prioritized list of security safeguards | Mapping findings to practical defenses | [Link](https://www.cisecurity.org/controls) |

### Risk & Assessment Methodology
| ID | Reference | Type | What it is | Used for in this lab | Source |
|---|---|---|---|---|---|
| [R&#8209;08](#r-08-nist-rmf) | NIST SP 800-37 Rev. 2 (RMF) | Standard | Step-by-step process for managing security risk | Planning and assessing the lab | [Link](https://csrc.nist.gov/pubs/sp/800/37/r2/final) |

### The Technicalities: Systems & Commands
| ID | Reference | Type | What it is | Used for in this lab | Source |
|---|---|---|---|---|---|
| [R&#8209;09](#r-09-microsoft-what-is-a-command-shell) | Microsoft Learn: What is a command shell? | Vendor Docs | Definitions of shells, terminals, and command-line tools | Command-line definitions | [Link](https://learn.microsoft.com/en-us/powershell/scripting/what-is-a-command-shell) |

---

## Explainers

### R-01: CVSS
**Source:** FIRST, Common Vulnerability Scoring System, https://www.first.org/cvss/

FIRST's standard method for scoring how severe a vulnerability is, from 0 to 10.
You answer a fixed set of questions about how the vulnerability is reached,
exploited, and what it impacts, and the official calculator produces the score.
I use it to rate every finding in both v3.1 and v4.0, so anyone can recalculate my
scores and check my work.

### R-03: NIST NVD
**Source:** NIST, National Vulnerability Database, https://nvd.nist.gov/

The U.S. government's public database of known vulnerabilities, which adds details
like CVSS scores and affected products to each CVE.
You search it by CVE ID or product name to see how serious a vulnerability is and
what it affects.
I use it to back up my vulnerability definitions and will use it to look up CVEs
found in my scans.

### R-04: NIST SP 800-53
**Source:** NIST, Special Publication 800-53 Rev. 5, Security and Privacy Controls
for Information Systems and Organizations, https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final

NIST's catalog of security and privacy controls, grouped into families like Access
Control (AC) and System and Communications Protection (SC).
You look up specific controls by ID (like SC-7, Boundary Protection) rather than
reading it cover to cover, often starting from a baseline or a mapping from
another framework.
I plan to use it to map findings to the formal control they violated.

### R-05: CIS Controls v8
**Source:** Center for Internet Security, CIS Critical Security Controls,
https://www.cisecurity.org/controls

CIS's prioritized list of 18 security controls, written to be practical, with
Implementation Groups that tell smaller organizations what to do first.
You work through the safeguards for your Implementation Group and check which ones
you've met, partially met, or are missing.
I plan to use it for a gap analysis of my network and as the practical framework
for mapping findings.

### R-06: Sophos on CVSS
**Source:** Sophos, "Prioritizing patching: A deep dive into frameworks and tools,
Part 1: CVSS," https://www.sophos.com/en-us/blog/prioritizing-patching-a-deep-dive-into-frameworks-and-tools-part-1-cvss

An industry analysis of how CVSS works, how widely it's used, and where it falls
short.
You read it to understand CVSS's limits, like the difference between severity and
risk, before relying on a score alone.
I use it to justify scoring in both CVSS versions and to document CVSS's
limitations honestly.

### R-07: NIST NVD Operations Update
**Source:** NIST, "NIST Updates NVD Operations to Address Record CVE Growth"
(April 2026), https://www.nist.gov/news-events/news/2026/04/nist-updates-nvd-operations-address-record-cve-growth

NIST's April 2026 announcement that the NVD will no longer fully analyze every CVE
and will prioritize the highest-risk ones instead.
You use it to understand why some CVEs appear in the NVD without a score or other
details.
I use it to explain that limitation of CVEs and why I don't rely on any single
source for severity.

### R-08: NIST RMF
**Source:** NIST, Special Publication 800-37 Rev. 2, Risk Management Framework for
Information Systems and Organizations, https://csrc.nist.gov/pubs/sp/800/37/r2/final

NIST's recommended process for identifying and managing security risk, in seven
steps: Prepare, Categorize, Select, Implement, Assess, Authorize, and Monitor.
You follow the steps to choose security controls for a system, put them in place,
test that they work, and keep watching them over time.
I adapt it as the plan for designing, assessing, and monitoring my lab.

### R-09: Microsoft What Is a Command Shell
**Source:** Microsoft Learn, "What is a command shell?",
https://learn.microsoft.com/en-us/powershell/scripting/what-is-a-command-shell

Microsoft's explanation of shells, terminals, and command-line tools, with
examples like PowerShell, Bash, and the Windows Command Shell.
You read it to understand how those pieces fit together and which does what.
I use it to define command-line terms on my Definitions page.
