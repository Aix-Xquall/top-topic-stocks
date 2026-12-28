# 每日股市熱門話題分析 - 2026-12-28

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **記憶體與 HBM 供應鏈**｜負向｜熱度 3｜市場確認 84.34｜同向 1/1
2. **新興題材：SemiAnalysis**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
3. **新興題材：DeepSeek**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
4. **新興題材：TradingKey**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
5. **AI 伺服器與資料中心**｜中性｜熱度 9｜市場確認 N/A｜同向 0/0

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.13（樣本 9）
- 5日相關係數：0.19（樣本 7）
- 同向比例：3/9

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 記憶體與 HBM 供應鏈 | 84.34 | 1/1 | 0 | +4.78% | +9.41% |
| 新興題材：SemiAnalysis | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：DeepSeek | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：TradingKey | N/A | 0/0 | 0 | N/A | N/A |
| AI 伺服器與資料中心 | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | 0.00 | 2/8 | 6 | -9.82% | -2.57% |
| 綜合市場情緒 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：供應恢復速度超越需求 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 有效樣本少於 10，先累積多日資料；目前不做大幅調參。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-15 | -0.07 | 0.07 | +25.00% | 20 |
| 2026-12-16 | 0.31 | 0.06 | +46.15% | 13 |
| 2026-12-17 | -0.18 | 0.31 | +28.57% | 21 |
| 2026-12-18 | -0.40 | -0.02 | +59.09% | 22 |
| 2026-12-19 | -0.11 | 0.09 | +50.00% | 20 |
| 2026-12-20 | -0.13 | 0.19 | +50.00% | 16 |
| 2026-12-21 | N/A | N/A | +100.00% | 1 |
| 2026-12-22 | -0.26 | -0.09 | +40.00% | 10 |
| 2026-12-23 | -0.05 | -0.26 | +29.17% | 24 |
| 2026-12-24 | -0.01 | -0.25 | +42.11% | 19 |
| 2026-12-25 | -0.32 | -0.47 | +16.67% | 12 |
| 2026-12-26 | 0.16 | 0.19 | +80.00% | 10 |
| 2026-12-27 | -0.14 | 0.36 | +33.33% | 18 |
| 2026-12-28 | -0.13 | 0.19 | +33.33% | 9 |

## 歷史回測摘要

- 回測日期：2026-12-28
- 近5日 3日相關：-0.37
- 近5日 5日相關：-0.12
- 同向比例：+23.53%
- 權重狀態：未調整

- 方向準確度：+23.53%
- 信心排序準確度：-0.37
- 診斷：方向與信心皆需修正

調整原因：近 5 日方向與信心排序皆偏弱，降低方向詞與供應鏈推估權重，並加重背離扣分。；關鍵詞×公司後續樣本有效 3 筆，未達 30 筆，不調整樣本權重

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

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：SanDisk Was 2026's Best-Performing Storage Stock, Can It Continue to Lead in 2027? - TradingKey；SK Hynix starts HBM4E chip production as Samsung rivalry intensifies - Reuters；2027大預測》半導體2大警鈴響了！產業瘋狂洗牌 記憶體恐慘崩 - Yahoo股市

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| SNDK SanDisk | 新聞直接提及 | -0.48 | -4.78% | -9.41% | 87.46 | 291.88 | -70.04% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | 0.00 | -20.71% | N/A | 760.19 | 971.00 | -21.71% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -30.69% | -35.76% | 141.83 | 228.38 | -37.90% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- SNDK：新聞直接提及「SanDisk」，共 1 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- MU：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 AI memory, memory, HBM, HBM4；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 HBM；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [SanDisk Was 2026's Best-Performing Storage Stock, Can It Continue to Lead in 2027? - TradingKey](https://news.google.com/rss/articles/CBMixgFBVV95cUxNMVlGQlN1eTdTYm1pRWV3elRzSHYxVFFETUxkOE5ZVjIydW5FaGxYNy0tUTVleUxINlBpR2owLU00dzRQNXVzdXJ5bHZ2NmRIdDJua0R5X2VVS0lLVkRXNXNwOF9qWFp2NV9LZGlId1d1VG5FVVdaa1ZBcFpaZy1WSmppWDNsei1IRkRxTnRUbmxnNl9qb0FUeUl5MUZ5aVBoaUQ3eVR0Skh6NWlyZWlZemM1bTc2X2lWTlVxck1STWp1ZDlkZ3c?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 27 Dec 2026 09:10:48 GMT
- [SK Hynix starts HBM4E chip production as Samsung rivalry intensifies - Reuters](https://news.google.com/rss/articles/CBMivAFBVV95cUxNcDRnUXBKWExrdS1JUGRaTGJrclQyakFiUHFvTVFQYk9XT3Ntd1Q1OGlIR19UcG9xR3B4cHFnMTlhMEdoVGIwdDUyUzcybnVyNG4xT0JKbFdXek5xTkluTVJqeEJuVXRMYXRLYTlzd0NGZkp6bkhZaXBCdGhSN05VamdsWFdyNXNtVTVrUlRMaXdheG1xbHRTVnFyUkM1cDc2TzVidVctN0Q5TWdObDNpS2N2LUhNX3BpOWxDQw?oc=5) - https://news.google.com/rss/search?q=site%3Areuters.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 28 Dec 2026 00:34:46 GMT
- [2027大預測》半導體2大警鈴響了！產業瘋狂洗牌 記憶體恐慘崩 - Yahoo股市](https://news.google.com/rss/articles/CBMihwNBVV95cUxPdFZOdTJqSUhzbkw3bVR5VjlmejYzYW4wcndJdk5qbXR5RDFmSmg2NlhGWG1VSEpOYW95VDZqcHRSNVdJdF9PX0FKZ3hwck9tVmVNT1Q0MkloamFhR3MtUll5bkNHb0puSFVCZ0JhZ2NFU3dpR24xVGpzbFI4bmlCYW1PcDZMeThRbnVqaUs2TkV3WDJTb0Y3VXN6WUxYbWJvRE9GLVd0bHh2Z1ZjZWtRbFlYMnBUVFJ6R3JqclowMU9GX3J1Rmoyc0Qtdm41cWszcV9fTkg5ZHJpOEE0Z2NwaVVzd2VzeGxtT0dQS2hsRnFzQXRMQ0swcFY5djZJYkwzS0pOcnIydldzSy1fTnRwV0RxZ2hXX1U4Q19LYVpLSy1JU0JkVVo1Z0NQcDUyMVJXY3RObDVRa2hLTERHZWEtMnFwcGkwRlFMWmdPTVpDVnc1OTZ3WEVXRENQdlRRV0dJaGd6ZXJXRTZINV9FNF85bDJLWFF4dU1tR2t6RTZDRHFKRzJ0WHRJ?oc=5) - Google News source discovery | Yahoo 奇摩股市 Sat, 26 Dec 2026 22:05:30 GMT

## 新興題材：SemiAnalysis

摘要：新興題材：SemiAnalysis 相關新聞集中在：AI Coding Agents Spend “Very Different Machine Time” on Intel and AMD Chips, per SemiAnalysis. That’s Bad News for Intel - Yahoo Finance

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| AMD 超微 | 新聞直接提及 | 0.00 | +2.21% | N/A | 481.10 | 516.10 | -6.78% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -36.24% | +25.13% | 57.07 | 114.68 | -50.24% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AI Coding Agents Spend “Very Different Machine Time” on Intel and AMD Chips, per SemiAnalysis. That’s Bad News for Intel - Yahoo Finance](https://news.google.com/rss/articles/CBMilwFBVV95cUxQcF9fdXNxem9TbzB3dVRMZFdQZGtOd3B1R0VhNGdsTXNxTTNZZW1LTk9iWFAwZmtMUnlyeTJoaER2alpWbDhWWVpFb2dnNXlvNEFEUEEzeFRjSmJ0Z3hGVl8tSWVoTVlIQzN6c0piTGw4Sm9TV0R2dEpDY3RRbjlTaGhnSk5iaHNWM1pDOWtDLUJoTjZyMGs0?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 27 Dec 2026 15:06:37 GMT

## 新興題材：DeepSeek

摘要：新興題材：DeepSeek 相關新聞集中在：DeepSeek 等中國 AI 加速轉向華為晶片，減輕輝達依賴 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -30.69% | -35.76% | 141.83 | 228.38 | -37.90% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [DeepSeek 等中國 AI 加速轉向華為晶片，減輕輝達依賴 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiowFBVV95cUxQVzZvUjNuZjNjUm5Db3J1dF9aNFJOM0JlTUEtOXA5SzVnQk5sVXFfcVlyTGxnMVNsWDVEMWpFN1lGZW8zUzlDcXFBVXVjNHp3a1RtTUY0TTNFSWZDUmpFM3NuaXpqbi1rRnJsbEY2dTh6Q3NuT0xReGFWUF9FYk1VdDJuSWNkX2ZWWFZreUdzWkwzNFl2V055V3B1a0luSzhLYnQ4?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 28 Dec 2026 01:28:58 GMT

## 新興題材：TradingKey

摘要：新興題材：TradingKey 相關新聞集中在：SanDisk Was 2026's Best-Performing Storage Stock, Can It Continue to Lead in 2027? - TradingKey

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| SNDK SanDisk | 新聞直接提及 | 0.00 | -4.78% | -9.41% | 87.46 | 291.88 | -70.04% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- SNDK：新聞直接提及「SanDisk」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。

### 主要來源

- [SanDisk Was 2026's Best-Performing Storage Stock, Can It Continue to Lead in 2027? - TradingKey](https://news.google.com/rss/articles/CBMixgFBVV95cUxNMVlGQlN1eTdTYm1pRWV3elRzSHYxVFFETUxkOE5ZVjIydW5FaGxYNy0tUTVleUxINlBpR2owLU00dzRQNXVzdXJ5bHZ2NmRIdDJua0R5X2VVS0lLVkRXNXNwOF9qWFp2NV9LZGlId1d1VG5FVVdaa1ZBcFpaZy1WSmppWDNsei1IRkRxTnRUbmxnNl9qb0FUeUl5MUZ5aVBoaUQ3eVR0Skh6NWlyZWlZemM1bTc2X2lWTlVxck1STWp1ZDlkZ3c?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 27 Dec 2026 09:10:48 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：Beyond Nvidia and Amazon: 3 AI Stocks I'd Love to Buy in 2027. - The Globe and Mail；Bernstein Sees Server CPUs Hitting $223 Billion by 2030, 3.5x 2026. That’s Great News for AMD and Arm - TIKR.com；AI 詐騙再進化！光靠強密碼不夠看，專家點名「簡訊驗證碼」成最大破口 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -30.69% | -35.76% | 141.83 | 228.38 | -37.90% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | 0.00 | +2.21% | N/A | 481.10 | 516.10 | -6.78% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 產業/供應鏈推估 | 0.00 | -36.24% | +25.13% | 57.07 | 114.68 | -50.24% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | -3.42% | +1.44% | 2,095.00 | 2,480.00 | -15.52% | 不適用 | 98.27 | 21.58 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | 0.00 | -8.02% | +18.81% | 466.63 | 507.29 | -8.02% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | +22.17% | +7.57% | 398.38 | 446.77 | -10.83% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | 0.00 | -7.30% | -4.87% | 486.50 | 703.00 | -30.80% | 不適用 | 17.55 | 29.16 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | 0.00 | -8.22% | -2.63% | 3,415.00 | 4,920.00 | -30.59% | 不適用 | 62.35 | 56.54 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。 同時符合主題標籤：AI, GPU, datacenter, AI server。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, CPU, server CPU, x86；其中 5 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Beyond Nvidia and Amazon: 3 AI Stocks I'd Love to Buy in 2027. - The Globe and Mail](https://news.google.com/rss/articles/CBMi3AFBVV95cUxQY18xd013QTZTcnhnZTc1MEFJM1VCaWZ3WGNsUUNsa2sxU1dieG1qVWNITzJSWmNFTkNpY2VuaVpackl3M2p3SGplYUhHWDNWeFppdGhiUWxCTllISllVTTNVUFlYMElGV2tGMUpoai1YckhfcHhVYzdWU0VZZ0U1YXNnRktJTXJJekdwNGNlODBJeEVLNnZxa3BwRzJjSXRFRjBYT1c5Q3EtOWVxQ3Y0UDN2U3JDcGVJT2NNdTBZUWNuTkRXWGRscjJEZ2ZNdllSSDBBcGtaTlVLYS16?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 27 Dec 2026 16:46:29 GMT
- [Bernstein Sees Server CPUs Hitting $223 Billion by 2030, 3.5x 2026. That’s Great News for AMD and Arm - TIKR.com](https://news.google.com/rss/articles/CBMiwAFBVV95cUxPb3dvWjMzeE1CaUFycGN2VGlWOWRNdG9Qd0x1UEtjaGhFU254QlRyamNjUnZuQmt6S0FJc2N0WFdLV3RSd1BjclJkYkVFbjBLM2ZmTHQ2M3hFYWc0UUdiUVNHdk1tQmhpUlZCaTVYdklOOEhDTDdvbU10TS1Vd0s2OTBYMlR2OW1WTVRFYkRsbFZVOFhjSW9rY2FmclFxbC1EUkU2NldfRlhtRFI1ZGRla0F0S2NLSjNkNUw1Wmd6TWQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 27 Dec 2026 22:18:45 GMT
- [AI 詐騙再進化！光靠強密碼不夠看，專家點名「簡訊驗證碼」成最大破口 - TechNews 科技新報](https://news.google.com/rss/articles/CBMicEFVX3lxTE9SVG45bTQ2WkU0YjRpRl9JeUNpYWt0X3B1RFRFS0htdThJbG5EaE9Tb1V1bzdFdUo2aW4wWm9ZVm5GakxWXzctTko5bm04SUk2QTFVS1VCSkJWWXJ3cndwdDlvZkJNNUxoV1A4bjhSc0g?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 28 Dec 2026 00:32:42 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：捷克學者：半導體為台捷關係支柱看好技術人才合作| 國際 - 中央社 CNA；2026台股ETF績效排行榜 半導體主題型包辦前5名 - 中央社 CNA；Trump won't sign China AI chip bill but will let it become law - Reuters

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 產業/供應鏈推估 | +0.04 | -36.24% | +25.13% | 57.07 | 114.68 | -50.24% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | +0.03 | -3.42% | +1.44% | 2,095.00 | 2,480.00 | -15.52% | 背離 | 98.27 | 21.58 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | +0.03 | -7.11% | -4.41% | 79.80 | 164.50 | -51.49% | 背離 | 6.80 | 12.16 | 24.95B TWD / 17.50% | 2026-12-01 |
| NVDA 輝達 | 產業/供應鏈推估 | +0.02 | -30.69% | -35.76% | 141.83 | 228.38 | -37.90% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | +0.04 | +2.21% | N/A | 481.10 | 516.10 | -6.78% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | +0.02 | -20.71% | N/A | 760.19 | 971.00 | -21.71% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | +0.02 | -4.78% | -9.41% | 87.46 | 291.88 | -70.04% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | +0.04 | +22.17% | +7.57% | 398.38 | 446.77 | -10.83% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 CPU, server CPU, x86, foundry；其中 3 篇新聞出現相關標籤。 方向判斷命中詞：rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, chip, foundry；其中 3 篇新聞出現相關標籤。 方向判斷命中詞：rally。
- 2303：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, foundry, chip；其中 3 篇新聞出現相關標籤。 方向判斷命中詞：rally。

### 主要來源

- [捷克學者：半導體為台捷關係支柱看好技術人才合作| 國際 - 中央社 CNA](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5HZ0RtVVlGc18xZUlhZDFfejJ3ZnVIa1NPc0NDaHZYbkZYU2pwNGhoLVBwM0RUTHRtMjdMMUtEaWl0TjdnRDItVG51SWdQNjhmVkFPXzNtSDJmOEc3ZVZn?oc=5) - https://news.google.com/rss/search?q=site%3Acna.com.tw%20%E8%B2%A1%E7%B6%93%20OR%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 26 Dec 2026 12:13:00 GMT
- [2026台股ETF績效排行榜 半導體主題型包辦前5名 - 中央社 CNA](https://news.google.com/rss/articles/CBMiXkFVX3lxTFBfVTRoMjNvSEk3NERMWjVuS00zZy1ONFFBbXltQ1JhT0hwT3RUSnFsZVJhU0JjNWNFTXRUMkdvS1Jad3Y5eVRrWHJiSWg5bG1kUkJoZmc0UTkyLU1oQVE?oc=5) - https://news.google.com/rss/search?q=site%3Acna.com.tw%20%E8%B2%A1%E7%B6%93%20OR%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 26 Dec 2026 02:30:00 GMT
- [Trump won't sign China AI chip bill but will let it become law - Reuters](https://news.google.com/rss/articles/CBMivAFBVV95cUxNMlI1em1EMVhDMS1PYVhCSktsS0hUQUNaSHdIeUw5dTQyUTlHOF8tRlc3ZG1JRnFHNnBGallLSERvYnJNT1VHeWJNajBsUFhSaExGeXBYdGx0UnlIZE5fQVRRX0d1anBkbkVGdTZSbjhCejdIM2NUUjBlV3dhaDlPbGFydFRqUDd6cC1oWTl5RUQwSDd6eHNRZm9uVzNLM2VYOC1nTjlOV1lUaUpLMmh2RlJBa0tQUnZ2WXVEag?oc=5) - https://news.google.com/rss/search?q=site%3Areuters.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 28 Dec 2026 00:43:58 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：台股量能未放大、金融股領漲，反彈續航力仍待觀察 - 頭條新聞 - 新聞 - MoneyDJ理財網；法人盤勢分析內容-台股-MoneyDJ理財網 - MoneyDJ理財網；美股指數期貨最新報價 - MoneyDJ理財網

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [台股量能未放大、金融股領漲，反彈續航力仍待觀察 - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxQQjh1UkxMUFctTGMwVmNjYkF1UmU0WDJhTGtsVFh0SGdPTmhiTE1yZzlXaV9hLTUxVmgyTE16dkc2Y1l4c0p2azI1Z3pYYk9EWmpSbzhBdmhFREJ3RTV6T2ZGT2hJcmhOVjZ2eFhpNS1HUE5nTVN3c185bEV2STYtbHEwM29rcUpfWEsya3JwMTVtdw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 28 Dec 2026 00:25:00 GMT
- [法人盤勢分析內容-台股-MoneyDJ理財網 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMijgFBVV95cUxQQTUzdGVoZzdxRDdOczljUTdpLUlNWXhRTDR2MzdRdmtTM1R2bFk5eVk0QXkzZDZoenBSSW1rUmlrSlNUdDltTjVHVmhfMjMzVm9jallsM2tLdjRkQmRDODJQdXduNWJPWkxaS0l3UnIteWtTd2FZLTFsZnNiMHltU1R6WFdmdXBFTVhvbUJn?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 28 Dec 2026 01:18:49 GMT
- [美股指數期貨最新報價 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMiigFBVV95cUxNalBuc0JHTl90aWpNYk9UNUhVQ1VRQXpwOXJXOWFHbU1tdDZxUXg1dFBMa3NnbW5RWXhCS2RCbjlOaXpueGQtelF5NkFNMkRlSXU0ZXJpN1RUSmNIYjdxNHFRVG1Ec00xZ3VLU3BqUTBKbHczTGtrWGwzLXBrbWprcDFFMjNDR3NHY1E?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 28 Dec 2026 00:52:07 GMT

## 新興題材：供應恢復速度超越需求

摘要：新興題材：供應恢復速度超越需求 相關新聞集中在：供應恢復速度超越需求 油價面臨下跌壓力 - MoneyDJ理財網

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [供應恢復速度超越需求 油價面臨下跌壓力 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMiigFBVV95cUxOUWVXMjItV1BWTENta1BVanBOcktLRVpPQlY1Ui0wZkNoUEhjT3hJRFB5bk13Z1dqNlZlVGZlb2o2bklzRlNNdkdIdEVwWnB3dC16RWtlZDFiZ2tpMGdhQ3d0a19aeDNEUUhnNU43WlhGRVlzajN2SGd4OGV2MHluZ3NIQncwNEpFcVE?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 27 Dec 2026 23:13:01 GMT

## 資料缺口與需人工確認

- Google News 財經來源抓取失敗：site:money.udn.com 證券 OR 台股 OR 個股 OR 美股 OR 半導體 OR 財報，原因：HTTP Error 429: Too Many Requests
- RSS 抓取失敗：https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant，原因：HTTP Error 429: Too Many Requests
- RSS 抓取失敗：https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant，原因：HTTP Error 429: Too Many Requests
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
