# 每日股市熱門話題分析 - 2026-12-29

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **綜合市場情緒**｜負向｜熱度 49｜市場確認 100.00｜同向 2/2
2. **散熱與液冷供應鏈**｜正向｜熱度 6｜市場確認 81.52｜同向 1/1
3. **新興題材：BigGo**｜正向｜熱度 2｜市場確認 81.52｜同向 1/1
4. **記憶體與 HBM 供應鏈**｜負向｜熱度 2｜市場確認 65.00｜同向 1/2
5. **AI 伺服器與資料中心**｜正向｜熱度 16｜市場確認 29.31｜同向 3/8

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：0.27（樣本 22）
- 5日相關係數：0.05（樣本 18）
- 同向比例：11/22

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 綜合市場情緒 | 100.00 | 2/2 | 0 | +18.16% | +24.20% |
| 散熱與液冷供應鏈 | 81.52 | 1/1 | 0 | +3.84% | -2.79% |
| 新興題材：BigGo | 81.52 | 1/1 | 0 | +3.84% | -2.79% |
| 記憶體與 HBM 供應鏈 | 65.00 | 1/2 | 1 | +10.29% | +5.00% |
| AI 伺服器與資料中心 | 29.31 | 3/8 | 5 | +1.02% | -6.64% |
| 關稅與供應鏈轉移 | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | 1.74 | 3/8 | 5 | -8.17% | -1.48% |
| 新興題材：川普放行晶片 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價大致正相關；維持目前方法，優先擴充樣本與資料源。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-16 | 0.31 | 0.06 | +46.15% | 13 |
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

## 歷史回測摘要

- 回測日期：2026-12-29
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

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：《強勢台股特報》欣興,惠特,聯陽,台灣精銳等15檔 - 頭條新聞 - 新聞 - MoneyDJ理財網；統一證券：台股反彈動能偏弱，維持區間反覆震盪 - 頭條新聞 - 新聞 - MoneyDJ理財網；國票證券：台股整理後有望重新站回年線 - 頭條新聞 - 新聞 - MoneyDJ理財網

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | -0.42 | -30.68% | -35.75% | 141.85 | 228.38 | -37.89% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 3037 欣興 | 新聞直接提及 | -0.42 | -5.63% | -12.64% | 608.00 | 1,175.00 | -48.26% | 同向 | 20.41 | 28.62 | 19.75B TWD / 71.14% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 3037：新聞直接提及「欣興」，共 1 篇新聞命中。

### 主要來源

- [《強勢台股特報》欣興,惠特,聯陽,台灣精銳等15檔 - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxNd2NldUpWaGNWRmxfV1hDWXpqTGdSMno2VWk2TXhOcWFHbVZzRTFYS2p3R3RGSEtPcHdvRHh3bWhzNzQ2RW4xeFZDNDVkX25LenBZYkY1WTM4cVZrR0pReEREY2syOTFvRFU0clhrRWhKTU5PWUlFY1dqN1hRb19FamlZVW5rdXcyeTMzbjRrM21lZw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 29 Dec 2026 01:11:00 GMT
- [統一證券：台股反彈動能偏弱，維持區間反覆震盪 - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxNTGtNYVl5REpTcEJzQlhMeW03ZXNxa0lsNGZJTkhxdTlzNlVrNkFEbjVLYWRDQXNXRU5RMmdUd21RenBXNHJWdnhtMFRfWFVDeFRibWI2UTZpREdCNDlyRkdnamF5UGpmZXluT29IOHA3YzlNVGl5QmZYT1ZZbFhYSmh1Qkp6VWE1X2JmTGw2QWhCZw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 29 Dec 2026 00:44:00 GMT
- [國票證券：台股整理後有望重新站回年線 - 頭條新聞 - 新聞 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikgFBVV95cUxNX2dqdk4xV2I4TEliNGNhbmtQZkVQcFRtMU8wUlQ2eEZ6cEJXaTlrSVpqcHplcFUyZ3NqZV9tZU8xZ25QWENwXzZqT3dlQkM0Wk00YVpoY0FtYlRtOWtmeUs3ZUEzRGczZkE3ZzhzWkZSRl9SZmI4N0Z4RmlaVUlfSkR5Wk11ekpvMGpoUHRLTWtSdw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 29 Dec 2026 00:44:00 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：規格升級健策、奇鋐權證看旺- 日報 - 工商時報；ASIC水冷出貨放量 花旗調高奇鋐、雙鴻目標價 兩檔明年ASIC營收佔比將超過GPU - BigGo 財經；散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | +0.57 | +3.84% | -2.79% | 2,530.00 | 3,435.00 | -26.35% | 同向 | 90.78 | 26.92 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐、散熱」，共 6 篇新聞命中。 同時符合主題標籤：thermal。 方向判斷命中詞：上修, 放量, 升級。

### 主要來源

- [規格升級健策、奇鋐權證看旺- 日報 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBMV2FxVTJCQVdDT3Bqd256VHFDV3dPdXRZcUZ5OGFJTE4zZ2JoUFNpRDJJOTR5aXdFYlRlekNjRXVtUUpOSzAwb0lxajdjWkpQaGk3MVRWRVFlT1hiT1lz?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 28 Dec 2026 19:00:00 GMT
- [ASIC水冷出貨放量 花旗調高奇鋐、雙鴻目標價 兩檔明年ASIC營收佔比將超過GPU - BigGo 財經](https://news.google.com/rss/articles/CBMiekFVX3lxTE5JZ1VaRGxUUjRWVDJmXy1RRlBCVnRUSllyMVB2dUE3WHBKWkNCaDlERGZZVVVhMzh5QVhPX2tRRTJxRXBzOS1JeVlaN2JuSU95MEkyd1ZKNV9vQ0IxVUVnOUxKZ21JbzZwOVNTc1FaMndWWXlpR24waFp3?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 27 Dec 2026 08:25:00 GMT
- [散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE04UXU3RGRUUnBBVElIbVBGZWozMUxfTzNsbE50ejYzRE1pUTJBQ0FNWS03VjRSYlZrUWkzSXhuNHhFQl9teWs5YTJ4QUU4ck1MZ0NneEk3XzF3UdIBX0FVX3lxTE5tclh3dXNNWDhDMnNiYmMyRW1DRFJwZUt6ZlZXMmdEYlhoQU9VR1pSeTVrVUpVT2FWOE1idEkxdXRhYTYyYVpMcnRwaWQ4NGpmRUNTREJUQ2UwNU01N0pF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 27 Dec 2026 08:00:00 GMT

## 新興題材：BigGo

摘要：新興題材：BigGo 相關新聞集中在：Philadelphia Semiconductor Index Logs 33 Days of 5% Swings in a Single Year, Most Since Dot-Com Bubble - BigGo Finance；ASIC水冷出貨放量 花旗調高奇鋐、雙鴻目標價 兩檔明年ASIC營收佔比將超過GPU - BigGo 財經

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | +0.42 | +3.84% | -2.79% | 2,530.00 | 3,435.00 | -26.35% | 同向 | 90.78 | 26.92 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐」，共 1 篇新聞命中。 方向判斷命中詞：放量。

### 主要來源

- [Philadelphia Semiconductor Index Logs 33 Days of 5% Swings in a Single Year, Most Since Dot-Com Bubble - BigGo Finance](https://news.google.com/rss/articles/CBMidkFVX3lxTFBVRkRsQWZhelN2SzM0cWl6SXF6T2xfbUxGVjRKMTVrR3Biei1Gek1leFFGY1pyZ0NOWXkwYmRKd3J0TkNheWVYaEM5N2lZQVkxYzZDeEhXQTlia1gxUlpPdEdGMTdnSVNDOG0zcmJPTTZ3MHZHNlE?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 29 Dec 2026 00:35:00 GMT
- [ASIC水冷出貨放量 花旗調高奇鋐、雙鴻目標價 兩檔明年ASIC營收佔比將超過GPU - BigGo 財經](https://news.google.com/rss/articles/CBMiekFVX3lxTE5JZ1VaRGxUUjRWVDJmXy1RRlBCVnRUSllyMVB2dUE3WHBKWkNCaDlERGZZVVVhMzh5QVhPX2tRRTJxRXBzOS1JeVlaN2JuSU95MEkyd1ZKNV9vQ0IxVUVnOUxKZ21JbzZwOVNTc1FaMndWWXlpR24waFp3?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 27 Dec 2026 08:25:00 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：SanDisk Is Down 11% in a Week as Memory Stocks Slide but Still Up 190% This Year. What Will It Take to Get SNDK Stock Back to $95? - 24/7 Wall St.；SK Hynix Falls 4% Despite Starting Mass Production of Its Next-Generation HBM4E Memory Chip Ahead of Schedule as Chip Stocks Slide - The Globe and Mail

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | -0.57 | -22.16% | N/A | 746.26 | 971.00 | -23.15% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | -0.25 | +1.58% | -5.00% | 87.70 | 291.88 | -69.95% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -30.68% | -35.75% | 141.85 | 228.38 | -37.89% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「memory」，共 2 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SNDK」，共 1 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：falls。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 HBM；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [SanDisk Is Down 11% in a Week as Memory Stocks Slide but Still Up 190% This Year. What Will It Take to Get SNDK Stock Back to $95? - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi_gFBVV95cUxPd0x5Uk5WVVc1aWEtTUV3UFFrNWxCaXNUdTc0RUpDZmxLWDkzRjZBZXFrMkN0bEJJX05nM1k1b3FaN05RR2hFM052MmFZUDFQR2tsWERRYmlEb1l3V3Zqb05XanMtRE5IYThCbEF4UFdRT0lwQzJwaXFiMFRxLXQ5YVBrVTlkMzNRZ1ZXZGNoblVBVmpDMHA3TU0zSHZ5bGtHQTdJLXlRMlNqaHh4SUZlcEhjWVd3Ykx6M1NOZWhxcTFaRl84NHFiRXFxSUxaejBrdlRhRDR5c2RpeGJTem9vM0hJSHBUTzZmMURjLUZLbWJCNzRSM3JWYXlIdm1kZw?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 28 Dec 2026 16:49:00 GMT
- [SK Hynix Falls 4% Despite Starting Mass Production of Its Next-Generation HBM4E Memory Chip Ahead of Schedule as Chip Stocks Slide - The Globe and Mail](https://news.google.com/rss/articles/CBMitwJBVV95cUxQbXVQYjBCMG43SkpxZy1HdVNESzJjMG1SMzdhU3NqLXdwSHlwdkNEMzdpaXFvcG90Um5LSUNhanVTZURWZ3NwOExGV0gzZER2Z0dYbDhmaVI3a3JYS2V3NU0tNUpuVHhFMzcyVmMyY2tSUGpTNDh5eU5nUVQ0clA5QW8zSW5ZbURXREt3a2VCa3VxbFVoZTRqeWlJSml4VnNCbGFtWXNNdjBmWkl4cGxSZjRrTzVKcVY4dDhQcHdWQTVGaTYzLVd0NUdIdXlJanBPTnVMTzFSY19BZFJxcUItNV9VS0RLZmNjdjhBMUxscHBrVXNxdFA4R0lnVU1VSTdiQU9DSFNVUVVtRjVsZjlIbkRPX2VDMEFFZU5qLVNlX2dDdzIzaTNBaDJ0akN3RHllNFFieDMzWQ?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 28 Dec 2026 14:56:51 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：AMD Stock Is Up 125% in 2026, and a New AI Agent Test Hands It Another Win Over Intel - 24/7 Wall St.；Intel's Data Center Sales Jumped 78%, but Its Forecast Points Lower - TradingView；Intel’s New AI Chip Has 2 Million China Orders—Here’s What Actually Matters - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | -0.57 | -34.71% | +28.13% | 58.44 | 114.68 | -49.04% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 新聞直接提及 | +0.27 | -30.68% | -35.75% | 141.85 | 228.38 | -37.89% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | +0.53 | +2.85% | N/A | 484.13 | 516.10 | -6.19% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | +0.03 | -1.17% | -0.24% | 2,135.00 | 2,480.00 | -13.91% | 背離 | 98.27 | 21.58 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | +0.02 | -8.59% | +18.08% | 463.73 | 507.29 | -8.59% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | +0.04 | +23.93% | +9.12% | 404.12 | 446.77 | -9.55% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | +0.02 | -6.04% | -5.32% | 521.00 | 703.00 | -25.89% | 背離 | 17.55 | 28.59 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | +0.02 | -6.84% | -4.27% | 3,670.00 | 4,920.00 | -25.41% | 背離 | 62.35 | 55.90 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 3 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。 方向判斷命中詞：lower。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。 同時符合主題標籤：AI, GPU, datacenter, AI server。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AMD Stock Is Up 125% in 2026, and a New AI Agent Test Hands It Another Win Over Intel - 24/7 Wall St.](https://news.google.com/rss/articles/CBMixgFBVV95cUxPU1FwSXIxS3pCeHZFLXhNWnJIR0JiX014XzJ3MWo3Yzl6VGx4bjBVYUtWcktBWWpxMnZYc2ZMMkFHdGtRT3ltUUZRZTJlNGtUaGZLY044dFlnWlNPWWNYdmdlajI3Z1ZjRXJlajdnVklUNEZkSVB1dmZ0S2FhcEVWUHlvSmZRQWw1QXBVVE03d3JnSURkMEVCSzN4a0U4QklUUlY1ZHFBVDlLQWRsalBkWjRRVVJUV1A2dGtGWG1pMG50OHJnNXc?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 28 Dec 2026 14:07:00 GMT
- [Intel's Data Center Sales Jumped 78%, but Its Forecast Points Lower - TradingView](https://news.google.com/rss/articles/CBMiwwFBVV95cUxQOEEyanlKNVNLa3R6aXI3WXh1QkpOU05DYmtFaGZpak1Xb0lXTDVLUFZiVHFXVEpiWktMeE5ZOFNTcVgweHBIVkxuVUxjdThUV1M5ZjlCSVh1WVlPSDQ2VGlxVGJrUThJMTJRQW9hVGFzSmo5bkhrYi0zNW9GYTNSVGtncVZPQl9KMHQtWjQwZm5OdHpZX3ZXRHA0RF8wcDhWU01qTG9LLXlLNFJqYTZhVGJoMzJZNkxDYjRXYUEwVHMydlU?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 28 Dec 2026 20:37:27 GMT
- [Intel’s New AI Chip Has 2 Million China Orders—Here’s What Actually Matters - 24/7 Wall St.](https://news.google.com/rss/articles/CBMiuAFBVV95cUxPaW9MbXBjSTFlazgwLXZuWFNPbDhsbG1LU3BOWXdrZzU1VUlZOFFYaTdJcVBXd25pTmd2S3ZQQ3dQMmRJZGZSNjNmRzY4TDl1VDZSN0tGRG9mZ0VaRWlSTHVHRnpkNXEyaEF2U2Y2dFhKYzh6RmJjcHlhMF8xd2hFOTMtTVlDQUJIcVdHREdINlFWWElYTWwzcDlSN201M0VsTXlHMzNzMzlZc0xCNXVNclMyZEVYT01t?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 28 Dec 2026 14:27:00 GMT

## 關稅與供應鏈轉移

摘要：關稅與供應鏈轉移 相關新聞集中在：美晶片出口管制法案將生效，經長：AI 趨勢不變、訂單持續 - TechNews 科技新報；下週市場五大焦點：美國空襲古巴、AI情緒動盪、晶片出口管制生效 作者 Investing.com - Investing.com 香港 - 股市報價& 財經新聞

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| AAPL 蘋果 | 產業/供應鏈推估 | 0.00 | +8.49% | +30.12% | 343.76 | 354.00 | -2.89% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2317 鴻海 | 產業/供應鏈推估 | 0.00 | -1.11% | +0.22% | 228.00 | 289.00 | -21.11% | 不適用 | 16.57 | 13.49 | 1260.80B TWD / 49.33% | 2026-12-01 |

關聯理由（前 3）：
- AAPL：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 tariff, supply chain；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2317：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 supply chain, tariff；其中 0 篇新聞出現相關標籤。

### 主要來源

- [美晶片出口管制法案將生效，經長：AI 趨勢不變、訂單持續 - TechNews 科技新報](https://news.google.com/rss/articles/CBMilwFBVV95cUxNVC1BcFFYUXZ1dXp3VUlhQUNFY0dnaFVZLWNpOHZ5U2dLZnA1VUdsMURPVmhtSl9ZUXp0SHp4UjdETm5XalYwNTA4TnZRUzFHeENpbGp0YjZONlN5blpLOGNza19PcEowSWZ3ME5DbjRwYTZ4cGRkMGN3Y1ZoSXprbkQ0aDN6cTNnZmdNb3lvMEFvVGJOVGJ3?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 29 Dec 2026 03:32:28 GMT
- [下週市場五大焦點：美國空襲古巴、AI情緒動盪、晶片出口管制生效 作者 Investing.com - Investing.com 香港 - 股市報價& 財經新聞](https://news.google.com/rss/articles/CBMiakFVX3lxTE8xVERZek1UUlBjci14blF3eEd3ajVzTmRITktHUU1mZXc0WndYMF9Ha09lUnBQUDFmdU9JeHVIbjJ4SjhxTTU0N1A2MXBPa3pjclFGazZjZWdQekJIRG8ydnplSENUV3N1X0E?oc=5) - Google News source discovery | Investing.com Calendar Mon, 28 Dec 2026 22:52:12 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：Intel’s New AI Chip Has 2 Million China Orders—Here’s What Actually Matters - 24/7 Wall St.；《外資》半導體好日子到頭了？外資揭2027年挑戰、點名投資亮點- 證券 - 工商時報；晶片管制法案若通過，紐時：美中技術差距將從半年擴大逾兩個月 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | +0.26 | -34.71% | +28.13% | 58.44 | 114.68 | -49.04% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 新聞直接提及 | +0.47 | +23.93% | +9.12% | 404.12 | 446.77 | -9.55% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | +0.03 | -1.17% | -0.24% | 2,135.00 | 2,480.00 | -13.91% | 背離 | 98.27 | 21.58 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | +0.03 | -5.01% | -5.12% | 84.70 | 164.50 | -48.51% | 背離 | 6.80 | 12.05 | 24.95B TWD / 17.50% | 2026-12-01 |
| NVDA 輝達 | 產業/供應鏈推估 | +0.02 | -30.68% | -35.75% | 141.85 | 228.38 | -37.89% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | +0.04 | +2.85% | N/A | 484.13 | 516.10 | -6.19% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | +0.02 | -22.16% | N/A | 746.26 | 971.00 | -23.15% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | +0.04 | +1.58% | -5.00% | 87.70 | 291.88 | -69.95% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AVGO：新聞直接提及「博通」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, chip, foundry；其中 2 篇新聞出現相關標籤。

### 主要來源

- [Intel’s New AI Chip Has 2 Million China Orders—Here’s What Actually Matters - 24/7 Wall St.](https://news.google.com/rss/articles/CBMiuAFBVV95cUxPaW9MbXBjSTFlazgwLXZuWFNPbDhsbG1LU3BOWXdrZzU1VUlZOFFYaTdJcVBXd25pTmd2S3ZQQ3dQMmRJZGZSNjNmRzY4TDl1VDZSN0tGRG9mZ0VaRWlSTHVHRnpkNXEyaEF2U2Y2dFhKYzh6RmJjcHlhMF8xd2hFOTMtTVlDQUJIcVdHREdINlFWWElYTWwzcDlSN201M0VsTXlHMzNzMzlZc0xCNXVNclMyZEVYT01t?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 28 Dec 2026 14:27:00 GMT
- [《外資》半導體好日子到頭了？外資揭2027年挑戰、點名投資亮點- 證券 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1paXRDR2x1eEhSMjBVY2VkWlVhYWtVT1BWeTdjb1lsQjd3clRyV0hubW50WjNvRDAxVzViRi1keVBfWWplcE9USG9ianJCR2tuS05kY0JndUZ6T0VNZXFj?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 29 Dec 2026 01:12:00 GMT
- [晶片管制法案若通過，紐時：美中技術差距將從半年擴大逾兩個月 - TechNews 科技新報](https://news.google.com/rss/articles/CBMigwFBVV95cUxPbVlsUG9LdDVyZ2hzRjJGbUN2djNyZDdzeDVMblZJRXF2cjZTVFFpVVluNG1LNkc0YXFUMDk2OHNVOTJaMG5ZTDFkSFh0RmRUZXhWSXNDejlmT0VmZW5ueDBDSjMtMElldmJlUTlJZno2Ul9hWk8yQ3F6NG16aVFFT01ZMA?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 28 Dec 2026 06:34:30 GMT

## 新興題材：川普放行晶片

摘要：新興題材：川普放行晶片 相關新聞集中在：川普放行晶片管制法＋美軍空襲古巴！美股多收黑「費半逆勢漲0.84％」 - Yahoo股市；〈美股盤後〉川普放行晶片管制法案 美軍空襲古巴 那指跌近0.4% 費半逆勢收漲 - 鉅亨網

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [川普放行晶片管制法＋美軍空襲古巴！美股多收黑「費半逆勢漲0.84％」 - Yahoo股市](https://news.google.com/rss/articles/CBMikANBVV95cUxOU3BuTG54VXRBdGl5ZHhMYUYwMFdmSUZybktlcEZGdEZMV25vMzBacUtMTkt3MzU4b2IyT0F3anUtQVd5cGRFeEF0WmhtNXdRU2lOcHRmMzByLTczRV9GTEJ1V19VVmlHUmxhblpvS0NSTnIwT0RLZkxIbmxWVDRjbWxQRlVkeTUybl9tTFh5dF9hTDBqNXZEWldGUWxLekVfcmRRUnFXMnQ4cUIwTjNNbEdPZTNSU2xpTllGT0NYaEVydjlZeGMzRWs2Z0pVQUhKSzZBbGpuTlJjRDBYaldQaHdWZUJJQjdRMUhzd2luSFYzdklwcC1iRUlvUllBQkpFS0w5bWFKV2ZPbGdLdHlfZzdGa1NGMnJRaDIzUTFFWFFPcmh0aFQ0U0dPM2xMU19UOHBCaUYyWG4yOS1oRmI4RXlGZzRBQ0hwaTlZa0hiY3BPc1JjYTM4Q0dkN2E2RWRLLXYyS1dhck5EWnJkZm1weGIwcmlNQzg5MVQxbXIzRkJzdUNvOV9oZGFFaVdEbkRI?oc=5) - Google News source discovery | Yahoo 奇摩股市 Mon, 28 Dec 2026 22:15:00 GMT
- [〈美股盤後〉川普放行晶片管制法案 美軍空襲古巴 那指跌近0.4% 費半逆勢收漲 - 鉅亨網](https://news.google.com/rss/articles/CBMiT0FVX3lxTE9reHhkeHRxZ2ZkU0kzcl85OC00NnBTTDNtb1dGaDBOUU1xdnJsdVhzd2djazJWd0tJZWRPOGJSQUx5ODlKNmdOZUozaDNoWjg?oc=5) - Google News source discovery | 鉅亨網 Mon, 28 Dec 2026 21:55:44 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
