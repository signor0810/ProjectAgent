# 2. PM Agent 架構與角色設計

| 檔案 | 內容 |
|---|---|
| `a2a_role_intents/` | **從這裡開始**：每個角色在 A2A 上的草稿（role.yaml、ROLE.md 大綱、skill slots、驗收任務）、共用契約、建置說明。用法見 `a2a_role_intents/README.md` |
| `agent_role_specs/00_pm_interface_protocol.md` | 所有角色和 PM 溝通的契約：交接格式、狀態檔權限、Gate、升級規則、通過標準（原為 Orca 設計，A2A 上的對應見 `a2a_role_intents/00_SHARED_CONTRACTS.md`） |
| `agent_role_specs/01–09_*.md` | 各角色的詳細原始規格：Chief-of-Staff、Project Orchestrator（PM）、Researcher、Test Plan Builder、Recipe Tuner、Runner、Analyzer、Report-Writer、Data Cleaner |

## 在 A2A 上實現

- **PM 是一般角色**：人類在專案資料夾（有 `a2a_team.yaml`）用 `a2a call pm` 叫它，每一輪一個 run；PM 在自己的 pane 用 `a2a call` 派工、`a2a close` 驗收。詳見 `a2a_role_intents/10_pm.md`。
- **各角色 → A2A 角色包**（`<roles_root>/<role>`）：依 A2A 引擎的 `create_role_guide.md` 建立，PM 框架特有的規則見 `a2a_role_intents/00_BUILD_NOTES_for_claude_code.md`。
- **改角色時**照 A2A 文件「強化角色而不破壞協議」（ARCHITECTURE_v3 §18）。
