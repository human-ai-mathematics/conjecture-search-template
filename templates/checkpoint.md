---
# artifacts:
#   - research/runs/YYYY-MM-DD-slug.jsonl
# candidates:
#   - id: cand:slug
#     statement: >-
#       A precise statement someone could later prove or refute.
# closes:
#   - cand:earlier-slug
---

# Title

<!-- Copy to research/explorations/YYYY-MM-DD-<slug>.md; the filename is its date.
     Format and triggers: SPECIFICATION.md, Formats → Checkpoint. Name statements and
     sections by id (conj:x, sec:x), never by a module's file name: modules are renumbered. -->

## Question examined

What the work tried to understand — and the route or target it serves, by id. Enough that
the next agent can tell whether their idea is this one in a new disguise. One checkpoint may
cover several small explorations.

## What we learned

Each item marked *established* (an argument written out, not certified), *observed*
(computation or examples, citing the run under `artifacts:` when a conclusion rests on it,
or by a link pinned to a commit when the run is kept outside `research/runs/`)
or *intuition*. An observation stays an observation; a candidate goes in the front matter
only once a statement precise enough to prove or refute has emerged.

## What resists

The precise obstacle, or the limit of the method — a `cand:` id or a ledger node id when it
has one, never a restated claim. A dead end earns its file by saying *why* it died.

## Proposed next step

The next action, and what it would decide.

<!-- A synthesis checkpoint (SPECIFICATION.md, Formats → Checkpoint) is the orchestrator's
     reassessment of the portfolio. Under the same headings it says: which results removed
     or weakened a route's obligations and which left its gap open; each open obligation, as
     a cand: once precise, with the routes resting on it (check.py's "shared" lines); the mission chosen and what each
     plausible outcome would teach; each route set aside with its obstacle; a reading path
     of a few files. "No change to the plan" is a valid conclusion if it says what was
     learned. A filled-in one is example/research/explorations/2026-09-02-example-synthesis.md. -->

