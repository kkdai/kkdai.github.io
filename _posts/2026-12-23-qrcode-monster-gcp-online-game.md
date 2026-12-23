---
layout: post
date: 2026-12-23 20:00:00 +0800
title: "[AI 實戰] 透過 Google Cloud Platform 架設一個 QRCode Monster 的線上遊戲：一個 Cloud Run 服務加一個 Firestore"
description: "QR Code Monster 是一款掃生活中的 QR Code 遇見怪獸的像素風收集 RPG，可以用房號跟朋友即時對戰。這篇記錄它怎麼架在 Google Cloud 上：Cloud Run 一個容器同時服務前端、REST 與 WebSocket，Firestore 專用 database 存檔，Artifact Registry、Cloud Build、IAM、Cloud Logging 和 Billing Budgets 各自負責什麼、為什麼這樣設定，還有幾個實際踩到的坑。"
category:
- AI
- GCP
tags: ["Google Cloud", "Cloud Run", "Firestore", "Cloud Build", "WebSocket", "IAM", "Claude Code", "Game"]
---

![QR Code Monster：掃描生活中的 QR Code，遇見怪獸](../images/qrcode-monster-cover.png)

# 前情提要

曾經在年輕的時代玩過一個 Windows 的桌面小遊戲，是可以拉著任何的 App Icon 進去裡面，就可以開始兩個任意的決鬥的有趣小遊戲。 當時甚至為了讓自己的 Icon 越來越強，還去四處找 Icon 甚至是自己畫出 Icon  拉入遊戲。（別問我當出畫面在哪～真的太久遠了）。

之前 AI Coding 盛行，就想說打造一個可以將大家隨身都可以找到的東西，來當作小怪獸。那就拿「QR Code」吧。 但是當初不太理解遊戲的框架，無法打造出一個看起來像是遊戲的框架。 一年多後，最近我把專案撿回來重寫。掃一張 QR Code，就會遇到由它決定的怪獸，可以收服、培養、進化，還能開房號跟朋友即時對戰。

手機瀏覽器打開就能玩：**<https://qrcode-monster-7kgjeae4ka-de.a.run.app>**

它是一個小型的線上遊戲，有即時連線、有存檔、要有 HTTPS，但我不想為它養一台機器。這篇主要記錄它怎麼放上 Google Cloud，每個服務負責什麼、為什麼這樣選。只想玩的話，直接跳到最後一節。

開發上我讓 Claude Code 當 PM，底下用多個 Claude Code（Sonnet 5.6）pane 分工。這次重點不在這裡，就帶過。

---

# 一、遊戲內容，以及當初的初心

## 初心

第一版是 2025-11-21 開始的，React + Express + SQLite。當時 README 寫的想法是「將現實世界的 QR Code 與虛擬遊戲結合」、「每個 QR Code 對應唯一的怪獸」。2025-12-08 接上 Firestore 之後就停下來了。

曾經在年輕的時代玩過一個 Windows 的桌面小遊戲，是可以拉著任何的 App Icon 進去裡面，就可以開始兩個任意的決鬥的有趣小遊戲。 當時甚至為了讓自己的 Icon 越來越強，還去四處找 Icon 甚至是自己畫出 Icon  拉入遊戲。（別問我當出畫面在哪～真的太久遠了）。

之前 AI Coding 盛行，就想說打造一個可以將大家隨身都可以找到的東西，來當作小怪獸。那就拿「QR Code」吧。 掃一張 QR Code，就會遇到由它決定的怪獸，可以收服、培養、進化，還能開房號跟朋友即時對戰。

舊版是一個可以新增、查詢怪獸的網頁，玩起來沒有遊戲感。2026-12-22 我整個重寫，目標很明確：可以試玩的 POC、有怪獸收集 RPG 的完整遊戲感、能線上對戰。

重寫時定了三個設計支柱：

- **QR 就是寶物**：同一張 QR 對所有人都是同一隻怪獸，所以「哪張 QR 有好怪」可以互相分享。
- **三分鐘一輪**：遇敵、戰鬥、領獎勵，排隊時就能玩完。
- **每一級都有感**：升級看得到能力變化，固定等級有新招和進化。

## 怎麼玩

開局從火、水、木三隻初始怪獸挑一隻，之後在小鎮走動、到草叢打怪、挑戰訓練家，或是按「掃描」對著 QR Code。

![小鎮、招式選單、封印框收服、進化](../images/qrcode-monster-gameplay.png)

- 掃到的怪獸分四種稀有度：普通 60%、稀有 30%、史詩 8%、傳說 2%。
- 先把對方打到快倒下，再丟「封印框」收服。
- 4 個屬性互相剋制，共 64 個家族、192 種外型，等級上限 50。
- 線上對戰用房號或快速配對，雙方統一 Lv.25。
- 每天最多掃 30 個新的 QR，同一個 QR 一天只能挑戰一次。

![掃到的珍奶杯、插頭貓，以及兩人線上對戰](../images/qrcode-monster-battle-pvp.png)

第二世代剛加入了 32 個新家族，左邊是其中火、水兩個屬性，右邊是椒殼蟹的三個進化階段：

![新夥伴圖鑑與椒殼蟹的進化](../images/qrcode-monster-newcomers.png)

---

# 二、系統框架

整個專案是 npm workspaces，三個部分：

| 目錄 | 內容 | 技術 |
| :--- | :--- | :--- |
| `shared/` | 怪獸生成、數值、戰鬥規則 | 純 TypeScript，前後端共用 |
| `server/` | REST、WebSocket、配對、戰鬥裁定、存檔 | Node 24、Express、`ws` |
| `client/` | 遊戲畫面、掃描 | Phaser 3、Vite |

幾個影響到雲端架構的決定：

**QR 原文不離開手機。** 瀏覽器用 `crypto.subtle` 算出 `SHA-256("qrm1:" + QR 文字)`，伺服器只收這串 hash。QR 裡可能是 Wi-Fi 密碼或個資，我不想碰。屬性、稀有度、家族、招式全部從這串 hash 推導，所以同一張 QR 永遠是同一隻。

**戰鬥由伺服器裁定。** 前端程式一定會被下載到玩家的瀏覽器，不能當秘密。傷害、捕捉、獎勵、每日上限都在伺服器算。打電腦和打真人用同一個 `BattleRoom`，差別只在第二個座位是 AI 還是玩家。

**存檔只有一個介面。** 本機開發寫檔案（`FileStore`），設了環境變數 `FIRESTORE_DATABASE` 就改用 Firestore（`FirestoreStore`），遊戲邏輯不用知道差別。

---

# 三、雲端架構：用了哪些 GCP 服務

```mermaid
flowchart TB
    Phone["手機瀏覽器<br/>Phaser 3<br/>(QR 在本機算成 SHA-256)"]

    subgraph GCP["Google Cloud (asia-east1)"]
        Run["Cloud Run：qrcode-monster<br/>Node 24 單一容器<br/>靜態檔 + REST + WebSocket<br/>戰鬥房間在記憶體"]
        FS[("Firestore Native<br/>named database<br/>players 一人一份文件")]
        AR["Artifact Registry<br/>時間戳 tag 映像"]
        CB["Cloud Build<br/>build + push"]
        Log["Cloud Logging"]
        SA["服務帳號<br/>datastore.user + condition"]
    end

    Budget["Cloud Billing Budgets<br/>label: app=qrcode-monster"]

    Phone <-->|"HTTPS / WSS"| Run
    Run <-->|"transaction"| FS
    SA -.->|"執行身分"| Run
    CB -->|"push"| AR
    AR -->|"部署映像"| Run
    Run -.-> Log
    CB -.-> Log
    Budget -.->|"只通知"| Run
```

先看一張總表：

| 服務 | 負責什麼 | 為什麼選它 |
| :--- | :--- | :--- |
| Cloud Run | 跑遊戲伺服器，對外提供 HTTPS | 不用管機器，支援 WebSocket，沒人玩時縮到 0 |
| Firestore | 玩家存檔 | 不用開資料庫主機，一人一份文件剛好 |
| Artifact Registry | 放容器映像 | 每版都留著，方便退版 |
| Cloud Build | 建置並推送映像 | 本機不用跑 Docker |
| IAM | 限制伺服器能碰的東西 | 專案裡還有別的東西，不能讓它全部讀得到 |
| Cloud Logging | build log 和執行紀錄 | 預設就接好了 |
| Billing Budgets | 花超過就寄信 | 個人專案怕忘記 |

## 1. Cloud Run：一個容器做三件事

前端靜態檔、REST API、WebSocket 全部在同一個 Node 服務。好處是只有一個部署單位，網址同源，不用處理 CORS。

HTTPS 是平台直接給的，這點很重要。手機的相機和 `crypto.subtle` 都只能在 HTTPS（或 localhost）下使用，沒有 HTTPS 就沒辦法掃描。

`scripts/deploy.sh` 裡的部署指令長這樣：

```bash
gcloud run deploy qrcode-monster --project=YOUR_PROJECT_ID --region=asia-east1 \
  --image="$IMAGE" \
  --service-account="$ACCOUNT" \
  --allow-unauthenticated \
  --port=8080 \
  --max-instances=1 \
  --min-instances=0 \
  --concurrency=1000 \
  --timeout=3600 \
  --session-affinity \
  --labels="app=qrcode-monster" \
  --set-env-vars="NODE_ENV=production,FIRESTORE_DATABASE=qrcode-monster"
```

每個參數都有原因：

| 設定 | 原因 |
| :--- | :--- |
| `max-instances=1` | 戰鬥房間和配對名單放在記憶體。開兩台的話，兩個朋友可能連到不同台，房號就找不到 |
| `min-instances=0` | 沒人玩的時候不留常駐的機器 |
| `concurrency=1000` | 一條 WebSocket 連著就佔一個 request 名額，預設的 80 太少。1000 是上限設定，我沒有壓測到這個量 |
| `timeout=3600` | WebSocket 在 Cloud Run 上算一個長請求，最長 60 分鐘。時間到會斷，客戶端自動重連 |
| `session-affinity` | 盡量讓同一個客戶端回到同一台。它只是 best effort，目前只有一台，其實沒派上用場 |

有兩件事要先知道。

一是計費：只要還有一條 WebSocket 開著，這個 instance 就算在忙，會持續計費。分頁開著掛機也算。

二是 `max-instances=1` 不是絕對保證。[官方文件](https://docs.cloud.google.com/run/docs/configuring/max-instances-limits)說部署新版的過渡期間可能暫時超過上限。加上房間在記憶體裡，重新部署時進行中的戰鬥可能會消失。存檔維持戰鬥前的狀態。

### 重連與關機

客戶端斷線後從 0.5 秒開始重試，每次加倍，最多 5 秒。唯一不重連的情況是收到 close code `4000`，代表同一個帳號在別的地方登入了。

伺服器這邊，Cloud Run 送出 `SIGTERM` 後 10 秒就會強制結束容器，所以關機流程最多等進行中的請求 5 秒。Dockerfile 用 exec form 啟動，讓 node 是 PID 1，才收得到訊號：

```dockerfile
USER node
EXPOSE 8080
# Exec form keeps node as PID 1, so it receives SIGTERM.
CMD ["node", "server/src/index.ts"]
```

伺服器沒有編譯步驟，Node 24 直接執行 TypeScript。Dockerfile 是 multi-stage，第一段用 Vite 建前端，第二段只帶 server 的正式相依套件。

## 2. Firestore：一位玩家一份文件

我用的是 Native mode 的 **named database**，名字叫 `qrcode-monster`，不碰專案的 `(default)`。共用的專案裡，這樣資料和權限都分得開。

一位玩家的所有東西（怪獸、隊伍、道具、金幣、掃描紀錄）放在 `players/{id}` 一份文件。一次結算要改好幾個欄位，放同一份文件，一個 transaction 就搞定：

```ts
async update<T>(id: string, change: (draft: PlayerSave) => T): Promise<T> {
  const ref = this.ref(id)
  return this.db.runTransaction(async (transaction) => {
    const draft = (await transaction.get(ref)).data() as PlayerSave | undefined
    if (!draft) throw new GameError('not_found')
    const result = change(draft)
    transaction.set(ref, draft)
    return result
  })
}
```

`change` 丟出錯誤就什麼都不寫。transaction 衝突時它可能被執行不只一次，所以裡面只能改 `draft`。

戰鬥的每個回合都只在記憶體裡算，不碰資料庫。開打時讀一次存檔（走同一個 `update`，所以會原封不動寫回去一次），打完再一次寫入經驗、金幣、道具和收服結果。

代價是中途重啟會丟掉那一場。對三分鐘一輪的遊戲，我可以接受。

存檔在雲端，但你是誰是靠瀏覽器裡的一組 token。伺服器只存它的 SHA-256。清掉網站資料，進度就找不回來了。

## 3. Artifact Registry 與 Cloud Build：只負責做映像

整個部署流程是這樣：

```mermaid
sequenceDiagram
    participant Me as 我 (deploy.sh)
    participant CB as Cloud Build
    participant GCS as Cloud Storage
    participant AR as Artifact Registry
    participant Run as Cloud Run

    Me->>Me: 建立缺少的 repo / database / 服務帳號
    Me->>GCS: gcloud builds submit 上傳原始碼
    Me->>CB: 啟動建置 (帶時間戳 TAG)
    CB->>GCS: 取原始碼
    CB->>CB: docker build
    CB->>AR: push server:TAG
    CB-->>Me: 建置完成
    Me->>Run: gcloud run deploy (用我自己的權限)
    Run->>AR: 拉映像
    Me->>Run: curl /api/health
```

`cloudbuild.yaml` 很短：

```yaml
substitutions:
  _REGION: asia-east1
  _TAG: ${BUILD_ID}
  _IMAGE: ${_REGION}-docker.pkg.dev/${PROJECT_ID}/qrcode-monster/server

steps:
  - name: gcr.io/cloud-builders/docker
    args: [build, -t, '${_IMAGE}:${_TAG}', .]

images:
  - ${_IMAGE}:${_TAG}

options:
  dynamicSubstitutions: true
  logging: CLOUD_LOGGING_ONLY
```

裡面沒有部署步驟，是故意的。Cloud Build 的服務帳號通常是整個專案共用的，給它部署權限，等於每一次建置都能改 Cloud Run。所以它只做 build 和 push，部署用執行腳本的人自己的 `gcloud` 權限。

映像的 tag 用時間戳（`date -u +%Y%m%d-%H%M%S`），要退版就拿舊的 tag 再部署一次。

`gcloud builds submit` 會先把原始碼傳到 Cloud Storage。我用 `.gcloudignore` 先全部排除，再一個一個放行建置需要的檔案，避免本機的存檔或 `.env` 被傳上去。

## 4. IAM：伺服器只能讀寫自己的資料庫

Cloud Run 用一個專用的服務帳號執行，只有 `roles/datastore.user`，再用 IAM condition 限定在那一個 database：

```bash
gcloud projects add-iam-policy-binding YOUR_PROJECT_ID \
  --member="serviceAccount:$ACCOUNT" --role=roles/datastore.user \
  --condition="expression=resource.name==\"projects/YOUR_PROJECT_ID/databases/qrcode-monster\",title=qrcode-monster-database"
```

role 是掛在專案層級的，如果沒有 condition，它可以讀寫專案裡所有的 Firestore database。

服務本身是公開的（`--allow-unauthenticated`），誰都能玩。防護做在應用層：每個 IP 有請求頻率、建立玩家次數、WebSocket 訊息量和連線數的限制，訊息最大 4 KB，外加 CSP 等安全標頭。

## 5. Cloud Logging：出事了看這裡

這個我沒有做任何設定。容器寫到 stdout / stderr 的東西會自動進 Cloud Logging，Cloud Build 的 log 也在同一個地方（`CLOUD_LOGGING_ONLY`）。部署完有問題就去翻。

伺服器只記非預期的錯誤。客戶端送壞資料的那種錯誤可能帶著請求內容，所以不寫進 log。

## 6. Billing Budgets：只看這一個服務的錢

專案裡還有很多其他服務。對整個專案設一個小額預算，只會一直被其他服務的花費觸發。

所以部署時幫 Cloud Run 加上 label `app=qrcode-monster`，預算用這個 label 過濾。我設每月 NT$300，到 50%、90%、100% 寄信。

兩個限制要記得：

- [預算只通知，不會停機](https://docs.cloud.google.com/billing/docs/how-to/budgets)。收到信還是要自己去處理。
- 只算得到帶這個 label 的 Cloud Run 費用，Firestore 等其他費用不在裡面。

費用的組成是 Cloud Run 的運算、流量、Firestore 讀寫與儲存、映像檔和 log。沒有用任何 API key 或第三方付費服務。實際單價會變，請以官方定價頁為準。

## 實際踩到的坑

**1. 舊版的自動部署還活著。** 舊版服務綁了 push `main` 就自動部署的 trigger。新版推上去會被它部署，可是那邊沒有設定資料庫，存檔就寫在容器裡，重啟就消失。處理方式是先部署新服務，確認沒問題，再刪掉舊服務和 trigger。現在更新要手動跑 `scripts/deploy.sh`。

**2. 第一版部署腳本權限給太大。** 它把部署工作放在 Cloud Build 裡，於是給那個共用帳號整個專案的 `roles/run.admin` 等權限。審查後改成上面那個分工，腳本不再給 Cloud Build 任何權限。

**3. 關機時玩家不會重連。** 原本關伺服器時，所有連線用「在別處登入」的 code 關掉，客戶端就乖乖不重連了。改成先直接切斷 socket，讓客戶端當成一般斷線。另外 keep-alive 連線讓關機多等 5 秒，關機時要把 `keepAliveTimeout` 調短。

**4. Cloud Run 不會幫你壓縮回應。** 主程式 1.42 MB 原封不動送到手機。自己加上 `compression` middleware 之後，傳輸量是 0.40 MB。

**5. 預算要靠 label 才有意義。** 上面講過了。

**6. 加新怪獸差點改掉舊怪獸。** 家族從 32 加到 64 時，如果直接把取餘數的除數加大，大量既有的 QR 會變成別隻。最後改用 hash 裡另外幾個 byte 的一個位元決定「世代」，原本決定家族的算法不動。位元的挑法讓初始怪獸、已公開的範例 QR 和當時玩家手上的怪獸都不變。其他 QR 大約一半會遇到新家族。

## 目前的限制

這是 POC，有幾件事還沒做到：

- 還沒在各種實體手機上完整測過。
- 進度綁在瀏覽器，沒有帳號、不能跨裝置。
- 只有單一執行個體，要擴充得先把房間狀態搬出記憶體。
- 沒有做過大量玩家的壓力測試。

---

# 四、歡迎大家一起來玩

- 遊戲：<https://qrcode-monster-7kgjeae4ka-de.a.run.app>
- 玩法說明和 12 張範例 QR：<https://qrcode-monster-7kgjeae4ka-de.a.run.app/about/>

手機瀏覽器打開就能玩，不用安裝、不用註冊。先送你一張：

<img src="../images/qrcode-monster-qr-boba.png" alt="範例 QR Code：遇見史詩級的珍奶杯" width="300">

用一般相機掃這張會打開遊戲。**進遊戲後按「掃描」再掃一次**，就會遇到史詩級的珍奶杯。在電腦上看這篇的話最方便，直接用手機對著螢幕掃。

抓到之後找朋友開個房號打一場。哪張生活中的 QR 掃出好怪，也歡迎跟我分享。

---

# 小結

這次放上 GCP，幾個我覺得值得帶走的地方：

- 小型即時遊戲用一個 Cloud Run 服務就能起步，代價是 `max-instances=1`，戰鬥狀態撐不過重啟。
- WebSocket 要注意三個數字：`concurrency`、`timeout`、關機的 10 秒。客戶端重連一定要做。
- 存檔設計成一人一份文件，結算只要一個 transaction。
- 權限拆開：建置的不能部署，執行的只能碰自己的 database。
- 預算警示是提醒，不是煞車。

原始碼目前沒有公開。遊戲是開著的，歡迎來玩，有問題也歡迎告訴我！
