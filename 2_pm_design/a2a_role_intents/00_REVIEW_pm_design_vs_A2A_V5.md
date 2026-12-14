# Review: the current PM design against A2A V5

> **Superseded in part (2026-12-14):** `a2a as`, `a2a promote` and `a2a review-pack` were removed on 2026-12-13. The PM is now a role the human calls with `a2a call pm`, one run per round: see `10_pm.md`. For removed commands and their replacements see `00_BUILD_NOTES_for_claude_code.md` §2. This review is kept as the record of the 2026-12-10 reasoning.

> Reviewed: `PM_a2a_plan.html` (2026-12-06, written against A2A v2), `agent_role_specs/00–09` (Orca-era), `orca_lab_architecture.html`.
> Against: `D:/Project/a2a/base/docs_v3/claude/ARCHITECTURE_v3.html` (V5, engine 5.0.0, protocol 3, 2026-12-07), `BASE_AGENT.md`, `ROLE_REVIEW.md`, existing role packages.
> Date: 2026-12-10.

## Verdict
**Yes, the whole framework can run on A2A.** V5 closed most of the gaps that the 12-06 plan had to fill with project-side tools. What still has to be built is **project-level, not engine-level**: Gate files plus `hash_dir.py`, the state files plus their single writer, the node-side `submit_job`/`job_watch`, and a scheduler that calls `a2a notify`. None of these needs an engine change.

## 1. Gaps in the 12-06 plan that V5 now closes

| 12-06 plan said "missing" / workaround | V5 reality | Change to the plan |
|---|---|---|
| Job events cannot wake the PM; `event_bridge` presses the doorbell with `herdr agent prompt` | **`a2a notify --project … --source …`** writes `.a2a/events/`, rings the project's top pane, and shows up in `a2a inbox` / `ack event:<id>`. Calling `herdr agent prompt` directly is now flagged by `doctor` | `event_bridge` and the scheduler call `a2a notify`. Drop the custom doorbell and `events/inbox.jsonl` |
| `.a2a_master_pane` file maintained by PM | Engine keeps `<project>/.a2a/master_pane.json` up to date on call / as / inbox | Delete from the PM design |
| PM = CLAUDE.md include, not a role (a PM role could not wait, could not adopt, and depth was too tight) | **`a2a as <role>`** applies a role in the human's pane at depth 0: snapshot, version, retro and `a2a history`; children are depth 1. Orphans after a pane loss can be adopted | **PM becomes a role package applied with `a2a as pm`**, one as-run per round (see `10_pm.md`). The CLAUDE.md include stays as a fallback |
| Same role running twice overwrites skills / MCP / deny (#7) | `cwd_mode: run` for all four agents: each run has its own skill and MCP folders | Closed. Parallel analyzer + recipe_tuner, or two reporters, is fine |
| Global settings leak into workers (#12) | `profile: minimal` (Claude) is implemented | Closed. Keep role-prefixed skill names anyway |
| No token budget (#11) | **Call-tree budget** (`max_children`, `max_tree_runs`, `max_tree_wall_s`) and `a2a usage` per role, agent and model | Set the budget per PM round. The "no downgrade" rule is still expressed as `fallbacks: []` |
| PM checks completion by reading | **`verify:`** runs a role's own check script at `close --verdict accepted` and refuses acceptance on failure | Every role gets a `verify:` script; `accept_run.py` relies on it |
| Silent degradation | **`degraded:`** in result.md front matter; warnings on reply and close | Add `degraded` to `deliverable.yaml` too |
| No evals anywhere | `close --save-eval` / `a2a save-eval` | The PM saves good runs as regression cases from P1 on |
| Role creation by hand | **`a2a promote`** (intern runs → role) + **`review-pack`** + `ROLE_REVIEW.md` | Route A for roles whose method is unclear (analyzer, recipe_tuner, data_cleaner) |
| coach role (draft) for evolution | `review-pack` + a review session covers most of it | coach stays shelved; use `review-pack` per role |

## 2. Things in the 12-06 plan that are now wrong (fix before building)

1. **`callable_by: [master]`** appears for test_plan_builder and exp_runner. V5 makes `master` a forbidden word, so `call` and `team check` exit 2. → Use `callable_by: [pm]`. The human's own top pane (no role) is always allowed.
2. **`vars: [sim_sandbox]`** uses the list form. It still works, but dict form `{sim_sandbox: null}` is the current standard.
3. **"Herdr notifications are off"**: the V5 doc expects `[ui.toast] delivery = "herdr"`. Turn it on in P0 so `needs_human` is visible.
4. The plan cites A2A sections by v2 numbers (§8, §15, §21 ⑤…). The current numbering is V5 (§12–18 roles, §26 guard, §27 notify, §33 known issues). The intents in this folder use V5 numbers.
5. **Depth worry**: "master → pm → analyzer → runner = 3". With `as pm` at depth 0 the chain is pm(0) → analyzer(1) → (if ever) runner(2). There is room, and the experiment roles are one-way (`can_call: []`) anyway.

## 3. Things still true and kept
- Star topology: every hand-off goes through the PM, and roles never call each other.
- Brief = task.md (7 fixed sections + front matter); Deliverable = result.md + `work/deliverable.yaml`.
- Workers write only `<run>/work/`. The PM promotes outputs into project folders, and Gates sign the project copy.
- Gate B and Gate D are enforced by **scripts** (`submit_job`, `cleanup.sh`); Gates A and C by PM rule plus tool. The human signs in their own shell.
- One `hash_dir.py` everywhere (CRLF/LF safe).
- S3 split into prepare / submit runs, so no pane stays open while Gate B waits.
- Project root must be on local disk, not Google Drive or other sync (`_runs/` is constantly written).
- Role versions cannot be pinned per project. For big changes use a renamed copy (`researcher_exp`, `reporter_exp`).

## 4. Remaining real risks (ordered)

| # | Risk | Mitigation |
|---|---|---|
| 1 | **Gate files can be written by any agent with a shell**, so this prevents slips, not malice | The human signs with `pm_gate.py sign`; a deny rule on `approvals/**` in the PM's agent; Ledger records the approval hash. P3 option: the node accepts only key-signed approvals |
| 2 | **The PM does the work itself** (it runs in a full-power pane) | First guardrail in ROLE.md; `accept_run.py` only accepts outputs with a run_id; `pm_end_turn.py` asks "did I produce analysis?"; `review-pack pm` reads the retros |
| 3 | **Long as-runs**: budget counts cumulative runs; a pane loss abandons the PM run | One as-run per round; `a2a watch` always on; adopt on restart (test this in P0) |
| 4 | **`a2a as` reads skills on demand** (known issue ④), so PM skills are weaker than native ones | Keep PM skills short and list them in ROLE.md by path; use tools for anything that must not be forgotten |
| 5 | **Company environment**: Linux, csh, Cursor/OpenCode deny rules, network-disk locks | `INSTALL_company_linux.html`, `a2a doctor`. Limit exp_runner and data_cleaner to the agent whose deny rules are proven |
| 6 | **Cross-platform hash** mismatch breaks Gate B | Test `hash_dir.py` Windows ↔ Linux before P1 ends |
| 7 | **Shared roles changed for experiments** affect other projects | `researcher_exp`, `reporter_exp` copies, or run evals before upgrading |
| 8 | **Evals are empty** | `--save-eval` on the first accepted run of every role |
| 9 | **External replies** have no entry point until chief_of_staff exists | P2: paste the reply into a file, then `a2a notify --project … --source human --file reply.md` |

## 5. Decisions needed from you (updated list)
1. PM as a role via `a2a as pm`, one run per round (recommended), or a CLAUDE.md include?
2. Copy or upgrade the shared researcher and reporter (`*_exp` recommended)?
3. Gate signing: `pm_gate.py sign` in your shell (recommended), or a typed phrase relayed by the PM?
4. Project root at the company (local disk, git for control files).
5. P1 toy experiment: a known function sweep with a Golden Ref?
6. Compute node: SSH back end only, with no agents on it (recommended)?
7. Which agents are allowed at the company for the gate-adjacent roles (exp_runner, data_cleaner)?
