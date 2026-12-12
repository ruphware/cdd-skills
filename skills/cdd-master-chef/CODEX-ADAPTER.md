# Codex Adapter Contract

This file defines how the shared `cdd-master-chef` contract maps onto Codex.

Use this adapter when the controlling runtime is Codex CLI, Codex app, or another Codex surface that exposes explicit subagent workflows.

This is one of the shipped subagent-backed adapters in `cdd-master-chef`.

## Runtime mechanics only

Use `CONTRACT.md` for policy and `CODEX-RUNBOOK.md` for launch and handoff.

## 1) Delegation model

Explicitly name Codex subagents. Master Chef dispatches and collects their results under `CONTRACT.md` §12. Never assume automatic delegation.

## 2) Built-in vs custom agents

Use built-ins when parent settings, sandbox and tool access suffice:

- `default` — general fallback
- `worker` — implementation and fixes
- `explorer` — read-only discovery, mapping and evidence

Use project `.codex/agents/*.toml` or personal `~/.codex/agents/*.toml` for specialized instructions, different model or reasoning, sandbox defaults or MCP wiring. Prefer versioned roles for reproducibility and narrow QA or docs roles for restricted access.

## 3) Runtime mechanics in live sessions

- Children inherit the parent sandbox policy. Interactive CLI approval requests can surface from inactive threads. Where a fresh approval cannot surface, the action fails back to the parent. Keep approval-heavy work interactive.
- Apply `CONTRACT.md` §7 to each slot. A handle proves spawn only. Request an early ACK with worktree, step and tool/MCP availability. Probe through the same named agent. Direct evidence includes explicit replies, completion, failure and closure. An empty `wait` means running or unknown. Do not claim live reasoning or streaming partial output for native agents.
- Reuse the child while its worktree and session remain coherent. The inspected CLI help documents no parent-controlled Builder compaction command or exact context meter. Use native or automatic context management unless a supported manual operation exists. Preserve evidence and lineage before closing obsolete sessions through runtime controls.

## 4) Session settings and Builder override

Built-ins inherit the active session unless a narrower configuration applies. Check each requested model or reasoning override against the effective transport. A deliberate parent relaunch changes inherited settings. Disclose unsupported overrides and any fallback before approval.

### Transport-ladder mechanics

Shared ladder policy lives in `CONTRACT.md` §4; this section records only the Codex mechanics for each rung. Verified against the local `codex exec --help` and `codex exec resume --help` surfaces (codex-cli 0.144.5, checked 2026-07-21).

- Rung 1 `agent_config`: generate a run-scoped custom agent TOML under `.codex/agents/` (or `~/.codex/agents/`) that sets `model` and/or `model_reasoning_effort`. Mid-session pickup of a newly written TOML is not documented by the local CLI surface; treat a parent-session restart as the required fallback when the new agent is not visible.
- Rung 2 `exec_same_runtime`: spawn with `codex exec -C <active_worktree_path> -m <builder_model> -c model_reasoning_effort=<builder_thinking> <boot prompt>`; continue the same Builder with `codex exec resume <session-id> <next prompt>` (avoid ambiguous `--last` across slots). Capture the session id as `builder_session_key`.
- Permission profile: map the kickoff-declared profile onto `-s/--sandbox <read-only|workspace-write|danger-full-access>` plus explicit `-c` sandbox or approval overrides. `--dangerously-bypass-approvals-and-sandbox` is acceptable only when the kickoff profile explicitly declared it.
- Direct evidence surfaces: the `--json` event stream and `-o/--output-last-message <file>` give parent-visible output without an interactive session; probes are process-level plus output tail per `CONTRACT.md` §7.
- Rung 3 `exec_cross_runtime`: the same spawn and resume mechanics driven from a non-Codex Master Chef, gated by the `CONTRACT.md` §4 cross-runtime preflight.
- Parallel slots (`CONTRACT.md` §12): each slot is a subagent thread or exec child per the mechanics above, rooted at its slot worktree via `-C <slot_worktree_path>`; probe and close per slot. Limit dispatch to available capacity under the existing `max_threads` setting and any approved ceiling.

## 5) Recommended Codex adapter shapes

### Minimal path

- Master Chef stays in the main Codex session.
- Builder runs through the built-in `worker` agent.
- Read-only exploration runs through the built-in `explorer` agent.
- Model and reasoning settings inherit from the parent session unless a custom agent is introduced.

### Structured path

Example project `.codex/config.toml` settings (illustrative, never a required pool size):

  ```toml
  [agents]
  max_threads = 6
  max_depth = 1
  ```

- Project-level `.codex/agents/` defines narrow custom agents such as:
  - `todo_builder`
  - `code_mapper`
  - `docs_researcher`
  - `qa_reviewer`

Use `max_depth = 1` unless the project has a compelling reason for recursive delegation. The adapter should not encourage deeper nesting by default.

## 6) Worktree handling

Codex app handoff may use detached HEAD and transfer dirty state. Follow the stricter clean, branch-backed CDD procedure in `CONTRACT.md` §6. Verify in-session rooting for Master Chef and each Builder independently. If unavailable, give exact relaunch instructions while preserving kickoff approval.

## 7) Unsupported or blocked patterns

- Do not claim that Codex will spawn Builder automatically without explicit delegation instructions.
- Do not assume a background or detached worker can recover fresh approvals in non-interactive mode.
- Do not encourage recursive multi-level fan-out as the default Master Chef behavior.
- Do not promise that Codex app worktree behavior and Codex CLI worktree behavior are identical without adapter-specific proof.
- Do not claim a manual Builder compaction path or parent-visible context meter unless a concrete Codex surface in this repo actually documents it.

## 8) Source notes

This adapter is grounded in:

- current official Codex subagents documentation
- current official Codex worktrees documentation
- the current local `codex --help` CLI surface for session flags and runtime controls
- the local `codex exec --help` and `codex exec resume --help` surfaces for exec-transport mechanics (codex-cli 0.144.5, checked 2026-07-21)
