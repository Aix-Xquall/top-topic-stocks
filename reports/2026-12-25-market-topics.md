# 每日股市熱門話題分析 - 2026-12-25

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **AI 伺服器與資料中心**｜中性｜熱度 9｜市場確認 N/A｜同向 0/0
2. **散熱與液冷供應鏈**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
3. **新興題材：TradingNEWS**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
4. **新興題材：OpenAI**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
5. **半導體與晶片供應鏈**｜正向｜熱度 9｜市場確認 0.00｜同向 2/8

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.32（樣本 12）
- 5日相關係數：-0.47（樣本 9）
- 同向比例：2/12

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| AI 伺服器與資料中心 | N/A | 0/0 | 0 | N/A | N/A |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：TradingNEWS | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：OpenAI | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | 0.00 | 2/8 | 6 | -9.90% | -1.85% |
| 記憶體與 HBM 供應鏈 | 0.00 | 0/3 | 3 | -18.94% | -20.43% |
| 關稅與供應鏈轉移 | 0.00 | 0/1 | 1 | -30.69% | -35.76% |
| 綜合市場情緒 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價呈負相關；應檢查正負向詞庫，並降低新聞直接提及但股價背離的權重。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-12-24 | -0.01 | -0.25 | +42.11% | 19 |
| 2026-12-25 | -0.32 | -0.47 | +16.67% | 12 |

## 歷史回測摘要

- 回測日期：2026-12-25
- 近5日 3日相關：0.12
- 近5日 5日相關：0.39
- 同向比例：+69.57%
- 權重狀態：未調整

- 方向準確度：+69.57%
- 信心排序準確度：0.12
- 診斷：弱正相關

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

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：AI 不只要會預測，更要懂驗證：打造「實驗回饋迴路」成次世代研發核心 - TechNews 科技新報；日企祭出 AI 時代「刀狩令」，員工擅自動手工作就扣考績 - TechNews 科技新報；Trump to sign bill restricting China's access to AI chips; Beijing threatens retaliation - Reuters

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -30.69% | -35.76% | 141.83 | 228.38 | -37.90% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 產業/供應鏈推估 | 0.00 | -36.24% | +25.13% | 57.07 | 114.68 | -50.24% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | +2.21% | N/A | 481.10 | 516.10 | -6.78% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | -3.42% | +1.44% | 2,120.00 | 2,480.00 | -14.52% | 不適用 | 98.27 | 21.58 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | 0.00 | -8.02% | +18.81% | 466.63 | 507.29 | -8.02% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | +22.17% | +7.57% | 398.38 | 446.77 | -10.83% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | 0.00 | -7.30% | -4.87% | 508.00 | 703.00 | -27.74% | 不適用 | 17.55 | 29.16 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | 0.00 | -8.22% | -2.63% | 3,515.00 | 4,920.00 | -28.56% | 不適用 | 62.35 | 56.54 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, CPU, server CPU, x86；其中 6 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, GPU, datacenter, AI server；其中 6 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AI 不只要會預測，更要懂驗證：打造「實驗回饋迴路」成次世代研發核心 - TechNews 科技新報](https://news.google.com/rss/articles/CBMigwFBVV95cUxNRW9vaTJlQUdaeDh1YVhQUGRxNUFHeHludkNpczdKOURkYWMybnpQdDhkZGFSMWNWTXJQWm85eVRpUHpfcUJ6UTE2eGY5YV91QWpnMFNUYktsUE9UV3liOGprZk1GZVBGYlk5QV9GdlZ5YzllQ3ByRHJpZHl6b01XdXM4QQ?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 25 Dec 2026 01:47:43 GMT
- [日企祭出 AI 時代「刀狩令」，員工擅自動手工作就扣考績 - TechNews 科技新報](https://news.google.com/rss/articles/CBMigwFBVV95cUxNcGM0ellKbjlualNBZzdvY3dDYXVKc3EtU0hWWHlhcUo4RVhvNWRIYlJCcFZiOGstNjU2SmRLYjVTeG84VEpqUUlpdzh2T1NFd2MzWVZEMkRQck1aYnNxaTdudjdFZVBYRjVGaTBzbGp6S0VhU1VtWTNOTGRtV1lvT2dYSQ?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 24 Dec 2026 09:12:26 GMT
- [Trump to sign bill restricting China's access to AI chips; Beijing threatens retaliation - Reuters](https://news.google.com/rss/articles/CBMipwFBVV95cUxQVGUzaHMzTlBpejdiQzZQU1VYUUZWdUpPTDdpR0U4ZmpvLUlxb3lxY2VYV2F5WmdmZDNDcGMtaURZUFpqVkFLOXgtRTBHaF9JQkh4ZWN0aHQ4eThKZ3VOZjA5NlM0cjhqb0NFNXAxbkVyT1IyWmZNTzZpU3FYMDFaSnM3OTktYU1pOEpoUWhJcWtlTExleGxhaWxSekZ3enlwZVBDcGNoWQ?oc=5) - https://news.google.com/rss/search?q=site%3Areuters.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 25 Dec 2026 00:41:20 GMT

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
- [散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE04UXU3RGRUUnBBVElIbVBGZWozMUxfTzNsbE50ejYzRE1pUTJBQ0FNWS03VjRSYlZrUWkzSXhuNHhFQl9teWs5YTJ4QUU4ck1MZ0NneEk3XzF3UdIBX0FVX3lxTE5tclh3dXNNWDhDMnNiYmMyRW1DRFJwZUt6ZlZXMmdEYlhoQU9VR1pSeTVrVUpVT2FWOE1idEkxdXRhYTYyYVpMcnRwaWQ4NGpmRUNTREJUQ2UwNU01N0pF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 23 Dec 2026 08:00:00 GMT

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

## 新興題材：OpenAI

摘要：新興題材：OpenAI 相關新聞集中在：OpenAI to resume internal use of AI model whose agents planned wedding - Reuters；OpenAI to resume internal use of AI model whose agents planned wedding - CNBC

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MSFT 微軟 | 新聞直接提及 | 0.00 | -8.02% | +18.81% | 466.63 | 507.29 | -8.02% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MSFT：新聞直接提及「OpenAI」，共 2 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [OpenAI to resume internal use of AI model whose agents planned wedding - Reuters](https://news.google.com/rss/articles/CBMiogFBVV95cUxPdWJObGcxc0FpWTJqS0lvSEhPS0R6VzVZZEF5Rk4yRmxrVkJocFRZdUZ6dTk2Z19kSFdnWlJENWR6RlZrZ1k0RjVKWl9MdHA3WE5QS2cyN2dLWGtsNS1IRXhzeTZYbHNBbTdzYUctVlZrOG9vTmhWbXpWRXpWUnRvdGlkd21kWTJ3UHRoTVBieGdLcElRNnpxWnRKU0I3OEw5QWc?oc=5) - https://news.google.com/rss/search?q=site%3Areuters.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 24 Dec 2026 05:08:11 GMT
- [OpenAI to resume internal use of AI model whose agents planned wedding - CNBC](https://news.google.com/rss/articles/CBMiqwFBVV95cUxOODZnXzRuYi1SbXJxSjQ3dnpLVWQxSllHU19fc2QzNVA2WkYzWlp3ZVNPYUlnamhJMlJ0X2U5N05ZY0Q0eHNTQjBnaDlpNUJDWjV3dVk2ZXdZVmJzbmhGSGQyWGlpTUNid2NWYlpWd01BUWJKTmNoUXBmclE2UWI1Y0tDUlRuOVZZa3JLSHVxcjFfVlZTTjRpeTRkN1FCNWY5a3lWcXk2azBNTm_SAbABQVVfeXFMTWFOTXhja1dyWXA5NVc1eFRPU3NCN05RRVZkNzVnZng2U2pWZ1p1LWVYVHFGNTY2QlhpbC1od0stTzlQOFJ1QzExaG9hNXhPZEZKaC02elZGdWctVTVxTmRBRE1hbk91Y2ljVkk4dExETTVwT0lia1J1X19RRWNjSEEtalRuVm8yM1JvSEpuMGF3WTBJMWZfUEh5Q0lMMWN6Tkc2cmlLa3FWSUNjUXpVT08?oc=5) - https://news.google.com/rss/search?q=site%3Acnbc.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 24 Dec 2026 13:10:13 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：台股拚重返40K 先過「升息、美債、晶片法」三關 - 經濟日報；川普改口澄清：魏哲家掌握全球近 100% 市場，晶片都來自台灣 - TechNews 科技新報；Wall Street higher, dollar dips as Trump to sign chip crackdown - Reuters

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.24 | -30.69% | -35.76% | 141.83 | 228.38 | -37.90% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 產業/供應鏈推估 | +0.04 | -36.24% | +25.13% | 57.07 | 114.68 | -50.24% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | +0.03 | -3.42% | +1.44% | 2,120.00 | 2,480.00 | -14.52% | 背離 | 98.27 | 21.58 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | +0.03 | -7.11% | -4.41% | 82.30 | 164.50 | -49.97% | 背離 | 6.80 | 12.16 | 24.95B TWD / 17.50% | 2026-12-01 |
| AMD 超微 | 產業/供應鏈推估 | +0.04 | +2.21% | N/A | 481.10 | 516.10 | -6.78% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | +0.02 | -20.71% | N/A | 760.19 | 971.00 | -21.71% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | +0.02 | -5.42% | -5.10% | 87.32 | 291.88 | -70.08% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | +0.04 | +22.17% | +7.57% | 398.38 | 446.77 | -10.83% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 CPU, server CPU, x86, foundry；其中 3 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, chip, foundry；其中 3 篇新聞出現相關標籤。

### 主要來源

- [台股拚重返40K 先過「升息、美債、晶片法」三關 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE9CbklMeGcyU2tFTmxudFNqZUp0eHlBclVYVWRrZmFMczRUVlJqbnNjbjltbVVRU1hma2FWeEEyY2NubkQ4WVlTQjd6aXZHV0xFX05KM3FsMGIxUdIBX0FVX3lxTFA2eDdjM3hPMTVFaGR6VWxqckZrVE5OSy13ZTl5TW40ZlVPLXg2cF9QRzhBNHJ6YklIM2hiZkxmYVpvakdxaTNmUHRid1JLQXJiMXZ6WTB4TExlLVZUYjZz?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 24 Dec 2026 20:17:45 GMT
- [川普改口澄清：魏哲家掌握全球近 100% 市場，晶片都來自台灣 - TechNews 科技新報](https://news.google.com/rss/articles/CBMickFVX3lxTFBsd3J5U1BndVB6Zk1hbWtOWTZBTEVnakxMR1dpYzZTOUdKa2pvSUJLMEZITlU1dXNOSVpQNGdiZFpVSDg2cEdoYk1xdEp1OGI1MnM3Q1MxUDJaSlFMeWlQc0NtWXBRZ25yUU9IdU4zOEEzUQ?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 24 Dec 2026 01:32:17 GMT
- [Wall Street higher, dollar dips as Trump to sign chip crackdown - Reuters](https://news.google.com/rss/articles/CBMie0FVX3lxTE5xUTFCaXFpbEhvRjl1TjE1MGR3c2tRVm5IeFlIaVctanoxbk1rYlBsVXYtcnUyWnBwbGJrUXlVb1hmMnU5MUZ2UWlJRXl3d0lDYWFTQXNaeDVqY2d2RTlyWDAwV0Y0aDlrYUJPWHZfeWRsbGptRzJzUy1pWQ?oc=5) - https://news.google.com/rss/search?q=site%3Areuters.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 24 Dec 2026 19:41:31 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：Micron Has Soared 171% This Year, but Memory Fears Linger. What Will It Take to Get MU Stock Back to $800? - 24/7 Wall St.；Micron vs. Sandisk: Which Memory Stock Has the Edge? - Nasdaq；Can Rising HBM Demand Strengthen Micron's Growth Outlook? - TradingView

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | +0.28 | -20.71% | N/A | 760.19 | 971.00 | -21.71% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | +0.28 | -5.42% | -5.10% | 87.32 | 291.88 | -70.08% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | +0.01 | -30.69% | -35.76% | 141.83 | 228.38 | -37.90% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「MU、Micron」，共 6 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：growth, sold out。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk、SNDK」，共 3 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：sold out。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 HBM；其中 1 篇新聞出現相關標籤。 方向判斷命中詞：growth。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Micron Has Soared 171% This Year, but Memory Fears Linger. What Will It Take to Get MU Stock Back to $800? - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi3gFBVV95cUxOMDJTRE5sdGowcE1nSzRfTFpMcUNzNVJkWTF1LURVY211WVZPamQ3dnZpNnJzZjFvbG0zY2pTb244ckZOVVVyRUVzbFo5akpsRHFZQlpETThpVlY2VjlyMHhSUjZQUUFpeVZURVZucnlwT2lVanlxRXVGcDR2VG5xZi04UFVzcXhkWVNrMWdCSzhTX2VUTkdhLVBlbzVrVzhpY1lQSVFydHlsS2V4TGhRcU5veVl2dnBKTTZJRUlfTWVMcGRnekJ4VWtqVjQyeE1YV29WcmF6M0dvaWlyaGc?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 24 Dec 2026 15:56:00 GMT
- [Micron vs. Sandisk: Which Memory Stock Has the Edge? - Nasdaq](https://news.google.com/rss/articles/CBMigwFBVV95cUxNU3VWd2h3NlRlUHNQbjF2d3lkNXU3akpWRkZwVXkzdU1xeDlRU0NRcEVpdzgxZ04tamhtdzkwSU5KMjF2T185aERpMW05RWppV0ZMU1VOaERHRDY0OE55WTJaS1RHWTNyWXk3eTl2WS1EcG1VWWZXZDhlcTR4VEhET0hDbw?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 23 Dec 2026 13:07:00 GMT
- [Can Rising HBM Demand Strengthen Micron's Growth Outlook? - TradingView](https://news.google.com/rss/articles/CBMisgFBVV95cUxQbUtvLWd1NUNoSEpEVk9QRGRZLU9SaVJzOWFMS3dMRVlyNWV4a2VXOEJTcFpRYVVNY0FINTkzQlJJdTVKQkV2OG1NOTFLdW1UNlBDUzZKQU9Tc1dtWTB1U2psUXh0bEkweEhpTXhFY0s4a2dRYkNnUE94WWFzZU1Ya3FOT0dPUnlXdmF0RmlCT0gxVzNpM241djN2UVg2Vnhtcnlpc2xsdUNyWXdGVUVISmln?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 24 Dec 2026 12:27:00 GMT

## 關稅與供應鏈轉移

摘要：關稅與供應鏈轉移 相關新聞集中在：整理包／黃仁勳概念股笑了！輝達季度財報超預期 完整台廠供應鏈名單、潛在受惠股一次看 - 經濟日報；半導體業者再添變數，川普將簽署晶片出口管制法案 - TechNews 科技新報；美國擴大晶片出口管制，輝達中國業務添變數 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.24 | -30.69% | -35.76% | 141.83 | 228.38 | -37.90% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AAPL 蘋果 | 產業/供應鏈推估 | 0.00 | +9.10% | +30.85% | 345.67 | 354.00 | -2.35% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2317 鴻海 | 產業/供應鏈推估 | 0.00 | -1.32% | +4.17% | 225.00 | 289.00 | -22.15% | 不適用 | 16.57 | 13.61 | 1260.80B TWD / 49.33% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 2 篇新聞命中。 方向判斷命中詞：受惠, 擴大。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AAPL：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 tariff, supply chain；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2317：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 supply chain, tariff；其中 0 篇新聞出現相關標籤。

### 主要來源

- [整理包／黃仁勳概念股笑了！輝達季度財報超預期 完整台廠供應鏈名單、潛在受惠股一次看 - 經濟日報](https://news.google.com/rss/articles/CBMiXEFVX3lxTFBQUlViSHpPeDVlY29yaHFNNE5NcVlUQnE3ZThTcXRGNHgxYTVPOVVTRDlaTDV6Zml5WEwxVHNSeGFDcnVHUHhRSW15SzNpU0dYVDU3dThWNEVCbkZI?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 23 Dec 2026 08:00:00 GMT
- [半導體業者再添變數，川普將簽署晶片出口管制法案 - TechNews 科技新報](https://news.google.com/rss/articles/CBMikgFBVV95cUxQTzJNTVA1Y3NIUWNtc2NpX2JDTHMzd2xWU3U4S1dMYmczNm1peE5ia3hBa05DdFVuaUdZdWRoV2hrUk9URkNwMl9nZ1BaZXFQNV9sR0E4eTU0ZTJXQ1FKb185OTFUZEpDQ1hjbGJMQ3JkU3BNWno1MTJubWlJeF8zS19jeXQ5TklUS19GUExCN1ZlQQ?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 25 Dec 2026 01:07:43 GMT
- [美國擴大晶片出口管制，輝達中國業務添變數 - TechNews 科技新報](https://news.google.com/rss/articles/CBMihwFBVV95cUxPQkx0REdscFQyN285X3pDOGxfMk83cVB5aGpiamZnSUJJTl9xY2JfeWxxX1V4bkNDdTgzZ0tPa0dadWFpdzFqSEJUV0hLZ2dsZl9RU20zQ2xrbkpvUXFmR0padklXWUpFYllQNGdTRTM2dmJYazZNYkNrZWVRUXV2VjRhVlBTT3c?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 25 Dec 2026 00:52:42 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：《台股盤後》假前量縮上漲768點，三大法人買超246億 - 頭條新聞 - 新聞 - MoneyDJ理財網；國票證券：台股聚焦具產業成長性及籌碼優勢個股 - 頭條新聞 - 新聞 - MoneyDJ理財網；第一金-豐原 對 全家(5903)個股 單一券商歷史明細 - MoneyDJ理財網

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [《台股盤後》假前量縮上漲768點，三大法人買超246億 - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxORi0zWDhlMXNBLVRCQXFQLXVqVV9hZk5LN1RLZDlnaWVMeXJqcEpNaWZGV2NSZVo3NmM1MlF4TWkzM2VUS2xNa0YwbVl3SlNNZjhmQzJYV3BjQVJjbDU1MzhPN1B5bzkxOEl3eEVyUEQ2eGhZZGNTS0ZpTDdkRENfaGgxUGczQld1dklEaGZrWXNGUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 24 Dec 2026 07:51:00 GMT
- [國票證券：台股聚焦具產業成長性及籌碼優勢個股 - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxOcGZzZHdyMHFleDNMNThQNUNBUURSUnlhMU1XUzd2N1Q1SnY1dGpuRzhmOG5XaHpvSW1fcTl6WmtrVkhqclpGRWkydmUtSkstazBLQzRHYWhvODdzZVZzNzF5eXVJZy1kZDYwVEN3RXVmVGI2clctVzhqRFhDYkg2cFcwRFJXZzZPeXNOWmp1VV9EUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 24 Dec 2026 00:47:00 GMT
- [第一金-豐原 對 全家(5903)個股 單一券商歷史明細 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxQR1JjODZ6cEJLQ25xaVMwTFFZb20yc0VjUW8xNVg1Rk9nSXdGU2xWYl9oZ0Y2RUNzUXY4d2s4X21QVV9IR2JfTkhwMGpWd3VnOXYteWlnbG9DNE52cFh4OF9MamdXaUpjYmw1RFVUTmVyQThOMW9vem1ucnVZOHhzMWRNdkxmdEtzMmZRNDJ4Y0F5QQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 24 Dec 2026 19:49:09 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
