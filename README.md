<div align="center">

# Incident Report Analysis: Applying the NIST CSF

**A structured incident report applying the NIST Cybersecurity Framework to a denial of service attack, completed as part of the Google Cybersecurity Professional Certificate**

![NIST CSF](https://img.shields.io/badge/Framework-NIST_CSF-A22846?style=for-the-badge&logo=springsecurity&logoColor=white)
![DoS](https://img.shields.io/badge/Incident-ICMP_Flood_DoS-E34F26?style=for-the-badge&logo=protondb&logoColor=white)
![Firewall](https://img.shields.io/badge/Control-Firewall_Hardening-1E90FF?style=for-the-badge&logo=pfsense&logoColor=white)
![IDS/IPS](https://img.shields.io/badge/Control-IDS%2FIPS-6A5ACD?style=for-the-badge&logo=snort&logoColor=white)
![Google](https://img.shields.io/badge/Google-Cybersecurity_Certificate-34A853?style=for-the-badge&logo=google&logoColor=white)

---

</div>

## The Scenario

I took on the role of a cybersecurity analyst at a multimedia company providing web design, graphic design and social media marketing services to small businesses. The organisation experienced a **denial of service (DoS) attack** that took the internal network offline for **two hours**:

- Network services suddenly stopped responding under an incoming **flood of ICMP packets**, blocking all normal internal traffic from reaching network resources
- The incident management team contained the attack by **blocking incoming ICMP packets**, taking **non critical services offline**, and **restoring critical services first**
- Investigation found the attacker pushed the ICMP flood through an **unconfigured firewall**, which had no rate limiting or filtering in place

## Controls Implemented

To address the event, the network security team implemented:

| Control | Purpose |
|---|---|
| **Firewall rate limiting rule** | Limits the rate of incoming ICMP packets so a flood cannot exhaust the network |
| **Source IP address verification** | Checks incoming ICMP packets for spoofed IP addresses at the firewall |
| **Network monitoring software** | Detects abnormal traffic patterns and alerts on suspicious spikes |
| **IDS/IPS system** | Filters out ICMP traffic based on suspicious characteristics automatically |

---

## Applying the Five NIST CSF Functions

| Function | How it was applied |
|---|---|
| **Identify** | Audited the network, affected systems and perimeter devices; confirmed the root cause was an unconfigured firewall and classified the attack as an ICMP flood DoS targeting availability, with the internal network and all dependent services impacted |
| **Protect** | Hardened the firewall with the rate limiting rule and source IP verification, deployed the IDS/IPS, and scheduled regular firewall configuration reviews with staff training on secure configuration standards |
| **Detect** | Deployed network monitoring software for abnormal traffic patterns, continuous IDS/IPS packet inspection for non trusted external ICMP traffic, firewall logging with traffic baselining, and user account activity tracking |
| **Respond** | Defined a future response plan: isolate affected systems, block offending traffic at the perimeter, shed non critical services to preserve capacity, report to management, meet notification obligations and run post incident analysis |
| **Recover** | Established a staged recovery order: keep attack traffic blocked while congestion clears, bring critical services back first, restore non critical services last once monitoring confirms stability |

---

## Key Takeaway

A single overlooked control — one unconfigured firewall — was enough to take the entire internal network offline for two hours. Availability attacks do not require sophisticated intrusion, only an unguarded entry point, which is why perimeter configuration reviews are now a standing item in the security programme.

---

## Skills Demonstrated

![Skill](https://img.shields.io/badge/NIST_CSF_Application-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Incident_Analysis-informational?style=flat-square)
![Skill](https://img.shields.io/badge/DoS_%2F_ICMP_Flood_Knowledge-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Firewall_%26_IDS%2FIPS_Controls-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Response_%26_Recovery_Planning-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Security_Reporting-informational?style=flat-square)

---

## Full Report

The complete incident report analysis is in this repository: [`Incident_Report_Analysis_NIST_CSF.docx`](./Incident_Report_Analysis_NIST_CSF.docx)

---

<div align="center">

Made with the NIST CSF, an ICMP flood and one very unconfigured firewall

</div>

---

<div align="center">

Part of my portfolio: **[ugartificalg8djpg.github.io](https://ugartificalg8djpg.github.io/)**

</div>
