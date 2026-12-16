# ADR-008: Where requirements live

**Status:** Accepted (owner's choice)

## Context
Requirements must be visible in the repository, with IDs and priorities, linkable to Issues and tests.

## Options considered
- One `docs/REQUIREMENTS.md`: simple, grows large.
- Two files in `docs/requirements/`: tidy.
- GitHub Issues only: requirements get lost, recruiters do not see them.

## Decision
`docs/requirements/functional.md` and `docs/requirements/non-functional.md`.

## Reasoning
Order, and security NFRs do not get lost among many functional requirements.

## Consequences
(+) Order, visible in the repository. (-) Two files to maintain. IDs (FR-xx, NFR-xx) are permanent and never reused.
