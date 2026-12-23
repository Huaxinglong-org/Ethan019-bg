# Ethan019-bg

`Huaxinglong-org` 組織下的公開開源專案儲存庫，採用不綁定特定語言的通用專案架構，方便後續依實際需求快速擴充技術棧與模組。

## 目錄結構

```text
Ethan019-bg/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.yml          # Bug 回報表單
│   │   ├── config.yml              # Issue 範本設定
│   │   └── feature_request.yml     # 功能需求表單
│   ├── workflows/
│   │   └── ci.yml                  # 基礎 CI 檢查（機密檔防護、衝突標記、YAML 驗證）
│   └── pull_request_template.md    # PR 審查檢查清單
├── docs/
│   ├── architecture.md             # 專案架構與擴充原則
│   └── decisions/
│       └── 0001-repository-structure.md  # 架構決策紀錄 (ADR)
├── scripts/
│   └── README.md                   # 開發／維運輔助腳本規範
├── src/                            # 主要原始碼
├── tests/                          # 自動化測試
├── .editorconfig                   # 跨編輯器格式規範
├── .env.example                    # 環境變數範本（不含真實金鑰）
├── .gitignore                      # 跨語言／跨平台忽略清單
├── CONTRIBUTING.md                 # 分支、Commit 與 PR 協作規範
├── LICENSE                         # MIT 開源授權條款
└── README.md
```

## 快速開始

1. **複製儲存庫**

   ```bash
   git clone https://github.com/Huaxinglong-org/Ethan019-bg.git
   cd Ethan019-bg
   ```

2. **建立本地環境變數檔（若需要）**

   ```bash
   cp .env.example .env
   ```

   > 注意：`.env` 已被 `.gitignore` 忽略，請勿將真實金鑰或 Token 提交至公開版本庫。

3. **開始開發**
   - 將主要程式碼放入 `src/`。
   - 將測試案例放入 `tests/`。
   - 新增任何開發或部署腳本至 `scripts/` 並更新 [scripts/README.md](scripts/README.md)。
   - 確認技術棧後，於 `.github/workflows/ci.yml` 補上對應的 lint、test 與 build 步驟。

## 相關文件

- [架構說明（docs/architecture.md）](docs/architecture.md)
- [架構決策紀錄（ADR-0001）](docs/decisions/0001-repository-structure.md)
- [協作指南（CONTRIBUTING.md）](CONTRIBUTING.md)
- [腳本規範（scripts/README.md）](scripts/README.md)

## 授權條款

本專案採用 [MIT License](LICENSE)。