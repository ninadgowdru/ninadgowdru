<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:b91c1c,100:0d1117&height=190&section=header&text=Ninad%20Gowda&fontColor=ffffff&fontSize=60&fontAlignY=38&desc=I%20break%20web%20apps%20and%20APIs%20so%20nobody%20else%20gets%20to&descAlignY=62&descSize=18" width="100%" alt="Ninad Gowda. I break web apps and APIs so nobody else gets to." />

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&pause=1200&color=EF4444&center=true&vCenter=true&width=640&lines=Penetration+Tester+%40+TTG+Cyber;Bug+bounty+hunter+on+Bugcrowd;NASA+Hall+of+Fame;Building+AI+that+defends+against+AI" alt="Typing animation" /></a>

<br />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ninad-gowda-0446522a6)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ninadgowda777@gmail.com)
[![Bugcrowd](https://img.shields.io/badge/Bugcrowd-F26822?style=for-the-badge&logo=bugcrowd&logoColor=white)](https://bugcrowd.com/)

</div>

---

Third-year engineering student in Bengaluru (Dayananda Sagar College of Engineering, CSE with IoT, Cybersecurity and Blockchain). I started in a polytechnic diploma, found my first bug there, and haven't stopped since.

I report vulnerabilities to **20+ global companies** and I'm listed in the Hall of Fame at **NASA, Microsoft, J.P. Morgan, Nokia, IBM, Philips, GEA and Ferrari**. Right now I pentest web apps and APIs for a Canada-based startup, and in my spare time I build ML tools that catch attacks before a human has to.

## 🏆 Hall of Fame

| | | | | |
|:-:|:-:|:-:|:-:|:-:|
| **NASA**<br/>Letter of Recognition, critical bug | **Microsoft** | **J.P. Morgan** | **Nokia** | **IBM** |
| **Philips** | **GEA** | **Ferrari** | **LG Electronics**<br/>Appreciation Letter | **Paytm**<br/>Appreciation Letter |

Also an Appreciation Letter from **Ideagen**.

## 🩸 What my bugs look like

```diff
# IDOR / BOLA
- GET /api/invoices/1042 as user 1043 returns user 1042's invoice
+ Every object lookup checks who owns it, not just who is logged in

# SSRF
- "Fetch my avatar from this URL" reaches the cloud metadata service
+ Outbound requests go through an allowlist, internal ranges blocked

# XSS
- A profile field renders as HTML in the admin panel
+ Output is encoded where it is rendered, not where it is saved
```

*Illustrative patterns of what I find, not specific reports.*

## 💼 Experience

**TTG Cyber (Through The Gate Cyber)**, Penetration Tester, Oct 2026 to present\
Canada-based startup. Pentesting web apps and APIs against OWASP methodology and the Top 10. I validate every finding and write the fix, not just the bug.

**Bugcrowd**, freelance AppSec researcher and bug bounty hunter, 2024 to present\
Disclosed XSS, IDOR/BOLA, SSRF and sensitive data exposure across multiple programs. Recon with Nmap, Subfinder, Amass, Nuclei and ffuf.

**The Red Users**, cybersecurity intern, Nov to Dec 2024\
Web security testing and recon to find structural weaknesses.

## 🛡️ Things I built

### [CortexShield AI](https://github.com/ninadgowdru), an immune system for AI apps
A FastAPI threat detection service with a BERT classifier trained on 50K+ attacks. Built to catch prompt injection, RAG injection and malicious code execution before they reach the model.

```text
99.9% detection rate on the test set
```

### [ZoroWAF](https://github.com/ninadgowdru), a web firewall that learns
A machine learning WAF that detects and mitigates XSS, SQLi and SSRF automatically, instead of relying only on static rules.

### [DarkGuard SOC Simulator](https://github.com/ninadgowdru), a SOC in a box
Ingests syslog and PCAP logs, labels every event as benign, suspicious or malicious in real time, enriches alerts with MITRE ATT&CK and CVE intel, and shows it all on a live dashboard.

## 🧰 Toolkit

<div align="center">

![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge&logoColor=white)
![Nuclei](https://img.shields.io/badge/Nuclei-000000?style=for-the-badge&logoColor=white)
![Semgrep](https://img.shields.io/badge/Semgrep-1A1A1A?style=for-the-badge&logoColor=white)
![Snyk](https://img.shields.io/badge/Snyk-4C4A73?style=for-the-badge&logo=snyk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Kali Linux](https://img.shields.io/badge/Kali-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

| Area | What I use |
|---|---|
| Web and API attacks | XSS, IDOR/BOLA, SSRF, SQLi, RCE, auth bypass |
| Recon | Subfinder, Amass, httpx, ffuf, Nmap, Nuclei |
| Code and pipeline | Semgrep, Snyk, SAST/DAST, Secure SDLC |
| Frameworks | OWASP Top 10, OWASP API Top 10, MITRE ATT&CK |

## 🤝 Open source

Four merged pull requests to the **FLARE** organization.

## 📜 On the record

- NASA Hall of Fame and Letters of Recognition for a critical bug
- Hall of Fame at Microsoft, J.P. Morgan, Nokia, IBM, Philips, GEA and Ferrari
- Appreciation Letters from LG Electronics, Paytm and Ideagen
- Google Cybersecurity Professional Certificate
- IBM Cybersecurity Analyst
- Diploma in Computer Science, SDM Polytechnic Ujire, CGPA 9.03

## 🌱 Learning now

Mobile pentesting, Web3 security and malware forensics. I also run tech communities and write tools for them.

## 📊 Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=ninadgowdru&show_icons=true&theme=radical&hide_border=true" height="170" alt="GitHub stats" />
<img src="https://github-readme-streak-stats.herokuapp.com/?user=ninadgowdru&theme=radical&hide_border=true" height="170" alt="GitHub streak" />

<img src="https://raw.githubusercontent.com/caerlower/caerlower/output/github-contribution-grid-snake.svg" alt="Contribution snake" />

<br />

🏴‍☠️ *"I'm gonna be King of the Pirates! So no matter what, I'll chase my dreams to the end!"* Monkey D. Luffy

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:b91c1c,100:0d1117&height=100&section=footer" width="100%" alt="" />

</div>
