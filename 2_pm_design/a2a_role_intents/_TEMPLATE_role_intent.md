# Role intent: `<role_name>`  (template)

> Fill this in for any new role. The builder (Claude Code) follows `00_BUILD_NOTES_for_claude_code.md`.
> Sections marked **[user]** are yours to complete with company resources. The rest is a design decision, so change it only on purpose.

## 1. Purpose
- **Does:** <one sentence: what it produces, for whom>
- **Does not:** <the nearest things it must refuse to do, so it does not overlap other roles>
- **Why a role and not intern:** <recurring work? fixed tools or checks? rules that must not be broken?>

## 2. Position in the flow
| | |
|---|---|
| Stage | S? |
| Called by | pm (or: anyone in team) |
| Calls (`can_call`) | `[]` / `[x, y]` |
| Typical inputs | absolute paths given in the task file |
| Hands off to (via pm) | <next role or human gate> |
| Source spec | `agent_role_specs/0X_<name>.md` |

## 3. Creation route
A (intern first → `a2a promote`) or B (`a2a new-role`), and why.

## 4. `role.yaml` draft
```yaml
name: <role_name>
version: 1
purpose: >
  <Does …>. <Does not …>.
can_call: []
# callable_by: [pm]          # never "master"
workspace: <set by machine>  # outside the package
requires: {protocol: 3, engine: ">=5.0 <6"}
vars: {}                     # name: default (no machine paths baked in; null if unknown)
assets: {}
mcp: {config: mcp.json}      # only if needed
runtime:
  default: {agent: claude, model: <tier>}
  fallbacks: []
  allowed_agents: [claude, cursor, opencode]
  permission_mode: auto
verify:
  - tools/check_<x>.py {work}
memory: {read: [LESSONS.md, memory/], write_during_run: false}
limits: {max_feedback_rounds: 2, idle_alert_min: 15}
```

## 5. `ROLE.md` outline
1. Responsibilities (bullets)
2. Steps (numbered; name the skill or tool used at each step)
3. Deliverables (files under `work/`, plus `work/deliverable.yaml`)
4. Completion conditions (tickable)
5. Guardrails
6. Stop and `question` when … / `needs_human` when …

## 6. Deliverables and checks
| File | Content | Checked by |
|---|---|---|

## 7. Skill slots  **[user: pick the internal skill for each]**
| Slot (prefix-name) | Must do | Internal skill chosen | Public reference |
|---|---|---|---|

## 8. Tools, vars, assets, MCP
| Item | Kind | Purpose | **[user]** company value |
|---|---|---|---|

## 9. Lessons to seed (LESSONS.md)
- When X, do Y. (source: spec §…)

## 10. Eval seed tasks
1. <happy path>
2. <edge / negative case>

## 11. Open questions for the user
- …
