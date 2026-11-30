# 每日股市熱門話題分析 - 2026-11-30

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **綜合市場情緒**｜中性｜熱度 32｜市場確認 N/A｜同向 0/0
2. **散熱與液冷供應鏈**｜正向｜熱度 2｜市場確認 93.64｜同向 1/1
3. **利率與成長股估值**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
4. **半導體與晶片供應鏈**｜中性｜熱度 6｜市場確認 N/A｜同向 0/0
5. **新興題材：5檔水冷散熱**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：N/A（樣本 1）
- 5日相關係數：N/A（樣本 1）
- 同向比例：1/1

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 綜合市場情緒 | N/A | 0/0 | 0 | N/A | N/A |
| 散熱與液冷供應鏈 | 93.64 | 1/1 | 0 | +7.88% | +27.21% |
| 利率與成長股估值 | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：5檔水冷散熱 | N/A | 0/0 | 0 | N/A | N/A |
| AI 伺服器與資料中心 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：出口需求 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 有效樣本少於 10，先累積多日資料；目前不做大幅調參。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-11-30 | N/A | N/A | +100.00% | 1 |

## 歷史回測摘要

- 回測日期：2026-11-30
- 近5日 3日相關：-0.81
- 近5日 5日相關：0.49
- 同向比例：+12.50%
- 權重狀態：未調整

- 方向準確度：+12.50%
- 信心排序準確度：-0.81
- 診斷：方向與信心皆需修正

調整原因：近 5 日有效樣本 8 筆，低於 15 筆門檻，暫不調整權重。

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

摘要：綜合市場情緒 相關新聞集中在：外資狂賣卻沒撤出台股？金管會彭金隆揭一關鍵指標 - 經濟日報；台股拚甩尾衝刺年終行情 短線挑戰「黃仁勳辭職壓力區」43,500點 - 經濟日報；台股早盤勁揚逾1300點重返4萬點　台積電漲50元 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -34.11% | -25.04% | 150.49 | 228.38 | -34.11% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | 0.00 | -2.24% | +9.00% | 2,225.00 | 2,480.00 | -10.28% | 不適用 | 98.27 | 22.19 | 586.89B TWD / 59.71% | 2026-11-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。

### 主要來源

- [外資狂賣卻沒撤出台股？金管會彭金隆揭一關鍵指標 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE80cEpaSWIzZWZjMmRoOV9RaHg5MTdDczN5ZWNHUlZFNm5yQXNONnR6anJpaEdIbzB2QU9sZnVaMGItbldEUkV4OEZjMzdVV0ptZEJSTUFXbkE0QdIBX0FVX3lxTE9semhfZ0QtMnhoVEY5dHhQdExXeUhfNlV0YVE3MzdTZjRRU1Y5aDR2VjEzUW9TSHBLOTk3NkxJTU9PcmZqeVNRUDRrdjlnUUJBRXpEZ2IzT0FkNWN3N3FN?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 30 Nov 2026 02:12:11 GMT
- [台股拚甩尾衝刺年終行情 短線挑戰「黃仁勳辭職壓力區」43,500點 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTFBTVUdXSno1d25ZTzF6UnBrQzJNbExhaXRNUjNGdHBNN2VzM2wxR25aY2JPR1dMYW1SMnBsRmkzNjFnZXFVZTRXczk0X1JrcDMtNVpDSmJ4Vk9vd9IBX0FVX3lxTE1uNlg2UGJLOHN5cDJDMHBDTXBKcnpQS2cwTjU0V2ZWMUhXaVVJUnE3bTZZT2RYcDhCRGd1clhwT0Y5ZE9EQVFjZkMxVUZpSkk2OHRCbjJrNlFxS2VEaVR3?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 29 Nov 2026 17:26:58 GMT
- [台股早盤勁揚逾1300點重返4萬點　台積電漲50元 - 經濟日報](https://news.google.com/rss/articles/CBMie0FVX3lxTE4xM1dac3Y0Q3ZhMk1oZDRLU2JKVGE3OUZqbTNfbmFVVjQ2aDBUUzJBRFliR3ZYVm9MVXVJVGw1SE9RU1VrV3BvNWxiZnYyUU9oOTgxNWdzSmtYQkhrV0tlcUZXVzVueUk1cHBIY2FQUkpPOC1vMm1WQTVhb9IBX0FVX3lxTE94VmhjVF85bkJKTmd0TlBNbzIzR2dUdXRja3JGVkpuMG5mY0J3VTFRS2swSVV6TjJCODljQTMydnpwUzk5Sm9HVjBfTzlKSVIxenFPMWxZRVhRMWRwQjhr?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 30 Nov 2026 01:21:25 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：Vera Rubin遞延也不怕？「奇鋐小金雞」水冷升級潮撐營運 第四季可望賺進2個股本 - Yahoo股市；黃仁勳回歸定心針！大咖法人欽點「5檔水冷散熱股」 奇鋐在內、目標價一次看 - FTNN新聞

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | +0.55 | +7.88% | +27.21% | 2,910.00 | 3,435.00 | -15.28% | 同向 | 90.78 | 31.01 | 22.10B TWD / 34.35% | 2026-11-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐」，共 2 篇新聞命中。 同時符合主題標籤：thermal。 方向判斷命中詞：升級。

### 主要來源

- [Vera Rubin遞延也不怕？「奇鋐小金雞」水冷升級潮撐營運 第四季可望賺進2個股本 - Yahoo股市](https://news.google.com/rss/articles/CBMivgNBVV95cUxPakY3MkktSExna2NmWUxqZU15MWJ3RUMzZ2RWd1R0X1c5dG55bzFTUEM2aDFvM01meTZGdXgzdTR0d0lfQ25NZER3QUYxSzZ5MTM5MWZvQ0w0VkxjMzROZzV5VU40TTNvLW4tejZpOE15eFJBRVBOMi1KZ2JLNjR6YXhXRFZtaXVyQmFQVS1YWk5mUXZ6MXR5UEdXbHk2WU92aERlaC1ITDVpbEFYcUtzOXdIUkNqc3JZMlRjbDMzbG1mVGViaC1fZ0JySGp2Nml2TUZZSDZHbWZ5UVhaWmZHVEhYZjduMzRkVlN5dlJXVTNEY3lvUkIyclZDQTFxaHdUS3llUDdJUGFEQkxhN3lUbU8wcFdaV0tJRmxWcGkzMGw0QnJ2RU9xZTlNSnJmZWlIRWphMklEeFRwYzJWUHUtcThoN2huLUJ6ZVYzdk1HYUROYnh1RTdINzZPemZuUWgwZzc0Z25JeEU5RkhPNG9MQVFnVmlNY0Y0bnJYT2Y0Z2F5T2lST0RhUjM5YTNPVFF6ZXA4SnIxTU1RcTFSdi1RUm9oZU5pdWlJWXFwYVY0WUhab0h3TDRkVmVfdERSdw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 29 Nov 2026 15:15:00 GMT
- [黃仁勳回歸定心針！大咖法人欽點「5檔水冷散熱股」 奇鋐在內、目標價一次看 - FTNN新聞](https://news.google.com/rss/articles/CBMiS0FVX3lxTFBMWEpwejgtdUYzMV9Yb1RUY2dkUHhmeTZyR3RHSEJlWEhnVWR0MF9fVEF3d0FVc2l6cHBQUGdoOGhlTklpLWpFUjdJOA?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 28 Nov 2026 14:45:00 GMT

## 利率與成長股估值

摘要：利率與成長股估值 相關新聞集中在：台股現在是「甜甜價」？多頭總司令張錫開示：台積電2年後拚5,000元、聯發科估值曝光- 證券 - 工商時報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | 0.00 | -2.24% | +9.00% | 2,225.00 | 2,480.00 | -10.28% | 不適用 | 98.27 | 22.19 | 586.89B TWD / 59.71% | 2026-11-01 |
| 2454 聯發科 | 新聞直接提及 | 0.00 | -9.14% | +9.85% | 3,865.00 | 4,920.00 | -21.44% | 不適用 | 62.35 | 59.19 | 55.03B TWD / 5.77% | 2026-11-01 |
| MSFT 微軟 | 產業/供應鏈推估 | 0.00 | +9.46% | +0.17% | 492.85 | 507.29 | -2.85% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。
- 2454：新聞直接提及「聯發科」，共 1 篇新聞命中。
- MSFT：產業/供應鏈推估：公司標籤符合「利率與成長股估值」關鍵字 rate cut；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [台股現在是「甜甜價」？多頭總司令張錫開示：台積電2年後拚5,000元、聯發科估值曝光- 證券 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTFA5U3ZicFJ1WUlhUU14YmlzcmctbFNkNXNEWk54b05MNWM0UjFmMmlJNm1jeFY1dFI0eU1PLWY3bTliNnlXUE01NGZmX1pFOF9FcmtjRnIyUmtvdGg2R0lN?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 28 Nov 2026 00:35:00 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：Intel (INTC) Expands Foundry Deal With A Major Cloud Customer - Yahoo Finance；半導體景氣尚未見頂？小摩：AI 需求支撐上行週期有望延續至 2028 年 - TechNews 科技新報；通報技術外流反遭中國逮捕！韓國半導體工程師遭羈押近三年 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -49.95% | +41.52% | 57.40 | 114.68 | -49.95% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | -2.24% | +9.00% | 2,225.00 | 2,480.00 | -10.28% | 不適用 | 98.27 | 22.19 | 586.89B TWD / 59.71% | 2026-11-01 |
| 2303 聯電 | 產業/供應鏈推估 | 0.00 | -9.89% | +8.97% | 90.30 | 164.50 | -45.11% | 不適用 | 6.80 | 12.92 | 25.20B TWD / 18.33% | 2026-11-01 |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -34.11% | -25.04% | 150.49 | 228.38 | -34.11% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | -17.74% | N/A | 424.54 | 516.10 | -17.74% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | 0.00 | -33.37% | N/A | 646.95 | 971.00 | -33.37% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | 0.00 | -6.67% | -19.45% | 94.39 | 291.88 | -67.66% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | -11.06% | -19.76% | 312.34 | 446.77 | -30.09% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, chip, foundry；其中 2 篇新聞出現相關標籤。
- 2303：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, foundry, chip；其中 2 篇新聞出現相關標籤。

### 主要來源

- [Intel (INTC) Expands Foundry Deal With A Major Cloud Customer - Yahoo Finance](https://news.google.com/rss/articles/CBMilwFBVV95cUxNZEJYS2otUnpjZVZDNWprOUhyUU5kOFRUWWNpem9XaHY1U3c1OHdGSER1V0Uta1g1MzBFUF9OOHNLRDlweXlBNExpOUJldUNIYkNiYkRWa3pmcHpxNjVES2pHV3V0bVY1VDliSlJuQWRMcWk0aGdueHk1QTNVd3VDU1BvcXFKNWtKWkpJa2lBdEoxczhSMmx3?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sat, 28 Nov 2026 13:08:53 GMT
- [半導體景氣尚未見頂？小摩：AI 需求支撐上行週期有望延續至 2028 年 - TechNews 科技新報](https://news.google.com/rss/articles/CBMimAFBVV95cUxOTmVoMTJBOVpXeEwzWW41bVFXVjFPRjFtQlRKYVJrX1JITl9YUXFmM1MwS0xSVU9pd05iNjZhdFI1c3Z1YVJkbXlxNktOWkxneEVFWEVxOE1jMm84ckM1Zm9xN0pKbGNZUzNCU0hzZEUyWXZFWHB5YmhIT0NCeGRKZmRwOUF1Wm91T29EaFg4aGNBTjRQMGphdw?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 29 Nov 2026 23:03:23 GMT
- [通報技術外流反遭中國逮捕！韓國半導體工程師遭羈押近三年 - TechNews 科技新報](https://news.google.com/rss/articles/CBMitwFBVV95cUxPVUpPQ3lPbWZrdzBxQ0swNkZHVHNIWVpDYnY3dllEbjB4RGZtam1nanF4c2pOM2xEQndva3ZyaTNXcmRpenBodGJhRkJSNk54U1E0Y19hQkEzZW5nREM5Qlp6QVZ2NU5sOE9xRUdrRURidF9lcFZqQ1NZcjgybkFLQ1F5YVRRR18wVTB2clppUkV1ZVNSN2YtaERnYVVMV1J4TzRlMFpyVkctVm5sVUxpelo3cW1MRzA?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 29 Nov 2026 23:30:20 GMT

## 新興題材：5檔水冷散熱

摘要：新興題材：5檔水冷散熱 相關新聞集中在：黃仁勳回歸定心針！大咖法人欽點「5檔水冷散熱股」 奇鋐在內、目標價一次看 - FTNN新聞

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | +7.88% | +27.21% | 2,910.00 | 3,435.00 | -15.28% | 不適用 | 90.78 | 31.01 | 22.10B TWD / 34.35% | 2026-11-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐」，共 1 篇新聞命中。

### 主要來源

- [黃仁勳回歸定心針！大咖法人欽點「5檔水冷散熱股」 奇鋐在內、目標價一次看 - FTNN新聞](https://news.google.com/rss/articles/CBMiS0FVX3lxTFBMWEpwejgtdUYzMV9Yb1RUY2dkUHhmeTZyR3RHSEJlWEhnVWR0MF9fVEF3d0FVc2l6cHBQUGdoOGhlTklpLWpFUjdJOA?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 28 Nov 2026 14:45:00 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：AI 代理苦於「失憶」，Graphon 獲 3,500 萬美元投資打造持久記憶 - TechNews 科技新報；半導體景氣尚未見頂？小摩：AI 需求支撐上行週期有望延續至 2028 年 - TechNews 科技新報；企業急砍 AI 預算卻替員工跳槽買單？調查揭 61% 上班族拿公司訂閱處理私事 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 產業/供應鏈推估 | 0.00 | -49.95% | +41.52% | 57.40 | 114.68 | -49.95% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -34.11% | -25.04% | 150.49 | 228.38 | -34.11% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | -17.74% | N/A | 424.54 | 516.10 | -17.74% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | -2.24% | +9.00% | 2,225.00 | 2,480.00 | -10.28% | 不適用 | 98.27 | 22.19 | 586.89B TWD / 59.71% | 2026-11-01 |
| MSFT 微軟 | 產業/供應鏈推估 | 0.00 | +9.46% | +0.17% | 492.85 | 507.29 | -2.85% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | -11.06% | -19.76% | 312.34 | 446.77 | -30.09% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | 0.00 | -3.02% | +12.47% | 550.00 | 703.00 | -21.76% | 不適用 | 17.55 | 29.51 | 88.62B TWD / 47.13% | 2026-11-01 |
| 2454 聯發科 | 產業/供應鏈推估 | 0.00 | -9.14% | +9.85% | 3,865.00 | 4,920.00 | -21.44% | 不適用 | 62.35 | 59.19 | 55.03B TWD / 5.77% | 2026-11-01 |

關聯理由（前 3）：
- INTC：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, CPU, server CPU, x86；其中 6 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, artificial intelligence, GPU, datacenter；其中 6 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, GPU, datacenter, AI server；其中 6 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AI 代理苦於「失憶」，Graphon 獲 3,500 萬美元投資打造持久記憶 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiqwFBVV95cUxPdW80YzdjX2M1QVg3eUgwQ0hEZ3NLVnFqUHhndnZlQnpZOF83QkdiWm1zTC1DTG1lYmtydl9YUHFCR3d6QzJqQ2UzVG9pektJemxhcnhycV9BOERFVE96YXlnWnFjdGhWUGx1bWRkRHpFVjVXbGNCWHJ2NXVSOFBJd19yalVvdnVfS3pUd1lDQzY1QmRRSDhkWGFWNTRTeGRSZV9TaDM2Z3ZfbFE?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 29 Nov 2026 23:28:23 GMT
- [半導體景氣尚未見頂？小摩：AI 需求支撐上行週期有望延續至 2028 年 - TechNews 科技新報](https://news.google.com/rss/articles/CBMimAFBVV95cUxOTmVoMTJBOVpXeEwzWW41bVFXVjFPRjFtQlRKYVJrX1JITl9YUXFmM1MwS0xSVU9pd05iNjZhdFI1c3Z1YVJkbXlxNktOWkxneEVFWEVxOE1jMm84ckM1Zm9xN0pKbGNZUzNCU0hzZEUyWXZFWHB5YmhIT0NCeGRKZmRwOUF1Wm91T29EaFg4aGNBTjRQMGphdw?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 29 Nov 2026 23:03:23 GMT
- [企業急砍 AI 預算卻替員工跳槽買單？調查揭 61% 上班族拿公司訂閱處理私事 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiowFBVV95cUxNR09DM0d6Z0tfVkpkMHlsNmVGN1FIYUk3R092bThLanE0Z3pwOUxMdncyS3VrdXQ2SDNIbmk5SnJkRXhMWEFPT051TG1zUjlmNUpKV2lKY1QwdVUxYUVqNS1xWWpOZmNqdlRvLU5YZnJwNGM5aXNweEFSSEFtTG14cVJJMkZKSVo4TVc0bDlGdVFOcXN3OWFoR1pCdm9MWTk1ZXYw?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 29 Nov 2026 23:42:54 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：《強勢台股特報》南亞科、兆赫、世芯-KY、裕慶-KY等20檔 - MoneyDJ；國票證券：台股須提防震盪擴大之風險- 新聞 - MoneyDJ；統一證券：台股盤勢處於震盪築底階段- 新聞 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [《強勢台股特報》南亞科、兆赫、世芯-KY、裕慶-KY等20檔 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxOSDVDZnF0SEJWWUJBVnA1VG1KcS01UGQ3ZmlBQnhubEJZRTlWcVM0MEZ2bW55NjNhSi1qc0NTZHJodWpMdnV6QU5Xb21zd2VzRVcxYWdURkdwZGRLY2RWeEN0bG1aX054SjFySDJDd3RkeDRXMzVoVjh3cUNfVW8xeXE2VVpGbWdtNDJxRjBuNXY3QQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 30 Nov 2026 01:10:00 GMT
- [國票證券：台股須提防震盪擴大之風險- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxOTkRXa1EyZXZuNkEwcE1zQ1RNS0RXdmlTRGVPb1pQbkhLaW5fSFFlVDlYRXFqRkdNbnBlb1h4RTRxZjBpcll2VVhrdEVSeUQyVkJuNy1iMk5SdFB5am1oQUN2dGxnUl9OTHJsanV5SHpka0RnOVlhaDRscUFqRGlJc3VjT05aUFkxV3E3Y1Z0YXZndw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 30 Nov 2026 00:59:00 GMT
- [統一證券：台股盤勢處於震盪築底階段- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxNVjI2SE9BTTRMdEdJMS1lYmo2dUs0QWtEaUZHdXc5Vy1KTFgyaHZGQnVnV2djazVWbWZBeFcydkhWZ0w4cEIxZ0ltcVB2X1o1bDdoN0ZhcWI5Q0tHMkFmSi0tOWU0NTU3NmtGRUNHcjFHN2lHeW9jWWxncW5sbXBjVUZtbjlxbnZrNzZtcF9uZTBEUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 30 Nov 2026 00:59:00 GMT

## 新興題材：出口需求

摘要：新興題材：出口需求 相關新聞集中在：《農產品》出口需求穩健 CBOT黃豆上漲1.8%-台股 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [《農產品》出口需求穩健 CBOT黃豆上漲1.8%-台股 - MoneyDJ](https://news.google.com/rss/articles/CBMiigFBVV95cUxQLWxPVXBmT25nMUh4cDh3TXphVWZrNTVwb3pLcWFHUUpVYzZPeU40YnRZZkVKLWRpcmUyMXhQZDNEcjJLQ2RkY3pXNFBmdTQxNnI3OEwxejQyOW82d3VQRzJfa1pfcmswdXdCQXlLY01xX2hENUxPQkJKamNtazRaN3hRY3c2MnRUNGc?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 29 Nov 2026 22:35:17 GMT

## 資料缺口與需人工確認

- Google News 財經來源抓取失敗：site:cna.com.tw 財經 OR 證券 OR 台股 OR 半導體 OR 公司，原因：HTTP Error 429: Too Many Requests
- Google News 財經來源抓取失敗：site:news.cnyes.com 台股 OR 個股 OR 美股 OR 半導體 OR 財報 OR 營收，原因：HTTP Error 429: Too Many Requests
- Google News 財經來源抓取失敗：site:tpex.org.tw 上櫃 OR 興櫃 OR 注意股票 OR 公告，原因：HTTP Error 429: Too Many Requests
- RSS 抓取失敗：https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en，原因：HTTP Error 429: Too Many Requests
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
