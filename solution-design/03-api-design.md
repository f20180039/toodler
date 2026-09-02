# 03 · API design

**Answers:** the endpoints, their contracts, and the rules that hold at the seam.
**Read after:** `02-database-schema.md`.

## Shape

REST over JSON, versioned at `/v1`. Not gRPC, and the reason is narrow: the only consumer is a
browser, and adding grpc-web plus a gateway buys type safety we get more cheaply from a generated
OpenAPI client. If a second service consumes this later, that calculus changes (→ `06`).

| Concern     | Decision                                                        |
| ----------- | --------------------------------------------------------------- |
| Auth        | Bearer JWT. Claims carry `school_id` and `role`                 |
| Tenancy     | Never a parameter. Always from the token                        |
| Errors      | RFC 9457 `application/problem+json`                             |
| Concurrency | `If-Match` on the draft revision                                |
| Idempotency | `Idempotency-Key` header on every POST that causes an effect    |
| Pagination  | Cursor-based. `?limit=&after=`                                  |
| Time        | RFC 3339, always UTC on the wire. Rendered in school-local time |

**`school_id` never appears in a path or a body.** It is read from the token, every time. An endpoint
that accepts a tenant id is an endpoint that can be asked for another school's data, and no amount of
checking afterwards is as safe as not accepting it.

## Workflows

```http
GET    /v1/workflows                     list, filterable by stage and state
POST   /v1/workflows                     create, starting as a Draft
GET    /v1/workflows/{id}                the workflow, with its draft definition
PATCH  /v1/workflows/{id}                rename, restage
DELETE /v1/workflows/{id}                archive; never a hard delete
```

```http
PUT    /v1/workflows/{id}/draft          replace the draft definition
POST   /v1/workflows/{id}/validate       validate without saving
POST   /v1/workflows/{id}/activate       snapshot a version, go Active
POST   /v1/workflows/{id}/pause          Active → Paused
POST   /v1/workflows/{id}/resume         Paused → Active
```

### Saving a draft

```http
PUT /v1/workflows/{id}/draft
If-Match: 41
Content-Type: application/json

{ "definition": { "id": "e-trigger", "kind": "trigger", … } }
```

```http
200 OK
{ "revision": 42, "warnings": [ { "nodeId": "e-email-1", "message": "Add a subject" } ] }
```

A stale `If-Match` returns `409`, with the current revision and definition, so the client can merge
rather than clobber. Two people editing one workflow is ordinary in a school office.

**Warnings are returned, never enforced.** A draft saves in any state (→ D-09). The array is what
feeds the header count in the builder.

### Activation, which is the interesting one

```http
POST /v1/workflows/{id}/activate
Idempotency-Key: 0f1c…
```

```http
201 Created
{
  "versionId": "…", "version": 7, "publishedAt": "2026-09-02T09:14:00Z",
  "summary": {
    "startsWhen": "Application submitted · Grade 6 · 2026–27",
    "outward":  [ { "nodeId": "a-email-parent", "detail": "→ Parent / Guardian · \"We've received…\"" } ],
    "work":     [ { "nodeId": "a-task-review",  "detail": "→ Admissions officer · Medium · due in 2 days" } ],
    "changes":  [ { "nodeId": "a-status",       "detail": "Application status → Under review" } ]
  }
}
```

```http
422 Unprocessable Content
{
  "type": "https://toddle.dev/problems/workflow-incomplete",
  "title": "This workflow cannot be activated",
  "incomplete": [ { "nodeId": "a-email-parent", "message": "Add a subject" } ]
}
```

Two things are deliberate.

**`422` on an incomplete workflow.** This is the one place validation stops being advisory (→ D-09,
D-10). The endpoint refuses, and names every offending node.

**The `summary` is computed server-side.** The Round 2 builder already assembles this from the nodes
(`src/utils/activation.ts`), and it would be easy to leave it there. It moves because the review is
the last thing standing between a draft and three hundred emails, and it has to describe what the
*server* will run, not what the client believes it will.

## Versions and runs

```http
GET /v1/workflows/{id}/versions                  the publish history
GET /v1/versions/{versionId}                     one immutable snapshot
GET /v1/versions/{versionId}/runs                runs of that version
GET /v1/runs/{runId}                             one run, with its cursors
GET /v1/runs/{runId}/steps                       the timeline
GET /v1/applicants/{applicantId}/runs            everything that ran for one family
```

That last endpoint is the one an admissions officer actually wants. "What have we sent this family?"
is unanswerable today, and answering it is most of the argument for having a backend.

```http
GET /v1/runs/{runId}/steps

{ "steps": [
  { "nodeId": "dc-branch", "kind": "branch", "outcome": "executed",
    "occurredAt": "2026-04-02T10:00:00Z",
    "detail": { "field": "Decision", "read": "Offered", "pathTaken": "Offered", "pathId": "dc-status-offer" } },
  { "nodeId": "dc-delay-offer", "kind": "delay", "outcome": "executed",
    "detail": { "mode": "duration", "waitedUntil": "2026-04-09T10:00:00Z", "skippedWeekend": true } }
] }
```

`detail` carries the field read and the path taken. Without it, a branch is a black box after the
fact.

## Events

```http
POST /v1/events        from the admissions core, service-to-service
```

```json
{
  "sourceEventId": "adm-evt-8837",
  "type": "Payment received",
  "applicantId": "…",
  "occurredAt": "2026-04-02T09:00:00Z",
  "payload": { "grade": "Grade 6", "academicYear": "2026–27", "fee": "Admission fee" }
}
```

Returns `202 Accepted`. The response says the event was durably recorded, not that anything ran —
matching runs are started asynchronously.

`sourceEventId` is required and unique per school. Redelivery is a no-op (→ `02`), which is what lets
the core retry freely.

## Approvals

```http
GET  /v1/approvals?status=pending        what is waiting on me
POST /v1/approvals/{id}/decide           { "decision": "approved" }
```

Only a user holding the named role may decide, and the check is server-side. A concession is money
leaving the school (→ D-25), so the authority for it cannot be a client-side disable.

## Reference data

```http
GET /v1/vocabulary
```

Returns the closed lists: trigger events, admission fields with their values, roles, operators per
field kind, fee heads. The builder renders from this rather than from its own copy.

Today `src/constants/admissions.ts` and `src/types/admissions.ts` hold that vocabulary in the client.
Serving it means the two cannot drift, and a school-specific extension (a custom section pool, an
extra concession category) has somewhere to live later.

The trade-off is a round trip before the builder can render. It is cacheable with a long `max-age`
and an `ETag`, because it changes on deploy, not on use.

## Errors

RFC 9457 throughout.

| Status | When                                                                    |
| ------ | ----------------------------------------------------------------------- |
| `400`  | Malformed JSON, or a field outside its closed list                      |
| `401`  | No token, or an expired one                                             |
| `403`  | Authenticated, but the role cannot do this                              |
| `404`  | Not found, or belongs to another school. Deliberately indistinguishable |
| `409`  | Stale `If-Match`, or a lifecycle transition that is not legal           |
| `422`  | The graph is invalid, or incomplete at activation                       |
| `429`  | Rate limited                                                            |

`404` rather than `403` for another school's workflow is deliberate. `403` confirms the id exists,
which is a small leak but a real one.

## What the API does not do

| Not offered                                     | Because                                                                            |
| ----------------------------------------------- | ---------------------------------------------------------------------------------- |
| An endpoint to advance a run by hand            | Runs advance from events and timers. A manual poke is a debugging tool, not an API |
| Cancelling a single step                        | The unit is the run. Cancel it, or pause the workflow                              |
| Editing a published version                     | Versions are immutable (→ `01`). Edit the draft and activate again                 |
| Reading applicant data                          | Not ours. The builder asks the admissions core directly                            |
| Bulk re-running a workflow over past applicants | Wanted, and genuinely dangerous. Needs a dry run and a cap first (→ `07`)          |
