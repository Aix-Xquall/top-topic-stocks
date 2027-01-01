# 每日股市熱門話題分析 - 2027-01-01

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **綜合市場情緒**｜正向｜熱度 59｜市場確認 0.00｜同向 0/2
2. **新興題材：TrendForce**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
3. **記憶體與 HBM 供應鏈**｜中性｜熱度 6｜市場確認 N/A｜同向 0/0
4. **半導體與晶片供應鏈**｜中性｜熱度 5｜市場確認 N/A｜同向 0/0
5. **散熱與液冷供應鏈**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：0.13（樣本 10）
- 5日相關係數：0.05（樣本 9）
- 同向比例：3/10

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 綜合市場情緒 | 0.00 | 0/2 | 1 | -16.71% | -18.32% |
| 新興題材：TrendForce | N/A | 0/0 | 0 | N/A | N/A |
| 記憶體與 HBM 供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：SemiAnalysis | N/A | 0/0 | 0 | N/A | N/A |
| AI 伺服器與資料中心 | 45.95 | 3/8 | 4 | +6.57% | -2.47% |
| 新興題材：矽光子再掀漲價 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價大致正相關；維持目前方法，優先擴充樣本與資料源。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-12-29 | 0.27 | 0.05 | +50.00% | 22 |
| 2026-12-30 | 0.56 | -0.27 | +45.00% | 20 |
| 2026-12-31 | 0.96 | -0.74 | +100.00% | 3 |
| 2027-01-01 | 0.13 | 0.05 | +30.00% | 10 |

## 歷史回測摘要

- 回測日期：2027-01-01
- 近5日 3日相關：0.21
- 近5日 5日相關：0.09
- 同向比例：+70.00%
- 權重狀態：未調整

- 方向準確度：+70.00%
- 信心排序準確度：0.21
- 診斷：正相關

調整原因：近 5 日有效樣本 10 筆，低於 15 筆門檻，暫不調整權重。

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

摘要：綜合市場情緒 相關新聞集中在：《台股盤後》收跌240點/失守39K；季K終止連六紅/全年漲34% - 頭條新聞 - 新聞 - MoneyDJ理財網；《台股盤後》收跌240點/失守39K；季K終止連六紅/全年漲34%-新聞內容-基金 - MoneyDJ理財網；國票證券：台股有望力拚四萬點收關 - 頭條新聞 - 新聞 - MoneyDJ理財網

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.21 | -34.10% | -38.92% | 134.85 | 228.38 | -40.95% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2317 鴻海 | 新聞直接提及 | +0.32 | +0.67% | +2.28% | 225.50 | 289.00 | -21.97% | 未明確 | 16.57 | 13.58 | 1260.80B TWD / 49.33% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2317：新聞直接提及「鴻海」，共 1 篇新聞命中。

### 主要來源

- [《台股盤後》收跌240點/失守39K；季K終止連六紅/全年漲34% - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxNVzlOMlFhbzk4dTBUVWRmc0xjUmwwLVVNQVdqcUJuOWxKTzlDRGpqTzFZbFNCTEc0UlNmQ2RWSkNEOFFpVHJTbHJBUXBvalRDWW5DQlBUeFRaWnBNc21ESXJxUmRpMkh0ZTFxSnB6bnJVVUZkeEw4VENLa0JZZ0pZSUc5WUpVLVFCMzdrUlc3V2FIdw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 31 Dec 2026 07:56:00 GMT
- [《台股盤後》收跌240點/失守39K；季K終止連六紅/全年漲34%-新聞內容-基金 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikAFBVV95cUxNTWstd2k5SmlhWFZYOEVJX01QbDduUUlDYlNrN0Q5RzhLR1lnTWl6c3FrSVAxQ20tbnc4Z1dRMThUZkZ2YWtDM3N3NW1ZVndrczJWakdtUl95NmJ5cnBCTy1SbXNkNmcxZmc4WjY2RmtEYTFDZkJ1aGFWSjFCNTczZHlLcmY0cDZxNzRLaHZGQWw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 31 Dec 2026 07:58:00 GMT
- [國票證券：台股有望力拚四萬點收關 - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxQb0FNeTAyaWNjdHgxTVVFMmMyYzRqRFVKeXh4M044VWVGSlQzdHV1UXlieU5iQ1lJOHNQVHduM3JOSnRYOGM4ZmxFc21MOHl0MUhFbWw4SDN0MzRvMnZwOUZ2d2wxdC13VkZpOURSUlRpai1zbXFlQnZJaHFxVTlFYWRvNEVndkllLXpjMVdOZDJxUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 31 Dec 2026 00:45:00 GMT

## 新興題材：TrendForce

摘要：新興題材：TrendForce 相關新聞集中在：Chamath Palihapitiya Says Micron CEO Sanjay Mehrotra Made Investors Almost $600 Billion. Shares Are Down 11% in a Week as TrendForce Warns of Weaker Gadget Demand - 24/7 Wall St.；MU, SKHY, SNDK In Focus As TrendForce Says Soaring Memory Costs Dent Gadget Sales — Flags January 2027 Demand Risks - TradingView

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -29.07% | +64.91% | 680.03 | 971.00 | -29.97% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | 0.00 | -2.18% | -0.91% | 85.55 | 291.88 | -70.69% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、MU」，共 2 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SNDK」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。

### 主要來源

- [Chamath Palihapitiya Says Micron CEO Sanjay Mehrotra Made Investors Almost $600 Billion. Shares Are Down 11% in a Week as TrendForce Warns of Weaker Gadget Demand - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi2gJBVV95cUxPc1kxTm1DWmlsOXRyS21La1Z3QnRKUDVEc0tXYWpkUFBqMHJ3U3FISHBlZVRqLTJLcDlLZXk4dTNKb0M4dnAyNmJnMFFOeXJ6SU5MRXBXMG1NOUVyZVBQc3BPb1EtbnBNOG9teVM5Zk16ZlJvc3BULWpjWmNtelNoaF94ZWlvOTUzb25qUF9hTUxkamM4bngxSTBfTEJ6ZXNtdklGRlZXSFZMTjBOQnFJT2ZMMGZhV0M3TEdsMEhFYmpITEhUbUx3czBocFJqeVgwdW15alVBUFM1dzMydEJRdmNDNGdhZnhDTDBHbExrdXJfMkUzODE5SnVfYTlobjQteDlVa3dSbUV1ZndCV0JRRDdsRGNkMG1oSFd1dEF6SmdDaGxjN05xb3d4XzVJbGNQc3FUWHlsMnRGUHpIWmdVWERRY1JtUVdQS0d4Q1RCdVdlbkZWRkN3ZWlB?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 31 Dec 2026 14:18:00 GMT
- [MU, SKHY, SNDK In Focus As TrendForce Says Soaring Memory Costs Dent Gadget Sales — Flags January 2027 Demand Risks - TradingView](https://news.google.com/rss/articles/CBMiggJBVV95cUxPaGhSNG5XVXdPZWd2Z2x1bjlNVXRLQ0d5al8tSE40TXM3SEo5aDVndTN6Um56WWN4VkcxendvZURoR3JTbmpCNnN0azhaa0RjenFWTWhLR1U1M3BuUnlTMmhIZ1ZGM2Y3UElTaXJzWm9MYjAxN2NsQ2dYdzM3REktaGlfTDUzbHFSZnVnYXhDUUlrSVVZWjg3TXp5TVVYYkpjd3FndzRRSUFQeTZiVmw4VVZsUDZfdGpLbVlqRWdzZXRrX2o5STB6T2dGY1dUZzQ0M25OdFpjTW82alFtdjZtamFPbHlNMUoxSFdmckllWjdjTmt5blE0MkxfYVR2REh5VlE?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 31 Dec 2026 03:39:00 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：Chamath Palihapitiya Says Micron CEO Sanjay Mehrotra Made Investors Almost $600 Billion. Shares Are Down 11% in a Week as TrendForce Warns of Weaker Gadget Demand - 24/7 Wall St.；MU, SKHY, SNDK In Focus As TrendForce Says Soaring Memory Costs Dent Gadget Sales — Flags January 2027 Demand Risks - TradingView；SNDK Vs MU — SanDisk Won The Memory Sprint In 2026, Micron Has Almost Caught Up - Stocktwits

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -29.07% | +64.91% | 680.03 | 971.00 | -29.97% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | 0.00 | -2.18% | -0.91% | 85.55 | 291.88 | -70.69% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -34.10% | -38.92% | 134.85 | 228.38 | -40.95% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、MU、美光」，共 6 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SNDK、SanDisk」，共 3 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 HBM；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Chamath Palihapitiya Says Micron CEO Sanjay Mehrotra Made Investors Almost $600 Billion. Shares Are Down 11% in a Week as TrendForce Warns of Weaker Gadget Demand - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi2gJBVV95cUxPc1kxTm1DWmlsOXRyS21La1Z3QnRKUDVEc0tXYWpkUFBqMHJ3U3FISHBlZVRqLTJLcDlLZXk4dTNKb0M4dnAyNmJnMFFOeXJ6SU5MRXBXMG1NOUVyZVBQc3BPb1EtbnBNOG9teVM5Zk16ZlJvc3BULWpjWmNtelNoaF94ZWlvOTUzb25qUF9hTUxkamM4bngxSTBfTEJ6ZXNtdklGRlZXSFZMTjBOQnFJT2ZMMGZhV0M3TEdsMEhFYmpITEhUbUx3czBocFJqeVgwdW15alVBUFM1dzMydEJRdmNDNGdhZnhDTDBHbExrdXJfMkUzODE5SnVfYTlobjQteDlVa3dSbUV1ZndCV0JRRDdsRGNkMG1oSFd1dEF6SmdDaGxjN05xb3d4XzVJbGNQc3FUWHlsMnRGUHpIWmdVWERRY1JtUVdQS0d4Q1RCdVdlbkZWRkN3ZWlB?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 31 Dec 2026 14:18:00 GMT
- [MU, SKHY, SNDK In Focus As TrendForce Says Soaring Memory Costs Dent Gadget Sales — Flags January 2027 Demand Risks - TradingView](https://news.google.com/rss/articles/CBMiggJBVV95cUxPaGhSNG5XVXdPZWd2Z2x1bjlNVXRLQ0d5al8tSE40TXM3SEo5aDVndTN6Um56WWN4VkcxendvZURoR3JTbmpCNnN0azhaa0RjenFWTWhLR1U1M3BuUnlTMmhIZ1ZGM2Y3UElTaXJzWm9MYjAxN2NsQ2dYdzM3REktaGlfTDUzbHFSZnVnYXhDUUlrSVVZWjg3TXp5TVVYYkpjd3FndzRRSUFQeTZiVmw4VVZsUDZfdGpLbVlqRWdzZXRrX2o5STB6T2dGY1dUZzQ0M25OdFpjTW82alFtdjZtamFPbHlNMUoxSFdmckllWjdjTmt5blE0MkxfYVR2REh5VlE?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 31 Dec 2026 03:39:00 GMT
- [SNDK Vs MU — SanDisk Won The Memory Sprint In 2026, Micron Has Almost Caught Up - Stocktwits](https://news.google.com/rss/articles/CBMi2AFBVV95cUxNOFc4WENmSHdWU0l2bjB0U0U3UFkzT1BJVjBacXhNMTVrLTNPZUVTNEMzMVJlaTA2aHgyNk9PeDhuWjhUQVBTMXh1dEI2LUdtRFpFZ3N6OFlQMVJjYTNTc0NpZDNYX2x1OG8xS3VBZjkwbVo3dWxDSlhGMC15MjQtcEhEbzl3TGxjd0QyMklCcF9lRE1nWlNfank4ekw2T0pCQl9uVjVDUDJSYUJwRVZzNXZzdFRGOURUMFdxeGROZ0xmQjl0Yl9Ia1ZnQkllaGhQNVJ1bkwtOVc?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 31 Dec 2026 12:28:00 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：NVIDIA Is Down 27% in 2026 as the Megaspeed Chip Probe Hangs Over the Stock. What Will It Take to Get NVDA Stock Back to $175? - 24/7 Wall St.；中國信託臺灣ESG永續關鍵半導體ETF基金十一月操作策略與十二月展望 - MoneyDJ理財網；日月光高雄廠獲工業資安ML3認證，半導體業首家 - 頭條新聞 - 新聞 - MoneyDJ理財網

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -34.10% | -38.92% | 134.85 | 228.38 | -40.95% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 新聞直接提及 | 0.00 | +2.61% | +2.92% | 514.00 | 703.00 | -26.88% | 不適用 | 17.55 | 29.33 | 95.03B TWD / 61.56% | 2026-12-01 |
| INTC 英特爾 | 產業/供應鏈推估 | 0.00 | -37.97% | +21.73% | 55.52 | 114.68 | -51.59% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | +1.42% | +4.12% | 2,175.00 | 2,480.00 | -12.30% | 不適用 | 98.27 | 21.88 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | 0.00 | +1.72% | +1.10% | 84.00 | 164.50 | -48.94% | 不適用 | 6.80 | 12.26 | 24.95B TWD / 17.50% | 2026-12-01 |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | -0.92% | N/A | 466.37 | 516.10 | -9.64% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | 0.00 | -29.07% | +64.91% | 680.03 | 971.00 | -29.97% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | 0.00 | -2.18% | -0.91% | 85.55 | 291.88 | -70.69% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVDA」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 3711：新聞直接提及「日月光」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip。
- INTC：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 CPU, server CPU, x86, foundry；其中 2 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [NVIDIA Is Down 27% in 2026 as the Megaspeed Chip Probe Hangs Over the Stock. What Will It Take to Get NVDA Stock Back to $175? - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi-gFBVV95cUxPaUJpVVl6Z3RWbVpvajhhdG1oUlRsdTJIRVl5djVia2V0WnZ6RDdyTlZ4MGlNd2ZHa0ZaX0RybmhFN1l6dXA2dU5YMHNQX2JSdDBUWi1vUUgxS1B5aWl4aUxWMTM5WTNjUzJiTGljZWdNeGdqaElPOHc3YkRHOG5sOXJ6aGhrazl2TGZoVTJYZmxJZ2JCazZpMTRtMlVmN0RkLUdkelVuZ3pHRmk4Q1pXanBudG0wSE1QclZTN29MMm1oazN5X3hBUDE1eVlUWk9pdlZPelFkTEZtd2VUUDhBWlBvdzFaS25PX2ZWN2N2VGxoU3JZWmFwcnFn?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 31 Dec 2026 14:55:00 GMT
- [中國信託臺灣ESG永續關鍵半導體ETF基金十一月操作策略與十二月展望 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikAFBVV95cUxOdmYwVUVPSnNNNzFMV085dU5KaTRGMlJKWnNjWGtSTjVPQmJYV09fSjZMcEo3d1FOVjZpNkJVZ3F1cEJLeVowdGVUem1lLXhUOW1sUkExT3RyQzdEWFNUN0Fqd3BsamNPcEhLeUo0WGhiZzMxdGk3T0l3Uk5SNzVNbXBJQUIwS21xS0p5Rkgzd2c?oc=5) - Google News source discovery | MoneyDJ Thu, 31 Dec 2026 06:42:00 GMT
- [日月光高雄廠獲工業資安ML3認證，半導體業首家 - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxQcGZuQm5wOUJZUTg3bi00N3BrWVlXbS1Xd2R2bHp3a1JDUUVpRlJWLUFiZ0xfcGJTNHdtWEw3RkstS1RRcF9vUWtEd2JYSWt0OGotdUE4THpsSTlxcmhKT25OU0RfWEdMOFFSM2ROTGZyVXlwME1DdDdmeGc1X0NHMlFnYWYzbmNjZW94Mkw2bGlKQQ?oc=5) - Google News source discovery | MoneyDJ Thu, 31 Dec 2026 07:14:00 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：奇鋐（3017）- SpaceX太空資料中心，冷板搶先上軌道｜豐雲學堂 2026 年 12 月 - 永豐金證券；【PRIME產業拆解 1211】AI散熱兩條主線：地面液冷與太空｜豐雲學堂 2026 年 12 月 - 永豐金證券

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -2.05% | +12.77% | 2,440.00 | 3,435.00 | -28.97% | 不適用 | 90.78 | 26.37 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「3017、散熱」，共 2 篇新聞命中。 同時符合主題標籤：thermal。

### 主要來源

- [奇鋐（3017）- SpaceX太空資料中心，冷板搶先上軌道｜豐雲學堂 2026 年 12 月 - 永豐金證券](https://news.google.com/rss/articles/CBMixAJBVV95cUxNbHVyYjduSTA5YTBLZUhUNTBCdmJES2MzVHAzamRrb2lidWx5NVpQRTNwcVRMYU1HaFVxNkhoZlBWWnYxNmFvT1ZWbFZFdE10YnNyS3JoQzgwMzJyR2Frc1ROM3ZxdWpBdUZnRnctdW1qNGhzMFF4dTRlOHhPcG4zdGNFNVNIVU9IUjBrQ1loOTA0UlhGeU9ic0VJUWRNZW5obUhPLVo0MnNSU1BhNzdPMnlZaVNvZ09SM3NJRmMwRDZGcm1mRnZlYjJES1BvMS1yem5QN285M1VpcTloMGd6akVvZlNUa0lIalVXU2xMMXFxYzJUVHpXZ1RWNnVJd3NIMll3RmNNLXVEQmM4MVIxQlJfM0ZMM3pwd0pSbG9HNmJrRy1adEZmRzVMWDg2RnYzb1o5T2lXcWNaVEpEaEp6S2R0Umo?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 31 Dec 2026 19:03:13 GMT
- [【PRIME產業拆解 1211】AI散熱兩條主線：地面液冷與太空｜豐雲學堂 2026 年 12 月 - 永豐金證券](https://news.google.com/rss/articles/CBMi6wJBVV95cUxPR2t6M1VqZFlwYnNEbEhYUlQyaVpRWWpDT1M3M1ljdHJnNGlzYmFnSWtKampQTjZZV0ZuTDBmM3ZIMEo4OXBoVlgtS2ItUEJxOGM4djVrcW00QWJuUmhRT2ZRQ2cxaTVEcEFxaFFOWGxoLWR1TkFCVWtUQThiQVBBRXRCMThfV1FPbDB2cHlBaHZmTWVhMGExNU9jczNDemRMV2oxbTlMczdrVkNQUFEwX2J5ZTM1YTV6R3lrRVdUNGRwN3ZMX0lUbG1YY0wxcFhBWm1sa1R5ZG1qZWtFZ0tQdEEwcE9QS05MWlczSVM0UU53QWFNRGFiXzBiUE5WcWFWUjNWMTdOVmtpZmpDd1BvRExJUFc4NG9qYlItZGhNNDh3andRRGlvNzM5VXc4SW9iVEFBTUQ4LXJjbTlsUURpTkItdHR3dmRWT0RfQktSWkZUT0U1ZmJSNHNyZmhEZ1ByRTNjNjFtMU9wOFE?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 31 Dec 2026 16:10:01 GMT

## 新興題材：SemiAnalysis

摘要：新興題材：SemiAnalysis 相關新聞集中在：AMD Could Steal The Spotlight From Nvidia And Intel In 2027, Says SemiAnalysis — Sees AI’s ‘Most Underappreciated’ Trade Taking Off - TradingView；'AMD Venice Will Blow the Rest of the Market Out of the Water,' Says SemiAnalysis' Sagar Kumathe. AMD Is Up 118% This Year as AI Agents Lift CPU Demand - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| AMD 超微 | 新聞直接提及 | 0.00 | -0.92% | N/A | 466.37 | 516.10 | -9.64% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -34.10% | -38.92% | 134.85 | 228.38 | -40.95% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -37.97% | +21.73% | 55.52 | 114.68 | -51.59% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- AMD：新聞直接提及「AMD」，共 2 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AMD Could Steal The Spotlight From Nvidia And Intel In 2027, Says SemiAnalysis — Sees AI’s ‘Most Underappreciated’ Trade Taking Off - TradingView](https://news.google.com/rss/articles/CBMilgJBVV95cUxNQ29kRS1kQU1pUXJpT3dTMTIzT0dyRllPaUpVbW4zYllWcV9qUU9kbDZMeHJoNUplRE80SlZvSTZkX0cwR1VOTVdDQnJBeC1Ma3pwclZUOXpiTUVORmFjWGVTQ1ZGLTlPbE43Qy1xNzJSV0ppdUxDQ3BlUk1tRzJUUEh5bHV0cmhldlU0RGZWWmczby1wcjhKQm5IekxNSDdVNjdvVTRaQm9JT0kwMVJsdng1TG1scGRaR0ZHZkoxZjdFaXhiRFdjNEcwOUtDWlhXRzFLMHFmVEpvemRzWVB3YTVURDF6MnFrblVaRUVQR21Pdi1YY0Frdkl4R3c4bHEzRE9rdENvNm52UUp5VE16eXpHd3BQZw?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 31 Dec 2026 04:43:00 GMT
- ['AMD Venice Will Blow the Rest of the Market Out of the Water,' Says SemiAnalysis' Sagar Kumathe. AMD Is Up 118% This Year as AI Agents Lift CPU Demand - 24/7 Wall St.](https://news.google.com/rss/articles/CBMimAJBVV95cUxQMW9oMXVYNEFZZUhaSXo5bUZRazBPT2ZxdEZQbVl5clQ2cmRncXpLUTBtcm9WSUxIZHJSV2NZT1MySGJ3dUZRLTFzTlJSVUxYTlIzZkVCaWZjUm9vQ1pHOFZValNKZTVkWWdaSF9HSi1kOW1lMU82aWRJdFRMeXNUTUJBU3QxQjB1LXUyaXpkRXhmSm5xR1FuYUtrOFNndkxZRXYwaU5ROThHRWJMdnh1ZGtVdzFzcmtSdE1ZVWU0MS1yWTNpSV9YV3c0TVB1TnFScUgwV2ZIZFd4S0F6SWp4eDhhaEl6ckh0bE1DSkJjSEtGZGlSMlVnOXpPOUF5WDRjeWFYbGcxZHljai1ickNlWnpCRG1BS2Fl?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 31 Dec 2026 14:05:00 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：2 AI Stocks Crushing the S&P 500 in 2026 With Massive Upside Ahead - TradingView；AI 影像愈來愈強為何還是有「假感」？關鍵在缺乏物理經驗 - TechNews 科技新報；吹哨者事件後，關鍵基礎設施 AI 監管政策如何演變？ - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | -0.54 | -34.10% | -38.92% | 134.85 | 228.38 | -40.95% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 產業/供應鏈推估 | -0.08 | -37.97% | +21.73% | 55.52 | 114.68 | -51.59% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | -0.04 | -0.92% | N/A | 466.37 | 516.10 | -9.64% | 未明確 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | -0.03 | +1.42% | +4.12% | 2,175.00 | 2,480.00 | -12.30% | 背離 | 98.27 | 21.88 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | -0.04 | -9.85% | +16.44% | 457.31 | 507.29 | -9.85% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | -0.02 | +18.64% | +4.46% | 386.85 | 446.77 | -13.41% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | -0.02 | +2.61% | +2.92% | 514.00 | 703.00 | -26.88% | 背離 | 17.55 | 29.33 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | -0.02 | +7.63% | +6.55% | 3,720.00 | 4,920.00 | -24.39% | 背離 | 62.35 | 60.16 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, CPU, server CPU, x86；其中 6 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, GPU, datacenter, AI server；其中 6 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [2 AI Stocks Crushing the S&P 500 in 2026 With Massive Upside Ahead - TradingView](https://news.google.com/rss/articles/CBMivwFBVV95cUxPQU00T3pRRGI0ZEh2emtWbXBvcjQwZWhlMEE2dmRzU1hXVzlabVpQc0ZraUJXS25POHpkM0pGRHRxb2d2MmFwR3hNYXBuNHZKMU1vTC1IbDF4Uk94RVh4YzV6M1k3N2lESTU3X2ljNGVYRFhDazZZVThWamh3bXpPaWJuR0RrQm9XcFZiSzBhSmp0bDJRSzFsVmdoUjlqNWE4VGtFaWhzbmYzY2ZMV09PaU43eTU3RWxibHdDZEFrcw?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 30 Dec 2026 19:00:00 GMT
- [AI 影像愈來愈強為何還是有「假感」？關鍵在缺乏物理經驗 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiZkFVX3lxTFBsamg1R0Z1QlQ5ZDBPYjBUcmpMV2dOWlFKbVFWZFF0WmI4U0lHbE1leEZmTE9iS2V2ZWhJVkExWUtaQURieTRINUJRZnVfSmFlWlhEeTd4RjBEUXU0NmlXWXU0RVV4UQ?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 01 Jan 2027 01:49:29 GMT
- [吹哨者事件後，關鍵基礎設施 AI 監管政策如何演變？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMixwFBVV95cUxQel9pWkNzakRnb01WZVc4NVh3eTRqeTNVa0NEb19teHRYQXJlWHVuMWEzTko5QmRLNmhsMzJtMlNNT2ZhQUR6cm0wQmR1VnpzcFRSeWNSeGw3ZG5sMm9DQ29Ia00wYm12N3o0N003eDBIaG9ENHByUHJIRWRWd2VfM0s4ZWFkWTBIV2ZEamc4NFZCWVI4a2U4ai1iNkl6REQ1TV9WZlNOcE9lc0lGU19RSVY4S3ExLVAtTjMycWdxVHJDWnJ3QmZj?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 01 Jan 2027 01:10:48 GMT

## 新興題材：矽光子再掀漲價

摘要：新興題材：矽光子再掀漲價 相關新聞集中在：朱成志：台股2027年迎產業輪動！資安、IPC異軍突起 矽光子再掀漲價題材 - 經濟日報

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [朱成志：台股2027年迎產業輪動！資安、IPC異軍突起 矽光子再掀漲價題材 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE00S1hPWndsbTF4SUlxaW04YkU0UndGVXhFYlRaMnRvM2xVWFgxZmo3cFJSTkUzTUc0eWFJODN2TFJwQnFYWjh6YUdWT0g2SU52UjJ2alY4MnNGUdIBX0FVX3lxTFB2T0VxVDAtYTdQUjM3Y21kdWhWQ0ZnSlpVMkw1WUtvQkw3bXlKb2xWZ1luQmhWRkhPQ0RhMU55cE9zSU5ZT2dxSDRKLTVjRE0tNWdxQ2txS1BDM25LZ2RF?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 31 Dec 2026 16:42:08 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
