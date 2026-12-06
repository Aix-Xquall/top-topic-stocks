# 每日股市熱門話題分析 - 2026-12-06

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **AI 伺服器與資料中心**｜負向｜熱度 14｜市場確認 73.75｜同向 5/8
2. **新興題材：OpenAI**｜負向｜熱度 6｜市場確認 86.00｜同向 4/5
3. **記憶體與 HBM 供應鏈**｜中性｜熱度 4｜市場確認 N/A｜同向 0/0
4. **綜合市場情緒**｜正向｜熱度 40｜市場確認 0.00｜同向 0/2
5. **先進封裝與 CoPoS**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：0.06（樣本 27）
- 5日相關係數：-0.39（樣本 23）
- 同向比例：10/27

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| AI 伺服器與資料中心 | 73.75 | 5/8 | 2 | +10.22% | -2.76% |
| 新興題材：OpenAI | 86.00 | 4/5 | 1 | +14.31% | -32.70% |
| 記憶體與 HBM 供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 綜合市場情緒 | 0.00 | 0/2 | 2 | -19.81% | -16.25% |
| 先進封裝與 CoPoS | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | 0.00 | 1/8 | 6 | -11.63% | +11.63% |
| 關稅與供應鏈轉移 | 0.00 | 0/4 | 3 | -9.69% | -10.54% |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 相關性偏弱；應提高同向價格確認權重，降低泛 AI、泛半導體等寬標籤推估權重。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-12-06 | 0.06 | -0.39 | +37.04% | 27 |

## 歷史回測摘要

- 回測日期：2026-12-06
- 近5日 3日相關：0.40
- 近5日 5日相關：0.75
- 同向比例：+37.50%
- 權重狀態：已調整

- 方向準確度：+37.50%
- 信心排序準確度：0.40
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

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：Intel Is Up 45% in a Year. Doubling Its Server Chip Capacity Is “Still Not Enough.” Time to Buy? - TIKR.com；Intel (NASDAQ:INTC) Stock Plunges 7% as AI Sell-Off Overshadows Tesla Chipmaking Hopes - Stocks Down Under；有 AI 就不用再死記了？劍橋學者堅持要學生「背書」的理由是這個 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | -0.59 | -34.63% | +28.28% | 58.51 | 114.68 | -48.98% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| TSLA 特斯拉 | 新聞直接提及 | -0.21 | +2.71% | +11.60% | 410.65 | 456.56 | -10.06% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | -0.06 | -32.17% | -37.13% | 138.81 | 228.38 | -39.22% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | -0.06 | -4.16% | N/A | 451.14 | 516.10 | -12.59% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | -0.04 | -0.88% | +3.67% | 2,260.00 | 2,480.00 | -8.87% | 未明確 | 98.27 | 23.00 | 586.89B TWD / 59.71% | 2026-11-01 |
| MSFT 微軟 | 產業/供應鏈推估 | -0.04 | -11.29% | +14.58% | 450.00 | 507.29 | -11.29% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | -0.04 | -2.73% | -14.35% | 317.18 | 446.77 | -29.01% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | -0.02 | +1.40% | +12.65% | 579.00 | 703.00 | -17.64% | 背離 | 17.55 | 33.24 | 88.62B TWD / 47.13% | 2026-11-01 |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel、INTC」，共 2 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- TSLA：新聞直接提及「Tesla」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, artificial intelligence, GPU, datacenter；其中 5 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel Is Up 45% in a Year. Doubling Its Server Chip Capacity Is “Still Not Enough.” Time to Buy? - TIKR.com](https://news.google.com/rss/articles/CBMiyAFBVV95cUxQM0tvN0VwSUEtZ1NUblU2dXpOZmE3MnFTTFAwWUZOc3E5cFpoV0xHdmxYSEpiR0diSngybHpQcVRwNjVjemJnc2V1Szl5YmNUX2t4TWlPMm1kWTU5V3Z1TVNza01UM2ZZWEhYU2RTaGZOYm02MTltTlFZbFhaNUFteEFJU29XQU8wdktsdzlfUHFQOFJId3NlWHhYOTZLeldCMFJMTEJsckhfUjNEQWMzYmFFeTVtRjVWdk9KVUU4Ql9aRzRPM3RZeA?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sat, 05 Dec 2026 20:35:09 GMT
- [Intel (NASDAQ:INTC) Stock Plunges 7% as AI Sell-Off Overshadows Tesla Chipmaking Hopes - Stocks Down Under](https://news.google.com/rss/articles/CBMid0FVX3lxTE1DSzVyanRkRDVwNWFfb2tHblNHYXUwUkN6WDFRcThPTFNIU29hMjVWbVljS3NicnNFSG8xSVVXRDFod0hUYWxleUZpazNRMld6RFN6TFZYYkVZQWhIWjJtcW9GTG9CaUstaGk1R1JjMWg4dmNaV0RR?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 04 Dec 2026 23:23:09 GMT
- [有 AI 就不用再死記了？劍橋學者堅持要學生「背書」的理由是這個 - TechNews 科技新報](https://news.google.com/rss/articles/CBMinwFBVV95cUxQc1hRSHhjWjBjYjltaHlJMm9ySnBRUlR5VkJodGNha0pEeEVCNlpQVGdicW1qUlFhSld5anVBRk9tajh0TXZxUzZubnp5ZERMRnZ6SktCRWZUcm8tWlYxQnluU01HRVJCcmVhUzU4UjkwUUpRUEZFTEg1aHRBa3ViWUtoNDBvQ0JDWlVIZ3luVVUwb2lORnBQQ2ZUOG9IeTQ?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 06 Dec 2026 02:08:55 GMT

## 新興題材：OpenAI

摘要：新興題材：OpenAI 相關新聞集中在：Intel shares fall as OpenAI revenue concerns trigger semiconductor sell-off - Yahoo Finance；Elon Musk's Terafab Talked to Intel About Making Tesla AI Chips This Week. Today Intel Is Falling 7% as OpenAI's Revenue Report Hits Chip Stocks - 24/7 Wall St.；Intel (NASDAQ: INTC) stock falls 6% as OpenAI revenue concerns hit semiconductor shares - Beinsure

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MSFT 微軟 | 新聞直接提及 | -0.59 | -11.29% | +14.58% | 450.00 | 507.29 | -11.29% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | -0.58 | -34.63% | +28.28% | 58.51 | 114.68 | -48.98% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 新聞直接提及 | -0.51 | -24.16% | +76.32% | 727.08 | 971.00 | -25.12% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | -0.43 | -4.16% | N/A | 451.14 | 516.10 | -12.59% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| TSLA 特斯拉 | 新聞直接提及 | -0.21 | +2.71% | +11.60% | 410.65 | 456.56 | -10.06% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MSFT：新聞直接提及「OpenAI」，共 6 篇新聞命中。 方向判斷命中詞：fall, falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「Intel、INTC」，共 3 篇新聞命中。 方向判斷命中詞：fall, falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- MU：新聞直接提及「Micron」，共 2 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel shares fall as OpenAI revenue concerns trigger semiconductor sell-off - Yahoo Finance](https://news.google.com/rss/articles/CBMinAFBVV95cUxQT0dXZk42RE1WY1R0REdpMmdDX0xGR3hGZWdIbXRDSXp6Q1JlcnBfRmNKNFEwX2ZpZ21wR1JIbTlnVmNnckF5UDFNU2xiOEYxTDN1ZDJwTDhXeHNtX3RKdmpla1RiRkRRZjJiUHVGN0p0QUpEUVRMdnkwWFcwamc4UnYxRXFpM3lxNC1zcHM5eGZCeWhLTFdkR296Qi0?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 04 Dec 2026 15:24:00 GMT
- [Elon Musk's Terafab Talked to Intel About Making Tesla AI Chips This Week. Today Intel Is Falling 7% as OpenAI's Revenue Report Hits Chip Stocks - 24/7 Wall St.](https://news.google.com/rss/articles/CBMikgJBVV95cUxQSHNmRkxFZFB5azgyM2p6dnhFSVFVQXRpYmVnZ013RHpDYmJnUXM2YUloR3UzVExOLTRlNjFTbDdGc1JNeV8wdHNPUFJPa3dMN3dZNkI2N2J1eGduS0VDZWdmTFEwSTBGYzFZaTlrSm41VkdaTzNKUTFQVlBTNHF2YjF6UVQzdVFHZV9hRkhmRTVCLUc5Sm5Xb2VwVnJtck1vb2RqZ0dnSy1WRWFKNGF0TFdTRmpBUTF6bjd3YTI3UEhDN01qWnNUWVM1ZWExM21DX2hzMUEtcV9keDVNWkYza1RSeXF4a3duYi15ZnZTSENONk5HWmVBQW11VlR2ZEhWbms4MHBVNmszZjNiSmdTLUZB?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 04 Dec 2026 16:55:00 GMT
- [Intel (NASDAQ: INTC) stock falls 6% as OpenAI revenue concerns hit semiconductor shares - Beinsure](https://news.google.com/rss/articles/CBMinAFBVV95cUxQQ1V6TkJSWW1JLTlzQ29JQVJKeU1QM3AyV2s5SVFQRnlvZ0gtU3M0SDI0aF9TX0wtX2Y2eXR2THV1MFNPOWhPTHFFRU80WVp1MFppMUd3cWxqOVZ3SlRtTjZMeUNtQnU1ckphTFE4VFYtUUNKSWhzb280NEVJWFhBbzg3NkxRbnRTT0l0ZWFuTXpLdDFHc3FZSy1XeVA?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 04 Dec 2026 21:20:25 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：A 64-Year-Old Who Bought 1,000 Micron Shares at $234 Just Watched a Report on OpenAI's Revenue Send It Down 5%. Here's What's Left of His $493,000 Gain - 24/7 Wall St.；Goldman Sachs Says Micron's Pullback 'Creates a Tactical Entry Point.' Today the Stock Is Down 6% as OpenAI's Revenue Report Hits Memory Stocks - 24/7 Wall St.；Micron and Sandisk Can't Make AI Memory Chips Without This Equipment Company. Here's Why Its Stock Could Soar. - Yahoo Finance

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -24.16% | +76.32% | 727.08 | 971.00 | -25.12% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | 0.00 | +9.15% | +20.03% | 102.46 | 291.88 | -64.90% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| MSFT 微軟 | 新聞直接提及 | 0.00 | -11.29% | +14.58% | 450.00 | 507.29 | -11.29% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -32.17% | -37.13% | 138.81 | 228.38 | -39.22% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron」，共 4 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk」，共 2 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- MSFT：新聞直接提及「OpenAI」，共 2 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [A 64-Year-Old Who Bought 1,000 Micron Shares at $234 Just Watched a Report on OpenAI's Revenue Send It Down 5%. Here's What's Left of His $493,000 Gain - 24/7 Wall St.](https://news.google.com/rss/articles/CBMilAJBVV95cUxQOE5vaGx6RWJ1Si04Y1V4b0ZLNlhDRDRpSkUzRGRMSDNUSFl3RUdGclJNcVNVUm9kN3llSE1yYmhaV2F1MDR4RHFxLXJteG1KQnlqbWl2MTVEU2QwVmY0d3psRmRPT2xCX3VRX1B3cWdVaDBwMi1QTzJncTMzeEd1TWs5RFpJX0pYVnJQbm9CdF9vaWNkTEFJcjRPSWVnbEI3WUFESWVsR1c4dllqZ2ROb1FTeGR0ZGRCZWNJaXNUenNrOHdfbGwxUmdQeEVzc2oyX0JhRTNDeFN0cGZnMnp0SU42QXlYcVYxekRjVXlRbVk5ajVFN000LUotNm02d01rS3owdHdDWThGWVNjeGNyRmtNY2k?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 04 Dec 2026 18:52:00 GMT
- [Goldman Sachs Says Micron's Pullback 'Creates a Tactical Entry Point.' Today the Stock Is Down 6% as OpenAI's Revenue Report Hits Memory Stocks - 24/7 Wall St.](https://news.google.com/rss/articles/CBMijgJBVV95cUxONy0zcS1hUGFvd2JQUl80V2dYVmtwclZVZEpfRHRJZnhmNUlRSm5rS1U1enNBSlFfazAxSEpKdGpPSzVLalZRUGl0RWtFUkN5QVlNSUszTnRiNlpjLTQwVm5kUzBObW94ZGo5Z0k2T2g4a3lzelFybEdwVml2RTFvZ3Awd3FWVTFwSmNrTW0yV054eVRNekZYTDQxMWl4V3lLSzBUcXR0V2R4WWhFaVpkQ3V6VnphTmVybkZVNXhwMWpkMDEtdTJ2czNscXFPRHFzU0VWODJoeDk1ZVZqYWpzZVc3Z0RIODE2aGl3MGp4ZEt2dHZ0UjRiSXQ0dTRfeU9vc1BqVDFxRlRIaXJrT2c?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 04 Dec 2026 15:03:00 GMT
- [Micron and Sandisk Can't Make AI Memory Chips Without This Equipment Company. Here's Why Its Stock Could Soar. - Yahoo Finance](https://news.google.com/rss/articles/CBMimgFBVV95cUxOR1B2LUtLVDVJWnF6Q2hhdGhrbDRweE5vOVdGZ2VIbUJEOWtadkdDWEF3QlVNOWdvUXAwZmhRNTVNVjg5Z3BlQUxpN0hBczA4bXdOd0Z5bjNMQUs0TFQ3MWFoWFgxZTZPWjhyNTRLZ0lISDRrcjBILTZ4eHJQOVJpcFc2VXFMTk5sbXlIV1BKYzRFZTNRY00tNFhn?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sat, 05 Dec 2026 09:57:02 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：台股擂台／衛冕者「低調黑馬」陳奇琛 本周抱聯發科、新漢 | 台股擂台 | 證券 - 經濟日報；台股擂台／周冠軍「股市御錢術」楊育華 本周押華新科、台玻 - 經濟日報；台股擂台／挑戰者「統一 e 起發」陳立委 本周挑禾伸堂、達發 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.21 | -32.17% | -37.13% | 138.81 | 228.38 | -39.22% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2454 聯發科 | 新聞直接提及 | +0.21 | -7.45% | +4.62% | 3,850.00 | 4,920.00 | -21.75% | 背離 | 62.35 | 61.93 | 55.03B TWD / 5.77% | 2026-11-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2454：新聞直接提及「聯發科」，共 1 篇新聞命中。

### 主要來源

- [台股擂台／衛冕者「低調黑馬」陳奇琛 本周抱聯發科、新漢 | 台股擂台 | 證券 - 經濟日報](https://news.google.com/rss/articles/CBMiXEFVX3lxTE1ERl8za2NOZElvaWFNaEx0VVFZbXVmNk9ZSThQWkk5aVVTMkRwS0tkSDhlYXFQd0IwdUZlOVdrcm5GMmluMnp6MURHNHM0V004UWpkbFVnVUQ2WnZE?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 05 Dec 2026 15:02:10 GMT
- [台股擂台／周冠軍「股市御錢術」楊育華 本周押華新科、台玻 - 經濟日報](https://news.google.com/rss/articles/CBMiXEFVX3lxTE1OQlVaVlBHSU9wZTI1dWxsRVVQeURGdXB1RUV1STE3RkV0NXVLejdRZFM2NUVzMW42TS1oRVluXzdIY0dhN01lZlhXRFN1anE4aTdHNGd6UWxrRzhS?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 05 Dec 2026 15:04:52 GMT
- [台股擂台／挑戰者「統一 e 起發」陳立委 本周挑禾伸堂、達發 - 經濟日報](https://news.google.com/rss/articles/CBMiXEFVX3lxTE1ITFhib2Eyc0VhajBYNUhMeDR3SkJzUHRpX2tKXzRsQjZCVXpFUUtLUHA3U18ycGlzNVBfQzRDRW4tN2lmYWJ0MHZ5UGU1ZUdCMkxKeEdCb2kzOHZa?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 05 Dec 2026 15:00:28 GMT

## 先進封裝與 CoPoS

摘要：先進封裝與 CoPoS 相關新聞集中在：台積電委外代工，對先進封裝供應鏈有何影響？ - TechNews 科技新報；高盛點名2028 AI半導體投資方向！台積電先進封裝、ASIC、背面供電成新戰場 - 鉅亨網

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | 0.00 | -0.88% | +3.67% | 2,260.00 | 2,480.00 | -8.87% | 不適用 | 98.27 | 23.00 | 586.89B TWD / 59.71% | 2026-11-01 |
| 3711 日月光投控 | 產業/供應鏈推估 | 0.00 | +1.40% | +12.65% | 579.00 | 703.00 | -17.64% | 不適用 | 17.55 | 33.24 | 88.62B TWD / 47.13% | 2026-11-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 2 篇新聞命中。 同時符合主題標籤：advanced packaging, CoWoS, CoPoS, FOPLP。
- 3711：產業/供應鏈推估：公司標籤符合「先進封裝與 CoPoS」關鍵字 advanced packaging, CoPoS, FOPLP, panel-level packaging；其中 0 篇新聞出現相關標籤。

### 主要來源

- [台積電委外代工，對先進封裝供應鏈有何影響？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMimAFBVV95cUxQWk9wQmdhb3BuWmhBQ3U3TWZjLXRLUkt0WFY3ektJSVlUY2ZtWDFCQV9TRllHSl9qYURMa2owYlJVLXBYbE1kbHFNOXMyWl9hTVhzNTdNQVFBYkJvZUJSbWNkckR1azFkY2hUWVNWTGs3S1htOUtuVmVHZnQ0N3RDUGM2STdycFdkYnF5a0lsRWUxTV9TT1kwSg?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 05 Dec 2026 07:22:08 GMT
- [高盛點名2028 AI半導體投資方向！台積電先進封裝、ASIC、背面供電成新戰場 - 鉅亨網](https://news.google.com/rss/articles/CBMiT0FVX3lxTFB2TXRBZEdqbTFxMVB6MWZnYW1qci1EVktRNndmX0twWkNISDlISTljYXVpejVsdjBycnFIblQ0VHZiVEhBWFF6dnlISmhyUGM?oc=5) - Google News source discovery | 鉅亨網 Sun, 06 Dec 2026 02:00:05 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：Intel Is Up 45% in a Year. Doubling Its Server Chip Capacity Is “Still Not Enough.” Time to Buy? - TIKR.com；蕭副總統：台灣不只有半導體盼觀光展現軟實力| 政治 - 中央社 CNA；《半導體》台積電擴大美國投資亞利桑那第5座晶圓廠動土- 證券 - 工商時報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | +0.43 | -0.88% | +3.67% | 2,260.00 | 2,480.00 | -8.87% | 未明確 | 98.27 | 23.00 | 586.89B TWD / 59.71% | 2026-11-01 |
| INTC 英特爾 | 新聞直接提及 | +0.26 | -34.63% | +28.28% | 58.51 | 114.68 | -48.98% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2303 聯電 | 產業/供應鏈推估 | +0.02 | -3.48% | +4.57% | 91.50 | 164.50 | -44.38% | 背離 | 6.80 | 13.52 | 24.95B TWD / 17.50% | 2026-12-01 |
| NVDA 輝達 | 產業/供應鏈推估 | +0.01 | -32.17% | -37.13% | 138.81 | 228.38 | -39.22% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | +0.01 | -4.16% | N/A | 451.14 | 516.10 | -12.59% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | +0.01 | -24.16% | +76.32% | 727.08 | 971.00 | -25.12% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | +0.03 | +9.15% | +20.03% | 102.46 | 291.88 | -64.90% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | +0.01 | -2.73% | -14.35% | 317.18 | 446.77 | -29.01% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 2 篇新聞命中。 同時符合主題標籤：semiconductor, chip, foundry。 方向判斷命中詞：受惠, 擴大。
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2303：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, foundry, chip；其中 1 篇新聞出現相關標籤。

### 主要來源

- [Intel Is Up 45% in a Year. Doubling Its Server Chip Capacity Is “Still Not Enough.” Time to Buy? - TIKR.com](https://news.google.com/rss/articles/CBMiyAFBVV95cUxQM0tvN0VwSUEtZ1NUblU2dXpOZmE3MnFTTFAwWUZOc3E5cFpoV0xHdmxYSEpiR0diSngybHpQcVRwNjVjemJnc2V1Szl5YmNUX2t4TWlPMm1kWTU5V3Z1TVNza01UM2ZZWEhYU2RTaGZOYm02MTltTlFZbFhaNUFteEFJU29XQU8wdktsdzlfUHFQOFJId3NlWHhYOTZLeldCMFJMTEJsckhfUjNEQWMzYmFFeTVtRjVWdk9KVUU4Ql9aRzRPM3RZeA?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Sat, 05 Dec 2026 20:35:09 GMT
- [蕭副總統：台灣不只有半導體盼觀光展現軟實力| 政治 - 中央社 CNA](https://news.google.com/rss/articles/CBMiX0FVX3lxTE03RWhOc3JsU0ZpQ2hYNDFiZVhORk82LVVFWmpnWHlrYy1vN0JZZzNOekVKMF9BUnhObkhvd1VWd1FLTGtEaGZXNlByWFZVUURUcHpOQTBPejE0WldSa2g4?oc=5) - https://news.google.com/rss/search?q=site%3Acna.com.tw%20%E8%B2%A1%E7%B6%93%20OR%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 11:26:00 GMT
- [《半導體》台積電擴大美國投資亞利桑那第5座晶圓廠動土- 證券 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTFAtREtpSDNlOXhtcWpBS0M1RW5DSjdWa2FhV1JzS3JxUTA1cHEwN180UHZJZ3pVbktOaEg3U1dtQWYxc0t2TmxaZmNVdmN3T09rVjl0WVFMem1rcmNEYzZJ?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 06 Dec 2026 01:20:00 GMT

## 關稅與供應鏈轉移

摘要：關稅與供應鏈轉移 相關新聞集中在：美國封鎖境外算力！AI 新雲風暴來襲，台廠供應鏈如何接招？ - TechNews 科技新報；台積電委外代工，對先進封裝供應鏈有何影響？ - TechNews 科技新報；11月營收翻倍創高！「這檔CCL」M9切輝達、超微供應鏈 累漲41%炸約5萬張登量價王 - Yahoo股市

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2317 鴻海 | 新聞直接提及 | +0.23 | -1.55% | +1.83% | 223.00 | 289.00 | -22.84% | 背離 | 16.57 | 13.49 | 1260.80B TWD / 49.33% | 2026-12-01 |
| NVDA 輝達 | 新聞直接提及 | +0.21 | -32.17% | -37.13% | 138.81 | 228.38 | -39.22% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | +0.21 | -4.16% | N/A | 451.14 | 516.10 | -12.59% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | +0.32 | -0.88% | +3.67% | 2,260.00 | 2,480.00 | -8.87% | 未明確 | 98.27 | 23.00 | 586.89B TWD / 59.71% | 2026-11-01 |
| AAPL 蘋果 | 產業/供應鏈推估 | 0.00 | +9.16% | +30.92% | 345.87 | 354.00 | -2.30% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- 2317：新聞直接提及「鴻海」，共 1 篇新聞命中。 同時符合主題標籤：supply chain, tariff。
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。 方向判斷命中詞：創高。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：新聞直接提及「超微」，共 1 篇新聞命中。 方向判斷命中詞：創高。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [美國封鎖境外算力！AI 新雲風暴來襲，台廠供應鏈如何接招？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMinAFBVV95cUxNeThVeFhoQmV1Y2dzUFgxLXZFODlvYnVhd1dqWkJzTVV5SWdNTTQwQkg0S09UaW4xQ3NNOGNjZDNtUlBPV21aMXlraDJNd193ekZ0MkNIQjlycDRyZ1N2TWUtYW01MnhMOGFEYUJ5TElFSzA4eG9RUXlTVk92czM2UzczTWpuMnhrWXV3V0J5S2RINmMtUFZMRmRhUE0?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 06 Dec 2026 01:03:55 GMT
- [台積電委外代工，對先進封裝供應鏈有何影響？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMimAFBVV95cUxQWk9wQmdhb3BuWmhBQ3U3TWZjLXRLUkt0WFY3ektJSVlUY2ZtWDFCQV9TRllHSl9qYURMa2owYlJVLXBYbE1kbHFNOXMyWl9hTVhzNTdNQVFBYkJvZUJSbWNkckR1azFkY2hUWVNWTGs3S1htOUtuVmVHZnQ0N3RDUGM2STdycFdkYnF5a0lsRWUxTV9TT1kwSg?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 05 Dec 2026 07:22:08 GMT
- [11月營收翻倍創高！「這檔CCL」M9切輝達、超微供應鏈 累漲41%炸約5萬張登量價王 - Yahoo股市](https://news.google.com/rss/articles/CBMi0AJBVV95cUxPcktqQTZPdUF1cWozUXpNVUNqSFFrZVN5Sy13MmJoS01oU1RPaXFSM3pvUkQ0WEx5d2FvMlRkQ1VSWXBnTk9EZ05ROTBEa2gxX2dLZVpxZ0FwSVlsRVJCdVlwZ0RkQUJJWDNtdXFoQWlwRGpCRmZXMHF2bDJ3ai1jT3FaQjJEMjlVZnM4RjZ2QnlBTzVxejV6WGxCWkRsRnhvVkhLQkNKRUg4QS1VNXZob2x1a3pRUHNNWFY1U3lRZWVsbV9QVy1UWjZvaVY4YjFxb3ZJeHM5TTVZWlg1d0ZRYVRLYklRZDJfd3lwdHpYRmo3QlBsSFVEVF8xcHZoYWNNZnRseWEzUUQ4Q3RPa1ptQzdoTldPX0ZDdkhZOU9FWElkQzNma0ZXRWtHaVo3dUJ0YmZMcVhBSDRFeGRBZHM0Vk1PYlFjR1NUUE5XWnhHaFY?oc=5) - Google News source discovery | Yahoo 奇摩股市 Sun, 06 Dec 2026 01:07:32 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：《台股盤後》收跌1079點、失守41K；週K連二紅-新聞內容-基金 - MoneyDJ；康和-南崁 對 佳和(1449)個股 單一券商歷史明細 - MoneyDJ；個股相關新聞-5195.JP - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [《台股盤後》收跌1079點、失守41K；週K連二紅-新聞內容-基金 - MoneyDJ](https://news.google.com/rss/articles/CBMimAFBVV95cUxPdzViUkV0VGgtSHc1TTNhRmFhUGppT0FEb1B6S0lqaXdIRWx5MkJXc1lZcjgzUndkS2poOEI1bnRhUFNDMzdnMUVXa1dvNldGb3A0QTA2NUZCNm5MS1F2Zm4wVmdRaVAweUFnek1nTVFkWjU3SHN1VFg5YVlsMUxYSXk2VXBlM2tvQ2JXWU9aMlhTWEJnU3U5bg?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 04 Dec 2026 08:11:00 GMT
- [康和-南崁 對 佳和(1449)個股 單一券商歷史明細 - MoneyDJ](https://news.google.com/rss/articles/CBMilAFBVV95cUxPVTg2emR4TzRyM0hiNHpRbjlGb3lYRkJiWElhcFprdklBYW9OUVgwbksyb3VJM2hmSlV3X1FjN0lxUFYzQnFJSnF2dEMwWENpUXBpcURZeDRLcV9kMDgydmVuTWNYemh6RHk1MlBUdXdkbVlLZlo3TE1vRUZNR1o5VVNnWVlXWkFDVTYzZzZfaGlsWmM3?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 05 Dec 2026 11:45:50 GMT
- [個股相關新聞-5195.JP - MoneyDJ](https://news.google.com/rss/articles/CBMiakFVX3lxTE5kQzRiS2ZuVWFGWTNTTXp0MTREam5jZnlOOXV4UVFZUk1OY1hHU05IeTlzaWJBS2xEVzF6SXNoeFRsMGpMWGlLTUJrRndZc3ZOY2dUZ25Ya2VNTG9STHZSc1pXSjJYV3ZWZ2c?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 05 Dec 2026 17:45:07 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
