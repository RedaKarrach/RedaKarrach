<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Mohamed Reda Karrach. Detection engineering, cloud security, pentesting. A terminal on the left: whoami prints reda; I build open-source tools; what I do: pentest web apps and cloud setups, write and test detection rules, automate incident response. On the right a dotted globe with arcs from Casablanca to cities around the world.">
</p>

<p align="center">
  <a href="https://redakarrach.github.io"><img src="https://img.shields.io/badge/portfolio-redakarrach.github.io-4a1a23?style=flat-square&labelColor=2a0f14&logo=githubpages&logoColor=d8bb8b" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/reda-karrach-a2a52730b"><img src="https://img.shields.io/badge/linkedin-Reda%20Karrach-4a1a23?style=flat-square&labelColor=2a0f14&logo=linkedin&logoColor=d8bb8b" alt="LinkedIn"></a>
  <a href="mailto:redanb136@gmail.com"><img src="https://img.shields.io/badge/email-redanb136%40gmail.com-4a1a23?style=flat-square&labelColor=2a0f14&logo=gmail&logoColor=d8bb8b" alt="Email"></a>
</p>

<p align="center">
  <img src="assets/terminal.svg" width="100%" alt="Terminal session on a loop: a neofetch-style profile, a replay of the SOC lab chain where an Atomic Red Team cron persistence test (T1053.003) raises a Wazuh alert, fires a Shuffle playbook and opens TheHive case #3, a loot scan of a planted demo home folder graded F, and contact details.">
</p>

I'm a 5th-year cybersecurity and network engineering student at EMSI Casablanca. I came to security from web development, so I learn an attack by building something around it: a tool that finds the exposure, a rule that catches it, or a lab that proves the whole chain works.

I'm looking for a **4 to 6 month PFE internship from early 2027** in penetration testing, cloud security or DevSecOps, in Casablanca or remote.

## Tools

Small command-line tools. Each one answers a single question, is read-only unless told otherwise, and ships with tests and a walkthrough.

<p align="center">
  <a href="https://github.com/RedaKarrach/loot"><img src="assets/card-loot.svg" width="32%" alt="loot: what would an infostealer take from your laptop? Graded, masked, one fix per finding."></a>
  <a href="https://github.com/RedaKarrach/keyleak"><img src="assets/card-keyleak.svg" width="32%" alt="keyleak: leaked AWS key incident response from CloudTrail, including every user and key the attacker created."></a>
  <a href="https://github.com/RedaKarrach/detforge"><img src="assets/card-detforge.svg" width="32%" alt="detforge: Sigma rules tested on true-positive, near-miss and baseline events in CI, converted to Splunk and Elastic."></a>
</p>

**Cloud incident response**

| Tool | The question it answers | Built with | Try it |
|---|---|---|---|
| **[keyleak](https://github.com/RedaKarrach/keyleak)** | My AWS key leaked on GitHub: what did the attacker do, and what is still running and billing? Follows every user and key the attacker created. | Python, AWS CloudTrail | [walkthrough](https://redakarrach.github.io/keyleak/) |
| **[TrailHound](https://github.com/RedaKarrach/trailhound)** | From one leaked key ID to the full blast radius: timeline, attack graph, ATT&CK-mapped findings and a revoke list, in one HTML report (plus STIX 2.1). | Python, DuckDB, Sigma, boto3 | [live demo](https://redakarrach.github.io/trailhound/)<br><a href="https://github.com/marketplace/actions/trailhound-cloudtrail-investigation"><img src="https://img.shields.io/badge/marketplace-GitHub%20Action-4a1a23?style=flat-square&labelColor=2a0f14&logo=githubactions&logoColor=d8bb8b" alt="TrailHound on the GitHub Marketplace"></a> |

**Detection engineering**

| Tool | The question it answers | Built with | Try it |
|---|---|---|---|
| **[DetForge](https://github.com/RedaKarrach/detforge)** | Does my Sigma rule still fire on its attack, and did my last edit make it match benign traffic? Unit tests and CI for detection rules, converted to Splunk and Elastic. | Python, pySigma, SQLite, GitHub Actions | [rule lab](https://redakarrach.github.io/detforge/)<br><a href="https://github.com/marketplace/actions/detforge-sigma-rule-tests"><img src="https://img.shields.io/badge/marketplace-GitHub%20Action-4a1a23?style=flat-square&labelColor=2a0f14&logo=githubactions&logoColor=d8bb8b" alt="DetForge on the GitHub Marketplace"></a> |

**AI agent security**

| Tool | The question it answers | Built with | Try it |
|---|---|---|---|
| **[mcpot](https://github.com/RedaKarrach/mcpot)** | Who is attacking MCP servers, and are mine vulnerable to the same thing? A honeypot whose catches become reviewed rules, and an auditor that runs them on your servers and client configs (SARIF for CI). | Python, MCP, MITRE ATLAS | [walkthrough](https://redakarrach.github.io/mcpot/)<br><a href="https://github.com/marketplace/actions/mcpot-mcp-config-audit"><img src="https://img.shields.io/badge/marketplace-GitHub%20Action-4a1a23?style=flat-square&labelColor=2a0f14&logo=githubactions&logoColor=d8bb8b" alt="mcpot on the GitHub Marketplace"></a> |
| **[taintline](https://github.com/RedaKarrach/taintline)** | My AI agent read a page that was lying to it: what did it do, and what secrets left? Taint tracking over agent traces, plus a runtime guard that blocks the call. | Python | [walkthrough](https://redakarrach.github.io/taintline/)<br><a href="https://github.com/marketplace/actions/taintline-ai-agent-trace-audit"><img src="https://img.shields.io/badge/marketplace-GitHub%20Action-4a1a23?style=flat-square&labelColor=2a0f14&logo=githubactions&logoColor=d8bb8b" alt="taintline on the GitHub Marketplace"></a> |

**Endpoint and recon**

| Tool | The question it answers | Built with | Try it |
|---|---|---|---|
| **[loot](https://github.com/RedaKarrach/loot)** | What would an infostealer take from my laptop? Checks the same places a stealer does, grades the result, one fix per finding. | Python | [walkthrough](https://redakarrach.github.io/loot/) |
| **[footprint](https://github.com/RedaKarrach/footprint)** | What can a stranger find out from a name, a phone number, a domain or a company? Passive OSINT on one screen, with sources and confidence. | Python | [walkthrough](https://redakarrach.github.io/footprint/) |

## Projects and labs

**AI security**

| Project | What it is | Built with |
|---|---|---|
| **[RedBench](https://github.com/RedaKarrach/redbench)** | Can your chatbot be talked into paying an invoice? 56 prompt-injection, data-leak and excessive-agency attacks against a fake banking assistant on local models, with and without layered defenses, a per-layer ablation and adaptive attacks. Built with a teammate. [Walkthrough](https://redakarrach.github.io/redbench/) | Python, Ollama, Streamlit, OWASP LLM Top 10 |
| **[soc-llm-bench](https://github.com/RedaKarrach/soc-llm-bench)** | Which small open LLM can a SOC host itself, and for which job? Benchmarks alert triage, ATT&CK mapping, IOC extraction and CVE hallucination, then recommends the smallest model that passes the SOC's policy. | Python, Hugging Face, Ollama |

**SOC and detection**

| Project | What it is | Built with |
|---|---|---|
| **[Distributed SOC lab](https://github.com/RedaKarrach/distributed-soc-lab)** | A two-host SOC where an Atomic Red Team cron persistence test goes from the endpoint to a classified TheHive case without anyone touching it. | Wazuh, Shuffle, TheHive, Cortex, Atomic Red Team |
| **[ReconTool](https://github.com/RedaKarrach/NetworkReconnaissanceTool)** | Real-time network intrusion detection: Scapy agents catch port sweeps, SYN floods and ARP spoofing, mapped to ATT&CK and streamed to a live dashboard. | Python, Scapy, Django Channels, React |
| **[URLPhishingDetector](https://github.com/RedaKarrach/URLPhishingDetector)** | Explainable phishing URL and `.eml` triage: a decision tree trained on 88,647 URLs plus analyst rules for typosquatting, homoglyphs and brand abuse. [Live demo](https://redakarrach.github.io/URLPhishingDetector/) | Python, scikit-learn |
| **[flowmap](https://github.com/RedaKarrach/AI-For-Packet-Classification)** | Sorts network connections without being told which are attacks (PCA + K-Means on UNSW-NB15), then shows honestly where that breaks: 89% sorted right, but 3 real alerts out of 100 on a realistic network. [Live demo](https://redakarrach.github.io/AI-For-Packet-Classification/) | Python, scikit-learn |

**Cloud purple team** · *in progress*

| Project | What it is | Built with |
|---|---|---|
| **[SkyLoop](https://github.com/RedaKarrach/skyloop)** | Purple-team project on AWS with a teammate: we deploy our own SaaS, attack it, and detect and respond with Wazuh and playbooks. Three AI agents triage and correlate each alert (advisory only), and an orchestrator replays an allowlist of our own techniques. | AWS, Wazuh, Claude API |
| **[PacketNest](https://github.com/RedaKarrach/packetnest)** | The target app for SkyLoop: a small multi-tenant SaaS for PCAP analysis, with per-organisation isolation, deployed on AWS. | Django, Scapy, AWS, Docker |

Also: a web penetration test with documented SQLi and XSS findings, and the SOC team of **Exercice KASBAH** (EMSI × CyberSup), a three-day ransomware crisis simulation.

<p align="center">
  <img src="assets/attack-coverage.svg" width="100%" alt="MITRE ATT&CK coverage of my detections: 18 techniques. detforge Sigma rules cover T1059.001, T1569.002, T1053.005, T1547.001, T1548.002, T1070.001, T1218.010, T1003.001, T1069.002, T1087.002, T1021.002 and T1490. The SOC lab validated T1053.003, T1543.002 and T1003. ReconTool detects T1046, T1557 and T1498.">
</p>

## Experience

**Application security intern** · built a deliberately vulnerable Django REST application, then broke it and fixed it. Reproduced SQL injection, XSS and broken access control in Burp Suite with proofs of concept, and shipped the fixes: parameterised queries, RBAC, output escaping and a Content Security Policy. Also CVE monitoring on Django and first steps in DevSecOps.

## Stack

**Offense** · Burp Suite, Nmap, Hydra, Kali Linux, OWASP Top 10, bug bounty on YesWeHack<br>
**Cloud** · AWS (IAM, CloudTrail), Oracle Cloud, Docker, GitHub Actions<br>
**AI security** · LLM red teaming (prompt injection, jailbreaks), MCP security, Ollama, multi-agent alert triage with the Claude API<br>
**Defense** · Wazuh, Shuffle, TheHive, Cortex, Sigma, MITRE ATT&CK, Atomic Red Team, Wireshark, Zabbix<br>
**Code** · Python, Django, TypeScript, JavaScript, React, Next.js, Node, C, C++, Java, Solidity<br>
**Network** · TCP/IP, GNS3, Linux<br>
**Studying now** · digital forensics, cloud security, GRC (ISO 27001, NIST CSF), cryptanalysis

<sub>Every offensive tool in these repositories is built and used in isolated lab networks only.</sub>
