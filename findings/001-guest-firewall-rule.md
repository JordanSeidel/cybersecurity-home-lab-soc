# Finding 001: Guest VLAN Firewall Rule Had the Wrong Source

| | |
|---|---|
| **Date found** | Nov 4, 2026 |
| **Severity** | Medium |
| **CVSS 3.1** | 6.1 · `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| **CVSS 4.0 (CVSS-B)** | [score] · `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:N/SC:L/SI:L/SA:N` |
| **Compensating control** | Access point guest isolation |
| **Status** | ✅ Fixed and verified |

## Summary
The firewall rule meant to block the Guest VLAN from reaching internal networks had
its source set to the IoT network instead of the Guest network. Because the rule
never matched Guest traffic, the firewall was not enforcing guest isolation.

## How I Found It
While documenting my firewall policy into an access matrix, I reviewed every VLAN's
rules side by side and noticed the Guest block rule's source didn't match its
interface. It was most likely copied from the IoT rules and never updated.

## Impact
Guest devices were only being blocked by the access point's built-in guest
isolation. If that setting were ever turned off, guests could have reached internal
networks, including management interfaces and the NAS.

## Scoring Notes
- **Attack Vector: Adjacent.** The attacker must be connected to the guest Wi-Fi,
  not anywhere on the internet.
- **Attack Complexity: Low / Privileges: None / User Interaction: None.** A guest
  only needs to send traffic toward an internal address; no account, special
  conditions, or victim action
