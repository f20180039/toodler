# 04 · Business logic and edge cases

**Answers:** how a run advances, what each node means at run time, and everything we could think of
that goes wrong.
**Read after:** `03-api-design.md`.

## Starting a run

An event arrives. The Matcher turns it into zero or more runs.

1. **Record it.** Insert into `events`, keyed on the source id. A redelivery is a no-op.
2. **Find candidates.** Active versions for this school whose `trigger_event` matches.
3. **Apply filters.** Grade and academic year, where the trigger sets them. *All grades* matches
   everything.
4. **Check re-entry.** Below.
5. **Start.** Insert the run, its first cursor at the trigger's child, and advance.

A workflow in **Draft** or **Paused** is not a candidate. Draft has never been published; Paused is a
deliberate stop.

### Re-entry

Round 2 put a re-entry rule on the trigger (→ D-14). At run time it is a uniqueness constraint, and
it is enforced in the database rather than by a check-then-insert, because two events arriving
together would both pass a check.

`workflow_runs` carries a `dedupe_key`:

| Rule                   | Key                                      |
| ---------------------- | ---------------------------------------- |
| Once only              | `workflow_id:applicant_id`               |
| Once per academic year | `workflow_id:applicant_id:academic_year` |
| Every time             | `NULL`                                   |

```sql
ALTER TABLE workflow_runs ADD COLUMN dedupe_key text NULL;
CREATE UNIQUE INDEX ON workflow_runs (school_id, dedupe_key) WHERE dedupe_key IS NOT NULL;
```

Postgres permits many NULLs in a unique index, so *Every time* needs no special case. A duplicate
insert raises a constraint violation, which the Matcher treats as "already ran" and moves on.

Waitlist promotion is the one workflow that ships set to *Every time*, and the whole loop depends on
it (→ D-28).

## Advancing a cursor

The Runner is a loop. Read the cursor, read the node from the pinned version, decide, write, move.

It stops when the cursor **blocks** (a delay, an event, an approval) or **ends**.

| Node              | At run time                                                               | Blocks?   |
| ----------------- | ------------------------------------------------------------------------- | --------- |
| **Trigger**       | Entry only. Never executed as a step                                      | —         |
| **Send email**    | Writes an outbox row. Does not wait for delivery                          | No        |
| **Notify team**   | Same                                                                      | No        |
| **Create task**   | Creates a task in the school's task surface. Does not wait for completion | No        |
| **Update status** | Calls the admissions core to set the field                                | No        |
| **Allocate**      | Calls the core with the rule, not the answer. The core picks              | No        |
| **Adjust fee**    | Records the intent. Parks if approval is required                         | Sometimes |
| **Branch**        | Reads the field, picks a path, moves the cursor                           | No        |
| **Parallel**      | Forks one cursor per path                                                 | No        |
| **Delay**         | Parks on a timer, an event, or a date                                     | Yes       |
| **End**           | Closes the cursor                                                         | —         |

**Create task does not block.** Round 2 is explicit that a path may end in a task a human owns. The
workflow's job is to put the work in front of someone, not to wait for them.

**Allocate sends the rule, not the result.** "Balance across A/B/C" is a decision only the core can
make, because only the core knows the current sizes (→ D-18). Computing it here would need a copy of
the class lists, which is the second-source-of-truth mistake.

### How a Branch decides

1. Read the field from the admissions core.
2. Walk the paths **in order**. The first whose condition matches wins.
3. If none match, take the fallback: the path with no value (→ D-17).

`is empty` and `is not empty` are conditions in their own right and are evaluated normally. `more
than` and `less than` compare a day count as an integer (→ D-33).

A branch with two or more unset paths is ambiguous. The builder warns, and activation refuses (→
D-09), so an ambiguous branch can exist in a draft and can never run.

Every decision is written to `run_steps.detail`: the field, the value read, and the path taken. That
is what makes "why did this family get the regret letter?" answerable six months later.

### How a Parallel forks

One cursor becomes one per path. They advance independently and can be at different nodes, blocked on
different things.

The run completes when **every** cursor is done. One path failing does not stop the others; the run
ends as `completed` with failed steps recorded, because the family who got two of three emails is in
a different position from the family who got none.

There is no join. Paths never rejoin — the model is a tree, not a graph, and `docs/07` names that as
an open question rather than pretending otherwise.

## Waiting

Three ways a cursor waits, and they behave differently.

| Waiting on  | Wakes when                                    | Give-up         |
| ----------- | --------------------------------------------- | --------------- |
| A duration  | The timer fires                               | —               |
| An event    | The event arrives, or the give-up timer fires | Yes, in days    |
| A date      | The date arrives                              | —               |
| An approval | Someone with the role decides                 | None by default |

**Durations are calendar time in the school's timezone, not elapsed hours.** "Wait 3 days" from
Thursday 14:00 means Sunday 14:00 local, whatever daylight saving did in between. Skipping weekends
then pushes it to Monday (→ D-05). Computing in UTC gets this wrong twice a year, in the direction
that sends a parent an email at 03:00.

**An approval has no timeout on purpose.** A concession is money leaving the school (→ D-25). A gate
that auto-approves after a week is not a gate. Instead, pending approvals are surfaced in the API and
can be chased.

## Edge cases

### The workflow changes underneath a run

| Case                       | What happens                                                                |
| -------------------------- | --------------------------------------------------------------------------- |
| The draft is edited        | Nothing. Runs pin a version, and drafts are not versions                    |
| A new version is activated | In-flight runs finish on their old version. New events start on the new one |
| The workflow is paused     | Every cursor stops. Timers still fire, but the Runner re-parks them         |
| The workflow is resumed    | Cursors continue. Timers that came due during the pause fire at once        |
| The workflow is archived   | In-flight runs are cancelled and recorded as such                           |

Pausing halting in-flight runs is the deliberate reading of D-10. Pause exists because the response
to an incident is "stop it now", and a pause that only stops *new* applicants does not stop the
incident.

Resuming has a sharp edge worth naming: a long pause means a burst of overdue timers, so a family
could get a reminder that reads as if the school forgot them for a fortnight. The scheduler releases
them in batches, and a resume warns how many are overdue.

### The applicant changes underneath a run

| Case                                 | What happens                                                                               |
| ------------------------------------ | ------------------------------------------------------------------------------------------ |
| The applicant withdraws              | Every other in-flight run for them is cancelled. The withdrawal workflow starts            |
| The applicant pays during a delay    | The delay is not interrupted. The branch after it reads current state                      |
| The applicant is deleted in the core | Dispatchers get a `404`. The run fails cleanly and is recorded                             |
| Two events arrive out of order       | Ordered by `occurredAt`, not arrival. Events older than a run's terminal state are ignored |

The second row is `docs/07`'s open question 2, and this is the answer: **a duration delay does not
re-evaluate.** The branch that follows it does, because it reads live state when it runs.

The alternative is to cancel a delay the moment the state it waits on changes. That is what *wait
until an event* already provides, and workflows use it exactly where it matters: 3, 5, 8 and 9 all
wait on *Payment received*.
Making every delay behave that way would break the term-fee ladder (→ workflow 12). Its whole point
is to check twice.

The honest gap is a workflow-level **goal**: an exit condition that removes an applicant the moment
it is met. That is `docs/07`'s open question 3, it would simplify workflow 8 visibly, and it is not in
this design.

### Delivery fails

| Case                     | What happens                                                  |
| ------------------------ | ------------------------------------------------------------- |
| An email bounces         | Retried per the node's retry block (→ D-21), then marked dead |
| Retries are exhausted    | The step is recorded as failed. **The run continues**         |
| A status update fails    | Retried once, then the run fails. It is not safe to continue  |
| The task surface is down | Outbox retries. The run continues                             |

The distinction matters. A failed *email* is a message a family did not get, which is bad. A failed
*status update* means the workflow's model of the applicant is now wrong, and every later branch will
read stale state. The first is recoverable by resending; the second is not recoverable by continuing.

Delivery retry is delivery retry only. A status update or an allocation is dispatched with one
attempt, because re-running it is either a no-op or actively wrong (→ D-21).

### The waitlist loop

This is the one that can run away.

A declined promotion sets *Offer status → Expired*, which releases the seat, which fires *Seat
released*, which promotes the next family (→ D-28). Correct, and it must keep working — that is how a
waitlist drains.

It is also an unbounded chain with no natural stop other than the intake status or the waitlist
running out. Two guards:

- **`chain_depth`.** Each run records the run that caused it. A chain deeper than a configured limit,
  default 50, stops and raises an alert rather than continuing.
- **The intake guard.** Workflow 11 checks *Intake status* at the top (→ D-29). Once the intake is
  Full or Closed the chain ends on its first branch.

The known gap: the intake is checked when a run *starts*, not when the offer is made three days
later. An intake that closes mid-promotion will still see that offer go out. Re-reading the guard
before the offer step would close it, and it costs a second read. Worth doing, and named here rather
than discovered in production.

### Two workflows on one trigger

*Payment received* starts both the registration-fee workflow and the enrolment workflow. That is
intended, not a race: each branches immediately on *which* fee arrived, and one of them ends on its
first branch (→ D-31).

This is why the generic `Payment status` had to go. With one status, both workflows would read
"Pending" and neither could tell whether it was theirs.

### Scheduling under load

| Case                                                  | What happens                                                                        |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------- |
| The scheduler is down for hours                       | Timers fire late, in a burst. Claimed in batches with jitter                        |
| Two schedulers run at once                            | `SELECT … FOR UPDATE SKIP LOCKED`. A timer is claimed once                          |
| A worker dies mid-step                                | The step transaction rolls back. The cursor is retried from its last committed step |
| A worker dies after the step, before the outbox flush | The outbox row is in the same transaction. It is picked up by the next flush        |
| The clock skews backwards                             | Timers compare against `now()` with no tolerance. A skew delays, never fires early  |

The single transaction around `run_steps` and `outbox` is what makes the crash cases boring. There is
no window in which an effect happened but was not recorded, or was recorded but never happens.

### Validation caught at activation

These cannot reach a run, because activation refuses them (→ D-09):

- A branch with two or more unset paths
- An email with no recipient or no subject
- A concession over 100%, or with approval required and no approver named
- An allocate with an empty pool, or *Pick one* with nothing picked
- A duration delay with no amount
- A Parallel or a Branch left with one path
- A *wait until event* whose give-up is zero

## What a run cannot do

Worth stating, because each is a question an interviewer might reach for.

| Not possible                    | Why                                                                           |
| ------------------------------- | ----------------------------------------------------------------------------- |
| Loop                            | The model is a tree. The waitlist "loop" is the trigger firing again (→ D-28) |
| Rejoin after a fan-out          | No join node. Open question in `docs/07`                                      |
| Branch on two fields at once    | One field per branch (→ D-03). Nest branches instead                          |
| Move money                      | Adjust fee records an intent a finance system honours (→ D-37)                |
| Read another applicant's state  | A run is scoped to one applicant                                              |
| Start another workflow directly | Only by causing an event the other workflow triggers on                       |
