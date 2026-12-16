# ADR-009: Permission model

**Status:** Accepted (proposed by Claude, to be reviewed by the owner)

## Context
8 roles and sensitive data (employee personal data, reasons for absence, customer data). We need a clear, testable access model.

## Options considered
- RBAC with fixed roles + object scope (own / assigned / team).
- RBAC configurable by the administrator: flexible, easy to misconfigure.
- ABAC: most flexible, hard to test and explain.

## Decision
Fixed-role RBAC with object scope. Deny by default. The administrator manages accounts and roles but cannot read business data or the audit log, and cannot change their own role. Only HR and the employee see the reason for absence. Ticket history and audit log are append-only.

## Reasoning
Simpler to test and defend than configurable RBAC; ABAC is overkill for 8 roles. Separation of duties limits damage when one account is taken over.

## Consequences
(+) Every matrix cell becomes a test. (-) A new role needs a code change. Open: admin 'break glass' procedure; service manager scope (all tickets vs region).
