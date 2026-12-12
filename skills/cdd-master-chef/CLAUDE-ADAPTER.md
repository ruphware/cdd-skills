# Claude Code Adapter Contract

This file defines how the shared `cdd-master-chef` contract maps onto Claude Code.

Use this adapter when the controlling runtime is Claude Code and Master Chef wants Builder delegation through Claude subagents.

This is one of the shipped subagent-backed adapters in `cdd-master-chef`.

## Runtime mechanics only

Use `CONTRACT.md` for policy and `CLAUDE-RUNBOOK.md` for launch and handoff.

## 1) Delegation model

Choose the implementation Builder explicitly by name, `@` or configured agent. Reserve automatic delegation for low-risk support. Use `Explore` or a custom explorer for mapping, `Plan` or a narrow planning agent for advisory work and custom QA or docs agents for stricter tools, model or MCP scope.

## 2) Agent surfaces

- `--agents <json>` — temporary session definitions and trials.
- `.claude/agents/` — versioned project roles with stable names, descriptions, tools and models.
- `~/.claude/agents/` or enabled plugin `agents/` directories — personal or plugin roles.
- `--agent <name>` runs the whole session as that agent. Use `agents` or `/agents` to inspect or manage agents.

## 3) Foreground vs background policy

Foreground agents block the main conversation and can forward permissions and questions. Use foreground work for new approvals, clarification, multi-phase context, MCP dependencies and interactive recovery.

Limit background work to self-contained, read-heavy support safe to fail. Collect permissions before launch. New permissions are auto-denied and clarification calls fail while work continues. Return unresolved work to Master Chef.

## 4) Non-nesting and tool inheritance

- Subagents cannot spawn subagents. Master Chef owns each handoff. Omitted `tools` inherits main-session tools. Configured agents can narrow MCP access.
- Follow `CONTRACT.md` §7 per slot. A handle proves spawn only. Request an early ACK with worktree, step and tool/MCP availability. Probe the same agent in its owning foreground session. Native evidence includes explicit replies, completion, failure and closure. Do not claim live reasoning or streaming partial output.
- Reuse coherent sessions across steps despite separate contexts. Use `/compact` only if supported for that context. Otherwise rely on automatic or native management. No reliable parent-visible exact context meter. Preserve evidence and lineage before ending the foreground turn or closing an obsolete session from the parent.

## 5) Session settings and Builder override

Inherit the active session by default. Check model and thinking separately. An explicit agent `model` alone cannot establish that the requested effort landed. Verify any relaunch or override through the effective transport. Disclose unsupported settings and fallback before approval.

### Transport-ladder mechanics

Shared ladder policy lives in `CONTRACT.md` §4; this section records only the Claude mechanics for each rung. Verified against the local `claude --help` surface (claude 2.1.216, checked 2026-07-21).

- Rung 1 `agent_config`: define a run-scoped Builder agent with an explicit `model` via session-scoped `--agents <json>` or a project `.claude/agents/` definition. `--agents` needs no repo file and is the preferred run-scoped override surface.
- Rung 2 `exec_same_runtime`: spawn with `claude -p --model <builder_model> --effort <builder_thinking> --session-id <uuid> <boot prompt>` from the active worktree; continue the same Builder with `claude -p --resume <session-id> <next prompt>` (avoid ambiguous `-c/--continue` across slots). Record the session id as `builder_session_key`.
- Permission profile: map the kickoff-declared profile onto `--permission-mode <mode>` (`acceptEdits`, `auto`, `bypassPermissions`, `manual`), `--add-dir`, and `--settings`. `--dangerously-skip-permissions` or `bypassPermissions` is acceptable only when the kickoff profile explicitly declared it.
- Direct evidence surfaces: `--print` with `--output-format stream-json` yields a parent-readable event stream; probes are process-level plus output tail per `CONTRACT.md` §7.
- Rung 3 `exec_cross_runtime`: the same spawn and resume mechanics driven from a non-Claude Master Chef, gated by the `CONTRACT.md` §4 cross-runtime preflight.
- Parallel slots (`CONTRACT.md` §12): concurrent slots use exec-transport children (`claude -p`) rooted at their slot worktrees; interactive foreground subagents stay serial, and background subagents qualify only for pre-approved slot work. Probe and close per slot.

## 6) Worktree handling

`--worktree [name]` and optional `--tmux` support startup and relaunch. Follow `CONTRACT.md` §6. Set `worktree_continue_mode` to `in_session` only when both Master Chef and Builder can demonstrably use the assigned roots. Otherwise relaunch into the managed worktree with the approved Builder start and budget.

## 7) Unsupported or blocked patterns

- Do not claim that Claude Builder delegation is recursively nestable.
- Do not rely on background subagents to recover fresh approvals or clarifying questions.
- Do not rely on background Builder work for MCP-dependent tasks.
- Do not silently downgrade `builder_thinking` when the current Claude surface can only satisfy it through parent-session inheritance or relaunch.
- Do not claim parent-visible exact subagent context fullness percentages, even when Claude supports long-lived sessions or manual `/compact`.

## 8) Source notes

This adapter is grounded in:

- current Claude Code subagent documentation
- the current local `claude --help` CLI surface for agent, worktree, and effort flags
- the same local surface's exec-transport flags (`-p/--print`, `--resume`, `--session-id`, `--model`, `--effort`, `--permission-mode`, `--output-format`) — claude 2.1.216, checked 2026-07-21
