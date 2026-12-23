# 專案架構說明

本文件記錄 `Ethan019-bg` 的基礎架構原則與目錄責任分工。專案目前採用**語言無關（language-agnostic）**的基準結構，待技術棧確定後再於此補充執行時期元件與部署拓撲。

## 目錄責任分工

```mermaid
flowchart TD
    Root["Ethan019-bg"]
    Root --> Src["src/ (主要程式碼)"]
    Root --> Tests["tests/ (自動化測試)"]
    Root --> Scripts["scripts/ (輔助與維運腳本)"]
    Root --> Docs["docs/ (架構與 ADR 文件)"]
    Root --> GitHub[".github/ (CI 與協作範本)"]
    Docs --> Decisions["docs/decisions/ (ADR)"]
    GitHub --> Workflows[".github/workflows/ci.yml"]
    GitHub --> Templates[".github/ISSUE_TEMPLATE/"]
```

| 路徑 | 責任 | 原則 |
| --- | --- | --- |
| `src/` | 業務邏輯、應用程式入口與核心模組 | 依領域／模組分層，避免將測試或暫存檔混入 |
| `tests/` | 單元測試、整合測試與端對端測試 | 盡量對應 `src/` 的模組結構 |
| `scripts/` | 開發初始化、資料處理、建置與維運腳本 | 可重複執行、無硬編碼金鑰 |
| `docs/` | 系統架構、API 說明與操作手冊 | 隨架構變更同步維護 |
| `docs/decisions/` | 架構決策紀錄（ADR） | 保留重要設計取捨的背景與結論 |
| `.github/` | CI/CD 工作流、Issue 與 PR 範本 | 最小權限原則（預設 `contents: read`） |

## 設定與機密管理

- 所有環境差異化設定透過環境變數注入，範本統一維護在 `.env.example`。
- 禁止將 `.env`、私鑰、憑證或 API Token 提交進公開儲存庫；CI 已包含 `.env` 誤提交防護檢查。
- 正式與測試環境之機密請存放於執行平台或 GitHub Secrets。

## 後續擴充檢查清單

選定主要技術棧（如 Node.js/TypeScript、Python、Go、Rust 或 Cloudflare Workers）時，建議依序補齊：

1. 在根目錄加入對應的套件與建置設定檔（例如 `package.json`、`pyproject.toml` 或 `go.mod`）。
2. 在 `docs/decisions/` 新增 ADR，記錄選用該技術棧的理由。
3. 在 `.github/workflows/ci.yml` 啟用對應的型別檢查、Lint、單元測試與建置步驟。
4. 更新 `README.md` 的快速開始指令。
