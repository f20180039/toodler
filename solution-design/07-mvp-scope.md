# 07 · MVP scope for Stage 4

**Answers:** what to build for the hosted MVP, in what order, and what to leave out.
**Read after:** the rest of this folder.

Stage 4 asks for a hosted frontend and backend with "basic workflow-builder functionality working".
The design in `01`–`05` is the whole product. This is the cut.

## The cut

The MVP is **authoring, persisted, multi-user, with a real lifecycle** — and a **narrow slice of
execution** that proves the engine design rather than implementing all of it.

Authoring alone would be Round 2 with a database, and would not answer the question the design
exists to answer. Full execution is six dispatchers against an admissions core that does not exist
yet.

| Build                                       | Why it is in                                            |
| ------------------------------------------- | ------------------------------------------------------- |
| Auth, one school, three roles               | Every other decision assumes a tenant and a role        |
| Workflow CRUD, list, archive                | The gap `docs/07` and D-10 both name                    |
| Draft autosave, with `If-Match`             | Persistence is the point of having a backend            |
| Server-side validation                      | The rules have to live somewhere that is not the client |
| Activation, with versioning                 | The single most consequential design decision (→ A-04)  |
| Draft / Active / Paused                     | Already designed and built in the UI (→ D-10)           |
| Event ingest, with dedupe                   | The entry point to everything executable                |
| The Runner, for the full node set           | The interesting logic: branches, parallels, fallbacks   |
| The Scheduler and durable delays            | Nothing about the engine is credible without it         |
| Two dispatchers: **email** and **task**     | Enough to show an effect leaving the system             |
| Run history, per workflow and per applicant | Answers "did this actually go out?"                     |
| Seeding the fifteen Round 2 workflows       | The demo is a real journey, not a toy                   |

| Defer                            | Why it is out                                                          |
| -------------------------------- | ---------------------------------------------------------------------- |
| The remaining four dispatchers   | They need an admissions core to call. Stubbed, and recorded as steps   |
| Adjust fee, end to end           | Needs a fee ledger, which nothing owns yet (→ D-37)                    |
| Approval gates                   | Needs the fee node to mean something first                             |
| Export / import                  | Useful, not on the critical path                                       |
| Multi-school onboarding          | Schema supports it. No UI for it                                       |
| Bulk re-run over past applicants | Wanted and genuinely dangerous. Needs a dry run and a cap              |
| Templates, WhatsApp, analytics   | Round 2 already deferred these (→ D-16)                                |
| Offline editing                  | The prototype has no persistence at all today. This is already forward |

**The four stubbed dispatchers still write `run_steps`.** A status update that would have called the
admissions core records exactly what it would have sent. The run advances, the timeline is complete,
and swapping the stub for a real client later changes one file. That keeps the branches downstream of
a status change genuinely exercised, rather than untested until integration.

## Build order

Each step is demonstrable on its own, which matters when the deadline moves.

**1. Skeleton and deploy.** Go service, Postgres, migrations, health check, on Render next to the
existing static site. Deploy on day one, so hosting is never the thing that goes wrong at the end.

**2. Auth and tenancy.** Sign-in, JWT, `school_id` in every claim, RLS policies, one seeded school.
Do this before any real table exists — retrofitting tenancy is the migration everyone regrets.

**3. Workflows, drafts, validation.** CRUD, `PUT /draft` with `If-Match`, validation shared with the
client via generated schema. At this point the Round 2 builder is talking to a server.

**4. The list screen and lifecycle.** Create, archive, activate, pause, resume, versions. The
activation review now renders the server's summary.

**5. Events, Matcher, Runner.** Every node kind, all dispatchers stubbed. Testable end to end without
sending anything — this is the step where `04` becomes code.

**6. Scheduler and delays.** Durable timers, weekend skipping in school-local time, wait-until-event.

**7. Email and task dispatchers.** The first real effects.

**8. Run history.** The timeline, per workflow and per applicant.

Steps 1–4 are a working product. Steps 5–8 are what makes it a workflow *engine*. If time runs short,
shipping 1–4 well beats shipping all eight badly, and the recording can walk the design for the rest.

## Testing

The engine is where the risk is, and it is testable without a network.

| Layer           | Approach                                                                        |
| --------------- | ------------------------------------------------------------------------------- |
| Tree operations | The 47 existing tests, unchanged. They pin the shape invariant (→ D-39)         |
| Validation      | Table-driven, one case per activation rule in `04`                              |
| Runner          | Golden tests: a version, a sequence of events, an expected `run_steps` timeline |
| Scheduler       | A fake clock. No test waits three days                                          |
| Repositories    | Against real Postgres in CI, not a mock. RLS is the thing being tested          |
| Tenancy         | An explicit test that school A cannot read school B, per endpoint               |
| API             | Generated client against a running service                                      |

The golden tests are the ones worth writing first. Each of the fifteen Round 2 workflows becomes a
fixture: feed it the events its journey implies, assert the timeline. That turns `docs/02` from
documentation into a test suite, and it is how the edge cases in `04` stop being prose.

## Definition of done

- Both services deployed and reachable, with a seeded school and the fifteen workflows.
- A workflow can be created, edited, validated, activated and paused from the UI.
- An event posted to the API starts a run that advances through branches, parallels and a delay, and
  sends an email.
- The run timeline is visible in the UI, showing which path each branch took and why.
- `make gate` equivalent green: build, vet, lint, tests, migrations applied cleanly from empty.
- A short recording covering the design, the cut, and one thing that was harder than expected.

## The risks worth naming now

| Risk                                 | Mitigation                                                            |
| ------------------------------------ | --------------------------------------------------------------------- |
| The engine expands to fill the time  | Steps 1–4 ship first and stand alone                                  |
| No admissions core to integrate with | Stubbed dispatchers that record what they would send                  |
| Timers are hard to demonstrate       | A dev endpoint to advance the fake clock. Never enabled in production |
| Seed data drifts from `docs/02`      | Seeds generated from the existing `src/data/flows.ts`, not retyped    |
| Tenancy bugs found late              | Tested per endpoint from step 2, not at the end                       |

The seed-drift risk is the quiet one. The fifteen workflows exist as TypeScript today, and retyping
them into Go fixtures would produce a demo that slowly stops matching its own documentation. Export
them once, at build time, and the documentation stays the source of truth.
