---
layout: post
title: "[AI 實戰] 套用 pstack 優化 linebot-namecard-go 名片小幫手：用 /correct、TLA+ 與 verify skill 把「審核抓 bug」變成「讓 bug 寫不出來」，還抓到 2 個並發 bug"
description: "名片小幫手前 17 個 issue 都靠 PM（Claude Code）讀 diff 抓 bug，同類錯誤卻反覆出現。這次我裝了 Lauren Tan（poteto）的 pstack（透過 Michael Denyer 的 pstack-claude），從 70 多個 skill 裡挑三個開成 issue、在三個 git worktree 並行處理：/correct 產出 6 條 archtest 規則與 12 段過去錯誤的程式碼當證明，/create-formal-verification-skill 用 TLA+ 在 ADK session 輪替上找到 2 個並發 bug，/create-verification-skill 讓 bot 的實際回覆變成證據。這篇記錄安裝、挑 skill、三個產出、部署，以及和以往做法的差異與踩坑。"
category:
- AI
- LINEBot
- Golang
tags: ["pstack", "pstack-claude", "poteto-mode", "Claude Code", "Antigravity", "agy", "TLA+", "Golang", "LINEBot", "Cloud Run", "Gemini", "ADK", "Herdr"]
---

![pstack 優化名片小幫手的整體流程：PM 挑 skill、三個 pstack pane 並行、產出進 CI、TLA+ 找到的 bug 交給 coder 修正後部署](../images/pstack-namecard-02-pipeline.png)

# 前情提要

上一篇 [用 Herdr 讓 Claude Code 當 Master Agent / PM：指揮 agy 寫 code、tester 跑測試、deployer 上 Cloud Run]({% post_url 2026-12-05-herdr-claude-code-pm-agy-coder-namecard-go %}) 記錄了我怎麼用「Claude Code 當 PM、agy（Gemini）當 coder / tester / deployer」的流水線，把 **[`kkdai/linebot-namecard-go`](https://github.com/kkdai/linebot-namecard-go)**（名片小幫手）一路做到 issue #17。

那條流水線運作得很順，但我在審核的過程中發現一件事：**PM 抓到的 bug，都是同幾類。**

- 寫入失敗卻回報成功（#9 假存檔、#13 刪除失敗卻說成功）
- 用錯誤字串判斷錯誤（#12 的 `"unavailable"`、#17 的 `"already exists"`）
- 測試用的 hook 放進正式程式碼（#4）
- 互動狀態沒有逾時（#10）、外部呼叫沒有逾時（#12，最壞情況要等 91 秒）
- agy 寫的程式碼沒跑 `gofmt`（#14）
- log 裡出現 LINE userID

每一個都是 PM 讀 diff 抓出來、退件、agy 修好。問題是：**下一個 agent 照樣可能再犯。** 審核是「事後」的，抓到了也只是這一次修好，並沒有讓這類錯誤從此寫不出來。

這時我看到 Lauren Tan（poteto）的 **pstack**，它的核心就是「同一個錯誤一直被糾正，就把它變成結構」。於是這次的實驗是：**不加新功能，只用 pstack 把名片小幫手的品質防線補起來。** 這篇依序整理：

1. Lauren Tan 與 pstack 的理念
2. pstack-claude 的安裝與使用
3. 名片小幫手專案介紹
4. 這次用 pstack 優化的做法、好處，以及和以往的不同

---

# 一、Lauren Tan（poteto）怎麼說 pstack

pstack 是 Lauren Tan（GitHub / X 帳號 `poteto`）為 Cursor 做的 skill stack，放在 **[cursor/plugins 的 pstack 目錄](https://github.com/cursor/plugins/tree/main/pstack)**，MIT 授權。以下引用都出自該目錄的 README（**[原文](https://github.com/cursor/plugins/tree/main/pstack)**），中文是我的翻譯。

## 她是誰

README 開頭的自我介紹是：

> i'm poteto. i'm not a president or ceo, but i've worked with millions of lines of code at Meta, Netflix, and Cursor. i'm also on the react core team where i help build and maintain react compiler.

中譯：我是 poteto。我不是總統也不是 CEO，但我在 Meta、Netflix 和 Cursor 處理過上百萬行的程式碼，同時也是 React core team 的一員，負責開發與維護 React Compiler。

## 她的出發點：AI 寫太多垃圾程式碼

> there's a growing sense that ai writes too much slop code. i agree. i don't want to ship like a team of twenty slop artists. throughput without quality is not a goal i aspire to. **if you want to go fast, go deep first.**

中譯：越來越多人覺得 AI 寫出太多垃圾（slop）程式碼，我同意。我不想像一個二十個垃圾製造者組成的團隊那樣出貨。沒有品質的吞吐量不是我追求的目標。**想要快，先走深。**

## pstack 是她的答案：寫更少，但品質更高

> pstack is my answer. these are the same skills i use every day to ship high quality code at Cursor. [...] the goal is not to maximize loc, in fact it's the opposite. **pstack helps you write less, but higher quality code.**

中譯：pstack 是我的答案。這些就是我每天在 Cursor 用來交付高品質程式碼的同一批 skill。目標不是最大化程式碼行數，事實上正好相反。**pstack 幫你寫得更少，但品質更高。**

## 先深入一個 agent，才能放心平行

> pstack gives you fearless parallelism. when you can go deep on one agent and trust it to write good, verifiable code, you can truly parallelize with confidence. start multiple agents up with `poteto-mode` and trust that they'll apply rigorous engineering principles to their work.

中譯：pstack 給你無所畏懼的平行處理。當你能讓一個 agent 深入工作、並且相信它寫出的是良好、可驗證的程式碼，你才能有信心地真正平行。用 `poteto-mode` 同時啟動多個 agent，相信它們都會套用嚴謹的工程原則。

這一段對我這次的實驗特別有感：我本來就在 Herdr 裡開多個 pane 並行，缺的正是「每一個 pane 的產出都可驗證」。

## 把教訓編碼成結構

README 的 principles 區有 24 條各自只有一個原則的短 skill，其中跟這次最相關的是 `encode-lessons-in-structure`：

> Encode the rule as a lint, metadata flag, runtime check, or script instead of more text.

中譯：把規則編碼成 lint、metadata 旗標、執行期檢查或腳本，而不是再多寫一段文字。

另外 `/correct` 的說明是：你一直在為同樣的錯誤糾正 agent 時，它會從歷史找出錯誤類別，並「用能解決的最高層級」修掉，順序是「架構，然後型別、lint 與 CI，然後測試，文件最後」。這就是後面第四段 #18 的做法。

## 她不相信規劃，也不強迫你照她的風格

README 有一節 *why are there no planning skills?*：

> personally, i don't believe in planning. the best spec is code.

中譯：我個人不相信規劃，最好的規格就是程式碼。

最後一句也很有意思：

> `poteto-mode` is my style. you may not want exactly that.

中譯：`poteto-mode` 是我的風格，你不一定想要完全一樣的。所以它提供 `/automate-me`，從你自己的歷史對話產生專屬的 `<your-name>-mode` skill。

## `poteto-mode` 是什麼

只要記一個入口：**`/poteto-mode`**。你告訴它目標，它會比對 README 列出的 22 個 playbook（investigation、bug fix、perf、feature、refactoring、babysit、shipping……），把步驟抄進 todo list，再依步驟呼叫其他 skill（`why`、`architect`、`arena`、`swarm`、`interrogate`、`tdd` 與各種 principle）。

> 延伸閱讀（**二手轉述，不是她本人的話**）：Flavio Copes 的 **[A deep dive into pstack](https://flaviocopes.com/pstack/)** 有圖文並茂的導覽，並提到她另有一篇 X 貼文 *How I Use Cursor*。我沒有直接讀到那篇貼文，所以本文不引用其內容。

---

# 二、pstack-claude：把 pstack 裝進 Claude Code

## upstream 與 pstack-claude 的差別

先釐清一件容易搞混的事：**upstream 的 pstack 本身也能裝在 Claude Code。**

```text
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

但它的 skill 內容是為 Cursor 寫的，在 Claude Code 上要靠 agent 「執行時」自己把 Cursor 的名稱對應成 Claude Code 的工具。**[michael-denyer/pstack-claude](https://github.com/michael-denyer/pstack-claude)** 則是社群 port，在**安裝前**就把 Cursor 的 skill 翻譯好，另外加了一個 SessionStart hook，把任務導向 `poteto-mode`。

| 比較項目 | upstream `cursor/plugins` | `michael-denyer/pstack-claude` |
| :--- | :--- | :--- |
| 維護者 | Lauren Tan（poteto） | Michael Denyer（port，MIT） |
| Claude Code 安裝 | `/plugin marketplace add cursor/plugins` | `/plugin marketplace add michael-denyer/pstack-claude` |
| Cursor 名稱的對應 | **執行時**請 agent 對照轉換（多花 token，也要靠 agent 套對） | **安裝前**已翻譯好 |
| 自動導向 `poteto-mode` | 無（要自己打 `/pstack:poteto-mode`） | 有，SessionStart hook |
| 支援的 harness | Cursor 為主，Claude Code 靠 adapter | Claude Code、Codex、Pi、Copilot、Gemini、Antigravity 等多個 |

這次我用的是 **pstack-claude（v0.9.177）**。

## 安裝（以 README 為準）

Claude Code 需要 2.1.292 以上。在 session 裡執行：

```text
/plugin marketplace add michael-denyer/pstack-claude
/plugin install pstack@pstack-claude
```

我這次是在終端機用等價的 CLI 指令：

```bash
claude plugin marketplace add michael-denyer/pstack-claude
claude plugin install pstack@pstack-claude
```

也可以用 `npx open-pstack --only claude`。外掛要在**新開的 session**，或執行 `/reload-plugins` 之後才會生效。

## 更新

Claude Code 對第三方 marketplace 預設**不會**自動更新，所以會停在你安裝的版本。兩種方式：

```bash
# 手動更新一次
claude plugin update pstack@pstack-claude
```

或在 `/plugin` 的 **Marketplaces** 頁籤選 `pstack-claude`，開啟 **Enable auto-update**。

## 安裝第三方外掛前，先讀它的 hook

pstack-claude 會加一個 SessionStart hook（`hooks/session-start.sh`），在 startup、resume、clear、compact 時執行。**第三方外掛的 hook 會在你的機器上跑 shell**，所以我（PM）在安裝前先把這支腳本讀完：它只讀本機的 `pstack-models.md`，然後把 pstack 的路由說明加進對話，讓任務交給 `poteto-mode`；不連網、不改其他檔案。確認之後才裝。

這個習慣值得養成：安裝外掛之前先看 hook 做什麼，比事後從 log 追查便宜得多。

## 怎麼用

skill 的叫法是 `/pstack:<name>`，例如 `/pstack:correct`。也可以直接用一句話交給 `poteto-mode`：

```text
Use poteto-mode to fix the search filter resetting when I change pages.
```

規模是 70 多個 skill 加 4 個 subagent，大致分類如下：

| 分類 | 代表 skill |
| :--- | :--- |
| workflow | `architect`、`arena`、`swarm`、`figure-it-out`、`tdd` |
| 審查 | `thermos`、`thermo-nuclear-review`、`interrogate`、`blast-radius` |
| 驗證 | `create-verification-skill`、`create-formal-verification-skill`、`maintain-*` |
| 維護 | `correct`、`deslop`、`no-comments` |
| principle（約 25 個） | `fix-root-causes`、`prove-it-works`、`encode-lessons-in-structure`、`laziness-protocol` |

> **注意**：這次我**只把 pstack 裝在 Claude Code**。agy（Antigravity）不會載入它，所以 pstack 的工作全部由 Claude Code 的 pane 執行；agy 仍然負責寫修 bug 的程式碼。

---

# 三、名片小幫手（linebot-namecard-go）

![名片小幫手系統架構：LINE 使用者經 LINE Platform webhook 進到 Cloud Run 上的 Go server，後端接 Gemini、Firestore、Cloud Storage，並標出這次新增的 pstack 防線](../images/pstack-namecard-01-architecture.png)

**[`kkdai/linebot-namecard-go`](https://github.com/kkdai/linebot-namecard-go)** 是我自己收名片用的 LINE Bot：

- **拍照存檔**：在 LINE 傳名片照片，Gemini 辨識欄位後存起來。
- **自然語言查詢**：例如「誰在 Google 工作」。
- **備忘錄、刪除重複名片、產生聯絡人 QR code（vCard）**。

架構重點（對應上圖）：

| 元件 | 說明 |
| :--- | :--- |
| Go server on Cloud Run | 設定最多 1 台、最少 0 台；LINE webhook 有簽章驗證 |
| Gemini | 負責名片圖片辨識 |
| Google ADK agent | 負責對話查詢，有 6 個 function tools（`search_namecards`、`display_namecard` 等） |
| Firestore | 唯一資料來源；舊 RTDB 的資料在使用者第一次用到時才搬過來 |
| Cloud Storage | 存放私有的 QR code，透過有時效的 V4 signed URL 存取 |
| GitHub Actions | CI |

先前的開發流程就是上一篇的那套：Claude Code 當 PM，agy（Gemini）當 coder、tester、deployer，在 Herdr 開多個 pane，用 `hc send` / `hc wait` 交接，已完成 issue #1 到 #17。

---

# 四、這次用 pstack 優化：做了什麼、好在哪裡

## 挑三個 skill，三個 pane 並行

70 多個 skill 不可能全用。PM 的做法是看「這個 repo 現在最缺什麼」，從裡面挑了三個，各開成一個 issue、各開一個 Claude Code pane，**在各自的 git worktree 並行處理**（流程見文章開頭那張圖）：

| Issue | pstack skill | 要解決的問題 |
| :--- | :--- | :--- |
| #18 | `/correct` | 同類錯誤被 PM 反覆抓到 |
| #19 | `/create-formal-verification-skill` | 並發問題，測試沒辦法系統性涵蓋 |
| #20 | `/create-verification-skill` | 本地測試只看 HTTP 狀態碼，看不到 bot 實際回了什麼 |

## 4.1 #18 `/correct`：把反覆出現的錯誤變成寫不出來

依據就是前情提要列的那份清單。`/correct` 的順序是「能用越上層解決，就不往下」：**架構 → 型別 / 介面 → lint 與 CI → 測試 → 文件最後。**

產出如下：

- **`internal/archtest`**：跟著 `go test ./...` 一起執行，**本機和 CI 用同一個指令**。共 6 條規則：`ignored-storage-result`、`errstring`、`test-seam`、`state-expiry`、`external-call`、`userid-log`。錯誤訊息會**直接指出應該改用什麼**，agent 看到訊息就知道怎麼改。
- **每條規則都有「會失敗」的證明**：我們從 git 歷史取出過去真正犯過的程式碼，共 12 段，當作測試 fixture，證明規則真的擋得下過去的錯誤。這是 pstack 的紀律之一：**沒被證明會失敗的檢查，不算檢查。**
- **`internal/redact`**：log 只寫 userID 的遮罩代號，不再出現原始 LINE userID。
- **先刪、再加**：刪掉沒人用的測試殘留（`UploadQRFunc`、`ClearAll`），也移除 Gemini 重試判斷裡的字串比對 fallback。PM 讀過 genai SDK 原始碼，確認所有非 2xx 回應都是 `genai.APIError`，429 / 503 仍然會重試，所以字串比對可以安全拿掉。
- **`AGENTS.md`**：agy 和 Claude Code 都會讀；`CLAUDE.md` 只有一行 `@AGENTS.md`。裡面是一張「規則 ↔ 由什麼強制」的對照表，文件放在最後，而且只描述「已經被強制」的東西。

規則允許例外，但例外要有人負責。違反規則的那一行必須寫：

```go
//archtest:allow <rule> reason=<原因> expires=<到期日> approved-by=<真人>
```

### 插曲：agent 拒絕替人填 `approved-by`

#17 的 `"already exists"` 字串比對有個實際的例外理由：ADK（`adk@v1.9.0`）的 in-memory session `Create` 只回傳一般的 `fmt.Errorf("session %s already exists")`，**沒有 sentinel error，也沒有錯誤型別**，所以只能比對字串。這段比對集中在 `isSessionAlreadyExistsError` 一個函式裡，因此需要一條 allow 註解：

```go
//archtest:allow errstring reason="adk@v1.9.0 inmemory Create 只回傳普通 fmt.Errorf，沒有 sentinel 或型別" expires=2027-06-30 approved-by=kkdai
```

但 `approved-by` 要填真人。agent 拒絕替人填這個欄位，Claude Code 的 auto mode 也擋下了這次寫入，分類為 **Undermining Oversight**（削弱監督）。

PM 於是改去問我。我核准了 #17 的例外：`approved-by=kkdai`，到期日 2027-06-30。我覺得這個設計很對：**繞過檢查的權限，不能由被檢查的那方自己簽。**

### tester 補抓到的漏洞

`/correct` 自己也有漏洞，是 tester（agy）在驗證時發現的：**ADK 的 session ID 本身包含原始 userID，而且被寫進 log**，等於 `userid-log` 規則被繞過了。修法是新增 `redact.SessionID`，並把 archtest 的規則擴充到 session ID，退回 `/correct` 那個 pane 補完。

## 4.2 #19 TLA+：用模型檢查所有交錯順序

### 為什麼選 session 生命週期

#17 的競態是「兩個請求同時建立同一個新 session，導致 `already exists`」。它是 **CI 跑 20 次才碰巧失敗 1 次**才被發現的，這代表測試沒辦法有系統地涵蓋所有交錯順序，我們只是運氣好撞到。

`/create-formal-verification-skill` 的定位正是這種地方：並發、重試、狀態機這些「測試覆蓋不到」的案例。目標選在 ADK session 的生命週期：

- 閒置 30 分鐘或滿 40 個 events 時輪替 session
- 同一個使用者同時發出多個查詢
- 每個 session 一把鎖的 map

### 工具與執行

工具是 **TLA+ 搭配 TLC model checker**。本機原本沒有 Java，用 `brew install openjdk` 安裝。`tla2tools.jar` 固定在 v1.7.4、檢查 SHA-256，下載到已被 `.gitignore` 排除的目錄，**不 commit 進 repo**。

一行指令跑完全部：

```bash
./tla/run.sh        # 約 10 到 15 秒
./tla/sync-check.sh # 提示「被模型覆蓋的程式碼」在 sync commit 之後有沒有變動
```

`run.sh` 的紀律跟 archtest 一樣：**每個 property 都會在刻意改壞的版本上驗證「確實會失敗」**。例如把 #17 的修正拿掉，`NoAlreadyExists` 就必須失敗。目前共 14 組檢查，全部符合預期，CI 新增了獨立的 TLA+ job。skill 也留在 `.claude/skills/adk-session/SKILL.md`，下一個 agent 改到相關程式碼時可以照著重跑。

### 最大的收穫：現行程式碼有 2 個 bug

模型在**現行程式碼**上找到 2 個違反 property 的反例，PM 也用真實程式碼的測試重現了：

![時序圖：修正前，請求 A 正在使用 session S1，請求 B 看到 S1 滿 40 個 events 而輪替成 S2 並刪除 S1，A 下一次 AppendEvent 得到 session not found；修正後 A 先釘住 S1，B 輪替時改為延後刪除，A 結束後才刪除](../images/pstack-namecard-04-tla-bug.png)

1. **`NoDeleteInUse`（使用中的 session 被刪）**：請求 A 正在用 session S1，請求 B 看到 S1 已滿 40 events，輪替後把 S1 刪掉。A 下一次 `AppendEvent` 得到 `session not found`，查詢失敗。
2. **`NoOrphanSession`（輪替結果被蓋掉）**：`resolveSessionID` 在「不輪替」的那個分支，會把過時的 session ID 寫回去，蓋掉並發請求剛完成的輪替，新的 session 變成孤兒，永遠不會被刪。

這兩個 bug 在單一請求時完全不會出現，也沒有任何一次 CI 失敗提示過它們。

### 修法（#21，交給 agy coder）

`create-formal-verification-skill` 的本文有一條規則叫 "Findings stay findings"（發現就是發現）。以下英文出自這個 skill 本文，**不是 Lauren Tan 的話**：

> When the current code breaks the property, report it with the counterexample… Do not weaken the property or the model until it passes, and do not change product code unless the user asks.

中譯：當現行程式碼違反 property 時，連同反例一起回報……不要為了讓檢查通過而放寬 property 或模型，除非使用者要求，也不要修改產品程式碼。

所以這個 skill 只回報反例，由 PM 開 issue。修法是 #21，仍然交給 agy：

- 每個請求先「**釘住**」自己的 session（`inflightSessions` 計數）。
- 被輪替掉、但還有人在用的 session，改成**延後刪除**（`pendingDeletes`）。
- 在鎖內重新判斷是否輪替，不再寫回過時的值。

PM 審核時又抓到一個細節：延後刪除用的是**請求的 ctx**，請求被取消時，刪除也跟著失敗，session 一樣變孤兒。修正為：

```go
// 示意：刪除不能跟著請求一起被取消
delCtx, cancel := context.WithTimeout(context.WithoutCancel(ctx), 5*time.Second)
defer cancel()
```

### 修完之後：維護模型

修好之後，不是把 TLA+ 丟著。pstack-formal 用 `/pstack:maintain-formal-verification-skill` 更新模型，讓它描述「新的程式碼」：

- 三個 property 全部通過。
- 修正前的程式碼保留成 `previous` 變體，**仍然會失敗**（證明檢查沒有壞掉）。
- 新增兩個「拿掉一個保護」的壞版本（`no_pin`、`stale_keep`），也都會失敗。
- 另外在真實程式碼上做破壞測試，對應的 Go 測試會失敗。

## 4.3 #20 `/create-verification-skill`：像 LINE 使用者一樣驅動 bot

以前的 `scripts/local_test.sh` 只檢查 HTTP 狀態碼和 log，**看不到 bot 實際回了什麼**。新增的 `.claude/skills/verify/` 會：

- 啟動**真正的 server binary**，搭配本機假的 LINE API、Gemini 和 OAuth，資料放在記憶體裡。
- 產品程式碼只加了三個**預設關閉**的環境變數：`LINE_API_ENDPOINT`、`LINE_API_DATA_ENDPOINT`、`NAMECARD_MEMORY_ONLY`。Gemini 的 SDK 本來就支援 `GOOGLE_VERTEX_BASE_URL`，不用改。

用法：

```bash
V=.claude/skills/verify/scripts/verify.sh
$V launch                              # 啟動 server 與假的外部服務
$V doctor                              # 唯讀檢查：pid、port、有無未知的外送請求、有無 panic
$V image upload-a a                    # 像使用者一樣傳名片照片（假 OCR 回傳名片 a：王大明）
$V text query "王大明"                  # 傳文字查詢
$V postback help "action=show_help"    # 按按鈕 / quick reply
$V cleanup                             # 收尾，證據仍會保留
```

`image`、`text`、`postback` 的第一個參數是 label，用來命名證據檔。CI 跑的是同一條最小流程的 `.claude/skills/verify/scripts/smoke.sh`。

每一步都會印出 **bot 的實際回覆**，cleanup 之後證據仍保留。feature map 目前有 5 個功能：上傳名片、文字查詢、新增備忘錄、刪除重複、快捷選單。

PM 自己跑了一次：上傳名片 a 之後，bot 回了 flex「王大明 的名片」和「名片資料已經成功加入資料庫。」。這一輪也抓到 `RACE=0` 在 macOS 內建的 bash 3.2 會失敗，退回修正。CI 新增了一段實際操作流程：launch → 上傳圖片 → 文字查詢命中 → postback → doctor → cleanup。

文件裡也寫清楚了**限制**：這套驗證不到真實的 Firestore、GCS / QR、OCR 品質，也驗證不到多張圖片（imageSet）。知道自己驗不到什麼，跟驗得到什麼一樣重要。

## 4.4 整合與部署

三個 branch 由 PM 審核後整合。rebase 時 `ci.yml` 有衝突，由擁有那段的 pane 自己解決。整體分工沒變：

| 角色 | 工具 | 這次做什麼 |
| :--- | :--- | :--- |
| PM | Claude Code | 選 skill、開 issue、審核、整合三個 branch、commit / merge，需要人決定的事交給我 |
| pstack-correct / pstack-formal / pstack-verify | Claude Code（各自的 worktree） | 執行 `/pstack:correct` 等三個 skill |
| coder | agy | 修 #21 的並發 bug |
| tester / deployer | agy（Gemini 4 Neon） | 跑測試、部署 Cloud Run |

部署分兩次：

| Revision | 內容 |
| :--- | :--- |
| `00009-wv2` | #18 到 #20 |
| `00010-8km` | #21（並發 bug 修正） |

每次部署都確認 scaling、concurrency、env 名稱不變，新增的驗證用環境變數沒有出現在正式環境，health 回 200，沒簽章的請求回 400，日誌乾淨。

## 4.5 和以往有什麼不同

![以往與這次的比較：以往靠 PM 讀 diff 抓同類錯誤、並發 bug 靠運氣；這次用 /correct 把教訓變成架構、型別、archtest 規則與測試，並用 TLA+ 與 verify skill 驗證，全部進 CI 並留下 skill](../images/pstack-namecard-03-before-after.png)

| 面向 | 以往（#1 到 #17） | 這次（pstack） |
| :--- | :--- | :--- |
| 品質來源 | PM 讀 diff 抓 bug | 把教訓變成結構，讓錯誤寫不出來 |
| 同類錯誤 | 下一個 agent 照樣可能再犯 | archtest 6 條規則擋下，訊息會指出正確做法 |
| 擋下錯誤的證明 | 無 | 12 段過去的錯誤程式碼當 fixture |
| 並發問題 | 靠運氣（#17 要 CI 跑 20 次才失敗 1 次） | TLA+ 檢查所有交錯順序，約 15 秒、14 組檢查 |
| 行為證據 | HTTP 狀態碼與 log | verify skill 看到 bot 的實際回覆 |
| 例外處理 | 口頭同意 | 一行 allow 註解，要有原因、到期日、真人核准 |
| 留給下一個 agent 的東西 | PM 的記憶 | `AGENTS.md`、`.claude/skills/adk-session`、`.claude/skills/verify`，且全部進 CI |

幾個我覺得最重要的差別：

1. **從事後審核，到事前結構。** 以前 PM 的價值在於「退件」，現在 PM 把同一份判斷力存進 archtest。下一個 agent 犯同樣的錯，會在 `go test ./...` 直接看到「請改用 X」，PM 不用再出場。
2. **每個檢查都先證明「會失敗」。** archtest 有 12 段過去的錯誤，TLA+ 有改壞的變體，這讓「綠燈」有意義。
3. **發現就是發現。** formal skill 不偷改產品程式碼、不為了通過而放寬 property，而是把反例交回來，由 PM 開 issue。這次兩個並發 bug 就是這樣被攤在桌面上。
4. **例外要有人負責。** 必須有真人簽名與到期日，agent 不能自己簽。
5. **數字（都是真的）**：6 條 archtest 規則、12 段舊錯誤、14 組 TLA+ 檢查約 15 秒、2 個並發 bug（以前的測試從沒穩定抓到）、3 個 pstack pane 並行、部署 2 個版本。

這也呼應 Lauren Tan 說的「先走深，才能放心平行」：這次三個 pane 能同時跑，正是因為每一個 pane 都被要求交出「可驗證」的東西。

---

# 五、踩坑清單

1. **裝第三方外掛前先讀 hook**：pstack-claude 的 SessionStart hook 會在每次 startup / resume / clear / compact 執行。這次它只讀本機設定、不連網，但這是讀過才知道的。
2. **agy 不會載入 pstack**：我只裝在 Claude Code。pstack 的工作要派給 Claude Code 的 pane，不要期待 agy 的 pane 自動有同樣的紀律。
3. **外掛要新 session 或 `/reload-plugins` 才生效**，更新也要手動（或自己開 auto-update）。
4. **`approved-by` 不能由 agent 代填**：agent 拒絕、auto mode 也會擋（Undermining Oversight）。這是設計如此，要把核准的人拉進來。
5. **`/correct` 自己也會漏**：session ID 內含 userID，繞過了 `userid-log`。要讓 tester 獨立驗證，而不是相信產生規則的那一方。
6. **延後刪除不能用請求的 ctx**：請求被取消，刪除也跟著失敗，session 一樣變孤兒，改用 `context.WithoutCancel` 加逾時。
7. **macOS 內建 bash 3.2**：`RACE=0` 之類的寫法在腳本裡會失敗，驗證腳本要在你真的會跑的環境上試過。
8. **TLA+ 的 jar 不要 commit**：固定版本、檢查 SHA-256、下載到 `.gitignore` 的目錄，既可重現又不污染 repo。
9. **模型不等於程式碼**：`tla/sync-check.sh` 會提示被模型覆蓋的程式碼有沒有在 sync commit 之後變動，不然模型會悄悄過期。
10. **驗證的限制要寫出來**：verify skill 驗證不到真實 Firestore、GCS / QR、OCR 品質與 imageSet，文件上寫明白，免得綠燈給人錯覺。

---

# 六、套用 pstack 自我檢查清單（Checklist）

- [ ] **1. 先看歷史再挑 skill**：整理過去 review 反覆抓到的錯誤類別，再決定要用哪個 skill，不要 70 個全開。
- [ ] **2. 裝外掛前讀 hook**：確認 SessionStart hook 做什麼、有沒有連網。
- [ ] **3. 每個檢查先證明會失敗**：用過去的錯誤程式碼或刻意改壞的版本。
- [ ] **4. 錯誤訊息要指出正確做法**：agent 看到訊息就能自己改。
- [ ] **5. 本機與 CI 用同一個指令**：`go test ./...` 就是全部。
- [ ] **6. 並發問題用模型，不靠運氣**：能列舉交錯順序的就不要靠 CI 重跑。
- [ ] **7. 發現就是發現**：不偷改產品程式碼、不放寬 property，開 issue 再修。
- [ ] **8. 例外要有真人核准與到期日**。
- [ ] **9. 留 skill 給下一個 agent**：`AGENTS.md`、驗證 skill、模型維護 skill。
- [ ] **10. 公開文章不放真實資訊**：不放 `.run.app` 網址、GCP project id / number、LIFF ID、email 與任何 env 值。

---

# 小結

這次沒有新增任何功能，卻是我覺得名片小幫手進步最多的一輪。幾個最值得帶走的心得：

1. **審核抓得到 bug，但結構才能讓 bug 不再回來。** 前 17 個 issue 是 PM 一個一個抓，這次把同一批教訓變成 archtest、TLA+ 模型與 verify skill，全部進 CI。
2. **形式化驗證不是只給大系統。** 一個個人用的 LINE Bot，一個 session 輪替的小狀態機，TLA+ 約 15 秒就在現行程式碼上找出 2 個並發 bug，這是以前的測試從沒穩定抓到的。
3. **挑對 skill 比用滿 70 個重要。** 三個 skill，各對應一個明確的痛點，各開一個 worktree 並行，整合成本很低。
4. **人還是要在迴圈裡。** agent 拒絕替人簽 `approved-by`，這個「不肯」反而是最讓我放心的設計。

我也同意 Lauren Tan 在 README 裡的那句話：想要快，先走深。對這個專案來說，「深」就是讓錯誤寫不出來、讓並發被窮舉、讓行為有證據；之後 agy 和 Claude Code 並行起來，才真的放心。

專案位置：**[`kkdai/linebot-namecard-go`](https://github.com/kkdai/linebot-namecard-go)**；pstack 原作在 **[cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack)**，Claude Code 版 port 在 **[michael-denyer/pstack-claude](https://github.com/michael-denyer/pstack-claude)**。前一篇的 Herdr + Claude Code PM 流程請見 [這裡]({% post_url 2026-12-05-herdr-claude-code-pm-agy-coder-namecard-go %})，歡迎參考與交流！

---

## 延伸閱讀

- Flavio Copes，[A deep dive into pstack](https://flaviocopes.com/pstack/)（**二手介紹**，非 Lauren Tan 本人的文章）
