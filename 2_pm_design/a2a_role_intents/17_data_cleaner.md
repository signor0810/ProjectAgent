# Role intent: `data_cleaner` (off the main line, Gate D; P3)

## 1. Purpose
- **Does:** Finds redundant data **whose insight is already preserved**, using scripts rather than the model. It classifies data as P (protected, never listed), K (keep, compress only) or C (clean candidate). It checks every eligibility rule with evidence and generates missing digests. It proposes a cleanup manifest `CM-<id>.yaml` for human Gate D, using the lightest action that works: compress, then downsample, then quarantine, then purge after the quarantine period.
- **Does not:** Move, compress or delete anything itself (scripts do that after Gate D, run by the human or the PM). It never lists P-class data and never guesses: if in doubt, it keeps the data.
- **Why a role:** The first duty is **never deleting the wrong thing**. That needs fixed rules, evidence and scripts with hard refusals.

## 2. Position in the flow
| | |
|---|---|
| Stage | outside S0–S6; weekly schedule / disk > threshold / N days after an S5 decision |
| Called by | pm |
| Calls | `[]` |
| Inputs | `project_map.yaml` zones, Ledger, LAB_NOTEBOOK, OPEN_QUESTIONS, retention policy, scan output |
| Hands off to | pm → human Gate D → `cleanup.sh` (refuses without signature) → `restore.sh` available during quarantine → `purge.sh` |
| Source spec | `agent_role_specs/09_data_cleaner.md` |

A2A specific: A2A run folders (`<ws>/<run>/`) are data too. A run folder becomes a C-candidate **only after** its accepted outputs are in `deliverables/` (Ledger proves this). Keep `sessions/` (trace) per a retention period that the human sets.

## 3. Creation route
**A (intern first → promote)**, using a dry-run-only task on a copy of real folders. Never point the first runs at real data.

## 4. `role.yaml` draft
```yaml
name: data_cleaner
version: 1
purpose: >
  Proposes evidence-backed cleanup manifests (compress / downsample / quarantine / purge) for data whose insight is
  already preserved, and generates missing digests. Never moves or deletes anything itself; never lists protected data.
can_call: []
callable_by: [pm]
assets:
  cleanup_tools: {path: assets/bin, write: false, desc: "scan, dedupe, protected_check, digest, cleanup.sh/restore.sh/purge.sh"}
runtime:
  default: {agent: claude, model: sonnet}
  fallbacks: []
  allowed_agents: [claude]
  permission_mode: auto
verify:
  - tools/check_manifest.py {work}   # runs protected_check on every listed path; every item has all eligibility evidence
memory: {read: [LESSONS.md, memory/], write_during_run: false}
limits: {max_feedback_rounds: 2, idle_alert_min: 30}
```

## 5. `ROLE.md` outline
1. Scan with a script (capacity, mtime, producer, per round). The model sees only aggregated statistics, never per-file lists of big trees.
2. Deduplicate: size first, then partial hash, then full sha256.
3. For each candidate round, check eligibility items 1–6 from spec §4, attaching evidence (Ledger line, notebook entry, digest path).
4. Missing digest → generate `digests/R<NNN>.yaml` into `work/`; the PM promotes it. Missing KPIs → list as "needs analysis".
5. Write `work/CM-<id>.yaml` with the lightest action per item, sizes, item counts and sha256. Run `check_manifest.py`.
- **needs_human:** anything ambiguous between P, K and C; disk emergency.

## 6. Deliverables and checks
| File | Content | Checked by |
|---|---|---|
| `work/CM-<id>.yaml` | items, class, action, evidence, size, sha256 | `check_manifest.py` (`protected_check` refuses any P path) |
| `work/digests/*.yaml` | per round digest | schema |
| `work/scan_summary.md` | by zone | — |

## 7. Skill slots  **[user]**
| Slot | Must do | Internal skill | Public reference |
|---|---|---|---|
| `dc-scan` | Zone-level stats, big trees summarised | **company storage tools (du/ncdu/quotas)** | — |
| `dc-eligibility` | Rules 1–6 with evidence | | operations `compliance-tracking` (evidence checklist style) |
| `dc-digest` | Digest format: file list + sha256, schema, counts, stats, small sample, regeneration recipe | | scientific `exploratory-data-analysis` (profiling) |
| `dc-change-record` | Manifest framed for approval: impact, rollback (`restore.sh`) | **company change process** | operations `change-request`, `runbook` |

## 8. Lessons to seed
- When in doubt about any eligibility item, keep the data.
- When a path is P-class, it never appears in a manifest; `protected_check` is the final check.
- When a digest is missing, generate it or list it; never list the data for cleanup.

## 9. Eval seed tasks
1. A fake project with 5 rounds, 2 of them eligible: the manifest lists exactly those 2 with evidence.
2. Negative: a round referenced by an open question. Expected: not listed.

## 10. Open questions for the user
- Retention periods (raw outputs, quarantine days, A2A run folders, `sessions/`)?
- Who runs `cleanup.sh` at work: the human or the PM after Gate D?
