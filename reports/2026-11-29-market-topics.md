# 每日股市熱門話題分析 - 2026-11-29

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **綜合市場情緒**｜中性｜熱度 35｜市場確認 N/A｜同向 0/0
2. **利率與成長股估值**｜中性｜熱度 3｜市場確認 100.00｜同向 1/1
3. **散熱與液冷供應鏈**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
4. **半導體與晶片供應鏈**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
5. **關稅與供應鏈轉移**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：0.39（樣本 12）
- 5日相關係數：-0.58（樣本 10）
- 同向比例：2/12

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 綜合市場情緒 | N/A | 0/0 | 0 | N/A | N/A |
| 利率與成長股估值 | 100.00 | 1/1 | 0 | +49.95% | -41.52% |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 關稅與供應鏈轉移 | N/A | 0/0 | 0 | N/A | N/A |
| AI 伺服器與資料中心 | 0.00 | 1/8 | 7 | -14.72% | +4.03% |
| 新興題材：MoneyDJ | 0.00 | 0/1 | 1 | -2.24% | +9.00% |
| 記憶體與 HBM 供應鏈 | 0.00 | 0/2 | 2 | -20.02% | -19.45% |

### 方法調整建議

- 方向信心與股價大致正相關；維持目前方法，優先擴充樣本與資料源。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
| 2026-11-16 | -0.30 | -0.27 | +38.89% | 18 |
| 2026-11-17 | 0.44 | 0.39 | +80.00% | 15 |
| 2026-11-18 | 0.27 | -0.38 | +86.36% | 22 |
| 2026-11-19 | 0.20 | -0.23 | +69.57% | 23 |
| 2026-11-20 | -0.35 | -0.36 | +69.23% | 13 |
| 2026-11-21 | 0.04 | 0.04 | +65.00% | 20 |
| 2026-11-22 | -0.11 | 0.38 | +70.83% | 24 |
| 2026-11-23 | 0.26 | -0.36 | 0.00% | 6 |
| 2026-11-24 | -0.41 | 0.30 | +3.70% | 27 |
| 2026-11-25 | 0.25 | 0.11 | +50.00% | 26 |
| 2026-11-26 | -0.31 | 0.08 | +36.36% | 22 |
| 2026-11-27 | 0.15 | 0.36 | +43.75% | 16 |
| 2026-11-28 | 0.24 | -0.67 | +15.38% | 13 |
| 2026-11-29 | 0.39 | -0.58 | +16.67% | 12 |

## 歷史回測摘要

- 回測日期：2026-11-29
- 近5日 3日相關：N/A
- 近5日 5日相關：N/A
- 同向比例：N/A
- 權重狀態：未調整

- 方向準確度：N/A
- 信心排序準確度：N/A
- 診斷：樣本不足

調整原因：近 5 日有效樣本 0 筆，低於 15 筆門檻，暫不調整權重。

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

摘要：綜合市場情緒 相關新聞集中在：台積電拉尾盤　台股選前量縮收漲156點 - 經濟日報；台股多空激戰3萬9！聯發科、台達電翻黑 台積電能扛住？ - 經濟日報；台股可以買了嗎？分析師點名必買這8檔 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | 0.00 | -2.24% | +9.00% | 2,180.00 | 2,480.00 | -12.10% | 不適用 | 98.27 | 22.19 | 586.89B TWD / 59.71% | 2026-11-01 |
| AMD 超微 | 新聞直接提及 | 0.00 | -17.74% | N/A | 424.54 | 516.10 | -17.74% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2454 聯發科 | 新聞直接提及 | 0.00 | -9.14% | +9.85% | 3,680.00 | 4,920.00 | -25.20% | 不適用 | 62.35 | 59.19 | 55.03B TWD / 5.77% | 2026-11-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 3 篇新聞命中。
- AMD：新聞直接提及「AMD」，共 2 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2454：新聞直接提及「聯發科」，共 1 篇新聞命中。

### 主要來源

- [台積電拉尾盤　台股選前量縮收漲156點 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE5UdTRiSlE3S0NQZWpucUFRZGplZEJHT2kwTDBVUUdiWVJZTGpIckpZU3pzOFctWGt3QlREMUtTMlY0QXZUVFFDM0VVRWtEVElJYTBjeFZYU1c0Z9IBX0FVX3lxTE5aUGl2NHlRYnN1V0xkLXh0YXFkMFdmVWU0Vlo0SUJFLVMxckppZWNyR2ZscWcxY1hqRlQwSUZlZERxYXRIck80SnhtMGMyQWNfREt1dUU4Rzc1NGtnSDJF?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 27 Nov 2026 06:00:45 GMT
- [台股多空激戰3萬9！聯發科、台達電翻黑 台積電能扛住？ - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1QQlNEWmRBVHN6OWs4THVIeF9NZzBZbUtDUG9XU0lQb0w1Tlh3VDR4OXQxdlBiVVBuN1MzTWtjWGdKLUZieS1CMmFLWUlvbC1xQ09vZTFJaEszd9IBX0FVX3lxTFBTSU43MDhDbDRnYnU0RzVqa2plMVpXSlBoby15dUlRWTFfSVRQUWlnR1B0bm96YmdOb3FXemtBQThzbWdCUnhYUEJDcDR2QlB6cm43aUR6MGNvbEk2ZGJN?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 27 Nov 2026 08:00:00 GMT
- [台股可以買了嗎？分析師點名必買這8檔 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1JX3h1RDctSHcxc1hNNUtHTUE5OUpJTGFsdDhVZ01QVjlfUTFDUGVnUC1raEE0OGRvOGdQZmdYdGdPcTEtVlhIVXM3UW5ZWUZmSW5JRnJRNk4yZ9IBX0FVX3lxTFBHNmxGZEdHSnFUcUw2TkJyVVY1LVZTaXhxUFFzbk45R3ZJQ2dPM2M4Tm03MmI2NVJTOXhWeHVwTWp6Tlpoa2dCdXZsVGhRbGVIYVNZQXBCTkN1NjRMNTdJ?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 27 Nov 2026 08:00:00 GMT

## 利率與成長股估值

摘要：利率與成長股估值 相關新聞集中在：AMD Shares Rebound 2% as Chip Stocks Rally, But Valuation Worries Linger After Erste Downgrade - BigGo Finance；AMD Rises 4% Despite Erste Group Downgrade on Valuation; Marvell Climbs 6%, Intel Gains 5% - 24/7 Wall St.；台股現在是「甜甜價」？多頭總司令張錫開示：台積電2年後拚5,000元、聯發科估值曝光- 證券 - 工商時報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| AMD 超微 | 新聞直接提及 | 0.00 | -17.74% | N/A | 424.54 | 516.10 | -17.74% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | -0.45 | -49.95% | +41.52% | 57.40 | 114.68 | -49.95% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | 0.00 | -2.24% | +9.00% | 2,180.00 | 2,480.00 | -12.10% | 不適用 | 98.27 | 22.19 | 586.89B TWD / 59.71% | 2026-11-01 |
| 2454 聯發科 | 新聞直接提及 | 0.00 | -9.14% | +9.85% | 3,680.00 | 4,920.00 | -25.20% | 不適用 | 62.35 | 59.19 | 55.03B TWD / 5.77% | 2026-11-01 |
| MSFT 微軟 | 產業/供應鏈推估 | 0.00 | +9.46% | +0.17% | 492.85 | 507.29 | -2.85% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- AMD：新聞直接提及「AMD」，共 2 篇新聞命中。 方向判斷命中詞：downgrade, rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 方向判斷命中詞：downgrade。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。

### 主要來源

- [AMD Shares Rebound 2% as Chip Stocks Rally, But Valuation Worries Linger After Erste Downgrade - BigGo Finance](https://news.google.com/rss/articles/CBMidkFVX3lxTFBFY2lwdUxPbWU2THNDNlh6enpGdlFVLVMxX2gwSWtyLUJxOWpzRlA1OERWMUtCU2VGVVJ1YXFheERIVnVsYi1JWVBIQVFfZmJyRkhhMHVpZElyc3NlVjA5emZZMThyRXFLSFhJcWFGR0FYdGV0bkE?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 27 Nov 2026 17:55:00 GMT
- [AMD Rises 4% Despite Erste Group Downgrade on Valuation; Marvell Climbs 6%, Intel Gains 5% - 24/7 Wall St.](https://news.google.com/rss/articles/CBMiyAFBVV95cUxQUTZqbXgxYXAtN1NPM3AyaGV2Z01KeWxfSkVxdU0tdUhlOWNjU04ydzM3c1FpLW1xZEdFbGhGU2VvckFPcjhUbGV0WTBuRFBnY1Vldm5rWF9XOFp0WnAtYlExYW5MWEtOWnhVUGpTM05yWTVHN01fczNYbnZEak9xVkJ4cmI3eEM1TndVSlNERjhpZ0NsWlh2QWJ1azVNWmd5cnZYemR0ZWYxZmVBbFJyaXJGUkhmTFdlelVtRlk2SUo1RGFlc3lnWA?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 27 Nov 2026 14:02:00 GMT
- [台股現在是「甜甜價」？多頭總司令張錫開示：台積電2年後拚5,000元、聯發科估值曝光- 證券 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTFA5U3ZicFJ1WUlhUU14YmlzcmctbFNkNXNEWk54b05MNWM0UjFmMmlJNm1jeFY1dFI0eU1PLWY3bTliNnlXUE01NGZmX1pFOF9FcmtjRnIyUmtvdGg2R0lN?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 28 Nov 2026 00:35:00 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：黃仁勳回歸定心針！大咖法人欽點「5檔水冷散熱股」 奇鋐在內、目標價一次看 - FTNN新聞；黃仁勳回歸 這5家散熱台廠吃香 - 鏡週刊Mirror Media

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | +7.88% | +27.21% | 2,805.00 | 3,435.00 | -18.34% | 不適用 | 90.78 | 31.01 | 22.10B TWD / 34.35% | 2026-11-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐、散熱」，共 2 篇新聞命中。 同時符合主題標籤：thermal。

### 主要來源

- [黃仁勳回歸定心針！大咖法人欽點「5檔水冷散熱股」 奇鋐在內、目標價一次看 - FTNN新聞](https://news.google.com/rss/articles/CBMiS0FVX3lxTFBMWEpwejgtdUYzMV9Yb1RUY2dkUHhmeTZyR3RHSEJlWEhnVWR0MF9fVEF3d0FVc2l6cHBQUGdoOGhlTklpLWpFUjdJOA?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 28 Nov 2026 14:45:00 GMT
- [黃仁勳回歸 這5家散熱台廠吃香 - 鏡週刊Mirror Media](https://news.google.com/rss/articles/CBMiXEFVX3lxTE5LVEVlVnAxZHpzZjRRZkhxNXJDaHhCUkZHX2dtREt0T01mVG5aX2RtbkRwdkhoREY5QjZIWHYzaFFEM1huZFdDZHVVUGVueWFqQjRINHdDdUpzNUll?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 27 Nov 2026 07:26:00 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：陸先進半導體技術落後10年 - 工商時報；Chinese chip stocks notch biggest ever one-day gains as Beijing signals broader market support - CNBC

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 產業/供應鏈推估 | 0.00 | -49.95% | +41.52% | 57.40 | 114.68 | -49.95% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | -2.24% | +9.00% | 2,180.00 | 2,480.00 | -12.10% | 不適用 | 98.27 | 22.19 | 586.89B TWD / 59.71% | 2026-11-01 |
| 2303 聯電 | 產業/供應鏈推估 | 0.00 | -9.89% | +8.97% | 87.50 | 164.50 | -46.81% | 不適用 | 6.80 | 12.92 | 25.20B TWD / 18.33% | 2026-11-01 |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -34.11% | -25.04% | 150.49 | 228.38 | -34.11% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | -17.74% | N/A | 424.54 | 516.10 | -17.74% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | 0.00 | -33.37% | N/A | 646.95 | 971.00 | -33.37% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | 0.00 | -6.67% | -19.45% | 94.39 | 291.88 | -67.66% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | -11.06% | -19.76% | 312.34 | 446.77 | -30.09% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 CPU, server CPU, x86, foundry；其中 1 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, chip, foundry；其中 1 篇新聞出現相關標籤。
- 2303：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, foundry, chip；其中 1 篇新聞出現相關標籤。

### 主要來源

- [陸先進半導體技術落後10年 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5IajYxR1RUUFJZQ1d5dmVvOXB1Q2N2X3FmMm4tanF5amd6Y1hnZGFENFRCUG1tQWRWVm1qdG8xQzBsdHBOMTZ2ci1jZzViNkw4dG5vY2hwVWJJaTlCZ2Zv?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 28 Nov 2026 19:00:00 GMT
- [Chinese chip stocks notch biggest ever one-day gains as Beijing signals broader market support - CNBC](https://news.google.com/rss/articles/CBMigwFBVV95cUxNaUs2ZGhWWGZ4dmxhN1NMMUlJMTJsVXJXQ1RlT1g0NXdQanJVczJ5djBtaGtBajh4ekxnN0JKQjBjTzBHWDNmZXR3cVVnaGpnZW5Fb0R0dGJMa05oYm5oU3hFYkFTNWlMTFlNOHJVdU1CdUJnTVgtTWlaYmtuTUc5TjVtY9IBiAFBVV95cUxPQW92NkJ5MlkwUXJzdzBoYVY5Mzh3TFQ2VjFHN2txazJUc1gxVjVrSzlNWUQ5VVVtdVNwQzhsWjE5WFVVdHBITXpNbFdBY0ctSElyekNOLWNraW5odmxtZ3hCODJuZ1VVSUYwSHNwMmJya3FvU3NoakthQ0IzdTZoNGkyTWV3QktO?oc=5) - https://news.google.com/rss/search?q=site%3Acnbc.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 27 Nov 2026 10:07:47 GMT

## 關稅與供應鏈轉移

摘要：關稅與供應鏈轉移 相關新聞集中在：美擬對馬來西亞課最高18%關稅 學者估半導體投資影響有限 - 中央社 CNA；先進封裝成為 AI 瓶頸，供應鏈多元化趨勢為何？ - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| AAPL 蘋果 | 產業/供應鏈推估 | 0.00 | +14.89% | +28.58% | 358.54 | 358.54 | 0.00% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2317 鴻海 | 產業/供應鏈推估 | 0.00 | -3.31% | +4.29% | 219.00 | 289.00 | -24.22% | 不適用 | 16.57 | 13.25 | 1305.32B TWD / 45.73% | 2026-11-01 |

關聯理由（前 3）：
- AAPL：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 tariff, supply chain；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2317：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 supply chain, tariff；其中 0 篇新聞出現相關標籤。

### 主要來源

- [美擬對馬來西亞課最高18%關稅 學者估半導體投資影響有限 - 中央社 CNA](https://news.google.com/rss/articles/CBMiV0FVX3lxTE10MmtNWVl5Zm1YS1ZKU3ppenpDMVFyS2Y1X2wzZlVDc3ZtUVhfZTRBUGxNNWx0SVJZSVlFeVZ0RVJmbzJ1OVkxVXJabHh6QlZmekhtRVBuMA?oc=5) - https://news.google.com/rss/search?q=site%3Acna.com.tw%20%E8%B2%A1%E7%B6%93%20OR%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 27 Nov 2026 09:25:18 GMT
- [先進封裝成為 AI 瓶頸，供應鏈多元化趨勢為何？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMijgFBVV95cUxQM2VqWEJXYUJXMHZRLUowVXptQmRfS3ZjT3NfRmZTenFPWmc4Z0tpSDd4NHowWmNybnVxOEhMVk56NlAyWFlCR0NCekJISGIwNDlrWWZLT1hEZncyOVk1bHp3ZlN0SGRTWnhoNWF0emFVbkk5d21LeDU3dHBTSk9qOFl5WHRWRnc5Y1RtMzN3?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 28 Nov 2026 11:43:50 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：台股收盤／上漲156.27點收39,308.08點 台積電收2,180元漲1.63% | AI 人機協作 | 證券 - 經濟日報；Broadcom Makes More AI Money Than AMD—So Why Is AMD’s Stock Crushing It? - 24/7 Wall St.；AI 造成即時數據焦慮，現代領導者的核心能力變成「知道該忽略什麼」 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| AMD 超微 | 新聞直接提及 | +0.28 | -17.74% | N/A | 424.54 | 516.10 | -17.74% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | +0.28 | -2.24% | +9.00% | 2,180.00 | 2,480.00 | -12.10% | 背離 | 98.27 | 22.19 | 586.89B TWD / 59.71% | 2026-11-01 |
| AVGO 博通 | 新聞直接提及 | +0.27 | -11.06% | -19.76% | 312.34 | 446.77 | -30.09% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 產業/供應鏈推估 | +0.04 | -49.95% | +41.52% | 57.40 | 114.68 | -49.95% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | +0.03 | -34.11% | -25.04% | 150.49 | 228.38 | -34.11% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| MSFT 微軟 | 產業/供應鏈推估 | +0.04 | +9.46% | +0.17% | 492.85 | 507.29 | -2.85% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | +0.02 | -3.02% | +12.47% | 514.00 | 703.00 | -26.88% | 背離 | 17.55 | 29.51 | 88.62B TWD / 47.13% | 2026-11-01 |
| 2454 聯發科 | 產業/供應鏈推估 | +0.02 | -9.14% | +9.85% | 3,680.00 | 4,920.00 | -25.20% | 背離 | 62.35 | 59.19 | 55.03B TWD / 5.77% | 2026-11-01 |

關聯理由（前 3）：
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。 同時符合主題標籤：AI, GPU, datacenter, AI server。 方向判斷命中詞：record high。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。 同時符合主題標籤：AI, advanced packaging, CoWoS, AI server。 方向判斷命中詞：record high。
- AVGO：新聞直接提及「Broadcom」，共 1 篇新聞命中。 同時符合主題標籤：AI, datacenter。 方向判斷命中詞：record high。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [台股收盤／上漲156.27點收39,308.08點 台積電收2,180元漲1.63% | AI 人機協作 | 證券 - 經濟日報](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9OWC1MR3NZSG5QLVJiU0c2VXpnMWtKdEt6SEVMazdsWERjdDF3azcybDdOd2YyQmtDTS1jWkV4VnQ3UXFmbGNydGNJNzZzS1pHQ0dhSEtTbkpUUTA?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 27 Nov 2026 08:00:00 GMT
- [Broadcom Makes More AI Money Than AMD—So Why Is AMD’s Stock Crushing It? - 24/7 Wall St.](https://news.google.com/rss/articles/CBMitAFBVV95cUxOSVlVaEZQaUJpeFNkUWc0MEEyQ1dWUG5vSDdYY0NQSkVPeVJBS2o2X0NFM0JXcFg1NWlTRkQxZVdFb2tzN0wtZ09QWDVrWm40eEJTaVVmaUNPMFY2cXRhOFR1Ml93eE9oVWtJY2sxMkhQc3FJamJqX0ZQMGpCUkJsWlFsam5EZTR0VUNmeW1YWGNzNy1sWVZ2dzZoeUU3SWZ0X2kzbTNoRnpPeklIeTlidS01dnI?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 27 Nov 2026 12:15:00 GMT
- [AI 造成即時數據焦慮，現代領導者的核心能力變成「知道該忽略什麼」 - TechNews 科技新報](https://news.google.com/rss/articles/CBMijgFBVV95cUxOalBUN2szWUhDbnAyOWNDN0ZZNFdyd1JidWRZTlVRWmtqZFFBUVg2ZDVxdVN3OXpaV2Jsel9iRU9SOEo4WDY3YUhPb29mVVlYc0xsa19tOEZzTnVBWTFmZ3JqdkxfMlhuWmxRTUczYlFhN1hVX3d1LTV2TndCeDFYckplQzgydnF0RXNSbENR?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 29 Nov 2026 01:32:38 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：《台股盤後》選前觀望量縮小漲156點；本週飆漲9% - MoneyDJ；法人盤勢分析內容-台股 - MoneyDJ；美國汽、柴油價差擴大 背後原因為何？-台股 - MoneyDJ

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | +0.23 | -2.24% | +9.00% | 2,180.00 | 2,480.00 | -12.10% | 背離 | 98.27 | 22.19 | 586.89B TWD / 59.71% | 2026-11-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。

### 主要來源

- [《台股盤後》選前觀望量縮小漲156點；本週飆漲9% - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxOdWVrUzZzREV5d2FHanFzYmEzaDY2QXp5QXFsRjVxSXhfbzdZcTRudXI4TTN2TzRmdkhrUFUtUWlEbGRmNnZUdEtOMU5kVVRkWFo0Y0dYdUFpODJZcFdIQWFGaHphNElVUGREWnRSbDUxWVZLY3kyMW53OFB3bEpLR2JwQ3VpSlZET1RnNFYzSWVKUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 27 Nov 2026 07:53:00 GMT
- [法人盤勢分析內容-台股 - MoneyDJ](https://news.google.com/rss/articles/CBMikAFBVV95cUxNdFQ5ZGNaTTNxZml2eEkxYXZ3UmROaGNEYjNfck5jUXZKNmRjYlBFYy01eHhaV3Z6d2k1eTIwWTRvUldVUWlZdExjZnVMTGFrUGg0ZC1mMzF6U1pJSXNQMEF1S3B0OGx4T1RLaEo1emRMTlZ2TEd2VkVmMzhmeGFVbEF0Zms4VlRSNnZLaWZna0o?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 27 Nov 2026 01:00:37 GMT
- [美國汽、柴油價差擴大 背後原因為何？-台股 - MoneyDJ](https://news.google.com/rss/articles/CBMiigFBVV95cUxOR0o5UUJXVy1zR2p2WThGUE5FYzRBcGhEUEkyR29PSldSY01WZjhYZDk1a2tDRWNUNVhSVzRtMGxtY25PLXplOFVlLWNqUU81ZldEMEVGQkllMFMyVXJRU1ZMeVhKanJzSUc0bGI0cm9TZl9GTnRsWnU1X0N1aXRCM05PRE1jNzU2THc?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 27 Nov 2026 05:18:47 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：SanDisk Jumps 10% as Investors Return to Beaten-Down Memory Stocks; Micron and SK Hynix Rise 6% Despite TrendForce DRAM Warning - 24/7 Wall St.；Micron vs. SanDisk: Which Is the Better AI Stock to Buy for 2027? - TradingView；SanDisk Surges 16% as Memory Stocks Extend Their Rebound: Can SNDK Stock Blast Through $100 Before 2026 Ends? - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | +0.30 | -33.37% | N/A | 646.95 | 971.00 | -33.37% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | +0.30 | -6.67% | -19.45% | 94.39 | 291.88 | -67.66% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -34.11% | -25.04% | 150.49 | 228.38 | -34.11% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、memory」，共 4 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：boost, growth, surges。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk、SNDK」，共 3 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：surges。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 HBM；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [SanDisk Jumps 10% as Investors Return to Beaten-Down Memory Stocks; Micron and SK Hynix Rise 6% Despite TrendForce DRAM Warning - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi_AFBVV95cUxPYXc1djBnUlNucXVkS1RSVHM3bngxaVo4MXFTMHNKZVdsbzNyZlJULVphMlZRZlFwUngwd3Y1aVRNcDRoNzRTU1NyR2JfVk9jWHA2Qk9iTFBtNkdWQlRLaGpxTmV0WFJNczgxT2xSMTc5aGl1Tzhvdi1laHJRdGM3RVNReEE1aFVTQVVFWDRaaW5DYkpjZHoxRWFBMTktZU5BV3NmSVVaSlI3X284X01jWkg1bjB2WEFpTEo4TzdHOVJLbUNfVkM2UmJyeEhxMm0xRVhjaE9tdUdSWHhrVDRlbWlIZXJuZ0dLYWViaWhzNkRXRFRnT1c3UzZqOHQ?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 27 Nov 2026 13:58:00 GMT
- [Micron vs. SanDisk: Which Is the Better AI Stock to Buy for 2027? - TradingView](https://news.google.com/rss/articles/CBMivwFBVV95cUxObXNUNmhjMWtnTndOSUpVMmZibFpzZ1hYUFpraHBFU0xYWkpUcUxBWHdEYU96ZDE0TDZHdGVFWnBwUGVIWHN6ZXd0c2ZROGE4MjVhbVJFTDZLbUFqaEZwblVIYUlDLWRseWY1Z1JzSk9vcW1hRmdMblFLRnBtMmRrb2dUc3EyM2c1Qm5XZTFiclBXbkpielZBYk90bVRBQW1CcHh0aXNrZkNWWFItN0FjOU1ZQ3lGMVJ0WGJYTnhLaw?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 27 Nov 2026 11:18:15 GMT
- [SanDisk Surges 16% as Memory Stocks Extend Their Rebound: Can SNDK Stock Blast Through $100 Before 2026 Ends? - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi4wFBVV95cUxNOVVJTXhGXzlncXpRajFLb0JFZ2NVMlNFNEd2QV9BOThkcHoyTmFWY0ltamlYXy1Zci1tcUtwN1NrajFoNFBBTHN3VXRidjV0bzEwdktSZ0ZpRC0zbUNhenJCNVl2cjF5VTUxN0RpdzZkeDFqR0VRaDdfenFDZE9ENUtFOUptbFhfVEV2cEdEMi1PLW5fVUZCdHdjb1Z4b2NFYVdIdExvY3h2RHZIMkYxZHhwbW9xZHZFWWp0Qko1c1NkY2U3NXdRanJjc2RuZUJVWkxhM19PQkQ4QlkwVW5FVFN6OA?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 27 Nov 2026 18:03:00 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
