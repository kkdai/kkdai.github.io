---
layout: post
date: 2026-12-13 01:00:00 +0800
title: "[Kalamos 開發過程] 用 pstack 讓 Kalamos 變得更可靠：從 0.15.0 事故出發，用 /correct、TLA+ 與 verify skill 把教訓變成結構，一路修到 0.15.3 與 0.16.0"
description: "Kalamos 的 0.15.0 啟動後完全無法開啟檔案：錯誤只會出現在正式 build，單元與 e2e 測試全綠，真實 App 煙霧測試其實早就抓到了，但合併流程沒有把它當成必要條件。這篇記錄我之後怎麼用 pstack 的三個 skill 處理：/correct 把 6 類反覆出現的錯誤變成強制機制、/create-formal-verification-skill 用 TLA+ 為存檔安全建模（5 個 property、約 50 萬個狀態，找到 2 個 bug）、/create-verification-skill 讓 agent 驅動真實 App 並留下證據。重點放在流程：找到問題、重現、修好、模型轉為 pass、在真實 App 模擬當機（#200 → 0.15.3），以及修完之後怎麼確保不會再犯。也誠實寫出踩到的坑：TLA+ 的 sync commit 碰上 squash 合併卡住發版（#207、#208）、pgrep 誤判，以及 Rust target 資料夾把硬碟塞滿。"
category:
- AI
- Claude Code
tags: ["Kalamos", "pstack", "poteto-mode", "TLA+", "Formal Verification", "Property-based Testing", "Tauri", "Rust", "Claude Code", "Herdr"]
---

![pstack 在 Kalamos 的三個 skill：/correct 把反覆犯的錯變成規則、TLA+ 驗證最危險的地方、verify 驅動真實 App，三者的產出都進 CI 並互相回饋](../images/kalamos-pstack-01-loop.png)

# 前情提要

前面幾篇 Kalamos 開發紀錄，聊過[開源之後的功能演進與審查外部 PR](/kalamos-dev-open-source-collaboration/)、[Windows 實作的注意事項](/kalamos-dev-windows-support/)，以及[自動更新需要注意的地方]({% post_url 2026-11-25-kalamos-dev-auto-update %})。這幾篇的共同點是：我（維護者）負責決定方向，Claude Code 當 PM 拆 issue、審 PR，coder 寫程式，一路把 Kalamos 從 `v0.2` 帶到 `v0.14`。

上一篇我把 Lauren Tan（poteto）的 **pstack** 用在 LINE Bot「名片小幫手」上：[套用 pstack 優化 linebot-namecard-go]({% post_url 2026-12-07-pstack-claude-code-namecard-go %})。pstack 的理念、pstack-claude 的安裝方式與怎麼挑 skill，那篇都寫過了，**這篇不重複**，直接進入 Kalamos 的實戰。

名片小幫手是「沒有出事，只是同類 bug 一直被 PM 抓到」；Kalamos 則是**真的出事了**。這篇的主軸是流程：

1. 事故發生之後，我怎麼決定要用 pstack
2. 三個 skill 各自負責「找出問題」的哪一段
3. 找到問題之後，怎麼一路修到發版（以 #200 為例）
4. 修完之後，怎麼確保不會再犯（包括 pstack 自己的產出也會壞）

---

# 為什麼 Kalamos 需要 pstack：0.15.0 事故

2026-12-06 那天，我們一口氣發了 `0.14.0` 與 `0.15.0`。`0.15.0` 帶來失效連結提示（#186）與從範本新增文章（#187）。發版後馬上發現：**編輯器初始化失敗，完全無法開啟檔案。** 同一天稍晚，我們就發了 `0.15.1` 修正。

## 錯在哪裡

原因（PR #192 的說明）很典型，也很讓人火大：

- `link-autocomplete.ts` 的 `parseMarkdownHeadings` 呼叫了 `@codemirror/lang-markdown` 的 `markdown()`。
- 但正式 build 會用 #146 引入的 plugin（`scripts/lazy-markdown-html-plugin.mjs`）把它換成**一個會丟錯的 stub**，目的是讓啟動更快。
- dev server、單元測試與 Playwright e2e 都不會套用這個 plugin，所以**測試全部通過**。
- 在 `0.14.0`，這個函式只有輸入 `other.md#` 時才會被呼叫；#186 讓它在啟動時就被呼叫，`0.15.0` 因此整個壞掉。

最不舒服的是下面這一點：**我們其實有抓到。** #175 的「真實 App 煙霧測試」（macOS + Windows，打開真正的 Tauri App 走 6 個固定步驟）從 #186 合併之後就一直是紅燈，正好抓到這個錯誤。但是我們的合併流程沒有把它列為必要條件，PR 還是被合併了。

也就是說，防線是有的，**只是它是「應該要看」，而不是「不看就不能合併」。**

## 當下的處置

- `0.15.0` 的 Release 頁最上面加上警告，請使用者改用 `0.15.1`；
- 當下把 GitHub 的 Latest 暫時改回 `0.14.0`，避免更多人在這段期間下載到壞掉的版本；
- 流程上規定：**合併前必須等真實 App 煙霧測試通過**；
- PR #192 的修正：改用和編輯器相同的 `createMarkdownSupport()`，並新增 `tests/no-markdown-stub-call.test.mjs`，任何原始碼只要從 lang-markdown 匯入 `markdown` 就會失敗。

到這裡為止，其實就是一般的事後處理：修好、加一個測試、流程上叮嚀。但我越想越不對勁。這個修法的本質，仍然是「我們這次學到了教訓，並且希望下次記得」。

名片小幫手那篇的結論是：**審核抓得到 bug，但結構才能讓 bug 不再回來。** 這次換成 Kalamos 自己來驗證這個說法。

---

# 先小試一次：#194 智慧貼上的表格與條列

在把三個 skill 全開之前，我先挑了一個小而具體的任務練手：**#194**。

這個 issue 的起因是一位日本使用者在 Threads 上的留言：他整理現場聯絡和文件時，貼上的**表格和條列很常跑掉**，還問我們貼上之後比較常用表格還是條列。PM 用 `0.13.0` 起的智慧貼上（#174）實測常見的 HTML，確認了幾個真實的問題，包括：

- `colspan` 合併儲存格讓欄位錯位（`c` 跑到第 2 欄）；
- `rowspan` 往下的欄位錯位；
- 儲存格內的 `<br>` 與清單被壓平；
- 用 `<br>` 排的條列被跳脫成 `\-`，貼上後到處是反斜線；
- 日文、中文常用的全形項目符號「・」「•」沒有被認成清單。

這個 issue 的寫法和以往不同。我要求 coder 不只是「修好」，而是同時做三件事：

1. **修正**產品程式碼（表格先展開成完整格線再輸出，`<br>` 與清單轉成 Kalamos 表格使用的 `<br>`）。
2. **用 `/correct` 的精神讓這類錯誤無法再寫出**：建立真實來源的 fixture 語料，寫**結構不變量**，不是逐一手寫預期字串。
3. **在真實 App 驗證**：#175 的 smoke 多一步，用 `ClipboardEvent` 貼上含 `colspan` 的表格與清單，檢查存檔後的內容。

PR #195 的結果：

- 8 個來源（Google Docs、Google Sheets、Excel、Word、Notion、Confluence、一般網頁、GitHub），共 17 個 fixture；
- 不變量：把 HTML 的格線與清單結構，和 **Kalamos 自己的 Markdown 解析器**（`createMarkdownSupport()`）解析回來的結果做比對，列數、欄數、每格文字、清單的項目數與巢狀層級都必須一致，而且輸出中除了 `<br>` 不能有其他 HTML；
- 固定種子的屬性測試：表格與清單各 60 個隨機案例；
- **證明檢查有效：用舊的轉換器去跑，20 項裡有 13 項失敗；修正後全部通過。**

這個「先拿舊版本跑一次，必須會失敗」的步驟，是我這輪最看重的習慣。一個從沒失敗過的測試，你根本不知道它能不能抓到東西。

這個小任務在 `0.15.2` 發版。它同時預演了後面三個 skill 的用法，所以接下來我把三個 skill 各開成一個 issue（#197、#198、#199），各自在獨立的 branch 上處理。

---

# 一、/correct：把 6 類反覆出現的錯誤變成「無法寫出」

**issue #197 → PR #203。**

我先請 PM 把過去審核紀錄裡「至少發生兩次」的錯誤類型整理出來，再交給 `/correct`。`/correct` 的原則是：**用能解決的最高層級來修**，順序是架構、型別、lint（錯誤訊息要直接指出正確做法）、測試，文件最後。

## 六類錯誤與對應的機制

| # | 錯誤類型（證據） | 強制機制 | 重放什麼來證明 |
| :--- | :--- | :--- | :--- |
| 1 | changeset 少了 issue 編號（0.12.0 的 #169、#170；0.13.0 的 #174） | `scripts/check-changesets.mjs`：格式、結尾必須是 `（#編號）`，連 `CHANGELOG.md` 也檢查 | 重放 #170、#174 的原文 → 失敗 |
| 2 | 測試依賴牆鐘時間（#131、#139、#167） | 只有 `tests/e2e/time.ts` 能等待；`no-wall-clock-wait` 擋下其他寫法；既有約 20 處逐一處理 | 重放 preferences、broken-links 的舊程式碼 → 失敗 |
| 3 | 用主機平台規則處理路徑與換行（#175、#144） | `pathFor(platform)`、`host-path-in-platform-function`、`clipboard-eol` | 重放 #175 的原始碼 → 失敗 |
| 4 | fixture 用真實家目錄路徑（#145、#157、#164） | CI 新增 `repo-rules` job，只對 PR 新增的行跑 privacy scan | 重放含真實家目錄路徑（macOS 與 Windows 格式）的 fixture → 失敗 |
| 5 | 主 chunk 一直變大，沒有預算（340 kB → 455 kB） | `check-bundle-size.mjs` + `bundle-budget.json`（ratchet：只擋「變大」超過門檻，調高基準必須在同一個 PR 寫原因） | 在 `main.ts` 靜態 import gemoji → 732 kB → 失敗 |
| 6 | 只有正式 build 才會壞的呼叫（#192） | `lang-markdown-stub` 規則，擋下所有取得 `markdown()` 的途徑（`import *`、動態 `import()`、re-export、別名） | 重放 #192 修正前的原始碼 → 失敗 |

第 6 類就是 0.15.0 事故本身。它在 #192 時只是「加一個測試」，這次升級成**規則表裡的一列**，而且 `/correct` 還主動去查「是不是還有同類風險」：其他 build plugin 有沒有也替換程式碼？結論是沒有（`kalamos-strip-fontsource-woff` 只改 CSS、`kalamos-export-fonts` 是虛擬模組），這個結論也寫進了規則表。

## 為什麼不是「在 AGENTS.md 多寫一句話」

第 1 類是個很好的例子。AGENTS.md **早就有**「changeset 要附 issue 編號」這條規則，但沒有任何機制強制，所以 0.12.0、0.13.0 各漏過一次，事後才補。寫在文件裡的規則，只是「希望 agent 記得」。

所以 `/correct` 要求每一類都回答三件事：證據是什麼、選了哪個層級、**為什麼更高的層級做不到**。例如 changeset 是自由文字，型別無法約束、編號要等人寫，因此只能做到「檢查（lint）」這一層。把這些理由寫進 AGENTS.md 的「規則 ↔ 強制機制」表，下一個 agent 看了就知道這條規則不是隨便訂的。

## 錯誤訊息要教人怎麼改

lint 的錯誤訊息直接指出正確做法，例如 `no-wall-clock-wait` 會告訴你改用 `settleLayout`、`quietPeriod`、`waitRealTime` 其中之一。因為下一個犯錯的多半是 agent，agent 看到訊息就能自己改，不必回頭問我。

## 例外一定要由真人核准

規則允許在違規行加上例外註解：

```text
rule-exception(<規則 id>): reason="…" expires=YYYY-MM-DD approved-by="…"
```

三個欄位都必填、不可過期，而且 **`approved-by` 必須是真人維護者，agent 不得代填**；需要例外時留空並回報 PM，檢查會一直失敗，直到維護者填寫。這呼應了名片小幫手那篇裡「agent 拒絕替人簽 `approved-by`」的插曲。目前 Kalamos 沒有任何例外。

PR #203 的本機驗證：biome、tsc、vitest 762、`node --test` 101、build、bundle check、cargo test、clippy、Playwright 276、macOS 真實 App smoke 6/6。

---

# 二、TLA+：為「存檔安全」建模

**issue #198 → PR #202。**

`/correct` 處理的是「已經發生過的錯」。但 Kalamos 有一個地方，我很不想等它發生第一次：**存檔。**

Kalamos 是 Markdown 編輯器，唯一可能讓使用者「遺失文字」的，就是存檔與外部修改的互動：自動儲存、檔案監看、外部程式改檔、版本歷史，這些參與者彼此交錯，事件還可能延遲、重複、亂序。這種狀態機，測試只能涵蓋「我想得到的順序」，而 TLA+ 可以窮舉**所有**順序。

因為這一節是整篇的核心，我先花點篇幅把 TLA+ 是什麼講清楚，再講怎麼把 Kalamos 的存檔翻成模型。

## TLA+ 是什麼（白話版）

**TLA+** 是 Leslie Lamport 設計的形式規格語言。你不是用它寫程式，而是用它**描述一個系統「有哪些狀態、能做哪些動作」**；**TLC** 則是配套的 model checker，會自動把這個描述裡所有可能的執行順序都走一遍，看看你寫下的規則（invariant）有沒有被打破。一旦打破，TLC 會給你一條從初始狀態走到違規狀態的**最短路徑**，稱為反例（counterexample）。

### 和單元測試差在哪裡

| | 單元測試／e2e | TLA+ + TLC |
| :--- | :--- | :--- |
| 檢查什麼 | 你**想得到**的幾條執行路徑 | 模型裡**所有**可能的交錯順序 |
| 發現問題的方式 | 你先想到某個情境，再寫測試 | 你只寫「什麼絕對不能發生」，由工具找出怎麼發生 |
| 對並發的態度 | 靠運氣或大量重跑（flaky 就是這樣來的） | 每一種「A 先、B 後」與「B 先、A 後」都檢查 |
| 結果 | 通過／失敗 | 通過，或一條可以重播的反例 |
| 代價 | 寫測試 | 寫一份**抽象**的模型，並承擔它和真實程式碼脫節的風險 |

用一個比喻：單元測試像是你挑幾條路開車過去看看；TLC 則是把整張地圖上每一條路都走完。前提是這張地圖必須夠小，而且畫得和真實世界一致。

### 適合用在哪裡

我自己的判斷是三個條件同時成立時值得用：

1. **多個參與者並發**：彼此的動作會交錯，順序不確定；
2. **出錯的代價高**：例如資料遺失、重複扣款；
3. **測試很難觸及**：要碰到壞情況，需要好幾個事件剛好以特定順序發生。

AWS 的工程師在 2015 年的 *Communications of the ACM* 文章〈[How Amazon Web Services Uses Formal Methods](https://cacm.acm.org/magazines/2015/4/184701-how-amazon-web-services-uses-formal-methods/fulltext)〉裡，分享過在 S3、DynamoDB 等關鍵的分散式系統設計上使用 TLA+ 與 TLC 的經驗：模型檢查找到了一些很不容易靠測試遇到的 bug，其中有些反例需要幾十個步驟才會發生。我只引用這篇公開文章的大意，**不引用它的細部數字**；想看細節請直接讀原文。

重點不是 Kalamos 和 AWS 一樣大，而是**問題的形狀一樣**：有幾個彼此獨立行動的參與者，共享同一份狀態（這裡是磁碟上的一個檔案）。

## 把 Kalamos 的存檔翻成模型

模型放在 `formal/save-safety/`，主要是三個檔案：`SaveSafety.tla`（約 260 行的模型）、`base.cfg`（要檢查哪些 invariant、常數怎麼設）、`run.mjs`（一行指令跑所有案例）。

### 參與者、狀態與動作

我先把「誰會動到檔案」列出來，再決定每個參與者在模型裡長什麼樣子：

| 參與者 | 真實世界 | 在模型裡的動作 |
| :--- | :--- | :--- |
| 使用者 | 打字、按 ⌘S、切換分頁、選「保留我的版本」 | `UserEdit`、`ManualSave`、`KeepMine`、`UserReload` |
| 自動儲存 | 每次變更後排程約 1 秒的計時器 | `AutoSave`（`timer` 為真才能觸發） |
| Rust 存檔 | `save_file_checked`：先比 hash、保留歷史、寫暫存檔再 rename | `RustCheck`、`RustWrite`、`ClientResult` |
| 外部程式 | Git、iCloud、別的編輯器改檔、還原內容、刪檔 | `ExtWrite`、`ExtRevert`、`ExtDelete` |
| 磁碟檢查 | 視窗取得焦點、檔案監看事件觸發 `checkTabExternalChange` | `CheckMissing`、`CheckSame`、`CheckBaseline`、`CheckDiverged`、`ApplyReload` |
| 當機後還原 | `restoreRecovery()`（#200 之後才建模） | `Init` 的「從復原檔開始」分支 |
| 時間 | 版本歷史的 5 分鐘節流 | `Tick` |

「內容」被抽象成**數字**：每種不同的文字就是一個 id，檔案不存在是特殊值 `None`。模型不在乎文字寫什麼，只在乎「磁碟上的內容」「編輯器裡的內容」「Kalamos 最後一次看到的內容（baseline）」這三者是否相同。這種抽象很重要：它讓狀態數可以小到窮舉得完。

狀態變數也直接對應到真實程式碼，例如 `disk`（磁碟內容）、`buf`（編輯器內容）、`dirty`（有未儲存修改）、`baseline`（`tab.external.baseline.hash`）、`status`（`synced`／`conflict`／`missing`）、`hist`（版本歷史裡有哪些內容）、`timer`（自動儲存計時器），以及存檔進行到哪一步的 `sPh`（`inCheck`、`inWrite`、`inResult`）。

**最關鍵的設計**：一個 TLA+ 動作等於一個「不可分割」的程式碼步驟。比對 hash 是一個動作（`RustCheck`），寫檔是另一個動作（`RustWrite`）；它們之間，外部程式或使用者可以插入任何動作。**交錯就是這樣產生的。**

### 5 個 property 的白話意思

我把想要的保證轉成 5 個精確的 invariant（模型裡用「幽靈變數」記錄壞事有沒有發生過，invariant 就是這些變數永遠為假）：

| Property | 白話文 |
| :--- | :--- |
| `NoSilentOverwrite` | 磁碟內容被外部改過、Kalamos 還沒看過，只有使用者明確選「保留我的版本」才會寫入 |
| `HistoryBeforeOverwrite` | 被覆寫的外部內容，一定已經留在版本歷史裡 |
| `NoAutosaveWhileConflict` | 衝突橫幅出現期間，不會自動儲存 |
| `NoLostUnsavedEdit` | 自動重新載入不會蓋掉使用者還沒存的輸入 |
| `NoSpuriousExternalChange` | Kalamos 自己的存檔，不會被誤判成外部修改 |

### 節錄一小段模型，逐行讀

光講抽象很難懂，我從 `SaveSafety.tla` 節錄兩段，一段是「Rust 比對 hash」的動作，一段是 invariant。（為了易讀，我省略了不相關的部分。）

```tla
RustCheck ==
    /\ sPh = "inCheck"
    /\ IF sExp = None
         THEN /\ sPh' = "inWrite"
         ELSE IF disk = None
         THEN /\ sPh' = "inResult" /\ sRes' = "missing"
         ELSE IF disk # sExp
         THEN /\ sPh' = "inResult" /\ sRes' = "conflict"
         ELSE /\ sPh' = "inWrite"
    /\ UNCHANGED <<disk, buf, dirty, baseline, ...>>   \* 其餘變數都不動
```

逐行翻成白話：

- `RustCheck ==`：定義一個動作，對應 Rust 的 `save_file_checked_impl` 裡「比對 hash」這一步。
- `sPh = "inCheck"`：**前提條件**。只有存檔剛開始、還在「比對」階段時，這個動作才能發生。
- `sExp = None`：存檔沒帶 `expected_hash`（例如使用者選「保留我的版本」強制覆寫），那就**跳過比對**，直接進入寫入階段。
- `disk = None`：帶了 hash，但檔案不見了，回報 `missing`。
- `disk # sExp`：磁碟內容和預期的 hash 不同，回報 `conflict`，**不寫入**。
- 最後一個 `ELSE`：內容一致，才進入寫入階段。
- `sPh'`：加了一撇的是「這個動作之後」的值。`UNCHANGED` 則明確寫出「其他變數保持不變」，TLA+ 不會替你假設。

接著是 invariant，以及它依賴的「幽靈變數」`silent`，後者在 `RustWrite` 動作裡被設定：

```tla
\* RustWrite 裡的其中一行：寫入的當下，磁碟上是不是一份「Kalamos 沒看過的外部內容」？
silent' = (silent \/ (disk \in ext /\ disk # baseline /\ ~sForce))

\* P1：絕不悄悄覆寫
NoSilentOverwrite == ~silent
```

- `disk \in ext`：磁碟上的內容，是外部程式寫的；
- `disk # baseline`：它和 Kalamos 最後看到的內容（baseline）不同，也就是 Kalamos **沒看過**；
- `~sForce`：而且使用者**沒有**選擇「保留我的版本」；
- 三件事同時成立的當下寫檔，就把 `silent` 設成真，而且一旦為真就永遠為真（`silent \/ ...`）；
- `NoSilentOverwrite == ~silent`：TLC 要檢查的規則只有一句，**在任何可以到達的狀態，`silent` 都不能是真**。

這就是 TLA+ 最有意思的地方：我沒有寫「怎麼找 bug」，只寫了「什麼算 bug」。至於哪一種順序會踩到，是 TLC 去找的。

### 壞掉的版本（mutant）為什麼重要

一個從來沒有失敗過的 invariant，可能只是寫得太鬆，或根本沒被模型碰到。所以 `SaveSafety.tla` 用常數（例如 `MutNoExpectedHash`）切換出「刻意改壞的程式碼」：

```tla
sExp' = IF force \/ baseline = Unk \/ MutNoExpectedHash THEN None ELSE baseline
```

這一行對應 `persistFileToPath` 的 `expectedHash`。把 `MutNoExpectedHash` 設成真，就等於模擬「`save_file_checked` 從不比對 hash」。五個 property 各有一個對應的壞版本，`run.mjs` 每次都要求它們**確實失敗**；如果某個 mutant 竟然通過了，代表模型已經抓不到那一類錯誤，執行本身就會報錯。

| 壞版本（mutant） | 應該失敗的 property |
| :--- | :--- |
| `save_file_checked` 忽略 `expected_hash` | `NoSilentOverwrite` |
| 覆寫前不留歷史快照 | `HistoryBeforeOverwrite` |
| 自動儲存不看 `canAutosave` | `NoAutosaveWhileConflict` |
| 自動重新載入不重新檢查 dirty | `NoLostUnsavedEdit` |
| 存檔進行中仍做磁碟檢查（拿掉 `tab.saving` 保護） | `NoSpuriousExternalChange` |

換句話說，壞版本是在回答一個問題：**「如果有人把這道防線拿掉，這條規則抓得到嗎？」**抓不到的 invariant，只是看起來有保護。

### 反例長什麼樣子

`node formal/save-safety/run.mjs --trace` 會把每個預期失敗的案例的反例印出來。以「沒有 hash 比對」的壞版本為例，TLC 找到的是這樣一條只有 5 個狀態的路徑：

```text
mutant-no-expected-hash   fails as expected on NoSilentOverwrite
  State 1: <Initial predicate>
  State 2: <StartSave(FALSE,FALSE)>   使用者按 ⌘S，存檔開始
  State 3: <ExtWrite>                 外部程式在這個空檔改了檔案
  State 4: <RustCheck>                （壞版本）沒有比對
  State 5: <RustWrite>                外部內容被悄悄覆寫 → NoSilentOverwrite 被打破
```

後面的 #200 也是一樣的格式。重點有兩個：

1. 反例是**最短路徑**，通常比我自己想到的情境更精簡，也更容易看出關鍵步驟；
2. 它是一串「動作的名字」，每個名字都對應真實程式碼的一個位置（SKILL.md 有一張「模型動作 ↔ 真實程式碼」對照表），所以可以直接翻成程式碼的語言。

### 規模與耗時

主模型（`base`）檢查約 **50 萬個狀態**（497,782 個），在我的機器上約 1.5 秒；整套案例（所有 mutant 與 finding）跑完是幾秒到十幾秒，所以「每次改動都重跑」是負擔得起的。`tla2tools.jar` 固定在 v1.8.0、核對 SHA-256，下載到被 `.gitignore` 的目錄，不 commit jar。CI 也有獨立的 `formal-save-safety` job。

### 模型也有邊界，要老實寫出來

SKILL.md 把「沒有涵蓋的東西」寫得很清楚，這是我覺得這類 skill 最重要的一段：

- 範圍是**一個分頁、一個檔案、4 種不同內容**（`MaxId = 4`）。通過代表「這個邊界內的每種順序」都沒問題，不代表更大的歷史也沒問題；
- 磁碟檢查（`CheckXxx`）被視為不可分割：真實程式碼會 `await` 檔案狀態，若回覆能越過一整次存檔才抵達，可能產生誤報，這個情況沒有建模；
- 同一個分頁的存檔彼此不會重疊（計時器延遲遠大於存檔時間），`persistFileToPath` 並沒有明確的鎖；
- 檔案監看事件與 `record_self_write` **不在模型裡**。視窗取得焦點的檢查隨時可能發生，所以事件不會增加新行為；它只是減少多餘的檢查，真正的安全來自 `tab.saving` 與 baseline 更新（`mutant-no-saving-guard` 驗證了這一點）；
- 版本歷史的上限修剪（`max_versions`、`max_total_bytes`）沒有建模；
- 重新命名、移動、同一檔案多個分頁、另存新檔，也都沒有建模。

**綠燈不等於「沒有 bug」，只等於「在寫明的假設下，這五件事不會發生」。**

### sync-check：模型和程式碼要一起變

模型最大的風險，是它悄悄和真實程式碼脫節：程式碼改了，模型還在驗證舊的行為，綠燈就變成假的安心。所以 `formal/save-safety/sync-check.mjs` 負責檢查「受模型涵蓋的檔案，有沒有在模型最後一次被確認之後改動」。改動了，退出碼就是 1，錯誤訊息會列出哪個檔案不同、接下來要做什麼。

這個檢查的依據，一開始是一個 commit SHA，後來因為 squash 合併而壞掉，改成每個涵蓋檔案的**內容 hash**（`sync.json`）。這段故事放在後面第五節，因為它本身就是一次 `/correct`。

## 它找到 2 個 bug，以及怎麼對應回真實程式碼

模型一跑就有 2 個路徑違反 property。依照 issue 的要求：**不改產品程式碼**，先用真實程式碼寫測試重現，再由 PM 另開 issue。

- **#200（P1）**：還原復原檔後，自動儲存沒有比對 hash，可能悄悄覆寫外部修改；
- **#201（P2）**：`save_file_checked` 的 hash 比對與 rename 之間有個幾毫秒的競態窗口。

「把反例對應回真實程式碼」是這個流程裡最需要人（或 agent）動腦的一步。以 #200 的反例為例，模型給的是：初始狀態是「從復原檔開始、`baseline` 為 null」→ `ExtWrite` → `StartSave` → `RustCheck` → `RustWrite`。翻成程式碼的語言就是：

- 「`baseline` 為 null」→ `restoreRecovery()` 建立分頁時沒有 baseline；
- 「`StartSave` 的 `sExp` 是 None」→ `persistFileToPath` 裡 `expectedHash = baseline?.hash ?? null` 得到 `null`；
- 「`RustCheck` 直接進入寫入」→ Rust 的 `save_file_checked_impl` 看到沒有 `expected_hash`，就跳過比對。

接著，這三個位置各寫成可以在真實程式碼上跑的測試：前端的 `src/external-changes/save-safety-findings.test.ts`，以及 Rust 的 `src-tauri/tests/save_safety_findings.rs`（測試名稱以 `known_gap_` 開頭，例如 `known_gap_external_write_after_hash_check_is_overwritten_without_history`）。它們當下斷言的是**壞掉的行為**，也就是「釘住現狀」，修好之後再翻轉。

先把重點放在 #200，這是這整篇最完整的一條路。不過在那之前，我想先介紹第三個 skill，因為 #200 的最後一步要靠它。

---

# 三、verify skill：像使用者一樣驅動真實的 App

**issue #199 → PR #204。**

約 280 個 Playwright e2e 都跑在「IPC mock 的瀏覽器」裡，看不到真正的 Tauri、檔案系統與 WebView 行為。0.15.0 就是這樣漏掉的。#175 的真實 App smoke 雖然能抓到，但它是固定的 6 個步驟，agent 沒辦法拿來驗證**自己剛改的那個功能**。

`/create-verification-skill` 產生的 `.claude/skills/verify/`，就是把 #175 的 smoke 變成可以一步一步操作的介面：

| 指令 | 在真實 App 裡做什麼 |
| :--- | :--- |
| `v launch` / `v doctor` | 啟動 debug binary（app data 隔離在暫存目錄）；檢查 App 還活著、編輯器已掛載 |
| `v open` / `v type` / `v menu` / `v shortcut` | 用和使用者相同的路徑：開檔、輸入、選單、快捷鍵 |
| `v paste-html` | 送出真實的 `paste` ClipboardEvent（含 `text/html`） |
| `v external-write` | 趁 App 不注意，從外部修改檔案 |
| `v read-doc` / `v read-disk` | 同一件事用「編輯器裡的內容」與「磁碟上的內容」各看一次 |
| `v screenshot` / `v note` | 截圖與狀態、寫下「我現在要證明什麼」 |
| `v cleanup` | 結束（只 SIGTERM 自己啟動的 pid，不用名字 kill） |

每個指令都附加到 `.verify-evidence/<run-id>/log.jsonl`，cleanup 之後證據仍然保留（被 `.gitignore`）。SKILL.md 還寫了「證明的標準」：要走使用者的路徑（選單、快捷鍵、貼上），不是呼叫內部 setter；每次突變操作都要有第二個視角（例如存檔之後要 `read-disk`）。

## 它自己也要證明會失敗

這個 skill 也要先證明「看得到失敗」。PR #204 的做法是：暫時讓 `save_file_checked` 回傳錯誤，再走同一個流程，結果看到磁碟內容維持 ORIGINAL、狀態列顯示「存檔失敗」、分頁維持 dirty，確認這套驅動介面不是「永遠說成功」。

## 兩個重要的安全約束

1. **release binary 絕對不能帶驗證用的程式碼。** 互動介面的 `smoke_ctl_*` 命令都加進 `check-no-smoke-in-binary` 的標記清單，預設 binary 中找不到任何標記，CI 與發版都會檢查。
2. **不碰維護者的真實資料。** app data 與測試檔都放在暫存目錄，驅動程式拒絕任何超出工作目錄的路徑。

## 它做不到的事，也寫進 Gotchas

原生檔案對話框、自動更新（需要簽章金鑰）、輸入法組字、真實的作業系統剪貼簿（貼上是合成事件）都無法驗證；**Windows 目前只有固定 6 步的 smoke，沒有互動版**。這些限制一定要寫出來，免得綠燈給人錯覺。

PR #204 實際跑過一輪：launch → doctor → 8 個 feature → cleanup。

---

# 四、#200：從模型找到的 bug，一路修到發版

這是這次最讓我有成就感的部分，因為三個 skill 在這裡**真的接起來**了。

## 4.1 反例：TLA+ 找到的路徑

![#200 的反例時序圖：當機後外部修改檔案，還原復原檔時 baseline 為 null，約 1 秒後自動儲存跳過 hash 比對而悄悄覆寫外部修改](../images/kalamos-pstack-02-crash-restore.png)

TLC 輸出的是一串狀態，用 `/statechart` 讀完再翻成 Kalamos 的語言：

1. 使用者編輯中，Kalamos 當機，留下一份復原檔；
2. 當機期間，檔案被其他程式（Git、iCloud、別的編輯器）修改了；
3. 重新開啟 Kalamos，使用者選擇還原復原檔（`restoreRecovery()`）；
4. 還原時建立具名分頁，但 `baseline` 是 `null`，接著馬上 `scheduleNamedAutosave`；
5. `persistFileToPath` 的 `expectedHash = tab.external.baseline?.hash ?? null`，結果是 `null`，所以 Rust 的 `save_file_checked_impl` **跳過 hash 比對**；`evaluateDiskCheck` 在 `baseline = null` 時也永遠是 noop，**不會出現衝突橫幅**；
6. 約 1 秒後，草稿悄悄蓋掉外部修改。外部版本只有在這次快照沒有被 5 分鐘自動存檔節流略過時，才會留在版本歷史裡。

這是一個「當機 + 外部修改 + 還原」三件事同時發生才會出現的路徑，單靠 e2e 要想到這種組合很難。而這個 bug 是**資料遺失**類，不是排版跑掉。

## 4.2 第二步：先用真實程式碼重現

模型說有，不代表程式碼真的有。所以 #198 的 PR 附帶了兩個**重現測試**：

- `src/external-changes/save-safety-findings.test.ts`（前端）；
- `src-tauri/tests/save_safety_findings.rs`（Rust，`known_gap_…` 開頭的測試）。

它們當下「釘住現狀」，斷言的是壞掉的行為。`run.mjs` 裡的 `finding-*` 案例也同樣預期它會失敗。這個設計很重要：**修好 bug 的時候，這些測試與案例會反過來告訴你「該翻轉了」。**

## 4.3 第三步：修正（PR #205）

修法（PM 在 issue #200 寫了範圍，coder 實作）：

- 復原檔新增 `baselineHash`（當機前磁碟檔案的 hash），Rust 的 `recovery.rs` 與 `ipc.writeRecovery` 都會寫入；舊的復原檔沒有這個欄位也能正常讀取；
- `restoreRecovery` 用這個 hash 建立 baseline，先執行 `checkTabExternalChange`，**只有 `canAutosave` 時才排程自動儲存**；磁碟被改過就走 #145 既有的衝突橫幅，沒改過就照常存檔。

**有一個已知的取捨**：舊版本留下的復原檔沒有 hash，所以只要磁碟內容和草稿不同就會顯示橫幅，寧可多問一次，也不覆寫。這個取捨有寫進 SKILL.md，不是悄悄決定。

## 4.4 第四步：測試與模型一起翻轉

PR #205 做了四件事來「證明」：

1. **新增 4 個測試**：在舊程式碼上有 2 個失敗（外部修改被覆寫、沒有出現橫幅），修正後全部通過；
2. **Rust 的 `known_gap` 測試**翻轉成斷言修正後的行為（回傳 `Conflict`，外部內容留在磁碟上）；
3. **TLA+ 模型**：`run.mjs` 10 項全部吻合，新增 pass 案例 `recovered-tab-checked-save`；另外加兩個 mutant（`restoreRecovery` 不建立 baseline，也就是 #200 修正前的程式碼），證明舊行為會讓 `NoSilentOverwrite` 與 `HistoryBeforeOverwrite` 失敗；
4. **沒有削弱任何 property。** SKILL.md 裡寫得很死：「為了讓 base 通過而放寬 property 或加 constraint」是禁止的。

只剩 #201 的競態窗口維持「預期失敗」。

## 4.5 第五步：在真實 App 模擬當機

單元測試與模型都綠了，我還是不放心：**真實 App 當機，是真的把程序殺掉。** 所以我請 coder 替 verify skill 新增 `crash`、`write-recovery`、`launch --keep-data` 三個能力與 `features/crash-recovery.md`，在真實 App 裡走完整條路徑：

- 寫入復原檔 → 外部修改檔案 → `SIGKILL` → 保留資料重啟並還原 → **出現衝突橫幅，磁碟維持外部內容**；
- 寫入復原檔 → 檔案沒有被改過 → 重啟並還原 → **沒有橫幅，草稿正常存檔**（確認沒有誤報）。

兩個方向都要驗：只驗「該擋的有擋」，沒驗「不該擋的沒擋」，修法可能是靠「一律出現橫幅」混過去。

## 4.6 第六步：維護者實測，然後發版

最後一關是我自己：照著 issue 的情境手動走一次，確認橫幅出現、選擇「保留我的版本」後外部版本進入版本歷史。我照著測試清單逐項走完，全部打勾。確認之後，這個修正在 **`0.15.3`** 發版（CHANGELOG：「還原復原檔不再悄悄覆寫外部修改」）。

## 4.7 這條流程的樣子

把整條流程拆開看，每一步都對應一個「這一步擋住什麼」：

| 步驟 | 做了什麼 | 擋住什麼 |
| :--- | :--- | :--- |
| 1. 模型找到 | TLA+ 反例 | 「我沒想到這個組合」 |
| 2. 真實程式碼重現 | `known_gap` 測試釘住現狀 | 「模型說有，其實程式碼沒有」或是模型過度悲觀 |
| 3. 修正 | `baselineHash` + 先比對再存檔 | bug 本身 |
| 4. 測試翻轉、模型轉 pass、加 mutant | 舊程式碼上失敗、新程式碼上通過 | 「改好了，但測試其實什麼都沒擋」 |
| 5. 真實 App 模擬當機 | verify skill 的 `crash` 流程 | 「單元測試與 IPC mock 看不到的行為」 |
| 6. 維護者實測 | 真人照情境走一次 | 「全部是機器在自我確認」 |

這是我覺得這次與以往最大的差別：以前是 PM 讀 diff 說「看起來沒問題」，現在每一步都留下可以重跑的證據。

---

# 五、pstack 自己也要被 /correct：#208

**聽起來有點諷刺，但這件事真的發生了。**

TLA+ 模型要跟程式碼同步，否則模型會悄悄過期。所以 `formal/save-safety/sync-check.mjs` 負責檢查：SKILL.md 裡記錄一個「Sync commit」（commit SHA），檢查時跑 `git diff <sync>..HEAD`，看受模型涵蓋的檔案有沒有在那之後被改動。

問題出在：**Kalamos 的 PR 都是 squash 合併。**

## 事情經過

1. PR #205 在 branch 上把 sync commit 寫成 `a7ee5e9`；
2. PR 被 squash 合併，`a7ee5e9` 只存在於 branch，**不存在於 main**；
3. main 上 CI 的 `formal-save-safety` job 跑 sync-check，`git diff` 找不到這個 commit，直接失敗；
4. **0.15.3 的發版因此被卡住。**

先用 #207 救火：把 SKILL.md 的 sync commit 改指向 main 上對應的 squash commit。這個 PR 的說明也寫了一句：「結構性的修法會另外開 issue。」

但這種救火只能用一次。後來 0.16.0 的 #213 又碰到同樣的問題，只能**改用 merge commit 合併**來繞過。PR #214 的說明寫「已發生兩次」，也就是 `/correct` 的觸發條件：**同一個錯誤被糾正第二次。**

## 結構性修法（#208 → PR #214）

- 把同步依據從 commit SHA 改成**涵蓋檔案的內容 hash**：`formal/save-safety/sync.json` 記錄每個檔案的 `git hash-object`，檢查時不讀 git 歷史，squash、rebase、cherry-pick 都不受影響；
- `--update` 指令：確認模型之後才寫入，只要有任何 anchor 消失就拒絕；
- 錯誤訊息直接列出**哪個檔案改了、該怎麼重新檢查、`--update` 要怎麼下**；
- SKILL.md 移除 Sync commit，還特別寫「never write a commit SHA as the sync reference」；
- CI 的 `formal-save-safety` 移除 `fetch-depth: 0`（不再需要完整歷史）。

**重放證明**（`tests/formal-sync-check.test.mjs`）：重現 #205 的情況，舊的檢查對不存在的 commit 跑 `git diff a7ee5e9..HEAD` 會直接崩潰，新的檢查不需要歷史，結果正確；修改其中一個涵蓋檔案時，新檢查會失敗並只指出那個檔案。AGENTS.md 的規則表也因此長出第 7 列。

## 還是有一件事機器擋不住

`--update` 是「記錄目前檔案的狀態」，它**不會檢查模型是不是真的已經更新**。如果有人（或 agent）沒看模型就直接 `--update`，檢查就變成說謊。這一點無法由程式判斷，SKILL.md 只能把順序寫得很清楚：先看 diff、再改模型、再跑 `run.mjs`、最後才 `--update`。我在規則表裡把它標成「判斷題」，沒有假裝它已經被結構化。

---

# 六、用同樣方法做新功能：#209 自動補齊 Markdown 符號

流程不只用來修 bug。`0.16.0` 的新功能，我也照著同一套方式做。

## 需求與風險

我想要：輸入 `` ` `` 時自動補上一個 `` ` ``，輸入 `**` 時自動補 `**`，免得忘了寫結尾。**但這個功能必須能輕鬆移除，不能一直自動補齊，讓人沒辦法修改文章。**

Kalamos 其實早有這個功能的雛形（#18 的 ED-09，`autoPairMarkdown`），預設關閉，所以我根本不知道它存在；而且規則還不足以保證「不干擾修改」。編輯器裡的「自動補齊」是最容易招人討厭的功能：一旦它在你修改既有文章的時候亂補一個符號，使用者只會想把它關掉。

## 「不干擾修改」寫成不變量

issue #209 的規格，除了「什麼時候補、什麼時候不補」之外，我要求用**固定種子的屬性測試**，隨機產生「輸入符號、輸入文字、Backspace、Delete、⌘Z、移動游標」的序列，在各種既有文章（含 `` `code` ``、`**bold**`、清單、程式碼區塊）上執行，檢查 5 條不變量：

1. Backspace 與 Delete 永遠不會讓文件變長，也不會插入任何字元；
2. 刪除一個既有的符號，不會連帶刪掉或補回另一半；
3. 自動補齊後立刻 ⌘Z，結果等於「只打了那一個符號」；
4. 輸入一個符號後，文件最多只增加兩個字元，或 `**` 升級時多出的那兩個；
5. 在程式碼、數學、front matter 中輸入，文件只會增加使用者打的那個字元。

issue 裡有一句我很堅持：**「修改前請先跑一次，回報目前的實作違反了哪些不變量，再開始修。」**

## 修正前：違反 61 次

PR #210 的結果：**修正前，第 2 條違反 3 次、第 3 條違反 58 次，合計 61 次；修正後全部通過。**

第 3 條就是「⌘Z 的行為」，原本的實作按一次復原，會把自動補上的結尾和使用者打的符號一起吃掉；而這正是 VS Code、Typora 使用者習慣的「我只想要一個符號」的逃生口。若沒有這個不變量，我可能只是用手測幾次 `**` 就覺得好了。

修正的重點是：

- 自動補上的結尾放在**獨立的 history 步驟**，補齊後按一次 ⌘Z 只移除補上的結尾；
- 用 StateField 追蹤自動補上的位置：只有這些結尾可以被「跳過」，文章裡原本就有的符號不會被當成自己補的；
- 同一行游標前面已有未成對的同樣符號時，只插入一個（這是「修改既有文章」最常見的情境）；
- 單一 `~` 不補齊（避免「10 ~ 20」被干擾）；行首輸入 ```` ``` ```` 不會再變成 6 個反引號。

## 預設值與升級：#212、#213

PR #210 一開始**維持預設關閉**，由我決定要不要預設開啟。我的決定是：**升級到 0.16.0 時，所有使用者一律開啟**，包括設定檔裡原本是關閉的人，因為規則已經由屬性測試保證不干擾修改；但要**提醒一次**，讓大家知道有這個功能、怎麼用 ⌘Z 只移除補上的符號、怎麼關掉。

這在實作上多出幾個設計：

- 設定新增通用的 `seenNotices`，做成「新功能提醒」機制，id 集中在 `src/notices/feature-notices.ts`，之後的功能也能沿用；
- 提醒顯示時就寫入 `seenNotices`，**所以只會出現一次**；之後使用者關掉功能，會一直維持關閉；
- 提醒是不擋操作的橫幅，有「知道了」與「關閉這個功能」兩個按鈕；橫幅用動態 `import()` 延遲載入，bundle 預算仍然通過；
- 新安裝直接預設開啟，不顯示升級提醒。

升級路徑最容易出包，所以也是用 verify skill 在真實 App 驗證：**新安裝、舊設定檔升級時的提醒、點「關閉這個功能」後重開仍維持關閉**，三條都走過。

---

# 踩坑清單

前面寫的是「順利」的版本，下面是實際踩到的坑。

## 坑 1：把已經有的防線設成「建議」而不是「必要」

0.15.0 的根本原因不是技術，是**流程**。煙霧測試早就紅了，但沒有東西阻止合併。處置是「合併前必須等 smoke 通過」，這一條目前是我們的流程規定；**下一步會把這些檢查（CI、`repo-rules`、真實 App smoke）設為必要條件**，讓它不再依賴人記得。

## 坑 2：squash 合併讓 sync commit 不存在（#207、#208）

前面第五節已經寫了。心得是：**工具鏈的假設（commit 一直存在）要對照真實流程（squash 合併）。** 而且「救火 PR」只修了一次，第二次發生時才真正修掉結構，這個延遲是我可以更早避免的：#207 的說明明明就寫了「會另外開 issue」，我當時如果直接把它排進去，0.16.0 就不會再卡一次。

## 坑 3：pgrep 比對到腳本自己

發版時，我們的腳本會先檢查 Kalamos 有沒有在執行，沒有才把新版換進 `/Applications`。原本的寫法是 `pgrep -f "/Applications/Kalamos.app"`。問題是這支腳本是在背景執行的，**它自己的指令列裡就有這個字串**，`pgrep -f` 因此永遠比對到自己，一律判斷成「App 正在執行」，於是跳過安裝。好幾次回報「你的 Kalamos 開著」，其實都是誤判。

修法是從行首比對 App 執行檔的完整路徑：

```bash
pgrep -f "^/Applications/Kalamos.app/Contents/MacOS/kalamos"
```

腳本自己的指令列不是以這個路徑開頭，就不會再比對到自己。我也把這個做法寫進長期記憶，避免下一個 agent 又寫回原本的版本。這種 bug 只會在真實環境（背景執行的腳本）才冒出來，單獨手動跑一次是看不出來的。

## 坑 4：Rust 的 target 資料夾把硬碟塞滿

多個 worktree 並行開發、各自編譯，加上 verify skill 要多編一份帶 `smoke-test` feature 的 debug binary，Rust 的 `target` 資料夾很快就把硬碟塞滿，約 16 GB。這件事發生了兩次，硬碟都只剩不到幾百 MB。

後來訂了**建置後清理的規則**：把 App 換進 `/Applications` 之後，刪掉所有 worktree 的 `src-tauri/target/` 與 `test-results/`，並回報釋放了多少空間。這也是「把教訓寫成流程」的一個小例子，只是它目前還是靠流程規定，不是由工具強制。

SKILL.md 也特別寫了：如果你的 cargo 設定了自訂的 `CARGO_TARGET_DIR`，build 與 launch 都要用同一個，另外「共用的 target 資料夾裡，另一個不帶 `smoke-test` 的 build 會覆蓋 `debug/kalamos`」，`launch` 看到沒有標記的 binary 會拒絕啟動，而不是默默驗到舊的程式碼。

## 坑 5：驗證的邊界一定要寫出來

verify skill 驗證不到原生對話框、自動更新、輸入法與真實剪貼簿；TLA+ 模型只涵蓋一個分頁與 4 種內容；#201 的競態窗口目前**還是 open**，測試釘住現狀，沒有修。如果不寫出來，我下次看到全綠，會以為什麼都被保證了。

## 坑 6：agent 的「全部通過」要再看一次

我會要求 PR 附上「修正前失敗、修正後通過」的輸出，而不是只看「CI 綠燈」。第一次的 #194，就是因為 PR 裡有「用舊的轉換器跑：13/20 失敗」這一行，我才知道不變量測試真的有抓到東西。

---

# 和以往有什麼不同

| 面向 | 以前（PM 審核） | 這次（pstack 三個 skill） |
| :--- | :--- | :--- |
| 發現 bug | PM 讀 diff；使用者回報 | TLA+ 窮舉狀態；屬性測試產生隨機序列 |
| 抓到之後 | 修好、補一個測試，叮嚀下次注意 | 找出錯誤類別，選最高層級的機制，**重放過去的錯誤證明會失敗** |
| 規則放在哪裡 | AGENTS.md 的文字 | AGENTS.md 的「規則 ↔ 強制機制」表，每一列都有 lint／測試／CI |
| 驗證「真的有效」 | 單元測試、IPC mock 的 e2e | 加上 verify skill：真實 App、真實檔案系統、模擬當機 |
| 證據 | 「我看過 diff」 | 修正前失敗的輸出、反例、`.verify-evidence/` 的 log 與截圖 |
| 例外怎麼處理 | 口頭同意 | 註解要有 reason、expires、approved-by，且必須由真人填寫 |
| 工具自己壞掉 | 事後才發現 | 同樣走 `/correct`（#208） |
| 驗證的限制 | 不一定寫 | SKILL.md 明列「沒有涵蓋什麼」 |

並不是說以前的審核沒用。PM 的審核仍然是最後一道，我自己的手動實測也還是最後一關；只是現在，PM 看的是「證據」而不是「感覺」。

---

# 給想套用的人：Checklist

- [ ] **1. 事故發生時，先問「防線有沒有」**：有，但沒有擋下來，就是流程問題，不是技術問題。
- [ ] **2. 先整理「至少發生兩次」的錯誤類別**，再決定套用哪個 skill。
- [ ] **3. 每個檢查都先證明會失敗**：重放過去的錯誤程式碼，或用刻意改壞的版本（mutant）。
- [ ] **4. 錯誤訊息要教人怎麼改**，下一個犯錯的多半是 agent。
- [ ] **5. 本機與 CI 用同一個指令**，不要有「只在我的機器上通過」的檢查。
- [ ] **6. 找到 bug 先重現、再修**：模型說有，要用真實程式碼證明。
- [ ] **7. 修好之後，測試與模型一起翻轉**，而且不削弱任何 property。
- [ ] **8. 在真實的環境驗證兩個方向**：該擋的有擋，不該擋的沒擋。
- [ ] **9. 工具自己的假設也會壞**（如 squash 合併），要準備好把它交給 `/correct`。
- [ ] **10. 把限制寫出來**，並且讓例外一定有真人核准與到期日。

---

# 小結

這次沒有為 Kalamos 加任何新的「大功能」（0.16.0 的自動補齊是用同一套方法做的），卻是我覺得它最可靠的一輪。幾個我最想帶走的心得：

1. **事故不要只修，要問「為什麼防線沒有擋住」。** 0.15.0 的 smoke 早就紅了，缺的不是測試，是「不能合併」這個結構。
2. **三個 skill 各抓一種盲點。** `/correct` 抓「已經發生過的錯」，TLA+ 抓「還沒發生、但可能發生的順序」，verify 抓「測試環境看不到的真實行為」。三者的產出都進 repo，由 CI 與 AGENTS.md 接手。
3. **先看它失敗，再相信它。** 13/20、61 次、五種 mutant、被改壞的 `save_file_checked`，每個檢查都有一個「它確實會失敗」的證明，這是我最不願意省的一步。
4. **修 bug 是一條鏈，不是一個 commit。** #200 從模型反例、真實程式碼重現、修正、測試與模型翻轉，到真實 App 模擬當機、我自己手動實測，才算結束。
5. **工具本身也會壞。** #208 提醒我：驗證用的機制，也需要被驗證。
6. **人還是要在迴圈裡。** `approved-by` 由真人填；最後一關是我自己實測；而 #201 還開著，因為它值得我自己決定要怎麼修。

接下來的待辦：把 CI、`repo-rules` 與真實 App smoke 設為合併的必要條件；處理 #201 的競態窗口；以及讓 Windows 也有互動版的 verify。

專案位置：**[`kkdai/Kalamos`](https://github.com/kkdai/Kalamos)**；pstack 的理念與安裝請見上一篇 [套用 pstack 優化 linebot-namecard-go]({% post_url 2026-12-07-pstack-claude-code-namecard-go %})，原作在 **[cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack)**，Claude Code 版 port 在 **[michael-denyer/pstack-claude](https://github.com/michael-denyer/pstack-claude)**。歡迎參考與交流！
