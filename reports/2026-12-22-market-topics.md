# 每日股市熱門話題分析 - 2026-12-22

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **AI 伺服器與資料中心**｜中性｜熱度 14｜市場確認 N/A｜同向 0/0
2. **散熱與液冷供應鏈**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
3. **新興題材：BigGo**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
4. **新興題材：OpenAI**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
5. **半導體與晶片供應鏈**｜中性｜熱度 8｜市場確認 21.62｜同向 4/8

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.26（樣本 10）
- 5日相關係數：-0.09（樣本 7）
- 同向比例：4/10

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| AI 伺服器與資料中心 | N/A | 0/0 | 0 | N/A | N/A |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：BigGo | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：OpenAI | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | 21.62 | 4/8 | 3 | -4.46% | +3.80% |
| 記憶體與 HBM 供應鏈 | 0.00 | 0/2 | 1 | -8.37% | +6.55% |
| 綜合市場情緒 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價呈負相關；應檢查正負向詞庫，並降低新聞直接提及但股價背離的權重。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-12-21 | N/A | N/A | +100.00% | 1 |
| 2026-12-22 | -0.26 | -0.09 | +40.00% | 10 |

## 歷史回測摘要

- 回測日期：2026-12-22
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

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：Did Server Chip Demand Just Shift Intel (INTC) Investment Narrative? - Simply Wall St；AI 打亂資安轉型時程，微軟提前兩年推動 PQC 導入 - TechNews 科技新報；黃仁勳年終信向輝達員工致歉，並敦促在 AI 保持領先 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -30.88% | -35.94% | 141.44 | 228.38 | -38.07% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -33.86% | +29.80% | 59.20 | 114.68 | -48.38% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| MSFT 微軟 | 新聞直接提及 | 0.00 | -9.57% | +16.81% | 458.76 | 507.29 | -9.57% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | +7.27% | N/A | 504.94 | 516.10 | -2.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | +8.66% | +7.07% | 2,165.00 | 2,480.00 | -12.70% | 不適用 | 98.27 | 22.34 | 561.91B TWD / 63.53% | 2026-12-01 |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | +22.60% | +7.95% | 399.79 | 446.77 | -10.52% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | 0.00 | +11.38% | +8.73% | 549.00 | 703.00 | -21.91% | 不適用 | 17.55 | 31.46 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | 0.00 | +9.12% | +11.01% | 3,850.00 | 4,920.00 | -21.75% | 不適用 | 62.35 | 61.61 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 2 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。 方向判斷命中詞：恐, 續強。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。 方向判斷命中詞：恐, 續強。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- MSFT：新聞直接提及「微軟」，共 1 篇新聞命中。 同時符合主題標籤：AI, datacenter。 方向判斷命中詞：恐, 續強。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Did Server Chip Demand Just Shift Intel (INTC) Investment Narrative? - Simply Wall St](https://news.google.com/rss/articles/CBMiygFBVV95cUxQT1Y5Q2pnNUR6d29vWGFNbGZuckxiYU1iSWF6VmtSUnBBV2JpRUY4OFhrUW9mNWZXeFh5czVzZVNZam9wOFk5WnJBNkpVTEFiRWo0cjlIeU5oLW53QmRwRUk0T0kya3VmeUlyR0x2ZkJIYlVsWEIwQ0pjX3NwME1uQUxhZTVPeTEzejA5Y196bUE5NmZWMDdXdnBkZXVfLTh6dDJncG1xVXptYWJLVnBNUE4wZFlqdEVvNzBOWG1Od1Y5T3ZHNlpXWTNB0gHPAUFVX3lxTE42VHRVSGxDemlrYjE5SFpIS3F5Vk5XRnRfR1FaZTcwOUxVUFJKaS1BQlV6TGZJZG1TcklJU2M0TmdhS2hRa2hYMnBSN3VHWWJPRHlwQ3puOFFMcjdyX0M0aUJYazNaMmFJTjZIR0RtTmFTTXdjb1lfU0lJM1RjTE5yTDZhY21aNVRFSmRVMjYxVnVXWnhDcDlILUJEdnJsczZpQXF1QTk3d3BjX29ZRXAzTzNHOTJTWXBxWVZsYWE0R1VSaGJKckZlVmhFSllLWQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 20 Dec 2026 16:10:00 GMT
- [AI 打亂資安轉型時程，微軟提前兩年推動 PQC 導入 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiZ0FVX3lxTE9LUlRESm50cDNPSjcwdmtfNmtBVjVwNTM3XzRqN3RPTDcxYXctSlk4Y28ya2ZXMnNxUVJVanpkQVRRNExadHJBdW5nMzZXRXNKWTZiV2g2bktfNnVTVlhDSzkzQnJ3U3c?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 22 Dec 2026 01:55:00 GMT
- [黃仁勳年終信向輝達員工致歉，並敦促在 AI 保持領先 - TechNews 科技新報](https://news.google.com/rss/articles/CBMingFBVV95cUxQdHd4bmk2QlVaamwtWFY0WVhieXdHWHBLQXFoYkpPNk1nLVpfSkY3OVV5ZGhhQlVleTlrRkU1dmdxWlNJQU9EakpzeGtVTTJPcW5nNG5maG0yb0FoYWhNRlFDWE1mcVc5TWZTNENoOHdiWlgwbkV1di1rNFZxLWZoT3pkSVoyV0M0cTFJNDh3dnA2NjBYQlJzSTFNZnVNZw?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 22 Dec 2026 01:42:29 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | +5.30% | +6.42% | 2,395.00 | 3,435.00 | -30.28% | 不適用 | 90.78 | 27.47 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐」，共 1 篇新聞命中。 同時符合主題標籤：thermal。

### 主要來源

- [散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE04UXU3RGRUUnBBVElIbVBGZWozMUxfTzNsbE50ejYzRE1pUTJBQ0FNWS03VjRSYlZrUWkzSXhuNHhFQl9teWs5YTJ4QUU4ck1MZ0NneEk3XzF3UdIBX0FVX3lxTE5tclh3dXNNWDhDMnNiYmMyRW1DRFJwZUt6ZlZXMmdEYlhoQU9VR1pSeTVrVUpVT2FWOE1idEkxdXRhYTYyYVpMcnRwaWQ4NGpmRUNTREJUQ2UwNU01N0pF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 20 Dec 2026 08:00:00 GMT

## 新興題材：BigGo

摘要：新興題材：BigGo 相關新聞集中在：Intel's $23 Billion August Share Sale Turns Sour: $95 Subscription Price Now Down 38%, Cramer Admits Mistake and Rotates Into AMD - BigGo Finance

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| AMD 超微 | 新聞直接提及 | 0.00 | +7.27% | N/A | 504.94 | 516.10 | -2.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -33.86% | +29.80% | 59.20 | 114.68 | -48.38% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel's $23 Billion August Share Sale Turns Sour: $95 Subscription Price Now Down 38%, Cramer Admits Mistake and Rotates Into AMD - BigGo Finance](https://news.google.com/rss/articles/CBMidkFVX3lxTE5LSV9kaWZhOVBHMHZsLVd6VnQ2T2FFenMzUmp5dC1VN2FPX2VLSktfMVJZUlAzVXppQlZ3ZWNNb2x4RGlGcWdnUnFpUjUwYTlMS0tiUUZJdS1fOV9DX29FLUVDYVRjaHpXLXJqMVAtRzQ0UDJmUHc?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 21 Dec 2026 14:05:00 GMT

## 新興題材：OpenAI

摘要：新興題材：OpenAI 相關新聞集中在：OpenAI offers select firms access to powerful internal AI models days after agents go off-script - Reuters；Anthropic and OpenAI announce new models as safety debate intensifies - CNBC

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MSFT 微軟 | 新聞直接提及 | 0.00 | -9.57% | +16.81% | 458.76 | 507.29 | -9.57% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MSFT：新聞直接提及「OpenAI」，共 2 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [OpenAI offers select firms access to powerful internal AI models days after agents go off-script - Reuters](https://news.google.com/rss/articles/CBMi1wFBVV95cUxQRGJUWEJTZzVjaExEa0lsczZsd1RmWTNwZ0xjM0R2VV9BXzVEMmEwN1d5bU93U1FJNlpDVzJ6SnJLRGpIT3lMc21FX25XSndmckc0UTFZSXgzTFpKREdFQWJPaUttN1pHYUZIS3o4bS15SDVlcm05dzN0clhlSzNXSHZMdkR3dnJDOFhCQUJhQm85SFZ0TlQwMVpkRGVMOENhdjRndzJfUmhXaWpyd2kzaDJ3MzZxaEloQTlGX3lwcjFvYXV4c0pzVjdBSGVIdkpjUDYtU2NmMA?oc=5) - https://news.google.com/rss/search?q=site%3Areuters.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 21 Dec 2026 22:46:30 GMT
- [Anthropic and OpenAI announce new models as safety debate intensifies - CNBC](https://news.google.com/rss/articles/CBMiggFBVV95cUxPT2tWdXQxSlM5UU5QVjRpLUt3SjdXN08yZ29BTDN6TDQ3dGw1VVZlOWlOQ2h4VEZXM3lyNWpUb0xvSTdpUmtDU0prUlYtRHBsOFZqSkt2cjBtTGo1RUFpSjN6T0FZdG0wcDUwQTF5ZGR1ZmhXTkhMWnhrOWt5ektlWEVB0gGHAUFVX3lxTE5FUFUyM1VybXJQSlFEamRBY1BndTFHWGRObklKeXp3WXVCUjVSdGk3bFJJb0M0eVRXR1VzdmlfWmRJOTZDS1dIXy04c1gxUHB1T1U5UzVjWUZJSmVTRm1uUWFId1Y3ZjIySnBPRm1uaVY1a1JxdGZ3d29hTHhtTlpPMHJsWE9sOA?oc=5) - https://news.google.com/rss/search?q=site%3Acnbc.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 21 Dec 2026 19:30:01 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：Cathie Wood's ARK Boosted Its AMD Stake by 14% in Two Weeks. The Chip Stock Just Fell 3% Today After an 18% Weekly Surge - 24/7 Wall St.；Did Server Chip Demand Just Shift Intel (INTC) Investment Narrative? - Simply Wall St；美股｜半導體族群多空分歧 博通、萊迪思突圍 ASIC、邊緣AI有亮點 台廠誰能沾到光？ - 工商時報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | +0.27 | -33.86% | +29.80% | 59.20 | 114.68 | -48.38% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 新聞直接提及 | +0.24 | -30.88% | -35.94% | 141.44 | 228.38 | -38.07% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | +0.49 | +7.27% | N/A | 504.94 | 516.10 | -2.16% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 新聞直接提及 | +0.49 | +22.60% | +7.95% | 399.79 | 446.77 | -10.52% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | +0.05 | +8.66% | +7.07% | 2,165.00 | 2,480.00 | -12.70% | 同向 | 98.27 | 22.34 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | +0.05 | +7.26% | +7.39% | 88.00 | 164.50 | -46.50% | 同向 | 6.80 | 13.09 | 24.95B TWD / 17.50% | 2026-12-01 |
| MU 美光 | 產業/供應鏈推估 | +0.02 | -16.56% | N/A | 800.00 | 971.00 | -17.61% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | +0.03 | -0.17% | +6.55% | 91.85 | 291.88 | -68.53% | 未明確 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。 方向判斷命中詞：surge。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip。 方向判斷命中詞：恐, surge, 續強。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip。 方向判斷命中詞：surge。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Cathie Wood's ARK Boosted Its AMD Stake by 14% in Two Weeks. The Chip Stock Just Fell 3% Today After an 18% Weekly Surge - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi8AFBVV95cUxPb1BtdWtIUjVkV19ONVlIeGhDeWdNUzFPT2h4aTQ3bUgwU1dqX1k2cWxvRGg0cWZCNGJISGVuRmdrLS1GYUtjTkl5YXNsbGFFdkdfMXA4akpjeTNET3pqMmw3aUFDSEt5SjVCWWlOemRiSXVLWkN5OUQyY1VocUFhUkNKT2ZSWkNlZndCRFc0SEFuYkxnXy1kUlh4VjZEbnlueXFtSllIc3FMUTR2ODY2NW4yOUFKa3FvWENjMWtCUnIyVWFMeDF0cWd4eks0RHFSYmVmNXBqSWRkV05fMDNlaHpoQWdUaW9mTVlhZ1ZTTUc?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 21 Dec 2026 17:58:00 GMT
- [Did Server Chip Demand Just Shift Intel (INTC) Investment Narrative? - Simply Wall St](https://news.google.com/rss/articles/CBMiygFBVV95cUxQT1Y5Q2pnNUR6d29vWGFNbGZuckxiYU1iSWF6VmtSUnBBV2JpRUY4OFhrUW9mNWZXeFh5czVzZVNZam9wOFk5WnJBNkpVTEFiRWo0cjlIeU5oLW53QmRwRUk0T0kya3VmeUlyR0x2ZkJIYlVsWEIwQ0pjX3NwME1uQUxhZTVPeTEzejA5Y196bUE5NmZWMDdXdnBkZXVfLTh6dDJncG1xVXptYWJLVnBNUE4wZFlqdEVvNzBOWG1Od1Y5T3ZHNlpXWTNB0gHPAUFVX3lxTE42VHRVSGxDemlrYjE5SFpIS3F5Vk5XRnRfR1FaZTcwOUxVUFJKaS1BQlV6TGZJZG1TcklJU2M0TmdhS2hRa2hYMnBSN3VHWWJPRHlwQ3puOFFMcjdyX0M0aUJYazNaMmFJTjZIR0RtTmFTTXdjb1lfU0lJM1RjTE5yTDZhY21aNVRFSmRVMjYxVnVXWnhDcDlILUJEdnJsczZpQXF1QTk3d3BjX29ZRXAzTzNHOTJTWXBxWVZsYWE0R1VSaGJKckZlVmhFSllLWQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 20 Dec 2026 16:10:00 GMT
- [美股｜半導體族群多空分歧 博通、萊迪思突圍 ASIC、邊緣AI有亮點 台廠誰能沾到光？ - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9POWt6SGczSm1RRThXT3Q3dWpKMFlYOXNYdV9pMUNaRzRBbnEwZVlrRWdjMUlLSW9jaHRydkFQX0hPREtsTGIzazVKVzN2OEx4bEs4V2NJYTlHT0wyeDlF?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 22 Dec 2026 00:51:00 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：Micron Turned $10,000 Into $95,000 in 5 Years. Sandisk Just Lost 54% in 3 Months - 24/7 Wall St.；'Guilty Until Proven Innocent,' Says Dan Ives of Memory Stocks. SanDisk Is Sliding 4% Today, Denting Its 199% Rally This Year - 24/7 Wall St.；Micron’s Revenue More Than Quadrupled. Here’s Where The Stock is Headed - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | +0.28 | -16.56% | N/A | 800.00 | 971.00 | -17.61% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | +0.42 | -0.17% | +6.55% | 91.85 | 291.88 | -68.53% | 未明確 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -30.88% | -35.94% | 141.44 | 228.38 | -38.07% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、memory」，共 4 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk」，共 2 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 HBM；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Micron Turned $10,000 Into $95,000 in 5 Years. Sandisk Just Lost 54% in 3 Months - 24/7 Wall St.](https://news.google.com/rss/articles/CBMiugFBVV95cUxQdEtnUVNzSTVHMnVFa3prQi1GUEZMdzdMcEJfSE9CQ0pJLUdwQkQ1NElKSVcxMmZ3MURCWUVMV0pEOWd0TFRMQkdZU0Q3Ymp0c2dzS0pjMVhYTnVyQlYyZk1WZWFITEpidXlmWHhXY01hLTJKdGgwRXZmZS1qSWVmTVI1WVR0NnUwVUVoNHpyWHNsWjNVMTNxRThsMUZCRS1tZ2lRSW5aVUo1QmFXUHY0QUd3SkRJV1ctd3c?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 21 Dec 2026 13:45:00 GMT
- ['Guilty Until Proven Innocent,' Says Dan Ives of Memory Stocks. SanDisk Is Sliding 4% Today, Denting Its 199% Rally This Year - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi9AFBVV95cUxOWmQweDF1Y180NS15MjRMc2VNWmtLM3g1eGg5V1VuZ0ZwREZfUDZwV2NHV0tMZWVCVHJYWjZpYWZXQVRKRnhheWp3c1E5ZC1kenp3dzZTOUJyRjljTEktX2Z4UTNaa19zY1NhMERpaFA4SGxRdW5ka0xwblZPMC1RQy1UekFDeU1CRjBCTC1hU1NYbzFZVzN4SE5lUDdVUDZROGVHemJBd3RySHhwa0d1bERBRFFiNlRMWmdCdm1MVks3dWZiSWpVLUo1QjQ4UmJlVXZNV1VnMjJpOE5ZSTV1OVJpOGl3dGYtTzloVDA5czZ4Mzh2?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 21 Dec 2026 16:08:00 GMT
- [Micron’s Revenue More Than Quadrupled. Here’s Where The Stock is Headed - 24/7 Wall St.](https://news.google.com/rss/articles/CBMisgFBVV95cUxPRUdXeS04Nm15OG5BWE9YQ0JvOXVqQ3drZngzQVplM1pDSXkyZUMwM3lxWFhrMmowbHJlNGVnWkVJS3hMeVd5RnJCb1VvY1dlQS1yb0F6d0VjZVlCRFZVQ2dKYktEbWlPdHJXaUo3UU5YNFNLVkh2V0xuZExfVi1xSnc4Qnh4c2xIRnpiQ1pvZjhpLXJTQVpIcWN4dUgzRW5UVTNtcXNHNXdaenU3ak9lNmd3?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 21 Dec 2026 14:17:00 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：台股急彈與資金輪動，但獲利預期仍待跟上 - 頭條新聞 - 新聞 - MoneyDJ理財網；統一證券：台股技術面延續反彈 - 頭條新聞 - 新聞 - MoneyDJ理財網；台股- 新聞分類列表 - MoneyDJ理財網

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [台股急彈與資金輪動，但獲利預期仍待跟上 - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMifkFVX3lxTE82cXloaDJjZldQMVlKWGQxeEN6NmprZjFDQmU5MF9lblZKLW9RaUZnZlhFUG5GUm9Yb2NSNlZ1NHBtU3dfbzctTXVqLU8tQTloSWJxRWhLb3RHRm5QbGgxbWNoZkQxamZ1QXgxdWc5Qy1keGkwZVVzQ2JPUzdZQQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 22 Dec 2026 00:52:05 GMT
- [統一證券：台股技術面延續反彈 - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxPZWptVHpTZ09UZWt2QjAxYk9NZ1VPYm9DWFlxb1NBY1hUUGNYcF9MU05uOVd2QV9mM0NPTWdKdWUwUjhlUGhhM3VhZnlQSnNjbnZSTk85SUxPNFQxSDhoa0tjZWpBYlNnWTFOQmNWVUxPcDBPZ1JUQWY1LTczZlFCbEs1VUNSYWJ1OVNrVFBBa0o3Zw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 22 Dec 2026 00:42:00 GMT
- [台股- 新聞分類列表 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMiSkFVX3lxTE42a1Jkem96SG9kRTNoY2ZpZGxIWmNlNDdzbG9qbV9pS3dXY3FMU1FSX1VIRnp0Q3FqbTBvTk1kU243Zm9ERHlLTjNn?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 21 Dec 2026 06:05:29 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：個股動態報導內容-AE6EDC17-E866-4A07-A024-17548C3ABB36 - MoneyDJ；《台股盤後》量縮收漲1083點，收復39K、重返月線 - 頭條新聞 - 新聞 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [個股動態報導內容-AE6EDC17-E866-4A07-A024-17548C3ABB36 - MoneyDJ](https://news.google.com/rss/articles/CBMilAFBVV95cUxNbnFZVWpfUXRYRjlSeUo0QXk1RVNFblNrbW9ITDlzanNsemlRNnRoZ1ZlN1RnS2RxMEFIZ2JEaGhJay1IQTI2UjlPenpOaktUVzc3MHFKd0lKb09GdHBzNmR1RUh0UWxremdhZEdsUzU2WjdZTXpoUnJRQ0lrZzlhSlQyTF9vY0JpMDhzREQtN3NpdHoz?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 21 Dec 2026 22:31:54 GMT
- [《台股盤後》量縮收漲1083點，收復39K、重返月線 - 頭條新聞 - 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMifkFVX3lxTE9sbllwcnVCd1o0ZE5DeWpsRW9QTkVOSlpXdzFkVlpfOGk2eS1nSFk2Y0VJNjVUQzQ2eklqU3JybmF5OWJjQUtTUi1vWDI5ZzJSZ1R1X05yX2dkcGtaSEk3aklnSVhsY0N5eTBCQTVZdE5GUmZJcWxuTWx5dFM5dw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 21 Dec 2026 08:04:19 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
