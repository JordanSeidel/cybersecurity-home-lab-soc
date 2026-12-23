# Definitions

Look, there are a lot of terms. I've got to write them down for reference later.

## Command Line

### Command-Line Interface (CLI)
A text-based way to interact with a computer: you type commands instead of clicking.
The CLI experience is made up of a **terminal** (the window) and a **shell** (the
program that interprets what you type).

**My understanding:** The CLI is the umbrella term. The terminal is what you see;
the shell is what does the work.

#### Terminal
> As defined by Microsoft, a terminal is an application that provides a text-based
> window for hosting command shells. Some terminals are designed to work with a
> specific shell, while others can host multiple shells.
> [[R-09]](../references/README.md#r-09-microsoft-what-is-a-command-shell)

**My understanding:** The terminal is just the window. It takes my typing, passes
it to the shell, and displays the result. Example: Windows Terminal can host
PowerShell, CMD, and Bash in separate tabs.

#### Shell
> As defined by Microsoft, a command shell is an interactive command-line interface
> for managing a computer. A shell takes input from the keyboard, evaluates that
> input, and executes the input as a shell command or forwards the input to the
> operating system to be executed. Most shells can also read commands from a script
> file, and can include programming features like variables, flow control, and
> functions. [[R-09]](../references/README.md#r-09-microsoft-what-is-a-command-shell)

**My understanding:** The shell is the translator between me and the operating
system. It's also a programming language, which is what a script file is.

- **PowerShell:** Microsoft's modern shell. Cross-platform, and works with
  structured objects instead of plain text.
- **Bash:** The most common shell on Linux. What I use on my Ubuntu Splunk VM.
- **Windows Command Shell (cmd.exe):** The original Windows shell. Older and more
  limited; PowerShell is its modern replacement.

#### Command-Line Tool
> As defined by Microsoft, a command-line tool is a standalone program that you run
> from a command shell. [[R-09]](../references/README.md#r-09-microsoft-what-is-a-command-shell)

**My understanding:** A tool like `nmap` or `ping` isn't a shell. It's a program
the shell runs for me.

## Vulnerabilities

### CVE
> As defined by NIST NVD, the Common Vulnerabilities and Exposures (CVE) Program's
> primary purpose is to uniquely identify vulnerabilities and to associate specific
> versions of code bases (e.g., software and shared libraries) to those
> vulnerabilities. The use of CVEs ensures that two or more parties can confidently
> refer to a CVE identifier (ID) when discussing or sharing information about a
> unique vulnerability.

**My understanding:** A CVE is the ID for one publicly known vulnerability, so
everyone is on the same page about exactly which flaw they're discussing.

**Limitation:** Not everything gets a CVE (misconfigurations never do), and NIST no
longer analyzes every CVE, so some have no NVD score at all
[[R-07]](../references/README.md#r-07-nist-nvd-operations-update).

### CVSS
> As defined by NIST NVD, the Common Vulnerability Scoring System (CVSS) is a method
> used to supply a qualitative measure of severity. CVSS is not a measure of risk.

CVSS v3.x has three metric groups: **Base, Temporal, and Environmental**.
CVSS v4.0 has four: **Base, Threat, Environmental, and Supplemental**. Temporal was
renamed and simplified into Threat from v3.1 to v4.0.

| Metric group | What it measures | Plain English |
|---|---|---|
| **Base** | Intrinsic qualities of a vulnerability, constant over time | How bad is it by itself, anywhere? |
| **Threat** (v4.0) / **Temporal** (v3.x) | Characteristics that change over time | Is anyone exploiting it right now? |
| **Environmental** | Characteristics unique to the user's environment | How bad is it in *my* network? |
| **Supplemental** (v4.0 only) | Extra context; does not change the score | Anything else worth knowing? |

**My understanding:** Take a vulnerability by itself (what it can lead to), add
whether it's being used right now, then adjust for your own network's weaknesses
and strengths, and you get a severity score from 0 to 10.

**Limitation:** CVSS measures severity, not likelihood of attack, and different
scorers often get different numbers for the same flaw
[[R-06]](../references/README.md#r-06-sophos-on-cvss).

| Severity | CVSS v3.1 | CVSS v4.0 |
|---|---|---|
| None | 0.0 | 0.0 |
| Low | 0.1 – 3.9 | 0.1 – 3.9 |
| Medium | 4.0 – 6.9 | 4.0 – 6.9 |
| High | 7.0 – 8.9 | 7.0 – 8.9 |
| Critical | 9.0 – 10.0 | 9.0 – 10.0 |
