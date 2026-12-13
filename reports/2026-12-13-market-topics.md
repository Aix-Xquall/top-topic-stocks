# 每日股市熱門話題分析 - 2026-12-13

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **AI 伺服器與資料中心**｜負向｜熱度 15｜市場確認 91.25｜同向 7/8
2. **新興題材：MoneyDJ**｜中性｜熱度 9｜市場確認 N/A｜同向 0/0
3. **記憶體與 HBM 供應鏈**｜中性｜熱度 3｜市場確認 N/A｜同向 0/0
4. **散熱與液冷供應鏈**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
5. **半導體與晶片供應鏈**｜中性｜熱度 3｜市場確認 N/A｜同向 0/0

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.16（樣本 8）
- 5日相關係數：-0.00（樣本 7）
- 同向比例：7/8

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| AI 伺服器與資料中心 | 91.25 | 7/8 | 1 | +14.08% | +7.11% |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |
| 記憶體與 HBM 供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：關注台積電明年法說 | N/A | 0/0 | 0 | N/A | N/A |
| 綜合市場情緒 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：先進半導體需求 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 有效樣本少於 10，先累積多日資料；目前不做大幅調參。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
| 2026-11-29 | 0.39 | -0.58 | +16.67% | 12 |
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

## 歷史回測摘要

- 回測日期：2026-12-13
- 近5日 3日相關：0.09
- 近5日 5日相關：0.16
- 同向比例：+88.46%
- 權重狀態：未調整

- 方向準確度：+88.46%
- 信心排序準確度：0.09
- 診斷：低相關

調整原因：近 5 日信心分數與股價關係偏低，提高價格確認，降低寬題材推估。；關鍵詞×公司後續樣本有效 0 筆，未達 30 筆，不調整樣本權重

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

摘要：AI 伺服器與資料中心 相關新聞集中在：AI、半導體點火商用不動產！世邦魏理仕、第一太平戴維斯接力發布2027展望 - 工商時報；叫 AI「再檢查一次」沒用？專家揭自我審查盲點：模型只是在替舊答案找理由 - TechNews 科技新報；AI 被指污染人類心智心理，公共妨害訴訟恐成法律攻防焦點 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2317 鴻海 | 新聞直接提及 | -0.46 | -5.07% | -7.62% | 206.00 | 289.00 | -28.72% | 同向 | 16.57 | 12.46 | 1260.80B TWD / 49.33% | 2026-12-01 |
| INTC 英特爾 | 產業/供應鏈推估 | -0.08 | -38.95% | +19.82% | 54.65 | 114.68 | -52.35% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | -0.06 | -37.68% | -42.24% | 127.53 | 228.38 | -44.16% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | -0.06 | -10.72% | N/A | 420.28 | 516.10 | -18.57% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | -0.06 | -5.63% | -11.06% | 2,010.00 | 2,480.00 | -18.95% | 同向 | 98.27 | 20.46 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | -0.04 | -13.28% | +12.01% | 439.91 | 507.29 | -13.28% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | -0.02 | +7.58% | -5.28% | 350.80 | 446.77 | -21.48% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | -0.04 | -8.92% | -15.37% | 490.00 | 703.00 | -30.30% | 同向 | 17.55 | 28.13 | 95.03B TWD / 61.56% | 2026-12-01 |

關聯理由（前 3）：
- 2317：新聞直接提及「鴻海」，共 1 篇新聞命中。 同時符合主題標籤：AI server, server。
- INTC：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, CPU, server CPU, x86；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：恐。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, artificial intelligence, GPU, datacenter；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：恐。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AI、半導體點火商用不動產！世邦魏理仕、第一太平戴維斯接力發布2027展望 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9MdUo0bmxJbHNGR1dzV3VEVHljSkFLTGNDRVJLc1VuZUQtY1ZQd2ZpdVc0M2JoM0hrMmJTVkNtYnpxTl9BcHBjY3QtNWFNY3hTQV9VcndQRnBLOE05amhZ?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 13 Dec 2026 08:18:00 GMT
- [叫 AI「再檢查一次」沒用？專家揭自我審查盲點：模型只是在替舊答案找理由 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiekFVX3lxTE1GVUF4b1JFQ29DMzdvUmppSU1zM2tnR1VKdjVqbzV2aTk5OEpxUHQ2ZzFBNTZ2R2JiaHpXd0lFS1ZCWmhiU3BLdkVNOUJ3MVhxUEJqSWJBYzdkUm9fMExSczBTTUl4aTZrZHBQTVpDREhTaVF5S0VnRUZB?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 13 Dec 2026 03:32:15 GMT
- [AI 被指污染人類心智心理，公共妨害訴訟恐成法律攻防焦點 - TechNews 科技新報](https://news.google.com/rss/articles/CBMisAFBVV95cUxNanFfZ0FnaVRZZEQyRkZmYTZzSDl5dGpTMzlndmxqdmpVYXZsQ3F4ci1SclFXTTZKRHZpdGZ4TW5JOFI0U0RxVEstbjJ6eThuYTR2MExhd1NGaEpNcV9UcERSazRlQWZsMkxmeUIwZTJhUlRIZy1QVWt4bWlWbTdoWGJiT0JYQWszYnJHaER5OFk2TXZyWUJFVkhUWUpBdW5zdlZyLVhmTXlxVEFSTjU0Tw?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 13 Dec 2026 07:39:28 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：台股「單週血洗逾4千點」有望回溫？專家：關注台積電明年法說- 新聞 - MoneyDJ；合庫-台南 對 達運(6120)個股 單一券商歷史明細 - MoneyDJ；永豐金-忠孝 對 瀚荃(8103)個股 單一券商歷史明細 - MoneyDJ

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | 0.00 | -5.63% | -11.06% | 2,010.00 | 2,480.00 | -18.95% | 不適用 | 98.27 | 20.46 | 561.91B TWD / 63.53% | 2026-12-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。

### 主要來源

- [台股「單週血洗逾4千點」有望回溫？專家：關注台積電明年法說- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxNbnQ1a29FandLZ09vVWNQNF9zaXUydDY5QWpTb2JJMVROMUhtaWc2SmlDelU0UGp3MEF5dWYwbTNDaEl0VHhTaHk5R0lPMEV1SFpfWVBDNDlTRlpfNmtnWlVtQjFDalRSWXFubDUzSmdvUm1yb3FNS0VpZTFLSzJjdDFMV0xVRXByeXFKSGg1Skk3QQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 12 Dec 2026 04:36:00 GMT
- [合庫-台南 對 達運(6120)個股 單一券商歷史明細 - MoneyDJ](https://news.google.com/rss/articles/CBMigwFBVV95cUxQVnhuSXRkbjFMVDJJR2ZVWW1pRDhwa2ZLQlFaQWRSUEZQZ21FS2prOWxtVUhPMHVJUV9nUW5iU3ZlT1FPdVRSYUI5Q2I5ZXpnZGFFWmE1U0dhLXZWTDdmcHRoamhfWGFRMnFodFRjTkZQTGFYVm5PLVRRTGdfRC1LWHhTMA?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 12 Dec 2026 20:34:33 GMT
- [永豐金-忠孝 對 瀚荃(8103)個股 單一券商歷史明細 - MoneyDJ](https://news.google.com/rss/articles/CBMikwFBVV95cUxQN1YwWDhGY1A3M2dnd0FWVVprSWpoQllabGMxdndneFhiX3lqUDlKR21PQ0FESVFRcUN1Y0llRjVQdGRldWkydjFXc01TYmJjQUdmZ3JOTjhtaFJMRmk2QzFOU29yOURacUdFVDNxWlVtYVFyLUlDMmxSY1JjUHVWaUM2Y3ZuY2VDNlB4RFFUNWp4WnM?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 12 Dec 2026 20:04:14 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：UBS Names ‘3 Top Memory Stocks’ to Buy — and Leaves SanDisk (SNDK) Off the List. Here’s Why - TipRanks；A 65-Year-Old Who Bought 1,000 Micron Shares at $264 Just Watched It Shrug Off a Qualcomm Warning and Climb 7%. Here's How Much His Gain Has Grown - 24/7 Wall St.；HBM 太貴，中國 AI 業者試圖用 SSD 突破記憶體瓶頸 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -21.07% | N/A | 756.75 | 971.00 | -22.06% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | 0.00 | -4.48% | -16.46% | 85.59 | 291.88 | -70.68% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -37.68% | -42.24% | 127.53 | 228.38 | -44.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「memory、Micron」，共 2 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SNDK、SSD」，共 2 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 HBM；其中 1 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [UBS Names ‘3 Top Memory Stocks’ to Buy — and Leaves SanDisk (SNDK) Off the List. Here’s Why - TipRanks](https://news.google.com/rss/articles/CBMiswFBVV95cUxPOU1vcDVTRW1BaEY2OUZzMk1vbVg4VUtrUFhlQU96M0hKOVVackYtczd6SkhPeUhIZ3hzOHZvN1dPbGlrYU9LVVdQWmFBMV9YR1pUT3VldXJRQlFabHA3T0tzaldwbWpHb0VDTXZCVFBOTk9qVmtac2cwV1pQSWpMSDdsT3A1QXFsZGxlckx4TzhDTzVkSHk3VnpPeXlXZ2lLd1pkdW9oNEh4c0JIaXk1TzNXMA?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 11 Dec 2026 08:21:21 GMT
- [A 65-Year-Old Who Bought 1,000 Micron Shares at $264 Just Watched It Shrug Off a Qualcomm Warning and Climb 7%. Here's How Much His Gain Has Grown - 24/7 Wall St.](https://news.google.com/rss/articles/CBMikwJBVV95cUxNWFlqNjR3X0dXcUdqbDVseU10VTVrVFp0dFVuM01Vdjd3Sy04ZERadnpiWlF4RWNUMGRFZ3RwcUhGMEUtT1NXOUU0MW1jTWVsTTk1b1JBYS1YY1g3UktUaUFmUEZFbzN3aUEtMzFRSXhqMkdsMmxtcERCUDZ1ajJrS0Z3NkxyTDVOTTZ6QWYySm5hVFRmQ2ljNUxWZ05HTDFXMXBYOGZKT3VyelZLTElORmxnQk5tOWpZSExuSFluWGJIdG1OU3p5b0R4a1QzN3p6RVZsdGtERVVIdmF0ZGNZRENaQ0VybWZTWDJ2eFVOVTZ0a2Ficzc0NWxaNFlKVHAzUzNLNm9ZWGdzVzdjQzBHY2tUUQ?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 11 Dec 2026 17:02:00 GMT
- [HBM 太貴，中國 AI 業者試圖用 SSD 突破記憶體瓶頸 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiaEFVX3lxTFBuWkFQTnNucGR6V1g2Nm45djRXby1ULUZ5TkVlcldlRzJ2Z0NwTlVjeWxueU42Y29feHE1bzdtMGtJcVZYbFdKSTMxWWIzRFl4aW9PQ2hWSXJuVll6Wk94eHBqUElBaWk3?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 11 Dec 2026 06:42:29 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -12.62% | -19.96% | 2,285.00 | 3,435.00 | -33.48% | 不適用 | 90.78 | 25.26 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐」，共 1 篇新聞命中。 同時符合主題標籤：thermal。

### 主要來源

- [散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE04UXU3RGRUUnBBVElIbVBGZWozMUxfTzNsbE50ejYzRE1pUTJBQ0FNWS03VjRSYlZrUWkzSXhuNHhFQl9teWs5YTJ4QUU4ck1MZ0NneEk3XzF3UdIBX0FVX3lxTE5tclh3dXNNWDhDMnNiYmMyRW1DRFJwZUt6ZlZXMmdEYlhoQU9VR1pSeTVrVUpVT2FWOE1idEkxdXRhYTYyYVpMcnRwaWQ4NGpmRUNTREJUQ2UwNU01N0pF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 11 Dec 2026 08:00:00 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：國家檔案館明年上新菜運動特展、半導體行動展接力登場| 產經 - 中央社 CNA；AI、半導體點火商用不動產！世邦魏理仕、第一太平戴維斯接力發布2027展望 - 工商時報；全球半導體設備市場預計達2790億美元：AMAT、LRCX與KLAC面臨哪些機遇？ - 鉅亨網

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 產業/供應鏈推估 | 0.00 | -38.95% | +19.82% | 54.65 | 114.68 | -52.35% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | -5.63% | -11.06% | 2,010.00 | 2,480.00 | -18.95% | 不適用 | 98.27 | 20.46 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | 0.00 | -6.19% | -8.85% | 83.40 | 164.50 | -49.30% | 不適用 | 6.80 | 12.32 | 24.95B TWD / 17.50% | 2026-12-01 |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -37.68% | -42.24% | 127.53 | 228.38 | -44.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | -10.72% | N/A | 420.28 | 516.10 | -18.57% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | 0.00 | -21.07% | N/A | 756.75 | 971.00 | -22.06% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | 0.00 | -4.48% | -16.46% | 85.59 | 291.88 | -70.68% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | +7.58% | -5.28% | 350.80 | 446.77 | -21.48% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 CPU, server CPU, x86, foundry；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, chip, foundry；其中 0 篇新聞出現相關標籤。
- 2303：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, foundry, chip；其中 0 篇新聞出現相關標籤。

### 主要來源

- [國家檔案館明年上新菜運動特展、半導體行動展接力登場| 產經 - 中央社 CNA](https://news.google.com/rss/articles/CBMiXkFVX3lxTFBKMjYzU2RBdV9feF9Wd1JjRXRjQXFxMEN0ZUsxclAyb1lGOEdrVzA1Q1huNk9jTUFuQnNJRnpUdDR2TzFmUnFEWTFhMy1qTTBkUzRwczdlV0lUOFMzRXc?oc=5) - https://news.google.com/rss/search?q=site%3Acna.com.tw%20%E8%B2%A1%E7%B6%93%20OR%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 12 Dec 2026 00:40:00 GMT
- [AI、半導體點火商用不動產！世邦魏理仕、第一太平戴維斯接力發布2027展望 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9MdUo0bmxJbHNGR1dzV3VEVHljSkFLTGNDRVJLc1VuZUQtY1ZQd2ZpdVc0M2JoM0hrMmJTVkNtYnpxTl9BcHBjY3QtNWFNY3hTQV9VcndQRnBLOE05amhZ?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 13 Dec 2026 08:18:00 GMT
- [全球半導體設備市場預計達2790億美元：AMAT、LRCX與KLAC面臨哪些機遇？ - 鉅亨網](https://news.google.com/rss/articles/CBMiT0FVX3lxTFBDS1F1T21iUVEzQktWTDBhUGhrS0E1LW5vNjdieHd2SGF2OFNMWEUwcWRVOVNTTEp4cjg2QnBwYnNBYWFtNElTLWpvQ3pOVG8?oc=5) - Google News source discovery | 鉅亨網 Sat, 12 Dec 2026 08:30:09 GMT

## 新興題材：關注台積電明年法說

摘要：新興題材：關注台積電明年法說 相關新聞集中在：台股「單週血洗逾4千點」有望回溫？專家：關注台積電明年法說- 新聞 - MoneyDJ

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | 0.00 | -5.63% | -11.06% | 2,010.00 | 2,480.00 | -18.95% | 不適用 | 98.27 | 20.46 | 561.91B TWD / 63.53% | 2026-12-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。

### 主要來源

- [台股「單週血洗逾4千點」有望回溫？專家：關注台積電明年法說- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxNbnQ1a29FandLZ09vVWNQNF9zaXUydDY5QWpTb2JJMVROMUhtaWc2SmlDelU0UGp3MEF5dWYwbTNDaEl0VHhTaHk5R0lPMEV1SFpfWVBDNDlTRlpfNmtnWlVtQjFDalRSWXFubDUzSmdvUm1yb3FNS0VpZTFLSzJjdDFMV0xVRXByeXFKSGg1Skk3QQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 12 Dec 2026 04:36:00 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：台股築底 法人：看評價、籌碼及基本面三大指標 - 經濟日報；股海自由行／國安基金要更有錢 才能護台股 | 證券達人 | 證券 - 經濟日報；外籍散戶買台股遇隱形關卡　在台港日韓投資人點3痛點 - 經濟日報

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [台股築底 法人：看評價、籌碼及基本面三大指標 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE51OFJHOFA5UWo0WTJzVlR0UEl3M3NSRHNtVzhHeUlYV09tMktKN3dhaGZNREpRajVKOWJTTzBqbmRtVC1TVE5oNHpQb1NrWWNKX2NjTDAxLXR6QdIBX0FVX3lxTE1KUnAxYWctNnNrZnc2RVpacGNjemZhc0V1V1B1VjItVUlWWEM2ekFIUFVQM0xDMjBXb3dZWHBaUGZZMTdlaHRkTE9hcHA5akQ4TC04Sm5yY3pzX3gzZDE4?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 13 Dec 2026 07:14:54 GMT
- [股海自由行／國安基金要更有錢 才能護台股 | 證券達人 | 證券 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTFBuQkZNQ0drd0NWQ0dDRjF5VUV4MEdYNTZaWmVhanBoSkxsdk4xRGJVSDg4SklLZmhWYWZkaXRTZ3BxZ19faFJmN0c0RXJ0M1EybmUtNHBoejlxQQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 12 Dec 2026 18:32:34 GMT
- [外籍散戶買台股遇隱形關卡　在台港日韓投資人點3痛點 - 經濟日報](https://news.google.com/rss/articles/CBMid0FVX3lxTFBWQW5iYmEtc1pIRDNvV3Qxd2UxY3Q0RlZKcmxHN28wXzB5YjNjUkk5VEQ5SlNZenVuTUcyMkRqNjlMZm10WmsxNGwtMVBoelFsV3cxZjVsWkMwSm9SNlhWdWE2TmprS3BtR0tkTzI5WVFyV1hZX0Z30gFfQVVfeXFMTmU0UW1Od0dBQmxoN2ZLNmtHWmFXLUtPemFpVUxoc1ZuQ3pBUGdSSDU3cjZ2VHc3MTNzcFJGMHdKMjcydTdmOGlNaWRrTThrcGNUOXk2b0Y5TElUdVlBa1U?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 13 Dec 2026 01:36:45 GMT

## 新興題材：先進半導體需求

摘要：新興題材：先進半導體需求 相關新聞集中在：先進半導體需求旺竹科2027年營業額挑戰2.95兆元| 產經 - 中央社 CNA

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [先進半導體需求旺竹科2027年營業額挑戰2.95兆元| 產經 - 中央社 CNA](https://news.google.com/rss/articles/CBMiXkFVX3lxTFBCWmU1WWVQUVBpZVJ2dDBxSEdsVDFkMnlqcDBpWTVGcm91VE5QcXAxRmNoZVRUbkYzd1pFXzJuM0N6WjBKWlkwcmV3MW9YYzExZjdfcE1lQTB3dEpfeGc?oc=5) - https://news.google.com/rss/search?q=site%3Acna.com.tw%20%E8%B2%A1%E7%B6%93%20OR%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sat, 12 Dec 2026 04:29:00 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en，原因：HTTP Error 429: Too Many Requests
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
