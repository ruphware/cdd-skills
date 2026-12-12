# Shape-specific audits

## Enhancement-proposal audit

For `enhancement_proposal`, audit the proposal against the current codebase instead of judging an implementation delta.

- Before findings, produce a visible `Existing-capability inventory`: each entry names an existing surface, tags it `overlaps`, `duplicates`, `depends on`, or `conflicts`, and cites a file or symbol.
- Emit a `Proposal fit` verdict as this shape's `Goal match` equivalent: `fits as proposed`, `fits with adjustments`, `needs reshaping`, `mostly already exists`, or `conflicts with current architecture`.
- Produce a visible `Integration options` block with 2-4 materially different integration shapes (approach, affected boundaries, reuse versus new surface, trade-offs), recommended option first, surfaced through approval variant mode (`A1.`, `A2.`, `A3.`). Collapse to one justified option when alternatives would be cosmetic.
- Apply the boundary and simplicity check to the recommended integration shape and use it to rank materially different alternatives; do not invent implementation details that the proposal or current architecture cannot support.
- Prioritize, and keep findings about, the proposal itself: duplication with shipped surfaces, architectural conflicts, unstated decisions, gaps, acceptance-criteria weaknesses, and integration seams; never the absence of the proposed artifact, its tests, or its TODO normalization.
- In per-finding triage, `C.` (keep current state) means keeping the proposal as written, with no repo change.

## Step-scoped TODO contract audit

Check each selected step alongside the surrounding README, specs, code, tests, configs, manifests and entrypoints.

- Require `Tasks`. Inspect `Goal`, `Constraints`, `Implementation notes`, `Automated checks` and `UAT`. Flag omissions only for concrete decision or proof gaps.
- Compare `points:` with similar completed work and observed effort. Include reasoning, implementation volume, verification, waits and likely recovery. Count shared work once. Cite systematic misses. Leave historical estimates intact. High values alone prove nothing.
- For unbuilt work assess readiness, ownership and intended proof. Skip completion judgments. Open tasks and missing execution evidence are expected.
- For implemented work compare the Stage 3 delta against tasks and goal. Report task completion, goal fit and support from checks and UAT per step. Flag unchecked work, unmet goals or missing proof when they contradict a completion claim. Separate pending human acceptance from missing agent evidence.

## Multi-step run audit

For `master_chef_multi_step` check the per-step contracts above and assess:

- whether related serial steps repeat setup, QA and checks without a separate gate or recovery benefit, and whether parallel splits buy independent progress
- approved scope, actual dispatch order against qualified dependencies, write overlap, capacity and waits caused by unnecessary barriers
- one closeout per integrated step, with commit, recovery and continuation evidence. Under Master Chef verify push and one budget charge regardless of Builder count
- whether reused passes still cover relevant inputs, required integration checks ran, and human-only UAT stayed pending until accepted
- whether the run stopped at the correct boundary, including failed prerequisites and mandatory acceptance gates

For readiness, inspect the proposed order and proof plan only. Missing run data limits cost conclusions. Never infer elapsed time by summing concurrent work.
