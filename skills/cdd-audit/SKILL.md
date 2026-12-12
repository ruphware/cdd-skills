---
name: cdd-audit
description: "Review implementation, TODO readiness or an enhancement proposal against intent. Trace behavior, verify proof, assess complexity, limits, legacy and bloat, then triage findings and route approved work."
---

# CDD Audit (interactive, read-only)

## Interaction contract

- Inspect only. Never edit code, docs or TODOs or mutate external systems. Explain behavior, cause and effect in plain English. Lead with the point. Use established terms and explain them once. Never coin terms in findings.
- Clarify only missing scope or uncertainty that could change framing, proof, validity, severity, grouping, affected boundary or next action. Prefer framing and proof questions over implementation details. Combine ambiguities sharing a root decision. Recommend an answer and explain what changes. Skip settled questions.
- Keep clarification, baseline confirmation and finding approval in separate messages. A correction updates the baseline without approving a finding. Present one proven major finding at a time. Refresh the queue after each decision. Keep minor issues report-only unless they change follow-up.
- Ask at most one substantive question per message. After each answer, re-rank what remains and ask the next highest-leverage question; never list several open questions as a checklist.
- End every decision message with repo-local `NEXT` when `AGENTS.md` defines one, otherwise `**Options**`: question, any reply hint, then choices; nothing follows the final choice.
- Label every choice with a lettered selector, also in native option UIs (`A.`, `B.`, …; nested `A1.`, `A2.`); put the recommended choice first and mark it; say the user may reply with the selector alone. The selected option is the approval; never append a separate approval question.
- Give each choice one short line with the action, immediate result and material trade-off.
- Triage choices: `A. Approve follow-up`, `B. Backlog`, `C. Keep current behavior`, `D. Request evidence`, `E. Reject finding`. Tailor them to the finding. Choose the execution route only in Stage 6.
- If variants materially change implementation, spec, verification or order, offer `A. Choose the recommendation` followed by `A1.`, `A2.` etc., then B–E. Plain A selects A1. Accept compact replies including `A1` and `A 1`. Collapse cosmetic variants.

## Stage 1 — Frame

Read `AGENTS.md`, in-scope external artifacts, then enough contract and proof material to establish scope and risk. For `plan-vs-implementation`, use contract text only to locate evidence until drafting observed intent, behavior and limits (see the blind window in Stage 3's reference). Select one primary Stage 2 shape. Use Stage 4 lenses for cross-cutting concerns.

Always classify. For behavior-changing, branch-sized, step-scoped or multi-step work show `Audit framing`. For narrow local changes use one line.

- `Audit type`, `Requested audit question`, `Expected behavior or intended goal`, `Primary proof surface`, `Read strategy` (`implementation-only`, `plan-only` or `plan-vs-implementation`), `Affected boundaries`, `Hardest constraint`, `Recommended review depth`, `Out of scope`, `Artifact authority`.
- Classify design details in problem statements as `binding contract` or `illustrative guidance` (default for `bug_report`). Allow deviations from guidance. Correct mistaken authority before judging.
- Use `enhancement_proposal` for an unbuilt capability proposed in an issue, RFC or draft. For TODO readiness use step scope or `master_chef_multi_step`. On mixed or partial work, assess delivered changes retrospectively and only the unbuilt remainder for readiness.

## Stage 2 — Scope and shape

Scope can be a branch, a commit, uncommitted changes, selected steps or TODO files, one proposal or a codebase. Follow only explicit group links. Deduplicate by repo-relative TODO path and normalized ID (8 = 08). Keep completed steps in retrospective scope. Clarify ambiguity without expanding the selection. Widen a bounded review only when the question or evidence requires it.

| shape | primary question | proof surfaces | default depth | as-built model and checkpoint | suppress |
|---|---|---|---|---|---|
| `bug_report` | Is the reported path fixed at the root, including failures and regressions? | repro, expected vs actual, errors, boundary checks, nearby state transitions, regression tests | standard | model only | broad critique unless systemic risk changes the conclusion |
| `functionality` | Does behavior meet the contract, including edge cases and non-goals? | specs, README, selected TODO, behavior, tests, user docs | standard | both | unrelated cleanup |
| `small_change` | Did the bounded change work without adjacent regressions or proof gaps? | changed files, adjacent tests, docs, configs, manifests, entrypoints | quick | model, checkpoint on behavior, contract or user-visible scope change | unrelated drift and speculative refactors |
| `big_branch` | Does the branch cohere across boundaries, migrations, compatibility and rollout? | inventory changed boundaries, top risks, order and depth first. Review contracts, validation gaps and specialist needs. | deep | both | nits without behavior or proof impact |
| `master_chef_multi_step` | Were steps grouped, executed, verified and closed correctly? | inventory boundaries or order first. Review step contracts, deltas, checks, UAT, summaries, continuation and stop evidence. | deep | both | replanning within the audit |
| `enhancement_proposal` | Is the proposed capability sound, distinct and ready to plan? | full thread, existing capability inventory first across code, specs, docs, skills, tools and tests, prior art, acceptance criteria | standard | inventory replaces model, no checkpoint | missing implementation, tests or TODO normalization |

Choose the lightest depth that answers the question. Deepen for risk, weak proof or boundary count.

- `quick` — changed files and minimum adjacent proof.
- `standard` — include relevant neighboring contracts, tests, docs, configs and entrypoints. Default for step scope.
- `deep` — order by boundary and risk. Default for security-sensitive, migration-heavy or multi-boundary changes.

Use relevant `README.md`, `TODO*.md`, `docs/specs/prd.md`, `docs/specs/blueprint.md`, `docs/specs/*-definition.md`, `docs/INDEX.md` and split indexes, runbooks, journal header or split index, code, tests, configs, manifests, entrypoints and validation evidence. Report unrelated drift separately. Flag missing or inaccessible proof the verdict depends on. Never invent requirements to fill gaps.

For proposal, step-scoped or multi-step audits read `references/shapes.md` now.

### External sources

- Resolve user-named issues, tickets, PRs, RFCs, docs, or tracker references read-only, via connectors, CLIs, local remotes, pasted URLs, or identifiers.
- Before framing, scope resolution, proposal-fit verdicts, or findings, read each in-scope artifact's complete thread: body, all comments, review comments, directly referenced artifacts; do not crawl unrelated links. The latest authoritative comment is current intent; flag superseded body requirements.
- Ask one clarifying question when the reference or source of truth is ambiguous enough to change the audit question, scope, or conclusion.
- When a surface cannot be fetched after a reasonable read-only attempt, mark coverage partial, name the unread surfaces, and do not promote unread requirements as confirmed.
- Never post, update, label, assign, or otherwise mutate external systems.

## Stage 3 — Model the as-built

Inspect the relevant branch diff, commits or changed files first. For whole-codebase reviews without a delta, identify the implementation inspected and explain why delta stats are unavailable. Read `references/as-built-model.md` and emit one visible model per scope.

Skip the model for proposals and readiness of unbuilt TODO steps. Give a one-line reason and read only `## Limits and assumptions` in that reference. Apply it in Stage 4.

### Core direction checkpoint

Skip this checkpoint unless there is implemented work and either Stage 2 requires it or the scope is step-based. Show one `Core direction checkpoint` for the implemented portion.

- `Recent delta reviewed` — affected boundaries and inspected diff, commit, file or step.
- `Intent provenance` — prioritize TODO, spec, issue or PR thread, README, commit message, then journal. Mark weak or missing sources.
- `As-built model` — reuse the visible model. Restate only if needed.
- `Requirements coverage` — map the smallest useful set to evidence. Group where practical. Cite each as `implemented`, `partial`, `missing`, `unclear`, `deferred by contract` or `out of scope`. Reserve `missing` for required work absent or materially incomplete. Conflicting intent is `unclear`.
- `Direction verdict` — `aligned`, `aligned with gaps`, `misaligned` or `unclear`.
- `Open assumptions / proof gaps` — inferences, missing proof or weak contracts limiting confidence.

Pause exactly once before analyzing gaps, presenting findings or recommending follow-up. Refresh material corrections. Confirmation covers only the baseline, including missing requirements, implementation and scope.

- `A. Continue — review gaps and findings`
- `B. Correct the baseline — revise intended behavior or requirements`
- `C. Change scope — narrow or redirect the review`
- `D. Stop — end without findings`

## Stage 4 — Judge

Read `references/boundary-and-dimensions.md`. Check boundaries and simplicity, then all six core dimensions, then triggered optional lenses. Include relevant contracts and proof alongside code.

- Present `Solution shape` and `Deletion opportunities` together. At `quick` give the overall `Verdict` and one evidence sentence. Otherwise give one evidence-backed line per field. For no candidates give `none` and why.
- Report `Bloat factor` with deletion opportunities for measurable scopes or explicit requests. At quick depth use one line. Name the gap if unscored.
- State `Goal match` or its shape equivalent. Explain intent, degree of fit and proof strength using the model's intent comparison and any confirmed baseline.

## Stage 5 — Findings and triage

Connect findings to the primary question and verdict. Group symptoms by root cause. Prioritize correctness, drift, validation and failure-path gaps, and complexity with concrete cost. Ground each finding in observed evidence from the audited surface. Cite the file, symbol, artifact text, diff, test, config or behavior. Never infer defects from an imagined implementation or contract. Unspecified details alone warrant clarification or a gap note. Include consequential edge cases only with an observed trigger. Mark speculation report-only. Skip style-only advice.

Use four blocks per finding. Keep Problem and Solution to one sentence each where possible.

  - `Problem`: current behavior, cause, affected user or system, impact.
  - `Solution`: the smallest safe change, where it belongs, and how to prove it worked; with insufficient evidence, what must be learned first instead of guessing.
  - `Assumptions`: tag load-bearing assumptions `evidence-backed <cite>`, `user-confirmed` or `unconfirmed`, or give `none`. Unconfirmed assumptions stay visible for correction without blocking triage or becoming questions.
  - `Details`: dimension, severity (`high`, `medium` or `low`), boundary, exact evidence, next path and approval recommendation. Keep technical labels and precise citations here.

Explain approval as an action, location and result. Map planning work to `spec_delta`, `implementation_delta`, `verification_delta` and/or `defer`.

Example finding:

```text
Problem: Expired sessions remain active because the login handler does not check their expiry time.
Solution: Check expiry in the login handler and add a test that signs out expired sessions.
Assumptions: evidence-backed auth/session.ex:validate/1 — expiry is stored but never read at login; unconfirmed — no other layer is expected to enforce expiry.
Details: high correctness risk; boundary: session validation; evidence: auth/session.ex:validate/1; next: implementation_delta + verification_delta; approval: handler and regression-test follow-up.
```

Track approved, backlogged, accepted as-is, evidence requested and rejected findings.

## Stage 6 — Close out

Summarize framing, reviewed delta, any checkpoint, `Solution shape`, goal match, `Delta stats`, `Deletion opportunities` and assessed `Bloat factor`. Include findings by dimension, selected step IDs and applicable completion judgments, triage state, planning mappings, proof gaps and recommended action. Reuse earlier evidence concisely.

- With approved findings, offer three routes:
  - `A. Prepare implementation steps (recommended) — send approved findings to cdd-plan before changing code`
  - `B. Implement approved findings now — make a short plan here, then run cdd-implement`
  - `C. Stop here — leave approved findings for later; make no repo changes`
- A routes approved findings to `$cdd-plan` for a substantive question, fix comparison and runnable steps. For proposals pass the chosen integration as the preselected architecture mapped to `spec_delta` and/or `implementation_delta`. Normalize TODOs there.
- B sketches dependency order, boundaries and validation, then invokes `$cdd-implement` on existing steps or bounded direct tasks.
- Without approvals offer concrete non-implementation choices such as backlog, stop or a narrower rerun. Keep large reviews focused on the primary proof surface and recommend a smaller slice if needed. Judge intentionally future-state docs for clarity.
