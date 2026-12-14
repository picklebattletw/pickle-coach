# 匹克球教練筆記：給 Claude 的專案說明

## 溝通方式
- 使用者看不懂英文，**所有回覆一律使用繁體中文（台灣用語）**，包含說明、提問與 commit 訊息摘要。
- 使用者不是工程師：說明改了什麼、怎麼驗收，少談程式細節。

## 這是什麼
給匹克球教練用的學生、課表、收費與學習歷程管理網頁（PWA）。
- 每位教練用自己的 Google 帳號登入，資料存在**教練自己的 Google 雲端硬碟**「匹克球教練筆記/coach-data.json」（舊名「匹克球教練本」仍相容，見 `CONFIG.LEGACY_FOLDERS`）。
- 沒有後端伺服器；網站以 GitHub Pages 從 `docs/` 資料夾發布。
- 有「試用模式」：不登入、使用範例資料、只存在瀏覽器 localStorage。

## 檔案結構
- `src/` 原始碼（**只改這裡**）
  - `core.js`：設定（CONFIG，含 GOOGLE_CLIENT_ID）、常數、資料模型、計算（剩餘堂數、待收款、到期）、Google 登入與雲端硬碟同步
  - `views.js`：各分頁畫面（今日、行事曆＝整月月曆、學生、收支、更多：LINE 訊息／分析／設定）。`lessonState(l)` 回傳 off／done／todo，課表標籤與月曆圓點都用它。
  - `sheets.js`：新增／編輯表單、匯出（ics、CSV、JSON 備份）、範例資料
  - `main.js`：登入畫面、事件處理、啟動
  - `style.css`、`body.html`
- `build.py`：把 `src/` 組合成 `docs/index.html`
- `docs/`：發布的網站（`index.html` 由 build 產生，**不要手動改**；`privacy.html`、`sw.js`、`manifest.webmanifest`、圖示可直接改）
- `設定教學.md`：Google Cloud 與 GitHub Pages 設定步驟

## 修改流程（每次都要做）
1. 修改 `src/` 裡的檔案。
2. 執行 `python3 build.py`，再執行 `node --check check.js` 確認沒有語法錯誤。
3. 把 `src/` 和 `docs/` 一起 commit 並推送到 `main`，GitHub Pages 約 1～2 分鐘後更新。
4. 若修改了 `docs/sw.js` 快取的檔案清單或想強制更新快取，把 `sw.js` 第一行的 `pcb-v1` 版號加一。
5. 同時把 `src/core.js` 的 `CONFIG.VERSION` 版號加一。

## 資料模型（重要，修改時保持相容）
`D = {schema, settings, students, lessons, payments, logs, leads}`，每個集合都是 `{id: record}` 物件。
- 每筆紀錄都有 `updatedAt`；刪除是寫入 `{id, deleted:true, updatedAt}` 墓碑，90 天後自動清掉。
- 一律透過 `put(col,id,data)`、`del(col,id)`、`putSettings()` 寫入，它們會更新時間、存本機、排程同步。
- 同步：`sync()` 比對雲端檔案 `version`，不同就下載並用 `merge()` 逐筆以 `updatedAt` 較新者為準，再上傳。
- 新增欄位時要有預設值，讓舊資料也能正常顯示；不要改名或移除既有欄位。
- `settings` 新欄位加到 `DEFAULT_SETTINGS`。

## 功能重點
- **只有單堂計費，沒有課程包／續約／扣堂，也不追蹤「收了沒」。** 學費直接從課表算出來。
- 課程價目表：`settings.prices={normal:{1,2,3,4},trial:{4,5,6,7,8}}`，存的是**一堂課的總價**（不是每人）。一般課依 1對1～1對4，體驗課依 4～8 人（`PRICEHEADS`），人數超出級距會夾到最近的級距；格子留 0 會沿用相鄰人數的價格。課程有 `feeKind`（normal/trial）與 `feeTotal`（本堂總價，0＝依價目表）。**沒有「收費人數」欄位**，人數一律看勾選的學生數（沒勾學生就當 1 人，金額直接填本堂總價）。
- 學費計算：`happened(l)`＝日期已過且不是舊資料的已取消；`counted(l,sid)`＝這堂已上過且該學生在名單內。**沒有點名、沒有完成狀態、沒有出席率、沒有計費開關**——排在行事曆上就代表上過並計費，沒上成的課直接刪掉。舊欄位 `attendance`、`status`、`deduct` 保留在資料裡但不再使用（`status==='cancelled'` 仍會被排除）。`studentFee(l,s)` 優先序：課程 `feeTotal` > 學生 `price`（個人單價）> 價目表總價 ÷ 人數。`lessonTuition(l)` 是一堂課的學費（沒指定學生的課以 `lessonFee` 整堂計，需 status='done'）；`tuitionOf(sid)`、`tuitionRange(from,to)`、`lessonsRange(from,to)` 供各頁使用。
- 收支：收入＝該期間的課程學費（自動）＋手動記的其他收入；支出全部手動記。`PAYTYPES` 已沒有「課程收費」，舊資料的 `type='single'` 放在 `OLDPAY`，顯示得到但**不計入加總**（避免和自動算的學費重複）。
- 常用上課地點：`settings.places`（字串陣列，在設定頁管理），`defaultLocation` 自動同步成 `places[0]`。
- 提醒：太久沒上課（`inactiveDays`）。
- 學生頁：學費合計／已上課／已排課／下一堂，接下來的課，上課歷程與筆記（每堂標學費），技術評分雷達圖。
- 重複學生：新增／編輯學生時姓名欄下方會即時提醒同名（`sameName`），學生清單上方列出所有同名的人（`dupNames`）。編輯學生裡的「合併到其他學生」（`mergeSheet` → `mergeStudents`）會把課程、筆記、收支都改掛到目標學生，空白欄位用來源補上，然後刪掉來源那一筆。
- LINE 訊息產生器：課前提醒、本週課表、課後回饋、學費通知（依收支頁選的期間統計）、學習報告、體驗課邀約（固定範本，不用選對象）、自訂公告。
- 分析頁：今年每月收支長條圖（12 個月）、學生學費排行、課程統計。
- 已移除的功能：潛在客群（`leads` 集合仍保留在資料結構裡以相容舊備份，但沒有任何畫面）。

## 注意事項
- Google OAuth 權限只用 `drive.file`（只能存取本程式建立的檔案），不要擴大權限範圍。
- 介面文字一律繁體中文，配色用 CSS 變數，支援深色模式，手機寬度（約 390px）優先。
- 不要把任何教練或學生的真實資料寫進程式碼。
- 收費／訂閱功能目前**暫不實作**（使用者需先確認工作單位的兼職規定）。
