# 0_ProjectAgent：多 Agent 專案協作

這個資料夾只放「設計」和「封存」。實際在跑的引擎與工具都在 Google Drive 外面（它們一直在寫檔，不適合雲端同步）。

| 優先 | 部分 | 在哪裡 | 狀態 |
|---|---|---|---|
| 1 | **A2A 框架**：Herdr 上的 agent-to-agent 引擎、角色包、角色資產 | 全部在 `D:/Project/a2a/`：引擎 `base/`（從 `ARCHITECTURE_v2.html` 開始讀）、角色包 `roles/<role>`（各自是 git repo），角色資產在 `roles/<role>/assets/`（不進 git、不進快照）<br>測試專案 `D:/scratch/proj*` | 主力開發中 |
| 2 | **PM Agent 架構與角色設計**：PM（主 Orchestrator）帶 S0–S6 流程、角色 00–09 | `2_pm_design/` | 設計完成；下一步：在 A2A 上實現主 Orchestrator（見 `2_pm_design/README.md`） |
| 4 | **Orca 安裝**（Windows client＋DGX Remote Orca Server） | `D:/orca_lab/` | 分開處理 |
| 3 | **不用 A2A、直接在各 agent 內實現角色**（Claude Code subagents、Cursor CLI、OpenCode 範本） | `3_archive_non_a2a/` | 只留存，不再開發 |

整理紀錄（2026-12-06）：`a2a_base/` 搬到 `D:/Project/a2a/base`，角色包 `D:/a2a_roles` 搬到 `D:/Project/a2a/roles`，`D:/a2a_assets/<role>` 併進 `D:/Project/a2a/roles/<role>/assets/`；`orca_local/` 搬到 `D:/orca_lab/`；
`agent_role_specs/`、`orca_lab_architecture.html` 移進 `2_pm_design/`（名稱不變，彼此的相對引用照舊）；
`PM_agenticFramework/` 移進 `3_archive_non_a2a/`；舊備份與 zip 移進 `2_pm_design/_old/`（不進 git）。
