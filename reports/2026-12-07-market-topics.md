# 每日股市熱門話題分析 - 2026-12-07

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **AI 伺服器與資料中心**｜中性｜熱度 14｜市場確認 N/A｜同向 0/0
2. **記憶體與 HBM 供應鏈**｜中性｜熱度 5｜市場確認 N/A｜同向 0/0
3. **散熱與液冷供應鏈**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
4. **綜合市場情緒**｜負向｜熱度 39｜市場確認 2.64｜同向 0/1
5. **新興題材：TradingKey**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：N/A（樣本 1）
- 5日相關係數：N/A（樣本 1）
- 同向比例：0/1

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| AI 伺服器與資料中心 | N/A | 0/0 | 0 | N/A | N/A |
| 記憶體與 HBM 供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 綜合市場情緒 | 2.64 | 0/1 | 0 | +0.88% | -3.67% |
| 新興題材：TradingKey | N/A | 0/0 | 0 | N/A | N/A |
| 關稅與供應鏈轉移 | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 有效樣本少於 10，先累積多日資料；目前不做大幅調參。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
| 2026-11-23 | 0.26 | -0.36 | 0.00% | 6 |
| 2026-11-24 | -0.41 | 0.30 | +3.70% | 27 |
| 2026-11-25 | 0.25 | 0.11 | +50.00% | 26 |
| 2026-11-26 | -0.31 | 0.08 | +36.36% | 22 |
| 2026-11-27 | 0.15 | 0.36 | +43.75% | 16 |
| 2026-11-28 | 0.24 | -0.67 | +15.38% | 13 |
| 2026-11-29 | 0.39 | -0.58 | +16.67% | 12 |
| 2026-11-30 | N/A | N/A | +100.00% | 1 |
| 2026-12-01 | 0.03 | 0.45 | +66.67% | 12 |
| 2026-12-03 | 0.22 | -0.25 | +60.00% | 15 |
| 2026-12-04 | -0.12 | 0.30 | +50.00% | 10 |
| 2026-12-05 | -0.05 | 0.02 | +33.33% | 24 |
| 2026-12-06 | 0.06 | -0.39 | +37.04% | 27 |
| 2026-12-07 | N/A | N/A | 0.00% | 1 |

## 歷史回測摘要

- 回測日期：2026-12-07
- 近5日 3日相關：0.40
- 近5日 5日相關：0.62
- 同向比例：+66.67%
- 權重狀態：未調整

- 方向準確度：+66.67%
- 信心排序準確度：0.40
- 診斷：正相關

調整原因：近 5 日有效樣本 9 筆，低於 15 筆門檻，暫不調整權重。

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

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：Intel Is Up 45% in a Year. Doubling Its Server Chip Capacity Is “Still Not Enough.” Time to Buy? - TIKR.com；AI 威脅加密技術，Google、Mozilla 擬淘汰舊標準 - TechNews 科技新報；防 AI 找出加密漏洞，傳美國安局擬限制 AI 業者密碼學研究 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -32.17% | -37.13% | 138.81 | 228.38 | -39.22% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -34.63% | +28.28% | 58.51 | 114.68 | -48.98% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | -4.16% | N/A | 451.14 | 516.10 | -12.59% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | -0.88% | +3.67% | 2,185.00 | 2,480.00 | -11.90% | 不適用 | 98.27 | 23.00 | 586.89B TWD / 59.71% | 2026-11-01 |
| MSFT 微軟 | 產業/供應鏈推估 | 0.00 | -11.29% | +14.58% | 450.00 | 507.29 | -11.29% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | -2.73% | -14.35% | 317.18 | 446.77 | -29.01% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | 0.00 | +1.40% | +12.65% | 549.00 | 703.00 | -21.91% | 不適用 | 17.55 | 33.24 | 88.62B TWD / 47.13% | 2026-11-01 |
| 2454 聯發科 | 產業/供應鏈推估 | 0.00 | -7.45% | +4.62% | 3,795.00 | 4,920.00 | -22.87% | 不適用 | 62.35 | 61.93 | 55.03B TWD / 5.77% | 2026-11-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, GPU, datacenter, AI server；其中 5 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel Is Up 45% in a Year. Doubling Its Server Chip Capacity Is “Still Not Enough.” Time to Buy? - TIKR.com](https://news.google.com/rss/articles/CBMitwFBVV95cUxPMS1yalhQMmFVQ1VVMkxnMzNxN2FGM1IxcW5XTlFQTGI1akRSMHNMeFgyX1lXTkpxRGktNGdBVU1IUmthUG5KVXhqRTZ2NXZIN2VxNm84VkNIVVA4eXZxbUZjSTRNbkNmZ2JZTEpPelZ0OEFFaUg3N2NJQ0cyR1BtZ250XzFHcFg0NGRoTW1pTzRxWDg1WGZVY1Z5T05aSmtvZlVGbTl1NGRycTYzRVljOXJDdkNjYTQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sat, 05 Dec 2026 23:51:11 GMT
- [AI 威脅加密技術，Google、Mozilla 擬淘汰舊標準 - TechNews 科技新報](https://news.google.com/rss/articles/CBMivwFBVV95cUxPdnlpWG9QOW5sVGY0TGR3YkY4YXFDdDBTSUJiMnFtNDQtMGNrY3JHMHhDMXRZOVpWSXoydHVWdU9WTnRtMGg5WmpZd243RWdKb0hMRGJIajR1YVVjaGhESUZYQ3VORnFBY0JkOWxIYkNtWUlybWdWdk1yemtNazl2OXliQWdud2pBbmZocUpjLWZOV3FxaFpuUFFDQUJYMkF6MEtyMU92OVRMUjY2RmxwcnVOU1ZCRU5LVHpzSHdqQQ?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 07 Dec 2026 01:49:03 GMT
- [防 AI 找出加密漏洞，傳美國安局擬限制 AI 業者密碼學研究 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPT0d5VGJ3cXlVNHJMLWJRX3hEZjFjeUxHU1Q2OE5qRWlleXhEb0FRZTQ0WElBTG93VC1CVkZzOFMtVV94eVFMbkppYW02RVpIVUt5NFVMODZSQmFyM3VQTENGUHNhODNITHNfa09zUWJKVVNpMXBuVGptdjZzR3dlNmoxSzMyWHRq?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 07 Dec 2026 01:03:36 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：MU, SNDK Valuations Sink As Analysts Bet On Memory Bust — Beth Kindig Explains Why Wall Street Could Be Wrong - Yahoo Finance；Market Sell-Off: 2 AI Memory Stocks to Buy Hand Over Fist - The Globe and Mail；Micron and Sandisk Can't Make AI Memory Chips Without This Equipment Company. Here's Why Its Stock Could Soar. - The Motley Fool

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -24.16% | +76.32% | 727.08 | 971.00 | -25.12% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | 0.00 | +9.15% | +20.03% | 102.46 | 291.88 | -64.90% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -32.17% | -37.13% | 138.81 | 228.38 | -39.22% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「MU、memory、Micron」，共 4 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SNDK、SanDisk」，共 3 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 HBM；其中 1 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [MU, SNDK Valuations Sink As Analysts Bet On Memory Bust — Beth Kindig Explains Why Wall Street Could Be Wrong - Yahoo Finance](https://news.google.com/rss/articles/CBMingFBVV95cUxPOGZGaHk2U3UxNXlweDBHekpNMWRZcFExUTI3NW5hOFNjZXF0Z0oxVEtnd21LZjJTY1lZN3dzLTBZclJYYWV5emNORWF3b2dyb1FLQjYtelV6UFdZWHd6LVE1OTZSd2RaUVgyeVBLSG5DSGt0OGhIMlV5UWxRdGRsbDFrVGk3UGJXMWFjN0VpZ0x3RkpaRkhpaVcybWg3QQ?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 06 Dec 2026 09:17:16 GMT
- [Market Sell-Off: 2 AI Memory Stocks to Buy Hand Over Fist - The Globe and Mail](https://news.google.com/rss/articles/CBMi2wFBVV95cUxNOWtNdHhSdjFfVWpoQkpLN2pQMFNtNXlzTjRVRDVwamloc0hpX21KNm5kN2xEWExNTTZmV0FyeEM3SVU4SFh2azBwMFdwLV9HWmQ2Ykl3R1ZJSUpvTjRMRThIaUs2bXhLTlJjLUR4LXRRSktLaGRvaEJpZm83S1FBRExCV3ZmWXg0OFNBdDhYYkYzZXFIcm9hS2hGSzVRSlRGZ3oyb1h2TkFGQklWRW9obnRTLUtWQlR6RjR0VWc5SzI1MWpaY0RBdnpKa25LaFdTWlM4Q2M0THQ0NlU?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 06 Dec 2026 14:22:10 GMT
- [Micron and Sandisk Can't Make AI Memory Chips Without This Equipment Company. Here's Why Its Stock Could Soar. - The Motley Fool](https://news.google.com/rss/articles/CBMi1gFBVV95cUxPdnZqdzFCY2hXTDFIbzNpbDk2TVlLRWwzYXgzcDVFa1FuSkxrN2NrSlFoM1Rqd2JXZHFjY3pzYkNUN1JheEtkemZ0NVpRdjRIX1hpS1ZYMHBiQmRKbk9LMmVPcXpxMmh3ZS1ydjZvc1dyaFB2aU5XUVlIcjB0Y0l5NTFrOTBpLTR5LWJvX2h6TFVzalkwSTdfQTdscVVfOUlFZ2dJaXVZQU5pc3Fwc05pakhkdERablJFZzNFeTJvbVpiRDVucGdNRkFScC1qMHMtRnlaU0pn?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sat, 05 Dec 2026 09:37:02 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：明年ASIC營收占比拚破5成、超越GPU！「散熱大廠」水冷板重返輝達Vera Rubin供應鏈水冷散熱營收占比上看8成 - FTNN新聞；水冷散熱夯奇鋐、富世達嗨- 日報 - 工商時報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -1.55% | +1.78% | 2,575.00 | 3,435.00 | -25.04% | 不適用 | 90.78 | 31.56 | 22.10B TWD / 34.35% | 2026-11-01 |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -32.17% | -37.13% | 138.81 | 228.38 | -39.22% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- 3017：新聞直接提及「散熱、奇鋐」，共 2 篇新聞命中。 同時符合主題標籤：thermal。
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [明年ASIC營收占比拚破5成、超越GPU！「散熱大廠」水冷板重返輝達Vera Rubin供應鏈水冷散熱營收占比上看8成 - FTNN新聞](https://news.google.com/rss/articles/CBMiS0FVX3lxTFBJdVVFVWxqOElocjhTNjZuT05qMEFDV0NjSlljaEstajB2MmFKRElCeXZQY3hoVEhKOUpVMDJmeWZwZFg4Snd0TlVEVQ?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 06 Dec 2026 14:40:00 GMT
- [水冷散熱夯奇鋐、富世達嗨- 日報 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5hVjlNU1ZVR01oSF9nb1RER0hpSUlxV3BnR29pWHkydHVNakNhc3lZRUp2UEhSWnhwSnk1WHR4VWhEWkpsZ3JYblJwVjRJX09oSkhsRjVoaHlMU0tDLWh3?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 06 Dec 2026 19:00:00 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：台股基本面、籌碼面撐腰力抗亂流 有望點燃集團與法人年終作帳行情 - 經濟日報；台股暴跌逾2,000點摜破4萬點及年線！台積電重挫、力旺逆勢漲停 - 經濟日報；台股開盤跌506.79點 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | -0.43 | -0.88% | +3.67% | 2,185.00 | 2,480.00 | -11.90% | 未明確 | 98.27 | 23.00 | 586.89B TWD / 59.71% | 2026-11-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 3 篇新聞命中。 方向判斷命中詞：重挫, 暴跌, 漲停。

### 主要來源

- [台股基本面、籌碼面撐腰力抗亂流 有望點燃集團與法人年終作帳行情 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE8yek1OLTFtcXByLTlRR1plZkdCU21IYkppdUNjNFdGbXRQZnhWTVRDUWRMbEZLWk1IZTRJSlU5LVNTaGxHbkMtdE42MUJvbE5uRkJkVm85SW5wUdIBX0FVX3lxTFB1bFhFU2ZWM1V4VDkwYWJqbTBTZVBMZi1pNEg1bFczQnNqQUVRbDdKcGM2alVBRS1BLVV1M1dTUG93SFZncFkwclZaM1p4YkNrQlE0V1VXLXlMbnBSMTkw?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 06 Dec 2026 17:27:23 GMT
- [台股暴跌逾2,000點摜破4萬點及年線！台積電重挫、力旺逆勢漲停 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTFBfQlNXN0g1YjJaM3ZQRHpaanF2NmVGTVFsOGN0Y0E5NlctQkNJUEwxYkNXai11WDhwUHJWVUlpRjhsenZDMlpISWNLWXFLRDdMOG00aFlWTldKUdIBX0FVX3lxTE1YNEREeWpHcWN4THVIVjBsd3NBY0FjbHkxdlRIcmxxcmxuS0d2d3JOSVg5aXN0RkFqTXlxbmN2R3l1amVlUzY5TG5yd3RCanB4aGl5bXdUXzJfR0tVY2l3?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 06 Dec 2026 08:00:00 GMT
- [台股開盤跌506.79點 - 經濟日報](https://news.google.com/rss/articles/CBMigAFBVV95cUxPd1RYRHIzVmFWR1poVEkxVm41SFZkeEF3SjV2cXMwRGt1N1BIaEUzQVpSN3hUVE41Vm52emVHSlhtMGdPU1A3ajJPYzNja0xTTWQ5bUk2NWRkOXRjVXhZNWdJZVpjXzU4ZGdzZFZGYWxEX3hxY2V1OUZhbXh5eUZ1eNIBX0FVX3lxTE1IYWloMGNoeTVKYzBocGplSDk0a1pXV3VTUURSdzMzZGZaaU1JSHdIUFk1MUpmaXFrWG1pSFVJaHBQQkVMcFZBb2xmYnQyOGhDYXNLZGZlM3FWYXRWcEtz?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 07 Dec 2026 01:15:21 GMT

## 新興題材：TradingKey

摘要：新興題材：TradingKey 相關新聞集中在：Intel's Custom Chip Business Tops a $5 Billion Run Rate, but INTC Stalls Below $63.19 - TradingKey

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -34.63% | +28.28% | 58.51 | 114.68 | -48.98% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel's Custom Chip Business Tops a $5 Billion Run Rate, but INTC Stalls Below $63.19 - TradingKey](https://news.google.com/rss/articles/CBMi8AFBVV95cUxNN0JnWUxXdFJqazc3dHJweVprSFVVUzV2UnNBbEFXV3c2Q1RjMzB6QXBWXzZ0ajgyb1hDb0tlemNKdjB5ckFaNVhnRG9RX05CWmg1QnhxTnBoR3ZZaUEwWVhPbVFPcG5oSUxOeGViV3FrYkYtdmsxUEZVLWlDbGFrQzJMRXJ6ZHExMGxKR3QzR2pTZW42NDJXTnlkX0JsZ204VkFBU01MWnZXeHMwU25UbmtpazQ1S2hvb1EwRkxkN1VJS1hxQTZOT2xuV2dTU1ByWHJsTDE5amZWdTBkZjR3bU54YjhkTnI4dmVOYXM0YXk?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 06 Dec 2026 13:30:02 GMT

## 關稅與供應鏈轉移

摘要：關稅與供應鏈轉移 相關新聞集中在：明年ASIC營收占比拚破5成、超越GPU！「散熱大廠」水冷板重返輝達Vera Rubin供應鏈水冷散熱營收占比上看8成 - FTNN新聞

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -32.17% | -37.13% | 138.81 | 228.38 | -39.22% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -1.55% | +1.78% | 2,575.00 | 3,435.00 | -25.04% | 不適用 | 90.78 | 31.56 | 22.10B TWD / 34.35% | 2026-11-01 |
| AAPL 蘋果 | 產業/供應鏈推估 | 0.00 | +9.16% | +30.92% | 345.87 | 354.00 | -2.30% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2317 鴻海 | 產業/供應鏈推估 | 0.00 | -1.55% | +1.83% | 215.50 | 289.00 | -25.43% | 不適用 | 16.57 | 13.49 | 1260.80B TWD / 49.33% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 3017：新聞直接提及「散熱」，共 1 篇新聞命中。
- AAPL：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 tariff, supply chain；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [明年ASIC營收占比拚破5成、超越GPU！「散熱大廠」水冷板重返輝達Vera Rubin供應鏈水冷散熱營收占比上看8成 - FTNN新聞](https://news.google.com/rss/articles/CBMiS0FVX3lxTFBJdVVFVWxqOElocjhTNjZuT05qMEFDV0NjSlljaEstajB2MmFKRElCeXZQY3hoVEhKOUpVMDJmeWZwZFg4Snd0TlVEVQ?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 06 Dec 2026 14:40:00 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：Intel Is Up 45% in a Year. Doubling Its Server Chip Capacity Is “Still Not Enough.” Time to Buy? - TIKR.com；摩爾定律走到盡頭！高盛揭AI半導體下一波暴利藏在這5大領域- 國際 - 工商時報；高盛看半導體大趨勢7大台灣之光全球稱王- 證券 - 工商時報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -34.63% | +28.28% | 58.51 | 114.68 | -48.98% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | -0.88% | +3.67% | 2,185.00 | 2,480.00 | -11.90% | 不適用 | 98.27 | 23.00 | 586.89B TWD / 59.71% | 2026-11-01 |
| 2303 聯電 | 產業/供應鏈推估 | 0.00 | -3.48% | +4.57% | 87.40 | 164.50 | -46.87% | 不適用 | 6.80 | 13.52 | 24.95B TWD / 17.50% | 2026-12-01 |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -32.17% | -37.13% | 138.81 | 228.38 | -39.22% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | -4.16% | N/A | 451.14 | 516.10 | -12.59% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | 0.00 | -24.16% | +76.32% | 727.08 | 971.00 | -25.12% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | 0.00 | +9.15% | +20.03% | 102.46 | 291.88 | -64.90% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | -2.73% | -14.35% | 317.18 | 446.77 | -29.01% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, chip, foundry；其中 1 篇新聞出現相關標籤。
- 2303：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, foundry, chip；其中 1 篇新聞出現相關標籤。

### 主要來源

- [Intel Is Up 45% in a Year. Doubling Its Server Chip Capacity Is “Still Not Enough.” Time to Buy? - TIKR.com](https://news.google.com/rss/articles/CBMitwFBVV95cUxPMS1yalhQMmFVQ1VVMkxnMzNxN2FGM1IxcW5XTlFQTGI1akRSMHNMeFgyX1lXTkpxRGktNGdBVU1IUmthUG5KVXhqRTZ2NXZIN2VxNm84VkNIVVA4eXZxbUZjSTRNbkNmZ2JZTEpPelZ0OEFFaUg3N2NJQ0cyR1BtZ250XzFHcFg0NGRoTW1pTzRxWDg1WGZVY1Z5T05aSmtvZlVGbTl1NGRycTYzRVljOXJDdkNjYTQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sat, 05 Dec 2026 23:51:11 GMT
- [摩爾定律走到盡頭！高盛揭AI半導體下一波暴利藏在這5大領域- 國際 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1ZeTlkdktsZF9jVmtFNGhQRnd2NjdEWHZKMHc4WU1MbXVFRnJIMnpVNUJNVEtOcTYtOXRvcVR1Y2ZhZjlJSXZsN2xVWTFZRjhnbGlJQ0dIZThEZjJEcjFZ?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 06 Dec 2026 07:46:00 GMT
- [高盛看半導體大趨勢7大台灣之光全球稱王- 證券 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE42eG1UR01lVmRFQ1RzNkl4RFZfRUJVYTBXdEZaV2cwSk9tY3dPQ05xZ2ZkbHcyR0NSdjd5S2VRWGExMS1tMG5lYkVEX3JuRklIWGRxR3FTYmxFcXlEemxr?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 06 Dec 2026 05:53:00 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：統一證券：台股中期反彈架構尚未遭完全破壞- 新聞 - MoneyDJ；美股指數期貨最新報價 10:38-台股 - MoneyDJ；南美「銅三角」或成為全球銅市重要供應支柱-台股 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [統一證券：台股中期反彈架構尚未遭完全破壞- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxOZlk4SDdJUmNGUkJULVpGdHp3YkxtSE9uWEZQS0lnYW5PVUgwM0tqQU5DY3hESlB2VHdaRFRPTjg1RXR2Ty1FdTM1eVZ5OERta1pvb2tQZWhPUHpHbDdnT3ZfcUphQVFlR0hrSl9nMlF0TElyYkdRNEhhTWxlOVN5QVhnNWtmakhRTG8xUHpxVzRrQQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 07 Dec 2026 00:44:00 GMT
- [美股指數期貨最新報價 10:38-台股 - MoneyDJ](https://news.google.com/rss/articles/CBMiigFBVV95cUxNREV4YVpCWjJ3cnVXQ2VIRUlWb1p2Uk5WWkFSOGpoaDhUUnhOcjFnZkJ3UDRhaXNaRkJ3QldzbnlVd3p5a1BqQmR6RHZUanJUdFZ6bmFrVHFCV252bkU1czliWm9pZTlWYXd3S1pERkJ1b1dUZFAyck4tMGN5dGpMVHZyTVl1eVk0TGc?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 07 Dec 2026 02:48:42 GMT
- [南美「銅三角」或成為全球銅市重要供應支柱-台股 - MoneyDJ](https://news.google.com/rss/articles/CBMiigFBVV95cUxOa2NkdzJEUzV0SjJzbVVuUmc4cFVCaTRfQVZxMWlrR04zXzdoQ2VXMjd3Uy1vTFpPdzJCZ2dIZ1d2SXdTeTROUVY1OWZVRzA2TElkSVl1YTc1YVJ6OUM1Mk5nZ2M3cEwxUm5OWVl0cUN0NzlMWUF1VXJ5bk16akU1U29HWEYybXdUcnc?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 07 Dec 2026 02:50:05 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
