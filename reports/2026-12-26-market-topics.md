# 每日股市熱門話題分析 - 2026-12-26

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **AI 伺服器與資料中心**｜負向｜熱度 15｜市場確認 78.57｜同向 6/8
2. **半導體與晶片供應鏈**｜中性｜熱度 13｜市場確認 N/A｜同向 0/0
3. **新興題材：液冷散熱**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
4. **記憶體與 HBM 供應鏈**｜負向｜熱度 3｜市場確認 100.00｜同向 2/2
5. **散熱與液冷供應鏈**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：0.16（樣本 10）
- 5日相關係數：0.19（樣本 8）
- 同向比例：8/10

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| AI 伺服器與資料中心 | 78.57 | 6/8 | 2 | +8.69% | -1.38% |
| 半導體與晶片供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：液冷散熱 | N/A | 0/0 | 0 | N/A | N/A |
| 記憶體與 HBM 供應鏈 | 100.00 | 2/2 | 0 | +12.74% | +9.41% |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：TradingNEWS | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：SoftBank | N/A | 0/0 | 0 | N/A | N/A |
| 綜合市場情緒 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價大致正相關；維持目前方法，優先擴充樣本與資料源。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-13 | -0.16 | -0.00 | +87.50% | 8 |
| 2026-12-14 | 0.61 | 0.23 | +75.00% | 12 |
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

## 歷史回測摘要

- 回測日期：2026-12-26
- 近5日 3日相關：-0.36
- 近5日 5日相關：-0.58
- 同向比例：+60.00%
- 權重狀態：未調整

- 方向準確度：+60.00%
- 信心排序準確度：-0.36
- 診斷：方向與信心皆需修正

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

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：Superheat 將發表 AI 伺服器熱水器 I2C：雙 RTX 4090 廢熱燒水，出租算力月賺最高 600 美元 - TechNews 科技新報；研究：與 AI 對話五分鐘，29% 受試者放棄錯誤信念 - TechNews 科技新報；韓國海關疑遭 AI 駭客入侵，恐釀約 86 萬人個資外洩 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 產業/供應鏈推估 | -0.08 | -36.24% | +25.13% | 57.07 | 114.68 | -50.24% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | -0.06 | -30.69% | -35.76% | 141.83 | 228.38 | -37.90% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | -0.03 | +2.21% | N/A | 481.10 | 516.10 | -6.78% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | -0.06 | -3.42% | +1.44% | 2,120.00 | 2,480.00 | -14.52% | 同向 | 98.27 | 21.58 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | -0.04 | -8.02% | +18.81% | 466.63 | 507.29 | -8.02% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | -0.02 | +22.17% | +7.57% | 398.38 | 446.77 | -10.83% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | -0.04 | -7.30% | -4.87% | 508.00 | 703.00 | -27.74% | 同向 | 17.55 | 29.16 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | -0.04 | -8.22% | -2.63% | 3,515.00 | 4,920.00 | -28.56% | 同向 | 62.35 | 56.54 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- INTC：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, CPU, server CPU, x86；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：恐。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, artificial intelligence, GPU, datacenter；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：恐。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, GPU, datacenter, AI server；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：恐。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Superheat 將發表 AI 伺服器熱水器 I2C：雙 RTX 4090 廢熱燒水，出租算力月賺最高 600 美元 - TechNews 科技新報](https://news.google.com/rss/articles/CBMie0FVX3lxTE43ek5EdnN2U0QyeXU2eUNTM2tVRDR3R1QwUGlxamRpZHpiOVVUV3FMZGZXbkZsZGZ4cTlWT21uT1lOYWYtSUFQNzdqejMwTG9EbWU0OThpaDhlOGI0aTVrdGlRckdHM25vbUw1eFQ3Z1FWNDBncURZYlZHTQ?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 26 Dec 2026 01:31:40 GMT
- [研究：與 AI 對話五分鐘，29% 受試者放棄錯誤信念 - TechNews 科技新報](https://news.google.com/rss/articles/CBMilAFBVV95cUxPQWRHNGtZeHZjTDAxdU1KT096RG5hT0M4U2hHMGRleG9pcUNzem8xUkd1Z3d6N0tJMUdCeFlEd2lHYXZrMzBqRjhHbDFpVWc1U2g4eUoydjZ1OXdUZ2VaSnhoVmlwdkhBQ1lsVnlUM2Z0ZTdqaVk1VnQ4RVhqVW5WOUJkWUczS3o0UlVUejdOSmIzaHN1?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 25 Dec 2026 09:19:14 GMT
- [韓國海關疑遭 AI 駭客入侵，恐釀約 86 萬人個資外洩 - TechNews 科技新報](https://news.google.com/rss/articles/CBMirgFBVV95cUxPaGJnaDhyRERRQ2N0UGtwMGljOWN0SlJFMXBNem9pZkg4YmIxNnFVOTZhOUFaMDh0OE40Q0daa1c5bE00R0hpbjEyZzVIS1FJVjVWdW9qRkFGYktmNWpDRl90Y2s1SFpGXzFGeDh1TnRiN18wYkJwRXY1eUVIaDE5YVlSWGwxbHFBUFBrVE1qSFl2UUZGS1dNNHhRczd0UjhKd3hnTzgyVG5obWpfQUE?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 25 Dec 2026 08:29:02 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：台股拚重返40K 先過「升息、美債、晶片法」三關 - 經濟日報；Intel Is Up 55% This Year but Has Slipped 4% Over the Past Month as Chip Export Fights Heat Up. Can INTC Stock Hit $70 in 2027? - 24/7 Wall St.；Qualcomm (NASDAQ: QCOM) Profit Dwarfs Intel (NASDAQ: INTC) Losses As Semiconductor Investors Weigh 2027 Positioning - Foreign Policy Journal

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -36.24% | +25.13% | 57.07 | 114.68 | -50.24% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | -3.42% | +1.44% | 2,120.00 | 2,480.00 | -14.52% | 不適用 | 98.27 | 21.58 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | 0.00 | -7.11% | -4.41% | 82.30 | 164.50 | -49.97% | 不適用 | 6.80 | 12.16 | 24.95B TWD / 17.50% | 2026-12-01 |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -30.69% | -35.76% | 141.83 | 228.38 | -37.90% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | +2.21% | N/A | 481.10 | 516.10 | -6.78% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | 0.00 | -20.71% | N/A | 760.19 | 971.00 | -21.71% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | 0.00 | -4.78% | -9.41% | 87.46 | 291.88 | -70.04% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | +22.17% | +7.57% | 398.38 | 446.77 | -10.83% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC」，共 2 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, chip, foundry；其中 3 篇新聞出現相關標籤。
- 2303：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, foundry, chip；其中 3 篇新聞出現相關標籤。

### 主要來源

- [台股拚重返40K 先過「升息、美債、晶片法」三關 - 經濟日報](https://news.google.com/rss/articles/CBMiggFBVV95cUxOT0FCcHlWQXY5WjZDbl9LMUZmQU9zdzdJWERNUm9ZTGRRbE5uem1yeEgxVGlKbWt5Z0ZvZkx0QW9Nb3plWkd4d3V1RTFDSXYtMUctSkEzQ0wzTEtwZVAxb2UwVDJrX2l4aGRwdkRoVEI3VWRmTUVHakd4cDRWUEtURDFn0gFfQVVfeXFMUDZ4N2MzeE8xNUVoZHpVbGpyRmtUTk5LLXdlOXlNbjRmVU8teDZwX1BHOEE0cnpiSUgzaGJmTGZhWm9qR3FpM2ZQdGJ3UktBcmIxdnpZMHhMTGUtVlRiNnM?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 24 Dec 2026 20:17:45 GMT
- [Intel Is Up 55% This Year but Has Slipped 4% Over the Past Month as Chip Export Fights Heat Up. Can INTC Stock Hit $70 in 2027? - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi-gFBVV95cUxOMkNzUkVESTV2RlZHaHA4YjIxWGJ6VV9LMGdFOTBPQzNVT05DWHpjbkNXVjdYUnFNXzRyNFh6U3pjNjhFU0hZbkJLbVVrZDVDMHVUcmZZOFdhek1fTTdqb1JxcUJiUFhWVkR5aWFWWGNJTUx4Q0JFekRCczhaX1EzSFotTHlMSmNJX2NWZ2dubTR4NF9FVTdELWZCSDg3MnpLU0lLb3dobVdwZGlkWnBhLW9iZml6Q0tPMGZhTGMwX0VXTURXS2x1eE13dEhPdWlLUnlCODhNY0E1NUFvUzAzS0tTNkotNmVTSElCNk1ON0JQdGZtVWNqV2VB?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 25 Dec 2026 15:05:00 GMT
- [Qualcomm (NASDAQ: QCOM) Profit Dwarfs Intel (NASDAQ: INTC) Losses As Semiconductor Investors Weigh 2027 Positioning - Foreign Policy Journal](https://news.google.com/rss/articles/CBMi7wFBVV95cUxOdVBHaHJDSnYzVDZScFlxQkFMN1gycDVSUlNGYVpRcV9GQTNFUDUzUWJwei02bEd2MUpmenc1eldqSDlqVVlQZnljQ1UyaHlRWlI1dVdQNndQS0NyOWwxVmtXZ0gzRC1iYmxIX1dJQ3Nwb1ZCUTZQWFV4TG5tcjJoaFlfZnBDTWVRQklTb2k0UjVHMWpQdHhSTHFjY28zekJ2YjJQMXh0S1pmNThqT0VCc3hsVU1qdVVBcU41NXl2d1hxRE0xd2NrdnI5X3d3UDY5aW9sb2V1SU1LbkE1TW96ckw0ekJXYWhoZi1yOG41WQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 24 Dec 2026 02:03:00 GMT

## 新興題材：液冷散熱

摘要：新興題材：液冷散熱 相關新聞集中在：液冷散熱滲透率升至53% 奇鋐雙鴻健策毛利差近20個百分點 - 股股學院

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -6.44% | -9.88% | 2,325.00 | 3,435.00 | -32.31% | 不適用 | 90.78 | 25.70 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐」，共 1 篇新聞命中。

### 主要來源

- [液冷散熱滲透率升至53% 奇鋐雙鴻健策毛利差近20個百分點 - 股股學院](https://news.google.com/rss/articles/CBMivwFBVV95cUxORldDOUF6aktadHJmMV8tanhhbk5nS3R4YnZmRmNFOU1NUTNtVVQ2YWUybDBvc2huSDR1RHM5Z2sza1hnNVBpYnJfRWxHMmhtYzFfOHdDQV9ENm94dS1PWUYyaHhDbUVfd1lpQ0dkRk02SHFkSTRHU2tLeTNwemtwNVViWWp3R0M1Q1dMTVQ5NXRrMlQydW5ia0lQWkQ2SUFHLTVGWXY3Zm5Ka1h0MUFnWGNQZl9aSkxYMUt2WklHVQ?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 24 Dec 2026 16:00:00 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：Opinion: Buy “the Best Memory,” Not the Whole AI Basket, per Stuart Kaiser. So Which Memory Stock Makes the Cut? - TIKR.com；SanDisk vs. Micron: Which Beaten-Down Memory Stock Looks Stronger for 2027? - TipRanks；美股市場動態：半導體需求上升、記憶體價格暴跌，聯準會利率政策成焦點 - 鉅亨網

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | -0.57 | -20.71% | N/A | 760.19 | 971.00 | -21.71% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | -0.50 | -4.78% | -9.41% | 87.46 | 291.88 | -70.04% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -30.69% | -35.76% | 141.83 | 228.38 | -37.90% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「memory、Micron」，共 2 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：cut。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk」，共 1 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：cut。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 HBM；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Opinion: Buy “the Best Memory,” Not the Whole AI Basket, per Stuart Kaiser. So Which Memory Stock Makes the Cut? - TIKR.com](https://news.google.com/rss/articles/CBMiywFBVV95cUxPbFUyUURPc0V5bXdUd3Q0ZG5INkNtUll4b1dUSUY5azJIRVFzQlNRQXNlU2p5RWtEbnM5UnpaVDJRdGRGSkVRV0VpT0d2cmhFYXJ3RW1GcDZRd0JFbHQzOGlBRlBOM1NHTzhmT2FjaE1tazR2dzZ3VFJFS0Z4N3FqWUl0c2hENHNxZ2lERU1WaF9kNUx1U1VLdHFWa1ZNNnNHSTRlQnQ2NndlOGZQOGNFeTJYQlVQQkJjdWRwYnZ0YVRJbnJCOGJ4NWtpVQ?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 25 Dec 2026 16:06:04 GMT
- [SanDisk vs. Micron: Which Beaten-Down Memory Stock Looks Stronger for 2027? - TipRanks](https://news.google.com/rss/articles/CBMirwFBVV95cUxOVEdYQlJYb0dfUDZWQllOYUtPU1J2WDFhV2Q5cDUtNEotMnc4X01MejZVOWNybkxMSUF5X2lySmFHUGl1eGc4RFVsclVhM3VOVFYzS0xyeHhzUkd0RkVnUTVpVkdEc3R3Y0E0S2k3OGI1Qm02TGFOMDJ0WjlnTmNETHQ4Nkd5cTlIMUtxREVzQ3YxaDRVaENnM1NNRWFSVWRJMkJOTjlkTkJhbVBlaG44?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 25 Dec 2026 06:37:46 GMT
- [美股市場動態：半導體需求上升、記憶體價格暴跌，聯準會利率政策成焦點 - 鉅亨網](https://news.google.com/rss/articles/CBMiU0FVX3lxTE9NbXNKZDNlT1FaRzBmSkM3U0dFajBKcEdUQ0V4Y3JjX3ppenhqWTZoV1BmcHVMV1JJbjFIaVhMNWN5TThZUnVtNGk0QjkyNUE1cllR?oc=5) - Google News source discovery | 鉅亨網 Fri, 25 Dec 2026 20:22:04 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：液冷散熱滲透率升至53% 奇鋐雙鴻健策毛利差近20個百分點 - 股股學院；散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -6.44% | -9.88% | 2,325.00 | 3,435.00 | -32.31% | 不適用 | 90.78 | 25.70 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐」，共 2 篇新聞命中。 同時符合主題標籤：thermal。

### 主要來源

- [液冷散熱滲透率升至53% 奇鋐雙鴻健策毛利差近20個百分點 - 股股學院](https://news.google.com/rss/articles/CBMivwFBVV95cUxORldDOUF6aktadHJmMV8tanhhbk5nS3R4YnZmRmNFOU1NUTNtVVQ2YWUybDBvc2huSDR1RHM5Z2sza1hnNVBpYnJfRWxHMmhtYzFfOHdDQV9ENm94dS1PWUYyaHhDbUVfd1lpQ0dkRk02SHFkSTRHU2tLeTNwemtwNVViWWp3R0M1Q1dMTVQ5NXRrMlQydW5ia0lQWkQ2SUFHLTVGWXY3Zm5Ka1h0MUFnWGNQZl9aSkxYMUt2WklHVQ?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 24 Dec 2026 16:00:00 GMT
- [散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE04UXU3RGRUUnBBVElIbVBGZWozMUxfTzNsbE50ejYzRE1pUTJBQ0FNWS03VjRSYlZrUWkzSXhuNHhFQl9teWs5YTJ4QUU4ck1MZ0NneEk3XzF3UdIBX0FVX3lxTE5tclh3dXNNWDhDMnNiYmMyRW1DRFJwZUt6ZlZXMmdEYlhoQU9VR1pSeTVrVUpVT2FWOE1idEkxdXRhYTYyYVpMcnRwaWQ4NGpmRUNTREJUQ2UwNU01N0pF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 24 Dec 2026 08:00:00 GMT

## 新興題材：TradingNEWS

摘要：新興題材：TradingNEWS 相關新聞集中在：Intel Stock Price Forecast: INTC Holds $58.02 With $64 Target as China Chip Pledges Meet 331-0 Export Bill - TradingNEWS

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -36.24% | +25.13% | 57.07 | 114.68 | -50.24% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel Stock Price Forecast: INTC Holds $58.02 With $64 Target as China Chip Pledges Meet 331-0 Export Bill - TradingNEWS](https://news.google.com/rss/articles/CBMizwFBVV95cUxOVER3LTVBOWo2Rm9WSW5hNV85N19haWNFeGVIRVNtQTJmY0ZmSkRjcDdTcElJTmRwWGw1VDdudEdUZjFRX2gwcWROWVVTN2MyblNUVDhZOXpEQ3plMkZVWUs0dERnOUkyYWdDd25pOVRudTFJMjJnSlBveHh5R1FTNEZxTmlBRmozTloxSkhOX2pGbjQ2VU9Qa0hoU0h6c2dpRm9DSF9MZEg1aXl0UldXWDdIeDVlZUxOOXh2d0ZmM1dLY3VhVG5kaEJ3bXhWVzA?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 24 Dec 2026 18:08:36 GMT

## 新興題材：SoftBank

摘要：新興題材：SoftBank 相關新聞集中在：SoftBank Has 64% of Its 13F Stock Portfolio in Intel. Intel Stock Has Dropped 53% Since Sept. 30 - TIKR.com

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -36.24% | +25.13% | 57.07 | 114.68 | -50.24% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [SoftBank Has 64% of Its 13F Stock Portfolio in Intel. Intel Stock Has Dropped 53% Since Sept. 30 - TIKR.com](https://news.google.com/rss/articles/CBMiugFBVV95cUxQajMzVThPcG5zaTJNWTVTdE1GZVVRdDNIRUd4UUpOVDgxQ05MMldManpYYWRQX2hXT1NPR2prUmRTVVprUUd4S0poYlVQcm02ZU92R1FaX2dZR3hQU0R0TV9hZ1Y1dDF1TUJjeFpVVURRVk1fYTN6UjIySTZWSGp3XzBZaEhLUFpWbFJfWm9RZmpMOGNsb0NheU5WZ3ZwcE50YkVYbU9KT2ltLVhLckNGZTBOM1BzN3dlSlE?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 24 Dec 2026 06:40:14 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：最新專欄分析 - MoneyDJ理財網；華南永昌-基隆 對 研通(6229)個股 單一券商歷史明細 - MoneyDJ理財網；合庫證券 對 沛亨(6291)個股 單一券商歷史明細 - MoneyDJ理財網

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [最新專欄分析 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMieEFVX3lxTE4tRDJ6MkF5ZVRtdjhqTVMwS1JFWlVXMG42aDFTYWZSY3NyUG90R245VUpuVmlPRTd3Z2FCNHR4ZWRVV2tad0Rta0YtWUtVOXd0NjRNTFFheFBQSEw4U09oejlGenBCUW02ZUhFSk5qMy1rWmx4UE03RA?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 25 Dec 2026 15:23:06 GMT
- [華南永昌-基隆 對 研通(6229)個股 單一券商歷史明細 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMiggFBVV95cUxQUVpKWklsbENadWlYU294OUJidnk4a2gwa3R2bkFoREQxaE5BT3N3SFJSNy1Yc2dEQ3NqR3JsaWFzUUhzNkFWcHQ3R2VFM2N4OVFDWlBaelV0d04tdVFkSVNaX3JtM1VrVGV4WW5aMW52ZUtscDhwQlh5b3JNbmxybzVB?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 25 Dec 2026 09:55:53 GMT
- [合庫證券 對 沛亨(6291)個股 單一券商歷史明細 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMiggFBVV95cUxNaG45dFZQR2JhaUNOX25FNEJRUWI0eFc3d0szM0QzSFRJSG5HcXNvNFBQTVZZeUFyNlQybjlreVU5VE5heFRTTVI1bWhyZHRqa1NzeUh5M2dPckR6ZW5CaGRsOUtaaTFBVXBVaVlQN29Mbld6X19zbFRHYm1wVzlwalhR?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 24 Dec 2026 22:58:28 GMT

## 資料缺口與需人工確認

- Google News 財經來源抓取失敗：site:moneydj.com 台股 OR 個股 OR 產業 OR 半導體 OR 財報 OR 營收，原因：HTTP Error 429: Too Many Requests
- Google News 財經來源抓取失敗：site:technews.tw 半導體 OR AI OR 晶片 OR 先進封裝 OR 伺服器，原因：HTTP Error 429: Too Many Requests
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
