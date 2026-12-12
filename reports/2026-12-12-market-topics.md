# 每日股市熱門話題分析 - 2026-12-12

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **綜合市場情緒**｜負向｜熱度 45｜市場確認 94.61｜同向 2/2
2. **AI 伺服器與資料中心**｜負向｜熱度 17｜市場確認 91.25｜同向 7/8
3. **新興題材：MoneyDJ**｜負向｜熱度 9｜市場確認 86.89｜同向 1/1
4. **記憶體與 HBM 供應鏈**｜中性｜熱度 8｜市場確認 N/A｜同向 0/0
5. **半導體與晶片供應鏈**｜負向｜熱度 6｜市場確認 91.25｜同向 7/8

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：0.03（樣本 20）
- 5日相關係數：0.27（樣本 16）
- 同向比例：17/20

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 綜合市場情緒 | 94.61 | 2/2 | 0 | +8.21% | +17.20% |
| AI 伺服器與資料中心 | 91.25 | 7/8 | 1 | +14.41% | +7.37% |
| 新興題材：MoneyDJ | 86.89 | 1/1 | 0 | +5.63% | +11.06% |
| 記憶體與 HBM 供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | 91.25 | 7/8 | 1 | +14.64% | +10.68% |
| 新興題材：關注台積電明年法說 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：NasdaqGS | N/A | 0/0 | 0 | N/A | N/A |
| 利率與成長股估值 | 0.00 | 0/1 | 1 | -21.07% | N/A |

### 方法調整建議

- 相關性偏弱；應提高同向價格確認權重，降低泛 AI、泛半導體等寬標籤推估權重。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
| 2026-11-28 | 0.24 | -0.67 | +15.38% | 13 |
| 2026-11-29 | 0.39 | -0.58 | +16.67% | 12 |
| 2026-11-30 | N/A | N/A | +100.00% | 1 |
| 2026-12-01 | 0.03 | 0.45 | +66.67% | 12 |
| 2026-12-03 | 0.22 | -0.25 | +60.00% | 15 |
| 2026-12-04 | -0.12 | 0.30 | +50.00% | 10 |
| 2026-12-05 | -0.05 | 0.02 | +33.33% | 24 |
| 2026-12-06 | 0.06 | -0.39 | +37.04% | 27 |
| 2026-12-07 | N/A | N/A | 0.00% | 1 |
| 2026-12-08 | -0.19 | -0.35 | +66.67% | 9 |
| 2026-12-09 | -0.62 | -0.12 | +5.56% | 18 |
| 2026-12-10 | -0.33 | -0.01 | +16.00% | 25 |
| 2026-12-11 | -0.22 | 0.02 | +100.00% | 18 |
| 2026-12-12 | 0.03 | 0.27 | +85.00% | 20 |

## 歷史回測摘要

- 回測日期：2026-12-12
- 近5日 3日相關：0.23
- 近5日 5日相關：-0.06
- 同向比例：+67.86%
- 權重狀態：已調整

- 方向準確度：+67.86%
- 信心排序準確度：0.23
- 診斷：正相關

調整原因：近 5 日信心分數與後續報酬呈正相關，提高市場確認、歷史題材與直接提及權重。；關鍵詞×公司後續樣本有效 0 筆，未達 30 筆，不調整樣本權重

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

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：台股重挫原因找到了？分析師：台積電創辦人張忠謀喊台灣缺電很關鍵 - 經濟日報；台股狂瀉2,065點 「黃仁勳復職行情」全吐光 - 經濟日報；藍稱台股降溫應避免稅收短徵　綠批財政紀律雙標 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | -0.51 | -5.63% | -11.06% | 2,010.00 | 2,480.00 | -18.95% | 同向 | 98.27 | 20.46 | 561.91B TWD / 63.53% | 2026-12-01 |
| 3037 欣興 | 新聞直接提及 | -0.43 | -10.78% | -23.35% | 604.00 | 1,175.00 | -48.60% | 同向 | 20.41 | 31.26 | 19.75B TWD / 71.14% | 2026-12-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 2 篇新聞命中。 方向判斷命中詞：重挫。
- 3037：新聞直接提及「欣興」，共 1 篇新聞命中。

### 主要來源

- [台股重挫原因找到了？分析師：台積電創辦人張忠謀喊台灣缺電很關鍵 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1FOGtKUTBSdlZFSUVVb2JBWjM1RjZLRE1sM1dkbkxGQmdOWjNrRXl6RUI2Q1QwZnl2dTEyVF93STNrYnNwdU56RVdfVVhCUFZTNS1XX21ZaERhd9IBX0FVX3lxTE42c2twaHY5dlhyc3RFVHRib3BhanNiak9aQ3gxLVR2blBMaW82X3FGdDJhak8zS0xnQVgyWjloMGh5MmJPMklQd1RRWjVqZU5LMXplSnJyeFMyY0NCa3pJ?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 11 Dec 2026 04:04:15 GMT
- [台股狂瀉2,065點 「黃仁勳復職行情」全吐光 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE05NHktR3hkdkZ3SkppcWUtRlRzUWhlbzdPQ1A2QXJsN2E4SUxYRlJyaWpFNnRQZm5xbU90QjZsWEdGeGhtUXZXenViR1p3ZEY4UUZmcTNGSWcyQdIBX0FVX3lxTE9nNklqdEtsbS0zbEM4RUJNZnc4WGFLVTF4Y1VxcEJiREpqYUUxWGFEMFJaTWJ6dVY2eW13cmtjMEtwa0NkOVNnTWI4OGR1dkdnV3p5ei1zS215a25wRUVZ?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 11 Dec 2026 18:55:54 GMT
- [藍稱台股降溫應避免稅收短徵　綠批財政紀律雙標 - 經濟日報](https://news.google.com/rss/articles/CBMid0FVX3lxTE0wRk5EUW0xTWgwZUFGdEhNZkdnblNDNnFJTVpaUWlmMHRhQ2ZyaERjbHAtNTZuWWgzWW1Id1pDdHg5WlVJcy03WWxUNWUxVXZseXVOTFVfZlJrYzdkVjh6V2dmQUJJOHhXMXZjSXpVY3lENk9UX0RB0gFfQVVfeXFMUDF1SmJuMGQyNzJNT0dTNEtPdWxWYWxIaTdCVjhCUm92RzJrTkJVdkttNm9XaVQ1SFlqalhCSVJ2THh6QkRkMms4MlN6bk9IX2tGa29mWmRoazBaRlFFM3c?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 12 Dec 2026 07:45:43 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：本周台股重挫10.1% 周線紅翻黑 法人：AI 融資疑慮增溫 台股回探支撐 - 經濟日報；Nvidia Isn’t the Only AI Chip Stock That Could Make Investors Rich - 24/7 Wall St.；AMD Falls 4% Despite Broadcom Gaining 4% After an Upbeat Earnings Report, as AI Chip Stocks Go Their Separate Ways - The Globe and Mail

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | -0.56 | -37.68% | -42.24% | 127.53 | 228.38 | -44.16% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | -0.54 | -10.72% | N/A | 420.28 | 516.10 | -18.57% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 新聞直接提及 | -0.26 | +7.58% | -5.28% | 350.80 | 446.77 | -21.48% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 產業/供應鏈推估 | -0.08 | -38.95% | +19.82% | 54.65 | 114.68 | -52.35% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | -0.06 | -5.63% | -11.06% | 2,010.00 | 2,480.00 | -18.95% | 同向 | 98.27 | 20.46 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | -0.04 | -13.28% | +12.01% | 439.91 | 507.29 | -13.28% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | -0.04 | -8.92% | -15.37% | 490.00 | 703.00 | -30.30% | 同向 | 17.55 | 28.13 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | -0.04 | -7.68% | -9.48% | 3,485.00 | 4,920.00 | -29.17% | 同向 | 62.35 | 56.06 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。 方向判斷命中詞：falls, 重挫, upbeat。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。 同時符合主題標籤：AI, GPU, datacenter, AI server。 方向判斷命中詞：falls, 重挫, upbeat。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AVGO：新聞直接提及「Broadcom」，共 1 篇新聞命中。 同時符合主題標籤：AI, datacenter。 方向判斷命中詞：falls, 重挫, upbeat。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [本周台股重挫10.1% 周線紅翻黑 法人：AI 融資疑慮增溫 台股回探支撐 - 經濟日報](https://news.google.com/rss/articles/CBMid0FVX3lxTE9nYXNFc0tNbVdvWFR0YWJmYlNvTTU3a0FZc3hvbHFDeXZMR0ZfbmVXZm1TRVBEcW5aUzUtc3NzalNmQ2xxSjlQNmh0MFktaXZ4cGJvSmw1V25PaEdqNkxha1phcGl2Z24wQVV6YndQLTBLLWxOMVdr0gFfQVVfeXFMTk5qODJ1SDlEQXdLQ3NJRWwybElkcjJVYTU4YzBWWkdJNkR5V201Nk5FLVpGNmtNM2lyQ296YU92bjNTMlJoNEVFbGVwdzFXVWFyeEY1cXZqX3dwQ0M2NXc?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 12 Dec 2026 06:43:23 GMT
- [Nvidia Isn’t the Only AI Chip Stock That Could Make Investors Rich - 24/7 Wall St.](https://news.google.com/rss/articles/CBMisAFBVV95cUxOSm10bEhiZ3ZHb1o1WVo3bGRWNFdYWXFiaHRPZkI0czBLSnhlcXc1ZmZKN0ZvQTJzTGpNellTaWE4dDJpVHZVWkQxVHk4MTBtS05hOWNjREVWNUhlQlMwLTFkb1FFMXdodE0wQk1wMnNsQ21oZGMzUVdYdFRoX0RlS3l0T18tdmNuR0xDNUtJbkVtOG0waEN4YXY0Q2FWblplSkIyZUlfRHBlNW1DeTQwUw?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 11 Dec 2026 17:17:00 GMT
- [AMD Falls 4% Despite Broadcom Gaining 4% After an Upbeat Earnings Report, as AI Chip Stocks Go Their Separate Ways - The Globe and Mail](https://news.google.com/rss/articles/CBMiogJBVV95cUxPU2dxYUFKbGxHdllKMFd0THdPUTd1UzFHTy1HR1h3cjVrSzZOSkhTYlNXazRPZ2NEV1JpU1hva2EyemE5LUF4NWh0bXBNTy14U0pmREpWM1ByUmppX0lZcFhwUEdCOUJZa3lCVERhOFN0ZGNlcmJ4VGpXRDNxaS1vUWRWV2JjRWd6YXpFR0hEMjhlcDhxaXgwRGNGa0xxUkwyMEN6NHpoSXpUMjNJTERZdk91RHViYnQ0SjVRb1ZsalozY19JVUphSHI0YXd3bWFqaTh3NmJzZFFvcElISElNT0FGOVhfT09CVEJpbkxYUjFEQ1pJcHBlVGwzQkhmR0d1eXhZZWdOY3EtQUlsQm16UjhLTE5zN21aSUlsQXZhVE0ydw?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 10 Dec 2026 17:37:00 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：台股「單週血洗逾4千點」有望回溫？專家：關注台積電明年法說- 新聞 - MoneyDJ；《台股盤後》重摔2065點、失守37K；本週下跌一成- 新聞 - MoneyDJ；個股動態報導內容-9298B4F2-8A0E-4CB0-9EAD-604C4CE86F46 - MoneyDJ

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | -0.43 | -5.63% | -11.06% | 2,010.00 | 2,480.00 | -18.95% | 同向 | 98.27 | 20.46 | 561.91B TWD / 63.53% | 2026-12-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。

### 主要來源

- [台股「單週血洗逾4千點」有望回溫？專家：關注台積電明年法說- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxNbnQ1a29FandLZ09vVWNQNF9zaXUydDY5QWpTb2JJMVROMUhtaWc2SmlDelU0UGp3MEF5dWYwbTNDaEl0VHhTaHk5R0lPMEV1SFpfWVBDNDlTRlpfNmtnWlVtQjFDalRSWXFubDUzSmdvUm1yb3FNS0VpZTFLSzJjdDFMV0xVRXByeXFKSGg1Skk3QQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 12 Dec 2026 04:36:00 GMT
- [《台股盤後》重摔2065點、失守37K；本週下跌一成- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPT24tTkJvWlNOc2dTTEN2eC15Slo5azdHLXRoVkxlMzJtTlYzZEQyaEpaRFNoX2tCSlJmVXRKX2Z2REM3Zm5lcnFMOFRGVVl0ekI3QUpNZ1JKdTdhWVlucmp6NlVWUzNuS1NaUmVtWFo3WlRRRjRfNlN4Q2ppVG9WMmJ5RGV5ajQ5M1h0azRsZGNZZw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 11 Dec 2026 08:05:00 GMT
- [個股動態報導內容-9298B4F2-8A0E-4CB0-9EAD-604C4CE86F46 - MoneyDJ](https://news.google.com/rss/articles/CBMikwFBVV95cUxPMHJBTnFhc1JDbkdJM3lSR0hkRjlJeWVOb3RDWFN0N1l6SGxwcEdIZkVlOGI5aXIzbHVNUDY2dk9xSjB0OFpmRVYxejBscy1NWllvRWRFeDhqRjc3QjNLNlc1UGJoZU5tMFV3cTVLQUh4WGFtNVRTSU0zcTZyeTZodEZ1bDJ0QUdwT3NxVGgxeXNoT1E?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 11 Dec 2026 23:03:49 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：Which Name Among Four Chip Stocks Gives the Best Earnings Clarity After the Slump: Micron (NASDAQ:MU), Intel (NASDAQ:INTC), AMD (NASDAQ:AMD) or Taiwan Semiconductor (NYSE:TSM)? - Kalkine；Prediction: These Will Be Micron's and Sandisk's Stock Prices by the End of 2027 (Hint: Only 1 Is a Buy) - Yahoo Finance；Prediction: These Will Be Micron's and Sandisk's Stock Prices by the End of 2027 (Hint: Only 1 Is a Buy) - The Motley Fool

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -21.07% | N/A | 756.75 | 971.00 | -22.06% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | 0.00 | -4.48% | -16.46% | 85.59 | 291.88 | -70.68% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | 0.00 | -5.63% | -11.06% | 2,010.00 | 2,480.00 | -18.95% | 不適用 | 98.27 | 20.46 | 561.91B TWD / 63.53% | 2026-12-01 |
| AMD 超微 | 新聞直接提及 | 0.00 | -10.72% | N/A | 420.28 | 516.10 | -18.57% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -38.95% | +19.82% | 54.65 | 114.68 | -52.35% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -37.68% | -42.24% | 127.53 | 228.38 | -44.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「MU、Micron、美光」，共 6 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk」，共 3 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- 2330：新聞直接提及「Taiwan Semiconductor、台積電」，共 2 篇新聞命中。

### 主要來源

- [Which Name Among Four Chip Stocks Gives the Best Earnings Clarity After the Slump: Micron (NASDAQ:MU), Intel (NASDAQ:INTC), AMD (NASDAQ:AMD) or Taiwan Semiconductor (NYSE:TSM)? - Kalkine](https://news.google.com/rss/articles/CBMipgJBVV95cUxQVGMwOE5kREh0X1V3aGxkVUhYajRYTjA3S2tGWGotZnphMEMwbzRjOXBrY1M5TUozZS1BYlRTV3ZrSkVBVmJ3azVaSnl2RGthbDZzNWcyZ2g2elMxcnJDLXFlX0RXQ3hEMEFyaS04MVZmUjRSWmJfNERwLUt6V2dUVlAtWW9vQ0xJSHNjbFdvSHY3eG16RHoxdUZYU0pxcXRDdVJXNlAwX0txcWZFcEtKQ1h0Y3B4X1MxSEdnMTBMM09IakFlZ1lHOWhEU1ZHdXg5c0pvYzFTUEY1Z2gtYWJqckE2R0VaS1RjX3l1cVZoZUZyX1l6QVl6NDFfWFZ0aS00OVo2TE9URE94ZmpCQTVRZmdKbzkwNk03VC1UYkt1XzlWWDZaMWc?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 11 Dec 2026 17:36:00 GMT
- [Prediction: These Will Be Micron's and Sandisk's Stock Prices by the End of 2027 (Hint: Only 1 Is a Buy) - Yahoo Finance](https://news.google.com/rss/articles/CBMiqAFBVV95cUxQekpyTFdZTUpfRnJOTk1ITFJNSExPNWVxcVBrdTRtNjBib3dFbUNJTGpEYVRxVXNENTlFWlFxalBXWDBCV04ySG56dnkwektWZTY3ZlQ2dWtuVWNLNEdkNXJQTWVNcmlWdVFnRFdSVm8xTWdad01nb3RVZ0k3dm1fUFE5R2lfZFFob2VCQWgzSHVPMkcxNFlTdVFmRWVaVFdMaXVDSGc4azg?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 10 Dec 2026 15:05:02 GMT
- [Prediction: These Will Be Micron's and Sandisk's Stock Prices by the End of 2027 (Hint: Only 1 Is a Buy) - The Motley Fool](https://news.google.com/rss/articles/CBMi2AFBVV95cUxNWEViLVRXUWZVZUNfN0F0RVpzbHFTMGRIakI5TmlCTDNKQ1JPLUxaaFFYcmJPOVJMWDBKSUM0SHVkWVkyTFQ4ZFkxaGRPS1NUNXprZDlsVl9qSFQxeExxeWpKdlRneFZsbktEbFZWT2RYTml3dWhBVExkTW9TeXVyaUU1T2JVQXYxdWJGNmgwR1p6U1Jua1lRaXJxS0VHX1o1TVdwRzZRSl9LTWZTd1QwU2R2T0xDRG40aUtEaWQxQ21WZlYzeHdpWGItYmV6cG0wdm9jaE9CRzI?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 10 Dec 2026 14:45:02 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：Nvidia Isn’t the Only AI Chip Stock That Could Make Investors Rich - 24/7 Wall St.；AMD Falls 4% Despite Broadcom Gaining 4% After an Upbeat Earnings Report, as AI Chip Stocks Go Their Separate Ways - The Globe and Mail；Intel falls 7% as broader market and chip peers decline (INTC:NASDAQ) - Seeking Alpha

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | -0.55 | -38.95% | +19.82% | 54.65 | 114.68 | -52.35% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 新聞直接提及 | -0.50 | -37.68% | -42.24% | 127.53 | 228.38 | -44.16% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | -0.50 | -10.72% | N/A | 420.28 | 516.10 | -18.57% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 新聞直接提及 | -0.25 | +7.58% | -5.28% | 350.80 | 446.77 | -21.48% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | -0.05 | -5.63% | -11.06% | 2,010.00 | 2,480.00 | -18.95% | 同向 | 98.27 | 20.46 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | -0.05 | -6.19% | -8.85% | 83.40 | 164.50 | -49.30% | 同向 | 6.80 | 12.32 | 24.95B TWD / 17.50% | 2026-12-01 |
| MU 美光 | 產業/供應鏈推估 | -0.04 | -21.07% | N/A | 756.75 | 971.00 | -22.06% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | -0.04 | -4.48% | -16.46% | 85.59 | 291.88 | -70.68% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。 方向判斷命中詞：decline, falls, upbeat。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip。 方向判斷命中詞：decline, falls, upbeat。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip。 方向判斷命中詞：decline, falls, upbeat。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Nvidia Isn’t the Only AI Chip Stock That Could Make Investors Rich - 24/7 Wall St.](https://news.google.com/rss/articles/CBMisAFBVV95cUxOSm10bEhiZ3ZHb1o1WVo3bGRWNFdYWXFiaHRPZkI0czBLSnhlcXc1ZmZKN0ZvQTJzTGpNellTaWE4dDJpVHZVWkQxVHk4MTBtS05hOWNjREVWNUhlQlMwLTFkb1FFMXdodE0wQk1wMnNsQ21oZGMzUVdYdFRoX0RlS3l0T18tdmNuR0xDNUtJbkVtOG0waEN4YXY0Q2FWblplSkIyZUlfRHBlNW1DeTQwUw?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 11 Dec 2026 17:17:00 GMT
- [AMD Falls 4% Despite Broadcom Gaining 4% After an Upbeat Earnings Report, as AI Chip Stocks Go Their Separate Ways - The Globe and Mail](https://news.google.com/rss/articles/CBMiogJBVV95cUxPU2dxYUFKbGxHdllKMFd0THdPUTd1UzFHTy1HR1h3cjVrSzZOSkhTYlNXazRPZ2NEV1JpU1hva2EyemE5LUF4NWh0bXBNTy14U0pmREpWM1ByUmppX0lZcFhwUEdCOUJZa3lCVERhOFN0ZGNlcmJ4VGpXRDNxaS1vUWRWV2JjRWd6YXpFR0hEMjhlcDhxaXgwRGNGa0xxUkwyMEN6NHpoSXpUMjNJTERZdk91RHViYnQ0SjVRb1ZsalozY19JVUphSHI0YXd3bWFqaTh3NmJzZFFvcElISElNT0FGOVhfT09CVEJpbkxYUjFEQ1pJcHBlVGwzQkhmR0d1eXhZZWdOY3EtQUlsQm16UjhLTE5zN21aSUlsQXZhVE0ydw?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 10 Dec 2026 17:37:00 GMT
- [Intel falls 7% as broader market and chip peers decline (INTC:NASDAQ) - Seeking Alpha](https://news.google.com/rss/articles/CBMilwFBVV95cUxPeHNYZ2g4UzJWYzhTWm9BTXNHS3hzd25VUnRNVG9nZHdGLUM0b0tvZ1RPa3hRV05QcGFEYVdwaDQxdmd1RWdrdF9CWnFiN0FBSk1xaHozOFdtTVlKWlpXRjRpaENEb0dPLUlRTXd1VFZHUlJTVTVjUnlFT2M1SEwwR1dYUlpCS2dfNHluX1EwVHFpTHZPR19F?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 10 Dec 2026 21:36:31 GMT

## 新興題材：關注台積電明年法說

摘要：新興題材：關注台積電明年法說 相關新聞集中在：台股「單週血洗逾4千點」有望回溫？專家：關注台積電明年法說- 新聞 - MoneyDJ

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | 0.00 | -5.63% | -11.06% | 2,010.00 | 2,480.00 | -18.95% | 不適用 | 98.27 | 20.46 | 561.91B TWD / 63.53% | 2026-12-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。

### 主要來源

- [台股「單週血洗逾4千點」有望回溫？專家：關注台積電明年法說- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxNbnQ1a29FandLZ09vVWNQNF9zaXUydDY5QWpTb2JJMVROMUhtaWc2SmlDelU0UGp3MEF5dWYwbTNDaEl0VHhTaHk5R0lPMEV1SFpfWVBDNDlTRlpfNmtnWlVtQjFDalRSWXFubDUzSmdvUm1yb3FNS0VpZTFLSzJjdDFMV0xVRXByeXFKSGg1Skk3QQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 12 Dec 2026 04:36:00 GMT

## 新興題材：NasdaqGS

摘要：新興題材：NasdaqGS 相關新聞集中在：Intel (NasdaqGS:INTC) Stock Forecast & Analyst Predictions - Simply Wall St

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -38.95% | +19.82% | 54.65 | 114.68 | -52.35% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel (NasdaqGS:INTC) Stock Forecast & Analyst Predictions - Simply Wall St](https://news.google.com/rss/articles/CBMie0FVX3lxTE14QVFvY1FmZHNwWFdIbW81cVEzTXpNUUppTk1peWdTQUFsR2hGRElQQ0VmVlJSbzhDRXpSdzlocDZTMDJGaVFmaFJwQi1FdWc5c3Vfd18wM3lTS1lSSFIyTEFKdGFyOEJZY21jTkVkYndraHVISU8yTElFTQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 10 Dec 2026 08:00:00 GMT

## 利率與成長股估值

摘要：利率與成長股估值 相關新聞集中在：More inflation data, AI earnings next week as hopes of a year-end rally dim - CNBC；美股隨油價大跌減輕通膨疑慮而止跌 下周輪由甲骨文、美光解答 AI 疑慮 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | +0.21 | -21.07% | N/A | 756.75 | 971.00 | -22.06% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| MSFT 微軟 | 產業/供應鏈推估 | 0.00 | -13.28% | +12.01% | 439.91 | 507.29 | -13.28% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「美光」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- MSFT：產業/供應鏈推估：公司標籤符合「利率與成長股估值」關鍵字 rate cut；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [More inflation data, AI earnings next week as hopes of a year-end rally dim - CNBC](https://news.google.com/rss/articles/CBMikAFBVV95cUxNMndtcmU4RlJWVXZMQXVyV1ZTLWtoZGVGUjhQTmFHVlpaNXloMng5NjRPd25jei1WVWJRRUpJNE5abmY5ZXB4MWxLczBCQmdxWVhoWDBRZGdhQkNvMEo1WDhDMFppS2YtMEpVNzZnYTZUX3BEWmVXYTdTRWNjMjR1NVVkY1U0dTBPbXpNVkEwZWg?oc=5) - https://news.google.com/rss/search?q=site%3Acnbc.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 11 Dec 2026 19:57:26 GMT
- [美股隨油價大跌減輕通膨疑慮而止跌 下周輪由甲骨文、美光解答 AI 疑慮 - 經濟日報](https://news.google.com/rss/articles/CBMiXEFVX3lxTE1pdUNiVUtETThka3U0YnpoYThKNk5xdnBXX040Ukt4TVVBZDJvQlVMakZiRDRJZ2phLXB4cTBYSldibXF5WlNCdUxfczdyV0N4T2VsUWFNMi1jaGJr0gFiQVVfeXFMTksxVHY2VkxyQTJoYVRmNTJWeVBxTWNKSVZCVnd3YTYybWViV2J2SEF4T2FkYUkzazVGT2lLN0JyZVg1Sm5xaExWd1FqTUxNb3dhMkhFaHpaNWozTU12eENhVnc?oc=5) - Google News source discovery | 經濟日報 money Sat, 12 Dec 2026 05:21:28 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
