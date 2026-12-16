# ADR-012: Data classification per data type

**Status:** Accepted (proposed by Claude, to be reviewed by the owner)

## Context
Stage 3 needs to say how sensitive each kind of data is, so that later
controls (scope checks, field encryption, audit, log masking) have a
reason. The four levels (Public, Internal, Confidential, Strictly
confidential) were agreed in the stage 3 introduction. Open question:
**what do we classify**: whole data types or single fields? The data
model does not exist yet (stage 6).

## Options considered
- A: One level per data type (the 16 rows of the permission matrix).
  Simple and matches the matrix, but treats a ticket number like a
  ticket description and so over-protects or hides the difference.
- B: One level per field. Most precise, but the fields do not exist
  yet; we would invent about a hundred of them now and rewrite the list
  in stage 6.
- C: One level per data type, chosen by its **most sensitive field**,
  with the sensitive fields named where a type mixes levels; field-level
  review for every new model field from stage 6 on.

## Decision
Option C. Plus four usage rules: free text is at least Confidential,
copies (exports, backups) inherit the level, bulk access is treated as
more sensitive than single records, and a new field needs a level in
the same PR. Integrity and availability are rated separately (H/M/L)
next to the confidentiality level.

## Reasoning
We chose C instead of B because the fields are not known before stage 6,
and instead of A because later stages need to know which fields to
encrypt or keep out of logs (for example ticket number vs ticket
description). Rating integrity separately shows why the audit log and the
list of roles need strong protection even though they are not the most
secret data.

## Consequences
(+) Every control in later stages can point to a level and a row. (+)
The document stays aligned with the permission matrix. (-) It must be
reviewed when the data model is created in stage 6. Document:
[docs/security/data-classification.md](../security/data-classification.md).
