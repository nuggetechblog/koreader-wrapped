# KOReader Wrapped

[English](README.md) | **繁體中文**

免責聲明：本工具完全由 Gemini 開發，使用者僅負責提供方向與指導。

一個 **100% 離線、單一 HTML 檔案**的 [KOReader](https://koreader.rocks/) 閱讀回顧產生器，靈感來自 Spotify Wrapped。

只要拖入一個或多個來自電子書閱讀器、手機或平板的 `statistics.sqlite3` 檔案，就能查看你的年度／月份閱讀回顧、匯出可分享的 PNG 卡片，還能把多台裝置的閱讀紀錄合併回一份 KOReader 可直接使用的資料庫。

![KOReader Wrapped 2026 閱讀回顧總覽 (16:9)](screenshots/summary-16x9.png)

## 預覽卡片

| Instagram 限時動態 (9:16) | Instagram 貼文 (4:5) |
| :---: | :---: |
| <img src="screenshots/top-books-9x16.png" width="280" alt="最愛書籍排行榜 9:16 限時動態卡片" /> | <img src="screenshots/persona-4x5.png" width="320" alt="閱讀人格與 24 小時分布 4:5 貼文卡片" /> |

## 主要功能

- **100% 本機離線運作** — 不需伺服器、不需上傳、無任何外部 CDN 請求，你的閱讀紀錄永遠不會離開你的裝置。
- **年度、月份與全部時間切換** — 可切換特定年份、單一月份回顧（**Month Wrapped**），或檢視所有歷史紀錄。
- **7 張回顧投影片**
  1. 總體數據（閱讀總時數、翻頁數、打開書籍數、閱讀天數）
  2. 最愛書籍排行榜（依閱讀時數排序前 5 名）
  3. 最常閱讀作者與最多劃線書籍（依 `book.highlights` 劃線數量計算）
  4. 閱讀人格與 24 小時閱讀分布圖
  5. 最長連續閱讀天數與月份／每日閱讀長條圖
  6. 閱讀速度（`頁/小時`、`秒/頁`）與單次最長閱讀時段
  7. 總結海報（複製文字摘要 + 匯出合併後的 `.sqlite3`）
- **多種比例 PNG 匯出** — **每一頁**都能匯出高解析度 PNG：
  - **9:16** Instagram 限時動態（`1080×1920`）
  - **4:5** Instagram 貼文（`1080×1350`）
  - **16:9** 電腦桌面（`1920×1080`）
- **多裝置資料合併與匯出** — 可一次選取多個 `statistics.sqlite3` 檔案（或使用 **+ 合併檔案**）。程式會以 `md5`（若無則改用標準化後的書名 + 作者）比對書籍、以 `(id_book, page, start_time)` 去除重複紀錄、重新計算總閱讀時間與總頁數，並支援匯出可直接放回 KOReader 的 `statistics.sqlite3`。
- **雙語介面** — 右上角可隨時切換 **English** 與 **台灣繁體中文**。

## `statistics.sqlite3` 檔案在哪裡？

- **Android**：`/storage/emulated/0/koreader/settings/statistics.sqlite3`
- **Kobo**：`.adds/koreader/settings/statistics.sqlite3`
- **Kindle**：`koreader/settings/statistics.sqlite3`
- **電腦版（Linux / macOS / Windows）**：KOReader 設定資料夾底下的 `settings/statistics.sqlite3`

> **小提醒：** 在用合併匯出的 `statistics.sqlite3` 覆蓋裝置上的原檔之前，請務必先備份一份原始檔案。

## 使用方式

### 方式一：透過瀏覽器直接開啟（GitHub Pages）
前往本專案的 [GitHub Pages 網址](https://nuggetechblog.github.io/koreader-wrapped/)，拖入你的 `statistics.sqlite3` 檔案即可使用。所有運算都在你的瀏覽器分頁內完成。

### 方式二：100% 離線使用
下載本專案的 `index.html`，直接用 Chrome、Safari 或 Firefox 開啟——不論電腦或手機，就算開飛航模式也能正常使用。

## 關於劃線文字的說明

KOReader 的 `statistics.sqlite3` 只會記錄每本書的**累計劃線數量**（`book.highlights`），並不會儲存劃線文字內容或劃線時間戳記。因此第 3 頁會依劃線數量排序，而不會顯示隨機劃線句子。

## 授權條款

MIT License — 歡迎 fork、修改與分享！若你基於本專案進行修改或再散布，請保留版權聲明並標註本專案來源。
