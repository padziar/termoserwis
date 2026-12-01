# Business processes

Diagrams of the two main processes and the status rules behind them.
They are written in [Mermaid](https://mermaid.js.org/), a text format that
GitHub draws automatically, so the diagrams are versioned in Git like code.

Each process is drawn with **lanes** (one box per role) in the spirit of
BPMN: arrows show who hands the work to whom. Requirement IDs (FR-xx)
point to [functional.md](requirements/functional.md).

## 1. Ticket process (report a failure → close)

```mermaid
flowchart TD
    subgraph CUS["Customer"]
        C1(["Failure noticed"]) --> C2["Submit ticket in the portal (FR-20)"]
        C9["See status of own ticket (FR-21)"]
    end

    subgraph CON["Consultant (customer service office)"]
        K1["Review the new ticket (FR-23)"] --> K2{"Enough information?"}
        K2 -- "No" --> K3["Ask the customer for details"]
        K3 --> K1
        K2 -- "Yes" --> K4["Set priority"]
    end

    subgraph SYS["System"]
        S1["Save ticket with status new, write history (FR-29)"]
        S2["Calculate SLA deadline (FR-30)"]
        S3["Suggest technicians by region, skills and availability (FR-24, FR-53)"]
        S4["Write audit entry and history"]
    end

    subgraph MAN["Service manager"]
        M1["Review suggestions"] --> M2{"Approve the suggestion?"}
        M2 -- "No" --> M3["Pick another technician (FR-25)"]
        M2 -- "Yes" --> M4["Confirm assignment"]
        M3 --> M4
    end

    subgraph TEC["Technician"]
        T1["See assigned ticket (FR-26)"] --> T2["Start work: status in progress (FR-27)"]
        T2 --> T3{"Fixed?"}
        T3 -- "No, needs another visit" --> T2
        T3 -- "Yes" --> T4["Close with description of work done (FR-28)"]
    end

    C2 --> S1 --> K1
    K4 --> S2 --> S3 --> M1
    M4 --> S4 --> T1
    T4 --> E1(["Ticket closed"])
    S1 -.-> C9
    T4 -.-> C9
```

Notes:

- The customer can follow the status at any time, but only for their own
  tickets (FR-21). This is checked on the server for every request.
- If no technician is available, the suggestion list is empty and the
  manager decides what to do (for example, postpone the visit). The
  system never assigns on its own: a human always confirms.
- Every arrow that changes a status leaves an entry in the ticket history
  and, for sensitive changes, in the audit log.

### Ticket statuses

```mermaid
stateDiagram-v2
    [*] --> new : customer or consultant creates ticket
    new --> assessed : consultant sets priority
    assessed --> assigned : manager confirms technician
    assigned --> in_progress : technician starts work
    in_progress --> closed : technician closes with description
    new --> cancelled : cancelled before assessment
    assessed --> cancelled : cancelled before assignment
    closed --> [*]
    cancelled --> [*]
```

Rules (FR-33):

- Only the transitions shown above are allowed. For example, a closed
  ticket cannot return to `new`, and `assessed` cannot jump to `closed`.
- Each transition is allowed for specific roles only, defined in the
  [permission matrix](permission-matrix.md).
- A ticket that needs a second visit stays `in_progress`; the visits are
  described in the history entries.

## 2. Leave process (request → approval → availability)

```mermaid
flowchart TD
    subgraph EMP["Employee"]
        E1(["Needs time off"]) --> E2["Submit leave request with dates (FR-50)"]
    end

    subgraph MGR["Direct manager"]
        D1["Review the request"] --> D2{"Approve?"}
        D2 -- "Yes" --> D3["Approve with comment (FR-51)"]
        D2 -- "No" --> D4["Reject with comment (FR-51)"]
    end

    subgraph HRL["HR"]
        H2["Register other absences, for example sick leave (FR-52)"]
    end

    subgraph SYS["System"]
        Y1["Check dates and leave balance"]
        Y2["Mark employee unavailable for these days (FR-53)"]
        Y3["Notify the employee"]
        Y4["Write audit entry"]
    end

    E2 --> Y1 --> D1
    D3 --> Y2 --> Y3
    D4 --> Y3
    H2 --> Y2
    Y2 --> Y4
    Y2 -. "technician is no longer offered in suggestions" .-> LINK(["Ticket process: suggestion step"])
```

Notes:

- The link in the last line is the point where the two processes meet:
  approved leave and registered absences remove a technician from the
  suggestion list in the ticket process.
- What other roles see: the consultant and the manager see only that the
  technician is **unavailable** on given days. The **reason** (leave or
  sickness) is visible only to HR and the employee (FR-42). This is the
  rule behind the defense question of this stage.
- HR does not have to approve leave. HR can see all requests and
  registers absences that do not come from a request, such as sick leave
  (FR-52).
- If the dates overlap with tickets already assigned to the technician,
  the system warns the manager, who reassigns those tickets.

### Leave request statuses

```mermaid
stateDiagram-v2
    [*] --> pending : employee submits
    pending --> approved : direct manager approves
    pending --> rejected : direct manager rejects
    pending --> withdrawn : employee withdraws
    approved --> withdrawn : employee withdraws before start
    approved --> [*]
    rejected --> [*]
    withdrawn --> [*]
```

## 3. Questions these diagrams help to answer

- Who can change a status, and at which step? (Compare with the permission matrix.)
- What happens when no technician is available?
- Where do the two processes depend on each other?
- Where must an audit entry be written?
