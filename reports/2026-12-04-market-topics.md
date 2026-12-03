# 每日股市熱門話題分析 - 2026-12-04

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **記憶體與 HBM 供應鏈**｜中性｜熱度 5｜市場確認 100.00｜同向 1/1
2. **半導體與晶片供應鏈**｜中性｜熱度 6｜市場確認 N/A｜同向 0/0
3. **新興題材：TradingKey**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
4. **AI 伺服器與資料中心**｜正向｜熱度 19｜市場確認 16.93｜同向 4/8
5. **散熱與液冷供應鏈**｜正向｜熱度 3｜市場確認 0.00｜同向 0/2

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.03（樣本 13）
- 5日相關係數：0.27（樣本 12）
- 同向比例：5/13

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 記憶體與 HBM 供應鏈 | 100.00 | 1/1 | 0 | +26.42% | +31.80% |
| 半導體與晶片供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：TradingKey | N/A | 0/0 | 0 | N/A | N/A |
| AI 伺服器與資料中心 | 16.93 | 4/8 | 3 | -6.03% | +7.02% |
| 散熱與液冷供應鏈 | 0.00 | 0/2 | 1 | -12.79% | -11.43% |
| 關稅與供應鏈轉移 | 0.00 | 0/2 | 1 | -12.79% | -11.43% |
| 綜合市場情緒 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 相關性偏弱；應提高同向價格確認權重，降低泛 AI、泛半導體等寬標籤推估權重。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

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
| 2026-12-04 | -0.03 | 0.27 | +38.46% | 13 |

## 歷史回測摘要

- 回測日期：2026-12-04
- 近5日 3日相關：-0.20
- 近5日 5日相關：-0.16
- 同向比例：+44.44%
- 權重狀態：未調整

- 方向準確度：+44.44%
- 信心排序準確度：-0.20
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

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：Jim Cramer Picks Micron Over SK Hynix as Both Rise 5%; SanDisk Surges 11% - 24/7 Wall St.；Sandisk Sells Only NAND. Micron Leans on HBM. So Why Do the Two Stocks Trade in Lockstep? - TIKR.com；Micron Falls 24% in Three Months: Why Investors Should Hold MU Stock - TradingView

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -20.61% | N/A | 761.10 | 971.00 | -21.62% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | 0.00 | +12.57% | +37.37% | 101.12 | 291.88 | -65.36% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 新聞直接提及 | -0.45 | -26.42% | -31.80% | 150.57 | 228.38 | -34.07% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、MU」，共 5 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：falls, surges。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk」，共 3 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：falls, surges。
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
| 2330 台積電 | 新聞直接提及 | 0.00 | +1.54% | +7.93% | 2,315.00 | 2,480.00 | -6.65% | 不適用 | 98.27 | 23.51 | 586.89B TWD / 59.71% | 2026-11-01 |
| 2303 聯電 | 產業/供應鏈推估 | 0.00 | +3.38% | +6.64% | 94.70 | 164.50 | -42.43% | 不適用 | 6.80 | 13.72 | 25.20B TWD / 18.33% | 2026-11-01 |
| MU 美光 | 產業/供應鏈推估 | 0.00 | -20.61% | N/A | 761.10 | 971.00 | -21.62% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | 0.00 | +12.57% | +37.37% | 101.12 | 291.88 | -65.36% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | +5.52% | -7.09% | 344.08 | 446.77 | -22.98% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 4 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：新聞直接提及「NVIDIA」，共 2 篇新聞命中。 同時符合主題標籤：semiconductor, chip。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 2 篇新聞命中。 同時符合主題標籤：semiconductor, chip。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AMD Rises 6%, Intel Advances 4% as Chip Traders Pick Winners; NVIDIA Dips as Jensen Huang Faces Senate Hearing - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi5AFBVV95cUxNX2cyWHJ6akpQLUp5dGV6bEtXR0dmb3EwWmhJQ3VwaWNUTDdJOGVmZnZwa1FGZ3FrS1VEZk5rel9iYjFlcTRLeG80aHZsS01va1MxcC1xVnRiZGhmb1JVWG8yNU9HSjZkY1IwTUtkQzM4RTVNYlVUMWFtUG5XTmIwRTUtZFI5dzJvU2x6MHRrTnVfdlQ1QXlvaTFfMGJlMFU1VFJERHdaeWM0TVI5bWxjei13TUJQd2pKSk0wQVN2R3VMejVVbDNYSFNoQTdQX1JFNXc1T21yV2lNMkZHYkQybG03emE?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 03 Dec 2026 16:05:00 GMT
- [Intel Sinks 5% as Chip Stocks Retreat on Nvidia’s China Probe Headlines - Yahoo Finance](https://news.google.com/rss/articles/CBMilAFBVV95cUxPeUw5NlpfT0dLOVpvZ3hUeE5JMjdELVQxb2FLREllTXJCWDFYVTdoWFNPcUNJbnR1d1g5QUU3T0ZjOVI4Z2xMV0J6ZFN2d0o2dW1jMjl5c2RTNF8tVlgwN0tfaDZWbmRpTlNSQzhJZ2ZodEh5bGNlRHltSEtqcUZJb1RYakxVX3U0dlhHU2JOVjlUakRx?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 02 Dec 2026 15:48:58 GMT
- [Taiwan Semiconductor Is Up 24% This Year but It's Lagging Behind Intel and AMD. Could TSM Stock Catch Up and Hit $500 in 2027? - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi-AFBVV95cUxNU1ZIRE9wN0tfTHA1S0hZeHpHeXBhREdnU080Qll0a2RfZFlfVG1LcE45Y0tsdDM3Uy1uTTh2Q0ZrdjZRbS01U3JTSEQ4UEVLMGg2YU9Zbk80bUhWalM3aTJWVHpGV1hZMVc1anFuQVpyR0hkMGZNRTROUGNxQ0JERFZLQTFYS3BTOG4ycnV6emVoQ1JkdXhWYjZTbHZfRGZWcUNvOVAyX2lFc1FGMnNKWGlkT2tOTl9UaHNhREhWbFJ3aUlsVDYybElRdzV2cWFoZmV2WmN3VzRhMlBGSHgwUDZ0eXZDbjEtdHlaRzc1MkZibDFvVmc5eA?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 02 Dec 2026 18:05:00 GMT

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

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：台股收盤／漲791點收42,043點 台積電漲0.21%收2,315元 | AI 人機協作 | 證券 - 經濟日報；Intel’s Custom Chip Run Rate Tops $5B Under CEO Lip-Bu Tan — Now It’s Coming For Arm’s Server Chip Designs - TradingView；AI 規模化部署不只需要算力，「存力」也成企業投資重點 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | +0.27 | -29.55% | +38.26% | 63.06 | 114.68 | -45.01% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | +0.53 | +1.54% | +7.93% | 2,315.00 | 2,480.00 | -6.65% | 同向 | 98.27 | 23.51 | 586.89B TWD / 59.71% | 2026-11-01 |
| NVDA 輝達 | 產業/供應鏈推估 | +0.03 | -26.42% | -31.80% | 150.57 | 228.38 | -34.07% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | +0.06 | +4.19% | N/A | 490.43 | 516.10 | -4.97% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MSFT 微軟 | 產業/供應鏈推估 | +0.02 | -7.92% | +18.94% | 467.11 | 507.29 | -7.92% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | +0.04 | +5.52% | -7.09% | 344.08 | 446.77 | -22.98% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | +0.04 | +4.44% | +15.07% | 588.00 | 703.00 | -16.36% | 同向 | 17.55 | 32.38 | 88.62B TWD / 47.13% | 2026-11-01 |
| 2454 聯發科 | 產業/供應鏈推估 | +0.03 | 0.00% | +7.83% | 3,995.00 | 4,920.00 | -18.80% | 未明確 | 62.35 | 63.13 | 55.03B TWD / 5.77% | 2026-11-01 |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。 方向判斷命中詞：受惠。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。 同時符合主題標籤：AI, advanced packaging, CoWoS, AI server。 方向判斷命中詞：受惠。
- NVDA：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, artificial intelligence, GPU, datacenter；其中 5 篇新聞出現相關標籤。 方向判斷命中詞：受惠。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [台股收盤／漲791點收42,043點 台積電漲0.21%收2,315元 | AI 人機協作 | 證券 - 經濟日報](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1hektHaGE4S2xnM3dQTm1PT2ZWT2hCWHp2OUNtd19ZMkxyY1U3aGRsaVlBZmJEWGNsMnp0UWFpMlZfcDNWRUdJNko1b2Y4RExFVVllQUJEZjRlYjg?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 02 Dec 2026 15:00:00 GMT
- [Intel’s Custom Chip Run Rate Tops $5B Under CEO Lip-Bu Tan — Now It’s Coming For Arm’s Server Chip Designs - TradingView](https://news.google.com/rss/articles/CBMi9wFBVV95cUxNV3pKMFpKdzlkV2s2ZnpWWTRmN3dfR1lUZVBjOHdmcXBxT2ZzWXJnQmM4STh3QW0zelVtVURyZzNUZTFQeTk3UUl5VmRLNlk2bF85Zkg0Q3RiWnlTOEJGUE56RG9ZU3lBamlLUnRfMGlRYlc3UW50MWxYRE00N0FUdUJVSzg5bVFOX1Q2RjFDWS15aHlla2VMRE9Od1lEdEhxelNIZ2lwSEJudXRlSFhJWmtsTGtJa1BpcWdwZ0FHMmt2blZ1NVVsY3EtX0ZhUFliLVVueXVsS3dsSjM3VDNhb0VyQS1FT3BRU3lJRnV3cUJrdXlRc3BJ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 02 Dec 2026 05:12:00 GMT
- [AI 規模化部署不只需要算力，「存力」也成企業投資重點 - TechNews 科技新報](https://news.google.com/rss/articles/CBMieEFVX3lxTE1zMWpwdElmTVBjZUR6YjVpSXNadVh4YV9RdlM2cVhndXpGNE0ya0tSSzE1LVBNQ212YUxkOHl2SHo0aTJuNkdCQjNLNlJERWlsdjl3Z0FibDVweGg1VXBvdDJRTWR1dkpScncyZUV4ZG5fYWVJN2hkRQ?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 09:27:33 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：輝達Rubin Ultra快接頭用量倍增，富世達、奇鋐液冷供應鏈受惠｜產業熱話｜豐雲學堂2026 年 12 月 - 永豐金證券；輝達攜手SpaceX！法人點名2散熱廠搶太空水冷商機：目標價最高4000元 - 三立新聞；散熱股下一站是太空！奇鋐、雙鴻、富世達齊飆法人點名2大廠迎太空水冷商機：獲利還沒算進去- 上市櫃 - 旺得富理財網

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | +0.43 | +0.83% | +8.94% | 3,045.00 | 3,435.00 | -11.35% | 未明確 | 90.78 | 31.28 | 22.10B TWD / 34.35% | 2026-11-01 |
| NVDA 輝達 | 新聞直接提及 | +0.24 | -26.42% | -31.80% | 150.57 | 228.38 | -34.07% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐、散熱」，共 3 篇新聞命中。 同時符合主題標籤：thermal。 方向判斷命中詞：受惠。
- NVDA：新聞直接提及「輝達」，共 2 篇新聞命中。 方向判斷命中詞：受惠。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [輝達Rubin Ultra快接頭用量倍增，富世達、奇鋐液冷供應鏈受惠｜產業熱話｜豐雲學堂2026 年 12 月 - 永豐金證券](https://news.google.com/rss/articles/CBMiuwNBVV95cUxNdDBEZzlyUW5FN1o4NHJ2cEw0bG1RbUdidHRvLXFEZGsxUzl2T0Z5M1dVdUw5YnR2UU9UQ2d3eUFXYmNKM29MX0gwREhpdmM3VUxCdVFkbWtRWm1JQkpBakpxanVDd2lZOE1GUkdTVjdaSGh5cTRIZWNuTU5HZjZUclNzTFpSZ3Y2dHR1c2tydjVrc0JBYm1FVGwyRlZ0X2R2cWwxRWJtbVAzanFaR3hIbVp3OXAxOXY1VzJ5cTc5RTB1djBuQ3ozd2Z5akRrazk0RFpGMVVJcDhjRHB6TUtwNFdWQzZXcnVrZHRnRVcxbno0QzA4dkZNODlQZUhKNFZkOEh0V3FFZ2JRUC02WkZ3a0pMZnlScS1OOXlEOXh3QjJMSGt5WUZmc0pCY1JRVVNCRko1aXB5Zzh5QzNEQ3lVUGZmU3VVc0VsR1l4eHZ1dE9taTN3UnRiRXFnUGh5QXZrWTF0ZUQ4NXJ3SmxLeS1vR3F4U2llckQ0U05XOS1mazZwWWtUeGVVcTVhdzJjM2VneGNfOWpBdVFZR3ZoRGVuTmZMeVZWZVp6Uk1VMHJManRpQTMxUXBjOVZpcw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 02 Dec 2026 16:27:53 GMT
- [輝達攜手SpaceX！法人點名2散熱廠搶太空水冷商機：目標價最高4000元 - 三立新聞](https://news.google.com/rss/articles/CBMiS0FVX3lxTE5iMm5haVRwcm10UVo0bkpCSENMMTJfXy1nZUdSNTlrVjFraTBXSldTbzE2OUlTU1ZiQUc1VThpNHBVMlZ1Qk02WmRVbw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 19:36:42 GMT
- [散熱股下一站是太空！奇鋐、雙鴻、富世達齊飆法人點名2大廠迎太空水冷商機：獲利還沒算進去- 上市櫃 - 旺得富理財網](https://news.google.com/rss/articles/CBMiakFVX3lxTE1aRlhpakJac3pkdUt6dFVEZ2pKYXJ6SGRBbXE5Vm9hWC11a3FoblpfQnpRRFhOZ2tKc0ZJODl2R1dmS05ZMm83QTU4WkJwRTYyOEdBb2xZTmdoOWlzSmRnQ0dDVkUxZWV6YUE?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 04:17:52 GMT

## 關稅與供應鏈轉移

摘要：關稅與供應鏈轉移 相關新聞集中在：輝達Rubin Ultra快接頭用量倍增，富世達、奇鋐液冷供應鏈受惠｜產業熱話｜豐雲學堂2026 年 12 月 - 永豐金證券；整理包／黃仁勳概念股笑了！輝達季度財報超預期 完整台廠供應鏈名單、潛在受惠股一次看 - 經濟日報；東協財經／台灣印度直航台商布局轉型從iPhone代工走向半導體供應鏈| 產經 - 中央社 CNA

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.24 | -26.42% | -31.80% | 150.57 | 228.38 | -34.07% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 3017 奇鋐 | 新聞直接提及 | +0.32 | +0.83% | +8.94% | 3,045.00 | 3,435.00 | -11.35% | 未明確 | 90.78 | 31.28 | 22.10B TWD / 34.35% | 2026-11-01 |
| AAPL 蘋果 | 產業/供應鏈推估 | 0.00 | +9.47% | +31.29% | 346.85 | 354.00 | -2.02% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2317 鴻海 | 產業/供應鏈推估 | 0.00 | +0.22% | +5.31% | 228.00 | 289.00 | -21.11% | 不適用 | 16.57 | 13.55 | 1305.32B TWD / 45.73% | 2026-11-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 2 篇新聞命中。 方向判斷命中詞：受惠。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 3017：新聞直接提及「奇鋐」，共 1 篇新聞命中。 方向判斷命中詞：受惠。
- AAPL：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 tariff, supply chain；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [輝達Rubin Ultra快接頭用量倍增，富世達、奇鋐液冷供應鏈受惠｜產業熱話｜豐雲學堂2026 年 12 月 - 永豐金證券](https://news.google.com/rss/articles/CBMiuwNBVV95cUxNdDBEZzlyUW5FN1o4NHJ2cEw0bG1RbUdidHRvLXFEZGsxUzl2T0Z5M1dVdUw5YnR2UU9UQ2d3eUFXYmNKM29MX0gwREhpdmM3VUxCdVFkbWtRWm1JQkpBakpxanVDd2lZOE1GUkdTVjdaSGh5cTRIZWNuTU5HZjZUclNzTFpSZ3Y2dHR1c2tydjVrc0JBYm1FVGwyRlZ0X2R2cWwxRWJtbVAzanFaR3hIbVp3OXAxOXY1VzJ5cTc5RTB1djBuQ3ozd2Z5akRrazk0RFpGMVVJcDhjRHB6TUtwNFdWQzZXcnVrZHRnRVcxbno0QzA4dkZNODlQZUhKNFZkOEh0V3FFZ2JRUC02WkZ3a0pMZnlScS1OOXlEOXh3QjJMSGt5WUZmc0pCY1JRVVNCRko1aXB5Zzh5QzNEQ3lVUGZmU3VVc0VsR1l4eHZ1dE9taTN3UnRiRXFnUGh5QXZrWTF0ZUQ4NXJ3SmxLeS1vR3F4U2llckQ0U05XOS1mazZwWWtUeGVVcTVhdzJjM2VneGNfOWpBdVFZR3ZoRGVuTmZMeVZWZVp6Uk1VMHJManRpQTMxUXBjOVZpcw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 02 Dec 2026 16:27:53 GMT
- [整理包／黃仁勳概念股笑了！輝達季度財報超預期 完整台廠供應鏈名單、潛在受惠股一次看 - 經濟日報](https://news.google.com/rss/articles/CBMiXEFVX3lxTFBQUlViSHpPeDVlY29yaHFNNE5NcVlUQnE3ZThTcXRGNHgxYTVPOVVTRDlaTDV6Zml5WEwxVHNSeGFDcnVHUHhRSW15SzNpU0dYVDU3dThWNEVCbkZI?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 02 Dec 2026 08:00:00 GMT
- [東協財經／台灣印度直航台商布局轉型從iPhone代工走向半導體供應鏈| 產經 - 中央社 CNA](https://news.google.com/rss/articles/CBMiXkFVX3lxTFA3YlNsY2ZfalZud0pETXBWaUk2SzNOMWVnLW43dW52VzF4Qjg4WjY5OHgyMXBnd0NqTGdmeTRWLThQMFRKVmtXREZSeHRWbW80TnNHcmU3MmU5TTRIemc?oc=5) - https://news.google.com/rss/search?q=site%3Acna.com.tw%20%E8%B2%A1%E7%B6%93%20OR%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 13:36:00 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：內外資掃貨508億 台股站上42,000點 後市盯三指標 | 市場焦點 | 證券 - 經濟日報；定期定額熱門股！台股主動式基金 贏家出列 - 經濟日報；台股反攻42,000點 主動式 ETF 績效超車大盤 - 經濟日報

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [內外資掃貨508億 台股站上42,000點 後市盯三指標 | 市場焦點 | 證券 - 經濟日報](https://news.google.com/rss/articles/CBMieEFVX3lxTE5obWQxeGFjeVN3bFhYbDN0VllDcFRYRW5JS3N1Y1NUX0VtSFdHVUxvRzVDdnFRNi1TU2NtdnlfM2c3VFE0LXdISVZKOWR3Q09vVkZZUVdqNThfdWZTRkpvTDJ0bHNndGRDd2h3dXc3NmxBa1puNzB6Sw?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 19:45:34 GMT
- [定期定額熱門股！台股主動式基金 贏家出列 - 經濟日報](https://news.google.com/rss/articles/CBMigAFBVV95cUxPNURRMVVLR3oyaXZJMnI0UTE0WUJIU3ZJb1dkaTNfR1ZSdHZWcnBKZ0tTVHp4ZjFqYXhCbzN6TjlyejI2cl9CTUE0aURSQXp3QW1wam5ldDdpb1NnSFoxMnctNEVvRTgtR093OXcyd1l4dDZuUG13SFcyT01VdVlKMdIBX0FVX3lxTE1DSkVLaXFTa0x1d3lkZF94WlljZnZjaWtLQmFKdk13NGJJUlNwbUktRWFOSkFFS3hKd1pLVElFVHhCQjBDQmZMclJrMmZEWTRkWHBRVTg2alZ3RjYzN280?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 17:18:10 GMT
- [台股反攻42,000點 主動式 ETF 績效超車大盤 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE56X2VmbFRFU1hMSUVZNEtOTXFXSXZuNVFnNDJkWC1CSjdMY0huNndEeFg4dkl2NGJka3lsdEg5TFRFdi10ZHdsbnY5dFRrRVRMUE43T28teWhpZ9IBX0FVX3lxTE96VFpXdlFCdE5YLWNaY0hDQ1c0ellLVUt5SDY1VnIzTHV4dlRYRVFZbWZEajh1RzJOWWJzdnBBRWl4dkNwVjJfUWRLc1BLcHZGcGpQZlJNRjk0NmoycGgw?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 16:50:48 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：統一投顧：台股2027先蹲後跳，上看5萬4千點 - 台股 - 新聞 - MoneyDJ；《台股盤後》開低走高 量縮收漲791點/重返42K - MoneyDJ；年底震盪加劇 凱基看好明年台股多頭持續-新聞內容-基金 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [統一投顧：台股2027先蹲後跳，上看5萬4千點 - 台股 - 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMiggFBVV95cUxNX2xSVndIcGtPdVp0aDlqWHBnanNUZ3ZZUGlDWGtqUmpfRVdkWUJUT093d1JtQ0pNUlJYYjhlYi1XcF9vbHYtQnRfeHdrbi1jbFV6cHJEd2JXTW1ZWDAtNWx4ZmNUT0NqMUNSZVp4WGJGS1gyalJEN2dNejdqamhDSGNn?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 07:21:00 GMT
- [《台股盤後》開低走高 量縮收漲791點/重返42K - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxNSnRqVk9BLVdHMkJabmZBVlUxZkRsZUxwZ0hMdGQtWjlHcElsYl9TZGpCZHl6eG9veWlSTFRNalk1RFZtRjNoRTA3MFlxbzF6a1N1eUJVV1hreXFHZkljeUZGZ2NMa2tSMHlyZmdGWElPd01XVTdpejd6TUV2alN3NzRRWUg2S1ZwTWxuVjQxdUJyQQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 07:36:00 GMT
- [年底震盪加劇 凱基看好明年台股多頭持續-新聞內容-基金 - MoneyDJ](https://news.google.com/rss/articles/CBMikAFBVV95cUxPXzgwU1pOVzZOVDNhb1RYZkkxNnhWVkhZVlIxWTdLbGtPTVlzZ1RZOGIzbE8zVHZjY1JtY3RZeHNoRXBhM0ZxQmhvVWRFVkpVWXdEYTlUU0NxX21odmU0RFZVZGxQWW4xM3NXb0JOYXQ4VHZ1R3BHOW5vVTIwY3pwekZVTEFqeU9ZRU5WdGJhOHI?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 03 Dec 2026 03:58:00 GMT

## 資料缺口與需人工確認

- Google News 財經來源抓取失敗：site:investing.com economic calendar OR CPI OR rate decision OR PMI OR GDP，原因：HTTP Error 429: Too Many Requests
- Google News 財經來源抓取失敗：site:nasdaq.com earnings OR dividend OR IPO OR split，原因：HTTP Error 429: Too Many Requests
- Google News 財經來源抓取失敗：site:reuters.com markets OR stocks OR earnings OR revenue OR semiconductor OR AI，原因：HTTP Error 429: Too Many Requests
- Google News 財經來源抓取失敗：site:technews.tw 半導體 OR AI OR 晶片 OR 先進封裝 OR 伺服器，原因：HTTP Error 429: Too Many Requests
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
