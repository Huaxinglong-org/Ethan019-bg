# 協作與開發指南 (CONTRIBUTING)

感謝參與 `Ethan019-bg` 專案開發！以下為基本協作約定。

## 分支策略

- `main` 為穩定主分支，請勿直接推送未經檢查的變更。
- 開發新功能或修復問題時，請從 `main` 建立獨立分支：
  - 新功能：`feat/<簡短描述>`（例如 `feat/user-auth`）
  - 修復：`fix/<簡短描述>`（例如 `fix/env-parsing`）
  - 文件：`docs/<簡短描述>`（例如 `docs/update-architecture`）
  - 維護／設定：`chore/<簡短描述>`（例如 `chore/add-linter`）

## Commit 訊息慣例

建議採用 [Conventional Commits](https://www.conventionalcommits.org/) 格式：

```text
<type>(<scope>): <簡潔說明>
```

常見 `type`：
- `feat`：新增功能
- `fix`：修復問題
- `docs`：文件更新
- `refactor`：重構（不影響外部行為）
- `test`：新增或調整測試
- `chore`：建置流程、CI、工具設定等雜項

## Pull Request 流程

1. 確認本地變更範圍精簡且沒有遺留除錯程式碼或機密資料（如 `.env`、金鑰）。
2. 若涉及架構或目錄調整，請同步更新 `docs/architecture.md` 或新增 ADR 至 `docs/decisions/`。
3. 推送分支並開啟 Pull Request，依照 `.github/pull_request_template.md` 填寫說明與驗證方式。
4. 確認 GitHub Actions CI（`.github/workflows/ci.yml`）全數通過後再合併至 `main`。

## 格式規範

請使用支援 `.editorconfig` 的編輯器，確保檔案編碼（UTF-8）、換行（LF）與縮排保持一致。
