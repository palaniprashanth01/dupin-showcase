# Dupin Labs

**Reason. Prove. Report.** *The detective for your attack surface.*

**Live site: https://palaniprashanth01.github.io/dupin-showcase/**

Dupin is a personal AI security research assistant for **authorized** bug bounty work and learning. It runs
scanners and AI agents against targets its user is allowed to test, keeps every request inside the scope that was
approved, and treats every result as a case to prove, not a claim to trust.

This repository holds only the **built static site** that presents the project. Dupin's own source code is private,
and everything shown on the site is **synthetic demo data**: the program "Acme Lab" and everything in it are
fictional.

> Dupin is a personal research project. It runs on one laptop, binds to localhost only, and is only ever pointed
> at programs its user is authorized to test and at deliberately vulnerable local labs. It never submits anything
> on its own.

---

## What is on the site

| Page | What it shows |
|---|---|
| [Home](https://palaniprashanth01.github.io/dupin-showcase/) | The idea in one screen, and the headline benchmark numbers |
| [How it works](https://palaniprashanth01.github.io/dupin-showcase/how-it-works/) | Architecture diagram, the Scope Gate, tool runs and evidence, the Verification Court, cost-aware models |
| [Features](https://palaniprashanth01.github.io/dupin-showcase/features/) | Everything that is built and tested today |
| [Demo](https://palaniprashanth01.github.io/dupin-showcase/demo/) | An 18-second walkthrough video and screenshots, all from Dupin's DEMO MODE |
| [Tech & credits](https://palaniprashanth01.github.io/dupin-showcase/credits/) | The stack, and the open-source work Dupin builds on |
| [About](https://palaniprashanth01.github.io/dupin-showcase/about/) | Why "Dupin", and how the project is used |

---

## Dupin in short

**A scope gate in front of everything.** Every tool run is checked against approved, unexpired scope rules before it
is queued, again when it is approved, and again right before its container starts. The gate also catches
look-alike and homograph hosts, odd IP encodings, private addresses, DNS rebinding and off-scope redirects. It is
plain code that never imports anything model-related.

**You approve anything active.** Passive checks run on their own. Anything that changes state or sends attack
traffic waits for a human click, with the exact command, the risk and the agent's reason shown. A kill switch
stops everything at once.

**Contained tool runs.** Tools run in hardened containers on an internal network whose only exit is a small egress
proxy that allows just the approved host and port. Local labs get their own network with no route out at all.
Every raw output is kept as evidence, named by its SHA-256.

**Evidence before opinions.** The Verification Court first re-runs each finding's reproduction deterministically:
still in scope, evidence intact, reproduction matches. Only then do a Prosecutor and a Defense argue separately
and a Judge advise. The Court never marks anything verified; a human does.

**Built to be cheap.** One router for every model call: secrets redacted first, prompt caching, budgets per month,
session and agent, every call logged. Claude Haiku by default, Sonnet for planning and arguing, Opus only to judge
findings that already passed the evidence gate.

### What it can do

- Import a HackerOne program's scope read-only, and watch it for changes (new assets always start unapproved)
- Run research sessions with agents on a live timeline, paused and resumed at any step
- Scan with curl, OWASP ZAP (passive baseline), Nuclei (curated detection-only templates), MobSF, Semgrep and Trivy
- Practise on local labs: OWASP Juice Shop and InsecureBankv2
- Turn screen recordings into timelines of UI states with on-device OCR, and check business rules such as
  "a balance never goes negative" against captures and recordings
- Write reports with a CVSS 3.1 calculator and export them as Markdown, JSON or PDF (never auto-submitted)

---

## Benchmark

32 hand-labelled candidates against the local OWASP Juice Shop lab: 11 real issues, 10 that reproduce but have no
security impact, and 11 planted false positives. Run with real models.

| Stage | Kept | Real kept | Precision | Recall |
|---|---|---|---|---|
| Before the Court | 32 | 11 | 34.4% | 100% |
| After the deterministic evidence gate (free) | 21 | 11 | 52.4% | 100% |
| After the Court | 8 | 8 | 100% | 72.7% |

Total model cost of the run: **$0.94**. The Court is strict: it kept no false positives but set aside 3 real
issues, so its "no" means "look again yourself", never "safe".

---

## Tech stack

| Part | Built with |
|---|---|
| Backend | Python, FastAPI, SQLite (WAL, FTS5, sqlite-vec), Alembic, Pydantic, LiteLLM, Docker SDK |
| App UI | Vite, React, React Router, TypeScript, Tailwind CSS, shadcn/ui on Base UI |
| Models | Claude Haiku, Sonnet and Opus through one budgeted router; Ollama for local-only work |
| Tools | curl, OWASP ZAP, Nuclei, MobSF, Semgrep, Trivy, FFmpeg, Tesseract, Apple Vision OCR |
| This site | Astro (static output), Tailwind CSS, the same design tokens as the App |
| Quality | pytest, Vitest, Playwright, ruff, mypy (strict), ESLint, gitleaks |

Open-source work Dupin builds on is credited on the
[Tech & credits](https://palaniprashanth01.github.io/dupin-showcase/credits/) page.

---

## How this site is made

- Plain static files (HTML, CSS, images and one video), served by GitHub Pages.
- Every screenshot and the video are captured automatically from Dupin's **DEMO MODE**, which holds synthetic data
  only. The capture refuses any page that is not in demo mode or that shows private text.
- Before and after every build, a leak check blocks API keys and tokens, email addresses, local paths, evidence
  files, unreviewed media, and the real program names and domains Dupin works with (checked only as salted hashes).
- Each publish replaces this repository's contents with one fresh commit of the built site.

---

*Dupin is named after C. Auguste Dupin, Edgar Allan Poe's 1841 detective and the first in fiction, who solved
cases by reasoning from evidence.*
