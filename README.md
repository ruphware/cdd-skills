# CDD Skills: controlled autonomous coding

**Plan once. Approve the run. Let agents work while you sleep.**

Skills for Codex and Claude Code that keep long agent runs on a leash: you plan into TODO steps, approve the kickoff, and get back an isolated branch plus a mission report.

Use **Implement** for interactive work on one or several steps. **Master Chef** runs a selected workstream unattended with isolated worktrees, recovery and a mission report.

Powered by [cdd-boilerplate](https://github.com/ruphware/cdd-boilerplate).

---

## 30-second path

Run in your terminal:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/ruphware/cdd-skills/main/install-remote.sh) --all
```

`--all` targets existing runtime homes only. On a first install, see the [runtime-specific install note](#fastest-no-clone) below.

Set runtime permissions for unattended work: Codex **Permissions → approve for me**, or Claude **permission mode → Auto**.

Then enter these prompts in your coding agent, inside a CDD repo:

```text
$cdd-plan docs/specs/blueprint.md into TODO.md
$cdd-audit TODO.md and confirm cdd-master-chef readiness
$cdd-master-chef TODO.md all steps, builder gpt-6.1-sol xhigh, worktree and branch todo-123
```

Use `$cdd-*` in Codex; `/cdd-*` (or your runtime's skill entry) in Claude Code.

Choose a Builder model and thinking level available in your runtime. If you specify a session model, it must match the live session.

---

## Master Chef

Built for unattended runs you can still merge after review.

| | |
|---|---|
| **What it does** | Walks runnable TODO steps end to end in a branch-backed worktree |
| **Why trust it** | One kickoff approval, paced execution, checks, commits, mission report |
| **Budget** | Approved step count bounds the run; token usage varies with the work |
| **Required input** | A CDD TODO from `$cdd-plan` (or equivalent chunked steps). No plan, no run. |

### Prerequisites, then how the run stays reviewable

1. **`$cdd-plan` first** so `TODO.md` has bounded, checkable steps. Master Chef executes a plan; it does not invent one.
2. **`$cdd-audit` (recommended)** to confirm step points and Master Chef readiness before a long run.
3. **One kickoff approval** sets how far the run can go.
4. **Branch-backed worktrees** keep changes isolated until you review.
5. **Persistent Builder context** carries knowledge across steps instead of starting cold each time.
6. **Verification** reuses passing checks while inputs stay equivalent. Each step still needs QA and UAT evidence. Required integration gates remain in force.
7. **Parallel work** is opt-in. Choose synchronized waves, independent workstreams that advance when ready, or concurrent tasks within one step. Master Chef adapts to runtime and machine capacity, honors an optional `max_parallel` ceiling and integrates one parent at a time.
8. **Mission report** records completed steps, checks, pushes, decisions, and next actions.

```text
$cdd-plan docs/specs/blueprint.md into TODO.md
$cdd-audit TODO.md and confirm cdd-master-chef readiness
$cdd-master-chef TODO.md all steps, builder gpt-6.1-sol xhigh, worktree and branch todo-123
```

> [!NOTE]
> Example above uses builder `gpt-6.1-sol xhigh`; adjust it to your stack. If you specify a session model, it must match the running session.
>
> Runtime tool permissions are separate from Master Chef's one-time kickoff approval. For long runs, set Codex **Permissions → approve for me**, or Claude **permission mode → Auto**, so shell/tool calls do not block overnight.

Start Master Chef via `$cdd-master-chef` (Codex) or `/cdd-master-chef` (Claude Code).

### Interactive execution

```text
$cdd-implement TODO-api.md 8-10 builder <model> high
$cdd-implement TODO.md "Search rollout"
$cdd-master-chef TODO.md "Search rollout", independent workstreams, max_parallel 4
```

Replace `<model>` with an available Builder model or omit the Builder override to work inline. Implement can use separate Builders for authorized, independent steps. Each step stays with one implementer. In multi-step runs, the main session reviews, runs agent-verifiable UAT and commits each result before advancing its dependents. It reports outstanding human checks and waits when acceptance is required. Push only on request.

Runtime-native loops are optional.

Codex: `/goal $cdd-implement TODO.md all undone steps`  
Claude: `/workflows $cdd-implement TODO.md all undone steps`

These skip Master Chef's orchestration (worktree lifecycle, recovery, mission report). Prefer Master Chef for multi-step unattended delivery; watch spend on long native loops.

### Reading a plan

`points:` estimates relative total delivery effort, including validation, waiting and likely rework. Compare with similar completed steps. A coherent 34-point change can stay together. Older `>21` estimates remain readable. Checks shared by several tasks count once.

Use `touches:` to declare writes and `deps:` for actual prerequisites. For example, `deps: 8, TODO-api.md#API7` requires local step 8 and API7 in the other file. A linked group selects only its members. Listing a dependency never authorizes extra work. Unannotated plans run serially.

`$cdd-audit` checks grouping and verification cost. For measurable changes it reports recoverable size and a [bloat factor](skills/cdd-audit/references/boundary-and-dimensions.md#bloat-factor), distinguishing estimated savings from verified reductions. Unsupported comparisons stay unscored.

---

## When to use what

| You want | Use |
|----------|-----|
| Overnight / multi-step autonomous delivery | **Plan** (+ audit), then **Master Chef** |
| One change or selected steps with you in the loop | Boot → Plan → Implement |
| Review shipped work or a proposal | Audit → Plan approved follow-up |
| Doc drift, cleanup, index, refactor sweep | Maintain |
| New or non-CDD repo | Init Project |

**Human-guided:** Boot → Plan → Implement  
**Review:** Audit → Plan  
**Autonomous:** Plan → Audit (readiness) → Master Chef

---

## Skill map

Boot context, plan work, implement the selection and audit the result. Master Chef runs the loop unattended once the plan is ready.

| | Skill | When |
|---|--------|------|
| **[CDD-0]** | `cdd-boot` | Load repo context; route to the right next skill or vanilla work |
| **[CDD-1]** | `cdd-init-project` | Adopt CDD in the current repo (`gh` helps on GitHub) |
| **[CDD-2]** | `cdd-plan` | Turn a change request or audit findings into TODO steps |
| **[CDD-3]** | `cdd-implement` | Ship a bounded task or selected TODO steps with per-step QA |
| **[CDD-4]** | `cdd-audit` | Goal-fit review with proportional proof; route follow-up to plan |
| **[CDD-5]** | `cdd-maintain` | Doc drift, cleanup, indexes, refactor candidates |
| **[CDD-6]** | `cdd-master-chef` | Controlled multi-step autonomous execution |

---

## Install

### Fastest (no clone)

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/ruphware/cdd-skills/main/install-remote.sh) --all
```

`--all` installs into `~/.agents/skills` and `~/.claude/skills` only when their parent runtime homes already exist. If `~/.claude` is missing, replace `--all` with `--runtime claude`; the installer creates the directory. Use `--runtime codex` for a first Codex install. With a local clone, run `./scripts/install.sh --runtime claude` (or `--runtime codex`).

Update:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/ruphware/cdd-skills/main/install-remote.sh) --all --update --yes
```

Uninstall:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/ruphware/cdd-skills/main/uninstall-remote.sh) --all
```

### Local clone (specific runtime or target)

```bash
git clone git@github.com:ruphware/cdd-skills.git
cd cdd-skills
./scripts/install.sh --all          # or --runtime claude
./scripts/install.sh --help
```

### Optional NPX (first install only)

Codex, Claude Code, and Gemini CLI. No managed update/uninstall or prune semantics; prefer the scripts above for day-to-day.

```bash
npx skills add https://github.com/ruphware/cdd-skills/ \
  --skill cdd-boot --skill cdd-init-project --skill cdd-plan \
  --skill cdd-implement --skill cdd-audit --skill cdd-maintain \
  --skill cdd-master-chef -a codex -a claude-code -a gemini-cli -g
```

Gemini gets the core skills path; concrete Master Chef adapters today are **Codex** and **Claude Code**.

---

## Adapters & runtimes

| Runtime | Docs |
|---------|------|
| **Codex** | [`CODEX-ADAPTER.md`](skills/cdd-master-chef/CODEX-ADAPTER.md) · [`CODEX-RUNBOOK.md`](skills/cdd-master-chef/CODEX-RUNBOOK.md) |
| **Claude Code** | [`CLAUDE-ADAPTER.md`](skills/cdd-master-chef/CLAUDE-ADAPTER.md) · [`CLAUDE-RUNBOOK.md`](skills/cdd-master-chef/CLAUDE-RUNBOOK.md) |

Shared:

- [`RUNBOOK.md`](skills/cdd-master-chef/RUNBOOK.md)
- [`RUNTIME-CAPABILITIES.md`](skills/cdd-master-chef/RUNTIME-CAPABILITIES.md)

---

## License

Free-to-use-adjust-just-don't-blame-me-for-anything-license. ✌️

---

<sup>Built with [CDD](https://github.com/ruphware/cdd-boilerplate) · contract in [`AGENTS.md`](./AGENTS.md) · start with [`$cdd-boot`](https://github.com/ruphware/cdd-skills)</sup>
