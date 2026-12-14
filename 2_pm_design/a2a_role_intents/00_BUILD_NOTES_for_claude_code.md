# Build notes for the Claude Code that creates these roles (read this first)

> Audience: the Claude Code session **inside the company** that turns each `1N_<role>.md` intent in this folder into an A2A role package.
> **The generic A2A rules now live in one place: `<a2a_base>/create_role_guide.md`.** It covers the role.yaml fields, ROLE.md rules, how to pull skills from a folder, `verify:`, MCP/vars/assets, protocol limits, acceptance runs and the final checklist. Follow it for every role.
> This file keeps only what is specific to the PM experiment framework. When this file, the guide and the engine docs disagree, the order is: **engine docs > `create_role_guide.md` > this file**.
> `<a2a_base>` = the engine folder on the company machine; `<roles_root>` = the folder that holds role packages (see `a2a.config.yaml`).

---

## 0. How to start a role

Open Claude Code in `<roles_root>` and say:

> 請依照 `<a2a_base>/create_role_guide.md` 建立角色 `<role>`（草稿：`<this folder>/1N_<role>.md`；另讀 `<this folder>/00_BUILD_NOTES_for_claude_code.md` 與 `00_SHARED_CONTRACTS.md`），在 `<skills path>` 中尋找相應的 skills，並確保 `<特定功能>` 能實現。

- The intent's **skill slots** (§7 of each intent, plus `00_SKILLS_CATALOG.md`) tell the guide's §6 which skill to look for in `<skills path>`.
- The intent's **eval seed tasks** (§10 of each intent) are the trial tasks for the guide's §10 acceptance table.
- The intent's **deliverables and checks** (§6 of each intent) become the `verify:` tools.

---

## 1. Company machine (one time)

- Linux, csh aliases, Cursor CLI / OpenCode: follow `<a2a_base>/docs_v3/claude/INSTALL_company_linux.html`. Agents are configured by **command string** in `a2a.config.yaml` `agents.<key>.command_bin` because csh aliases are not visible to Python.
- Put `state/`, role workspaces and project folders on a **local disk**: not a network drive (O_EXCL locks) and not a cloud-sync folder.
- Machine paths for each role go in `a2a.config.yaml` `role_vars.<role>`, never in the package.

---

## 2. Creation route: commands removed on 2026-12-13

The intents were written for engine 5.0.0 before 2026-12-13. Three commands they mention no longer exist:

| Intent says | Do this instead |
|---|---|
| Route **A**: "intern first → `a2a promote <runs> --as <role>`" | Run intern on 2–3 realistic tasks (`a2a call intern --file …`) and accept the good runs. Then `a2a new-role <role>`, and in the guide's planning step have the session read those intern runs (`a2a history intern`) as extra material next to the intent. |
| Route **B**: `a2a new-role <role>` | Unchanged. |
| `a2a review-pack <role>` | `a2a history <role>`, then a review session with `<a2a_base>/ROLE_REVIEW.md`. |
| `a2a as pm` (PM as a role in the human's pane) | **Removed.** The top pane has no role; the PM is called with `a2a call pm` (§5). |

---

## 3. PM-framework contracts that every role must respect

These are on top of the guide. The guide's §9 says where extra fields may go; this is how the PM framework uses that room:

1. **Task files** keep the 7 Chinese sections from BASE_AGENT §8 verbatim. PM fields (`brief_id`, `round_id`, `gate`, `skills_pinned`…) go in the **YAML front matter**, as defined in `00_SHARED_CONTRACTS.md`. Never add new sections.
2. **result.md** keeps BASE_AGENT §9. Machine-checkable fields go in **`work/deliverable.yaml`** (schema in `00_SHARED_CONTRACTS.md`), listed in the result front matter `artifacts:`. Each role's `verify:` should validate its `deliverable.yaml`.
3. **Workers write only `<run>/work/`.** The PM promotes accepted output into project folders (`test_plans/`, `rounds/`, `.skills/recipes/`), and Gates sign the project copy. ("Promote" here is the PM copying files, not the removed `a2a promote` command.)
4. **Project-level versioned scripts** (recipes, KPI pipelines in the project's `.skills/`) are **not** role skills. Workers get them as absolute paths in the task file (`skills_pinned`). Never copy them into a role's `skills/`.
5. **Gates and irreversible steps** (Gate A–D, `submit_job`, publish, cleanup) stop with `needs_human`; a role never signs a Gate itself.
6. **External events** (job finished, node state) reach the PM only through `a2a notify --project <project> --source <src> …`. `exp_runner` replies right after submitting; it does not wait for the job.

---

## 4. Things to escalate (PM-specific, in addition to the guide's §9)

Stop and ask the user if an intent seems to need:
- a new message type, a scheduler, or a way to wake the PM other than `a2a notify`;
- per-project pinning of a role version. Today every project uses the latest commit; the workaround is `a2a install-role <repo> --name <role>_exp --ref <tag>`.

---

## 5. How the PM runs (decided 2026-12-14)

**PM is an ordinary role the human calls with `a2a call pm`, one run per round** (details in `10_pm.md` §2). What this means for the other roles:
- Workers run at depth 2 (always dispatched with `--from-run <pm_run>`). A worker that dispatches further reaches depth 3 = `max_depth`; nothing may go deeper.
- Job events reach the PM only if `a2a notify` is given `--pane <PM pane>`; without it the doorbell goes to the human's top pane.
- If the PM pane dies, recovery is `a2a retry <pm_run>`, not `a2a adopt`. Workers do nothing special; their doorbells go to the PM run.

---

## 6. Order of building (dependencies)

1. **Shared contracts** (`00_SHARED_CONTRACTS.md`): schemas and `hash_dir.py` first, because several roles validate against them.
2. **pm** (tools: state, gate, accept; no workers needed to smoke-test the tools).
3. **researcher** (upgrade the existing one or install an experiment copy) → **test_plan_builder** → **exp_runner** (fake `submit_job` first) → **analyzer**. This is the P1 walking skeleton: one toy round S0→S5.
4. **recipe_tuner**, **reporter** upgrade (P2).
5. **chief_of_staff**, **data_cleaner** (P3).

---

## 7. Extra checks per role (add to the guide's §11 checklist)

```
[ ] LESSONS.md seeded from the intent's "Lessons to seed"; memory/ has references only, nothing project-specific
[ ] verify: validates work/deliverable.yaml against 00_SHARED_CONTRACTS.md
[ ] every eval seed task in the intent was run and accepted (--save-eval)
[ ] negative test: a broken input makes verify fail, or the role asks a question instead of inventing
[ ] Gate / submit / publish / delete steps stop with needs_human
```
