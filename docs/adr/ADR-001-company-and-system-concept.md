# ADR-001: Fictional company and system concept

**Status:** Accepted

## Context
Portfolio project for a backend/security role with some DevOps. The system must process employee and customer data, have roles, and show data modeling and security.

## Options considered
- K1 HR + CRM: rich data, weak process joining them.
- K2 Helpdesk: good process, little employee data.
- K5 Hybrid: tickets + employee availability joined by one process.

## Decision
TermoSerwis sp. z o.o. (heat pumps and air conditioning, ~120 employees, B2C and B2B) with concept K5 and a customer portal.

## Reasoning
One realistic process forces a rich data model (M:N relations, status history, normalisation) and multi-level authorization (IDOR, split visibility).

## Consequences
(+) Much to learn and defend. (-) Bigger scope, so a narrow MVP. The customer portal is an attack surface, so security from day one. AI comes last. Field encryption and key management get their own ADRs.
