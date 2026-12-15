# 每日股市熱門話題分析 - 2026-12-15

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **綜合市場情緒**｜正向｜熱度 45｜市場確認 0.00｜同向 0/2
2. **半導體與晶片供應鏈**｜負向｜熱度 4｜市場確認 100.00｜同向 3/3
3. **散熱與液冷供應鏈**｜中性｜熱度 3｜市場確認 N/A｜同向 0/0
4. **AI 伺服器與資料中心**｜正向｜熱度 14｜市場確認 0.00｜同向 2/8
5. **記憶體與 HBM 供應鏈**｜正向｜熱度 10｜市場確認 0.00｜同向 0/3

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.07（樣本 20）
- 5日相關係數：0.07（樣本 17）
- 同向比例：5/20

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 綜合市場情緒 | 0.00 | 0/2 | 2 | -23.52% | +4.04% |
| 半導體與晶片供應鏈 | 100.00 | 3/3 | 0 | +18.84% | +0.73% |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| AI 伺服器與資料中心 | 0.00 | 2/8 | 6 | -14.26% | -2.62% |
| 記憶體與 HBM 供應鏈 | 0.00 | 0/3 | 3 | -21.01% | +4.23% |
| 關稅與供應鏈轉移 | 0.00 | 0/1 | 1 | -40.71% | -45.04% |
| 新興題材：MoneyDJ | 0.00 | 0/1 | 1 | -5.21% | -6.10% |
| 新興題材：TradingKey | 0.00 | 0/2 | 2 | -10.61% | -5.73% |

### 方法調整建議

- 相關性偏弱；應提高同向價格確認權重，降低泛 AI、泛半導體等寬標籤推估權重。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-12-14 | 0.61 | 0.23 | +75.00% | 12 |
| 2026-12-15 | -0.07 | 0.07 | +25.00% | 20 |

## 歷史回測摘要

- 回測日期：2026-12-15
- 近5日 3日相關：0.02
- 近5日 5日相關：-0.26
- 同向比例：+61.76%
- 權重狀態：未調整

- 方向準確度：+61.76%
- 信心排序準確度：0.02
- 診斷：低相關

調整原因：近 5 日信心分數與股價關係偏低，提高價格確認，降低寬題材推估。；關鍵詞×公司後續樣本有效 3 筆，未達 30 筆，不調整樣本權重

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

摘要：綜合市場情緒 相關新聞集中在：Intel Is Down 4% Today and 16% Over the Past Month, Erasing Part of Its Big 2026 Rally. What Will It Take to Get INTC Stock Back to $60? - Yahoo Finance；Intel Is Down 4% Today and 16% Over the Past Month, Erasing Part of Its Big 2026 Rally. What Will It Take to Get INTC Stock Back to $60? - The Globe and Mail；Intel (INTC) Stock May Still Look Undervalued On Cash Flow - Simply Wall St

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | +0.30 | -41.82% | +14.19% | 52.08 | 114.68 | -54.59% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | +0.23 | -5.21% | -6.10% | 2,000.00 | 2,480.00 | -19.35% | 背離 | 98.27 | 20.87 | 561.91B TWD / 63.53% | 2026-12-01 |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC、Intel」，共 4 篇新聞命中。 方向判斷命中詞：rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。

### 主要來源

- [Intel Is Down 4% Today and 16% Over the Past Month, Erasing Part of Its Big 2026 Rally. What Will It Take to Get INTC Stock Back to $60? - Yahoo Finance](https://news.google.com/rss/articles/CBMijwFBVV95cUxNSVd6c0hvcEVKNmFBS1JzZTM3NlBXaDhaMERPV3JLNzdDUERCMHl6RXI5ZUlLdVI0Q01nQTdpNGUtWWhRelhnQXJ2Q3U5bUlvTTVwa0s2V0dVVnlnTmdxekJCemUzWGpnczMyUWVIblJwRlRNdmhIN28xd3pIemZkYW1sb1N2eGlrTUdLNlllZw?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 14 Dec 2026 18:02:49 GMT
- [Intel Is Down 4% Today and 16% Over the Past Month, Erasing Part of Its Big 2026 Rally. What Will It Take to Get INTC Stock Back to $60? - The Globe and Mail](https://news.google.com/rss/articles/CBMiuwJBVV95cUxQX1A3d0tEMEFhNGcyU01uWW5LcmhYN3M3YzlZNDRSN284dGJ6SmhZX1VRY2hSVl9pRHltc3JvcVE1M0JnUS1jdU5HWnk1NWxZNDd4TE9ZY0FuS3Z5Z0loNjg5emRzQWtDZ3ZnTm5oZmNNel85UFlrQzhOaTg0YjAwX2gwU292c0hPY21uakdJVXV2MjNfZHFlM2ltUTY4Wk1QWjRkOERDRTlITUhITlBITXdBMTJtQzdwNnM2OGl5MG4wWkJpZjFMS0MyMVJuTU1mY0pmYkpiTllfQW1DY3huOEtSeExUVUx5aWpGdlR6TWJIOGhKeUxCVUV3bTFYLURKbjYzT25QX2QwVHFJc25IY0cwQkRFWGNnalo0bzAyd3EyWTZFQVRMTlZ6UWNIa1RzaVM3UEVCRmFEalE?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 14 Dec 2026 19:01:26 GMT
- [Intel (INTC) Stock May Still Look Undervalued On Cash Flow - Simply Wall St](https://news.google.com/rss/articles/CBMixAFBVV95cUxPb3JqVXItY0h3NXZXazNsemZDTl9wRkpBRjZBRlNWNDlrXzVJZHNFTE4xMHg3X0h2QzN1dXI3T3BVQl80R0tkWFZzLVh0bzI0dnhBMnhvbXE4bENxTHFzN0EzSVpzOWhiQ1pJUnY0cE51LUx6cEJfX091MUZVZTAycWNTRDFFNWhXbXo2RU9TdGxsZ1h4X0Y5VHVyTFFkUml4T1RpWWVLVERRd0NEWlYwNGdJYW9TS0phcXFBbWI1R1g5bFd40gHKAUFVX3lxTE41eTJhb0JLcEhTVFVCOE9PUDVSMGRNWEJuelRpMjkyc0dycWc1R3dCRHl3dnQ2SDZMV0I2Wl9VUWFyb1ZHVXRnQ1hJcS1YTk03dURVb211aFREMDdmQTdnM0VtYUlYTWYtUzJBd2hsci1QbnBRaEVrNVdVeGRINGVzRS1uV1NlbzI4V3VzS1UzcUV3R2NYNzFYdmRCRnZudVpEWnd2WjZ3VWJSWVZ3UFRLYkJ5LTRrOExPYklMNTV4aHZ6SjZmNHlia3c?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 15 Dec 2026 12:12:25 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：Intel Doesn’t Have to Beat TSMC to Make Its Foundry Business a Success - 24/7 Wall St.；產品迭代縮短至 9 個月！SEMI 揭 AI 時代半導體材料業「五大轉變」 - TechNews 科技新報；台股重挫926點！半導體「這檔」訂單滿手仍挫逾3% 家登、弘塑領跌5% - Yahoo股市

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | -0.54 | -41.78% | +14.25% | 52.11 | 114.68 | -54.56% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | -0.51 | -5.21% | -6.10% | 2,000.00 | 2,480.00 | -19.35% | 同向 | 98.27 | 20.87 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | -0.04 | -9.53% | -10.35% | 79.70 | 164.50 | -51.55% | 同向 | 6.80 | 12.19 | 24.95B TWD / 17.50% | 2026-12-01 |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -40.71% | -45.04% | 121.33 | 228.38 | -46.87% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | 0.00 | -12.90% | N/A | 410.01 | 516.10 | -20.56% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | 0.00 | -20.10% | N/A | 766.03 | 971.00 | -21.11% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | 0.00 | -1.17% | -5.77% | 84.43 | 291.88 | -71.07% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | 0.00 | +8.29% | -4.65% | 353.12 | 446.77 | -20.96% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：新聞直接提及「TSMC」，共 1 篇新聞命中。 同時符合主題標籤：semiconductor, chip, foundry。
- 2303：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, foundry, chip；其中 1 篇新聞出現相關標籤。

### 主要來源

- [Intel Doesn’t Have to Beat TSMC to Make Its Foundry Business a Success - 24/7 Wall St.](https://news.google.com/rss/articles/CBMiswFBVV95cUxNU1NkRkZsN0g4MVpsbW1MMmkzZEtZNFRjdHllR05haUgyb1I3cDJGZFdHXzVWZzhBOWtORlh4Ry16ZGVNX24xZ253Qi1TeFgtUDF0XzFvN2h3QXZPOFpxMEFXak8weXJYYVRUMjZCRHJJc0lKRHdtaEpHRWtoLXNZYldvU1NGNWZtbEJPNjdfb1B3RXA1M080Snl4eXdEYWdEaEZnenVoTnkwMHBzeUNrODczMA?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 15 Dec 2026 14:47:00 GMT
- [產品迭代縮短至 9 個月！SEMI 揭 AI 時代半導體材料業「五大轉變」 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiZkFVX3lxTE1kcWZQck15UF85aFEwX3prMmVMRWVLZlVkOFNSZGlMZlJONFprSlVHRzIyT0dQQXhiZzc0X2ZZRWotSWEwTEdTbTBGYy02YUlyaFVoWUpCbFZCRWRuY09rZVp0VDlrQQ?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 09:53:51 GMT
- [台股重挫926點！半導體「這檔」訂單滿手仍挫逾3% 家登、弘塑領跌5% - Yahoo股市](https://news.google.com/rss/articles/CBMiygJBVV95cUxNMjF6elFyOFNlR3VDQU9tS2hlTHlxWTR3VURXXy1IY2NCc3RGaFk0OXVhLTlGWEI1NTRldU8zUVNYS21ycWI1UDRfMXF3RzEyczhGa1FsSGN1anBfYzRUQW1oOUQwc0F3WlhiVFdKeUZqRDNFVkk4LWprZGtZTW9TRVRoNEhGNTR3di1iOWMwbmM5SVJPM2VLWFZobDlvR0k1NlI5T05rU0g5VzAwcVRLODR3OHhHWHJXRVVNVjAzUVRRUGZkZU9ETUdQekRPM1Eyd2tNQjVSY1V5YmNncWpuLVhYY2t3WjZVUXNoT0JSQVQ5TUhDTnM2U0diLUtHWW9CRS1jZFd0dEVZRldqRmp1ZkszUzMwVm8yVmt4eW9jb2FGMDVhUER2UlBHUk83a0JDakxvOVFjMnU2LWRtUGpJd1h1aTc3MHJYdlE?oc=5) - Google News source discovery | Yahoo 奇摩股市 Tue, 15 Dec 2026 12:12:00 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：雙鴻明年獲利估狂增56％、奇鋐連5月刷新歷史！散熱雙雄單月吸金283億輝達、ASIC雙引擎全開 - Yahoo股市；奇鋐、雙鴻營收亮眼- 日報 - 工商時報；明年ASIC營收占比有望超越GPU！「散熱大廠」新一代ASIC、Vera Rubin相關產品已小量出貨資本支出上看200億元 - Yahoo股市

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | -13.02% | -15.68% | 2,205.00 | 3,435.00 | -35.81% | 不適用 | 90.78 | 25.81 | 24.13B TWD / 38.82% | 2026-12-01 |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -40.71% | -45.04% | 121.33 | 228.38 | -46.87% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐、散熱」，共 3 篇新聞命中。 同時符合主題標籤：thermal。
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [雙鴻明年獲利估狂增56％、奇鋐連5月刷新歷史！散熱雙雄單月吸金283億輝達、ASIC雙引擎全開 - Yahoo股市](https://news.google.com/rss/articles/CBMi-gNBVV95cUxPb3g1M2xETnZ3SnNMOFUxeFhTTUJ3U1pJLTNFcXRud2dTRkpPc0Y5NG5OSjRoMGRpRVp0blRGVTQ4TTZzLV9BVDA1Mi1YUE1ZcTFRZnAyWWJWaXBKQkVCN0dEQk9Qb1VjVXFTaHBISGRERmU5M2RwSzN3cE51SHU0YXZnTTNrdEhkLXhycXFQZjVSM2Y5akhITXhpNlF5NWEtSk1LdG1sbzc2TXVrenlPMi1uUDZyazdiRU5UbnA4Nm9vMEY2LTJ1aklTOXBJSlJVNllyWklrS0d4QUR0dkNhUVNjOHVxbGRZQkdaTnczMk9qejZYM3NneWc0Vzc3ZHJfMWg5dmRVVmNnZ2RHN1NuT183S3FIc19pVE80NDFLNS1JR3ZZVWs2NmlueUF2a0t6R3NyMUNpVWxVT0ZqU0h6NXd5RVNqTjRwMW0xUWdDa2lzd0RCRFdoTXE2U1RJdVIxc1dKRjBUdHhRVXktNkJ4QnA0c2lWQWFIWjNsb2pkWEFJRVVmUnNSTDY4TXF2QlBfaTg4REFPdXNnMEdBRThYZWlOdkJuNU8xTkVmMkk4WXBZWDAydDY4Q0NtUHQ4QS12ekdwUUJtNF9fZWQ0S0dUb0NjSm1BM18zNnJJckF0dFM0TE16a0NtbndUc29IZXB0U18tRzNHVlpndw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 05:17:00 GMT
- [奇鋐、雙鴻營收亮眼- 日報 - 工商時報](https://news.google.com/rss/articles/CBMiX0FVX3lxTE50Y0JjdzVmcnZrRElBNGdYcXZmNHAzZXE4Z0ZxTVd6d0FJVGYwOW5xUU1kY2hJM0FiQ1dLOE5PYjltYjVVYXR6cFNSSUdwUGR1bHBSalF6MXVYNDZsd09v?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 14 Dec 2026 19:00:00 GMT
- [明年ASIC營收占比有望超越GPU！「散熱大廠」新一代ASIC、Vera Rubin相關產品已小量出貨資本支出上看200億元 - Yahoo股市](https://news.google.com/rss/articles/CBMitAJBVV95cUxOUXlaSDZNZGFfdWtzVnF2MW0tQjZ3dEN3UzNfdzZLWmN6bWtSM3hKamc4TEtYRVNSTGFXXzBGcEJkQ1dzclpHLVR1QWRtRkViandjWUt6VGtVMjhLLVk2bkNqN2hScnQ5ZE9QSlIxSU1La2psbERuQkJSUy1sYVpHOGpWOEFGRVZjejhJUWlKVnk5bGxZTjItMkNqeWtmS1VIdExmNUVOVzJURExTeXprQ3N6TVJOQ3loS3Q3OGV3QXdLeTdlRWxmMERNc2pab3FSWVFrcVBfUG9GV1NIeFY3SjhRVFpfNVRfM1R0NXZEOGFLODZsd2pIejdaeTJhZGZoUFV1LWJFMWlKUnZlMEtVc05seXhBRU0wVlkwQTBES293WjJnaWpxQ0ZERXVDUnBXUURTTA?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 14 Dec 2026 14:17:00 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：Apple vs. Intel: As AI Stocks Face Growing Scrutiny, Which Tech Giant Offers Better Value for 2027? - The Motley Fool；AI 加速資安攻防，Fortinet 點台製造業三大風險 - TechNews 科技新報；產品迭代縮短至 9 個月！SEMI 揭 AI 時代半導體材料業「五大轉變」 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | +0.29 | -41.82% | +14.19% | 52.08 | 114.68 | -54.59% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AAPL 蘋果 | 新聞直接提及 | +0.45 | +3.79% | +24.48% | 328.85 | 354.00 | -7.10% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | +0.03 | -40.71% | -45.04% | 121.33 | 228.38 | -46.87% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | +0.03 | -12.92% | N/A | 409.92 | 516.10 | -20.57% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | +0.03 | -5.21% | -6.10% | 2,000.00 | 2,480.00 | -19.35% | 背離 | 98.27 | 20.87 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | +0.02 | -15.58% | +9.04% | 428.26 | 507.29 | -15.58% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | +0.04 | +8.32% | -4.62% | 353.23 | 446.77 | -20.94% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | +0.02 | -9.98% | -10.32% | 482.50 | 703.00 | -31.37% | 背離 | 17.55 | 28.93 | 95.03B TWD / 61.56% | 2026-12-01 |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。 方向判斷命中詞：surge。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AAPL：新聞直接提及「Apple」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, artificial intelligence, GPU, datacenter；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：surge。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Apple vs. Intel: As AI Stocks Face Growing Scrutiny, Which Tech Giant Offers Better Value for 2027? - The Motley Fool](https://news.google.com/rss/articles/CBMi4gFBVV95cUxQYWg2NmtyWklkYzFwNm05d2RsbHlwa1pzRnUxQlE4X09DX3dCMV9kSXh0ZVV4YVRHMk5pMUNXd0NoUHowRTR5V3pMVXExM1FwR3l4aDlkTVpEeklBSlJ0NTBvUElwSEhsbGV6RFcxQWZCSkQ1alc5WFRIWm9UOHhkSV9CV2NRTGE1eGFBa3pXaGpYQjJscjhUSDVNTWhXLTR2UFdUQzdrZlk5SzZQOTFxNTVMbnhMamVTd01JRVphUVBSZFplYVRUSXZWaGdVU1VGalBJd2U2SnZjSlpwb25wTzV3?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 15 Dec 2026 10:00:02 GMT
- [AI 加速資安攻防，Fortinet 點台製造業三大風險 - TechNews 科技新報](https://news.google.com/rss/articles/CBMibkFVX3lxTE1NTU0tbWNHR3k0aVNUdVJydmFEZlZ2dW0tT3dxRnVsbWJ5THFUSHlvT2VnNV9DNlF0YlJwR3IxbXdiREpTenF3YzBhUVItWGRYWkxlWlZTVnBZd3E5Q0swOWN5NXZzaVBtVFpMVzVB?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 07:36:07 GMT
- [產品迭代縮短至 9 個月！SEMI 揭 AI 時代半導體材料業「五大轉變」 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiZkFVX3lxTE1kcWZQck15UF85aFEwX3prMmVMRWVLZlVkOFNSZGlMZlJONFprSlVHRzIyT0dQQXhiZzc0X2ZZRWotSWEwTEdTbTBGYy02YUlyaFVoWUpCbFZCRWRuY09rZVp0VDlrQQ?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 09:53:51 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：Micron vs. Intel Stock: 1 Is the Better AI Chip Bargain to Buy for the Next Decade - Barchart.com；Susquehanna cuts Micron target to $1,750 from $2,000 and SanDisk to $275 from $340 on December 14, keeps Positive on both — AI Agent Update - Howl.Link；Susquehanna's Mehdi Hosseini Cut His Micron Target to $1,750. Today the Stock Is Rising 6% Anyway as JPMorgan Reportedly Sees 40%-Plus Memory Returns - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | +0.30 | -20.09% | N/A | 766.13 | 971.00 | -21.10% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | +0.30 | -1.12% | -5.73% | 84.47 | 291.88 | -71.06% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | +0.23 | -41.82% | +14.19% | 52.08 | 114.68 | -54.59% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | 0.00 | -40.71% | -45.04% | 121.33 | 228.38 | -46.87% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、memory」，共 5 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：cut, rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk、SNDK」，共 3 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：cut, rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Micron vs. Intel Stock: 1 Is the Better AI Chip Bargain to Buy for the Next Decade - Barchart.com](https://news.google.com/rss/articles/CBMiwgFBVV95cUxNdTJsajNSNms5aWJvQWE4b0xwNlplQlVJbmcweWIwaXJpMl9WS0ktVFo1NkZHdHN3RUFOanpFSkxVWWhpOXlOZDlJdjZBVDlaT0Y2NFZZWERsN2tHejZBbmp5bFVQWm1sVE1PRGl0SzZLSDdTRjhqbTZGT0xjYW11VU9ZcGNEM2FFYWMzSnVXcVpqcG82ejVodjkwODZ2aFIxY0x6dTJWYWpoRlJWR2ZOcFg1R0pjaVZCUEhBeDV1ZW5odw?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 15 Dec 2026 12:30:02 GMT
- [Susquehanna cuts Micron target to $1,750 from $2,000 and SanDisk to $275 from $340 on December 14, keeps Positive on both — AI Agent Update - Howl.Link](https://news.google.com/rss/articles/CBMiO0FVX3lxTE5TU0p4SmhrbUhmTXRxT2dBYmE2VmstekY1THI0eTBoVkJMYVE3VUtneDc2OGxGdG9uOVFr?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 15 Dec 2026 11:23:38 GMT
- [Susquehanna's Mehdi Hosseini Cut His Micron Target to $1,750. Today the Stock Is Rising 6% Anyway as JPMorgan Reportedly Sees 40%-Plus Memory Returns - 24/7 Wall St.](https://news.google.com/rss/articles/CBMilgJBVV95cUxQb2lCcVJNQVQtcDl0QU5aeXpaSWZMYXNZakRJOTZid1VVdnExSkc5eW80WWhxWGdBRnFjVUJNRUh1LVEwczBzS21lTkFaUzZYcjhZVXFIX2dvR25SVkZPa2p1OTZHZ3kxZmxJNlZxalJuM2c4SDF4Z2YwUHFUaGhxTHcwT2lSLURWZi1NbGZHdWZxVDdxOG5CQkxpbFdRTHpNYkhtTXhYSFluUm9zcTFjTXc3VlBTTjREZ0pxTWpOeTFzWGZJdzNoQndkRHBKN2Y1ZTBjemltVVZOeVFOQllfb3E0T1ZLRlBxbkR1Y0N4TWgxeE1sa3laMW92NlU1WDVCcVVqNFhxUjdvdjVTSmVULUdEVjBDQQ?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 14 Dec 2026 14:57:00 GMT

## 關稅與供應鏈轉移

摘要：關稅與供應鏈轉移 相關新聞集中在：統一投信：明年台股 AI不打烊，科技供應鏈接力跑 - 台股 - 新聞 - MoneyDJ；整理包／黃仁勳概念股笑了！輝達季度財報超預期 完整台廠供應鏈名單、潛在受惠股一次看 - 經濟日報；晶片追蹤機制是否會成為美國出口管制的標配？ - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.23 | -40.71% | -45.04% | 121.33 | 228.38 | -46.87% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AAPL 蘋果 | 產業/供應鏈推估 | 0.00 | +3.79% | +24.48% | 328.85 | 354.00 | -7.10% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2317 鴻海 | 產業/供應鏈推估 | 0.00 | -3.29% | -5.07% | 206.00 | 289.00 | -28.72% | 不適用 | 16.57 | 12.64 | 1260.80B TWD / 49.33% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。 方向判斷命中詞：受惠。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AAPL：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 tariff, supply chain；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2317：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 supply chain, tariff；其中 0 篇新聞出現相關標籤。

### 主要來源

- [統一投信：明年台股 AI不打烊，科技供應鏈接力跑 - 台股 - 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMiggFBVV95cUxOSDdZLUw4MDd0aW91eHRmWEw5QkpFeGdON0J4WXpldHJ3R2EyWHBIaVVuUHZfRXNtaGVlVmd1Zi1sQ1NUOWdkUExOZkoyRVRwOG90TE1lQ2FMdndkQ1BsbFNQc3Voc2U4RnpuYmZyeEd0NzNuLXd3c1Vjd29NZ29wTXVn?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 05:48:00 GMT
- [整理包／黃仁勳概念股笑了！輝達季度財報超預期 完整台廠供應鏈名單、潛在受惠股一次看 - 經濟日報](https://news.google.com/rss/articles/CBMiXEFVX3lxTFBQUlViSHpPeDVlY29yaHFNNE5NcVlUQnE3ZThTcXRGNHgxYTVPOVVTRDlaTDV6Zml5WEwxVHNSeGFDcnVHUHhRSW15SzNpU0dYVDU3dThWNEVCbkZI?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Mon, 14 Dec 2026 08:00:00 GMT
- [晶片追蹤機制是否會成為美國出口管制的標配？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMixAFBVV95cUxQYU14LXdDT1NkV2NLTTdhQUNaYmluSnZRUjhYOWc2bk1qek5UTmFFNlFWYmoyS2tJT2pYa0hvSEZ5LXdDS3hndzloSmhpVEUtblJGTnNOV1JZbUtPVlhud2hYUGNnUmJFdWR3R2w4NGtzZURKUXhlX2ZITnVxc2x5a3c4bndLUzFyeUUwVWVBWVJ6c2ZoTGNKX3JtTThOdkFwdDBoU2xTNHcxQmxETmNlSFhMang3ZC12NUR4MmRDX3ZPM1FO?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 05:39:52 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：《台股盤後》下挫926點或2.5% 暫守3萬6關卡 - MoneyDJ；股災求生／台股力守36,000點！蔡明翰透露35,000點已加碼3檔股 下次出手等這點位- 新聞 - MoneyDJ；國票證券：台股整理後有望重新站回年線- 新聞 - MoneyDJ

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | +0.23 | -5.21% | -6.10% | 2,000.00 | 2,480.00 | -19.35% | 背離 | 98.27 | 20.87 | 561.91B TWD / 63.53% | 2026-12-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。

### 主要來源

- [《台股盤後》下挫926點或2.5% 暫守3萬6關卡 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxOMVY0UFJWNnlSYXRpaEF4cWVGa0lOcnhzT2EtdzBYdWp6TUhOSTQ4VmhFLXJ4R3BRZVNLVUVwUTdoLS1tRkw3NlU1S3FCZnl5WUZwcjlaUVVIQVR3aXB0QzBlRC1fQU5PZGQ3V3hTTnF2aGhTbUs2VzZlZEV3SjhhRkMwZEJYRDZVT3dxYWtXM3hHdw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 07:22:00 GMT
- [股災求生／台股力守36,000點！蔡明翰透露35,000點已加碼3檔股 下次出手等這點位- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMieEFVX3lxTE5tTWpibGFZSEN6UmstZDE3N0lUR3J3X0JaSm1FUlJrV3ZQWVdKbktxemNQZTJfQWI5SUZldXBvUlNnLTlyMEdvaFQ0VG9aRjBJQ1d2TEc2SFdMZnBUNVR1aTh6alJPbTFVZWJBWnV5R3BIWDNRelFCSw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 07:40:00 GMT
- [國票證券：台股整理後有望重新站回年線- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPN0VtdWNwZmRtR1plZzVnMHV4aDNzbGZDQllwbEh0elhpLUFzbGdGRFNzVmZBUXZLWlpqY3MzQm9aZEN1TWRDQk1zMmhKU2t5V0ZmcEg3dG5TaHVFRUNybF9MbWs2WmoxekU0RTltUTRIaXBuUE94SEJ2V2EwRDRpNlN0MHcwMjk1bGNkV3EtcU5aUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 00:44:00 GMT

## 新興題材：TradingKey

摘要：新興題材：TradingKey 相關新聞集中在：Wall Street Bets AI Extends Memory Upcycle, Micron, SanDisk and SK Hynix May Still Have Over 40% Upside - TradingKey；Memory Stocks Extend Rally as JPMorgan Sees Earnings Resilience After Prices Peak - TradingKey

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | +0.26 | -20.09% | N/A | 766.13 | 971.00 | -21.10% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | +0.23 | -1.12% | -5.73% | 84.47 | 291.88 | -71.06% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、memory」，共 2 篇新聞命中。 方向判斷命中詞：rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。

### 主要來源

- [Wall Street Bets AI Extends Memory Upcycle, Micron, SanDisk and SK Hynix May Still Have Over 40% Upside - TradingKey](https://news.google.com/rss/articles/CBMi2AFBVV95cUxOclRfT2lubkE2Sk1zdlNkbkRkZVpSU0JUc2FoenpHQlVmVlR2VS12QU1CVWZaTGRCckI4ZDJOQnNhQkFNQ3pFOGhwOW5OT2lGY2tSa0ZVX1BWX2NuMFBNRTJtMDJVOF9IdU1VOTh6QzJJSzVadW85akdsSW9iVWo0NHNkNkxVTExjN2djRFRaRFRCRTlkY1lLUzF5czZMOHlsQWx1ZjNMMF9Ob3hNTzZBSW5sTkRMczU1YXE5Y19mSzFWc3N4bFl2dzRiTTM3ZVJIVEFkVHU1ejU?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 14 Dec 2026 06:26:30 GMT
- [Memory Stocks Extend Rally as JPMorgan Sees Earnings Resilience After Prices Peak - TradingKey](https://news.google.com/rss/articles/CBMiywFBVV95cUxPMFdmRWJyOGxITXdaZWI0dFE0aFRLWnA4Rm9TNHdBUkRERlRTcndjQkVXamNNRjdRTjluMGRvVVFKbDVteWR6RXF2c3Y3TWM4VXNCWkRUV1RDTHlqeEI5Z0pnbk5POE51T2JQSDlzR2h0UGpBMk5idDJQMXluaTUxb1IxVzZCTmJfT3ZXeXIxRnYtWVJLVnV0ZlNNQnhidFdhLTlvV3BPVGs1dGxsaE55eTc0ZDZGRWpPYURuS0JRUzE0ZGlERjc3a0dpaw?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Mon, 14 Dec 2026 15:21:40 GMT

## 資料缺口與需人工確認

- Google News 財經來源抓取失敗：site:news.cnyes.com 台股 OR 個股 OR 美股 OR 半導體 OR 財報 OR 營收，原因：HTTP Error 429: Too Many Requests
- RSS 抓取失敗：https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant，原因：HTTP Error 429: Too Many Requests
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
