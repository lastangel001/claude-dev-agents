# The stage skeleton

The universal part of every pipeline is the order of stages and who owns each one. The
project-specific part is which stages are mandatory for which operation, where artifacts live,
and when to stop and ask. `pipeline-init` fills the second part; this file is the first.

## Stages, in order

| # | Stage | Owner | Input | Output | Mandatory when |
|---|---|---|---|---|---|
| 0 | Investigate | `root-cause-investigator` | symptom, revision, where to run things | cause with evidence chain, failing test as text, blast radius, refuted hypotheses | a `fix` whose cause is not obvious; a regression after a deploy; a flaky test |
| 1 | Clarify | main loop (with `analyst-writer` skill, or the agent for a fan-out) | ticket, conversation | expanded requirements: deliverables, out of scope, decisions taken, acceptance criteria, open questions; at `standard` and `large` written to the requirements file (below), with the coverage table | always; open questions stop the pipeline here |
| 2 | Design | `architect` | requirements, repository | ADR or a short answer | a one-way door: data model, persistence engine, public API contract, service boundary, auth model |
| 3 | Pressure-test | `design-reviewer` | the design, or the approach in a diff, or an old ADR | falsifiable findings, open questions | same one-way doors; any decision expensive to reverse |
| 4 | Test strategy | `qa-expert` mode 1 | the requirements file with its `AC-N` criteria | `docs/qa/TEST-STRATEGY.md`, matrix rows citing `AC-N` | a feature with more than one test level, or acceptance criteria that look untestable |
| 5 | Implement | language builder (`php-developer`, `python-developer`, `js-developer`) or the main loop with the pattern skill | the requirements file (`Status: Approved`) or, below `standard`, the requirements in the brief; Accepted ADR; test strategy; at `large`, one slice (`S-N`) per run | diff plus the report (what changed, which test proves each `AC-N`, what ran; the slice, when one was named) | always |
| 6 | Code review | `php-reviewer`, `python-reviewer`, `js-reviewer` | diff plus description or builder report; the requirements file when the task has one; at `large`, the diff of one slice | findings with severity, `file:line`, claim, scenario | always, matched to the stack |
| 7 | Contract review | `contract-reviewer` | diff plus the callee's code | four gates per crossing call | the diff changes a call that leaves the module: service, SDK, HTTP/RPC, queue |
| 8 | Security review | `security-reviewer` | diff | findings | the diff touches a security trigger (below) |
| 9 | Verify findings | `review-verifier` | all findings, revision | CONFIRMED / OVERSTATED to publish, UNPROVEN as questions, REFUTED as retractions | findings go to an author or a PR |
| 10 | Address review | main loop (`address-review` skill) | confirmed findings | per-finding status, fix-up diff | confirmed findings exist |
| 11 | Coverage | `qa-expert` mode 2, `test-automator` | diff, matrix | matrix diff, e2e specs | rigor `standard` and above |
| 12 | Deliver | main loop, `devops-engineer` for CI or infra | green diff | PR or release; CI change | per project |

## Operation × size → stages

Two axes decide the stage mask. The **operation** says what kind of change it is; the **size** says
how much ceremony it earns. Take the highest size any signal reaches.

Operations: `feature` (capability does not exist), `change` (works, should behave differently),
`fix` (broken), `refactor` (behaviour stays, structure improves), `greenfield` (a new service or
module from a spec), `research` (no code change expected).

| Size | Files touched | New dependency or contract | Design ambiguity |
|---|---|---|---|
| trivial | 1, a few lines | none | none |
| small | 1 file or 1 function | none | clear once the code is read |
| standard | 2–5 files | maybe an internal module | one real choice |
| large | many or cross-cutting | external dependency, public API, schema, or a spec | several open questions |

Tie-breaker: anything touching a security trigger or a public contract is at least `standard`.

Default masks (the project file overrides them):

| Operation | trivial | small | standard | large |
|---|---|---|---|---|
| feature | 5 6 9 12 | 1 5 6 9 12 | 1 2 5 6 7 9 11 12 | 1 2 3 4 5 6 7 8 9 10 11 12 |
| change | 5 6 12 | 1 5 6 9 12 | 1 5 6 7 9 11 12 | 1 2 3 5 6 7 8 9 10 11 12 |
| fix | 5 6 12 | 5 6 9 12 (first move: a failing test that reproduces the bug) | 0 1 5 6 9 11 12 | 0 1 3 5 6 7 8 9 10 11 12 |
| refactor | 5 6 12 | 5 6 12 | 3 5 6 9 12 | 2 3 5 6 7 9 11 12 |
| greenfield | — | — | 1 2 3 4 5 6 7 9 11 12 | 1 2 3 4 5 6 7 8 9 10 11 12 |
| research | 1 | 1 | 1 2 | 1 2 3 |

Stage 7 runs only if a crossing call is in the diff, stage 8 only if a trigger is touched, even
when the mask lists them: the mask says "check", the trigger says "run".

## The requirements file

A subagent reads nothing of the conversation, so at `standard` and `large` the output of Clarify
is a file, not only a message. Every later stage is briefed with its path and reads the same text;
it also survives a context compaction that a conversation does not.

- **When.** Size `standard` and `large`. At `trivial` and `small` the requirements stay in the
  brief: a file for a one-function change is ceremony.
- **Where.** `docs/requirements/<slug>.md`, one file per task; `<slug>` is the tracker id when the
  project has one, otherwise a short kebab-case name. `docs/PIPELINE.md` may name another path.
- **What.** The template is `templates/REQUIREMENTS.md` in this skill: `Status`, deliverables, out
  of scope, decisions taken, acceptance criteria, coverage, open questions; slices at `large`.
- **Acceptance criteria.** One per observable behaviour, each `### AC-N: <name>` with `GIVEN`
  (state), `WHEN` (one action or event), `THEN` (what an outside observer can check). Ids are
  stable: a dropped criterion keeps its number and is marked withdrawn. The id is what the other
  stages cite: the builder's report names the test that proves each `AC-N`, `qa-expert` puts the
  ids into strategy and matrix rows, a reviewer who finds the diff contradicting a criterion names
  it in the finding.
- **Coverage.** Clarify runs a completeness pass, and the file keeps its trace, so a reader can
  tell «considered and does not arise» from «forgotten». `## Coverage` is a table of six rows:
  empty and initial states, error paths, limits and volumes, permissions, concurrency and
  repeats, existing data. Each outcome is the `AC-N` that cover the category, or
  `Out of scope: <reason>`, or `n/a: <reason>`. A row is never left empty, and a reason is a
  fact about this task, not «not relevant».
- **Status.** `Draft` until Gate 1 is approved, no blocking question is open and no coverage row
  is empty; `Approved` after;
  `Delivered` at Gate 2. A builder briefed with a `Draft` file ends with `BLOCKED`. A change of
  scope after Gate 1 is an edit of the file shown to the user, never a silent drift in a brief.
- **Another source.** A project that already keeps requirements in a spec tool says so in
  `docs/PIPELINE.md` (`## Requirements source`), and the pipeline then reads that source instead
  of writing its own file. `pipeline-init` proposes this when it finds an OpenSpec tree
  (`openspec/changes/<name>/`): the criteria are cited by requirement and scenario name instead
  of `AC-N`, the change's `tasks.md` plays the part of the slices (below), and no agent writes
  there. The coverage table has no file to live in then: the main loop shows it in the Gate 1
  message.
- **Afterwards.** The file stays where it is as the record of what was asked. It is not merged
  into a description of the whole system and nothing keeps it in sync with later tasks: a later
  task that changes the same behaviour writes its own file and says which earlier one it revises.

## Slices

A `large` task handed to a builder whole puts every criterion and every module into one context
and comes back as one diff that a reviewer cannot hold. At `large` the requirements file
therefore ends with `## Slices`: the work cut into pieces that are built and reviewed one at a
time.

- **When.** Mandatory at `large`. At `standard` the main loop may add the section when the
  criteria fall into parts that do not need each other; without it stage 5 runs once, as before.
- **What a slice is.** A piece of work after which the tree is green (the project's lint and
  tests pass) and whose criteria can be checked without the later slices. Each is
  `### S-N: <name>` with three lines: `Closes` (the `AC-N` it proves), `Depends on` (earlier
  slices, or `none`), `Touches` (the modules or paths it is expected to change).
- **Rules of the cut.** Every criterion that is not withdrawn is closed by exactly one slice: a
  criterion with no slice, or with two, is a mistake in the cut. Groundwork that proves nothing
  by itself (a migration, a scaffold) is a slice with `Closes: none`, and a later slice depends
  on it. A dependency points only backwards. Ids are stable, the same way `AC-N` are.
- **Who and when.** The main loop writes the section after Design, because the cut follows the
  technical decision, and before Gate 1, which shows it. A re-cut after Gate 1 is an edit of the
  file shown to the user.
- **How the stages run.** Stages 5 and 6 loop over the slices in order. The builder's brief names
  the file and one `S-N`: it builds the criteria of that slice and nothing of the later ones, and
  its report names the slice. The language reviewer then reads the diff of that slice against the
  same criteria. A CRITICAL or HIGH finding is closed before the next slice starts, so an early
  mistake is not built upon; the other findings travel to stage 9 with the rest. Stages 7 to 12
  run once, over the whole diff.
- **The diff of a slice.** The reviewer's brief names it: the commit range when the project
  commits per slice, otherwise the files the builder's report lists. Whether a slice is a commit
  is the project's rule, written in `docs/PIPELINE.md`; the skeleton does not prescribe it.
- **One at a time.** Slices are built in sequence even when they do not depend on each other:
  two builders in one working tree overwrite each other's files. `Touches` is there for the
  scope check (a file changed outside it is named in the builder's report), not as a licence to
  run slices in parallel.
- **A project on OpenSpec.** When the change has a `tasks.md`, its numbered groups are the
  slices: the brief names the group, and no `## Slices` section is written anywhere. A change
  without `tasks.md` at `large` is said at Gate 1, and the user decides whether to add one.

## The two gates

The pipeline stops and shows its state at two points, whatever the autonomy mode:

- **Gate 1, after Clarify (and Design when it runs).** The expanded requirements (at `standard`
  and `large`: the path of the requirements file, whose `Status` the approval moves from `Draft`
  to `Approved`; it carries the coverage table and, at `large`, the slices), the ADR if
  any, the stage mask chosen with the size tier stated in one line, and the active agent set
  (named: who will be spawned, who is named by the mask but not spawned at this size). Nothing
  is implemented before this is shown.
- **Gate 2, before Deliver.** The diff summary, the review verdicts, the open questions from
  `review-verifier`, and the delivery checklist (below). Nothing is pushed, merged or released
  before this is shown.

Between the gates the pipeline runs without stopping, except on a terminal state from an agent.

## Autonomy modes

| Mode | Gate 1 | Gate 2 | Everything else |
|---|---|---|---|
| `propose` | wait for approval | wait for approval | each stage transition is announced and waits |
| `guided` | wait for approval | wait for approval | stages run without stopping; a `NEEDS_INPUT` or `BLOCKED` from an agent stops and asks |
| `autonomous` | announce and continue | wait for approval | stages run; terminal states are logged and the pipeline continues with what it can; the final report lists every skipped stage |

Start a project in `propose`. Move up after a few tasks ran without manual correction.

## Security triggers

Run the security stage when the diff touches any of: authentication or authorization; handling
of user input or file uploads; database queries or query builders; file-system paths built from
input; calls to external APIs; cryptography, tokens, sessions; secrets, credentials, environment
configuration; dependency manifests or lockfiles.

## Terminal states inside a pipeline

Every agent ends with a result or with one of `NEEDS_INPUT`, `BLOCKED`, `OUT_OF_SCOPE` on its first
line (see `docs/AGENT-CONTRACT.md` in claude-dev-agents). The pipeline rule:

- `NEEDS_INPUT` stops the pipeline at that stage. The questions go to the user as is, with the
  result each answer leads to. After the answer the stage is re-run with the full brief. A second
  `NEEDS_INPUT` from the same stage on the same task means that stage belongs in the main loop,
  with the conversation.
- `BLOCKED` stops the pipeline and names what is missing. In `autonomous` mode the pipeline may
  continue with the stages that do not depend on the blocked one, and the final report lists it.
- `OUT_OF_SCOPE` reroutes to the agent or skill the state names; it is not a failure.

A state is shown to the user verbatim, never folded into a summary.

## Delivery checklist

Checked at Gate 2, each line answered yes, no, or skipped-because:

- Every stage in the mask ran, or the report says which did not and why.
- Review findings: CRITICAL and HIGH are closed or explicitly accepted by the user.
- The diff stayed inside the declared scope; any excess is named and was authorised.
- Tests prove the changed behaviour, not only that a command ran. With a requirements file:
  every `AC-N` has a named test or is listed as unproven, and `Status` is set to `Delivered`.
  With slices: every `S-N` was built and reviewed, or the report says which was not and why.
- Artifacts the project requires exist (ADR, matrix rows, environment spec) and are current.
- Rollback or revert path stated for anything deployed or migrated.
- Documentation that names the changed behaviour was updated or listed as drift.

## Artifacts and where they live (defaults)

| Artifact | Path | Owner |
|---|---|---|
| Pipeline | `docs/PIPELINE.md` | `pipeline-init` |
| Requirements (size `standard` and `large`) | `docs/requirements/<slug>.md` | main loop at Clarify |
| ADRs | `docs/adr/NNNN-<slug>.md` | `architect` |
| Test strategy and matrix | `docs/qa/TEST-STRATEGY.md`, `docs/qa/COVERAGE-MATRIX.md` | `qa-expert` |
| Environment spec | `docs/qa/ENVIRONMENT.md` | `test-automator` |
| Backlog | `docs/backlog/BACKLOG.md` | `backlog-planner` |

A project that keeps these elsewhere says so in `docs/PIPELINE.md`; agents read the pipeline file
before their defaults.
