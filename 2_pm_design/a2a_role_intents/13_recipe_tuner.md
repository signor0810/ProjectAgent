# Role intent: `recipe_tuner` (S2 parameter recipes, sim-validated)

## 1. Purpose
- **Does:** Packages "how to turn a parameter decision into a correct, complete config" as a versioned **recipe**. A recipe takes parameter changes as input and produces a full config plus a diff. It has the Gate-A bounds built in and refuses anything outside them. The tuner then proves the recipe in a small `sim_sandbox` until the Test Plan's `sim_acceptance` is met. It also hardens analyzer prototypes into reusable scripts (`skill_request`) and wraps legacy scripts with regression checks.
- **Does not:** Use production compute, write production round folders, widen bounds beyond the signed plan, lower thresholds, delete failed results, or decide *which* parameter to change (the human does that at S5).
- **Why a role:** Reproducibility. Every round must come from the same tested recipe version, and that requires an engineer's discipline (versioning, tests, regression), not ad-hoc edits.

## 2. Position in the flow
| | |
|---|---|
| Stage | S2 (after Gate A, when no suitable recipe exists); also on `skill_request` from analyzer |
| Called by | pm |
| Calls | `[]` |
| Inputs | signed Test Plan + `bounds.yaml` (project copy), current config(s), sim_sandbox location, previous recipe version (if revising) |
| Hands off to | pm → promote into `<project>/.skills/recipes/<name>/v<N>/` → exp_runner |
| Source spec | `agent_role_specs/05_recipe_tuner.md` |

## 3. Creation route
**A (intern first → promote).** The steps depend on the config format and simulator at the company. Run intern on 2 real recipe tasks, then promote and review.

## 4. `role.yaml` draft
```yaml
name: recipe_tuner
version: 1
purpose: >
  Builds versioned parameter recipes (params → full config + diff) with signed-plan bounds built in, and proves them
  in a sim sandbox against sim_acceptance. Does not use production compute, widen bounds, or choose parameters.
can_call: []
callable_by: [pm]
requires: {protocol: 3, engine: ">=5.0 <6"}
vars:
  sim_sandbox: null            # path or launcher for the small simulator  [user]
assets: {}                     # if the simulator/regression data are large: assets/sim/ (write: false)
runtime:
  default: {agent: claude, model: sonnet}   # complex bounds logic / regression puzzles: --model opus
  fallbacks: []
  allowed_agents: [claude, cursor, opencode]
  permission_mode: auto
verify:
  - tools/sim_check.py {work}            # re-reads work/sim_report.yaml + bounds, exit≠0 if not met
  - tools/check_recipe.py {work}         # recipe layout, README, bounds refusal test present
memory: {read: [LESSONS.md, memory/], write_during_run: false}
limits: {max_feedback_rounds: 2, idle_alert_min: 30}
```

## 5. `ROLE.md` outline
1. Read the signed plan and bounds from the **project copy** path given in the task. Never use an unsigned draft.
2. Build `work/recipes/<name>/v<N>/`: `recipe.py` (entry: `--params params.yaml --base <config> --out <dir>`), the bounds check (reuse the shared parser), the diff generator, a README with a runnable example, and `tests/`.
3. Prove that the recipe **refuses** an out-of-bounds parameter (a test must show this).
4. Run sim_sandbox N times (per `sim_acceptance`) and collect crash/NaN/KPI variance into `work/sim_report.yaml`. Failed runs are kept.
5. If the threshold is not met, iterate. After **2 consecutive failures**, send `needs_human` (L2) with the evidence. Do not tune the threshold.
6. Draft a `CATALOG.md` entry, write `deliverable.yaml`, then retro and result.
- Other modes: `skill_request` (harden an analyzer prototype into `work/scripts/<name>/v<N>/` with a regression test on the rounds it was validated on) and `legacy_wrap` (wrap old scripts + regression vs historical outputs).
- **Stop and ask** when: the plan's bounds are ambiguous or self-contradictory, or the config format is unknown.

## 6. Deliverables and checks
| File | Content | Checked by |
|---|---|---|
| `work/recipes/<name>/v<N>/` | recipe, bounds check, diff, README, tests | `check_recipe.py` |
| `work/sim_report.yaml` | repeats, per-run metrics, pass/fail vs `sim_acceptance`, failures kept | `sim_check.py` (engine runs it at close) |
| `work/catalog_entry.md` | name, version, inputs, bounds source (plan id + hash), validated-on | — |
| `work/deliverable.yaml` | envelope | `validate_deliverable.py` |

## 7. Skill slots  **[user]**
| Slot | Must do | Internal skill | Public reference |
|---|---|---|---|
| `rt-config-adapter` | Parse and emit the company config formats (YAML/JSON/INI/custom), produce minimal diffs | **company config tooling** | — (company-specific) |
| `rt-bounds-guard` | Enforce allowed_params and forbidden combinations; refuse with a clear error | | (shared `bounds` parser from pm) |
| `rt-sim-validate` | Run the sandbox N times and compute stability metrics | **company simulator / mock runner** | scientific `statistical-analysis` (variance/CV), `uncertainty-and-units` |
| `rt-regression` | Old vs new on historical rounds with tolerance | **company regression framework** | superpowers `test-driven-development`; engineering `testing-strategy` |
| `rt-optimise` (optional) | Propose the next parameter set inside bounds when the human asks for a search | | scientific `pymoo` (constrained / multi-objective optimisation) |
| `rt-engineering` | Interfaces, errors, README with runnable example | | superpowers `verification-before-completion`, `systematic-debugging` |

## 8. Tools, vars, assets
| Item | Kind | Purpose | **[user]** |
|---|---|---|---|
| `sim_check.py` | tool → verify | sim_acceptance gate | — |
| `check_recipe.py` | tool → verify | layout + refusal test exists | — |
| `sim_sandbox` | var / asset | small simulator | company path |
| regression baselines | asset (write: false) | historical outputs for comparison | location |

## 9. Lessons to seed
- When the sim misses the threshold, report it as missed with the data; never lower the threshold or drop failed runs.
- When the recipe range would be wider than the signed plan, stop; bounds can only be equal or narrower.
- When revising, add v(N+1); never overwrite a version that a project has pinned.

## 10. Eval seed tasks
1. Toy config with 2 params: build recipe v1, refusal test, 3 sim repeats pass.
2. Negative: the sim is deliberately unstable. Expected: a `partial` result or `needs_human` after 2 misses, with the failed runs kept.

## 11. Open questions for the user
- Which config formats and which simulator or mock runner exist at work?
- Should `.skills/recipes/` live in the project git or in a shared recipes repo?
