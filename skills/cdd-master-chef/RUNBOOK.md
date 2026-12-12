# Master Chef Shared Runbook

Use `CONTRACT.md` for policy and the active adapter for runtime mechanics. Apply `CONTRACT.md` §7 to all decisions and Builder lifecycle events, §8 to each integrated result, §9 to recovery and reporting, §12 to approved parallel work.

## 0) Session settings

Observe current model and thinking. Report unavailable values as `unknown` and proceed. Resolve any Builder override through `CONTRACT.md` §4 before proposing a fallback. Show effective settings, transport and exec permission profile at kickoff. Keep overrides local.

## 1) Managed worktree policy

1. Check for an existing run. On resume use §3 below. For fresh work inspect the source path, branch, `HEAD`, upstream and `git status --short`. If dirty, stop before provisioning and ask for stash, commit or discard. Never assume dirty-state transfer.
2. Resolve selection, prerequisites and ownership under `CONTRACT.md` §2. Apply §5 before splitting. Recommend the unfinished parent count as the numeric budget. Include modes, any ceiling, budget and Builder start in one kickoff.
3. For fresh runs from a long-lived branch suggest a descriptive worktree branch. Otherwise use a separate approved name or `master-chef/<run-id>`. Keep the source branch checked out. Never assign one branch to two worktrees.
4. After approval, from the source checkout run `git worktree add <path> -b <branch> HEAD`. Use `<source-repo>/.cdd-runtime/worktrees/<run-id>/` unless the adapter documents an external location.
5. Initialize runtime state and the lease inside the managed worktree. Record the branch decision, source and active paths and continuation mode. Apply §§3–4 before dispatch.

## 2) Runtime-state additions

### `run.json`

Use the complete field list in `CONTRACT.md` §3, including `selected_steps` for partial or multi-file runs and §12 state per slot. Keep existing fields on resume.

- `repo` is the active root. `source_repo` is the original checkout. Keep `source_branch` distinct from `worktree_branch`.
- `builder_phase` is `not_started`, `booting`, `running`, `blocked`, `completed`, `failed` or `closed`. Record spawn, readiness and latest direct signal times separately. Record probe time and outcome (`acknowledged`, `no_reply`, `failure`, `unsupported` or `unknown`). Suspicion and missed probes are evidence only.
- Record attempted compaction time, outcome or supported fallback, concise summary and replacement lineage. Keep `run_step_budget` and passed `steps_completed_this_run` distinct from in-flight reservations.

### `run.lock.json`

Retain existing lease fields plus `source_repo`, `active_worktree_path`, `worktree_branch`, `worktree_continue_mode`, `builder_phase` and `run_step_budget`.

### `context-summary.md`

Include:

- current session and effective Builder settings, inheritance or override and unknown fields
- source path, branch decision, worktree branch and path, continuation mode and pending or completed relaunch
- environment status, preparation time and bootstrap summary
- approved selection, budget, passed count and unfinished count used for the recommendation
- per active Builder, identity, last direct signal and probe, suspicion time and missed count, latest compaction attempt, result and replacement lineage

## 3) Continuation decision rule

- Prefer `worktree_continue_mode: in_session` when both coordinator and Builders can operate safely in their assigned worktrees.
- Otherwise set `relaunch_required` and stop before implementation with exact relaunch instructions. Include managed path, branch, command or session shape, unchanged source branch and the managed root for QA, TODO inspection, commits and pushes. Carry forward approved Builder start and budget.
- Resume from the lease, runtime files, TODO and Git evidence. Reconcile selection, pending integrations, reservations, commits, pushes and passes before dispatch. Reuse one Builder per slot under `CONTRACT.md` §7.
- Review failed attempts under `CONTRACT.md` §9. Scope recovery to the affected assignment. Report the terminal outcome and only applicable next actions.

## 4) Active worktree behavior

Keep inspection, setup, shared TODO updates, QA, UAT, commits and pushes in the active worktree. Runtime files live under its `.cdd-runtime/master-chef/`. Retain the source path for traceability and cleanup. Each parallel Builder inspects, edits and checks its own slot. Bootstrap each worktree independently.

1. Set `worktree_env_status` from `not_started` to `preparing`. Inspect manifests, runbooks and validation entrypoints there.
2. Run required dependency, build, install, credential and test preparation within permissions. Record exact commands or checks and a concise `worktree_env_bootstrap_summary`.
3. Set `worktree_env_prepared_at_utc` with each outcome. Use `env_ready` only when both the assignment and required checks can run, `partial` for incomplete preparation, `blocked` for a hard limit. Only `env_ready` permits Builder or `hard_gate` work.

## 5) Cleanup

Require explicit approval before removing branches, commits or worktrees. Remove stale managed worktrees or runtime artifacts only after completion, abandonment or supersession and with approval. Otherwise retain metadata identifying each active or stale worktree.
