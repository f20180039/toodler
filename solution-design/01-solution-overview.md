# 01 · Solution overview

**Answers:** what the components are, what each one owns, and how data moves between them.
**Read after:** `README.md`.

## The shape of it

Five services, one database, and one system this product does not own.

```mermaid
flowchart TB
    subgraph client [Browser]
        B[Builder SPA<br/>React + TypeScript]
    end

    subgraph svc [Workflow service · Go]
        API[Workflow API<br/>definitions, versions, lifecycle]
        ING[Event ingest<br/>receives admissions events]
        MAT[Matcher<br/>event → runs to start]
        RUN[Runner<br/>advances cursors]
        SCH[Scheduler<br/>durable timers]
        DIS[Dispatchers<br/>email · task · notify · status · allocate · fee]
    end

    DB[(Postgres<br/>definitions · runs · timers · outbox)]

    subgraph ext [Outside this service]
        CORE[Admissions core<br/>applicants, fees, seats — the system of record]
        MAIL[Email provider]
        TASKS[Task / notification surface]
    end

    B -->|REST + JSON| API
    API --> DB
    CORE -->|domain events| ING
    ING --> DB
    MAT --> DB
    RUN --> DB
    SCH --> DB
    MAT --> RUN
    SCH --> RUN
    RUN --> DIS
    DIS -->|read + write applicant state| CORE
    DIS --> MAIL
    DIS --> TASKS
    API -->|run history| B
```

The five in the middle are one deployable in the MVP. They are drawn separately because they scale
and fail differently, and the boundaries are where you would cut when that matters (→ `06`).

## What each component owns

| Component           | Owns                                                        | Explicitly does not                                  |
| ------------------- | ----------------------------------------------------------- | ---------------------------------------------------- |
| **Builder SPA**     | Authoring, validation feedback, run observability           | Any business rule. It renders what the API validates |
| **Workflow API**    | Definitions, versions, lifecycle transitions, validation    | Executing anything                                   |
| **Event ingest**    | Accepting domain events, deduplicating them, durability     | Deciding what an event means                         |
| **Matcher**         | Turning one event into zero or more runs to start           | Advancing a run past its trigger                     |
| **Runner**          | Advancing a cursor node by node, deciding branches          | Talking to the outside world                         |
| **Scheduler**       | Durable timers, and waking cursors when they fire           | Knowing what a node does                             |
| **Dispatchers**     | One per node kind. The outward effect, and its retries      | Deciding *whether* to act                            |
| **Postgres**        | Definitions, versions, runs, cursors, steps, timers, outbox | Applicant data                                       |
| **Admissions core** | Applicants, fees, seats, documents. The truth               | Knowing workflows exist                              |

The Runner / Dispatcher split is the important one. The Runner is pure: given a cursor and the
applicant's current state, it decides what happens next and writes that decision down. Dispatchers
are the only components that touch the outside world, and the only ones that can fail in ways the
Runner has to be careful about.

That split is what makes the engine testable. Every branch rule, every fallback, every edge case in
`04` can be exercised without sending an email.

## Data flow 1 · Authoring

Nothing here executes. This is the Round 2 prototype, given a server.

```mermaid
sequenceDiagram
    participant U as Administrator
    participant B as Builder
    participant A as Workflow API
    participant D as Postgres

    U->>B: edits a step
    B->>B: local validation, optimistic update
    B->>A: PATCH /workflows/{id}/draft
    A->>A: validate the graph
    A->>D: update the draft
    A-->>B: 200, with the new revision
    Note over B,A: A stale revision returns 409.<br/>The builder merges and retries.
```

Drafts save on every edit and are always saveable, however incomplete (→ D-09). Validation runs on
both sides: the builder for immediate feedback, the API because a client is not a security boundary.

## Data flow 2 · Activation

This is where the design earns its keep.

```mermaid
sequenceDiagram
    participant U as Administrator
    participant A as Workflow API
    participant D as Postgres

    U->>A: POST /workflows/{id}/activate
    A->>A: full validation — every node complete
    A->>D: INSERT workflow_versions (immutable snapshot)
    A->>D: UPDATE workflows SET state='Active', active_version_id=…
    A-->>U: the activated version
```

**Activation takes an immutable snapshot.** Runs pin a version, never a workflow.

Without that, editing a live workflow silently changes what happens to applicants already inside it.
A family halfway through the token-fee flow would suddenly be following a diagram nobody applied to
them. Versioning is not a nicety here; it is the difference between an audit trail and a mystery.

It is also what makes the review-before-activation step (→ D-10) meaningful. The review describes a
specific version, and that version is what runs.

## Data flow 3 · Execution

```mermaid
sequenceDiagram
    participant C as Admissions core
    participant I as Event ingest
    participant M as Matcher
    participant R as Runner
    participant P as Dispatcher
    participant D as Postgres

    C->>I: ApplicationSubmitted(applicant, grade, year)
    I->>D: INSERT events (dedupe on source event id)
    I->>M: notify
    M->>D: active versions where trigger matches + filters pass
    M->>D: re-entry check, then INSERT workflow_runs + first cursor
    M->>R: advance
    loop until the cursor blocks or ends
        R->>D: read cursor + version + applicant state
        R->>D: INSERT run_steps (the decision)
        alt the node acts
            R->>D: INSERT outbox
            P->>C: apply the effect
        else the node waits
            R->>D: INSERT timers
        else the node branches
            R->>R: pick the path, move the cursor
        end
    end
```

Three properties of this loop matter.

**The Runner never blocks on a dispatcher.** It writes an outbox row and moves on. A slow email
provider cannot stall a run, and a crashed dispatcher loses nothing.

**Every step is written before its effect.** The `run_steps` row is the decision; the outbox row is
the instruction. Both are in the same transaction, so an effect cannot happen without a record of
why.

**Advancing is idempotent.** Re-running a cursor from the last committed step produces the same
result, which is what makes at-least-once delivery survivable (→ `04`).

## Data flow 4 · Waiting and waking

A delay is the only node that parks a cursor on a clock.

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant D as Postgres
    participant R as Runner

    Note over D: timers(fire_at, cursor_id, claimed_at)
    S->>D: claim due timers (SKIP LOCKED)
    S->>R: advance each claimed cursor
    R->>D: delete the timer, write the step, move on
```

*Wait until an event* is the same mechanism with a second exit. The cursor holds both a timer, for
the give-up limit, and a subscription, so whichever arrives first wakes it. Whichever loses is
discarded, and the winner is recorded on the step, so the diagram can later say which one fired.

## Data flow 5 · Observability

The builder reads runs back. An administrator asking "did this actually go out?" is the question the
Round 2 prototype could never answer, and it is most of the value of having a backend at all.

Per workflow version: how many runs started, where they are now, which ones failed. Per applicant: a
timeline of every step, with the decision at each branch and the reason a path was taken.

## Deployment

One Go binary, one Postgres, one static site. On Render, matching what already hosts the prototype.

| Piece                         | What it is                              |
| ----------------------------- | --------------------------------------- |
| `toddle-admissions-prototype` | The existing static site, unchanged     |
| `toddle-workflow-api`         | The Go service, running API and workers |
| `toddle-workflow-db`          | Managed Postgres                        |

The workers run in the same process as the API for the MVP, behind a flag. They are separate
concerns, not separate services, until traffic says otherwise. Splitting them later costs a config
change because they already communicate through the database rather than in memory (→ `06`).
