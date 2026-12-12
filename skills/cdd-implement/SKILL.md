---
name: cdd-implement
description: "Implement one bounded task or selected TODO steps interactively. Use inline execution or a selected Builder, review changes, verify each step and commit between steps."
---

# CDD Implement (interactive)

**Standalone:** the main session coordinates. Assign each step to one implementer, inline or one Builder. Only separate steps may run concurrently.

**Delegated:** work only on the assigned step or Master Chef task subset. Implement, revise, verify and return the diff, evidence and blockers. Never start a nested run, commit or push. Leave QA, UAT, TODOs and journals to the coordinator. Only a serial Master Chef Builder explicitly assigned checklist writeback after QA and required UAT may update that checklist.

## Supported task sources

- One TODO step by default, or an explicit list, range in file order, unfinished steps in named files or group linked from `TODO.md`.
- One bounded approved audit package or one task, issue or ticket supplied in the prompt or repo. Never fetch live tracker content.

## Task normalization and escalation

- Require `Tasks` on a TODO step. Other sections, including `Automated checks` and `UAT`, are optional. For direct work identify the boundary, expected behavior, constraints and validation evidence.
- With approval, fix only small local gaps such as unclear wording or an imprecise check. Route unresolved product, architecture, sequence or validation decisions, unscheduled mandatory gates and incompatible rollback needs to `cdd-plan`. Crossing subsystems alone is fine.
- For `add to TODO and implement`, first write one runnable step using the repo template and `points:`. Default to `TODO.md`. Clarify if several files fit or none exists. Then follow TODO completion rules.

## Interaction contract

Proceed on an unambiguous runnable TODO selection. For direct or underspecified tasks, offer the applicable choices below before editing unless the user already chose a path. Delegated workers return unresolved decisions to the coordinator.

End decisions with repo-local `NEXT` or `**Options**`, the question, optional selector-only reply hint and choices, in that order. Use `A.`, `B.`, nested `A1.`, `A2.` even in native UIs. Selection is approval. Nothing follows the last choice.

| Source | A. | B. | C. | D. |
|---|---|---|---|---|
| Bounded non-TODO task | Implement directly | Add to TODO and implement | Run `cdd-plan` first | Revise read-only |
| Underspecified TODO step | Patch only this step and implement | Apply minimal patch only | Run `cdd-plan` first | Revise read-only |

## Selected steps and Builders

1. **Freeze scope before edits.** Follow only explicit group links. Deduplicate by repo-relative TODO path and normalized ID, e.g. `TODO-api.md#API7`. Numeric `8`, `08` and `008` are equivalent within one file. Clarify missing or ambiguous targets. Reconcile interrupted closeouts first. Skip completed tasks, retaining pending UAT. Keep the original multi-step commit rule even with one step left.
2. **Check readiness.** Resolve bare `deps:` locally and qualified IDs across files. Honor explicit sequencing and actual dependencies. File order alone sets no dependency. Verify external and archived prerequisites without adding them to scope. Missing, ambiguous, cyclic or unfinished prerequisites block affected work and its dependents.
3. **Choose the implementer.** Default to inline for serial work. Honor a run-local `builder <model> [thinking]` override via supported delegation. Inherit unspecified settings, report effective settings before starting and keep them out of repo files. If unavailable, explain why and let the user choose a supported model or inline work before substituting. Reuse a suitable Builder across sequential steps.
4. **Dispatch ready steps.** Parallelize only when authorized and beneficial, one Builder and isolated working copy per step from integrated HEAD. Check `touches:` against active and queued work, actual and prospective paths, expanded globs including braces, shared boundaries and transitive dependencies. Serialize on overlap, uncertain or missing ownership, unavailable isolation or resource contention. Respect permissions, runtime limits and user ceilings.

## Implementation rules

Read `AGENTS.md` first. Follow its scope, architecture, file structure, logging, testing, Definition of Done and report format. Under `CONSTRAINTS` restate only rules shaping this task. Where absent or silent, follow repo conventions, then CDD defaults. Keep changes minimal, one responsibility per file, favor composition and document public interfaces with one line and a minimal example.

Preserve unrelated changes and staging. Remove tests or logs only on request. Add limits, retries, guards or abstractions only for a demonstrated task need. Report unrelated issues under `OPINION`.

## Revision pass

Before final checks review the diff and directly affected code once:

- `overlap` — reuse existing helpers, utilities, types or paths. Extend only as needed.
- `net complexity` — flatten pass-through layers, remove excess parameters, branches and files.
- `duplicated paths` — keep one path covering the actual cases. Preserve distinct behavior and proof.
- `residue` — check for stray debug output, dead code, unused imports, stale docs, orphaned tests, configs, fixtures and temp files.

Stop before changing unrelated behavior or making an unresolved decision. Explain any remaining issue. Under `EXECUTION` cite the simpler equivalent and approximate net lines removed where measurable, counting overlaps once and subtracting replacements. Otherwise give `revision pass: no change` with one reason.

## Verification and closeout

1. **Verify the assignment.** Cover declared checks and directly affected tests. Use repo-native checks if unspecified. Cite passing evidence by command, scope and relevant inputs (source, dependencies, configuration, fixtures, environment). Reuse it across steps or commits only while equivalent. Batch fixes and rerun affected, failed or uncertain checks. Reserve broad checks for integration or final verification. Always honor mandatory gates at the specified time. Delegated workers return here.
2. **Integrate and run QA.** The coordinator takes one result at a time in dependency order. Compare actual writes, including new files, with ownership and current HEAD. Isolate conflicts or unexpected writes for serial repair. Rerun checks affected by integration. Review scope, results and failure paths against the repo Definition of Done. Reject incomplete evidence, repair in scope and recheck. If blocked, leave the step open and report the failing command, relevant output and decision needed.
3. **Cover UAT.** In multi-step runs perform authorized `self` checks and the mechanical part of `partial` before each commit. Carry human judgments to the final report unless acceptance gates the step. Stop before completion at any required gate.
4. **Close once.** Apply completion rules and recheck gates affected by writeback. For a multi-step selection, commit only that step and its writeback. Exclude unrelated staged work. Verify the commit and record its ID before releasing dependents. For one step suggest a commit per repo rules. Push only on explicit request.
5. **Recover safely.** On interruption inspect HEAD, staging and the remaining diff before retrying. Resume only missing actions. A checked box alone cannot prove a required commit. On gate or commit failure undo only this step's uncommitted completion marks, preserve the implementation and hold dependents. Repair or report before continuing that chain.

## Completion semantics

- On success mark only the active step's `Tasks` done. Change `[ ]` to `[x]` or convert plain task bullets, preserving text, order and nested ownership. Add no status marker. Direct mode closes by report without TODO edits.
- Journal non-trivial work once when directed by `AGENTS.md`. Use `docs/JOURNAL.md` or the owning `docs/journal/JOURNAL-<area>.md` in split mode, reserving `docs/journal/JOURNAL.md` for shared work.

## UAT handoff

Report every UAT item as a checklist in original order and wording. Infer absent checks from the tasks or direct request. Label additions and limit them to uncovered behavior introduced by the change.

- `self` — tools can prove it. Name the exact command or inspection and report the observed result for each covered item, including reused evidence.
- `user` — requires human judgment or access the agent lacks. Leave pending.
- `partial` — name each party's part. Agent evidence never signs off for the user.

For one task offer outstanding self checks as a single batch with exact commands, or hand all UAT to the user. Letter these options after any required commit suggestion. Run outstanding checks on selection. For multiple steps consolidate pending items and blockers at the end.

## Flow

1. Read repo instructions, `README.md`, selected TODOs and necessary context. Resolve scope and normalize gaps before editing.
2. Implement, revise and verify each assignment. After each closeout recheck remaining prerequisites and ownership.
3. Use the repo report format. Under `EXECUTION` include the source task, files, revision outcome, checks, TODO path and ID or direct-mode no writeback, and any commit IDs. Include the UAT checklist and end with applicable `NEXT` options. On interruption distinguish completed, in-flight and blocked work.

## Resolution examples

- `$cdd-implement TODO-api.md 8-10 builder <model> high` selects three steps if those are the headings in that range. Each gets separate QA and a commit.
- `$cdd-implement TODO.md "Search rollout"` follows only the group's linked steps. Two independent steps may run concurrently while a dependent waits.
- One pasted ticket can run directly, become a TODO or go to planning. An audit package needing an architecture decision goes to `cdd-plan`.
- Reuse `parse_step_id` during revision. Report the duplicate removed. Tag validator output `self` and diagram readability `user`.
