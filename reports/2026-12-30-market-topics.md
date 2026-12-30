# 每日股市熱門話題分析 - 2026-12-30

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **散熱與液冷供應鏈**｜正向｜熱度 3｜市場確認 100.00｜同向 1/1
2. **新興題材：TrendForce**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
3. **新興題材：HBM4E**｜負向｜熱度 1｜市場確認 100.00｜同向 1/1
4. **記憶體與 HBM 供應鏈**｜負向｜熱度 4｜市場確認 65.00｜同向 1/2
5. **AI 伺服器與資料中心**｜負向｜熱度 17｜市場確認 41.18｜同向 3/8

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：0.56（樣本 20）
- 5日相關係數：-0.27（樣本 18）
- 同向比例：9/20

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 散熱與液冷供應鏈 | 100.00 | 1/1 | 0 | +18.68% | +1.01% |
| 新興題材：TrendForce | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：HBM4E | 100.00 | 1/1 | 0 | +25.70% | -72.75% |
| 記憶體與 HBM 供應鏈 | 65.00 | 1/2 | 1 | +12.06% | -33.88% |
| AI 伺服器與資料中心 | 41.18 | 3/8 | 5 | +4.98% | -0.42% |
| 新興題材：BigGo | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | 49.17 | 3/8 | 5 | +7.64% | -8.28% |
| 綜合市場情緒 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價大致正相關；維持目前方法，優先擴充樣本與資料源。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-17 | -0.18 | 0.31 | +28.57% | 21 |
| 2026-12-18 | -0.40 | -0.02 | +59.09% | 22 |
| 2026-12-19 | -0.11 | 0.09 | +50.00% | 20 |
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

## 歷史回測摘要

- 回測日期：2026-12-30
- 近5日 3日相關：-0.27
- 近5日 5日相關：-0.34
- 同向比例：+50.00%
- 權重狀態：未調整

- 方向準確度：+50.00%
- 信心排序準確度：-0.27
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

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：規格升級健策、奇鋐權證看旺- 日報 - 工商時報；小摩高喊目標價9500元！「散熱大廠」EPS預期大賺35股本 GPU、ASIC逐步放量挹注獲利 - FTNN 新聞網；碩通散熱(股)公司於115年12月29日送件申請股票於臺灣創新板(tib-創)上市 - TWSE 臺灣證券交易所

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | +0.57 | +18.68% | +1.01% | 2,435.00 | 3,435.00 | -29.11% | 同向 | 90.78 | 27.75 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐、散熱」，共 3 篇新聞命中。 同時符合主題標籤：thermal。 方向判斷命中詞：放量, 升級。

### 主要來源

- [規格升級健策、奇鋐權證看旺- 日報 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBMV2FxVTJCQVdDT3Bqd256VHFDV3dPdXRZcUZ5OGFJTE4zZ2JoUFNpRDJJOTR5aXdFYlRlekNjRXVtUUpOSzAwb0lxajdjWkpQaGk3MVRWRVFlT1hiT1lz?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 28 Dec 2026 19:00:00 GMT
- [小摩高喊目標價9500元！「散熱大廠」EPS預期大賺35股本 GPU、ASIC逐步放量挹注獲利 - FTNN 新聞網](https://news.google.com/rss/articles/CBMiS0FVX3lxTE9VWHBkSktkcDVoWTdiLTFydlpsaHpoUEFHa3BzQ09KWW5QTDBidWlKRWdRLWZ5SFhNbkZtazN6RXBRRnY2UzVWUVhOQQ?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 28 Dec 2026 01:30:00 GMT
- [碩通散熱(股)公司於115年12月29日送件申請股票於臺灣創新板(tib-創)上市 - TWSE 臺灣證券交易所](https://news.google.com/rss/articles/CBMinwFBVV95cUxNWkUxdWJNdEQ4UnA3OEJ3c0E3SmpsWUtuM1FtUjZoVWJBOWsxQkE5bWs2T1MzLXRwODZFRTFDdWVDd0ZjQ2VhYkV2WTczUDRqZUpUZkd6VW8tTFczX1l5RnNnb0cwTXphQ2hUSlF5NU81YnFXS2ZCVUREWU96NWxVQi0wVmlDMzUtaTI0dGVadS1YSmxhWVAwRWE3RFVYMjg?oc=5) - Google News source discovery | TWSE Tue, 29 Dec 2026 14:24:25 GMT

## 新興題材：TrendForce

摘要：新興題材：TrendForce 相關新聞集中在：MU, SNDK, WDC, SKHY In Focus: AI Memory Holds Firm, Consumer Demand Weakens — TrendForce Flags NAND Oversupply in 2027 - TradingView

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -25.70% | +72.75% | 712.35 | 971.00 | -26.64% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | 0.00 | +1.58% | -5.00% | 87.70 | 291.88 | -69.95% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「MU」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SNDK」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。

### 主要來源

- [MU, SNDK, WDC, SKHY In Focus: AI Memory Holds Firm, Consumer Demand Weakens — TrendForce Flags NAND Oversupply in 2027 - TradingView](https://news.google.com/rss/articles/CBMiggJBVV95cUxQV1VRX3ZIalphUU5Qd2ZZTHhBS3RRQkwtY0Z3U1p0RWFDMm5Vd29aSDFqaDdMbU1RdVMtaEdkUFo5V0RwYUxiUGx2WXpIOG1haDJSVk1fcWpVSGVvVXRyRldneWdVQXN3bFl1UnhvUV9ZMkkxN2ZXTXNjc2FUaGM5UXB3NFVvbzRtdHExOUVWMEN3M085UlpZRGVHVWNDV1k3ZzVuQUQ2M0ZjME0wZk02bFZQSmFCNmhJeHdEY0hTcDJDZEZYd055ajhYU0pRR1hiU1NQMzh5TGg0X0gzeWJMYWlqVjE2ZFo0ckJnN0JRWmthRmdCNGF0NHh2U3lRMHFqZlE?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 29 Dec 2026 09:00:53 GMT

## 新興題材：HBM4E

摘要：新興題材：HBM4E 相關新聞集中在：SK Hynix Falls 4% Despite Starting Mass Production of Its Next-Generation HBM4E Memory Chip Ahead of Schedule as Chip Stocks Slide - The Globe and Mail

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | -0.42 | -25.70% | +72.75% | 712.35 | 971.00 | -26.64% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「memory」，共 1 篇新聞命中。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [SK Hynix Falls 4% Despite Starting Mass Production of Its Next-Generation HBM4E Memory Chip Ahead of Schedule as Chip Stocks Slide - The Globe and Mail](https://news.google.com/rss/articles/CBMiugJBVV95cUxPQ0dNMl9UTGJLSDlFbGM4SEhsczJ5WEVHUWd4TkdCMGJpVUlpcjRuVnU2RmxTU0hhdXZDU0czd2FpdzVtNTJFcHlLdHFFLUNPSjhYSjhQbGZrT2tFdzhCT202TDNfdmNmMWN1S3kyWUp2NktWeWZoQWI0WWJWd0tXN1BEbDdqcTVJZjFKWEN0MllBeGMyd2tRYnhiZzY2emVvNTViTzM1TTBxaG80cWs2dENMMlpDV0p2b3ZnY2NtVGVTWkhuQnZUSVU5QWtSQ0FzYk5uZ1VJV1JRNFZ5RFg1Y0Y2R1p3UXZnS1dEeVNmbXRNa3VLUG5VRjE4UV9faFN1aUN2RFVJM28wRWlheTNMOERNTXI2emZJRElSc252cTF3d1ZxQTZ1YVBSdTJlNF9QY0dWRGV6WkxhZw?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 28 Dec 2026 15:06:02 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：SanDisk Is Down 11% in a Week as Memory Stocks Slide but Still Up 190% This Year. What Will It Take to Get SNDK Stock Back to $95? - 24/7 Wall St.；MU, SNDK, WDC, SKHY In Focus: AI Memory Holds Firm, Consumer Demand Weakens — TrendForce Flags NAND Oversupply in 2027 - TradingView；SK Hynix Falls 4% Despite Starting Mass Production of Its Next-Generation HBM4E Memory Chip Ahead of Schedule as Chip Stocks Slide - The Globe and Mail

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | -0.57 | -25.70% | +72.75% | 712.35 | 971.00 | -26.64% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | -0.28 | +1.58% | -5.00% | 87.70 | 291.88 | -69.95% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -31.53% | -36.54% | 140.11 | 228.38 | -38.65% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「memory、MU、美光」，共 4 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SNDK」，共 2 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 HBM；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [SanDisk Is Down 11% in a Week as Memory Stocks Slide but Still Up 190% This Year. What Will It Take to Get SNDK Stock Back to $95? - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi_gFBVV95cUxPd0x5Uk5WVVc1aWEtTUV3UFFrNWxCaXNUdTc0RUpDZmxLWDkzRjZBZXFrMkN0bEJJX05nM1k1b3FaN05RR2hFM052MmFZUDFQR2tsWERRYmlEb1l3V3Zqb05XanMtRE5IYThCbEF4UFdRT0lwQzJwaXFiMFRxLXQ5YVBrVTlkMzNRZ1ZXZGNoblVBVmpDMHA3TU0zSHZ5bGtHQTdJLXlRMlNqaHh4SUZlcEhjWVd3Ykx6M1NOZWhxcTFaRl84NHFiRXFxSUxaejBrdlRhRDR5c2RpeGJTem9vM0hJSHBUTzZmMURjLUZLbWJCNzRSM3JWYXlIdm1kZw?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 28 Dec 2026 16:49:00 GMT
- [MU, SNDK, WDC, SKHY In Focus: AI Memory Holds Firm, Consumer Demand Weakens — TrendForce Flags NAND Oversupply in 2027 - TradingView](https://news.google.com/rss/articles/CBMiggJBVV95cUxQV1VRX3ZIalphUU5Qd2ZZTHhBS3RRQkwtY0Z3U1p0RWFDMm5Vd29aSDFqaDdMbU1RdVMtaEdkUFo5V0RwYUxiUGx2WXpIOG1haDJSVk1fcWpVSGVvVXRyRldneWdVQXN3bFl1UnhvUV9ZMkkxN2ZXTXNjc2FUaGM5UXB3NFVvbzRtdHExOUVWMEN3M085UlpZRGVHVWNDV1k3ZzVuQUQ2M0ZjME0wZk02bFZQSmFCNmhJeHdEY0hTcDJDZEZYd055ajhYU0pRR1hiU1NQMzh5TGg0X0gzeWJMYWlqVjE2ZFo0ckJnN0JRWmthRmdCNGF0NHh2U3lRMHFqZlE?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 29 Dec 2026 09:00:53 GMT
- [SK Hynix Falls 4% Despite Starting Mass Production of Its Next-Generation HBM4E Memory Chip Ahead of Schedule as Chip Stocks Slide - The Globe and Mail](https://news.google.com/rss/articles/CBMiugJBVV95cUxPQ0dNMl9UTGJLSDlFbGM4SEhsczJ5WEVHUWd4TkdCMGJpVUlpcjRuVnU2RmxTU0hhdXZDU0czd2FpdzVtNTJFcHlLdHFFLUNPSjhYSjhQbGZrT2tFdzhCT202TDNfdmNmMWN1S3kyWUp2NktWeWZoQWI0WWJWd0tXN1BEbDdqcTVJZjFKWEN0MllBeGMyd2tRYnhiZzY2emVvNTViTzM1TTBxaG80cWs2dENMMlpDV0p2b3ZnY2NtVGVTWkhuQnZUSVU5QWtSQ0FzYk5uZ1VJV1JRNFZ5RFg1Y0Y2R1p3UXZnS1dEeVNmbXRNa3VLUG5VRjE4UV9faFN1aUN2RFVJM28wRWlheTNMOERNTXI2emZJRElSc252cTF3d1ZxQTZ1YVBSdTJlNF9QY0dWRGV6WkxhZw?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 28 Dec 2026 15:06:02 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：AMD Stock Is Up 125% in 2026, and a New AI Agent Test Hands It Another Win Over Intel - 24/7 Wall St.；Intel Stock Falls as China AI Chip Law Threatens a $22 Billion Opportunity: What Is Next for INTC Shares? - International Business Times Australia；Intel’s New AI Chip Has 2 Million China Orders—Here’s What Actually Matters - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | -0.57 | -35.76% | +26.07% | 57.50 | 114.68 | -49.86% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | -0.28 | +1.32% | N/A | 476.95 | 516.10 | -7.59% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 新聞直接提及 | -0.54 | -31.53% | -36.54% | 140.11 | 228.38 | -38.65% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | -0.03 | +3.63% | -2.51% | 2,140.00 | 2,480.00 | -13.71% | 背離 | 98.27 | 21.78 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | -0.04 | -8.96% | +17.59% | 461.84 | 507.29 | -8.96% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | -0.02 | +22.05% | +7.46% | 397.98 | 446.77 | -10.92% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | -0.02 | +4.73% | -5.11% | 507.00 | 703.00 | -27.88% | 背離 | 17.55 | 29.85 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | -0.02 | +4.70% | -4.05% | 3,665.00 | 4,920.00 | -25.51% | 背離 | 62.35 | 59.11 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel、INTC」，共 4 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 2 篇新聞命中。 同時符合主題標籤：AI, GPU, datacenter, AI server。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AMD Stock Is Up 125% in 2026, and a New AI Agent Test Hands It Another Win Over Intel - 24/7 Wall St.](https://news.google.com/rss/articles/CBMixgFBVV95cUxPU1FwSXIxS3pCeHZFLXhNWnJIR0JiX014XzJ3MWo3Yzl6VGx4bjBVYUtWcktBWWpxMnZYc2ZMMkFHdGtRT3ltUUZRZTJlNGtUaGZLY044dFlnWlNPWWNYdmdlajI3Z1ZjRXJlajdnVklUNEZkSVB1dmZ0S2FhcEVWUHlvSmZRQWw1QXBVVE03d3JnSURkMEVCSzN4a0U4QklUUlY1ZHFBVDlLQWRsalBkWjRRVVJUV1A2dGtGWG1pMG50OHJnNXc?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 28 Dec 2026 14:07:00 GMT
- [Intel Stock Falls as China AI Chip Law Threatens a $22 Billion Opportunity: What Is Next for INTC Shares? - International Business Times Australia](https://news.google.com/rss/articles/CBMifEFVX3lxTE9OaWdWTDBrcVctbFR5SWxvMWZiMWVwNlJTejNrX1pWNDRhNTlFUERGQlo1eXNLaThEc244RWczLUpFN0RXOXRiR3Jyc3p1SjN6TnA3dGtvRXpIdHdlMmJudnMzWDJwUmowN29TSFVmNDhpMzlyam1Md3luZGs?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 29 Dec 2026 14:48:26 GMT
- [Intel’s New AI Chip Has 2 Million China Orders—Here’s What Actually Matters - 24/7 Wall St.](https://news.google.com/rss/articles/CBMiuAFBVV95cUxPaW9MbXBjSTFlazgwLXZuWFNPbDhsbG1LU3BOWXdrZzU1VUlZOFFYaTdJcVBXd25pTmd2S3ZQQ3dQMmRJZGZSNjNmRzY4TDl1VDZSN0tGRG9mZ0VaRWlSTHVHRnpkNXEyaEF2U2Y2dFhKYzh6RmJjcHlhMF8xd2hFOTMtTVlDQUJIcVdHREdINlFWWElYTWwzcDlSN201M0VsTXlHMzNzMzlZc0xCNXVNclMyZEVYT01t?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 28 Dec 2026 14:27:00 GMT

## 新興題材：BigGo

摘要：新興題材：BigGo 相關新聞集中在：Chip Stocks Slide as Intel, Teradyne, Camtek and Amkor Lag a Soft Market - BigGo Finance

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -35.76% | +26.07% | 57.50 | 114.68 | -49.86% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Chip Stocks Slide as Intel, Teradyne, Camtek and Amkor Lag a Soft Market - BigGo Finance](https://news.google.com/rss/articles/CBMidkFVX3lxTE5jYXFSdl9KbU5GN3VacV9pQzBtd3Z0YmI1ZXd6dGNnbEYyb20wUGoyMDc2Unc4OXJaZTAwbTdtcjEzT2J3NnA5ZEprOWRadFdQOGFjUldDZVB0T0xkaHdPTk1vSEhKUHQzR0dmbU1lTlltbi1meGc?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 29 Dec 2026 23:25:00 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：Intel Stock Falls as China AI Chip Law Threatens a $22 Billion Opportunity: What Is Next for INTC Shares? - International Business Times Australia；Intel’s New AI Chip Has 2 Million China Orders—Here’s What Actually Matters - 24/7 Wall St.；Which of the Top 3 Chip Stocks Is Most Exposed as the AI Chip Export Law Takes Effect: AMD (NASDAQ:AMD), Lam Research (NASDAQ:LRCX) or Intel (NASDAQ:INTC)? - kalkine.com

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | -0.57 | -35.76% | +26.07% | 57.50 | 114.68 | -49.86% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | -0.24 | +1.32% | N/A | 476.95 | 516.10 | -7.59% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | -0.03 | +3.63% | -2.51% | 2,140.00 | 2,480.00 | -13.71% | 背離 | 98.27 | 21.78 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | -0.03 | +3.29% | -4.29% | 83.30 | 164.50 | -49.36% | 背離 | 6.80 | 12.53 | 24.95B TWD / 17.50% | 2026-12-01 |
| NVDA 輝達 | 產業/供應鏈推估 | -0.04 | -31.53% | -36.54% | 140.11 | 228.38 | -38.65% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | -0.04 | -25.70% | +72.75% | 712.35 | 971.00 | -26.64% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | -0.02 | +1.58% | -5.00% | 87.70 | 291.88 | -69.95% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | -0.02 | +22.05% | +7.46% | 397.98 | 446.77 | -10.92% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC、Intel」，共 3 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, chip, foundry；其中 3 篇新聞出現相關標籤。 方向判斷命中詞：falls。

### 主要來源

- [Intel Stock Falls as China AI Chip Law Threatens a $22 Billion Opportunity: What Is Next for INTC Shares? - International Business Times Australia](https://news.google.com/rss/articles/CBMifEFVX3lxTE9OaWdWTDBrcVctbFR5SWxvMWZiMWVwNlJTejNrX1pWNDRhNTlFUERGQlo1eXNLaThEc244RWczLUpFN0RXOXRiR3Jyc3p1SjN6TnA3dGtvRXpIdHdlMmJudnMzWDJwUmowN29TSFVmNDhpMzlyam1Md3luZGs?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 29 Dec 2026 14:48:26 GMT
- [Intel’s New AI Chip Has 2 Million China Orders—Here’s What Actually Matters - 24/7 Wall St.](https://news.google.com/rss/articles/CBMiuAFBVV95cUxPaW9MbXBjSTFlazgwLXZuWFNPbDhsbG1LU3BOWXdrZzU1VUlZOFFYaTdJcVBXd25pTmd2S3ZQQ3dQMmRJZGZSNjNmRzY4TDl1VDZSN0tGRG9mZ0VaRWlSTHVHRnpkNXEyaEF2U2Y2dFhKYzh6RmJjcHlhMF8xd2hFOTMtTVlDQUJIcVdHREdINlFWWElYTWwzcDlSN201M0VsTXlHMzNzMzlZc0xCNXVNclMyZEVYT01t?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 28 Dec 2026 14:27:00 GMT
- [Which of the Top 3 Chip Stocks Is Most Exposed as the AI Chip Export Law Takes Effect: AMD (NASDAQ:AMD), Lam Research (NASDAQ:LRCX) or Intel (NASDAQ:INTC)? - kalkine.com](https://news.google.com/rss/articles/CBMiiwJBVV95cUxQbzc0Zmtld0pIcWNCODZjakRxaGVWSEp3WHY3Sk5fZmFjZ2JaTWFrRGJUNHdJNWhOZFlKSXlVMThZeDY1UHkwOU9lWW40VV9zT2N4LVlsTFhnNUgzcGlENHlsV09hV3A5T3Z3d1otc0V0Um9GOEVMUkJwbVNnYXozTmFjOE1CcFEzbkdEaVhRcGhsVm9xbVl5TFZkVDdJR0gwbGxHNjcxYUdNY2FKeEQxY0M1SWg3RzVWODZzVFNmdHo2MjdELThoN1FaRW1xSVBxc01FTlJET3RqN1o0ZTZ5dlpnNnFmbWhmakFqR003dGdLb2E4OEFtdWZsWlozZkNwUDQwVGNlQmpvQzQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 29 Dec 2026 16:56:00 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：《台股瞭望台》美債殖利率攀高 美股費半收黑等5則 - 頭條新聞 - 新聞 - MoneyDJ理財網；國票證券：台股有望沿五日線向上爬升 - 頭條新聞 - 新聞 - MoneyDJ理財網；統一證券：台股5日線未跌破前，有利短多延續 - 頭條新聞 - 新聞 - MoneyDJ理財網

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [《台股瞭望台》美債殖利率攀高 美股費半收黑等5則 - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxQaWRLYmVvU3JoSlhPWnpvdG1GZy13MTlDMDBxQUZYMDJNTEduaHVCWEVkMDNZMHNlSHF1Z25QOUtja0pSNzhCdWU0M2JrYXFiTlJ5UXI3SzB6VlJGQ0ljZThNUFpJcVFTM1BIOVdJWk4xdjdGa0hMV1Y5WlZObF9kZzlKZzREQWZfOTBtd2ZURm9uZw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 30 Dec 2026 00:08:00 GMT
- [國票證券：台股有望沿五日線向上爬升 - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxOZlBCQm1RQlhsenFIOWhHckl1STcxNzQ4UnpMZ1FMcWxybkc0aUlwOEE5RG9JZGtEOHF5WEhXSGx3NjlORUVYSFMwd1JwZmRxYTJMU1VSMUlwbFBqYWlhOC1xOHVMUkJmMElmMG1fUGpkY2RXb18zTVFEaVJBVEtmRExROXhkdXBteHNTRkdVVjZ4Zw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 30 Dec 2026 00:46:00 GMT
- [統一證券：台股5日線未跌破前，有利短多延續 - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxPSEc5TDhZYVhBS3JQV0dkX0YzOEE5R0t5NE1TUmlZM0pqZGpxaEJQV2hCRm0zM0pBbWpWSFhSNFpkQlphMDBQZ1V3UGZnM3NncHpHMGlqWGVwQkU3WmtHaExILTJHUG1kdThIck5GLWlDcC1rS3dNV3FmUUYxZGZlZ3NjbHJMb1dTdmdCX1FHcGVTdw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 30 Dec 2026 00:46:00 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
