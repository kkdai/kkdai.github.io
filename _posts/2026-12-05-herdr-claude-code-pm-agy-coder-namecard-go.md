---
layout: post
title: "[AI 實戰] 用 Herdr 讓 Claude Code 當 Master Agent / PM：指揮 agy 寫 code、tester 跑測試、deployer 上 Cloud Run，一口氣改完 linebot-namecard-go 名片背面掃描體驗"
description: "使用者抱怨名片掃描背面的功能不好用，我沒有自己動手，而是在 Herdr 的同一個 tab 開出 coder（agy）、tester（Claude Code）、deployer（Claude Code + gcloud）三個 pane，讓 Claude Code 當 PM：開 issue、寫 spec、review 退件 2 輪、審 tester 報告、下令部署 Cloud Run，最後把整套流程寫回 herdr-coder skill。這篇記錄 linebot-namecard-go 的 issue #1（先存檔、背面改選配）與 issue #2（可觀測性、測試缺口、staticcheck）從開單到上線的完整過程與踩坑。"
category:
- AI
- LINEBot
- Golang
tags: ["Herdr", "Claude Code", "Antigravity", "agy", "Multi-Agent", "Golang", "LINEBot", "Cloud Run", "Gemini", "Firestore", "ADK"]
---

![Herdr 上 Claude Code（PM）、agy（coder）、tester、deployer、blog-writer 五個 pane 並排](../images/herdr-namecard-pipeline-20261205.png)

# 前情提要

我有一個自己會拿來收名片的 LINE Bot：**[`kkdai/linebot-namecard-go`](https://github.com/kkdai/linebot-namecard-go)**（Go + Google ADK + Firestore + Gemini Vision，部署在 Cloud Run）。傳一張名片照片，Gemini 辨識後存進 Firestore，之後可以搜尋、加備註。

某天我跟自己說了一句抱怨：

> 「掃描背面的功能不好用，很影響整個名片掃描體驗。」

這次我決定不自己動手改，而是試試最近一直在玩的 **Herdr**：在同一個 tab 裡開好幾個 pane，每個 pane 跑一個 agent。分工是這樣：

- **左側主 pane：Claude Code** 當 **Master Agent / PM**，負責分析問題、開 issue、寫 spec、review diff、退件、commit / push、審 tester 報告、下令部署。
- **coder：agy**（Antigravity CLI，Gemini 4），**只負責寫產品程式碼，不 commit**。
- **tester：Claude Code**（`--permission-mode auto`），負責準備測試工具、跑 unit test，並寫本地 smoke test 腳本。
- **deployer：Claude Code + gcloud**，負責 Cloud Run 盤點、部署、驗證、回滾，而且**不准印出任何 env 值**。

這篇就是記錄這條流水線從「使用者抱怨」一路走到「新 revision 上線」的完整過程。

---

# 一、先讓 PM 把痛點讀清楚：背面掃描到底哪裡不好用？

PM（Claude Code）讀完 `HandleImageEvent` 之後，在 issue #1 整理出 5 個痛點：

1. **每張都多一步**：每張名片辨識完都會先卡住問「這張名片還有背面嗎？」，但大部分名片只有單面，每次都要多點一次「沒有」。
2. **名片會無聲消失**（最嚴重）：沒回答就直接打字、直接傳下一張，或超過 300 秒沒回，**辨識好的名片就被丟掉**。
3. **無法連續掃描**：一定要一問一答，展場一次收十幾張時非常痛苦。
4. **事後沒有入口補背面**：錯過那個提問，就再也沒辦法補。
5. **State 存了正面圖片 bytes**：`user_states` 寫進 Firestore，有撞到 1 MiB 文件上限的風險。

改版前後的流程差異：

| 比較項目 | 改版前 | 改版後（issue #1） |
| :--- | :--- | :--- |
| 單張名片 | 辨識後**先問**有沒有背面，答完才存 | 辨識完**直接存檔**，一次回覆搞定 |
| 補背面 | 只有被問的那一刻能補 | 名片 Flex 與 quick reply 有「📸 補拍背面」，隨時可補 |
| 沒回答就打字 / 傳下一張 / 逾時 | 名片被丟掉 | 名片早已存好，只是沒補背面 |
| 連續掃描 | 做不到 | 傳 N 張存 N 筆 |
| 一次傳兩張 | 不支援 | 用 LINE `imageSet` 自動配對正反面 |
| State 內容 | 存正面圖片 bytes | 只記 `card_id`，不再存圖片 |

```mermaid
flowchart LR
    subgraph Old["改版前"]
        O1["傳正面"] --> O2["辨識"] --> O3{"還有背面嗎？<br/>(卡住等回答)"}
        O3 -->|"回答"| O4["存檔"]
        O3 -->|"打字 / 下一張 / 逾時"| O5["名片消失 ❌"]
    end
    subgraph New["改版後"]
        N1["傳正面"] --> N2["辨識"] --> N3["直接存檔 ✅"]
        N3 --> N4["📸 補拍背面 (postback)"]
        N4 --> N5["傳背面圖"] --> N6["EnrichJSONWithBackside<br/>更新同一筆"]
    end
```

---

# 二、PM 開 issue，交給 coder：A / B / C / D 四件事

PM 把 issue #1 拆成四個子項目：

- **A. 先存檔**：單張辨識成功後直接走 `FinalizeAndSaveCard`，不再設 pending 狀態。
- **B. 補拍背面 = enrich 既有名片**：postback `action=add_backside&card_id=...` → 設 awaiting 狀態只記 `CardID` → 使用者傳背面圖 → 新的 Gemini 方法 `EnrichJSONWithBackside`（既有名片 JSON + 背面圖）→ 更新**同一筆**。
- **C. 一次選兩張圖自動配對**：用 LINE webhook 的 `ImageMessageContent.ImageSet`（`id` / `index` / `total`）配對。
- **D. 清理舊狀態**：移除 `backside_confirm` 相關處理，`FrontImageBytes` 不再寫入 Firestore。

並寫好驗收條件（傳一張就一次存好、補背面更新同一筆、連續 N 張存 N 筆、awaiting 時打字名片不遺失、`go build ./... && go test ./...` 通過）。

## 啟動 coder pane

PM 先把焦點移到最右邊的 pane，再用 `hc run` 啟動 agy，最後用 `terminal.keep --place right` 把它放到最右邊：

```bash
H=/Applications/Herdr.app/Contents/MacOS/Herdr

# 第一個 prompt 一定要用 -i，直接放位置參數 agy 會 exit 2
hc run --json --bg --outlive-parent --name coder --cwd <repo path> agy -i "$TASK"

# Herdr app 的指令要吃 terminal ID（例如 t12），不是名字
"$H" do terminal.keep --terminal <ID> --place right
```

`$TASK` 裡我們給 agy 的規則很簡單：只改跟任務有關的檔案、能跑測試就自己跑、**不准 git commit / push / 切 branch**、不要開其他 agent，做完用 `hc send <PM terminal> "完成：..."` 回報。

PM 不用 sleep 也不用 polling，只要：

```bash
hc wait --children any
```

等 coder 的 `hc send` 到了才醒來 review。

---

# 三、PM review：退件 2 輪，第 3 版才通過

這是整條流水線我覺得最有價值的地方：**PM 不改 code，只退件**。

## 第 1 輪退件（3 個重點）

1. **imageSet 配對只存在單一 instance 記憶體，第一張直接 return 不回覆**：第二張如果到另一個 Cloud Run instance 或根本沒來，第一張就無聲遺失。→ 改成第一張**阻塞等待最多 5 秒**（done channel + mutex 內只有一方勝出），逾時就自己當單張存。
2. **同一個 webhook request 可能同時含兩張圖**，依序處理會讓第一張白等 5 秒。→ 改用 goroutine + `WaitGroup`。
3. **一次傳兩張「不同人」的名片會被錯誤合併**。→ prompt 讓 Gemini 自己判斷，不同名片就回 array、存兩筆。

## 第 2 輪退件（2 個重點）

1. **`responseSchema` 用 `anyOf`（object 或 array）在 Vertex AI 支援不穩** → 改成固定的 array schema。
2. **所有事件都並行會讓同一使用者的 text / postback 亂序** → 只有帶 `ImageSet` 的圖片事件才並行。

PM 每一輪都是用 `hc send coder "請修改：1. ... 2. ... 改完一樣用 hc send 回報。"` 退件，agy 改完再回報。第 3 版通過後，PM 自己 commit：`08f9bef`（Closes #1）。第一版的規模約 12 個檔案、+693 / -153。

---

# 四、使用者加碼：「做完要有 tester，PM 看完直接部署」

issue #1 完成後，我跟 PM 說：之後 coder 做完 → tester 在本地跑完 unit-test / local-test → PM 看完 → 直接交給 deployer 部署。

於是流水線變成：

```mermaid
flowchart LR
    U["使用者抱怨"] --> PM1["PM：分析 + 開 issue + 寫 spec"]
    PM1 -->|"hc run / hc send"| C["coder (agy)<br/>寫程式碼，不 commit"]
    C -->|"hc send 回報"| PM2["PM review<br/>退件 or commit"]
    PM2 -->|"退件"| C
    PM2 -->|"通過 → commit/push"| T["tester (Claude Code)<br/>unit test / race / staticcheck / local smoke"]
    T -->|"hc send 報告"| PM3["PM 審報告<br/>阻擋？開 follow-up issue"]
    PM3 -->|"阻擋"| C
    PM3 -->|"不阻擋"| D["deployer (Claude Code + gcloud)<br/>盤點 → 部署 → 驗證 / 回滾"]
    D -->|"hc send 回報"| PM4["PM 回報使用者"]
```

四個角色的分工整理如下：

| 角色 | 工具 | 做什麼 | 不准做什麼 |
| :--- | :--- | :--- | :--- |
| **Master / PM** | Claude Code（左側主 pane） | 分析、開 issue、寫 spec、review、退件、commit / push、審報告、下令部署 | 不改產品程式碼 |
| **coder** | agy（Gemini 4） | 寫產品程式碼 | 不 commit、不 push |
| **tester** | Claude Code（`--permission-mode auto`） | 準備測試工具、unit / race / coverage / staticcheck、寫本地 smoke 腳本 | 不改產品程式碼、不 commit、不部署 |
| **deployer** | Claude Code + gcloud | Cloud Run 盤點、部署、驗證、回滾 | 不印 env 值、不改程式碼、不 commit |

交接方式全部走 `hc`：

```bash
# 啟動（tester / deployer 都是 Claude Code，deployer 同理只換 --name 與 prompt）
hc run --json --bg --outlive-parent --name tester --cwd <repo path> \
  claude --permission-mode auto "$TEST_TASK"
"$H" do terminal.keep --terminal <ID> --place right

# 各 agent 完成後回報 PM
hc send <PM terminal> "tester 報告：<通過/失敗>；新增檔案；發現的問題"

# PM 等待（不 sleep、不 polling）
hc wait --children any

# PM 下指令 / 退件
hc send tester "..."
hc send deployer "..."
```

---

# 五、deployer 第一次：先做唯讀盤點，才發現「部署腳本不能亂用」

deployer 的第一個任務**不是部署**，而是唯讀盤點。它找出：

- 這個專案有 **Go 版**的 Cloud Run service，還有一個**舊的 Python 版**。
- 目前線上 revision 與 image 建置時間，推算線上還是 **11 月的版本，不含 `08f9bef`**。
- Concurrency 80、timeout 300、**沒設 max instances**。
- env 只列出**名稱**，沒有值。

最重要的是它警告我：**repo 裡的 `deploy_and_switch_webhook.sh` 不能拿來做日常部署**，因為它會從舊的 Python 服務重新複製 env（覆蓋現有設定），還會重新切換 LINE webhook。

於是它整理出最小部署指令與回滾指令（服務名稱與專案請換成自己的）：

```bash
# 部署新 revision：只從原始碼建置，不動 env
gcloud run deploy <service> --source . \
  --project=<PROJECT_ID> --region=<REGION> \
  --platform=managed --allow-unauthenticated

# 回滾：把流量切回前一個 revision
gcloud run services update-traffic <service> \
  --to-revisions <previous-revision>=100 --region <region>
```

---

# 六、tester 第一次：寫出 `scripts/local_test.sh`

tester 跑完 `go build` / `go vet` / `go test -race`，全綠，並列出各套件覆蓋率。接著它做了一件我很喜歡的事：**寫了一支本地 smoke test 腳本 `scripts/local_test.sh`**。

做法是用**假的 ChannelSecret** 與**假的 service account**（`token_uri` 指向 `127.0.0.1`）在本機啟動 server，然後打真實的 webhook 入口：

- 正確簽章
- 錯誤簽章
- 竄改 body
- 壞 JSON
- `imageSet` × 2

結果：**18 / 18 PASS**。

本機沒有 docker，所以 `docker build` 沒辦法驗證，這部分交給 Cloud Build 補上。

tester 還另外列出非阻擋問題：staticcheck 警告、Firestore / Gemini 失敗沒 log、測試缺口等。

## PM 的判斷

PM 沒有因為這些非阻擋問題擋住上線，而是：

1. 把 `local_test.sh` 單獨 commit（`2613dd1`）。
2. 把非阻擋問題整理成 **issue #2**。
3. 把 `08f9bef` 交給 deployer 部署。

deployer 部署後驗證：新 revision Ready、100% 流量、health 回 200、logs 沒有錯誤。

---

# 七、使用者加一句：「我只要一台就好 max 1 min 0」

部署完我又補了一句：「我只要一台就好，max 1 min 0」。deployer 直接：

```bash
gcloud run services update <service> --max-instances=1 --min-instances=0
```

這個設定有個漂亮的副作用：**正好解決 imageSet 跨 instance 配對的問題**。第一輪 review 時 PM 就擔心配對狀態只存在單一 instance 記憶體，現在只有一台，就不會有「兩張圖打到不同 instance」的情況。代價是 `min 0` 會有冷啟動，第一則訊息會慢幾秒。

> 這跟我上一篇 [Go 版 linebot-helper 搬上 Cloud Run]({% post_url 2026-11-01-linebot-helper-python-to-go-cloudrun %}) 的結論一致：記憶體暫存 + 多 instance 一定會出事，個人用的 bot 直接 `max-instances=1` 最省事。

---

# 八、issue #2：可觀測性、測試缺口、staticcheck

issue #2 把 tester 發現的非阻擋問題一次還清，這次 **coder 一次交付就通過，PM 沒有退件**：

- **可觀測性**：`storage` / `memory` / `gemini` 所有原本 `_ = ...` 吞掉錯誤的地方加上 `log.Printf`（只含函式名、userID / cardID，**不含 token、憑證、圖片**）。
- **`add_backside` 點按時先檢查名片是否存在**：結果 PM review 時發現舊版其實已經有檢查，效果相同。
- **`cmd/server` 抽出 `newServerMux` 變成可測試**，覆蓋率從 **0% → 39.5%**；補了「awaiting + imageSet」與「第一張逾時後第二張晚到」等測試。
- **staticcheck 降到 0**：ST1005（錯誤字串格式）、deprecated 的 `session.NewEvent`、`option.WithCredentialsJSON` 改成 `option.WithAuthCredentialsJSON(option.ServiceAccount, …)`。

commit `40286e4`（Closes #2）→ tester 再驗證一次（這次還特別檢查 log 有沒有洩漏密鑰；也提醒我 **LINE userID 會出現在 log 裡，算個資**，PM 決定保留）→ deployer 部署，並確認 `max 1` 設定沒有被部署洗掉。

Cloud Run 一共走過 4 個 revision：

| Revision | 內容 |
| :--- | :--- |
| `00001` | 11 月原版 |
| `00002` | issue #1（先存檔、背面選配） |
| `00003` | `max-instances=1` / `min-instances=0` |
| `00004` | issue #2（log、測試、staticcheck） |

---

# 九、收尾：把流程寫回 `herdr-coder` skill

最後我請 PM 把這次學到的東西寫回 `~/.claude/skills/herdr-coder/SKILL.md`，下次直接 `/herdr-coder <task>` 就能重跑。skill 現在包含：

1. **四個角色**：coder / PM / tester / deployer 的分工與「不准做什麼」。
2. **PM 審核通過後部署為預先授權**：不用每次再問；但**切 webhook、改 env、調整 scaling、刪服務**仍然要先問。
3. **tester 章節**：要準備工具、跑 unit / race / lint、寫可重複的本地 smoke 腳本；PM 審報告，阻擋問題退回 coder，非阻擋問題開成 follow-up issue。
4. **deployer 章節**：第一次進 repo 先做唯讀盤點；部署後驗證 Ready / 100% 流量 / health / logs，失敗就回滾到前一個 revision；永遠不印 env 值。

---

# 十、踩坑清單

1. **agy 的第一個 prompt 要用 `agy -i "<task>"`**：直接放位置參數會 exit 2（`Prompts are read only from -p/--print, -i/--prompt-interactive, or stdin`）。
2. **agy 第一次進 repo 會跳「Trust this folder?」**：pane 狀態會變成 blocked，要 `hc read coder` 確認後 `hc keys coder enter`。
3. **agy 要執行 `hc send` 回報時會跳權限確認**：它認為這是對外部 agent 送訊息、不可逆；要選「本次對話允許 `hc` 開頭指令」。
4. **部署腳本會覆蓋 env + 切 webhook**：`deploy_and_switch_webhook.sh` 不能拿來做日常部署，這是 deployer 盤點才發現的。
5. **本機沒有 docker**：`docker build` 驗證不了，只能交給 Cloud Build。
6. **沒設 max instances 時，靠記憶體的 imageSet 配對在多 instance 下不可靠**：所以才有第 1 輪退件的「5 秒阻塞 + 逾時當單張」，以及後來的 `max 1`。
7. **LINE userID 會出現在 log**：屬於個資，這次決定保留，但要有意識地決定，而不是不小心留下。

---

# 十一、多 Agent 協作自我檢查清單（Checklist）

- [ ] **1. 角色邊界寫死**：coder 不 commit、tester 不改產品程式碼、deployer 不印 env 值、PM 不自己改 code。
- [ ] **2. 先開 issue 再寫 code**：spec 要有痛點、方案、驗收條件與相關檔案，agy 是冷啟動，給事實不給猜測。
- [ ] **3. 用 `hc wait --children any` 等回報**：不 sleep、不 polling；agent 之間用 `hc send` 交接。
- [ ] **4. review 要退件到具體**：file / 問題 / 該怎麼改，編號列出，改完一樣 `hc send` 回報。
- [ ] **5. 不阻擋的問題開 follow-up issue**：不要為了完美卡住上線。
- [ ] **6. deployer 第一次先唯讀盤點**：確認哪個 service、哪個 revision、哪些腳本不能用，再談部署。
- [ ] **7. 部署後一定驗證與留回滾點**：新 revision Ready、100% 流量、health 200、logs 無 panic，並記下前一個 revision。
- [ ] **8. 預先授權要劃界線**：一般部署可免問；切 webhook / 改 env / scaling / 刪服務必須先問。
- [ ] **9. 公開文章與 repo 不放真實資訊**：不放 `.run.app` 網址、GCP project id / number、LIFF ID、email 與任何 env 值。

---

# 小結

這次用 Herdr 跑了一次「PM + 3 個 agent」的流水線，從使用者一句抱怨到 revision `00004` 上線，我自己幾乎沒有碰過程式碼。幾個最值得帶走的心得：

1. **PM 的價值在於退件，不在於寫 code**：兩輪 review 抓到的都是「單一 instance 記憶體配對」「`anyOf` schema 在 Vertex AI 不穩」「事件亂序」這種跑得過測試、但上線才會出事的問題。
2. **tester 與 deployer 獨立成 pane 非常值得**：`local_test.sh` 18/18 PASS 變成可重複的資產；deployer 的唯讀盤點則在動手前就擋下會覆蓋 env 的部署腳本。
3. **預先授權 + 明確界線**，讓流水線可以順順跑完，又不會讓 agent 在切 webhook、改 env 這類高風險動作上自己做主。
4. **把流程寫回 skill**：這次踩過的坑（`agy -i`、Trust folder、`hc` 權限確認）下次不用再踩一遍。

專案位置：**[`kkdai/linebot-namecard-go`](https://github.com/kkdai/linebot-namecard-go)**，歡迎參考與交流！
