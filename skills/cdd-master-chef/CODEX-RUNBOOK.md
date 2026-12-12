# Codex Adapter Runbook

Use `CODEX-ADAPTER.md` for runtime mechanics and `RUNBOOK.md` for shared worktree, lease and checkpoint procedures.

## 1) Session shape

Run Master Chef in the main Codex session. Set `-m <model>`, reasoning effort where supported, `-C <repo-or-worktree>` and `-a on-request` when Builder or QA may need new approvals.

## 2) Builder selection

Delegate explicitly. Use `worker` for implementation and `explorer` for read-heavy mapping. Prefer named `.codex/agents/*.toml` agents for stable roles or QA and docs work needing narrower tool, MCP, sandbox or model settings. Follow `CONTRACT.md` §12 for parallel slots. Builders never delegate.

## 3) Session settings and Builder override

Report observed model and thinking, leaving unavailable fields `unknown`. Resolve requested overrides via `CONTRACT.md` §4 and the adapter's transport commands. Disclose any fallback before approval.

## 4) Kickoff approval and run budget

Use the single approval in `CONTRACT.md` §7, including scope, step budget and Builder start. Master Chef handles approved launches. Reserve manual handoff for a runtime that cannot continue in the managed worktree.

## 5) Approval and sidecar policy

Keep approval-heavy work interactive. Restrict detached helpers to self-contained discovery, mapping and docs checks with sufficient permissions. Return denied work to Master Chef for an authorized interactive retry or direct handling.

## 6) Worktree hand-off

Follow `RUNBOOK.md` §§1–4. Verify the app or CLI can root each participant in its assigned worktree. Otherwise provide exact relaunch instructions using `codex -C <active_worktree_path>`, preserving the approved start and budget. Require `env_ready` before Builder or hard gates.

## 7) Builder monitoring

Use `CONTRACT.md` §7. Probe the same named agent for explicit status. Native signals include final messages, failures and closure. An empty `wait`, missing diff or quiet log is inconclusive. Use automatic or native context management unless a supported manual operation exists. Preserve evidence and lineage before closing obsolete sessions.

## 8) Blocked paths

After any non-passing attempt, apply `CONTRACT.md` §9 in Master Chef. Investigate actual stops under §7 first. Keep autonomous recovery, split evidence, budget accounting and terminal reports with the coordinator.
