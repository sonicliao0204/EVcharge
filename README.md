# EVcharge

> 狀態：開發中（WIP）。本檔為根目錄統一入口 README，細節請見 `V2.1_README.md`。

## 這是什麼（推測）
依現有程式碼與 `V2.1_README.md` 判讀，這是一個**台灣充電樁資訊 / 費率**相關的網站：
- 前端為靜態頁面（`index.html` + `js/`），可直接用 GitHub Pages 部署，不需後端。
- 後端工具為 Python：爬取市場情報、串接 TDX 交通資料、更新站點，並以 RAG API 對接 AI。

（以上「用途」為依檔名與說明推斷，非官方定位，歡迎修正。）

## 目錄結構（現狀）
- `index.html`、`js/` — 前端介面
- `data/`、`data.json` — 資料（依 `V2.1_README` 描述含 `market.json` / `pricing.json` / `operators.json` / `price_history.json` 等）
- `rag_api.py` — RAG / AI 介接
- `scraper.py` — 市場情報爬蟲（保留舊資料、只更新新資料）
- `tdx_pipeline.py` — TDX 資料管線
- `update_stations.py` — 站點更新
- `requirements.txt` — Python 依賴：`requests`、`beautifulsoup4`、`playwright`
- `CCS/`、`scripts/`、`code_artifact.md` — 其他資源
- `V2_README.md`、`V2.1_README.md` — 版本開發筆記

## ⚠️ 資料真實性警示（重要）

站點資料（`data/stations.json`）為排程自 PlugShare API 抓取的即時資料。

**費率資料只有 U-POWER 一家有官方來源。** `data/pricing.json` 逐業者標記 `status`：

| 業者 | status | 說明 |
|---|---|---|
| U-POWER | `official` | 官方收費標準頁「非夏月時段費率」表，2026-12-10 查證 |
| 遠傳、EVOASIS、EVALUE、TAIL | `unverified` | 官方未公開全品牌費率表，沿用 V2 Prototype 示範值 |

前端會在費率頁顯示來源與查證狀態，並以「官方／示範值」標籤區分。「定價優劣」與「AI 建議策略」兩欄依這些數值計算，其中多數業者仍為示範值，結論僅供參考。

**正式對外使用前，請補齊其餘業者的官方費率來源（如 `pricing_snapshots.json`），切勿把示範值當成已驗證市場資料。**

## 開發路線（摘自 V2.1_README）
1. 以官方來源建立 `pricing_snapshots.json`
2. 增加站點資料與地圖
3. 建立 CPO 個別情報頁
4. 將 OCPP Log Analyzer 接 AI API
5. 增加搜尋、SEO、Open Graph、favicon 與網站分析

## 部署
靜態 GitHub Pages 即可，不需要後端。
