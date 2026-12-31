# 每日股市熱門話題分析 - 2026-12-31

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **綜合市場情緒**｜正向｜熱度 42｜市場確認 77.77｜同向 1/1
2. **新興題材：TrendForce**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
3. **新興題材：HBM4E**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
4. **AI 伺服器與資料中心**｜中性｜熱度 17｜市場確認 N/A｜同向 0/0
5. **新興題材：SpaceX**｜負向｜熱度 1｜市場確認 79.21｜同向 1/1

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：0.96（樣本 3）
- 5日相關係數：-0.74（樣本 3）
- 同向比例：3/3

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 綜合市場情緒 | 77.77 | 1/1 | 0 | +2.59% | +1.40% |
| 新興題材：TrendForce | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：HBM4E | N/A | 0/0 | 0 | N/A | N/A |
| AI 伺服器與資料中心 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：SpaceX | 79.21 | 1/1 | 0 | +3.07% | -5.32% |
| 記憶體與 HBM 供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：MaryAnn | N/A | 0/0 | 0 | N/A | N/A |
| 散熱與液冷供應鏈 | 84.85 | 1/1 | 0 | +4.95% | +4.05% |

### 方法調整建議

- 有效樣本少於 10，先累積多日資料；目前不做大幅調參。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-12-31 | 0.96 | -0.74 | +100.00% | 3 |

## 歷史回測摘要

- 回測日期：2026-12-31
- 近5日 3日相關：-0.19
- 近5日 5日相關：-0.18
- 同向比例：+50.00%
- 權重狀態：未調整

- 方向準確度：+50.00%
- 信心排序準確度：-0.19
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

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：台股早盤跌逾300點 台積電守住5日、10日線 資安股持續掀漲停潮 - 經濟日報；台股開盤跌171.97點 - 經濟日報；台股2026封關日早盤下跌逾500點　台積電走疲 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | +0.49 | +2.59% | +1.40% | 2,145.00 | 2,480.00 | -13.51% | 同向 | 98.27 | 22.14 | 561.91B TWD / 63.53% | 2026-12-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 2 篇新聞命中。 方向判斷命中詞：漲停。

### 主要來源

- [台股早盤跌逾300點 台積電守住5日、10日線 資安股持續掀漲停潮 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTFBod3lXRHN3cF8tWnFZNy1yNm5oMDdFXzU1eEo2a0NydnNrc1VtNFlVcm1zNHl1MC0xSjRteVBvQVp3LXNXNHI5VWlEUzlTc2FTTkozX3JCWUtmZ9IBX0FVX3lxTE1XaVZqaV9YbkhNQ2V1V21CYkJMMkZSN253Rm01SzhrWC03dERnN3Rzb25NSjA4SnpNUWI4YlJQUHNwbHpMNEZVcDV1QU5DXzkwUThuM0FVSTFDem1VYnlJ?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 30 Dec 2026 08:00:00 GMT
- [台股開盤跌171.97點 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTFB2ZG5weHhKNlMyeVczdGFuM2VhYmRsbk55TzRYQ0ZzZUJISnBwbVBYdm1kTlYwVzRRSlJjT3RGTkl4ZUlpVmJDYXhON1Q0MElFZzZsVUZTYnY1UdIBX0FVX3lxTFBORTRhNkhsQnFGc0pfRnNaYXJ5ZGZEUWJRYktoeF9SMnY0MUwyR2l6U3dYb0Y2anhLSWVwaHBtYjlLUkRFQ1FvLW4tUDhMOW9jakN4ekZWUlo5RllKeTlR?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 31 Dec 2026 01:12:21 GMT
- [台股2026封關日早盤下跌逾500點　台積電走疲 - 經濟日報](https://news.google.com/rss/articles/CBMigAFBVV95cUxQSW5JYzQ3clhsUXZrS1c3aWNmbEhCLUM2cGFvWl9kR0pOMzFjZHNWRlVLdWpRTEM2LW1VVFR2NUVrRkxuRnVPTUdNU3Z5Zmxvam9RNGdiV25YQ3I0TU00d01BUmt5amRQbUdZX0dhck1LRXV3R09zdmdZa29BR2lrdtIBX0FVX3lxTE1FN2otZlUxT2tGOG1qNHR4MWpoUUFjckYwX2tWRDFWLXZoT2xBTmpleGZabXZ0eTVOcGYybVNhZkxSWTduT05MWXo2TEs2QjhUelJobjhMTF9TWGJzTUJv?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 31 Dec 2026 01:30:39 GMT

## 新興題材：TrendForce

摘要：新興題材：TrendForce 相關新聞集中在：MU, SNDK, WDC, SKHY In Focus: AI Memory Holds Firm, Consumer Demand Weakens — TrendForce Flags NAND Oversupply in 2027 - TradingView

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -27.17% | +69.32% | 698.22 | 971.00 | -28.09% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | 0.00 | -0.91% | -5.80% | 86.52 | 291.88 | -70.36% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「MU」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SNDK」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。

### 主要來源

- [MU, SNDK, WDC, SKHY In Focus: AI Memory Holds Firm, Consumer Demand Weakens — TrendForce Flags NAND Oversupply in 2027 - TradingView](https://news.google.com/rss/articles/CBMiggJBVV95cUxQV1VRX3ZIalphUU5Qd2ZZTHhBS3RRQkwtY0Z3U1p0RWFDMm5Vd29aSDFqaDdMbU1RdVMtaEdkUFo5V0RwYUxiUGx2WXpIOG1haDJSVk1fcWpVSGVvVXRyRldneWdVQXN3bFl1UnhvUV9ZMkkxN2ZXTXNjc2FUaGM5UXB3NFVvbzRtdHExOUVWMEN3M085UlpZRGVHVWNDV1k3ZzVuQUQ2M0ZjME0wZk02bFZQSmFCNmhJeHdEY0hTcDJDZEZYd055ajhYU0pRR1hiU1NQMzh5TGg0X0gzeWJMYWlqVjE2ZFo0ckJnN0JRWmthRmdCNGF0NHh2U3lRMHFqZlE?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 29 Dec 2026 09:00:53 GMT

## 新興題材：HBM4E

摘要：新興題材：HBM4E 相關新聞集中在：SK Hynix Slides 4% Alongside Micron as China's CXMT Comes Off a Pentagon Blacklist, Despite Starting HBM4E Production Ahead of Schedule - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -27.17% | +69.32% | 698.22 | 971.00 | -28.09% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [SK Hynix Slides 4% Alongside Micron as China's CXMT Comes Off a Pentagon Blacklist, Despite Starting HBM4E Production Ahead of Schedule - 24/7 Wall St.](https://news.google.com/rss/articles/CBMihwJBVV95cUxQdzZjRjdWMmRJa0ZUcmFhbGJmVllsX29aUDNhdUtSVG01ZGZfZ2h0UGxLX1BOc2pwcVVKWm1nN3ZUOHhvekN4N2NaMU43ekJPUUo5QXVERmRFRnh1eXlkWW95QkhETHVkUGVSZFQzbXhyX05vM0dwMVVrbGNabFZESXhXUDJNZG50WGs1ZWRLVV9jelNpTmVWMXQxTXBLeUNsa2w5OGlyU3NYMkRTallOLUFPX21aZjJucEw5WFhpeXlzQW1oeVROaFc0ekt5d1Y0b0NqNTl3bXk2OGstTWtTYVJscmFMNXlhdHhPYkZBZEJmQ3NRVGFucXItT0xSRHQ1NmtkVHlRRQ?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 29 Dec 2026 18:48:00 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：2 AI Stocks Crushing the S&P 500 in 2026 With Massive Upside Ahead - TradingView；AI 前景疑慮升高獲利蒙陰影，三星股價創 26 年來最大單季跌幅 - TechNews 科技新報；光驗證身分還不夠，a16z 點出企業開放外部 AI 代理的三大授權關卡 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 產業/供應鏈推估 | 0.00 | -36.80% | +24.03% | 56.57 | 114.68 | -50.67% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -33.21% | -38.10% | 136.67 | 228.38 | -40.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | +0.49% | N/A | 473.05 | 516.10 | -8.34% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | +2.59% | +1.40% | 2,145.00 | 2,480.00 | -13.51% | 不適用 | 98.27 | 22.14 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | 0.00 | -8.89% | +17.68% | 462.17 | 507.29 | -8.89% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | +20.73% | +6.31% | 393.69 | 446.77 | -11.88% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | 0.00 | +1.18% | -3.02% | 512.00 | 703.00 | -27.17% | 不適用 | 17.55 | 29.51 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | 0.00 | +5.83% | -0.27% | 3,705.00 | 4,920.00 | -24.70% | 不適用 | 62.35 | 59.84 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- INTC：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, CPU, server CPU, x86；其中 6 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, artificial intelligence, GPU, datacenter；其中 6 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, GPU, datacenter, AI server；其中 6 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [2 AI Stocks Crushing the S&P 500 in 2026 With Massive Upside Ahead - TradingView](https://news.google.com/rss/articles/CBMivwFBVV95cUxPQU00T3pRRGI0ZEh2emtWbXBvcjQwZWhlMEE2dmRzU1hXVzlabVpQc0ZraUJXS25POHpkM0pGRHRxb2d2MmFwR3hNYXBuNHZKMU1vTC1IbDF4Uk94RVh4YzV6M1k3N2lESTU3X2ljNGVYRFhDazZZVThWamh3bXpPaWJuR0RrQm9XcFZiSzBhSmp0bDJRSzFsVmdoUjlqNWE4VGtFaWhzbmYzY2ZMV09PaU43eTU3RWxibHdDZEFrcw?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 30 Dec 2026 19:00:00 GMT
- [AI 前景疑慮升高獲利蒙陰影，三星股價創 26 年來最大單季跌幅 - TechNews 科技新報](https://news.google.com/rss/articles/CBMipgFBVV95cUxOYlRGazFZaHdRVFNTRlM5aWd6UjRWSUR5eFdoeEdpWi1jNi1nTTU0SmpHM1VkSXRYQlZrWWVoeHpGSU8xenJfS29qWHVtdzhQbVZvdTlaVUtzSFRkMXFFbGp5UDByelpZaEZpOThYa2FPWmZTRGFCU0hUZEtOZVkzWndYcHllZ0x0NHdYT2lCS0pOdnJKNVhtOFl0SGMxSDd4UU10eGNB?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 31 Dec 2026 01:34:52 GMT
- [光驗證身分還不夠，a16z 點出企業開放外部 AI 代理的三大授權關卡 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiqAFBVV95cUxNUTluZmlSSzc2bTRZYVliWVJ0ZHZpT3oxRVRJMmo1S1ktc0FvT2pFaVpralBtOTlxMXdvak5sRkx4UHZIV2kwc2JPRlBHc0xCTkJ5U2lVS2tEbzdTLWZFWmNEeWxCNjFJVjNSVDlMVUoyd0I3UjdVTlVfb2lGUXdvX0pjbG51UEhTZ1VmbnBpVnBKLTVKUFRyRWVKZV8xQzlCR2pIXzIzalA?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 30 Dec 2026 23:19:22 GMT

## 新興題材：SpaceX

摘要：新興題材：SpaceX 相關新聞集中在：Musk says he cut off Anthropic at SpaceX, Tesla over 'tainted data' dispute - Reuters

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| TSLA 特斯拉 | 新聞直接提及 | -0.42 | -3.07% | +5.32% | 387.54 | 456.56 | -15.12% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- TSLA：新聞直接提及「Tesla」，共 1 篇新聞命中。 方向判斷命中詞：cut。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Musk says he cut off Anthropic at SpaceX, Tesla over 'tainted data' dispute - Reuters](https://news.google.com/rss/articles/CBMixAFBVV95cUxPOGU0OFkwd29QRjd0blh2REdMOC1sZGItYWcyeU02NlZ3OEdWaHZIbU9DOUE3ZzZSa3k1Tm9EdGMtUm9JLVdiTDhVaE1IazFWc001WnJ5enl5c3V4ZnhpX2FHQmlFanJyc1NwaXpabVVMV3dIcWplRmdZemdxWmlUTUtKaXNxanFhMDhSMEdfRjF5WjVMRXhaYTgyOEQ1ZmxucVg1UHNGWHNuNXhCWkx0NS04VHVzNzRSYWlEN2J4SWUwU3Bw?oc=5) - https://news.google.com/rss/search?q=site%3Areuters.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 30 Dec 2026 19:48:36 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：MU, SNDK, WDC, SKHY In Focus: AI Memory Holds Firm, Consumer Demand Weakens — TrendForce Flags NAND Oversupply in 2027 - TradingView；SK Hynix Slides 4% Alongside Micron as China's CXMT Comes Off a Pentagon Blacklist, Despite Starting HBM4E Production Ahead of Schedule - 24/7 Wall St.；Micron Director MaryAnn Wright Sold Nearly $4 Million of Stock Last Week. Now the Memory Giant Has Fallen 7% in a Week as a China Chip Deadline Looms - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -27.17% | +69.32% | 698.22 | 971.00 | -28.09% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | 0.00 | -0.91% | -5.80% | 86.52 | 291.88 | -70.36% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -33.21% | -38.10% | 136.67 | 228.38 | -40.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「MU、Micron」，共 3 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SNDK」，共 1 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 HBM；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [MU, SNDK, WDC, SKHY In Focus: AI Memory Holds Firm, Consumer Demand Weakens — TrendForce Flags NAND Oversupply in 2027 - TradingView](https://news.google.com/rss/articles/CBMiggJBVV95cUxQV1VRX3ZIalphUU5Qd2ZZTHhBS3RRQkwtY0Z3U1p0RWFDMm5Vd29aSDFqaDdMbU1RdVMtaEdkUFo5V0RwYUxiUGx2WXpIOG1haDJSVk1fcWpVSGVvVXRyRldneWdVQXN3bFl1UnhvUV9ZMkkxN2ZXTXNjc2FUaGM5UXB3NFVvbzRtdHExOUVWMEN3M085UlpZRGVHVWNDV1k3ZzVuQUQ2M0ZjME0wZk02bFZQSmFCNmhJeHdEY0hTcDJDZEZYd055ajhYU0pRR1hiU1NQMzh5TGg0X0gzeWJMYWlqVjE2ZFo0ckJnN0JRWmthRmdCNGF0NHh2U3lRMHFqZlE?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 29 Dec 2026 09:00:53 GMT
- [SK Hynix Slides 4% Alongside Micron as China's CXMT Comes Off a Pentagon Blacklist, Despite Starting HBM4E Production Ahead of Schedule - 24/7 Wall St.](https://news.google.com/rss/articles/CBMihwJBVV95cUxQdzZjRjdWMmRJa0ZUcmFhbGJmVllsX29aUDNhdUtSVG01ZGZfZ2h0UGxLX1BOc2pwcVVKWm1nN3ZUOHhvekN4N2NaMU43ekJPUUo5QXVERmRFRnh1eXlkWW95QkhETHVkUGVSZFQzbXhyX05vM0dwMVVrbGNabFZESXhXUDJNZG50WGs1ZWRLVV9jelNpTmVWMXQxTXBLeUNsa2w5OGlyU3NYMkRTallOLUFPX21aZjJucEw5WFhpeXlzQW1oeVROaFc0ekt5d1Y0b0NqNTl3bXk2OGstTWtTYVJscmFMNXlhdHhPYkZBZEJmQ3NRVGFucXItT0xSRHQ1NmtkVHlRRQ?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 29 Dec 2026 18:48:00 GMT
- [Micron Director MaryAnn Wright Sold Nearly $4 Million of Stock Last Week. Now the Memory Giant Has Fallen 7% in a Week as a China Chip Deadline Looms - 24/7 Wall St.](https://news.google.com/rss/articles/CBMimgJBVV95cUxPRVhHUDlZYW9iOWo3ZkFNeVE3N19RLThieG5CX2FuRHhpaEc4SGV5UVhialU2TUFZUlZzUXZqOVJpZXpqMS1EeXNubDNnQ3RDU1VoMTBkeWUydjdKQVJobXpUQV9nMVJibUlycmR3WE1CRjF0ZVc1VDlUN3dYN2dsdlBYQS1iUmdyRU94TWNxSkx2Z0ljcUN3WWUwVGdFMDgyQUNhakxGNUVpeEhiVXdXaTdtS3RXOUUtUV9QZ0g3Y2NjOU5sejVLdFFPU1BVR2wtXzFpbVluT2d1U0RMWFc1Z3pRdWpXMkNGNm9yNmFZYmM1ekVoRjdCeEVxMGpIME9ud09UQnViM3h3dEtfSGgxb29XemdybGRGZGc?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 30 Dec 2026 15:02:00 GMT

## 新興題材：MaryAnn

摘要：新興題材：MaryAnn 相關新聞集中在：Micron Director MaryAnn Wright Sold Nearly $4 Million of Stock Last Week. Now the Memory Giant Has Fallen 7% in a Week as a China Chip Deadline Looms - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -27.17% | +69.32% | 698.22 | 971.00 | -28.09% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Micron Director MaryAnn Wright Sold Nearly $4 Million of Stock Last Week. Now the Memory Giant Has Fallen 7% in a Week as a China Chip Deadline Looms - 24/7 Wall St.](https://news.google.com/rss/articles/CBMimgJBVV95cUxPRVhHUDlZYW9iOWo3ZkFNeVE3N19RLThieG5CX2FuRHhpaEc4SGV5UVhialU2TUFZUlZzUXZqOVJpZXpqMS1EeXNubDNnQ3RDU1VoMTBkeWUydjdKQVJobXpUQV9nMVJibUlycmR3WE1CRjF0ZVc1VDlUN3dYN2dsdlBYQS1iUmdyRU94TWNxSkx2Z0ljcUN3WWUwVGdFMDgyQUNhakxGNUVpeEhiVXdXaTdtS3RXOUUtUV9QZ0g3Y2NjOU5sejVLdFFPU1BVR2wtXzFpbVluT2d1U0RMWFc1Z3pRdWpXMkNGNm9yNmFZYmM1ekVoRjdCeEVxMGpIME9ud09UQnViM3h3dEtfSGgxb29XemdybGRGZGc?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 30 Dec 2026 15:02:00 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：奇鋐在Rubin 設計變更下的AI 散熱成長性是否被高估- 股市爆料同學會 - CMoney；碩通散熱(股)公司於115年12月29日送件申請股票於臺灣創新板(tib-創)上市 - TWSE 臺灣證券交易所

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | +0.51 | +4.95% | +4.05% | 2,345.00 | 3,435.00 | -31.73% | 同向 | 90.78 | 26.97 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐、散熱」，共 2 篇新聞命中。 同時符合主題標籤：thermal。 方向判斷命中詞：成長。

### 主要來源

- [奇鋐在Rubin 設計變更下的AI 散熱成長性是否被高估- 股市爆料同學會 - CMoney](https://news.google.com/rss/articles/CBMie0FVX3lxTE5QS1NXS0lydDhZZXAzT0ZFTlBOQWVRMFdnMWlvTmwxWkNWME5tbnEwa194MmRiS1QzS3A0VWNmLXNlWU5zSmtkdXdmb0F4bXJpT192MDVPUjUzS3p6Z3dkdVNid3hndUFqeWwxbzJWa2dzMVp3OUtYTmpBYw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 29 Dec 2026 02:35:20 GMT
- [碩通散熱(股)公司於115年12月29日送件申請股票於臺灣創新板(tib-創)上市 - TWSE 臺灣證券交易所](https://news.google.com/rss/articles/CBMinwFBVV95cUxNWkUxdWJNdEQ4UnA3OEJ3c0E3SmpsWUtuM1FtUjZoVWJBOWsxQkE5bWs2T1MzLXRwODZFRTFDdWVDd0ZjQ2VhYkV2WTczUDRqZUpUZkd6VW8tTFczX1l5RnNnb0cwTXphQ2hUSlF5NU81YnFXS2ZCVUREWU96NWxVQi0wVmlDMzUtaTI0dGVadS1YSmxhWVAwRWE3RFVYMjg?oc=5) - Google News source discovery | TWSE Tue, 29 Dec 2026 14:24:25 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en，原因：HTTP Error 429: Too Many Requests
- RSS 抓取失敗：https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant，原因：HTTP Error 429: Too Many Requests
- RSS 抓取失敗：https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant，原因：HTTP Error 429: Too Many Requests
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
