# Fray García

**Cloud & AI offensive security research, with the detection that catches it.**

I'm a systems administrator in Lanzarote, Spain, moving into offensive security research on cloud and AI.
I reproduce attacks in a lab — IAM privilege escalation, SSRF against instance metadata, agent and MCP
abuse — and then write down what they leave in CloudTrail, GuardDuty or endpoint telemetry, as a rule
anyone can run. I call it *offense-informed detection*: it's hard to see an attack in the logs if you've
never built it yourself.

One writeup a month on **[fraydgarcia.github.io](https://fraydgarcia.github.io/)**: the attack, then the detection.

---

## Repositories

| Repository | What it is |
|---|---|
| **[detection-rules](https://github.com/fraydgarcia/detection-rules)** | Every detection from my articles, in Sigma format, validated with `sigma check` on each push. |
| **[htb-writeups](https://github.com/fraydgarcia/htb-writeups)** | Hack The Box writeups in report form: the signal behind each step, not just the commands. Retired machines only. |
| **[tfg-honeypot-turismo](https://github.com/fraydgarcia/tfg-honeypot-turismo)** | A multi-service T-Pot honeypot posing as a small tourist business, exposed to the internet for seven weeks. |

## Recent research

Written in Spanish for now; English versions are on the way.

- **[SSHole: the asterisk that opens the door](https://fraydgarcia.github.io/research/sshole-el-asterisco-que-abre-la-puerta/)** — CVE-2026-123158: SSH logins with any password on accounts that have none, and three Sigma rules. *(ES)*
- **[PHP2Shell: you see the crash, not the exploit](https://fraydgarcia.github.io/research/php2shell-el-crash-se-ve-el-exploit-no/)** — A lab to find what the bug leaves in PHP logs when no IoCs were published. *(ES)*
- **[MLflow's SSRF and why CISA gave it 14 days](https://fraydgarcia.github.io/research/el-ssrf-de-mlflow-y-por-que-cisa-le-dio-14-dias/)** — A 9.3 that runs no code and walks off with the instance credentials via IMDS. *(ES)*

[All research →](https://fraydgarcia.github.io/research/)

## Path

`AWS CLF-C02` (Jan 2027) → `AWS SAA-C03` (2027) → `HTB CPTS` (2027) → offensive cloud (flAWS, CloudGoat, Pacu, ARTE) and AI red teaming.
Hack The Box: **Ruby Tier in Season 12**, Pro Hacker rank, 71 machines owned ([profile](https://profile.hackthebox.com/profile/019cb2be-4437-7218-be1c-925201e0ae6d)).

## Toolbox

`AWS` · `IAM` · `CloudTrail` · `GuardDuty` · `Pacu` · `Burp Suite` · `nmap` · `ffuf` · `Sigma` · `Elastic` · `Sysmon` · `MITRE ATT&CK` · `Linux` · `Windows` · `Active Directory` · `Python`

---

[Website](https://fraydgarcia.github.io/) · [LinkedIn](https://linkedin.com/in/fraineltomas) · [Email](mailto:fraydgarcia@proton.me)
