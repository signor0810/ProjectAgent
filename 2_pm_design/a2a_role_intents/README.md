# A2A role intents for the PM experiment framework

These are the plans for building the PM framework (S0–S6 experiment loop, Gates A–D) as **A2A role packages**. The roles themselves are built **inside the company** by a Claude Code session, using company skills. This folder gives that session the intent, the contracts and the rules.

Targets: A2A engine 5.0.0 / protocol 3 (`D:/Project/a2a/base/docs_v3/claude/ARCHITECTURE_v3.html`). Design source: `../agent_role_specs/00–09`, `../PM_a2a_plan.html` (12-06, partly superseded; see the review).

## Files

| File | For whom | What |
|---|---|---|
| `00_REVIEW_pm_design_vs_A2A_V5.md` | you | What V5 changed in the 12-06 plan, what is now wrong, remaining risks, decisions |
| `00_BUILD_NOTES_for_claude_code.md` | **company Claude Code (read first)** | PM-framework specifics on top of `<a2a_base>/create_role_guide.md` (which holds the generic A2A rules): start prompt, removed commands, PM contracts, open PM decision, build order |
| `00_SHARED_CONTRACTS.md` | builder + all roles | Who writes what, task front matter, `deliverable.yaml`, Ledger, STATE, Gates, `bounds.yaml`, events via `a2a notify` |
| `00_SKILLS_CATALOG.md` | you (choose) + builder | Skill slots per role with verified public references and links; what must come from inside the company |
| `_TEMPLATE_role_intent.md` | anyone | Blank intent for future roles |
| `10_pm.md` | builder | PM as a role the human calls with `a2a call pm`, one run per round |
| `11_researcher.md` | builder | S0 (as `researcher_exp`) |
| `12_test_plan_builder.md` | builder | S1, Gate A proposer |
| `13_recipe_tuner.md` | builder | S2 recipes + sim validation |
| `14_exp_runner.md` | builder | S3 prepare / submit / verify, Gate B |
| `15_analyzer.md` | builder | S4 diagnosis |
| `16_reporter.md` | builder | S6 + routine reports (as `reporter_exp`), Gate C draft-only |
| `17_data_cleaner.md` | builder | Gate D cleanup proposals (P3) |
| `18_chief_of_staff.md` | builder | Cross-project brief, script first (P3) |

Every intent has the same sections: **Purpose (does / does not / why a role)** → position in flow → creation route → `role.yaml` draft → `ROLE.md` outline → deliverables and checks → **skill slots [you fill in the internal skill]** → tools, vars and assets → lessons to seed → eval seed tasks → open questions.

## How to use at the company

1. Copy this folder, plus `../agent_role_specs/` for the detailed source specs, to the company machine.
2. Answer the decisions in `00_REVIEW…md` §5.
3. For each role, fill the "Internal skill" column in its intent (and in `00_SKILLS_CATALOG.md`).
4. Open Claude Code in `<roles_root>` and say (see `00_BUILD_NOTES_for_claude_code.md` §0):
   > 請依照 `<a2a_base>/create_role_guide.md` 建立角色 `<x>`（草稿：`<this folder>/1N_<x>.md`；另讀 `<this folder>/00_BUILD_NOTES_for_claude_code.md` 與 `00_SHARED_CONTRACTS.md`），在 `<skills path>` 中尋找相應的 skills，並確保 `<特定功能>` 能實現。

   The guide makes the session show its plan (files, skills, verify scripts, acceptance table) before writing anything.
5. Build in order (build notes §6): contracts → pm → researcher_exp → test_plan_builder → exp_runner (fake jobs) → analyzer = **P1 walking skeleton**, one toy round S0→S5. Then recipe_tuner and reporter_exp (P2), then data_cleaner and chief_of_staff (P3).
6. After a few real runs of a role: `a2a history <role>` → review session with `ROLE_REVIEW.md` → version +1.

## Flow at a glance

```
human (top pane in project root, no role)
  │  a2a call pm --file a2a_tasks/R<NNN>_round.md --var project_root=<abs>   (one run per round)
  │  answers PM questions / Gates: a2a send <pm_run> --type answer … ; end of round: a2a close <pm_run> --verdict accepted
  └─ pm (own pane, depth 1) ── workers at depth 2, always --from-run <pm_run>
          │  task files a2a_tasks/B-<round>-<seq>-<role>.md   (7 sections + front matter)
          ├─ S0  a2a call researcher_exp     → summary/risks/KPI candidates → human consensus (LAB_NOTEBOOK)
          ├─ S1  a2a call test_plan_builder  → TP vN + kpi.yaml + bounds.yaml → promote → GATE A (human signs)
          ├─ S2  a2a call recipe_tuner       → recipe vN + sim_report         → promote .skills/recipes/   (skip if a recipe fits)
          ├─ S3  a2a call exp_runner prepare → round_NNN + diff hash          → promote rounds/ → GATE B (human signs)
          │      a2a call exp_runner submit  → submit_job (refuses w/o B) → Job Meta → reply at once
          │      … job runs on node … job_watch → event_bridge → a2a notify --pane <PM pane> → PM wakes
          ├─ S4  a2a call analyzer           → sanity, kpi_table, diagnosis
          ├─ S5  PM frames options → human decides → LAB_NOTEBOOK → next round / loop to S3, S2, S1
          └─ S6  a2a call reporter_exp       → draft + sources → GATE C → publish
   side: data_cleaner → GATE D → cleanup.sh ;  chief_of_staff (script) → morning brief, a2a notify replies
   every accept: accept_run.py → deliverables/ + Ledger(run_id, role_version) → a2a close --verdict accepted [--save-eval]
```
