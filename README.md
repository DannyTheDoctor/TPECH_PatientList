# TPECH PatientList — 交班清單自動排版工具 (v3.7.0 Web)

專為醫院臨床交班設計的純前端 Excel 自動排版與 A4 列印工具。無需安裝巨集（VBA）或後端伺服器，只要將醫院系統匯出的 Excel 檔案拖曳至瀏覽器，即可一鍵整理欄位、排版並直接列印或下載 `.xlsx`。

> **線上使用（啟用 GitHub Pages 後）：** `https://dannythedoctor.github.io/TPECH_PatientList/`

---

## 🔒 資料安全與隱私聲明

- **100% 本機端處理**：所有 Excel 解析、資料過濾、版面計算與檔案產生皆完全在您的瀏覽器記憶體中執行。
- **零資料上傳**：病人資料絕不會傳送至任何外部伺服器，也不會寫入瀏覽器本地儲存空間（LocalStorage / IndexedDB）。
- **防誤上傳保護**：本專案 `.gitignore` 已預設排除所有 `.xlsx`、`.xls`、`.xlsm`、`.csv` 檔案，避免開發或維護時誤將含個資之清單提交至 GitHub。

---

## ✨ 功能特色

### 1. 一般交班清單 (`PatientList`)
- 自動保留交班核心欄位並計算最佳欄寬，對齊 A4 縱向列印寬度。
- 自動簡化床號格式（移除 `F0` / `F` 前綴字元）。
- 依病人人數自動平均分配 A4 列高並插入空白筆記列；超過單頁上限（29 人）時自動分頁，確保不會遺漏或裁切任何病人。
- 頁首自動帶入住院醫師 (`R`) 與代碼 (`DR_CODE_R`)、總人數與當日日期。

### 2. ICU 值班清單 (`ICU_DutyList`)
- 自動過濾外科系病人（外科、骨科、泌尿科、婦產科、耳鼻喉科、眼科）。
- 每頁固定排版 **4 位病人**，並精準對齊頁面比例（第 3 位病人深色標題列精準對齊 A4 中線，方便對折攜帶）。
- 每位病人下方自動建立空白筆記區與 `[I]`、`[P]`、`[V]`、`[S]`、`[N]` 結構化交班欄位，並於右側住院日期欄建立虛線分隔線。

### 3. 雙模式輸出
- **直接列印**：於瀏覽器內建獨立多頁 A4 列印預覽，每頁具備獨立頁首與頁尾，多頁列印不重疊。
- **下載 Excel (`.xlsx`)**：輸出已套用字型、欄寬、列高、頁首頁尾與分頁符的格式化工作簿，供進一步微調。

---

## 🚀 使用方式

### 方式一：透過 GitHub Pages 線上開啟
直接以 Chrome、Edge 或 Safari 開啟 GitHub Pages 網址，將醫院匯出的 `.xlsx` 或 `.xls` 檔案拖曳至對應卡片即可。

### 方式二：本機直接開啟
1. 下載本專案的 `index.html`。
2. 直接雙擊以瀏覽器開啟（需可存取 `cdn.jsdelivr.net` 以載入 SheetJS 與 ExcelJS 函式庫）。
3. 拖曳或點擊上傳 Excel 檔案，完成後點擊「直接列印」或「下載 Excel」。

---

## 📋 預期 Excel 檔案格式

- **第 3 列**須為欄位標題列，**第 4 列起**為病人資料列。
- 系統會自動擷取並保留以下欄位：
  - `床號`、`病歷號`、`病人姓名`、`性別`、`年齡`、`主治醫師`、`DR_CODE`、`主診斷`、`住院日期`
- 輔助判斷與頁首擷取欄位（選填）：
  - `科別`（ICU 模式過濾外科系使用）
  - `R`、`DR_CODE_R`（自動帶入頁首左側）

---

## 🌐 GitHub Pages 部署說明

將本專案推送至 GitHub 後，即可免費啟用靜態網頁服務：

1. 前往 GitHub 儲存庫的 **Settings** → **Pages**。
2. 在 **Build and deployment** → **Source** 選擇 **Deploy from a branch**。
3. Branch 選擇 `main`、資料夾選擇 `/ (root)`，點擊 **Save**。
4. 等待約 1–2 分鐘即可透過 GitHub Pages 網址存取。

---

## 🛠️ 技術架構

- **HTML5 / CSS3 / Vanilla JavaScript**（單檔零建置，易於維護與部署）
- **[SheetJS (`xlsx` v0.18.5)](https://sheetjs.com/)**：解析 `.xlsx` / `.xls` 來源檔案
- **[ExcelJS (v4.4.0)](https://github.com/exceljs/exceljs)**：產生具完整樣式、列高、欄寬與分頁設定的 `.xlsx` 檔案

---

## 📄 版權聲明

本專案保留所有權利（All Rights Reserved），詳見 [LICENSE](LICENSE)。

Organized by TPECH/DZP53. © 2023 Danny Yang. All rights reserved.
