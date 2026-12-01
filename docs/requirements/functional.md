# Functional requirements

What the system **does**. Non-functional requirements (how the system
behaves: security, performance, reliability) are in
[non-functional.md](non-functional.md).

Priorities follow MoSCoW: **Must** / **Should** / **Could** / **Won't**
(see the end of this document for what is deliberately left out).

Scope of this document: the MVP described in ADR-001 - the ticket
process (report, assess, assign, fix, close) and the leave process that
feeds technician availability.

Roles used below: Guest (not logged in), Customer, Consultant (customer
service office), Technician, Service manager, HR, Administrator,
Auditor (read-only). Who may see which data is defined separately in the
permission matrix (task 2.4).

## 1. Public area and accounts

| ID | Requirement | Role | Priority |
|----|-------------|------|----------|
| FR-01 | A guest can see a public page with company information and a link to the customer portal. | Guest | Should |
| FR-02 | A customer can log in to the customer portal; employees log in through a separate entry point. | Customer, Employee | Must |
| FR-03 | A user can log out and is logged out automatically after a period of inactivity. | All | Must |
| FR-04 | A user can reset a forgotten password through a secure procedure. | All | Must |
| FR-05 | An administrator can create, deactivate and assign roles to employee accounts. | Administrator | Must |
| FR-06 | An administrator or consultant can create a customer account for a person who contacted the company. | Administrator, Consultant | Should |

## 2. Customers and devices

| ID | Requirement | Role | Priority |
|----|-------------|------|----------|
| FR-10 | A consultant can create and edit a customer (a private person or a company) and its contact persons. | Consultant | Must |
| FR-11 | A consultant can register a device (heat pump, air conditioner) for a customer, with model and installation address. | Consultant | Must |
| FR-12 | A customer can view their own devices and contact data, and only their own. | Customer | Must |
| FR-13 | A customer can request a correction of their contact data. | Customer | Could |

## 3. Tickets (core process)

| ID | Requirement | Role | Priority |
|----|-------------|------|----------|
| FR-20 | A customer can submit a ticket describing a device failure. | Customer | Must |
| FR-21 | A customer can see the status of their own tickets, and only their own. | Customer | Must |
| FR-22 | A consultant can create a ticket on behalf of a customer (for example, after a phone call). | Consultant | Must |
| FR-23 | A consultant can review a new ticket and set its priority. | Consultant | Must |
| FR-24 | The system suggests technicians for a ticket based on region, skills and availability (including approved leave). | System | Must |
| FR-25 | A service manager can approve or change the suggested technician. | Service manager | Must |
| FR-26 | A technician can see the tickets assigned to them, and only those. | Technician | Must |
| FR-27 | A technician can change the status of an assigned ticket (for example, "in progress"). | Technician | Must |
| FR-28 | A technician can close a ticket with a description of the work done. | Technician | Must |
| FR-29 | Every status change is stored in the ticket history (who, what, when). | System | Must |
| FR-30 | Each priority has a response deadline (SLA) and overdue tickets are flagged. | System | Should |
| FR-31 | A customer can attach a photo to a ticket. | Customer | Could |
| FR-32 | A customer can rate the service after a ticket is closed. | Customer | Could |
| FR-33 | A ticket status follows a defined set of allowed transitions (for example, a closed ticket cannot go back to "new"). | System | Must |

## 4. Employees, skills and regions

| ID | Requirement | Role | Priority |
|----|-------------|------|----------|
| FR-40 | HR can maintain a basic employee record (name, position, department, manager, work region). | HR | Must |
| FR-41 | HR or a service manager can assign skills (for example, heat pump installation, air conditioning) and regions to a technician. | HR, Service manager | Must |
| FR-42 | Other roles can see only the data about an employee that their work requires (for example, a consultant sees that a technician is unavailable, but not why). | System | Must |

## 5. Leave

| ID | Requirement | Role | Priority |
|----|-------------|------|----------|
| FR-50 | An employee can submit a leave request for a date range. | Employee | Must |
| FR-51 | The direct manager can approve or reject a leave request, with a comment. | Manager | Must |
| FR-52 | HR can see all leave requests and register absences (for example, sick leave). | HR | Must |
| FR-53 | Approved leave and registered absences make a technician unavailable in the assignment suggestion. | System | Must |
| FR-54 | An employee can see their own leave balance and request history. | Employee | Should |

## 6. Audit and reporting

| ID | Requirement | Role | Priority |
|----|-------------|------|----------|
| FR-60 | The system records an audit entry (who, what, when, from where) for access to and changes of sensitive data. | System | Must |
| FR-61 | An auditor can browse the audit log in read-only mode. | Auditor | Must |
| FR-62 | A service manager can see a report of tickets by status, priority and technician. | Service manager | Should |
| FR-63 | A report can be exported to CSV, respecting the permissions of the user who exports it. | Service manager, HR | Could |

## 7. AI assistance

| ID | Requirement | Role | Priority |
|----|-------------|------|----------|
| FR-70 | The system can propose a ticket category and priority from the customer's description; a human always confirms. | System | Could |
| FR-71 | The system can draft a reply to a customer; a human edits and sends it. | System | Could |

AI is the last functional stage of the project. These requirements are
recorded now so the scope is clear, but they are not part of the first
releases.

## 8. Deliberately out of scope (Won't, for now)

| Topic | Why it is left out |
|-------|--------------------|
| Payroll, salary management, performance reviews | A full HR module is large and does not feed the main process. |
| B2B orders and quotes | Needs a sales module; the project focuses on service tickets. |
| Warehouse and spare parts | Separate domain with its own data model. |
| Accounting and invoicing | Separate domain; not needed to demonstrate the main process. |
| Working-time tracking | Overlaps with HR and adds little to the learning goals. |
| Mobile application | The web interface is enough for the MVP. |
