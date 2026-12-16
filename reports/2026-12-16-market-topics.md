# 每日股市熱門話題分析 - 2026-12-16

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **記憶體與 HBM 供應鏈**｜中性｜熱度 7｜市場確認 100.00｜同向 2/2
2. **AI 伺服器與資料中心**｜負向｜熱度 21｜市場確認 65.00｜同向 4/8
3. **散熱與液冷供應鏈**｜中性｜熱度 7｜市場確認 N/A｜同向 0/0
4. **新興題材：雙鴻營收**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
5. **綜合市場情緒**｜負向｜熱度 40｜市場確認 1.50｜同向 0/1

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：0.31（樣本 13）
- 5日相關係數：0.06（樣本 10）
- 同向比例：6/13

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 記憶體與 HBM 供應鏈 | 100.00 | 2/2 | 0 | +15.10% | +5.10% |
| AI 伺服器與資料中心 | 65.00 | 4/8 | 2 | +12.65% | +2.68% |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：雙鴻營收 | N/A | 0/0 | 0 | N/A | N/A |
| 綜合市場情緒 | 1.50 | 0/1 | 0 | +0.50% | -4.72% |
| 半導體與晶片供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：TradingKey | 0.00 | 0/2 | 2 | -15.10% | -5.10% |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價大致正相關；維持目前方法，優先擴充樣本與資料源。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-12-15 | -0.07 | 0.07 | +25.00% | 20 |
| 2026-12-16 | 0.31 | 0.06 | +46.15% | 13 |

## 歷史回測摘要

- 回測日期：2026-12-16
- 近5日 3日相關：-0.20
- 近5日 5日相關：0.18
- 同向比例：+43.48%
- 權重狀態：已調整

- 方向準確度：+43.48%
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

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：NVDA, AVGO, MU, AMD Jump Overnight: China Reportedly Says Trump Is Open To More Chip Exports — Nvidia Misses BofA’s Top 5 For 2027 - TradingView；Micron Guides $61.5B at 3x Forward Earnings—SanDisk Faces a China NAND Flood - 24/7 Wall St.；Why Oracle’s Earnings Could Be Good News for Micron and Sandisk Stocks — and What Wall Street Sees Next - TipRanks

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | -0.57 | -22.47% | N/A | 743.26 | 971.00 | -23.45% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | -0.57 | -7.73% | -5.10% | 86.20 | 291.88 | -70.47% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -41.74% | -46.00% | 119.22 | 228.38 | -47.80% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | 0.00 | -11.67% | N/A | 415.79 | 516.10 | -19.44% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 新聞直接提及 | 0.00 | +7.32% | -5.51% | 349.95 | 446.77 | -21.67% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「MU、Micron」，共 6 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：cut。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk」，共 4 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：cut。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：新聞直接提及「NVDA」，共 1 篇新聞命中。 同時符合主題標籤：HBM。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [NVDA, AVGO, MU, AMD Jump Overnight: China Reportedly Says Trump Is Open To More Chip Exports — Nvidia Misses BofA’s Top 5 For 2027 - TradingView](https://news.google.com/rss/articles/CBMikwJBVV95cUxPTEJjeHhBMjlGMEhPa2c3cTB5OEZ6WllMSFFzc2ZoMWpYNzlvNGU4SVlaYjJLYk1XTTl2QnBGV25aTExWOGF3eXowdF9wRmk2djd5clRyQUhxZVhVd3RiT196dFlYbTV1N3gtSTlyUUF6ZFJQNWNLcm9zV254eTEwRXV0UzBSWXpFU1h0WFVudGE4X2RBWHZlZ1BJWmF2dWpDQXdDVDFjZ0FkdFJCWHpweV9ybTEwMnExWWE1YzloTFU5RUQwVGtHdzhuYTdkZGk3d0VpSjFTVU1McVcyUVhoVTZRb1JUVVhfWDJsMHM0TnNKY3U1THZCWDFnZ20wWXdVOVJoRDRja2I5MXJrYnA3WXpyaw?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 16 Dec 2026 07:44:00 GMT
- [Micron Guides $61.5B at 3x Forward Earnings—SanDisk Faces a China NAND Flood - 24/7 Wall St.](https://news.google.com/rss/articles/CBMiuwFBVV95cUxQb01mSzNxNWtqRktkTkxmanR2SExUdE53QjFqUDVTZm1RNmlNR2cwLWhveGFYc0M3UEQwTy1PMFBfcmU1aUJKRk5oMmZWSVAxSzliRDUxUGtIT2tUOHNfOTFyNzJ2cEs0YWJMaE1KM21DVUVXUDVlX3RfSU5kdEpQS092MHgyMnEtTDJfX01HY0NCbmRrTnd4U1NTV0NVUDhHdlN0LXoxQUtwdzVBNXdoOXhMSS05SFdFZGZV?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 14 Dec 2026 13:45:00 GMT
- [Why Oracle’s Earnings Could Be Good News for Micron and Sandisk Stocks — and What Wall Street Sees Next - TipRanks](https://news.google.com/rss/articles/CBMi1AFBVV95cUxPbXU3cUJhTUJraFh0WWp1YUFLRGV6eGVmN0doY09jV3Nwc3FVZHA2WjUzdHBhRUhsNWNzQ0c0bHN0ZjJLclZLVmNUeVRDMWY4WURhekhMNUhhTEhQWlBWVlV3dDk2YnhTN0JtNG45bjU1OUdiZmZPSGhyOVlTMlhBalVLMW1HdWw1dFlSdk1hVWh5U3FfeThxdnN2ODF2RHIzaEk3RDFXbXRteHk1d0VfWldZaTlxMnRSRjNpYWpXVUhOOXJmRHR0Zl9aNFY0SFM5RTh4VQ?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 15 Dec 2026 04:05:08 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：台股收盤／漲764點收36,866點漲幅2.11% 台積電漲1.00% | AI 人機協作 | 證券 - 經濟日報；Apple vs. Intel: As AI Stocks Face Growing Scrutiny, Which Tech Giant Offers Better Value for 2027? - The Motley Fool；Arm Soars 6% as Oracle Beats and Says Its AI Build-Out Is “Fully Funded” - TIKR.com

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | -0.57 | -41.74% | -46.00% | 119.22 | 228.38 | -47.80% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | -0.55 | -42.67% | +12.52% | 51.32 | 114.68 | -55.25% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | -0.40 | +0.50% | -4.72% | 2,020.00 | 2,480.00 | -18.55% | 未明確 | 98.27 | 20.36 | 561.91B TWD / 63.53% | 2026-12-01 |
| AAPL 蘋果 | 新聞直接提及 | -0.21 | +3.42% | +24.04% | 327.68 | 354.00 | -7.44% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | -0.06 | -11.67% | N/A | 415.79 | 516.10 | -19.44% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MSFT 微軟 | 產業/供應鏈推估 | -0.04 | -16.76% | +7.52% | 422.28 | 507.29 | -16.76% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | -0.02 | +7.32% | -5.51% | 349.95 | 446.77 | -21.67% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | -0.03 | +0.41% | -6.64% | 492.00 | 703.00 | -30.01% | 未明確 | 17.55 | 27.70 | 95.03B TWD / 61.56% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA、輝達」，共 2 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。 方向判斷命中詞：重挫。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。 方向判斷命中詞：重挫。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。 同時符合主題標籤：AI, advanced packaging, CoWoS, AI server。 方向判斷命中詞：重挫。

### 主要來源

- [台股收盤／漲764點收36,866點漲幅2.11% 台積電漲1.00% | AI 人機協作 | 證券 - 經濟日報](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1Qc2JqV0w3ZkR2OUgtbS1jV25MajhDZWtsV0N3TWR6UV9xd0UyX0RFZVNxVHFhYU9KWEJpSDZGWkJRVExwZGkxdHVOdlpxckI2c3BIZTZBUmoxRGc?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 16:00:00 GMT
- [Apple vs. Intel: As AI Stocks Face Growing Scrutiny, Which Tech Giant Offers Better Value for 2027? - The Motley Fool](https://news.google.com/rss/articles/CBMi4gFBVV95cUxQYWg2NmtyWklkYzFwNm05d2RsbHlwa1pzRnUxQlE4X09DX3dCMV9kSXh0ZVV4YVRHMk5pMUNXd0NoUHowRTR5V3pMVXExM1FwR3l4aDlkTVpEeklBSlJ0NTBvUElwSEhsbGV6RFcxQWZCSkQ1alc5WFRIWm9UOHhkSV9CV2NRTGE1eGFBa3pXaGpYQjJscjhUSDVNTWhXLTR2UFdUQzdrZlk5SzZQOTFxNTVMbnhMamVTd01JRVphUVBSZFplYVRUSXZWaGdVU1VGalBJd2U2SnZjSlpwb25wTzV3?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 15 Dec 2026 10:00:02 GMT
- [Arm Soars 6% as Oracle Beats and Says Its AI Build-Out Is “Fully Funded” - TIKR.com](https://news.google.com/rss/articles/CBMimwFBVV95cUxQOUxZbmFqV0ZFaGVzWVdsZlh1VXQxWkJuSmJ1bzZhWjRwaDREUHZ2STVSOG9odWNDNlJGYlFEV2lha2FKcm85UHY1d3l5UDc3ZjY1ckxOeTNQajhHVExleWpxTWRaQ3ZINTVGXzRRRUFXc2NRQVcydDRkMU5ldGh3NUVNMXJ5ZzJpYlhFWHVFcy1QSFpkOEhCalh0RQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 15 Dec 2026 21:33:45 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：雙鴻明年獲利估狂增56％、奇鋐連5月刷新歷史！散熱雙雄單月吸金283億輝達、ASIC雙引擎全開 - Yahoo股市；奇鋐、雙鴻營收亮眼- 日報 - 工商時報；散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | +3.28% | -7.27% | 2,360.00 | 3,435.00 | -31.30% | 不適用 | 90.78 | 24.38 | 24.13B TWD / 38.82% | 2026-12-01 |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -41.74% | -46.00% | 119.22 | 228.38 | -47.80% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐、散熱」，共 6 篇新聞命中。 同時符合主題標籤：thermal。
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [雙鴻明年獲利估狂增56％、奇鋐連5月刷新歷史！散熱雙雄單月吸金283億輝達、ASIC雙引擎全開 - Yahoo股市](https://news.google.com/rss/articles/CBMi-gNBVV95cUxPb3g1M2xETnZ3SnNMOFUxeFhTTUJ3U1pJLTNFcXRud2dTRkpPc0Y5NG5OSjRoMGRpRVp0blRGVTQ4TTZzLV9BVDA1Mi1YUE1ZcTFRZnAyWWJWaXBKQkVCN0dEQk9Qb1VjVXFTaHBISGRERmU5M2RwSzN3cE51SHU0YXZnTTNrdEhkLXhycXFQZjVSM2Y5akhITXhpNlF5NWEtSk1LdG1sbzc2TXVrenlPMi1uUDZyazdiRU5UbnA4Nm9vMEY2LTJ1aklTOXBJSlJVNllyWklrS0d4QUR0dkNhUVNjOHVxbGRZQkdaTnczMk9qejZYM3NneWc0Vzc3ZHJfMWg5dmRVVmNnZ2RHN1NuT183S3FIc19pVE80NDFLNS1JR3ZZVWs2NmlueUF2a0t6R3NyMUNpVWxVT0ZqU0h6NXd5RVNqTjRwMW0xUWdDa2lzd0RCRFdoTXE2U1RJdVIxc1dKRjBUdHhRVXktNkJ4QnA0c2lWQWFIWjNsb2pkWEFJRVVmUnNSTDY4TXF2QlBfaTg4REFPdXNnMEdBRThYZWlOdkJuNU8xTkVmMkk4WXBZWDAydDY4Q0NtUHQ4QS12ekdwUUJtNF9fZWQ0S0dUb0NjSm1BM18zNnJJckF0dFM0TE16a0NtbndUc29IZXB0U18tRzNHVlpndw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 05:17:00 GMT
- [奇鋐、雙鴻營收亮眼- 日報 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE50Y0JjdzVmcnZrRElBNGdYcXZmNHAzZXE4Z0ZxTVd6d0FJVGYwOW5xUU1kY2hJM0FiQ1dLOE5PYjltYjVVYXR6cFNSSUdwUGR1bHBSalF6MXVYNDZsd09v?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 14 Dec 2026 19:00:00 GMT
- [散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE04UXU3RGRUUnBBVElIbVBGZWozMUxfTzNsbE50ejYzRE1pUTJBQ0FNWS03VjRSYlZrUWkzSXhuNHhFQl9teWs5YTJ4QUU4ck1MZ0NneEk3XzF3UdIBX0FVX3lxTE5tclh3dXNNWDhDMnNiYmMyRW1DRFJwZUt6ZlZXMmdEYlhoQU9VR1pSeTVrVUpVT2FWOE1idEkxdXRhYTYyYVpMcnRwaWQ4NGpmRUNTREJUQ2UwNU01N0pF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 14 Dec 2026 08:00:00 GMT

## 新興題材：雙鴻營收

摘要：新興題材：雙鴻營收 相關新聞集中在：奇鋐、雙鴻營收亮眼- 日報 - 工商時報；奇鋐、雙鴻營收亮眼 - 中時新聞網

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | +3.28% | -7.27% | 2,360.00 | 3,435.00 | -31.30% | 不適用 | 90.78 | 24.38 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐」，共 2 篇新聞命中。

### 主要來源

- [奇鋐、雙鴻營收亮眼- 日報 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE50Y0JjdzVmcnZrRElBNGdYcXZmNHAzZXE4Z0ZxTVd6d0FJVGYwOW5xUU1kY2hJM0FiQ1dLOE5PYjltYjVVYXR6cFNSSUdwUGR1bHBSalF6MXVYNDZsd09v?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 14 Dec 2026 19:00:00 GMT
- [奇鋐、雙鴻營收亮眼 - 中時新聞網](https://news.google.com/rss/articles/CBMia0FVX3lxTFA4d20xRUJzN2YxRDZ0cVVjWmo2bGlOZjl0NUNYT1MyV0Z0S2o2N2x2UUhSTnhseGIxYThzU0JEbVE4ZWF0Y3dCWmdhTWlrTldUR3pINndhVTY3M1FmU0xZbWI2X2hIYUdBNEkw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 14 Dec 2026 20:10:00 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：台股重挫、前波低點岌岌可危？法人憂發生「一情況」恐爆踐踏式殺盤 - 經濟日報；台股開低走高震盪2099點　台積電領軍收漲764點 - 經濟日報；國安基金護盤滿月台股仍震盪下跌 財長這樣回答 | 政經焦點 | 要聞 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | +0.38 | +0.50% | -4.72% | 2,020.00 | 2,480.00 | -18.55% | 未明確 | 98.27 | 20.36 | 561.91B TWD / 63.53% | 2026-12-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 2 篇新聞命中。 方向判斷命中詞：成長。

### 主要來源

- [台股重挫、前波低點岌岌可危？法人憂發生「一情況」恐爆踐踏式殺盤 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1XLVRiMTdtS1Zic2Y0OFpLTDZISWF2clgwVU8yY0JnXzE3N0VsQ0J5aDFra1dOSXN4MktXTXhxeERINjlDWU1UYXBsaHJ2ZU4wbmdLOGxyVXozQdIBX0FVX3lxTE9uV3hpMVRMaFd4b0FtQmQ2OHpmdERMeFp3Qzg0MVRkOVhjR0x0eXpVX21zWEhYQmZ2UmxZZXl5V0xfcmZhenZXakJ6N1pDLW00ZjlZQWJIU0hCREFYTHA4?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 12:00:00 GMT
- [台股開低走高震盪2099點　台積電領軍收漲764點 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE9TT2szSExYNlBtekVCM2RCQ1U1MVU5akJOYVNEWFZoNnk5aWpYRFZ4S3VfVEdhSk1zYkdNaWhSMVVZNy1iNkdJUHFwd2dsc1ZFU25EdTZOMEo5Z9IBX0FVX3lxTE9JLUpoVTB5bnVpOFdNWjM3QlcxQjhkMGVsSDNjNjNwckJ2dDZlTUFSNUVMcU9ua3dvNS0yejJUTDFVbmpWSElmQ1NLZDRJU1JId2JHQ3RaY1RqRTRSb1hn?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 07:00:25 GMT
- [國安基金護盤滿月台股仍震盪下跌 財長這樣回答 | 政經焦點 | 要聞 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE50VmFhR044QXN1SEgtUjkta05VbnNwMDlyRTlmaDc2OVF6aEdqd1h2bFVWWXdsbWFXeGhSVlRjLVJLdTQ5cHdIV3hiT0k0UTJjcFplMTg2emt2dw?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 06:38:29 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：台股逐洞賽｜大盤上演千點大逆轉電子、半導體族群扮反攻要角- 證券 - 工商時報；《產業》SEMI：AI重塑半導體材料產業鏈 現5大結構性轉變 - 工商時報；高盛喊台積電目標價3,500元 法人喊進半導體ETF - 工商時報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | 0.00 | +0.50% | -4.72% | 2,020.00 | 2,480.00 | -18.55% | 不適用 | 98.27 | 20.36 | 561.91B TWD / 63.53% | 2026-12-01 |
| INTC 英特爾 | 產業/供應鏈推估 | 0.00 | -42.67% | +12.52% | 51.32 | 114.68 | -55.25% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2303 聯電 | 產業/供應鏈推估 | 0.00 | -0.96% | -4.51% | 82.60 | 164.50 | -49.79% | 不適用 | 6.80 | 11.77 | 24.95B TWD / 17.50% | 2026-12-01 |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -41.74% | -46.00% | 119.22 | 228.38 | -47.80% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | -11.67% | N/A | 415.79 | 516.10 | -19.44% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | 0.00 | -22.47% | N/A | 743.26 | 971.00 | -23.45% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | 0.00 | -7.73% | -5.10% | 86.20 | 291.88 | -70.47% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | +7.32% | -5.51% | 349.95 | 446.77 | -21.67% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip, foundry。
- INTC：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 CPU, server CPU, x86, foundry；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2303：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, foundry, chip；其中 0 篇新聞出現相關標籤。

### 主要來源

- [台股逐洞賽｜大盤上演千點大逆轉電子、半導體族群扮反攻要角- 證券 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9zY3cyZDNnQVlQczgxR0pNbkQzTGF5NUlPTjlHY2M2dDdZVEVzRXZqdzh2RVdkaUlJMjRsNFZRd0ZwbUJ4ZHRtNHJ6RWx6UGxMN1lNU3ZkYWlZYjVlMG40?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 09:04:00 GMT
- [《產業》SEMI：AI重塑半導體材料產業鏈 現5大結構性轉變 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE8zLWJydEhva0dQOVJHc2RKSXVKcjJOdjVNVG12TlpSM1YxM3dkb0w4MjJXd3lVMTBvNmFMZTR3NFNQaTFkdUJuS3VwamlIZFo0ZGlzUTB5Y0oyTVI1Q0lV?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 05:17:00 GMT
- [高盛喊台積電目標價3,500元 法人喊進半導體ETF - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE15eHNrdkdtZkxNa0JxZk9RUU1PZmJ5M1ZTNEtnejA4d2NneXdVSml4UlNwclB4dHF0UGFCUEdZWl9EWGpZSWpkeEFnNzBEYUs4ZHpUdExNZUdTM2g1cWk4?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 05:36:00 GMT

## 新興題材：TradingKey

摘要：新興題材：TradingKey 相關新聞集中在：Wall Street Bets AI Extends Memory Upcycle, Micron, SanDisk and SK Hynix May Still Have Over 40% Upside - TradingKey；Memory Stocks Extend Rally as JPMorgan Sees Earnings Resilience After Prices Peak - TradingKey

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | +0.25 | -22.47% | N/A | 743.26 | 971.00 | -23.45% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | +0.21 | -7.73% | -5.10% | 86.20 | 291.88 | -70.47% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、memory」，共 2 篇新聞命中。 方向判斷命中詞：rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。

### 主要來源

- [Wall Street Bets AI Extends Memory Upcycle, Micron, SanDisk and SK Hynix May Still Have Over 40% Upside - TradingKey](https://news.google.com/rss/articles/CBMi2AFBVV95cUxOclRfT2lubkE2Sk1zdlNkbkRkZVpSU0JUc2FoenpHQlVmVlR2VS12QU1CVWZaTGRCckI4ZDJOQnNhQkFNQ3pFOGhwOW5OT2lGY2tSa0ZVX1BWX2NuMFBNRTJtMDJVOF9IdU1VOTh6QzJJSzVadW85akdsSW9iVWo0NHNkNkxVTExjN2djRFRaRFRCRTlkY1lLUzF5czZMOHlsQWx1ZjNMMF9Ob3hNTzZBSW5sTkRMczU1YXE5Y19mSzFWc3N4bFl2dzRiTTM3ZVJIVEFkVHU1ejU?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 14 Dec 2026 06:26:30 GMT
- [Memory Stocks Extend Rally as JPMorgan Sees Earnings Resilience After Prices Peak - TradingKey](https://news.google.com/rss/articles/CBMiywFBVV95cUxPMFdmRWJyOGxITXdaZWI0dFE0aFRLWnA4Rm9TNHdBUkRERlRTcndjQkVXamNNRjdRTjluMGRvVVFKbDVteWR6RXF2c3Y3TWM4VXNCWkRUV1RDTHlqeEI5Z0pnbk5POE51T2JQSDlzR2h0UGpBMk5idDJQMXluaTUxb1IxVzZCTmJfT3ZXeXIxRnYtWVJLVnV0ZlNNQnhidFdhLTlvV3BPVGs1dGxsaE55eTc0ZDZGRWpPYURuS0JRUzE0ZGlERjc3a0dpaw?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 14 Dec 2026 15:21:40 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：統一台股增長主動式ETF基金十一月份市場回顧與操作策略 - MoneyDJ；《台股盤後》量增V轉、收漲764點，國安防線失而復得- 新聞 - MoneyDJ；統一台股升級50主動式ETF基金十一月份市場回顧與操作策略 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [統一台股增長主動式ETF基金十一月份市場回顧與操作策略 - MoneyDJ](https://news.google.com/rss/articles/CBMilwFBVV95cUxOeVJiLTBxNFJYcHFPZUwwejR3WTVHRF9LS2dsVnRIR1FXSWJhOXhlUzFJOUIzTm1XaEM2UkZKczdkMDIydHdFa1ROS1VHT1l6ZzJpTjZ6WFFJNnB1c2FDcUxDTTlpeWwwczNBangxdlBiUVNiT0g3NTh3YThkRFlIT3dGQTlfc1hPeUxGV0ZTWVBraEJEYWVr?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 09:19:00 GMT
- [《台股盤後》量增V轉、收漲764點，國安防線失而復得- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPU1RLNWp0dU1fRTZ4MUp5VVMyWEkyZGtLcDhwR2xMTkRUelRmc0FRR0t4cENZb3dBNlduRmgzcnBTLU1EOHZ1eXl0TW5NTlNCcDU2SXM0cU5HTTFwNldyRlJzTWVOQXFEb0VmbXpYNHVvaldRdElfVkZqMkZRWVBYSFNXTjZaMkVVRXJLMGQ3bjBMZw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 08:09:00 GMT
- [統一台股升級50主動式ETF基金十一月份市場回顧與操作策略 - MoneyDJ](https://news.google.com/rss/articles/CBMilwFBVV95cUxPNGJPQWhzVW5hZWt4MlJwVnNyZ290ZjRpbkNSU2h3RFNRM2d5Uklxb19Zc3FvZHVKNXREY21uay1hLTAxZWNoaUxoLUNPWkIycDYyckdFVlNWdklQTlNYZXR5MkJ2RGlEVzlmN3NjZF93TC1tNUJpUGhpTTJyeTBCdlhPVmxEQU9hNEV1OUFjZ3BTX09ib1VZ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 09:18:00 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
