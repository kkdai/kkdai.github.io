---
layout: post
title: "[AI 實戰] 在 Cloud Run GPU 上 host 大型生成模型：冷啟動從約 30 分鐘壓到約 1 分鐘，以及 scale to zero 的那些坑"
description: "把一個權重約 40 GiB 的大型生成模型放上 Cloud Run GPU（RTX PRO 6000），閒置時 scale to zero。這篇記錄實作時量到與踩到的事：冷啟動瓶頸在讀權重、Direct VPC egress 加 Private Google Access 讓下載速度差很多、依存活時間計費、想提早關 GPU 的兩次嘗試、max-instances=1 仍可能同時有兩個實例、權限與驗證方法。"
category:
- AI
- GCP
tags: ["Cloud Run", "GPU", "GCP", "Cloud Storage", "Direct VPC", "IAM", "scale to zero"]
---

![在 Cloud Run GPU 上 host 大型生成模型的重點摘要：前端服務、GPU 服務與 Cloud Storage 的架構，以及四個重點：加快權重載入、減少閒置費用、開機後先探測再送工作、用 lease 與 compare-and-swap 防止重複送出](../images/cloud-run-gpu-hosting-cover.png)

# 前情提要

最近我在做一件事：把一個**大型生成模型**（權重約 40 GiB）放到 GCP 上自己 host。需求很單純：

- 要用 GPU，而且是顯示記憶體夠大的那種。
- 使用量很零散，所以**閒置時一定要 scale to zero**，不能讓 GPU 整天空轉燒錢。
- 不想管 VM、驅動程式和叢集。

於是我選了 **Cloud Run GPU**。部署本身不難，真正花時間的是部署完之後的事：第一個請求要等約 28 分鐘、想提早關 GPU 結果它自己又開回來、明明設了 `max-instances=1` 卻出現兩個實例。

這篇把過程中量到的數字和踩到的坑整理下來。文中標「推估」的數字是依定價推算的，不是帳單實績。

---

# 一、架構：兩個 Cloud Run 服務，都是 min 0

我把系統拆成兩個服務：一個便宜、負責對外的前端服務，和一個昂貴、只做推論的 GPU 服務。

| 項目 | 前端服務 | GPU 服務 |
| :--- | :--- | :--- |
| **內容** | FastAPI，另有 Telegram bot webhook | 推論引擎 |
| **規格** | 1 vCPU / 512Mi | RTX PRO 6000 ×1、20 vCPU、80Gi |
| **實例數** | min 0 | min 0、max 1 |
| **存取控制** | 公開，但需要登入 | 不允許未驗證存取，只有前端的服務帳號能呼叫 |
| **職責** | 排程、通知、開關 GPU | 執行工作（job）、產出成品 |

周邊的東西刻意保持簡單：

- **模型權重**：放在 GCS bucket，用 Cloud Storage FUSE 掛載。
- **工作佇列**：就是 GCS 上的一個 JSON 檔，沒有另外開資料庫。
- **密鑰**：放在 Secret Manager。

```mermaid
flowchart TB
    User["使用者<br/>(Web / Telegram)"]

    subgraph FE["Cloud Run 前端服務 (1 vCPU / 512Mi, min 0)"]
        API["FastAPI<br/>登入驗證 + bot webhook"]
        Sched["背景排程<br/>lease + 開關 GPU + 通知"]
    end

    subgraph GPU["Cloud Run GPU 服務 (RTX PRO 6000, min 0 / max 1)"]
        Loader["啟動時平行下載權重到 /tmp"]
        Engine["推論引擎"]
    end

    subgraph Data["GCP 服務"]
        GCS[("Cloud Storage<br/>權重 / 佇列 JSON / lease / 成品")]
        SM["Secret Manager"]
        Admin["Cloud Run Admin API v2"]
    end

    User --> API
    API --> GCS
    API --- SM
    Sched <--> GCS
    Sched -->|"IAM + ID token"| Engine
    Sched -->|"PATCH scaling"| Admin
    Admin -.-> GPU
    Loader -->|"Direct VPC egress + Private Google Access"| GCS
    Loader --> Engine
    Engine --> GCS
```

GPU 服務的部署指令如下（佔位符請換成自己的）：

```bash
gcloud beta run deploy GPU_SERVICE --image=IMAGE --region=us-central1 \
  --execution-environment=gen2 --gpu=1 --gpu-type=nvidia-rtx-pro-6000 --no-gpu-zonal-redundancy \
  --cpu=20 --memory=80Gi --min-instances=0 --max-instances=1 --scaling=auto \
  --no-allow-unauthenticated --timeout=3600 \
  --network=NETWORK --subnet=SUBNET --vpc-egress=all-traffic
```

20 vCPU / 80Gi 不是隨便挑的：依[官方 GPU 設定文件](https://docs.cloud.google.com/run/docs/configuring/services/gpu)，一整顆 RTX PRO 6000 的最低要求就是 20 CPU 與 80 GiB 記憶體。同一份文件也寫明，使用 GPU 必須採用 instance-based billing，而這種模式一樣可以 scale to zero。

---

# 二、冷啟動：從約 30 分鐘到約 1 分鐘

## 原狀：等 28 分鐘，運算只有 20 秒

第一版部署好之後，第一個請求要等**約 28 分鐘**。真正的運算只有約 20 秒，其餘時間都在讀權重。

原因是推論引擎用 `mmap` 讀權重。這個讀法經過 Cloud Storage FUSE 之後，變成大量小區塊的隨機讀取，實際速度只有約 **25 MB/s**。40 GiB 用這個速度讀，半小時就這樣沒了。

所以看到冷啟動很慢，先不要急著怪 GPU 或映像檔，**先量權重到底是用什麼速度在讀**。

## 網路出口差很多

我接著測試不透過 FUSE、直接平行下載 GCS：

| 讀取方式 | 實測速度 |
| :--- | :--- |
| FUSE + `mmap`（原狀） | 約 25 MB/s |
| 預設出口，平行下載 GCS | 約 57 MB/s |
| **Direct VPC egress + Private Google Access，平行下載** | **約 1000 MB/s** |

差別在兩個設定都要做：服務要用 Direct VPC egress 而且 `--vpc-egress=all-traffic`，**子網路也要開 Private Google Access**。

```bash
gcloud compute networks subnets update SUBNET \
  --region=us-central1 --enable-private-ip-google-access
```

[官方 GPU 最佳實踐](https://docs.cloud.google.com/run/docs/configuring/services/gpu-best-practices)也是這樣要求：從 Cloud Storage 載入模型時（不論是 volume mount 或直接呼叫 API / CLI），要用 Direct VPC、egress 設為 `all-traffic`，並搭配 Private Google Access。

## 做法：啟動時先把權重搬到 /tmp

最後的做法是：

1. 容器啟動時，先把權重**平行下載到 `/tmp`**。
2. 推論引擎從本機路徑讀。
3. 下載時先寫成 `.part`，完成後再 rename，避免讀到半個檔案。
4. 設定下載逾時，失敗就退回原本的 FUSE 路徑（慢，但還能動）。

39.72 GiB 約 **40 秒**下載完。結果是 GPU 從 0 個實例開始：

- 送出工作到被接受：約 1 分鐘（多次量測約 57 至 61 秒）。
- 到工作完成：約 1 分半鐘。

如果剛切回 automatic 就遇到第四節說的 HTTP 500，要等更久。實測有一次約 107 秒才被接受、137 秒完成。

要注意的是，**Cloud Run 的檔案系統是記憶體**（[container contract](https://docs.cloud.google.com/run/docs/container-contract) 寫明寫入會佔用實例的記憶體）。放到 `/tmp` 的 40 GiB 會直接吃掉記憶體，所以配置的記憶體要夠放「權重 + 推論引擎執行所需」。我這裡是 80Gi。

---

# 三、計費：算的是「配置規格 × 實例存活時間」

這一點會影響後面所有的設計決定：

- Cloud Run 依**配置的規格**和**實例存活時間**收費，不看實際用了多少記憶體。所以把權重放進記憶體**不會多花錢**，前提是你沒有為此調高規格。
- 這個規格推估**每小時約 NT$108**（定價推估，不含折扣與抵用額度）。
- **冷啟動時間也在計費**。所以把 28 分鐘縮到 1 分鐘，省的不只是等待時間。
- 工作做完之後，實例不會馬上消失。我這裡觀察到它**閒置約 11 分鐘**才被回收，這段一樣收費。推估一次使用約 NT$23，大部分花在閒置。

[官方 autoscaling 文件](https://docs.cloud.google.com/run/docs/about-instance-autoscaling)寫的是閒置實例最長保留 15 分鐘，GPU 為 10 分鐘，和觀察到的量級一致。

換句話說，對這種零散使用的情境，**帳單的主角是閒置時間**，不是運算時間。

---

# 四、想提早關掉 GPU：兩次嘗試

## 嘗試一：容器自己 exit（失敗）

第一個想法很直覺：容器閒置 3 分鐘就自己 `exit 0`。

結果 autoscaler **約 5 秒後又把容器開回來**，即使沒有任何請求也一樣。於是變成「開機、下載權重、閒置、退出、再開機」的循環，反而更花錢。

更值得記的教訓是：我事前其實做過小實驗，但用的是**沒有流量的 revision**，行為和有流量的 revision 不同。小實驗的結論不能直接套到線上。

## 嘗試二：用 Admin API 切成 manual scaling 0（可行）

改由前端服務呼叫 Cloud Run Admin API v2：佇列清空 180 秒後，把 GPU 服務設成 manual scaling、實例數 0；有新工作再切回 automatic。

```http
PATCH https://run.googleapis.com/v2/projects/PROJECT/locations/REGION/services/GPU_SERVICE?updateMask=scaling

# 關
{"scaling":{"scalingMode":"MANUAL","manualInstanceCount":0}}

# 開
{"scaling":{"scalingMode":"AUTOMATIC","maxInstanceCount":3}}
```

這個操作約 3 秒完成，**不會產生新的 revision**，也不影響流量分配（[manual scaling 文件](https://docs.cloud.google.com/run/docs/configuring/services/manual-scaling)）。推估一次使用從約 NT$23 降到**約 NT$9**。

切到 `MANUAL` 之後，服務層級原本的上限會消失，所以切回 `AUTOMATIC` 時要自己帶上。這裡的 3 只是原本的服務層級值；revision 層級的 `--max-instances=1` 仍然把上限限制在一個實例（短暫例外見第五節）。

另外要分清楚：[manual scaling 文件](https://docs.cloud.google.com/run/docs/configuring/services/manual-scaling)把實例數設 0 定義為**停用服務**（"Specify a value of 0 to disable the service"），這和一般的 scale to zero 不同。停用期間請求會直接失敗，不會自動開機，所以**一定要由前端先切回 automatic**，才能送工作。

## 切換後的坑：operation 完成 ≠ 已經生效

這是最容易漏掉的一個。切回 automatic 的 operation 顯示完成，**不代表 Google Front End 已經生效**。

我實測遇過連續約 45 秒回 HTTP 500，而且請求**完全沒有到達服務**，服務的 log 是空的。如果只盯著服務 log 查，會什麼都查不到。

第一次線上測試剛好沒撞到，第二次才失敗。解法是：

- 送工作之前，先輪詢一個**唯讀端點**，回 200 才送。
- **會產生副作用的請求，不要對 500 盲目重試。**

```python
# 示意：先確認路由已生效，再送有副作用的請求
def wait_until_ready(client, deadline):
    while time.monotonic() < deadline:
        if client.get(READONLY_PATH).status_code == 200:
            return
        time.sleep(3)
    raise TimeoutError("GPU service not ready")

wait_until_ready(client, time.monotonic() + READY_TIMEOUT)
client.post(SUBMIT_PATH, json=job)  # 只送一次
```

修正後連測 4 輪都成功。**時間競態的問題，測一次成功不算數。**

## 失敗退路

自動開關一定要想好失敗時會怎樣：

- **關不掉**：實例還是會照原本的機制閒置回收，只是多花一點錢。
- **開不起來**：把工作標成錯誤，並發通知。

---

# 五、max-instances=1 不代表同時只有一個實例

我原本以為前端設了 `max-instances=1`，程式裡放一個 lock 就安全了。並不是。

部署新版或平台汰換實例時，**新舊兩個前端實例會短暫並存**。我看過只重疊 8 秒，也看過超過 4 分鐘。官方文件也說明[實例數可能暫時超過上限](https://docs.cloud.google.com/run/docs/about-instance-autoscaling)，部署期間整個服務的實例總數也可能超過單一 revision 的上限。

實際發生過的事：

1. 舊實例送出工作後，還在等 GPU 開機。
2. 新實例啟動，看到一筆「執行中，但沒有工作編號」的紀錄。
3. 新實例判定這是當機遺留的工作，做復原，**又送了一次**。

程序內的 lock 擋不住跨實例的問題。我只用 GCS 就解決了：

- **Compare-and-swap**：寫佇列時帶 [generation 前置條件](https://docs.cloud.google.com/storage/docs/request-preconditions)（`if-generation-match`），衝突（412）就重讀、重新套用。
- **Lease**：用一個有期限的 lease 物件（45 秒，每 10 秒續約），**只有持有者可以送工作和開關 GPU**。

```python
# 示意：用 generation 做 compare-and-swap
from google.api_core.exceptions import PreconditionFailed

MAX_ATTEMPTS = 8

def update_queue(bucket, apply):
    for _ in range(MAX_ATTEMPTS):
        blob = bucket.get_blob("queue.json")  # 假設檔案已存在
        try:
            # 讀和寫之間物件可能已被改掉，兩邊都可能丟 412
            state = json.loads(blob.download_as_bytes(if_generation_match=blob.generation))
            new_state = apply(state)  # 必須可以重複套用
            blob.upload_from_string(
                json.dumps(new_state), if_generation_match=blob.generation
            )
            return new_state
        except PreconditionFailed:
            continue
    raise RuntimeError("queue update failed: too many conflicts")
```

兩個實作細節：

- **取得 lease 之後要重讀狀態**，不要沿用拿到 lease 之前看到的內容。
- 用戶端程式庫可能在「寫入成功、但回應遺失」時重試，然後拿到 412。所以**更新函式要能重複套用**，不能假設 412 一定代表自己沒寫進去。

---

# 六、其他要注意的事

## GPU 初始化偶爾失敗

約 13 次啟動看過 2 次 CUDA unknown error，原因不明。目前的做法是容器啟動時檢查 GPU 最多 3 次，前端再加上有限度的重試。

## 回完請求後還要做事

前端回應使用者之後，還要繼續輪詢 GPU，所以用了 `--no-cpu-throttling`。此外，有工作在跑時會定期 ping 自己，讓實例不被回收；**沒工作就停止 ping，它才回得到 0**。

## 不要為了不必要的事叫醒 GPU

使用者瀏覽過去的成品時，直接讀 GCS 就好。健康檢查之類的需求也不需要打到 GPU 服務，每叫醒一次都是錢。

## 部署時注意 scaling 模式

如果 GPU 服務當下處於 manual 0，部署指令要明確加上 `--scaling=auto`，否則新版部署完仍然是 0 個實例。

## 權限

GPU 服務不開放未驗證存取，只給前端的服務帳號呼叫權限，呼叫時帶 ID token：

```bash
gcloud run services add-iam-policy-binding GPU_SERVICE \
  --region=us-central1 \
  --member="serviceAccount:FRONTEND_SERVICE_ACCOUNT" \
  --role="roles/run.invoker"
```

要老實說的是，**服務帳號的最小權限化我還沒做完**。預設的 compute 服務帳號常常帶有過大的專案權限，公開網站應該改用最小權限的專用帳號，這項目前在我的待辦清單上。

---

# 七、怎麼驗證

這類系統「看起來會動」很容易，要確認行為正確需要刻意去測：

| 要驗證什麼 | 方法 |
| :--- | :--- |
| 冷啟動時間 | 確認實例數為 0 後送工作，分開記錄「被接受」和「完成」的時間，多測幾次 |
| GPU 服務有沒有真的鎖住 | 不帶 ID token 呼叫，預期被拒絕（403） |
| 有沒有回到 0 | 看 Cloud Monitoring 的 `run.googleapis.com/container/instance_count`（有幾分鐘延遲） |
| 開關 GPU 的競態 | 完整的「關 → 開 → 送工作」連跑多輪（我修正後跑了 4 輪） |
| 多實例下會不會重複送工作 | 排 5 個工作，執行途中**故意部署新版** |

最後一項的結果：前後共 6 個工作，GPU 剛好收到 6 次，沒有重送。

---

# 八、部署前自我檢查清單（Checklist）

- [ ] **1. 量過權重讀取速度**：冷啟動慢時，先確認是不是卡在 FUSE 上的隨機讀取。
- [ ] **2. 網路路徑**：Direct VPC egress、`--vpc-egress=all-traffic`、子網路開啟 Private Google Access，三個都要到位。
- [ ] **3. 記憶體容量**：權重放 `/tmp` 時，記憶體要夠放權重加執行所需。
- [ ] **4. 下載的防呆**：先寫 `.part` 再 rename、有逾時、有退路。
- [ ] **5. 算清楚閒置成本**：冷啟動和閒置時間都在計費。
- [ ] **6. 提早關 GPU**：用 manual scaling 0，不要讓容器自己 exit。
- [ ] **7. 開機後先探測**：唯讀端點回 200 才送工作，有副作用的請求不盲目重試。
- [ ] **8. 假設會有多個實例**：共享狀態用 generation 前置條件與 lease，不要只靠程序內的 lock。
- [ ] **9. GPU 初始化失敗**：啟動檢查加上有上限的重試。
- [ ] **10. 部署指令**：加上 `--scaling=auto`。
- [ ] **11. 權限**：GPU 服務只給指定的服務帳號呼叫，各服務改用最小權限的專用帳號。
- [ ] **12. 別留真實資訊**：公開文章與 repo 裡的網址、project ID、bucket 名稱都換成佔位符。

---

# 小結

這次在 Cloud Run GPU 上 host 大型生成模型，幾個最值得帶走的收穫：

1. **冷啟動的瓶頸可能在讀權重**：同一份權重，從約 25 MB/s 換到約 1000 MB/s，等待時間從約 28 分鐘變成約 1 分鐘。
2. **帳單跟著實例存活時間走**：零散使用的情境下，閒置時間才是大宗。
3. **控制面的「完成」不等於資料面的「生效」**：改完 scaling 之後，先探測再送請求。
4. **不要把 `max-instances=1` 當成互斥鎖**：部署時就可能有兩個實例同時在跑。
5. **競態問題要主動製造出來測**：故意在工作執行中部署、完整流程多跑幾輪。

Cloud Run GPU 讓我不用管 VM 和驅動程式就能有一顆大 GPU 可以用，而且沒事的時候可以回到 0。但要真的用得順又省錢，上面這些細節還是得自己顧。
