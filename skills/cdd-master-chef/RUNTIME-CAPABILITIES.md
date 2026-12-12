# Master Chef Runtime Capabilities

Use the active adapter's documented or observed capabilities. A runtime may impose tighter limits than this matrix. Both shipped adapters use explicit Builder selection.

## Capability matrix

| Capability | Codex | Claude Code |
|---|---|---|
| Delegation | Explicit built-in or named agent | Named agent, `@` or `--agent`. Automatic delegation exists but cannot guarantee the chosen Builder. |
| Configuration | Project `.codex/agents/*.toml` or runtime tooling | `--agents`, `.claude/agents/`, user agents or plugin `agents/` |
| Exec and resume | `codex exec` and `codex exec resume` | `claude -p` and `claude -p --resume` |
| Nesting | Prefer `max_depth = 1`. The coordinator dispatches all slots. | Subagents cannot dispatch other subagents. |
| Tools and approvals | Inherited parent sandbox. Keep fresh approvals interactive. | Omitted `tools` inherits main tools. Background work needs pre-approved permissions and no critical MCP dependency. |
| Working directory | Select child root through the active adapter or `-C`. App and CLI handoffs differ. | Verify the actual root. `--add-dir` grants scope. `--worktree` is a startup or relaunch option. |
| Parallel Builders | Subagent threads or exec children within thread capacity | Exec children for concurrent slots. Interactive foreground subagents stay serial. |
| Manual Builder compaction | No parent-visible command documented by repo or inspected CLI help | Use `/compact` only if the active surface exposes it for the intended context. |
| Runtime guides | `CODEX-ADAPTER.md`, `CODEX-RUNBOOK.md`, `CODEX-TEST-HARNESS.md` | `CLAUDE-ADAPTER.md`, `CLAUDE-RUNBOOK.md`, `CLAUDE-TEST-HARNESS.md` |

## Runtime notes

- `CONTRACT.md` §4 governs inherited or unknown settings and transport rungs 0–3. Disclose effective transport and exec permission profile at kickoff.
- Follow §§5–6 for step viability and worktree setup. Prefer in-session continuation when each participant can use its assigned root. Otherwise preserve kickoff decisions across relaunch. Require `env_ready` before dispatch or hard gates.
- `CONTRACT.md` §7 governs readiness, monitoring, recovery and per-slot cleanup. Keep usable Builders with native or automatic context management when manual compaction is unavailable. Neither adapter provides a reliable parent-visible exact subagent context meter or live reasoning.
- `CONTRACT.md` §12 governs all parallel modes, ownership and capacity.

Claude CLI reference snapshot (2026-05-04, 2.1.126) exposed `--agent`, `--agents`, `--worktree`, `--tmux`, `--effort` and `--permission-mode auto`. See the adapter for later transport checks.
