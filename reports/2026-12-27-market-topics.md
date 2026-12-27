# 每日股市熱門話題分析 - 2026-12-27

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **記憶體與 HBM 供應鏈**｜負向｜熱度 3｜市場確認 100.00｜同向 2/2
2. **利率與成長股估值**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
3. **散熱與液冷供應鏈**｜中性｜熱度 3｜市場確認 N/A｜同向 0/0
4. **AI 伺服器與資料中心**｜正向｜熱度 15｜市場確認 0.00｜同向 2/8
5. **半導體與晶片供應鏈**｜正向｜熱度 10｜市場確認 0.00｜同向 2/8

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.14（樣本 18）
- 5日相關係數：0.36（樣本 14）
- 同向比例：6/18

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 記憶體與 HBM 供應鏈 | 100.00 | 2/2 | 0 | +12.74% | +9.41% |
| 利率與成長股估值 | N/A | 0/0 | 0 | N/A | N/A |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| AI 伺服器與資料中心 | 0.00 | 2/8 | 6 | -8.69% | +1.38% |
| 半導體與晶片供應鏈 | 0.00 | 2/8 | 6 | -9.82% | -2.57% |
| 綜合市場情緒 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：FC1B6577 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：算力需求 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價呈負相關；應檢查正負向詞庫，並降低新聞直接提及但股價背離的權重。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-14 | 0.61 | 0.23 | +75.00% | 12 |
| 2026-12-15 | -0.07 | 0.07 | +25.00% | 20 |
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

## 歷史回測摘要

- 回測日期：2026-12-27
- 近5日 3日相關：-0.24
- 近5日 5日相關：-0.37
- 同向比例：+20.00%
- 權重狀態：未調整

- 方向準確度：+20.00%
- 信心排序準確度：-0.24
- 診斷：方向與信心皆需修正

調整原因：近 5 日有效樣本 10 筆，低於 15 筆門檻，暫不調整權重。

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

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：SanDisk vs. Micron: Which Beaten-Down Memory Stock Looks Stronger for 2027? - TipRanks；Opinion: Buy “the Best Memory,” Not the Whole AI Basket, per Stuart Kaiser. So Which Memory Stock Makes the Cut? - TIKR.com；2027大預測》 記憶體飆5倍後恐翻車？半導體大洗牌誰是下一輪贏家- 產業 - 工商時報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | -0.57 | -20.71% | N/A | 760.19 | 971.00 | -21.71% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | -0.50 | -4.78% | -9.41% | 87.46 | 291.88 | -70.04% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -30.69% | -35.76% | 141.83 | 228.38 | -37.90% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、memory」，共 2 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：cut。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk」，共 1 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：cut。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 HBM；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [SanDisk vs. Micron: Which Beaten-Down Memory Stock Looks Stronger for 2027? - TipRanks](https://news.google.com/rss/articles/CBMirwFBVV95cUxOVEdYQlJYb0dfUDZWQllOYUtPU1J2WDFhV2Q5cDUtNEotMnc4X01MejZVOWNybkxMSUF5X2lySmFHUGl1eGc4RFVsclVhM3VOVFYzS0xyeHhzUkd0RkVnUTVpVkdEc3R3Y0E0S2k3OGI1Qm02TGFOMDJ0WjlnTmNETHQ4Nkd5cTlIMUtxREVzQ3YxaDRVaENnM1NNRWFSVWRJMkJOTjlkTkJhbVBlaG44?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 25 Dec 2026 06:37:46 GMT
- [Opinion: Buy “the Best Memory,” Not the Whole AI Basket, per Stuart Kaiser. So Which Memory Stock Makes the Cut? - TIKR.com](https://news.google.com/rss/articles/CBMiywFBVV95cUxPbFUyUURPc0V5bXdUd3Q0ZG5INkNtUll4b1dUSUY5azJIRVFzQlNRQXNlU2p5RWtEbnM5UnpaVDJRdGRGSkVRV0VpT0d2cmhFYXJ3RW1GcDZRd0JFbHQzOGlBRlBOM1NHTzhmT2FjaE1tazR2dzZ3VFJFS0Z4N3FqWUl0c2hENHNxZ2lERU1WaF9kNUx1U1VLdHFWa1ZNNnNHSTRlQnQ2NndlOGZQOGNFeTJYQlVQQkJjdWRwYnZ0YVRJbnJCOGJ4NWtpVQ?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 25 Dec 2026 16:06:04 GMT
- [2027大預測》 記憶體飆5倍後恐翻車？半導體大洗牌誰是下一輪贏家- 產業 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBsSHFEV0YxZzdyUHhiWFl1R0VNVTlWWXlHVUhIUkJpLTFNXzBoUnh3a3l6NFcycGMycjE2aTRnX2FfRkpMQWRuLWNBYWRuaXg3TXlqLThQZFpENTIxU0Jz?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 26 Dec 2026 22:00:00 GMT

## 利率與成長股估值

摘要：利率與成長股估值 相關新聞集中在：外資2027年展望！通膨壓力未退、美股多空分歧 AI資本支出飆至9250億美元 - 鉅亨網

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MSFT 微軟 | 產業/供應鏈推估 | 0.00 | -8.02% | +18.81% | 466.63 | 507.29 | -8.02% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MSFT：產業/供應鏈推估：公司標籤符合「利率與成長股估值」關鍵字 rate cut；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [外資2027年展望！通膨壓力未退、美股多空分歧 AI資本支出飆至9250億美元 - 鉅亨網](https://news.google.com/rss/articles/CBMiT0FVX3lxTE50UlBtdDdMLUQyR1VQLWRwSjRRN3ZzT0Fqc1hZVGVLXzZGdlQ2eXJLcHEyVXNhQWpBTUFfc1Jsck43OWpIVUprQlFBR292NkE?oc=5) - Google News source discovery | 鉅亨網 Sat, 26 Dec 2026 10:10:04 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報；下一個戰場在太空！SpaceX衛星部署量估破萬顆 華通、奇鋐等6檔台廠新商機曝光 - FTNN 新聞網；台股1月底拚4萬4點？外資橫掃「這15檔」台光電EPS暴增165％受青睞！奇鋐、旺矽也在列 - Yahoo股市

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -6.44% | -9.88% | 2,325.00 | 3,435.00 | -32.31% | 不適用 | 90.78 | 25.70 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐」，共 3 篇新聞命中。 同時符合主題標籤：thermal。

### 主要來源

- [散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE04UXU3RGRUUnBBVElIbVBGZWozMUxfTzNsbE50ejYzRE1pUTJBQ0FNWS03VjRSYlZrUWkzSXhuNHhFQl9teWs5YTJ4QUU4ck1MZ0NneEk3XzF3UdIBX0FVX3lxTE5tclh3dXNNWDhDMnNiYmMyRW1DRFJwZUt6ZlZXMmdEYlhoQU9VR1pSeTVrVUpVT2FWOE1idEkxdXRhYTYyYVpMcnRwaWQ4NGpmRUNTREJUQ2UwNU01N0pF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 25 Dec 2026 08:00:00 GMT
- [下一個戰場在太空！SpaceX衛星部署量估破萬顆 華通、奇鋐等6檔台廠新商機曝光 - FTNN 新聞網](https://news.google.com/rss/articles/CBMiS0FVX3lxTE5hZEF4c1UwbUNWa3ktQW9jT3F1OEFodTM1QjliMERrXzZGZXRlMFZXZlJKMzhDdldtOEJzN1VZeWMydWVlVkNPQVNVSQ?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 27 Dec 2026 00:45:00 GMT
- [台股1月底拚4萬4點？外資橫掃「這15檔」台光電EPS暴增165％受青睞！奇鋐、旺矽也在列 - Yahoo股市](https://news.google.com/rss/articles/CBMi6wJBVV95cUxOQVprYUpMblY0Q1EtSUtGd3lMeEgwaThvMHpXS3J1RUx0dkxhblFNWGlqVm5VbDR5NDB1SW1WRENLZUZXSnNEOUlDTHhiOXhLOHp2bWRzT3gtYVBqaFFIYnlKSEpxN01IMk0tVUk1dWFUb3gzLW5ra2ZzcU5GYnJXYTZ4NDdNQkdiNXJNVmdhWVZDbG5DYnI1QVNWa3hlSnYwTjlvQTFaUndrTVJYNW5uYWZ1Vi1MOUFvcnRsQ1lmdHBsYkFwc0ZJam1mX0VoUDJWMXpZc09VZmZNWWt6RTVzZkdJamRIM2VMVGFpcnVydExHcFBCbXc5cUE2b1JCLUVEMm5zZHJpN2xWZjJJWTdYblkzNXdjb28wMU80R0x1dTZPbWFBamNudF83Nm9INjNkMmVKR2p0aDRKbHcwZndlTFNpYWtENHVjUzN5SWd2S01sV3NOdDBpVlpQTHQwU2VxV2U2eHNpbjJKdVU?oc=5) - Google News source discovery | Yahoo 奇摩股市 Sat, 26 Dec 2026 08:07:00 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：封裝基板供應吃緊與良率問題，是否成為 AI 晶片放量的最大瓶頸？ - TechNews 科技新報；從 AI 融資破兆到 CCC 級債警訊！PIMCO 用 11 張圖解讀 2027 年信用分化 - TechNews 科技新報；當 AI 支出與經濟成長高度掛鉤，投資人該如何重新配置避險資產？ - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 產業/供應鏈推估 | +0.04 | -36.24% | +25.13% | 57.07 | 114.68 | -50.24% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | +0.03 | -30.69% | -35.76% | 141.83 | 228.38 | -37.90% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | +0.06 | +2.21% | N/A | 481.10 | 516.10 | -6.78% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | +0.03 | -3.42% | +1.44% | 2,120.00 | 2,480.00 | -14.52% | 背離 | 98.27 | 21.58 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | +0.02 | -8.02% | +18.81% | 466.63 | 507.29 | -8.02% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | +0.04 | +22.17% | +7.57% | 398.38 | 446.77 | -10.83% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | +0.02 | -7.30% | -4.87% | 508.00 | 703.00 | -27.74% | 背離 | 17.55 | 29.16 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | +0.02 | -8.22% | -2.63% | 3,515.00 | 4,920.00 | -28.56% | 背離 | 62.35 | 56.54 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- INTC：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, CPU, server CPU, x86；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：成長, 放量。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, artificial intelligence, GPU, datacenter；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：成長, 放量。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, GPU, datacenter, AI server；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：成長, 放量。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [封裝基板供應吃緊與良率問題，是否成為 AI 晶片放量的最大瓶頸？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMiigFBVV95cUxPa0FldGZoRmNxVE1SazNnQ24yVmxwQXdncXNHSnkyaF92YUVyRVVJdU05cUVtNUduQV9QbjJIaGN0Vl9kU2thcjA3aUxOQkVULXI3bkZ3alpCWWNJTVdGNmZiaXdqZ0t6SFR0b3Z6MER6UHZmb0R5UjBsZE5zUlJRRUhnR0kwcUVNX3c?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 26 Dec 2026 17:23:14 GMT
- [從 AI 融資破兆到 CCC 級債警訊！PIMCO 用 11 張圖解讀 2027 年信用分化 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiXkFVX3lxTE9QRWxyNkxmLXNGVUxpSjVsS0tZRHM5Vzl0T1dXeWhkMXM3X1dMb3Zic29Xc0szdFpFRldCeTMzWExiYXhhWnoyendRdFRva2NBVGtVdmdPZDZlelB2X0E?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 26 Dec 2026 09:48:57 GMT
- [當 AI 支出與經濟成長高度掛鉤，投資人該如何重新配置避險資產？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMiWEFVX3lxTFBDSmZBUVpDTnRtTkZna0lOaFE5dkVKSlNvLTRBdTROVGp2SC1xSUlTTFRTSHJ0X1F0bzFlZlQxczk1Q19yYWxpaGI4ODJQdnB2cGtHRGlKaGQ?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 26 Dec 2026 12:45:02 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：2026台股ETF績效排行榜　半導體主題型包辦前5名 - 經濟日報；Intel Is Up 55% This Year but Has Slipped 4% Over the Past Month as Chip Export Fights Heat Up. Can INTC Stock Hit $70 in 2027? - 24/7 Wall St.；2026台股ETF績效排行榜 半導體主題型包辦前5名 - 中央社 CNA

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | +0.26 | -36.24% | +25.13% | 57.07 | 114.68 | -50.24% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | +0.03 | -3.42% | +1.44% | 2,120.00 | 2,480.00 | -14.52% | 背離 | 98.27 | 21.58 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | +0.03 | -7.11% | -4.41% | 82.30 | 164.50 | -49.97% | 背離 | 6.80 | 12.16 | 24.95B TWD / 17.50% | 2026-12-01 |
| NVDA 輝達 | 產業/供應鏈推估 | +0.02 | -30.69% | -35.76% | 141.83 | 228.38 | -37.90% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | +0.04 | +2.21% | N/A | 481.10 | 516.10 | -6.78% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | +0.02 | -20.71% | N/A | 760.19 | 971.00 | -21.71% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | +0.02 | -4.78% | -9.41% | 87.46 | 291.88 | -70.04% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | +0.04 | +22.17% | +7.57% | 398.38 | 446.77 | -10.83% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, chip, foundry；其中 1 篇新聞出現相關標籤。
- 2303：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, foundry, chip；其中 1 篇新聞出現相關標籤。

### 主要來源

- [2026台股ETF績效排行榜　半導體主題型包辦前5名 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE5PeWNPX0R6QjB1WXVyWHhJU2JVdk5UWEk4T3RnU0lSTHJ1dm9PTTFDdndVY1lSNFJkVWc2SWo3YkItTUhUS2VPdXJSMWtwVG1HLUlYTmtvbkZmZ9IBX0FVX3lxTE1aVUQ3MldTMm9BMm5kakd1YmJacXB4V1ZZMkVaeDF2WjJ1Vm9ZNTRlU1V5bUowOEpnX0hMeV9vcGd1cDNWN1kzSV8teGVGanU1aGg1RlJsU1owSTRzZVdr?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 26 Dec 2026 06:00:00 GMT
- [Intel Is Up 55% This Year but Has Slipped 4% Over the Past Month as Chip Export Fights Heat Up. Can INTC Stock Hit $70 in 2027? - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi-gFBVV95cUxOMkNzUkVESTV2RlZHaHA4YjIxWGJ6VV9LMGdFOTBPQzNVT05DWHpjbkNXVjdYUnFNXzRyNFh6U3pjNjhFU0hZbkJLbVVrZDVDMHVUcmZZOFdhek1fTTdqb1JxcUJiUFhWVkR5aWFWWGNJTUx4Q0JFekRCczhaX1EzSFotTHlMSmNJX2NWZ2dubTR4NF9FVTdELWZCSDg3MnpLU0lLb3dobVdwZGlkWnBhLW9iZml6Q0tPMGZhTGMwX0VXTURXS2x1eE13dEhPdWlLUnlCODhNY0E1NUFvUzAzS0tTNkotNmVTSElCNk1ON0JQdGZtVWNqV2VB?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 25 Dec 2026 15:05:00 GMT
- [2026台股ETF績效排行榜 半導體主題型包辦前5名 - 中央社 CNA](https://news.google.com/rss/articles/CBMiXkFVX3lxTFBfVTRoMjNvSEk3NERMWjVuS00zZy1ONFFBbXltQ1JhT0hwT3RUSnFsZVJhU0JjNWNFTXRUMkdvS1Jad3Y5eVRrWHJiSWg5bG1kUkJoZmc0UTkyLU1oQVE?oc=5) - https://news.google.com/rss/search?q=site%3Acna.com.tw%20%E8%B2%A1%E7%B6%93%20OR%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 26 Dec 2026 02:30:00 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：台灣企銀 對 愛之味(1217)個股 單一券商歷史明細 - MoneyDJ理財網；群益金鼎-敦南 對 至上(8112)個股 單一券商歷史明細 - MoneyDJ理財網；產業評析最新專欄分析 - MoneyDJ理財網

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [台灣企銀 對 愛之味(1217)個股 單一券商歷史明細 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMiggFBVV95cUxQcTlmRUZSMjAxVWItSGk1R196WWk0cG5qci1CZjZhS3NIUzVEZE9FRks1M0xIaGNPMi1SNXhrVDVoN25TRnZwQkJPMWttalNRNGtuUXFTNTR6aWhyZkp0eHhiSVFCbnYyQ0F4Q0F4VUtxakhVNTRtYUJra0VGenBmLUVR?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 26 Dec 2026 03:10:08 GMT
- [群益金鼎-敦南 對 至上(8112)個股 單一券商歷史明細 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMiggFBVV95cUxNVlRPRWMwNHcwcFBWZnJNY1dOcWc2dHlmWkxma1pFclB0NF8zNF9wZ09ZdlZXMEZueC01V1dHdzFfa09GRElCZ2VmSFdTTTh1ZE5HMEIzSlh3SzlOMlY5NDRpbXhrT05hc2NLcmZEWWNrV3MwRllLRUwtcDBkcUo4eHBB?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 26 Dec 2026 02:27:36 GMT
- [產業評析最新專欄分析 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMiekFVX3lxTE1wc2FwYkNZTW5tWl9zQnlqSUkwX2drMDlnZlM0cUZ1Q2g1SHdONWtNZFpRdzZlM1R4V0pJNERjZElmbG1ldk56b0xHM283TXFKem53WUpkc0RPWUJWVllOUnlEREpJU1JiT3lxeVp6bnYyU2xrSnBxTlhn?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 26 Dec 2026 06:57:57 GMT

## 新興題材：FC1B6577

摘要：新興題材：FC1B6577 相關新聞集中在：個股動態報導內容-FC1B6577-587B-45DF-A09E-1F6E04AD4A43 - MoneyDJ理財網

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [個股動態報導內容-FC1B6577-587B-45DF-A09E-1F6E04AD4A43 - MoneyDJ理財網](https://news.google.com/rss/articles/CBMikwFBVV95cUxOU3JrTEZzZ1A5Slk1M1pSZFFZOVU4NnVmaVBYNDVpem1reWZueVR2WGdEdEN1TG5XY1lqcFlLNXNiZE1JajBXU3BZVXZONXBZMS1XdUVveURCUExqZVg0eHkwM3VvRUJiejZock9qR0dsZTF0Yzd1b2VSMml2RE1QODdfN3RDbmFlWkhQUkw1RGJwczg?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 26 Dec 2026 09:40:51 GMT

## 新興題材：算力需求

摘要：新興題材：算力需求 相關新聞集中在：AI 算力需求激增，如何平衡穩定供電與減碳目標？ - TechNews 科技新報

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [AI 算力需求激增，如何平衡穩定供電與減碳目標？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMiYEFVX3lxTFBxUV9Vc0tNd2pPQzliYlRKQXVjRFJiaS1VVVdBWlU2czNGNkRNQmd5dzVMOWh2eG5vd3J5OU04aXA4ZDB1Z0lVVTgzYzBnUXVMUE9oVFNIM0RzTXZ1ek5fdA?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 26 Dec 2026 14:14:54 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
