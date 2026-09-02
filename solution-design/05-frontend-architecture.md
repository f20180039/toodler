# 05 · Frontend architecture

**Answers:** what the Round 2 builder becomes, which libraries earn their place, and what stays as it
is.
**Read after:** `04-business-logic.md`.

## Where it starts

The Round 2 prototype is 4,000 lines of React and TypeScript with **two runtime dependencies**:
`react` and `react-dom`. No state library, no router, no data layer, no component kit.

That was the right call for a prototype and it is worth defending for a while longer. Every library
below has to earn its place against "the existing code already does this".

What exists and stays:

| Already built                        | Keeps working                                                  |
| ------------------------------------ | -------------------------------------------------------------- |
| The canvas, palette and config panel | Unchanged in shape                                             |
| The flow model as enums and types    | Becomes the shared contract with the API                       |
| Tree operations, with 47 tests       | Unchanged. They are the invariant (→ D-39)                     |
| Node summaries and warnings          | The client half of validation                                  |
| The activation review                | Rendered from the server's summary instead of computed locally |
| URL state, `?flow=…&step=…`          | Extended, not replaced (→ D-22)                                |

## What has to be added

Four things, in the order they matter.

**1. A workflow list.** `docs/07` and D-10 both name this as the biggest gap, and D-24's trade-off
admits it. It is also where creating, deleting and "which of my fifteen are live?" live.

**2. A data layer.** Every edit is now a request that can fail, arrive late, or conflict.

**3. Authentication.** A token, a school, a role, and a login screen.

**4. Run observability.** The screen that answers "did this actually go out?" — the thing a backend
makes possible and the prototype never could.

## Libraries

| Need                  | Choice             | Why this one                                                                                                |
| --------------------- | ------------------ | ----------------------------------------------------------------------------------------------------------- |
| Server state          | **TanStack Query** | Caching, retries, invalidation and stale-while-revalidate. Hand-rolling this is where frontends go wrong    |
| Routing               | **React Router**   | Three routes, and the URL already carries state (→ D-22)                                                    |
| Schema and validation | **Zod**            | One schema, used to validate API responses *and* generate the TypeScript types                              |
| Local builder state   | **Zustand**        | Undo/redo across an editing session, without a re-render on every keystroke                                 |
| Forms                 | *nothing*          | The config panel is controlled inputs over a typed object. A form library would add indirection for no gain |
| Component kit         | *nothing*          | `components/ui/` already covers Button, Menu, Field, Select, Dialog. A kit would fight `tokens.css`         |
| Diagramming           | *nothing*          | The canvas is CSS grid and flexbox. React Flow is evaluated in `06` and rejected                            |

Four dependencies, each with a specific job. The two deliberate omissions are as much of the design
as the four inclusions.

### Why Zod specifically

The node vocabulary is a closed set of enums (→ D-23), and the same set has to be enforced in three
places: the builder, the API, and the Runner. Two of those are Go.

Zod gives the TypeScript half one definition that both validates at runtime and produces the compile
-time types. The Go half is generated from the same source, as JSON Schema, so a new trigger event or
a new fee status is one edit and two builds rather than three hand-written lists that drift.

That drift is not hypothetical. `docs/01`'s vocabulary and `src/types/admissions.ts` disagreed twice
during Round 2, and both times the document was the one that was wrong.

### Why Zustand, given the argument against libraries

The builder holds a tree, an undo stack, a redo stack, a selection and a lifecycle state. Today that
is five `useState` hooks in `FlowBuilderPage`, and every keystroke in the config panel re-renders the
whole canvas.

That is fine at fifteen workflows and 181 nodes. It is not fine when a canvas has three hundred nodes
and the page is also holding server state. Zustand's selector subscriptions mean a node re-renders
when *its* slice changes, not when anything does.

It is a small library, it has no provider, and the existing `useState` calls migrate to it almost
mechanically.

## Structure

```
src/
  api/            generated client, Zod schemas, the query hooks
  state/          the workspace store: open workflow, undo, selection
  routes/
    WorkflowListPage      the list, create and delete
    FlowBuilderPage       as it is today, reading from the store
    RunHistoryPage        runs for a workflow, and steps for a run
    SignInPage
  components/
    flow/         canvas, palette, config panel, activation review  ← unchanged
    ui/           primitives                                        ← unchanged
    runs/         timeline, step detail, status pills               ← new
  utils/          tree operations, summaries, validation            ← unchanged
  types/          the flow model                                    ← becomes generated
```

The boundary that matters: **`components/flow/` and `utils/` do not know an API exists.** They take a
tree and callbacks. That is what keeps the 47 existing tests meaningful, and it is why the builder can
be exercised without a server.

## Saving, conflicts and offline

Autosave, debounced. The draft `PUT` carries `If-Match` with the revision, and a `409` means someone
else has edited.

On conflict the builder does not silently overwrite. It takes the server's definition, applies the
local edit on top where the two touch different nodes, and prompts where they touch the same one. Two
people editing one workflow is ordinary in a school office, and last-write-wins loses work quietly.

The optimistic update stays on screen while the request is in flight, and rolls back on failure with
a message that names the node. TanStack Query's mutation lifecycle does this; it is most of why it is
here.

**Offline is out of scope.** The prototype has no persistence at all today, so this is already a step
forward. A service worker and a local queue would be the next step and is not a Stage 4 problem.

## Validation, in two places

| Where  | Runs                           | Purpose                                                |
| ------ | ------------------------------ | ------------------------------------------------------ |
| Client | On every edit                  | Immediate feedback. The `⚠` badge and the header count |
| Server | On save, and again on activate | The one that counts                                    |

Both run the same rules, from the same schema. The client's copy is a convenience and is never
trusted; the server refuses an incomplete activation with `422` and names every offending node
(→ `03`).

That duplication is deliberate rather than accidental. A builder that has to round-trip to tell you an
email has no subject is a builder nobody enjoys using.

## Hosting

The static site already deploys to Render from `render.yaml`, with a `buildFilter` that keeps
prototype rebuilds separate from backend work. That arrangement holds: the frontend stays a static
site, and the API becomes a second Render service.

The only change is a build-time `VITE_API_URL`, and CORS on the API restricted to the site's origin.
