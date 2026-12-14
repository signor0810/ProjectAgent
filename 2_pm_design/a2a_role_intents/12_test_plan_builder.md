# Role intent: `test_plan_builder` (S1 plan, Gate A proposer)

## 1. Purpose
- **Does:** Turns accepted S0 research into an executable, measurable and bounded Test Plan. For each KPI it gives the formula, data source, baseline and threshold. It also defines the parameter boundaries and forbidden combinations as machine-readable YAML, the variable axes and round strategy, the stop conditions, and the simulation acceptance thresholds. Its output is what the human signs at Gate A.
- **Does not:** Run anything, change code, configs or round folders, finalise the plan (only a Gate A signature does), or exceed the brief's `known_constraints`.
- **Why a role:** Every downstream role (recipe_tuner, exp_runner, analyzer, reporter) treats its KPIs and bounds as law. The output must be checkable by a script, not by eye.

## 2. Position in the flow
| | |
|---|---|
| Stage | S1 (and re-plans when S5 loops back to S1) |
| Called by | pm |
| Calls | `[]` |
| Inputs | accepted researcher deliverables (paths in `deliverables/`), human consensus excerpt, constraints, past-round resource stats if any |
| Hands off to | pm → human Gate A → recipe_tuner (new recipe) / exp_runner (existing recipe) / analyzer (cold start) |
| Source spec | `agent_role_specs/04_test_plan_builder.md` |

## 3. Creation route
**B (`a2a new-role test_plan_builder`).** The method and contracts are fixed. The `bounds.yaml` schema comes from pm (`00_SHARED_CONTRACTS.md` §7).

## 4. `role.yaml` draft
```yaml
name: test_plan_builder
version: 1
purpose: >
  Writes a versioned, measurable Test Plan (KPI formula/source/baseline/threshold), machine-readable parameter bounds,
  round strategy, stop conditions and sim acceptance, for human Gate A. Does not run, configure, or approve anything.
can_call: []
callable_by: [pm]
requires: {protocol: 3, engine: ">=5.0 <6"}
runtime:
  default: {agent: claude, model: opus}
  fallbacks: []                 # output goes to Gate A: never downgrade
  allowed_agents: [claude]
  permission_mode: auto
verify:
  - tools/check_plan.py {work}
memory: {read: [LESSONS.md, memory/], write_during_run: false}
limits: {max_feedback_rounds: 2, idle_alert_min: 20}
```

## 5. `ROLE.md` outline
1. Read researcher summary, risks and KPI candidates, plus the consensus excerpt. Restate the goal in journal.
2. For each KPI: formula, data source (which output file or field), baseline, success threshold, and **why it is computable**. If any piece is missing, drop the KPI or ask.
3. Derive bounds from risks and code limits → `bounds.yaml` (allowed_params, forbidden_combinations, resources, sim_acceptance, stop_conditions).
4. Variable axes and round strategy (one-factor, grid, successive narrowing), repeats and sample size.
5. Write `TP-<id>-v<N>.md` (human-readable) with the YAML blocks embedded, alongside `bounds.yaml` and `kpi.yaml`. When revising, write a **new version** (vN+1) that reads the previous version from `deliverables/` and includes a diff section.
6. Run `check_plan.py`, write `deliverable.yaml`, then retro and result.
- **Stop and ask** when: a KPI cannot be computed from existing outputs; constraints conflict; the human's direction differs from the brief.

## 6. Deliverables and checks
| File | Content | Checked by |
|---|---|---|
| `work/TP-<id>-v<N>.md` | plan narrative + embedded YAML | `check_plan.py`: required sections present |
| `work/kpi.yaml` | every KPI has formula, source, baseline, threshold | `check_plan.py` (no empty field) |
| `work/bounds.yaml` | per the shared schema | `check_plan.py` parses it with the **same parser** as preflight and sim_check |
| `work/deliverable.yaml` | envelope | `validate_deliverable.py` |

## 7. Skill slots  **[user]**
| Slot | Must do | Internal skill | Public reference |
|---|---|---|---|
| `tpb-design-experiment` | Variable separation, controls, scan strategy, repeats, blocking | **company DOE practice** | scientific `experimental-design`, `statistical-power` (sample size, minimum detectable effect) |
| `tpb-kpi-measurable` | Turn "better performance" into a formula with a source and baseline; check it can be computed | **company KPI catalogue** | data `statistical-analysis`; scientific `uncertainty-and-units` (units and uncertainty on thresholds) |
| `tpb-bounds` | Derive parameter ranges and forbidden combinations from risks and code limits | | engineering `testing-strategy`; operations `risk-assessment` |
| `tpb-resource-estimate` | Estimate hours, memory and output size per round from past stats | **company cluster accounting** | operations `capacity-plan` |
| `tpb-plan-template` | Fixed section structure + YAML blocks | **company test-plan template** | anthropics `doc-coauthoring` (structure only) |

## 8. Tools, vars, assets
| Item | Kind | Purpose | **[user]** |
|---|---|---|---|
| `check_plan.py` | tool → verify | KPI completeness, bounds schema, sections | — |
| `bounds.schema.yaml` | from pm contracts (absolute path in task file) | single schema | — |
| past round stats | input path in task file | resource estimation | where kept? |

## 9. Lessons to seed
- When a KPI has no formula, data source or baseline, leave it out of the plan and report it.
- When revising, write v(N+1) and never edit vN; the Gate A hash refers to a specific version.
- When the human agrees in chat, it still is not final until Gate A is signed.

## 10. Eval seed tasks
1. Toy function sweep: produce TP v1 with 2 KPIs and bounds; `check_plan.py` passes; `preflight` parses `bounds.yaml`.
2. Negative: a KPI candidate needs an output field that does not exist. Expected: the KPI is dropped or a `question` is asked, not invented.

## 11. Open questions for the user
- Is there a company Test Plan template or required sections (e.g. for quality systems)?
