# Changelog

Notable changes to the conjecture-search template. Each released section corresponds to
the Git tag with the same version. The template is pre-stable: until `v1.0.0`, a minor
version may require forks to migrate, and a patch version is a backward-compatible fix.

## [Unreleased]

The orchestrator records a reassessment of the portfolio in a synthesis checkpoint, so a
fresh session recovers what remains to prove and why the next mission is worth making. An
active route declares the open statements it rests on, and the checker groups the routes
that share one. Nothing to migrate: the one new field, `needs`, is optional.

### Added

- *Synthesis checkpoint* (SPECIFICATION.md, *Formats → Checkpoint*): under the usual four
  headings, the results that removed or weakened a route's obligations and those that left
  its gap open; each open obligation, as a `cand:` once precise, with the routes resting on
  it; the mission chosen and what each plausible outcome would teach; the routes set aside
  with their obstacles; and a reading path. "No change to the plan" is a valid conclusion.
  The *Workflow* and *Orchestration* sections say when to write one and that a fresh
  session reads it after the checker's summary. `templates/checkpoint.md` points to it, and
  the worked example gains one, `2026-09-02-example-synthesis.md`. Prompted by feedback from
  a long unresolved search (#13).
- `needs` on an active route (SPECIFICATION.md, *Formats → Portfolio*): the open statements
  its objective rests on, each a live candidate id or the id of an open node, so a route
  points to the original statement and its status rather than a paraphrase. The checker
  rejects any other entry, including a definition, and flags a need that has since been
  closed, proved or refuted. A shared finite benchmark is declared as a candidate for the
  coverage it must reach, closed by the checkpoint that cites the run meeting it.
  `templates/portfolio.yaml` shows the field.
- *Shared statements* in the summary of `check.py`: one `shared` line per open statement
  that two or more routes rest on, through an active route's `needs` or a blocked route's
  `blocker`, with its status, the checkpoint that proposed it or the module that states it
  (a `--fast` run omits the module), and the routes. A synthesis checkpoint can cite the
  group. The *Workflow* loop asks the orchestrator, before launching several missions at
  once, to compare their briefs and declare each overlap on every route concerned. In the
  Paley search, 4 of 18 confirmed shared dependencies were missed before dispatch, each one
  declared on at most one of the routes (#13).
- A project adopting the checkpoint format with its run records kept outside
  `research/runs/` may leave out `artifacts:` and link commit-pinned evidence from the
  body (*Formats → Checkpoint*).

## [0.6.1] - 2026-11-08

A program says who signs what comes out of its search, and can be cited before any paper
exists. Nothing to migrate: the new files only concern programs instantiated from now on.

### Added

- `AUTHORSHIP.md`: a default authorship and credit policy for a program. Everyone who
  contributed substantively co-signs, in alphabetical order; AI systems are not authors and
  their share is stated in the text; the maintainers named in the brief propose the author
  list in an open issue; the public history and dated checkpoints establish priority within
  the record. `PURPOSE.md` (aim 3) links to it.
- `templates/CITATION.cff` for a program, so that a search can be cited, with a Zenodo DOI
  per release, before any paper exists. The instantiation checklist gains a step 7, *Make it
  citable*.

## [0.6.0] - 2026-10-07

Routes may outlive a proved target, a dossier names the results it uses, and dossier titles
lose their "Solution:" prefix. Nothing to migrate: the templates only shape new records, and
existing dossiers keep their titles and certifications.

### Changed

- A proved target no longer forces every route closed: a route may stay `active` towards an
  alternative proof or a stronger statement, its `objective` and `next` saying what remains.
  A refuted target still leaves no route `active`, and a settled blocker is still flagged.
  After a proof, the orchestrator reassesses the remaining objectives in a checkpoint.
- Dependencies belong to statements, not proofs: the ledger DAG is no evidence that two
  proofs are independent. A dossier names the results it actually uses (new
  **Dependencies** paragraph in `templates/solution.md`) and justifies any claimed
  exclusion.
- A dossier's title names the result as `proofs.md` lists it, with no "Solution:" prefix:
  the page already sits under *Full proofs*. `templates/solution.md` and the worked
  example's dossiers follow.

## [0.5.0] - 2026-10-05

Each proved statement shows who certified it, a preprint's result shows that it is one, and
a lapsed certification can be restored by a re-review or an editorial note instead of a full
review. Forks migrate: rewrite each review's `reviewer` and `authors` as identities
`<who>, <model or human>, <YYYY-MM-DD>`, and point every record at the manuscript by label,
not by a module's file name. No fingerprint changes, so no certification lapses.

### Added

- The template is under the MIT licence (`LICENSE`).

- The README's instantiation steps create the labels the issue forms apply
  (`contribution`, `open-problem`, `counterexample`, `correction`): GitHub drops a form's
  missing labels without a warning. Forks create them once with `gh label create`.
- The LaTeX hints of the issue and discussion forms say that the site's macros do not
  render on GitHub.

- An *editorial note* (`verdict: editorial` in `research/reviews/`) carries a
  certification over an edit that leaves the mathematics unchanged: a fresh reviewer reads
  only the diff, and the note `amends` the `pass` reports, moving each changed item `from`
  the certified fingerprint `to` the new one. The proof records and the site keep naming the
  original review; any mathematical change still takes a re-review. Template:
  `templates/editorial.md`. Forks that edited earlier reports' fingerprints by hand should
  use a note instead.
- `check.py --diff` prints `--impact` with each changed item's diff since the certified
  version, read from Git: verified by fingerprint for a dossier, the labelled directive's
  text for a statement.

- `check.py --impact` groups stale certifications by changed statement or dossier, listing
  affected nodes, dossiers and review paths or human acceptances. It reuses the normal
  comparisons and exit code, keeps other errors visible, and avoids repeated mismatch
  diagnostics. `--fast` explicitly limits the report to dossier comparisons. No Git
  lookup, new stored format or fingerprint change.

- `.codex/agents/` defines the three roles for Codex, mirroring `.claude/agents/`; the
  README and `SPECIFICATION.md` name both directories.
- Each proved statement shows who certified it: *agent review (model, date)* or *reviewed
  by* a human, linked to the review report on GitHub, or *accepted by* a human. A proved
  node on `references` alone shows *Established in the literature* instead of *Proved*.
  `proofs.md` explains the three kinds of certification to the reader.
- An open theorem, lemma, proposition or corollary resting on `references` shows
  *Preprint, not yet checked here* instead of *Not settled here*: a source announces it,
  and neither the field nor the project has checked it yet. An open conjecture keeps
  *Not settled here*. Once certified with the project's own dossier, such a result shows
  *Proved (from a preprint)*, followed by who checked it.
- The writer gives a manuscript whose overview outgrows a first reading a short welcome
  page, `modules/index.md`: the question, the main results, the parts and reading paths.
  How the modules are organised and how results are checked move there from the overview.
- Orchestration guidance encourages managed agent tools, selective reading and fewer
  polling calls. The README describes practical launch and wait choices; independent
  certification still requires a fresh reviewer context.
- A **re-review** restores a lapsed certification from the last `pass` report and a
  verified diff; its scope and the triggers for a full review are described under
  *Changed* below.

### Changed

- `goal.md` is renamed `PURPOSE.md`, in capitals like the repository's other top-level
  documents.

- A dossier's fingerprint ignores `%` comment lines, spacing and line wrapping. A
  fingerprint recorded as the SHA-256 of the file's bytes is still accepted, so no review
  needs redoing.
- `SPECIFICATION.md` links render as links, not code.
- Every record — dossier, checkpoint, review, brief, portfolio, `research/lib/` docstring —
  points at the manuscript by label, never by a module's file name: modules are
  renumbered, and an append-only record cannot be repaired. `templates/solution.md` and
  `templates/checkpoint.md` repeat the rule.
- Human contributors may propose, prove and explicitly accept their own results through
  `accepted_by`, without a separate reviewer. Agent reviews remain independent. Dossiers
  and fingerprints still identify the accepted versions; formats and checker are unchanged.

- The contract separates guarantees, formats and checks, and recommended workflow.
  Write responsibility is per content, statements have one canonical version, and the
  limits of automated checks (including reviewer independence and append-only history) are
  explicit. A stale certification causes validation errors, not an automatic ledger edit.
- Re-reviews retain certified conclusions for unchanged, unaffected work and examine the
  changes and their consequences. There is no count-based limit; uncertain impact,
  structural changes, doubtful prior certification or an unverifiable baseline require
  a full review. Grouped reviews use the existing multi-dossier format, with separate
  reports for passing and failing scopes. Fingerprints and YAML formats are unchanged;
  existing certifications need no migration. `SPECIFICATION.md` states the rule; how a
  reviewer verifies the baseline, examines the change and reports it is in `reviewer.md`.
- Orchestrators may read the passages a route decision needs, never to check a proof or
  the agreement of files, which stays a reviewer's mission, and adapt handoffs while retaining
  every reported repair defect. Session and wait choices are recommendations; client
  recipes move to the README. Prose may describe statuses consistently with the ledger,
  and `sync` checks contradictions and unsupported assertions. Claude and Codex role
  instructions and the worked example's guidance follow the same rules.

- `reviewer`, every `authors` entry and `accepted_by` are identities
  `<who>, <model or human>, <YYYY-MM-DD>`, which the checker validates; `accepted_by` must
  be a human's, and the reviewer's `<who>` must be no author's. Forks migrate: rewrite
  each review's `reviewer` and `authors` in that form (`unknown` for an unrecorded model,
  the filename's date when no other is known). The review fields are not fingerprinted,
  so no certification lapses.

## [0.4.0] - 2026-09-30

Each statement names itself and invites a contribution, and `goal.md` says what the
template is for. Forks migrate: set `github:` in `myst.yml`, rename the `problem` and
`where` fields of their issue forms to `statement`, create the Discussions categories by
hand, and recompute with `check.py --fingerprint` the certifications of the statements that
link to a section on another page.

### Added

- `goal.md` states what the template is for: organize an AI-driven search on a
  conjecture, make every status trustworthy, and open the research to mathematicians; with
  criteria of success, what is out of scope, how to judge a change to the template, and
  what a program may adapt and which guarantees it keeps.
- Each statement shows its label after its status, so that a reader can name it. When
  `project.github` in `myst.yml` names the repository, `scripts/status.mjs` also links
  each statement to the issue forms with its label filled in: *Idea* and *Counterexample*
  on an open statement, *Correction* on any other. The three forms share the field id
  `statement`, which the idea and correction forms called `problem` and `where`.
- `.github/DISCUSSION_TEMPLATE/` holds forms for the Discussions categories *Q&A*,
  *Ideas* and *Literature*; `config.yml` links to Discussions. *Contributions* in
  `SPECIFICATION.md` says how issues and discussions enter the search. Forks: set
  `github:` in `myst.yml`, rename the `problem` and `where` fields of their issue forms
  to `statement`, and create the categories by hand.

### Fixed

- A statement's fingerprint ignores the heading text of a section it links to on another
  page: MyST renders `[](#sec:x)` there as a `link`, which the fingerprint now reads as a
  pointer to `sec:x`, as it already did a cross-reference. Renaming such a heading no
  longer lifts a certification. The fingerprint of a statement holding such a link
  changes once: a fork recomputes the certifications concerned
  (`check.py --fingerprint`), since the statement itself did not change.

## [0.3.0] - 2026-09-30

The reader's site is removed: the manuscript is the one text a reader reads. Forks
migrate: delete `site/`, copy the `toc:` and `plugins:` of `myst.yml`, add `proofs.md`,
run `npm ci`, and move what the site told a reader into the prose of `modules/`.

### Changed

- `modules/` is written for a mathematician. The content of a labelled directive, its
  title included, is the statement and stays the orchestrator's; the prose around it, the
  headings and the split into files are the `writer`'s, which now works on `modules/`.
- Each statement shows its status, read from the ledger at build time by the MyST plugin
  `scripts/status.mjs` (new dev dependency `js-yaml`). Prose never states a status; the
  reviewer's `sync` lens checks it. The ledger's `open` shows as *Not settled here*: it
  says what this project has not established, not what the literature leaves open.
- `check.py --statements` prints every statement's fingerprint; it is run before and after
  a writer's pass, and must not change.
- A statement's fingerprint ignores the page a cross-reference's target lives on, and the
  displayed status, so a statement moved to another module lifts no certification.
- `templates/module.md` lists the optional paragraphs of a module: idea of the proof,
  limits, why it matters, evidence, where to start, what remains. The `writer` says
  before a statement the project has not settled whether it is a research problem, and
  never presents as undecided what an easy argument decides.
- The table of contents lists the manuscript, then the full proofs after `proofs.md`. The
  `site` workflow is renamed `pages`.

### Removed

- `site/`, `templates/site/`, `scripts/checks/site.py`, `check.py --stamp` and
  `--site-strict`, `relies-on` and `checked`, the stale and placeholder warnings, and the
  summary's `site:` lines.

## [0.2.0] - 2026-09-29

The manuscript moves to MyST Markdown, the harness is cut down to what protects the status
of a result, and a reader's site for mathematicians sits on top of it. Forks migrate: most
items below are breaking.

### Contract and roles

- `SPECIFICATION.md` is the single contract, built on six principles; the per-directory
  READMEs, the schemas and `templates/README.md` are merged into it.
- Three roles: `researcher`, `reviewer` and the new `writer`. The orchestrator takes over
  the portfolio. A researcher works a mission — a question and its expected result — from
  a starting lens it may leave; early critique of an unfinished idea is distinct from
  review. A reviewer's independence is a fresh context, not a different name.
- The handoff has three optional fields: `files`, `deltas`, `next`.

### Manuscript, ledger and certification

- The manuscript (`modules/`) and the dossiers (`solutions/`) are MyST Markdown: a claim
  is a `prf:<kind>` directive whose `:label:` is its ledger id.
- A ledger node is `id`, `status` and its edges (`depends_on`, `assumes`, `bounded_by`,
  `references`, `proofs`, `refuted_by`); everything else is read from the manuscript.
- A proof record carries `review` or `accepted_by`. Its certification is pinned by
  fingerprints to the dossier and the statements it was checked against; editing any of
  them lifts it. `check.py --fingerprint <dossier>` prints the block to record.

### Search state

- Every route lives in `research/program/portfolio.yaml` (states `active | blocked |
  closed`, optional `next`); the brief holds the target, its negation, traps and
  neighbourhood, but no route.
- A checkpoint records what was learned under four headings; a candidate is proposed in
  `candidates:` and ended by `closes:`. Throwaway computation needs no file; a run is a
  seeded script under `research/runs/`, from `templates/run.py`.

### Checker

- `scripts/check.py` has no subcommands: it validates and prints the summary a resumed
  session starts from. `--fast` skips the MyST build; `--root` checks another tree.
  `scripts/new.py` is removed: copy from `templates/`.

### Reader's site

- `site/` tells a mathematician what the search found: the problem, the results with the
  idea of each proof, a card per open problem. It replaces the root `index.md`; the
  dossiers and the manuscript follow it in the table of contents.
- A page that states a status lists what it rests on (`relies-on`); `check.py --stamp`
  records their status and fingerprint and writes the lists of `open.md` and `proofs.md`.
  A stale page, or one still carrying a template placeholder, is a warning, and an error
  under `--site-strict`. The check sees what a page declares, not whether it is faithful.
- The `site` workflow publishes by hand only, and leaves out the draft dossiers
  (`check.py --drafts`).
- GitHub issue forms for an idea, a counterexample and a correction.

### Removed

- PDF export, `experiments/`, `packs/`, `research/instances.md`, the Markdown link
  checker, and the `numerics`, `synthesizer` and `literature-scout` roles.

### Fixed

- A checkpoint can close only a candidate an earlier checkpoint proposed.
- A non-string entry in a node's `references` is reported instead of crashing the checker.

## [0.1.0] - 2026-09-04

### Added

- Require explicitly delimited metadata blocks in proof and refutation dossiers, so narrative
  comments cannot be interpreted as header fields.
- Treat numbered equations, alignments, figures, and tables nested inside claims as structural
  labels owned by those environments.

### Changed

- Replace control-plane decision records with this package-level changelog and Git tags.
- Keep the documentation link checker focused on live documentation while exempting immutable
  search checkpoints and proof reviews.
- Make capability-pack installation tests independent of which packs are installed in the host
  repository.
- Validate numerical `instance` observations at artifact write time.
- Correct live role and lens references to the current universal constraint order.

### Removed

- Remove the constraint-citation index and its `check.py constraints` command.
- Remove the `decisions/` control-plane archive and its contribution workflow.

### Fixed

- Keep installed capability-pack roles synchronized with their pack sources.
- Remove the synthesizer's stale reference to the retired decisions archive.
- Verify the byte-preserved source and checksum declared by migrated numerical artifacts.

[Unreleased]: https://github.com/human-ai-mathematics/conjecture-search-template/compare/v0.6.1...HEAD
[0.6.1]: https://github.com/human-ai-mathematics/conjecture-search-template/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/human-ai-mathematics/conjecture-search-template/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/human-ai-mathematics/conjecture-search-template/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/human-ai-mathematics/conjecture-search-template/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/human-ai-mathematics/conjecture-search-template/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/human-ai-mathematics/conjecture-search-template/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/human-ai-mathematics/conjecture-search-template/releases/tag/v0.1.0
