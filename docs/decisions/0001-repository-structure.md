# ADR-0001：採用語言無關的通用儲存庫架構

- **狀態**：已採用 (Accepted)
- **日期**：2026-12-23

## 背景

`Huaxinglong-org/Ethan019-bg` 為公開儲存庫，在初始化階段尚未鎖定單一程式語言或框架，但需要一套一致、可維護且具備開源授權與基礎 CI 檢查的專案骨架，以便後續開發與社群協作。

## 決策

1. 採用通用目錄劃分：`src/`、`tests/`、`scripts/`、`docs/`（含 `docs/decisions/`）、`.github/`。
2. 加入跨語言與跨平台的基礎設定：`.gitignore`、`.env.example`、`.editorconfig`。
3. 採用 MIT License（`LICENSE`）。
4. 在 `.github/workflows/ci.yml` 建立不依賴特定語言的基準 CI，包含：
   - `.env` 機密檔案誤追蹤檢查
   - Git 合併衝突標記檢查
   - YAML 語法驗證
   - 必要基準檔案存在檢查（含 `LICENSE`）
5. 提供結構化的 Issue / PR 範本與 `CONTRIBUTING.md`。

## 影響與取捨

- **優點**：不預先引入多餘的套件與設定檔；安全防護、格式標準、授權條款與協作流程從第一個 PR 即到位。
- **後續工作**：決定技術棧後，需另行新增 ADR 並擴充 `ci.yml` 的語言專屬檢查與建置任務。
