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
- A SOC built around Splunk SIEM
- A contained cyber range for attack-and-detect practice
- Findings and fixes from assessing my own network

## Physical Topology
Internet traffic enters through a Spectrum modem to a Protectli appliance running
OPNsense, which acts as both router and firewall. A managed Omada switch connects
the access point and Proxmox host over trunk ports carrying multiple VLANs, plus
the NAS and an unmanaged loft switch for my desktop.

![Physical Topology](diagrams/Physical-Topology.png)

## Logical Topology
The network is split into seven VLANs by trust level, from Management and Trusted
down to IoT and Guest. Every zone uses OPNsense as its gateway, so all traffic
between zones is forced through the firewall. The SOC (VLAN 70) is separated from
the CyberLab range (VLAN 60) so a compromise in the lab can't reach the logs.

![Logical Topology](diagrams/Logical-Topology.png)

## Inter-VLAN Access Matrix
This matrix documents my firewall policy: which zones can start connections to
which. The default is deny. Every zone can reach the internet, but only my admin
PC can reach Management and the SIEM, and logs flow one way into the SOC. I
verified these rules by testing from each zone and reviewing the firewall logs.

![Access Matrix](diagrams/VLAN-Traffic-Matrix.png)

## Cyber Lab Topology
A zoomed-in view of the Proxmox host. DC01 runs Active Directory for the lab
domain, with Windows clients joining it as simulated employees. Kali acts as the
attacker, and logs from the lab are forwarded to Splunk so I can practice
detecting the attacks I run. Dashed elements are planned and in progress.

![Cyber Lab Topology](diagrams/Cyber-Lab-Topology.png)
