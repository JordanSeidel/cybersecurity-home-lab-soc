# Cybersecurity Home Lab (SOC)
>[!NOTE]
>**Truth in advertising (TL;DR):** This is written in plain language as much as possible, because I'm documenting what I learn as I learn it. Some sections build on each other, so feel free to skip around. If you're new, I hope it helps you start your own lab. If you're experienced, I'd love your feedback, and I'm happy to talk shop. 
>
>**Methodology:** Like intelligence reporting, nothing here goes unsourced: every claim is backed by my own testing or a cited reference, then explained in plain English.
## About 

I am transitioning into cybersecurity after 9 years in military intelligence. My journey into building technical skills started with putting together my own computer. From there, I went down the rabbit hole: learning foundational technical skills, repeating them hands-on, securing my home network, and building a repeatable lab.

My time in intelligence taught me that it's not *if*, but *when*. You can only win if you understand what you have, what you need to protect, who would try to impact it and how, how to counter them, and how to monitor it all in real time. This lab is where I put that mindset into practice.

## What's Here
- Network design: physical and logical topology, VLAN segmentation, firewall policy
- A SOC built around Splunk SIEM (in progress)
- A contained cyber range for attack-and-detect practice (in progress)
- Findings and fixes from assessing my own network

## Explore the Repo
- [Findings](findings/README.md): issues I found in my own network, how I rate them,
  and how I fixed them
- [Definitions](definitions/Readme.md): the terms I've had to learn, in plain English

## Physical Topology
Internet traffic enters through a Spectrum modem to a Protectli appliance running
OPNsense, which acts as both router and firewall. A managed Omada switch connects
the access point and Proxmox host over trunk ports carrying multiple VLANs, plus
the NAS and an unmanaged loft switch for my desktop.

![Physical Topology](diagrams/Physical-Topology.png)

## Logical Topology
The network is split into seven VLANs by trust level, from Management and Trusted
down to IoT and Guest. Every zone uses OPNsense as its gateway, so all traffic
between zones is forced through the firewall. The SOC (VLAN 70, planned) will be separated from
the CyberLab range (VLAN 60) so a compromised lab machine can only send logs to the log receiver, not log in to or administer Splunk. 

![Logical Topology](diagrams/Logical-Topology.png)

## Inter-VLAN Access Matrix
This matrix documents my firewall policy: which zones can start connections to
which. The default is deny. Every zone can reach the internet, but only my admin
PC can reach Management and the SIEM, and logs flow one way into the SOC. I
verified these rules by testing from each zone and reviewing the firewall logs.

![Access Matrix](diagrams/VLAN-Traffic-Matrix.png)

## Cyber Lab Topology
A zoomed-in view of the Proxmox host. DC01 runs Active Directory for the lab
domain, with Windows clients joining it as simulated employees. Kali will act as the attacker, and lab logs will be forwarded to Splunk so I can practice detecting the attacks I run. 
Dashed elements are planned and in progress.

![Cyber Lab Topology](diagrams/Cyber-Lab-Topology.png)

## Build Journey

### Phase 1: Research
I knew I needed a way to build hands-on skills, so I researched what people do for
home labs. I wanted to get hands-on with a switch, a firewall, and storage, and take
control of my network instead of relying on my ISP's equipment. I also wanted to
turn my old PC into a server for experiments.

### Phase 2: Build
I bought a 12U wall-mount rack, a managed switch, a Protectli firewall, an access
point, and a NAS. I installed OPNsense on the firewall, then researched and built
out VLANs to segment my network as I went. I installed the access point, finished
the core setup, and turned my old PC into a Proxmox server with two VMs: Windows
Server for Active Directory and Ubuntu for Splunk. *(The NAS is online and
accessible, but not configured yet.)*

### Phase 3: Document & Verify
I documented the build: physical and logical topology, firewall policy, and the
cyber lab. Verifying the documentation against my actual configs turned up my
[first finding](findings/001-guest-firewall-rule.md).

### What's Next
- [ ] **Finish the Splunk build-out:** get firewall and lab logs flowing in and
      searchable. It's been a while since I touched it, so this starts with
      re-learning what I set up.
- [ ] **Build out the full lab environment:** VLAN 70 (SOC), PC01, PC02, and Kali.
- [ ] **Vulnerability scanning:** Scan my own network the way an assessor would.
    - **Nmap:** Discover every device on each VLAN, see what ports and services
      are open, and compare it against my documentation.
    - **Nessus Essentials:** Run credentialed vulnerability scans, starting with
      the Management VLAN *(installed, not yet configured)*.
    - **Write it up:** Turn real results into findings, scored with CVSS and
      prioritized using CISA KEV and EPSS.
- [ ] **Establish a continuous monitoring plan** using controls in three directions,
      adapted from the NIST RMF [[R-08]](references/README.md#r-08-nist-rmf):
    - **Forward (planning):** Before building something new, pick the controls it
      needs to meet, design to them, then build and verify. *(First up: VLAN 70 SOC.)*
    - **Backward (gap analysis):** Assess what's already built against CIS Controls
      IG1 to see what's met, partial, or missing.
    - **Ongoing (monitoring):** Keep checking that controls still work over time:
      Splunk alerts, re-scans, and re-verifying diagrams after changes.
- [ ] **Configure the NAS**
