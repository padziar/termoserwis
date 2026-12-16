# Roadmap

The project is built **one stage at a time**. Each stage ends with an
artifact, a version tag and a defense question (what the owner must be
able to explain without notes). Inside a stage, each task is one branch
and one Pull Request.

Status: ✅ closed · 🟡 in progress · ⬜ not started

| Stage | Topic | Status | Tag |
|---|---|---|---|
| 0 | Fictional company and scope | ✅ | – |
| 1 | Git, remote repository, way of working | ✅ | v0.1.0 |
| 2 | Requirements, processes, role wireframes | ✅ | v0.2.0 |
| 3 | Data classification and threat modeling | 🟡 | v0.3.0 |
| 4 | Architecture | ⬜ | v0.4.0 |
| 5 | Application skeleton in Docker | ⬜ | v0.5.0 |
| 6 | Database and data modeling (key stage) | ⬜ | v0.6.0 |
| 7 | Identity, authentication, authorization | ⬜ | v0.7.0 |
| 8 | API and business logic | ⬜ | v0.8.0 |
| 9 | Encryption and key management (key stage) | ⬜ | v0.9.0 |
| 10 | Browser-side security | ⬜ | v0.10.0 |
| 11 | Audit, logging, reports | ⬜ | v0.11.0 |
| 12 | Tests and quality | ⬜ | v0.12.0 |
| 13 | CI/CD | ⬜ | v0.13.0 |
| 14 | Deployment, operations, incidents | ⬜ | v0.14.0 |
| 15 | Data privacy in practice (light) | ⬜ | v0.15.0 |
| 16 | AI feature (last functional stage) | ⬜ | v0.16.0 |
| 17 | Final documentation and defense | ⬜ | v1.0.0 |

## Closed stages (short)

- **Stage 0:** company TermoSerwis and concept "tickets + employee
  availability + customer portal" (ADR-001).
- **Stage 1** (v0.1.0): repo init, `.gitignore`, MIT license, README
  skeleton, `protect-main` ruleset (PR #1); `docs/CONTRIBUTING.md`
  (PR #2); README in English (PR #3); PR and Issue templates (PR #4).
  ADR-002 to ADR-007.
- **Stage 2** (v0.2.0): functional (38 FR) and non-functional (37 NFR)
  requirements (PR #5), user stories + Issues #6 to #22 (PR #23),
  process diagrams (PR #24), permission matrix (PR #25), 19 wireframes
  (PR #26), README links (PR #27). ADR-008 to ADR-011. Done by Claude
  on the owner's request; the owner has not yet answered the stage 2
  check questions (open item, see below).

## Stage 3: Data classification and threat modeling

Goal: know what we protect, from whom, and why. Every later security
control (login, encryption, audit) gets a reason ("because threat X").

Concepts: CIA triad; asset, threat, vulnerability, risk; data
classification levels; data flow diagram (DFD) and trust boundaries;
STRIDE; insider threat (malicious, negligent, compromised account);
least privilege, defense in depth, separation of duties; risk =
likelihood (1 to 3) × impact (1 to 3) and the four responses (reduce,
avoid, transfer, accept).

Classification levels (agreed in the stage 3 introduction):

| Level | Example | Controls |
|---|---|---|
| Public | company name, list of regions | integrity only |
| Internal | ticket number and status, technician schedule | login required, access by role |
| Confidential | name, address, phone, e-mail of customers and employees | access by scope (own / assigned), masked in logs, audit of bulk reads |
| Strictly confidential | PESEL, reason for absence, password hashes, keys and secrets | field encryption, narrowest access, full audit, never in logs |

| Task | Branch | Result | Status |
|---|---|---|---|
| 3.1 Data classification | `docs/data-classification` | level and required controls for each of the 16 data types in the permission matrix | ✅ |
| 3.2 Data flow diagram | `docs/threat-model-dfd` | DFD with trust boundaries (Mermaid) | ⬜ |
| 3.3 STRIDE | `docs/threat-model-stride` | threat register with risk scores and controls | ⬜ |
| 3.4 Insider scenarios | `docs/insider-threat-scenarios` | 3 to 4 insider scenarios and defenses | ⬜ |
| 3.5 Threats to backlog | `docs/security-backlog` | high risks mapped to NFRs and new GitHub Issues (text for the owner to create) | ⬜ |

Done when: the documents are merged and linked from the README "For
developers" section, the stage summary exists, the owner answers the
defense question, and tag v0.3.0 is created.

Defense question: "What are the 3 biggest threats, including one from an
employee, and how do you limit them?"

## Later stages (outline; plan details only when the stage starts)

- **4 Architecture:** modular monolith vs microservices, layers, REST,
  C4 levels 1 and 2, frontend choice (templates/HTMX vs React), one app
  or separate customer portal. Defense: "Why a modular monolith for a
  company this size?"
- **5 Docker skeleton:** `build/docker-django-skeleton`,
  `build/docker-compose-postgres`, `chore/env-configuration`,
  `docs/readme-how-to-run`. Defense: "What happens to the data when I
  delete the container? Why a volume?"
- **6 Data model:** ERD, models per module (`feat/client-model`,
  `feat/employee-model`, `feat/ticket-model`, `feat/seed-fake-data`),
  3NF, constraints, transactions, race conditions, migrations, Faker
  data. Defense: "What is ACID and where is a transaction essential?"
- **7 Auth:** Argon2, sessions vs JWT, TOTP MFA for HR and admin, rate
  limiting, RBAC with object scope, IDOR tests, account lifecycle,
  separate customer portal login. Defense: "A customer changes the
  ticket ID in the URL. What happens?"
- **8 API and logic:** DRF, validation (PESEL, NIP), role-aware
  serializers, ticket state machine, leave approval, technician
  suggestion, SLA, OpenAPI. Defense: "Why must validation and
  permission checks be on the server?"
- **9 Encryption:** encoding vs hashing vs encryption, TLS via reverse
  proxy, field encryption, envelope encryption, key rotation, blind
  index. Defense: "The DBA dumps the customer table. What do they see?"
- **10 Browser security:** XSS, CSRF, cookies, CSP, CORS, headers, safe
  uploads, OWASP ZAP in a container.
- **11 Audit and reports:** append-only audit log, auditor view, 2
  reports, safe CSV/PDF export.
- **12 Tests and quality:** test pyramid, per-role permission tests,
  coverage, bandit, pip-audit, image scan.
- **13 CI/CD:** GitHub Actions: lint, tests, scans, image build;
  required checks before merge.
- **14 Deployment:** gunicorn + nginx, secrets in production,
  monitoring, backups and restore test, incident runbook, HTTPS online.
- **15 Privacy:** retention, "export my data", anonymisation vs deletion
  (what must stay for tickets and audit).
- **16 AI:** for example ticket classification or technician suggestion
  with reasoning; the manager approves; masking of personal data,
  prompt injection, OWASP Top 10 for LLM.
- **17 Final docs and defense:** polished README, demo accounts,
  screenshots, release v1.0.0, demo video.

Proposed additions from the job market review (Nov 2026; not scheduled
yet, decide with the owner when the related stage starts): a small
FastAPI service next to Django (for example notifications or the AI
service), Redis + Celery for background jobs (SLA, notifications),
monitoring (Prometheus + Grafana in compose), cloud deployment with
Terraform, a bonus Kubernetes stage (kind/minikube, Helm).

## Open items

- Stage 2 check questions not answered by the owner yet. Suggest
  "przepytaj mnie" on stage 2 before or during stage 3.
- Merged remote branches from stages 1 and 2 still exist on GitHub. The
  owner can delete them or enable "Automatically delete head branches"
  (Settings → General).
- Open design questions: service manager scope (all tickets vs region),
  admin "break glass" procedure, GitHub Projects board (optional).

## Progress log

Newest entry at the top. Update it in the last commit of every task:
date, task, branch, status, next step.

- 2026-12-16 · Task 3.1 Data classification · `docs/data-classification`
  · done, waiting for the owner's PR and merge.
  `docs/security/data-classification.md` (16 data types + 4 extra
  assets, C/I/A rating, usage rules), ADR-012, README link.
  **Next:** task 3.2 Data flow diagram (`docs/threat-model-dfd`).
- 2026-12-16 · Setup · `CLAUDE.md`, `docs/ROADMAP.md`, `docs/adr/`,
  `.claude/settings.json` added so Claude Code can continue on its own.
  **Next:** task 3.1 Data classification (`docs/data-classification`).
- 2026-12-01 · Stage 3 started: introduction and theory only (CIA,
  classification levels, DFD, STRIDE, insider threat, risk). No task
  branch yet.
- 2026-12 · Stage 2 closed, tag v0.2.0.
- 2026-11 · Stage 1 closed, tag v0.1.0.
