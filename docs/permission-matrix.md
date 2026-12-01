# Permission matrix (role × data × operation)

This document says **who may do what with which data**. It is the
specification for authorization (stage 7), and the source of the
permission tests (stage 12). If the code and this document disagree,
one of them is a bug.

Principles:

1. **Least privilege.** A role gets only what its work requires.
2. **Deny by default.** What is not allowed here is forbidden.
3. **Object-level checks.** "A customer can read tickets" really means
   "a customer can read *their own* tickets". The scope is part of the
   permission.
4. **Separation of duties.** The person who administers accounts does
   not read business data, and the person who reads the audit log cannot
   change it.
5. **Server-side enforcement.** The interface may hide buttons, but only
   the server decides (OWASP A01: Broken Access Control).

## 1. Roles

| Role | Who | Notes |
|------|-----|-------|
| Guest | Anyone not logged in | Sees the public page and the login form only. |
| Customer | A person from a customer company or a private customer | Logs in to the customer portal only. |
| Consultant | Customer service office employee | Handles customers and tickets. |
| Technician | Field service employee | Works only on tickets assigned to them. |
| Service manager | Manages technicians and assignments | Approves assignments; also approves leave of direct reports. |
| HR | Human resources employee | Employee records, absences. MFA required. |
| Administrator | IT employee | Manages accounts and roles; **no access to business data**. MFA required. |
| Auditor | Internal or external auditor | Read-only access to the audit log and ticket history. |

Two more notions are used below:

- **Employee**: any logged-in person who is not a customer. Every
  employee can submit their own leave request and see their own profile.
- **Direct manager**: not a separate role, but a relationship ("this
  person is my manager" in the employee record). A service manager is
  the direct manager of technicians; other employees can also be
  managers of someone.

## 2. Notation

| Symbol | Meaning |
|--------|---------|
| C / R / U / D | Create / Read / Update / Delete |
| A | Approve or assign |
| `-` | No access |
| (own) | Only records that belong to the user |
| (assigned) | Only tickets assigned to the technician |
| (team) | Only direct reports |
| (limited) | Only the listed fields |

"Delete" is rare on purpose: most data is deactivated or archived, not
removed, so history stays intact (see section 5).

## 3. Matrix

| Data | Guest | Customer | Consultant | Technician | Service manager | HR | Administrator | Auditor |
|------|-------|----------|------------|------------|-----------------|----|---------------|---------|
| **Public page, login form** | R | R | R | R | R | R | R | R |
| **Customer data** (company, contact persons, address, phone) | - | R (own) | C R U | R (assigned: name, address, phone) | R | - | - | - |
| **Devices** | - | R (own) | C R U | R (assigned) | R | - | - | - |
| **Tickets** (content, priority, status) | - | C, R (own), U (cancel own, only while new) | C R U (priority, details, cancel) | R (assigned), U (status) | R, A (assign), U (cancel) | - | - | - |
| **Ticket history** (status changes) | - | R (own, status and time only) | R | R (assigned) | R | - | - | R |
| **Technician availability** (available or not, dates) | - | - | R | R (own) | R | R | - | - |
| **Absence reason** (sickness, other) | - | - | - | R (own) | - | C R U | - | - |
| **Leave requests** (vacation) | - | - | C, R (own) | C, R (own) | C, R (own), R A (team) | C R (own), R (all) | C, R (own) | C, R (own) |
| **Employee record** (name, position, department, manager, region) | - | - | R (limited: name, region) | R (own) | R (team) | C R U | R (limited: name, work e-mail) | - |
| **Employee private data** (national ID, home address, private phone) | - | - | - | R (own) | - | C R U | - | - |
| **Technician skills and regions** | - | - | R | R (own) | R U (team) | R U | - | - |
| **User accounts and roles** | - | - | C (customer accounts only) | - | - | - | C R U (deactivate) | - |
| **Own password and MFA settings** | - | U (own) | U (own) | U (own) | U (own) | U (own) | U (own) | U (own) |
| **Audit log** | - | - | - | - | - | - | - | R |
| **Reports** (tickets by status, priority, technician) | - | - | - | - | R | - | - | R (aggregated) |
| **Report export (CSV)** | - | - | - | - | A | A | - | - |

Notes to the table:

- **Export**: a user can export only what they can already read. Export
  never widens access (FR-63).
- **Reports for the auditor** are aggregated (counts), not lists of
  people.
- **Employee private data** is the data that will be encrypted in the
  database (NFR-09). Only HR reads it; everyone else, including the
  administrator and the database administrator, gets no plain text.
- **Customer accounts** (FR-06): a consultant can create a login for a
  customer, but never an employee account and never assign a role.
- **Own password and MFA settings**: nobody, including the
  administrator, can read a password. An administrator can only start a
  reset.
- Customer data for a technician is limited to what is needed to arrive
  and call: name, address, phone of the customer **of the assigned
  ticket**. When the ticket is closed, that access ends.

## 4. Ticket status changes: who may do what

Matches the status diagram in [processes.md](processes.md) (FR-33).

| Change | Who | Condition |
|--------|-----|-----------|
| (create) → new | Customer, Consultant | Customer only for own devices. |
| new → assessed | Consultant | Priority must be set. |
| new → cancelled | Customer (own), Consultant | Before assessment. |
| assessed → assigned | Service manager | Technician must be available and qualified, or the manager overrides the suggestion. |
| assigned → assigned (change technician) | Service manager | Status stays; history records the change. |
| assessed, assigned → cancelled | Consultant, Service manager | A reason is required. |
| assigned → in progress | Technician (assigned) | Only the assigned technician. |
| in progress → closed | Technician (assigned) | Description of work required. |

Every other transition is **forbidden for everyone**, including the
administrator. Every allowed transition writes a history entry and, for
sensitive changes, an audit entry.

## 5. Rules that a table cannot show

1. **What an unavailable technician looks like.** Consultants, managers
   and HR see "unavailable on these dates". Only HR (and the employee)
   see the reason. This keeps medical information out of the ticket
   process.
2. **Nothing is hard-deleted from tickets, ticket history or the audit
   log.** Tickets can be cancelled or archived. History and audit entries
   can only be appended. Nobody has an update or delete operation on
   them, and the database user of the application should not either.
3. **The administrator manages accounts, not business data.** They create
   accounts, assign roles, deactivate leavers and trigger password
   resets, but they cannot read tickets, customers or employee data. An
   administrator cannot change their own role or deactivate their own
   account (a second administrator does this). Every role change is
   written to the audit log.
4. **Audit log is separate from administration.** The administrator
   cannot read it and nobody can change it. Only the auditor reads it.
5. **MFA is required for HR and administrator** (NFR-02), because these
   roles reach the most sensitive data or the most powerful functions.
6. **Customers and employees log in through separate entry points**
   (NFR-15). A customer account can never be given an employee role.
   The role is part of the account type.
7. **Role life cycle.** On hire: HR creates the employee record, the
   administrator creates the account. On change of department: role and
   manager are updated, old access ends the same day. On leaving: the
   account is deactivated, not deleted, so history stays correct.
8. **Technicians see only assigned tickets.** If a ticket is reassigned,
   the previous technician loses access immediately.
9. **Service manager scope.** In the MVP a service manager sees all
   tickets and technicians. Limiting this to a region is a possible
   later refinement and would need its own decision.

## 6. Design decisions behind the matrix

| Decision | Why | Cost |
|----------|-----|------|
| The administrator cannot read business data | An IT role with full access to everything is the easiest insider threat. Separation of duties limits the damage from one account. | A real company often needs a "break glass" procedure for emergencies. We document it as a later topic. |
| Consultant sees availability, not the reason | Consultants only need to tell the customer a realistic date. Health information is not their business. | The consultant cannot explain a delay to the customer in detail. This is intended. |
| Technician reads customer data only for assigned tickets | Limits what a stolen technician account can leak. | If the technician needs a colleague's ticket, the manager must reassign it. |
| Auditor reads, but never changes anything, and sees aggregated reports | An auditor is useful only if independent. Less personal data means less to leak. | The auditor needs the audit log for details, which is by design. |
| Roles are fixed in the matrix, not configurable by users | Simpler to test and explain; fewer ways to misconfigure. | A new role needs a code change and a new matrix row. |

## 7. How this will be tested

Each row of the matrix becomes tests in stages 7 and 12. Examples:

- A customer requests a ticket that belongs to another customer: the
  response is the same as for a ticket that does not exist (no leak).
- A technician requests an unassigned ticket: denied.
- A consultant opens a technician on sick leave: sees "unavailable", and
  the reason is absent from the response data, not only hidden on screen.
- An administrator requests a customer record or the audit log: denied.
- Nobody, including an administrator, can update or delete an audit entry
  or a ticket history entry.
- A ticket moves from `closed` back to `new`: refused.
- Parametrized test: for every role and every object, the result of
  reading, changing and deleting matches this table.

## 8. Answer to the stage 2 defense question

*"Who can see the reason for a technician's absence and why exactly
these people?"*

Only HR, and the employee concerned. The reason can be health data, so it
stays with the role that has to register and manage absences. Everyone
else who depends on availability (consultant, service manager) needs one
fact only: "unavailable from-to". The system returns that fact and not
the reason, so the reason cannot leak through a screen, an API response,
a report or an export.
