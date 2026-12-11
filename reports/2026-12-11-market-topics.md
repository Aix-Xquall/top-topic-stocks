# 每日股市熱門話題分析 - 2026-12-11

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **綜合市場情緒**｜負向｜熱度 41｜市場確認 86.89｜同向 1/1
2. **AI 伺服器與資料中心**｜負向｜熱度 17｜市場確認 100.00｜同向 8/8
3. **新興題材：MoneyDJ**｜負向｜熱度 11｜市場確認 86.89｜同向 1/1
4. **記憶體與 HBM 供應鏈**｜中性｜熱度 8｜市場確認 N/A｜同向 0/0
5. **半導體與晶片供應鏈**｜負向｜熱度 4｜市場確認 100.00｜同向 8/8

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.22（樣本 18）
- 5日相關係數：0.02（樣本 16）
- 同向比例：18/18

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 綜合市場情緒 | 86.89 | 1/1 | 0 | +5.63% | +11.06% |
| AI 伺服器與資料中心 | 100.00 | 8/8 | 0 | +16.10% | +8.95% |
| 新興題材：MoneyDJ | 86.89 | 1/1 | 0 | +5.63% | +11.06% |
| 記憶體與 HBM 供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | 100.00 | 8/8 | 0 | +17.17% | +0.35% |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：Rubin需求 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：躲過跌停 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價呈負相關；應檢查正負向詞庫，並降低新聞直接提及但股價背離的權重。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-12-10 | -0.33 | -0.01 | +16.00% | 25 |
| 2026-12-11 | -0.22 | 0.02 | +100.00% | 18 |

## 歷史回測摘要

- 回測日期：2026-12-11
- 近5日 3日相關：-0.14
- 近5日 5日相關：0.06
- 同向比例：+35.71%
- 權重狀態：未調整

- 方向準確度：+35.71%
- 信心排序準確度：-0.14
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

摘要：綜合市場情緒 相關新聞集中在：台積電 ADR 溢價要沒了 台股怎麼辦？ - 經濟日報；台股重挫量縮 持股汰弱留強、分批布局取代積極加碼 - 經濟日報；台股重挫逾5%、失守3.7萬點 金管會回應了！ - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | -0.42 | -5.63% | -11.06% | 2,010.00 | 2,480.00 | -18.95% | 同向 | 98.27 | 21.48 | 561.91B TWD / 63.53% | 2026-12-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。

### 主要來源

- [台積電 ADR 溢價要沒了 台股怎麼辦？ - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE9MOEx3anF6bGdhVzJoUGo2WlFBbk1QT1hSaWFnVUxtd2tZRW5XdjZvTWphR3g4WVJOazRGYVVabTg1VVdhSndxcUFTc0lXQW5PS0Z1cDZSVHpTd9IBX0FVX3lxTE5makpuTi1ialhEOW5YbnlkeHZSVXVIM2dXNW9SbVNUMmlOdWlsUUxYR1l3UjM5S1NHbEpzVVJaX2RMLVVKRndOdkxKeUp5WTd3OS1BUmxiQVZhLVNOVjJv?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 11 Dec 2026 08:35:22 GMT
- [台股重挫量縮 持股汰弱留強、分批布局取代積極加碼 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTFBRZE94RU4wTHhkUC16TXBxam1SUWJoZ2RmSkNkamo5TVY0SmdZX2dWTjhHRlc2aE1tUEFpalhJVmJWVWg3WHpONDd0SGE3ZkJMZkNVeWNmNWNOZ9IBX0FVX3lxTE5UY1NlMno4YkFBaXFxTkxRaGZOcENLd2Z0U0VXMDJqb2NHVU1hMW9sc1RLSGlkUU1GLUNzSy1NaVQ2N3VJNDRmOU1ZalFsT2ZOdXZoTlJ1aE5ZMVNmVWlZ?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 11 Dec 2026 09:10:32 GMT
- [台股重挫逾5%、失守3.7萬點 金管會回應了！ - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE9kNm1zY1JjZTQwZW1sRlFYTWVNT2VFTExHbXlBeE5kYUFRd1k4SjVxcFpQSXNJaEJOWkRqb1dOc3J3akw3amlNT2NKYU8tWXY0Sl93U2RUaUhhUdIBX0FVX3lxTE1DVGdKLWY4ZGhFc0hCZDNBeGJiYUlvSXVVMWViWUxhMWZEREh6VW5xOWVQZjNCek5BazRHVXAzZXhRbERTUVRCamduTnJUTnViZXV6V29fOFNCanZxeTlV?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 11 Dec 2026 10:34:47 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：AMD Falls 4% Despite Broadcom Gaining 4% After an Upbeat Earnings Report, as AI Chip Stocks Go Their Separate Ways - 24/7 Wall St.；美國 AI 模型拉開領先差距！性能霸榜前十、連低成本優勢也逆轉中國 - TechNews 科技新報；Fed 升息威脅 AI 融資 甲骨文恐淪墮落天使、債遭拋 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| AMD 超微 | 新聞直接提及 | -0.53 | -13.44% | N/A | 407.45 | 516.10 | -21.05% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 新聞直接提及 | -0.50 | -1.05% | -12.87% | 322.66 | 446.77 | -27.78% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 產業/供應鏈推估 | -0.08 | -40.48% | +16.82% | 53.28 | 114.68 | -53.54% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | -0.06 | -38.64% | -43.12% | 125.57 | 228.38 | -45.02% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | -0.06 | -5.63% | -11.06% | 2,010.00 | 2,480.00 | -18.95% | 同向 | 98.27 | 21.48 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | -0.04 | -12.95% | +12.44% | 441.60 | 507.29 | -12.95% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | -0.04 | -8.92% | -15.37% | 490.00 | 703.00 | -30.30% | 同向 | 17.55 | 30.77 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | -0.04 | -7.68% | -9.48% | 3,485.00 | 4,920.00 | -29.17% | 同向 | 62.35 | 61.04 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。 同時符合主題標籤：AI, GPU, datacenter, AI server。 方向判斷命中詞：falls, 恐, upbeat。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AVGO：新聞直接提及「Broadcom」，共 1 篇新聞命中。 同時符合主題標籤：AI, datacenter。 方向判斷命中詞：falls, 恐, upbeat。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, CPU, server CPU, x86；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：falls, 恐, upbeat。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AMD Falls 4% Despite Broadcom Gaining 4% After an Upbeat Earnings Report, as AI Chip Stocks Go Their Separate Ways - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi6wFBVV95cUxON0tLbTRtc25POHBacHBMdjcxcTVnVmNqcWpiOG1QTHptSVc5WmFvLVBmdnpPVXl3RjhZYWRlWS1XRGdNN0FKVThjWG1BWUdUdXMwc0YxYVdJVldZU0JZSkwtQnY5TjMyNnNOdjQ4UkVtMjZtNVBBaTY0Wk5SdHJKZWZwandoOWtnNjVkV1VDX1h0cjZ2TEdzN0dRcTJEVWZjN1VKZ2lUTFhpcms1RVNNZ0tIUUE3dl91cUZ3Q0s3UTZ4WEFmMnlNQWdBOEgwdnBtZDEwdTh5dTJ6QnJEcGV2TVFidERuQkpYLVpR?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 10 Dec 2026 17:04:00 GMT
- [美國 AI 模型拉開領先差距！性能霸榜前十、連低成本優勢也逆轉中國 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiogFBVV95cUxPZ3V0OFVEaU14cVIzQ0M2cDBrQ3UwVlVKV1Q2d2htSHAzR0dZdVRtd2dqVGVGTlBnLXduZk5XcjBBMVBIY2lXZHZPU0tBOVVJT3BlTk9oREFKVDdHUHdqeFNGLVhRaHBMRnpfUUJPTUdDSW9yOTRobXhlcGpMLXRGSm9ScEk4bnZfN0M2NDR4a0FBeGdSSVRlZ3RkeGNxS0s0N3c?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 11 Dec 2026 02:34:26 GMT
- [Fed 升息威脅 AI 融資 甲骨文恐淪墮落天使、債遭拋 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiugFBVV95cUxOOEpxRlhJSmZZY3QtWEY4dWpucUw3aGVRdjBRVGktUk1kMmdzeW5rMlhHR3o0Y1lWclphVGZJQzlSeGEyS09JejM2emhfODBsLWtJX2lGT2Q2TGcxeG9iU3FTWjA0RVluZVppSW9kc3RIZmc5WjNsSmY3UmpIWEpYRW5yZ19MaURrdGt1UHpDTFY1dTljS3RQOHJwUUk3M0x6cFhscDZIZHRaV2gyclMtcDNSOTJVNzBNQ1E?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 11 Dec 2026 03:01:52 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：《台股盤後》重摔2065點、失守37K；本週下跌一成- 新聞 - MoneyDJ；國票證券：台股短線須提防波動再度放大- 新聞 - MoneyDJ；台股重挫 台幣早盤貶值8.4分 - MoneyDJ

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | -0.42 | -5.63% | -11.06% | 2,010.00 | 2,480.00 | -18.95% | 同向 | 98.27 | 21.48 | 561.91B TWD / 63.53% | 2026-12-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。 方向判斷命中詞：重挫。

### 主要來源

- [《台股盤後》重摔2065點、失守37K；本週下跌一成- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPT24tTkJvWlNOc2dTTEN2eC15Slo5azdHLXRoVkxlMzJtTlYzZEQyaEpaRFNoX2tCSlJmVXRKX2Z2REM3Zm5lcnFMOFRGVVl0ekI3QUpNZ1JKdTdhWVlucmp6NlVWUzNuS1NaUmVtWFo3WlRRRjRfNlN4Q2ppVG9WMmJ5RGV5ajQ5M1h0azRsZGNZZw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 11 Dec 2026 08:05:00 GMT
- [國票證券：台股短線須提防波動再度放大- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPRmdMUGFuOUstV2RRMFVJMFpraXYzbnJsY2RCLUgydW0tYkZnemYwYUZmX0diVVdDTExYaUNTMmdZY2N6bURWUWYxVGlZMV9fcFJmWXpVUWFOeWlsTWx1Z3BPQWhGZFgzMkpIbXpnazk2T2JHNTZSZEZ2cFdnYlBQSzhnRnczZVhfNVBSNjBuNk42QQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 11 Dec 2026 00:49:00 GMT
- [台股重挫 台幣早盤貶值8.4分 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxQTTdGamUtYjZPZGFSTUc5dVpMLXlnVEtDOVVxMV9vVFdVMUMwRUZGRk1TUDdNNmpGTVF5YzBUcVpDME80eGZneWJ3Q1Vmci1KM0NEa1l1dGVzczBTdFJ5SGpXNEJaakxUS2pfSERhTzJWNkFBLXZQLTM2eEF3TE10SnJXLW5pWUVSNk1aUkc5ZGpvdw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Fri, 11 Dec 2026 04:51:00 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：Prediction: These Will Be Micron's and Sandisk's Stock Prices by the End of 2027 (Hint: Only 1 Is a Buy) - Yahoo Finance；UBS Names ‘3 Top Memory Stocks’ to Buy — and Leaves SanDisk (SNDK) Off the List. Here’s Why - TipRanks；A 60-Year-Old Who Bought 1,000 Micron Shares at $264 a Year Ago Just Watched It Climb 3% Despite a Report That China's YMTC Plans 4 New Factories. Here's How Much His Gain Has Grown - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | 0.00 | -25.97% | +72.12% | 709.77 | 971.00 | -26.90% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | 0.00 | -5.95% | -15.52% | 85.43 | 291.88 | -70.73% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -38.64% | -43.12% | 125.57 | 228.38 | -45.02% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、memory」，共 6 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk、SNDK」，共 4 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 HBM；其中 1 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Prediction: These Will Be Micron's and Sandisk's Stock Prices by the End of 2027 (Hint: Only 1 Is a Buy) - Yahoo Finance](https://news.google.com/rss/articles/CBMiqAFBVV95cUxQekpyTFdZTUpfRnJOTk1ITFJNSExPNWVxcVBrdTRtNjBib3dFbUNJTGpEYVRxVXNENTlFWlFxalBXWDBCV04ySG56dnkwektWZTY3ZlQ2dWtuVWNLNEdkNXJQTWVNcmlWdVFnRFdSVm8xTWdad01nb3RVZ0k3dm1fUFE5R2lfZFFob2VCQWgzSHVPMkcxNFlTdVFmRWVaVFdMaXVDSGc4azg?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 10 Dec 2026 15:05:02 GMT
- [UBS Names ‘3 Top Memory Stocks’ to Buy — and Leaves SanDisk (SNDK) Off the List. Here’s Why - TipRanks](https://news.google.com/rss/articles/CBMiswFBVV95cUxPOU1vcDVTRW1BaEY2OUZzMk1vbVg4VUtrUFhlQU96M0hKOVVackYtczd6SkhPeUhIZ3hzOHZvN1dPbGlrYU9LVVdQWmFBMV9YR1pUT3VldXJRQlFabHA3T0tzaldwbWpHb0VDTXZCVFBOTk9qVmtac2cwV1pQSWpMSDdsT3A1QXFsZGxlckx4TzhDTzVkSHk3VnpPeXlXZ2lLd1pkdW9oNEh4c0JIaXk1TzNXMA?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Fri, 11 Dec 2026 08:21:21 GMT
- [A 60-Year-Old Who Bought 1,000 Micron Shares at $264 a Year Ago Just Watched It Climb 3% Despite a Report That China's YMTC Plans 4 New Factories. Here's How Much His Gain Has Grown - 24/7 Wall St.](https://news.google.com/rss/articles/CBMiwAJBVV95cUxQUFZ0VEJHSnFyMHcxMUdGUmFPS3M5cGV2QzJCeUozQWd6Z3FJSXp2QzlKaEVmMVZNWXJvcE1jVU1aQlZiV0pBWUJFaFRPUmNNNEFKQm83ZkI2MVMxNm1qUHlEVFdna3p1WTBPUE5DcTBmbldlX2lxSUt6WjBsVGI4bUtETFQzYlNpaFhkU2ZhOVNBa3NZRW9KdWZFWG9wMlc4VE5oR25rckgxbEpqWm5yWG9PY2JfbXpmNkY4TTdaRGFSS2lSbEdhRmhISEVreVZWWnNsVG5jcGgtYVlYSVUxbERyaXlHMDZWUkdab3doMlZRMFhhMEpDWXBPMEtoSnA2LUF0a0lwbUVwODRkTXVvYkowUF9FVkRrU2dXTzBvVXFQZGZGaFFmb3QtLXpEYWQ2YVNYQkphSzUyQXBCRUF2Wg?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 10 Dec 2026 15:07:00 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：AMD Falls 4% Despite Broadcom Gaining 4% After an Upbeat Earnings Report, as AI Chip Stocks Go Their Separate Ways - 24/7 Wall St.；Intel falls 7% as broader market and chip peers decline (INTC:NASDAQ) - Seeking Alpha；Intel Slides 5% as Chip Stocks Extend Their Selloff, Leaving It Down 10% for the Week but Still Up 48% This Year - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | -0.57 | -40.48% | +16.82% | 53.28 | 114.68 | -53.54% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | -0.50 | -5.63% | -11.06% | 2,010.00 | 2,480.00 | -18.95% | 同向 | 98.27 | 21.48 | 561.91B TWD / 63.53% | 2026-12-01 |
| AMD 超微 | 新聞直接提及 | -0.49 | -13.44% | N/A | 407.45 | 516.10 | -21.05% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 新聞直接提及 | -0.49 | -1.05% | -12.87% | 322.66 | 446.77 | -27.78% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2303 聯電 | 產業/供應鏈推估 | -0.05 | -6.19% | -8.85% | 83.40 | 164.50 | -49.30% | 同向 | 6.80 | 13.01 | 24.95B TWD / 17.50% | 2026-12-01 |
| NVDA 輝達 | 產業/供應鏈推估 | -0.04 | -38.64% | -43.12% | 125.57 | 228.38 | -45.02% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | -0.04 | -25.97% | +72.12% | 709.77 | 971.00 | -26.90% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | -0.04 | -5.95% | -15.52% | 85.43 | 291.88 | -70.73% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC、Intel」，共 2 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。 方向判斷命中詞：decline, falls, upbeat。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip, foundry。 方向判斷命中詞：decline, falls, upbeat。
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip。 方向判斷命中詞：decline, falls, upbeat。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AMD Falls 4% Despite Broadcom Gaining 4% After an Upbeat Earnings Report, as AI Chip Stocks Go Their Separate Ways - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi6wFBVV95cUxON0tLbTRtc25POHBacHBMdjcxcTVnVmNqcWpiOG1QTHptSVc5WmFvLVBmdnpPVXl3RjhZYWRlWS1XRGdNN0FKVThjWG1BWUdUdXMwc0YxYVdJVldZU0JZSkwtQnY5TjMyNnNOdjQ4UkVtMjZtNVBBaTY0Wk5SdHJKZWZwandoOWtnNjVkV1VDX1h0cjZ2TEdzN0dRcTJEVWZjN1VKZ2lUTFhpcms1RVNNZ0tIUUE3dl91cUZ3Q0s3UTZ4WEFmMnlNQWdBOEgwdnBtZDEwdTh5dTJ6QnJEcGV2TVFidERuQkpYLVpR?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 10 Dec 2026 17:04:00 GMT
- [Intel falls 7% as broader market and chip peers decline (INTC:NASDAQ) - Seeking Alpha](https://news.google.com/rss/articles/CBMilwFBVV95cUxPeHNYZ2g4UzJWYzhTWm9BTXNHS3hzd25VUnRNVG9nZHdGLUM0b0tvZ1RPa3hRV05QcGFEYVdwaDQxdmd1RWdrdF9CWnFiN0FBSk1xaHozOFdtTVlKWlpXRjRpaENEb0dPLUlRTXd1VFZHUlJTVTVjUnlFT2M1SEwwR1dYUlpCS2dfNHluX1EwVHFpTHZPR19F?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 10 Dec 2026 21:36:31 GMT
- [Intel Slides 5% as Chip Stocks Extend Their Selloff, Leaving It Down 10% for the Week but Still Up 48% This Year - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi5wFBVV95cUxPYjlXeVloaWlVcjNjbnpkdlZ4dHE2OTdlaUlkbmUyRW1iUF9QT0doc09HdU5rV0cxRU1WUk0yOXVEZ2RmTy1NaHZrWlpkczNOX2d6RHptaW1GUlRfdGdfQkRjT21wYmpReEk2dmhNUkFPVjdzeVlOdTQxWndydUVwa0sxRTQ3UWZtXzZBcl9aWTlKV044VlFuS2JldkFQWlA4U1AyVFlJWEQ4am0tVzg2V0NTaExuTE5FSGJrODYyWndvOXdhQkxoV1FzU2RXYkQ5ajdGUjg2aHVDX0M1VDNxaVF3SG1GYTA?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Thu, 10 Dec 2026 18:05:00 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報；Vera Rubin需求帶動 台灣五大散熱廠11月合計營收年增50% - TVBS新聞

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -12.62% | -19.96% | 2,285.00 | 3,435.00 | -33.48% | 不適用 | 90.78 | 28.02 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐、散熱」，共 2 篇新聞命中。 同時符合主題標籤：thermal。

### 主要來源

- [散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE04UXU3RGRUUnBBVElIbVBGZWozMUxfTzNsbE50ejYzRE1pUTJBQ0FNWS03VjRSYlZrUWkzSXhuNHhFQl9teWs5YTJ4QUU4ck1MZ0NneEk3XzF3UdIBX0FVX3lxTE5tclh3dXNNWDhDMnNiYmMyRW1DRFJwZUt6ZlZXMmdEYlhoQU9VR1pSeTVrVUpVT2FWOE1idEkxdXRhYTYyYVpMcnRwaWQ4NGpmRUNTREJUQ2UwNU01N0pF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 09 Dec 2026 08:00:00 GMT
- [Vera Rubin需求帶動 台灣五大散熱廠11月合計營收年增50% - TVBS新聞](https://news.google.com/rss/articles/CBMiTkFVX3lxTE9WTUotbmZqUkRsRjJOZTdDY2hyYXhSblZFeTNnbms2dGYwb3BtOEUtWVNCTnpjdURLRTIxSlZiYmJzS2RhM2RMUERSU0NKdw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 09 Dec 2026 04:04:00 GMT

## 新興題材：Rubin需求

摘要：新興題材：Rubin需求 相關新聞集中在：Vera Rubin需求帶動 台灣五大散熱廠11月合計營收年增50% - TVBS新聞

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -12.62% | -19.96% | 2,285.00 | 3,435.00 | -33.48% | 不適用 | 90.78 | 28.02 | 24.13B TWD / 38.82% | 2026-12-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「散熱」，共 1 篇新聞命中。

### 主要來源

- [Vera Rubin需求帶動 台灣五大散熱廠11月合計營收年增50% - TVBS新聞](https://news.google.com/rss/articles/CBMiTkFVX3lxTE9WTUotbmZqUkRsRjJOZTdDY2hyYXhSblZFeTNnbms2dGYwb3BtOEUtWVNCTnpjdURLRTIxSlZiYmJzS2RhM2RMUERSU0NKdw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 09 Dec 2026 04:04:00 GMT

## 新興題材：躲過跌停

摘要：新興題材：躲過跌停 相關新聞集中在：AI 基建傳卡關！台股重挫逾2,000點 32檔千金股僅「這11檔」躲過跌停 - 經濟日報

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [AI 基建傳卡關！台股重挫逾2,000點 32檔千金股僅「這11檔」躲過跌停 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE8yM0I0S3ZzSktNRXE0cmx4ZTMtRW9ETDQyNUpfNEE5a0FtMmdDalplNV83aTZrRjFKeURGYlEzMENUV25MazZiS2lwd1IxenAyelBmQzliMHJoZ9IBX0FVX3lxTE5EZkoxUXhFM0g1aE0yZ3lIbmp4RWpqbVNHVk85ZUJqR2ZSb1Z5ZW95TkZCaVBYNkxyR0xIY21wSmZ0VDFaUmNDTDBpV0FCTzF4MEctQThSbGxQcTFkVFpV?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 10 Dec 2026 12:00:00 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
