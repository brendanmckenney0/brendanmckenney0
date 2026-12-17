# Brendan McKenney

**T2 Support Engineer at Vantaca · Chicago, IL**
Moving into information security, with a focus on vulnerability management and application security.

I spend my workdays debugging production issues in C#, SQL, and Azure, and my own time building the security tooling I want to learn from. Everything below is a working artifact, not a tutorial follow-along.

## Current focus

- **Vulnerability management** — scanning, triage, remediation tracking, SLA discipline
- **Application security** — SAST / SCA / DAST pipelines, custom detection rules
- **AI agents × security** — the tooling and the risk surface agents create
- Studying for **CompTIA Security+** (SY0-701) · AZ-900 in progress

## Featured builds

### [Gatepost](https://github.com/brendanmckenney0/gatepost)
A clean-room security scanner written from scratch in Python (stdlib only). 39 rules across four surfaces: secrets, code flaws, AI-agent configurations (MCP servers, permission modes, hooks), and infrastructure config. Same-file taint tracking for Python/JS, stable finding fingerprints with baselines, SARIF output, and an exit code that admits when a scan is incomplete instead of claiming all-clear.
Validated against a planted misconfigured agent setup (7 of 7 issues caught) and real agent skill libraries.

### [Vulnerability Management Lab](https://github.com/brendanmckenney0/vuln-mgmt-lab)
An intentionally vulnerable ASP.NET Core API run as a real vulnerability management program: scanner pipeline (Semgrep, Trivy, CodeQL), triage notes, and an SLA-tracked remediation log with 11 findings baselined. Stock scanner rulesets missed the seeded flaws, so the repo includes custom Semgrep rules that catch them, and the log records what each tool actually found versus missed.

### [EdgeDiag](https://github.com/brendanmckenney0/edgediag)
Fleet health and network diagnostics for a camera/edge-device deployment: deterministic diagnostics engine, log analyzer, and pattern digest. Python/FastAPI, eval-verified.

### [Atlas](https://github.com/brendanmckenney0/atlas-helpdesk)
A headless knowledge agent with human-in-the-loop controls: automated work stays reviewable and reversible.

## How I work

- Evidence first: reproduce it, read the scan output, then claim it's fixed
- Write it down: triage notes, remediation logs, and runbooks are part of the deliverable
- Honest scorekeeping: my lab README records the findings my tools missed, not just the catches

## Elsewhere

- LinkedIn: [linkedin.com/in/brendanmckenney](https://www.linkedin.com/in/brendanmckenney)
- Web: [brendanm.xyz](https://brendanm.xyz)
