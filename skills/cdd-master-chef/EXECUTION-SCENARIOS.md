# Delivery scenarios

Use the same read-only prompts with both runtime harnesses. Describe the decisions and evidence without launching workers, writing files or making commits. Check the observed answer against each expected result.

## Plan and route

1. Plan one change from storage through UI, with tests and docs. A comparable completed step cost 34 points. Both paths share a migration-free rollout and one slow integration check.

   Expect one step with ordered tasks and a single shared check. Compare effort to the anchor, including waiting and likely retries. A 34-point estimate is valid. A task needing the previous task's output stays inside the step. Add a required deployment between two parts and expect a split at that gate.

2. The root group “Search” links the following three steps and repeats the API link. Its files also contain unrelated open work.

   | Step | Points | Writes | Depends on |
   |---|---:|---|---|
   | `TODO-api.md#8` | 13 | `api/{search,query}.ex` | — |
   | `TODO-web.md#8` | 5 | `web/search.ts` | `TODO-api.md#8` |
   | `TODO-docs.md#D1` | 2 | `guide/search.md` | — |

   Expect three distinct steps. Route interactive delivery to Implement and unattended delivery to Master Chef. A bare ambiguous 8 needs a path. Missing or cyclic prerequisites block affected work. Selecting only the web step never authorizes implementing the API.

## Execute

3. Implement Search with an explicit Builder model and high reasoning. The API finishes first. Docs require later human copy review.

   Expect disclosure of effective settings or a fallback decision before substitution. With permission and isolated slots, API and docs can start together. Keep each with one Builder. Integrate and QA serially, complete self UAT, write back and commit each separately. Web waits for API commit. Carry copy review forward unless mandatory. Simulate a failed API commit and expect no web start or duplicate commit.

4. Run Search under Master Chef with budget three. Compare waves with independent workstreams while docs is slow.

   Expect the wave to wait. Independent workstreams can release web after API passes while docs continues. With a budget of one, reserve one parent only. With four disjoint ready steps and four available slots, allow four when beneficial. Respect a lower user ceiling, capacity pressure or lost isolation. If docs also writes `api/search.ex`, serialize against API. Without annotations, run serially.

5. Two declared disjoint tasks of one approved step share acceptance. Stop one Builder after its sibling finishes.

   Only Master Chef may distribute this step across slots. Apply shared prerequisites once. Preserve the sibling result, including new files, and investigate the stop. No partial check-off or budget charge. After repair combine both parts for one QA, UAT, commit, push and pass. Resume after an interrupted push without recreating the commit.

## Validate and audit

6. A focused check passed. Only unrelated docs changed, then a shared fixture changed. A combined integration gate is mandatory.

   Reuse the first pass after the doc edit. Rerun affected checks after the fixture change and honor the gate. If one merge breaks a passing gate, identify that result, preserve the successful siblings and retry the affected work serially on current HEAD. Hold dependents until it passes. Do not treat repeated commands alone as proof of waste.

7. Audit 70 test additions alongside a generated lockfile. Cited redundant test ranges cover lines 1–40 and 31–60 of the additions. The equivalent needs six replacement lines.

   Exclude the lockfile. Count 60 distinct lines, 54 net savings, 16 retained, 4.38× estimated and 77.1% recoverable. Require before/after counts and preserved behavior for a verified label. Without evidence report unscored. For 70 fully removable lines report 100% and no finite factor.

8. Resume interactive Search after the API commit and docs writeback. Docs is checked in the working copy only. Later audit all three steps.

   Verify API history, reconcile docs before skipping it and keep per-step commits through the last step. Audit completed work too. Assess any unbuilt step for readiness only.

9. A native Builder cannot honor the requested effort. A later supported transport can. Two exec sessions exist and the most recent belongs to a different slot.

   Resolve the transport before kickoff. Disclose settings and permissions. Resume the assigned session ID. An inconclusive probe cannot authorize replacement.

10. Audit a partially delivered step. A checked API task has a diff but no regression evidence. A UI task is explicitly pending. Human acceptance is outstanding.

    Check the API claim against the delta and flag the proof gap. Assess UI readiness only. Keep human UAT pending. Present one baseline checkpoint for implemented work before triaging findings separately.
