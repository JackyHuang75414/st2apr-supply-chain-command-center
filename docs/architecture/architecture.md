# Architecture

This folder holds the architecture diagram required by the report (item **c**) and the
design change log required by item **e**.

## Files

| File | Purpose |
|---|---|
| `architecture.md` | The architecture diagram (Mermaid or exported image) plus a short explanation of every component and the reasoning behind it |
| `design-change-log.md` | Every change or addition made to the ISM design, and why |

## Architecture diagram (draft)

```mermaid
flowchart LR
    subgraph Client
        WEB[Web frontend]
    end

    subgraph Backend["Spring Boot REST API"]
        C[Controllers<br/>HTTP, validation at the entrance]
        S[Services<br/>business rules, transactions]
        R[Repositories<br/>Spring Data JPA]
        E[Centralised error handling<br/>@RestControllerAdvice]
    end

    DB[(Relational database)]

    WEB -->|JSON over HTTP| C
    C --> S
    S --> R
    R --> DB
    C -.-> E
    S -.-> E
```

_Replace this draft with the real diagram once the stack is decided, then explain each
component and the rejected alternatives._
