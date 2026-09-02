# Round 3 · Solution design

**Answers:** what has to be built to make the Round 2 builder a working product, and what to build
first.
**Read after:** [`../docs/README.md`](../docs/README.md), the Round 2 set.

Round 2 settled *what* the product is: a workflow builder for school admissions, with a node
vocabulary, a configuration model and fifteen worked examples. It settled it on a prototype that
executes nothing.

Round 3 asks the next question. To make those workflows actually run, what has to exist?

This folder is the answer. It does not restate Round 2. Where a decision was already taken there, it
is referenced as `→ D-nn` and built on.

## Read in this order

| #   | Document                                                     | Answers                                                               |
| --- | ------------------------------------------------------------ | --------------------------------------------------------------------- |
| 1   | [`01-solution-overview.md`](01-solution-overview.md)         | The components, what each owns, and how data moves between them       |
| 2   | [`02-database-schema.md`](02-database-schema.md)             | The Postgres schema, and why the graph is a document rather than rows |
| 3   | [`03-api-design.md`](03-api-design.md)                       | The endpoints, contracts and the rules that hold at the seam          |
| 4   | [`04-business-logic.md`](04-business-logic.md)               | How a run advances, and every edge case we could find                 |
| 5   | [`05-frontend-architecture.md`](05-frontend-architecture.md) | What the builder becomes, and which libraries earn their place        |
| 6   | [`06-alternatives.md`](06-alternatives.md)                   | The approaches considered and rejected, with what each would cost     |
| 7   | [`07-mvp-scope.md`](07-mvp-scope.md)                         | What Stage 4 should build, and what it should not                     |

Documents 1 to 5 describe the recommended design. Document 6 is where the roads not taken live, so
the others can state a choice without arguing it twice. Document 7 cuts the design down to something
buildable.

## The one thing to understand first

**This service does not own applicant data.** The school's admissions system does.

A workflow does not `UPDATE applicant SET status = 'Under review'`. It calls the admissions core and
asks it to. It does not read a fee balance from its own tables; it reads it through an API.

That boundary is the most consequential decision here. It shapes the schema, the API and every edge
case.
A workflow engine that quietly becomes a second system of record is how two sources of truth get
created. Admissions does not tolerate two answers to "has this family paid?"

What this service owns is workflow *definitions*, workflow *runs*, and the timers that move runs
forward.

## Terms used throughout

| Term           | Means                                                               |
| -------------- | ------------------------------------------------------------------- |
| **Definition** | A workflow as authored: the tree of nodes, its trigger, its filters |
| **Version**    | An immutable snapshot of a definition, taken at activation          |
| **Run**        | One applicant's journey through one version                         |
| **Cursor**     | A position inside a run. A Parallel node produces several           |
| **Step**       | One node executed for one cursor, recorded with its outcome         |
| **Action**     | The outward effect of a step: an email, a task, a status change     |
| **Tenant**     | One school. Every row in every table belongs to exactly one         |
