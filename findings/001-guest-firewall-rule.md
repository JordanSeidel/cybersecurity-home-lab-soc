# Finding 001: Guest VLAN Firewall Rule Had the Wrong Source

| | |
|---|---|
| **Date found** | Nov 4, 2026 |
| **Severity** | Medium |
| **CVSS 3.1** | 4.7 · `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:C/C:L/I:N/A:N` |
| **CVSS 4.0 (CVSS-B)** | 5.3 · `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:N/SC:L/SI:N/SA:N` |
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
Scored on the direct impact of this misconfiguration alone; password guessing or
chained attacks are not assumed.
- **Attack Vector: Adjacent.** The attacker must be connected to the guest Wi-Fi,
  not anywhere on the internet.
- **Attack Complexity: Low / User Interaction: None.** A guest only needs to send
  traffic toward an internal address; no special conditions or victim action
  required.
- **Privileges Required: None.** Guests never authenticate to the firewall. The
  guest Wi-Fi password provides network access, which is captured by Attack Vector:
  Adjacent.
- **Where the impact lands.** The flaw is in the firewall, but the main impact
  falls on the systems it protects (v3.1 **Scope: Changed**; v4.0 **Subsequent
  System** impact). The firewall's own integrity is affected, since it failed to
  enforce its policy (v4.0 **VI: Low**).
- **Confidentiality: Low.** The path let guests discover internal devices and
  services. **Integrity: None.** All reachable services I'm aware of require a
  login. **Availability: None.** Nothing would be taken down.
- **Base score only.** This finding is fixed, so the base score records how serious
  the issue was. See [how findings are rated](README.md#how-findings-are-rated).
- To be revisited with Nmap results of what was actually reachable.

## Fix
Changed the rule's source from `IoT net` to `Guest net` and applied the change.

## Verification
1. Watched OPNsense's live firewall log, filtered to the Guest subnet.
2. Confirmed internet traffic from a guest device was logged as allowed, while
   attempts to reach internal networks never appeared. The access point was
   dropping them first.
3. Temporarily disabled the access point's guest isolation and repeated the test.
   The corrected firewall rule logged and blocked the attempts.
4. Re-enabled guest isolation.

## Lessons Learned
- Copied rules are a common source of misconfiguration. Review every field.
- Defense in depth worked: one layer was quietly broken, and another covered it.
- Logs are what proved which layer was actually doing the blocking.

## References
- [[R-01]](../references/README.md#r-01-cvss) CVSS v3.1 and v4.0 (FIRST)
