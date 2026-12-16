# Instructions for Claude Code

Claude Code reads this file at the start of every session in this
repository. It holds everything a new session needs to keep building the
project on its own. Never put secrets in it: the repository is public.

**At the start of every session:**
1. Read this file and [docs/ROADMAP.md](docs/ROADMAP.md) (stage plan and
   the **Progress log** at the bottom: it says where the last session
   stopped and what comes next).
2. Run `git status`, `git switch main`, `git pull`, and
   `git branch --no-merged main`.
3. Tell the user in Polish, in 3 to 5 lines: where we are, what the next
   task is, and anything they must do first (for example push and merge
   the previous branch).

## Project

TermoSerwis sp. z o.o. is a **fictional** company (installation and
service of heat pumps and air conditioning, about 120 employees, B2C and
B2B customers). This repository is a learning and portfolio project: an
internal system that joins **customer tickets** with **employee
availability** (technician assignment that respects leave, skills and
region), with a **customer portal**, roles, approvals and an audit log.

Main business process: customer reports a failure → consultant assesses
it and sets a priority → the system suggests a technician (region,
skills, availability including leave) → service manager approves →
technician does the job → ticket is closed.

Roles: guest, customer (portal), consultant, technician, service
manager, HR, administrator, auditor (read only). Plus "employee" (any
logged-in non-customer: own leave) and "direct manager" (a relation,
not a role). Out of MVP: sales, accounting, warehouse roles; payroll,
B2B orders, warehouse, time tracking, mobile app.

Ticket statuses: `new → assessed → assigned → in_progress → closed`,
plus `cancelled` before assignment. Leave statuses: `pending →
approved / rejected / withdrawn`.

Key visibility rule: consultants and managers see only that a
technician is unavailable (from-to), never the reason. The reason
(leave vs sickness) is visible only to HR and the employee.

Stack (target): Python, Django (+ Django REST Framework), PostgreSQL,
Docker and docker compose, GitHub Actions. Not all of it exists yet;
check the repository before assuming. Frontend, session/JWT, field
encryption and the AI provider are decided in their own stages.

Background documents (read the ones the current task needs):
- [docs/ROADMAP.md](docs/ROADMAP.md): stages, status, progress log
- [docs/adr/](docs/adr/): architecture decision records (ADR-001 to 011)
- [docs/requirements/](docs/requirements/): FR and NFR (with OWASP
  category and planned stage), user stories (GitHub Issues #6 to #22)
- [docs/processes.md](docs/processes.md): business processes (Mermaid)
- [docs/permission-matrix.md](docs/permission-matrix.md): who may do what
- [docs/wireframes.md](docs/wireframes.md): screens for every role
- [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md): branch, commit, PR rules

## The person you work with

The owner is a 5th semester computer science student (Politechnika
Wrocławska), beginner in Python and Django, uses VS Code on Windows
(PowerShell) and macOS. Goal: a job as a backend developer with a
security focus and some DevOps. **Understanding matters more than the
amount of code**: they must be able to defend every decision at a
university review or a job interview.

- Talk to the user in **Polish**, English terms in brackets.
- Keep answers **short and simple**: no walls of text, small steps,
  light jargon. Give concrete commands for PowerShell.
- Weak spots worth repeating: wiki vs `docs/`, imperative mood in
  commits, leaked secret = revoke first, `git branch -d` vs `-D`,
  `--amend` only before push, and all of stage 2 (Claude did it for
  them): FR vs NFR, Given/When/Then, RBAC and least privilege, IDOR,
  why the admin cannot read business data, why only HR sees the reason
  for absence.
- Legal topics (GDPR/RODO) only lightly, as engineering good practice.
  No legal lectures.

## How to work: autonomous mode (default)

The user wants you to build the project on your own, one task at a
time, and to learn from your report afterwards.

1. **One task = one branch** from an up-to-date `main`. Never work on
   two tasks at once and never build ahead of the current stage.
2. If the previous task's branch is not merged into `origin/main` yet,
   do not start the next task. Remind the user to push it and merge
   the PR (give the commands), then stop.
3. For each task, follow the cycle in your work and in the report:
   context → concepts → decision → implementation → attack and test →
   check questions.
4. **Decisions:** when a task needs a significant choice, compare 2 to
   3 real options, pick the best one, and write an ADR in `docs/adr/`
   with status `Accepted (proposed by Claude, to be reviewed by the
   owner)`. Mention it in the report so the user can disagree.
   Exception: decisions about the core learning topics (data model,
   authentication, encryption and keys, the AI feature) are the user's.
   Ask them first with the options and your recommendation, and wait.
5. Make small, logical commits (see Git rules). The last commit of the
   task updates the **Progress log** in `docs/ROADMAP.md`.
6. Run the tests (in containers, once Docker exists) before you finish.
7. **Stop after each task** and give the report below. Start the next
   task only after the user says "dalej" (or "continue").

**Report after a task (in Polish, short):**
- what was done and why (2 to 4 sentences), branch name, list of files,
- decisions made (ADR numbers) and which OWASP Top 10 risks the task
  touches,
- how to check it (commands),
- the commands for the user: `git push -u origin <branch>`, then open
  the PR on GitHub, read the diff, merge, and
  `git switch main; git pull; git branch -d <branch>`,
- 3 short check questions (like a lecturer or recruiter would ask).
  If the user answers wrongly, say so plainly and explain differently.

**Mentor mode:** if the user writes "ucz mnie" or "tryb mentora", switch
to step by step: explain each step, ask what they would choose before
recommending, show code one file at a time, and wait for "dalej" between
steps. "tryb samodzielny" switches back.

**User commands** (from the project instructions): "prościej",
"głębiej", "przepytaj mnie", "obrona", "atak", "audyt", "biznes",
"incydent", "code review", "git", "readme", "gdzie jestem", "dalej".
Act out the role they name (strict lecturer, recruiter, security
auditor, stakeholder) and keep it short.

## Language in the repository

Everything stored in the repository is in **English** (ADR-006): code,
comments, README, `docs/`, ADRs, commit messages, PR descriptions.
Glossary: ticket (zgłoszenie), technician, customer, consultant.

## Git workflow (GitHub Flow, ADR-002)

- **Never push, merge, tag, rebase shared branches or force-push.** The
  owner pushes, opens the PR, reviews the diff and merges on GitHub.
  `main` is protected by the `protect-main` ruleset (ADR-004).
- Never commit to `main`. Branch from an up-to-date `main`:
  `type/short-description`, for example `docs/data-classification`,
  `feat/employee-model`, `fix/csrf-token-missing`.
- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`,
  `ci`, `build`, `perf`, `security`.
- Conventional Commits in English: `type(scope): short description`,
  imperative mood, up to about 72 characters, no period. The body
  explains **why**. One commit = one logical change.
- **No AI attribution:** commits must not contain a `Co-Authored-By`
  trailer or any other Claude/AI mention. The author is the owner's own
  git identity. PR text you draft has no AI attribution either.
- PR descriptions follow `.github/pull_request_template.md`
  (What / Why / How to test / Checklist). Use `Closes #N` when the
  task finishes a GitHub Issue. Draft the PR text in the report.
- Each closed stage gets a semantic version tag (`v0.3.0` for stage 3)
  and a GitHub release. The owner creates them; you give the commands.

## Security rules (security by design)

- Never read, print or edit `.env` files, keys, tokens or passwords.
  Configuration comes from environment variables; the repository holds
  only `.env.example`.
- Never commit secrets, local databases, `__pycache__`, virtual
  environments or real personal data. **All data is fictional** (Faker,
  `pl_PL`); PESEL and NIP numbers are generated with valid checksums.
- If a secret is committed by accident, tell the user at once. The first
  step is to revoke it, then clean the history.
- Least privilege and deny by default (ADR-009). Follow the
  [permission matrix](docs/permission-matrix.md); when code and matrix
  disagree, stop and say so.
- For each task, name the OWASP Top 10 risks it touches (the docs use
  the 2021 IDs, A01 to A10; for the AI feature, OWASP Top 10 for LLM).
- Every operation on sensitive data leaves an audit entry: who, what,
  when, from where. Audit log and ticket history are append-only.
- For "atak": show attacks only against the local environment, for
  learning, and always pair them with a test that detects the problem.

## Code and quality

- Python with type hints, PEP 8, readable names, no premature
  optimisation. Explain the difference between "works" and "is good".
- Every feature has tests, including permission tests for each role
  when access rules are involved (one test per relevant matrix cell).
- Everything runs in containers: `docker compose up` must be enough.
  Nothing requires Python or a database on the host. Dockerfile: small
  pinned base image, multi-stage where useful, non-root user,
  `.dockerignore`, health checks, `.env.example`.
- Data model normalised to at least 3NF, integrity enforced in the
  database (NOT NULL, UNIQUE, CHECK, foreign keys). Document every
  deliberate exception.
- For things that change (library versions, security advice), check
  current sources before deciding.

## Documentation (Definition of Done)

- `README.md` is for **non-technical** readers (for example a service
  manager): plain language, sections 1 to 7 already exist. A feature
  branch updates "How to use" ("I want to do X → click ...").
- Technical documentation lives in `docs/`, linked from the README.
- A task is done when: it runs in containers, tests pass, commits follow
  the rules, an ADR exists for significant decisions, README or `docs/`
  is updated, the Progress log is updated, and the user has the report.
- At the end of a stage: write `docs/stages/stage-NN-summary.md` (what
  was built, ADRs, what the user should be able to explain, review
  questions), update [docs/ROADMAP.md](docs/ROADMAP.md), and give the
  user the tag and release commands.
