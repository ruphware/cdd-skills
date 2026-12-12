---
name: cdd-plan
description: "Turn a change request or audit findings into coherent, estimated TODO steps. Clarify the key decision, compare fixes and get approval before writing."
---

# CDD Plan (interactive, approval-gated)

## Interactive planning contract

- Stay read-only through review and approval. Use plan mode if available. Apply only approved repo-local plan and TODO edits.
- Read `AGENTS.md` first, then `README.md`, relevant `TODO*.md`, `docs/specs/prd.md`, `docs/specs/blueprint.md` and applicable `docs/INDEX.md` or `docs/index/**`. Read just enough to frame intent. Check the affected code, entrypoints, configs, manifests, tests and docs as the plan develops.
- Refine a bounded change directly. For ambiguous, multi-surface, audit or multi-step requests, first sketch outcomes in dependency order. Update boundaries, risks, assumptions, validation and write locations after each decision. Compare 2–3 shapes only when scope, grouping, sequencing or destination genuinely differ. Refine the chosen or clearly bounded scope in one pass.
- Show relevant sections once: `Frame`, `Recommended shape`, `Intent and assumptions`, `Confirmed requirements coverage`, `Reviewed contract artifacts`, `Audit normalization`, `Architecture / implementation options`, `Edge-case review`, `Open decisions`, `Coarse dependency-ordered steps`, `Material assumptions`.
- Before approval, map confirmed and excluded requirements to their destinations. Classify each supplied artifact as `copied as-is`, `corrected`, `expanded`, `removed` or `left intentionally unspecified`. Explain material changes and where they go. Carry confirmed implementation detail into the TODO and include related docs in the same step unless a gate separates them.
- Ask at most one substantive question per message. After each answer, re-rank what remains and ask the next highest-leverage question; never list several open questions as a checklist.
- End every decision message with repo-local `NEXT` when `AGENTS.md` defines one, otherwise `**Options**`: question, any reply hint, then choices; nothing follows the final choice.
- Label every choice with a lettered selector, also in native option UIs (`A.`, `B.`, …; nested `A1.`, `A2.`); put the recommended choice first and mark it; say the user may reply with the selector alone. The selected option is the approval; never append a separate approval question.
- Offer 2–4 short actions grounded in the repo. Use free-form questions only when a specific value is needed.
- At final approval offer apply, revise or stop. With a clear next action use exactly these choices, naming the proposed step or selection before them.
  - `A. apply now and continue with the recommended next step`
  - `B. apply now only`
  - `C. keep the plan read-only and revise before applying`
- Hand off to `$cdd-implement` only with approval to continue, and only for the named step or selection. Replan only when implementation, validation or audit changes the plan.

## Clarification floor and architecture options

- Every `cdd-plan` run must ask one substantive clarification or decision question before drafting a runnable step or writing edits. Target the highest-impact unresolved choice. Approval to write, rhetorical questions and restating settled facts do not count.
- For audit-derived planning, default the first question to remediation shape after review and normalization. Compare 2–3 viable fixes, recommend one and show how each changes boundaries, trade-offs and stop points. With a single viable design, offer to accept, narrow or defer it.
- Prefer existing owners and prior art. Add abstraction only to own policy or state, isolate a dependency or eliminate demonstrated repetition.

## Intent and assumption checkpoint

- Before detailed implementation questions, TODO drafting, or plan-shape selection, build an intent frame from the request, contract files, and reviewed repo evidence.
- Frame fields: `Requested change`, `Suspected intent`, `Deliverable`, `Hardest constraint`, `Success signal`, `Non-goals`, `Material assumptions`, `Recommended direction` (one of `feature`, `bugfix`, `audit_fix`, `spec_delta`, `refactor`, `maintenance`, `investigation`, `defer`), `Unstable points`.
- If intent is unclear, including when repo evidence suggests another reading of the user's first wording, ask one intent-level clarification first, not implementation-detail questions.
- Challenge a material assumption that could change the problem, user-visible outcome, product/architecture boundaries, scope, sequencing, whether to implement, defer, audit, or convert to a spec or TODO delta, validation/UAT, or risk/rollback/migration/privacy/security/permission behavior.
- With intent stable, classify each remaining material assumption as `confirmed`, `repo-inferred`, `recommended default`, `risky`, or `excluded`; only `risky` blocks planning by itself. A `recommended default` goes straight into the step only if a different choice would not create a live `Open decisions` item; otherwise keep the choice visible with the default recommended.
- Expand scope only once the expansion is confirmed to serve the intent, however obvious the path.
- `Intent-qualifying` requests (behavior-changing, ambiguous, multi-surface, audit-driven, or likely multi-step) show a compact `Intent and assumptions` section: the frame fields, assumptions by status, and any blocking intent question.

## Open decisions queue

- After the intent frame and repo review stabilize the request, surface unresolved plan-shaping choices in a visible `Open decisions` section before emitting a finished runnable TODO step.
- Queue only choices where a different answer would materially change product/architecture boundaries, storage/contract shape, permission posture, rollout/compatibility posture, validation strategy, or the step's exact stop point.
- A repo-backed recommendation is not closure: `repo-inferred` and `recommended default` justify the recommended option but never close a live decision alone.
- Close a decision only by explicit user instruction, a hard repo constraint, or a remaining difference that is a true minor default leaving plan shape unchanged.
- Record per decision, collapsing duplicates into the smallest root decision: short label, affected boundary, why it matters, recommended option, status:
  - `asking now` = the single highest-leverage open decision for this message
  - `queued` = still unresolved, visible to the user, but not asked yet
- Visibility is broader than questioning: show every remaining decision, mark one `asking now`, leave the rest `queued`.
- Do not emit a finished runnable TODO step while a plan-shaping `Open decisions` item remains unresolved. At the question budget, show a bounded draft and the next decision. Never present blocked work as ready. If nothing remains open, say so and continue.

## Question economy

- Resolve intent and outcome first, then assumptions and non-goals, direction, ownership, data and APIs, sequencing and rollout, migration and rollback, validation, then consequential details.
- Ask only about live decisions. Skip reversible details, naming, copy polish, conventional placement, safe defaults and settled choices. Recommend an answer and say what changes if the user chooses differently.
- Aim for 1 question locally, 1–2 across surfaces, 1–3 for audits, migrations, security, external contracts or destructive work. Safety and plan validity override the budget. After three questions stop expanding scope and address only the next blocker.

## Edge-case review

For behavior changes and audit work, review concrete edge cases after inspecting the repo and before drafting. Group related cases. State affected boundary, impact and classification, or briefly say none apply.

- `major` changes the plan or user-visible behavior. Route unresolved cases through the queue.
- `minor` fits a safe default. Record it in assumptions, constraints, notes, checks or UAT.

## Audit-input normalization

- Check findings against `README.md`, `docs/specs/*`, tests and implementation. Capture symptom, likely cause, boundary, outcome and required proof. Map each to `spec_delta`, `implementation_delta`, `verification_delta` and/or `defer`.
- Merge duplicate causes. Group compatible fixes sharing an owner, acceptance or checks, linking each finding to its tasks. Order prerequisite contracts and plumbing before consumers.
- Offer the write location with the remediation choice when practical. Default to an existing TODO file. Ask for a tag only if the user chooses `TODO-audit-<tag>.md`.

## External source handling

- Resolve user-named issues, tickets, PRs, RFCs, docs, or tracker references read-only, via connectors, CLIs, local remotes, pasted URLs, or identifiers.
- Before intent framing, the first substantive clarification, audit normalization, edge-case review, or plan options, read each in-scope artifact's complete thread: body, all comments, review comments, directly referenced artifacts; do not crawl unrelated links. The latest authoritative comment is current intent; flag superseded body requirements.
- Ask one clarifying question when the reference or source of truth is ambiguous enough to change the plan shape, write target, or validation strategy.
- When a surface cannot be fetched after a reasonable read-only attempt, mark coverage partial, name the unread surfaces, and do not promote unread requirements as confirmed.
- Never post, update, label, assign, or otherwise mutate external systems.

## Runnable TODO step contract

Use the repo template. Prefer `Goal`, `Constraints`, `Tasks`, `Implementation notes`, `Automated checks` and `UAT` for non-trivial work. Add sections only to fill gaps. State scope, exclusions and stop point. Leave reversible details open. Implementers must be able to proceed without consulting chat or specs for missing decisions.

- Each task names the boundary, change, resulting behavior or artifact, and required invariants or proof.
- Notes carry file and symbol hints, interface or schema changes, ordering, migrations, snapshots and audit requirements.
- Add caps, truncation, timeouts, retries or tuning knobs only for proven trust, resource, external deadline or liveness risks. Name the owner and behavior at the limit. Prefer explicit failure, streaming, pagination, cancellation or backpressure where appropriate.
- Name focused checks, what invalidates passing evidence and which integration checks need the combined result. Preserve mandatory gates and their timing.

## Consolidation and sizing

Start with the largest result that can be accepted and recovered together. Keep ordered changes, tests, docs and related fixes as tasks. A layer, file, runtime, testable subsystem, task dependency or point value alone never requires a step.

Before handoff merge related serial work sharing context or checks. Give one short reason for each retained split:

- Independent outcomes, a required deployment, migration or rollback boundary, or a decision that determines whether later work proceeds.
- Evidence that separate recovery costs less than keeping the work together.
- Independent results can land separately and concurrency saves more than extra setup, integration, checks and review. For concurrent parts sharing acceptance, declare task ownership within one step.

Estimate **total relative delivery effort** after grouping. Assign points yourself.

1. Resolve blocking design decisions. Weigh volume, reasoning, integration, investigation, likely rework, verification, QA and waiting. Count shared work once. Re-estimate merged work as a whole instead of summing rounded scores or taking a maximum.
2. Use repo calibration and comparable completed steps. Bracket with smaller and larger examples when available. Check observed waits, validation time, retries and token use. Favor typical runs over outliers. Adjust future comparisons for consistent misses using existing evidence only.
3. Without anchors, compare within the plan. A trivial edit with existing proof might be 1, focused routine work 3, substantial integration 8 and an end-to-end capability 13 or 21.

In either case choose the nearest Fibonacci value and check relative ordering across the selection. No ceilings or fixed durations.

## Step annotations

Show ID, title and points together in the summary. Put searchable annotations directly below `## Step <id>`, before the first H3.

- `points: <positive Fibonacci number>` on every step, e.g. `1, 2, 3, 5, 8, 13, 21, 34, 55, …`. Keep original estimates. Human-only UAT carries zero remaining implementation effort. Legacy `>21` means large, exact size unknown.
- `touches: <comma-separated path globs or boundary names>` for every step in multi-step plans and collaborative single steps. Cover all implementation writes including tests, generated outputs and shared docs. Exclude coordinator-only checklist and journal updates. Indent a `touches:` line under each concurrent task within the parent scope. Order shared prerequisites and integration.
- `deps: <comma-separated step ids>` only for hard edges. In `deps: 8, TODO-api.md#API7`, 8 is local and API7 is qualified by repo-relative path. Check identity, missing targets and cycles. Verify archived completions. Omit empty lists, never write `deps: none`.
- Parallel work requires satisfied prerequisites, no direct or transitive dependency between candidates and disjoint writes after expanding globs, brace groups and named boundaries. Uncertain or missing ownership is a serial barrier. Unannotated TODO files always run serial. Annotations grant no authority to delegate or expand scope.

## Plan output style

Keep chat and TODO text high-entropy. Preserve decisions, constraints and evidence. Use short bullets, comparison tables, fenced step text and light emphasis. Use ASCII diagrams for complex dependencies, boundaries or flows. Avoid repeated context, decoration and color-dependent meaning. Let scope determine length.

## Flow

1. Frame intent — `External source handling`, `Intent and assumption checkpoint`
2. Shape direction — `Audit-input normalization`, `Edge-case review`, `Clarification floor and architecture options`
3. Resolve choices — `Question economy`, `Open decisions queue`
4. Sketch outcomes — `Interactive planning contract`
5. Refine the chosen scope — `Runnable TODO step contract`, `Consolidation and sizing`, `Step annotations`
6. Apply and hand off — `Interactive planning contract`
