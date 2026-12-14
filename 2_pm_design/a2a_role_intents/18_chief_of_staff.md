# Role intent: `chief_of_staff` (cross-project morning brief; P3)

## 1. Purpose
- **Does:** Reads the status files of **all** projects (`STATE.json`, `JOB_TRACKER.json`, `OPEN_QUESTIONS.md`, `approvals/`, plus the engine's run index) and produces one morning brief. The brief lists what waits on the human, sorted by wait time × how much it blocks: gates pending more than 24 h, STALE/FAILED jobs nobody handled, external replies awaited, and PMs silent for more than 48 h. It also routes external replies to the right project as events.
- **Does not:** Make decisions for any PM, dispatch work, retry jobs, fix project state, read raw data or logs, guess `question_id` matches, or carry content from one project into another.
- **Why it might not be a role at first:** Most of this is deterministic. **Build it as a script first** (`cos_brief.py`) run by the scheduler, and make it a role only when the brief needs judgment (for example, interpreting inconsistent states).

## 2. Position in the flow
| | |
|---|---|
| Stage | outside the projects; daily schedule |
| Called by | scheduler (script mode); `a2a call chief_of_staff` from the human's top pane (role mode) |
| Calls | `[]` |
| Inputs | list of project roots (`REGISTRY.yaml`), engine `state/runs.jsonl`, `a2a list --active` |
| Writes | its own run `work/` only; external replies → `a2a notify --project <root> --source cos --file <reply.md>` |
| Source spec | `agent_role_specs/01_chief_of_staff.md` |

A2A note: A2A teams are per project and there is no cross-project top pane. This role is read-only, so that limit does not matter. Writing into a project happens only through `a2a notify`, which replaces "append to events/inbox.jsonl".

## 3. Creation route
**Script first** (`cos_brief.py` in a small utilities repo, or in pm `tools/`). Later, **B (`a2a new-role chief_of_staff`)** with the script as a tool.

## 4. `role.yaml` draft (role mode)
```yaml
name: chief_of_staff
version: 1
purpose: >
  Builds a cross-project morning brief of what waits on the human (gates, stale jobs, external replies, silent PMs) from
  status files only, and routes external replies to projects via a2a notify. Does not decide, dispatch, or fix anything.
can_call: []
vars:
  registry: null               # path to REGISTRY.yaml listing project roots  [user]
runtime:
  default: {agent: claude, model: haiku}    # inconsistent states needing judgment: --model sonnet
  fallbacks: [{agent: claude, model: sonnet}]
  allowed_agents: [claude, cursor, opencode]
  permission_mode: auto
verify:
  - tools/check_brief.py {work}   # every item links to a file; no content copied across projects
memory: {read: [LESSONS.md, memory/], write_during_run: false}
limits: {max_feedback_rounds: 2, idle_alert_min: 15}
```

## 5. `ROLE.md` outline
1. Run `cos_brief.py --registry {registry}` to get a structured summary (no raw data).
2. Sort the action-required items; put gates over 24 h at the top and mark unhandled STALE/FAILED jobs in red.
3. Write `work/brief-<date>.md`: short lines, a link for each item, no inference.
4. External replies: match `question_id`. If there is no match, set it to `null` and let the PM decide. Then `a2a notify` the project.
5. Report token usage per project from `a2a usage --since <yesterday>` (optional).

## 6. Skill slots  **[user]**
| Slot | Must do | Internal skill | Public reference |
|---|---|---|---|
| `cos-brief` | Fixed brief template; short, linked, no inference | **company stand-up / brief format** | operations `status-report`; anthropics `internal-comms`; knowledge-work `productivity` `task-management` |
| `cos-reply-capture` | Pull replies from the company messaging tool, store raw text, match question_id | **company mail/chat connector (MCP)** | — |
| `cos-triage` | Rank by wait × blocking | | operations `process-optimization` (bottleneck framing) |

## 7. Lessons to seed
- When a reply does not match a `question_id`, write `null`; never guess.
- When a project's state looks wrong, report both values to the human; never fix the project.

## 8. Eval seed tasks
1. Two fake projects, one gate pending 30 h. Expected: it is at the top of the brief with a link.
2. Negative: a reply with no matching id. Expected: `null` and routed to the PM.

## 9. Open questions for the user
- Which messaging system (mail, chat) holds R&D and customer replies, and is there an approved connector?
