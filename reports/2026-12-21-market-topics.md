# 每日股市熱門話題分析 - 2026-12-21

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **新興題材：OpenAI**｜負向｜熱度 2｜市場確認 100.00｜同向 1/1
2. **AI 伺服器與資料中心**｜中性｜熱度 13｜市場確認 N/A｜同向 0/0
3. **半導體與晶片供應鏈**｜中性｜熱度 4｜市場確認 N/A｜同向 0/0
4. **新興題材：元擴充AI與網通產品產能**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
5. **新興題材：輝達伺服器**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：N/A（樣本 1）
- 5日相關係數：N/A（樣本 1）
- 同向比例：1/1

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 新興題材：OpenAI | 100.00 | 1/1 | 0 | +10.87% | -15.13% |
| AI 伺服器與資料中心 | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：元擴充AI與網通產品產能 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：輝達伺服器 | N/A | 0/0 | 0 | N/A | N/A |
| 記憶體與 HBM 供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 綜合市場情緒 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 有效樣本少於 10，先累積多日資料；目前不做大幅調參。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-08 | -0.19 | -0.35 | +66.67% | 9 |
| 2026-12-09 | -0.62 | -0.12 | +5.56% | 18 |
| 2026-12-10 | -0.33 | -0.01 | +16.00% | 25 |
| 2026-12-11 | -0.22 | 0.02 | +100.00% | 18 |
| 2026-12-12 | 0.03 | 0.27 | +85.00% | 20 |
| 2026-12-13 | -0.16 | -0.00 | +87.50% | 8 |
| 2026-12-14 | 0.61 | 0.23 | +75.00% | 12 |
| 2026-12-15 | -0.07 | 0.07 | +25.00% | 20 |
| 2026-12-16 | 0.31 | 0.06 | +46.15% | 13 |
| 2026-12-17 | -0.18 | 0.31 | +28.57% | 21 |
| 2026-12-18 | -0.40 | -0.02 | +59.09% | 22 |
| 2026-12-19 | -0.11 | 0.09 | +50.00% | 20 |
| 2026-12-20 | -0.13 | 0.19 | +50.00% | 16 |
| 2026-12-21 | N/A | N/A | +100.00% | 1 |

## 歷史回測摘要

- 回測日期：2026-12-21
- 近5日 3日相關：-1.00
- 近5日 5日相關：0.34
- 同向比例：+100.00%
- 權重狀態：未調整

- 方向準確度：+100.00%
- 信心排序準確度：-1.00
- 診斷：信心校準問題

調整原因：近 5 日有效樣本 3 筆，低於 15 筆門檻，暫不調整權重。

## 參考來源

| 類別 | 平台 | 用途 | 讀取方式 |
| --- | --- | --- | --- |
| 官方資料 | [公開資訊觀測站 MOPS](https://mops.twse.com.tw/) | 重大訊息、月營收、財報、法說、年報 | 事實驗證 / 基本面來源 |
| 官方資料 | [臺灣證券交易所 TWSE](https://www.twse.com.tw/) | 上市股價、法人、注意股、產業統計 | 價格與市場驗證 |
| 官方資料 | [櫃買中心 TPEx](https://www.tpex.org.tw/) | 上櫃、興櫃公告與交易資料 | 價格與市場驗證 |
| 官方資料 | [SEC EDGAR](https://www.sec.gov/edgar/search/) | 美股 10-K、10-Q、8-K、S-1 與公司申報 | 美股事實驗證 / 財報來源 |
| 財經新聞 | [Yahoo 奇摩股市](https://tw.stock.yahoo.com/news) | 台股、美股、個股新聞與熱門排行 | 題材熱度來源 |
| 財經新聞 | [鉅亨網](https://news.cnyes.com/news/cat/tw_stock_news) | 台股即時新聞、盤後整理、產業與法人動向 | 題材熱度來源 |
| 財經新聞 | [MoneyDJ](https://www.moneydj.com/kmdj/common/listnewarticles.aspx?a=X0200000&svc=NW) | 個股情報、產業新聞、供應鏈脈絡 | 題材熱度來源 |
| 財經新聞 | [經濟日報 money](https://money.udn.com/money/cate/5590) | 證券、產業與法人觀點 | 題材熱度來源 |
| 財經新聞 | [中央社財經](https://www.cna.com.tw/list/afe.aspx) | 公司公告、政策、產業新聞 | 高可信新聞來源 |
| 財經新聞 | [工商時報](https://www.ctee.com.tw/) | 台股、產業、法人與供應鏈新聞 | 題材熱度來源 |
| 科技產業 | [TechNews 科技新報](https://technews.tw/) | 半導體、AI、晶片、先進封裝與供應鏈 | 產業題材來源 |
| 國際財經 | [Reuters Markets](https://www.reuters.com/markets/) | 美股、國際市場、公司與總經事件 | 高可信新聞來源 |
| 國際財經 | [CNBC Markets](https://www.cnbc.com/markets/) | 美股、科技股、盤中市場題材 | 題材熱度來源 |
| 事件日曆 | [Nasdaq Earnings Calendar](https://www.nasdaq.com/market-activity/earnings) | 美股財報日程、股利、IPO、拆併股 | 事件校正來源 |
| 事件日曆 | [Investing.com Economic Calendar](https://www.investing.com/economic-calendar) | CPI、利率、PMI、GDP 等總經事件 | 總經事件校正 |

## 新興題材：OpenAI

摘要：新興題材：OpenAI 相關新聞集中在：憂 OpenAI 信用 傳晶片融資收緊、恐波及 CoreWeave - TechNews 科技新報；OpenAI faces harsher demands from lenders, FT reports - Reuters

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MSFT 微軟 | 新聞直接提及 | -0.49 | -10.87% | +15.13% | 452.15 | 507.29 | -10.87% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MSFT：新聞直接提及「OpenAI」，共 2 篇新聞命中。 方向判斷命中詞：恐。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [憂 OpenAI 信用 傳晶片融資收緊、恐波及 CoreWeave - TechNews 科技新報](https://news.google.com/rss/articles/CBMiswFBVV95cUxOYnRlenNmV3F1U1FzRHhwT3ZyWkQtSVJSdHhCdWdlQUxQU0UtakRIR1hFVkdZSTRoMW8xSkhaaUMyWkVYRVhDSERGVkRhTFYyZlkwdkdMMy13cTNHWUlydzRmeEN5SjdEMzFsNEota0lXZHJISHl1ZTRPTFkzQmJnN0E1cUFaVjM0ZS1kNzRSa2RManhkNy1XeXFVMk5QTWczbFZPS29wSUNGWEtvNkFMVVFYWQ?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 21 Dec 2026 00:40:36 GMT
- [OpenAI faces harsher demands from lenders, FT reports - Reuters](https://news.google.com/rss/articles/CBMiogFBVV95cUxPTDVfWlUtdzFEYWVJbFd2Mm5Sd0xhVFUtMkJ5ZXRLVkhET1Y4czRTTTBZcmRhZGtveHFiOUJqaVcxYlJ6RDFTZVBaNURCVy1teDFsdmhIY2JDa1pXNXprSmwtdk43aUl0OWF3amxfYzFybHFFQy1NRjhadzRib29LU2FpZ3FWYmtyZVdkV2FXZW5yVkM5ajdHTk9GMFJWVzdmS0E?oc=5) - https://news.google.com/rss/search?q=site%3Areuters.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 20 Dec 2026 12:04:20 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：Did Server Chip Demand Just Shift Intel (INTC) Investment Narrative? - Simply Wall St；AI 攻擊快到來不及修補，「拔插頭」從禁忌變成資安防線 - TechNews 科技新報；Meta 從 2027 年 1 月起為員工設每月 AI Token 預算，依五類職能分配額度 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -34.31% | +28.92% | 58.80 | 114.68 | -48.73% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -30.99% | -36.04% | 141.22 | 228.38 | -38.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | +8.95% | N/A | 512.84 | 516.10 | -0.63% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | +6.25% | +5.72% | 2,125.00 | 2,480.00 | -14.31% | 不適用 | 98.27 | 21.63 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | 0.00 | -10.87% | +15.13% | 452.15 | 507.29 | -10.87% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | +19.92% | +5.59% | 391.05 | 446.77 | -12.47% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | 0.00 | +9.02% | +7.35% | 526.00 | 703.00 | -25.18% | 不適用 | 17.55 | 30.20 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | 0.00 | +8.20% | +4.16% | 3,630.00 | 4,920.00 | -26.22% | 不適用 | 62.35 | 58.39 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, artificial intelligence, GPU, datacenter；其中 5 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, GPU, datacenter, AI server；其中 5 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Did Server Chip Demand Just Shift Intel (INTC) Investment Narrative? - Simply Wall St](https://news.google.com/rss/articles/CBMiygFBVV95cUxQT1Y5Q2pnNUR6d29vWGFNbGZuckxiYU1iSWF6VmtSUnBBV2JpRUY4OFhrUW9mNWZXeFh5czVzZVNZam9wOFk5WnJBNkpVTEFiRWo0cjlIeU5oLW53QmRwRUk0T0kya3VmeUlyR0x2ZkJIYlVsWEIwQ0pjX3NwME1uQUxhZTVPeTEzejA5Y196bUE5NmZWMDdXdnBkZXVfLTh6dDJncG1xVXptYWJLVnBNUE4wZFlqdEVvNzBOWG1Od1Y5T3ZHNlpXWTNB0gHPAUFVX3lxTE42VHRVSGxDemlrYjE5SFpIS3F5Vk5XRnRfR1FaZTcwOUxVUFJKaS1BQlV6TGZJZG1TcklJU2M0TmdhS2hRa2hYMnBSN3VHWWJPRHlwQ3puOFFMcjdyX0M0aUJYazNaMmFJTjZIR0RtTmFTTXdjb1lfU0lJM1RjTE5yTDZhY21aNVRFSmRVMjYxVnVXWnhDcDlILUJEdnJsczZpQXF1QTk3d3BjX29ZRXAzTzNHOTJTWXBxWVZsYWE0R1VSaGJKckZlVmhFSllLWQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 20 Dec 2026 16:10:00 GMT
- [AI 攻擊快到來不及修補，「拔插頭」從禁忌變成資安防線 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiwAFBVV95cUxQQ3dKNVA1T0hqRml6UjdQVjRVOU5SMjdZbElDcXlhMFlidHRVbWZSOGNiSlh4eS1WZUliQzFrSTJqODZNU3pGQTkxTzAzRWQwcUFzRTEwWU16QVNJazdhVjNOWnUtaE1GMUNyRWxXRnF1SkczTllaeXJQb01ZVzdHekJ4Wkwyb0MzaUhtb2xEWF9qTjVVaHJvNV93N015Rl81Zkt3Z0tNR2Vib29ZZVJETC1uSWp3ek5ONWNObTRKTGg?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 21 Dec 2026 00:03:40 GMT
- [Meta 從 2027 年 1 月起為員工設每月 AI Token 預算，依五類職能分配額度 - TechNews 科技新報](https://news.google.com/rss/articles/CBMikgFBVV95cUxQZ01ia2ZOa3dtSjVIaE9JT2x6V1JBWHhNSWh3Y0ZpeVhYSkxQd25YLTdlcGpuWG1KSFlkVDRsWEhxWnppQUhGX3NVWTRrekdOZC1BU0RtQzEycm5JQ0JyVWJDcWZnbzl3czhsT3NCOTZBOFIxZkVTTlNBYlphdUs4QlFVY2h1dnc2RlNLVEV4MUtadw?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 20 Dec 2026 23:10:57 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：Did Server Chip Demand Just Shift Intel (INTC) Investment Narrative? - Simply Wall St；友威科 大啖半導體設備紅利- 日報 - 工商時報；Senate approves AI chip export control bills amid Nvidia scandal, sends to House - CNBC

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -34.31% | +28.92% | 58.80 | 114.68 | -48.73% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | 0.00 | +6.25% | +5.72% | 2,125.00 | 2,480.00 | -14.31% | 不適用 | 98.27 | 21.63 | 561.91B TWD / 63.53% | 2026-12-01 |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -30.99% | -36.04% | 141.22 | 228.38 | -38.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2303 聯電 | 產業/供應鏈推估 | 0.00 | +7.90% | +3.12% | 86.00 | 164.50 | -47.72% | 不適用 | 6.80 | 12.70 | 24.95B TWD / 17.50% | 2026-12-01 |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | +8.95% | N/A | 512.84 | 516.10 | -0.63% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | 0.00 | -15.89% | N/A | 806.37 | 971.00 | -16.95% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | 0.00 | +12.24% | +7.86% | 92.32 | 291.88 | -68.37% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | +19.92% | +5.59% | 391.05 | 446.77 | -12.47% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip, foundry。
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Did Server Chip Demand Just Shift Intel (INTC) Investment Narrative? - Simply Wall St](https://news.google.com/rss/articles/CBMiygFBVV95cUxQT1Y5Q2pnNUR6d29vWGFNbGZuckxiYU1iSWF6VmtSUnBBV2JpRUY4OFhrUW9mNWZXeFh5czVzZVNZam9wOFk5WnJBNkpVTEFiRWo0cjlIeU5oLW53QmRwRUk0T0kya3VmeUlyR0x2ZkJIYlVsWEIwQ0pjX3NwME1uQUxhZTVPeTEzejA5Y196bUE5NmZWMDdXdnBkZXVfLTh6dDJncG1xVXptYWJLVnBNUE4wZFlqdEVvNzBOWG1Od1Y5T3ZHNlpXWTNB0gHPAUFVX3lxTE42VHRVSGxDemlrYjE5SFpIS3F5Vk5XRnRfR1FaZTcwOUxVUFJKaS1BQlV6TGZJZG1TcklJU2M0TmdhS2hRa2hYMnBSN3VHWWJPRHlwQ3puOFFMcjdyX0M0aUJYazNaMmFJTjZIR0RtTmFTTXdjb1lfU0lJM1RjTE5yTDZhY21aNVRFSmRVMjYxVnVXWnhDcDlILUJEdnJsczZpQXF1QTk3d3BjX29ZRXAzTzNHOTJTWXBxWVZsYWE0R1VSaGJKckZlVmhFSllLWQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 20 Dec 2026 16:10:00 GMT
- [友威科 大啖半導體設備紅利- 日報 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBFM2FVWU41dU82LUhIakVtOHB3aXlxZGItSlJKWXFwa0pVQzlLSU9peEdZT252bVlzanJFdk41cXBwTG9ZSTA0UzlrVFlIeGxiYnpRMVBxTk96ck1RNnZR?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 20 Dec 2026 19:00:00 GMT
- [Senate approves AI chip export control bills amid Nvidia scandal, sends to House - CNBC](https://news.google.com/rss/articles/CBMingFBVV95cUxNSlBMeVdRTERMd1AtVnJTMEFlSHJ3Z0JwOFo2bGhMby11V0xtUWtzSzZ3UGxiT0pBVVlfc045d19sakEtaVZXb2RKNDIwcmFIVVpZZE9XRjFuVXo0QzJzaDZPUzRnMzdQaThyeHAwUFRncUZNNWkycjJXT0x6dkxhQ21QYVU1ZFlPaTR5ckFvRWlWNkkydEt1a01HRmphZ9IBowFBVV95cUxORGNHUkhkZXl1aWZzYW9WNFlIdlF0bGwtMFQwT1Q2OUp5R3RLQjk1WUtxck9fcG85enA1UFpPRUJYM2pSOW9fSzdpbDhYWU5tQ0lQc08xVzEwOEF6eDZLTHQzekJoZXE4a0RhOFZSZWNHTEN1RGFQVXNYUXphQzJxRHFRbmx2eGZHTFhybE84YmhadHlPWGZkSEZJemVPUDFxRjVn?oc=5) - https://news.google.com/rss/search?q=site%3Acnbc.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 20 Dec 2026 17:39:54 GMT

## 新興題材：元擴充AI與網通產品產能

摘要：新興題材：元擴充AI與網通產品產能 相關新聞集中在：〈台股盤前要聞〉緯創再砸逾223億元擴充AI與網通產品產能、華碩施崇棠：輝達伺服器租賃對台廠影響有限 - Yahoo股市；〈台股盤前要聞〉緯創再砸逾223億元擴充AI與網通產品產能、華碩施崇棠：輝達伺服器租賃對台廠影響有限 - 鉅亨網

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -30.99% | -36.04% | 141.22 | 228.38 | -38.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 2 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [〈台股盤前要聞〉緯創再砸逾223億元擴充AI與網通產品產能、華碩施崇棠：輝達伺服器租賃對台廠影響有限 - Yahoo股市](https://news.google.com/rss/articles/CBMi0gRBVV95cUxOVlM2WW1MRUlSRWVsLUE5VWtYMURyVmdTSVc5UmNJanBYbGJfYzhGckpJN1pBdG5SMUQyMzUtcDhLMHE5TnZxRFBwaURJN1hpdUZUNGFsSzEyNjNKeFJHRHpkNHZzaGo5Yk9kTTk1OVhGR3A3S2tCZTRTWWtKbENnWHExSzg2bjRlMFBqa1BGLWxjRURLZW5faDlPZWRoM0Npc3RabjJkSGVCeDA5Z2YtYXY3UXJZQ0R5SUlPR0hCNzdZLTJlVDNSYlpubTJMTjRfX2F2Uno2eU0xdUlVRHFLdldoenNzbDZSZmJGQ2VFVjF0eWw1ZUNId3pHanIxTWl4dGl6d3hFQUFKQjhXbUZFeTNmS1ltaUZTdkZMNmF4UEFTT3lUZ013TzNGNUJaMHh3VUxjOVY3V0NqbkZTNldzb2cxX0JJRDRPUWNjSDJtbm52bU9OQ3pQUmhlc2ExY0k3aU9vS0h1TnhBOUNwNl9mWFhhazhJT3o0d2NwNUxwTWlSQ2t0ejZYa2J4YXdSTTZhTnFpNnJRd3ptYjdvRXFrcE9UdnhWU1MyZ2JjR0hnbTM1MExIUjZpT0EyQ3AtR1g4YnRLd1JpNDlQWWVTZ3dWSEwtTWh6MkMyZlcydFR2VjRqR3pjWUd5enM0eVZreHE2MXI5RnNwbFJzZzljdGVMRlJONjBmVTBPamlNZ21Fbjl1TVlfSWV1Z3hnejdob2xfWFoyUEdGNldiM1RCYkdWM0RzdGdwZVI0RTZUX05wWWhpWTNzZm9SVWhrOHRoYjNZSHc?oc=5) - Google News source discovery | Yahoo 奇摩股市 Sun, 20 Dec 2026 21:10:04 GMT
- [〈台股盤前要聞〉緯創再砸逾223億元擴充AI與網通產品產能、華碩施崇棠：輝達伺服器租賃對台廠影響有限 - 鉅亨網](https://news.google.com/rss/articles/CBMiT0FVX3lxTFAxWkNWUXUwYkJicGQwQl9Ya3plQmltR0lnb2pHbzRzRUNheFY5d3ZYejA4S0ZRQXI3b2JEVUY2YkRiTTNiYmRVWWc5a1k4Z2s?oc=5) - Google News source discovery | 鉅亨網 Sun, 20 Dec 2026 21:09:10 GMT

## 新興題材：輝達伺服器

摘要：新興題材：輝達伺服器 相關新聞集中在：〈台股盤前要聞〉緯創再砸逾223億元擴充AI與網通產品產能、華碩施崇棠：輝達伺服器租賃對台廠影響有限 - Yahoo股市；〈台股盤前要聞〉緯創再砸逾223億元擴充AI與網通產品產能、華碩施崇棠：輝達伺服器租賃對台廠影響有限 - 鉅亨網

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -30.99% | -36.04% | 141.22 | 228.38 | -38.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 2 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [〈台股盤前要聞〉緯創再砸逾223億元擴充AI與網通產品產能、華碩施崇棠：輝達伺服器租賃對台廠影響有限 - Yahoo股市](https://news.google.com/rss/articles/CBMi0gRBVV95cUxOVlM2WW1MRUlSRWVsLUE5VWtYMURyVmdTSVc5UmNJanBYbGJfYzhGckpJN1pBdG5SMUQyMzUtcDhLMHE5TnZxRFBwaURJN1hpdUZUNGFsSzEyNjNKeFJHRHpkNHZzaGo5Yk9kTTk1OVhGR3A3S2tCZTRTWWtKbENnWHExSzg2bjRlMFBqa1BGLWxjRURLZW5faDlPZWRoM0Npc3RabjJkSGVCeDA5Z2YtYXY3UXJZQ0R5SUlPR0hCNzdZLTJlVDNSYlpubTJMTjRfX2F2Uno2eU0xdUlVRHFLdldoenNzbDZSZmJGQ2VFVjF0eWw1ZUNId3pHanIxTWl4dGl6d3hFQUFKQjhXbUZFeTNmS1ltaUZTdkZMNmF4UEFTT3lUZ013TzNGNUJaMHh3VUxjOVY3V0NqbkZTNldzb2cxX0JJRDRPUWNjSDJtbm52bU9OQ3pQUmhlc2ExY0k3aU9vS0h1TnhBOUNwNl9mWFhhazhJT3o0d2NwNUxwTWlSQ2t0ejZYa2J4YXdSTTZhTnFpNnJRd3ptYjdvRXFrcE9UdnhWU1MyZ2JjR0hnbTM1MExIUjZpT0EyQ3AtR1g4YnRLd1JpNDlQWWVTZ3dWSEwtTWh6MkMyZlcydFR2VjRqR3pjWUd5enM0eVZreHE2MXI5RnNwbFJzZzljdGVMRlJONjBmVTBPamlNZ21Fbjl1TVlfSWV1Z3hnejdob2xfWFoyUEdGNldiM1RCYkdWM0RzdGdwZVI0RTZUX05wWWhpWTNzZm9SVWhrOHRoYjNZSHc?oc=5) - Google News source discovery | Yahoo 奇摩股市 Sun, 20 Dec 2026 21:10:04 GMT
- [〈台股盤前要聞〉緯創再砸逾223億元擴充AI與網通產品產能、華碩施崇棠：輝達伺服器租賃對台廠影響有限 - 鉅亨網](https://news.google.com/rss/articles/CBMiT0FVX3lxTFAxWkNWUXUwYkJicGQwQl9Ya3plQmltR0lnb2pHbzRzRUNheFY5d3ZYejA4S0ZRQXI3b2JEVUY2YkRiTTNiYmRVWWc5a1k4Z2s?oc=5) - Google News source discovery | 鉅亨網 Sun, 20 Dec 2026 21:09:10 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：INTC, AMD, MU, SNDK: US Chip Stocks Rebound After Worst Week Since March - Stocktwits

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -15.89% | N/A | 806.37 | 971.00 | -16.95% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | 0.00 | +12.24% | +7.86% | 92.32 | 291.88 | -68.37% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | 0.00 | +8.95% | N/A | 512.84 | 516.10 | -0.63% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -34.31% | +28.92% | 58.80 | 114.68 | -48.73% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -30.99% | -36.04% | 141.22 | 228.38 | -38.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「MU」，共 1 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SNDK」，共 1 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [INTC, AMD, MU, SNDK: US Chip Stocks Rebound After Worst Week Since March - Stocktwits](https://news.google.com/rss/articles/CBMizAFBVV95cUxNM2ZLdF9kOWJhRmFyWWIxWXVWVmxPaXdQR3lSbGJMXzhoMHNfbVB2a2VDVlNBSkwtTGRTZVZ4X19wWUp1bmZNdmFFN2UyUmYxSkprYVpDVmhsMF9mTnhWQms0U2ROQ0owR3BmNmIxRjFYWk5JRHFIYjF2WlpwakpnZTU0eGpqcTNncW14dzNTUEVXMDNPU2VDV2tqTkJsbkFkTUlXdG1QUWQxNXhLbU5EQUZLVFVraEF1akZtUVFiWElwQmZWcGVraklveng?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sat, 19 Dec 2026 16:07:59 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：暖身封關行情 台股多頭氣勢增溫 內資集氣衝40K - 經濟日報；永豐投顧：台股將震盪打底 指數區間看37,000點至40,000點 - 經濟日報；中國信託證券 助力海外布局 - 經濟日報

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [暖身封關行情 台股多頭氣勢增溫 內資集氣衝40K - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE5xNThWanhaYXpDRXdhMGZuTThIRVRWX3hXYWtISy1LYXRIVGJfMkVfb3E4dk4xQjltczRDejVNaURCa1ZzU1Z0bE54dld6aE9zcXZOd3lRT3BiZ9IBX0FVX3lxTFBydWpRRmRQbVphbGhpRDlCekNGamFIWHJ5VEYxU09VLXNmRGdKXzVlQnRrY054c1JBaFR6R0NwallxUkRRanV0c2V3UGJQWkJVWTBpS1g3dlVrWVMwYlMw?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 20 Dec 2026 17:34:48 GMT
- [永豐投顧：台股將震盪打底 指數區間看37,000點至40,000點 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTFBFcjktTF9iNmdKMFNDQjRuLTZseHhyZjMySEgwRVpiNExLem1jd3RFOTZBdHdOdENtS1JwS1hlSFpXRTJCSnVzbFR0SGxkZ1hyQktoTWJ6WjlaZ9IBX0FVX3lxTE05XzgtOUZ0MDFhV0d2RDBBNktfZExwQVEybkxudGVHNHF6Um9vRmpRZXpDVzNkZU1NVjB2WGZuWnBEOXZtTVNSYUZoYkpiVTlPZmJMVHJfcGxHaVEzaUJF?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 20 Dec 2026 13:41:58 GMT
- [中國信託證券 助力海外布局 - 經濟日報](https://news.google.com/rss/articles/CBMieEFVX3lxTE53Y1VOZFJJbWRyMV9yNVAwRVFHVkJkRGhnWlRpOHp1cnhHZ1JzSG5YeTJDNzhLdmV5cFFhT2Y4a2dWX3c1d1B2SUdxVXZDV04wRkp0b2FETHRwQTkzXzZ2RUhreVVhcTR6ODNfb25rVDBTb1IxSFVRRtIBX0FVX3lxTFBwdFk3YWpySXpha0ljRUMxME5ZVGFobHlEa3FEWkUyRUF2NXQtUU1zR1lqWjR1ZV9UbVpyd0l3dEhDOXZvTHVtOGF5UkowaVQweWpkeG5EV1J1VXZINTdF?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 20 Dec 2026 16:54:26 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：《台股瞭望台》華碩暫停東南亞部分出貨 美管制合規升溫等5則 - MoneyDJ；法人盤勢分析內容-台股-MoneyDJ理財網 - MoneyDJ；AI疑慮股市回檔 2027台股估「先蹲後跳」 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [《台股瞭望台》華碩暫停東南亞部分出貨 美管制合規升溫等5則 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxQQUFTbWswTjRNU0xVN1Jic0NPTzRVcGhjRkhtRXk1cGM5c2F4dExPVUNVbkZNWE5ST2xMZjhvSi1SZ2ZtUjRkYjZiNzhHZjAzcEZhbExsT3lKekdJM3l3cnJWcTByUURKR0lEemhWbW1UV3d6Q1lPUlJ2ZnVJaWI1RFBtV3EzTUlvZS1NeFhSaTkyUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 20 Dec 2026 23:22:00 GMT
- [法人盤勢分析內容-台股-MoneyDJ理財網 - MoneyDJ](https://news.google.com/rss/articles/CBMijgFBVV95cUxOWWM4VDVFbEVnX2JKVm1mVHFubmZBS0FaTFVkVDBZSy1OTWV3N2R2U2NxcVdrUEtsaWlIMEdlczZ6M21QOUFsQU9lZGNlZGdsaGh5S2hpUkJCYzVMR0lQRk14WGJSd0o3VVFodEtHbXkzakJQelFXYVhfalo3RjZUM2Y0cnpUV1czRlBjLTZn?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 21 Dec 2026 00:35:08 GMT
- [AI疑慮股市回檔 2027台股估「先蹲後跳」 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPQk42c0VieFNlTHU2QUZQUUlCUFNWeVdWc2pPRUhtTGVlMnVoYVRoNUFhaFRyNHJmUEhFVlhUMHp1MFRCUmZEeDU5blpFUzhraGhad05qWkRzekhIUzlJblp6emdTNG1tN1EtMnFpUTNPQUFFUUNvbTYxMzREeUdqRXV5NWZ2U2JnOElUd0RPUmhRdw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 20 Dec 2026 15:17:00 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
