# 每日股市熱門話題分析 - 2027-01-02

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **AI 伺服器與資料中心**｜負向｜熱度 16｜市場確認 51.70｜同向 3/8
2. **半導體與晶片供應鏈**｜中性｜熱度 7｜市場確認 N/A｜同向 0/0
3. **散熱與液冷供應鏈**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
4. **新興題材：高階散熱**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
5. **關稅與供應鏈轉移**｜中性｜熱度 3｜市場確認 N/A｜同向 0/0

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：0.19（樣本 12）
- 5日相關係數：0.53（樣本 10）
- 同向比例：3/12

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| AI 伺服器與資料中心 | 51.70 | 3/8 | 4 | +8.48% | -2.62% |
| 半導體與晶片供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：高階散熱 | N/A | 0/0 | 0 | N/A | N/A |
| 關稅與供應鏈轉移 | N/A | 0/0 | 0 | N/A | N/A |
| 記憶體與 HBM 供應鏈 | 0.00 | 0/4 | 3 | -18.11% | +27.53% |
| 綜合市場情緒 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：台積法說 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價大致正相關；維持目前方法，優先擴充樣本與資料源。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-20 | -0.13 | 0.19 | +50.00% | 16 |
| 2026-12-21 | N/A | N/A | +100.00% | 1 |
| 2026-12-22 | -0.26 | -0.09 | +40.00% | 10 |
| 2026-12-23 | -0.05 | -0.26 | +29.17% | 24 |
| 2026-12-24 | -0.01 | -0.25 | +42.11% | 19 |
| 2026-12-25 | -0.32 | -0.47 | +16.67% | 12 |
| 2026-12-26 | 0.16 | 0.19 | +80.00% | 10 |
| 2026-12-27 | -0.14 | 0.36 | +33.33% | 18 |
| 2026-12-28 | -0.13 | 0.19 | +33.33% | 9 |
| 2026-12-29 | 0.27 | 0.05 | +50.00% | 22 |
| 2026-12-30 | 0.56 | -0.27 | +45.00% | 20 |
| 2026-12-31 | 0.96 | -0.74 | +100.00% | 3 |
| 2027-01-01 | 0.13 | 0.05 | +30.00% | 10 |
| 2027-01-02 | 0.19 | 0.53 | +25.00% | 12 |

## 歷史回測摘要

- 回測日期：2027-01-02
- 近5日 3日相關：0.52
- 近5日 5日相關：0.21
- 同向比例：+48.00%
- 權重狀態：已調整

- 方向準確度：+48.00%
- 信心排序準確度：0.52
- 診斷：正相關

調整原因：近 5 日信心分數與後續報酬呈正相關，提高市場確認、歷史題材與直接提及權重。；關鍵詞×公司後續樣本有效 3 筆，未達 30 筆，不調整樣本權重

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

摘要：AI 伺服器與資料中心 相關新聞集中在：INTC Stock Slides Overnight: Intel Sees Nvidia Taking AI Server CPU Share — But Bets AI Agents Could Double Its Opportunity - Stocktwits；Stock Market Today, Dec. 31: Nvidia Ends 2026 Down Amid AI Chip Probe Fallout - Nasdaq；AI 代理元年變資安噩夢！全球掀破千億美元併購潮，引爆 12 兆元防駭商機 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | -0.59 | -40.95% | -32.83% | 134.85 | 228.38 | -40.95% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | -0.56 | -37.97% | +21.73% | 55.52 | 114.68 | -51.59% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | -0.04 | -0.92% | N/A | 466.37 | 516.10 | -9.64% | 未明確 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | -0.03 | +1.42% | +4.12% | 2,150.00 | 2,480.00 | -13.31% | 背離 | 98.27 | 21.88 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | -0.04 | -9.85% | +16.44% | 457.31 | 507.29 | -9.85% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | -0.02 | +10.15% | -0.62% | 386.85 | 446.77 | -13.41% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | -0.02 | +2.61% | +2.92% | 511.00 | 703.00 | -27.31% | 背離 | 17.55 | 29.33 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | -0.02 | +7.63% | +6.55% | 3,740.00 | 4,920.00 | -23.98% | 背離 | 62.35 | 60.16 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA」，共 2 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。 方向判斷命中詞：衝擊。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。 方向判斷命中詞：衝擊。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, GPU, datacenter, AI server；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：衝擊。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [INTC Stock Slides Overnight: Intel Sees Nvidia Taking AI Server CPU Share — But Bets AI Agents Could Double Its Opportunity - Stocktwits](https://news.google.com/rss/articles/CBMi0gFBVV95cUxNTHp1ZWRQZ2p5ejlub2VBMUNuS3JBYWM1YnVRMGxwYnJpektsMndwVFZyemxsM21MUi14UjV2dFBQZnIzOVBrSUlRcFlUemRqaU9EcllSYjk5ekhuQmdVbjhrck9WNmlVOWFLNzljU0Via2JqLWJfQWRBNWp1OUFYWUJVOUV1eFFvSWVDODdXQ2E0cUZjU0pyM1l4WmxFZjVtSkN4WHplcS12Zk1NQzRJbGIzUGdzNGRPYWRWRXhDelRsTWh1WVIxUTF1elFaNDFNVnc?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 01 Jan 2027 15:26:17 GMT
- [Stock Market Today, Dec. 31: Nvidia Ends 2026 Down Amid AI Chip Probe Fallout - Nasdaq](https://news.google.com/rss/articles/CBMiqgFBVV95cUxPb25lZ0tXZHZfTHkwa2RENUlPZ1BpR3NzbXNULWR6TlRaYmV2UXh2TU1yV1R6djRETE5GZmpHVWxUaTZ5aHF2QmU0Um1kQUVxTUU3TFptQWxwWVRGZkZOcnpGdGJkSk52bkFoX3FualJJenB2bDZmR3JNWWlQNWVDdW1aY3YyU0NWemh2V0FfRjhVLU1kd2t5S2dCM3d1dDdVZXJQVUMtY1dOZw?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 31 Dec 2026 22:39:00 GMT
- [AI 代理元年變資安噩夢！全球掀破千億美元併購潮，引爆 12 兆元防駭商機 - TechNews 科技新報](https://news.google.com/rss/articles/CBMilwFBVV95cUxQWXZuNmJuOGhlcmxvaUJNbWN3c2kzS3JPZWNLeVV0ODV0TDBDSTBKbUNMeUc5UVY3NHJ1Vkp0U21tR2xEeHZVZ3VhYzUzZFdFQ2ptMG84QmpvOUxKUjNMaXpJNmdQMlRUQ3I4amx5UUlMWTBjZDRIb1ZlYmFGczN5ZlNFNHNqUFlCM05qRDlPMHdZc2ZfSGFR?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 02 Jan 2027 01:06:02 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：INTC Stock Slides Overnight: Intel Sees Nvidia Taking AI Server CPU Share — But Bets AI Agents Could Double Its Opportunity - Stocktwits；Stock Market Today, Dec. 31: Nvidia Ends 2026 Down Amid AI Chip Probe Fallout - Nasdaq；Cathie Wood's ARK Kept Adding Taiwan Semiconductor Shares in Late 2026. TSM Stock Jumped 13% for the Year, Then Slid 7% in December - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -40.95% | -32.83% | 134.85 | 228.38 | -40.95% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -37.97% | +21.73% | 55.52 | 114.68 | -51.59% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | 0.00 | +1.42% | +4.12% | 2,150.00 | 2,480.00 | -13.31% | 不適用 | 98.27 | 21.88 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | 0.00 | +1.72% | +1.10% | 83.00 | 164.50 | -49.54% | 不適用 | 6.80 | 12.26 | 24.95B TWD / 17.50% | 2026-12-01 |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | -0.92% | N/A | 466.37 | 516.10 | -9.64% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | 0.00 | -29.07% | +64.91% | 680.03 | 971.00 | -29.97% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | 0.00 | -4.48% | -4.06% | 83.77 | 291.88 | -71.30% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | +10.15% | -0.62% | 386.85 | 446.77 | -13.41% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA」，共 2 篇新聞命中。 同時符合主題標籤：semiconductor, chip。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：新聞直接提及「Taiwan Semiconductor」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip, foundry。

### 主要來源

- [INTC Stock Slides Overnight: Intel Sees Nvidia Taking AI Server CPU Share — But Bets AI Agents Could Double Its Opportunity - Stocktwits](https://news.google.com/rss/articles/CBMi0gFBVV95cUxNTHp1ZWRQZ2p5ejlub2VBMUNuS3JBYWM1YnVRMGxwYnJpektsMndwVFZyemxsM21MUi14UjV2dFBQZnIzOVBrSUlRcFlUemRqaU9EcllSYjk5ekhuQmdVbjhrck9WNmlVOWFLNzljU0Via2JqLWJfQWRBNWp1OUFYWUJVOUV1eFFvSWVDODdXQ2E0cUZjU0pyM1l4WmxFZjVtSkN4WHplcS12Zk1NQzRJbGIzUGdzNGRPYWRWRXhDelRsTWh1WVIxUTF1elFaNDFNVnc?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 01 Jan 2027 15:26:17 GMT
- [Stock Market Today, Dec. 31: Nvidia Ends 2026 Down Amid AI Chip Probe Fallout - Nasdaq](https://news.google.com/rss/articles/CBMiqgFBVV95cUxPb25lZ0tXZHZfTHkwa2RENUlPZ1BpR3NzbXNULWR6TlRaYmV2UXh2TU1yV1R6djRETE5GZmpHVWxUaTZ5aHF2QmU0Um1kQUVxTUU3TFptQWxwWVRGZkZOcnpGdGJkSk52bkFoX3FualJJenB2bDZmR3JNWWlQNWVDdW1aY3YyU0NWemh2V0FfRjhVLU1kd2t5S2dCM3d1dDdVZXJQVUMtY1dOZw?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 31 Dec 2026 22:39:00 GMT
- [Cathie Wood's ARK Kept Adding Taiwan Semiconductor Shares in Late 2026. TSM Stock Jumped 13% for the Year, Then Slid 7% in December - 24/7 Wall St.](https://news.google.com/rss/articles/CBMirgJBVV95cUxNazRGT2FncDNsc2lmVHhHZF9fNTZBbXNVWWJQM0RNaHB1ZEU3bFNhYUJDcVJsYkQ1b1hZbWhvUWZWOUFHLWV2RVBvTDVTdXI3dnotV3pPeWlJMTJLbTJBdTdKeGc2X0FWT0ltZjNBc19hUFRVdXRvenVCX195dXpsdkY2V3dlZEQ1NGxCZ3NxSlpMbmtjdVBvY2tUYmhYenV1a1h5NWtUZk5HWDFhT09HXzdQX043LXpoYWJabmt6bGE0UlhPYmNHaGJjOFlsYW55elR4MnBCSk1RTGtHOHA0T04xd1p4M05JbzI4ZUNKTDZaUEdSQTFhZ0JaWmRGRk5fdzR1TEdlNFhqRlVsV3hzRG96ZGRFemNSNDFrX0FkSVNMaWxYVmNDZWl1WWlhUQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 01 Jan 2027 15:05:00 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：股海自由行／先進製程、資安、高階散熱 可留意 | 證券達人 | 證券 - 經濟日報；【PRIME產業拆解 1211】AI散熱兩條主線：地面液冷與太空｜豐雲學堂 2026 年 12 月 - 永豐金證券

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -2.05% | +12.77% | 2,385.00 | 3,435.00 | -30.57% | 不適用 | 90.78 | 26.37 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「散熱」，共 2 篇新聞命中。 同時符合主題標籤：thermal。

### 主要來源

- [股海自由行／先進製程、資安、高階散熱 可留意 | 證券達人 | 證券 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTFB4cVAzWkxYRDEyd0R6VUhEVnduTUgwQjVuMHpxaEs4b3BwQ0h5a05wNzhWdFRFdVVEbDJ2eGdJLWFMbzhSR3ZBU0lvZzRqQUJsTjFNOXFXNl90dw?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 01 Jan 2027 19:31:00 GMT
- [【PRIME產業拆解 1211】AI散熱兩條主線：地面液冷與太空｜豐雲學堂 2026 年 12 月 - 永豐金證券](https://news.google.com/rss/articles/CBMi6wJBVV95cUxPR2t6M1VqZFlwYnNEbEhYUlQyaVpRWWpDT1M3M1ljdHJnNGlzYmFnSWtKampQTjZZV0ZuTDBmM3ZIMEo4OXBoVlgtS2ItUEJxOGM4djVrcW00QWJuUmhRT2ZRQ2cxaTVEcEFxaFFOWGxoLWR1TkFCVWtUQThiQVBBRXRCMThfV1FPbDB2cHlBaHZmTWVhMGExNU9jczNDemRMV2oxbTlMczdrVkNQUFEwX2J5ZTM1YTV6R3lrRVdUNGRwN3ZMX0lUbG1YY0wxcFhBWm1sa1R5ZG1qZWtFZ0tQdEEwcE9QS05MWlczSVM0UU53QWFNRGFiXzBiUE5WcWFWUjNWMTdOVmtpZmpDd1BvRExJUFc4NG9qYlItZGhNNDh3andRRGlvNzM5VXc4SW9iVEFBTUQ4LXJjbTlsUURpTkItdHR3dmRWT0RfQktSWkZUT0U1ZmJSNHNyZmhEZ1ByRTNjNjFtMU9wOFE?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 31 Dec 2026 16:10:01 GMT

## 新興題材：高階散熱

摘要：新興題材：高階散熱 相關新聞集中在：股海自由行／先進製程、資安、高階散熱 可留意 | 證券達人 | 證券 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -2.05% | +12.77% | 2,385.00 | 3,435.00 | -30.57% | 不適用 | 90.78 | 26.37 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「散熱」，共 1 篇新聞命中。

### 主要來源

- [股海自由行／先進製程、資安、高階散熱 可留意 | 證券達人 | 證券 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTFB4cVAzWkxYRDEyd0R6VUhEVnduTUgwQjVuMHpxaEs4b3BwQ0h5a05wNzhWdFRFdVVEbDJ2eGdJLWFMbzhSR3ZBU0lvZzRqQUJsTjFNOXFXNl90dw?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 01 Jan 2027 19:31:00 GMT

## 關稅與供應鏈轉移

摘要：關稅與供應鏈轉移 相關新聞集中在：Copper prices jump the most since July 2025 after Trump’s 15% tariff - CNBC；~ 1 ~ 「上櫃電子供應鏈動能指數」12 月 14 日正式發布，掌握供應鏈、再創新動能！ 櫃買中心與臺 - 證券櫃檯買賣中心；美股封關日創十年最差 油價飆破80美元與銅關稅夾擊 - Yahoo股市

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| AAPL 蘋果 | 產業/供應鏈推估 | 0.00 | +6.46% | +27.69% | 337.33 | 354.00 | -4.71% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2317 鴻海 | 產業/供應鏈推估 | 0.00 | +0.67% | +2.28% | 224.50 | 289.00 | -22.32% | 不適用 | 16.57 | 13.58 | 1260.80B TWD / 49.33% | 2026-12-01 |

關聯理由（前 3）：
- AAPL：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 tariff, supply chain；其中 1 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2317：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 supply chain, tariff；其中 1 篇新聞出現相關標籤。

### 主要來源

- [Copper prices jump the most since July 2025 after Trump’s 15% tariff - CNBC](https://news.google.com/rss/articles/CBMicEFVX3lxTFAyblBzTS1ycnBSUHFMZ3g4aXBLS2NySU4xeW4xbHZMOGtaSW5DUk1OdkVUeGZINzVPN1hta0NYbm45Z3lqUDdWX2kxQ3g4UFBSeUNzOG9UVWRsUkt5Rnoyam5CSkhjM1ZaNVdVeDVxaWLSAXZBVV95cUxOWmdpdXdCZmVCZUJSam1wRWhyam84U3N3eDNxT0plbG9qZmwzRTZScTFxWHN3dENEX2hzTXdKSy1SLTdTMUVwaWJKY2MwMFhVWmNUQWI0anhjWFY4eHJIekhYY2dpcndwUjhGM3N4Zko5OXBFOFZR?oc=5) - https://news.google.com/rss/search?q=site%3Acnbc.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 31 Dec 2026 12:52:18 GMT
- [~ 1 ~ 「上櫃電子供應鏈動能指數」12 月 14 日正式發布，掌握供應鏈、再創新動能！ 櫃買中心與臺 - 證券櫃檯買賣中心](https://news.google.com/rss/articles/CBMijgFBVV95cUxOUEhaWnRoSXZyVTRvX2RzS1JFR21uMXBDWnlrMjJEc1hFMW9nZFhubXVVWE9ESnVOVlo3a2ZDS0lzZzFsc3F2WG1KUlpWRnoyNkFLYzFBcDBzcGJoS3U1VzJLYnlyMVZUQVMzYWkyZnlJZEltbWdxWlI3UndBQjdTWURVcmtVWndkeTg2T1pB?oc=5) - Google News source discovery | TPEx Thu, 31 Dec 2026 01:39:21 GMT
- [美股封關日創十年最差 油價飆破80美元與銅關稅夾擊 - Yahoo股市](https://news.google.com/rss/articles/CBMi5wJBVV95cUxQV0lmN2JYejc2WUJMeXZNSHB3aUpfakVJTFRyQ3lpanRzOE9ZV20zRGZwWFVieFVucnNiMGpYdEJuYlFYNFFzLVZ1TWpRdXRPTjVWbmxSdXdwZ2h0SzZmdzF6QUd4Qkp0NEJPMGFXQ19zWjNZSFQxYjBBVDc0M3JRbFNrU1poZmVTTDNmZ0tkMnJfbmF5SF9faFU1MFpSOVNnWTdYRGVPS3ZqeUMyOVoxTDRERzhLVFk4NlpacDZEb2lnMEhSN0dHcG4wS2pud21tTWFYU29pT2JOcjBzS2lKdlFaRE9tTFhKMWN5RjFOcnhRa0IweGdIb1JJcUtlRUN1VUVsZ0NKa0d2RE1SRWxDTGlWQXpfRko0ek5HNzRHUE5iVWY3RzRMakVwcFdYLTBPZm82blptRW1LWjFQVnczYW1McUY3cTZVWEZId0xqQ19LNnNWdmE1amYzWGFBRnpRM3h0aWxXUQ?oc=5) - Google News source discovery | Yahoo 奇摩股市 Fri, 01 Jan 2027 23:39:54 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：INTC, AMD, MU, SNDK: US Chip Stocks Rebound After Worst Week Since March - Stocktwits；Micron vs. Sandisk: Which Stock Could Win Big as the AI Memory Boom Faces a Major Test in 2027? - Nasdaq；Micron Surged 139% in 2026 as AI Demand Delivered Record Revenue and Sold Out Its High-Bandwidth Memory for 2027 - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | +0.29 | -29.07% | +64.91% | 680.03 | 971.00 | -29.97% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | +0.29 | -4.48% | -4.06% | 83.77 | 291.88 | -71.30% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | +0.32 | -0.92% | N/A | 466.37 | 516.10 | -9.64% | 未明確 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | +0.21 | -37.97% | +21.73% | 55.52 | 114.68 | -51.59% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -40.95% | -32.83% | 134.85 | 228.38 | -40.95% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「MU、Micron」，共 6 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：surged, sold out。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SNDK、SanDisk」，共 4 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：surged, sold out。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [INTC, AMD, MU, SNDK: US Chip Stocks Rebound After Worst Week Since March - Stocktwits](https://news.google.com/rss/articles/CBMizAFBVV95cUxNM2ZLdF9kOWJhRmFyWWIxWXVWVmxPaXdQR3lSbGJMXzhoMHNfbVB2a2VDVlNBSkwtTGRTZVZ4X19wWUp1bmZNdmFFN2UyUmYxSkprYVpDVmhsMF9mTnhWQms0U2ROQ0owR3BmNmIxRjFYWk5JRHFIYjF2WlpwakpnZTU0eGpqcTNncW14dzNTUEVXMDNPU2VDV2tqTkJsbkFkTUlXdG1QUWQxNXhLbU5EQUZLVFVraEF1akZtUVFiWElwQmZWcGVraklveng?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 01 Jan 2027 04:14:25 GMT
- [Micron vs. Sandisk: Which Stock Could Win Big as the AI Memory Boom Faces a Major Test in 2027? - Nasdaq](https://news.google.com/rss/articles/CBMisgFBVV95cUxNTzcza0lkMngtZ2k2UXF1NkNmd1lIdzh4TUlDZVRiM1hoQTFnaVAxWkI1c1U3ekk3SnpZb0hROUlaTHQ4cjRpVHZpUHBUT0VtQmdLNC1jX2F3enZma2xLcHMtdlEzQU1obHBqNWNwWHR6VzJrR1U1di1DY3AzaV8wWWJGeWRjS28xRE41Tml6S0QwNVJHdmttWDBXVlpFZktWZ1pZbnUxdmdGTFZJLVpUVk1n?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 01 Jan 2027 11:11:00 GMT
- [Micron Surged 139% in 2026 as AI Demand Delivered Record Revenue and Sold Out Its High-Bandwidth Memory for 2027 - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi6wFBVV95cUxNbXdmMi1zQzhnZGswbWw3QmdScWdfSm9jbWE0R0RPV0paOVUtNXJCTmhYYmY2TFZCcGY3Wk1KZEV0OEo2SHdsbGF6VVM5YmdTNGJSUWVmTkRmUE53NldVcTJsTEw4X2FXUEU3dldDekZodHV1R1JFdEwyVTdqdjI4ZU1ZSVlwU1ZzYkFlSi16YWhRZTd1R0FFRW5rR2d6T3BqVnEwdURYWWtuLUVROHZmVUpMWlJzX0FkUDM5T25qa3pXX0Y4MnVWQ1RBTGQtZ1pmb2pfRVF3Q191YXM4RTJEYi1DeVY1NzZJQjQw?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 01 Jan 2027 16:07:00 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：理財行事曆-台股 - MoneyDJ理財網；《台股盤後》收跌240點/失守39K；季K終止連六紅/全年漲34% - MoneyDJ理財網；同業股價表現-生技醫療保健-生理檢測器材-台股-MoneyDJ理財網 - MoneyDJ理財網

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [理財行事曆-台股 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMiekFVX3lxTFBSbnNpeEJQNUl5UjJkRlNMbmU5YzdPRVpSRFlJcmR0N0hEZEJ0VHhTb3RSNDJLN3JlaGV2WndZTF9UakJQT1A0dmg2QXdxSi1IZzdJUVcwbERnazFLc3VGeTRlZmI2YUNLMUk5MXNNam5CWWVDVkZkQjdB?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 01 Jan 2027 08:02:53 GMT
- [《台股盤後》收跌240點/失守39K；季K終止連六紅/全年漲34% - MoneyDJ理財網](https://news.google.com/rss/articles/CBMidkFVX3lxTFBrdmdKWTB1Z0xFdDkyOU9nS2pPOHQzVWdIUXhFZjJ0UFI4ajhUSVhxYlpTa3pRdkY4Y2VTQktTa1d6TUVWeUtmUzdlSXRUU2k2eFVvc001WllKWGlEZUhrR2wwbFduYTI3ekFQb0hsYzRlN3p1OWc?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 01 Jan 2027 00:22:16 GMT
- [同業股價表現-生技醫療保健-生理檢測器材-台股-MoneyDJ理財網 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMiY0FVX3lxTFBXSVBvUFNFZkVJWmg3bmdTbXNDZG52cGZZWk9mTEZwLUh6VnZlLVVPVXBNc3NCZ0Q1aTh0Z3VYZWxyaE5zTTBZb3ZqS3Z4MlBrZnpyUkYtT2dLTWRfRVdyVEswNA?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 01 Jan 2027 10:43:25 GMT

## 新興題材：台積法說

摘要：新興題材：台積法說 相關新聞集中在：台積法說會法人推演三情境 台股最佳攻44K、最差恐下探35K - 經濟日報

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [台積法說會法人推演三情境 台股最佳攻44K、最差恐下探35K - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1YWjFaUXJKS3d2TlBYMDlhUWZ3M29qa0x0Vk1EQTVhUEUxaDY0RmdQRXUzMFVnQkNEdzRQcWludTVzdjR4Z29RdTNIWDJ3dl9ocnRhZ2R6ZHJ5d9IBX0FVX3lxTE1VbmUtMjQ5S1doOXRMeDI5Wm01NFpvZE54WF9MQk5ZMEFaaDU0emZRT3UwSFR5T1k2ZHROQWhlNFRNNDF2dFU0Z1k2WEpibTR2RWMtVDJuY1RVejluclNV?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 01 Jan 2027 19:29:19 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
