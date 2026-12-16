# Data classification

This document says **how sensitive each kind of data is** and which
controls it needs because of that. It is the first part of the stage 3
threat model: later documents (data flow diagram, STRIDE, insider
scenarios) and later stages (authentication, encryption, audit) refer to
the levels defined here.

Related documents: [permission matrix](../permission-matrix.md) (who may
do what), [non-functional requirements](../requirements/non-functional.md)
(NFR), decision record [ADR-012](../adr/ADR-012-data-classification-per-data-type.md).

## 1. Why classify at all

We cannot protect everything with the strongest controls: it would be
slow, expensive and hard to use. Classification answers one question per
data type: **what happens if it leaks, is changed, or is unavailable?**
The answer decides the controls. Every later control can then be
justified with "because this data is level X".

We look at the three properties of the CIA triad separately:

- **Confidentiality (C):** only the right people can read it.
- **Integrity (I):** nobody can change it without permission, and changes
  are visible.
- **Availability (A):** it is there when the work needs it.

The **level** below is about confidentiality. Integrity and availability
are rated in a separate column (H / M / L = high / medium / low), because
some data is not secret but must never be altered (for example the audit
log or the list of roles).

## 2. Levels and baseline controls

Every data type gets the controls of its level. Higher levels include all
controls of the lower ones.

| Level | Meaning: if it leaks... | Examples | Baseline controls |
|---|---|---|---|
| **Public** | ...nothing happens; it is published on purpose. | company name, list of regions, login page | Changed only through reviewed code (integrity). No personal data. |
| **Internal** | ...minor harm; the company would prefer it stays inside. | ticket number and status, technician schedule, skills | Login required. Access by role (permission matrix). HTTPS in transit (NFR-08). |
| **Confidential** | ...real harm to a person or to the company: personal data, business relations. | name, address, phone, e-mail of customers and employees; ticket descriptions | Access by **scope** (own / assigned / team), not only by role (NFR-04). **Masked or left out of application logs** (NFR-21). Bulk reads and exports leave an audit entry. Encrypted backups. Only fictional data in development and tests (NFR-36). |
| **Strictly confidential** | ...serious harm: identity theft, health information, takeover of accounts or the whole system. | PESEL, reason for absence, password hashes, MFA secrets, keys | **Field encryption** or one-way hashing in the database (NFR-01, NFR-09). Narrowest access (one role plus the owner). **Every read and change audited.** **Never in logs**, error messages, URLs or exports. Keys stored separately from data (NFR-10). |

## 3. Rules for using the levels

1. **The most sensitive field decides.** A data type gets the level of
   its most sensitive field. If only some fields are sensitive, the table
   in section 4 names them, so later stages can protect those fields
   more and the rest less.
2. **Free text is at least Confidential.** People write anything into a
   text box ("call after 5 pm, my mother is ill"). Ticket descriptions,
   comments and cancellation reasons are therefore Confidential, even if
   the form was meant for technical details.
3. **Copies inherit the level.** Exports, reports with names, backups,
   caches and test copies of the database have the level of the most
   sensitive data inside them.
4. **Many records together can be more sensitive than one.** One ticket
   status is Internal; a full export of all customers with addresses is
   a ready-made list for a burglar or a competitor. That is why bulk
   reads and exports are audited.
5. **A new field needs a level.** From stage 6 on, every new model field
   is checked against this document in code review. If it does not fit
   any data type here, this document is updated in the same PR.

## 4. Classification of the data types

The 16 data types are the rows of the [permission matrix](../permission-matrix.md#3-matrix).

| # | Data type | Level | C / I / A | Why this level | Controls beyond the baseline | NFR / FR |
|---|---|---|---|---|---|---|
| 1 | **Public page, login form** | Public | L / H / M | Published on purpose. A defaced page or a fake login form would hurt trust, so integrity matters. | Login errors do not reveal whether an account exists. | NFR-07, NFR-03 |
| 2 | **Customer data** (company, contact persons, address, phone) | Confidential | H / M / M | Personal data of private customers and contact persons. Address plus device type tells a thief where expensive equipment is. Company name and NIP alone would be Internal. | Technician sees name, address, phone only for an assigned, open ticket. Phone number is a candidate for field encryption (decided in stage 9). Customer list export audited. | NFR-04, NFR-09, NFR-35 |
| 3 | **Devices** (model, serial number, installation date) | Internal | M / M / M | Technical data with no meaning without the customer. Linked to the customer only by a reference. | If a device ever gets its own installation address, that field is Confidential (rule 1). | – |
| 4 | **Tickets** (content, priority, status) | Confidential | M / H / H | Number, status and priority are Internal. The **description** is free text written by the customer (rule 2). Tickets are the core process, so integrity and availability are high. | Customer sees own tickets only; a foreign ticket ID answers like a missing one (no IDOR). Description never written to logs. | NFR-04, NFR-21 |
| 5 | **Ticket history** (status changes) | Internal | L / H / M | Who changed what and when. Proof of what happened, so **integrity is the key property**. Cancellation reason (free text) is Confidential. | Append-only, no update or delete for anyone, including the database user of the application. | FR-33, NFR-20 |
| 6 | **Technician availability** (available or not, dates) | Internal | L / M / H | Only "unavailable from-to", no reason. Needed every day for assignment. | Returned without any reason field, so the reason cannot leak through the API (see row 7). | – |
| 7 | **Absence reason** (sickness, other) | Strictly confidential | H / M / L | Can be **health data**, a special category of personal data. Nobody in the ticket process needs it. | Field encryption candidate (stage 9). Read only by HR and the employee. Stored separately from availability, so a query for availability cannot touch it by mistake. | NFR-09 |
| 8 | **Leave requests** (vacation) | Confidential | M / M / M | Personal data: when someone is away. A leave type that hints at health or family situation counts as an absence reason (row 7). | Read by the employee, their direct manager (team) and HR only. | NFR-04 |
| 9 | **Employee record** (name, position, department, manager, region) | Confidential | M / H / M | Personal data of employees. Name and region are visible inside the company (consultants see them); the full record is not. Wrong manager or region breaks approvals and assignment, so integrity is high. | Field-limited responses per role (consultant: name and region only; administrator: name and work e-mail only). | NFR-05 |
| 10 | **Employee private data** (PESEL, home address, private phone) | Strictly confidential | H / M / L | PESEL enables identity theft. Home address and private phone alone would be Confidential, but they are kept and protected together with PESEL (rule 1). | Field encryption (NFR-09). HR and the employee only. Administrator and database administrator see ciphertext only. Every read audited. | NFR-09, NFR-10, NFR-34 |
| 11 | **Technician skills and regions** | Internal | L / H / M | Not secret, but a wrong skill sends an unqualified technician to a heat pump. | Changes by the service manager (team) and HR only; changes audited. | – |
| 12 | **User accounts and roles** (login, e-mail, role, active flag) | Confidential | M / **H** / H | The e-mail and login are personal data. **Integrity is critical**: changing a role is privilege escalation. Without accounts nobody can work. | Every role change audited. Administrator cannot change their own role. Customer accounts can never get an employee role. | NFR-15, NFR-22 |
| 13 | **Own password and MFA settings** (password hash, TOTP secret, reset tokens) | Strictly confidential | H / H / M | A leaked hash can be cracked offline; a leaked TOTP secret or reset token is a direct account takeover. | Password only as an Argon2 hash (NFR-01). TOTP secret encrypted. Reset tokens single use and short-lived. Never readable by anyone, including the administrator. Never logged. | NFR-01, NFR-02, NFR-03 |
| 14 | **Audit log** | Confidential | M / **H** / M | Contains who did what, when and from which IP address: personal data about employees. Its value is **integrity**: an audit log that can be edited proves nothing. | Append-only (NFR-20). Read by the auditor only. Stores **references** to sensitive records, never their values (no PESEL, no reason for absence in an audit entry). | NFR-20, NFR-21, NFR-22 |
| 15 | **Reports** (tickets by status, priority, technician) | Internal / Confidential | L / M / L | Counts by status or priority are Internal. A report per named technician is data about an employee's performance, so Confidential. The auditor gets aggregated counts only. | Per-technician reports for the service manager only. | – |
| 16 | **Report export (CSV)** | Inherits (at least Confidential) | M / M / L | A file leaves the system and its controls (rule 3). | Export only of what the user can read (FR-63). Every export audited. Protection against CSV formula injection (stage 11). | FR-63 |

## 5. Assets outside the matrix

These are not business data that a role reads on screen, but they must
be classified too, because an attacker would go for them first.

| Asset | Level | Why | Controls |
|---|---|---|---|
| Secrets and keys (Django `SECRET_KEY`, database password, encryption keys, API tokens) | Strictly confidential | Whoever has them can forge sessions, read the database or decrypt fields. | Environment variables only, never in the repository or image (NFR-13). Encryption keys separate from the data and rotatable (NFR-10). A leaked secret is revoked first, then removed from history. |
| Application logs | Internal | Needed for debugging and incidents. | Must not contain Confidential or Strictly confidential values in plain text (NFR-21). This is what keeps them Internal. |
| Database backups | Strictly confidential | Hold everything above (rule 3). | Encrypted, access limited to operations, restore tested (NFR-44, stage 14). |
| Source code and documentation | Public | The repository is public on purpose. | Integrity through the `protect-main` ruleset and PR review (ADR-004). Contains no secrets and no real data. |

## 6. Summary in one picture

```mermaid
flowchart LR
    P["Public<br/>public page, regions,<br/>source code"]
    I["Internal<br/>devices, ticket history,<br/>availability, skills, logs"]
    C["Confidential<br/>customers, tickets, leave,<br/>employee record, accounts,<br/>audit log, exports"]
    S["Strictly confidential<br/>absence reason, PESEL and<br/>private data, passwords and MFA,<br/>secrets and keys, backups"]
    P --> I --> C --> S
```

Read left to right: more harm if it leaks, so more controls and fewer
people with access.

## 7. What this means for later stages

- **Stage 6 (data model):** absence reason and employee private data
  live in their own tables, separate from availability and the employee
  record, so access and encryption can be applied to them alone.
- **Stage 7 (authentication):** roles that reach Strictly confidential
  data (HR, administrator) need MFA (NFR-02).
- **Stage 9 (encryption):** final list of encrypted fields. Candidates
  from this document: PESEL, home address, private phone, absence reason,
  TOTP secret, customer phone.
- **Stage 11 (audit):** audit entries for every read of Strictly
  confidential data and every bulk read or export of Confidential data.
- **Stage 15 (privacy):** retention periods per data type, starting
  from this table.
