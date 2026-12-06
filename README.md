# WRA 日裔資料集 — 互動式堆疊長條圖視覺化

本專案包含三個純前端（Zero-Dependency HTML/CSS/JS）的互動式資料視覺化網頁，用於分析戰時遷移局（WRA）日裔名冊資料集，並可在開啟網頁後直接於本機上傳 CSV 檔進行即時繪圖。

## 頁面一覽

| 檔案名稱 | 主題說明 | 需上傳檔案 |
|---|---|---|
| [`index.html`](./index.html) | 入口導覽頁（適用 GitHub Pages 首頁） | — |
| [`wra_age_top10_occupations.html`](./wra_age_top10_occupations.html) | 各年齡前 10 大職業分布（一個年齡一張圖表） | 主資料集 CSV + `cl_251.csv` |
| [`wra_age_birthplace_distribution.html`](./wra_age_birthplace_distribution.html) | 各年齡出生地分布（一個年齡一張圖表） | 主資料集 CSV |
| [`wra_immigrant_occupations_age_composition.html`](./wra_immigrant_occupations_age_composition.html) | 日本移民代表性職業之年齡組成比較（可自由挑選 2 個以上職業） | 主資料集 CSV + `cl_251.csv` |

## 特色

- **純靜態網頁、無外部相依**：可直接在本地雙擊開啟，或上傳至 GitHub 後開啟 **GitHub Pages** 即可線上使用。
- **本機端串流解析**：使用瀏覽器 `File.slice()` 分段讀取大檔案，資料全程留在使用者本機，不會上傳至伺服器。
- **自動資料清洗**：自動補回職業代碼遺失的前導零（例如 `72 → 072`）與還原被 Excel 轉成日期格式的分類碼（例如 `4-Jan → 1-4`）。
- **互動分析與匯出**：支援人數堆疊／100% 百分比堆疊切換、滑鼠懸停檢視詳細比例、單頁明細表展開與統計結果 CSV 匯出。
