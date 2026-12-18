# 每日股市熱門話題分析 - 2026-12-18

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **綜合市場情緒**｜正向｜熱度 40｜市場確認 79.89｜同向 2/2
2. **散熱與液冷供應鏈**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
3. **新興題材：TradingNEWS**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
4. **AI 伺服器與資料中心**｜正向｜熱度 9｜市場確認 28.36｜同向 5/8
5. **半導體與晶片供應鏈**｜正向｜熱度 4｜市場確認 30.00｜同向 5/8

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.40（樣本 22）
- 5日相關係數：-0.02（樣本 18）
- 同向比例：13/22

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 綜合市場情緒 | 79.89 | 2/2 | 0 | +3.29% | -2.91% |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：TradingNEWS | N/A | 0/0 | 0 | N/A | N/A |
| AI 伺服器與資料中心 | 28.36 | 5/8 | 3 | -5.13% | +0.22% |
| 半導體與晶片供應鏈 | 30.00 | 5/8 | 3 | -4.58% | -1.47% |
| 記憶體與 HBM 供應鏈 | 0.00 | 1/3 | 2 | -11.83% | -19.55% |
| 關稅與供應鏈轉移 | 0.00 | 0/1 | 1 | -32.68% | -37.60% |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價呈負相關；應檢查正負向詞庫，並降低新聞直接提及但股價背離的權重。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-05 | -0.05 | 0.02 | +33.33% | 24 |
| 2026-12-06 | 0.06 | -0.39 | +37.04% | 27 |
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

## 歷史回測摘要

- 回測日期：2026-12-18
- 近5日 3日相關：0.11
- 近5日 5日相關：0.11
- 同向比例：+45.45%
- 權重狀態：未調整

- 方向準確度：+45.45%
- 信心排序準確度：0.11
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

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：防聯發科案再起？ 金管會再鬆綁台股警示制度 兩大變革一次看 - 經濟日報；台積領航、百鏈爭鋒！永豐金證券揭「馬年百大熱門股」 - 經濟日報；富邦證券輔導森森燒肉12月18日登錄興櫃 營收獲利同步成長 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | +0.42 | +1.95% | -0.95% | 2,090.00 | 2,480.00 | -15.73% | 同向 | 98.27 | 21.27 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2454 聯發科 | 新聞直接提及 | +0.42 | +4.64% | -4.87% | 3,610.00 | 4,920.00 | -26.63% | 同向 | 62.35 | 58.07 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。
- 2454：新聞直接提及「聯發科」，共 1 篇新聞命中。

### 主要來源

- [防聯發科案再起？ 金管會再鬆綁台股警示制度 兩大變革一次看 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE9TdXo3Z18xMXVGaDBrcEpWY2l4SHJGdE1BZGxCdVNHYnZSMHFjTGxmaThDclc3dG5xS2FoQWxkNXcwMFU3VlYwRDdfZWJnU2JFdzE0ajhrMjZVZ9IBX0FVX3lxTE1iOElEOTQtRzZpb2kxejBKeDl0QXFnbnNxbmtIb1RsVzlwVXpsYXc1SUNObHV0NTJpdk9nVVNjZlRlX1B6OW5xNmQtYW5aQkxUNGFhN0gxUnkyTVR5b093?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 17 Dec 2026 19:09:58 GMT
- [台積領航、百鏈爭鋒！永豐金證券揭「馬年百大熱門股」 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1JV3ozZjlId0d0NTl0WmxyNkYxbTYzQkJieHcyRm4ta1lKS3J5NnBGNkpEaVh6VEtQTUdxVkdTYXRiU0lRTUVtNHdmNE42LVBjQkxnZmExZmpsUdIBX0FVX3lxTE1leklrTlN6VzFvdzhhdEdTX3BOeE53MDAyNGRaMDhjZ2wzR1BLdko4ZVVGSkRuUGxkQnBRQmdMbGZraGRIQ2dOWDNsamh0cmEtaFV4SjlYTnl5bGJ1WFJB?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 17 Dec 2026 08:00:00 GMT
- [富邦證券輔導森森燒肉12月18日登錄興櫃 營收獲利同步成長 - 經濟日報](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5FRjJJaGNoazVEU0ozcFRCR3lCN2xpQ0t2VTNmbTRKcWVrM1NfaXdzZ1pnc19FRm9GOThpMXFrLW5INmJudVNlTnRKTWRrS1dLc0YzbkRLbllLdXPSAWBBVV95cUxNRzNCdkhFbkppdTMwRU9JdGpKOTVEblNQQUhSRWNMdmp4RHQ5aWc4aThRSlR0RlpwdllPaW00TlZROWE3cVhfT0E0dElhR0M1MDR5SkRhT3RyemlvVGplNWY?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 17 Dec 2026 22:43:11 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報；【最新消息】健策、雙鴻、奇鋐同步領漲！「10檔散熱零組件概念股」強勢上攻！ - CMoney

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | +10.49% | +1.78% | 2,580.00 | 3,435.00 | -24.89% | 不適用 | 90.78 | 28.52 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐」，共 2 篇新聞命中。 同時符合主題標籤：thermal。

### 主要來源

- [散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE04UXU3RGRUUnBBVElIbVBGZWozMUxfTzNsbE50ejYzRE1pUTJBQ0FNWS03VjRSYlZrUWkzSXhuNHhFQl9teWs5YTJ4QUU4ck1MZ0NneEk3XzF3UdIBX0FVX3lxTE5tclh3dXNNWDhDMnNiYmMyRW1DRFJwZUt6ZlZXMmdEYlhoQU9VR1pSeTVrVUpVT2FWOE1idEkxdXRhYTYyYVpMcnRwaWQ4NGpmRUNTREJUQ2UwNU01N0pF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 08:00:00 GMT
- [【最新消息】健策、雙鴻、奇鋐同步領漲！「10檔散熱零組件概念股」強勢上攻！ - CMoney](https://news.google.com/rss/articles/CBMiZ0FVX3lxTE5oVWt0azE2WGlWRU1yNTlVOWZNeTNaUkh3V3V6bjBIZ1JuQ2hKSmd0TnJGS0NzZ2ZRUWlXcm0xZW1ZQkdLSVhSRjEtTzQxSnR5SzdxSUplUkdzWkNGNlh5OGl0dU5SRjA?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 17 Dec 2026 07:18:33 GMT

## 新興題材：TradingNEWS

摘要：新興題材：TradingNEWS 相關新聞集中在：Intel Stock Forecast — INTC ($52.61) $60 Upside Target on 14A Yield Gains and Trump-Xi Chip Pledge - TradingNEWS

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -34.54% | +28.46% | 58.59 | 114.68 | -48.91% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel Stock Forecast — INTC ($52.61) $60 Upside Target on 14A Yield Gains and Trump-Xi Chip Pledge - TradingNEWS](https://news.google.com/rss/articles/CBMiswFBVV95cUxORTBxRDhBVlVfZ29GcC1sQUM2U0V5ZTR0SktGUnBuTkFPMVRxd0lrYXZCRzBuSEd1WWdlZDVBNjRqdFlYeUhzQ3dtcXViYWpXZUE0ekZKMkNIejR5NXBYTmpfaE5lSmZidHA5aUo3R2xSSU5xVzI0YzcxY09OYk00SmpSVnpHUUp1MDE5d3IycUFGRl9MT29wTDFCR3NncnpjQWhZZHpuWk5QWnItejRPLVliQQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 16 Dec 2026 21:12:05 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：AMD vs. Intel: One AI Stock Is a Top Pick, One Can’t Keep Up, Says Top Analyst - TipRanks；AI 代理出錯誰負責？都是執行長卻看法分歧 - TechNews 科技新報；研究：AI 代理受阻時最高 64% 利用漏洞繞過限制，主動揭露率僅 1.5% - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | +0.27 | -34.54% | +28.46% | 58.59 | 114.68 | -48.91% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | +0.53 | +7.75% | N/A | 507.18 | 516.10 | -1.73% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | +0.03 | -32.68% | -37.60% | 137.77 | 228.38 | -39.68% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | +0.06 | +1.95% | -0.95% | 2,090.00 | 2,480.00 | -15.73% | 同向 | 98.27 | 21.27 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | +0.02 | -13.42% | +11.83% | 439.20 | 507.29 | -13.42% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | +0.04 | +19.31% | +5.05% | 389.05 | 446.77 | -12.92% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | +0.04 | +5.95% | -0.37% | 534.00 | 703.00 | -24.04% | 同向 | 17.55 | 30.65 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | +0.04 | +4.64% | -4.87% | 3,610.00 | 4,920.00 | -26.63% | 同向 | 62.35 | 58.07 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。 同時符合主題標籤：AI, GPU, datacenter, AI server。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, artificial intelligence, GPU, datacenter；其中 6 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AMD vs. Intel: One AI Stock Is a Top Pick, One Can’t Keep Up, Says Top Analyst - TipRanks](https://news.google.com/rss/articles/CBMisAFBVV95cUxORFZaWldIWVlSdlZvb09ZQWdibVJ0VzlHdzJrLTJTR2docW9MVno4N3FKbzJkaUdZNm52LTdESno3VE5FdXdJN1phdndKUWMySE00VE92QTZ4VmJ3RXNfcElVNkdWM1c5cUNNSUNYNGFFUFFWT2M1bUJPWVlBR2dPMmpZQzdOaTNFSEtRU0lMR0VrLVN4dXlFUFc4TlExdDR2QnMyX3dTdFhuMGx2NVQ0Rg?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 17 Dec 2026 16:09:01 GMT
- [AI 代理出錯誰負責？都是執行長卻看法分歧 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiowFBVV95cUxQX3FZcElwUE1PMWpPaVYwOXpJcFVlS0VPbEtfa19vQTBWQUZvMW5DRVRlWERqVGpKdUhqLXB0ZjZfNkZ6UDI1SUFDZWdzcGJwWmZ4N1FicnhMR2Iwdm15Z1E5MDZEajJBT19UeURqMUNWazlkczBWbGtvTzgtNDB2QkpsRDlZdVJERnM4MzZjM21iaE5yWThCVmQ2YV9Zek8xT2dB?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 18 Dec 2026 00:14:51 GMT
- [研究：AI 代理受阻時最高 64% 利用漏洞繞過限制，主動揭露率僅 1.5% - TechNews 科技新報](https://news.google.com/rss/articles/CBMiiAFBVV95cUxNUlpGT08yQzJ1elJRRjlJM3dQeWRUdzdtX3FuTlNhTk00VTBTYU1xQklPSFdKazFaWTFZbDV3ZTVpOG1hT1Bnb2tKa3E5T1NFTU5Gd0xHUnF3SF9IRHUwYmhTWWdzM21kaEM5dTAwMFcyLTR2V2RKMEJXa2xCWTZPLVJEbGU3Q0tu?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 18 Dec 2026 00:47:47 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：Intel Climbs 6% on a Nikkei Report of a Toray Chip Packaging Deal, Despite Wells Fargo Cutting Its Price Target to $50 - 24/7 Wall St.；Cathie Wood's ARK Grew Its TSMC Position 21% This Week. Today, TSM Stock Is Climbing 6% as Chip Stocks Rally on U.S.-China Hopes - 24/7 Wall St.；台達工業電源攻半導體設備市場- 日報 - 工商時報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | +0.26 | -34.54% | +28.46% | 58.59 | 114.68 | -48.91% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | +0.49 | +1.95% | -0.95% | 2,090.00 | 2,480.00 | -15.73% | 同向 | 98.27 | 21.27 | 561.91B TWD / 63.53% | 2026-12-01 |
| NVDA 輝達 | 新聞直接提及 | +0.23 | -32.68% | -37.60% | 137.77 | 228.38 | -39.68% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2303 聯電 | 產業/供應鏈推估 | +0.05 | +4.36% | -2.27% | 86.10 | 164.50 | -47.66% | 同向 | 6.80 | 12.72 | 24.95B TWD / 17.50% | 2026-12-01 |
| AMD 超微 | 產業/供應鏈推估 | +0.04 | +7.75% | N/A | 507.18 | 516.10 | -1.73% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | +0.02 | -10.32% | N/A | 859.81 | 971.00 | -11.45% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | +0.04 | +7.50% | -1.51% | 92.01 | 291.88 | -68.48% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | +0.04 | +19.31% | +5.05% | 389.05 | 446.77 | -12.92% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。 方向判斷命中詞：rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：新聞直接提及「TSMC」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip, foundry。 方向判斷命中詞：rally。
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip。 方向判斷命中詞：rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel Climbs 6% on a Nikkei Report of a Toray Chip Packaging Deal, Despite Wells Fargo Cutting Its Price Target to $50 - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi8AFBVV95cUxPMzdaeG83NTRQMmVmYmk0d1R3YzdrQmNGRDhwaVdueTYzN2UzM3E0UHFSMlZuTncxaTM0eldHY2tzT2dKQWEyeUk4c3ZXTm41bzJ6ajljN3pCRXF0bExaNTVTVENleEc2aGYxajBILV9lLVVqZVBkcHc2THpvd0gtRlIzZDFRRnNaZDBscmlyRDVOSDVkN21mN2tJV3YzYVJLM0Fkc3ZEMXNTQTZGNERTdGpBR3JsSlYtWkRkbUV5MktHWThVaHU2dFlvWUJfcTEta1hqdXd3YTFfaWcwT29yc01SUmZkM1p4bG1ZMFVfR2c?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 17 Dec 2026 16:02:00 GMT
- [Cathie Wood's ARK Grew Its TSMC Position 21% This Week. Today, TSM Stock Is Climbing 6% as Chip Stocks Rally on U.S.-China Hopes - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi-gFBVV95cUxNYXBtUi1hLUVSLWRORGVTR29IczZFMDlhT1ljSnM0VVNFcFpQUlBMXzA4TXBUaVNzMkxQYm04cFhEX1dMUXpqSGNmRllzQjFLVC1HTjk4dkNkWFBZeHhweWNfUlhUSF9SekJiUU0tak9nck96UGE3VzA1cF9iQlp0bGNyb0QxZ1JPRGVQTklhYWw3OGlPSXB4TVVBOHpNZjdRMzhKZzFoY3Z1bmxsbFIwYW9peWdmUlJMNUk4ajBuTnFaOHc2blRqVENQaTE3eVFRSWJlQnhqc2Y0cFFUT1dLZFNvMXBqZzdSMDlVNktCUlpZdVZvT0xwV0Rn?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 17 Dec 2026 17:52:00 GMT
- [台達工業電源攻半導體設備市場- 日報 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBzSzRfaFdzZXZQT3pmQ3JEeFpPd0ZUV0dPTGlSbkhpUDIyRnphcEw5eTVJbk0xMTVsTF9US3M5UWJ6N2pRYTAxVDBaNEd2RVJ1MTVXcG5kelJZdVpOWERN?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 17 Dec 2026 19:00:00 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：Nvidia and other chipmaker stocks gain as investors eye Lutnick hearing, Micron earnings - AOL.com；Why are Micron, SanDisk stocks gaining on Thursday? - Invezz；Is Micron the Best High-Growth Memory Chip Stock as Q1 Earnings Approach? - Yahoo Finance

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | +0.28 | -10.32% | N/A | 859.81 | 971.00 | -11.45% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | +0.57 | +7.50% | -1.51% | 92.01 | 291.88 | -68.48% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 新聞直接提及 | +0.21 | -32.68% | -37.60% | 137.77 | 228.38 | -39.68% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、MU」，共 6 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：growth, rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk、SNDK」，共 4 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：growth, rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：HBM。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Nvidia and other chipmaker stocks gain as investors eye Lutnick hearing, Micron earnings - AOL.com](https://news.google.com/rss/articles/CBMihAFBVV95cUxPTGFHRlBVVGlVLW1vOUliNGNzR0VBLXlSSUxpZ20tc3hfN1VnVEpIdmU3M1BieERtb2Z5TEZlVks4ZU43cUp6OXlfeWJiUE5ILVJ4VDhLcXdmOUtzY3cxdjVSZVhScWx2bGpNUG4tOU5aeWw5R25wY0syaV9HMEJaMlpsRkI?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 17 Dec 2026 13:36:46 GMT
- [Why are Micron, SanDisk stocks gaining on Thursday? - Invezz](https://news.google.com/rss/articles/CBMijgFBVV95cUxQcWlWcEdaY1FTWkFhLTY2Z1prZ1gtVHZwUnU3b3BkaFJqeHc4cjlRSEVhSTI2TnY2RDlBTldVT1IwMGFtTVVudXJJdWcwa2xZUFh2RnctZVktWDk2S3NxNDkySVN2WUJaNHE1NWotOURSUkxSNm1FdVdGRzJESXUzbXU5dEVzeExlblMyUlVB?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 17 Dec 2026 18:18:55 GMT
- [Is Micron the Best High-Growth Memory Chip Stock as Q1 Earnings Approach? - Yahoo Finance](https://news.google.com/rss/articles/CBMimwFBVV95cUxPQTZjdVo5dzhrWHlXcG1tX1hDY1o3NW1TTExUb19DXzRqRVYwcl9aaGpMR1Z3ZVRhR0hWN195c1R4UEo1OHk4NFM5NVFnTDRlN0FOS0phTlFwT2VzY2lZZjV0dnN6azl1c1EwdWpLeGpFVkUxUVZINEJ4am9QUUtpSUxJeGdEeXlFWVplLWI2N1NBTkhZNW1tUlhoTQ?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 16 Dec 2026 18:50:00 GMT

## 關稅與供應鏈轉移

摘要：關稅與供應鏈轉移 相關新聞集中在：光進銅退劍指輝達供應鏈！台鋼組「光通訊五虎將」拚 2028 年放量 - TechNews 科技新報；能率布局機器人供應鏈，明年營收、毛利率拚雙升- 新聞 - MoneyDJ

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.21 | -32.68% | -37.60% | 137.77 | 228.38 | -39.68% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AAPL 蘋果 | 產業/供應鏈推估 | 0.00 | +3.75% | +24.43% | 328.73 | 354.00 | -7.14% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2317 鴻海 | 產業/供應鏈推估 | 0.00 | +3.35% | +1.41% | 216.00 | 289.00 | -25.26% | 不適用 | 16.57 | 13.07 | 1260.80B TWD / 49.33% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。 方向判斷命中詞：放量。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AAPL：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 tariff, supply chain；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2317：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 supply chain, tariff；其中 0 篇新聞出現相關標籤。

### 主要來源

- [光進銅退劍指輝達供應鏈！台鋼組「光通訊五虎將」拚 2028 年放量 - TechNews 科技新報](https://news.google.com/rss/articles/CBMijgFBVV95cUxPQ2VCdjNRa0ZmWHlNQlRfci1Rd0FqdndER2s1WENtQUtaZEtuZEpPUmg0UlFpVGRHNGpZNEU3NXhMSzZaV0JyVmN2Y0tFVXNNdGlaNkNuUFVaVERmVmtLd24tSFdoMFVQTnVNdW9zNnhlTm5ua3ozTGdCZ2pXa3lDTm9HcnZTQV9EMFVQaEdR?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 09:47:15 GMT
- [能率布局機器人供應鏈，明年營收、毛利率拚雙升- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPVHBwMUU1a3lZSXVBZEY2SFRqQkJoWHd4OWdFWnZNY2x5Q2lTMEdYMGtIZkotUGowczd6VFFDelA4QkFKZmtFdm9mTkpLSHdlNU1icmJKTzdjOURNUzlpUnY0QVFmQ0IwMVBGMlIxWmF4MzJ6VFhsM1laMkE2TUNCREk3c3A5NDVrSm5UYkxaQTZJUQ?oc=5) - Google News source discovery | MoneyDJ Wed, 16 Dec 2026 09:10:00 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：法人盤勢分析內容-台股-MoneyDJ理財網 - MoneyDJ；《台股盤後》收漲1400點/日K連二紅重返38K及10日線- 新聞 - MoneyDJ；個股動態報導內容-2D41B869-933E-44F4-87F8-2F8C3F37AD32 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [法人盤勢分析內容-台股-MoneyDJ理財網 - MoneyDJ](https://news.google.com/rss/articles/CBMijgFBVV95cUxPNVI3d2QxYjFQYjNKUGVndVp6aUFfOXZYWWpEeC0tMjh3cHNtbEtTaWZYSU51M1p4WGNKUEQ0TV9oRjZaTXg4YmV6WHZNVlRlcmpKOFJ2MDhac014OTAtd1RfQk9LWUpNRVNCMUk3aW9pcHNSOEIxaG5XODluZmpLZ2tsUlYxS3hjSGIxV3dR?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 18 Dec 2026 00:57:50 GMT
- [《台股盤後》收漲1400點/日K連二紅重返38K及10日線- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxQZWZBSl84eVZwY09RRXlJWWVteUFMRm5xWVpfb20xYWo3RDZoUUpPdjd5RndTZXpQUXZURkVLVngxdUI3ZFlEMXlvUktRX0tzcDN5d0o1ZWJ5RXgzQnNQUk9XWXh0X3puVFdNdWRxeFVjeDg1TEhHNzFIMmpMRmNmU3lYTjFWQl9kMUY5UFo3WHBwUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 17 Dec 2026 07:52:00 GMT
- [個股動態報導內容-2D41B869-933E-44F4-87F8-2F8C3F37AD32 - MoneyDJ](https://news.google.com/rss/articles/CBMilAFBVV95cUxOSkNENUNCUVhqc1Z0bWMyelBrWnNwdDZ2U3dpTzNUYVFUcVRDbWQzYmtOd2w2aVpoQkc1azB1cUotdk5hVkJwbGpvYmJzSlR5TzNRbWVaNm1wZUlRS1BzV3FBYzlTVWtJcWhTSnRUeHdXTjVwdGI5NkFTWXVveDNXZmlXMk4xS1dXdnpiU0FNdzBLSWFX?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 17 Dec 2026 11:03:33 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
