# Requirements — {{title}}

<!-- Written by the main loop at stage 1 (Clarify) for a task of size standard or large.
     One file per task: docs/requirements/<slug>.md unless docs/PIPELINE.md names another path;
     <slug> is the tracker id when the project has one, otherwise a short kebab-case name.
     Language of the prose: the project's. Headings, `Status:` words, `AC-N` and `S-N` ids, the
     GIVEN / WHEN / THEN keywords and the `Closes` / `Depends on` / `Touches` labels stay as
     written here: agents look them up. -->

Status: Draft
Task: {{tracker_id_or_none}}
Operation and size: {{operation}}, {{size}}

## Deliverables

- {{what will exist or behave differently when the task is done, one line each}}

## Out of scope

- {{what a reader could expect here and will not get, and why}}

## Decisions taken

- {{a choice already made, so no later stage re-decides it: library, API shape, naming, ADR number}}

## Acceptance criteria

<!-- One criterion per observable behaviour. Ids are stable: a criterion that is dropped keeps
     its number as «AC-3: withdrawn, <reason>», the next new one takes the next free number.
     GIVEN is the state before, WHEN is one action or event, THEN is what an outside observer
     can check. A THEN nobody can check from outside is not a criterion: rewrite it or move it
     to Open questions. Error paths and limits get their own criteria. -->

### AC-1: {{name}}

- GIVEN {{state}}
- WHEN {{action or event}}
- THEN {{observable outcome}}

### AC-2: {{name}}

- GIVEN {{state}}
- WHEN {{action or event}}
- THEN {{observable outcome}}

## Coverage

<!-- The trace of the completeness pass: one row per category, never an empty outcome. The
     outcome is the ids of the criteria that cover the category, or «Out of scope: <reason>»
     (the behaviour exists and this task leaves it alone), or «n/a: <reason>» (the category
     does not arise here). An empty outcome keeps Status at Draft. Keep the six rows and their
     names; a category the project adds goes below them. -->

| Category | Outcome |
|---|---|
| Empty and initial states | {{AC-N \| Out of scope: reason \| n/a: reason}} |
| Error paths | {{...}} |
| Limits and volumes | {{...}} |
| Permissions | {{...}} |
| Concurrency and repeats | {{...}} |
| Existing data | {{...}} |

## Open questions

<!-- A blocking question keeps Status at Draft. Each one names who answers it and which
     criterion or deliverable changes with the answer. Delete the section when it is empty. -->

- {{question}} — {{who answers}}; changes {{AC-N or deliverable}}

## Slices

<!-- Mandatory at size large, optional at standard; delete the section otherwise. Written after
     Design and before Gate 1. A slice leaves the tree green and its criteria can be checked
     without the later slices. Every criterion that is not withdrawn is closed by exactly one
     slice; groundwork that proves nothing by itself is a slice with «Closes: none». Order by
     dependency, a dependency points only backwards. Ids are stable. Stages 5 and 6 run once per
     slice, in this order, one at a time. -->

### S-1: {{name}}

- Closes: {{AC-N, AC-N | none}}
- Depends on: none
- Touches: {{modules or paths}}

### S-2: {{name}}

- Closes: {{AC-N}}
- Depends on: S-1
- Touches: {{modules or paths}}
