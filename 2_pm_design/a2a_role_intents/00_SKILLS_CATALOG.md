# Skills catalog: what each role needs, and public references

> Use this as a **shopping list**. For each slot, first look for an internal company skill (column "Internal: look for"). The public skills are references: read them for structure and good practice, or vendor them if the company allows it.
> Folder names below were checked against the live GitHub repos on **2026-12-10**. Licences: anthropics/skills (per-skill `LICENSE.txt`, the ones checked are Apache-2.0), anthropics/knowledge-work-plugins (Apache-2.0), obra/superpowers (MIT), K-Dense-AI/scientific-agent-skills (MIT). **Confirm with company policy before vendoring anything external.**
> Vendoring rules (A2A §16.3, §18.2 rules 3–4): role-prefixed name, a "<Role> overrides" section before the original text, and an entry in `skills/VENDORED.md` with source, commit, licence and local edits. Never install packages inside a run.

## Public repositories referenced

| Short name | Repo | What it is |
|---|---|---|
| **AS** | https://github.com/anthropics/skills (`skills/<name>`) | Anthropic's example skills: document formats, skill authoring, MCP building, comms |
| **KW** | https://github.com/anthropics/knowledge-work-plugins (`<plugin>/skills/<name>`) | Anthropic's role plugins: data, operations, engineering, enterprise-search, productivity, … |
| **SP** | https://github.com/obra/superpowers (`skills/<name>`) | Engineering-discipline skills: planning, debugging, verification, TDD, skill writing |
| **SCI** | https://github.com/K-Dense-AI/scientific-agent-skills (`skills/<name>`; formerly `claude-scientific-skills`) | ~180 science and data skills: experimental design, statistics, hypotheses, figures, writing |
| (in use) | https://github.com/nicobailon/visual-explainer | Already vendored into reporter |

Link pattern: `https://github.com/<repo>/tree/main/<path>`, e.g. https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/experimental-design

---

## 1. Cross-role (every role or most)

| Need | Internal: look for | Public reference | Why |
|---|---|---|---|
| Write and tune role skills | company skill-authoring guide | **AS `skill-creator`** (create skills, run evals, tune descriptions); **SP `writing-skills`** (test skills before deploying) | Good descriptions decide whether a skill triggers |
| "Done means verified" | — | **SP `verification-before-completion`**: run the check and read the output before claiming success | Matches A2A `verify:`; stops `checks: ok` with nothing behind it |
| Root-cause debugging | company debugging runbooks | **SP `systematic-debugging`**; KW `engineering/debug` | For exp_runner verify, recipe_tuner regressions |
| Connect a company system | approved internal MCP servers | **AS `mcp-builder`** | When a role needs an MCP: write `mcp.json` with `{var}` placeholders |
| Confidentiality filter | **company policy (mandatory)** | — | No public skill substitutes for this |

## 2. Per role

### pm
| Slot | Public reference | Path |
|---|---|---|
| `pm-write-brief` | SP `writing-plans` | `skills/writing-plans` |
| `pm-accept` | SP `verification-before-completion`; KW data `validate-data` | `skills/verification-before-completion`; `data/skills/validate-data` |
| `pm-gate` | KW operations `change-request` | `operations/skills/change-request` |
| `pm-decide` | KW operations `risk-assessment`; SCI `scientific-critical-thinking` | `operations/skills/risk-assessment`; `skills/scientific-critical-thinking` |
| `pm-resume` | KW productivity `memory-management` | `productivity/skills/memory-management` |
| parallel dispatch idea | SP `dispatching-parallel-agents` | `skills/dispatching-parallel-agents` (only as reading; A2A replaces the mechanism) |
Do **not** add a dispatch manual: the engine provides `skills/a2a`.

### researcher (`researcher_exp`)
| Slot | Public reference | Path |
|---|---|---|
| `rs-literature-search` | SCI `literature-review`, `research-lookup`, `citation-management`, `paper-lookup`; KW enterprise-search `search-strategy`, `knowledge-synthesis` | `skills/…`; `enterprise-search/skills/…` |
| `rs-codebase-trace` | KW engineering `architecture`, `debug` | `engineering/skills/…` |
| `rs-risk-to-choices` | KW operations `risk-assessment`; SP `brainstorming` | |
| (exists) `cite-sources` | — | already in researcher |

### test_plan_builder
| Slot | Public reference | Path |
|---|---|---|
| `tpb-design-experiment` | SCI **`experimental-design`** (design before data: randomise, block, lay out treatments); SCI **`statistical-power`** (sample size, minimum detectable effect) | `skills/experimental-design`, `skills/statistical-power` |
| `tpb-kpi-measurable` | KW data `statistical-analysis`; SCI `uncertainty-and-units` | |
| `tpb-bounds` | KW engineering `testing-strategy`; KW operations `risk-assessment` | |
| `tpb-resource-estimate` | KW operations `capacity-plan` | |
| `tpb-plan-template` | AS `doc-coauthoring` (structure workflow) | |
| (method QA, if regulated) | SCI `analytical-method-validation` (ICH/USP/ISO 17025) | only if the company's tests fall under these |

### recipe_tuner
| Slot | Public reference | Path |
|---|---|---|
| `rt-sim-validate` | SCI `statistical-analysis`, `uncertainty-and-units` | |
| `rt-regression` | SP `test-driven-development`; KW engineering `testing-strategy` | |
| `rt-optimise` (optional) | SCI **`pymoo`** (constrained, multi-objective optimisation); SCI `scikit-learn` | |
| `rt-engineering` | SP `verification-before-completion`, `systematic-debugging` | |
| `rt-config-adapter` | — (company-specific) | |

### exp_runner
| Slot | Public reference | Path |
|---|---|---|
| `xr-submit` | KW operations `runbook` (exact commands, rollback) | `operations/skills/runbook` |
| `xr-node-diagnose` | KW engineering `debug`, `incident-response` (triage part); SP `systematic-debugging` | |
| `xr-prepare-round` | SP `verification-before-completion` | |
| scheduler, preflight | — (company cluster) | |

### analyzer
| Slot | Public reference | Path |
|---|---|---|
| `ana-sanity` | KW data **`explore-data`**, **`validate-data`**; SCI `exploratory-data-analysis` | |
| `ana-kpi-compare` | KW data `statistical-analysis`; SCI `statistical-analysis`, `statsmodels`, `uncertainty-and-units` | |
| `ana-figures` | SCI **`scientific-visualization`**, `matplotlib`, `seaborn`; KW data `data-visualization`, `create-viz` | |
| `ana-hypotheses` | SCI **`hypothesis-generation`** (rival explanations, discriminating predictions), `scientific-critical-thinking` | |
| `ana-format-adapters` | SCI `polars`, `zarr-python`, `dask`, `vaex` (large data) | |

### reporter (`reporter_exp`)
| Slot | Public reference | Path |
|---|---|---|
| `rx-templates` | AS `internal-comms`, `doc-coauthoring`; KW operations `status-report` | |
| `rx-source-trace` | SCI `scientific-writing` (evidence provenance, consistency checks) | |
| `rx-docx` / `rx-pptx` / `rx-xlsx` | AS `docx`, `pptx`, `xlsx` (pptx already vendored as `reporter-pptx`) | rename with the `rx-` prefix: account-level skills with the same name exist |
| `rx-figures` | SCI `scientific-visualization` | |
| peer check before Gate C | SCI `peer-review` (claim–evidence checks) | optional |

### data_cleaner
| Slot | Public reference | Path |
|---|---|---|
| `dc-change-record` | KW operations `change-request`, `runbook` | |
| `dc-eligibility` | KW operations `compliance-tracking` | |
| `dc-digest` | SCI `exploratory-data-analysis` | |

### chief_of_staff
| Slot | Public reference | Path |
|---|---|---|
| `cos-brief` | KW operations `status-report`; AS `internal-comms`; KW productivity `task-management` | |
| `cos-triage` | KW operations `process-optimization` | |

---

## 3. What no public skill covers (must come from inside the company)
1. Config formats and the simulator / mock runner (recipe_tuner).
2. Cluster scheduler, preflight and node diagnostics (exp_runner).
3. Output-format readers and KPI pipelines (analyzer).
4. Report templates, brand and **confidentiality policy** (reporter, researcher query sanitising).
5. Messaging connector for external replies (chief_of_staff).
6. Internal code search / document search (researcher).

## 4. Notes on using public skills inside A2A
- KW skills are written as plugin skills (some reference `/commands` or connectors like `~~data warehouse`). Strip the connector placeholders in the overrides section and point to company tools.
- SCI skills often say "install X with pip/uv". Overrides: "dependencies are preinstalled; if missing, `reply --type question`".
- SP skills assume a coding session with a human (e.g. `brainstorming` asks the user questions). In a worker, turn "ask the user" into `a2a reply --type question`.
- AS `docx` / `pptx` / `xlsx` call helper scripts and LibreOffice. Machine paths go in `vars`, never inline (reporter already does this).
