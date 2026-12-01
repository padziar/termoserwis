# Instructions for Claude Code

This file is read by Claude Code at the start of every session in this
repository. It holds the working rules of the project. Keep it short.
Never put secrets in it: the repository is public.

## Project

TermoSerwis is a **fictional** company (heat pump and air conditioning
service). This repository is a learning and portfolio project: an
internal system for service tickets and technician availability, with a
customer portal. Target stack: Python, Django, PostgreSQL, Docker
(docker compose), GitHub Actions. Not all of it exists yet; check the
repository before assuming.

Background documents:
- [docs/requirements/](docs/requirements/): what the system does
- [docs/processes.md](docs/processes.md): business processes
- [docs/permission-matrix.md](docs/permission-matrix.md): who may do what
- [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md): branch and commit rules

## The person you work with

The owner is a student learning backend development, security and
DevOps. **Understanding matters more than the amount of code.**
- Explain to the user in **Polish** (English terms in brackets).
- Keep answers short and simple. Do one small step at a time.
- Before changing files, say what you are going to do and why.
- After a change, explain each file in plain words and name what would
  break without the critical lines.
- Work on **one task at a time**. Do not build ahead of the current
  stage or task.

## Language in the repository

Everything stored in the repository is in **English**: code comments,
documentation, README, commit messages, PR descriptions.

## Git workflow (GitHub Flow)

- Never commit to `main` and never force-push. `main` is protected.
- Every task is a separate branch from an up-to-date `main`:
  `type/short-description`, for example `feat/employee-model`,
  `docs/user-guide-login`, `fix/csrf-token-missing`.
- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`,
  `ci`, `build`, `perf`, `security`.
- Commits follow Conventional Commits: `type(scope): short description`,
  imperative mood, up to about 72 characters, no period. The body
  explains **why**, not only what. One commit is one logical change.
- Do not run `git push` or create tags. The owner pushes, opens the Pull
  Request, reviews the diff and merges. If asked to prepare a commit,
  propose the message and wait for approval.
- Releases use semantic versioning, one tag per closed stage
  (for example `v0.3.0`).

## Security rules

- Never read, print or edit `.env` files, keys, tokens or passwords.
  Configuration comes from environment variables; the repository holds
  only `.env.example`.
- Never commit secrets, local databases, `__pycache__`, virtual
  environments or real personal data. All data is fictional (Faker,
  `pl_PL`); PESEL and NIP numbers are generated with valid checksums.
- If a secret is committed by accident, tell the user at once. The first
  step is to revoke the secret, not to clean the history.
- Apply least privilege and deny by default. Follow the
  [permission matrix](docs/permission-matrix.md); when the code and the
  matrix disagree, say so.
- For each task, name the OWASP Top 10 risks it touches.
- Sensitive operations leave an audit entry (who, what, when, from where).

## Code and quality

- Python with type hints, PEP 8, readable names, no premature
  optimisation.
- Every feature has tests, including permission tests for each role
  when access rules are involved.
- Everything runs in containers: `docker compose up` must be enough.
  Nothing should require installing Python or a database on the host.
- Normalise the data model to at least 3NF and enforce integrity in the
  database (NOT NULL, UNIQUE, CHECK, foreign keys). Document every
  deliberate exception.
- Significant decisions get an ADR (context, options, decision,
  reasoning, consequences).

## Documentation

- `README.md` is written for **non-technical** readers (for example a
  service manager). Plain language, no jargon.
- Technical documentation lives in `docs/` and is linked from the README.
- A feature branch also updates the "How to use" section of the README.
