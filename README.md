# yihsingai11501
作業！

# 國立臺北教育大學 校園行政智慧查詢系統 (NTUE Administrative Query System)

一款專為國立臺北教育大學（NTUE）學生設計的單頁式（SPA）校園行政流程智慧查詢與導航系統。

## 📖 專案簡介 (Overview)

大學生在處理學分抵免與免修、學生請假、學雜費減免、宿舍床位申請、休退學離校、海外交換、學生證遺失掛失與補發、雙主修與輔系、就學貸款與兵役緩徵、Moodle 數位學習平台、校園 Wi-Fi 網路設定、課程停修等行政業務時，經常面臨資訊分散、窗口不明、表單與期限混淆等痛點。

本系統提供集中化、關卡式的導航介面，每一項行政業務均清晰標註：
- 📍 **承辦單位與地點** (行政大樓處室與辦公室號碼)
- 📞 **聯絡電話與分機**
- 📋 **標準辦理順序與步驟**
- 📝 **應備文件 Checkbox 核對清單**
- ⚠️ **注意事項與官方網站直達連結**

---

## ✨ 核心特色與技術亮點 (Key Features & Highlights)

1. **極簡單頁架構 (Pure HTML / JS / Tailwind CSS)**：
   - 零伺服器依賴、零套件安裝成本，直接使用瀏覽器雙擊即可開啟。
   - 內建輕量級搜尋與動態多維度篩選功能（年級／學生身分別、行政業務類別）。

2. **零外連依賴 & 離線相容 (Offline-Ready)**：
   - 使用原生圖示與樣式封裝，避免因網路延遲或外連 CDN 阻擋導致頁面卡死。

3. **LocalStorage 永久存檔 (Local Persistence)**：
   - 使用者進行條件篩選或資料載入時，狀態自動保持，重新整理網頁（F5）資料不遺失。

4. **權責邊界與資料聲明 (Disclaimer Guardrails)**：
   - 嚴格標註資料來源與檢核日期，明確提示學生實際申請資格與當學期截止日期一律以學校官方最新公告為準。

---

## 📁 檔案結構 (File Structure)

```text
.
├── index.html        # 系統主程式 (包含完整 UI、查詢邏輯與資料庫)
└── README.md         # 專案說明文件
```

---

## 🚀 快速開始 (Quick Start)

### 本地開啟
1. 下載或 Clone 本 Repository。
2. 直接雙擊 `index.html` 即可在任一瀏覽器（Chrome, Edge, Safari, Firefox）中開啟使用。

### 🌐 透過 GitHub Pages 線上預覽
1. 在 GitHub Repository 設定中進入 **Settings** -> **Pages**。
2. Build and deployment 來源選擇 `Deploy from a branch`。
3. Branch 選擇 `main` / `/root` 並儲存。
4. 幾分鐘後即可獲得專屬的線上網頁連結！

---

## 🤝 人機協作說明 (Human-AI Collaboration)

本專案採用 **Human-AI Co-Creation** 模式開發：
- **人 (Human)**：負責校園行政痛點分析、業務流程邏輯設計、邊界條件測試與使用者體驗反饋。
- **AI (Gemini Notebook Agent)**：負責動態 DOM 結構生成、JavaScript 邏輯優化、語法自動化檢驗與防錯機制導引。
