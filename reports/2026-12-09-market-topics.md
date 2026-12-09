# 每日股市熱門話題分析 - 2026-12-09

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **綜合市場情緒**｜負向｜熱度 46｜市場確認 93.97｜同向 1/1
2. **新興題材：CryptoRank**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
3. **關稅與供應鏈轉移**｜正向｜熱度 2｜市場確認 N/A｜同向 0/0
4. **AI 伺服器與資料中心**｜正向｜熱度 16｜市場確認 0.00｜同向 0/8
5. **半導體與晶片供應鏈**｜正向｜熱度 4｜市場確認 0.00｜同向 0/8

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.62（樣本 18）
- 5日相關係數：-0.12（樣本 16）
- 同向比例：1/18

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 綜合市場情緒 | 93.97 | 1/1 | 0 | +7.99% | +6.58% |
| 新興題材：CryptoRank | N/A | 0/0 | 0 | N/A | N/A |
| 關稅與供應鏈轉移 | N/A | 0/0 | 0 | N/A | N/A |
| AI 伺服器與資料中心 | 0.00 | 0/8 | 8 | -14.75% | -5.11% |
| 半導體與晶片供應鏈 | 0.00 | 0/8 | 8 | -18.82% | +3.32% |
| 散熱與液冷供應鏈 | 0.00 | 0/1 | 1 | -14.12% | -9.83% |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：11月營收 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價呈負相關；應檢查正負向詞庫，並降低新聞直接提及但股價背離的權重。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-12-07 | N/A | N/A | 0.00% | 1 |
| 2026-12-08 | -0.19 | -0.35 | +66.67% | 9 |
| 2026-12-09 | -0.62 | -0.12 | +5.56% | 18 |

## 歷史回測摘要

- 回測日期：2026-12-09
- 近5日 3日相關：-0.38
- 近5日 5日相關：0.28
- 同向比例：+6.25%
- 權重狀態：已調整

- 方向準確度：+6.25%
- 信心排序準確度：-0.38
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

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：台股跌夠了嗎？分析師嘆要看黃仁勳「連續劇」怎麼演… | 市場焦點 | 證券 - 經濟日報；台股一片綠油油！高價股逆勢突圍 健鼎等3檔亮燈漲停 - 經濟日報；台股早盤跌近400點　台積電最低2105元 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | -0.49 | -7.99% | -6.58% | 2,120.00 | 2,480.00 | -14.52% | 同向 | 98.27 | 21.68 | 586.89B TWD / 59.71% | 2026-11-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 2 篇新聞命中。

### 主要來源

- [台股跌夠了嗎？分析師嘆要看黃仁勳「連續劇」怎麼演… | 市場焦點 | 證券 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE5qaklUcThMckFTT1ZpMDFydjhHTFBlY251TkkyTklSVkR0NTUzbjc5aDVfZUJSRmtKX3dtREcwN0NOTGVlZVllcnBPMThrRUNwM0puUzZfWks4dw?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 09 Dec 2026 04:38:45 GMT
- [台股一片綠油油！高價股逆勢突圍 健鼎等3檔亮燈漲停 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE8tcEM4eFFXa05DWXlFM3cxTUVPUUUzZEpTaFZnMjUzdjdleWtEYy1UMXVTTFM2TGVTU1A4ZmpvRTJBRGtSRnhkXzhhR3EyNmEtc1M2aWdKMGxDQdIBX0FVX3lxTFBSR0t2dVRlZWswalQwR3NOZUd1ZGpLVU11WlN4TDd0RzNoNElxcXlBMEtzQkhQZlFqTHE3WDVqeU9MZ0tVeFpqQ2REVkgzSTBKQTdDOGJoS1VVNFhhd1lv?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 08 Dec 2026 11:00:00 GMT
- [台股早盤跌近400點　台積電最低2105元 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1CcXdfSDZkazg2bzBvSlhPNDlsQUFOcUljQmVMM3VKYUV5d3ZybW8xemNHYnZISWFJQWs2eUQyQVdYS253MXdTSnhuWnB6ZHBTSjRnbmRKOVhId9IBX0FVX3lxTE04Mjd3M2I0Smp5TmUzR2NJb091ckJRQXVCODZYRTZ6V2l3Y0NZaWJ0WXVjeGZrVlpTdXZKSGs4OGZvdXE4SUlmaXNYM2UwUHVXSkx5OWdIZW5yTVdGYjlJ?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 09 Dec 2026 05:40:24 GMT

## 新興題材：CryptoRank

摘要：新興題材：CryptoRank 相關新聞集中在：AI Chip Stocks: Nvidia, AMD and Broadcom Attempt Recovery After Selloff - CryptoRank

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -36.54% | -41.18% | 129.86 | 228.38 | -43.14% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | 0.00 | -11.00% | N/A | 418.96 | 516.10 | -18.82% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 新聞直接提及 | 0.00 | -4.31% | -15.74% | 312.04 | 446.77 | -30.16% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AVGO：新聞直接提及「Broadcom」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AI Chip Stocks: Nvidia, AMD and Broadcom Attempt Recovery After Selloff - CryptoRank](https://news.google.com/rss/articles/CBMiqwFBVV95cUxNR2RNX2g3UWd1c3dsaFdOZW5DTFFrR2JKaGpTLUJyUk1IcVpxemR2R0dqY2VKSGhYME55eERLOHM4dHJwS2tQWUs4UEd4Y0J0RGN1LTkwUDBZcmI2R0FfWWpZUlU1WWo3Tk9hOFhSRUtVVzlPM3RoVTZNaG9aUFF0dl8tWFNlRUlMX3dpS25GVlFST3EzUFBpUy1GTkYtQmpfczdremxObUpGVXc?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 08 Dec 2026 20:38:09 GMT

## 關稅與供應鏈轉移

摘要：關稅與供應鏈轉移 相關新聞集中在：周春米連任拚產業升級半導體供應鏈成招商新引擎- 要聞 - 工商時報；東協財經／達明機器人打進法商Thales全球供應鏈導入巴西新加坡產線| 產經 - 中央社 CNA

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| AAPL 蘋果 | 產業/供應鏈推估 | 0.00 | +11.74% | +34.02% | 354.05 | 354.05 | 0.00% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2317 鴻海 | 產業/供應鏈推估 | 0.00 | -4.82% | -4.19% | 215.50 | 289.00 | -25.43% | 不適用 | 16.57 | 13.13 | 1260.80B TWD / 49.33% | 2026-12-01 |

關聯理由（前 3）：
- AAPL：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 tariff, supply chain；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2317：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 supply chain, tariff；其中 0 篇新聞出現相關標籤。

### 主要來源

- [周春米連任拚產業升級半導體供應鏈成招商新引擎- 要聞 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE12Nlp1cVBTSUgzcXQ4S0dpb25KSzRNNl92Y2V5cXlXT2N2cVhEWDQ2V2oxRERETDVZbDRkTE9HU01XUVgtc0VqUmltZnhMUklEMjZtb3d3dmxIN1dPemFj?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 09 Dec 2026 04:38:00 GMT
- [東協財經／達明機器人打進法商Thales全球供應鏈導入巴西新加坡產線| 產經 - 中央社 CNA](https://news.google.com/rss/articles/CBMiXkFVX3lxTFA0MnJlN2Z2bGVCakduMWJnU2xvRnZUUElCaC1lNDV4S2NBQ2pEeFNwUGMwRTZWMmRHSUdxeDdsY0ZfZUFCbHlwcTF4aklfVWJFNEliVldZMXBldWZ2Ymc?oc=5) - Google News source discovery | 中央社財經 Wed, 09 Dec 2026 03:05:00 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：靜待 Fed 決策 台股量縮收跌343點！權值股熄火 AI、光通訊仍有亮點 | 市場焦點 | 證券 - 經濟日報；INTC Stock Slides Overnight: Intel Sees Nvidia Taking AI Server CPU Share — But Bets AI Agents Could Double Its Opportunity - TradingView；Intel Stocks Fall 5.32% as AI Selloff Outweighs 78% Data Center Growth - TradingView

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | +0.28 | -38.16% | +21.35% | 55.35 | 114.68 | -51.74% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 新聞直接提及 | +0.27 | -36.54% | -41.18% | 129.86 | 228.38 | -43.14% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | +0.27 | -11.00% | N/A | 418.96 | 516.10 | -18.82% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | +0.03 | -7.99% | -6.58% | 2,120.00 | 2,480.00 | -14.52% | 背離 | 98.27 | 21.68 | 586.89B TWD / 59.71% | 2026-11-01 |
| MSFT 微軟 | 產業/供應鏈推估 | +0.02 | -5.99% | +21.42% | 476.88 | 507.29 | -5.99% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | +0.02 | -4.31% | -15.74% | 312.04 | 446.77 | -30.16% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | +0.02 | -8.50% | -5.78% | 527.00 | 703.00 | -25.04% | 背離 | 17.55 | 30.88 | 88.62B TWD / 47.13% | 2026-11-01 |
| 2454 聯發科 | 產業/供應鏈推估 | +0.02 | -5.51% | -9.25% | 3,605.00 | 4,920.00 | -26.73% | 背離 | 62.35 | 60.72 | 55.03B TWD / 5.77% | 2026-11-01 |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC、Intel」，共 2 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。 方向判斷命中詞：fall, growth, 受惠, 創高。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。 方向判斷命中詞：fall, growth, 受惠, 創高。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。 同時符合主題標籤：AI, GPU, datacenter, AI server。 方向判斷命中詞：fall, growth, 受惠, 創高。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [靜待 Fed 決策 台股量縮收跌343點！權值股熄火 AI、光通訊仍有亮點 | 市場焦點 | 證券 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTFBMWmlqSXFBU2FJdWxRaEFVYjlDZWdLR1VDUkViWTEtX1ZGQWFIVUxrMEo0MlNpc1FHdmp3VlVoMTlfQnh6ZmFVWlRKbGlLVzB6MFdYTDZWeHFudw?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 08 Dec 2026 08:00:00 GMT
- [INTC Stock Slides Overnight: Intel Sees Nvidia Taking AI Server CPU Share — But Bets AI Agents Could Double Its Opportunity - TradingView](https://news.google.com/rss/articles/CBMijgJBVV95cUxOMU5tQmxNajRHNFNjTjQxQk90YkM5QTU0Szg2ZjkwZGNOVmd4U2t2SW5nT1FUVzhTSmJBVXMxZHhjejdOMUdTRWpkSDlIcTcwNFdhWWk2X2tON3ZUWE5lLTN4a3pfWnJ1TFpMQXR3VjB0S000S1VmV2VoSF9pbTVWYzZGeWxsM1BPMGQwOUJEX1NBM29aYkludk0zcjdOYVFvdmYxbzJWSHFUMkJwYUVQZThMbnRyUlFKb0NzQk1JLWxLbVY2VUhTT2lJWC1yYXF0ai1xVnJ4MHROS0FaMzFBVkFmNjJncHAzUmI5NGh6U25MR1BVeTVVMl9tMEY3emVEdllwS1A4d2FxZjVwUmc?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 09 Dec 2026 04:21:00 GMT
- [Intel Stocks Fall 5.32% as AI Selloff Outweighs 78% Data Center Growth - TradingView](https://news.google.com/rss/articles/CBMixwFBVV95cUxNdVdLdU5vSktyRm9VcWYyd3BiY1Vqc1hONHpkQnpoYllBbktnR0thUS0wdnNQMW1rT3ZBOFNTN1FWdW5ldzFOcnJ4VFpLSlN2MUJrWUphLVAtV0ZoZkJvSTFsN21NVGY2R0NRTmxnUWJpVzQ4MHJjNDFDN0RwMTBfSUd4dUJLUHZBMWdXR1NCZVBKdEhhY2RaQ1BGRC1LcElOMW9UQ0hGUUhsVTNDMERudGVBanZaMDNYVmF5dERzSWtpa1JzX0NN?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 07 Dec 2026 17:39:01 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：INTC Stock Slides Overnight: Intel Sees Nvidia Taking AI Server CPU Share — But Bets AI Agents Could Double Its Opportunity - TradingView；Intel Is Falling Despite Reported Tesla Chip Talks. Is the Selloff a Buying Opportunity? - 24/7 Wall St.；AI 晶片測試時間拉長，高盛挺京元電將受惠目標價 278 元 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | +0.28 | -38.16% | +21.35% | 55.35 | 114.68 | -51.74% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 新聞直接提及 | +0.23 | -36.54% | -41.18% | 129.86 | 228.38 | -43.14% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| TSLA 特斯拉 | 新聞直接提及 | +0.21 | -8.78% | -0.88% | 364.70 | 456.56 | -20.12% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | +0.02 | -7.99% | -6.58% | 2,120.00 | 2,480.00 | -14.52% | 背離 | 98.27 | 21.68 | 586.89B TWD / 59.71% | 2026-11-01 |
| 2303 聯電 | 產業/供應鏈推估 | +0.02 | -6.12% | -6.22% | 86.50 | 164.50 | -47.42% | 背離 | 6.80 | 13.13 | 24.95B TWD / 17.50% | 2026-12-01 |
| AMD 超微 | 產業/供應鏈推估 | +0.01 | -11.00% | N/A | 418.96 | 516.10 | -18.82% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | +0.01 | -30.62% | +61.30% | 665.15 | 971.00 | -31.50% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | +0.01 | -11.39% | -4.55% | 89.60 | 291.88 | -69.30% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC、Intel」，共 2 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- TSLA：新聞直接提及「Tesla」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [INTC Stock Slides Overnight: Intel Sees Nvidia Taking AI Server CPU Share — But Bets AI Agents Could Double Its Opportunity - TradingView](https://news.google.com/rss/articles/CBMijgJBVV95cUxOMU5tQmxNajRHNFNjTjQxQk90YkM5QTU0Szg2ZjkwZGNOVmd4U2t2SW5nT1FUVzhTSmJBVXMxZHhjejdOMUdTRWpkSDlIcTcwNFdhWWk2X2tON3ZUWE5lLTN4a3pfWnJ1TFpMQXR3VjB0S000S1VmV2VoSF9pbTVWYzZGeWxsM1BPMGQwOUJEX1NBM29aYkludk0zcjdOYVFvdmYxbzJWSHFUMkJwYUVQZThMbnRyUlFKb0NzQk1JLWxLbVY2VUhTT2lJWC1yYXF0ai1xVnJ4MHROS0FaMzFBVkFmNjJncHAzUmI5NGh6U25MR1BVeTVVMl9tMEY3emVEdllwS1A4d2FxZjVwUmc?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 09 Dec 2026 04:21:00 GMT
- [Intel Is Falling Despite Reported Tesla Chip Talks. Is the Selloff a Buying Opportunity? - 24/7 Wall St.](https://news.google.com/rss/articles/CBMiygFBVV95cUxQbWdQZWV4a0haQWxvMTFqTHZnVXBObkhiTDdZRVV1YjgyZHBhN1kxblBpTTNaeUFJX0lWUHd3TWZKWnhmUy01cG9HTGpQa2tRZWNXVlV4dnFwa2phZVhLY2g4eXUtT1lkV3kwc0xYWHh4bTlWSmp3OHhFTnhaTmNsNG5wcUttbUJ0V2NaQWdqRFlEMm1BRUVZZTVXdmx5NHR5RklmeUdpZ2lINkNJUDI5VlRVQlhpWFpPV2FxaFdUaFlVZHhiRWZUQ3hR?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 07 Dec 2026 14:03:00 GMT
- [AI 晶片測試時間拉長，高盛挺京元電將受惠目標價 278 元 - TechNews 科技新報](https://news.google.com/rss/articles/CBMieEFVX3lxTE1CWHUyYjkzN2t5ZkltY3NkSUNBTlZiZ2p1Z3oxTTBKTzBia2xiU3QyRmZjemlDbjFhM3ctZGdTcEJqRjFFMjcxUU9yM09FUzBtcDN3RU91eVVjSDViNjlBTFNBZW5IcWRoaVBQTXc3UFNVTnRNWU40QQ?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 09 Dec 2026 02:10:11 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：散熱營收創高股價卻不同調！奇鋐、健策、富世達誰更有戲？法人估它明年獲利暴增220％ - 旺得富理財網；ASIC 加速導入液冷，外資看好散熱雙雄 2027 年營運動能 - TechNews 科技新報；Samsung shares fall after $14.5 billion Modexus buyout deal to expand AI cooling business - CNBC

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | +0.26 | -14.12% | -9.83% | 2,545.00 | 3,435.00 | -25.91% | 背離 | 90.78 | 28.91 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐、散熱」，共 2 篇新聞命中。 同時符合主題標籤：thermal。 方向判斷命中詞：創高。

### 主要來源

- [散熱營收創高股價卻不同調！奇鋐、健策、富世達誰更有戲？法人估它明年獲利暴增220％ - 旺得富理財網](https://news.google.com/rss/articles/CBMiakFVX3lxTE5JMHhEbnFIcjdQTXdCQk1aUDR1ZmdWZC1wVkFvYUtKM1BKOFF5dVB5eFNJWnJmaFE5M3dINGcwTkU2T2JwR205QXhoeno2a28zeEJmRGZnMnhmNXUxaTlWTG1KRzFmVGZKb2c?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 08 Dec 2026 07:03:29 GMT
- [ASIC 加速導入液冷，外資看好散熱雙雄 2027 年營運動能 - TechNews 科技新報](https://news.google.com/rss/articles/CBMia0FVX3lxTE9BSGNMN19ZRnVKQWhKSFpfcFc1eDdKVk9EbDBXZVhPTF84UEd4U1pxZkhKS1JiWEkxMEJsSldEakZHWWFVQ1h4QUNZTlRxS0ppelNVVXhWemU4RThDbjFDaG1YREdQVFYwcEpF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 08 Dec 2026 01:46:40 GMT
- [Samsung shares fall after $14.5 billion Modexus buyout deal to expand AI cooling business - CNBC](https://news.google.com/rss/articles/CBMiggFBVV95cUxQMTNlX0NJbk5jRUN6eTMzREFGREtMbi03WXZVanptY0xScGxKRjB3NjlzQ0Fwd0RTX2VwOU1wQThCdUg0aW4yMEhNQkFYcVJiU3V0WDhsSFNtU0dIa3FfTkhJSXg3X1lUQjlkUFNCZFdSVFJfZmdzQkd4Ym1xM055Ri1n0gGHAUFVX3lxTE9XZmFIVXZXNExIWGx6R3VVaGVzdnNoTU5kbWZxRk5VREt3dmoxRHJyWTlNN3ROeHRxeWlCclRpZHA1MnVBVTBHeWsxbkV6ckxHWi1vdUJWa0hhVVRIbVVYTHFzLW1HWVhFRnRDYkc2amlsOUF4aWh4Q3FJVEFVb0VDeWZCNVlycw?oc=5) - https://news.google.com/rss/search?q=site%3Acnbc.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 08 Dec 2026 23:24:15 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：美股指數期貨最新報價 13:37-台股 - MoneyDJ；國票證券：台股觀望氛圍籠罩，量縮整理格局- 新聞 - MoneyDJ；統一證券：台股量能萎縮，技術面維持弱勢整理- 新聞 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [美股指數期貨最新報價 13:37-台股 - MoneyDJ](https://news.google.com/rss/articles/CBMiigFBVV95cUxOa2ZyeTJRRExfdkN0N0l6Qy0wWWIzdTJNVkUxU192TERwMzJDcTZPX1ZObFFfWXp0RmdCcDJFTGdyMFYtX0xsSkJHQWdwUjVLbkFKaVZzS04zVTMwWUJtckVJY0MzVVc1THNqWnNDbVRESTFZeWM5Q1BUSi14TTUzMlQ2TlFCbFlyZlE?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 09 Dec 2026 05:48:16 GMT
- [國票證券：台股觀望氛圍籠罩，量縮整理格局- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMivwFBVV95cUxOZUthWWdac3lYZ0tOcjZlUWViaV9kTnFRU1pYaDRjRHBsTlJDdGVrOXhQZzhFOFRRdFZYS1NENjZOYXlfSVZKOTZHTGk4NFY1VkJIVTA1QkVqS0E1WUxVMzhPZl95ZFpXTjdobW5vMUhOa2E0dWhjWG4xX1FoUXhTaHFna0lJN002NXlwSUxyRXZhZzNLMGdBWEVZX0FzcXpWazlLd2JnN2RpZ25ZWHI2YTZiVDFhTElsTWN3MjFaMA?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 09 Dec 2026 00:50:00 GMT
- [統一證券：台股量能萎縮，技術面維持弱勢整理- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxOYmU3SEVzS015T1Q3VFZsUUYyZ2R4eWtUT3htRWdza0hnek5VLW54UHZjaFBmSVFDbllqUG1oVjJNNzltb0pXVjRMUHk2YWphUFAtSjJzNlJoT0UxT0Z5M3cxcDRJQUloVnJreU10YjNHa1hZdFd4bF9rM3g4Q0RKR2JwWTE3a09FZVp2ci0tZVZPdw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 09 Dec 2026 00:50:00 GMT

## 新興題材：11月營收

摘要：新興題材：11月營收 相關新聞集中在：可寧衛*11月營收寫次高；今年獲利看增2成 - MoneyDJ；福貞-KY 11月營收轉雙增，前11月提前改寫年度新高 - 產業 - 新聞 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [可寧衛*11月營收寫次高；今年獲利看增2成 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxNNFFLTEp3ak1XbzAyU3pOdjZBN1k2LXFfcEo3Sk5yWF9uODhNUHljdGhPZHNsVkdRdGtMYWZEX3l0WVdtTGMzU1RMVXduQXFWVEpYRTlrcUVwYTUyZ01ZMTkxajI2MHRFMS1xak1waE5aTXdXY2VOVWxHV0QyWkJzQkF0VWlkWE5NMkFIZV83YzZTZw?oc=5) - Google News source discovery | MoneyDJ Tue, 08 Dec 2026 04:22:00 GMT
- [福貞-KY 11月營收轉雙增，前11月提前改寫年度新高 - 產業 - 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMiggFBVV95cUxPM3NHazFpN1FmZjFzOHlKdmxTbGJUR2Q3M1BXWGFKWnJ5ZUFHS3FZMDgzc2YtZURIQ1BhMXg3UWdUSG1PRkxveEQxcTVkMDZMWnBHMW11WERQZG0tc1pBMFYwUjEtSVdaVTRlUDJWdjRmN29FMTk3WExHUkxHYTFObzNn?oc=5) - Google News source discovery | MoneyDJ Wed, 09 Dec 2026 03:20:00 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
