# 每日股市熱門話題分析 - 2026-12-04

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **記憶體與 HBM 供應鏈**｜中性｜熱度 7｜市場確認 100.00｜同向 1/1
2. **半導體與晶片供應鏈**｜中性｜熱度 8｜市場確認 N/A｜同向 0/0
3. **散熱與液冷供應鏈**｜中性｜熱度 4｜市場確認 N/A｜同向 0/0
4. **新興題材：TradingKey**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
5. **新興題材：法人點名2散熱**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.12（樣本 10）
- 5日相關係數：0.30（樣本 9）
- 同向比例：5/10

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 記憶體與 HBM 供應鏈 | 100.00 | 1/1 | 0 | +26.42% | +31.80% |
| 半導體與晶片供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：TradingKey | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：法人點名2散熱 | N/A | 0/0 | 0 | N/A | N/A |
| 綜合市場情緒 | 2.64 | 0/1 | 0 | +0.88% | -3.67% |
| AI 伺服器與資料中心 | 17.22 | 4/8 | 3 | -5.93% | +7.15% |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價呈負相關；應檢查正負向詞庫，並降低新聞直接提及但股價背離的權重。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-12-04 | -0.12 | 0.30 | +50.00% | 10 |

## 歷史回測摘要

- 回測日期：2026-12-04
- 近5日 3日相關：-0.03
- 近5日 5日相關：-0.06
- 同向比例：+35.71%
- 權重狀態：未調整

- 方向準確度：+35.71%
- 信心排序準確度：-0.03
- 診斷：低相關

調整原因：近 5 日有效樣本 14 筆，低於 15 筆門檻，暫不調整權重。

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

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：Jim Cramer Picks Micron Over SK Hynix as Both Rise 5%; SanDisk Surges 11% - 24/7 Wall St.；Sandisk Sells Only NAND. Micron Leans on HBM. So Why Do the Two Stocks Trade in Lockstep? - TIKR.com；Micron Falls 24% in Three Months: Why Investors Should Hold MU Stock - TradingView

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -20.61% | N/A | 761.10 | 971.00 | -21.62% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | 0.00 | -6.67% | -19.45% | 94.39 | 291.88 | -67.66% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 新聞直接提及 | -0.45 | -26.42% | -31.80% | 150.57 | 228.38 | -34.07% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、MU、NAND」，共 6 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：falls, surges。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk、NAND」，共 4 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：falls, surges。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：HBM。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Jim Cramer Picks Micron Over SK Hynix as Both Rise 5%; SanDisk Surges 11% - 24/7 Wall St.](https://news.google.com/rss/articles/CBMitAFBVV95cUxQc2c0NVRUMkdxWFhDbG9CeGkzOXN6V1hTMGlvZU56ZGxDa01LdTJpd0VMSUVYMnlJNXVuMW5kY0ZZRnBUZ3Y0eUJXaUtZSlFSV3A1cm1FNTRZaVpyY08xYTZQOGdiZ1Jpbi0xQmtvMlIwWnBsSmFMTTRqYWdtVXVvTV9jSWt0elUwUW56YkExZ3JXM1hMclVrX2VLY1M1Z0xzaXpmNkM0U01PVUZ5MDk5dS1xbm4?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 03 Dec 2026 20:11:00 GMT
- [Sandisk Sells Only NAND. Micron Leans on HBM. So Why Do the Two Stocks Trade in Lockstep? - TIKR.com](https://news.google.com/rss/articles/CBMiwwFBVV95cUxOc3dPa2x1R296MTVySU9oenkzNjlKTlladGFGUTVTeGgySUlCZWFiYnR5U0FXVkxYcG95Sm9FdEZlVWoxUTFPOTVEY0wxZWdTd2ZLMlZJOXh6QjFkNXl6SzRZN1VlejhfMFhveHUyNnhMZmwwZjRLQ1RQa2F2eDE0T3FaellPZ21sMnR1VGlKZ080N1FpZVUyMkZ2YXc3VkozcEFQTFVheVRGTnhfSVpTSmREdXcxNERMQlF3N1NKcUQ4Qzg?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 03 Dec 2026 15:47:19 GMT
- [Micron Falls 24% in Three Months: Why Investors Should Hold MU Stock - TradingView](https://news.google.com/rss/articles/CBMivwFBVV95cUxOUDY0aDBRU2Qzc21IUjNaczVTb25PTXFzZDVMLW5xVW95MXpfWW9rdFg2Q1hUZ2J1UHVjZW5lZWREUmowZElZanJrX2JXNTNvcTJkeUQ1QUtTbzNLUnp1NXloN05qTmMwQUhGV1JsSmZ5S2VzRzhnNHg1ZFFOSzM0ZmItNmJLVHNveGk5MzNaMF93ZjY2b2E5eDl0SUdXY3B3b2N3Wi1idnkyWHlVUmtFMlpPX0xKWVVKZEMyVFhPaw?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 02 Dec 2026 14:23:00 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：AMD Rises 6%, Intel Advances 4% as Chip Traders Pick Winners; NVIDIA Dips as Jensen Huang Faces Senate Hearing - 24/7 Wall St.；Intel Sinks 5% as Chip Stocks Retreat on Nvidia’s China Probe Headlines - Yahoo Finance；Taiwan Semiconductor Is Up 24% This Year but It's Lagging Behind Intel and AMD. Could TSM Stock Catch Up and Hit $500 in 2027? - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -29.55% | +38.26% | 63.06 | 114.68 | -45.01% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -26.42% | -31.80% | 150.57 | 228.38 | -34.07% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | 0.00 | +4.19% | N/A | 490.43 | 516.10 | -4.97% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | 0.00 | -0.88% | +3.67% | 2,260.00 | 2,480.00 | -8.87% | 不適用 | 98.27 | 23.56 | 586.89B TWD / 59.71% | 2026-11-01 |
| 2303 聯電 | 產業/供應鏈推估 | 0.00 | -3.48% | +4.57% | 91.50 | 164.50 | -44.38% | 不適用 | 6.80 | 13.99 | 24.95B TWD / 17.50% | 2026-12-01 |
| MU 美光 | 產業/供應鏈推估 | 0.00 | -20.61% | N/A | 761.10 | 971.00 | -21.62% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | 0.00 | -6.67% | -19.45% | 94.39 | 291.88 | -67.66% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | +5.52% | -7.09% | 344.08 | 446.77 | -22.98% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 3 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：新聞直接提及「NVIDIA、輝達」，共 3 篇新聞命中。 同時符合主題標籤：semiconductor, chip。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 2 篇新聞命中。 同時符合主題標籤：semiconductor, chip。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AMD Rises 6%, Intel Advances 4% as Chip Traders Pick Winners; NVIDIA Dips as Jensen Huang Faces Senate Hearing - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi5AFBVV95cUxNX2cyWHJ6akpQLUp5dGV6bEtXR0dmb3EwWmhJQ3VwaWNUTDdJOGVmZnZwa1FGZ3FrS1VEZk5rel9iYjFlcTRLeG80aHZsS01va1MxcC1xVnRiZGhmb1JVWG8yNU9HSjZkY1IwTUtkQzM4RTVNYlVUMWFtUG5XTmIwRTUtZFI5dzJvU2x6MHRrTnVfdlQ1QXlvaTFfMGJlMFU1VFJERHdaeWM0TVI5bWxjei13TUJQd2pKSk0wQVN2R3VMejVVbDNYSFNoQTdQX1JFNXc1T21yV2lNMkZHYkQybG03emE?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 03 Dec 2026 16:05:00 GMT
- [Intel Sinks 5% as Chip Stocks Retreat on Nvidia’s China Probe Headlines - Yahoo Finance](https://news.google.com/rss/articles/CBMilAFBVV95cUxPeUw5NlpfT0dLOVpvZ3hUeE5JMjdELVQxb2FLREllTXJCWDFYVTdoWFNPcUNJbnR1d1g5QUU3T0ZjOVI4Z2xMV0J6ZFN2d0o2dW1jMjl5c2RTNF8tVlgwN0tfaDZWbmRpTlNSQzhJZ2ZodEh5bGNlRHltSEtqcUZJb1RYakxVX3U0dlhHU2JOVjlUakRx?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 02 Dec 2026 15:48:58 GMT
- [Taiwan Semiconductor Is Up 24% This Year but It's Lagging Behind Intel and AMD. Could TSM Stock Catch Up and Hit $500 in 2027? - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi-AFBVV95cUxNU1ZIRE9wN0tfTHA1S0hZeHpHeXBhREdnU080Qll0a2RfZFlfVG1LcE45Y0tsdDM3Uy1uTTh2Q0ZrdjZRbS01U3JTSEQ4UEVLMGg2YU9Zbk80bUhWalM3aTJWVHpGV1hZMVc1anFuQVpyR0hkMGZNRTROUGNxQ0JERFZLQTFYS3BTOG4ycnV6emVoQ1JkdXhWYjZTbHZfRGZWcUNvOVAyX2lFc1FGMnNKWGlkT2tOTl9UaHNhREhWbFJ3aUlsVDYybElRdzV2cWFoZmV2WmN3VzRhMlBGSHgwUDZ0eXZDbjEtdHlaRzc1MkZibDFvVmc5eA?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 02 Dec 2026 18:05:00 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：輝達攜手SpaceX！法人點名2散熱廠搶太空水冷商機：目標價最高4000元 - 三立新聞；散熱股下一站是太空！奇鋐、雙鴻、富世達齊飆法人點名2大廠迎太空水冷商機：獲利還沒算進去- 上市櫃 - 旺得富理財網；奇鋐水冷生意做到太空！股價飆逾6%　本土投顧喊4000元 - ETtoday財經雲

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -1.55% | +1.78% | 2,855.00 | 3,435.00 | -16.89% | 不適用 | 90.78 | 33.66 | 22.10B TWD / 34.35% | 2026-11-01 |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -26.42% | -31.80% | 150.57 | 228.38 | -34.07% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- 3017：新聞直接提及「散熱、奇鋐」，共 4 篇新聞命中。 同時符合主題標籤：thermal。
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [輝達攜手SpaceX！法人點名2散熱廠搶太空水冷商機：目標價最高4000元 - 三立新聞](https://news.google.com/rss/articles/CBMiS0FVX3lxTE5iMm5haVRwcm10UVo0bkpCSENMMTJfXy1nZUdSNTlrVjFraTBXSldTbzE2OUlTU1ZiQUc1VThpNHBVMlZ1Qk02WmRVbw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 19:36:42 GMT
- [散熱股下一站是太空！奇鋐、雙鴻、富世達齊飆法人點名2大廠迎太空水冷商機：獲利還沒算進去- 上市櫃 - 旺得富理財網](https://news.google.com/rss/articles/CBMiakFVX3lxTE1aRlhpakJac3pkdUt6dFVEZ2pKYXJ6SGRBbXE5Vm9hWC11a3FoblpfQnpRRFhOZ2tKc0ZJODl2R1dmS05ZMm83QTU4WkJwRTYyOEdBb2xZTmdoOWlzSmRnQ0dDVkUxZWV6YUE?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 04:17:52 GMT
- [奇鋐水冷生意做到太空！股價飆逾6%　本土投顧喊4000元 - ETtoday財經雲](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5IX3VTaVdNajVMRl9hXzBPUlpXNUlGWjBiMkpxZ0kyeVVKeGJQelkxTXFjcHFPY0trbmZNWEpQTE1EN1ZVcFFmQUV3V2pLaW0zSHfSAVBBVV95cUxONFhmWVR6blY5cDlfNGJNVzNEYzdfdmw3RTJVOTZ3WTJRYUNxOVcxQ3V5LUZLM0JVYmFTMnlvSk5LbnVqNUJ4dGhCV0hzd19KTg?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 01:22:00 GMT

## 新興題材：TradingKey

摘要：新興題材：TradingKey 相關新聞集中在：Intel's Custom Chip Business Tops a $5 Billion Run Rate, but INTC Stalls Below $63.19 - TradingKey

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -29.55% | +38.26% | 63.06 | 114.68 | -45.01% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel's Custom Chip Business Tops a $5 Billion Run Rate, but INTC Stalls Below $63.19 - TradingKey](https://news.google.com/rss/articles/CBMi8AFBVV95cUxNN0JnWUxXdFJqazc3dHJweVprSFVVUzV2UnNBbEFXV3c2Q1RjMzB6QXBWXzZ0ajgyb1hDb0tlemNKdjB5ckFaNVhnRG9RX05CWmg1QnhxTnBoR3ZZaUEwWVhPbVFPcG5oSUxOeGViV3FrYkYtdmsxUEZVLWlDbGFrQzJMRXJ6ZHExMGxKR3QzR2pTZW42NDJXTnlkX0JsZ204VkFBU01MWnZXeHMwU25UbmtpazQ1S2hvb1EwRkxkN1VJS1hxQTZOT2xuV2dTU1ByWHJsTDE5amZWdTBkZjR3bU54YjhkTnI4dmVOYXM0YXk?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 03 Dec 2026 12:02:42 GMT

## 新興題材：法人點名2散熱

摘要：新興題材：法人點名2散熱 相關新聞集中在：輝達攜手SpaceX！法人點名2散熱廠搶太空水冷商機：目標價最高4000元 - 三立新聞

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -26.42% | -31.80% | 150.57 | 228.38 | -34.07% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -1.55% | +1.78% | 2,855.00 | 3,435.00 | -16.89% | 不適用 | 90.78 | 33.66 | 22.10B TWD / 34.35% | 2026-11-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 3017：新聞直接提及「散熱」，共 1 篇新聞命中。

### 主要來源

- [輝達攜手SpaceX！法人點名2散熱廠搶太空水冷商機：目標價最高4000元 - 三立新聞](https://news.google.com/rss/articles/CBMiS0FVX3lxTE5iMm5haVRwcm10UVo0bkpCSENMMTJfXy1nZUdSNTlrVjFraTBXSldTbzE2OUlTU1ZiQUc1VThpNHBVMlZ1Qk02WmRVbw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 19:36:42 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：台股大怒神玩不膩？翻黑震盪逾1,300點 賣壓究竟從哪裡來？ | 市場焦點 | 證券 - 經濟日報；外資一夕變臉！反手提款412億元 台股重挫千點丟5日線 - 經濟日報；三大法人賣超台股411.47億元 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | -0.37 | -0.88% | +3.67% | 2,260.00 | 2,480.00 | -8.87% | 未明確 | 98.27 | 23.56 | 586.89B TWD / 59.71% | 2026-11-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 2 篇新聞命中。

### 主要來源

- [台股大怒神玩不膩？翻黑震盪逾1,300點 賣壓究竟從哪裡來？ | 市場焦點 | 證券 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTFBhdVRLanJvamttWUg4cFBMTHBjYVV3TjQxbGhacTFScHZyUzRiSW1iWDFVRnRHSFBaal9BUjVBVVpwSzM2c2U4Zlg4OEl1WUlYQkVrSVdvWUhRUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 08:00:00 GMT
- [外資一夕變臉！反手提款412億元 台股重挫千點丟5日線 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE9GYXNYcmJxTjl1QTJyaVRCaER4ajhBbzFraGktQk1ja2FycFlVT1FCTUhoYXlaSDNmbmtZTlBoT1UxRUxzR2ttMXBFYjl4MmN1Y0w0VlJVY0oyd9IBX0FVX3lxTFBobzJDSUF2X1I4VWpVSGVQaEQ2SWpZbVVwczVUSDBweEVwYjduLWotZnAxME0wbjdPTGxWRzRKbXlTcUs2ODAtUnFiYWZSNEEzQ2hZUldyUnlzLUZmMFZN?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 08:00:00 GMT
- [三大法人賣超台股411.47億元 - 經濟日報](https://news.google.com/rss/articles/CBMigAFBVV95cUxPUzhtTjg0RkhjajZMNjFKV1liZ2ZLUzRGaEI3NEVSYVlOb1FRSGZuQ2dJVmppaWlVaktHTlBreEdHbE9PY3duOGVBWWdmTlV4ckFtV1BwTE1vcVBXOTNYdkJMUXplZWRFWmcxOTBoalEwYnJ4eVJERzFQX3dXOG1OZ9IBX0FVX3lxTE9XMTZlYjFpLTBMb01MVURuVGZwdDNhTjZ5ZFBRWk5FZjN3R1JGdXRDaVVhcUxQR2JEa042NXlnRWlRQWFuYmMyTmZLcDV2QVl4UE4wQjZLeGhMRk1NNzZJ?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 07:21:39 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：台股收盤／跌1079點收40,963點跌幅2.56% 台積電跌2.37% | AI 人機協作 | 證券 - 經濟日報；Plot Twist: Tesla Weighs Intel to Make Its AI Chips as Musk’s Terafab Slips - TIKR.com；台灣 GDP 成長率上看 13.28%，AI 紅利為何未必人人有感？ - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.27 | -26.42% | -31.80% | 150.57 | 228.38 | -34.07% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | +0.27 | -29.55% | +38.26% | 63.06 | 114.68 | -45.01% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | +0.40 | -0.88% | +3.67% | 2,260.00 | 2,480.00 | -8.87% | 未明確 | 98.27 | 23.56 | 586.89B TWD / 59.71% | 2026-11-01 |
| TSLA 特斯拉 | 新聞直接提及 | +0.42 | +6.24% | +15.44% | 424.76 | 456.56 | -6.97% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | +0.06 | +4.19% | N/A | 490.43 | 516.10 | -4.97% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MSFT 微軟 | 產業/供應鏈推估 | +0.02 | -7.92% | +18.94% | 467.11 | 507.29 | -7.92% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | +0.04 | +5.52% | -7.09% | 344.08 | 446.77 | -22.98% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | +0.04 | +1.40% | +12.65% | 579.00 | 703.00 | -17.64% | 同向 | 17.55 | 33.75 | 88.62B TWD / 47.13% | 2026-11-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。 方向判斷命中詞：成長。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。 方向判斷命中詞：成長。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。 同時符合主題標籤：AI, advanced packaging, CoWoS, AI server。 方向判斷命中詞：成長。

### 主要來源

- [台股收盤／跌1079點收40,963點跌幅2.56% 台積電跌2.37% | AI 人機協作 | 證券 - 經濟日報](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9QMXdDUjJOQXQ1TE9ZV1E3b3VTTW8tSVJBaGlUeUhLY3pnbWJtSUJJSWxTTVcwRXRBYWtpWHlVVXc1UW5YcTlaLUZFZ2xBZGhCbWNVbE5EZzgyelU?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 15:00:00 GMT
- [Plot Twist: Tesla Weighs Intel to Make Its AI Chips as Musk’s Terafab Slips - TIKR.com](https://news.google.com/rss/articles/CBMisgFBVV95cUxQUW4tTFlITHd5X3NqdktNTVg3QjVGS0E1bUtJRENRcnhsdllfU185OHpINkVZUGR4TlM4QnNIOHBuaS1SQVRSTVpwRGlCeHZ3eTdRYjN1eDFkTG5HM3JEZXNPV3ZtQldhcVZTVGViRXdQbE9IeXU5OEFmeDhtT1BBYmdUNWVYQnAtNjM3MVVSRm9hUjZWNU4xX3dzRGg5QUxVVldhVVFQWm1GeVBGLXRUMkNB?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 02 Dec 2026 23:40:50 GMT
- [台灣 GDP 成長率上看 13.28%，AI 紅利為何未必人人有感？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMinAFBVV95cUxPdFg5Tl9DejZwbkdmY2gxM3N1eGFhMHVUZ0RfRG9EdW1MVlJFSm5veFFzQ0VkWmRkNnMtR1R0VDRKczM0Q3Y3dU1xRGVHUnJzTk9UQUpxVkNqbkpVaUhKeWlzdkJRRzRwUU5oUmdLUWZFejhWUVNWUVhwQWhscjhVNGFtbFVscVFCM3p2VHR1YVVEb21WTWprTDFJVkU?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 00:03:11 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：《台股盤後》收跌1079點、失守41K；週K連二紅- 新聞 - MoneyDJ；台股高息ETF抗震跟漲受青睞00919奪下人氣王- 新聞 - MoneyDJ；國票證券：台股短線盤勢仍將有所震盪- 新聞 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [《台股盤後》收跌1079點、失守41K；週K連二紅- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxONGFrb2F0NHdxMWtaTUhoc0hkWnZTSl9YMTRiOVNoRkJEYmcxczlnZ2xpTW1oRkNTN0hmWmdpTnZpaTZ4MFF0TEIwTldJNnZlemRXVHR5T0V6VjJ3YVFMUVYxUzJmZU1pUEp1MFQyMlZ0QmlGREpGY042UVM3YWg5VlJTemNfSVVlMVhjM2FDa0ZNZw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 08:11:00 GMT
- [台股高息ETF抗震跟漲受青睞00919奪下人氣王- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxQMXdSZ2Rmd2stQXVZU2NyamMwZjVDUkRmdnY5Rk5NTk9QN01CbU9STTRodXRsekRqVlYyNGdNM3p6RjMwbWVTNklFZGxNYnZwVXBoLUhnU3lGNmFLcW51aVhJSk5SOEJObHBPOWRJbU9ncEllWDd1UGV1WkEyVjY2ZFlqSl94MUFRREpvejdXb2NFUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 04:28:00 GMT
- [國票證券：台股短線盤勢仍將有所震盪- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPcTA4QXJCQXEyRDh1YkloMF8wNElKdHN1SnNsTjgwQm94YXhmazY2bm9QNHFzRjdKMmhaRFJlQ0p4QzhvR3ZDcjhhemliWDZQbG9NbFU5Z3Vsc04xTnp5bjZ2MjBfVnhKM1VHRERnbktxLTBCWHZfLTRNYVRyU3YwYzluZjVNWEVQWW1yR3J2dkJjZw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 00:57:00 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://m.cnyes.com/news/cat/tw_stock?type=rss，原因：HTTP Error 502: Bad Gateway
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
