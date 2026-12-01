# 每日股市熱門話題分析 - 2026-12-01

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **綜合市場情緒**｜正向｜熱度 48｜市場確認 100.00｜同向 1/1
2. **散熱與液冷供應鏈**｜正向｜熱度 3｜市場確認 81.28｜同向 1/1
3. **AI 伺服器與資料中心**｜中性｜熱度 14｜市場確認 N/A｜同向 0/0
4. **半導體與晶片供應鏈**｜正向｜熱度 3｜市場確認 57.84｜同向 4/7
5. **記憶體與 HBM 供應鏈**｜正向｜熱度 5｜市場確認 76.67｜同向 2/3

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：0.03（樣本 12）
- 5日相關係數：0.45（樣本 9）
- 同向比例：8/12

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 綜合市場情緒 | 100.00 | 1/1 | 0 | +12.28% | +2.72% |
| 散熱與液冷供應鏈 | 81.28 | 1/1 | 0 | +3.76% | +11.54% |
| AI 伺服器與資料中心 | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | 57.84 | 4/7 | 3 | +5.95% | -12.34% |
| 記憶體與 HBM 供應鏈 | 76.67 | 2/3 | 1 | +18.84% | -8.61% |
| 消費電子與手機 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：OpenAI | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 相關性偏弱；應提高同向價格確認權重，降低泛 AI、泛半導體等寬標籤推估權重。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
| 2026-11-18 | 0.27 | -0.38 | +86.36% | 22 |
| 2026-11-19 | 0.20 | -0.23 | +69.57% | 23 |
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

## 歷史回測摘要

- 回測日期：2026-12-01
- 近5日 3日相關：-0.32
- 近5日 5日相關：0.01
- 同向比例：+43.75%
- 權重狀態：已調整

- 方向準確度：+43.75%
- 信心排序準確度：-0.32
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

摘要：綜合市場情緒 相關新聞集中在：誰最大手筆？三大法人合力再買257億元 聯發科領軍台股續漲420點 - 經濟日報；三大法人買超台股257.3億元 - 經濟日報；永豐金證券「智慧單分享」交易條件一鍵帶入好友 APP - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2454 聯發科 | 新聞直接提及 | +0.43 | +12.28% | +2.72% | 4,160.00 | 4,920.00 | -15.45% | 同向 | 62.35 | 64.26 | 55.03B TWD / 5.77% | 2026-11-01 |

關聯理由（前 3）：
- 2454：新聞直接提及「聯發科」，共 1 篇新聞命中。

### 主要來源

- [誰最大手筆？三大法人合力再買257億元 聯發科領軍台股續漲420點 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE9jQ3QzQU1KWW1ZTml6aDNKX19yaTNSN1k0TzBkSFVPa1dUaXBBQU1MQUdvN3lncFFNTnNNMUpBRXpnQUxRRmxSU2s4aXowbDZCODZCLWg2RkUtUdIBX0FVX3lxTE1BQjVrSHhveWYteXlybjRVNzZQcF9jZmtDQ0R1ajhoY2xIRXBHNUFWc0JvRHRRM1I5S1B6eGktQ2U0Und6ZDEwbTFjQkM3Z0d4TVlwOEs3Wl8wSWcwRHY4?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 30 Nov 2026 08:00:00 GMT
- [三大法人買超台股257.3億元 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1TanR3b0pEWEdXNzlqUnJXbjZScFJwTXBCMXNjUi1kYWhxUS1jckI5UDBxT2VPUVpoTHVtOE1LbHdSMDQ2aWk4eUgwQUVjcXVVWmtSVUUzb0I5QdIBX0FVX3lxTE91d1VpaHVCSnJVaUhMZDdKWm1adC1tWGt6OVdmSkFmRTlueDZHWkJUV21GVlZLVWpJS2wwc29oWWlNbUpnWmVoMVVoTGpKMVlFNU1wdEw2QTZjYTlUTlVB?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 01 Dec 2026 07:21:31 GMT
- [永豐金證券「智慧單分享」交易條件一鍵帶入好友 APP - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1LeEZGUFJYeHNrWnFpbXVzRzh3UHZFVmxvNHRYNDA2QVdSQy1GRzVEYmdFVFdDYXQ5dHRoNVZsR25PWjloOWo1NWo0Zi1wWThBaVB3RXFrVnZzQdIBX0FVX3lxTE90dWczbGlDVG1ZWVo4SjMtQkRDN1NKLUQyNmVCT1ljWDMtTVR2NlUzX2JUQXJXVlFtSl8xWFNaVldrTU91dXQxUGdialBBMnlOYzhTWThvMDU4YVE4MmFJ?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 01 Dec 2026 07:27:48 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：Vera Rubin遞延也不怕？「奇鋐小金雞」水冷升級潮撐營運 第四季可望賺進2個股本 - Yahoo股市；散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報；AI液冷散熱全面反攻！高力強攻亮紅燈 奇鋐突破3000元、9檔同步走強 - 聚財網

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | +0.58 | +3.76% | +11.54% | 2,900.00 | 3,435.00 | -15.57% | 同向 | 90.78 | 33.38 | 22.10B TWD / 34.35% | 2026-11-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐」，共 3 篇新聞命中。 同時符合主題標籤：thermal。 方向判斷命中詞：升級。

### 主要來源

- [Vera Rubin遞延也不怕？「奇鋐小金雞」水冷升級潮撐營運 第四季可望賺進2個股本 - Yahoo股市](https://news.google.com/rss/articles/CBMivgNBVV95cUxPakY3MkktSExna2NmWUxqZU15MWJ3RUMzZ2RWd1R0X1c5dG55bzFTUEM2aDFvM01meTZGdXgzdTR0d0lfQ25NZER3QUYxSzZ5MTM5MWZvQ0w0VkxjMzROZzV5VU40TTNvLW4tejZpOE15eFJBRVBOMi1KZ2JLNjR6YXhXRFZtaXVyQmFQVS1YWk5mUXZ6MXR5UEdXbHk2WU92aERlaC1ITDVpbEFYcUtzOXdIUkNqc3JZMlRjbDMzbG1mVGViaC1fZ0JySGp2Nml2TUZZSDZHbWZ5UVhaWmZHVEhYZjduMzRkVlN5dlJXVTNEY3lvUkIyclZDQTFxaHdUS3llUDdJUGFEQkxhN3lUbU8wcFdaV0tJRmxWcGkzMGw0QnJ2RU9xZTlNSnJmZWlIRWphMklEeFRwYzJWUHUtcThoN2huLUJ6ZVYzdk1HYUROYnh1RTdINzZPemZuUWgwZzc0Z25JeEU5RkhPNG9MQVFnVmlNY0Y0bnJYT2Y0Z2F5T2lST0RhUjM5YTNPVFF6ZXA4SnIxTU1RcTFSdi1RUm9oZU5pdWlJWXFwYVY0WUhab0h3TDRkVmVfdERSdw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Sun, 29 Nov 2026 15:15:00 GMT
- [散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE04UXU3RGRUUnBBVElIbVBGZWozMUxfTzNsbE50ejYzRE1pUTJBQ0FNWS03VjRSYlZrUWkzSXhuNHhFQl9teWs5YTJ4QUU4ck1MZ0NneEk3XzF3UdIBX0FVX3lxTE5tclh3dXNNWDhDMnNiYmMyRW1DRFJwZUt6ZlZXMmdEYlhoQU9VR1pSeTVrVUpVT2FWOE1idEkxdXRhYTYyYVpMcnRwaWQ4NGpmRUNTREJUQ2UwNU01N0pF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 30 Nov 2026 08:00:00 GMT
- [AI液冷散熱全面反攻！高力強攻亮紅燈 奇鋐突破3000元、9檔同步走強 - 聚財網](https://news.google.com/rss/articles/CBMiTEFVX3lxTFA5dXJCTkJiVjVSZEZPSjQ3MUc3SDQtM2NEVlRzYnJHWmFtTkNONU9KcGpFZkcyM0F3S3RKeVF6OUF0OEZhamVCMTZ1U1Y?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 30 Nov 2026 04:35:05 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：This AI Stock Has a Different Path to Doubling Than Nvidia - 24/7 Wall St.；Intel (INTC) Debuts Core Series 2 Processor For Edge AI - Simply Wall St；AI 商機熱 韓 11 月出口翻倍、全年首度破兆美元 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -31.84% | -24.79% | 150.49 | 228.38 | -34.11% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | 0.00 | +25.85% | N/A | 57.40 | 114.68 | -49.95% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | N/A | N/A | 424.54 | 516.10 | -17.74% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | 0.00 | +6.29% | +2.24% | 2,280.00 | 2,480.00 | -8.06% | 不適用 | 98.27 | 23.21 | 586.89B TWD / 59.71% | 2026-11-01 |
| MSFT 微軟 | 產業/供應鏈推估 | 0.00 | +25.49% | -2.73% | 492.85 | 507.29 | -2.85% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | -15.66% | -17.32% | 312.34 | 446.77 | -30.09% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | 0.00 | +11.74% | +7.74% | 571.00 | 703.00 | -18.78% | 不適用 | 17.55 | 32.32 | 88.62B TWD / 47.13% | 2026-11-01 |
| 2454 聯發科 | 產業/供應鏈推估 | 0.00 | +12.28% | +2.72% | 4,160.00 | 4,920.00 | -15.45% | 不適用 | 62.35 | 64.26 | 55.03B TWD / 5.77% | 2026-11-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA」，共 1 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, GPU, datacenter, AI server；其中 6 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [This AI Stock Has a Different Path to Doubling Than Nvidia - 24/7 Wall St.](https://news.google.com/rss/articles/CBMipAFBVV95cUxNeXdGSzJQSjRhSkNwdWtabGFDOExYNzQ4OEMwX2V1eTFXRGhOeWtWSlR2amF1TFJlNkFtNmVfS3JncWR5ZklVUWFIY0QyZW9xN3E5SlJDZjlMei1pRWZWRXl5OWg4cjJaUmtsTExoR3kxZm9EX2RaUGpkM0NUNnFib2E5aUN0VFphSTgxMGxVZjNkaEZmdnlSLV9qdEpiQVNTX3haUg?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 30 Nov 2026 16:03:00 GMT
- [Intel (INTC) Debuts Core Series 2 Processor For Edge AI - Simply Wall St](https://news.google.com/rss/articles/CBMixgFBVV95cUxQczJUSU9qczNPX3Y5SW5OajVjdmxseHl0NWlpWnYxU2xtaVZEdnZ5aDl6aWdGSXlEYjhFZXRyR1VhTnNtbWFCUjVPWmVOMVE0cGpROEFTR3Q5YURMRU5uX2NqOFoyYjIyblpGUU1HUFAwV2VJSzlEX0FsMy1JZ3dFUm5nOUd4X093YkNQSUQ0Z2xOWjJrcURnd1F0ejIzVkljdWJPVF9OMnR6OWhWcktvZkxkZUJ1V3ltSHFpZEJxS0VCemlnNWfSAcYBQVVfeXFMUHMyVElPanMzT192OUluTmo1Y3ZsbHh5dDVpaVp2MVNsbWlWRHZ2eWg5emlnRkl5RGI4RWV0ckdVYU5zbW1hQlI1T1plTjFRNHBqUThBU0d0OWFETEVObl9jajhaMmIyMm5aRlFNR1BQMFdlSUs5RF9BbDMtSWd3RVJuZzlHeF9Pd2JDUElENGdsTloya3FEZ3dRdHoyM1ZJY3ViT1RfTjJ0ejloVnJLb2ZMZGVCdVd5bUhxaWRCcUtFQnppZzVn?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 30 Nov 2026 21:12:17 GMT
- [AI 商機熱 韓 11 月出口翻倍、全年首度破兆美元 - TechNews 科技新報](https://news.google.com/rss/articles/CBMipwFBVV95cUxQVDN4QXZZbWFtUEZwTzM2amtSMEZVQTNOZnlUVW5vQWpGMGloZ1VId1FtOGFpVmRkUFhOLVdZUVlSQzNBZlBCZkhmc1JBc2FiMmlPSU1PUnY0N1ZxRkpHTTRycTV3VmVfQ3VmbkY5aXdqbzE4cmljRWpoZ2tsUkxOOFZubUtJUXlhZFJ1MDgxeWVJaDBNdS0xN3A3cXBaOUNHWHBVc1JGMA?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 01 Dec 2026 07:14:18 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：研調估2027半導體產值破2兆美元 台積電市占衝71.3％ - 工商時報；大摩將博通列為半導體首選標的 看好落後補漲 - TechNews 科技新報；What's behind the surge in cybersecurity stocks. Plus, chip names extend their rebound - CNBC

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | +0.49 | +6.29% | +2.24% | 2,280.00 | 2,480.00 | -8.06% | 同向 | 98.27 | 23.21 | 586.89B TWD / 59.71% | 2026-11-01 |
| AVGO 博通 | 新聞直接提及 | +0.23 | -15.66% | -17.32% | 312.34 | 446.77 | -30.09% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 產業/供應鏈推估 | +0.07 | +25.85% | N/A | 57.40 | 114.68 | -49.95% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2303 聯電 | 產業/供應鏈推估 | +0.04 | +6.76% | -2.37% | 94.80 | 164.50 | -42.37% | 同向 | 6.80 | 13.53 | 25.20B TWD / 18.33% | 2026-11-01 |
| NVDA 輝達 | 產業/供應鏈推估 | +0.01 | -31.84% | -24.79% | 150.49 | 228.38 | -34.11% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | +0.03 | N/A | N/A | 424.54 | 516.10 | -17.74% | N/A | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | +0.03 | +56.89% | N/A | 646.95 | 971.00 | -33.37% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | +0.01 | -6.67% | -19.45% | 94.39 | 291.88 | -67.66% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip, foundry。 方向判斷命中詞：surge。
- AVGO：新聞直接提及「博通」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip。 方向判斷命中詞：surge。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 CPU, server CPU, x86, foundry；其中 1 篇新聞出現相關標籤。 方向判斷命中詞：surge。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [研調估2027半導體產值破2兆美元 台積電市占衝71.3％ - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE14bTk3cGhpeU93WU9tTmNXWU1WSFlrN2hfd0tHRWx6V3BYakNicnlwNktmek1OSktIcnMyc3Zva0QtRWI0V3l1ZXJBU3lpLWEzSzlzdzBPbmozSDhQRmlB?oc=5) - https://news.google.com/rss/search?q=site%3Actee.com.tw%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20OR%20%E7%94%A2%E6%A5%AD%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 01 Dec 2026 06:35:00 GMT
- [大摩將博通列為半導體首選標的 看好落後補漲 - TechNews 科技新報](https://news.google.com/rss/articles/CBMirgFBVV95cUxNUFJsdWkxbVhaS3BEeXlDeEp1Y3pzbTNkbEZWb3g2blVLejlpS0JBWDFCSUloa05zNjBFbDY5b09wMkV0em9CODFBZThxT0tUbWNJbTBONTEwNUNzS1FLLWFjU202UTRTNVNrRm9abk9ETjAxczg5cDNOa3NIWHlOMUFtM2ZtczFKQVFaSm5lcEVSUS1ENXA4Q3VjMHlDeUFKWWZvckJrMlJubVR0Ymc?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 01 Dec 2026 07:00:45 GMT
- [What's behind the surge in cybersecurity stocks. Plus, chip names extend their rebound - CNBC](https://news.google.com/rss/articles/CBMizwFBVV95cUxQLTFmd21wUnpNdnAtYlRFM3pTc2hVaTZibzR4ejRhdnhHMkZEM1AwUmVmNTlsWm03OXV3R3B1Ulhnd3JYWnBWQ2tabTRpMVlCUkVtcW9lNTJkTWxMQWJNTXpxc3dsVG9JU2lIbXNTdGU4NG1XSnRWY3BzQUFPcEF0ZXRwaEowcGVwbzdVSFZidnU2cEZRM2lNRU1HaW9WR1U4V19fUDFlaDNCSDZCTHhFQW5JNHJyMk1xblhoOXpDZW9GVVZHUkVRM2tzVjU5b1E?oc=5) - https://news.google.com/rss/search?q=site%3Acnbc.com%20markets%20OR%20stocks%20OR%20earnings%20OR%20semiconductor%20OR%20AI%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 30 Nov 2026 19:25:53 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：SK Hynix Jumps 9%, Micron Surges 8% as Memory Rally Extends Ahead of Jensen Huang's Congress Hearings; SanDisk Climbs 5% - 24/7 Wall St.；SanDisk Rallies 5% as KB Says AI Memory Demand Is Still Underestimated; Seagate Jumps 6%, Western Digital Gains 5% - 24/7 Wall St.；MU, SNDK, SKHY Jump Overnight: Analyst Says AI Could Gobble Up A Third Of DRAM Wafer Capacity Next Year - Yahoo Finance

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | +0.58 | +56.89% | N/A | 646.95 | 971.00 | -33.37% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | +0.29 | -6.67% | -19.45% | 94.39 | 291.88 | -67.66% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | +0.43 | +6.29% | +2.24% | 2,280.00 | 2,480.00 | -8.06% | 同向 | 98.27 | 23.21 | 586.89B TWD / 59.71% | 2026-11-01 |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -31.84% | -24.79% | 150.49 | 228.38 | -34.11% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、memory、MU」，共 4 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：rally, surge, surges。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk、SNDK」，共 3 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：rally, surge, surges。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。

### 主要來源

- [SK Hynix Jumps 9%, Micron Surges 8% as Memory Rally Extends Ahead of Jensen Huang's Congress Hearings; SanDisk Climbs 5% - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi7wFBVV95cUxPUElXVVBvT0VmM3gzZjJTdlBTLUplTEhDVmRBUEFuWDJ5MFBvX2g1aEFaMVBBVXZ3djRFeHMySk9PX0FfSzE5cjVtTmZhSlMxYnZVV0lIelFKVWVZN1BoWExDd25XMkttR1JlcHZxZU1OZkVERmdBSVAtRXFUUHN4bGl2RTZwWGU4aE5SUnQtLV9NZDdkXzFMOXdpMV9RR0FUSUNUY2dKQ0tRbTZ1TVl3anNMc0d1cEFocTlZbTZ0V0t6OTFCNW1aS3BxMElCdmJlWjBTQzlkaUJ3MjYwbnM2ZGt3V1gwczRoVVIyQWFMZw?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 30 Nov 2026 18:48:00 GMT
- [SanDisk Rallies 5% as KB Says AI Memory Demand Is Still Underestimated; Seagate Jumps 6%, Western Digital Gains 5% - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi6AFBVV95cUxOeVZYR0JaMVZfQWdCaVBjTXRBcFdfcXZJQmVvYUR3M1g4cXBiNVpWUXZXaS13OFl4YXBmVWs4bUpEZXdJdmFfMTFsdU43ZlZId1lDOWZPYXBibFBoWTloQ0xaWmxodm5ibER4dldHUUtnYTBlUDNJcmtTQnNZMzNBOGhIRVZORVQ3Z0JwQzMxS1NUZFM2cWlBOWJOWjhVXzhTZnBXRV9xcmV5RVZzanBSek4za1R3SnQ2QnJrN3BsMkFNOGJ2dHVhYWRqeHA3cVdIZlEwMWI0eU5fM2N2aTQ0ZmFySzVtNERF?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 30 Nov 2026 14:18:00 GMT
- [MU, SNDK, SKHY Jump Overnight: Analyst Says AI Could Gobble Up A Third Of DRAM Wafer Capacity Next Year - Yahoo Finance](https://news.google.com/rss/articles/CBMilgFBVV95cUxNR1F3X1ZwZ0dxb1BwNjh6NVdqTU5CVGNMNUp0WWtvNmV3cEdqSGh2LTh6b0xudUxPWTRVSWFtM3JPNTE1SkVLWGQ0VzdXMXE0MUIzQmRuMjRyQk11U0dKdlVydndYLXlpOU1URUluTUtZN2Y0Nm12QUYyX3pTUEM5VTdCaDEtc1p0aG1oMkpRRTRWM0wxZWc?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 30 Nov 2026 08:35:58 GMT

## 消費電子與手機

摘要：消費電子與手機 相關新聞集中在：3 AI Hardware Stocks Retail Investors Are Watching After The Apple OpenAI Legal Fight - Webull

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| AAPL 蘋果 | 新聞直接提及 | 0.00 | +35.72% | +54.45% | 358.54 | 358.54 | 0.00% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| MSFT 微軟 | 新聞直接提及 | 0.00 | +25.49% | -2.73% | 492.85 | 507.29 | -2.85% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2317 鴻海 | 產業/供應鏈推估 | 0.00 | +4.62% | 0.00% | 226.50 | 289.00 | -21.63% | 不適用 | 16.57 | 13.76 | 1305.32B TWD / 45.73% | 2026-11-01 |
| 2454 聯發科 | 產業/供應鏈推估 | 0.00 | +12.28% | +2.72% | 4,160.00 | 4,920.00 | -15.45% | 不適用 | 62.35 | 64.26 | 55.03B TWD / 5.77% | 2026-11-01 |

關聯理由（前 3）：
- AAPL：新聞直接提及「Apple」，共 1 篇新聞命中。 同時符合主題標籤：hardware, consumer electronics, smartphone。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- MSFT：新聞直接提及「OpenAI」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2317：產業/供應鏈推估：公司標籤符合「消費電子與手機」關鍵字 hardware, consumer electronics；其中 1 篇新聞出現相關標籤。

### 主要來源

- [3 AI Hardware Stocks Retail Investors Are Watching After The Apple OpenAI Legal Fight - Webull](https://news.google.com/rss/articles/CBMiWEFVX3lxTE1KRElRdzdZM1JWMUhrM2xST0ZqaGFTdzRvSkZHaUVFV3Fid1BEbkUzUlJWSVhJM0dzaTlmQXNjV3hHSHluQ2VPWmFGQ2ZDeDhPT09PYlRDbnU?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 01 Dec 2026 03:23:05 GMT

## 新興題材：OpenAI

摘要：新興題材：OpenAI 相關新聞集中在：3 AI Hardware Stocks Retail Investors Are Watching After The Apple OpenAI Legal Fight - Webull

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MSFT 微軟 | 新聞直接提及 | 0.00 | +25.49% | -2.73% | 492.85 | 507.29 | -2.85% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AAPL 蘋果 | 新聞直接提及 | 0.00 | +35.72% | +54.45% | 358.54 | 358.54 | 0.00% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MSFT：新聞直接提及「OpenAI」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AAPL：新聞直接提及「Apple」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [3 AI Hardware Stocks Retail Investors Are Watching After The Apple OpenAI Legal Fight - Webull](https://news.google.com/rss/articles/CBMiWEFVX3lxTE1KRElRdzdZM1JWMUhrM2xST0ZqaGFTdzRvSkZHaUVFV3Fid1BEbkUzUlJWSVhJM0dzaTlmQXNjV3hHSHluQ2VPWmFGQ2ZDeDhPT09PYlRDbnU?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 01 Dec 2026 03:23:05 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：永豐投顧估明年台股37~53K，獲利走勢上揚下緩- 新聞 - MoneyDJ；台股ETF受益人連7周創高高息型人氣最旺- 新聞 - MoneyDJ；《台股盤後》收漲420點、日K連四紅，42K得而復失-新聞內容-基金 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [永豐投顧估明年台股37~53K，獲利走勢上揚下緩- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPZnlEazl2dVFSaUp0N1JBdU9ibmh6dElrd3lPUUNxRjBRN2JodHBJQzM4UGR2YW1MZGdUNGo2V2haSTdCbDJ5dlFvQ3JnUVNIdXdlTWduQjBBcUdPOVBSbTV1dDJBRGR4VUsyNWJhWGVvdktPcS1jTWdrNjNNOTdyMnNIWHMwTFE0VHlIU0xOSEVEQQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 01 Dec 2026 06:54:00 GMT
- [台股ETF受益人連7周創高高息型人氣最旺- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxOaFlrUEdmTXUxUFdqUkxxZ0FTLVhHdk5GbXJuTWFFNXYxQzlteWw5YVdUZEtRLXhVU0NtU2l3V19CcUtWM2pUenNzZnp6OWZsb2NFY3V3WUdGaUpaRnh2ajEtaWI5YmRzZFdMOTdEb04wbmd1TDZkS3hvZE1uSmFULTdGRVdfVmFsXzhFcTlJRnpnQQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 01 Dec 2026 06:39:00 GMT
- [《台股盤後》收漲420點、日K連四紅，42K得而復失-新聞內容-基金 - MoneyDJ](https://news.google.com/rss/articles/CBMikAFBVV95cUxNMWRoQk5jR05GbUtQT3dyNUZXNTVPTFhmZ1ZaLWFtaC1uTmNBeDhkdlp1X1Nlalh3SFB4T0xMQkhsampWa2ZKbGNJOHdvb00wSWRob0FGdlR4cE91a3FwNXBGeTJXSGFLQ0U2ZUNGTmhXREJ2Q1Z0UXI5aTJmRWpNT1RCcXFLMnRlejNlRGhNeFk?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 01 Dec 2026 07:52:00 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
