# 每日股市熱門話題分析 - 2026-12-05

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **新興題材：OpenAI**｜中性｜熱度 7｜市場確認 100.00｜同向 3/3
2. **散熱與液冷供應鏈**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
3. **AI 伺服器與資料中心**｜正向｜熱度 14｜市場確認 0.00｜同向 2/8
4. **半導體與晶片供應鏈**｜正向｜熱度 4｜市場確認 0.00｜同向 2/8
5. **記憶體與 HBM 供應鏈**｜正向｜熱度 8｜市場確認 0.00｜同向 1/4

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.05（樣本 24）
- 5日相關係數：0.02（樣本 21）
- 同向比例：8/24

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 新興題材：OpenAI | 100.00 | 3/3 | 0 | +16.69% | -21.43% |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| AI 伺服器與資料中心 | 0.00 | 2/8 | 5 | -10.22% | +2.76% |
| 半導體與晶片供應鏈 | 0.00 | 2/8 | 5 | -10.95% | +15.33% |
| 記憶體與 HBM 供應鏈 | 0.00 | 1/4 | 3 | -14.62% | +18.45% |
| 新興題材：SpaceX | 0.00 | 0/1 | 1 | -32.17% | -37.13% |
| 綜合市場情緒 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 相關性偏弱；應提高同向價格確認權重，降低泛 AI、泛半導體等寬標籤推估權重。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-12-01 | 0.03 | 0.45 | +66.67% | 12 |
| 2026-12-03 | 0.22 | -0.25 | +60.00% | 15 |
| 2026-12-04 | -0.12 | 0.30 | +50.00% | 10 |
| 2026-12-05 | -0.05 | 0.02 | +33.33% | 24 |

## 歷史回測摘要

- 回測日期：2026-12-05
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

## 新興題材：OpenAI

摘要：新興題材：OpenAI 相關新聞集中在：Elon Musk’s Terafab Talked to Intel About Making Tesla AI Chips This Week. Today Intel Is Falling 7% as OpenAI’s Revenue Report Hits Chip Stocks - Yahoo Finance；Intel (NASDAQ: INTC) stock falls 6% as OpenAI revenue concerns hit semiconductor shares - Beinsure；Intel Sinks 6% as Report That OpenAI Missed Its Revenue Target Hits AI Chip Stocks - TIKR.com

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MSFT 微軟 | 新聞直接提及 | -0.57 | -11.29% | +14.58% | 450.00 | 507.29 | -11.29% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | -0.56 | -34.63% | +28.28% | 58.51 | 114.68 | -48.98% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 新聞直接提及 | 0.00 | -24.16% | +76.32% | 727.08 | 971.00 | -25.12% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | -0.42 | -4.16% | N/A | 451.14 | 516.10 | -12.59% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| TSLA 特斯拉 | 新聞直接提及 | 0.00 | +2.71% | +11.60% | 410.65 | 456.56 | -10.06% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MSFT：新聞直接提及「OpenAI」，共 6 篇新聞命中。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「Intel、INTC」，共 3 篇新聞命中。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- MU：新聞直接提及「Micron」，共 2 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Elon Musk’s Terafab Talked to Intel About Making Tesla AI Chips This Week. Today Intel Is Falling 7% as OpenAI’s Revenue Report Hits Chip Stocks - Yahoo Finance](https://news.google.com/rss/articles/CBMimgFBVV95cUxNNFFTRk9rd09vbnY2YnhfZVQ2alRrb3JRaTFEZzJVMzdEa0ctbkRYR2RJTVpGdDN1YV84Wmg5d2lnOU1vWU16WWltME00VHlIZUkxcEFUbTl5MWdKS2tVOUFiVlNNTmNwdDNuYU1fYk5Jd1dOeGpWZl9jWUNCUzNXZ1QzQ2t0bml5c0lFV3ZKcTJraVRoTzkwUFpR?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 04 Dec 2026 16:55:58 GMT
- [Intel (NASDAQ: INTC) stock falls 6% as OpenAI revenue concerns hit semiconductor shares - Beinsure](https://news.google.com/rss/articles/CBMinAFBVV95cUxQQ1V6TkJSWW1JLTlzQ29JQVJKeU1QM3AyV2s5SVFQRnlvZ0gtU3M0SDI0aF9TX0wtX2Y2eXR2THV1MFNPOWhPTHFFRU80WVp1MFppMUd3cWxqOVZ3SlRtTjZMeUNtQnU1ckphTFE4VFYtUUNKSWhzb280NEVJWFhBbzg3NkxRbnRTT0l0ZWFuTXpLdDFHc3FZSy1XeVA?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 04 Dec 2026 21:20:25 GMT
- [Intel Sinks 6% as Report That OpenAI Missed Its Revenue Target Hits AI Chip Stocks - TIKR.com](https://news.google.com/rss/articles/CBMivAFBVV95cUxORWVrRVNHUXRSOWJuaGt0MllxbXg2dGFfenJHS242QnYxMXNDNnVrNkhtVGtmazBpa2taRXBZOXVOWS1HamU3MUhoMjFVaHRQSjVhd19SdEZpTHp1akptSEE1WDdDcFhHWWpja1RPSXlZczZoRk5FMDRWLTJuNjF4eGxybUZPWTlFczNFZHNNMFpXWUFyazFBWGlpeG9iMHNWU0dCaFp6SkN4YUV3MDVjekNsWlpLTnpmNGJ1eQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 04 Dec 2026 15:56:15 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：散熱股下一站是太空！奇鋐、雙鴻、富世達齊飆法人點名2大廠迎太空水冷商機：獲利還沒算進去- 上市櫃 - 旺得富理財網；輝達攜手SpaceX！2散熱廠搶太空水冷商機 - 鏡週刊Mirror Media

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -1.55% | +1.78% | 2,855.00 | 3,435.00 | -16.89% | 不適用 | 90.78 | 31.56 | 22.10B TWD / 34.35% | 2026-11-01 |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -32.17% | -37.13% | 138.81 | 228.38 | -39.22% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐、散熱」，共 2 篇新聞命中。 同時符合主題標籤：thermal。
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [散熱股下一站是太空！奇鋐、雙鴻、富世達齊飆法人點名2大廠迎太空水冷商機：獲利還沒算進去- 上市櫃 - 旺得富理財網](https://news.google.com/rss/articles/CBMiakFVX3lxTE1aRlhpakJac3pkdUt6dFVEZ2pKYXJ6SGRBbXE5Vm9hWC11a3FoblpfQnpRRFhOZ2tKc0ZJODl2R1dmS05ZMm83QTU4WkJwRTYyOEdBb2xZTmdoOWlzSmRnQ0dDVkUxZWV6YUE?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 04:17:52 GMT
- [輝達攜手SpaceX！2散熱廠搶太空水冷商機 - 鏡週刊Mirror Media](https://news.google.com/rss/articles/CBMiXEFVX3lxTE5sZkpKVU9pWG9pR05WcWdWRVpqQW9jYklYX2lJWGJha2RUcHBqVjZoWkJkTnRUSkdvVGpydnJwanRnRlEwdjlSWEVKOVBucjlrellsalBKRy1TN2l3?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 19:30:00 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：Intel (NASDAQ:INTC) Stock Plunges 7% as AI Sell-Off Overshadows Tesla Chipmaking Hopes - Stocks Down Under；AI 疑慮已反映 花旗看好明年美股上探 8,300 點 - TechNews 科技新報；韓股震盪、觸及牛市後翻黑 專家估 AI 需求仍旺 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.27 | -32.17% | -37.13% | 138.81 | 228.38 | -39.22% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | +0.27 | -34.63% | +28.28% | 58.51 | 114.68 | -48.98% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| TSLA 特斯拉 | 新聞直接提及 | +0.42 | +2.71% | +11.60% | 410.65 | 456.56 | -10.06% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | +0.03 | -4.16% | N/A | 451.14 | 516.10 | -12.59% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | +0.04 | -0.88% | +3.67% | 2,260.00 | 2,480.00 | -8.87% | 未明確 | 98.27 | 23.00 | 586.89B TWD / 59.71% | 2026-11-01 |
| MSFT 微軟 | 產業/供應鏈推估 | +0.02 | -11.29% | +14.58% | 450.00 | 507.29 | -11.29% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | +0.02 | -2.73% | -14.35% | 317.18 | 446.77 | -29.01% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | +0.04 | +1.40% | +12.65% | 579.00 | 703.00 | -17.64% | 同向 | 17.55 | 33.24 | 88.62B TWD / 47.13% | 2026-11-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- TSLA：新聞直接提及「Tesla」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel (NASDAQ:INTC) Stock Plunges 7% as AI Sell-Off Overshadows Tesla Chipmaking Hopes - Stocks Down Under](https://news.google.com/rss/articles/CBMid0FVX3lxTE1DSzVyanRkRDVwNWFfb2tHblNHYXUwUkN6WDFRcThPTFNIU29hMjVWbVljS3NicnNFSG8xSVVXRDFod0hUYWxleUZpazNRMld6RFN6TFZYYkVZQWhIWjJtcW9GTG9CaUstaGk1R1JjMWg4dmNaV0RR?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 04 Dec 2026 23:23:09 GMT
- [AI 疑慮已反映 花旗看好明年美股上探 8,300 點 - TechNews 科技新報](https://news.google.com/rss/articles/CBMikwFBVV95cUxQZHFTZUx5ZzQxbHo5cnV1OFRNbXVPQ3FPa0tDTDdVUkh4UmRLaEtjUkpkX2RESWxuSV9uSnFDUEJmUXZPdDc3enY1U1Q2MURZQkl5STlPLWpCTjdtOENMd3dsdW9xRzNzU3NyUWNrQUI5SDdYNWpJZ2drYjBWZVJlNXFuc2dhVGM5LTVIMmVjU3E0ZDA?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 06:13:18 GMT
- [韓股震盪、觸及牛市後翻黑 專家估 AI 需求仍旺 - TechNews 科技新報](https://news.google.com/rss/articles/CBMilwFBVV95cUxNMGNmQTBETGQ2Z0J5OU1XQ3lTQ2RRSXBaRjJYQ1VRZEVhNnJqTUtFS1lmY2piQWhDaDdEQXdZRkJXTW5zR2tsYmU1MXZnN25WTkNmUTh3MjhjZnJUWmFfSDlCTmR3Q0Y2SnFQQkRiZUo0Z0RxODM4akZTek9IWVloeHBBMW1HQ2xSQl9oXy1iY1QyM3dYc3Iw?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 06:08:18 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：Intel shares tumble despite a surprise lifeline from Tesla chip talks - TradingView；台商轉型跨大步 半導體巨頭挺進德里 - 中央社 CNA；它讓台積電找上昔日對手代工，半導體新熱點矽中介層誰受惠？ - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | +0.26 | -34.63% | +28.28% | 58.51 | 114.68 | -48.98% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | +0.36 | -0.88% | +3.67% | 2,260.00 | 2,480.00 | -8.87% | 未明確 | 98.27 | 23.00 | 586.89B TWD / 59.71% | 2026-11-01 |
| TSLA 特斯拉 | 新聞直接提及 | +0.42 | +2.71% | +11.60% | 410.65 | 456.56 | -10.06% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2303 聯電 | 產業/供應鏈推估 | +0.02 | -3.48% | +4.57% | 91.50 | 164.50 | -44.38% | 背離 | 6.80 | 13.52 | 24.95B TWD / 17.50% | 2026-12-01 |
| NVDA 輝達 | 產業/供應鏈推估 | +0.01 | -32.17% | -37.13% | 138.81 | 228.38 | -39.22% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | +0.01 | -4.16% | N/A | 451.14 | 516.10 | -12.59% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | +0.01 | -24.16% | +76.32% | 727.08 | 971.00 | -25.12% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | +0.03 | +9.15% | +20.03% | 102.46 | 291.88 | -64.90% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip, foundry。 方向判斷命中詞：受惠。
- TSLA：新聞直接提及「Tesla」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel shares tumble despite a surprise lifeline from Tesla chip talks - TradingView](https://news.google.com/rss/articles/CBMiyAFBVV95cUxPTjlqQUVhREVabXdxaENrZW4taHRESjAyRHUxcTBFQzVpeS1fZ0FadXFtOUVsdWZGQzN5djFzc3JVSTZ4T001ckxwS09mT2NINFZDS0ZMNXRRbnQxVFlha2RmUzNHbUcxVUIwRGJxZDNXZFcwOVlkdlFOcmxoS0d5TkpjSlp3OXcxOEpSRTJYNWtDeWhfMDhJa1E5N3BwNjRRTjd5b3NqMG9Yckx4Y1Y1Z3pRbUtjUEh5NE5xVG1uSzNLX3RCa1VnQQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 04 Dec 2026 13:58:01 GMT
- [台商轉型跨大步 半導體巨頭挺進德里 - 中央社 CNA](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBtSV9JNVBJTG1sdFUtRWJOaWk4aXR0OGRNUnR4MVBERDZLekVHX0ZULWNIUHdVN3QyZXZIeXZsSkFMWnJVTkJIUkp5RUx1Ym1HTXo0?oc=5) - https://news.google.com/rss/search?q=site%3Acna.com.tw%20%E8%B2%A1%E7%B6%93%20OR%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 03:59:45 GMT
- [它讓台積電找上昔日對手代工，半導體新熱點矽中介層誰受惠？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMimAFBVV95cUxNejFFbzQ5YTZ6a0JYczVCMDZ6R2stX2x4M2xKR2luZ3hJRmVpQ3ZpY2VrV2RZZk9WMnRhQnpHZUljaFk5WnpoUnNmYUthVGUyS2xPRXp0VENpLWNNcklKazBiYkpMeEtTaWFUZ3ZSQ2RsSC01X0lfQVZJRXVNRS15SktxMVRqeU1NenBMT216TFlFdG40S3YzMw?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 05 Dec 2026 02:01:17 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：A 64-Year-Old Who Bought 1,000 Micron Shares at $234 Just Watched a Report on OpenAI's Revenue Send It Down 5%. Here's What's Left of His $493,000 Gain - 24/7 Wall St.；Goldman Sachs Says Micron's Pullback 'Creates a Tactical Entry Point.' Today the Stock Is Down 6% as OpenAI's Revenue Report Hits Memory Stocks - 24/7 Wall St.；Sandisk Sells Only NAND. Micron Leans on HBM. So Why Do the Two Stocks Trade in Lockstep? - TIKR.com

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | +0.28 | -24.16% | +76.32% | 727.08 | 971.00 | -25.12% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | +0.57 | +9.15% | +20.03% | 102.46 | 291.88 | -64.90% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MSFT 微軟 | 新聞直接提及 | +0.24 | -11.29% | +14.58% | 450.00 | 507.29 | -11.29% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | +0.01 | -32.17% | -37.13% | 138.81 | 228.38 | -39.22% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、NAND」，共 6 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：surges。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk、NAND」，共 4 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：surges。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- MSFT：新聞直接提及「OpenAI」，共 2 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [A 64-Year-Old Who Bought 1,000 Micron Shares at $234 Just Watched a Report on OpenAI's Revenue Send It Down 5%. Here's What's Left of His $493,000 Gain - 24/7 Wall St.](https://news.google.com/rss/articles/CBMilAJBVV95cUxQOE5vaGx6RWJ1Si04Y1V4b0ZLNlhDRDRpSkUzRGRMSDNUSFl3RUdGclJNcVNVUm9kN3llSE1yYmhaV2F1MDR4RHFxLXJteG1KQnlqbWl2MTVEU2QwVmY0d3psRmRPT2xCX3VRX1B3cWdVaDBwMi1QTzJncTMzeEd1TWs5RFpJX0pYVnJQbm9CdF9vaWNkTEFJcjRPSWVnbEI3WUFESWVsR1c4dllqZ2ROb1FTeGR0ZGRCZWNJaXNUenNrOHdfbGwxUmdQeEVzc2oyX0JhRTNDeFN0cGZnMnp0SU42QXlYcVYxekRjVXlRbVk5ajVFN000LUotNm02d01rS3owdHdDWThGWVNjeGNyRmtNY2k?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 04 Dec 2026 18:52:00 GMT
- [Goldman Sachs Says Micron's Pullback 'Creates a Tactical Entry Point.' Today the Stock Is Down 6% as OpenAI's Revenue Report Hits Memory Stocks - 24/7 Wall St.](https://news.google.com/rss/articles/CBMijgJBVV95cUxONy0zcS1hUGFvd2JQUl80V2dYVmtwclZVZEpfRHRJZnhmNUlRSm5rS1U1enNBSlFfazAxSEpKdGpPSzVLalZRUGl0RWtFUkN5QVlNSUszTnRiNlpjLTQwVm5kUzBObW94ZGo5Z0k2T2g4a3lzelFybEdwVml2RTFvZ3Awd3FWVTFwSmNrTW0yV054eVRNekZYTDQxMWl4V3lLSzBUcXR0V2R4WWhFaVpkQ3V6VnphTmVybkZVNXhwMWpkMDEtdTJ2czNscXFPRHFzU0VWODJoeDk1ZVZqYWpzZVc3Z0RIODE2aGl3MGp4ZEt2dHZ0UjRiSXQ0dTRfeU9vc1BqVDFxRlRIaXJrT2c?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 04 Dec 2026 15:03:00 GMT
- [Sandisk Sells Only NAND. Micron Leans on HBM. So Why Do the Two Stocks Trade in Lockstep? - TIKR.com](https://news.google.com/rss/articles/CBMiwwFBVV95cUxOc3dPa2x1R296MTVySU9oenkzNjlKTlladGFGUTVTeGgySUlCZWFiYnR5U0FXVkxYcG95Sm9FdEZlVWoxUTFPOTVEY0wxZWdTd2ZLMlZJOXh6QjFkNXl6SzRZN1VlejhfMFhveHUyNnhMZmwwZjRLQ1RQa2F2eDE0T3FaellPZ21sMnR1VGlKZ080N1FpZVUyMkZ2YXc3VkozcEFQTFVheVRGTnhfSVpTSmREdXcxNERMQlF3N1NKcUQ4Qzg?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 03 Dec 2026 15:47:19 GMT

## 新興題材：SpaceX

摘要：新興題材：SpaceX 相關新聞集中在：輝達華府 GTC 發表 Kyber Galaxy：攜手 SpaceX 把 Vera Rubin 搬上太空，台股受惠股一次看｜股市話題 - 永豐金證券

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.21 | -32.17% | -37.13% | 138.81 | 228.38 | -39.22% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。 方向判斷命中詞：受惠。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [輝達華府 GTC 發表 Kyber Galaxy：攜手 SpaceX 把 Vera Rubin 搬上太空，台股受惠股一次看｜股市話題 - 永豐金證券](https://news.google.com/rss/articles/CBMi3wNBVV95cUxOQ1NaQU8wemNxVm1Nd0t0QlBkZUNHLXlra2VjZS03SlFYV1dnZTBuYnhmNVFhYjZEUC1zZUljWEVTNy1KQWhkMFdNZ1NnVllCaTc3cHNGanlPSjBJc3FyTGdORHozcmhOY3ZBM0tLdEJHeFRmQ2QyNGs3TFEwa1YzcDdBOHM3MVBpdkdTZ0tfTE9UaWZGcTdnVGRfbU14ZGgzbHRodEYzVkt6SmtTbFZ2b19wZVd5aHR4a01TTlJiNWtweGlPb25RWWVPSk9sUUE4a2c2X0RDVlUyUHI3MVNob29JRlhOM1hwdkZOelN2eldBeVI4MlZseGxvQktQZERpSUFXY3RCWTJMSG9MZ0JGN3l6QWFCVUNqXzBKS1pHdHVPU2g5NGZMRzBESUVva0YxVmNrcXZHd1B2azQtRndvM2Y1TkhKN2RHMWQwd0xrQmxSaTk4YWxYdS1hX0tGOFFLOUhVa1pJRmktVGpoMzdNcTBnVWtlaTBGWXllTGxCXzFDLXVycWY5NXJwaVc3NTVYdk1ZT1NDYUpVWkc5SXJjMU9mTmFWS3RVZGNoTDRxXy1nd2N4bzg5ZE9pWVZibkRVWmplaGxYeVRGbVE3aHVXNTQ2ZnBVd0RvVkUya0c5bw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 01:01:47 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：台股擁六利多 需防四變數 短線震盪偏多 - 經濟日報；朱成志：台股聖誕行情變天 太空AI概念股搶鏡 - 經濟日報；今日最夯 ETF／台股重挫1,079點 00686R 逆勢漲3.8% - 經濟日報

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [台股擁六利多 需防四變數 短線震盪偏多 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE0waUZUN2dUazFsb1VHU3hwdnpfNTNDNTVkNHF1TmE3al9CVmZSUXpCbnZXVXRLMlZONUxWNkt0TGt6Y2dSQl9DMVVKanh6ZnBWc21IcUtkSnlqUdIBX0FVX3lxTE52WVZxWnNJSFY0RE8wbWhNWGx5ejU1MGlGVU54WGRlMmp3VHBFT2tacUE0RXMwdFMwTUZKZllLbWYzTlExbkVSdEJhVk55YnNoR3kzTHhndjJueUhUMFln?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 18:54:50 GMT
- [朱成志：台股聖誕行情變天 太空AI概念股搶鏡 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1KZ3JIZmtyLVYxOExOMkN0bVZlZVk3czRLWVk4S2hjVksxUGMzUE9Yb2lkem5JYjhBMUhHanhSUC1GelBpTW96U3IxQk9OVllnd3pRVEhwSkR6d9IBX0FVX3lxTE90eldPRUpiMzhSRmZ3dHZqc2gwSTJHSEx5R1RLRG43VWQ1T2NZNUllTGliLVFVN0hNS051Ty1pTnphLUlnWjZ5dHMyRG1mUUpDUkJfRFctZ3ZMNk5rZ1I0?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 15:58:45 GMT
- [今日最夯 ETF／台股重挫1,079點 00686R 逆勢漲3.8% - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE9lYm5PUF9CUGNGemNRNUgxS21XTHh6RUhpdklpYi13RVBmMUtlTUp5UGRSZFg3ZDExTzlBZTg4eWRJQlJhY3ZrR2lNRmNXbGt6M1d6WnB1N01hUdIBX0FVX3lxTE9xVFhzRjh6VEhUZ3pBeGF5LWtXOFpmTFpXa2NiR0gwdEVhbE5qYTZkbHVYZlpDcnR3ZmNGengzSTJtcTZoYU9ORnhNRENZbVJMQVRlMXB1SGZXc2tUdWdB?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 12:10:11 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：《台股盤後》收跌1079點、失守41K；週K連二紅-新聞內容-基金 - MoneyDJ；台股高息ETF抗震跟漲受青睞00919奪下人氣王- 新聞 - MoneyDJ；國票證券：台股短線盤勢仍將有所震盪- 新聞 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [《台股盤後》收跌1079點、失守41K；週K連二紅-新聞內容-基金 - MoneyDJ](https://news.google.com/rss/articles/CBMikAFBVV95cUxQMW9tdE45QVp2QUF4SHZvSm5reVJ3U3N3WU5WejlSZmhkTFBHWnpVcC1pdUY4SUtyVW8yQThVTGhlOFd0c05sTC1GSHJXTFJKYjV4T25PWkxlUTFWZzRISzNFOW11bHZ1VU40S2V2am5UV1hEZGp2UmJtSnJ4SVZvcFZidndfWlJFLTVjYkNLWFQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 08:11:00 GMT
- [台股高息ETF抗震跟漲受青睞00919奪下人氣王- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxQMXdSZ2Rmd2stQXVZU2NyamMwZjVDUkRmdnY5Rk5NTk9QN01CbU9STTRodXRsekRqVlYyNGdNM3p6RjMwbWVTNklFZGxNYnZwVXBoLUhnU3lGNmFLcW51aVhJSk5SOEJObHBPOWRJbU9ncEllWDd1UGV1WkEyVjY2ZFlqSl94MUFRREpvejdXb2NFUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 04:28:00 GMT
- [國票證券：台股短線盤勢仍將有所震盪- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPcTA4QXJCQXEyRDh1YkloMF8wNElKdHN1SnNsTjgwQm94YXhmazY2bm9QNHFzRjdKMmhaRFJlQ0p4QzhvR3ZDcjhhemliWDZQbG9NbFU5Z3Vsc04xTnp5bjZ2MjBfVnhKM1VHRERnbktxLTBCWHZfLTRNYVRyU3YwYzluZjVNWEVQWW1yR3J2dkJjZw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 00:57:00 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
