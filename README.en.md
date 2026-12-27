# Kelvin Oliveira

[Português](README.md)

I build software with agents. I write the specification, set the limits for each task and review the result. The agents write the code, run the tests and produce the evidence. I operate what comes out of that loop.

I am a junior AI and automation developer in Ananindeua, Brazil. I study Computer Science at IFPA and Systems Analysis and Development at Uniasselvi, in the night period. I work with AI agents, RAG, MCP, n8n automation, Java backends with Spring Boot and data with Python. I am looking for a remote role at a Brazilian company.

Portfolio: https://kelvinoliveiracode.github.io/portfolio/ · Projects: https://kelvinoliveiracode.github.io/portfolio/projetos/ · Certificates: https://kelvinoliveiracode.github.io/portfolio/certificados/ · LinkedIn: https://www.linkedin.com/in/kelvin-oliveira-code/

## Numbers

| | |
|---|---|
| Public repositories | 118 |
| OPIN BOT tests | 138 fast tests, 142 in the full suite |
| SelfEvoPI tests | 1,303 (1,296 passing, 7 skipped) |
| DIO training in 2026 | 310 hours across 7 corporate bootcamps |
| Cloud4All | 145 services from 16 providers catalogued |
| Fraud detection | 284k transactions, ROC AUC 0.94 |
| Academic work | Extended abstract approved at XV CONNEPI 2026 |
| Workshop taught | SIEPEX 2026, IFPA Ananindeua |
| English | B2, upper-intermediate |

Every number on this page comes from a command that was run, a verifiable certificate or a primary source. Verification links are in the tables below.

## How I work

- I design the problem, the constraints and the definition of done before asking for code.
- I orchestrate agents with explicit roles, permissions and context limits.
- I verify with tests, deterministic evals and checks against the source. If the gate goes red, the delta is reverted.
- I publish and maintain. A live site, an updated repository and a checked number are worth more than a promise.

## Work

### OPIN BOT

My main project today: a local personal assistant, a Node daemon with its own web interface running on my own machine, using the Pi Coding Agent as its reasoning engine. Zero npm dependencies, a no-build interface, listening only on 127.0.0.1. The coding agent stays in the terminal; OPIN BOT is the layer around it.

- A main conversation and parallel ones, each with its own session and history, status and active expert.
- Markdown memory on my machine, reviewed by the background model and editable by hand, with search, version history and restore.
- Approvals with permanent rules and an audit log: an external action proposed by the bot only happens with a recorded decision.
- Background goals with a closed format and validation, read-only background research, routines, experts, daily news, tasks and ideas.
- A daily cost cap, model fallbacks and remote access through a token-protected tunnel, never an open port.
- 138 fast tests in `node --test`, with no network and no provider; 142 in the full suite, including the real Pi tests.

Code: https://github.com/KelvinOliveiraCode/opin-bot · Case study: https://kelvinoliveiracode.github.io/portfolio/projetos/opin-bot/

### SelfEvoPI

A coding-agent harness at version 2.0.0, native on Windows, zero npm dependencies. The CLI is the only surface and the engine is an external process spoken to over RPC. It runs the cycle itself: detects a gap, writes the artifact, verifies it, applies the gate and either promotes or reverts.

- 1,303 tests in `npm test`: 1,296 pass and 7 are skipped. `npm run verify` closes 33/33 URLs.
- The loop runs detect, specify, generate, verify, gate and promote. Every stage is testable.
- Context treated as a budget: +499 tokens over the 1,500 ceiling. Mean cold start of ~82 ms across 7 runs.
- Persistent teams with a board and deterministic stepping, an event bus with a saved cursor and memory with secret redaction.
- Refutation audit with an external judge in the CLI, a security ledger for block and warn decisions, a 13-rule static gate.
- 48 models with checked capabilities, nine model roles and cooldown for models that fail.

Site: https://kelvinoliveiracode.github.io/SelfEvoPI-site/ · Code: https://github.com/KelvinOliveiraCode/SelfEvoPI

### Cloud4All Brasil

An open cloud atlas: a catalogue of 145 services from 16 providers (AWS, Azure, Google Cloud, Oracle, IBM, Alibaba, Cloudflare, Vercel, Netlify, Render, DigitalOcean, Supabase, Firebase, MongoDB Atlas, Fly.io and Google), with pricing, free tiers, complexity, a glossary, learning modules and a recommender. A static site in plain HTML, CSS and JavaScript, no build step, with light and dark themes.

The work became an extended abstract approved at XV CONNEPI 2026, in Fortaleza, and presented at the congress.

Site: https://kelvinoliveiracode.github.io/cloud4all/ · Code: https://github.com/KelvinOliveiraCode/cloud4all

### Card fraud detection

A machine learning pipeline over 284k transactions, with 0.17% fraud in the dataset. The imbalance was handled and three models were compared against a declared criterion. The final model reached ROC AUC 0.94.

Code: https://github.com/KelvinOliveiraCode/deteccao-de-fraudes

### Kodaros

The company I founded with my partner Daniel. We sell AI agents, WhatsApp bots, websites and landing pages, custom systems and automations. The digital-products platform holds eight e-books and six service pages; a three-question diagnostic returns a PDF. The tools run 100% in the browser: 53 calculators and generators, an offline-first PWA and 19 asserts in a jsdom smoke test in CI. The showcase has 50 demos by niche.

Site: https://kodaroslanding.vercel.app/ · Showcase: https://kodarosmostruario.vercel.app/ · Tools: https://kelvinoliveiracode.github.io/kodaros-ferramentas/

### Garimpo

A deals curation with 131 items in the catalogue, published and maintained through 2026. I closed the project in December 2026 to focus on roles and the other products.

## Presentations and workshops

| Event | Work | When |
|---|---|---|
| XV CONNEPI, Fortaleza, Brazil | Extended abstract "Cloud4All Brasil", approved and presented (submission no. 1644648) | Dec 9–11, 2026 |
| VIII SIEPEX, IFPA Ananindeua | Workshop "Harness, Automations and Orchestration: Building and Using AI Agents to Create Emerging Technologies", sole instructor, 2h | Nov 26, 2026 |

## Certifications

310 hours across seven DIO corporate bootcamps in 2026, each with a published final project and a verifiable certificate:

| Bootcamp | Hours | Completed | Verification |
|---|---|---|---|
| AWS · Cybersecurity | 46h | Dec 12, 2026 | [dio.me/certificate/7HXBUUV0](https://www.dio.me/certificate/7HXBUUV0) |
| Santander · Data with Python and AI | 50h | Nov 8, 2026 | [dio.me/certificate/BLMI3G3P](https://www.dio.me/certificate/BLMI3G3P) |
| CI&T · Java AI Copilot | 53h | Sep 11, 2026 | [dio.me/certificate/MF1MLIW4](https://www.dio.me/certificate/MF1MLIW4) |
| Itaú · Java with Artificial Intelligence | 45h | Sep 7, 2026 | [dio.me/certificate/BSZ0F9C2](https://www.dio.me/certificate/BSZ0F9C2) |
| Santander · Excel with AI and Claude | 29h | Aug 23, 2026 | [dio.me/certificate/GVYJJU4L](https://www.dio.me/certificate/GVYJJU4L) |
| Riachuelo · Building Products with AI | 35h | Jul 20, 2026 | [dio.me/certificate/LFLKAR7D](https://www.dio.me/certificate/LFLKAR7D) |
| Bradesco · GenAI, Data & Cyber | 52h | Jul 18, 2026 | [dio.me/certificate/KMAJ7SSK](https://www.dio.me/certificate/KMAJ7SSK) |

Academic event participation: XV CONNEPI 2026 (24h) and VIII SIEPEX 2026 (40h), certificates issued by Even3.

## Where I work

- **Agents and automation:** harnesses, multi-agent orchestration, RAG, MCP, evals, n8n and Claude Code, with anti-hallucination validation.
- **Backend:** REST APIs with Java 21, Spring Boot 3 and Spring AI, design patterns with a purpose, tests and CI.
- **Data and AI:** Python pipelines, machine learning with scikit-learn and XGBoost, dashboards and analysis.
- **Web and product:** React and TypeScript, static sites in plain HTML, CSS and JavaScript, offline-first PWAs, publishing and maintenance.
- **Cybersecurity:** pentesting with CWE-based reporting, detection with MITRE ATT&CK alerts, a 7-rule SIEM, honeypots and LGPD compliance.
- **Networks and infrastructure:** LAN topology, Modbus TCP from scratch, Wi-Fi surveys, three-tier VPCs and infrastructure as code.
- **IT and support:** service desk with SLAs, workstation automation, hash-verified backups and onboarding.

```text
KELVIN OLIVEIRA
+-- agents      OPIN BOT, SelfEvoPI, orchestration, evals
+-- data        fraud detection, churn, KB-search
+-- cyber       pentest 11 CWE, SIEM 7 rules
+-- infra       VPC 3 tiers, Modbus from scratch
+-- backend     Kodapay 6 GoF, Java 21, Spring Boot 3
+-- web         Kodaros, Cloud4All, Garimpo 131 offers
+-- it          service desk, hash-verified backup, onboarding
```

## Lab

<details>
<summary>Project index by area</summary>

- Agents and AI: OPIN BOT, SelfEvoPI, BIA, RAG bank-support agent, ATS résumé generator
- Data: fraud detection, churn analysis, XGBoost default prediction, demand forecasting, KB-search, MLOps drift
- Backend: Kodapay, KodaBudget, OAuth2 and RBAC portal, JavaForge, services marketplace
- Web: Kodaros, Cloud4All, Garimpo, portfolio, Olaria, SlideStage, FinVibe AI
- Cybersecurity: pentest lab, SIEM, honeypot, OWASP Top 10 scanner, header audit, deepfake detector, memory forensics
- Infrastructure: three-tier VPC, Modbus TCP, WiFi survey, energy IoT pipeline, FinOps, Terraform
- IT: service desk, asset inventory, encrypted GFS backup, workstation onboarding

</details>

## Education

- Computer Science, IFPA Ananindeua campus, Jan 2026–Dec 2029, night period.
- Systems Analysis and Development, Uniasselvi, Jan 2026–Jul 2028, night period.
- English B2, upper-intermediate. I read, write and interview in English.

## Contact

- Portfolio: https://kelvinoliveiracode.github.io/portfolio/
- LinkedIn: https://www.linkedin.com/in/kelvin-oliveira-code/
- Email: kelvinrebelosw@gmail.com
- WhatsApp: +55 91 98613-4599
- Ananindeua, PA, Brazil. I work remotely.
