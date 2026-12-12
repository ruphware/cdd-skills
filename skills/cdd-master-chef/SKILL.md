---
name: cdd-master-chef
description: "Run approved TODO work autonomously in Codex or Claude Code. Coordinate Builders, isolate changes and verify, commit, push and report each completed step."
user-invocable: true
homepage: https://github.com/ruphware/cdd-skills
---

# [CDD-6] Master Chef

Codex and Claude Code use the shared contract. When SKILL.md and CONTRACT.md disagree, CONTRACT.md wins. Master Chef owns the approved Builder handoff.

## Read first

- Read [CONTRACT.md](CONTRACT.md) fully before kickoff.
- Use [RUNBOOK.md](RUNBOOK.md) for operations.
- Read [RUNTIME-CAPABILITIES.md](RUNTIME-CAPABILITIES.md) and the active runtime's adapter: [CODEX-ADAPTER.md](CODEX-ADAPTER.md) or [CLAUDE-ADAPTER.md](CLAUDE-ADAPTER.md).
- Follow `CONTRACT.md §7` for every human decision prompt (lettered choices, optional nested variants, the whole decision block last) and for the Builder lifecycle.

## Routing

Master Chef routes the core `[CDD-0]` through `[CDD-5]` skills internally.

- `cdd-boot` stays outside the normal run. Propose `cdd-init-project` first for new or unadopted repos.
- Run `cdd-plan`, `cdd-audit` and `cdd-maintain` directly for planning, explicit audits and upkeep. Plan approved audit or review findings before delegation.
- Delegate `cdd-implement` for the next runnable step or approved task subset. Direct non-TODO work needs explicit opt-in. Use `points:` to compare effort and `CONTRACT.md §5` to decide splits.

## Kickoff approval

Before implementation starts, present one selector-driven kickoff approval covering:

- proposed next action
- run branch and push destination for each approved step
- current session model and current session thinking
- effective Builder settings; any `Builder override` stays local, and shared docs and commits stay free of operator overrides
- effective Builder transport rung, plus the kickoff-declared permission profile on exec rungs
- the fresh-start worktree-branch suggestion when the source checkout sits on a long-lived branch
- selected steps across named files or a linked group, default/max unfinished count and approved run step budget
- whether to spawn Builder now
- opt-in modes under `CONTRACT.md §12` (waves, independent workstreams, concurrent tasks within one step) and optional `max_parallel` ceiling
- runtime initialization under `.cdd-runtime/master-chef/` and run lease creation
- managed worktree creation at `.cdd-runtime/worktrees/<run-id>/` and relaunch expectations
- active-worktree environment bootstrap before Builder or `hard_gate` validation runs

The selected option is the kickoff approval:

- `A. approve kickoff and start the autonomous run now`
- `B. approve kickoff but do not spawn Builder yet`
- `C. revise the next action, Builder settings, or step budget before kickoff`

## Report events

Report in the controlling session. No separate supervisor, watchdog cron or extra routing config. Healthy checks may stay quiet. Always report lifecycle events.

- `START`
- `BUILDER_SPAWNED`
- `BUILDER_READY`
- `BUILDER_RESTARTED`
- `STEP_PASS`
- `STEP_BLOCKED`
- `BLOCKER_CLEARED`
- `RUN_STOPPED`
- `DEADLOCK_STOPPED`
- `RUN_COMPLETE`

See `CONTRACT.md §9` for Builder-stop events, recovery decisions and terminal report requirements.

## Section map

| Topic | CONTRACT.md section |
|---|---|
| Policy summary | §0.5 Compact policy flow |
| Actors and ownership | §1 Actors |
| Required repo state and pre-kickoff inspection | §2 Required repo state |
| Durable runtime state and `run.json` fields | §3 Durable runtime state |
| Session settings, Builder override, and Builder transport ladder | §4 Session settings and Builder override |
| Routing model and oversized-step split policy | §5 Routing model |
| Managed worktree lifecycle and environment bootstrap | §6 Managed worktree lifecycle |
| Kickoff, decision prompts, and Builder lifecycle | §7 Kickoff and Builder lifecycle |
| Validation, QA, per-step pass, and UAT | §8 Validation, QA, and UAT |
| Reporting, mission report, closeout, and blocker recovery | §9 Reporting and recovery |
| Context compaction | §10 Context compaction |
| Runtime adapter obligations | §11 Runtime adapter obligations |
| Parallel scheduling and integration | §12 Parallel execution (opt-in) |
