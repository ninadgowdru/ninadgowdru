<p align="center">
  <img src="https://raw.githubusercontent.com/ninadgowdru/ninadgowdru/main/assets/banner.svg" width="100%" alt="Hi, I'm Ninad. I break web apps and APIs so nobody else gets to." />
</p>

<img align="left" src="https://raw.githubusercontent.com/ninadgowdru/ninadgowdru/main/assets/hunter.svg" width="170" alt="Bug hunter mascot" />

I hunt bugs for a living and for fun. By day I pentest web apps and APIs at TTG Cyber. The rest of the time I'm on Bugcrowd, finding the things developers hoped nobody would look at.

20+ companies have received valid reports from me. NASA, Microsoft, J.P. Morgan, Nokia, IBM, Philips, GEA and Ferrari put me in their Hall of Fame.

[LinkedIn](https://www.linkedin.com/in/ninad-gowda-0446522a6) &nbsp;|&nbsp; [Email](mailto:ninadgowda777@gmail.com)

<br clear="left" />

```text
$ cat ninad.txt

name        Ninad Gowda  (Bengaluru, India)
job         Penetration Tester, TTG Cyber (Canada)
side quest  Bug bounty on Bugcrowd, since 2024
studying    CSE: IoT, Cybersecurity and Blockchain, DSCE
hunts       XSS, IDOR/BOLA, SSRF, SQLi, auth bypass
tools       Burp Suite, Nuclei, ffuf, Subfinder, Amass, Nmap, Semgrep
next        Mobile pentesting, Web3 security, malware forensics
```

## The bugs I like

```diff
- GET /api/invoices/1042  (logged in as user 1043)  ->  200 OK, someone else's invoice
+ The server checks who owns the object, not just who is logged in

- "Load my avatar from this URL"  ->  the server fetches internal services
+ Outbound requests only go to an allowlist
```

## What I built

**CortexShield AI** is an immune system for LLM apps. It stops prompt injection, RAG injection and malicious code before they reach the model. FastAPI backend, BERT classifier trained on 50K+ attacks, 99.9% detection on my test set.

**ZoroWAF** is a web application firewall that uses machine learning instead of only static rules, to block XSS, SQLi and SSRF.

**DarkGuard SOC Simulator** is a mini security operations center. It reads syslog and PCAP files, labels every event benign, suspicious or malicious, adds MITRE ATT&CK and CVE context, and shows it all on a live dashboard.

## Recognition

- Letters of Recognition from **NASA**, and a place in their Hall of Fame for a critical bug
- Hall of Fame at **Microsoft, J.P. Morgan, Nokia, IBM, Philips, GEA and Ferrari**
- Appreciation letters from **LG Electronics, Paytm and Ideagen**
- 4 merged pull requests in the **FLARE** organization
- Google Cybersecurity Professional Certificate and IBM Cybersecurity Analyst

<p align="center"><sub>"I'm gonna be King of the Pirates!" Monkey D. Luffy</sub></p>
