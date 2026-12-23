# 每日股市熱門話題分析 - 2026-12-23

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **半導體與晶片供應鏈**｜負向｜熱度 17｜市場確認 51.47｜同向 3/8
2. **AI 伺服器與資料中心**｜負向｜熱度 12｜市場確認 46.70｜同向 3/8
3. **新興題材：2027年電源與散熱**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
4. **記憶體與 HBM 供應鏈**｜正向｜熱度 10｜市場確認 0.00｜同向 1/4
5. **散熱與液冷供應鏈**｜正向｜熱度 3｜市場確認 0.00｜同向 0/2

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.05（樣本 24）
- 5日相關係數：-0.26（樣本 19）
- 同向比例：7/24

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 半導體與晶片供應鏈 | 51.47 | 3/8 | 3 | +8.41% | -2.07% |
| AI 伺服器與資料中心 | 46.70 | 3/8 | 4 | +6.82% | -5.14% |
| 新興題材：2027年電源與散熱 | N/A | 0/0 | 0 | N/A | N/A |
| 記憶體與 HBM 供應鏈 | 0.00 | 1/4 | 2 | -13.72% | +15.62% |
| 散熱與液冷供應鏈 | 0.00 | 0/2 | 2 | -22.79% | +15.52% |
| 關稅與供應鏈轉移 | 0.00 | 0/1 | 1 | -34.06% | -38.88% |
| 新興題材：完整台廠供應鏈 | 0.00 | 0/1 | 1 | -34.06% | -38.88% |
| 綜合市場情緒 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 相關性偏弱；應提高同向價格確認權重，降低泛 AI、泛半導體等寬標籤推估權重。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-12-22 | -0.26 | -0.09 | +40.00% | 10 |
| 2026-12-23 | -0.05 | -0.26 | +29.17% | 24 |

## 歷史回測摘要

- 回測日期：2026-12-23
- 近5日 3日相關：-0.51
- 近5日 5日相關：-0.51
- 同向比例：+33.33%
- 權重狀態：未調整

- 方向準確度：+33.33%
- 信心排序準確度：-0.51
- 診斷：方向與信心皆需修正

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

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：Intel Falls 4% Despite China AI Chip Pledges as House Passes “Most Comprehensive Package of Export Controls” - TIKR.com；Why Is Intel Stock Down Today? Shares Slide 6% as Congress Sends China Chip Curbs to Trump - Around Prague；鈺祥深化半導體循環經濟布局獲ISO 59004查核肯認及臺灣精品金質獎| 金融理財 - 中央社好生活

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | -0.57 | -36.47% | +24.69% | 56.87 | 114.68 | -50.41% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | -0.03 | +2.63% | +7.25% | 2,105.00 | 2,480.00 | -15.12% | 背離 | 98.27 | N/A | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | -0.04 | -0.23% | +7.78% | 84.60 | 164.50 | -48.57% | 未明確 | 6.80 | N/A | 24.95B TWD / 17.50% | 2026-12-01 |
| NVDA 輝達 | 產業/供應鏈推估 | -0.04 | -34.06% | -38.88% | 134.93 | 228.38 | -40.92% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | -0.02 | +1.05% | N/A | 475.64 | 516.10 | -7.84% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | -0.04 | -19.28% | N/A | 773.91 | 971.00 | -20.30% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | -0.03 | -0.17% | +6.55% | 91.85 | 291.88 | -68.53% | 未明確 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | -0.02 | +19.28% | +5.02% | 388.94 | 446.77 | -12.94% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 2 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, chip, foundry；其中 3 篇新聞出現相關標籤。 方向判斷命中詞：falls。
- 2303：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, foundry, chip；其中 3 篇新聞出現相關標籤。 方向判斷命中詞：falls。

### 主要來源

- [Intel Falls 4% Despite China AI Chip Pledges as House Passes “Most Comprehensive Package of Export Controls” - TIKR.com](https://news.google.com/rss/articles/CBMiywFBVV95cUxNaW0xdFU5TFVVd2Z4cGRDWHA3cDdkUVB2S00taF9HeWZfMFZGb0NTWUZWakJOOUFVbjJLbmtSbFViOVlUUGRhZEpUTUJUdFRxQUFzTkpSb19XR2I2amY1UkdsRkhpb2pEM2F2SzZITThPTnVzVFY2Q2UwQ3RpZUhMTUdOLUllaTZlQVJabk40Z0c4MENVUU5zZU9DNDVYcGhqMHREZnJXX3RHbldkbEM4MllxTm5TenFvdWVNVUJWcnRsMlg3MjA1aW9vUQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 22 Dec 2026 23:38:28 GMT
- [Why Is Intel Stock Down Today? Shares Slide 6% as Congress Sends China Chip Curbs to Trump - Around Prague](https://news.google.com/rss/articles/CBMitAFBVV95cUxQdEE3ZkloNl9UTUJCaUlHaDlvVzNqcFBqMHA1QnpDTFlOOVpuYU00VEd5RmtJd25sY2V0ZWhMVW5yU1YwSk55RkY2WWhtWUx5a0N5V0xRQWU1QkppY1hycGNPanlLOE1WM2YwS0lMR2dWTFVweWJXWTZJckc0VWVmYkUwVTB3d2N2aXFPUWZRa3NHUzRMWjVFaDhkcWphZ2hCN21oa3FFdWM3TjBremZ3SDEwdWQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 22 Dec 2026 16:50:30 GMT
- [鈺祥深化半導體循環經濟布局獲ISO 59004查核肯認及臺灣精品金質獎| 金融理財 - 中央社好生活](https://news.google.com/rss/articles/CBMiZEFVX3lxTFAzZGNJazRtOTlhc3JMczNrRWZUeDJOTlNUcGN6TUhDSV9VNVBSZXVJbVphRk52UDZKZjBHMVdnamZaZDlOT0hLa0d3RUE2RXpTOGFHVkJDYzFkSk9XX1UycGxsNmg?oc=5) - https://news.google.com/rss/search?q=site%3Acna.com.tw%20%E8%B2%A1%E7%B6%93%20OR%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 22 Dec 2026 10:57:00 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：Intel Falls 4% Despite China AI Chip Pledges as House Passes “Most Comprehensive Package of Export Controls” - TIKR.com；AI 旺 全球半導體銷售額破紀錄、連 6 個月「倍增」 - TechNews 科技新報；Anthropic AI agents lied, cheated more than company knew, independent evaluator says - Reuters

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | -0.54 | -36.47% | +24.69% | 56.87 | 114.68 | -50.41% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | -0.06 | -34.06% | -38.88% | 134.93 | 228.38 | -40.92% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | -0.03 | +1.05% | N/A | 475.64 | 516.10 | -7.84% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | -0.03 | +2.63% | +7.25% | 2,105.00 | 2,480.00 | -15.12% | 背離 | 98.27 | N/A | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | -0.04 | -9.54% | +16.85% | 458.91 | 507.29 | -9.54% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | -0.02 | +19.28% | +5.02% | 388.94 | 446.77 | -12.94% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | -0.03 | -0.75% | +9.84% | 513.00 | 703.00 | -27.03% | 未明確 | 17.55 | N/A | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | -0.02 | +3.32% | +11.18% | 3,595.00 | 4,920.00 | -26.93% | 背離 | 62.35 | N/A | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。 方向判斷命中詞：falls, risk。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, artificial intelligence, GPU, datacenter；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：falls, risk。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, GPU, datacenter, AI server；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：falls, risk。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel Falls 4% Despite China AI Chip Pledges as House Passes “Most Comprehensive Package of Export Controls” - TIKR.com](https://news.google.com/rss/articles/CBMiywFBVV95cUxNaW0xdFU5TFVVd2Z4cGRDWHA3cDdkUVB2S00taF9HeWZfMFZGb0NTWUZWakJOOUFVbjJLbmtSbFViOVlUUGRhZEpUTUJUdFRxQUFzTkpSb19XR2I2amY1UkdsRkhpb2pEM2F2SzZITThPTnVzVFY2Q2UwQ3RpZUhMTUdOLUllaTZlQVJabk40Z0c4MENVUU5zZU9DNDVYcGhqMHREZnJXX3RHbldkbEM4MllxTm5TenFvdWVNVUJWcnRsMlg3MjA1aW9vUQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 22 Dec 2026 23:38:28 GMT
- [AI 旺 全球半導體銷售額破紀錄、連 6 個月「倍增」 - TechNews 科技新報](https://news.google.com/rss/articles/CBMingFBVV95cUxPQlIyRUdBRk1uVXU1MEdrcUhJa3lXZkg0MG9zQzQ4MElTWkYwc2d0SEgyZ2xJTXdSUDhRSGR0ZVZyYzBZSmM5cFhCM1Q0c1ZEY0I5RzlmYkhYdlpwOWNrU2Y5azlXN2hjY1BVbHIyREpVSG0zbVFlNnRKQUZJcWNmLTVnTVBkVWkwSnIwZG9abmlkd0VVRjNXS004bkJ4UQ?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 23 Dec 2026 00:27:06 GMT
- [Anthropic AI agents lied, cheated more than company knew, independent evaluator says - Reuters](https://news.google.com/rss/articles/CBMiwgFBVV95cUxQTWhmYTZZeUxzYmVBd3lhVFJYS0I5QWNJcmFCeHlleWg2NXpSbzZsUmE4ZEJ3c2VlYmJXaXpMSmxXUy16T0RJSkh0YXBjdkJGcE5kREFjc2JKbGtLU2dCSTVYdFBldVFVdE94TERBZGhYZk1Ia3BNQkN5SklBM1FkQ1gwcjRRT3NGa0E1czYyYUFnX1ZJYU05Mks5Wk9INnNnczdKU05qdzFvYm1mN29STHJJLURWeG56b1p0dWVsWERNZw?oc=5) - https://news.google.com/rss/search?q=site%3Areuters.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 22 Dec 2026 21:06:29 GMT

## 新興題材：2027年電源與散熱

摘要：新興題材：2027年電源與散熱 相關新聞集中在：2027年電源與散熱產業趨勢：高壓供電、液冷成關鍵 - TVBS新聞

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -9.11% | +6.35% | 2,235.00 | 3,435.00 | -34.93% | 不適用 | 90.78 | N/A | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「散熱」，共 1 篇新聞命中。

### 主要來源

- [2027年電源與散熱產業趨勢：高壓供電、液冷成關鍵 - TVBS新聞](https://news.google.com/rss/articles/CBMiTkFVX3lxTE1zYV9FVHZrTTl2YnR4YWFPU1BzWWRHQmpVb2FJQ3VHQmtZcWJkdnkyUlVtV2VQVjZ2a1k4dXZvWmJRUTQ4eW82NVBNTDVldw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 22 Dec 2026 08:07:00 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：台股早盤跌逾200點失守五日線！高價股一片綠油油 記憶體逆勢抗跌 - 經濟日報；Which Heavily Traded Chip Name Offers the Most Earnings Power Among Micron (NASDAQ:MU), AMD (NASDAQ:AMD) and Intel (NASDAQ:INTC)? - Kalkine；Micron Turned $10,000 Into $95,000 in 5 Years. Sandisk Just Lost 54% in 3 Months - Yahoo Finance

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | +0.28 | -19.28% | N/A | 773.91 | 971.00 | -20.30% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | +0.43 | -0.17% | +6.55% | 91.85 | 291.88 | -68.53% | 未明確 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | +0.42 | +1.05% | N/A | 475.64 | 516.10 | -7.84% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | +0.21 | -36.47% | +24.69% | 56.87 | 114.68 | -50.41% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -34.06% | -38.88% | 134.93 | 228.38 | -40.92% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「MU、Micron、memory」，共 5 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk」，共 4 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [台股早盤跌逾200點失守五日線！高價股一片綠油油 記憶體逆勢抗跌 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE15Skl5dTlZNjU3dXdYb2paMGR3Qk5GOEhCakdteXJ1bEg4NGhnT2IzM3k4TnFfRG9YVmg4SUYxeVZ3ZVFiRktrWlYwWnZSdmRpbV82WEJMOHJZZ9IBX0FVX3lxTE5ORWM0bkNZcHg4bFlZVF80Mmd4TFZsak51ME9CSG1xZUNWOEJDVE9lb0JsM2VMektHcGRYbVJQN095aGlPeFZpNWhtdnNOLVhxSXpCV0RrcXZiY1FKS1Zn?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 22 Dec 2026 09:00:00 GMT
- [Which Heavily Traded Chip Name Offers the Most Earnings Power Among Micron (NASDAQ:MU), AMD (NASDAQ:AMD) and Intel (NASDAQ:INTC)? - Kalkine](https://news.google.com/rss/articles/CBMi7gFBVV95cUxQeC10c3VITVFaRWp5UlNaNzhIWmR4bzZpeFowYV9qbm5HOHpEWm12QnN4VnNpRTI1dlVvWjNqN0RwbnJ1ZkFUd05fVm9GSDlJZjB0Ny0xaDdoWkRINkgxY3RJYmtJakp6em9QOHFFSjFabTFuOUpvUHY4MVJWR05NZ1FSOFE1c1NkLUNnWGJxWmJBT0l2aDRJb1VadUF6SGo5amhLQjJKVEEzeTZzSE5ndHZZQmtCNFdBcWZva285OGZnQ3lUMnlEbUVsLTFWdU5UMmpqU0sxUlNITXhnRlM0SGlueGttWU9SdmpEZGVB?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 22 Dec 2026 17:43:00 GMT
- [Micron Turned $10,000 Into $95,000 in 5 Years. Sandisk Just Lost 54% in 3 Months - Yahoo Finance](https://news.google.com/rss/articles/CBMikgFBVV95cUxOVjRzU0NBN1ltUzdqdzN5eXBLWFV1aTF6NFlkZ1V0M0VqTVpPSFVUb2lEcWpReFByanlxM29nWDRkWHZXSUgzTkpRTEZpZW9RVEV5ZWtyUmhOUlozeXhZaEFJT2JTNGJEZjRCVmprSmNCekNxQW05cHBoMzM5dWdrSkdjMWtWb1A4N083OWdlOU5lQQ?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 21 Dec 2026 13:45:31 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：Intel Slides 6% as Congress Sends Sweeping China Chip Curbs to Trump, Cooling a Rally That Has Lifted the Stock 54% This Year - 24/7 Wall St.；散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報；2027年電源與散熱產業趨勢：高壓供電、液冷成關鍵 - TVBS新聞

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | +0.26 | -9.11% | +6.35% | 2,235.00 | 3,435.00 | -34.93% | 背離 | 90.78 | N/A | 24.13B TWD / 38.82% | 2026-12-01 |
| INTC 英特爾 | 新聞直接提及 | +0.21 | -36.47% | +24.69% | 56.87 | 114.68 | -50.41% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐、散熱」，共 2 篇新聞命中。 同時符合主題標籤：thermal。
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 方向判斷命中詞：rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel Slides 6% as Congress Sends Sweeping China Chip Curbs to Trump, Cooling a Rally That Has Lifted the Stock 54% This Year - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi-gFBVV95cUxPS0tGWW5FZGhrekk2WktudXNsS0hTMXpacjRmMHdSMFdsNTlBaS1rWnBXMTVUSllGNy04VTFBVFVqb2pNdk4wUmxPbE1RYUdRRXNyaHJLLWNmOTVXSE9WX2VFRVRTNzlTb1psR0tOalZxeG5IbWdHWEVJV0c4MEQwcDBjTUtzNFd4clQ5ak5JS1pKQnZUSzEwdXp1S0NIa1FLZlM1bHg4V0MxOHZqNUFDVk5qenhGWEd3YzR3ZTVDOGVjemJQS3FoVlNfVmJ0OGd0Qm9NcF8xSWdHX1JURXBPRGhBbV9NVGhxeWYybENRWGlXa1E1R0wza0pn?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 22 Dec 2026 15:06:00 GMT
- [散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE04UXU3RGRUUnBBVElIbVBGZWozMUxfTzNsbE50ejYzRE1pUTJBQ0FNWS03VjRSYlZrUWkzSXhuNHhFQl9teWs5YTJ4QUU4ck1MZ0NneEk3XzF3UdIBX0FVX3lxTE5tclh3dXNNWDhDMnNiYmMyRW1DRFJwZUt6ZlZXMmdEYlhoQU9VR1pSeTVrVUpVT2FWOE1idEkxdXRhYTYyYVpMcnRwaWQ4NGpmRUNTREJUQ2UwNU01N0pF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 21 Dec 2026 08:00:00 GMT
- [2027年電源與散熱產業趨勢：高壓供電、液冷成關鍵 - TVBS新聞](https://news.google.com/rss/articles/CBMiTkFVX3lxTE1zYV9FVHZrTTl2YnR4YWFPU1BzWWRHQmpVb2FJQ3VHQmtZcWJkdnkyUlVtV2VQVjZ2a1k4dXZvWmJRUTQ4eW82NVBNTDVldw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 22 Dec 2026 08:07:00 GMT

## 關稅與供應鏈轉移

摘要：關稅與供應鏈轉移 相關新聞集中在：整理包／黃仁勳概念股笑了！輝達季度財報超預期 完整台廠供應鏈名單、潛在受惠股一次看 - 經濟日報；美國出口管制升級！ASML最新聲明：擾亂全球半導體供應鏈加劇設備供應短缺- 國際 - 工商時報；美國出口管制再升級！中國半導體協會提「三大訴求」，喊話政府反制 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.21 | -34.06% | -38.88% | 134.93 | 228.38 | -40.92% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AAPL 蘋果 | 產業/供應鏈推估 | 0.00 | +7.79% | +29.28% | 341.54 | 354.00 | -3.52% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2317 鴻海 | 產業/供應鏈推估 | 0.00 | +4.40% | +9.47% | 223.50 | 289.00 | -22.66% | 不適用 | 16.57 | N/A | 1260.80B TWD / 49.33% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。 方向判斷命中詞：受惠。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AAPL：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 tariff, supply chain；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2317：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 supply chain, tariff；其中 0 篇新聞出現相關標籤。

### 主要來源

- [整理包／黃仁勳概念股笑了！輝達季度財報超預期 完整台廠供應鏈名單、潛在受惠股一次看 - 經濟日報](https://news.google.com/rss/articles/CBMiXEFVX3lxTFBQUlViSHpPeDVlY29yaHFNNE5NcVlUQnE3ZThTcXRGNHgxYTVPOVVTRDlaTDV6Zml5WEwxVHNSeGFDcnVHUHhRSW15SzNpU0dYVDU3dThWNEVCbkZI?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 21 Dec 2026 08:00:00 GMT
- [美國出口管制升級！ASML最新聲明：擾亂全球半導體供應鏈加劇設備供應短缺- 國際 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1KdGx3Mll0bFB2RkZ0aUpGZ3RjdzhxbGNDaUc4MVJuZXh0cVlTV3RfQzQ0cHlfQm9MTmdRa1JrZEJlbkRvZGlnc3A5Xzh6ZldOZ1RYMUZNQm9ZTjlQSkc0?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 22 Dec 2026 09:19:00 GMT
- [美國出口管制再升級！中國半導體協會提「三大訴求」，喊話政府反制 - TechNews 科技新報](https://news.google.com/rss/articles/CBMia0FVX3lxTE9XdHBWd1pKX1BHMGoteDNfVmZxVl9QTE5uVGZVLUlqNjFOUkl2VzFtOWlGdmoyT3BRdTkwaE9HX3ZxOGN1eUpfeVBYY1VXOC12bmo0UDloZHdTRnQzQWtJTVNZUW1iYm5PNnJn?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 23 Dec 2026 01:01:30 GMT

## 新興題材：完整台廠供應鏈

摘要：新興題材：完整台廠供應鏈 相關新聞集中在：整理包／黃仁勳概念股笑了！輝達季度財報超預期 完整台廠供應鏈名單、潛在受惠股一次看 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.21 | -34.06% | -38.88% | 134.93 | 228.38 | -40.92% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。 方向判斷命中詞：受惠。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [整理包／黃仁勳概念股笑了！輝達季度財報超預期 完整台廠供應鏈名單、潛在受惠股一次看 - 經濟日報](https://news.google.com/rss/articles/CBMiXEFVX3lxTFBQUlViSHpPeDVlY29yaHFNNE5NcVlUQnE3ZThTcXRGNHgxYTVPOVVTRDlaTDV6Zml5WEwxVHNSeGFDcnVHUHhRSW15SzNpU0dYVDU3dThWNEVCbkZI?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 21 Dec 2026 08:00:00 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：《台股盤後》電子熄火 收跌853點/失守月線及39K - 頭條新聞 - 新聞 - MoneyDJ理財網；國票證券：台股築底架構未遭破壞 - 頭條新聞 - 新聞 - MoneyDJ理財網；統一證券：台股短線上多空轉折為5日線 - 頭條新聞 - 新聞 - MoneyDJ理財網

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [《台股盤後》電子熄火 收跌853點/失守月線及39K - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMifkFVX3lxTE43a2Y3bDJPZmE2SG1oajZfZ0l1Q2xvRDgzUkRFYUR4a0FkWjV5cVVrN0dYU2RQamV2WnFfYWhFbVk5UlAydkFPLTBlaXlBTGlEdXNGSElvNHRNaG5MOEltWU1iWklLSEQ3RXkwSnpWNGJKeTNlRTRGTjVvUjM5Zw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 22 Dec 2026 08:28:34 GMT
- [國票證券：台股築底架構未遭破壞 - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxOdll6d0MyMENjWFdIZ3N6OUtpME9mLWdfOVB3X3lsZlk2b2xwNkEtYXdIYVRTRXVPa0xWbFBlZjBIeG1PeHdVelk3RXM0dWJRbTlnWVE3NDNZMU5WSW1HZVZ1eVlLSTRXSXBlaVd2Ri1XRlE0dW9GbFdaZTMzSC0yLUVmQXF1dktOUGlGbVp3eXZLZw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 23 Dec 2026 00:58:00 GMT
- [統一證券：台股短線上多空轉折為5日線 - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxOUG1uSURQQ3V0VDZ6Nzd3M21HX05Sd2NiTk1tQjZKenZFRHJmc2F6bXRIS2ZaREhmbkJScmpCQTVVUlY5cUdOQmRmbW9hWUJrR1BIdUE1RlZCX3E5VXpCQlFFY3pJOVNsWGcxS1JjZlFud2p3UFYwODJSRXhxeS1oRVZOTGhEUkdzRERkcTduQ1V2Zw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 23 Dec 2026 00:58:00 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
- TWSE PER/PBR 抓取失敗：<urlopen error [Errno -2] Name or service not known>
