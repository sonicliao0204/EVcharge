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

**費率資料逐業者標記來源。** `data/pricing.json` 每家都帶 `status`、`scope`（適用範圍）、`source`（來源網址）與 `verified_at`（查證日）：

| 業者 | status | 來源與範圍 |
|---|---|---|
| 遠傳 | `official` | 新竹市政府新聞稿（115-09-24）：慢充 7kW 日間 8 元、夜間 6 元。**僅限竹市公有停車場**，非全台通用價 |
| EVALUE | `official_partial` | 新竹縣政府交通處（2026-09-28，媒體引述）：慢充 7–11kW 每度**上限** 8 元、快充 60–80kW 上限 14 元。**僅限竹縣公有停車場**，且為上限值，表內以「≤」標示 |
| U-POWER | `official` | 官方收費標準「非夏月時段費率」：離峰 6.9、尖峰 13.5、假日 8.5 |
| EVOASIS | `official_partial` | 官網費率表只公布離峰 6.5、假日 8.4；尖峰官方標示「依 APP 顯示」，未公開，圖表以「—」呈現 |
| 星舟快充 | `official` | 官網 FAQ「全台時間電價站點說明」：平日離峰 5.8、尖峰 13.5，週末含國定假日全時段 6.2（適用 2026/10/1–12/31） |

前端會在費率頁列出每家的來源、適用範圍、費率級距與查證日，並以「官方／官方部分／示範值」標籤區分；未公開的時段價格顯示「—」，不猜測填入；官方只公告上限的顯示「≤」。**遠傳與 EVALUE 的數值來自地方政府公有停車場公告，適用範圍僅限該縣市，不能當成全台品牌價。**「定價優劣」與「AI 建議策略」兩欄依這些數值計算，其中含示範值、上限值與部分公開資料，結論僅供參考。

**正式對外使用前，請補齊 EVOASIS 尖峰與各縣市實際單價的官方來源（如 `pricing_snapshots.json`），切勿把示範值或上限值當成已驗證市場單價。**

## 開發路線（摘自 V2.1_README）
1. 以官方來源建立 `pricing_snapshots.json`
2. 增加站點資料與地圖
3. 建立 CPO 個別情報頁
4. 將 OCPP Log Analyzer 接 AI API
5. 增加搜尋、SEO、Open Graph、favicon 與網站分析

## 部署
靜態 GitHub Pages 即可，不需要後端。
