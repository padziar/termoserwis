# Non-functional requirements

How the system **behaves**: security, data quality, reliability,
maintainability. Functional requirements (what the system does) are in
[functional.md](functional.md).

Each requirement is written to be **verifiable**: someone can check it
with a test, a scan or a review. Priorities follow MoSCoW.

The "Planned in" column points to the roadmap stage that will implement
the requirement. The "OWASP" column links the requirement to the OWASP
Top 10 (2021) category it helps to address.

## 1. Security

| ID | Requirement | OWASP | Planned in | Priority |
|----|-------------|-------|------------|----------|
| NFR-01 | Passwords are stored only as salted hashes made with a modern password hashing algorithm (Argon2 or bcrypt). | A02 | Stage 7 | Must |
| NFR-02 | Multi-factor authentication (TOTP) is required for HR and administrator accounts. | A07 | Stage 7 | Must |
| NFR-03 | Repeated failed logins are rate limited and can temporarily lock the account. | A07 | Stage 7 | Must |
| NFR-04 | Every request is checked on the server for authentication and for permission to the specific object (a customer can never read another customer's ticket by changing an ID). | A01 | Stage 7 | Must |
| NFR-05 | Each role has only the permissions it needs (least privilege), documented in the permission matrix. | A01 | Stage 2 (task 2.4) | Must |
| NFR-06 | All input is validated on the server; the database is accessed only through the ORM or parameterized queries. | A03 | Stage 8 | Must |
| NFR-07 | Error messages shown to users never reveal internal details (stack traces, SQL, file paths). | A05 | Stage 8 | Must |
| NFR-08 | All traffic uses HTTPS; secure cookie flags (HttpOnly, Secure, SameSite) and security headers are set. | A02, A05 | Stage 9, 10 | Must |
| NFR-09 | Selected sensitive fields (for example, national ID numbers and phone numbers) are encrypted in the database. | A02 | Stage 9 | Must |
| NFR-10 | Encryption keys are kept separately from the data and can be rotated. | A02 | Stage 9 | Must |
| NFR-11 | The application protects against XSS and CSRF. | A03, A01 | Stage 10 | Must |
| NFR-12 | Uploaded files are checked for type and size and are never executed. | A04, A08 | Stage 10 | Should |
| NFR-13 | Secrets (passwords, keys, tokens) are never stored in the repository or in container images; they come from environment variables. | A05 | Stage 5 | Must |
| NFR-14 | Third-party dependencies are scanned for known vulnerabilities before each release. | A06 | Stage 12, 13 | Should |
| NFR-15 | Customer portal and employee area are separated (different entry points and session settings). | A01, A04 | Stage 7 | Must |

## 2. Audit and logging

| ID | Requirement | OWASP | Planned in | Priority |
|----|-------------|-------|------------|----------|
| NFR-20 | The audit log is append-only: application users, including administrators, cannot edit or delete entries. | A09 | Stage 11 | Must |
| NFR-21 | Application logs never contain passwords, tokens or personal data in plain text. | A09 | Stage 11 | Must |
| NFR-22 | Every audit entry contains who, what, when and from where (user, action, time, IP address). | A09 | Stage 11 | Must |

## 3. Data quality and design

| ID | Requirement | OWASP | Planned in | Priority |
|----|-------------|-------|------------|----------|
| NFR-30 | The data model is normalized to at least the third normal form; every deliberate exception is documented. | A04 | Stage 6 | Must |
| NFR-31 | Data integrity is enforced in the database (NOT NULL, UNIQUE, CHECK, foreign keys), not only in application code. | A04 | Stage 6 | Must |
| NFR-32 | Operations that change several tables (for example, assigning a technician) run in a transaction. | A04 | Stage 6 | Must |
| NFR-33 | Two managers cannot assign the same technician to overlapping tickets by accident (protection against race conditions). | A04 | Stage 6, 8 | Should |
| NFR-34 | National ID (PESEL) and tax ID (NIP) numbers are validated, including the checksum. | A03 | Stage 8 | Should |
| NFR-35 | Data collected about people is limited to what the process needs (data minimization). | A04 | All stages | Should |
| NFR-36 | All demo data is fictional and generated; real personal data is never used. | - | Stage 6 | Must |

## 4. Reliability and operations

| ID | Requirement | OWASP | Planned in | Priority |
|----|-------------|-------|------------|----------|
| NFR-40 | The whole system starts with one command (`docker compose up`) and needs nothing installed on the host except Docker. | - | Stage 5 | Must |
| NFR-41 | Database data survives a container restart (stored in a volume). | - | Stage 5 | Must |
| NFR-42 | Containers run as a non-root user. | A05 | Stage 5 | Must |
| NFR-43 | The system has a health check endpoint used by the container platform. | - | Stage 5 | Should |
| NFR-44 | The database can be backed up and restored; restoring is tested at least once. | - | Stage 14 | Should |

## 5. Performance and usability

| ID | Requirement | OWASP | Planned in | Priority |
|----|-------------|-------|------------|----------|
| NFR-50 | A list of tickets (paginated) opens in under 2 seconds with 10,000 tickets in the database, on a typical laptop. | - | Stage 8 | Should |
| NFR-51 | The interface works in current versions of Chrome, Firefox, Edge and Safari. | - | Stage 8 | Should |
| NFR-52 | The interface text is in Polish or English, chosen once for the whole application. | - | Stage 8 | Could |

## 6. Maintainability and quality

| ID | Requirement | OWASP | Planned in | Priority |
|----|-------------|-------|------------|----------|
| NFR-60 | Every feature has automated tests; permission rules are covered by tests for every role. | A01 | Stage 12 | Must |
| NFR-61 | Code follows PEP 8, uses type hints, and is checked automatically before merging. | - | Stage 13 | Should |
| NFR-62 | Every significant architectural decision is recorded as an ADR. | - | All stages | Must |
| NFR-63 | The user guide in the README is updated together with each feature. | - | All stages | Must |
