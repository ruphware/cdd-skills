# Claude Code Adapter Runbook

Use `CLAUDE-ADAPTER.md` for runtime mechanics and `RUNBOOK.md` for shared worktree, lease and checkpoint procedures.

## 1) Session shape

Run Master Chef in the main Claude session. Set `--model <model>` and `--effort <effort>`. Use `--agent <name>` or `--agents <json>` for a specific agent definition. Reserve `--worktree [name]` for startup or relaunch.

## 2) Builder selection

Explicitly name the Builder via a project `.claude/agents/` definition, `@` or CLI selection. Use `Explore` or a read-only agent for mapping, `Plan` only for advisory work and narrow custom agents for QA or docs requiring specific tools or models. Subagents have separate contexts and cannot delegate. Master Chef owns every handoff. Follow `CONTRACT.md` §12 for parallel slots.

## 3) Session settings and Builder override

Report observed model and thinking, leaving unavailable fields `unknown`. Resolve requested overrides via `CONTRACT.md` §4 and the adapter's transport commands. Disclose any fallback before approval.

## 4) Kickoff approval and run budget

Use the single approval in `CONTRACT.md` §7, including scope, step budget and Builder start. Master Chef handles approved launches. Reserve manual handoff for a runtime that cannot continue in the managed worktree.

## 5) Foreground and background policy

Keep work needing new permissions, clarification or multi-phase context in the foreground. Background agents auto-deny requests beyond their pre-approved tools. Use them only for self-contained work. Return denials or unresolved questions to Master Chef for an authorized foreground retry or direct handling.

## 6) Tool and MCP policy

Omitting `tools` inherits main-session tools. Foreground agents can use inherited tools or explicitly scoped MCP servers when configured. Keep critical MCP dependencies out of background work.

## 7) Worktree hand-off

Follow `RUNBOOK.md` §§1–4. Verify the current session can root each participant in its assigned worktree. Otherwise provide exact relaunch instructions, preserving the approved start and budget. Require `env_ready` before Builder or hard gates.

## 8) Builder monitoring

Use `CONTRACT.md` §7. Probe the active agent through the same `--agent`, `@` or configured surface. Native signals include final messages, failures and closure. Missing diffs and quiet logs are inconclusive. Use `/compact` only when available for that context. Otherwise retain the Builder under automatic or native context management. Preserve evidence and lineage before closing obsolete sessions.

## 9) Blocked paths

After any non-passing attempt, apply `CONTRACT.md` §9 in Master Chef. Investigate actual stops under §7 first. Keep autonomous recovery, split evidence, budget accounting and terminal reports with the coordinator.
