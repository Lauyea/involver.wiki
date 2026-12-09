## Involver 工具清單（2026/12/09）

### 1\. AI 參考資料（裝在使用者層級，不在 repo）

| 工具 | 種類 | 用途 |
| :---- | :---- | :---- |
| Microsoft Learn | MCP | 查 .NET 10、ASP.NET Core、EF Core 的官方文件和範例 |
| Modern Web Guidance | Plugin（`googlechrome` marketplace） | 寫 HTML、CSS、前端 JS 前先查做法。 |
| csharp-lsp | Plugin（Anthropic） | C\# 語言伺服器，背後是全域裝的 `csharp-ls` 0.28.0 |
| typescript-lsp | Plugin（Anthropic） | JS 語言伺服器 |

### 2\. 命令列工具

| 工具 | 版本 | 用途 |
| :---- | :---- | :---- |
| GitHub CLI（`gh`） | 2.103.3 | issue、PR，`issue-to-pr` skill 和 `Tools/OpsReport` 會用到 |
| Azure CLI（`az`） | 2.93.0 | 手動查 Azure 資源，repo 裡沒有任何東西呼叫它 |
| Az PowerShell 模組 | — | `docs/azure-alerts.ps1` 和 `docs/azure-dataprotection.ps1` 用這個，不是 `az` |
| `dotnet-ef` | 10.0.15 | migration，版本固定在 `dotnet-tools.json` |
| LibMan CLI（`libman`） | 3.0.114 | 前端函式庫，對應 `Involver/libman.json` |
| `dotnet` 本身 | — | 執行 `Tools/` 底下的單檔程式 |

### 3\. 專案 Skills（`.agents/skills/`）

- `issue-to-pr`：從 issue 到 PR  
- `ef-migration`：Entity、schema、資料搬移  
- `ui-change`：畫面、CSS、深色模式  
- `vue-view-component`：Vue 互動元件  
- `dependency-upgrade`：NuGet、LibMan 升級  
- `dev-tool`：新增 `Tools/`  
- `run-involver`：啟動網站、登入、在瀏覽器驗證

### 4\. 開發工具（`Tools/`）

| 工具 | 用途 |
| :---- | :---- |
| `AgentSkills` | 建立 skills junction、檢查 skill |
| `DevSeed` | 測試帳號與少量作品 |
| `DbSnapshot` | 本機資料庫備份與還原 |
| `MigrationCheck` | 部署前模擬 migration |
| `PageInventory` | 頁面路由與權限清單 |
| `FormatCheck` | C\# 格式、命名、CancellationToken、XML 註解（CI 也會跑） |
| `FrontendLint` | 前端規範檢查 |
| `UiAudit` | 貼到 DevTools Console 執行的 UI 檢查 |
| `AffectedTests` | 只跑受影響的測試 |
| `OpsReport` | 每週維運報告 |
| `RecommendationSimulator` | 推薦演算法模擬 |

### 5\. Claude Code 設定（`.claude/`）

- `hooks/guard-git.mjs`：擋下在 master 上 commit 或 push 到 master；程式碼變更超過 200 行時，沒有 review 紀錄就擋下 commit。  
- `hooks/check-dev-server.mjs`：回合結束時，dev server 還在跑就提醒。  
- `launch.json`：`involver` dev server，用 `dotnet watch` 開在 port 5000。  
- 內建 skills：`/code-review`、`/simplify`、`/security-review`。  
- 瀏覽器：Claude 內建瀏覽器和 Claude in Chrome。

### 6\. CI 與排程（`.github/workflows/`）

| Workflow | 什麼時候執行 |
| :---- | :---- |
| `dotnet_ci_test.yml` | push 或 PR：建置、測試，PR 會跑 FormatCheck |
| `deploy.yml` | 部署到正式環境，會產生 migration SQL |
| `ops-packages.yml` | 每週一 09:00 |
| `ops-health.yml` | 每週一 09:30 |
| `ops-migrations.yml` | 每週三 09:00 |
| `ops-branches.yml` | 每週六 10:00 |

### 7\. 其他

- `InvolverRoutineWork/`：排程工作（每日、每週、每月、單集發布、推薦），有用 VS 的 EF Core Power Tools。  
- `docs/`：Azure 告警和 Data Protection 的設定說明與腳本。  