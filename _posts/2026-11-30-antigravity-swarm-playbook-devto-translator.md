---
layout: post
title: "[Antigravity 實戰] 用 Google Antigravity Swarm 組一支全自動開發團隊：從官方概念、agy-swarm-playbook 拆解到 26 分鐘跑完 PM 建單、三棒開發、QA 驗證與 Merge 關單實錄"
description: "前幾天剛幫 devto-blog-translation-tool 加上 Gemini 圖片翻譯，但專案累積了不少工程技術債。這次決定直接用 Google Antigravity 的 /swarm 功能，把單一 AI 對話升級成一支有 PM、三位 Coder、QA 與 Stall Monitor 的多 Agent 開發團隊。這篇文章先介紹什麼是 Antigravity Swarm（Coordinator、獨立 Git Worktree、共享訊息板與對抗式驗證），接著拆解 Kazunori Sato 開源的實戰範本 agy-swarm-playbook 如何讓 Swarm 穩定跑上數小時，最後完整記錄我今天如何用 /swarm 先做 UX/DX 雙視角健檢，再用 26 分鐘依序完成 3 個高優先度 Issue 建單、PR 開發、測試覆蓋率拉到 92%–100%、CI 四道閘門全綠、QA 驗證並由 PM 驗收合併與關單。"
category:
- AI
- Golang
tags: ["Antigravity", "Swarm", "agy", "Multi-Agent", "Golang", "Gemini", "CI/CD", "GitHub Actions", "Dev.to", "agy-swarm-playbook"]
---

![Antigravity Swarm Board](../images/antigravity-swarm-board-20261130.png)
(參考 : [agy-swarm-playbook](https://github.com/kazunori279/agy-swarm-playbook))

# 前情提要

前幾天剛幫自己的 Dev.to 自動翻譯小工具 [**`kkdai/devto-blog-translation-tool`**](https://github.com/kkdai/devto-blog-translation-tool) 加上了「連中文截圖也一起重畫成英文」的功能（詳見前一篇：[連圖片都一起翻：用 Nano Banana Pro 重畫中文截圖、Gemini 4 Neon 當把關裁判](https://www.evanlin.com/gemini-devto-image-translation/)）。

功能雖然越加越順手，但回頭看整個程式碼庫，身為開發者心裡其實很有數——專案裡累積了不少工程債：同時混用新舊兩套 Gemini Go SDK、核心套件測試覆蓋率掛蛋、CI 只有最陽春的 `go build` 跟 `go test`。

過去遇到這種盤點與重構任務，我通常是在單一對話裡跟 AI 慢慢來回討論、一個檔案一個檔案改；但這次我想直接實測 **Google Antigravity 的 `/swarm`（Swarm）**——看看把單一 Agent 換成「**PM + 多位專職 Coder + 獨立 QA + 監控員**」的多 Agent 協作團隊，到底能跑出什麼樣的節奏與品質。

結果相當驚豔：
- **第一回合（3 分鐘）**：派出 `ux-reviewer` 與 `dx-reviewer` 並行健檢，分別從使用者與開發者角度交出附帶行號證據的優先級清單。
- **第二回合（26 分鐘）**：由 `pm` 先開出 3 個 GitHub Issues（`#9`、`#10`、`#11`），再依序交給三位獨立 workspace 的 Coder 開發與開 PR，每棒都交由 `qa` 實測驗證，最後由 `pm` 驗收、合併 PR（`#12`、`#13`、`#14`）並關閉 Issue。

這篇文章會按照三個段落展開：
1. **什麼是 Antigravity Swarm（`/swarm`）？**
2. **長跑多 Agent 的實戰範本：`kazunori279/agy-swarm-playbook` 核心拆解**
3. **今天用 `/swarm` 實戰重構 `devto-blog-translation-tool` 的完整紀錄與心得**

---

# 一、什麼是 Antigravity Swarm（`/swarm`）？

依據 Google Antigravity 官方文件（[**Antigravity Swarm Docs**](https://antigravity.google/docs/swarm/)），**Swarm（`/swarm`）** 是 Google Antigravity（支援桌面 App 與 `agy` CLI）原生的**多 Agent 協作編排功能**。只要在對話框輸入 `/swarm <你的任務>`，原本的單一對話就會立刻轉換成一支分工明確的 Agent 團隊，而不是把所有檔案、測試與討論塞進同一個容易膨脹失焦的 Context Window 裡。

整個 Swarm 的運作核心由四個關鍵設計組成：

| 核心元件 | 角色與運作方式 | 解決的痛點 |
| :--- | :--- | :--- |
| **Coordinator（協調者）** | 你唯一直接對話的入口。負責拆解任務、派發 Brief、調度人員與把關結果，**原則上自己不動手寫扣** | 避免主對話陷入冗長實作細節而忘記全局進度 |
| **Named Workers（專職成員）** | 依照職責命名（如 `coder-sdk`、`qa`、`pm`），各自擁有獨立對話與 **獨立 Git Worktree**（`workspace: "share"`） | 多位 Agent 同時改檔、編譯或切換分支時**絕不互相覆蓋** |
| **Adversarial Verifier（獨立驗證者）** | 專責讀 Diff、跑測試、核對驗收標準（AC），**只回報問題不直接改扣**，打回給原開發者修正 | 避免「球員兼裁判」自己改壞又自己說過關 |
| **Shared Message Board（共享訊息板）** | Append-only 的公開溝通板。成員靠 `@name` 互相喚醒交接，**待機（`waiting`）時零 Token 消耗** | 溝通過程全透明，可隨時用 `/swarm board`（快捷鍵 `Alt + S`）即時監看 |

在操作介面上，Antigravity 也提供了 **Swarm UI & Live Board**：透過 `/swarm board`（預設快捷鍵 `Alt + S`）可以打開即時看版，看到每位成員目前是 `working` 還是 `waiting`、每個人的工具呼叫紀錄與交接順序，必要時也能直接點進去看進度或透過 Coordinator 介入調整方向。

### 什麼時候該用 `/swarm`？什麼時候單一 Agent 就好？

- **適合用 `/swarm`**：可明確切分責任邊界或角色的任務——例如跨模組重構、雙視角平行審查（UX vs. DX）、或是「PM 建單 → Coder 開發 → QA 驗證 → PM 合併」這種需要角色隔離與把關的開發流程。
- **不需要用 `/swarm`**：單一檔案的小修小補、快速改一行 bug 或線性小原型，這類情境直接用單一 Agent 反而更快、更省 Token。

---

# 二、實戰範本拆解：`kazunori279/agy-swarm-playbook`

熟悉了官方的 `/swarm` 基本機制後，下一個自然會浮現的問題是：**「如果我要讓 `/swarm` 不只跑 15 分鐘，而是像一支真正的工程團隊那樣連續跑上好幾個小時、清完幾十個 Issue，該怎麼設計？」**

Google 的 Kazunori Sato 針對這個問題開源了一套非常精彩的實戰手冊與範本專案：**[`kazunori279/agy-swarm-playbook`](https://github.com/kazunori279/agy-swarm-playbook)**。這是作者歷經多次 12 小時基準測試（benchmark runs）沉澱出來的操作心法，不只整理成可直接安裝的 `agy` skill，還附帶了一個 5 分鐘入門範例與一個真實的 92-issue 完整專案。

作者在 README 一開頭就點出了一個極為精準的洞察：

> `/swarm` 原生設計適合 3–20 分鐘的任務。一旦硬拉長到整個 Backlog，Coordinator 就會變成瓶頸、訊息板會被洗滿，最後沒人知道下一件該做什麼。**解法不是寫出更長的 Prompt，而是把「狀態」與「機械化流程」移出 Swarm 之外。**

## 1. Playbook 的三大核心招式

1. **狀態住在訊息板之外（State lives outside the board）**
   不要把任務清單記在 Coordinator 的腦袋裡（一遇到 Context Compaction 就會遺失）。改用 **GitHub Issues** 當任務清單、用 **Labels**（例如 `claimed:dev-3`）當認領鎖、用 `Blocked by: #N` 表達相依性；Swarm 訊息板上只留一行簡短訊號（如 `[review] #12`、`[merged] #12`）。
2. **機械流程交給腳本，模型只做需要判斷的事（Code for mechanics, models for judgment）**
   認領 Issue（`ready.sh` / `claim.sh`）、Rebase、搶 Merge Lock、跑檢查與推上 `main`（`land.sh`）全部寫成確定性的腳本；LLM Worker 專心寫程式，Reviewer 專心審 Diff。
3. **「修問題」與「找問題」分離（The swarm fixes, a workflow finds）**
   Swarm 裡的 Worker 專心清空 Backlog；另外用 `run_workflow` 定時觸發 `ux_sweep.py`，像真實使用者一樣去操作已部署的 App，找到新問題就直接開成新 GitHub Issue，讓團隊永遠有明確的工作來源。

## 2. 血淚換來的關鍵數據（Ten Practices 精選）

`agy-swarm-playbook` 最有價值的部分在於它把每一條守則背後「沒照做會發生什麼慘劇」的真實數據都列出來了：

| 守則 | 沒照做的真實代價（來自 Playbook 12 小時實測） |
| :--- | :--- |
| **Worker 自己認領下一個 Issue** | 改由 Worker 主動認領並依序 land 後，Merge Conflict 從 **84 次合併中發生 47 次**降到 **0 次** |
| **機械流程寫成腳本，別靠 LLM Coordinator 硬撐** | 過度依賴 LLM Coordinator 調度，曾發生單次卡住就白白浪費 **103 分鐘** |
| **鎖前先審、鎖內快檢、推後全檢** | 曾因看起來乾淨的 rebase 沒在推上後重跑全套檢查，導致線上壞了 **58 分鐘** |
| **Coordinator 絕對不動手做技術活** | 一旦 Coordinator 自己寫扣，Context 迅速膨脹變慢，沒人盯場的 Swarm 會悄悄停擺 |
| **漸進擴編、設上限、適時退休 Worker** | 一次開太多會引發 Quota Storm；活太久的 Worker 歷經 **28 次 Compaction** 後會開始偏離規範 |
| **用新鮮的眼睛驗證（截圖＋另一個 Agent）** | 曾有 Agent 連續 **10 小時**回報「地圖存在」，結果人類和另一個 Reviewer 打開截圖全是一片空白 |

## 3. 兩個內建範例與快速體驗

Playbook 專案裡直接提供了兩個由淺入深的範例，非常適合拿來練手：
- **`examples/01-hello-swarm/`**：只需 Python 標準庫、包含 **5 個 Issues**，大約 **5 分鐘**就能親眼看到 Worker 認領 `#1` → Reviewer 核准 → `land.sh` 拿鎖合併到 `main` 的完整循環。
- **`examples/02-live-ai-concierge/`**：重量級真實專案，內含完整規格書、12 張 UI 截圖、初始骨架與高達 **92 個 Issues** 的 Backlog，用來驗證長時段團隊協作。

只要本機裝好 `agy`、`gh`（已登入）、`git` 與 Python 3.10+，幾行指令就能跑起第一個 5 分鐘範例：

```bash
git clone https://github.com/kazunori279/agy-swarm-playbook
cd agy-swarm-playbook
tools/new_project.sh examples/01-hello-swarm/template examples/01-hello-swarm/backlog.md <your-handle>/hello-swarm --private
cd hello-swarm && agy
```

---

# 三、實戰紀錄：用 `/swarm` 改造 `devto-blog-translation-tool`

看完官方文件與 `agy-swarm-playbook` 的設計哲學後，今天我直接在自己的 [**`kkdai/devto-blog-translation-tool`**](https://github.com/kkdai/devto-blog-translation-tool) 上跑了一趟完整的 `/swarm` 實戰。

整個過程分成兩個明確階段：**先做雙視角健檢**，再把**開發者角度（DX）的 3 個高優先度需求**交給一支「PM + 三位 Coder + QA + Monitor」的團隊依序交付落地。

## 第一回合（12:07–12:10，耗時 3 分鐘）：UX × DX 雙視角並行健檢

我先對 Swarm 下了一個開放式指令：

> `/swarm 幫我思考一下這個還有哪些可以優化，從使用者，開發者的角度來出發`

Coordinator 沒有自己把整個 repo 讀完，而是立刻切出兩位唯讀審查員並行作業，同時掛上一個負責防卡死的 `monitor`：
- **`ux-reviewer`（使用者角度）**：檢視操作流程、CLI 互動、Frontmatter 處理、圖片翻譯成本透明度與設定門檻。
- **`dx-reviewer`（開發者角度）**：實跑 `go test -race -cover ./...`、檢查 `go.mod` 相依性、架構耦合、CI 設定與安全腳本。

不到 3 分鐘，兩位審查員就把各自附帶精確檔案與行號的優化報告貼回訊息板，由 Coordinator 彙整成優先級清單。其中**開發者角度（DX）最高優先度的三大技術債**非常扎實：
1. **雙重 Gemini SDK 並存且每次呼叫都重建 Client**：`go.mod` 同時依賴已棄用的 `github.com/google/generative-ai-go` 與新版 `google.golang.org/genai`，而且每次翻譯文字或圖片都重新建立並關閉連線，文字回應擷取也未過濾 thinking model 的 `Thought` part。
2. **核心套件高度耦合、測試覆蓋率掛蛋**：`translator.Service` 直接依賴具體型別 `*devto.Client` / `*gemini.Client`，`devto.Client` 的 `baseURL` 又寫死為常數，導致 `internal/devto`、`internal/utils/language.go`、`internal/utils/markdown.go` 覆蓋率都是 **0%**，`internal/translator` 只有 **10.9%**。
3. **CI 品質閘門太薄弱、安全腳本無法在 CI 跑**：`.github/workflows/go.yml` 只跑 `go build` 與 `go test`，沒有 `-race`、`go vet`、`gofmt`、`golangci-lint`、`govulncheck` 或密鑰掃描；`test_security.sh` 在沒有 `.env` 的乾淨環境下甚至會直接 `exit 1`。

---

## 第二回合（13:11–13:37，耗時 26 分鐘）：PM 建單 → 三棒依序開發 → QA 驗證 → PM 驗收合併

看到這三項高優先度技術債後，我借鏡了 `agy-swarm-playbook`「**把任務狀態交給 GitHub Issues、角色職責嚴格分離**」的精神，直接對 Swarm 下達了第二道指令：

> `/swarm 先從開發者角度的高優先度開始做，PM 先寫入 issue, 然後分工給三個 coder 依序將三個需求寫完，給 QA 驗證後，由 PM 來驗收完畢 merged 跟 close issue`

這次的團隊編制與交接 pipeline 長這樣：

```mermaid
flowchart LR
  Coord["Coordinator<br/>調度與開關人員"] --> PM["PM (pm)<br/>建立 Issues #9~#11"]
  PM --> C1["Coder 1 (coder-sdk)<br/>獨立 Worktree<br/>Issue #9 → PR #12"]
  C1 --> QA["QA (qa)<br/>獨立 Worktree<br/>實測 + 核對 AC"]
  QA --> PM2["PM 驗收<br/>Merge PR + Close Issue<br/>同步本地 main"]
  PM2 --> C2["Coder 2 (coder-tests)<br/>從最新 main 開工<br/>Issue #10 → PR #13"]
  C2 --> QA
  PM2 --> C3["Coder 3 (coder-ci)<br/>從最新 main 開工<br/>Issue #11 → PR #14"]
  C3 --> QA
```

這裡有兩個設計非常關鍵：
- **所有寫扣與測試角色都配發獨立 Git Worktree（`workspace: "share"`）**：不只三位 Coder 各自隔離，連 `qa` 也獨立一個 worktree 來 `git fetch && git checkout` 測 PR 分支，確保 `pm` 所在的根目錄永遠乾乾淨淨維持在 `main`。
- **用完即退、依序從最新 `main` 啟動下一棒**：每當 `pm` 把上一棒的 PR 合併並 `git pull --ff-only origin main` 後，Coordinator 才 `kill` 掉剛收工的 Coder 並啟動下一位 Coder。這樣下一位 Coder 拿到的工作區**天然就站在最新 `main` 上**，全程 **0 次 Merge Conflict**！

### 實際執行時間軸與戰果

從 `13:11` 下指令到 `13:37` 三個 Issue 全數關閉，全程只花了 **26 分鐘**：

| 時間 | 負責成員 | Issue / PR / Commit | 實際完成內容與驗證數據 |
| :--- | :--- | :--- | :--- |
| `13:11–13:12` | **`pm`** | 建立 Issues [#9](https://github.com/kkdai/devto-blog-translation-tool/issues/9)、[#10](https://github.com/kkdai/devto-blog-translation-tool/issues/10)、[#11](https://github.com/kkdai/devto-blog-translation-tool/issues/11) | 確認 `gh auth` 與 `main` 狀態，將 3 個 DX 需求寫成含完整驗收標準（AC）的 GitHub Issues |
| `13:13–13:19` | **`coder-sdk` → `qa` → `pm`** | [PR #12](https://github.com/kkdai/devto-blog-translation-tool/pull/12) (`c7f6ff9`)<br/>Closes `#9` | 全面遷移至 `google.golang.org/genai`、移除 `generative-ai-go` 與直接依賴 `google.golang.org/api`、`NewClient` 重用單一 `*genai.Client`、過濾 `Thought` parts、新增 `client_test.go`（`internal/gemini` 覆蓋率 **38.8% → 75.2%**，7 檔 `+482/-84` 行） |
| `13:19–13:25` | **`coder-tests` → `qa` → `pm`** | [PR #13](https://github.com/kkdai/devto-blog-translation-tool/pull/13) (`2f052c3`)<br/>Closes `#10` | `translator.Service` 改採 `ArticleClient` / `TextTranslator` 介面；`devto.Client` 加入 `WithBaseURL` / `WithHTTPClient` 與 `Retry-After`；補寫 `+1,300` 行單元測試，覆蓋率全面飆升（詳見下表） |
| `13:26–13:37` | **`coder-ci` → `qa` → `pm`** | [PR #14](https://github.com/kkdai/devto-blog-translation-tool/pull/14) (`6759615`)<br/>Closes `#11` | 升級 `.github/workflows/go.yml` 為 4 個 CI Jobs（`Build, Test & Format`、`golangci-lint`、`govulncheck`、`Secret Scan (gitleaks)`）、新增 `.golangci.yml`（v2）、修正 `test_security.sh` 並一次清完 10 項 lint 警示，**4/4 GitHub Actions 全綠** |

### 測試覆蓋率前後對照

跑完前兩棒後，`go test -race -cover ./...` 的變化非常有感：

| Package | 改造前覆蓋率 | 改造後覆蓋率 |
| :--- | :---: | :---: |
| `internal/translator` | 10.9% | **100.0%** |
| `internal/utils` | 48.9% | **100.0%** |
| `internal/devto` | 0.0% | **92.7%** |
| `internal/images` | 84.1% | **84.1%** |
| `internal/gemini` | 38.8% | **75.2%** |

### 實戰中一個很亮眼的小插曲：Stall Monitor 真的有發揮作用

在第三棒 `coder-ci` 跑完本地測試、推上 PR #14 等待 GitHub Actions 驗證的過程中，因為跑四個 CI Jobs 花了幾分鐘，訊息板短暫安靜了一段時間。結果在 `13:34`，背景的 **`monitor`** 偵測到所有成員都處於靜默，主動跳出來發了一則提醒：

```text
@coder-ci [stall] #18 (posted at 13:26) is for you and has no reply; everyone else is waiting.
```

這句提醒立刻把 `coder-ci` 喚醒，確認 `gh pr checks 14` 四個 Job 全數綠燈後，順暢交棒給 `qa` 複測、再交給 `pm` 合併關單。這種「沒事安靜不燒 Token，卡住時精準叫醒該動的那個人」的機制，在實際開發流程裡非常實用。

---

# 四、實戰心得與 `/swarm` 導入檢查清單（Checklist）

實際把官方 `/swarm` 跟 `agy-swarm-playbook` 的觀念套在真實專案跑過一輪後，我整理出 5 點最直接的導入心得，準備試玩 `/swarm` 時可以直接對照：

- [ ] **1. 角色分工與權限邊界先講死**：寫扣的只管寫扣發 PR、`qa` 只管驗證絕不自己偷改扣、`pm` 只管建單與驗收合併。光把這條界線劃清楚，就能避開絕大多數「AI 自己寫、自己改測試讓它過」的盲點。
- [ ] **2. 讓狀態落地到 GitHub Issues & PRs**：呼應 `agy-swarm-playbook` 第一條守則——把需求與驗收標準寫進 GitHub Issue，每個階段產出真實的 PR 與 CI Check 紀錄。就算中途需要暫停或換人接手，所有脈絡都清清楚楚留在 GitHub 上。
- [ ] **3. 善用獨立 Worktree + 依序從最新 `main` 開工**：若幾個需求之間有前後相依（像這次的 SDK 改寫 → 補測試 → 加嚴格 Linter），不要硬要全部同時改同一個 repo；讓前一個 PR 合併、本地 `main` 同步後再開下一棒的 `share` worktree，可以直接換來 0 衝突的開發體驗。
- [ ] **4. 幫 Swarm 加上 `monitor`，並讓 Coordinator 保持輕量**：Coordinator 只負責看回報、判讀與開關人員，不要自己跳下去讀大檔或寫程式碼；搭配 Stall Monitor，整支團隊幾乎不需要人類手動催進度就能自己走到終點。
- [ ] **5. 規模擴大時，直接升級採用 `agy-swarm-playbook` 的腳本化做法**：如果今天只有 3–5 個 Issue，像這次由 Coordinator + PM 協作已經綽綽有餘；但如果你的 Backlog 有幾十個 Issue、想跑上好幾個小時，建議直接把 `kazunori279/agy-swarm-playbook` 的 `ready.sh`、`claim.sh`、`land.sh` 與 `ux_sweep.py` 引進專案，把機械化的搶鎖與合併徹底交給程式碼。

---

## 參考資料與專案連結

- **Google Antigravity Swarm 官方文件**：[https://antigravity.google/docs/swarm/](https://antigravity.google/docs/swarm/)
- **長時段 Swarm 實戰範本**：[`kazunori279/agy-swarm-playbook`](https://github.com/kazunori279/agy-swarm-playbook)
- **本次實戰改造專案**：[`kkdai/devto-blog-translation-tool`](https://github.com/kkdai/devto-blog-translation-tool)（Issues [#9](https://github.com/kkdai/devto-blog-translation-tool/issues/9)、[#10](https://github.com/kkdai/devto-blog-translation-tool/issues/10)、[#11](https://github.com/kkdai/devto-blog-translation-tool/issues/11) 與 PRs [#12](https://github.com/kkdai/devto-blog-translation-tool/pull/12)、[#13](https://github.com/kkdai/devto-blog-translation-tool/pull/13)、[#14](https://github.com/kkdai/devto-blog-translation-tool/pull/14)）
