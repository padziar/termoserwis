# ADR-002: Git workflow and GitHub authentication

**Status:** Accepted

## Context
Single-person learning project, developed on two computers (Windows and macOS), with CI/CD planned.

## Options considered
- GitHub Flow: simple, short branches.
- Git Flow: heavy, meant for many parallel releases.
- Trunk-based: needs a mature CI.
- Authentication: SSH or HTTPS with a token.

## Decision
GitHub Flow; HTTPS with a personal access token.

## Reasoning
No parallel releases, and simplicity helps learning. The owner already uses a token. The token is limited to this repository, has an expiry date, lives in the credential manager, never in chat or the repository.

## Consequences
(+) Simple process, every change goes through a PR. (-) The token must be renewed and protected (leak = revoke). Revisit when a second developer or multiple releases appear; SSH may come later.
