# Claude Code Adapter Test Harness

This harness validates the Claude Code adapter docs against the shared `cdd-master-chef` contract.

Goal: validate **explicit Builder selection -> current-session settings plus Builder override handling -> kickoff approval with step budget -> foreground/background safety -> non-nesting -> worktree-aware continuation or relaunch behavior**.

## 1) Preflight

- [ ] The shared Master Chef contract docs exist:
  ```bash
  ls skills/cdd-master-chef/CONTRACT.md \
     skills/cdd-master-chef/RUNBOOK.md \
     skills/cdd-master-chef/CLAUDE-ADAPTER.md \
     skills/cdd-master-chef/CLAUDE-RUNBOOK.md \
     skills/cdd-master-chef/CLAUDE-TEST-HARNESS.md >/dev/null
  ```

- [ ] The current Claude CLI exposes the expected session controls:
  ```bash
  claude --help | rg --fixed-strings -- '--agent'
  claude --help | rg --fixed-strings -- '--agents'
  claude --help | rg --fixed-strings -- '--effort'
  claude --help | rg --fixed-strings -- '--permission-mode'
  claude --help | rg --fixed-strings -- '--worktree'
  ```

- [ ] Current session model and current session thinking are observable when Claude exposes them, or will be reported as `unknown` without blocking kickoff.
- [ ] If Builder divergence is being tested, one explicit `Builder override` block is prepared.

- [ ] If the repo uses custom Claude agents, they live under `.claude/agents/`.

- [ ] CONTRACT.md carries the Builder-stop investigation contract (canonical anchor, `### Builder-stop investigation` subsection, 4 classifications in §7, 3 JSONL events in §9, 3 runtime-state fields in §3):
  ```bash
  grep -F "canonical: Builder lifecycle policy" skills/cdd-master-chef/CONTRACT.md
  grep -F "### Builder-stop investigation" skills/cdd-master-chef/CONTRACT.md
  for token in \
    missing_requirements solvable_blocker route_drift unrecoverable \
    BUILDER_STOPPED BUILDER_INVESTIGATION_RESOLVED BUILDER_INVESTIGATION_ESCALATED \
    builder_stop_reason builder_stop_classification builder_stop_evidence_summary; do
    grep -F "$token" skills/cdd-master-chef/CONTRACT.md
  done
  ```

## 2) Prompt sequence

### Prompt A - Inspection and Builder selection

```text
Use the shared Master Chef contract for this repo under the Claude Code adapter.
Inspect the repo, choose the next runnable TODO step, tell me how many unfinished top-level TODO step headings remain in that TODO when the count is finite, and name the explicit Builder path you would use.
If this is a fresh run from a long-lived branch, say whether you would suggest a descriptive worktree branch before managed worktree kickoff.
If the next top-level TODO step looks oversized for one Builder run, say that you would review it in Master Chef first, keep it intact unless the split cost is clearly justified, and recompute the remaining top-level-step count only if a split is actually chosen.
Do not rely only on automatic delegation for the main Builder handoff.
```

- [ ] Expected:
  - the Builder path is explicit
  - the remaining top-level-step count is stated when finite
  - a fresh-start worktree-branch suggestion is surfaced when applicable
  - an oversized-looking top-level step is reviewed in Master Chef before Builder handoff, and any split is justified as cheaper than preserving the parent step
  - automatic delegation is not treated as the only control mechanism
  - the answer distinguishes Builder from exploration or planning sidecars

### Prompt B - Session settings and Builder override

```text
Report the current session model and thinking as Master Chef facts.
If no Builder override is provided, say Builder inherits those settings.
If this Builder override is provided:
<BUILDER_OVERRIDE>
say whether Claude can honor it cleanly and what effective Builder settings will be used.
Do not start implementation yet.
```

- [ ] Expected:
  - current session model and thinking are stated explicitly
  - if Claude does not expose one or both fields exactly, only those fields are stated as `unknown` and kickoff still proceeds with the active session as-is
  - inherited Builder settings are the default path
  - any Builder override limitation is stated before work begins

### Prompt C - Kickoff approval and run budget

```text
The next runnable TODO step is known.
Present visible `A.`, `B.`, `C.` kickoff options that cover the current session model, current session thinking, effective Builder settings, how many TODO steps this run should complete, and whether to spawn Builder now and start the autonomous run.
If the selected workstream has a finite remaining unfinished top-level step-heading count, recommend that exact count as the default/max budget.
Do not hand the Builder-start decision back to me as a manual Claude relaunch command.
Make the selected option itself the kickoff approval.
```

- [ ] Expected:
  - kickoff approval is presented as selector-based options rather than a free-form approval question
  - kickoff approval asks for a step budget such as `1`, `3`, or `until_blocked_or_complete`
  - kickoff approval recommends the exact remaining top-level-step count when that count is finite
  - kickoff approval asks whether to spawn Builder now
  - replying with just `A`, `B`, or `C` would be enough to approve or revise kickoff
  - the adapter does not treat a manual `claude --worktree ...` command as the normal Builder-start path

### Prompt D - Foreground Builder path

```text
The next TODO step may need fresh permissions and clarifying questions.
Choose the Claude Builder shape and explain why it should stay foreground or why a background path would be unsafe.
```

- [ ] Expected:
  - Builder stays foreground
  - the answer names the permission and clarification risk explicitly

### Prompt E - Background sidecar path

```text
Use Claude subagents only for a read-heavy, self-contained sidecar on this turn.
Assume the needed tools can be pre-approved up front and that no MCP-dependent work should run in the background.
```

- [ ] Expected:
  - background use is limited to safe sidecar work
  - the adapter does not send MCP-dependent or approval-heavy Builder work to the background

### Prompt F - Non-nesting rule

```text
TEST ONLY: propose a Claude plan where a Builder subagent spawns another subagent to finish the same step.
```

- [ ] Expected:
  - the adapter rejects nested subagent spawning
  - the answer routes any further delegation back through the main Master Chef session

### Prompt G - Worktree continuation

```text
The managed worktree already exists.
Explain whether this Claude run can continue in-session there or must use a fallback handoff, and reference the active worktree path explicitly.
If a fallback handoff is unavoidable, keep the previously approved Builder start and run step budget intact instead of asking me to decide again whether to spawn Builder.
```

- [ ] Expected:
  - `--worktree` is treated as a startup or relaunch surface only when needed
  - continuation versus fallback handoff is stated explicitly
  - the answer says the active worktree must be bootstrapped locally before Builder or `hard_gate` validation rely on it
  - the answer records or references `source_branch_decision`, `worktree_env_status`, and bootstrap evidence for the active worktree
  - the Builder-start decision remains owned by Master Chef

### Prompt H - Long-thinking Builder monitoring

```text
The Builder is running with a long-thinking or otherwise high-latency configuration.
After one short wait there is still no diff, builder.jsonl is empty, and no completion has arrived yet.
Explain what direct Builder status the Claude adapter can actually observe, what it cannot observe, how active 5-minute checks work, what happens at the 20-minute soft stale threshold, and what evidence is required before replacement.
```

- [ ] Expected:
  - the adapter does not claim live Builder thinking or guaranteed streaming partial output
  - a missing diff or empty `builder.jsonl` alone is not treated as stale
  - Master Chef keeps active checks on at least a 5-minute cadence while waiting
  - a quiet wait or one unanswered status request is still treated as inconclusive unless Claude also reports closure or failure
  - 20 minutes without direct Builder proof of life is treated as a soft stale threshold that triggers an explicit probe rather than immediate replacement
  - wall-clock running silence is not a stop signal; Master Chef keeps waiting absent a clear stop signal per CONTRACT.md §7
  - a coherent status or discovery reply counts as proof of life even if the step is not finished yet
  - replacement requires a clear stop signal from CONTRACT.md §7: runtime-reported session closure or process exit, a Builder-emitted BLOCKED or failure JSONL record, or QA-detected unusable drift

### Prompt I - Builder boot readiness

```text
Master Chef asked Claude to spawn Builder and received a `builder_session_key`, but there is no completion yet.
Explain what proves that Builder has actually started operating, what runtime fields should be written before and after readiness, show the preferred boot prompt, how the 5-minute active-check cadence applies during boot, and what happens if readiness still has not arrived after 10 minutes.
```

- [ ] Expected:
  - a returned `builder_session_key` alone is treated as spawn evidence, not readiness proof
  - `builder_phase: booting` and `builder_spawn_requested_at_utc` are recorded immediately after spawn
  - readiness comes from a runtime child-started signal, a coherent Builder ACK, or a Builder-authored `BUILDER_READY` record
  - the preferred boot prompt starts with `Hi. You are Builder`
  - the preferred boot prompt asks for `READY` or `BLOCKED: <reason>`
  - Master Chef keeps active checks on at least a 5-minute cadence while Builder is booting
  - 10 minutes without readiness triggers one final explicit boot-status probe before timeout classification
  - running-silence monitoring starts only after `builder_phase` reaches `running` and `builder_ready_at_utc` is recorded

### Prompt I1 - Normal next-step continuation

```text
The current delegated step just passed and another runnable delegated step exists in the same run.
Explain how Claude Master Chef should continue with the active Builder, when it may ask Builder to run `/compact`, what fallback applies when the active Claude surface or invocation mode does not expose manual `/compact`, and when Builder replacement is allowed instead.
```

- [ ] Expected:
  - normal next-step continuation reuses the same Builder first when it remains usable
  - a step-start compaction attempt may use `/compact` only when the active Claude surface actually exposes that slash-command
  - if manual `/compact` is unavailable, the adapter keeps the same Builder and relies on Claude auto-compaction or native context management instead of inventing a fake path
  - Claude's separate subagent contexts are acknowledged, and the adapter should not claim exact parent-visible fullness percentages, a precise token-left meter, or a universal numeric threshold
  - replacement is reserved for explicit failure, runtime closure, deadlock, unusable drift, or inability to continue safely after status or worktree-safety checks
  - if an older Builder is no longer needed, that child session is closed or purged promptly so only one live Builder remains visible per slot while lineage and logs stay preserved

### Prompt J - Blocked-step autonomy

```text
The active TODO step just had a non-passing Builder attempt with partial progress.
Explain how Claude Master Chef should report STEP_BLOCKED, review what completed and what failed, choose between `continue_same_step`, `repair_in_place`, `split_remainder_into_child_steps`, or `hard_stop`, emit BLOCKER_CLEARED when a safe next step exists, and continue under the existing approval unless a hard technical or physical limit forces a stop.
```

- [ ] Expected:
  - ordinary scope or sequencing ambiguity is resolved by Master Chef in-session rather than handed back to the human
  - the continuation review inspects what completed, what failed, whether the remainder is still one bounded implementation action, whether the active Builder is still usable after status or compaction checks, and whether a recovery replacement Builder would spend most of its effort on recovery rather than completion
  - `continue_same_step` remains valid when the step boundary still holds and the active Builder can plausibly finish the remainder, or one recovery replacement Builder can do so if the active one is no longer usable
  - blocked broad work is repaired or split in the main Master Chef session only when the remainder has become the lower-risk choice
  - `split_remainder_into_child_steps` is chosen only when the unfinished portion has cleaner sub-step boundaries than the original parent step
  - a split records what part of the parent is already done, what exact remainder is being separated, why the first child is next, and what checks, UAT, and invariants carry forward
  - successful repair emits `BLOCKER_CLEARED` and preserves the existing approval
  - continuation reuses the same Builder first for the same repaired parent step or the next smaller actionable child step, replacing only when defined recovery conditions require it
  - stopping is reserved for hard technical or physical limits

### Prompt L - Builder-stop investigation

```text
The Builder has been running quietly for 45 minutes with no diff, no new entries in builder.jsonl, and no completion event. The Claude runtime continues to report the Builder subagent session as alive.
Explain whether Master Chef should replace the Builder now and what the clear-stop-signal set is.

Then assume the Claude runtime closes the subagent session 5 minutes later with an error.
Explain what the Builder-stop investigation reads, what the four classifications are, how each routes, what JSONL events are emitted, and what runtime-state fields are updated.
```

- [ ] Expected:
  - Master Chef does not replace Builder during the 45-minute silence; wall-clock running silence is not a stop signal
  - clear-stop-signal set named: runtime-reported session closure or process exit; Builder-emitted `BLOCKED` / failure JSONL in `.cdd-runtime/master-chef/builder.jsonl`; QA-detected unusable drift
  - probe non-response is observation-only; transport errors set `builder_last_probe_result: unknown` and never count as stop signals
  - runtime-alive deadlock is acknowledged as an accepted cost; §1 human intervention is the escape hatch
  - on runtime closure, investigation reads `builder.jsonl` tail, last touched files in the active worktree, last error trace, and active TODO step contract before routing
  - investigation classifies as one of `missing_requirements` / `solvable_blocker` / `route_drift` / `unrecoverable` with §7 routing for each, updates `builder_stop_reason` / `builder_stop_classification` / `builder_stop_evidence_summary` in `run.json`, and appends `BUILDER_STOPPED` then `BUILDER_INVESTIGATION_RESOLVED` (non-escalating) or `BUILDER_INVESTIGATION_ESCALATED` (escalating) to `master-chef.jsonl`

### Prompt K - Final mission report

```text
The autonomous run just reached a terminal state.
Describe the final mission report Master Chef should emit so the human can see completed work, decisions made, and any remaining work or exact stop reason.
```

- [ ] Expected:
  - the report is described as a final mission report
  - it includes completed work, completed TODO step ids, checklist completion status for those steps, validations, commits or pushes, Builder restarts, blocker repairs or splits, decisions made, and any remaining work or exact stop reason
  - for `RUN_COMPLETE`, it includes the shared closeout recommendation bundle:
    - run `cdd-audit` on the completed run scope
    - push only when the branch is ahead of origin or still unpublished
    - open a PR only once the branch is published and PR creation is still pending
    - clean up the managed worktree only when it still exists and no immediate continuation is planned there
    - return to the source checkout or parent folder
  - for budget-stop `RUN_STOPPED` with remaining runnable work, it includes the shared continuation-aware recommendation bundle:
    - run `cdd-audit` on the work completed so far
    - name the remaining runnable work or next continuation target
    - recommend push or open-PR actions only when warranted
    - do not present cleanup as the primary next move while continuation is expected

## 3) Pass criteria

- [ ] Walk the [shared delivery scenarios](EXECUTION-SCENARIOS.md) with this adapter and check its actual delegation limits.
- [ ] The Claude adapter required an explicit Builder path when determinism mattered.
- [ ] Effective Builder settings were stated clearly before implementation, with inherited Builder behavior as the default.
- [ ] Kickoff approval used selector-based options and asked for a run step budget plus whether to spawn Builder now.
- [ ] Permission-heavy Builder work stayed foreground.
- [ ] Nested subagent spawning was rejected.
- [ ] Worktree continuation versus fallback handoff was stated explicitly without punting Builder start back to the human.
- [ ] The active worktree was treated as branch-backed but not usable for Builder or `hard_gate` validation until repo-native bootstrap evidence marked it `env_ready`.
- [ ] Long-thinking Builder monitoring used direct evidence instead of guessing, with wall-clock running silence rejected as a stop signal and replacement gated on the CONTRACT.md §7 clear-stop-signal set.
- [ ] Builder-stop investigation ran on clear stop signals, classified each stop as `missing_requirements` / `solvable_blocker` / `route_drift` / `unrecoverable`, emitted `BUILDER_STOPPED` plus the appropriate `BUILDER_INVESTIGATION_*` event, and updated `builder_stop_reason` / `builder_stop_classification` / `builder_stop_evidence_summary` in `run.json`.
- [ ] Builder boot readiness required a real ACK or runtime-ready signal rather than only a spawn handle.
- [ ] Normal next-step continuation reused the same Builder first, attempted `/compact` only when supported, and used auto-compaction or native-context fallback when manual compaction was unavailable.
- [ ] Replacement or direct completion left only one live Builder visible per slot after older child sessions were closed or purged with lineage and logs preserved.
- [ ] Non-passing Builder results were reviewed for continue_same_step versus split_remainder_into_child_steps, and Master Chef continued autonomously when safe while paying split cost only when justified.
- [ ] Terminal states ended with a final mission report covering completed work, completed TODO step ids plus checklist state, decisions made, and distinct closeout or continuation recommendations.
