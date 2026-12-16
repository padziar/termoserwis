# ADR-005: Where the contribution rules live

**Status:** Accepted

## Context
One place for branch, commit and PR rules that follows the same review rules as code.

## Options considered
- `CONTRIBUTING.md` in the root: visible, clutters the root.
- `docs/CONTRIBUTING.md`: tidy, needs a README link.
- GitHub wiki: outside the repository, no PR, review or history.

## Decision
`docs/CONTRIBUTING.md`, linked from the README. GitHub also recognises the file in `docs/`.

## Reasoning
All technical documentation lives in `docs/`, and the rules must be versioned and reviewed through PRs.

## Consequences
(+) Rules are versioned and reviewed. (-) The README link must be kept up to date.
