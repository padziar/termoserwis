# ADR-007: Format of issue templates

**Status:** Accepted

## Context
Issues and PRs should always contain the needed information.

## Options considered
- Markdown templates: simple, enforce less.
- YAML issue forms: required fields, harder syntax.

## Decision
Markdown templates; blank issues disabled.

## Reasoning
A single-person project does not need enforced fields, and simplicity helps learning.

## Consequences
(+) Easy to edit. (-) Nothing blocks empty fields. Revisit when other people start filing issues.
