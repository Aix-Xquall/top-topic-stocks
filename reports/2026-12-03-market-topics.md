# 每日股市熱門話題分析 - 2026-12-03

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **綜合市場情緒**｜正向｜熱度 38｜市場確認 87.88｜同向 1/1
2. **半導體與晶片供應鏈**｜中性｜熱度 6｜市場確認 80.00｜同向 5/7
3. **記憶體與 HBM 供應鏈**｜負向｜熱度 3｜市場確認 100.00｜同向 3/3
4. **AI 伺服器與資料中心**｜中性｜熱度 16｜市場確認 N/A｜同向 0/0
5. **散熱與液冷供應鏈**｜正向｜熱度 1｜市場確認 0.00｜同向 0/2

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：0.22（樣本 15）
- 5日相關係數：-0.25（樣本 14）
- 同向比例：9/15

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 綜合市場情緒 | 87.88 | 1/1 | 0 | +5.96% | +7.44% |
| 半導體與晶片供應鏈 | 80.00 | 5/7 | 2 | +12.31% | -9.26% |
| 記憶體與 HBM 供應鏈 | 100.00 | 3/3 | 0 | +20.37% | -8.58% |
| AI 伺服器與資料中心 | N/A | 0/0 | 0 | N/A | N/A |
| 散熱與液冷供應鏈 | 0.00 | 0/2 | 1 | -12.52% | -10.06% |
| 關稅與供應鏈轉移 | 0.00 | 0/1 | 1 | -25.92% | -31.33% |
| 新興題材：完整台廠供應鏈 | 0.00 | 0/1 | 1 | -25.92% | -31.33% |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價大致正相關；維持目前方法，優先擴充樣本與資料源。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-12-01 | 0.03 | 0.45 | +66.67% | 12 |
| 2026-12-03 | 0.22 | -0.25 | +60.00% | 15 |

## 歷史回測摘要

- 回測日期：2026-12-03
- 近5日 3日相關：-0.13
- 近5日 5日相關：-0.28
- 同向比例：+41.67%
- 權重狀態：已調整

- 方向準確度：+41.67%
- 信心排序準確度：-0.13
- 診斷：方向與信心皆需修正

調整原因：近 5 日方向與信心排序皆偏弱，降低方向詞與供應鏈推估權重，並加重背離扣分。；關鍵詞×公司後續樣本有效 0 筆，未達 30 筆，不調整樣本權重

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

摘要：綜合市場情緒 相關新聞集中在：國泰證推動態首頁 深化AI應用 - 經濟日報；黃仁勳國會聽證 美股漲跌不一 台股期夜盤以盤待變 - 經濟日報；凱基證打造北捷「財運加持車廂」 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | +0.42 | +5.96% | +7.44% | 2,310.00 | 2,480.00 | -6.85% | 同向 | 98.27 | 23.21 | 586.89B TWD / 59.71% | 2026-11-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。

### 主要來源

- [國泰證推動態首頁 深化AI應用 - 經濟日報](https://news.google.com/rss/articles/CBMidEFVX3lxTE9kaHUxR1hKcFA0dm5zYWozMEh6ZjNHZW9IYnZWNjZXMlRleEh2QTc0cDdfOURlUXY4QUR5ZHZCMnRXVndSTXZJOFVmUW9EUDFmLUdYWmM5Nk1lMGhRTzhVa05MeUhXRWpacVBKZm8wTkwwLWp60gFfQVVfeXFMUFJsVWR3LVNNZ1p5MW9ad2pQUmV4MmxlbkVuRXZQN3lNc3ZmN0VsMEg3ZWMyWTNpdlZoSVItU1dpNlJpRW5MVzlDSzczcjlscWhTNm8zWjlXSk5FOHZ0V0E?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 02 Dec 2026 16:52:40 GMT
- [黃仁勳國會聽證 美股漲跌不一 台股期夜盤以盤待變 - 經濟日報](https://news.google.com/rss/articles/CBMiW0FVX3lxTE8tdHdWRGRoalNtTkRDNDF5NUhESldNN2hVRUVKNkQzTk10Yi01cndfVnFNNV9MTWU3dGxzajEtT1hyekxIX3lJejFJY2VnNHZMMjlQbDM4V28tZUXSAWBBVV95cUxNQU9XSDQ5Rzd2bS1oQk1WMTFkTXZVSVNEYWZYM3g4eXVNZExseEtIaWkyY3QydW8yWmVaalJHcHJBZGZmWnlGQVNrblZ4OVpCTnktTmdCbGR1bXVScUxGbEU?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 02 Dec 2026 13:04:46 GMT
- [凱基證打造北捷「財運加持車廂」 - 經濟日報](https://news.google.com/rss/articles/CBMidEFVX3lxTE5VOGxNcVVncFROYW91WDZFdFB4dlVfZUZIX1c5UjhpczVZYlBSRGJnNkg2NHpFa0RSVkZVQW50YzZxU1dzSXFyVW4yb2dybjhHWkFpb2dIWnQxR1JkbkhpSjQ0cjEySEh1WFhWajhqNzJmdVY40gFfQVVfeXFMTkx6Ukd5X3RmaGxQTzlCRG1VZkFhXzdoMlYxLUlzT3J0NnNjZzBSSlRKWGlWVGFPcG10UFF0YnFzQVROLV9tN3dCdnY3bXZ3WWFOV0xMTzZvQ1lqcFFDUDQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 02 Dec 2026 16:41:39 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：Intel Sinks 5% as Chip Stocks Retreat on Nvidia’s China Probe Headlines - Yahoo Finance；Intel’s Custom Chip Run Rate Tops $5B Under CEO Lip-Bu Tan — Now It’s Coming For Arm’s Server Chip Designs - TradingView；NVIDIA Falls 3% as DOJ Subpoenas It in China Chip-Smuggling Probes; Intel Slips 3% Despite Topping a $5B Custom Chip Run Rate, AMD Dips - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | -0.57 | -32.78% | +31.92% | 60.17 | 114.68 | -47.53% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 新聞直接提及 | -0.57 | -25.87% | -31.29% | 151.69 | 228.38 | -33.58% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | 0.00 | +5.96% | +7.44% | 2,310.00 | 2,480.00 | -6.85% | 不適用 | 98.27 | 23.21 | 586.89B TWD / 59.71% | 2026-11-01 |
| AMD 超微 | 新聞直接提及 | -0.50 | -2.49% | N/A | 459.01 | 516.10 | -11.06% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2303 聯電 | 產業/供應鏈推估 | -0.03 | +6.17% | +6.29% | 92.90 | 164.50 | -43.53% | 背離 | 6.80 | 14.00 | 25.20B TWD / 18.33% | 2026-11-01 |
| MU 美光 | 產業/供應鏈推估 | -0.04 | -23.74% | +77.31% | 731.16 | 971.00 | -24.70% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | -0.04 | -11.49% | -20.27% | 88.21 | 291.88 | -69.78% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | -0.02 | +4.00% | -8.43% | 339.12 | 446.77 | -24.09% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 3 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：新聞直接提及「NVIDIA」，共 2 篇新聞命中。 同時符合主題標籤：semiconductor, chip。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip, foundry。 方向判斷命中詞：falls, 擴大。

### 主要來源

- [Intel Sinks 5% as Chip Stocks Retreat on Nvidia’s China Probe Headlines - Yahoo Finance](https://news.google.com/rss/articles/CBMilAFBVV95cUxPeUw5NlpfT0dLOVpvZ3hUeE5JMjdELVQxb2FLREllTXJCWDFYVTdoWFNPcUNJbnR1d1g5QUU3T0ZjOVI4Z2xMV0J6ZFN2d0o2dW1jMjl5c2RTNF8tVlgwN0tfaDZWbmRpTlNSQzhJZ2ZodEh5bGNlRHltSEtqcUZJb1RYakxVX3U0dlhHU2JOVjlUakRx?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 02 Dec 2026 15:48:58 GMT
- [Intel’s Custom Chip Run Rate Tops $5B Under CEO Lip-Bu Tan — Now It’s Coming For Arm’s Server Chip Designs - TradingView](https://news.google.com/rss/articles/CBMi9wFBVV95cUxNV3pKMFpKdzlkV2s2ZnpWWTRmN3dfR1lUZVBjOHdmcXBxT2ZzWXJnQmM4STh3QW0zelVtVURyZzNUZTFQeTk3UUl5VmRLNlk2bF85Zkg0Q3RiWnlTOEJGUE56RG9ZU3lBamlLUnRfMGlRYlc3UW50MWxYRE00N0FUdUJVSzg5bVFOX1Q2RjFDWS15aHlla2VMRE9Od1lEdEhxelNIZ2lwSEJudXRlSFhJWmtsTGtJa1BpcWdwZ0FHMmt2blZ1NVVsY3EtX0ZhUFliLVVueXVsS3dsSjM3VDNhb0VyQS1FT3BRU3lJRnV3cUJrdXlRc3BJ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 02 Dec 2026 05:12:00 GMT
- [NVIDIA Falls 3% as DOJ Subpoenas It in China Chip-Smuggling Probes; Intel Slips 3% Despite Topping a $5B Custom Chip Run Rate, AMD Dips - 24/7 Wall St.](https://news.google.com/rss/articles/CBMihAJBVV95cUxOX0RxUmNFUFlpVjVpZ1NGbUdCQUNSTjZtSm9aUzE5dlFxTlRMS3JkWnJaV0kwLVdHNzVXX1VjWVMwNzZuaVFGbUsxZnRieGhDcW9sN1pOVzU3VlYtNUIyQnRjb1BxTWVtTXlyUFBXN05oWVNmS2FQaUdodzg3UVFjTEN6UjRFXzVqSkxfTVNUVS0wQkVmSG9scGxCTTJiZGh3aUNPTTRKNzdETTJUcXRKdW5aRUktMk1ZdHlhVDdxSUJPVmxiQ0JVUXQ4WUctbEp5Znc5UDhEbTNlNU1Yd09kdGhWTE1aWTRRbEV6ZEhYZzlJZFVma3Bza0ZFUThJam5oTG5nLQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 02 Dec 2026 14:58:00 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：SanDisk Falls 5%, Micron Dips 2% as DOJ's NVIDIA Subpoena in China Smuggling Probes Hits AI Chip Stocks; Seagate Slides 3% - 24/7 Wall St.；Micron, Sandisk, or SK Hynix? One Memory Stock Stands Out Under 4 Times Earnings - The Motley Fool；Sandisk vs. Micron: Which Artificial Intelligence (AI) Memory Stock Would I Buy for 2027? - The Globe and Mail

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | -0.57 | -23.74% | +77.31% | 731.16 | 971.00 | -24.70% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | -0.57 | -11.49% | -20.27% | 88.21 | 291.88 | -69.78% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 新聞直接提及 | -0.43 | -25.87% | -31.29% | 151.69 | 228.38 | -33.58% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron」，共 3 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk」，共 3 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：HBM。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [SanDisk Falls 5%, Micron Dips 2% as DOJ's NVIDIA Subpoena in China Smuggling Probes Hits AI Chip Stocks; Seagate Slides 3% - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi8gFBVV95cUxNdzFqTlJNU0IySnlGWkE1RXUzX2hCZnZfX2xSU25PWGwxM252aDNpTkRrNFg2M2xDb1ZiVG1lbHlPOUF4VHlwNmgycG1aU1MzMWFmWm9DR1RZaTQ3UmRTbmdTY1VFOVc4dXd6amxXNmZGeE5iUlRXQUt4Ykc3M3FRUkV0SkhpRmlmZjJXSUE0NVVBaW0xUGJENl9CM0hYWFRZQ2FDNE9LekpwQUJzSmlRMndmcTZCS0loYmRpTTREZV9KbHJFX0l0MkFuSk91MTJUREVaNG5fTlRSeUllSmJSN0ZseW1BNFRfcU44Z1NyZ3dYUQ?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 02 Dec 2026 14:11:00 GMT
- [Micron, Sandisk, or SK Hynix? One Memory Stock Stands Out Under 4 Times Earnings - The Motley Fool](https://news.google.com/rss/articles/CBMivAFBVV95cUxQOUp6RVhPMzJRaDR1cUtpZE84OWRFWlQ2cGVEUmlpazJmcURrbjJvWS1QaHI0eF8tYlFCYU5xWURnSm9XV1dISTUxN3hSbF9GM2NZbnpSV0pKUlpJNE5tYVFNb1hfRjVaQlpiaE9zZm9ZSnJqQWVLajhzTXIxYWpFVFA0MVNmbWNvck12MEpJYndFR2g5RGNrUVZwdFN4MHFSYUxTU0tBNGVxUzI1TzhpWFJGSHVCbndYWEFNeg?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 01 Dec 2026 13:37:02 GMT
- [Sandisk vs. Micron: Which Artificial Intelligence (AI) Memory Stock Would I Buy for 2027? - The Globe and Mail](https://news.google.com/rss/articles/CBMi-wFBVV95cUxQNnN0SVk1VW05OXFIbnFaTkpiS3JLelVJWjZQdE5ZUmVlcm5kejA3cGJJb0V0dFNpdkdYUGczRnl6WUd6VlZnTVBGXzlIQzFNZGdjcEpBOXk4dGItZW9wbDdudTVzelRWbXVLSHVZa0dDazFjQVZObkFfNTJvSE9ranhBQ29CYjQ2NXRSc2lVOGIxYlVwU0Y1YXR0UDNPVndEWC1YbEg4QlNVYTZUeElfei1VSUJvS0pRc3pzOWhzSHY4OFFPSXExNi1WNkRWdFo2Mkl3VG1pS01iYmtiR1Z6QzZ2aE54bW5KUlRRUHB3S1NVVEJjblZLb0x4aw?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 01 Dec 2026 17:28:57 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：Intel’s Custom Chip Run Rate Tops $5B Under CEO Lip-Bu Tan — Now It’s Coming For Arm’s Server Chip Designs - TradingView；AI 驅動自動化攻擊，資安產業投資趨勢為何？ - TechNews 科技新報；當 Apple Intelligence 遇上輔助使用，AI 如何協助身心障礙父母育兒？ - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -25.86% | -31.28% | 151.71 | 228.38 | -33.57% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -32.74% | +31.99% | 60.20 | 114.68 | -47.51% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AAPL 蘋果 | 新聞直接提及 | 0.00 | +10.77% | +32.85% | 350.97 | 354.00 | -0.86% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | -2.41% | N/A | 459.37 | 516.10 | -10.99% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | +5.96% | +7.44% | 2,310.00 | 2,480.00 | -6.85% | 不適用 | 98.27 | 23.21 | 586.89B TWD / 59.71% | 2026-11-01 |
| MSFT 微軟 | 產業/供應鏈推估 | 0.00 | -6.95% | +20.19% | 472.04 | 507.29 | -6.95% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | +4.00% | -8.43% | 339.13 | 446.77 | -24.09% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | 0.00 | +9.73% | +15.57% | 564.00 | 703.00 | -19.77% | 不適用 | 17.55 | 32.78 | 88.62B TWD / 47.13% | 2026-11-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AAPL：新聞直接提及「Apple」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel’s Custom Chip Run Rate Tops $5B Under CEO Lip-Bu Tan — Now It’s Coming For Arm’s Server Chip Designs - TradingView](https://news.google.com/rss/articles/CBMi9wFBVV95cUxNV3pKMFpKdzlkV2s2ZnpWWTRmN3dfR1lUZVBjOHdmcXBxT2ZzWXJnQmM4STh3QW0zelVtVURyZzNUZTFQeTk3UUl5VmRLNlk2bF85Zkg0Q3RiWnlTOEJGUE56RG9ZU3lBamlLUnRfMGlRYlc3UW50MWxYRE00N0FUdUJVSzg5bVFOX1Q2RjFDWS15aHlla2VMRE9Od1lEdEhxelNIZ2lwSEJudXRlSFhJWmtsTGtJa1BpcWdwZ0FHMmt2blZ1NVVsY3EtX0ZhUFliLVVueXVsS3dsSjM3VDNhb0VyQS1FT3BRU3lJRnV3cUJrdXlRc3BJ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 02 Dec 2026 05:12:00 GMT
- [AI 驅動自動化攻擊，資安產業投資趨勢為何？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMioAFBVV95cUxNM2hjQUxWTWREbHF6WDl4eFpISWF5dGM5TjJ4d0xQb2tzYnRqS1JQTk9aa1pfcUloZ3BEQThlQ2w1YWdWM1RZaERfUlczNWxvZDBieFJQQWNQUHJpY1dzdTJzWVBaM1c4ZTdFcG44OU5NVTZUcHpKdzQ3eDJJMmNjOGNWTnR4TzVWbEp4Z2VaWmpVSU1hOUZfYkhvRE9GQzNx?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 02 Dec 2026 12:26:47 GMT
- [當 Apple Intelligence 遇上輔助使用，AI 如何協助身心障礙父母育兒？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9EaHBPcU1qMm5CMkUzYS13eGdIcXJuNVhtNHpsZzNPM1hJTGtkTFlkWjhYNDJWd3lrRlJ0T1ZSQll3bDlNSzJBNnBtQzYta2ZneVVXZTFMVk5JcFU?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 02 Dec 2026 14:03:58 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：輝達放量在即！「這散熱大廠」吃同業良率低紅利　目標價上看4500元 - 三立新聞

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | +0.32 | +0.89% | +11.20% | 2,830.00 | 3,435.00 | -17.61% | 未明確 | 90.78 | 32.06 | 22.10B TWD / 34.35% | 2026-11-01 |
| NVDA 輝達 | 新聞直接提及 | +0.21 | -25.92% | -31.33% | 151.60 | 228.38 | -33.62% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- 3017：新聞直接提及「散熱」，共 1 篇新聞命中。 同時符合主題標籤：thermal。 方向判斷命中詞：放量。
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。 方向判斷命中詞：放量。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [輝達放量在即！「這散熱大廠」吃同業良率低紅利　目標價上看4500元 - 三立新聞](https://news.google.com/rss/articles/CBMiSEFVX3lxTE1yLUFrektueHlLMFFPM3ZJc0VneThIY0dZYUVFZlZWWl9PTW10V0dRWjRQNWI4OW5iclRfbnY4Ym5WMFZMdklpStIBTEFVX3lxTE5SS0ZTdXJXQ3cwUU5GRV9ZaUpBVW1MMGJ6aXFTSXNQdU0tZEdKeHhnVGpTVnhiZ1NJcm14MDdKd3RtZm1IcDlxMUt4eTI?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 02 Dec 2026 09:49:19 GMT

## 關稅與供應鏈轉移

摘要：關稅與供應鏈轉移 相關新聞集中在：整理包／黃仁勳概念股笑了！輝達季度財報超預期 完整台廠供應鏈名單、潛在受惠股一次看 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.21 | -25.92% | -31.33% | 151.60 | 228.38 | -33.62% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AAPL 蘋果 | 產業/供應鏈推估 | 0.00 | +10.77% | +32.85% | 350.97 | 354.00 | -0.86% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2317 鴻海 | 產業/供應鏈推估 | 0.00 | +2.28% | +8.47% | 224.00 | 289.00 | -22.49% | 不適用 | 16.57 | 13.70 | 1305.32B TWD / 45.73% | 2026-11-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。 方向判斷命中詞：受惠。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AAPL：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 tariff, supply chain；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2317：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 supply chain, tariff；其中 0 篇新聞出現相關標籤。

### 主要來源

- [整理包／黃仁勳概念股笑了！輝達季度財報超預期 完整台廠供應鏈名單、潛在受惠股一次看 - 經濟日報](https://news.google.com/rss/articles/CBMiXEFVX3lxTFBQUlViSHpPeDVlY29yaHFNNE5NcVlUQnE3ZThTcXRGNHgxYTVPOVVTRDlaTDV6Zml5WEwxVHNSeGFDcnVHUHhRSW15SzNpU0dYVDU3dThWNEVCbkZI?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 01 Dec 2026 08:00:00 GMT

## 新興題材：完整台廠供應鏈

摘要：新興題材：完整台廠供應鏈 相關新聞集中在：整理包／黃仁勳概念股笑了！輝達季度財報超預期 完整台廠供應鏈名單、潛在受惠股一次看 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.21 | -25.92% | -31.33% | 151.60 | 228.38 | -33.62% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。 方向判斷命中詞：受惠。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [整理包／黃仁勳概念股笑了！輝達季度財報超預期 完整台廠供應鏈名單、潛在受惠股一次看 - 經濟日報](https://news.google.com/rss/articles/CBMiXEFVX3lxTFBQUlViSHpPeDVlY29yaHFNNE5NcVlUQnE3ZThTcXRGNHgxYTVPOVVTRDlaTDV6Zml5WEwxVHNSeGFDcnVHUHhRSW15SzNpU0dYVDU3dThWNEVCbkZI?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 01 Dec 2026 08:00:00 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：《台股盤後》台積獨木難撐、收跌288點，日K翻黑-新聞內容-基金 - MoneyDJ；富邦：台股明年上看55000點選股聚焦六大方向- 新聞 - MoneyDJ；富蘭克林華美：AI風波告段落台股後市回歸AI基本面- 新聞 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [《台股盤後》台積獨木難撐、收跌288點，日K翻黑-新聞內容-基金 - MoneyDJ](https://news.google.com/rss/articles/CBMikAFBVV95cUxOYWN6NXMtOEstRDBJRV9EOXhiVERUMW1sTzkyYlFoV2Nhb0pIX3ptOExlVlp6bWxrY2Nuekd3akhCS1Zxc0ZHV3M3UXdOMDFWcklpU0NoMTZ6LWphT0lBeVVUVG9xbWtLdnVJR0l1dlZtX3lTVDhPWGV4RXhGRHBzMUtXVVZoMi15Q0VpdWdiblI?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 02 Dec 2026 07:51:00 GMT
- [富邦：台股明年上看55000點選股聚焦六大方向- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxOQnZzY0ptWUNNVE9Dc0ZWdXpJWUdwZVpCeWR3dWpTZ09QZWZFVE4wc3JvTk5wcUhWUXN5Zy16dkg5OWRHMDRUZGlxanRIcUJKTV9XczRoYzQtRS1QLUhoV2szWW9IdUREaUxQbWZUb2NHRUZRN1ozcmt6cUhWX1FUdGlydnIwX3ZUWDBOb0ZpUTVLUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 02 Dec 2026 04:32:00 GMT
- [富蘭克林華美：AI風波告段落台股後市回歸AI基本面- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxOY2swUHUwX0JQbGdhZHRDNHctRVZaeUJhY0lCUDFXYWZnSUpnRVFhYmhyMHM3V3ZVT01MdzdBQUZybjdnTXNEOXhpTWNQbDZNbFpkWlhMYjRnM0tHTTNpZnFCODBfZGJfaXJQYnVjUVZ3SGRwcDFFZ2c4d3dpbFJMbmllWTBBaHA4VlVWb3h4YjlSQQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 02 Dec 2026 02:54:00 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
