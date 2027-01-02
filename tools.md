---
layout: page
title: 好用小工具
header: Useful Tools
---

這裡收集了我開發的一些實用小工具，旨在解決日常開發或生活中的特定問題。依 GitHub repo 建立時間排列，最新的在最前面。

<style>
  .tool-card {
    border: 1px solid #e1e4e8;
    border-radius: 8px;
    padding: 20px;
    margin-bottom: 20px;
    transition: transform 0.2s, box-shadow 0.2s;
    background-color: #fff;
  }
  .tool-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  }
  .tool-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 10px;
  }
  .tool-title {
    font-size: 1.4em;
    font-weight: bold;
    color: #0366d6;
    margin: 0;
  }
  .tool-links a {
    margin-left: 15px;
    font-size: 0.9em;
    text-decoration: none;
    color: #586069;
  }
  .tool-links a:hover {
    color: #0366d6;
  }
  .tool-description {
    color: #24292e;
    line-height: 1.6;
    margin-bottom: 15px;
  }
  .tool-tags {
    clear: both;
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }
  .tag {
    background-color: #f1f8ff;
    color: #0366d6;
    padding: 2px 10px;
    border-radius: 12px;
    font-size: 0.8em;
    font-weight: 500;
  }
  .tool-year {
    margin: 32px 0 16px;
    padding-bottom: 6px;
    border-bottom: 2px solid #e1e4e8;
  }
  .tool-date {
    color: #6a737d;
    font-size: 0.85em;
    margin-right: auto;
    margin-left: 10px;
  }
  .tool-header {
    flex-wrap: wrap;
  }
  .tool-shot {
    display: block;
    float: left;
    width: 25%;
    min-width: 220px;
    margin: 0 16px 10px 0;
    border: 1px solid #e1e4e8;
    border-radius: 6px;
    background-color: #f6f8fa;
    overflow: hidden;
  }
  .tool-shot img {
    display: block;
    width: 100%;
    aspect-ratio: 16 / 10;
    object-fit: contain;
  }
  @media (max-width: 575.98px) {
    .tool-shot {
      float: none;
      width: 100%;
      margin-right: 0;
    }
  }
</style>

<h2 class="tool-year">2026</h2>

<div class="tool-card">
  <div class="tool-header">
    <h3 class="tool-title">🥊 QRCode Fighter</h3>
    <span class="tool-date">2026.12</span>
    <div class="tool-links">
      <a href="https://qrcode-fighter-7kgjeae4ka-de.a.run.app/" target="_blank"><i class="fa fa-external-link"></i> 線上試玩</a>
      <a href="https://qrcode-fighter-7kgjeae4ka-de.a.run.app/guide.html" target="_blank"><i class="fa fa-book"></i> 遊戲說明</a>
      <a href="https://github.com/kkdai/qrcode-fighter" target="_blank"><i class="fa fa-github"></i> GitHub</a>
    </div>
  </div>
  <a class="tool-shot" href="/images/tools/qrcode-fighter.jpg?v=2" target="_blank"><img src="/images/tools/qrcode-fighter.jpg?v=2" alt="QRCode Fighter 截圖" loading="lazy"></a>
  <p class="tool-description">
    掃描身邊的 QR Code，就能得到一名專屬格鬥家的網頁對戰遊戲。同一個 QR Code 永遠會得到同一名角色，共有 6 名寫實風格的原創角色（重甲騎士、精靈遊俠、弓箭手、獅族祭司、德魯伊、海民勇士），在石板街夜市對打，配色、招式組合、HP／ATK／DEF 都由 QR Code 決定。可以打電腦累積經驗升級，也可以兩個人在同一台裝置對打，或把角色做成挑戰卡 QR Code 傳給朋友。手機和電腦的瀏覽器都能玩，不用安裝；手上沒有 QR Code 時，可以先用內建的免費範例開始。
  </p>
  <div class="tool-tags">
    <span class="tag">TypeScript</span>
    <span class="tag">Canvas</span>
    <span class="tag">Blender</span>
    <span class="tag">QR Code</span>
    <span class="tag">Cloud Run</span>
    <span class="tag">Firestore</span>
  </div>
</div>

<div class="tool-card">
  <div class="tool-header">
    <h3 class="tool-title">✒️ Kalamos</h3>
    <span class="tool-date">2026.11</span>
    <div class="tool-links">
      <a href="https://www.evanlin.com/Kalamos/" target="_blank"><i class="fa fa-external-link"></i> 產品頁</a>
      <a href="https://github.com/kkdai/Kalamos/releases/latest" target="_blank"><i class="fa fa-download"></i> 下載</a>
      <a href="https://github.com/kkdai/Kalamos" target="_blank"><i class="fa fa-github"></i> GitHub</a>
      <a href="https://www.evanlin.com/kalamos-0-10-0-release/" target="_blank"><i class="fa fa-file-text-o"></i> 說明文章</a>
    </div>
  </div>
  <a class="tool-shot" href="/images/tools/kalamos.jpg" target="_blank"><img src="/images/tools/kalamos.jpg" alt="Kalamos 截圖" loading="lazy"></a>
  <p class="tool-description">
    一款單機、好用、簡潔的 Typora 風格 Markdown 編輯器，支援 macOS 與 Windows，免費開源、不需要帳號，存下來的仍然是乾淨的 <code>.md</code> 純文字檔。即時預覽、多分頁、Cmd+P 快速開檔、數學公式與 Mermaid 圖表、PDF 匯出都有；本機版本歷史與外部修改偵測讓檔案不怕被覆蓋，App 內也能直接自動更新。這是我目前主力維護、每天在用的工具。
  </p>
  <div class="tool-tags">
    <span class="tag">Tauri</span>
    <span class="tag">Rust</span>
    <span class="tag">TypeScript</span>
    <span class="tag">CodeMirror</span>
    <span class="tag">macOS</span>
    <span class="tag">Windows</span>
  </div>
</div>

<div class="tool-card">
  <div class="tool-header">
    <h3 class="tool-title">📋 herdr-review-queue</h3>
    <span class="tool-date">2026.11</span>
    <div class="tool-links">
      <a href="https://github.com/kkdai/herdr-review-queue" target="_blank"><i class="fa fa-github"></i> GitHub</a>
      <a href="https://www.evanlin.com/herdr-review-queue-mod/" target="_blank"><i class="fa fa-file-text-o"></i> 說明文章</a>
    </div>
  </div>
  <a class="tool-shot" href="/images/tools/herdr-review-queue.jpg" target="_blank"><img src="/images/tools/herdr-review-queue.jpg" alt="herdr-review-queue 截圖" loading="lazy"></a>
  <p class="tool-description">
    一個 Herdr mod 加上小型 CLI，用來顯示「待 review」佇列。在 Claude Code 當 reviewer、多個 agy coder 平行開發時，coder 完成後執行 <code>hc-review ready "&lt;摘要&gt;"</code>，就會在自己的 terminal 貼上 review 標籤並通知 reviewer。面板即時列出哪些 coder 已經回報、還沒被看過，可以直接跳到該 Pane，或標成已看過。
  </p>
  <div class="tool-tags">
    <span class="tag">Herdr</span>
    <span class="tag">Herdr mod</span>
    <span class="tag">Multi-Agent</span>
    <span class="tag">JavaScript</span>
    <span class="tag">Shell</span>
  </div>
</div>

<div class="tool-card">
  <div class="tool-header">
    <h3 class="tool-title">🎬 record2gif</h3>
    <span class="tool-date">2026.11</span>
    <div class="tool-links">
      <a href="https://github.com/kkdai/record2gif" target="_blank"><i class="fa fa-github"></i> GitHub</a>
      <a href="https://www.evanlin.com/record2gif-macos-screen-to-gif/" target="_blank"><i class="fa fa-file-text-o"></i> 說明文章</a>
    </div>
  </div>
  <a class="tool-shot" href="/images/tools/record2gif.jpg" target="_blank"><img src="/images/tools/record2gif.jpg" alt="record2gif 截圖" loading="lazy"></a>
  <p class="tool-description">
    一個原生 macOS 螢幕錄影 App，操作方式跟 QuickTime 的「新增螢幕錄影」很像，但錄完可以直接輸出成 GIF。可以錄整個螢幕或框選範圍，錄影時選單列會顯示秒數，按一下或按 ⌃⌘Esc 就停止。停止後會跳出匯出視窗，可以先預覽，再選 GIF 寬度（原尺寸、1280～320 px 或自訂，不會放大）、影格率與是否無限循環。整個 App 用 SwiftUI + ScreenCaptureKit 寫成，沒有第三方套件。
  </p>
  <div class="tool-tags">
    <span class="tag">macOS</span>
    <span class="tag">SwiftUI</span>
    <span class="tag">ScreenCaptureKit</span>
    <span class="tag">GIF</span>
  </div>
</div>

<div class="tool-card">
  <div class="tool-header">
    <h3 class="tool-title">🎵 Song Lingo</h3>
    <span class="tool-date">2026.09</span>
    <div class="tool-links">
      <a href="https://github.com/kkdai/song-lingo" target="_blank"><i class="fa fa-github"></i> GitHub</a>
      <a href="https://www.evanlin.com/gemini-song-lingo/" target="_blank"><i class="fa fa-file-text-o"></i> 說明文章</a>
    </div>
  </div>
  <a class="tool-shot" href="/images/tools/song-lingo.jpg" target="_blank"><img src="/images/tools/song-lingo.jpg" alt="Song Lingo 截圖" loading="lazy"></a>
  <p class="tool-description">
    用喜歡的歌學語言。貼上 YouTube MV 網址，Gemini 會轉錄歌詞，並逐句加上拼音、繁體中文翻譯、單字拆解與文法說明。每一句都有用 Gemini TTS 設計的老師聲音示範發音，分正常速和慢速。也可以錄下自己跟讀，由 Gemini 3.5 Transcribe 標出哪些詞念對、哪些沒念到。支援日文、韓文與英文。歌詞有版權，所以這是個人學習工具，部署在 Cloud Run 並用 IAP 保護。
  </p>
  <div class="tool-tags">
    <span class="tag">Gemini</span>
    <span class="tag">Gemini TTS</span>
    <span class="tag">Next.js</span>
    <span class="tag">Go</span>
    <span class="tag">Cloud Run</span>
  </div>
</div>

<div class="tool-card">
  <div class="tool-header">
    <h3 class="tool-title">🎫 數位憑證皮夾 - 訪客背書發證</h3>
    <span class="tool-date">2026.07</span>
    <div class="tool-links">
      <a href="https://did-usecase-visitor-660825558664.asia-east1.run.app/" target="_blank"><i class="fa fa-external-link"></i> 線上使用</a>
      <a href="https://github.com/kkdai/did-usecase-visitor" target="_blank"><i class="fa fa-github"></i> GitHub</a>
      <a href="https://www.evanlin.com/did-visitor/" target="_blank"><i class="fa fa-file-text-o"></i> 說明文章</a>
    </div>
  </div>
  <a class="tool-shot" href="/images/tools/did-usecase-visitor.jpg" target="_blank"><img src="/images/tools/did-usecase-visitor.jpg" alt="數位憑證皮夾 - 訪客背書發證 截圖" loading="lazy"></a>
  <p class="tool-description">
    一個去中心化身份（DID）的全鏈應用，結合驗證方（Verifier）與發行方（Issuer）的角色。在職員工出示員工卡背書後，系統會當場核發一張具備時效性的臨時訪客通行證至訪客的數位憑證皮夾，安全且兼顧隱私。
  </p>
  <div class="tool-tags">
    <span class="tag">DID</span>
    <span class="tag">數位憑證皮夾</span>
    <span class="tag">Cloud Run</span>
    <span class="tag">Verifier & Issuer</span>
  </div>
</div>

<div class="tool-card">
  <div class="tool-header">
    <h3 class="tool-title">🤖 Agent Skill Hub</h3>
    <span class="tool-date">2026.03</span>
    <div class="tool-links">
      <a href="https://www.evanlin.com/agent-skill-hub/zh/index.html" target="_blank"><i class="fa fa-external-link"></i> 線上使用</a>
      <a href="https://github.com/kkdai/agent-skill-hub" target="_blank"><i class="fa fa-github"></i> GitHub</a>
    </div>
  </div>
  <a class="tool-shot" href="/images/tools/agent-skill-hub.jpg" target="_blank"><img src="/images/tools/agent-skill-hub.jpg" alt="Agent Skill Hub 截圖" loading="lazy"></a>
  <p class="tool-description">
    Agent Skill Hub 是一個專門收集與展示 AI Agent 技能的平台。這裡彙整了各種實用的技能與工具（如 MCP），讓開發者與使用者能夠更快速地找到並整合所需的 AI 功能，進而強化自動化工作流程與 AI 應用的能力。
  </p>
  <div class="tool-tags">
    <span class="tag">AI Agents</span>
    <span class="tag">MCP</span>
    <span class="tag">Automation</span>
    <span class="tag">Knowledge Base</span>
  </div>
</div>

<div class="tool-card">
  <div class="tool-header">
    <h3 class="tool-title">🎥 YouTube Channel ID Finder</h3>
    <span class="tool-date">2026.03</span>
    <div class="tool-links">
      <a href="https://youtube-channel-id-finder-660825558664.europe-west1.run.app/" target="_blank"><i class="fa fa-external-link"></i> 線上使用</a>
      <a href="https://github.com/kkdai/youtube-channel-id-finder" target="_blank"><i class="fa fa-github"></i> GitHub</a>
    </div>
  </div>
  <a class="tool-shot" href="/images/tools/youtube-channel-id-finder.jpg" target="_blank"><img src="/images/tools/youtube-channel-id-finder.jpg" alt="YouTube Channel ID Finder 截圖" loading="lazy"></a>
  <p class="tool-description">
    一個簡潔且具質感的網頁應用，透過 YouTube Data API v3，從任何 YouTube 影片網址中擷取 Channel ID。解決了開發者在串接 API 時難以快速取得頻道識別碼的痛點。
  </p>
  <div class="tool-tags">
    <span class="tag">Next.js</span>
    <span class="tag">TailwindCSS</span>
    <span class="tag">YouTube API</span>
    <span class="tag">Cloud Run</span>
  </div>
</div>

<h2 class="tool-year">2025</h2>

<div class="tool-card">
  <div class="tool-header">
    <h3 class="tool-title">👾 QR Code Monster</h3>
    <span class="tool-date">2025.11</span>
    <div class="tool-links">
      <a href="https://qrcode-monster-7kgjeae4ka-de.a.run.app/" target="_blank"><i class="fa fa-external-link"></i> 立即試玩</a>
      <a href="https://qrcode-monster-7kgjeae4ka-de.a.run.app/about/" target="_blank"><i class="fa fa-info-circle"></i> 玩法介紹</a>
      <a href="https://github.com/kkdai/qrcode-monster" target="_blank"><i class="fa fa-github"></i> GitHub</a>
      <a href="https://www.evanlin.com/qrcode-monster-gcp-online-game/" target="_blank"><i class="fa fa-file-text-o"></i> 說明文章</a>
    </div>
  </div>
  <a class="tool-shot" href="/images/tools/qrcode-monster.jpg" target="_blank"><img src="/images/tools/qrcode-monster.jpg" alt="QR Code Monster 截圖" loading="lazy"></a>
  <p class="tool-description">
    掃描生活中的 QR Code 就會遇見怪獸的像素風收集 RPG，同一個 QR Code 對所有人都是同一隻怪獸。收服之後可以培養、進化、帶著夥伴逛小鎮，也能用房號跟朋友即時對戰。手機瀏覽器打開就能玩，免費、免安裝、免註冊；QR Code 的原文不會離開手機。程式碼以 MIT 授權開源。
  </p>
  <div class="tool-tags">
    <span class="tag">Phaser 3</span>
    <span class="tag">TypeScript</span>
    <span class="tag">Node.js</span>
    <span class="tag">WebSocket</span>
    <span class="tag">Cloud Run</span>
    <span class="tag">Firestore</span>
  </div>
</div>

---

*(更多工具持續增加中...)*

