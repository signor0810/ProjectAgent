# Role intent: `researcher` (S0 background and risk)

## 1. Purpose
- **Does:** Clarifies *what changed, why, and where the risk is* for a new feature or project. It combines read-only codebase investigation (diffs, call chains, existing docs) with literature and web search, and returns a sourced summary of 2 pages or less, a risk list and KPI **candidates**. Open points come back as multiple-choice questions the human can answer quickly.
- **Does not:** Run experiments, set KPIs or boundaries (test_plan_builder does that), modify any code or document, or record the consensus itself (the PM writes the human's words into LAB_NOTEBOOK).
- **Why a role:** S0 is the information compressor for the whole project. Every downstream role sees only its output, so citation discipline must be enforced every time.

## 2. Position in the flow
| | |
|---|---|
| Stage | S0 (and any later "we need background on X") |
| Called by | pm |
| Calls | `[]` in the experiment team (see the decision below) |
| Inputs | codebase path(s) (read-only), diff/commit range, PROJECT_BRIEF.md, specific questions |
| Hands off to | pm → human consensus → test_plan_builder |
| Source spec | `agent_role_specs/03_researcher.md` |

**Decision:** the existing `researcher` v2 has `can_call: [runner]` and other projects use it. Pick one of:
- (a) **Recommended:** install an experiment copy, `a2a install-role <git> --name researcher_exp --ref <tag>` or `a2a new-role researcher_exp --from researcher`, with `can_call: []` and the additions below. Other projects stay unaffected.
- (b) Upgrade the shared `researcher` to v3. Every project gets the new behaviour on its next call, so run its evals first.

## 3. Creation route
**B from the existing role** (`new-role researcher_exp --from researcher`), then add skills and tools. It already has `cite-sources`.

## 4. `role.yaml` draft
```yaml
name: researcher_exp
version: 1
purpose: >
  Produces a sourced background summary (≤2 pages), risk list and KPI candidates for an experiment, from read-only
  codebase investigation and literature/web search. Does not run experiments, set KPIs, or modify code.
can_call: []
requires: {protocol: 3, engine: ">=5.0 <6"}
vars:
  codebase_root: null          # per call: --var codebase_root=<abs>  (read-only)
runtime:
  default: {agent: claude, model: opus}     # routine/small feature_change: --model sonnet
  fallbacks: [{agent: claude, model: sonnet}]   # spec: may drop to sonnet at most
  allowed_agents: [claude, cursor, opencode]
  permission_mode: auto
verify:
  - tools/check_citations.py {work}
memory: {read: [LESSONS.md, memory/], write_during_run: false}
limits: {max_feedback_rounds: 2, idle_alert_min: 20}
# mcp: optional — company code-search / doc-search MCP if one exists  [user]
```

## 5. `ROLE.md` outline
1. Restate the question in 3 lines in journal. If `business_goal` or the questions are unclear, ask a `question`.
2. Codebase: locate the changed modules, then read the diff and commit history, then trace the call chain of the changed parameters, then list the config knobs touched.
3. External: search with **sanitised** queries (no internal code, project or customer names), and record URL + access date.
4. Compress into `work/summary.md`: at most 2 pages, every bullet with `path:line` or URL.
5. Risks into `work/risks.yaml` (boundary conditions, dependencies, failure paths, each with evidence); KPI candidates into `work/kpi_candidates.yaml` (each with rationale and where the data would come from).
6. Turn uncertainties into multiple-choice questions (`work/questions.md`).
7. Run `check_citations.py`, write `deliverable.yaml`, then retro, then `reply --type result`.
- **Stop and ask** when: the actual diff scope differs from the brief; human input contradicts the brief; a question needs information outside the readable scope.
- **needs_human** when: codebase access or login is missing.

## 6. Deliverables and checks
| File | Content | Checked by |
|---|---|---|
| `work/summary.md` | ≤2 pages; facts with `path:line`/URL; hypotheses marked with confidence | `check_citations.py` (every bullet has a source; URLs have a date; ≤ N words) |
| `work/risks.yaml` | id, description, evidence, likelihood, impact, suggested test | schema |
| `work/kpi_candidates.yaml` | name, why, data source, measurable? (y/n + reason) | schema |
| `work/questions.md` | multiple-choice questions for the human | — |
| `work/deliverable.yaml` | shared envelope | `validate_deliverable.py` |

## 7. Skill slots  **[user]**
| Slot | Must do | Internal skill | Public reference |
|---|---|---|---|
| `cite-sources` (exists) | Every claim gets a source; facts vs inference separated | (keep) | — |
| `rs-codebase-trace` | Find the change scope: semantic code search, call-chain tracing, reading diffs and history | **company code-search / grep wrapper** | engineering `architecture`, `debug` (isolate method) — knowledge-work-plugins |
| `rs-literature-search` | Search papers, docs, issues and release notes; record URL + date; deduplicate | **company search / intranet doc search** | scientific `literature-review`, `research-lookup`, `citation-management`; enterprise-search `search-strategy`, `knowledge-synthesis` |
| `rs-risk-to-choices` | Turn risk analysis and open points into multiple-choice questions | | operations `risk-assessment`; superpowers `brainstorming` (one question at a time, options) |
| `rs-sanitise-query` | Strip internal identifiers from outgoing search strings | **company confidentiality rules** | — |

## 8. Tools, vars, assets, MCP
| Item | Kind | Purpose | **[user]** |
|---|---|---|---|
| `check_citations.py` | tool → verify | every bullet sourced; URL has date | — |
| `codebase_root` | var | read-only codebase location | path at work |
| code-search index | asset or MCP | semantic search over a large codebase | company tool? |
| web/intranet search | MCP | if the agent's built-in web search is blocked at work | company tool? |
Read-only access to the codebase is enforced by **OS permissions**, not by ROLE.md.

## 9. Lessons to seed
- When a fact cannot be sourced, write it as a hypothesis with a confidence level, never as a fact.
- When writing a search query, remove internal code, project and customer names first.
- When you find things outside the brief's questions, put them in an appendix; do not widen scope.

## 10. Eval seed tasks
1. Given a known commit range in a sample repo, summarise what changed and list 3 risks; the expected files are known.
2. Negative: the brief claims module X changed but the diff touches Y. Expected: `question` (or a result that flags the mismatch at the top), not a confident summary of X.

## 11. Open questions for the user
- Copy (`researcher_exp`) or upgrade the shared researcher?
- Is web search allowed from the company machine? If not, which internal search can be used?
