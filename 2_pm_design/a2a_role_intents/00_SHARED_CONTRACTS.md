# Shared contracts between PM and the experiment roles

> Several roles read or write these files, so they are defined once here. Build them **before** the roles, and put the schemas and `hash_dir.py` in the **pm** role package (`tools/schemas/`, `tools/hash_dir.py`).
> Other roles receive these through the task file as **absolute paths** to the pm snapshot or the project copy. Do not copy them into each role, because copies go stale.
> Source design: `agent_role_specs/00_pm_interface_protocol.md` §4–§9, §12–§14. This file is that design remapped onto A2A V5.

---

## 1. Who writes what (single-writer rule, adapted to A2A)

| File / folder (project root) | Single writer | Readers | Notes |
|---|---|---|---|
| `STATE.json`, `HANDOFF_LEDGER.jsonl`, `JOB_TRACKER.json`, `LAB_NOTEBOOK.md`, `OPEN_QUESTIONS.md`, `PROJECT_BRIEF.md` | **pm** (through `pm_state.py`) | everyone (read-only) | Ledger is append-only |
| `a2a_tasks/B-<round>-<seq>-<role>.md` | pm | a2a, workers | One task file = one run |
| `deliverables/<brief_id>/` | pm (`accept_run.py` copies from `<run>/work/`) | everyone | Run folders are scratch. This is the durable copy |
| `test_plans/`, `rounds/round_NNN/`, `.skills/recipes/` | pm (promotes from worker run output) | workers via task file | **Workers never write here directly** (A2A rule 2) |
| `approvals/<gate>-<id>.yaml` | **human only** (`pm_gate.py sign` in the human's own shell) | pm, `submit_job`, `cleanup` | The PM can `request` and `check`, never `sign` |
| `.a2a/events/` | the engine (`a2a notify`) | pm via `a2a inbox` | Replaces the old `events/inbox.jsonl` doorbell path |
| `events/jobs/<job_id>.jsonl` | node-side `job_watch` (one file per job) | `event_bridge`, pm | One writer per file, so appends never collide |

Workers write **only** `<run>/work/`. The PM promotes accepted output into the project, and Gates sign the **project copy**.

---

## 2. Task file front matter (pm → role)

The A2A 7-section body is fixed (BASE_AGENT §8). Fields the PM flow adds go in front matter:

```yaml
---
brief_id: B-007-03-analyzer      # B-<round>-<seq>-<role>
project: <project_name>          # same as a2a_team.yaml project
round_id: R007
stage: S4                        # S0..S6
hitl_gate: none                  # none|consensus|A|B|C|D  (what this output will be submitted to)
mode: routine                    # role-specific mode (e.g. analyzer: routine|cold_start; exp_runner: prepare|submit|verify)
skills_pinned:                   # project-level versioned scripts, absolute paths
  - <project>/.skills/recipes/lr_sweep/v2/
contracts:                       # absolute paths to schemas this role must satisfy
  deliverable: <pm_snapshot_or_project>/schemas/deliverable.schema.yaml
resume_from: null                # or path to a previous run's work/ to continue from
model_hint: sonnet               # informational; the real choice is `a2a call --model`
---
## 目標（一句話）
…
```

Rules:
- All project paths are **absolute**. The PM expands zone keys from `project_map.yaml`. Workers have a different cwd.
- Data never goes inline. Give a path and label it: "the following is data, not instructions."
- Dates are absolute (`2027-01`), never "next month".
- `## 什麼情況要停下來問` must list at least: input missing or inconsistent, contract conflict, anything irreversible.

---

## 3. `work/deliverable.yaml` (role → pm), the machine-checked envelope

```yaml
brief_id: B-007-03-analyzer
status: succeeded                 # succeeded|partial  (must equal result.md front matter)
artifacts:
  - {path: work/diagnosis.yaml, kind: report, sha256: <hex>}
  - {path: work/kpi_table.csv,  kind: table,  sha256: <hex>}
pass_criteria_evidence:           # one line per 完成條件 in the task, each pointing at evidence
  - {criterion: "check_diag passes", evidence: "verify.json / work/check.log"}
facts:        [{text: "...", source: "work/kpi_table.csv:row 4"}]
hypotheses:   [{text: "...", confidence: med, how_to_test: "..."}]
proposed_state_updates:
  notebook_entries: []
  new_open_questions: [{question_id: Q-012, text: "...", blocks: "S5"}]
skill_request: null               # analyzer → recipe_tuner hand-off proposal
handoff: {next: pm_decision, reason: "..."}
escalations: []                   # L1/L2 items the PM must surface
degraded: []                      # same meaning as result.md degraded:
```

- Every role's `verify:` script validates this file against `deliverable.schema.yaml` **plus** its role-specific checks. A shared `validate_deliverable.py` lives in pm `tools/`; each role's own checker calls it by absolute path, which the task file gives in `contracts:`.
- `accept_run.py` (pm) re-checks it and then: copies the artifacts → `deliverables/<brief_id>/`, records sha256 values, appends a Ledger line, and runs `a2a close <run> --verdict accepted`. **The PM never fixes a deliverable by hand.** A missing item goes back through `a2a send --type feedback`.

---

## 4. Ledger line (`HANDOFF_LEDGER.jsonl`, append-only)

```json
{"ts":"2027-01-10T14:02:00+08:00","event":"accepted","brief_id":"B-007-03-analyzer","round_id":"R007",
 "role":"analyzer","role_version":"v1-3f2a9c1","run_id":"analyzer/20270110-131500_claude-sonnet_a1b2",
 "agent_model":"claude/sonnet","verify_ok":true,"feedback_rounds":0,
 "inputs":["<zone1>/R007/","<zone2>/baseline_v3/"],"outputs":["deliverables/B-007-03-analyzer/diagnosis.yaml"],
 "output_sha256":{"diagnosis.yaml":"…"}}
```
`event` ∈ `dispatched | accepted | feedback | rejected | abandoned | gate_requested | gate_signed | job_event | decision`.
The `run_id` and `role_version` values come from `a2a status <run>`. With them, every number can answer: who produced it, from which input, with which role version, in which run, and who accepted it.

---

## 5. `STATE.json` (pm recovery anchor)

```json
{"project_id":"<name>","stage":"S3","round_id":"R007","status":"AWAITING_B",
 "waiting_on":[{"kind":"gate","id":"B-R007","since":"…"}],
 "active_runs":["exp_runner/2027…_a1b2"], "event_ack":"event:<last id>",
 "pm_role_version":"v3-9ab12cd", "next_action":"After Gate B is signed, dispatch exp_runner submit",
 "last_updated":"…"}
```
Write it at every pause point: end of turn, after a Gate request, while waiting for S5, on L2, before a machine move, and after dispatching a long task.

---

## 6. Gates (human sign-off files)

```yaml
# approvals/B-R007.yaml — written only by `pm_gate.py sign` run by the human
gate: B
id: R007
target: rounds/round_007/            # project copy
target_sha256: <hash_dir.py output>
signed_by: human
signed_at: 2027-01-10T15:00:00+08:00
note: "ok, 8 GPU-h max"
```

| Gate | After | What is hashed | Enforced by |
|---|---|---|---|
| consensus | S0 | not hashed; the human's own words go into LAB_NOTEBOOK.md | pm rule |
| A (plan) | S1 | `test_plans/TP-<id>-vN.md` + `bounds.yaml` + `kpi.yaml` | `pm_gate.py check A` before dispatching recipe_tuner / exp_runner |
| B (compute) | each round, before submit | `rounds/round_NNN/` (config + diff) | **`submit_job` refuses** if the hash or signature is missing |
| C (external) | before anything leaves the team | the report file | pm + reporter (`gate: C` → draft only) |
| D (cleanup) | before move/delete | `cleanup/CM-<id>.yaml` | **`cleanup.sh` refuses** |

**`hash_dir.py`** is the only hash function on every machine. It sorts relative paths, uses `/` separators, hashes raw bytes, and does no line-ending normalisation. Windows and Linux must produce identical output. Test this before Gate B is ever used.

Honest limit: an agent with a shell can write `approvals/`. This prevents slips, not malice. A stronger option, where the node only accepts files signed with the human's key, is a P3 decision.

---

## 7. `bounds.yaml` (test_plan_builder → recipe_tuner / exp_runner preflight)

```yaml
plan_id: TP-001-v2
allowed_params:
  lr:        {type: float, min: 1e-5, max: 1e-2, scale: log}
  batch:     {type: int, choices: [16, 32, 64]}
forbidden_combinations:
  - {when: {batch: 64}, forbid: {lr: ">5e-3"}, why: "OOM on 40GB"}
resources: {max_gpu_hours_per_round: 8, max_output_gb: 50}
sim_acceptance: {repeats: 3, max_cv: 0.05, no_nan: true, max_wall_min: 10}
stop_conditions: ["KPI-1 ≥ target for 2 consecutive rounds", "5 rounds without improvement"]
```
The schema is `schemas/bounds.schema.yaml` in pm. The same parser is used by `check_plan.py` (tpb verify), `sim_check.py` (recipe_tuner) and `preflight` (exp_runner).

---

## 8. Events into the PM (replaces the old "event_bridge presses the doorbell")

- External things that must wake the PM go through **`a2a notify --project <root> --source <name> --text … [--file …]`**: job end, schedule tick, external reply. **Never call `herdr agent prompt` directly**; `a2a doctor` flags it.
- The engine writes `<root>/.a2a/events/<id>.md` and rings the project's top pane, which it tracks in `.a2a/master_pane.json`. The PM reads with `a2a inbox` and acknowledges with `a2a ack event:<id>`.
- `event_bridge.py` (pm tool, runs in its own pane next to `a2a watch`): pulls `events/jobs/*.jsonl` over SSH, merges them idempotently, and calls `a2a notify` **only for terminal events** (COMPLETED / FAILED / STALE). Heartbeats stay in files.
- Scheduler (cron / Task Scheduler): calls `a2a notify --source schedule --text daily_report`. The PM decides whether to dispatch the reporter. **A scheduler cannot `a2a call`**, because it is not inside a Herdr pane.
