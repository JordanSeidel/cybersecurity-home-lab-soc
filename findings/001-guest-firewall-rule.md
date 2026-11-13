# Finding 001: Guest VLAN Firewall Rule Had the Wrong Source

**Date found:** Nov 4, 2026
&emsp;&emsp;&emsp;**Severity:** Medium
&emsp;&emsp;&emsp;**Status:** Fixed and verified

## Summary
The firewall rule meant to block the Guest VLAN from reaching internal networks
had its source set to the IoT network instead of the Guest network. Because the
rule never matched Guest traffic, the firewall was not enforcing guest isolation.

## How I found it
While documenting my firewall policy into an access matrix, I reviewed every
VLAN's rules side by side and noticed the Guest block rule's source didn't match
its interface. It was likely copied from the IoT rules and not updated.

## Impact
Guest devices were only being blocked by the access point's built-in guest
isolation. If that setting were ever turned off, guests could have reached
internal networks, including management interfaces and the NAS.

## Fix
Changed the rule's source from `IoT net` to `Guest net` and applied the change.

## Verification
1. Watched OPNsense's live firewall log, filtered to the Guest subnet.
2. Confirmed normal internet traffic from a guest device was logged as allowed.
3. Temporarily disabled the AP's guest isolation and attempted to reach internal
   networks. The corrected firewall rule logged and blocked the attempts.
4. Re-enabled AP guest isolation.

## Lessons learned
- Copied rules are a common source of misconfiguration; review every field.
- Defense in depth worked: one layer was quietly broken, and another covered it.
- Logs are what proved which layer was actually doing the blocking.
