# 每日股市熱門話題分析 - 2026-12-20

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **記憶體與 HBM 供應鏈**｜中性｜熱度 12｜市場確認 N/A｜同向 0/0
2. **散熱與液冷供應鏈**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
3. **AI 伺服器與資料中心**｜負向｜熱度 15｜市場確認 35.19｜同向 3/8
4. **新興題材：OpenAI**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
5. **半導體與晶片供應鏈**｜正向｜熱度 4｜市場確認 29.63｜同向 5/8

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.13（樣本 16）
- 5日相關係數：0.19（樣本 13）
- 同向比例：8/16

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 記憶體與 HBM 供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| AI 伺服器與資料中心 | 35.19 | 3/8 | 5 | +2.98% | -4.40% |
| 新興題材：OpenAI | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | 29.63 | 5/8 | 3 | -4.71% | +2.29% |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |
| 綜合市場情緒 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：B555 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價呈負相關；應檢查正負向詞庫，並降低新聞直接提及但股價背離的權重。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-07 | N/A | N/A | 0.00% | 1 |
| 2026-12-08 | -0.19 | -0.35 | +66.67% | 9 |
| 2026-12-09 | -0.62 | -0.12 | +5.56% | 18 |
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

## 歷史回測摘要

- 回測日期：2026-12-20
- 近5日 3日相關：-0.20
- 近5日 5日相關：0.11
- 同向比例：+58.33%
- 權重狀態：未調整

- 方向準確度：+58.33%
- 信心排序準確度：-0.20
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

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：Micron ‘Needed A Much Bigger Number, Buyback’, Jim Cramer Says As MU Stock Slides After Q1 Report And Drags NVDA, SNDK, DELL - TradingView；Forget Sandisk. Micron Has Apple in Its Corner. - 24/7 Wall St.；Micron vs. SanDisk: Which Memory Stock Offers More Upside After MU’s Earnings Selloff? - TipRanks

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -15.89% | N/A | 806.37 | 971.00 | -16.95% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | 0.00 | +12.24% | +7.86% | 92.32 | 291.88 | -68.37% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -30.99% | -36.04% | 141.22 | 228.38 | -38.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | 0.00 | +8.95% | N/A | 512.84 | 516.10 | -0.63% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AAPL 蘋果 | 新聞直接提及 | 0.00 | +6.60% | +27.85% | 337.76 | 354.00 | -4.59% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 新聞直接提及 | 0.00 | +19.92% | +5.59% | 391.05 | 446.77 | -12.47% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「MU、Micron、memory」，共 6 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：fall, shortage。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SNDK、SanDisk」，共 5 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：fall, shortage。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：新聞直接提及「NVDA」，共 1 篇新聞命中。 同時符合主題標籤：HBM。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Micron ‘Needed A Much Bigger Number, Buyback’, Jim Cramer Says As MU Stock Slides After Q1 Report And Drags NVDA, SNDK, DELL - TradingView](https://news.google.com/rss/articles/CBMiiwJBVV95cUxNMjJnRkFieWcxaGtKWDZQQmtKN0dxcE5KWlVvQjByMC1IaW1IVzJwTFhDc2NTcFZBT1pKVWRwT19Ma3NrRUQ2MExyR2VfZ3hvMzQ2VlhIaWRiSk5GcUpoZDFCbXpIYjdweHk0Sk12NEUyYWxfdXNtRHNPWE9BWlpsQmFhcUFHMS00bTZhY05vSkNWNk5nNUxINWpHM2hhWlQ5cUNfR3ZHbnIxb21hMVJ3Qk9mekhmNnhPQWtJbXc2b29uN3dLNkktVDJUZ3R2cVFSenlfa2lNdTVjNmlYMWVTOWh4bDl1Tm11OWFOZzRqOE4xX0hNbWNlTWVTSU1BR2VtemFJTzJMa3dJS0U?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 18 Dec 2026 02:44:00 GMT
- [Forget Sandisk. Micron Has Apple in Its Corner. - 24/7 Wall St.](https://news.google.com/rss/articles/CBMikwFBVV95cUxPZzhqRjEyMld3c0NHNUk0czVuaXdwc1AzWUxRS3hOQkJFV0JvVEJaMkJoaXdjejFBRlMyNXVvbVVwR2JjaUFCU29FazlVOG05eGpyUnF4cE5xSEFDbDZTV0wwQXQ2cDhDMlpFb1VBYzFkQ195NHNZcW1HNWFpd1ExeEpCeDQ3cmI4YUowYmszN3JSVlE?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 18 Dec 2026 11:42:00 GMT
- [Micron vs. SanDisk: Which Memory Stock Offers More Upside After MU’s Earnings Selloff? - TipRanks](https://news.google.com/rss/articles/CBMijgFBVV95cUxNdE90a2c2cEVpeWphUDVhNUh0dFBOT240R1djaTFaeVdMYzBnVjN6ajZocm9DdHh3cThxUUs1RjZVTzNZem5QMEZVRXpmSmNETFVOcUhsZk1EYlZDSFk5c284SHc4QzNTSUd4X3l4b3RneHBzLWNqalZTR2hWSEZVSEZuWGM4N0FoblFZTlFB?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 18 Dec 2026 12:20:14 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：台廠4大贏家出列！輝達、Google聯手引爆散熱商機 明年產值估狂增58％ - FTNN 新聞網；散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | +13.61% | +9.63% | 2,505.00 | 3,435.00 | -27.07% | 不適用 | 90.78 | 27.69 | 24.13B TWD / 38.82% | 2026-12-01 |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -30.99% | -36.04% | 141.22 | 228.38 | -38.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- 3017：新聞直接提及「散熱、奇鋐」，共 2 篇新聞命中。 同時符合主題標籤：thermal。
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [台廠4大贏家出列！輝達、Google聯手引爆散熱商機 明年產值估狂增58％ - FTNN 新聞網](https://news.google.com/rss/articles/CBMiS0FVX3lxTE8tVlRWMU1LbG54Nmg1VS16clRLeXVOQ09qSTJGU2wyZFA2RTBnTDIwMXFHVXpaZEY0U2M0c3RXX0cxaVZqLTR6Vmd1SQ?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 18 Dec 2026 01:25:00 GMT
- [散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE04UXU3RGRUUnBBVElIbVBGZWozMUxfTzNsbE50ejYzRE1pUTJBQ0FNWS03VjRSYlZrUWkzSXhuNHhFQl9teWs5YTJ4QUU4ck1MZ0NneEk3XzF3UdIBX0FVX3lxTE5tclh3dXNNWDhDMnNiYmMyRW1DRFJwZUt6ZlZXMmdEYlhoQU9VR1pSeTVrVUpVT2FWOE1idEkxdXRhYTYyYVpMcnRwaWQ4NGpmRUNTREJUQ2UwNU01N0pF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 18 Dec 2026 08:00:00 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：AI ASIC 趨勢下聯發科的技術護城河？ - TechNews 科技新報；投資人應如何評估 AI 算力突破對資安產業的潛在風險？ - TechNews 科技新報；AI 代理人整合系統後，是否改變軟體習慣？ - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2454 聯發科 | 新聞直接提及 | -0.24 | +8.20% | +4.16% | 3,630.00 | 4,920.00 | -26.22% | 背離 | 62.35 | 58.39 | 71.51B TWD / 52.48% | 2026-12-01 |
| INTC 英特爾 | 產業/供應鏈推估 | -0.08 | -34.31% | +28.92% | 58.80 | 114.68 | -48.73% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | -0.06 | -30.99% | -36.04% | 141.22 | 228.38 | -38.16% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | -0.03 | +8.95% | N/A | 512.84 | 516.10 | -0.63% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | -0.03 | +6.25% | +5.72% | 2,125.00 | 2,480.00 | -14.31% | 背離 | 98.27 | 21.63 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | -0.04 | -10.87% | +15.13% | 452.15 | 507.29 | -10.87% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | -0.02 | +19.92% | +5.59% | 391.05 | 446.77 | -12.47% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | -0.02 | +9.02% | +7.35% | 526.00 | 703.00 | -25.18% | 背離 | 17.55 | 30.20 | 95.03B TWD / 61.56% | 2026-12-01 |

關聯理由（前 3）：
- 2454：新聞直接提及「聯發科」，共 1 篇新聞命中。 同時符合主題標籤：AI。
- INTC：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, CPU, server CPU, x86；其中 6 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, artificial intelligence, GPU, datacenter；其中 6 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AI ASIC 趨勢下聯發科的技術護城河？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMirAFBVV95cUxPcjZCUEd6eTh0b0xESnhnUzNrelE1aE5DTnd3RThsQldURmZ1ZHotVGlFZkNuRndibzBnNWNnNE84VXRBMVdaXzRtVlNWRC1qaWlsMjdHRnM0WEF2NkF2T2VBbFJYT3Q4V21CRlNvdTY2eENYQk8yQVlfMnFsWEM3X1lzQTJmTzN4OUdxVlZaYzl1eEVyYnBNcG5qV2dTTG5mSmxFalRldlZzelA4?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 19 Dec 2026 17:24:54 GMT
- [投資人應如何評估 AI 算力突破對資安產業的潛在風險？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMimgFBVV95cUxQV2laRl9QYm5mMWZSZjFiME5oTTNMbVNhakpEMVBsWDIzSUFocGs3ZnBZb3NEdW52NEJSOUhWa3JXY001Mk5kUnd0dTFHZ3FVeVpRdFFPZk8td3ZEZXJ1ek5ud2YxMGlFOHB3azBqQ0twQjFsamg5Qm5xbWh6VnVsMkh1RTBuZ2Vjd2MxNGV4TkJObVluS3VOYlNR?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 19 Dec 2026 17:35:10 GMT
- [AI 代理人整合系統後，是否改變軟體習慣？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMiygFBVV95cUxQUkp4bWxIQTB4X2hfSHpDU2FjSWlWM2VXT1RYd2k2bHhQczhYU2dCdzEwTV9iYzZFcUUzUnFQNUw3UUdEUEFkMGJ0TVp4UjMwY25OUm90TVRiQWRpeXNGU1FHdTlKRmlJQVRmWFplVkhTMjFQY1NwdVY1U2NOLVBfWm14Tjl5UlhsYjd2ZENDMzA1Q1BnOFZnbFk4MEF0Z0x2V3BCaFVZVTE3N3QzRnlIa1hOdUp2UTJ6ZXJqNFpTcUNlM1Yxejkwc0xR?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 19 Dec 2026 18:15:09 GMT

## 新興題材：OpenAI

摘要：新興題材：OpenAI 相關新聞集中在：叫 AI 一次做完常後悔？OpenAI 工程師分享五步驟心法：先做原型再分段實作 - TechNews 科技新報；OpenAI says its researchers often can't tell what their AI tools decided, even on key choices - Reuters

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MSFT 微軟 | 新聞直接提及 | 0.00 | -10.87% | +15.13% | 452.15 | 507.29 | -10.87% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MSFT：新聞直接提及「OpenAI」，共 2 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [叫 AI 一次做完常後悔？OpenAI 工程師分享五步驟心法：先做原型再分段實作 - TechNews 科技新報](https://news.google.com/rss/articles/CBMic0FVX3lxTFAxS1N6RGRjaHJTZGItN0xHSF9aNGtZQmNLZW05aC1SWmoyVkdfRVdraVdBRkVDM2FKMEplSEI2SnAzQWg5Q1RYeHlPWnVjRWtNT0kxd2dTZmQwWWRqcFV2UUNnTWJWUnlGZldrTVFGZ0hycWM?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 19 Dec 2026 07:44:56 GMT
- [OpenAI says its researchers often can't tell what their AI tools decided, even on key choices - Reuters](https://news.google.com/rss/articles/CBMixgFBVV95cUxPbFlZNE00UFc2SjI1TzlYTjkwMTVFeGJaSlcxZS1NcVNKQllmdDd5UUtOTkxuZk5JX1QwWi1PQ1lodkdwRHdxenhja05NaG5fRVFGSXlCZnk0dC1mZjQ3MWVFMHpucVYyVFZMVDBUdHBENGxuLW83Sjc1UDBGRWNUbnN0Qk1mdUxiXzh4amFFdFRFQXNxRkNtam5QakJNVlZMdThnMFRGTTR0R3dDaHROcU5WMTRCM3lGRDNna19QOUVBRjZqNHc?oc=5) - https://news.google.com/rss/search?q=site%3Areuters.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 18 Dec 2026 21:13:51 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：Intel (INTC) Picks Builder For $20 Billion Arizona Chip Fab - Simply Wall St；德律看好明年良好成長新產品、半導體和AI基建驅動| 證券 - 中央社 CNA；AI商機不只台積電！台灣半導體靠5大優勢突圍聯發科、世芯-KY等22檔成焦點- 證券 - 工商時報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | +0.26 | -34.31% | +28.92% | 58.80 | 114.68 | -48.73% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | +0.48 | +6.25% | +5.72% | 2,125.00 | 2,480.00 | -14.31% | 同向 | 98.27 | 21.63 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2454 聯發科 | 新聞直接提及 | +0.46 | +8.20% | +4.16% | 3,630.00 | 4,920.00 | -26.22% | 同向 | 62.35 | 58.39 | 71.51B TWD / 52.48% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | +0.04 | +7.90% | +3.12% | 86.00 | 164.50 | -47.72% | 同向 | 6.80 | 12.70 | 24.95B TWD / 17.50% | 2026-12-01 |
| NVDA 輝達 | 產業/供應鏈推估 | +0.01 | -30.99% | -36.04% | 141.22 | 228.38 | -38.16% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | +0.03 | +8.95% | N/A | 512.84 | 516.10 | -0.63% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | +0.01 | -15.89% | N/A | 806.37 | 971.00 | -16.95% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | +0.03 | +12.24% | +7.86% | 92.32 | 291.88 | -68.37% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip, foundry。
- 2454：新聞直接提及「聯發科」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip。

### 主要來源

- [Intel (INTC) Picks Builder For $20 Billion Arizona Chip Fab - Simply Wall St](https://news.google.com/rss/articles/CBMixAFBVV95cUxORnNoU052aVN2b3g3YlFpcjI5TkRqdFpIS1pXV29KT0diSDNIbDFKUGpSYkxFWDk1NTR2bjdUSGZkWThJelRjSWRIYmNaaGtqeEFMUDJrMV91aXJqb0hNMy1rbjh3WWlhOUNLUVZkaHpmSHozSnZDd3dQZmxUTVkwU3RqWC15QThkWkIybGZWdVYwa21BbVZpbGhfYzVqbm1XZEs0bGZZX0VZVEoxZEFzYmE0M3JrcVVlN3dsLTE1YUFaOFNr0gHKAUFVX3lxTE4tY1llNEVkQmN5ZXZwTGNqV2hwM0JJSE1KNjBvcHRQT29aRWYzWU9UaTRLcm9CRVAyY0pNV3NjRVMzZHlHYWxrQk52VjYtUm1qWDR1LThWdWpVVVV1aUlsZlpJU2ZSWUwzdDVsUWdJY3FXLXB2alExYlR0dXFCQkNLX0N5TWtPdi1GV0hmTHVMaXJHaWNydDZseEhDZUlMSDhKWTdEQkJtZllaSmhKY0pDMkhURnBPdEg2SkgybUZvbGFyZVZoZ0pON3c?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sat, 19 Dec 2026 02:11:05 GMT
- [德律看好明年良好成長新產品、半導體和AI基建驅動| 證券 - 中央社 CNA](https://news.google.com/rss/articles/CBMiXkFVX3lxTE83aEZ1ZUFQOGphX0F6MkhsSFVTX3JTaHdpUGJMb2NCX21jNnF1NEJrNFVZeWlKYjNyUWthUlVUazhlc04xd0ZmQ3Zfcjh3bUhfRTB5Wlk2WHcxQUZCUXc?oc=5) - https://news.google.com/rss/search?q=site%3Acna.com.tw%20%E8%B2%A1%E7%B6%93%20OR%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 18 Dec 2026 10:29:00 GMT
- [AI商機不只台積電！台灣半導體靠5大優勢突圍聯發科、世芯-KY等22檔成焦點- 證券 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBGZG91RG5rb2NGOXRTM0huT09naFFydFp4al9EMzV0Q2hxcmNrY0lWVGtSZ3VPdk9jUGJ0ZkNkSm9ZZFowdkNvQ3lQZzBmOFJuQjk0UUlZT2xNeTdQaHlR?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 18 Dec 2026 23:32:00 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：最新專欄分析 - MoneyDJ；個股動態報導內容-E96B0EDA-B555-4E38-A0F6-51269263032E - MoneyDJ；個股動態報導內容-3758537B-6572-4EA9-A294-A6D6AA65E1AD - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [最新專欄分析 - MoneyDJ](https://news.google.com/rss/articles/CBMieEFVX3lxTE9TbTBwcDJtVG93ZWo0dnlPa0gzSnpqNnZXT0tUQjR0ZlpkTXg0R3hwR2pXSEQweUFrWlBjbXNtUTlTMWpuMk1nekR3ZkpXaEJPNlhpYmFNbk1KbXl0cEcxbGMzSDBsSURpdDFqX2c4LU9MQzZYQThRcw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 19 Dec 2026 15:01:13 GMT
- [個股動態報導內容-E96B0EDA-B555-4E38-A0F6-51269263032E - MoneyDJ](https://news.google.com/rss/articles/CBMilAFBVV95cUxObFJpSS10d29qWWVDWU56Q2xjam1yNmZxdkxxbnJ0MFY4WEIweUZsTTFLdDhDWXBfWE5wLXI1SzV3djZNWGJhYXF4MVk4YUNMV2lpUGYzeXZVcVdKbW5zZXhuamlkMkFwOGFZb25rZjlEc1hiNl9zcGlKeTYwZHZaQWlZakE3dDFLR1MwVlVfUTVncTFy?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 18 Dec 2026 23:34:03 GMT
- [個股動態報導內容-3758537B-6572-4EA9-A294-A6D6AA65E1AD - MoneyDJ](https://news.google.com/rss/articles/CBMilAFBVV95cUxNU25FNlpmWDUzV3VwbzNRX2RVX29qNnVVeEZfZHY4emVDcEdzRXBtcmcxcWh6S2tRN3ZlNE9MbmNiaG5LLXBBZUg3TVl0ejExY1NENnBPb3BLNVdSRjZ4S3dRLTZhMENFWUxGYVJFZERHN1lyRWVGRkpMekpqZXU0c0ZqTHVETzBNVDVJWlF4czU5Q3du?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 18 Dec 2026 23:35:39 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：股海自由行／台股作帳行情發酵 拚擴量收復40K | 證券達人 | 證券 - 經濟日報；台股擂台／挑戰者「股市御錢術」楊育華 本周選南亞科、華邦電 - 經濟日報；台股擂台／周冠軍「股市軒昂」張嘉軒 本周看好亞光、健鼎 | 台股擂台 | 證券 - 經濟日報

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [股海自由行／台股作帳行情發酵 拚擴量收復40K | 證券達人 | 證券 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE9pcW9zeUFjT2JseFRIX09lbVlTdXQxbmhkLURtaHpkcm5sM2Z5Ym5ac3JFRlBHTllpbEoyVEtDN3RXUlJWc21rOEJLY3luRnlVVy1Lc0gwTDJkdw?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 19 Dec 2026 17:44:53 GMT
- [台股擂台／挑戰者「股市御錢術」楊育華 本周選南亞科、華邦電 - 經濟日報](https://news.google.com/rss/articles/CBMiXEFVX3lxTE1pYUJubUJDTmNwaTkxd2lwRWNfTDI4Q1hNZ3NpZmlmczgyTm82QnVORjFtMDBMSWFISDRfWl83Nm5YVURHSDREbHdQeWZtQ3RuNGJhVlpNekE4dWRH?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 19 Dec 2026 15:21:30 GMT
- [台股擂台／周冠軍「股市軒昂」張嘉軒 本周看好亞光、健鼎 | 台股擂台 | 證券 - 經濟日報](https://news.google.com/rss/articles/CBMiXEFVX3lxTFBLMHBKMHhXaGhuU0cyLXNGeWUzMVM2Z3M4aVVGVUxSb3FvdDVMN3BGcDFRLUkxc004VzBmZWF4ZF9kZU1DY1NrSTVmRmM0NmxESk11b0JJSW5nY1NZ?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 19 Dec 2026 15:25:45 GMT

## 新興題材：B555

摘要：新興題材：B555 相關新聞集中在：個股動態報導內容-E96B0EDA-B555-4E38-A0F6-51269263032E - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [個股動態報導內容-E96B0EDA-B555-4E38-A0F6-51269263032E - MoneyDJ](https://news.google.com/rss/articles/CBMilAFBVV95cUxObFJpSS10d29qWWVDWU56Q2xjam1yNmZxdkxxbnJ0MFY4WEIweUZsTTFLdDhDWXBfWE5wLXI1SzV3djZNWGJhYXF4MVk4YUNMV2lpUGYzeXZVcVdKbW5zZXhuamlkMkFwOGFZb25rZjlEc1hiNl9zcGlKeTYwZHZaQWlZakE3dDFLR1MwVlVfUTVncTFy?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 18 Dec 2026 23:34:03 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
