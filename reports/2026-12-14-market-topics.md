# 每日股市熱門話題分析 - 2026-12-14

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **記憶體與 HBM 供應鏈**｜中性｜熱度 4｜市場確認 100.00｜同向 2/2
2. **AI 伺服器與資料中心**｜中性｜熱度 15｜市場確認 N/A｜同向 0/0
3. **綜合市場情緒**｜正向｜熱度 47｜市場確認 0.00｜同向 0/1
4. **半導體與晶片供應鏈**｜負向｜熱度 3｜市場確認 91.25｜同向 7/8
5. **新興題材：TradingKey**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：0.61（樣本 12）
- 5日相關係數：0.23（樣本 9）
- 同向比例：9/12

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 記憶體與 HBM 供應鏈 | 100.00 | 2/2 | 0 | +12.78% | +16.46% |
| AI 伺服器與資料中心 | N/A | 0/0 | 0 | N/A | N/A |
| 綜合市場情緒 | 0.00 | 0/1 | 1 | -3.30% | -4.21% |
| 半導體與晶片供應鏈 | 91.25 | 7/8 | 1 | +14.15% | +8.94% |
| 新興題材：TradingKey | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：FourWeekMBA | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：MoneyDJ | 0.00 | 0/1 | 1 | -3.30% | -4.21% |
| 新興題材：B266 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價大致正相關；維持目前方法，優先擴充樣本與資料源。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
| 2026-11-30 | N/A | N/A | +100.00% | 1 |
| 2026-12-01 | 0.03 | 0.45 | +66.67% | 12 |
| 2026-12-03 | 0.22 | -0.25 | +60.00% | 15 |
| 2026-12-04 | -0.12 | 0.30 | +50.00% | 10 |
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

## 歷史回測摘要

- 回測日期：2026-12-14
- 近5日 3日相關：0.52
- 近5日 5日相關：-0.05
- 同向比例：+76.92%
- 權重狀態：已調整

- 方向準確度：+76.92%
- 信心排序準確度：0.52
- 診斷：正相關

調整原因：近 5 日信心分數與後續報酬呈正相關，提高市場確認、歷史題材與直接提及權重。；關鍵詞×公司後續樣本有效 0 筆，未達 30 筆，不調整樣本權重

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

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：Wall Street Bets AI Extends Memory Upcycle, Micron, SanDisk and SK Hynix May Still Have Over 40% Upside - TradingKey；Sell Sandisk As AI 'Shovel And Picks' Trade Is Over (NASDAQ:SNDK) - Seeking Alpha；A Korean Memory Maker Will “Reduce NAND Equipment Orders”, per FundaAI. Less Supply Helps Sandisk. The Reason Doesn’t - Yahoo Finance

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| SNDK SanDisk | 新聞直接提及 | -0.60 | -4.48% | -16.46% | 85.59 | 291.88 | -70.68% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 新聞直接提及 | -0.60 | -21.07% | N/A | 756.75 | 971.00 | -22.06% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -37.68% | -42.24% | 127.53 | 228.38 | -44.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- SNDK：新聞直接提及「SanDisk、SNDK」，共 3 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：reduce。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- MU：新聞直接提及「Micron、NAND」，共 2 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：reduce。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 HBM；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Wall Street Bets AI Extends Memory Upcycle, Micron, SanDisk and SK Hynix May Still Have Over 40% Upside - TradingKey](https://news.google.com/rss/articles/CBMi2AFBVV95cUxOclRfT2lubkE2Sk1zdlNkbkRkZVpSU0JUc2FoenpHQlVmVlR2VS12QU1CVWZaTGRCckI4ZDJOQnNhQkFNQ3pFOGhwOW5OT2lGY2tSa0ZVX1BWX2NuMFBNRTJtMDJVOF9IdU1VOTh6QzJJSzVadW85akdsSW9iVWo0NHNkNkxVTExjN2djRFRaRFRCRTlkY1lLUzF5czZMOHlsQWx1ZjNMMF9Ob3hNTzZBSW5sTkRMczU1YXE5Y19mSzFWc3N4bFl2dzRiTTM3ZVJIVEFkVHU1ejU?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 14 Dec 2026 06:26:30 GMT
- [Sell Sandisk As AI 'Shovel And Picks' Trade Is Over (NASDAQ:SNDK) - Seeking Alpha](https://news.google.com/rss/articles/CBMilAFBVV95cUxQaEVGQi1ZSXhtMjdXWW5HTG9WZFNHMmsyZ1BxbDVMTXh3RXlmMGRHTWxSOE16MUFsRnVFdGhUdGc4cW5nVjFtdm4xRG1USTlHM1FNWVdJdzVTREFSWWY4NlMyRkRaOVJqbXVma3pHQ1ZTaFZYUGVVbUxYTnUyREllSzN6OUJ6LVpLb1JQSlJuRE1OcDBz?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 13 Dec 2026 10:03:13 GMT
- [A Korean Memory Maker Will “Reduce NAND Equipment Orders”, per FundaAI. Less Supply Helps Sandisk. The Reason Doesn’t - Yahoo Finance](https://news.google.com/rss/articles/CBMinAFBVV95cUxNbFNDSkJ5cGVfcDJCanVWRC1GdXlndm1JUnYxd2xjeUhxMTRTRzhZNlNJNDJTUTYzWUdfNWlqelJ5dTBFWlJ4WnRaMHlEWGRpVlZMVm9BWWFDeWpOMGw0OTQyTnZ6cUxFN1E3QjkyUzVDWFhCSzlUSHN3YUp2U1BsZ2VwREtmaGZUV21jUkFTZk55djN1RmJhT3psX2M?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 13 Dec 2026 20:21:26 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：INTC Stock Slides Overnight: Intel Sees Nvidia Taking AI Server CPU Share — But Bets AI Agents Could Double Its Opportunity - Stocktwits；AI 支出飆、網路泡沫重演？美銀存疑：差異在獲利 - TechNews 科技新報；AI 股跌勢慘烈 價值股領先幅度創 26 年之最 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -37.68% | -42.24% | 127.53 | 228.38 | -44.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -38.95% | +19.82% | 54.65 | 114.68 | -52.35% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | -10.72% | N/A | 420.28 | 516.10 | -18.57% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | -3.30% | -4.21% | 2,050.00 | 2,480.00 | -17.34% | 不適用 | 98.27 | 20.46 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | 0.00 | -13.28% | +12.01% | 439.91 | 507.29 | -13.28% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | +7.58% | -5.28% | 350.80 | 446.77 | -21.48% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | 0.00 | -4.36% | -7.01% | 504.00 | 703.00 | -28.31% | 不適用 | 17.55 | 28.13 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | 0.00 | -4.30% | -7.38% | 3,450.00 | 4,920.00 | -29.88% | 不適用 | 62.35 | 56.06 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, GPU, datacenter, AI server；其中 6 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [INTC Stock Slides Overnight: Intel Sees Nvidia Taking AI Server CPU Share — But Bets AI Agents Could Double Its Opportunity - Stocktwits](https://news.google.com/rss/articles/CBMi0gFBVV95cUxNTHp1ZWRQZ2p5ejlub2VBMUNuS3JBYWM1YnVRMGxwYnJpektsMndwVFZyemxsM21MUi14UjV2dFBQZnIzOVBrSUlRcFlUemRqaU9EcllSYjk5ekhuQmdVbjhrck9WNmlVOWFLNzljU0Via2JqLWJfQWRBNWp1OUFYWUJVOUV1eFFvSWVDODdXQ2E0cUZjU0pyM1l4WmxFZjVtSkN4WHplcS12Zk1NQzRJbGIzUGdzNGRPYWRWRXhDelRsTWh1WVIxUTF1elFaNDFNVnc?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 13 Dec 2026 12:39:51 GMT
- [AI 支出飆、網路泡沫重演？美銀存疑：差異在獲利 - TechNews 科技新報](https://news.google.com/rss/articles/CBMijAFBVV95cUxOTlZfM2pnNVctX3FuUzdCbjVQOUlqYThkYThHVGlDcTh6ZlRXejctM0xsZ2FId2xleDN3UVNoSC01S3g5SkMtQmJLN2M2R015bjRfczhPWWZWSHBxeUxNZWI4TjdyX2h1bXZoY1FXd2R4Zzl6RGVObm82akxtdE1xeHY3RVJSdFhtUnA5aA?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 14 Dec 2026 06:15:18 GMT
- [AI 股跌勢慘烈 價值股領先幅度創 26 年之最 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiiAFBVV95cUxNV1NCRW9KQXktLUVvemNsWTFwb0lDdEExOE9Gc0Y3TkktNGJHLURzUU9yQ01CazJTMzRHbDBZb1lRN3RpUWNQNFpMTXFFRU9IRnA4ZDZpOGJoUHBPNkgzdEJwaXJQelpDSFh3QU9aX1BnejVyUnI5angwQ1FrUWZoUEhtVGpxeUxz?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 14 Dec 2026 05:53:05 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：台股這位階必買了？現階段連分析師都喊「少看、少做」先看5要素 - 經濟日報；台股國家隊衝年終作帳行情 力拚封關指數重返 40K - 經濟日報；台積電領軍喊衝！台股開高一度強彈近千點 金控、PCB 壓抑漲勢 | 市場焦點 | 證券 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | +0.23 | -3.30% | -4.21% | 2,050.00 | 2,480.00 | -17.34% | 背離 | 98.27 | 20.46 | 561.91B TWD / 63.53% | 2026-12-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。

### 主要來源

- [台股這位階必買了？現階段連分析師都喊「少看、少做」先看5要素 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE03WGdlUy16LTJsLUxfZTlFSURsX3I0M3VTeE9ZUE9PUU5TOEtfeHVVU09oblcyWDhQQlNoMFVDNElWWWRXUm5TM3d6WnBfYjVnWkdqLTFzRXVDZ9IBX0FVX3lxTE5sOEdMbzdnVTU5MDZPeVAyOXZHM1FUOGh1bHUwLTFXQ1NhYU9sb3owMUpVc180U2VjTUF5TmVxbnROX3hKUEdza3RfYWdnRVRvR1puS1gyN1FpTUtIdWJJ?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 14 Dec 2026 04:11:39 GMT
- [台股國家隊衝年終作帳行情 力拚封關指數重返 40K - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE00XzZBc2xCOUZta0FnT0dGbFc1V1BlT0NuN0xHR3JwdUJJQ2ltYUowZU5MMWNtME1RZ1owMERmQmxXSzRQeHowUUd4WWVaM1dxOERqWGFHZFQzUdIBX0FVX3lxTE1ac2ZhMkVick1CekkxQ3Z3RXdOWDU0VlJYNENqcDFVSk1uTHltWXZBc2YybnVGSXV6U3lPU05KVFI4NFhFd3hiaWJ1RGpYTmkwT0t2cnhYcDR5TVJnNjQ4?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 13 Dec 2026 17:25:49 GMT
- [台積電領軍喊衝！台股開高一度強彈近千點 金控、PCB 壓抑漲勢 | 市場焦點 | 證券 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1ZaVRsQnpkVGdBVVBILUdXcHFvRUE4eWFKTkdXUk5jcHItRVN2czFwclQ3MnNtWFE4RUtQeWNZRlhtM0NnZkozcUc4elZfWVhudkRLOEo1dGxyUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 13 Dec 2026 09:00:00 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：INTC Stock Slides Overnight: Intel Sees Nvidia Taking AI Server CPU Share — But Bets AI Agents Could Double Its Opportunity - Stocktwits；AI和半導體股漲勢帶動日股收高日經漲逾千點| 證券 - 中央社 CNA；Nvidia should do the chip sector a favor and cut its guidance, analyst says as peers slash earnings estimates - CNBC

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | -0.57 | -37.68% | -42.24% | 127.53 | 228.38 | -44.16% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | -0.55 | -38.95% | +19.82% | 54.65 | 114.68 | -52.35% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | -0.04 | -3.30% | -4.21% | 2,050.00 | 2,480.00 | -17.34% | 同向 | 98.27 | 20.46 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | -0.04 | -4.62% | -5.28% | 82.50 | 164.50 | -49.85% | 同向 | 6.80 | 12.32 | 24.95B TWD / 17.50% | 2026-12-01 |
| AMD 超微 | 產業/供應鏈推估 | -0.03 | -10.72% | N/A | 420.28 | 516.10 | -18.57% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | -0.03 | -21.07% | N/A | 756.75 | 971.00 | -22.06% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | -0.03 | -4.48% | -16.46% | 85.59 | 291.88 | -70.68% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | -0.01 | +7.58% | -5.28% | 350.80 | 446.77 | -21.48% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA」，共 2 篇新聞命中。 同時符合主題標籤：semiconductor, chip。 方向判斷命中詞：cut。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。 方向判斷命中詞：cut。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, chip, foundry；其中 1 篇新聞出現相關標籤。 方向判斷命中詞：cut。

### 主要來源

- [INTC Stock Slides Overnight: Intel Sees Nvidia Taking AI Server CPU Share — But Bets AI Agents Could Double Its Opportunity - Stocktwits](https://news.google.com/rss/articles/CBMi0gFBVV95cUxNTHp1ZWRQZ2p5ejlub2VBMUNuS3JBYWM1YnVRMGxwYnJpektsMndwVFZyemxsM21MUi14UjV2dFBQZnIzOVBrSUlRcFlUemRqaU9EcllSYjk5ekhuQmdVbjhrck9WNmlVOWFLNzljU0Via2JqLWJfQWRBNWp1OUFYWUJVOUV1eFFvSWVDODdXQ2E0cUZjU0pyM1l4WmxFZjVtSkN4WHplcS12Zk1NQzRJbGIzUGdzNGRPYWRWRXhDelRsTWh1WVIxUTF1elFaNDFNVnc?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sun, 13 Dec 2026 12:39:51 GMT
- [AI和半導體股漲勢帶動日股收高日經漲逾千點| 證券 - 中央社 CNA](https://news.google.com/rss/articles/CBMiXkFVX3lxTE1ReTAxaTk1MlhKZWxKU2VVYm1SeWNzSG1FMTFNU1VPVi12QmJNbHJITWN4QndjN0lqTTNBSkpVN2JPcWhpZlYtQ2VOYkwzMU9ENmdnWWR4b0pGSTBOY2c?oc=5) - https://news.google.com/rss/search?q=site%3Acna.com.tw%20%E8%B2%A1%E7%B6%93%20OR%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 14 Dec 2026 06:48:00 GMT
- [Nvidia should do the chip sector a favor and cut its guidance, analyst says as peers slash earnings estimates - CNBC](https://news.google.com/rss/articles/CBMiqgFBVV95cUxQa2pkSnBNY2x0M09xSEZieDRMdjFrcXBOME0zNjBWelhtWm9pZG5Iclk3VlIwTFdnbF9YWUNYODNMRUx2b210VHNzNnhzNFhCWGRTcmNaUEdqTGhlSzdoN0tHY2t3MUExSUY3dnJQTkgtNThKODF4RVE3Nmg1MjBTVWI2R3ZkeFJxVXlFOVJLYmlLM1NPTUs4b21weFZFYlFTVlRhNkQ5cnRjd9IBrwFBVV95cUxPSUpwM3lYWkpvVHJDZ29WanpQS29TTjkweDR6a00xcWUzRU5OMlJ4Tm5kck5YbXVNdGE5emdZVmZxZUpUeXI2MHhGZUgwVE1MWHBlaEZJVW1uQndmaU95bHhOandMZHdXaE9KLU4wWkI1bGJoWldPWjZFRWdjcDF3aVZYZ2F4MTE0LWx2S0d2Q2pHUzNDaUNHSk5kd2xCc0I5Y1VWel8zdVJESERhRG9N?oc=5) - https://news.google.com/rss/search?q=site%3Acnbc.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 14 Dec 2026 05:46:19 GMT

## 新興題材：TradingKey

摘要：新興題材：TradingKey 相關新聞集中在：Wall Street Bets AI Extends Memory Upcycle, Micron, SanDisk and SK Hynix May Still Have Over 40% Upside - TradingKey

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -21.07% | N/A | 756.75 | 971.00 | -22.06% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | 0.00 | -4.48% | -16.46% | 85.59 | 291.88 | -70.68% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。

### 主要來源

- [Wall Street Bets AI Extends Memory Upcycle, Micron, SanDisk and SK Hynix May Still Have Over 40% Upside - TradingKey](https://news.google.com/rss/articles/CBMi2AFBVV95cUxOclRfT2lubkE2Sk1zdlNkbkRkZVpSU0JUc2FoenpHQlVmVlR2VS12QU1CVWZaTGRCckI4ZDJOQnNhQkFNQ3pFOGhwOW5OT2lGY2tSa0ZVX1BWX2NuMFBNRTJtMDJVOF9IdU1VOTh6QzJJSzVadW85akdsSW9iVWo0NHNkNkxVTExjN2djRFRaRFRCRTlkY1lLUzF5czZMOHlsQWx1ZjNMMF9Ob3hNTzZBSW5sTkRMczU1YXE5Y19mSzFWc3N4bFl2dzRiTTM3ZVJIVEFkVHU1ejU?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 14 Dec 2026 06:26:30 GMT

## 新興題材：FourWeekMBA

摘要：新興題材：FourWeekMBA 相關新聞集中在：Intel Stock (INTC): Revenue, Foundry, Government Stake and News, Tracked - FourWeekMBA

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -38.95% | +19.82% | 54.65 | 114.68 | -52.35% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel Stock (INTC): Revenue, Foundry, Government Stake and News, Tracked - FourWeekMBA](https://news.google.com/rss/articles/CBMiTEFVX3lxTE5aaTJiOUo4c0tuUGVrNnJuV0IwRlg5OW16VVlXZnBVMVZxYWNEU3VCZDhwb2w1NENfSmYtY0ZjcXVCOVN2d3ZfUFJKRU8?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 14 Dec 2026 08:06:13 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：大都會投信：企業獲利成長動能延續，台股中長期基本面有撐 - MoneyDJ；《台股瞭望台》台積電代工市占登74% 金融三業10月減碼台股等5則 - MoneyDJ；國票證券：台股有望站穩37000點大關- 新聞 - MoneyDJ

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | +0.23 | -3.30% | -4.21% | 2,050.00 | 2,480.00 | -17.34% | 背離 | 98.27 | 20.46 | 561.91B TWD / 63.53% | 2026-12-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。

### 主要來源

- [大都會投信：企業獲利成長動能延續，台股中長期基本面有撐 - MoneyDJ](https://news.google.com/rss/articles/CBMilwFBVV95cUxOd3RPYkZESHFHUS13MF96Ym9CNWZvVGdXZzhSeG1mRmgxSTg4TWtVcFRUemQtYzRVOHlNMXJLY21ZNzdwaEwzMVE5YnN0R2tUQ05jMEh5b2dINHBGUHE2MzlURGg0Vk1RbDZzREljQVVRZktzQzFUTVZIRGtGNnRQQnRYVWZkWlNxNGVnSE1vM00xcjZJTThN?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 14 Dec 2026 03:37:00 GMT
- [《台股瞭望台》台積電代工市占登74% 金融三業10月減碼台股等5則 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPNGhrRHhNelpWMzFmQTE1NG8ycmdzMzgyLVV3dlJobFBxMlhXZGg4ZnQyVFQwTWd0TlFlZXR3YUVQZldKdERxUmdKYTJQQkRPdHdoTVRnSHUwc2FxRW5vRUFLdUxXa3I4dHVjSDEwTkxkRzZ0RDJKREgyRjVSUXBXaHF3NVMwYzBRNDJRbDBsb24wUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 13 Dec 2026 23:20:00 GMT
- [國票證券：台股有望站穩37000點大關- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxQLUtISzgxUmtrcGxUTkNsQmdyekJ0N0xzcWVkZDFzUDVGQnl1RzR4bTYzT0tUQThuODJaclU2SlFydW4yWF96TmpVVGJtMW9CeXdsNTZVV2tXYnVTVE9BdG1vQ2dyZkFIVWNPQktzM2RuTG0zSHJPMUdxRVN2QUEzZ3FHemFmYTRIelFPWHdqOFE4dw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 14 Dec 2026 00:48:00 GMT

## 新興題材：B266

摘要：新興題材：B266 相關新聞集中在：個股動態報導內容-6D3E7C06-F341-489A-B266-C52324A02C98 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [個股動態報導內容-6D3E7C06-F341-489A-B266-C52324A02C98 - MoneyDJ](https://news.google.com/rss/articles/CBMilAFBVV95cUxPeHJUemwxMDQ1VVY1cHJrUFptc3dRSTB6NFlVU0FFZERIdTl4SGRVSGpLTjhiblZQYnl3TG1YOE5FYndpcEZnbDZaelg0dm5WS2M2N3pkYVZKWEQ2bFhKeElWU3lCTnotZ1N4S3VfZ1l5cVJ2cUh0TDZpZkpCOU5CV1d4VWtNeFZjcUJRU3ZiekYwNFJt?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 14 Dec 2026 02:09:43 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
