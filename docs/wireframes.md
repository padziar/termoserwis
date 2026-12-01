# Screen wireframes

Low-fidelity sketches of the main screens for each role. A wireframe
shows **what is on the screen and who sees it**, not colors or fonts.
They are drawn as plain text so they can be reviewed in a Pull Request
and versioned in Git.

Each sketch has a short note, **"Not on this screen"**, that lists data
the role must not see. It repeats the rules from the
[permission matrix](permission-matrix.md), so the design and the
security model stay in sync.

How to read the sketches: `[ Button ]` is a button, `[__________]` is an
input field, `( ) / (x)` are options, `v` is a dropdown, `*` marks a
required field.

Contents:

1. [Guest](#1-guest)
2. [Customer](#2-customer-portal)
3. [Consultant](#3-consultant)
4. [Technician](#4-technician)
5. [Service manager](#5-service-manager)
6. [HR](#6-hr)
7. [Administrator](#7-administrator)
8. [Auditor](#8-auditor)
9. [Leave requests (every employee)](#9-leave-requests-every-employee)
10. [The same ticket, seen by different roles](#10-the-same-ticket-seen-by-different-roles)

---

## 1. Guest

Not logged in. Two separate entry points: customer portal and employee
login (NFR-15).

### G1. Public page

```text
+----------------------------------------------------------------------+
| TermoSerwis                                    [ Customer login ]    |
| Heat pumps and air conditioning                [ Employee login ]    |
+----------------------------------------------------------------------+
|                                                                      |
|   Installation and service of heat pumps and air conditioning        |
|   Report a failure online or call our customer service office.       |
|                                                                      |
|   [ Log in and report a failure ]                                    |
|                                                                      |
|   Contact: phone, e-mail, opening hours                              |
|                                                                      |
+----------------------------------------------------------------------+
| This is a fictional company. All data is generated.                  |
+----------------------------------------------------------------------+
```

Not on this screen: any customer, ticket or employee data.

### G2. Customer login

```text
+--------------------------------------------+
| TermoSerwis - customer portal              |
|                                            |
| E-mail*     [______________________]       |
| Password*   [______________________]       |
|                                            |
| [ Log in ]        Forgot your password?    |
+--------------------------------------------+
```

Not on this screen: a hint whether an e-mail exists. A wrong login shows
the same message for "unknown e-mail" and "wrong password" (OWASP A07).

### G3. Employee login (second step: one-time code)

```text
+--------------------------------------------+
| TermoSerwis - employee login               |
|                                            |
| Step 2 of 2: enter the code from your      |
| authenticator app                          |
|                                            |
| Code*       [______]                       |
|                                            |
| [ Confirm ]                                |
+--------------------------------------------+
```

The second step is mandatory for HR and administrator (NFR-02).

---

## 2. Customer portal

### C1. My tickets

```text
+------------------------------------------------------------------------+
| TermoSerwis       My tickets | My devices | My data       [ Log out ]  |
+------------------------------------------------------------------------+
| My tickets                                    [ + Report a failure ]   |
|                                                                        |
| No.     Device              Reported     Status          Priority      |
| ------  ------------------  -----------  --------------  ----------    |
| #1042   Heat pump Aero 12   2026-11-20   in progress     urgent        |
| #0988   Air conditioner X2  2026-09-02   closed          normal        |
|                                                                        |
+------------------------------------------------------------------------+
```

Not on this screen: tickets of other customers, technician names or
phone numbers, internal notes.

### C2. Report a failure

```text
+----------------------------------------------------------------------+
| Report a failure                                                     |
|                                                                      |
| Device*        v [ Heat pump Aero 12 - Wiosenna 4, Poznan ]          |
| Description*   [_____________________________________________]       |
|                [_____________________________________________]       |
| Photo          [ Choose file ]   (optional, JPG or PNG, up to 5 MB)  |
|                                                                      |
| [ Send ]   [ Cancel ]                                                |
+----------------------------------------------------------------------+
```

The device list contains only the customer's own devices. The photo
field is a Could requirement (FR-31).

### C3. Ticket details (customer view)

```text
+----------------------------------------------------------------------+
| Ticket #1042                                        Status: assigned |
|                                                                      |
| Device:       Heat pump Aero 12                                      |
| Description:  Does not heat water, error code E4                     |
| Planned visit: 2026-11-24                                            |
|                                                                      |
| History                                                              |
|   2026-11-20 09:12   new                                             |
|   2026-11-20 10:05   assessed                                        |
|   2026-11-21 08:30   assigned                                        |
|                                                                      |
| [ Cancel ticket ]  (visible only while the status is "new")          |
+----------------------------------------------------------------------+
```

Not on this screen: who changed the status, internal comments, the name
of the technician (the customer only sees the planned date).

---

## 3. Consultant

### K1. Ticket queue

```text
+-----------------------------------------------------------------------+
| Tickets | Customers | Devices                    [ New ticket ]       |
+-----------------------------------------------------------------------+
| Filter: Status v [ new ]   Priority v [ any ]   Search [__________]   |
|                                                                       |
| No.     Customer          Device           Reported    Status  SLA    |
| ------  ----------------  ---------------  ----------  ------  ----   |
| #1051   Kowalski J.       Heat pump A12    today 08:40 new     !      |
| #1050   Housing co. Lilia Heat pump B30    today 08:02 new     ok     |
| #1047   Nowak A.          AC X2            yesterday   assessed ok    |
|                                                                       |
+-----------------------------------------------------------------------+
```

`!` marks a ticket close to the SLA deadline (FR-30).

### K2. Review a ticket and set its priority

```text
+----------------------------------------------------------------------+
| Ticket #1051 - new                                                   |
|                                                                      |
| Customer:     Kowalski J.   (phone, e-mail)       [ Open customer ]  |
| Device:       Heat pump A12, installed 2023                          |
| Description:  Does not heat water, error code E4                     |
|                                                                      |
| Priority*     ( ) low  ( ) normal  (x) urgent                        |
| Region*       v [ Wielkopolska ]                                     |
| Needed skill* v [ Heat pump service ]                                |
|                                                                      |
| [ Save and send to the manager ]   [ Ask the customer for details ]  |
+----------------------------------------------------------------------+
```

Not on this screen: why a technician is unavailable (only "unavailable"
is shown elsewhere), employee private data.

---

## 4. Technician

### T1. My tickets

```text
+----------------------------------------------------------------------+
| My tickets | My availability | My leave                 [ Log out ]  |
+----------------------------------------------------------------------+
| Today and next days                                                  |
|                                                                      |
| Date         No.     Customer / address              Status          |
| -----------  ------  ------------------------------  --------------  |
| 2026-11-24   #1042   Kowalski J., Wiosenna 4, Poznan assigned        |
| 2026-11-25   #1039   Housing co. Lilia, Polna 8      in progress     |
|                                                                      |
+----------------------------------------------------------------------+
```

Not on this screen: tickets assigned to colleagues, tickets without an
assignment.

### T2. Ticket details and status change

```text
+----------------------------------------------------------------------+
| Ticket #1042 - assigned                                              |
|                                                                      |
| Customer:  Kowalski J.   phone: +48 000 000 000                      |
| Address:   Wiosenna 4, Poznan                                        |
| Device:    Heat pump Aero 12                                         |
| Problem:   Does not heat water, error code E4                        |
|                                                                      |
| [ Start work ]                                                       |
|                                                                      |
| Work done*   [_________________________________________________]     |
|              (required to close)                                     |
| [ Close ticket ]   (enabled only when status is "in progress")       |
+----------------------------------------------------------------------+
```

Customer contact data is shown only because this ticket is assigned to
this technician. After the ticket is closed or reassigned, the access ends.

---

## 5. Service manager

### M1. Assign a technician

```text
+----------------------------------------------------------------------+
| Ticket #1051 - assessed, priority: urgent, region: Wielkopolska      |
|                                                                      |
| Suggested technicians (skills, region, availability)                 |
|                                                                      |
| ( ) 1. Nowicki P.   skills: ok   region: ok   free on 11-24, 11-25   |
| ( ) 2. Zielinska M. skills: ok   region: ok   free on 11-25          |
| ( ) 3. Maj T.       skills: ok   region: other   free on 11-24       |
|                                                                      |
| Not offered:                                                         |
|   Lis K.      unavailable 11-24 to 11-28                             |
|                                                                      |
| Visit date* [ 2026-11-24 ]                                           |
| [ Confirm assignment ]   [ Choose someone else ]                     |
+----------------------------------------------------------------------+
```

The key rule is on this screen: Lis K. is shown as **unavailable** with
dates, but without any reason (FR-42).

Not on this screen: type of absence, employee private data, salaries.

### M2. Overview

```text
+----------------------------------------------------------------------+
| Overview                                  Period v [ last 30 days ]  |
|                                                                      |
| Tickets by status          Tickets by technician                     |
|   new          4             Nowicki P.     12                       |
|   assessed     2             Zielinska M.    9                       |
|   assigned     5             Maj T.          7                       |
|   in progress  8                                                     |
|   closed      61             [ Export CSV ]                          |
|                                                                      |
| Leave requests of my team waiting for decision: 2     [ Open ]       |
+----------------------------------------------------------------------+
```

The CSV export contains only what the manager can already see (FR-63).

---

## 6. HR

### H1. Employees

```text
+----------------------------------------------------------------------+
| Employees | Absences | Leave requests                  [ Log out ]   |
+----------------------------------------------------------------------+
| Search [__________]   Department v [ any ]          [ + New employee]|
|                                                                      |
| Name           Position       Department     Manager      Region     |
| -------------  -------------  -------------  -----------  ---------  |
| Nowicki P.     Technician     Field service  Wrona A.     Wielkopol. |
| Zielinska M.   Technician     Field service  Wrona A.     Wielkopol. |
|                                                                      |
+----------------------------------------------------------------------+
```

### H2. Employee record

```text
+----------------------------------------------------------------------+
| Nowicki P.                                                           |
|                                                                      |
| Position: Technician     Department: Field service                   |
| Manager:  Wrona A.       Region: Wielkopolska                        |
| Skills:   heat pump installation, heat pump service                  |
|                                                                      |
| Private data (HR only, encrypted in the database)                    |
|   National ID: ***********  [ Show ]   (viewing is written to audit) |
|   Home address: ...        Private phone: ...                        |
|                                                                      |
| [ Edit ]                                                             |
+----------------------------------------------------------------------+
```

Private data is hidden by default and each reveal leaves an audit entry
(who, what, when, from where).

### H3. Register an absence

```text
+----------------------------------------------------------------------+
| Register absence                                                     |
| Employee*  [ Lis K.             ]                                    |
| Type*      v [ Sick leave ]                                          |
| From*      [ 2026-11-24 ]    To* [ 2026-11-28 ]                      |
| [ Save ]                                                             |
|                                                                      |
| After saving, the employee is "unavailable" for assignments.         |
| The type is visible to HR and the employee only.                     |
+----------------------------------------------------------------------+
```

---

## 7. Administrator

### A1. Accounts and roles

```text
+----------------------------------------------------------------------+
| Accounts                                         [ + New account ]   |
|                                                                      |
| Search [__________]                                                  |
|                                                                      |
| Name          Type       Role            MFA   Status                |
| ------------  ---------  --------------  ----  --------------------  |
| Nowicki P.    employee   technician      off   active                |
| Wrona A.      employee   service manager off   active                |
| Admin 2       employee   administrator   on    active                |
|                                                                      |
| [ Deactivate ] [ Change role ] [ Send password reset ]               |
+----------------------------------------------------------------------+
```

Not on this screen: tickets, customers, employee private data, the audit
log. An administrator cannot change their own role (a second
administrator does it). Every change is written to the audit log.

---

## 8. Auditor

### U1. Audit log

```text
+----------------------------------------------------------------------+
| Audit log (read only)                                                |
| Filter: User [_____]  Action v [ any ]  From [______] To [______]    |
|                                                                      |
| Time              User        Action             Object      From IP |
| ----------------  ----------  -----------------  ----------  ------- |
| 2026-11-24 09:14  Wrona A.    assign technician  ticket 1051 10.0.0.5|
| 2026-11-24 09:02  Kruk E.     set priority       ticket 1051 10.0.0.9|
| 2026-11-23 15:40  HR: Sowa B. view private data  employee 17 10.0.0.7|
|                                                                      |
| [ Export view as CSV ]                                               |
+----------------------------------------------------------------------+
```

There are no edit or delete buttons. The log never contains passwords or
personal data in plain text (NFR-21).

---

## 9. Leave requests (every employee)

### L1. Submit a request

```text
+----------------------------------------------------------------------+
| My leave                              Remaining days this year: 14   |
|                                                                      |
| From* [ 2026-12-23 ]   To* [ 2026-12-31 ]                            |
| Comment [______________________________]                             |
| [ Submit request ]                                                   |
|                                                                      |
| My requests                                                          |
|   2026-08-01 to 2026-08-14   approved                                |
|   2026-12-23 to 2026-12-31   pending                  [ Withdraw ]   |
+----------------------------------------------------------------------+
```

### L2. Approve a request (direct manager)

```text
+----------------------------------------------------------------------+
| Requests of my team                                                  |
|                                                                      |
| Nowicki P.   2026-12-23 to 2026-12-31   9 days                       |
| Warning: 2 assigned tickets in this period                           |
| Comment [______________________________]                             |
| [ Approve ]   [ Reject ]                                             |
+----------------------------------------------------------------------+
```

Only the direct manager sees this screen for a given employee.

---

## 10. The same ticket, seen by different roles

One ticket, different views. This is the main reason for wireframes in
a security project: the rules become visible.

| Element | Customer | Consultant | Technician (assigned) | Service manager | Auditor |
|---------|----------|------------|-----------------------|-----------------|---------|
| Description of the failure | yes | yes | yes | yes | no |
| Customer phone and address | own only | yes | yes | yes | no |
| Priority | yes | yes, can change | yes | yes | no |
| Planned visit date | yes | yes | yes | yes | no |
| Technician name | no | yes | yes (self) | yes | no |
| Status buttons | cancel (while new) | assess, cancel | start, close | assign, cancel | none |
| Status history | status and time | full | full | full | full (read only) |
| Reason of a technician's absence | no | no | no | no | no |

The last row is the answer to the stage defense question: no screen of
the ticket process shows the reason for an absence. Only HR and the
employee see it, in the HR and leave screens.
