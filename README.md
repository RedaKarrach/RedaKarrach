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

Walkthroughs: [loot](https://redakarrach.github.io/loot/) · [keyleak](https://redakarrach.github.io/keyleak/)

## Labs and projects

**[SkyLoop](https://github.com/RedaKarrach/skyloop)** · *in progress* · a purple-team project on AWS with a teammate. We deploy our own SaaS app, [PacketNest](https://github.com/RedaKarrach/packetnest), attack it, and detect and respond with Wazuh and automated playbooks. On top sits an AI layer: three agents triage and correlate each alert and draft the case (advisory only, people and rule-based automation take every real action), and an orchestrator replays an allowlist of our own attack techniques against our own account.

**redbench** · an AI red-team test bench for LLMs, built with a teammate. It runs prompt-injection and jailbreak attacks against local models (llama3.2:3b and qwen2.5:7b on Ollama) and compares an undefended baseline, a prompt-only defense and a layered defense, with a per-layer ablation, adaptive attacks and a dashboard to review each case.

**[Distributed SOC lab](https://github.com/RedaKarrach/distributed-soc-lab)** · Wazuh, Shuffle, Cortex and TheHive across two machines. An Atomic Red Team cron persistence test goes all the way from the endpoint to a classified TheHive case without anyone touching it.

**[ReconTool](https://github.com/RedaKarrach/NetworkReconnaissanceTool)** · real-time network intrusion detection. Python agents catch port sweeps, SYN floods and ARP spoofing, with a live React dashboard and ATT&CK mapping.

**[URLPhishingDetector](https://github.com/RedaKarrach/URLPhishingDetector)** · explainable phishing URL and `.eml` triage: a decision tree plus analyst rules for typosquatting, homoglyphs and brand abuse, fully offline.

**[ChainShop Nexus](https://github.com/RedaKarrach/chainshop-nexus)** · Solidity escrow contracts with Hardhat tests, an Express API and a Next.js front end.

Also: a web penetration test with documented SQLi and XSS findings, and the SOC team of **Exercice KASBAH** (EMSI × CyberSup), a three-day ransomware crisis simulation.

<p align="center">
  <img src="assets/attack-coverage.svg" width="100%" alt="MITRE ATT&CK coverage of my detections: 18 techniques. detforge Sigma rules cover T1059.001, T1569.002, T1053.005, T1547.001, T1548.002, T1070.001, T1218.010, T1003.001, T1069.002, T1087.002, T1021.002 and T1490. The SOC lab validated T1053.003, T1543.002 and T1003. ReconTool detects T1046, T1557 and T1498.">
</p>

## Experience

**Application security intern** · built a deliberately vulnerable Django REST application, then broke it and fixed it. Reproduced SQL injection, XSS and broken access control in Burp Suite with proofs of concept, and shipped the fixes: parameterised queries, RBAC, output escaping and a Content Security Policy. Also CVE monitoring on Django and first steps in DevSecOps.

## Stack

**Offense** · Burp Suite, Nmap, Hydra, Kali Linux, OWASP Top 10, bug bounty on YesWeHack<br>
**Cloud** · AWS (IAM, CloudTrail), Oracle Cloud, Docker, GitHub Actions<br>
**AI security** · LLM red teaming (prompt injection, jailbreaks), Ollama, multi-agent alert triage with the Claude API<br>
**Defense** · Wazuh, Shuffle, TheHive, Cortex, Sigma, MITRE ATT&CK, Atomic Red Team, Wireshark, Zabbix<br>
**Code** · Python, Django, TypeScript, JavaScript, React, Next.js, Node, C, C++, Java, Solidity<br>
**Network** · TCP/IP, GNS3, Linux<br>
**Studying now** · digital forensics, cloud security, GRC (ISO 27001, NIST CSF), cryptanalysis

<sub>Every offensive tool in these repositories is built and used in isolated lab networks only.</sub>
