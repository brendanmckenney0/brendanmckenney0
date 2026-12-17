# Brendan McKenney

**T2 Support Engineer at Vantaca · Chicago, IL**

I'm a support engineer who likes the technical end of the job: debugging production issues in C#, SQL, and Azure, figuring out whether a bug is real, and getting it in front of engineering with enough detail to act on. I also build a lot of my own tooling, both at work and on my own time. Most of what's here started as me wanting to understand something properly, so I built the thing instead of just reading about it.

## What I'm into

- **Troubleshooting and root cause work** — reproduce it, isolate it, verify the fix, write it down
- **Automation and internal tools** — if a process feels more manual than it should be, I'd rather build the tool
- **AI tooling** — I use tools like Claude Code daily, and I've built a few small agents and automations of my own
- **Diagnostics and log analysis** — making sense of what systems are actually saying
- **Security** — a growing interest. I've been learning by building: a scanner, a deliberately vulnerable lab app, and a set of detection rules

## Things I've built

### [Gatepost](https://github.com/brendanmckenney0/gatepost)
A scanner I wrote from scratch in Python (stdlib only) that checks code, secrets, AI-agent configurations, and infrastructure config in one pass. 39 rules, SARIF output, and baselines keyed to stable fingerprints so findings survive line moves. Tested against a deliberately misconfigured agent setup, where it caught 7 of 7 planted issues.

### [Vulnerability Management Lab](https://github.com/brendanmckenney0/vuln-mgmt-lab)
An intentionally vulnerable ASP.NET Core API that I run scanning and remediation practice against: Semgrep, Trivy, and CodeQL pipelines, triage notes, and an SLA-tracked remediation log. Stock scanner rulesets missed the seeded flaws, so the repo includes custom Semgrep rules that catch them, and the log is honest about what each tool found and missed.

### [EdgeDiag](https://github.com/brendanmckenney0/edgediag)
Fleet health and network diagnostics for a camera and edge-device deployment: a deterministic diagnostics engine, a log analyzer, and a pattern digest. Python/FastAPI, eval-verified.

### [Atlas](https://github.com/brendanmckenney0/atlas-helpdesk)
A headless knowledge agent with human-in-the-loop controls, built so automated work stays reviewable and reversible.

## How I work

- Evidence first: reproduce it, read the output, then claim it's fixed
- Write it down: notes, logs, and runbooks are part of the deliverable, not an afterthought
- Honest scorekeeping: my project READMEs record what my tools missed, not just what they caught

## Background

Five years across healthcare IT and enterprise SaaS support (Mach7 Technologies, UVM Health Network, now Vantaca). B.S. in Computer & Digital Forensics from Champlain College. Currently studying for CompTIA Security+ and Microsoft AZ-900, mostly because I enjoy having a structured reason to go deep on something.

## Elsewhere

- LinkedIn: [linkedin.com/in/brendanmckenney](https://www.linkedin.com/in/brendanmckenney)
- Web: [brendanm.xyz](https://brendanm.xyz)
