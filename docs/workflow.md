這是一份可以直接放進新專案（例如 `docs/workflow.md` 或 `CONTRIBUTING.md`）的 Markdown 開發與協作指南，整合了前面討論的 **PR/FAQ → Architecture Overview → ADR → Tech Stack / Dev Env → GitHub Issue / Branch / PR 循環** 完整流程。

你可以直接複製下方內容存檔，並依專案實際需求微調目錄名稱或分支前綴：

```markdown
# 專案設計、文件維護與 GitHub 開發工作流指南

本文件定義專案從「產品構想、系統架構設計、技術決策」到「日常功能開發與 GitHub 協作」的標準流程，確保程式碼、文件與架構決策維持一致且可追溯。

---

## 1. 專案文件架構與職責分工

專案採用 **Docs-as-Code（文件即程式碼）** 原則，所有設計與決策文件皆納入 Git 版控，與程式碼同步演進。

```text
project-root/
├── README.md                  # 專案入口：簡介、技術棧摘要、快速啟動、文件導覽
├── CONTRIBUTING.md            # 協作規範：分支命名、Commit 規則、PR 檢查清單（或併入本檔）
└── docs/
    ├── prfaq.md               # 【產品願景】Why & What：目標客群、解決痛點、核心價值
    ├── tech-stack.md          # 【技術總表】目前採用的技術棧、版本基準與對應 ADR 索引
    ├── development.md         # 【開發環境】本機環境建置、依賴啟動、環境變數與常用指令
    ├── workflow.md            # 【工作流程】本文件：設計與 GitHub 開發協作規範
    ├── architecture/
    │   ├── overview.md        # 【系統藍圖】整體架構、模組邊界、資料流與部署拓撲（持續更新）
    │   └── data-flow.md       # 【資料規格】核心資料流轉、狀態機、錯誤處理與冪等設計
    ├── api/
    │   └── openapi.yaml       # 【介面契約】API 規格定義（前後端或模組對接基準）
    └── adr/                   # 【決策紀錄】Architecture Decision Records（只增不改）
        ├── 0000-template.md
        └── 0001-....md

```

### 各類文件的定位與維護原則

| 文件類型 | 回答的核心問題 | 更新頻率與規則 |
| --- | --- | --- |
| **PR/FAQ** | 我們為誰解決什麼問題？產品長什麼樣子？ | **極少變動**。除非產品方向重大轉向，否則維持不變。 |
| **Architecture Overview** | 系統「目前」由哪些元件組成？資料如何流動？ | **持續演進（Living Doc）**。永遠反映系統當下最新的架構全貌（建議使用 Mermaid 繪圖）。 |
| **ADR** | 當初「為什麼」選方案 A 而不選方案 B？犧牲了什麼？ | **只增不改（Append-only）**。合併後不修改歷史內容；若未來推翻舊決策，新增一篇新 ADR 並將舊篇狀態標記為 `Superseded`。 |
| **Tech Stack & Development** | 專案「現在」用了哪些技術？新環境怎麼跑起來？ | **隨基礎設施變動更新**。每當 ADR 拍板新工具或環境依賴變更時同步更新。 |
| **API / Feature Spec** | 介面參數、回應格式與業務狀態機細節為何？ | **隨功能開發同步更新**。作為開發與測試的具體契約。 |

---

## 2. 階段一：設計與技術決策流程（從 0 到 1）

在新專案啟動或進行重大架構調整時，依循以下順序收斂設計：

1. **確立願景與初版骨架**
* 建立 `docs/prfaq.md` 明確定義產品目標與邊界。
* 建立初版 `docs/architecture/overview.md`（v0.1），畫出系統邊界與主要模組，尚未拍板的技術元件先標記為 `TBD`。


2. **針對關鍵決策開立 GitHub Issue**
* 凡涉及**高改動成本、跨模組影響或多種可行方案取捨**的項目（如資料庫選型、認證機制、非同步架構），在 GitHub 開立 Issue 追蹤（建議加上 `architecture` 或 `decision` 標籤）。


3. **開分支撰寫 ADR 並更新藍圖**
* 從最新 `main` 切出文件分支（如 `docs/1-database-selection`）。
* 新增 `docs/adr/0001-<決策主題>.md`，寫明：背景（Context）、考慮選項（Options）、最終決定（Decision）與影響／取捨（Consequences）。
* **同步更新** `docs/architecture/overview.md`、`docs/tech-stack.md` 與 `docs/development.md`（若已確定環境需求）。


4. **透過 Pull Request 拍板定案**
* 發出 PR 並關聯對應 Issue（描述欄寫 `Closes #<Issue編號>`）。
* Review 確認後合併進 `main`，Issue 自動結案，決策正式生效。



---

## 3. 階段二：工程落地與日常功能開發流程

核心架構定案後，所有功能開發、Bug 修復與重構皆遵循 **Issue → Branch → Commit → PR → Merge** 循環。

### 步驟 1：建立或認領 GitHub Issue

* 每個獨立任務對應一張 Issue，寫清楚**目標背景、實作範圍與驗收條件（Acceptance Criteria）**。
* 大型功能先拆解為可獨立交付、可測試的小型 Issue（Vertical Slice），並歸入對應的 `Milestone`（如 `v0.1.0-mvp`）。
* *例外*：極小的文字錯字或數分鐘可完成的微調，可直接開分支處理，不強制先建 Issue。

### 步驟 2：建立開發分支（Branching）

永遠從最新的 `main` 分支切出工作分支，並帶上對應的 Issue 編號：

```bash
git checkout main
git pull origin main
git checkout -b feat/12-user-authentication

```

#### 分支命名慣例

* `feat/<issue編號>-<簡短描述>`：新功能開發（例：`feat/12-user-authentication`）
* `fix/<issue編號>-<簡短描述>`：Bug 修復（例：`fix/18-token-expiry-error`）
* `docs/<issue編號>-<簡短描述>`：純文件或 ADR 更新（例：`docs/5-adr-cache-strategy`）
* `refactor/<issue編號>-<簡短描述>`：程式碼重構（不改變外部行為）
* `chore/<issue編號>-<簡短描述>`：建置腳本、CI/CD、套件升級或專案設定

### 步驟 3：小步提交與 Commit 訊息規範

開發過程中保持小粒度、語意清楚的 Commit，方便 Review 與未來回溯。建議採用 **Conventional Commits** 格式：

```text
<type>(<scope>): <簡短說明>

[選填：詳細說明修改原因與影響]

```

* 常用 `type`：`feat`（新功能）、`fix`（修錯）、`docs`（文件）、`refactor`（重構）、`test`（測試）、`chore`（雜項／建置）。
* 範例：`feat(auth): implement JWT access and refresh token flow`

### 步驟 4：同步更新相關文件（Definition of Done）

在發出 PR 前，確認本次程式碼異動是否影響既有文件，**務必在同一個分支與 PR 中順手更新**，不另開「以後補文件」的工單：

* 新增或修改 API → 更新 `docs/api/openapi.yaml`
* 新增環境變數、套件或啟動指令 → 更新 `docs/development.md` 與 `.env.example`
* 調整跨模組架構或資料流 → 更新 `docs/architecture/overview.md` 或 `data-flow.md`
* 推翻既有重大技術決策 → 新增 `docs/adr/XXXX-*.md` 並更新舊 ADR 狀態

### 步驟 5：發起 Pull Request（PR）與合併

1. 推送分支至 GitHub 並建立 Pull Request：
```bash
git push -u origin feat/12-user-authentication

```


2. **PR 描述欄必填要素**：
* **關聯 Issue**：使用 `Closes #<編號>`（或 `Fixes #<編號>`），讓 PR 合併時自動關閉對應 Issue。
* **變更摘要**：簡述本次改動內容、驗證方式與注意事項。


3. **合併前檢查清單（PR Checklist）**：
* [ ] 本地與 GitHub Actions CI（編譯、Linter、單元／整合測試）全數通過。
* [ ] 沒有誤提交機密資訊（API Key、`.env`、密碼）或暫存雜檔。
* [ ] 對應的 API 規格、環境說明或架構文件已同步更新。


4. **Merge 與清理**：
* 確認無誤後合併回 `main`（建議使用 `Squash and merge` 保持主線歷史整潔，或依團隊設定使用 `Merge commit`）。
* 合併完成後刪除遠端與本地已合併的功能分支。



---

## 4. 決策判斷速查表（什麼時候該寫什麼？）

| 遇到的情境 | 是否開 Issue | 分支前綴 | 需更新的文件 |
| --- | --- | --- | --- |
| 決定核心架構、資料庫、通訊協定等重大選型 | **是** | `docs/` | 新增 `adr/` + 更新 `architecture/overview.md`、`tech-stack.md` |
| 開發新業務功能（如登入、匯出報表） | **是** | `feat/` | 視需要更新 `api/`、`development.md` 或功能說明 |
| 修復系統錯誤或異常行為 | **是** | `fix/` | 若涉及行為規格變更則更新對應文件 |
| 開發途中發現原選型踩雷，決定更換技術方案 | **是** | `docs/` 或 `refactor/` | 新增 `adr/`（標記舊 ADR 為 `Superseded`）+ 更新 `tech-stack.md`、`development.md` |
| 調整函式命名、區域變數或單一檔案內部重構 | 視規模而定 | `refactor/` | 無需更新架構文件 |

```

```
