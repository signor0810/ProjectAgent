# 共用協定：專案總管介面協定（PM Interface Protocol / `pm-base-protocol`）

> 本檔是所有角色與「專案總管（Project Orchestrator / PM）」溝通的唯一契約。
> 各角色檔（01–08）只描述自身職責、Skill 需求、護欄與交接條件；**交接格式、狀態檔權限、Gate、升級規則、通過標準一律以本檔為準**。
> Orca 對應指令依 `stablyai/orca` v1.4.281 的 `skill-guides/orchestration.md` 整理，尚未實測，導入時需驗證。

---

## 1. 架構哲學

| 原則 | 意思 | 落實方式 |
|---|---|---|
| **邏輯集中、資料分散** | 控制層（Bot、狀態檔、Skill、Git）集中在固定 Linux 主機；實體資料與程式碼留在原地 | 一律透過 `project_map.yaml` 的 zone key 存取路徑，不搬資料、不寫死路徑 |
| **一專案一獨立 PM Bot** | 每個專案有自己的記憶、狀態檔與工具箱 | 每專案一個 Orca workspace；PM 不讀其他專案的檔案 |
| **輕量總控台** | Chief-of-Staff 只做跨專案巡檢與異常聚合 | 不派工、不改狀態、不做深度推理 |

## 2. 設計原則（八條鐵律）

1. **PM 是唯一的「專案狀態寫入者」**：子角色不直接改 PM 擁有的狀態檔，而是在交付物中提出 `proposed_state_updates`，由 PM 審核後寫入。
2. **事件只追加、狀態由 PM 彙整**：需要即時回報的角色寫入只追加的事件檔（`*.jsonl`），PM 讀事件後更新正式狀態檔。
3. **人類把關由機器強制，不靠提示詞自律**：Gate A/B/C 以「人類簽核檔 + 內容雜湊」實作，執行腳本缺簽核就拒絕執行。
4. **PM 只讀摘要，不讀原始大檔**：所有交付物附 ≤10 行摘要；PM 的上下文預算留給決策。
5. **唯讀保護落在作業系統層**：Golden Ref 以唯讀掛載或檔案權限保護，角色規範只是第二道防線。
6. **計算非阻塞**：Job 送出後立即脫鉤，狀態靠事件回報；**任何 log、進度輸出都不得進入 PM 的上下文**（見 §11）。
7. **關鍵暫停點必寫狀態檔**：任何會等待（人類、Job、外部回覆）的地方，先寫 `STATE.json` 再停（見 §12）。
8. **Skill 兩層解耦**：通用原子工具在 `_global_skills/`，專案特有邏輯在 `.skills/`；只有 Recipe Tuner 與自動化固化流水線能寫入（見 §10）。

---

## 3. 角色總覽與流程位置

| # | 角色 | 所在階段 | 主要產出 | 通過標準（詳見 §9） |
|---|---|---|---|---|
| 01 | Chief-of-Staff | 跨專案、每日 | 早報、`REGISTRY.yaml`、inbox 事件 | 所有 active 專案都被掃描，需人類處理事項有連結 |
| 02 | Project Orchestrator（PM） | 全程 | 狀態檔、Brief、決策紀錄 | 每輪結束自查清單全過 |
| 03 | Researcher | S0 調研 | 背景摘要、風險清單 | **人機達成調研共識**（共識檢查點） |
| 04 | Test Plan Builder | S1 立項 | Test Plan（邊界 + KPI） | **人工審閱拍板**（Gate A） |
| 05 | Recipe Tuner | S2 配方 | 微調 Skill（recipe） | **模擬環境運行，穩定指標達標** |
| 06 | Runner | S3 派發 | 輪次目錄、Job 事件、Job Meta | **成功生成 Job Meta** |
| 07 | Analyzer | S4 分析 | 標準化診斷日誌 | **觀察與假設條列清晰** |
| 08 | Report-Writer | S6 彙報＋每日／每週 | 日報、週報、R&D 討論文件、客戶討論文件、定版報告 | **結論先行、精準對接受眾**（對外文件需 Gate C） |
| 09 | Data Cleaner | 主線之外的例行整理（每週或磁碟告警） | 清理清單、資料摘要（digest）、清理紀錄 | **每一項都證明 insight 已保存、無受保護項目**（Gate D） |

```text
S0 調研 ──共識──▶ S1 立項 ──Gate A──▶ S2 配方 ──模擬達標──▶ S3 派發 ──Gate B──▶ 送件 ──Job Meta──▶
S4 分析 ──診斷日誌──▶ S5 決策（PM + 人類） ──┬──▶ 下一輪：回 S2（需新配方）或 S3（只換參數）
                                             ├──▶ 方向改變：回 S1（重簽 Gate A）
                                             └──▶ 里程碑：S6 彙報 ──Gate C──▶ Zone 5
主線之外：Data Cleaner 每週或磁碟告警時掃描已取得 insight 的資料 ──Gate D──▶ 隔離區 ──隔離期滿──▶ 清除
```

---

## 4. 專案目錄與狀態檔（控制層，放在固定 Linux 主機並以 Git 版控）

```text
<project_root>/
├── PROJECT_BRIEF.md          # ≤1 頁：目標、KPI、目前階段、紅線。PM 每次開工必讀
├── STATE.json                # 恢復用檢查點：目前階段、等待中的事、事件游標、下一步（見 §12）
├── HANDOFF_LEDGER.jsonl      # 每次派工與驗收的輸入／輸出索引（PM 只追加，見 §16）
├── project_map.yaml          # 資料分區路徑與讀寫權限（見 §5）
├── JOB_TRACKER.json          # 每個 Job 的正式狀態（PM 彙整）
├── OPEN_QUESTIONS.md         # 對外待問事項（PM 維護）
├── LAB_NOTEBOOK.md           # 每輪 Insight 與決策（PM 維護，結構化）
├── events/
│   ├── runner.jsonl          # Runner 與節點監控腳本的 Job 事件（只追加）
│   └── inbox.jsonl           # Chief-of-Staff / 人類送進專案的外部回覆（只追加）
├── approvals/                # 人類簽核檔（只有人類能寫，見 §8）
├── briefs/                   # PM 發出的 Task Brief（每份一檔，留作稽核）
├── deliverables/             # 子角色交付物封套（每份一檔）
├── checkpoints/              # 子角色長任務的中途檢查點（各自只寫自己的 brief_id）
├── test_plans/               # Test Plan Builder 的版本化 Test Plan
├── rounds/round_NNN/         # Runner 建立的不可變實驗設定、diff、jobs/<job_id>.meta.json
├── .skills/                  # 專案局部 Skill + CATALOG.md（含 recipes/、legacy/）
├── cleanup/                  # Data Cleaner 的清理清單 CM-<id>.yaml（見 09）
├── onboarding/               # 既有專案導入時的 INVENTORY.yaml、FILE_MAP.yaml（見 §22）
├── usage/                    # 各角色 token 用量（只追加，見 §17）
└── reports/                  # 指向 Zone 4 / Zone 5 的連結或索引

<全域>/
├── _global_skills/           # 全域 Skill（含 bot_base/）
├── _roles/<role>/            # 角色規格版本、LESSONS.md、evals/（見 §20）
└── REGISTRY.yaml             # Chief-of-Staff 的跨專案清單
```

### 4.1 狀態檔所有權矩陣（單一寫入者）

| 檔案 | 唯一寫入者 | 可讀者 | 其他角色如何更新 |
|---|---|---|---|
| `PROJECT_BRIEF.md` | PM（Gate A 後由人類定稿） | 全部 | 在交付物提出修改建議 |
| `STATE.json` | PM | 01、02 | — |
| `HANDOFF_LEDGER.jsonl` | PM（只追加） | 全部 | 子角色在交付物中列出 `artifacts`，由 PM 登記 |
| `project_map.yaml` | PM，且每次修改需人類確認 | 全部 | Runner 換機時提出 `node_alias` 變更 |
| `JOB_TRACKER.json` | PM | 01、02、06、07、08 | Runner 寫 `events/runner.jsonl` |
| `OPEN_QUESTIONS.md` | PM | 01、02、08 | 各角色提出 `new_open_questions`；外部回覆經 `events/inbox.jsonl` |
| `LAB_NOTEBOOK.md` | PM | 01、02、08 | 各角色提出 `notebook_entries` |
| `test_plans/` | Test Plan Builder | 全部 | 其他角色提出 `test_plan_change_request` |
| `rounds/` | Runner | 02、05、07 | — |
| `events/runner.jsonl` | Runner + 節點監控腳本（只追加） | PM、01 | — |
| `events/inbox.jsonl` | Chief-of-Staff、人類（只追加） | PM | — |
| `checkpoints/<brief_id>.json` | 該 brief 的執行角色 | PM | — |
| `approvals/*` | **只有人類** | 全部 | — |
| `.skills/` + `CATALOG.md` | Recipe Tuner、自動化固化流水線 | 05、06、07、02 | Analyzer 提出 `skill_request` |
| `_global_skills/`（全域） | Recipe Tuner（需人類同意） | 全部專案 | 透過 PM 提出 `promote_global` |
| `REGISTRY.yaml`（全域） | Chief-of-Staff | 人類、各 PM | PM 每次階段變更時更新 `STATE.json` |
| `cleanup/CM-*.yaml` | Data Cleaner | PM、人類 | — |
| `events/cleanup.jsonl` | `cleanup.sh` / `purge.sh`（只追加） | PM、01 | — |
| `onboarding/` | Researcher（盤點）、PM（映射定稿，需人類確認） | 全部 | — |
| `usage/<role>.jsonl` | 各角色的 `token_usage_counter`（只追加） | PM、01 | — |
| `_roles/<role>/`（全域） | **只有人類**合併；Chief-of-Staff 提出 `lesson_proposal` | 全部 | 見 §20 |

---

## 5. `project_map.yaml` 結構

```yaml
project_id: proj-a
control_host: fixed-linux          # 常駐引擎
compute:
  default_alias: dgx-hm            # SSH 別名；換機只改 ~/.ssh/config
  arch: aarch64                    # 或 x86_64，Runner 送件前檢查
zones:
  raw_output:   {path: /scratch/proj-a,        mode: rw, zone: 1}
  sim_sandbox:  {path: /scratch/proj-a/sim,    mode: rw, zone: 1}   # Recipe Tuner 的模擬環境
  golden_ref:   {path: /golden/proj-a,         mode: ro, zone: 2, enforced_by: os}
  durable:      {path: /store/proj-a,          mode: rw, zone: 3}
  temp_reports: {path: /store/proj-a/tmp,      mode: rw, zone: 4}
  final_reports:{path: /store/proj-a/reports,  mode: rw, zone: 5, write_requires: gate_C}
  digests:      {path: /store/proj-a/digests,  mode: rw, zone: 3}   # Data Cleaner 清理前留下的資料摘要
  quarantine:   {path: /scratch/.quarantine/proj-a, mode: rw, zone: Q, write_requires: gate_D}
retention:                          # Data Cleaner 依此判斷；人類確認後才可修改
  raw_output_days_after_decision: 30
  sim_sandbox_days: 14
  temp_reports_days_after_final: 30
  quarantine_days: 14
  keep_rounds: [baseline, best_per_kpi, latest]   # 這些輪次的原始輸出永遠保留
codebase:
  repo: /src/product                # Researcher / Test Plan Builder 唯讀
  mode: ro
role_write_scope:                   # PM 寫 Brief 時據此填 write_scope；超出即違規
  researcher:        [deliverables]
  test_plan_builder: [test_plans, deliverables]
  recipe_tuner:      [skills, sim_sandbox, deliverables]
  runner:            [raw_output, rounds, deliverables]
  analyzer:          [temp_reports, deliverables]
  report_writer:     [temp_reports, final_reports, deliverables]   # final_reports 需 Gate C
  data_cleaner:      [cleanup, digests, deliverables]              # 搬移與刪除只能經 cleanup.sh（需 Gate D）
```

---

## 6. Task Brief 封套（PM → 子角色）

每次派工寫成 `briefs/B-<round>-<seq>-<role>.md`，作為 Orca worker 的 `--spec-file`。**Brief 必須能獨立閱讀**：子角色不依賴 PM 的對話上下文。

```yaml
brief_id: B-007-03-analyzer
project_id: proj-a
round_id: R007                # S0/S1 可為 R000
role: analyzer                # researcher | test_plan_builder | recipe_tuner | runner | analyzer | report_writer | data_cleaner
role_spec_version: analyzer@v3   # 用哪一版角色規格與 LESSONS.md（見 §20），可回滾
goal: "一句話目標"
context: |                    # ≤15 行，PM 提煉過的背景；不貼原始碼或原始資料
  ...
inputs:                       # 一律用 project_map 的 zone key + 相對路徑
  - {zone: raw_output, path: R007/}
  - {zone: golden_ref, path: baseline_v3/}
write_scope: [temp_reports]
skills_allowed: ["CATALOG.md 列出的 Skill"]   # 或明確列出名稱與版本
constraints: ["不得修改 .skills/"]
deliverable: "標準化診斷日誌 + 與 R006 的 KPI 差異表"
done_when: ["sanity check 結論為 pass/fail", "每個 KPI 都有數值與比較基準"]
pass_criteria: "觀察與假設條列清晰"          # 取自 §9，該角色的通過標準
budget: {agent: claude, model: opus, effort: high, max_wall_min: 60,
         max_tokens: 400000, fallback_model: null}   # 見 §17、§18；fallback 只在 Brief 允許時使用
escalate_if: ["資料不完整", "KPI 與 Test Plan 假設矛盾", "需要對外詢問"]
hitl_gate: none               # none | consensus | A | B | C | D
resume_from: null             # 若是接續中斷的任務，填 checkpoints/<brief_id>.json
```

## 7. Deliverable 封套（子角色 → PM）

子角色完成時寫 `deliverables/<brief_id>.md`，並以 Orca `worker_done` 回報其路徑。

```yaml
brief_id: B-007-03-analyzer
status: succeeded             # succeeded | partial | blocked | failed
summary: |                    # ≤10 行，PM 只讀這段就能決策
  ...
artifacts:
  - {path: ..., zone: temp_reports, kind: report|figure|table|script|config|diff|skill|job_meta}
pass_criteria_evidence: [...] # 逐條對應 pass_criteria 與 done_when 的證據
facts: [...]                  # 可驗證的觀察（附數值與出處）
hypotheses: [...]             # 推測，與 facts 嚴格分開，附信心 low/med/high
proposed_state_updates:
  notebook_entries: [...]
  new_open_questions: [{to: R&D, question: ..., blocks: [R008]}]
  job_tracker: []             # 一般為空；Runner 改用事件檔
handoff:                      # 建議下一棒（PM 決定是否採納）
  next_role: runner
  reason: "配方模擬達標"
  carry: [".skills/recipes/lr_sweep/v2/", "sim_report 路徑"]
escalations: []               # 觸發了哪條 escalate_if
```

**交付物驗收（PM 每次必做）**：`status` 合法、`artifacts` 都在 `write_scope` 內、`done_when` 與 `pass_criteria` 每條都有證據、facts 與 hypotheses 分開。缺一項就退回（Orca `send` 給原 worker），不自行補寫。

---

## 8. 人類把關機制

### 8.0 Gate 的定義
**Gate** 是流程上的一道門：在它之前的工作可以自動進行，要通過它，必須有**人類寫的簽核檔**，而且簽核檔裡的 sha256 要與被簽的內容一致。內容一改，雜湊就變，簽核自動失效。

> **sha256 是什麼**：一種把任意檔案算成固定 64 個十六進位字元的「指紋」演算法（例如 `3f2a9c…`）。
> 1. 同一份內容永遠算出同一個指紋；改動任何一個字元，指紋就完全不同。
> 2. 無法從指紋反推內容，也幾乎不可能做出兩份不同內容卻有相同指紋。
> 3. 所以簽核檔只要記下指紋，執行腳本在動手前重算一次、比對一致，就能證明「現在要執行的，正是人類看過並同意的那一份」。
> 4. 計算方式：Linux `sha256sum <檔案>`；Windows `Get-FileHash <檔案> -Algorithm SHA256`。目錄（如 `rounds/round_NNN/`）先依檔名排序再把各檔指紋合併計算，由 `hash_dir.sh` 統一處理。

1. **Gate A（立項門）**
   1. 目的：確認「要測什麼、測到哪裡停、怎樣算成功」。之後所有算力與分析都以它為準。
   2. 位置：S1 結束，Test Plan Builder 交出 Test Plan 之後。
   3. 簽什麼：Test Plan 檔的 sha256、KPI 清單（公式、基準線、門檻）、參數邊界、停止條件。
   4. 誰檢查：PM。沒有 Gate A 不派 Recipe Tuner 與 Runner。
   5. 何時要重簽：Test Plan 改版、KPI 或邊界變動、S5 決定改變方向。
   6. 防止什麼：方向沒對齊就開始燒算力；KPI 事後被改成對結果有利的定義。
2. **Gate B（算力門）**
   1. 目的：每一次動用高耗能算力前，確認這一輪的設定真的是你同意的設定。
   2. 位置：S3，Runner 準備好輪次目錄與 diff 之後、送件之前。
   3. 簽什麼：`rounds/round_NNN/` 的 diff sha256、配方版本、節點、預估時數與資源。
   4. 誰檢查：`submit_job.sh` 腳本（系統強制）。缺簽核檔或雜湊不符就拒絕送件。
   5. 何時要重簽：每一輪都要；設定被改過、改節點、Job 因設定錯誤失敗後重送。
   6. 防止什麼：未經同意送件、簽完又偷改參數、在錯的節點上跑。
3. **Gate C（定版／對外門）**
   1. 目的：任何內容離開專案（給 R&D、客戶、主管）或成為正式紀錄前，由人類確認內容與受眾。
   2. 位置：S6，以及任何對外發問之前（R&D 討論文件、客戶討論文件、週報、定版報告）。
   3. 簽什麼：報告或問題清單的 sha256、受眾、機密等級。
   4. 誰檢查：Report-Writer 寫入 Zone 5 前；PM 對外發問前。Zone 5 寫入權受它管控（系統強制）。
   5. 何時要重簽：文件內容有任何修改。
   6. 防止什麼：錯誤數字或機密內容外流、未經同意就向外部提問。
4. **Gate D（清理門）**
   1. 目的：任何資料被搬離原位或刪除前，確認它的 insight 已保存、而且不是受保護資料。
   2. 位置：主線之外，Data Cleaner 交出清理清單之後、`cleanup.sh` 執行之前。
   3. 簽什麼：清理清單 `cleanup/CM-<id>.yaml` 的 sha256、總容量、項目數、隔離天數。
   4. 誰檢查：`cleanup.sh`（系統強制）。缺簽核或雜湊不符就拒絕；執行當下還會重新檢查每一項的資格。
   5. 何時要重簽：清單內容有任何修改；距簽核超過 7 天才執行。
   6. 防止什麼：誤刪重要資料、刪掉還沒分析完的資料、Bot 自行決定刪除。
5. **非 Gate 的檢查點**
   1. **S0 共識**：人類確認調研結論，PM 記錄原話；不需雜湊，因為還沒有要被執行的內容。
   2. **S2 模擬檢查**：由 `sim_check` 腳本自動判定，不需人類。
   3. **S5 決策**：人類從選項中拍板，結果寫入 `LAB_NOTEBOOK.md`；若決策改變方向，會觸發重簽 Gate A。

| 檢查點 | 觸發時機 | 簽核內容 | 誰在執行前檢查 |
|---|---|---|---|
| **共識檢查點（S0）** | Researcher 交付背景摘要 | 人類對「改了什麼、風險在哪」的確認原話，PM 記入 `LAB_NOTEBOOK.md`（不需雜湊） | PM（未達共識不派 Test Plan Builder） |
| **Gate A 立項（S1）** | Test Plan 定稿 | `approvals/A-<round>.yaml`：Test Plan 檔的 sha256、KPI 清單、測試邊界 | PM（未簽核不得派 Recipe Tuner / Runner） |
| **Gate B 算力（S3）** | 送出高耗能 Job 前 | `approvals/B-<round>.yaml`：`rounds/round_NNN/` 的 diff sha256、recipe 版本、節點、預估時數 | **`submit_job.sh` 腳本**：雜湊不符或檔案不存在就拒絕送件 |
| **Gate C 定版/對外（S6）** | 對外發問、報告寫入 Zone 5、對外發布 | `approvals/C-<id>.yaml`：報告或問題清單的 sha256、受眾 | Report-Writer 寫 Zone 5 前；PM 對外發問前 |
| **Gate D 清理（主線外）** | 搬移到隔離區或刪除任何資料前 | `approvals/D-<id>.yaml`：清理清單的 sha256、總容量、隔離天數 | **`cleanup.sh` 腳本**：雜湊不符或檔案不存在就拒絕 |

```yaml
# approvals/B-R007.yaml（只有人類寫）
gate: B
round_id: R007
diff_sha256: 3f2a...
recipe: lr_sweep@v2
node_alias: dgx-hm
approved_by: <human>
approved_at: 2026-11-29T10:20:00+08:00
note: "同意，限 8 小時"
```

- 內容變了雜湊就會變，舊簽核自動失效 → 防止「簽完又偷改參數」。
- 用 Orca `ask` 讓人類在介面回覆時，PM 必須把人類的**原話**寫進簽核檔並註明 `via: orca-reply`；最終以簽核檔為準。
- Recipe Tuner 的「模擬達標」是**機器檢查點**，不是人類 Gate：由 `sim_check` 腳本比對指標門檻並輸出結果；未達標 PM 不得派 Runner 使用該配方。

---

## 9. 通過標準（Pass Criteria）——各角色交付是否「可以交給下一棒」

| 角色 | 通過標準 | 可驗證的證據 | 誰判定 | 未通過時 |
|---|---|---|---|---|
| Researcher | 人機達成調研共識 | 背景摘要每點有檔案與行號；人類確認原話；未解問題已列出 | 人類確認 → PM 記錄 | 補查，或把爭議點列為 open question |
| Test Plan Builder | 人工審閱拍板 | Test Plan 每個 KPI 有公式、基準線來源、門檻；測試邊界與停止條件明確；Gate A 簽核檔 | 人類（Gate A） | 依人類意見改版，雜湊變更需重簽 |
| Recipe Tuner | 模擬環境運行，穩定指標達標 | `sim_report`：在 `sim_sandbox` 連續 N 次運行（Test Plan 定義）不崩潰、不越界、指標變異在門檻內 | `sim_check` 腳本 + PM 驗收 | 修配方重跑；連續兩次不達標升 L2 |
| Runner | 成功生成 Job Meta | `rounds/round_NNN/jobs/<job_id>.meta.json` 存在且欄位齊全；`SUBMITTED` 事件已寫入 | PM（讀 meta 檔） | 送件失敗事件 + 原因；不重試超過一次 |
| Analyzer | 觀察與假設條列清晰 | 標準化診斷日誌：sanity check 結論、KPI 表、facts / hypotheses 分欄、每個 hypothesis 附驗證方式 | PM 驗收 | 退回補欄位 |
| Report-Writer | 結論先行、精準對接目標受眾 | 第一段即結論與建議；出處對照表無缺；受眾機密規則已套用；Gate C 簽核 | PM 驗收 + 人類（Gate C） | 退回改寫；缺數字回 Analyzer 補算 |
| Data Cleaner | 每一項都證明 insight 已保存，且沒有受保護項目 | 清理清單每項附 Ledger 驗收紀錄、`LAB_NOTEBOOK.md` 決策條目、digest 路徑；`protected_check: pass`；Gate D 簽核 | `cleanup.sh` 資格重查 + PM 驗收 + 人類（Gate D） | 有疑慮的項目移出清單、改列「保留」或「需先分析」 |

---

## 10. Skill 解耦與沉澱機制

| 層 | 位置 | 放什麼 | 誰寫 | 升降規則 |
|---|---|---|---|---|
| 全域 | `_global_skills/` | 與專案無關的原子工具：檔案格式解析、通用統計、作圖、SSH 送件包裝、log 擷取 | Recipe Tuner（需人類同意，L2） | ≥2 個專案用到才升級；語意化版本號 |
| 局部 | `<project>/.skills/` | 專案特有邏輯：分析 pipeline、KPI 計算、`recipes/`（參數微調配方） | Recipe Tuner、自動化固化流水線 | 同一方法用到 ≥2 輪才固化 |
| 原型 | `temp_reports/prototypes/` | Analyzer 的一次性腳本 | Analyzer | 驗證有效後提出 `skill_request` |

- **自動化固化流水線**：原型附回歸資料提交後，流水線自動跑回歸測試，差異在容忍範圍內就登記新版本到 `CATALOG.md`；超出範圍轉給 Recipe Tuner 人工處理。
- **版本不可覆蓋**：每次改版新增 `v<N>/` 目錄；Brief 以 `skills_pinned` 鎖定版本，確保同一輪分析可重現。
- **載入順序**：角色只讀 `CATALOG.md`，按需載入；局部優先於全域；不得一次載入所有 Skill。

## 11. 非阻塞式狀態監控

1. Runner 送件後立刻寫 `SUBMITTED` 事件與 Job Meta，然後 `worker_done` 結束，**不等待 Job**。
2. 節點上的監控腳本（`job_watch.sh`，屬全域 Skill）依 Job Meta 定期追加心跳；結束時追加 `COMPLETED` / `FAILED` 事件。
3. PM 由 Orca 喚醒（事件、automation 或人類訊息）後只讀**事件摘要**，不 tail log、不開輸出目錄。
4. 需要看 log 時，PM 派 Runner 查證，Runner 在自己的上下文讀 log，只回傳結論與 `log_tail_ref`。
5. 禁止在 PM 或任何 worker 中寫 `while sleep` 輪詢迴圈；排程檢查一律交給 Orca automation 或節點腳本。

## 12. 持久化狀態（State File）

`STATE.json` 是 PM 的恢復錨點，讓任何新開的 PM 對話都能在一分鐘內接上進度。

```json
{
  "project_id": "proj-a",
  "stage": "S3",
  "round_id": "R007",
  "status": "AWAITING_B",
  "waiting_on": [{"kind": "gate", "id": "B-R007", "since": "2026-11-29T10:00:00+08:00"}],
  "active_briefs": ["B-007-02-runner"],
  "event_cursor": {"runner": 1842, "inbox": 37},
  "next_action": "Gate B 簽核後通知 Runner 送件",
  "last_updated": "2026-11-29T10:05:00+08:00"
}
```

**必寫時機（關鍵暫停點）**：每輪回應結束前；送出任何 Gate 請求後；進入 S5 決策等待；收到 L2 事件；換機前；派出長任務後。

**恢復流程**：PM 開工先讀 `STATE.json` → 依 `event_cursor` 讀新事件 → 檢查 `waiting_on` 是否已解除 → 執行 `next_action`。

**子角色檢查點**：預計超過 30 分鐘的任務，每完成一個可驗證的段落就寫 `checkpoints/<brief_id>.json`（已完成步驟、中間產物路徑、下一步）。PM 重派時把它放進 Brief 的 `resume_from`，子角色從斷點繼續而不是重來。

---

## 13. 升級分級（Escalation Levels）

| 等級 | 定義 | 處理者 | 例子 |
|---|---|---|---|
| **L0 自動處理** | 有明確規則可依循 | PM 自行處理並記錄 | 交付物格式不符退回、暫時性 SSH 失敗重試一次 |
| **L1 告知人類，不阻塞** | 需要人類知道，但其他工作可繼續 | PM 記入 Chief-of-Staff 早報 | 某 KPI 微幅退步、Skill 回歸差異在容忍範圍內 |
| **L2 阻塞，等人類** | 涉及 Gate、成本、資料安全或方向 | PM 暫停相關 Task，寫 `STATE.json`，立即通知 | Gate、唯讀區寫入嘗試、Job 異常耗費資源、子角色互相矛盾 |

**一律升到 L2**：任何寫入 Golden Ref 的嘗試、任何未經 Gate B 的送件、任何未經 Gate D 的搬移或刪除、清理清單出現受保護項目、隔離區有人要求還原、Analyzer 與 Report-Writer 數字不一致、同一 Brief 失敗兩次、配方模擬連續兩次不達標、`_global_skills/` 的任何變更。

## 14. 實驗輪次狀態機（PM 維護於 `JOB_TRACKER.json` 與 `STATE.json`）

```text
PLANNED ──需新配方──▶ TUNING ──模擬達標──▶ RECIPE_READY
PLANNED / RECIPE_READY ──Runner 備妥設定──▶ PREPARED ──送 Gate B──▶ AWAITING_B
AWAITING_B ──人類簽核──▶ SUBMITTED（Job Meta 已生成）──▶ RUNNING ──▶ COMPLETED ──Analyzer──▶ ANALYZED
                                                          │                                 │
                                                          └──▶ FAILED / STALE / ABORTED     ▼
                                                                                 DECIDING（S5，人類拍板）
```

- `STALE`：超過 `expected_wall_time × 1.5` 沒有心跳事件。PM 不得只因沒有回應就判定失敗，必須請 Runner 實際查證節點。
- 換機（每月輪替）前，PM 必須確認沒有 `RUNNING` 的 Job；有就先處理完或標記 `ABORTED` 並記錄原因。

## 15. Orca 對應方式（v1.4.281，待實測）

| 本協定概念 | Orca 機制 |
|---|---|
| 一專案一 PM Bot | 每個專案一個 Orca workspace，PM 是該 workspace 的協調者（coordinator） |
| 一個實驗輪次 | 一個 Orca **Run** |
| Task Brief | `orca orchestration worker-start --spec-file briefs/<id>.md --agent <agent> --worktree current` |
| 階段相依（如 Analyzer 等 Runner） | `orca orchestration task-create --spec-file ... --deps '[...]'` |
| 子角色向 PM 提問 | worker 執行 `ask`；PM 用 `orca orchestration reply --id <msg> --body ...` 回覆 |
| Deliverable 回報 | worker 執行 `worker_done`，附 deliverable 路徑 |
| 退回 / 追加指示 | `orca orchestration send --to dispatch:<id> --subject ... --body-file ...` |
| 子角色異常停止 | Orca `escalation` 帶 `stopReason`：`lost` 先 `worker-show` 查證，`exited` 才可重試 |
| 在 DGX 執行（Runner、Tuner 模擬、Analyzer 大檔） | DGX 以 `orca-ide serve` 作為 Remote Orca Server（已安裝為 systemd user service），用 `worker-start --on <server>`；或設為 SSH host |
| Chief-of-Staff 定時巡檢 | Orca **automation**（如 `weekdays --time 08:30`），用 `--precheck` 腳本在沒有新事件時跳過 |

**Orca 使用紀律**：PM 派工後就寫 `STATE.json` 並結束這一輪回應，等 Orca 喚醒，**不要寫輪詢腳本**；每批最多同時啟動約 4 個 worker；`worker-start` 失敗時不要自行重跑，依 `failedStage` 處理。

---

## 16. 輸入／輸出總表與交接紀錄

### 16.1 要不要記錄到 PM？
1. **要，但 PM 只記「索引」，不記內容。** 內容留在 `briefs/` 與 `deliverables/`，PM 在 `HANDOFF_LEDGER.jsonl` 追加一行指向它們。
2. **輸入自動被記錄**：子角色的輸入只能來自 PM 寫的 Brief，所以派工時 PM 就登記一行 `dispatched`。
3. **輸出在驗收時記錄**：PM 驗收交付物後登記一行 `accepted` 或 `returned`，列出 `artifacts` 路徑。
4. **為什麼需要**：任何數字或檔案都能回答「是誰、根據哪份輸入、在哪一輪產生、誰驗收的」；Report-Writer 的出處對照表和 Chief-of-Staff 的巡檢都讀這份索引。
5. **不記錄的東西**：子角色的中間草稿、checkpoint 細節、log 內容。

```json
{"ts":"2026-11-29T10:00:00+08:00","event":"dispatched","brief_id":"B-007-03-analyzer","role":"analyzer",
 "inputs":["raw_output:R007/","golden_ref:baseline_v3/","rounds/round_007/jobs/J-0031.meta.json"]}
{"ts":"2026-11-29T11:20:00+08:00","event":"accepted","brief_id":"B-007-03-analyzer",
 "outputs":["temp_reports:R007/diagnosis.yaml","temp_reports:R007/conv.png"],"pass_criteria":"met"}
```

### 16.2 各角色輸入與輸出

| 角色 | 輸入（從哪裡來） | 輸出（產生什麼、寫到哪） | PM 記錄到哪裡 |
|---|---|---|---|
| 01 Chief-of-Staff | 各專案 `STATE.json`、`JOB_TRACKER.json`、`OPEN_QUESTIONS.md`、`approvals/`（PM 維護）；Windows 訊息工具（外部） | 早報（Windows 端）、`REGISTRY.yaml`、`events/inbox.jsonl` 追加 | PM 讀 inbox 後更新 `OPEN_QUESTIONS.md`；早報不進專案 |
| 03 Researcher | Brief（PM）、codebase 唯讀（`project_map`）、文件與網路 | 背景摘要、風險清單、KPI 候選、共識紀錄 → `deliverables/` | Ledger；共識原話 → `LAB_NOTEBOOK.md` |
| 04 Test Plan Builder | Brief（PM）、Researcher 交付物、基準線位置 | `test_plans/TP-*-vN.md` | Ledger；Gate A 後 KPI → `PROJECT_BRIEF.md` |
| 05 Recipe Tuner | Brief（PM）、已簽 Test Plan、Analyzer 原型或 `skill_request`、回歸資料 | `.skills/recipes/<name>/vN/`、`sim_report`、`CATALOG.md` | Ledger；配方版本 → 下一份 Runner Brief |
| 06 Runner | Brief（PM，含 S5 決策的參數）、配方、Test Plan 邊界、Gate B 簽核 | `rounds/round_NNN/`、`diff_sha256`、Job Meta、`events/runner.jsonl` | Ledger；事件 → `JOB_TRACKER.json` |
| 07 Analyzer | Brief（PM，Job `COMPLETED` 後）、Zone 1 輸出、Golden Ref、Job Meta、鎖定的 Skill | 標準化診斷日誌、圖表（Zone 4）、`skill_request` | Ledger；facts / hypotheses → `LAB_NOTEBOOK.md` |
| 08 Report-Writer | Brief（PM）、Ledger 中已驗收的交付物、`LAB_NOTEBOOK.md`、`OPEN_QUESTIONS.md`、`STATE.json` | 日報、週報、R&D 討論文件、客戶討論文件、里程碑報告（Zone 4 → Gate C → Zone 5） | Ledger；對外文件的 `question_id` → `OPEN_QUESTIONS.md` |
| 09 Data Cleaner | Brief（PM）、`project_map.yaml` 的 `retention`、Ledger、`LAB_NOTEBOOK.md`、`JOB_TRACKER.json`、`OPEN_QUESTIONS.md`、active briefs、磁碟掃描結果（腳本） | 清理清單 `cleanup/CM-<id>.yaml`、digest（Zone 3）、`events/cleanup.jsonl`（腳本寫） | Ledger；清理結果與釋放容量 → `STATE.json`；早報列出隔離區內容 |

---

## 17. 所有 Bot 的基礎 Skill（`_global_skills/bot_base/`）

每個 Bot（01–09）啟動時都載入這一組。它們是確定性腳本或固定流程，不是角色專業能力。

1. **Token 用量計數（`token_usage_counter`）**
   1. 每次模型呼叫後記錄輸入、輸出、快取 token 與模型名稱，追加到 `usage/<role>.jsonl`（每列附 `brief_id`）。
   2. 與 Brief 的 `budget.max_tokens` 比較：用到 80% 時在交付物標註警告；用到 100% 時停止新工作、寫 checkpoint、回報 `blocked: budget_exhausted`。
   3. Chief-of-Staff 每天彙總各專案用量，列入早報。
2. **Token 被擋時的處理（`quota_block_handler`）**
   1. 辨識原因：速率限制（429）、服務過載、額度或預算用完、登入或金鑰失效（401／403）、帳號被停用。
   2. 暫時性（速率限制、過載）：指數退避加隨機延遲，最多重試 3 次，每次記錄。
   3. 非暫時性（額度用完、登入失效、帳號停用）：**不重試**。立刻寫 `checkpoints/<brief_id>.json`，以 Orca `escalation` 回報 `blocked` 與原因，然後結束。
   4. 換模型：只有 Brief 的 `fallback_model` 有值才可降一級（例如 Sonnet → Haiku）；PM、Test Plan Builder、Gate 相關判斷**不降級**。
   5. 換帳號：Orca 的帳號切換只在人類事先設定好時使用，不由 Bot 自行新增帳號或金鑰。
   6. PM 收到 `blocked` 後：暫時性的改時間重派（附 `resume_from`）；非暫時性的升 L2 給人類。
3. **上下文預算守衛（`context_budget_guard`）**：上下文用到約 70% 時先寫 checkpoint，再壓縮或摘要；不得讓對話在無 checkpoint 的狀態下被截斷。
4. **檢查點寫入（`checkpoint_writer`）**：依協定 §12 寫 `checkpoints/<brief_id>.json`；被中斷或被擋時必定先寫。
5. **封套讀寫（`envelope_io`）**：讀 Brief、驗證必要欄位；寫 Deliverable 封套並自我檢查格式。
6. **寫入範圍守衛（`write_scope_guard`）**：每次寫檔前比對 Brief 的 `write_scope` 與 `project_map.yaml`；超出範圍就拒絕並回報。
7. **交付前自我檢查（`self_check`）**：`worker_done` 前逐條比對 `done_when` 與 `pass_criteria`，把證據寫進 `pass_criteria_evidence`。
8. **升級與提問（`escalation_emitter`）**：用標準格式送 `ask` 或 `escalation`，附觸發的 `escalate_if` 條目。
9. **機密衛生（`secret_hygiene`）**：不把金鑰、token、密碼、客戶資料寫進 log、交付物或搜尋字串。
10. **時間戳（`timestamp`）**：所有紀錄用 ISO 8601 加時區（例如 `+08:00`）。

## 18. 各 Bot 的建議模型

模型分三級：**Opus**（最強推理，最貴最慢）、**Sonnet**（平衡，適合寫程式與一般分析）、**Haiku**（最快最省，適合確定性工作與摘要）。目前版本為 Claude 5 系列（Opus 5.5、Sonnet 5.5、Haiku 5.5）。

| 角色 | 預設 | 何時改用 | 被擋時可否降級 |
|---|---|---|---|
| 01 Chief-of-Staff | Haiku | 狀態不一致需要判讀時用 Sonnet | 可（多數工作是腳本） |
| 02 PM | Opus | — | **不可**；被擋就暫停並升 L2 |
| 03 Researcher | Opus | 例行或小範圍 `feature_change` 用 Sonnet | 可降到 Sonnet，不可到 Haiku |
| 04 Test Plan Builder | Opus | — | **不可**（產出要過 Gate A） |
| 05 Recipe Tuner | Sonnet | 邊界邏輯複雜或回歸差異難解時用 Opus | 不建議 |
| 06 Runner | Haiku（prepare、submit） | 節點查證、異常診斷用 Sonnet | 可 |
| 07 Analyzer | Sonnet（routine） | 冷啟動、異常下鑽、結果與假設矛盾時用 Opus | 可降到 Sonnet，不可到 Haiku |
| 08 Report-Writer | 日報 Haiku；週報、R&D 文件 Sonnet | 客戶文件、里程碑定版用 Opus | 日報可；對外文件不可 |
| 09 Data Cleaner | Haiku（掃描與清單由腳本產生，模型只讀摘要） | 資格判斷有疑義的項目用 Sonnet | 可；執行階段是腳本，不需要模型 |

PM 寫 Brief 時把選定的模型填進 `budget.model`，降級選項填進 `budget.fallback_model`。

## 19. 流程圖放在哪裡

1. **權威版本在本協定**：流程（§3）與狀態機（§14）是所有專案共用的，所以放在 `pm-base-protocol`，不放在某一個專案裡。
2. **PM 必須遵循，但不必每次讀圖**：PM 規格（02 §11）附有流程圖與文字描述；PM 每次開工只讀 `STATE.json` 的 `stage` 與 §14 狀態機，圖是給人類與新 PM 理解用的。
3. **專案差異記在專案裡**：某專案若跳過某階段（例如沒有 S2），寫在該專案 `PROJECT_BRIEF.md` 的「流程差異」一節，並經人類確認。
4. **改流程要改協定**：任何流程變動先改本檔，再同步 02 的流程圖與 HTML 總覽，三者保持一致。

---

## 20. 各 Bot 如何各自演化

Bot 的模型本身不會「學習」。每個 Bot 能演化的是**四樣放在檔案裡的東西**，每一樣都有自己的管道與核准規則。Bot 只能**提出**修改，不能改自己。

1. **角色規格（`_roles/<role>/spec@vN.md`）**
   1. 內容：職責、護欄、交接條件、通過標準（即 01–09 各檔）。
   2. 改版：人類核准後新增版本，不覆蓋舊版；Brief 以 `role_spec_version` 指定版本，出問題可立即回滾。
2. **角色經驗（`_roles/<role>/LESSONS.md`）**
   1. 內容：≤30 條「遇到 X 時做 Y」的通用規則，跨專案適用，每條附來源（哪幾次退回或人類糾正）。
   2. 來源：PM 在 Ledger 登記的 `returned` 原因、人類在 Gate 的修改意見、`escalation` 紀錄。
   3. 流程：Chief-of-Staff 每週彙總各角色的退回與升級原因 → 同一原因出現 ≥3 次就寫 `lesson_proposal` → 人類核准才合併。
   4. 專案特有的經驗不進 LESSONS，改寫進該專案的 `PROJECT_BRIEF.md` 或 `.skills/`，避免跨專案污染。
3. **Skill（`.skills/`、`_global_skills/`）**：依 §10 的沉澱規則升級；這是最常見、風險最低的演化。
4. **模型與預算（§18）**：依 `usage/` 的實際用量與首次驗收率調整預設模型與 `max_tokens`。

**驗證後才採用**：每個角色有 `_roles/<role>/evals/`，存 3–5 份過去的 Brief 與已驗收的交付物。新規格或新 LESSONS 必須重跑這些 Brief，通過標準不退步才採用。

**一次只改一樣**：同一角色一次只改規格、LESSONS、模型其中一項，才知道效果來自哪裡。

| 角色 | 主要觀察指標 | 典型演化方向 |
|---|---|---|
| 01 Chief-of-Staff | 早報項目被人類忽略的比例、漏報 | 調整排序規則與噪音門檻 |
| 02 PM | 首次驗收率、`STATE.json` 過期次數、決策被推翻次數 | Brief 寫得更完整、驗收清單更精準 |
| 03 Researcher | 達成共識所需回合、沒有行號的主張數 | 搜尋策略、摘要結構 |
| 04 Test Plan Builder | Gate A 改版次數、事後 KPI 被修改 | KPI 模板、邊界檢查清單 |
| 05 Recipe Tuner | `sim_check` 首次通過率、回歸失敗、配方重用次數 | 配方模板、回歸資料集 |
| 06 Runner | preflight 失敗、`submit_job.sh` 拒絕、重試次數 | preflight 項目、節點診斷腳本 |
| 07 Analyzer | 假設事後被證實或推翻的比例（校準度） | 信心評估習慣、異常下鑽方法 |
| 08 Report-Writer | Gate C 退回改寫次數、出處缺漏 | 各受眾模板、機密規則 |
| 09 Data Cleaner | 釋放容量、**還原要求次數**（任何一次都要檢討） | 資格規則、保留類別 |

---

## 21. 各 Bot 交付的檔案與上下文的生命週期

**上下文（context window）** 是 Bot 在一次工作中的短期記憶。它從 worker 啟動時開始，到 `worker_done` 或 `escalation` 結束時消失。**跨次工作唯一留下的是檔案**。任何必須被記住的事，若不在下表的檔案裡，就是設計錯誤。

| 角色 | 交付的檔案（寫到哪） | 上下文存在的時期 | 下一次如何接上 |
|---|---|---|---|
| 01 Chief-of-Staff | 早報（Windows 端）、`REGISTRY.yaml`、`events/inbox.jsonl` 追加、用量彙總 | 一次 automation 執行（數分鐘）：排程觸發 → 產出早報 → 結束 | `REGISTRY.yaml` 記上次掃描時間與各專案游標 |
| 02 PM | `STATE.json`、`briefs/*.md`、`HANDOFF_LEDGER.jsonl`、`LAB_NOTEBOOK.md`、`OPEN_QUESTIONS.md`、`JOB_TRACKER.json`、`PROJECT_BRIEF.md` | 一次喚醒（事件、排程或人類訊息）：讀 `STATE.json` → 處理 → 寫 `STATE.json` → 結束這一輪。Orca 協調者對話可以留著，但視為可丟棄；上下文到 70% 就寫狀態並重開 | `STATE.json` 的 `next_action` 與 `event_cursor`（§12） |
| 03 Researcher | `deliverables/<brief_id>.md`（背景摘要、風險清單、KPI 候選、未解問題） | 一份 Brief：派工 → 交付。等人類共識時可在同一 worker 內 `ask`／`reply`；等待超過 1 小時就寫 checkpoint 並結束 | 新 Brief 帶 `resume_from`；共識原話在 `LAB_NOTEBOOK.md` |
| 04 Test Plan Builder | `test_plans/TP-<id>-vN.md`、Gate A 請求、`deliverables/` | 一個版本一份 Brief。人類要求修改時，PM 發新 Brief 產出 vN+1，新上下文讀舊版檔案，不沿用舊對話 | 上一版 Test Plan 檔與人類意見 |
| 05 Recipe Tuner | `.skills/recipes/<name>/vN/`、`sim_report`、`CATALOG.md` 條目、`deliverables/` | 一份 Brief；每完成一次模擬寫 checkpoint | checkpoint 與 `sim_report` |
| 06 Runner | `rounds/round_NNN/`（設定、`diff.patch`、`diff_sha256`、preflight）、`jobs/<job_id>.meta.json`、`events/runner.jsonl` | **prepare、submit、verify 各自是獨立的 Brief 與上下文**。submit 寫完 Job Meta 就結束；Job 在節點上跑幾小時，期間**沒有任何上下文**存在 | Job Meta 與事件檔 |
| 07 Analyzer | `temp_reports:R<NNN>/diagnosis.yaml`、圖表、`prototypes/`、`deliverables/` | 一份 Brief；每完成一個 KPI 寫 checkpoint | checkpoint；已驗收的診斷日誌 |
| 08 Report-Writer | 日報、週報、R&D／客戶文件、里程碑報告、出處對照表、Gate C 請求 | 一份報告、一個受眾一份 Brief；改寫是新 Brief | 上一版草稿與人類意見 |
| 09 Data Cleaner | `cleanup/CM-<id>.yaml`、`digests/`、`deliverables/` | 掃描是一份 Brief；**執行與清除是腳本**（`cleanup.sh`、`purge.sh`），不需要模型上下文 | 清理清單與 `events/cleanup.jsonl` |

**三條規則**
1. **等待時不留上下文**：等人類、等 Job、等外部回覆時，Bot 一律寫檔後結束，不讓上下文空轉（省 token，也避免中斷後狀態遺失）。
2. **新上下文只讀檔案**：重派或續做時，Bot 讀 Brief、`resume_from` 與上一版產物，不依賴先前的對話。
3. **長期記憶不在上下文裡**：角色經驗在 `_roles/<role>/LESSONS.md`、專案記憶在 `LAB_NOTEBOOK.md`，每次啟動按需讀取。

---

## 22. 既有專案導入：檔案與 Skill 的映射

既有專案已經有資料、腳本與報告。導入的原則是**只建立對照，不搬、不改名、不刪原檔**。導入期以 `round_id: R000`、`mode: onboarding` 進行。

1. **盤點（唯讀）**
   1. 誰做：Researcher（`mode: onboarding`）＋盤點腳本。
   2. 掃描既有目錄的大小、檔案類型、修改時間、由哪個腳本產生，產出 `onboarding/INVENTORY.yaml`。
   3. 只讀不寫；超大目錄只取統計與抽樣，不讀內容。
2. **檔案映射（`onboarding/FILE_MAP.yaml`）**
   1. 每個既有目錄對應到一個 zone、一個負責角色、是否受保護。
   2. `project_map.yaml` 的 zone 直接指向既有位置；一個 zone 可以有多個路徑。
   3. 基準資料候選由人類確認後才標為 Golden Ref，並設成作業系統唯讀。
   4. 對不上任何 zone 的目錄列為 `unmapped`，不動它，交人類決定。
3. **歷史回填**
   1. 既有的實驗以索引方式登記為 `rounds/legacy_<name>/`（只放指標檔，不複製資料），標記 `legacy: true`。
   2. 既有結論寫進 `LAB_NOTEBOOK.md` 的 R000，每條附出處。
   3. 既有報告登記到 `reports/` 索引；已知的待問事項寫進 `OPEN_QUESTIONS.md`。
4. **Skill 映射**（Recipe Tuner 負責）

   | 類別 | 判斷方式 | 處理 |
   |---|---|---|
   | 通用工具（格式解析、作圖） | 與專案無關、其他專案也可能用 | 先放 `.skills/legacy/`；第二個專案也用到時才提出 `promote_global` |
   | 專案邏輯（KPI 計算、分析 pipeline） | 依賴專案資料或定義 | 包成 `.skills/legacy/<name>/v0/`：外層 adapter 把路徑改用 zone key、輸出限 `write_scope`，**原始腳本不改** |
   | 參數產生（產設定檔、掃參數） | 會產生新一輪設定 | 包成 `.skills/recipes/<name>/v0/` |
   | 一次性腳本 | 只用過一次、沒有重用價值 | 不納入，只在 `FILE_MAP.yaml` 記錄位置 |

   1. 每個納入的 Skill 在 `CATALOG.md` 登記 `origin: legacy:<原路徑>` 與 `status: unverified`。
   2. **回歸驗證**：用一組過去的輸入重跑，與當時的輸出比對；在容忍範圍內才改為 `verified`，PM 只能把 `verified` 的版本放進 `skills_pinned`。
   3. 寫死的路徑、主機名只在 adapter 層替換，不修改原始碼。
5. **人類確認後開工**：`project_map.yaml`、`FILE_MAP.yaml` 與 Skill 映射表經人類確認後，PM 寫 `STATE.json` 進入 S0 或 S1。
6. **導入期護欄**
   1. 導入期間不刪、不搬、不改名任何既有檔案。
   2. Data Cleaner 在映射確認後 30 天內不處理 `legacy` 資料。
   3. 盤點發現機密或客戶資料時，在 `FILE_MAP.yaml` 標記 `confidential: true`，Report-Writer 與搜尋一律避開。
