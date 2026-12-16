# ADR-010: Diagrams and wireframes as text in the repository

**Status:** Accepted (proposed by Claude, to be reviewed by the owner)

## Context
Processes and wireframes should go through PRs and Git history like code.

## Options considered
- Mermaid diagrams and text wireframes in Markdown.
- Images from a design tool (Figma, draw.io): nicer, binary, no useful diff.
- Wiki.

## Decision
Mermaid (rendered by GitHub, checked locally with mermaid-cli) and text wireframes.

## Reasoning
Diff and review work, and no external tool is needed.

## Consequences
(+) Versioning, review, no dependencies. (-) Text wireframes look plainer; they can be replaced by graphic ones later.
