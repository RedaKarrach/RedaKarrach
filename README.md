<picture>
  <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/RedaKarrach/RedaKarrach/main/assets/hero-phone.svg">
  <img src="assets/hero.svg" width="100%" alt="Mohamed Reda Karrach. Cloud security, pentest, detection. I build open-source security tools across offense, cloud and detection, and prove them in my own lab. Beside it, four stacked layers with my tools on each. Offense: loot, footprint, redbounty. Cloud: SkyLoop, keyleak, TrailHound. AI security: RedBench, mcpot, taintline. Detection: detforge, the SOC lab, ReconTool.">
</picture>

<p align="center">
  <a href="https://redakarrach.github.io/en/"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://redakarrach.github.io/cv/Karrach_CV.pdf"><b>CV (PDF)</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/reda-karrach-a2a52730b"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:redanb136@gmail.com"><b>redanb136@gmail.com</b></a>
</p>

I'm a 5th-year cybersecurity engineering student at EMSI Casablanca. I came to security from web development, so I learn an attack by building something around it: a tool that finds the exposure, a rule that catches it, or a lab that proves the whole chain works.

**Next:** Cloud SecOps intern (final-year project) at Chari, Casablanca, from 1 February 2027.

## What you can check

- **Oracle Cloud Infrastructure 2026 Certified Security Professional.** [Verify the certificate](https://catalog-education.oracle.com/ords/certview/sharebadge_m?id=8D86367A9B5D8DE228E6568C5729C84EE4A912F7A26AD05D12FCCDF4EDC096AE).
- **Four of my tools are published as actions on the GitHub Marketplace:** [TrailHound](https://github.com/marketplace/actions/trailhound-cloudtrail-investigation), [detforge](https://github.com/marketplace/actions/detforge-sigma-rule-tests), [mcpot](https://github.com/marketplace/actions/mcpot-mcp-config-audit) and [taintline](https://github.com/marketplace/actions/taintline-ai-agent-trace-audit).
- **29 MITRE ATT&CK techniques detected across my projects:** 13 validated in the lab, 12 tested in CI, 4 on sample events only. The [matrix](#what-my-detections-cover) is below, and every cell leads to its evidence on the portfolio.
- **TrailHound:** 119 tests and 98% line coverage, at the last local run recorded in its README.

## Selected work

Four projects, filed like cases: the attack on one side, what I built on the other. Each picture opens the full case file, with the evidence and the limits.

<a href="https://redakarrach.github.io/en/work/skyloop/">
  <picture>
    <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/RedaKarrach/RedaKarrach/main/assets/case-skyloop-phone.svg">
    <img src="assets/case-skyloop.svg" width="100%" alt="SkyLoop. Cloud purple team on AWS, team of two. Attack: my teammate, by hand, from Kali: a pentest of the web app and a leaked IAM key scenario. Defense: me: the app, the AWS infrastructure in Terraform, the Wazuh SOC, the detection, the automatic response and two advisory AI agents. Built with AWS, Terraform, Wazuh, EventBridge, Lambda and the Claude API.">
  </picture>
</a>

[Case file](https://redakarrach.github.io/en/work/skyloop/) · [skyloop](https://github.com/RedaKarrach/skyloop) · [packetnest](https://github.com/RedaKarrach/packetnest), the target app

<a href="https://redakarrach.github.io/en/work/keyleak-trailhound/">
  <picture>
    <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/RedaKarrach/RedaKarrach/main/assets/case-keyleak-trailhound-phone.svg">
    <img src="assets/case-keyleak-trailhound.svg" width="100%" alt="keyleak and TrailHound. Response to a leaked AWS key, in two tools. The attacker: with a working key, they make themselves another one: a new user, a second key, an assumed role. Deleting the leaked key is not enough. The two tools: keyleak follows every identity created and switches the key off. TrailHound flags the activity with 36 rules mapped to ATT&CK and lists everything to revoke. Built with Python, AWS CloudTrail, DuckDB, Sigma and GitHub Actions.">
  </picture>
</a>

[Case file](https://redakarrach.github.io/en/work/keyleak-trailhound/) · [keyleak](https://github.com/RedaKarrach/keyleak) ([walkthrough](https://redakarrach.github.io/keyleak/)) · [trailhound](https://github.com/RedaKarrach/trailhound) ([live demo](https://redakarrach.github.io/trailhound/))

<a href="https://redakarrach.github.io/en/work/redbench/">
  <picture>
    <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/RedaKarrach/RedaKarrach/main/assets/case-redbench-phone.svg">
    <img src="assets/case-redbench.svg" width="100%" alt="RedBench. Prompt-injection test bench for LLM apps, built with a teammate. Attacks: direct injection, injection hidden in a document, data leaks and unauthorised tool calls, against a fictional banking assistant on a local model. Defenses: five layers: hardened prompt, marking of third-party text, input filter, document filter, output guard. Result, with its limits: on llama3.2:3b, attack success falls from 53.3% to 0% with every defense. A bypass set still gets 12.5% through, and 1 of 8 legitimate requests is wrongly refused. Built with Python, Ollama, Streamlit and the OWASP LLM Top 10.">
  </picture>
</a>

[Case file](https://redakarrach.github.io/en/work/redbench/) · [redbench](https://github.com/RedaKarrach/redbench) ([walkthrough](https://redakarrach.github.io/redbench/))

<a href="https://redakarrach.github.io/en/work/mcpot/">
  <picture>
    <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/RedaKarrach/RedaKarrach/main/assets/case-mcpot-phone.svg">
    <img src="assets/case-mcpot.svg" width="100%" alt="mcpot. MCP honeypot and MCP server audit. The trap: a fake MCP server and a fake portal. Each visitor is labelled scanner, AI agent, MCP client or human, and each request is mapped to MITRE ATLAS and ATT&CK. The audit: the same rules check your MCP servers and client configs: plaintext secrets, unpinned packages, plain HTTP, whole-disk access. Built with Python, MCP, MITRE ATLAS and GitHub Actions.">
  </picture>
</a>

[Case file](https://redakarrach.github.io/en/work/mcpot/) · [mcpot](https://github.com/RedaKarrach/mcpot) ([walkthrough](https://redakarrach.github.io/mcpot/))

## A leaked AWS key in my lab, step by step

SkyLoop again, this time as a terminal replay: my teammate attacks from Kali, the detection and the automatic response are mine.

<a href="https://redakarrach.github.io/en/work/skyloop/">
  <picture>
    <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/RedaKarrach/RedaKarrach/main/assets/replay-phone.svg">
    <img src="assets/replay.svg" width="100%" alt="The intruder's terminal on Kali, and what the defense did. 1. A leaked cloud key is used for the first time: aws sts get-caller-identity. The key is on a watch list: alert, Wazuh rule 100116, level 10, on CloudTrail, ATT&CK T1078.004. 2. Looks around: aws s3 ls, then the IAM users and roles, then the EC2 instances. A burst of discovery calls: alert, ATT&CK T1580 and T1087.004. 3. Tries to get more rights, a privilege escalation attempt on IAM. Critical alert, ATT&CK T1548. 4. Uses the key again, with the automatic response switched on. EventBridge sees the call and a Lambda sets every key of that user to Inactive. 5. Next call: aws --profile pentest sts get-caller-identity is refused with InvalidClientTokenId. Two advisory AI agents link the alerts into one report for the analyst.">
  </picture>
</a>

The automatic response was switched off during the attack rounds so we could observe (steps 1 to 3), then switched on for a separate response round (steps 4 and 5). Account, user and key identifiers are masked. The same replay is on my [portfolio](https://redakarrach.github.io/en/), with the captures.

## Everything else

The rest of my public work, by area. The tools are small and answer one question each; the labs can be run again from their README.

**AI security**

| Project | What it does |
|---|---|
| <a href="https://github.com/RedaKarrach/taintline"><img src="assets/projects/taintline.svg" width="52" alt=""></a><br>**[taintline](https://github.com/RedaKarrach/taintline)** | My AI agent read a page that was lying to it: what did it do, and which secrets left? Taint tracking over agent traces, plus a runtime guard that blocks the call. [Walkthrough](https://redakarrach.github.io/taintline/)<br><i><img src="assets/marks/python.svg" height="28" align="absmiddle" alt="">&nbsp;Python</i> |
| <a href="https://github.com/RedaKarrach/triagebot"><img src="assets/projects/triagebot.svg" width="52" alt=""></a><br>**[triagebot](https://github.com/RedaKarrach/triagebot)** | A SOC triage assistant built from three ML models and an LLM, attacked with harmless canary prompt injections and hardened with eight defense layers, each measured on its own. On its mock LLM backend, delivered canaries go from 18 of 18 to 0 of 18.<br><i><img src="assets/marks/python.svg" height="28" align="absmiddle" alt="">&nbsp;Python, scikit-learn, PyTorch</i> |
| <a href="https://github.com/RedaKarrach/promptwall"><img src="assets/projects/promptwall.svg" width="52" alt=""></a><br>**[promptwall](https://github.com/RedaKarrach/promptwall)** | Attacks an LLM e-mail agent with prompt injection, hardens it one layer at a time and measures the attack success rate after each layer. Then trains an LLM firewall and attacks that too. [Demo](https://redakarrach.github.io/promptwall/)<br><i><img src="assets/marks/python.svg" height="28" align="absmiddle" alt="">&nbsp;Python, scikit-learn</i> |
| <a href="https://github.com/RedaKarrach/soc-llm-bench"><img src="assets/projects/soc-llm-bench.svg" width="52" alt=""></a><br>**[soc&#8209;llm&#8209;bench](https://github.com/RedaKarrach/soc-llm-bench)** | Which small open LLM can a SOC host itself, and for which job? Benchmarks alert triage, ATT&CK mapping, IOC extraction and CVE hallucination.<br><i><img src="assets/marks/python.svg" height="28" align="absmiddle" alt="">&nbsp;Python, <img src="assets/marks/huggingface.svg" height="28" align="absmiddle" alt="">&nbsp;Hugging Face, Ollama</i> |

**Detection and SOC**

| Project | What it does |
|---|---|
| <a href="https://github.com/RedaKarrach/detforge"><img src="assets/projects/detforge.svg" width="52" alt=""></a><br>**[detforge](https://github.com/RedaKarrach/detforge)** | Does my Sigma rule still fire on its attack, and did my last edit make it match benign traffic? Unit tests and CI for detection rules, converted to Splunk and Elastic. [Rule lab](https://redakarrach.github.io/detforge/)<br><i><img src="assets/marks/python.svg" height="28" align="absmiddle" alt="">&nbsp;Python, <a href="https://sigmahq.io/"><img src="assets/marks/sigma.svg" height="28" align="absmiddle" alt=""></a>&nbsp;pySigma, SQLite, <img src="assets/marks/github.svg" height="28" align="absmiddle" alt="">&nbsp;GitHub Actions</i> |
| <a href="https://github.com/RedaKarrach/distributed-soc-lab"><img src="assets/projects/soc-lab.svg" width="52" alt=""></a><br>**[Distributed&nbsp;SOC&nbsp;lab](https://github.com/RedaKarrach/distributed-soc-lab)** | A two-host SOC where an Atomic Red Team cron persistence test goes from the endpoint to a classified TheHive case without anyone touching it.<br><i><img src="assets/marks/wazuh.svg" height="28" align="absmiddle" alt="">&nbsp;Wazuh, <img src="assets/marks/shuffle.svg" height="28" align="absmiddle" alt="">&nbsp;Shuffle, <img src="assets/marks/thehive.svg" height="28" align="absmiddle" alt="">&nbsp;TheHive, <img src="assets/marks/cortex.svg" height="28" align="absmiddle" alt="">&nbsp;Cortex, Atomic Red Team</i> |
| <a href="https://github.com/RedaKarrach/NetworkReconnaissanceTool"><img src="assets/projects/recontool.svg" width="52" alt=""></a><br>**[ReconTool](https://github.com/RedaKarrach/NetworkReconnaissanceTool)** | Network intrusion detection for the lab: Scapy agents catch port sweeps, SYN floods and ARP spoofing, mapped to ATT&CK and streamed to a live dashboard.<br><i><img src="assets/marks/python.svg" height="28" align="absmiddle" alt="">&nbsp;Python, <img src="assets/marks/scapy.svg" height="28" align="absmiddle" alt="">&nbsp;Scapy, <a href="https://www.djangoproject.com/"><img src="assets/marks/django.svg" height="28" align="absmiddle" alt=""></a>&nbsp;Django Channels, <img src="assets/marks/react.svg" height="28" align="absmiddle" alt="">&nbsp;React</i> |
| <a href="https://github.com/RedaKarrach/URLPhishingDetector"><img src="assets/projects/urlphishingdetector.svg" width="52" alt=""></a><br>**[URLPhishingDetector](https://github.com/RedaKarrach/URLPhishingDetector)** | Explainable triage of phishing URLs and `.eml` files: a decision tree trained on 88,647 URLs, plus analyst rules for typosquatting, homoglyphs and brand abuse. [Live demo](https://redakarrach.github.io/URLPhishingDetector/)<br><i><img src="assets/marks/python.svg" height="28" align="absmiddle" alt="">&nbsp;Python, scikit-learn</i> |
| <a href="https://github.com/RedaKarrach/AI-For-Packet-Classification"><img src="assets/projects/flowmap.svg" width="52" alt=""></a><br>**[flowmap](https://github.com/RedaKarrach/AI-For-Packet-Classification)** | Sorts network connections without labels, then shows where that breaks: 89% sorted right, but 3 real alerts out of 100 on a realistic network. [Live demo](https://redakarrach.github.io/AI-For-Packet-Classification/)<br><i><img src="assets/marks/python.svg" height="28" align="absmiddle" alt="">&nbsp;Python, scikit-learn</i> |

**Offense and recon**

| Project | What it does |
|---|---|
| <a href="https://github.com/RedaKarrach/loot"><img src="assets/projects/loot.svg" width="52" alt=""></a><br>**[loot](https://github.com/RedaKarrach/loot)** | What would an infostealer take from my laptop? Checks the same places a stealer does, grades the result and gives one fix per finding. [Walkthrough](https://redakarrach.github.io/loot/)<br><i><img src="assets/marks/python.svg" height="28" align="absmiddle" alt="">&nbsp;Python</i> |
| <a href="https://github.com/RedaKarrach/footprint"><img src="assets/projects/footprint.svg" width="52" alt=""></a><br>**[footprint](https://github.com/RedaKarrach/footprint)** | What can a stranger find out from a name, a phone number, a domain or a company? Passive OSINT on one screen, with sources and confidence. [Walkthrough](https://redakarrach.github.io/footprint/)<br><i><img src="assets/marks/python.svg" height="28" align="absmiddle" alt="">&nbsp;Python</i> |
| <a href="https://github.com/RedaKarrach/redbounty"><img src="assets/projects/redbounty.svg" width="52" alt=""></a><br>**[redbounty](https://github.com/RedaKarrach/redbounty)** | Recon for authorized bug bounty: every host is checked against the program's scope before any tool is pointed at it. It finds and ranks; it does not exploit. [Site](https://redakarrach.github.io/redbounty/)<br><i><img src="assets/marks/python.svg" height="28" align="absmiddle" alt="">&nbsp;Python, <a href="https://projectdiscovery.io/"><img src="assets/marks/projectdiscovery.svg" height="28" align="absmiddle" alt=""></a>&nbsp;ProjectDiscovery (subfinder, httpx, katana, nuclei), gau</i> |
| **[Padding&nbsp;oracle&nbsp;lab](https://github.com/RedaKarrach/cryptanalyse-padding-oracle)** | A runnable lab: break AES-CBC with a padding oracle to forge an admin session without the key, then watch the same attack fail under AES-256-GCM. Everything runs on `127.0.0.1`.<br><i><img src="assets/marks/python.svg" height="28" align="absmiddle" alt="">&nbsp;Python, <a href="https://flask.palletsprojects.com/"><img src="assets/marks/flask.svg" height="28" align="absmiddle" alt=""></a>&nbsp;Flask</i> |

## What my detections cover

Each cell is a MITRE ATT&CK technique one of my projects detects. The colour says how it was checked, and on the portfolio each cell opens the rule and its evidence.

<a href="https://redakarrach.github.io/en/#coverage">
  <picture>
    <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/RedaKarrach/RedaKarrach/main/assets/coverage-phone.svg">
    <img src="assets/coverage.svg" width="100%" alt="MITRE ATT&CK techniques my projects detect: 29. Validated in the lab: 13. Tested in CI: 12. Sample events only: 4. Initial Access: T1190, T1078.004. Execution: T1059, T1053.003, T1059.001, T1569.002, T1053.005. Persistence: T1098.001, T1053.003, T1543.002, T1053.005, T1547.001. Privilege Escalation: T1548, T1053.003, T1543.002, T1053.005, T1547.001, T1548.002. Defense Evasion: T1562.008, T1548.002, T1070.001, T1218.010. Credential Access: T1552.005, T1555.006, T1110.001, T1003, T1557, T1003.001. Discovery: T1580, T1087.004, T1046, T1069.002, T1087.002. Lateral Movement: T1021.002. Collection: T1557. Impact: T1498, T1490.">
  </picture>
</a>

## Path

- **2027 · Cloud SecOps intern, final-year project (incoming).** Chari, Casablanca, from 1 February 2027.
- **2025 · Application security intern, web pentest.** Circet, Casablanca. Tested a Django REST API against the OWASP Top 10 with Burp Suite and SQLMap: SQL injection, XSS and broken access control identified and exploited. Fixes deployed: parameterised queries, RBAC, Content Security Policy. Reports with CVSS scoring, and CVE monitoring of the Django components.
- **2022 – 2027 · Engineering degree, Cybersecurity and Network Infrastructure.** EMSI Casablanca, currently in 5th year.
- **Also.** Bug bounty on YesWeHack, TryHackMe SOC Level 1 (in progress), and the SOC team of Exercice KASBAH, a three-day ransomware crisis simulation.

## What I work with

<table>
  <tr><td><b>Offense</b></td><td><img src="assets/marks/kali.svg" height="28" align="absmiddle" alt="">&nbsp;Kali Linux, <a href="https://projectdiscovery.io/"><img src="assets/marks/projectdiscovery.svg" height="28" align="absmiddle" alt=""></a>&nbsp;ProjectDiscovery (subfinder, httpx, nuclei), <a href="https://portswigger.net/burp"><img src="assets/marks/burp.svg" height="28" align="absmiddle" alt=""></a>&nbsp;Burp Suite, SQLMap, Nmap, Hydra, OWASP Top 10</td></tr>
  <tr><td><b>Cloud</b></td><td><a href="https://www.terraform.io/"><img src="assets/marks/terraform.svg" height="28" align="absmiddle" alt=""></a>&nbsp;Terraform, AWS (IAM, CloudTrail, EC2, S3, EventBridge, Lambda), Oracle Cloud Infrastructure, Docker</td></tr>
  <tr><td><b>Detection and response</b></td><td><img src="assets/marks/wazuh.svg" height="28" align="absmiddle" alt="">&nbsp;Wazuh, <img src="assets/marks/shuffle.svg" height="28" align="absmiddle" alt="">&nbsp;Shuffle, <img src="assets/marks/thehive.svg" height="28" align="absmiddle" alt="">&nbsp;TheHive, <img src="assets/marks/cortex.svg" height="28" align="absmiddle" alt="">&nbsp;Cortex, <a href="https://sigmahq.io/"><img src="assets/marks/sigma.svg" height="28" align="absmiddle" alt=""></a>&nbsp;Sigma, <a href="https://www.wireshark.org/"><img src="assets/marks/wireshark.svg" height="28" align="absmiddle" alt=""></a>&nbsp;Wireshark, <a href="https://www.zabbix.com/"><img src="assets/marks/zabbix.svg" height="28" align="absmiddle" alt=""></a>&nbsp;Zabbix, MITRE ATT&amp;CK, Atomic Red Team</td></tr>
  <tr><td><b>AI security</b></td><td><img src="assets/marks/huggingface.svg" height="28" align="absmiddle" alt="">&nbsp;Hugging Face, <img src="assets/marks/mcp.svg" height="28" align="absmiddle" alt="">&nbsp;MCP security, prompt-injection testing, OWASP LLM Top 10, MITRE ATLAS, Ollama, the Claude API</td></tr>
  <tr><td><b>Code and data</b></td><td><img src="assets/marks/python.svg" height="28" align="absmiddle" alt="">&nbsp;Python, <a href="https://www.djangoproject.com/"><img src="assets/marks/django.svg" height="28" align="absmiddle" alt=""></a>&nbsp;Django, <a href="https://www.typescriptlang.org/"><img src="assets/marks/typescript.svg" height="28" align="absmiddle" alt=""></a>&nbsp;TypeScript, <img src="assets/marks/react.svg" height="28" align="absmiddle" alt="">&nbsp;React, <a href="https://nextjs.org/"><img src="assets/marks/nextjs.svg" height="28" align="absmiddle" alt=""></a>&nbsp;Next.js, <a href="https://astro.build/"><img src="assets/marks/astro.svg" height="28" align="absmiddle" alt=""></a>&nbsp;Astro, <a href="https://nodejs.org/"><img src="assets/marks/nodejs.svg" height="28" align="absmiddle" alt=""></a>&nbsp;Node.js, <a href="https://isocpp.org/"><img src="assets/marks/cpp.svg" height="28" align="absmiddle" alt=""></a>&nbsp;C++, <a href="https://soliditylang.org/"><img src="assets/marks/solidity.svg" height="28" align="absmiddle" alt=""></a>&nbsp;Solidity, <img src="assets/marks/duckdb.svg" height="28" align="absmiddle" alt="">&nbsp;DuckDB, <img src="assets/marks/github.svg" height="28" align="absmiddle" alt="">&nbsp;GitHub Actions, JavaScript, C, Java</td></tr>
  <tr><td><b>Network</b></td><td><img src="assets/marks/scapy.svg" height="28" align="absmiddle" alt="">&nbsp;Scapy, <a href="https://www.kernel.org/"><img src="assets/marks/tux.svg" height="28" align="absmiddle" alt=""></a>&nbsp;Linux, TCP/IP, GNS3</td></tr>
  <tr><td><b>Studying now</b></td><td>Digital forensics, GRC (ISO 27001, NIST CSF), cryptanalysis</td></tr>
</table>

Every offensive tool in these repositories is built and used in isolated lab networks only.

<sub>Logos belong to their owners and are shown, unaltered, only to name the tools used; where and how each one was obtained is in <a href="assets/marks/SOURCES.md">SOURCES.md</a>. KALI LINUX is a trademark of OffSec. Node.js is a trademark of the OpenJS Foundation. Vercel, the Vercel design, Next.js and related marks, designs and logos are trademarks or registered trademarks of Vercel, Inc. or its affiliates in the US and other countries. Tux was drawn by Larry Ewing; this version is by Garrett LeSage and IFo Hancroft. The Solidity logo is licensed under <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
