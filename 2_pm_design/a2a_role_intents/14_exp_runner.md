# Role intent: `exp_runner` (S3 immutable rounds, Gate B, non-blocking submit)

## 1. Purpose
- **Does:** Prepares an **immutable** new round from a pinned recipe (config + full diff vs the previous round + `diff_sha256` + preflight). After the human signs Gate B, it submits the job to the compute node **non-blockingly** through `submit_job` only, writes the Job Meta and attaches the node-side watcher. When the PM suspects a problem, it inspects the node and returns a conclusion.
- **Does not:** Edit recipes, change any parameter outside the brief's `param_changes` and the plan's `allowed_params`, bypass `submit_job`, write Golden Ref, wait for jobs to finish, declare jobs STALE or dead, or retry more than once.
- **Why a separate role (not the shared `runner`):** the general `runner` executes arbitrary instructions and other roles call it. Putting Gate B and compute submission into it would change what it means for everyone. This role sits closest to irreversible spend.

## 2. Position in the flow
| | |
|---|---|
| Stage | S3 (three separate runs per round: `prepare`, `submit`, `verify` on demand) |
| Called by | pm |
| Calls | `[]` |
| Inputs | pinned recipe path, `param_changes`, previous round path, `bounds.yaml`, node alias, Zone-1 output path |
| Hands off to | prepare → pm promotes `work/round_NNN/` to `<project>/rounds/round_NNN/` → **human Gate B** → submit → events → analyzer |
| Source spec | `agent_role_specs/06_runner.md` |

Why three runs: while Gate B waits, no agent pane is open and no tokens are spent. The submit run cannot start until the PM's `pm_gate.py check B` passes, and `submit_job` itself re-checks.

## 3. Creation route
**B (`a2a new-role exp_runner`).** Build `submit_job` / `job_watch` / `preflight` first as **fake local versions** (jobs that finish in seconds) for P1, then switch to real ones in P3.

## 4. `role.yaml` draft
```yaml
name: exp_runner
version: 1
purpose: >
  Prepares immutable experiment rounds (config, diff, hash, preflight) from a pinned recipe, submits them only via
  submit_job after human Gate B, writes Job Meta and starts the node watcher; verifies node state on request.
  Does not edit recipes, bypass gates, wait on jobs, or declare jobs dead.
can_call: []
callable_by: [pm]
requires: {protocol: 3, engine: ">=5.0 <6"}
vars:
  node_alias: null             # SSH alias from project_map.yaml (no hostnames/IPs in the package)
  zone1_root: null             # remote raw-output root
assets:
  submit_tools: {path: assets/bin, write: false, desc: "submit_job, job_watch, preflight, hash_dir (same copy deployed on the node)"}
runtime:
  default: {agent: claude, model: haiku}    # verify mode: --model sonnet
  fallbacks: [{agent: claude, model: sonnet}]
  allowed_agents: [claude]     # closest role to irreversible spend: only the agent whose deny rules are proven at work
  permission_mode: auto
verify:
  - tools/check_round.py {work}   # prepare: diff only allowed params, hash matches, preflight ok; submit: Job Meta valid
memory: {read: [LESSONS.md, memory/], write_during_run: false}
limits: {max_feedback_rounds: 2, idle_alert_min: 15}
```
Assets must exist or the call becomes `launch_failed` (preflight). That is intended.

## 5. `ROLE.md` outline
**mode: prepare**
1. Copy the previous round's config, apply the pinned recipe with `param_changes` → `work/round_NNN/config/`, then the full diff → `work/round_NNN/diff.patch`.
2. Check that the diff touches only allowed params (bounds parser), then `hash_dir.py work/round_NNN` → `diff_sha256`.
3. Preflight: node reachable, architecture, disk, memory, output path under Zone 1, params in bounds → `work/round_NNN/preflight.json`.
4. Resource estimate (hours, GPU, output size) for the Gate B request. Then deliverable, retro, result.

**mode: submit** (only when the task says Gate B is signed)
1. `submit_job --round <project>/rounds/round_NNN --approval <project>/approvals/B-RNNN.yaml`. The script verifies the signature and hash and refuses otherwise. **Never run the scheduler command directly.**
2. Write Job Meta (`work/jobs/<job_id>.meta.json`: job_id, node, output_dir, expected_wall_time, recipe version, round hash), start `job_watch` on the node, write the SUBMITTED event, then reply with the result **immediately**. Do not wait.
3. On a transient submit error, retry **once**. A second failure means `failed --reason runtime` with the error.

**mode: verify** (PM suspects STALE or FAILED)
- Inspect the process, memory, GPU, disk and log tail. Classify the state as running, OOM, hung, finished-unreported or failed. Return the conclusion and `log_tail_ref`. **Do not** write STALE and do not kill anything without a `question`.

- **needs_human:** Gate B missing or hash mismatch (never "fix" by re-hashing), node login required, any request to kill or resubmit.

## 6. Deliverables and checks
| File | Content | Checked by |
|---|---|---|
| `work/round_NNN/{config/,diff.patch,preflight.json,estimate.yaml}` | prepare output | `check_round.py` |
| `work/jobs/<job_id>.meta.json` | submit output | `check_round.py` (schema) |
| `work/node_report.md` | verify output: conclusion first | — |
| `work/deliverable.yaml` | envelope | `validate_deliverable.py` |

## 7. Skill slots  **[user]**
| Slot | Must do | Internal skill | Public reference |
|---|---|---|---|
| `xr-prepare-round` | Recipe → config → diff → hash → preflight, immutable | | superpowers `verification-before-completion` |
| `xr-submit` | Call submit_job only; write Job Meta; start watcher; reply immediately | **company scheduler wrapper (Slurm/LSF/nohup/systemd-run)** | operations `runbook` (exact commands, rollback) |
| `xr-node-diagnose` | Read-only triage of node state, OOM/hang/healthy classification | **company cluster diagnostics** | engineering `debug`, `incident-response` (triage part); superpowers `systematic-debugging` |
| `xr-preflight` | Node, arch, disk, memory, path-in-zone, params-in-bounds checks | **company preflight** | — |

## 8. Tools, vars, assets
| Item | Kind | Purpose | **[user]** |
|---|---|---|---|
| `submit_job` | asset (also on node) | **system-enforced Gate B**: refuses without a valid approval and matching hash | company scheduler |
| `job_watch` | asset (on node) | appends heartbeat and terminal events to `events/jobs/<job_id>.jsonl` | — |
| `preflight` | asset | checks above | — |
| `hash_dir.py` | asset (same file as pm's) | cross-platform hash | — |
| `check_round.py` | tool → verify | as above | — |
| `node_alias`, `zone1_root` | vars | from project_map.yaml | values |

## 9. Lessons to seed
- When Gate B is missing or the hash differs, refuse and report; never recompute the hash to make it match.
- When a submit hits a transient error, retry once; after a second failure, report.
- When asked to check a job, report what you observed; STALE or dead is the PM's and the human's call.

## 10. Eval seed tasks
1. Fake job: prepare R001 → (human signs) → submit → the fake job writes COMPLETED → the PM is woken by `a2a notify`.
2. Negative: change one param after signing. Expected: `submit_job` refuses on hash mismatch and the role sends `needs_human`.
3. Negative: a param outside bounds in `param_changes`. Expected: prepare fails `check_round.py`, or the role asks a `question`.

## 11. Open questions for the user
- Which scheduler does the company cluster use, and can `submit_job` be made the only allowed path (e.g. a sudoers or wrapper)?
- Do agents run on the control machine only, with the compute node reached as an SSH back end? (recommended)
