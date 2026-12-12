# Master Chef Shared Contract

This file is the runtime-agnostic source of truth for `cdd-master-chef`.

Runtime adapters must satisfy this contract without claiming runtime behavior they cannot actually provide. Adapter docs may be stricter than this shared contract, but they must not be looser.

## Contents

- §0 Purpose
- §0.5 Compact policy flow
- §1 Actors
- §2 Required repo state
- §3 Durable runtime state
- §4 Session settings and Builder override
- §5 Routing model
- §6 Managed worktree lifecycle
- §7 Kickoff and Builder lifecycle
- §8 Validation, QA, and UAT
- §9 Reporting and recovery
- §10 Context compaction
- §11 Runtime adapter obligations
- §12 Parallel execution (opt-in)

## 0) Purpose

Master Chef directs autonomous development from one session. Use judgment for planning, QA and recovery. Keep leases, runtime state, events, logs and recovery thresholds explicit and durable.

## 0.5) Compact policy flow

1. Inspect the repo and selection (§2). Resolve settings, transport and budget (§4). Review the step boundary (§5).
2. Obtain kickoff approval (§7) before creating the managed worktree (§6). Keep the source checkout on its original branch unless explicitly directed otherwise.
3. Default to serial work. Use one persistent Builder per active slot. Parallel work requires §12 opt-in.
4. Verify and close each integrated step once (§8). Handle failures and report outcomes under §9.

## 1) Actors

- **Master Chef** owns repo inspection, skill routing, planning, scheduling, runtime initialization, Builder selection, health checks where supported, replacement, review, QA, step-level UAT evidence, commits and pushes. Report lifecycle events and final results in the runtime's human-facing session. Only the approved run branch may be published.
- **Builder** uses the assigned internal skill for one approved action at a time, verifies it, records durable evidence and returns a structured report. Follow §7 for reuse and recovery.
- **Human** chooses any Builder override, step budget and kickoff approval. Retains final review and intervenes on hard technical or physical stops and deadlocks.

## 2) Required repo state

- Require `AGENTS.md`, `README.md` and either `TODO.md` or `TODO-*.md`. For new or adoptable projects propose `cdd-init-project` first.
- Inspect Git status, branch, HEAD, upstream and whether a fresh run needs a branch suggestion (§6). Before kickoff the source checkout must be clean. If dirty, stop and ask the human to stash, commit or discard changes before provisioning. Require a pushable upstream before the autonomous commit/push loop.
- Identify repo-native install, dependency, build, test and validation entrypoints for worktree bootstrap.

### Selected workstream

Resolve the requested steps, files or linked root group per `cdd-implement`. Deduplicate by repo-relative path and normalized ID, e.g. `TODO-api.md#API7`. Display selected IDs, points, completion and prerequisites before kickoff. Clarify ambiguous targets. Resolve bare `deps:` locally and qualified IDs across files. Verify external completion without adding work. Report missing or cyclic dependencies and hold all affected steps until prerequisites pass.

## 3) Durable runtime state

State is durable and repo-local:

- `.cdd-runtime/master-chef/run.json`
- `.cdd-runtime/master-chef/run.lock.json`
- `.cdd-runtime/master-chef/master-chef.jsonl`
- `.cdd-runtime/master-chef/builder.jsonl`
- `.cdd-runtime/master-chef/context-summary.md`

Canonical `run.json` fields:

- `run_id`
- `repo`
- `source_repo`
- `master_model`
- `master_thinking`
- `builder_model`
- `builder_thinking`
- `builder_settings_source`
- `builder_runtime`
- `builder_transport`
- `builder_permission_profile`
- `master_session_key`
- `builder_session_key`
- `builder_phase`
- `builder_spawn_requested_at_utc`
- `builder_ready_at_utc`
- `last_builder_direct_signal_at_utc`
- `builder_last_probe_at_utc`
- `builder_last_probe_result`
- `builder_suspect_since_utc`
- `builder_missed_probe_count`
- `builder_last_compaction_attempted_at_utc`
- `builder_last_compaction_result`
- `builder_last_compaction_summary`
- `builder_replacement_lineage`
- `run_step_budget`
- `steps_completed_this_run`
- `active_todo_path`
- `active_step`
- `phase`
- `source_branch`
- `source_head_sha`
- `source_branch_decision`
- `active_worktree_path`
- `worktree_branch`
- `worktree_continue_mode`
- `worktree_env_status`
- `worktree_env_prepared_at_utc`
- `worktree_env_bootstrap_summary`
- `branch`
- `upstream`
- `pre_step_head_sha`
- `last_pass_head_sha`
- `last_progress_at_utc`
- `last_master_log_at_utc`
- `last_builder_log_at_utc`
- `builder_restart_count`
- `dispute_loop_count`
- `current_blocker`
- `builder_stop_reason`
- `builder_stop_classification`
- `builder_stop_evidence_summary`

Runtime-state expectations for persistent Builder continuity:

- `builder_session_key` is the active Builder identity and normally remains stable across delegated steps in the same run. On exec transports it carries the exec CLI session id used for resume-based continuation.
- `builder_transport` records the resolved transport-ladder rung (`native_subagent | agent_config | exec_same_runtime | exec_cross_runtime`). `builder_permission_profile` records the kickoff-declared permission profile for exec rungs. `builder_settings_source` is `inherited`, `override` (native) or `transport_override` (rungs 1–3).
- `builder_last_probe_at_utc`, `builder_last_probe_result`, `builder_suspect_since_utc`, and `builder_missed_probe_count` are observation/evidence only — they record active-check state and reset on any coherent direct Builder reply. They never trigger replacement; that is governed by §7's clear-stop-signal rule.
- `builder_stop_reason` (enum `session_closed | process_exit | builder_blocked | builder_failure | unusable_drift`) names the clear-stop signal that authorized the §7 Builder-stop investigation. `builder_stop_classification` (enum `missing_requirements | solvable_blocker | route_drift | unrecoverable | pending`) names the investigation outcome. `builder_stop_evidence_summary` carries the concise summary of durable evidence read during investigation.
- `builder_last_compaction_attempted_at_utc`, `builder_last_compaction_result`, and `builder_last_compaction_summary` capture the latest step-boundary compaction attempt or truthful fallback result such as `unsupported`, `auto`, or `native_context_management`.
- `builder_replacement_lineage` records prior Builder identities, replacement reasons, and any parent-child handoff needed when recovery forces Builder replacement.
- If an older Builder is no longer needed, preserve lineage and durable evidence, then close it or mark it inactive so one active Builder remains per slot.
- Persist the approved selection for multi-file or partial runs as `selected_steps` (qualified IDs). Preserve the active path and ID for serial execution. On resume honor the recorded scope, including legacy single-file runs.
- Parallel runs add `builders[]`, `wave_id`, `wave_step_ids`, and `wave_merge_queue` per §12; the scalar `builder_*` fields remain canonical for serial runs.

## 4) Session settings and Builder override

Read `master_model` and `master_thinking` only from the active session. Never infer them from docs, memory, prior runs or `run.json`. Record unavailable fields as `unknown`, explain the visibility gap and proceed without asking for replacements.

`builder_model` and `builder_thinking` inherit independently, including unknowns. A run-local `Builder override` may replace either or both. Resolve it through the ladder before proposing fallback. At kickoff show current and effective settings, source and any unsupported request. If no transport can honor it, explicitly propose inheritance for approval.

### Builder transport ladder

Consider only transports supporting the proposed execution mode, isolation and permissions. If none fit, propose serial work or report the blocker. Resolve settings on eligible transports, lowest rung first.

```text
rung 0  native_subagent     inherit or native subagent override (default)
rung 1  agent_config        run-scoped exact-model agent definition
                            (.codex/agents/*.toml | claude --agents JSON | .claude/agents/)
rung 2  exec_same_runtime   same-runtime CLI exec Builder
                            (codex exec + codex exec resume | claude -p --resume)
rung 3  exec_cross_runtime  cross-runtime CLI exec Builder
                            (one runtime's Master Chef driving the other runtime's exec CLI)
```

- Escalate to the next rung only when the current rung cannot express the requested `builder_model` / `builder_thinking` on the active runtime surface.
- Resolve and disclose `builder_transport` at kickoff. There is no silent mid-run transport switching.
- Exec rungs require a kickoff-declared permission profile per §7, recorded as `builder_permission_profile`.

Cross-runtime preflight (rung 3 only, before kickoff) requires the target CLI on `PATH`, installed internal `cdd-*` skills in its runtime home and a valid target model. A failed preflight blocks that choice. Disclose the failure and propose the highest passing rung or inherited settings at kickoff.

### Step budget

Request and record a positive integer or `until_blocked_or_complete` before implementation. Recommend the distinct unfinished parent count as the numeric default and maximum. The open-ended option removes only the numeric cap. Report completed work awaiting human UAT separately. A task, Builder or retry never consumes an extra step. If no work remains, report it without launching Builders.

## 5) Routing model

- Master Chef runs `cdd-init-project`, `cdd-plan`, `cdd-audit` and `cdd-maintain` directly when needed. Use `cdd-maintain` for doc drift, cleanup, INDEX, refactor review, archives or local runtime upkeep. Route approved audit and external-review findings through `cdd-plan` before delegation.
- Delegate `cdd-implement` for one approved step or §12 task subset. Direct non-TODO work needs explicit opt-in.
- Keep a coherent step intact. Repair missing execution detail in place. Consider §12 for separable tasks. Split only at a required gate or when evidence shows cheaper recovery after accounting for extra setup, integration, checks and QA. Size, `points:`, file, subsystem or test counts alone never justify splitting.
- Preserve dependencies and ownership. Recompute the unfinished count after an actual split without expanding an approved budget. Use §9 for work already started.

## 6) Managed worktree lifecycle

1. When starting fresh from `main`, `master`, `trunk` or another long-lived branch, suggest a descriptive worktree branch. Record `source_branch_decision` as `accepted`, `declined` or `not_applicable`. Use the approved `worktree_branch` or a fresh `master-chef/<run-id>`.
2. After approval, create the worktree from source HEAD at `.cdd-runtime/worktrees/<run-id>/` unless the adapter documents another location. Do not switch the source checkout onto the active worktree branch. Record both paths and initialize state in the managed worktree.
3. Continue `in_session` only if the runtime can safely root the control loop and Builders there. Otherwise record `relaunch_required` and stop with exact relaunch instructions before implementation.
4. Inspect the active worktree's manifests, runbooks and validation entrypoints. Bootstrap there per `RUNBOOK.md` §4. Record commands, `worktree_env_status`, `worktree_env_prepared_at_utc` and `worktree_env_bootstrap_summary`. Require `env_ready` before Builder or `hard_gate` work. On a hard limit report it and stop without falling back to the source checkout.

## 7) Kickoff and Builder lifecycle

<!-- canonical: Builder lifecycle policy (cadence, boot timeout, suspect classification, replacement) -->

Present one kickoff approval covering:

- selected work, next action, recommended default/max and approved run step budget
- current session model and thinking, effective Builder settings, effective Builder transport rung and any kickoff-declared permission profile for exec
- whether to spawn Builder now, serial execution or explicit §12 modes, any `max_parallel` ceiling and the per-step commit and push target
- fresh branch suggestion if applicable, worktree setup and environment bootstrap, runtime initialization under `.cdd-runtime/master-chef/` and lease creation

End human decisions with repo-local `NEXT` or `**Options**`. Ask the question, say a selector suffices and list lettered choices last, including in native UIs. Nest variants as `A1.`, `A2.`, `B1.`. Example counts are illustrative. Selection is approval.

- `A. approve kickoff and start the autonomous run now`
- `B. approve kickoff but do not spawn Builder yet`
- `C. revise the next action, Builder settings, or step budget before kickoff`

Master Chef owns continuation, handoffs, repairs, splits and reporting within approval. Apply this lifecycle independently to each slot:

- Reinspect state after each pass, QA rejection or repair. Reuse the same usable Builder for the next assignment. Before a new step attempt compaction only via a supported command or API. Otherwise rely on automatic or native context management.
- Replacement is recovery-only. Investigate a clear stop signal before replacing for failure, closure, deadlock, unusable drift or inability to proceed safely after status or compaction checks. Preserve `builder_replacement_lineage` and evidence before closing or deactivating an obsolete session.
- Immediately after a successful Builder spawn request, record `builder_session_key`, set `builder_phase: booting`, and write `builder_spawn_requested_at_utc`.
- A handle proves spawn only. Require an early readiness signal per Monitoring below. Prefer an ACK. In parallel use the slot's own path, qualified step and task scope in prompts and readiness records. Reject evidence from another slot.
- Preferred boot prompt from Master Chef to Builder:

  ```text
  Hi. You are Builder <builder_session_key> for run <run_id>, assignment <step and task scope>, worktree <assigned path>. Reply now with READY confirming path, assignment and tool/MCP access, or BLOCKED: <reason>.
  ```

- For exec transports, append one line to that boot prompt naming `builder_transport` and the active `builder_permission_profile` so Builder can classify permission denials in its `BLOCKED` records instead of misreading them as environment failures.
- When the first readiness signal arrives, set `builder_phase: running`, write `builder_ready_at_utc`, and refresh `last_builder_direct_signal_at_utc`.
- Minimal `BUILDER_READY` JSONL record:

  ```json
  {"ts":"<utc>","actor":"builder","event":"BUILDER_READY","run_id":"<run-id>","step":"<step>","status":"ready","summary":"Builder is ready to work.","evidence":{"builder_session_key":"<builder-session-key>","active_worktree_path":"<worktree-path>","active_step":"<step>","tool_access":"ready|blocked|unknown","mcp_access":"ready|blocked|unknown"}}
  ```

Both Master Chef and Builder must append durable evidence for Builder spawn, Builder readiness, step start, validation, blockers, completion, and reporting.

### Monitoring

Use direct runtime status, final messages and progress replies first. Disclose unavailable live reasoning or partial output. During silence report `running` or `unknown`. Missing diffs, empty logs, wait timeouts, no completed agent or unanswered probes alone prove neither readiness nor failure.

While waiting, check each Builder at least every 5 minutes, sooner when useful.

- Booting: require runtime child-start evidence, a coherent readiness ACK or a Builder-authored `BUILDER_READY` in `builder.jsonl`. Exec requires the Builder-authored record. If still booting 10 minutes after `builder_spawn_requested_at_utc` without readiness, send a final explicit boot probe before classifying a startup failure.
- Running: after 20 minutes without direct proof of life set `builder_suspect_since_utc`, log evidence and probe explicitly. Any coherent reply, even partial discovery, proves life. Reset suspicion and `builder_missed_probe_count`. Classify progress, drift or blocker.
- Record non-response in `builder_last_probe_result`, `builder_missed_probe_count` and `builder_suspect_since_utc`. Record transport errors as `builder_last_probe_result: unknown`. Keep waiting even during a network outage or apparent live deadlock until a clear stop signal or human intervention.
- A **clear stop signal** requires runtime closure, process exit or equivalent terminal status, a Builder `BLOCKED` or failure record in `.cdd-runtime/master-chef/builder.jsonl`, or QA-confirmed unusable drift. Silence never authorizes replacement.

### Exec-transport Builder mapping

When `builder_transport` is `exec_same_runtime` or `exec_cross_runtime`, the shared lifecycle maps onto the child CLI process:

- `builder_session_key` carries the exec CLI session id, and persistent continuation uses the CLI's resume surface with that id for each new delegated step.
- Spawn evidence is process start plus a captured session id. Readiness proof is the Builder-authored `BUILDER_READY` record in `.cdd-runtime/master-chef/builder.jsonl`.
- Proof of life is process liveness plus growth of the child's output stream or JSONL evidence. Probes are process-level (process check, output tail) rather than an addressable agent turn.
- Process exit is the runtime-reported terminal status in the clear-stop-signal set: a zero exit with a final message is completion evidence; a non-zero exit is failure evidence.
- Exec Builders cannot surface approval prompts or clarifying questions mid-run. An action denied by the declared permission profile is a blocker: Builder emits a `BLOCKED` JSONL record naming the denied surface, which routes into the Builder-stop investigation.
- The permission profile is declared in the kickoff approval and recorded in `builder_permission_profile`: allowed worktree write scope, named build and test command families, and network policy for that run.
- Unlimited running time is preserved: monitoring stays evidence-based per this section, and wall-clock running silence is never a stop signal for an exec Builder either.

### Builder-stop investigation

Route normal completion through §12 integration when parallel, then §8. On a clear stop without normal completion, investigate before replacement, `BUILDER_RESTARTED` or `STEP_BLOCKED`. Read the assigned Builder's `builder.jsonl` tail, last touched files, last error trace or runtime failure, and active TODO contract.

Append `BUILDER_STOPPED` to `master-chef.jsonl` with evidence summary, routing and classification (`pending` while investigating). Record `builder_stop_reason`, `builder_stop_classification` and `builder_stop_evidence_summary` in `run.json`. Finalize exactly one classification below. Emit `BUILDER_INVESTIGATION_ESCALATED` for replacement or blocked-step routing, otherwise `BUILDER_INVESTIGATION_RESOLVED`.

- `missing_requirements` — repair missing context in the main session using `cdd-plan` rules, then resume.
- `solvable_blocker` — fix environment, network, tool or transient runtime issues. Resume the usable Builder or use one recovery replacement.
- `route_drift` — return concrete corrections to the same Builder.
- `unrecoverable` — closure without usable evidence, deadlock or repeated failed recovery. Replace or escalate to `STEP_BLOCKED` per §9.

## 8) Validation, QA, and UAT

`hard_gate` covers tests, lint, type checks, migrations, pushability and required repo checks. `soft_signal` covers exploratory searches and nonblocking heuristics. For unstaged files use `rg --files` or `git ls-files --cached --others --exclude-standard`.

### Evidence reuse

- Builders cover declared checks and directly affected tests for their assignment. Apply `cdd-implement` verification rules. Cite command, scope and relevant inputs. Reuse passing evidence across commits only while inputs remain equivalent. Recheck failures after repair, uncertain inputs and changed interactions.
- Require `env_ready` in each worktree used for a hard gate. A slot pass covers only unchanged integration inputs. Enforce mandatory checks at their required boundaries. Reserve other broad checks for integration or final verification. Cover outstanding required checks on the combined result before declaring success or a budget stop.

### Step closeout

In the run worktree, once per fully integrated parent:

1. Verify scope, checks and failure paths. On QA rejection apply §9, return concrete findings to the same usable Builder or fix directly. Replace only under §7. Recheck affected behavior and repeat QA.
2. Run and record agent-verifiable UAT. Carry human judgments forward unless required for acceptance, in which case pause before writeback. Then update only this step's checklist, optionally assigning writeback to the serial Builder. Verify the update and recheck affected gates.
3. Commit only this step and its writeback, then push. Record both results. Reconcile HEAD, upstream and events before retrying interrupted operations. On gate or commit failure undo only this step's uncommitted completion marks and preserve the implementation. A pending push holds the pass and dependents. Resolve it before another publication.
4. After confirmed push, record `STEP_PASS` with commit, evidence and decisions and increment `steps_completed_this_run` exactly once. Reconcile by qualified step and commit on resume.
5. At the approved numeric budget emit `RUN_STOPPED`. Otherwise release eligible dependents and continue automatically within the selection. Emit `RUN_COMPLETE` only when all selected implementation has passed and required gates are satisfied. If only blocked work remains, report the blocker under §9.

## 9) Reporting and recovery

Report events:

- `START`
- `BUILDER_SPAWNED`
- `BUILDER_READY`
- `BUILDER_STOPPED` — clear stop signal landed (§7); carries stop reason, classification (or `pending`), and evidence summary
- `BUILDER_INVESTIGATION_RESOLVED` — investigation routed to in-place repair, direct Master Chef fix, or same-Builder route-drift correction (no escalation)
- `BUILDER_INVESTIGATION_ESCALATED` — investigation routed to replacement or `STEP_BLOCKED`
- `BUILDER_RESTARTED`
- `STEP_PASS`
- `STEP_BLOCKED`
- `BLOCKER_CLEARED`
- `RUN_STOPPED`
- `DEADLOCK_STOPPED`
- `RUN_COMPLETE`

### Recovery

Review each non-passing attempt in Master Chef. Investigate Builder stops under §7 first. Hold the affected work and dependents. Pause the run for shared blockers or unsafe isolation. Inspect completed work, failed checks, remaining scope, Builder usability after status or compaction checks and recovery cost. Choose one:

- `continue_same_step` — progress and acceptance scope still hold. Reuse the active Builder or one justified recovery replacement.
- `repair_in_place` — clarify contract, order or proof in the TODO without changing scope.
- `split_remainder_into_child_steps` — apply §5 only to unfinished work. Repeated retries count only if low progress, costly recovery or repeated hard gates show a split is cheaper. Record completed work, the exact remainder, cost rationale, child IDs and order, why the first child is ready and which invariants, checks and UAT carry forward. Update dependencies and the selection within approval. Release the old reservation before reserving children under §12.
- `hard_stop` — report the exact technical or physical limit and decisions made. Stop promptly on repeated replacements without progress.

Report actual blocks as `STEP_BLOCKED` or `DEADLOCK_STOPPED`. Never retry unchanged blocked work. Clean only necessary stale build/runtime artifacts, preserving unrelated work and cleanup permissions. On safe repair emit `BLOCKER_CLEARED` with original ID, replacement IDs, remaining budget and next action. Continue autonomously in the same run without charging a pass, reusing the Builder where safe.

### Terminal report

Report completed work and qualified IDs with checklist status, checks (new or reused), pending human UAT, commits, pushes, restarts, repairs or splits, decisions and remaining work or exact stop reason. Include unresolved session fields and effective Builder settings (known or `unknown`), source and worktree branches, active path, branch decision and environment status. Compare points with observed duration, validation waits, retries and token use when available. Never invent figures.

- `RUN_COMPLETE` — optionally audit completed scope. Plan approved findings before further delegation. Otherwise plan only if follow-up needs decomposition.
- Budget `RUN_STOPPED` — name the next runnable target or state that none remains. Offer audit of completed work or planning of remaining work as useful.
- For either, recommend push only for ahead or unpublished branches and PR creation only when published and pending. Suggest approved cleanup only for an existing worktree with no immediate continuation. Return to the source or parent once the worktree is no longer active.
- Hard `STEP_BLOCKED` or `DEADLOCK_STOPPED` — lead with blocker and stop reason. Offer replanning when a safer split could help. Suggest audit only for a quality issue. Defer cleanup.

## 10) Context compaction

Manage Master Chef context explicitly during long runs:

- keep persistent Builder continuation and Master Chef context compaction as separate control-loop behaviors
- at the beginning of each new delegated step, attempt Builder compaction when the runtime supports it; otherwise keep the same Builder and rely on runtime auto-compaction or native context management
- before Master Chef compaction, write `run.json`, `run.lock.json`, JSONL evidence, and `.cdd-runtime/master-chef/context-summary.md`
- compact only at safe workflow boundaries, such as after kickoff state is durable, after Builder handoff, after `STEP_PASS`, after `STEP_BLOCKED` or `DEADLOCK_STOPPED`, after Master-Chef-direct planning or refactor work, or before a known large QA or planning phase once a checkpoint is written
- do not compact while QA, commit, push, blocker strategy, or next-action decisions exist only in the live transcript
- after compaction, resume from runtime files, `context-summary.md`, active TODO, and git state before continuing

## 11) Runtime adapter obligations

Runtime adapters must define:

- how Master Chef and Builder sessions are created, installed skills located and invoked, and current settings observed or reported as `unknown`
- how Builder settings inherit or override, including unsupported requests, configuration, model and effort flags, permission flags and actual monitoring visibility
- whether subagent delegation is explicit, automatic, or unavailable
- nested delegation limits
- how tools and MCP access are inherited or restricted
- how child working directories are selected
- how each Builder transport-ladder rung is realized, and how exec-transport children are spawned, resumed, probed, evidenced, and closed
- how worktree creation and hand-off are realized or limited
- how the active worktree environment is bootstrapped, evidenced, and blocked when repo-native setup cannot finish
- whether they continue in the managed worktree in-session or stop with relaunch instructions
- how the reporting surface maps onto the runtime
- any runtime-specific stop conditions or safety restrictions that are stricter than the shared contract
- for parallel-capable runtimes, how slots are spawned, probed, and closed per §12

## 12) Parallel execution (opt-in)

Serial is the default. One control loop in Master Chef authorizes assignments under the kickoff selection, enabled modes and permissions. Builders never spawn other Builders. Unannotated TODO files always run serial.

### Dispatch

- At preflight and dispatch require satisfied `deps:`, no direct or transitive ordering between candidates and disjoint declared `touches:`. Exclude coordinator-only checklist and journal updates. Expand globs including brace groups and compare actual files, potential new paths, named boundaries and shared resources with active and queued work. Grep the repo to verify ownership. Treat missing or uncertain ownership as a serial barrier. Never infer parallel eligibility from different filenames alone.
- Choose useful concurrency from ready assignments, available runtime slots, machine resources, validation contention and any approved `max_parallel`. Respect the strictest limit. Start serially when capacity is unknown, expand only on evidence, and reduce new dispatches under pressure. Prefer serial when setup and integration would erase the gain.
- Reserve one remaining `run_step_budget` unit per distinct in-flight parent, including results awaiting integration. For numeric budgets, passed plus reserved must never exceed approval. Shared tasks and retries keep their parent's reservation until §8 pass or explicit abandonment.
- Use one persistent Builder per slot with §4 transport and §7 monitoring. Resume by recorded session ID. Give each slot its own `.cdd-runtime/worktrees/<run-id>-b<slot>/` branch-backed worktree. Record the base (integrated HEAD for independent steps) and bootstrap each slot. Reuse a slot only after preserving its result and safely aligning its checkout to the next base.

### Scheduling modes

- **Waves** — group independent steps. At the wave barrier wait for all slots to finish or reach a §7 clear stop before merging. No mid-wave QA. Successful independent steps may integrate despite a stopped sibling.
- **Independent workstreams** — maintain a ready set across the approved files. Queue completed steps immediately. After a pass, dispatch newly ready work without waiting for unrelated Builders. Honor explicit wave boundaries where specified.
- **Within one step** — assign independent tasks with explicit disjoint task-level `touches:` inside the parent's scope. Reserve the entire parent scope against other steps. Finish shared prerequisites once. Give each task a separate slot with the same parent base, including any uncommitted prerequisites. Keep shared integration with one owner. Join all parts before parent QA. One parent gets one checklist, UAT, commit, push and pass regardless of slot count.

### Integration and recovery

- Inspect actual writes against ownership and current HEAD. Use a serial merge queue. For waves, merge one slot branch at a time into the run worktree in ascending step-id order, breaking ties by path. For independent workstreams, take results in completion order. Transfer each reviewed diff against its recorded base, including new files. A branch merge alone omits uncommitted edits. Apply shared prerequisites once, without intermediate commits. Assemble siblings together.
- Evaluate affected `hard_gate` checks and interactions after each merge, deferring checks that need siblings until assembled. Apply §8 once per parent. Master Chef checks off the selected step at merge time only after QA and required UAT. Builders leave shared TODOs and journals to Master Chef.
- A textual merge conflict is an integration failure. Identify the assignment whose integration conflicted, exceeded ownership or broke a passing gate. Isolate that result, preserve evidence and independent work, and restore the clean integration base without losing unrelated edits. Re-delegate the affected work serially against current HEAD. Require a serial pass before any wave retry. Investigate stops under §7. Hold affected dependents. Never publish an incomplete parent.
- Persist `builders[]` with per-slot §3 Builder fields, `slot_worktree_path`, base, qualified `active_step`, task scope and progress. Keep `wave_id`, `wave_step_ids` and `wave_merge_queue` for wave identity, parent membership and pending integration. Record mode, optional ceiling and reservations in run state. Reconcile results, queue, reservations and §8 passes before resuming. Group reports by wave or workstream and identify each parent even when passes arrive out of TODO order.
