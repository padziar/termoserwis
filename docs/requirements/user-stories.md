# User stories and backlog

The backlog lives in **GitHub Issues** (label `user story`). This page is a readable overview.
Each story links to the requirements it covers (see [functional](functional.md) and [non-functional](non-functional.md)) and has acceptance criteria written as *Given / When / Then*. These criteria become automated tests later.

## How the backlog works

- One user story = one GitHub Issue.
- Labels: `priority: must|should|could` (MoSCoW) and `area: tickets|leave|audit|auth`.
- When a story is implemented, its branch and Pull Request refer to the issue (for example `Closes #6`), so the issue closes when the PR is merged.
- Stories are small enough to finish in one branch. Bigger ones are split.

## Overview

| Story | Title | Requirements | Priority | Issue |
|-------|-------|--------------|----------|-------|
| US-01 | Customer submits a ticket | FR-20 | Must | #6 |
| US-02 | Customer sees the status of own tickets | FR-21 | Must | #7 |
| US-03 | Consultant creates a ticket for a customer | FR-22 | Must | #8 |
| US-04 | Consultant sets the ticket priority | FR-23 | Must | #9 |
| US-05 | System suggests technicians | FR-24, FR-53 | Must | #10 |
| US-06 | Manager approves or changes the assignment | FR-25 | Must | #11 |
| US-07 | Technician sees only own tickets | FR-26 | Must | #12 |
| US-08 | Technician updates ticket status | FR-27, FR-33 | Must | #13 |
| US-09 | Technician closes a ticket | FR-28 | Must | #14 |
| US-10 | Ticket keeps a status history | FR-29 | Must | #15 |
| US-11 | Employee submits a leave request | FR-50 | Must | #16 |
| US-12 | Manager approves or rejects leave | FR-51 | Must | #17 |
| US-13 | Consultant sees availability, not the reason | FR-42 | Must | #18 |
| US-14 | HR registers absences | FR-52 | Must | #19 |
| US-15 | Auditor browses the audit log | FR-60, FR-61 | Must | #20 |
| US-16 | HR and administrator log in with a second factor | FR-02, NFR-02 | Must | #21 |
| US-17 | Administrator manages employee accounts | FR-05 | Must | #22 |

## Stories with acceptance criteria

### US-01: Customer submits a ticket (#6)

**As** a customer, **I want to** submit a ticket describing a device failure, **so that** the company knows my heat pump or air conditioner is broken.

- **Given** a logged-in customer with a registered device, **when** the customer submits a description for that device, **then** a ticket with status `new` is created and linked to the customer and the device.
- **Given** a logged-in customer, **when** the customer leaves the description empty, **then** the ticket is not created and a clear validation message is shown.
- **Given** a logged-in customer, **when** the customer picks a device that belongs to someone else, **then** the request is rejected and nothing is created.

### US-02: Customer sees the status of own tickets (#7)

**As** a customer, **I want to** see the status of my tickets, **so that** I know when a technician will come.

- **Given** a customer with two tickets, **when** the customer opens the ticket list, **then** exactly those two tickets are shown.
- **Given** a ticket of another customer, **when** the customer opens its address directly, **then** access is denied (no data is returned).

### US-03: Consultant creates a ticket for a customer (#8)

**As** a consultant, **I want to** create a ticket on behalf of a customer, **so that** phone calls end up in the same process.

- **Given** an existing customer, **when** the consultant creates a ticket for them, **then** the ticket is created with the consultant recorded as its author.
- **Given** a consultant who is not logged in, **when** they open the form, **then** they are redirected to the login page.

### US-04: Consultant sets the ticket priority (#9)

**As** a consultant, **I want to** review a new ticket and set its priority, **so that** urgent failures are handled first.

- **Given** a ticket with status `new`, **when** the consultant sets the priority to `urgent`, **then** the status becomes `assessed` and the SLA deadline is calculated.
- **Given** a ticket that is already closed, **when** the consultant tries to change its priority, **then** the change is refused.
- **Given** any priority change, **when** it is saved, **then** an audit entry records who changed it, from which value to which, and when.

### US-05: System suggests technicians (#10)

**As** a service manager, **I want to** see a ranked list of suggested technicians for a ticket, **so that** I can pick someone with the right skills, in the right region, who is available.

- **Given** a ticket in region North needing air conditioning skills, **when** the suggestion is calculated, **then** only technicians with that skill and region are listed.
- **Given** a technician with approved leave on the visit date, **when** the suggestion is calculated, **then** that technician is not offered.
- **Given** a technician who is unavailable, **when** the suggestion is shown, **then** the reason for the absence is not shown to the manager.

### US-06: Manager approves or changes the assignment (#11)

**As** a service manager, **I want to** approve or change the suggested technician, **so that** a human is responsible for the final decision.

- **Given** a suggested technician, **when** the manager approves, **then** the ticket becomes `assigned` and the technician is notified in the application.
- **Given** an assignment made by another manager at the same moment, **when** the manager approves, **then** the system refuses the second assignment instead of double-booking the technician.

### US-07: Technician sees only own tickets (#12)

**As** a technician, **I want to** see the tickets assigned to me, **so that** I know where to go.

- **Given** a technician with three assigned tickets, **when** they open their list, **then** exactly those three are shown.
- **Given** a ticket assigned to a colleague, **when** the technician opens its address directly, **then** access is denied.

### US-08: Technician updates ticket status (#13)

**As** a technician, **I want to** change the status of my ticket to `in progress`, **so that** the customer and the office know work has started.

- **Given** an `assigned` ticket, **when** the technician starts work, **then** the status becomes `in progress`.
- **Given** a `closed` ticket, **when** anybody tries to set it back to `new`, **then** the transition is refused because it is not allowed.

### US-09: Technician closes a ticket (#14)

**As** a technician, **I want to** close a ticket with a description of the work done, **so that** there is a record of the repair.

- **Given** an `in progress` ticket, **when** the technician closes it with a description, **then** the status becomes `closed` and the description is saved.
- **Given** an `in progress` ticket, **when** the technician closes it without a description, **then** closing is refused with a validation message.

### US-10: Ticket keeps a status history (#15)

**As** a service manager, **I want to** see who changed the ticket status and when, **so that** I can explain what happened to a ticket.

- **Given** a ticket whose status changed three times, **when** the manager opens its history, **then** three entries are shown with user, old and new status, and time.
- **Given** any user, **when** they try to edit or delete a history entry, **then** this is not possible.

### US-11: Employee submits a leave request (#16)

**As** an employee, **I want to** submit a leave request for a date range, **so that** my manager can approve it.

- **Given** an employee, **when** they submit a request with the end date before the start date, **then** the request is refused with a validation message.
- **Given** a valid request, **when** it is submitted, **then** it gets status `pending` and my manager can see it.

### US-12: Manager approves or rejects leave (#17)

**As** a manager, **I want to** approve or reject a leave request with a comment, **so that** the team stays staffed.

- **Given** a pending request from my direct report, **when** I approve it, **then** the status becomes `approved` and the technician becomes unavailable on those days.
- **Given** a request from an employee who is not my direct report, **when** I try to approve it, **then** the action is refused.

### US-13: Consultant sees availability, not the reason (#18)

**As** a consultant, **I want to** see that a technician is unavailable, **so that** I can tell the customer realistic dates.

- **Given** a technician on approved leave or sick leave, **when** a consultant views the technician, **then** the consultant sees `unavailable` and the dates, but not whether it is leave or sickness.
- **Given** the same technician, **when** an HR employee views them, **then** HR sees the type of absence.

### US-14: HR registers absences (#19)

**As** an HR employee, **I want to** register absences such as sick leave, **so that** availability is correct for everyone.

- **Given** a registered absence, **when** it is saved, **then** the technician is unavailable for the suggestion and an audit entry is written.
- **Given** a user who is not HR, **when** they try to open absence details, **then** access is denied.

### US-15: Auditor browses the audit log (#20)

**As** an auditor, **I want to** browse the audit log in read-only mode, **so that** I can verify who did what.

- **Given** an audit log with entries, **when** the auditor opens it, **then** entries are shown with user, action, time and IP address.
- **Given** the audit log, **when** the auditor tries to edit or delete an entry, **then** this is not possible in the application.

### US-16: HR and administrator log in with a second factor (#21)

**As** an HR employee or administrator, **I want to** log in with a password and a one-time code, **so that** a stolen password alone is not enough.

- **Given** an HR account with MFA enabled, **when** someone enters the correct password but no code, **then** login is refused.
- **Given** five failed attempts in a row, **when** the sixth attempt is made, **then** the account is temporarily locked.

### US-17: Administrator manages employee accounts (#22)

**As** an administrator, **I want to** create and deactivate employee accounts and assign roles, **so that** people have access only while they need it.

- **Given** a new employee, **when** the administrator creates an account with the role `technician`, **then** the employee can log in and sees only technician screens.
- **Given** an employee who left the company, **when** the administrator deactivates the account, **then** the account can no longer log in, but its history is kept.

## Not yet written as stories

Requirements with priority Should or Could (public page, customer rating, CSV export, AI assistance and others) are in [functional.md](functional.md). They become stories when the Must stories are done and the team decides to take them.
