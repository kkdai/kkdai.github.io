---
layout: post
date: 2026-12-20 10:00:00 +0800
title: "[AI 實戰] agy 1.6 Agent View 實測：一個終端機畫面盯住所有 Antigravity 對話，跟用 Herdr 管 agent 差在哪？"
description: "Antigravity CLI（agy）1.6 推出 Agent View：在終端機裡用鍵盤操作的分割畫面，背後接一個共用的本機 CLI server（agy server），可以同時監看、回答、搜尋多個 agy 對話，關掉 terminal 也不會中斷工作。我在本機 agy 1.6.1 上用一個小 todo 專案開了好幾個並行對話，把 triage 清單、版面切換、digest 預覽、搜尋篩選、pin、/detach 再接回都實際跑過一遍並截圖，記錄跟官方說法不同的地方與踩到的坑，最後做表比較它跟我平常用 Herdr（herdr-core / hc）管多個 agent 的差異與搭配方式。"
category:
- AI
tags: ["Antigravity", "agy", "Agent View", "Herdr", "Multi-Agent", "Gemini", "CLI", "Claude Code"]
---

![agy Agent View 分割畫面：左邊是依 Needs you / Unread 分組的對話清單，右邊是正在等我回答問題的對話](../images/agy-agentview-needs-you-question.png)

# 前情提要

最近幾篇文章，我都是用 [Herdr]({% post_url 2026-12-05-herdr-claude-code-pm-agy-coder-namecard-go %}) 在同一個畫面開好幾個 pane，讓 Claude Code 當 PM、agy（Antigravity CLI）當 coder。agent 一多，最常遇到的問題其實很瑣碎：

- 哪個 agent 卡在等我按「允許」？要一個一個 pane 去看。
- 不小心關掉 terminal、或 SSH 斷線，跑到一半的對話就不見了。
- 每個 agy 都是獨立的 process，彼此不知道對方的狀態。

2026-12-17 Antigravity 官方部落格發表了 [Agent View in Antigravity CLI](https://antigravity.google/blog/agent-view-in-antigravity-cli/)，在 agy 1.6.0 推出 **Agent View**，要解決的就是上面這幾件事。我手上的版本是 **agy 1.6.1**，這篇把它實際跑過一遍：

- 用一個小型 Python todo CLI（`~/Documents/agentview-demo`，只有 `todo.py` 和 `README.md`）當 demo repo。
- 在 Herdr 開一個 tab，左邊 pane 跑 `agy agentview`，再用 `hc` 在背景開好幾個接上 shared server 的 agy 對話，讓 Agent View 有東西可以看。
- 每個功能都實際按過、截圖，**官方說法跟我實測不一樣的地方都會寫出來**。

最後一節做表比較它跟 Herdr 的差異，以及兩者怎麼搭配。

---

# 一、什麼是 agy Agent View？

一句話：**Agent View 是 agy 內建、在終端機裡用鍵盤操作的「多對話工作區」**。左邊是你所有 agy 對話的 triage 清單，右邊是被選中那個對話的即時內容，可以直接在裡面回答問題、繼續下指令。

它跟以前「一個 terminal 一個 agy」最大的不同，是背後多了一個**共用的本機 CLI server**（`agy server`）。所有接上 server 的 agy 對話都跑在這個背景 process 裡，Agent View 只是 server 的一個「前端」：

```mermaid
flowchart LR
    subgraph Server["agy server（背景，本機 127.0.0.1）"]
        C1["對話 A：寫測試"]
        C2["對話 B：加功能"]
        C3["對話 C：等你回答"]
    end
    T1["terminal 1：agy --server -i ..."] <--> Server
    T2["terminal 2：agy --server -c"] <--> Server
    AV["terminal 3：agy agentview"] <--> Server
    T1 -. "/detach 或關掉 terminal" .-> X["process 結束<br/>但對話繼續在 server 跑"]
```

本機實際的狀態：

```bash
$ agy --version
1.6.1

$ agy agentview --help
Usage: agy agentview [search] [flags]
#   --needs-you      只列出等你處理的對話
#   --remote-agent   監看雲端 Remote Agents

$ agy server status
Status: running
Mode: local
Version: 1.6.1
Auth: ok
Active turns: 1
  - Pytest Tests For Stats.py
```

`agy server` 的子指令：

| 指令 | 用途 |
| :--- | :--- |
| `agy server start` | 在背景啟動 shared server |
| `agy server status` | 狀態、版本、目前正在跑的 turn |
| `agy server stop` | 停掉 server |
| `agy server restart [--wait\|--force]` | 安全重啟；`--wait` 等所有對話跑完再重啟，`--force` 直接重啟 |
| `agy server run` | 在前景跑 server（預設） |

## 一個要先講清楚的地方：bare `agy` 預設還是 standalone

官方部落格說「原本的 `agy` 啟動方式預設還是 standalone」。但本機 `agy --help` 對 `--no-server` 的說明是「Run with an embedded language server **instead of attaching to or starting a shared server**」，看起來好像預設已經改成接 server 了。

我實際確認了兩件事：

1. `agy changelog` 的 1.6.0 寫得很清楚：「bare `agy` launches remain standalone by default (`Shared Server` defaults to `off`)」。`/config` 裡的 `Shared Server` 有 `off`、`attach`、`auto-start` 三種，預設 `off`。我的 `settings.json` 沒設這個值。
2. 實測：用 `agy -i "只回答：1+1 等於多少？"`（不加 `--server`）開一個對話，它跑完回答「2」，但**這個對話從頭到尾沒出現在 Agent View**，用 `1+1` 搜尋也找不到，`agy server status` 的 Active turns 也沒有它。

結論：**在 1.6.1、沒改設定的情況下，bare `agy` 還是 standalone，要被 Agent View 看到，請用 `agy --server`（或 `agy agentview` 裡按 `n` 開新對話）**。`--no-server` 是給把 `Shared Server` 改成 `attach` / `auto-start` 的人，臨時要一個獨立 session 時用的。

---

# 二、主要有哪些功能？解決哪些問題？

先看官方列出的三個痛點，和 Agent View 對應的解法：

| 痛點 | Agent View 的解法 |
| :--- | :--- |
| 要切很多 terminal tab / tmux pane，才知道哪個 agent 在等權限 | Triage 清單自動把「Needs you」排在最上面，狀態列和 terminal 標題都有 `⚑ N needs you` 計數 |
| terminal 關掉或 SSH 斷線，工作就沒了 | 對話跑在 `agy server`，`/detach` 或關 terminal 都不會停；用 `agy agentview` 或 `agy --server -c` 接回 |
| 每個 terminal 各自一個 process，無法共享即時狀態 | 所有 terminal 和 Agent View 都接同一個 server，pin、已讀、狀態即時同步 |

下面一個一個實測。

## 準備：開幾個並行對話

我用 `hc` 在背景開了幾個接 shared server 的 agy，各給一個不同性質的任務：

```bash
cd ~/Documents/agentview-demo

# 寫測試 + 跑 pytest（會執行指令）
hc run --bg --name av-perm --cwd . agy --server --mode accept-edits \
  -i "幫 todo.py 加上 pytest 單元測試（寫在 test_todo.py），然後執行 pytest 確認通過。只能改這個資料夾。"

# 做久一點：新增 stats.py + 更新 README
hc run --bg --name av-long --cwd . agy --server \
  -i "新增 stats.py：讀 todos.json，印出總數、完成數、完成率，並支援 --json 輸出；再更新 README.md 說明用法，最後自己跑一次驗證。不要修改 todo.py。"

# 很快結束、只回答
hc run --bg --name av-quick --cwd . agy --server \
  -i "用三句話說明 todo.py 做什麼，不要修改任何檔案。"

# 故意讓它停下來問我
hc run --bg --name av-ask --cwd . agy --server --mode accept-edits \
  -i "我想幫 todo.py 加上優先順序功能。動手前請先用提問工具問我：優先順序要用 high/medium/low 還是 1-5 數字？等我回答再改。"
```

> 重點是 `--server`：第一個 prompt 一樣要用 `-i`，這點跟以前一樣。

## 1. Triage 清單：自動分組 Pinned / Needs you / Working / Unread / Recent / Older

打開 `agy agentview`，左邊的清單會自動分組，順序是 **Pinned → Needs you → Working → Unread → Recent → Older**。

實際看到的樣子（純文字擷取）：

```text
 ◆ Agent View  · ● server                  ⚑ 1 needs you
 Search: w:agentview
  ▾ Needs you  1
  ◆ Add Priority Feat…  Choose: todo.py 的優先順…     now

  ▾ Working  1
  ● Reset And List Todos                              now

  ▾ Unread  3
› ● Create Stats Script And Documentation             now
  ● Pytest Unit Tests For Todo                        now
  ● Todo.py 的功能說明                                 1m
```

幾個觀察：

- **對話標題是 agy 自動產生的**（例如我的中文 prompt 變成 `Pytest Unit Tests For Todo`），有時候會保留中文（`Todo.py 的功能說明`）。
- **Needs you 那一列會直接顯示它在等什麼**：`Choose: todo.py 的優先順…` 就是 agent 用提問工具問我的問題。
- 右上角的 `⚑ 1 needs you` 是全域計數。我在另一個用 `agy --server` 開的 terminal 底部狀態列，也看到 `⚑ 1 needs you · alt+[ agents`，所以**就算你正在某個單一對話裡，也知道別的對話在等你**。
- 跑完的對話會先進 **Unread**，打開或看過 digest 之後才移到 **Recent**。
- 在 section 標題上按 `Enter` 會**收合**那一組（我第一次以為是打開對話，結果整組 Unread 被收起來）。

## 2. 四種版面：list only / split / chat only，用 `Alt+[`、`Alt+]` 切換

官方說有四種版面：只看清單、分割（清單為主或對話為主）、單一對話。快捷鍵說明寫的是：

```text
alt+[ / alt+left    focus left / list only
alt+] / alt+right   focus right / chat only
```

實測的行為是**「先移焦點，再切版面」**：焦點在右邊對話時，按一次 `Alt+[` 只是把焦點移回清單，再按一次才變成 list only；從 list only 按 `Alt+]` 回到 split，再按一次變成 chat only。

![Agent View 的 list only 版面：只顯示依 Unread、Recent 分組的對話清單，底部提示 alt+] split](../images/agy-agentview-list-only.png)

另一個官方沒提、但用 Herdr 分割畫面時很有感的細節：**pane 太窄時，split 會自動變成上下排列**（清單在上、對話在下）。我的 coder pane 只有約 50 欄時是上下排；把 pane zoom 到 116 欄後，才變成左右並排。

![Agent View 的 chat only 版面：Pytest Tests For Stats.py 對話佔滿整個 pane，顯示執行過的指令與 26 passed 的完成結果](../images/agy-agentview-chat-only.png)

## 3. Digest 預覽：按 `Space` 看最新進度

在清單上按 `Space`，下方會展開這個對話的 **digest**，不用真的打開對話：

![在 Pytest Unit Tests For Todo 上按 Space 打開 digest，顯示 You、Result、Changed 1 file +80、Steps 1 read 4 commands 1 failed、Context 等欄位](../images/agy-agentview-digest.png)

digest 的欄位：

| 欄位 | 內容 |
| :--- | :--- |
| `You` | 你給的 prompt |
| `Result` | agent 的最後回覆摘要 |
| `Changed` | 改了哪些檔案、加減行數（例如 `1 file +80 · test_todo.py`） |
| `Steps` | 讀了幾個檔、跑了幾個指令、幾個失敗（`1 read, 4 commands: 1 failed`） |
| `Context` | workspace 與步數（`agentview-demo · 13 steps`） |

官方說 preview **不額外呼叫模型、不吃 quota**。我這邊無法從帳單上驗證，但它開啟的速度是瞬間的，看起來是直接讀 server 上已有的對話資料。

實測要注意：**看過 digest 的對話會被標成已讀**，從 Unread 移到 Recent。如果你想之後再回來看，可以按 `u` 再標回未讀。

## 4. 直接在 Agent View 裡處理「Needs you」

`av-ask` 那個對話停在提問工具上。在清單選它、按 `Enter`，右邊就是完整對話，問題的選項就在底下：

```text
Question 1/1: todo.py 的優先順序功能希望使用哪種表示方式？

> 1. (Recommended) high / medium / low 文字等級
  2. 1-5 數字等級
  3. Write-in...
```

選 1 按 `Enter` 之後，這個對話**立刻從 Needs you 移到 Working**，`⚑ needs you` 計數消失。agent 接著加完 `--priority` 參數、排序、篩選，最後 `13 項測試全數通過`。整個過程我都沒離開 Agent View。

### 權限核准（`1` 允許 / `2` 拒絕）：官方有，但我這台機器沒觸發

官方說工具權限請求可以在 digest 裡直接按 `1` 允許、`2` 拒絕（拒絕可以附理由），快捷鍵清單裡也確實有 `1 · 2  approve / deny in digest`。

但我試了好幾種方式想讓 agent 停下來要權限：`rm` 檔案、`curl` 外部網站、讀 `/etc/shells`、在家目錄 `mkdir`（sandbox 擋下後要求在 sandbox 外執行），甚至用 `--settings '{"allowNonWorkspaceAccess": false}'` 關掉工作區外存取，**全部都在幾秒內被自動核准**，沒有出現在 Needs you。我的 `settings.json` 有 `allowNonWorkspaceAccess: true`，加上 Auto mode 對安全指令的自動審查，所以這台機器上很難觸發權限提示。

<!-- TODO: 在預設權限設定的環境補測 1 / 2 inline approval 與拒絕附理由 -->

所以這部分我只能寫官方說法，**請自己在預設權限的環境再確認一次**。

## 5. 搜尋與篩選：`/`、`s:`、`w:`

按 `/` 進入搜尋，支援：

| 語法 | 意義 | 實測 |
| :--- | :--- | :--- |
| 一般文字 | 全文搜尋標題**和過去訊息** | 搜 `curl` 找到標題是 `Shell Command Network Check` 的對話，並顯示命中的那句 prompt |
| `s:needs` | 等你處理的 | `agy agentview --needs-you` 啟動時，搜尋框就是 `s:needs` |
| `s:running` | 正在跑的 | — |
| `s:unread` | 未讀 | ✓ |
| `s:pinned` | 已 pin | — |
| `w:<workspace>` | 某個 workspace | `w:agentview` 只留 demo repo 的對話 ✓ |

篩選可以組合，例如 `w:agentview s:unread` 就只剩 demo repo 裡的未讀對話。全文搜尋命中訊息內容時，會在標題下面多一行 `└` 顯示命中的句子：

```text
 Search: curl
  ▾ Unread  1
› ● Shell Command Network Check                                5m
    └ 請用 shell 執行 'curl -sI https://example.com | head -3' 檢查網路，然後把結果用一句...
```

![在 Agent View 搜尋 curl：清單只剩 Shell Command Network Check，標題下方用 └ 顯示命中的 prompt 句子](../images/agy-agentview-search.png)

也可以在啟動時直接帶搜尋字串：

```bash
agy agentview "w:agentview"   # 開啟時就套用篩選
agy agentview --needs-you     # 等同搜尋 s:needs
```

**這個功能對我很重要**：Agent View 預設會列出**所有專案**的對話（我的清單裡有 100 多個舊對話），截圖或分享畫面前，先用 `w:` 篩掉其他專案，可以避免不小心露出別的專案名稱。

## 6. 快捷鍵一覽：按 `?`

![按 ? 顯示的 Agent View 快捷鍵清單：移動、section 切換、版面、digest、pin、stop、archive、rename、delete、approve/deny、search](../images/agy-agentview-keys.png)

整理成表：

| 按鍵 | 功能 |
| :--- | :--- |
| `↑`/`k`、`↓`/`j` | 上下移動 |
| `g`、`Shift+G` | 第一個 / 最後一個 |
| `[`、`]` | 上一個 / 下一個 section |
| `Enter` | 打開對話；在 section 標題上是收合 |
| `←`、`→` | 收合 / 展開 section |
| `Alt+[`、`Alt+]` | 焦點左移 / list only；焦點右移 / chat only |
| `Space` | digest |
| `p`、`u` | pin / 標成未讀 |
| `s`、`F3`、`z` | 停止 / 封存 / 復原 |
| `F2`、`F4` | 重新命名 / 刪除 |
| `n` | 新對話 |
| `1`、`2` | 在 digest 裡核准 / 拒絕 |
| `/` | 搜尋 |
| `?` | 開關這個清單 |

快捷鍵可以在 `keybindings.json` 重新綁定，例如 `agent_view.digest`、`agent_view.focus_left`。

## 7. Pin：而且是跨 terminal 同步的

選一個對話按 `p`，它會跑到最上面的 **Pinned** 區。我另外開了一個 `agy agentview "w:agentview"`，**剛剛 pin 的對話在新視窗裡也在 Pinned**，代表 pin 狀態存在 server，不是存在某個 terminal 裡。官方也說 `--remote-agent` 模式的 pinned / archived 會跟 Antigravity App 同步。

## 8. `/detach`：關掉 terminal，工作照跑

這是我覺得最實用的功能。我開了一個比較久的任務：

```bash
hc run --bg --name av-detach --cwd ~/Documents/agentview-demo agy --server \
  -i "幫 stats.py 寫完整的 pytest 測試（test_stats.py，至少 8 個案例…），跑 pytest 修到全過…"
```

它還在跑測試時，我在那個對話輸入 `/detach`：

```text
Detached from shared server (127.0.0.1:53305) — 1 session continues running in background.
Reattach with agy agentview, --server -c, or:
agy --server --conversation=<conversation-id>
```

接著：

1. 那個 terminal 的 agy **process 直接結束（exit 0）**。
2. Agent View 裡這個對話還在 **Working**，`agy server status` 顯示 `Active turns: 1 - Pytest Tests For Stats.py`。
3. 過一會兒它自己跑完：新增 13 個測試、順手修了 `stats.py` 讀空檔案會 `JSONDecodeError` 的 bug，`26 passed`。
4. 在新的 terminal 執行 `agy --server -c`，直接接回這個對話，完整歷史都在。

![/detach 之後在 Agent View 打開 Pytest Tests For Stats.py：原本的 terminal 已經結束，這個對話在 server 上自己跑完，右邊顯示新增 13 個測試、修正 stats.py、26 passed](../images/agy-agentview-detached-split.png)

上圖是事後在 Agent View 打開同一個對話的畫面：發出 `/detach` 時它還在 Working，原本的 terminal 已經不在了，結果是 server 自己跑完的。

官方說 subagent、`/swarm` 這類背景工作也一樣不會因為 `/detach` 或關 terminal 而停止；有跑 `agy remote-control start` 的話會自動接上 server。

## 9. 其他官方提到、我沒有逐一實測的功能

- **Cloud**：`agy agentview --remote-agent` 監看、核准雲端的 Remote Agents。
- **Full-screen 與選字**：Agent View 是全螢幕的；按住 `Shift`（macOS 用 `Option`）拖曳可以用終端機原生選字，或在 `/settings` 開 Copy on Select。Rendering Mode 是 `native terminal (inline)` 時，開 Agent View 會切成全螢幕。
- **Settings**：`agentViewOnStart`（在 `/config` 叫 `Agent View on Start`，打開後 bare `agy` 直接進 Agent View）、`notifications`。
- 啟動時帶 `-r`、`-c`、`-i` 會停在單一對話，不會進 Agent View。

---

# 三、能達到哪些功能？實際使用情境與工作流程

## 情境 1：一次派好幾個任務，自己只處理「Needs you」

這是 Agent View 最直接的用法：

```mermaid
flowchart LR
    A["agy agentview"] --> B["n 開新對話<br/>或 agy --server -i 派任務"]
    B --> C["回到清單"]
    C --> D{"⚑ needs you?"}
    D -->|"有"| E["Enter 打開<br/>回答問題 / 1 允許 / 2 拒絕"]
    D -->|"沒有"| F["Space 看 digest<br/>確認結果"]
    E --> C
    F --> G["u 留著待會看<br/>p pin 重要的<br/>F3 封存"]
```

我這次的 demo 就是這樣跑：4 個對話同時派出去，3 個自己跑完進 Unread，1 個停在 Needs you 問我優先順序格式，我在 Agent View 裡回答完它就繼續做。**我只需要看一個畫面，而不是 4 個 pane**。

## 情境 2：長任務丟給 server，人先離開

```bash
# 在任何 terminal 派任務
agy --server -i "重構 xxx 模組並補測試，跑到全綠"

# 想離開時
/detach        # 或直接關 terminal、SSH 斷線

# 回來之後
agy agentview          # 看全部，或
agy --server -c        # 直接接回最近的對話
```

以前我用 `tmux` 或 Herdr 才能做到「關視窗不停工作」，現在 agy 自己就能做到。

## 情境 3：用 `w:` 把清單限縮在目前專案

我同時有好幾個專案在用 agy，Agent View 預設會全部列出來。進到某個專案時：

```bash
agy agentview "w:agentview-demo"
```

搭配 `s:unread`、`s:needs`，就是一個「只屬於這個專案」的收件匣。

## 情境 4：雲端 Remote Agents

`agy agentview --remote-agent` 可以在終端機監看雲端跑的 Remote Agents，pinned / archived 跟 Antigravity App 同步。這部分我還沒實測。

<!-- TODO: 實測 --remote-agent -->

---

# 四、跟 Herdr 來呼叫的差異是什麼？

我平常的多 agent 工作流是 Herdr：Herdr app 管畫面（space / tab / pane），**herdr-core（`hc`）** 負責在背景跑 terminal、讓它們在視窗關掉後繼續活著，agent 之間用 `hc send` / `hc wait` 溝通。

兩者看起來都在「管很多 agent」，但層級完全不同：**Agent View 是 agy 這個 agent 自己內建的對話管理；Herdr 是 agent 外面那一層的 terminal 管理**。

![Herdr 同一個 tab 的兩個 pane：左邊 pane 跑 agy agentview（pane 較窄所以清單和對話上下排列），右邊 pane 是負責寫這篇文章的 Claude Code](../images/agy-agentview-herdr-panes.png)

| 比較維度 | agy Agent View | Herdr（Herdr app + herdr-core / `hc`） |
| :--- | :--- | :--- |
| **定位** | agy 內建的多對話 triage 工作區 | 通用的 terminal / agent 管理器與畫面編排 |
| **支援的 agent** | 只有 agy（而且要接 `agy server`） | 任何 CLI：Claude Code、agy、pi、一般程式（server、測試） |
| **狀態來源** | agy server 內部的對話狀態（最精準：知道在等哪個問題、改了哪些檔） | agent 透過 OSC 7501 主動回報給 herdr-core（`idle` / `working` / `done` / `blocked` / `error`）；一般程式沒有狀態 |
| **核准權限的方式** | 在清單 / digest 直接按 `1` / `2`、或打開對話回答 | 要到那個 pane 看，或用 `hc read` 看畫面、`hc keys <t> ...` 代按 |
| **背景存活機制** | `agy server`：`/detach` 或關 terminal，對話繼續跑 | herdr-core：視窗關掉，terminal 和裡面的程式繼續跑 |
| **斷線重接** | `agy agentview`、`agy --server -c`、`--conversation=<id>` | `hc attach <t>`，或重開 Herdr 視窗 |
| **跨機器 / 雲端** | `--remote-agent` 看雲端 Remote Agents；`agy remote-control` | `hc machine add` 加 SSH 機器，`hc run --on <machine>`、遠端 space |
| **多 agent 協作與傳訊** | 沒有：對話之間互不溝通 | `hc send` / `hc wait --children` / `hc read`，可以做 PM → coder → tester 流水線 |
| **畫面呈現** | 一個 terminal 裡的清單 + 對話分割 | 多個 pane / tab / space 同時可見，每個 pane 是完整的 terminal |
| **搜尋歷史** | `/` 全文搜尋標題與過去訊息，`s:` / `w:` 篩選 | 沒有跨 agent 的對話搜尋（只能 `hc read` 看某個 terminal 的畫面歷史） |
| **成本 / quota** | 官方說 preview 不耗模型呼叫；對話本身照常計費 | Herdr 本身不呼叫模型；各 agent 各自計費 |
| **適合情境** | 一個人同時跑很多 agy 對話，需要快速 triage、回答、離開再回來 | 混用不同 agent、需要 agent 之間交接、或要同時看 server log / 測試輸出 |

實測時兩者還有一個很有趣的交集：**Herdr 側邊欄也有「Needs you」分組**。當 `av-ask` 在等我回答時，Agent View 顯示 `⚑ 1 needs you`，Herdr 側邊欄的 `av-ask` 旁邊也同時出現紅色的 `!`。兩邊用不同方式偵測到同一件事。

## 什麼時候用哪個？兩者怎麼搭配？

- **只用 agy、一個人開很多對話**：直接用 Agent View 就夠了，`agy server` 負責背景存活，不需要額外工具。
- **Claude Code + agy 混著用、要 agent 之間交接**：還是需要 Herdr。Agent View 只看得到 agy，也沒有 `hc send` 這種讓 agent 互相傳訊的機制。
- **最好的搭法：在 Herdr 的一個 pane 裡跑 `agy agentview`**。這次寫文章就是這樣：左邊 pane 是 Agent View（所有 agy 對話的收件匣），右邊 pane 是 Claude Code。用 `hc run ... agy --server -i "..."` 派出去的 agy 對話，會自動出現在 Agent View 裡；Herdr 負責整體畫面和跨 agent 的溝通，Agent View 負責 agy 對話的 triage。

---

# 五、踩坑清單

1. **bare `agy` 不會出現在 Agent View**：1.6.1 預設 `Shared Server = off`，要用 `agy --server`，或在 Agent View 裡按 `n` 開對話。`--help` 對 `--no-server` 的描述容易讓人誤會預設已經改了。
2. **pane 太窄時 split 會變上下排**：在 Herdr 分割畫面裡大約 50 欄就是上下排，zoom 成 116 欄才變左右並排。
3. **`Alt+[` / `Alt+]` 是「先移焦點、再切版面」**：按一次沒反應時，再按一次。在 zsh 裡用 `hc keys coder 'alt+['` 要加引號，不然 `[` 會被當成 glob。
4. **section 標題上按 `Enter` 是收合**，不是打開對話。
5. **看 digest 會把對話標成已讀**：想留著，按 `u`。
6. **新對話畫面的 banner 會顯示登入的 email**，截圖前要遮掉；清單預設列出所有專案，分享畫面前先用 `w:` 篩選。
7. **用 `hc send` 對 agy 下 slash command 會失敗**：`hc send` 會把文字包成 `<hc from="...">/detach</hc>`，agy 把它當成一般訊息排進佇列。要用 `hc keys <t> / d e t a c h enter` 一個鍵一個鍵打。
8. **`hc keys` 沒有 `:` 這個鍵名**，`hc keys coder space` 在 Agent View 也沒觸發 digest。這兩個我改用 `herdr-app do terminal.send_key --keys ":" --terminal <t>` 送出。
9. **`hc` 會短暫回報 `agy --server` 是「blocked (auth)」**：從 `hc events` 看，agy 啟動瞬間會回報 `Sign in required`，約 30ms 後就變成 `idle`，不是真的要登入、也不是在等權限，可以忽略。
10. **切換版面後搜尋篩選可能被清掉**：我遇到兩次按 `Alt+[` 切回清單後，`w:agentview` 篩選不見了，清單又列出所有專案。截圖或分享畫面前，先確認 `Search:` 那一行還在。
11. **權限自動核准的環境很難測 inline approval**：`allowNonWorkspaceAccess: true` + Auto mode 審查下，各種指令都被自動放行，想示範 `1` / `2` 核准要換一個預設權限的環境。

---

# 小結

用了一輪下來，Agent View 解決的問題很具體：

1. **「誰在等我」一眼就知道**：Needs you 永遠排最上面，還直接顯示它在問什麼，回答完立刻回到 Working。
2. **digest 讓我不用打開對話就能驗收**：改了哪些檔、跑了幾個指令、幾個失敗，一行就看完。
3. **`agy server` + `/detach` 讓長任務不再綁在 terminal 上**：關掉、斷線都沒關係，回來 `agy agentview` 或 `agy --server -c` 就接上。
4. **它不是 Herdr 的替代品**：Agent View 管的是「agy 的對話」，Herdr 管的是「所有 terminal 和 agent 之間的協作」。對我來說最順的用法，是在 Herdr 的一個 pane 裡常駐一個 `agy agentview`，當作所有 agy 工作的收件匣。

官方文章：[Agent View in Antigravity CLI](https://antigravity.google/blog/agent-view-in-antigravity-cli/)，歡迎一起交流使用心得！
