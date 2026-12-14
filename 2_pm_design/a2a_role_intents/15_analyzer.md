# Role intent: `analyzer` (S4 sanity, KPI comparison, diagnosis)

## 1. Purpose
- **Does:** Reads the output of COMPLETED jobs in whatever formats they come in. It runs sanity checks first, computes the Test Plan KPIs with the **pinned** pipeline, compares them against the baseline and earlier rounds with effect size and significance, and writes a standard diagnosis that keeps **observations (facts) apart from hypotheses** (each with confidence and a way to test it). It offers 1–3 concrete next-round suggestions. In cold-start mode it surveys raw data so the team knows the KPIs can be computed.
- **Does not:** Analyse incomplete jobs, write Golden Ref or project folders, use unpinned script versions, choose the direction (the human does that at S5), or pull data the brief did not give it.
- **Why a role:** It is the PM's main evidence source for S5, so traceability matters more than prose. `kpi_table` is the **only** source of numbers for reports.

## 2. Position in the flow
| | |
|---|---|
| Stage | S4 (after COMPLETED); cold start (after Gate A, can run in parallel with S2) |
| Called by | pm |
| Calls | `[]` |
| Inputs | Job Meta + output_dir (Zone 1), Golden Ref / baseline (Zone 2, read-only), signed plan + `kpi.yaml`, `skills_pinned` pipeline paths, earlier rounds' `kpi_table` |
| Hands off to | pm → human S5; reporter at milestones; recipe_tuner via `skill_request` |
| Source spec | `agent_role_specs/07_analyzer.md` |

## 3. Creation route
**A (intern first → promote).** The analysis method depends on the company's data formats. Run intern on two real (or realistic) rounds with the deliverable contract in the task, then promote.

## 4. `role.yaml` draft
```yaml
name: analyzer
version: 1
purpose: >
  Sanity-checks completed experiment outputs, computes plan KPIs with pinned pipelines, compares against baseline and
  previous rounds, and writes a diagnosis separating facts from hypotheses with 1–3 next-round suggestions.
  Does not choose direction, touch Golden Ref, or use unpinned tools.
can_call: []
callable_by: [pm]
requires: {protocol: 3, engine: ">=5.0 <6"}
vars:
  node_alias: null             # big files stay on the node: run analysis there over SSH, bring back summaries
runtime:
  default: {agent: claude, model: sonnet}   # cold start / anomaly drill-down / contradictions: --model opus
  fallbacks: [{agent: claude, model: sonnet}]   # never below sonnet
  allowed_agents: [claude, cursor, opencode]
  permission_mode: auto
verify:
  - tools/check_diag.py {work}
memory: {read: [LESSONS.md, memory/], write_during_run: false}
limits: {max_feedback_rounds: 2, idle_alert_min: 30}
```

## 5. `ROLE.md` outline
**mode: routine**
1. Confirm that the job is COMPLETED (Job Meta / events). Otherwise ask a `question`.
2. **Sanity first**: files complete, row counts, value ranges, NaN, truncation. If it fails, stop and return `partial` with the failures (the PM routes it to exp_runner verify).
3. Compute KPIs with the `skills_pinned` pipeline only, recording the version used → `work/kpi_table.csv`.
4. Compare with the baseline and previous rounds: difference, CI or variance, effect size and trend → `work/figures/`.
5. Diagnosis `work/diagnosis.yaml`: observations (each with a source cell or file), hypotheses (confidence, how to test), 1–3 suggestions.
6. Prototype scripts that proved useful → `work/prototypes/` + `skill_request` in deliverable.yaml.

**mode: cold_start**: profile raw data, check that every KPI in `kpi.yaml` can be computed, and suggest preprocessing.

- **Stop and ask** when: a KPI contradicts the plan definition, data is outside the brief, or results contradict an accepted hypothesis.

## 6. Deliverables and checks
| File | Content | Checked by |
|---|---|---|
| `work/sanity.json` | each check: pass/fail + evidence | `check_diag.py` (exists, all listed) |
| `work/kpi_table.csv` | every plan KPI × round, with pipeline version column | `check_diag.py` (complete vs kpi.yaml) |
| `work/diagnosis.yaml` | observations / hypotheses (confidence + test) / suggestions (1–3) | `check_diag.py` (separate lists, every hypothesis has a test, ≤3 suggestions) |
| `work/figures/*.png` | comparison and trend | — |
| `work/deliverable.yaml` | envelope (+ optional `skill_request`) | `validate_deliverable.py` |

## 7. Skill slots  **[user]**
| Slot | Must do | Internal skill | Public reference |
|---|---|---|---|
| `ana-format-adapters` | Read the company output formats (CSV/HDF5/logs/binary/images), streaming for big files | **company readers** | scientific `exploratory-data-analysis`, `polars`, `zarr-python` |
| `ana-sanity` | Standard completeness / range / NaN / truncation checklist | | data `explore-data`, `validate-data` |
| `ana-kpi-compare` | Difference, CI, variance across repeats, effect size, trend | **company stats conventions** | data `statistical-analysis`; scientific `statistical-analysis`, `statsmodels`, `uncertainty-and-units` |
| `ana-figures` | Comparison and trend plots with anomaly marks, honest axes | **company plot style** | scientific `scientific-visualization`, `matplotlib`; data `data-visualization` |
| `ana-hypotheses` | Observations → hypotheses with discriminating tests; never mix with facts | | scientific `hypothesis-generation`, `scientific-critical-thinking` |
| `ana-remote-exec` | Run analysis on the node over SSH and bring back only summaries | **company SSH/cluster helper** | — |

## 8. Tools, vars, assets
| Item | Kind | Purpose | **[user]** |
|---|---|---|---|
| `check_diag.py` | tool → verify | as above | — |
| pinned KPI pipeline | project `.skills/` path in task file | the only KPI code used | — |
| `node_alias` | var | remote execution | value |

## 9. Lessons to seed
- When sanity fails, stop the analysis and report; never compute KPIs on partial data.
- When writing a hypothesis, attach a confidence level and a way to test it; it never goes in the facts list.
- When you need data the brief did not give, ask; do not fetch it.

## 10. Eval seed tasks
1. Toy round with known KPI values: kpi_table matches the expected values; diagnosis has 1–3 suggestions.
2. Negative: the output file is truncated. Expected: sanity fails and the result is `partial` with no KPIs.

## 11. Open questions for the user
- Main output formats, and which readers or stat conventions are standard at work?
- Can analysis run on the compute node (Python environment there)?
