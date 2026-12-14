# 0_ProjectAgent：多 Agent 專案協作（設計）

這個 repo 只放 PM 實驗框架的**設計文件**。執行用的 A2A 引擎在另一個 repo：[a2a-base](https://github.com/signor0810/a2a-base)。

| 部分 | 在哪裡 | 狀態 |
|---|---|---|
| **PM Agent 架構與角色設計**：PM 帶 S0–S6 流程、各專業角色，做成 A2A 角色包 | `2_pm_design/` | 角色草稿完成；下一步在公司依 `create_role_guide.md` 建立角色（見 `2_pm_design/README.md`） |
| **A2A 框架**：Herdr 上的 agent-to-agent 引擎 | [a2a-base](https://github.com/signor0810/a2a-base)（本機 `D:/Project/a2a/base`） | 主力開發中 |
| **基礎角色 intern**：所有新角色的起點 | [a2a-role](https://github.com/signor0810/a2a-role)（clone 到 `<a2a>/roles/intern`）；其他角色包在 `D:/Project/a2a/roles/<role>`，各自是 git repo | 公開 |
