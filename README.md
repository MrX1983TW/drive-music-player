# Drive Music — 雲端音樂線上播放器

單檔（`index.html`）的純前端音樂播放器，串接 **Google Drive API** 播放雲端硬碟裡的音樂。支援桌面版與行動版（含手機鎖定畫面媒體控制）。

## 功能
- Google OAuth 登入，讀取 Drive 內的音訊檔（MP3 / FLAC / WAV / OGG / M4A / AAC…）
- 資料夾選擇、搜尋、拖曳排序（順序記在 localStorage）
- 黑膠唱片動畫、跑馬燈標題、隨機 / 重複播放
- **內嵌歌詞**：封面右下「詞」（或按 L）切換。讀 MP3 的 USLT / SYLT / TXXX、FLAC/OGG 的 LYRICS、M4A 的 ©lyr；
  含 LRC 時間標記的會跟著播放亮起並捲動，點某句跳到該處；沒時間標記的整篇顯示
- 行動版：底部導覽（播放器 / 音樂庫）、迷你播放列、左右滑動切歌
- **背景播放 + 鎖定畫面控制**（MediaSession API）

## 背景播放關鍵設計（2026-06 強化）
1. **封面用點陣 PNG**：`makeArtworkPNG()` 以 `<canvas>` 即時產生 96/192/256/512 PNG。
   Android/Chrome 鎖屏無法解碼 SVG 封面，會導致富媒體控制不顯示 —— 改 PNG 後鎖定畫面才正常出現控制器。
2. **下一首預先下載（prefetch）**：當前歌一播放就背景抓好下一首的 blob。
   切歌時只剩 `src 換掉 + play()`、不需連網，能在螢幕鎖定、JS 被凍結前完成，避免媒體焦點被系統收回。
3. 既有機制：雙層 keepalive 計時器、Web Locks、背景結束偵測（輪詢 + 排程 timeout + 生命週期事件）。

## 部署
1. 推到 GitHub Pages（目前來源：`https://mrx1983tw.github.io`）。
2. Google Cloud Console → 憑證 → OAuth 2.0 用戶端：
   - 「已授權的 JavaScript 來源」加入該網域
   - 啟用 **Google Drive API**
3. 首次開啟輸入 OAuth Client ID（存在瀏覽器 localStorage）。

## 手機（vivo X300 Pro / OriginOS）必要設定
程式碼無法完全壓過 OriginOS 的省電殺背景，請另外設定：
- 設定 → 電池 → 後台耗電管理 → Chrome 設為「不限制 / 允許後台高耗電」
- 設定 → 應用與權限 → 自啟動管理 → 開啟 Chrome
- 多工介面把 Chrome 卡片下拉上鎖（避免一鍵清除）
- 建議用 Chrome「加到主畫面」以類 App 模式開啟，背景存活率更佳
