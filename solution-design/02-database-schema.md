# 02 · Database schema

**Answers:** what Postgres holds, how tenancy is enforced, and why the graph is a document rather
than rows.
**Read after:** `01-solution-overview.md`.

## The decision that shapes everything else

**The workflow graph is stored as one JSONB document per version, not as node and edge tables.**

The case for normalising is real, so it is worth saying why we did not.

|                                              | Normalised nodes + edges               | One JSONB document                         |
| -------------------------------------------- | -------------------------------------- | ------------------------------------------ |
| Read a workflow                              | A recursive CTE, then rebuild the tree | One row                                    |
| Write a workflow                             | Diff the tree, insert, update, delete  | One write                                  |
| Enforce shape in the DB                      | Some of it, via constraints            | None                                       |
| Query "which workflows email the Principal?" | A join                                 | A JSONB path query, or an extracted column |
| Version immutably                            | Copy every row                         | Copy one row                               |
| Schema change to a node's params             | A migration                            | None                                       |

The graph is **always read whole**. The Runner needs the whole tree to advance a cursor; the builder
needs the whole tree to draw. Nothing in the product reads one node in isolation.

It is also **immutable once published**, so the usual argument for normalisation — that rows change
independently — does not apply. A published version never changes.

And its shape is already enforced. The node vocabulary is a closed set of enums (→ D-23), validated
on write by the API and on read by the Runner. A `node_kind` check constraint would restate that in a
second place and still not catch a Branch with one path.

What normalising would genuinely buy is queryability, and we buy that more cheaply by **extracting
the few fields anything actually filters on** into real columns:

- `trigger_event`, so the Matcher can index the hot path
- `grade_filter` and `academic_year_filter`, for the same reason
- `node_count` and `warning_count`, so the list screen does not parse JSON

That is the hybrid, and it is a deliberate middle position rather than a fence-sit. Alternatives in
`06`.

## Tenancy

Every table carries `school_id`. Every query is scoped by it. No exceptions, including the ones that
look like reference data.

Enforcement is belt and braces:

1. **Row-level security** in Postgres, with the policy keyed off a session variable the API sets per
   request from the authenticated claim.
2. **Application scoping** in the repository layer, which never exposes a query without a tenant.

RLS alone is one `SET ROLE` mistake from leaking. Application scoping alone is one forgotten `WHERE`
from the same. Together, a leak needs two independent mistakes.

Retrofitting tenancy is the migration everybody regrets, so it is here from the first table even
though the MVP seeds one school (→ `07`).

## Tables

### Identity and access

```sql
CREATE TABLE schools (
    id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    name         text        NOT NULL,
    timezone     text        NOT NULL,          -- delays are computed in school-local time
    created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id    uuid        NOT NULL REFERENCES schools(id),
    email        citext      NOT NULL,
    name         text        NOT NULL,
    role         text        NOT NULL,          -- admissions_head, counsellor, finance, admin
    created_at   timestamptz NOT NULL DEFAULT now(),
    UNIQUE (school_id, email)
);
```

`timezone` is not decoration. "Wait 3 days, skipping weekends" (→ D-05) is only answerable in a
specific zone, and a school group spanning cities cannot share one.

### Definitions

```sql
CREATE TABLE workflows (
    id                 uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id          uuid        NOT NULL REFERENCES schools(id),
    name               text        NOT NULL,
    stage              text        NOT NULL,     -- WorkflowStage
    state              text        NOT NULL,     -- Draft | Active | Paused
    active_version_id  uuid        NULL,         -- FK added after workflow_versions
    draft_definition   jsonb       NOT NULL,     -- the mutable working copy
    draft_revision     bigint      NOT NULL DEFAULT 1,
    created_by         uuid        NOT NULL REFERENCES users(id),
    created_at         timestamptz NOT NULL DEFAULT now(),
    updated_at         timestamptz NOT NULL DEFAULT now(),
    archived_at        timestamptz NULL
);

CREATE INDEX ON workflows (school_id, state) WHERE archived_at IS NULL;

CREATE TABLE workflow_versions (
    id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id     uuid        NOT NULL REFERENCES schools(id),
    workflow_id   uuid        NOT NULL REFERENCES workflows(id),
    version       integer     NOT NULL,
    definition    jsonb       NOT NULL,          -- immutable snapshot of the tree

    -- extracted from definition so the matcher can index rather than parse
    trigger_event          text    NOT NULL,
    grade_filter           text    NOT NULL,
    academic_year_filter   text    NOT NULL,
    reentry_rule           text    NOT NULL,

    node_count    integer     NOT NULL,
    published_by  uuid        NOT NULL REFERENCES users(id),
    published_at  timestamptz NOT NULL DEFAULT now(),
    UNIQUE (workflow_id, version)
);

-- the matcher's hot path
CREATE INDEX ON workflow_versions (school_id, trigger_event);
```

A workflow has one mutable `draft_definition` and many immutable versions. Activation copies the
draft into a new version and points `active_version_id` at it.

`draft_revision` is the optimistic-concurrency token. Two tabs editing one workflow is a real case in
a school office, and last-write-wins loses work silently.

### Runs

```sql
CREATE TABLE workflow_runs (
    id                   uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id            uuid        NOT NULL REFERENCES schools(id),
    workflow_version_id  uuid        NOT NULL REFERENCES workflow_versions(id),
    applicant_id         uuid        NOT NULL,   -- opaque; owned by the admissions core
    academic_year        text        NOT NULL,
    status               text        NOT NULL,   -- running | completed | cancelled | failed
    dedupe_key           text        NULL,       -- enforces the trigger's re-entry rule (→ 04)
    started_by_event_id  uuid        NOT NULL REFERENCES events(id),
    caused_by_run_id     uuid        NULL REFERENCES workflow_runs(id),
    chain_depth          integer     NOT NULL DEFAULT 0,
    started_at           timestamptz NOT NULL DEFAULT now(),
    ended_at             timestamptz NULL
);

CREATE INDEX ON workflow_runs (school_id, applicant_id);
CREATE UNIQUE INDEX ON workflow_runs (school_id, dedupe_key) WHERE dedupe_key IS NOT NULL;
CREATE INDEX ON workflow_runs (workflow_version_id, status);
```

`applicant_id` is a **foreign key to nothing**. It refers to a record in the admissions core. There is
no `applicants` table here, and adding one is how this service would quietly become a second system
of record.

`caused_by_run_id` and `chain_depth` exist for one workflow. Waitlist promotion re-fires its own
trigger by design (→ D-28), so a declined promotion starts a run for the next family. That is correct
and must keep working. It is also an unbounded chain, and a misconfiguration could make it a loop.
The depth counter is the circuit breaker (→ `04`).

### Cursors — how a Parallel is modelled

```sql
CREATE TABLE run_cursors (
    id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id     uuid        NOT NULL REFERENCES schools(id),
    run_id        uuid        NOT NULL REFERENCES workflow_runs(id),
    node_id       text        NOT NULL,          -- the node's id inside the definition
    status        text        NOT NULL,          -- ready | waiting | done | cancelled
    waiting_on    text        NULL,              -- timer | event | approval
    created_at    timestamptz NOT NULL DEFAULT now(),
    updated_at    timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX ON run_cursors (run_id, status);
```

One run has one cursor until it meets a Parallel, which creates one per path (→ D-39). A Branch does
not: it picks a path and moves the existing cursor.

The run completes when every cursor reaches an End or a terminal node. Modelling position as its own
row rather than a column on the run is what makes concurrent paths natural instead of a special case.

### Steps — the audit trail, and the idempotency key

```sql
CREATE TABLE run_steps (
    id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id     uuid        NOT NULL REFERENCES schools(id),
    run_id        uuid        NOT NULL REFERENCES workflow_runs(id),
    cursor_id     uuid        NOT NULL REFERENCES run_cursors(id),
    node_id       text        NOT NULL,
    node_kind     text        NOT NULL,
    attempt       integer     NOT NULL DEFAULT 1,
    outcome       text        NOT NULL,          -- executed | skipped | failed | expired
    detail        jsonb       NOT NULL,          -- branch taken, condition evaluated, error
    occurred_at   timestamptz NOT NULL DEFAULT now(),
    UNIQUE (run_id, node_id, attempt)
);
```

The unique constraint is the idempotency guarantee. Replaying a cursor after a crash cannot record a
step twice, and the outbox row that carries the effect is written in the same transaction.

`detail` is what makes a run readable afterwards. For a Branch it holds the field, the value read and
the path taken, so "why did this family get the regret letter?" has an answer.

### Timers and events

```sql
CREATE TABLE timers (
    id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id     uuid        NOT NULL REFERENCES schools(id),
    cursor_id     uuid        NOT NULL REFERENCES run_cursors(id) ON DELETE CASCADE,
    fire_at       timestamptz NOT NULL,
    kind          text        NOT NULL,          -- delay | give_up
    claimed_at    timestamptz NULL,
    claimed_by    text        NULL
);

CREATE INDEX ON timers (fire_at) WHERE claimed_at IS NULL;

CREATE TABLE events (
    id                uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id         uuid        NOT NULL REFERENCES schools(id),
    source_event_id   text        NOT NULL,      -- the core's id, for dedupe
    type              text        NOT NULL,      -- TriggerEvent
    applicant_id      uuid        NOT NULL,
    payload           jsonb       NOT NULL,
    received_at       timestamptz NOT NULL DEFAULT now(),
    processed_at      timestamptz NULL,
    UNIQUE (school_id, source_event_id)
);
```

`UNIQUE (school_id, source_event_id)` is where at-least-once delivery stops being a problem. A
redelivered event is a no-op.

The partial index on `timers` keeps the scheduler's poll cheap: only unclaimed timers are indexed, so
the index stays small however many have already fired.

### Outbox and effects

```sql
CREATE TABLE outbox (
    id               uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id        uuid        NOT NULL REFERENCES schools(id),
    run_step_id      uuid        NOT NULL REFERENCES run_steps(id),
    kind             text        NOT NULL,       -- email | task | notify | status | allocate | fee
    idempotency_key  text        NOT NULL,
    payload          jsonb       NOT NULL,
    status           text        NOT NULL,       -- pending | sent | failed | dead
    attempts         integer     NOT NULL DEFAULT 0,
    next_attempt_at  timestamptz NULL,
    last_error       text        NULL,
    UNIQUE (school_id, idempotency_key)
);

CREATE INDEX ON outbox (status, next_attempt_at) WHERE status = 'pending';
```

The idempotency key is derived, not random: `run_id:node_id:attempt`. The same step can be dispatched
twice and the downstream system sees one instruction.

`attempts` and `next_attempt_at` implement the retry block from Round 2 (→ D-21), which is delivery
retry and nothing else. Retrying a status update or an allocation would be wrong, so those kinds are
dispatched with attempts capped at one.

### Approvals

```sql
CREATE TABLE approvals (
    id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id     uuid        NOT NULL REFERENCES schools(id),
    run_step_id   uuid        NOT NULL REFERENCES run_steps(id),
    cursor_id     uuid        NOT NULL REFERENCES run_cursors(id),
    approver_role text        NOT NULL,
    decided_by    uuid        NULL REFERENCES users(id),
    decision      text        NULL,              -- approved | rejected
    requested_at  timestamptz NOT NULL DEFAULT now(),
    decided_at    timestamptz NULL
);
```

An Adjust fee node with an approval gate parks its cursor until someone with the named role decides
(→ D-25). That is a third way to wait, alongside a clock and an event, and it is the only one with no
timeout by default — money should not apply itself because nobody looked.

## What is deliberately absent

| Not here                          | Because                                                                             |
| --------------------------------- | ----------------------------------------------------------------------------------- |
| `applicants`                      | Owned by the admissions core. A copy here is a second source of truth               |
| `fees`, `payments`                | Same. The Adjust fee node states an intent a finance system honours (→ D-37)        |
| `nodes`, `edges`                  | The graph is a document. See the top of this file                                   |
| `email_templates`                 | Round 2 has subjects, not templates. When templates arrive they are their own thing |
| A soft-delete flag on every table | Only `workflows` needs one. Runs are history and are never deleted                  |
