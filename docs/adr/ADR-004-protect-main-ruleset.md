# ADR-004: Protection of the main branch

**Status:** Accepted

## Context
`main` must always work and every change must go through a Pull Request.

## Options considered
- No protection: rely on discipline.
- Classic branch protection.
- GitHub rulesets.

## Decision
Ruleset `protect-main`: PR required, deletion and force push blocked, 0 required approvals.

## Reasoning
A ruleset protects against our own mistakes. 0 approvals because the project has one person, who cannot approve their own PR.

## Consequences
(+) Nothing reaches `main` without a PR; required CI checks will be added in stage 13. (-) Every small change needs a branch and a PR.
