# 06 · Alternatives considered

**Answers:** what else we looked at, and what each would have cost.
**Read after:** anything in this folder that stated a choice without arguing it.

Same shape as the Round 2 decision log: options, choice, why, cost. Numbered `A-nn` so they do not
collide with `D-nn`.

### A-01 · Build the execution engine, rather than adopting a workflow engine
**Options** Temporal · AWS Step Functions · Postgres-backed engine of our own.
**Choice** our own, on Postgres.
**Why** Temporal is genuinely better at this than anything we would write. Durable timers, retries,
replay, visibility — all of it solved, and solved by people who have thought about it longer.
What it does not solve is the shape of our problem. Our workflows are authored by school
administrators in a UI, stored as data, and versioned per school. Temporal workflows are *code*,
deployed with the service. Running user-authored graphs on Temporal means writing an interpreter
whose workflow definition is "walk this JSON", at which point Temporal is providing durable timers
and retries, and we are still writing the engine.
It also adds an operational dependency — a Temporal cluster, or Temporal Cloud — to a product whose
entire persistence need is one Postgres table of timers and one of runs.
**Cost** we now own the hard parts: exactly-once effects, crash recovery, timer drift, backpressure.
`04` is long because of this choice. If the workflow count reaches the thousands, or the durations
stretch to months, this is the first decision to revisit.
**When it flips** when a run needs to survive weeks with complex compensation, or when we want
replay-based debugging. Both are plausible in two years and neither is Stage 4.

### A-02 · The graph as a JSONB document, not node and edge tables
**Options** normalised `nodes` + `edges` · one JSONB document per version · event-sourced edits.
**Choice** JSONB, with the few filterable fields extracted into columns.
**Why** the graph is always read whole and, once published, never changes. Both of the usual
arguments for normalising — partial reads and independent updates — are absent. A recursive CTE to
rebuild a tree on every run advance is real cost for no benefit.
Shape is already enforced by a closed vocabulary (→ D-23) validated on write and on read. A
`node_kind` check constraint would restate that in a second place and still not catch a Branch with
one path, which is the constraint that actually matters (→ D-39).
**Cost** the database cannot answer "which workflows email the Principal?" without a JSONB path
query. We accept that, and extract `trigger_event`, `grade_filter` and `academic_year_filter` because
the Matcher runs those on the hot path.
**When it flips** when someone wants to query across node internals routinely — a template library, or
"find every workflow touching the token fee". A generated projection table would serve that without
normalising the source of truth.

### A-03 · An outbox in Postgres, not Kafka
**Options** Kafka · Redis Streams or SQS · a Postgres outbox table with a poller.
**Choice** the outbox table.
**Why** the effect and the record of the effect have to be atomic. If a step is written and the
message is lost, a family gets nothing and the run believes it acted. If the message is sent and the
step is not written, a crash re-sends it.
An outbox in the same database makes that one transaction. With Kafka it is two systems and a
distributed-transaction problem, usually solved with — an outbox table.
Volume also says so. A large school group is thousands of events a day, not thousands a second.
Postgres `SKIP LOCKED` handles that comfortably, and we already need Postgres.
**Cost** polling has latency, roughly the poll interval, and it does not fan out to other consumers.
If a second service ever wants to react to workflow events, this becomes a bottleneck.
**When it flips** at a second consumer, or when throughput outgrows a single poller. The outbox is
also the standard way to *feed* Kafka later, so this is a step towards it rather than away.

### A-04 · Immutable versions, not a mutable definition
**Options** no versioning, runs read the current definition · a full definition snapshot on each run
· immutable published versions, runs pin one.
**Choice** immutable versions.
**Why** without it, editing a live workflow changes what happens to applicants already inside it. A
family halfway through the token-fee flow would start following a diagram nobody applied to them, and
the audit trail would be a lie.
Snapshotting per *run* would also work and is simpler to reason about, but at a few hundred runs per
workflow it stores the same tree a few hundred times, and "which version did we publish in April?"
becomes unanswerable.
**Cost** two representations of a workflow, a draft and its versions, and a UI that has to be clear
about which you are looking at. Activation becomes a real operation rather than a flag.

### A-05 · Shared schema with row-level security, not a schema or database per school
**Options** one database per school · one schema per school · one shared schema with `school_id` and
RLS.
**Choice** shared schema, RLS plus application scoping.
**Why** schema-per-tenant makes migrations a fan-out over every school, and a school group with
forty campuses turns one migration into forty. Database-per-tenant multiplies that by connection
pools and backups.
The shared schema costs one column and a discipline, and the discipline is enforceable in two
independent places (→ `02`).
**Cost** a bug in scoping is a cross-tenant leak rather than an error. That is why it is defended
twice, and why `404` rather than `403` is returned for another school's id (→ `03`).
**When it flips** on a contractual requirement for physical isolation, which large institutions do
sometimes demand.

### A-06 · REST, not gRPC or GraphQL
**Options** gRPC with a grpc-gateway · GraphQL · REST over JSON.
**Choice** REST.
**Why** there is one consumer, and it is a browser. gRPC's win is service-to-service typing and
streaming, neither of which applies; via grpc-web it costs a gateway and a proxy for typing we get
from a generated OpenAPI client.
GraphQL solves over-fetching across many resources. Our resources are a workflow, its versions and
its runs, and the builder wants whole objects. The flexibility would go unused and the caching would
get harder.
**Cost** if a second service consumes this, REST is the weaker contract. The mitigation is that
OpenAPI is the source of truth and the Go handlers are generated from it, so the schema is not
prose.
**When it flips** the first internal consumer. In a fleet already speaking gRPC, matching it is worth
more than a browser-shaped optimum.

### A-07 · Go, and paying for a duplicated model
**Options** Node with TypeScript, sharing the model with the builder · Go.
**Choice** Go.
**Why** it matches the team and the fleet, and it is the better fit for the execution engine
specifically: long-lived workers, timers, and concurrency that Go expresses directly.
The cost is real and worth naming. The node vocabulary already exists as TypeScript enums, and the
engine needs the same vocabulary. Go means it exists twice.
**How the cost is contained** the vocabulary is generated, not written twice. One source — the Zod
schemas — emits TypeScript types for the builder and JSON Schema for the Go service to validate
against and generate structs from. A new trigger event is one edit and two builds.
**Cost even so** a generation step in CI, and a class of bug where the two halves are built from
different commits. A shared TypeScript backend would have made this impossible rather than merely
managed.

### A-08 · Keep the hand-built canvas, not React Flow
**Options** React Flow (xyflow) · D3 · Cytoscape · the existing CSS layout.
**Choice** keep what exists.
**Why** React Flow is excellent and solves problems we do not have. It gives free-form positioning,
panning, zooming and edge routing for an arbitrary graph. Our model is a **tree**, laid out
automatically, with no positions to store and no edges to route.
It would also undo Round 2 decisions on purpose. D-15 chose click-to-add over drag-and-drop
deliberately, and `docs/07` lists zoom and pan as *consciously absent rather than faked*. Adopting a
library whose main offer is the thing we chose not to build is backwards.
The current canvas is roughly 250 lines and every node prints its own configuration (→ D-07).
**Cost** if the model ever becomes a graph — a join node, which `docs/07` names as an open question —
hand-rolled layout gets hard quickly, and that is the moment to reconsider.

### A-09 · A store for builder state, not Redux or Context
**Options** more `useState` · React Context · Redux Toolkit · Zustand.
**Choice** Zustand.
**Why** Context re-renders every consumer on any change, and the canvas has hundreds of subscribers.
Redux Toolkit would work and brings devtools and time-travel that suit an undo-heavy editor, but it
brings a provider, slices, and boilerplate disproportionate to five pieces of state.
Zustand's selector subscriptions mean a node re-renders when its own slice changes.
**Cost** less structure than Redux, so discipline about what belongs in the store is on us. Server
state stays in TanStack Query and does not leak into it; that boundary has to be held deliberately.

### A-10 · Timers in the database, not in the process
**Options** a goroutine sleeping per delay · a cron job per workflow · rows in a `timers` table with
a poller.
**Choice** the table.
**Why** a sleeping goroutine dies with the process, and admissions delays are measured in days. A
deploy on Tuesday would silently drop every reminder due on Thursday.
Cron per workflow inverts the problem: it scales with workflows rather than with waiting applicants,
and it cannot express "three days from *this* applicant's step".
**Cost** poll latency, so a delay fires within the poll interval rather than to the second. For waits
measured in days that is irrelevant, and the partial index keeps the poll cheap however many timers
have already fired.

### A-11 · Ship the engine inside the API binary
**Options** separate services for API, matcher, runner and scheduler · one binary, workers behind a
flag.
**Choice** one binary.
**Why** they already communicate through the database rather than in memory, so splitting them later
is a deployment change, not a rewrite. Splitting now would buy independent scaling that nothing needs
and cost four deploy targets, four sets of config, and local development that needs four processes.
**Cost** a runaway execution loop can starve API requests in the same process. Mitigated by separate
connection pools and a worker concurrency cap, and it is the first thing to split under load.

## The one we would revisit first

**A-01.** Everything else here is a normal engineering trade-off with a clear trigger for revisiting.
Building the engine is the one that puts genuinely hard distributed-systems problems inside our code
rather than inside a dependency, and `04` is long because of it.

It is the right call for an MVP that has to be understood, demonstrated and reviewed in a small
number of weeks. It would be the wrong call for a product with a thousand schools and workflows that
run for a term.
