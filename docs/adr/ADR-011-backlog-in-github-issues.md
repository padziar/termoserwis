# ADR-011: Backlog in GitHub Issues

**Status:** Accepted with an open point (proposed by Claude, to be reviewed by the owner)

## Context
The backlog should be visible on GitHub and linked to branches and PRs.

## Options considered
- Issues with labels + overview in `docs/requirements/user-stories.md`.
- Only a file in the repository.
- Issues + GitHub Projects board.

## Decision
Issues #6 to #22 with acceptance criteria and labels (`user story`, `priority: ...`, `area: ...`), plus the overview file. No Projects board yet.

## Reasoning
Issues allow tracking and closing work from a PR (`Closes #N`). A board is a convenience, not a necessity.

## Consequences
(+) A real backlog. (-) No board view until the owner creates one. Should and Could requirements have no Issues yet.
