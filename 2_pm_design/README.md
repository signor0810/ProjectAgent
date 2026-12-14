# 2. PM Agent 架構與角色設計

| 檔案 | 內容 |
|---|---|
| `agent_role_specs/00_pm_interface_protocol.md` | 所有角色和 PM 溝通的唯一契約：交接格式、狀態檔權限、Gate、升級規則、通過標準 |
| `agent_role_specs/01–09_*.md` | 各角色：Chief-of-Staff、Project Orchestrator（PM）、Researcher、Test Plan Builder、Recipe Tuner、Runner、Analyzer、Report-Writer、Data Cleaner |
| `orca_lab_architecture.html` | 架構總覽頁（原本以 Orca 為執行平台設計） |
| `_old/` | 2026-11-29 改版前的角色規格備份、舊 zip（不進 git） |

## 下一步：在 A2A 上實現主 Orchestrator

這份設計原本假設 Orca 當執行平台（`00` 協定裡的 Orca 指令尚未實測）。下一步改成跑在 A2A（`D:/Project/a2a/base`）上：

- **PM = A2A 的 Master**：專案資料夾放 `a2a_team.yaml`，PM 用 `a2a call` / `/a2a <角色>` 派工、`a2a close` 驗收。
- **01–09 的角色 → A2A 角色包**（`D:/Project/a2a/roles/<role>`）：規格裡的職責、完成條件、護欄寫進 `ROLE.md`；需要的 skill、工具、大型資料分別放 `skills/`、`tools/`、資產區。已有的 `researcher`、`runner`、`reporter` 可以對照沿用。
- **要對照清楚的地方**：`00` 協定的交接格式、Gate A–D、`STATE.json`／事件檔，和 A2A 的 `reply` 類型、`msgs/`、`meta.json`、`journal.md` 怎麼對應；哪些由 A2A 協議提供，哪些要寫成 PM 自己的 skill。
- **改角色時照 A2A 文件 §8「強化角色而不破壞 A2A 協議」**。
