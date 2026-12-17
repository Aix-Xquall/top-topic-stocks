# 每日股市熱門話題分析 - 2026-12-17

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **AI 伺服器與資料中心**｜負向｜熱度 15｜市場確認 65.00｜同向 4/8
2. **散熱與液冷供應鏈**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
3. **新興題材：TradingNEWS**｜中性｜熱度 1｜市場確認 N/A｜同向 0/0
4. **綜合市場情緒**｜負向｜熱度 40｜市場確認 0.00｜同向 0/1
5. **關稅與供應鏈轉移**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.18（樣本 21）
- 5日相關係數：0.31（樣本 17）
- 同向比例：6/21

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| AI 伺服器與資料中心 | 65.00 | 4/8 | 1 | +10.97% | +5.09% |
| 散熱與液冷供應鏈 | N/A | 0/0 | 0 | N/A | N/A |
| 新興題材：TradingNEWS | N/A | 0/0 | 0 | N/A | N/A |
| 綜合市場情緒 | 0.00 | 0/1 | 0 | -0.50% | +4.72% |
| 關稅與供應鏈轉移 | N/A | 0/0 | 0 | N/A | N/A |
| 半導體與晶片供應鏈 | 0.00 | 1/8 | 5 | -11.65% | -7.76% |
| 記憶體與 HBM 供應鏈 | 0.00 | 1/4 | 3 | -14.20% | -9.58% |
| 新興題材：MoneyDJ | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價呈負相關；應檢查正負向詞庫，並降低新聞直接提及但股價背離的權重。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-12-16 | 0.31 | 0.06 | +46.15% | 13 |
| 2026-12-17 | -0.18 | 0.31 | +28.57% | 21 |

## 歷史回測摘要

- 回測日期：2026-12-17
- 近5日 3日相關：-0.19
- 近5日 5日相關：-0.31
- 同向比例：+17.86%
- 權重狀態：已調整

- 方向準確度：+17.86%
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

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：Fed 高官示警 AI 融資風險，恐致市場崩跌及信貸緊縮 - TechNews 科技新報；埃及推兒童 AI 憲章，列出 4 類風險並區分法例與指引 - TechNews 科技新報；AI 代理接管生活一個月，省下瑣事時間卻讓人陷入「過度保護」與螢幕依賴的兩難 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 產業/供應鏈推估 | -0.08 | -40.06% | +17.63% | 53.65 | 114.68 | -53.22% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | -0.06 | -39.76% | -44.16% | 123.28 | 228.38 | -46.02% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | -0.06 | -3.46% | N/A | 454.45 | 516.10 | -11.95% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | -0.04 | +0.50% | -4.72% | 2,085.00 | 2,480.00 | -15.93% | 未明確 | 98.27 | 20.56 | 561.91B TWD / 63.53% | 2026-12-01 |
| MSFT 微軟 | 產業/供應鏈推估 | -0.04 | -16.76% | +7.52% | 422.29 | 507.29 | -16.76% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | -0.02 | +10.61% | -2.61% | 360.68 | 446.77 | -19.27% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | -0.03 | +0.41% | -6.64% | 531.00 | 703.00 | -24.47% | 未明確 | 17.55 | 28.24 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | -0.03 | +0.72% | -2.64% | 3,640.00 | 4,920.00 | -26.02% | 未明確 | 62.35 | 56.46 | 71.51B TWD / 52.48% | 2026-12-01 |

關聯理由（前 3）：
- INTC：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, CPU, server CPU, x86；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：恐。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, artificial intelligence, GPU, datacenter；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：恐。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：產業/供應鏈推估：公司標籤符合「AI 伺服器與資料中心」關鍵字 AI, GPU, datacenter, AI server；其中 6 篇新聞出現相關標籤。 方向判斷命中詞：恐。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Fed 高官示警 AI 融資風險，恐致市場崩跌及信貸緊縮 - TechNews 科技新報](https://news.google.com/rss/articles/CBMipwFBVV95cUxNYWM3NjQ4ZWdRTUhZV3dMQlh6aHF3ZVJmRVZIUjZ4YVh4Ti1vclFfQmdub1AzZV9jMTVHWEd5cFIxYzJVVy00aVgybEp4Vk8wUlhzaTltVV9hLWw5VnZ0Q0VBazEyQ05qblBnN2JSSU4yZEJ3TDBnQzRXVmFzeW9iMmhRaWtGZ1ZYT0hUV1ZXNGNyc2xNOEY3LUFOeUNaN2E3OUVDRHFMYw?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 17 Dec 2026 01:51:35 GMT
- [埃及推兒童 AI 憲章，列出 4 類風險並區分法例與指引 - TechNews 科技新報](https://news.google.com/rss/articles/CBMifEFVX3lxTE93YlkwdDNqVDBKczIxcC1FSEdOZzRUUnZ6Z0NPRG91MGVHYVo5WHh1WFFQSG9lQkRrbmtIOHlPUXNxSDExQzdUQ21yLVpKZ1hJRGp4N0t5Z3Ytc1laNU1ERWxZZFVwdVZrdzM2MVVxa3o3eGhlZkdfLVFqSm8?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 17 Dec 2026 00:27:09 GMT
- [AI 代理接管生活一個月，省下瑣事時間卻讓人陷入「過度保護」與螢幕依賴的兩難 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiZ0FVX3lxTE1pRnJrcENrb3B4aktQWDkxZks0VExGY01oV3ZlTDZZU1lhbDAzX0tON3VrdW94ODV6MjZHLTFkcGVOQ0xpb0MwWUFRLTI0TUhMMVp5aUVTTFZhZFQ3bFdxWGRnbkVMdmc?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 23:42:09 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：雙鴻明年獲利估狂增56％、奇鋐連5月刷新歷史！散熱雙雄單月吸金283億輝達、ASIC雙引擎全開 - Yahoo股市；散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | 0.00 | +3.28% | -7.27% | 2,530.00 | 3,435.00 | -26.35% | 不適用 | 90.78 | 26.09 | 24.13B TWD / 38.82% | 2026-12-01 |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -39.76% | -44.16% | 123.28 | 228.38 | -46.02% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐」，共 2 篇新聞命中。 同時符合主題標籤：thermal。
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [雙鴻明年獲利估狂增56％、奇鋐連5月刷新歷史！散熱雙雄單月吸金283億輝達、ASIC雙引擎全開 - Yahoo股市](https://news.google.com/rss/articles/CBMi-gNBVV95cUxPb3g1M2xETnZ3SnNMOFUxeFhTTUJ3U1pJLTNFcXRud2dTRkpPc0Y5NG5OSjRoMGRpRVp0blRGVTQ4TTZzLV9BVDA1Mi1YUE1ZcTFRZnAyWWJWaXBKQkVCN0dEQk9Qb1VjVXFTaHBISGRERmU5M2RwSzN3cE51SHU0YXZnTTNrdEhkLXhycXFQZjVSM2Y5akhITXhpNlF5NWEtSk1LdG1sbzc2TXVrenlPMi1uUDZyazdiRU5UbnA4Nm9vMEY2LTJ1aklTOXBJSlJVNllyWklrS0d4QUR0dkNhUVNjOHVxbGRZQkdaTnczMk9qejZYM3NneWc0Vzc3ZHJfMWg5dmRVVmNnZ2RHN1NuT183S3FIc19pVE80NDFLNS1JR3ZZVWs2NmlueUF2a0t6R3NyMUNpVWxVT0ZqU0h6NXd5RVNqTjRwMW0xUWdDa2lzd0RCRFdoTXE2U1RJdVIxc1dKRjBUdHhRVXktNkJ4QnA0c2lWQWFIWjNsb2pkWEFJRVVmUnNSTDY4TXF2QlBfaTg4REFPdXNnMEdBRThYZWlOdkJuNU8xTkVmMkk4WXBZWDAydDY4Q0NtUHQ4QS12ekdwUUJtNF9fZWQ0S0dUb0NjSm1BM18zNnJJckF0dFM0TE16a0NtbndUc29IZXB0U18tRzNHVlpndw?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 05:17:00 GMT
- [散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE04UXU3RGRUUnBBVElIbVBGZWozMUxfTzNsbE50ejYzRE1pUTJBQ0FNWS03VjRSYlZrUWkzSXhuNHhFQl9teWs5YTJ4QUU4ck1MZ0NneEk3XzF3UdIBX0FVX3lxTE5tclh3dXNNWDhDMnNiYmMyRW1DRFJwZUt6ZlZXMmdEYlhoQU9VR1pSeTVrVUpVT2FWOE1idEkxdXRhYTYyYVpMcnRwaWQ4NGpmRUNTREJUQ2UwNU01N0pF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 08:00:00 GMT

## 新興題材：TradingNEWS

摘要：新興題材：TradingNEWS 相關新聞集中在：Intel Stock Forecast — INTC ($52.61) $60 Upside Target on 14A Yield Gains and Trump-Xi Chip Pledge - TradingNEWS

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -40.06% | +17.63% | 53.65 | 114.68 | -53.22% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「INTC」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Intel Stock Forecast — INTC ($52.61) $60 Upside Target on 14A Yield Gains and Trump-Xi Chip Pledge - TradingNEWS](https://news.google.com/rss/articles/CBMiswFBVV95cUxORTBxRDhBVlVfZ29GcC1sQUM2U0V5ZTR0SktGUnBuTkFPMVRxd0lrYXZCRzBuSEd1WWdlZDVBNjRqdFlYeUhzQ3dtcXViYWpXZUE0ekZKMkNIejR5NXBYTmpfaE5lSmZidHA5aUo3R2xSSU5xVzI0YzcxY09OYk00SmpSVnpHUUp1MDE5d3IycUFGRl9MT29wTDFCR3NncnpjQWhZZHpuWk5QWnItejRPLVliQQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 16 Dec 2026 21:12:05 GMT

## 綜合市場情緒

摘要：綜合市場情緒 相關新聞集中在：費半狂飆5.99%點火！台股強彈逾1200點重返38K 台積電躍過5日線 - 經濟日報；台股重挫、前波低點岌岌可危？法人憂發生「一情況」恐爆踐踏式殺盤 - 經濟日報；外資買超不到1億元！台股狂震2,099點收高764點 三大法人僅買超43億元 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | -0.37 | +0.50% | -4.72% | 2,085.00 | 2,480.00 | -15.93% | 未明確 | 98.27 | 20.56 | 561.91B TWD / 63.53% | 2026-12-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 2 篇新聞命中。

### 主要來源

- [費半狂飆5.99%點火！台股強彈逾1200點重返38K 台積電躍過5日線 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1JT05OaEUxbGd2bHNfMVZnbGFTSGdUSXlSME5Mc1l3QXlKWGM2eWlnLU5wUF9IRC1QbUpDQnpmYmtZYVJUSVNnWUtad0p0ZmtDNWcyYzhtOVNrZ9IBX0FVX3lxTE1yUHhKYm0waExFUXk3TmVSbGk3WjlaaWV1UHYwWGszZWxOcFhnTU9DMkU3dENBMWhLbWluUHBQNnBTWVFhTjZEVkxEQmY3MkdhZUd4dmhvb3JuVE50SUs4?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 09:00:00 GMT
- [台股重挫、前波低點岌岌可危？法人憂發生「一情況」恐爆踐踏式殺盤 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1XLVRiMTdtS1Zic2Y0OFpLTDZISWF2clgwVU8yY0JnXzE3N0VsQ0J5aDFra1dOSXN4MktXTXhxeERINjlDWU1UYXBsaHJ2ZU4wbmdLOGxyVXozQdIBX0FVX3lxTE9uV3hpMVRMaFd4b0FtQmQ2OHpmdERMeFp3Qzg0MVRkOVhjR0x0eXpVX21zWEhYQmZ2UmxZZXl5V0xfcmZhenZXakJ6N1pDLW00ZjlZQWJIU0hCREFYTHA4?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 08:00:00 GMT
- [外資買超不到1億元！台股狂震2,099點收高764點 三大法人僅買超43億元 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE00bWpPaERSVUZhMmdWNjlnd1A3YmJwYUFSYnJ1MENpd2w5RVNwZ3BDZU83ZG9na1UwWlgtSFM4M3pzUHFWNVhPbnlyV09QZWYyb1N1eXZVZnBIZ9IBX0FVX3lxTE5wYzE1MUI2MXV6OFFVWUVHaEl6YzlwNmt2ZTZEYmVGSGJod0lTWG9XZllKTHpnOUN5OWh6NzRQbGpnOThUcHBpcUhYbWd1a1diQzlDbXlzeDM3QS01Slg4?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 08:00:00 GMT

## 關稅與供應鏈轉移

摘要：關稅與供應鏈轉移 相關新聞集中在：串聯全球半導體供應鏈 淡江校友曹世綸獲國家非營利組織總經理獎 - 中央社 CNA；合規商品也不賣！輝達 AI 晶片銷中踩煞車，牽動台灣供應鏈 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | 0.00 | -39.76% | -44.16% | 123.28 | 228.38 | -46.02% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| AAPL 蘋果 | 產業/供應鏈推估 | 0.00 | +3.07% | +23.62% | 326.57 | 354.00 | -7.75% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2317 鴻海 | 產業/供應鏈推估 | 0.00 | +2.91% | -1.62% | 215.50 | 289.00 | -25.43% | 不適用 | 16.57 | 12.83 | 1260.80B TWD / 49.33% | 2026-12-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AAPL：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 tariff, supply chain；其中 0 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2317：產業/供應鏈推估：公司標籤符合「關稅與供應鏈轉移」關鍵字 supply chain, tariff；其中 0 篇新聞出現相關標籤。

### 主要來源

- [串聯全球半導體供應鏈 淡江校友曹世綸獲國家非營利組織總經理獎 - 中央社 CNA](https://news.google.com/rss/articles/CBMiVkFVX3lxTE83T1ktaTFULURxMHlnUWs2MmljbDhjVW5NeFFUaFFQZENKd0RSZkdJWkJHRm9uQlQweWJrLUFnLU1xTERYa2hONTh1Nm9sMTgzR041ekFR?oc=5) - https://news.google.com/rss/search?q=site%3Acna.com.tw%20%E8%B2%A1%E7%B6%93%20OR%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20OR%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 08:56:11 GMT
- [合規商品也不賣！輝達 AI 晶片銷中踩煞車，牽動台灣供應鏈 - TechNews 科技新報](https://news.google.com/rss/articles/CBMijAFBVV95cUxOT2ZkSF9hUVRSZHYxRHJpbWl4RkMyWHBjTEQ5QWdfdTRJNklNNWxrRGIxQ1Zfa1IyWXBzX2xEcUtrMjhFeDRNSHh0QWJsT2dMMDZYY1NqMXJ0RzJKYkdPUTRMWmxxR2Yzb1pzQzQ4cVhxSmdjbEdPUEx1TXFkQ3VCYmJENUdIb0hpUUlOMA?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 23:52:09 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：Intel Climbs 3% Despite Cantor Fitzgerald Cutting Its Price Target to $60 From $90 as Chip Stocks Rally on Trump's China Talks - 24/7 Wall St.；半導體優勢如何帶動矽光子產業發展？ - TechNews 科技新報；盤中速報 - 半導體類指數類股表現強勁，漲幅4.35%，總成交額77.40億 - 鉅亨網

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| INTC 英特爾 | 新聞直接提及 | +0.26 | -40.06% | +17.63% | 53.65 | 114.68 | -53.22% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 產業/供應鏈推估 | +0.03 | +0.50% | -4.72% | 2,085.00 | 2,480.00 | -15.93% | 未明確 | 98.27 | 20.56 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | +0.03 | -0.96% | -4.51% | 87.60 | 164.50 | -46.75% | 未明確 | 6.80 | 12.20 | 24.95B TWD / 17.50% | 2026-12-01 |
| NVDA 輝達 | 產業/供應鏈推估 | +0.01 | -39.76% | -44.16% | 123.28 | 228.38 | -46.02% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 產業/供應鏈推估 | +0.01 | -3.46% | N/A | 454.45 | 516.10 | -11.95% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| MU 美光 | 產業/供應鏈推估 | +0.01 | -16.37% | N/A | 801.79 | 971.00 | -17.43% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | +0.01 | -3.72% | -8.20% | 82.25 | 291.88 | -71.82% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 產業/供應鏈推估 | +0.03 | +10.61% | -2.61% | 360.68 | 446.77 | -19.27% | 同向 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：CPU, server CPU, x86, foundry。 方向判斷命中詞：rally。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2330：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, chip, foundry；其中 1 篇新聞出現相關標籤。 方向判斷命中詞：rally。
- 2303：產業/供應鏈推估：公司標籤符合「半導體與晶片供應鏈」關鍵字 semiconductor, foundry, chip；其中 1 篇新聞出現相關標籤。 方向判斷命中詞：rally。

### 主要來源

- [Intel Climbs 3% Despite Cantor Fitzgerald Cutting Its Price Target to $60 From $90 as Chip Stocks Rally on Trump's China Talks - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi-gFBVV95cUxPeGNQOFIwNnRiNGd6M3hiV3NXb2VQZXNHaG1CbnU3X0V3WFd0VXdvRWpwRWlUUkFGTkNBQlczaktCSkJORHhFRlp6bHBBQ2E5a3dYckszc2x5QjYxSkVFbDZWb0dwQXJCdEIzMjJlNjdmNS1hMk9iUndyMEl1T2Y5OC1LS2VhQUxhTUtPeEx3blpIZ3V1Rms5cU14eEtTM0FwMXFtcWZrR2RiS1RHbk53YU5PSUozVlU3Ynhnc0hCZWh2WXg1eTNtLTNMeWo1X09yUnFxQjVTYmM1eXI3Mm84QVVBdTVNTUhjRjFLRks5UHFSeVljUnBFX3ZR?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 16 Dec 2026 14:54:00 GMT
- [半導體優勢如何帶動矽光子產業發展？ - TechNews 科技新報](https://news.google.com/rss/articles/CBMikwFBVV95cUxQRWJEdF9wdU40cWJjaDk2UkRZRGtDcG1TeEI5WlBZN1c3aWl4VmtPWmJOdU1jYXdLekdFOFJlUG45cGZtaUZGQlNCcGlLcHFHU1F1dkZMcGlWU01fN3J2VmM3NTZDdGU4X0tNV2p0eVRVbWJHN2sxVFBvQnpOSHU1UzVxZGs5QmF6dUFtelZSbS1sMXc?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 21:41:45 GMT
- [盤中速報 - 半導體類指數類股表現強勁，漲幅4.35%，總成交額77.40億 - 鉅亨網](https://news.google.com/rss/articles/CBMiT0FVX3lxTE13QUZVR0haQnVkamFCaUlNa1NQU29Ca1hmbkZrbU80c0hKT0JNU19SaURVZDBOdzRxRG8ydTdKQ2dsVmxDQTBxR25PVzdqRXM?oc=5) - Google News source discovery | 鉅亨網 Thu, 17 Dec 2026 01:04:53 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：台股破底翻 記憶體族群表現最強勢 留意四變數 - 經濟日報；Is Micron the Best High-Growth Memory Chip Stock as Q1 Earnings Approach? - Nasdaq；Is Micron the Best High-Growth Memory Chip Stock as Q1 Earnings Approach? - Yahoo! Finance Canada

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | +0.28 | -16.37% | N/A | 801.79 | 971.00 | -17.43% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AAPL 蘋果 | 新聞直接提及 | +0.42 | +3.07% | +23.62% | 326.57 | 354.00 | -7.75% | 同向 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | +0.08 | -3.72% | -8.20% | 82.25 | 291.88 | -71.82% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | +0.01 | -39.76% | -44.16% | 123.28 | 228.38 | -46.02% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、MU、memory」，共 5 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：growth。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AAPL：新聞直接提及「Apple」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 NAND, SSD, flash memory, memory；其中 5 篇新聞出現相關標籤。 方向判斷命中詞：growth。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。

### 主要來源

- [台股破底翻 記憶體族群表現最強勢 留意四變數 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1kNlA4MEpDa294RXZFMFliUDNfTld4ZFI5MlhmU1phUkFYci1id2w4ZFBNWUViLXRRNnlMMHZudHVqRUpHLVp3UDJZVFN6Vy10c0RzS05oZUpRZ9IBX0FVX3lxTE1EMGd1S2Q4QjgyREdxUnNCakJvSTA5Zmk2cVRXMUplLXEwYmdNMlN2ak1VUWxJekdKQ0hOTEJ1ZUtoVk9iNGtLVU05cURHZXpFUkhGX2Y5LUQ0YjJKLUlN?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 15 Dec 2026 08:00:00 GMT
- [Is Micron the Best High-Growth Memory Chip Stock as Q1 Earnings Approach? - Nasdaq](https://news.google.com/rss/articles/CBMimgFBVV95cUxPV0pZazFLcDBXWXJDTmY4VUN4WjhweThOQXhjVmptbnVMSlpGbUV4ckRkRG5xTVV2ckotNFQzTk5objFpX25zS3RvTmVLdHpJT0lXWW1SWHhGV0hpb0NLVThScXhyeWdfTVdrSVZ6dG9ZaGdqWGdkRkxTRy1JRmk4QldnM0l4SGZBR2RPQXF1eHB5cEd0bXFnUVJR?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 16 Dec 2026 18:50:00 GMT
- [Is Micron the Best High-Growth Memory Chip Stock as Q1 Earnings Approach? - Yahoo! Finance Canada](https://news.google.com/rss/articles/CBMihgFBVV95cUxQZXJzdUd1djJzdGxFejY0bmFmYzZLR3hxNGMxR01zX1FuTVZjNGVhYXZ6MEo4QXRRalpiWVJrZ1R1RkpLSDFEY1hqYnRISDJQOXVjZWtkT3NrbERBNTJ2RGhaRzlNY3VpbE1ORTJLeFk1WmhlVW9Famk5UDdtU2thdzlBUHh2UQ?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 16 Dec 2026 18:50:00 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：國票證券：台股市場風險偏好有所回溫- 新聞 - MoneyDJ；統一證券：台股空方殺盤動能逐步趨緩- 新聞 - MoneyDJ；《台股盤後》量增V轉、收漲764點，國安防線失而復得- 新聞 - MoneyDJ

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [國票證券：台股市場風險偏好有所回溫- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxQSWN1bkw0S2tNT2duMHNxejd0b1k2THd5QUJVQXByRUk3cXZJSndCdkhUSVNPOEpQUUxKd0xFT3drbVBoME5YbGZJY1dDendPb0hHeFBmbG5ud2wyYkxnTXktbThoVnAwN1VRQnJlLW9zYjZXakRRYzNMN3kzWVd4a29iMThnYUtaRDhlZEduMFBBQQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 17 Dec 2026 00:51:00 GMT
- [統一證券：台股空方殺盤動能逐步趨緩- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxQUTN2M3JzR04yRGpaN2JhdmdGOUFxNVZQMFk3a3gxajhTY0R5MENERXUwMjJCLVNHZVZpc3BLUlEyNkdSdDBIWHpvaWZYS19aZHplNkxlRlEwVDB5dk9TZkpJaXphOVA3V1dkcGt0MzZPbl9Qd1gzVEZlMHVmVWhUQjZIa2I2alpkQTBPR1lqU0xoQQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 17 Dec 2026 00:51:00 GMT
- [《台股盤後》量增V轉、收漲764點，國安防線失而復得- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPU1RLNWp0dU1fRTZ4MUp5VVMyWEkyZGtLcDhwR2xMTkRUelRmc0FRR0t4cENZb3dBNlduRmgzcnBTLU1EOHZ1eXl0TW5NTlNCcDU2SXM0cU5HTTFwNldyRlJzTWVOQXFEb0VmbXpYNHVvaldRdElfVkZqMkZRWVBYSFNXTjZaMkVVRXJLMGQ3bjBMZw?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 16 Dec 2026 08:09:00 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
