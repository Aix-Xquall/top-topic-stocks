# 每日股市熱門話題分析 - 2026-12-10

本報告由自動化流程產生，僅供研究輔助，不構成任何投資建議。

## 重點摘要

1. **綜合市場情緒**｜負向｜熱度 41｜市場確認 23.32｜同向 1/3
2. **先進封裝與 CoPoS**｜中性｜熱度 2｜市場確認 N/A｜同向 0/0
3. **散熱與液冷供應鏈**｜正向｜熱度 6｜市場確認 35.78｜同向 1/2
4. **AI 伺服器與資料中心**｜正向｜熱度 14｜市場確認 0.00｜同向 1/8
5. **半導體與晶片供應鏈**｜正向｜熱度 7｜市場確認 0.00｜同向 1/8

## 市場驗證

為避免循環驗證，相關係數使用「價格調整前」方向信心與股價報酬計算。

- 3日相關係數：-0.33（樣本 25）
- 5日相關係數：-0.01（樣本 23）
- 同向比例：4/25

| 話題 | 市場確認 | 同向 | 背離 | 3日方向報酬 | 5日方向報酬 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 綜合市場情緒 | 23.32 | 1/3 | 1 | -0.00% | +6.82% |
| 先進封裝與 CoPoS | N/A | 0/0 | 0 | N/A | N/A |
| 散熱與液冷供應鏈 | 35.78 | 1/2 | 1 | +0.26% | -10.88% |
| AI 伺服器與資料中心 | 0.00 | 1/8 | 7 | -11.39% | -4.91% |
| 半導體與晶片供應鏈 | 0.00 | 1/8 | 7 | -14.09% | +5.56% |
| 新興題材：MoneyDJ | 0.00 | 0/1 | 1 | -35.10% | -39.84% |
| 記憶體與 HBM 供應鏈 | 0.00 | 0/3 | 3 | -22.28% | +14.37% |
| 新興題材：11月營收 | N/A | 0/0 | 0 | N/A | N/A |

### 方法調整建議

- 方向信心與股價呈負相關；應檢查正負向詞庫，並降低新聞直接提及但股價背離的權重。
- 同向比例偏低；隔日排序應降低背離題材與低信心供應鏈推估。

## 每日迭代追蹤

此表用來觀察每日模型分數是否逐步貼近市場表現。

| 日期 | 3日相關 | 5日相關 | 同向比例 | 樣本 |
| --- | ---: | ---: | ---: | ---: |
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
| 2026-12-10 | -0.33 | -0.01 | +16.00% | 25 |

## 歷史回測摘要

- 回測日期：2026-12-10
- 近5日 3日相關：-0.52
- 近5日 5日相關：-0.06
- 同向比例：+16.67%
- 權重狀態：未調整

- 方向準確度：+16.67%
- 信心排序準確度：-0.52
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

摘要：綜合市場情緒 相關新聞集中在：三大法人賣超台股74.92億元 - 經濟日報；台股漲246.83點 - 經濟日報；台股收盤上漲247點！聯發科飆5% 台積電、鴻海收黑 - 經濟日報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | -0.49 | -1.40% | -8.86% | 2,110.00 | 2,480.00 | -14.92% | 同向 | 98.27 | 21.58 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2317 鴻海 | 新聞直接提及 | -0.32 | -0.47% | -6.58% | 213.00 | 289.00 | -26.30% | 未明確 | 16.57 | 13.04 | 1260.80B TWD / 49.33% | 2026-12-01 |
| 2454 聯發科 | 新聞直接提及 | -0.21 | +1.88% | -5.01% | 3,795.00 | 4,920.00 | -22.87% | 背離 | 62.35 | 57.99 | 55.03B TWD / 5.77% | 2026-11-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 2 篇新聞命中。
- 2317：新聞直接提及「鴻海」，共 1 篇新聞命中。
- 2454：新聞直接提及「聯發科」，共 1 篇新聞命中。

### 主要來源

- [三大法人賣超台股74.92億元 - 經濟日報](https://news.google.com/rss/articles/CBMie0FVX3lxTFA1dDdwZXNSN3ZKVVZQVHZhSXUzU2pGcmFUMFhtNTlBV3U0TFVZVkZLcklkMUNQZW9WT2x1djNqQVFzQkFScGVQTzBFbjlXT1pVU3ZpeUx2MDBmUF82U3o1eXd6TUNJY1RuaFJhTS1nTG9YWHZkbjcyUXh3a9IBX0FVX3lxTE51amNhNUp6SzhPWWdpcm45UXJqY0ZWOC1tWTFqRVJ3dmdqcUktQzFYb0s4a0FFcjFOOS16TTVabk0yTk0zX0ZFa0FvWWIxaEYzN3BTcmVGM3ZMRjh2YXlz?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 10 Dec 2026 07:12:51 GMT
- [台股漲246.83點 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE54VG10OGgtSGtaSTJSYWZmWVFWTGtzTXItV3g2bGNxc0poeVdjc2RUS3JKdDJrNllsWGpmSmlhN2tmejRzNWpRUEJSR2RmUU5jUGtBMnlyWlh1d9IBX0FVX3lxTE9WUlNwM1YtODFSY0lDNkp5VFlhM0FHLUY2NjNiejdhOEhBTzlrS09FQVhDSDNKY2RlcUkzQ09FbWpncXdXa3ZKME5TWW0zcWVqcXU4UGE1QVBzcjJLeVRN?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 10 Dec 2026 06:00:38 GMT
- [台股收盤上漲247點！聯發科飆5% 台積電、鴻海收黑 - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1RMW5HV1lGTUsyVzNURkk2MVR4cWhMUk9QN1FwM2c2VnYwajIzYnBZaXYxeEFvWUxCc3JiTnhXM3lSTEV1WkM0eDBwajFhNGcwYUNIdE4xejdKQdIBX0FVX3lxTE1VSDhjcTJJbGhDZjRDUE1jd1ZaUjdHMDRYdE1COUxyNkNna2tKRVVDM2huSE5zMS1OWUdDaVRkWmtDZk5JT2Q4UmJ2N0pyN0R1Ny1hRGhqT1lHa3JyTTZJ?oc=5) - https://news.google.com/rss/search?q=site%3Amoney.udn.com%20%E8%AD%89%E5%88%B8%20OR%20%E5%8F%B0%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 09 Dec 2026 13:00:00 GMT

## 先進封裝與 CoPoS

摘要：先進封裝與 CoPoS 相關新聞集中在：聯發科整合台積電 CoWoS-L 與英特爾 EMIB 技術，AI 晶片封裝進入成本與良率競賽 - TechNews 科技新報；中國 AI 晶片自主化瓶頸不是設計，而是製造！先進封裝與 HBM 成追趕關鍵障礙 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 2330 台積電 | 新聞直接提及 | 0.00 | -1.40% | -8.86% | 2,110.00 | 2,480.00 | -14.92% | 不適用 | 98.27 | 21.58 | 561.91B TWD / 63.53% | 2026-12-01 |
| INTC 英特爾 | 新聞直接提及 | 0.00 | -35.71% | +26.18% | 57.55 | 114.68 | -49.82% | 不適用 | N/A | N/A | N/A USD / N/A | N/A |
| 2454 聯發科 | 新聞直接提及 | 0.00 | +1.88% | -5.01% | 3,795.00 | 4,920.00 | -22.87% | 不適用 | 62.35 | 57.99 | 55.03B TWD / 5.77% | 2026-11-01 |
| 3711 日月光投控 | 產業/供應鏈推估 | 0.00 | -1.11% | -8.84% | 536.00 | 703.00 | -23.76% | 不適用 | 17.55 | 30.25 | 95.03B TWD / 61.56% | 2026-12-01 |

關聯理由（前 3）：
- 2330：新聞直接提及「台積電」，共 1 篇新聞命中。 同時符合主題標籤：advanced packaging, CoWoS, CoPoS, FOPLP。
- INTC：新聞直接提及「英特爾」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- 2454：新聞直接提及「聯發科」，共 1 篇新聞命中。

### 主要來源

- [聯發科整合台積電 CoWoS-L 與英特爾 EMIB 技術，AI 晶片封裝進入成本與良率競賽 - TechNews 科技新報](https://news.google.com/rss/articles/CBMipAFBVV95cUxQM29xY18tNGM4MkZsY0xmYVJWRFdqS1lYbmRvR2p4M012b1BMeEs4SkVfWG5JSndPeUU4SXVvREoyVzBNNDNLR3BseXlMM0xpYzg5cFllaFRXakl2d0RLTktTZG1BWC1iTzU2NVNROVpuN3hGLUQwVmdMM3RMT0NvX2x6Xy1aWWtuZXlSY09LbGQzVXBwSGRseENyV3doV2ZFX0Y0cg?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 10 Dec 2026 07:01:55 GMT
- [中國 AI 晶片自主化瓶頸不是設計，而是製造！先進封裝與 HBM 成追趕關鍵障礙 - TechNews 科技新報](https://news.google.com/rss/articles/CBMinAFBVV95cUxOZzE0aGEwVE5YdXpNcFYzYVIxMlI1WktFLXkzX0lPempkVFhVZ19TOFNDbnpSbzhaRVhINW9KdjJ1eTR4bDhTZTk4VllWTXJmdy1XSHJ6aDUxMTNZM25Jb2R2RTNfbm9uWE1adUtaazBZOFB3a1g3ekNQelBYTjNuZGJINFhfOEowS1V3RjJJbFg0ZWFiRHZQN1NGblE?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 10 Dec 2026 06:53:22 GMT

## 散熱與液冷供應鏈

摘要：散熱與液冷供應鏈 相關新聞集中在：散熱營收創高股價卻不同調！奇鋐、健策、富世達誰更有戲？法人估它明年獲利暴增220％ - 旺得富理財網；散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報；ASIC 加速導入液冷，外資看好散熱雙雄 2027 年營運動能 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| 3017 奇鋐 | 新聞直接提及 | +0.28 | -1.36% | -16.75% | 2,535.00 | 3,435.00 | -26.20% | 背離 | 90.78 | 28.13 | 24.13B TWD / 38.82% | 2026-12-01 |
| 2454 聯發科 | 新聞直接提及 | +0.42 | +1.88% | -5.01% | 3,795.00 | 4,920.00 | -22.87% | 同向 | 62.35 | 57.99 | 55.03B TWD / 5.77% | 2026-11-01 |

關聯理由（前 3）：
- 3017：新聞直接提及「奇鋐、散熱」，共 5 篇新聞命中。 同時符合主題標籤：thermal。 方向判斷命中詞：創高。
- 2454：新聞直接提及「聯發科」，共 1 篇新聞命中。

### 主要來源

- [散熱營收創高股價卻不同調！奇鋐、健策、富世達誰更有戲？法人估它明年獲利暴增220％ - 旺得富理財網](https://news.google.com/rss/articles/CBMiakFVX3lxTE5JMHhEbnFIcjdQTXdCQk1aUDR1ZmdWZC1wVkFvYUtKM1BKOFF5dVB5eFNJWnJmaFE5M3dINGcwTkU2T2JwR205QXhoeno2a28zeEJmRGZnMnhmNXUxaTlWTG1KRzFmVGZKb2c?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 08 Dec 2026 07:03:29 GMT
- [散熱股又有大消息？花旗喊買奇鋐、雙鴻 目標價齊升逾14% - 經濟日報](https://news.google.com/rss/articles/CBMiWkFVX3lxTE04UXU3RGRUUnBBVElIbVBGZWozMUxfTzNsbE50ejYzRE1pUTJBQ0FNWS03VjRSYlZrUWkzSXhuNHhFQl9teWs5YTJ4QUU4ck1MZ0NneEk3XzF3UdIBX0FVX3lxTE5tclh3dXNNWDhDMnNiYmMyRW1DRFJwZUt6ZlZXMmdEYlhoQU9VR1pSeTVrVUpVT2FWOE1idEkxdXRhYTYyYVpMcnRwaWQ4NGpmRUNTREJUQ2UwNU01N0pF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 08 Dec 2026 08:00:00 GMT
- [ASIC 加速導入液冷，外資看好散熱雙雄 2027 年營運動能 - TechNews 科技新報](https://news.google.com/rss/articles/CBMia0FVX3lxTE9BSGNMN19ZRnVKQWhKSFpfcFc1eDdKVk9EbDBXZVhPTF84UEd4U1pxZkhKS1JiWEkxMEJsSldEakZHWWFVQ1h4QUNZTlRxS0ppelNVVXhWemU4RThDbjFDaG1YREdQVFYwcEpF?oc=5) - https://news.google.com/rss/search?q=%E5%A5%87%E9%8B%90%20%E8%BC%9D%E9%81%94%20%E6%95%A3%E7%86%B1%20Rubin%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Tue, 08 Dec 2026 01:46:40 GMT

## AI 伺服器與資料中心

摘要：AI 伺服器與資料中心 相關新聞集中在：AI Chip Stocks: Nvidia, AMD and Broadcom Attempt Recovery After Selloff - Coinpaper；Intel Expects Rivals Like NVIDIA to Take Its AI Server Chip Share, but It's Betting on AI Agents. Can the Stock Get Back to $100 by 2028? - 24/7 Wall St.；Token 月增逾 10% 支撐 AI 發展！瀚亞揭 2027 投資首選日股、亞債 - TechNews 科技新報

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.28 | -35.10% | -39.84% | 132.82 | 228.38 | -41.84% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | +0.27 | -35.71% | +26.18% | 57.55 | 114.68 | -49.82% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | +0.27 | -6.98% | N/A | 437.85 | 516.10 | -15.16% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | +0.27 | -1.40% | -8.86% | 2,110.00 | 2,480.00 | -14.92% | 背離 | 98.27 | 21.58 | 561.91B TWD / 63.53% | 2026-12-01 |
| AVGO 博通 | 新聞直接提及 | +0.25 | -2.98% | -14.57% | 316.37 | 446.77 | -29.19% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| MSFT 微軟 | 產業/供應鏈推估 | +0.02 | -9.74% | +16.59% | 457.89 | 507.29 | -9.74% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 3711 日月光投控 | 產業/供應鏈推估 | +0.02 | -1.11% | -8.84% | 536.00 | 703.00 | -23.76% | 背離 | 17.55 | 30.25 | 95.03B TWD / 61.56% | 2026-12-01 |
| 2454 聯發科 | 產業/供應鏈推估 | +0.04 | +1.88% | -5.01% | 3,795.00 | 4,920.00 | -22.87% | 同向 | 62.35 | 57.99 | 55.03B TWD / 5.77% | 2026-11-01 |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA」，共 2 篇新聞命中。 同時符合主題標籤：AI, artificial intelligence, GPU, datacenter。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- INTC：新聞直接提及「Intel」，共 1 篇新聞命中。 同時符合主題標籤：AI, CPU, server CPU, x86。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 1 篇新聞命中。 同時符合主題標籤：AI, GPU, datacenter, AI server。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AI Chip Stocks: Nvidia, AMD and Broadcom Attempt Recovery After Selloff - Coinpaper](https://news.google.com/rss/articles/CBMingFBVV95cUxPZG5LeDItNkJnVVZhaS1KSUt0UTh2Z0h0TEJ6bEJQbV9BTDNXcXlYQnNaNUpXem9QS0RsSklQSEh0bzVTeFFVMU9PbjJPVDBuRk5IZ2VNS1RtMlQ4SjJwTTFIUUlzbUcwSGVHMmctcWZoMllkX0o4TFZBUU92eUE4ejFNTUJHT3lhWTMzRnBaQ3VYY2psX2xId1JDSXRlUQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 08 Dec 2026 16:02:57 GMT
- [Intel Expects Rivals Like NVIDIA to Take Its AI Server Chip Share, but It's Betting on AI Agents. Can the Stock Get Back to $100 by 2028? - 24/7 Wall St.](https://news.google.com/rss/articles/CBMihwJBVV95cUxNazZrbU5PUWVDUHhvU0NIMHpDbVJEdUhrZzRhaS1qR3ZmMm1ETU5EVkZNZTZ5LVMzdUg5NUpPcnBDRTh5d2xTRG0wd1pZQ1I2MkwwNldocGQzN3JpVlg2ajdpUnBHRENJSFR3N3hjNFNoelVvZkx5U1Nid2hmbVNORGN6Q3YtM2s4cXlTellYZFRybHNueDBhN2hlbWZCUlNpX1FTbmN4UHlmbWpWOEJmTFctdENwRjBVdHhhTUNUWkZncHQ1dFFJazZsbjVwbldkOG8xWm5jOVBEVnVSR1VmZ1NBcjh2QXJKWUQ0bElSNHRrTHhaMTFqOUtFXzl5MEFjVTJxSnhOZw?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 09 Dec 2026 15:03:00 GMT
- [Token 月增逾 10% 支撐 AI 發展！瀚亞揭 2027 投資首選日股、亞債 - TechNews 科技新報](https://news.google.com/rss/articles/CBMiXkFVX3lxTFBhcjJHNTFaa0ptaWwwTFBpWUo0WHY1VXdGcTNzcXBJdmlxaTBBdmViYlRxN0dnRnI1MTdGaWI0UGY1cVIyQ2xlZU5ydk9sWFZHbUZBejg2eFhmUG9VX1E?oc=5) - https://news.google.com/rss/search?q=site%3Atechnews.tw%20%E5%8D%8A%E5%B0%8E%E9%AB%94%20OR%20AI%20OR%20%E6%99%B6%E7%89%87%20OR%20%E5%85%88%E9%80%B2%E5%B0%81%E8%A3%9D%20when%3A3d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 10 Dec 2026 05:14:13 GMT

## 半導體與晶片供應鏈

摘要：半導體與晶片供應鏈 相關新聞集中在：AMD Has More Than Doubled in 2026 and Just Climbed Another 4% on a Strong Day for Chip Stocks. Can the Stock Reach $500 by 2027? - 24/7 Wall St.；AI Chip Stocks: Nvidia, AMD and Broadcom Attempt Recovery After Selloff - Coinpaper；Intel Expects Rivals Like NVIDIA to Take Its AI Server Chip Share, but It's Betting on AI Agents. Can the Stock Get Back to $100 by 2028? - 24/7 Wall St.

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.28 | -35.10% | -39.84% | 132.82 | 228.38 | -41.84% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AMD 超微 | 新聞直接提及 | +0.28 | -6.98% | N/A | 437.85 | 516.10 | -15.16% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| AVGO 博通 | 新聞直接提及 | +0.28 | -2.98% | -14.57% | 316.37 | 446.77 | -29.19% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| INTC 英特爾 | 新聞直接提及 | +0.27 | -35.71% | +26.18% | 57.55 | 114.68 | -49.82% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| 2330 台積電 | 新聞直接提及 | +0.26 | -1.40% | -8.86% | 2,110.00 | 2,480.00 | -14.92% | 背離 | 98.27 | 21.58 | 561.91B TWD / 63.53% | 2026-12-01 |
| 2303 聯電 | 產業/供應鏈推估 | +0.06 | +1.15% | -6.97% | 88.10 | 164.50 | -46.44% | 同向 | 6.80 | 12.78 | 24.95B TWD / 17.50% | 2026-12-01 |
| MU 美光 | 產業/供應鏈推估 | +0.02 | -22.91% | +79.23% | 739.08 | 971.00 | -23.88% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 產業/供應鏈推估 | +0.02 | -8.82% | +3.72% | 93.42 | 291.88 | -67.99% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- NVDA：新聞直接提及「NVIDIA」，共 2 篇新聞命中。 同時符合主題標籤：semiconductor, chip。 方向判斷命中詞：strong, demand stays strong。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AMD：新聞直接提及「AMD」，共 2 篇新聞命中。 同時符合主題標籤：semiconductor, chip。 方向判斷命中詞：strong, demand stays strong。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- AVGO：新聞直接提及「Broadcom」，共 2 篇新聞命中。 同時符合主題標籤：semiconductor, chip。 方向判斷命中詞：strong, demand stays strong。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [AMD Has More Than Doubled in 2026 and Just Climbed Another 4% on a Strong Day for Chip Stocks. Can the Stock Reach $500 by 2027? - 24/7 Wall St.](https://news.google.com/rss/articles/CBMi_AFBVV95cUxNNlZSOU9PVFQ1THpMNnl2dDdXWEtrcEZ4S1VqLVhvWHRLSlM1UkQwTG05WjhZNmEyYmZtWjhRLVMyd1E5YXZ1YXJXb3p6Y3ZyZXhFLTJJejFDM09IRkJ1MnZDUDk2WGl4emRVd2M2SklBZ2lBeURYb3dDOU92WEJBY1RlQk9zNmUwYnMzYnMtWnZyLWVIWTFnRUFtMFhSR2JuazJXQVBrNC04RTVOMURENFlLdHNOelRfbUQyaE12ZGJSZmlTbEZxZTliYTMyQmJSOFMtLXJOYzNuSnhOYkhrSTgtazBlc0tfaTdlaHpZNVlERE85OU16UWhtbUs?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 09 Dec 2026 18:58:00 GMT
- [AI Chip Stocks: Nvidia, AMD and Broadcom Attempt Recovery After Selloff - Coinpaper](https://news.google.com/rss/articles/CBMingFBVV95cUxPZG5LeDItNkJnVVZhaS1KSUt0UTh2Z0h0TEJ6bEJQbV9BTDNXcXlYQnNaNUpXem9QS0RsSklQSEh0bzVTeFFVMU9PbjJPVDBuRk5IZ2VNS1RtMlQ4SjJwTTFIUUlzbUcwSGVHMmctcWZoMllkX0o4TFZBUU92eUE4ejFNTUJHT3lhWTMzRnBaQ3VYY2psX2xId1JDSXRlUQ?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Tue, 08 Dec 2026 16:02:57 GMT
- [Intel Expects Rivals Like NVIDIA to Take Its AI Server Chip Share, but It's Betting on AI Agents. Can the Stock Get Back to $100 by 2028? - 24/7 Wall St.](https://news.google.com/rss/articles/CBMihwJBVV95cUxNazZrbU5PUWVDUHhvU0NIMHpDbVJEdUhrZzRhaS1qR3ZmMm1ETU5EVkZNZTZ5LVMzdUg5NUpPcnBDRTh5d2xTRG0wd1pZQ1I2MkwwNldocGQzN3JpVlg2ajdpUnBHRENJSFR3N3hjNFNoelVvZkx5U1Nid2hmbVNORGN6Q3YtM2s4cXlTellYZFRybHNueDBhN2hlbWZCUlNpX1FTbmN4UHlmbWpWOEJmTFctdENwRjBVdHhhTUNUWkZncHQ1dFFJazZsbjVwbldkOG8xWm5jOVBEVnVSR1VmZ1NBcjh2QXJKWUQ0bElSNHRrTHhaMTFqOUtFXzl5MEFjVTJxSnhOZw?oc=5) - https://news.google.com/rss/search?q=AMD%20Intel%20INTC%20stock%20AI%20chip%20earnings%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 09 Dec 2026 15:03:00 GMT

## 新興題材：MoneyDJ

摘要：新興題材：MoneyDJ 相關新聞集中在：《台股盤後》收漲246點，39K、5日線得而復失-新聞內容-基金 - MoneyDJ；國票證券：台股整理後有望重新站回年線- 新聞 - MoneyDJ；中信投信：明年台股聚焦四大方向，兼顧成長與防禦- 新聞 - MoneyDJ

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| NVDA 輝達 | 新聞直接提及 | +0.21 | -35.10% | -39.84% | 132.82 | 228.38 | -41.84% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- NVDA：新聞直接提及「輝達」，共 1 篇新聞命中。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [《台股盤後》收漲246點，39K、5日線得而復失-新聞內容-基金 - MoneyDJ](https://news.google.com/rss/articles/CBMikAFBVV95cUxPcmpLeVp0V09oajRZaW4xbVJ4QlpIVllkRnh0VmFrOXc1UGpnNzBQc2pKX21QZkI0c2FLcTFYRjdKU04xUXRodEZwS05rSTNEOFRlUl80elVXRFFVZU1CcmdNZHIwdUlXOXFnX3BieTUwYUw0b0RCM2w3VE1sOEp4M3I2dWFJMHAzY3NTYlJLclk?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 10 Dec 2026 08:13:00 GMT
- [國票證券：台股整理後有望重新站回年線- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxOTHBmTHowZEU1QWVIWmhUTWdjWEYwVjA1ZG0zMGpzVjlycVM3Ql9WOHQxY0JqZ2Q3UEd0S0NEdXpGSHo1bFJhZ1FBU2dpaU5TR0JJbmJxUUYxVUNTMmFuWjFoRzkyNURteFhORWl6T3NyMDNNX3NUVDI1cXVYXy04dkRadVdiUk1sTzEtbjZuem9PUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Thu, 10 Dec 2026 00:48:00 GMT
- [中信投信：明年台股聚焦四大方向，兼顧成長與防禦- 新聞 - MoneyDJ](https://news.google.com/rss/articles/CBMikgFBVV95cUxPT3BWZE96Y2sxTkVFQU5WNlZwR0VES0NSSmR0WEZhX2tmaFhRNUdsTi1zWF9lUHlGWGFjZGtzcTNoZ05qTHBybXlva2xabHczVkUwd0tYbkYzckVFcEd4WU80cXdMcGY4VVJsaEtrSExnUjMyUGIyTVg5VGFLa3FKRmRLTGdla3BYZk9JQ2ZfUURXUQ?oc=5) - https://news.google.com/rss/search?q=site%3Amoneydj.com%20%E5%8F%B0%E8%82%A1%20OR%20%E5%80%8B%E8%82%A1%20when%3A7d&hl=zh-TW&gl=TW&ceid=TW:zh-Hant Wed, 09 Dec 2026 21:05:00 GMT

## 記憶體與 HBM 供應鏈

摘要：記憶體與 HBM 供應鏈 相關新聞集中在：Micron Could Soar in 2027 - But This AI Stock Might Be Even Bigger! - Yahoo Finance Singapore；Micron Could Soar in 2027 - But This AI Stock Might Be Even Bigger! - TradingView；Sandisk’s CEO Pitches Inference Memory With “10x More Density” Than HBM. A Threat to SK Hynix? - TIKR.com

### 相關公司

| 公司 | 關聯 | 方向性信心 | 3日 | 5日 | 現價 | 歷高 | 距高點 | 驗證 | EPS | PER | 營收 / YoY | 日期 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | --- |
| MU 美光 | 新聞直接提及 | +0.28 | -22.91% | +79.23% | 739.08 | 971.00 | -23.88% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| SNDK SanDisk | 新聞直接提及 | +0.28 | -8.82% | +3.72% | 93.42 | 291.88 | -67.99% | 背離 | N/A | N/A | N/A USD / N/A | N/A |
| NVDA 輝達 | 產業/供應鏈推估 | +0.01 | -35.10% | -39.84% | 132.82 | 228.38 | -41.84% | 背離 | N/A | N/A | N/A USD / N/A | N/A |

關聯理由（前 3）：
- MU：新聞直接提及「Micron、memory、MU」，共 6 篇新聞命中。 同時符合主題標籤：AI memory, memory, HBM, HBM4。 方向判斷命中詞：risk, strong, surge。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。
- SNDK：新聞直接提及「SanDisk」，共 2 篇新聞命中。 同時符合主題標籤：NAND, SSD, flash memory, memory。 方向判斷命中詞：risk, strong。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；company_universe.csv 未提供 CIK，無法抓取 SEC EDGAR XBRL。
- NVDA：產業/供應鏈推估：公司標籤符合「記憶體與 HBM 供應鏈」關鍵字 HBM；其中 1 篇新聞出現相關標籤。
  - 資料備註：未設定 ALPHAVANTAGE_API_KEY，跳過 Alpha Vantage 估值補充。；未設定 SEC_USER_AGENT，跳過 SEC EDGAR XBRL。

### 主要來源

- [Micron Could Soar in 2027 - But This AI Stock Might Be Even Bigger! - Yahoo Finance Singapore](https://news.google.com/rss/articles/CBMif0FVX3lxTE50dV9mZi0xREVXa1dwVFdsNk05U2MwM08tanlYMFZCV3RQNjVEVTdMYUVVZWJlUVB0MkhuTldLWjBBYldYT2JmYUI4ajB3d2pObmNKdWdqNExCVVZjYV9oQVpzM1lGbXlCX0lRZ2I0cWo4SmhjaWMzSjV6NmZjQlU?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 09 Dec 2026 19:00:00 GMT
- [Micron Could Soar in 2027 - But This AI Stock Might Be Even Bigger! - TradingView](https://news.google.com/rss/articles/CBMivAFBVV95cUxNVmJUMHYyVzFybUFFN0RwbmNQYVV6RVkzVkFWNTVHanVJZFlyUDcxMlFiWHhvLVdLTGhxY1lEdUpSdUY0bmtZTTJ1ejEwMWQ1Ykd6Rk9RZHA3bmtuZmJxdzVZdGZ3dmFKcEhwZ3FydVVCaUxVQmVzdDNzTWgtWmRDeVFOS0Z2WnY4akpCNHRPRXI0YVhJbjkySWNZNm80a1hLal9HazNENEdQdlVFQjMxaUVIMGpnT1J6OERoTA?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 09 Dec 2026 19:00:00 GMT
- [Sandisk’s CEO Pitches Inference Memory With “10x More Density” Than HBM. A Threat to SK Hynix? - TIKR.com](https://news.google.com/rss/articles/CBMixwFBVV95cUxNVWpMaFFnVlpoN0lMWi1HUWwzSUVRS1J3VXpPNTl0T2xNUUREOVdQM0Z0Y1czVnVmMXpSWC1kUnYxN3JZZm1yVjdOT0FzeVZsc0tnUkdaZTk2dDVvTTVHTFkwczhyblRiemh1OGJiOWVrc2lzQmZxQ3hvRzNlNVVWbE5SUWIzUURkcFlMd2NqZEd5MDE4bms3aXUtcHZtZFNxMlVvNU1jRElBVDVHY1h4NEl1c1lZRGptYkdNYnVFTGlSWU9vM1JZ?oc=5) - https://news.google.com/rss/search?q=Micron%20MU%20SanDisk%20SNDK%20HBM%20memory%20AI%20stock%20when%3A3d&hl=en-US&gl=US&ceid=US:en Wed, 09 Dec 2026 18:00:00 GMT

## 新興題材：11月營收

摘要：新興題材：11月營收 相關新聞集中在：營收速報 - 映泰(2399)11月營收1.57億元年增率高達47.34％ - 鉅亨網；營收速報 - 華建(2530)11月營收43.84億元年增率高達21143.85％ - 鉅亨網；營收速報 - 暉盛-創(7730)11月營收1.64億元年增率高達285.44％ - 鉅亨網

### 相關公司

目前沒有足夠依據推估相關公司。

### 主要來源

- [營收速報 - 映泰(2399)11月營收1.57億元年增率高達47.34％ - 鉅亨網](https://news.google.com/rss/articles/CBMiT0FVX3lxTE5TaDBtMWdKUU9oSHFSS25jTmdLOUpSa3dWb3NXYkhnQlU1TU5vODRqMEY0bHk5TmNydTh6aGlMNi01MllJaXNRZS1XT1YyZTQ?oc=5) - Google News source discovery | 鉅亨網 Thu, 10 Dec 2026 09:53:25 GMT
- [營收速報 - 華建(2530)11月營收43.84億元年增率高達21143.85％ - 鉅亨網](https://news.google.com/rss/articles/CBMiT0FVX3lxTE5SSXBvb1JFY1czUlh2eEhsaTBqNXB4SjEyUGJVakVHRTE1SkxMdDk4eXB3dnBJUUZEeUpieFBLU3F5Z1IxQ29ZRjJlZjJPeG8?oc=5) - Google News source discovery | 鉅亨網 Thu, 10 Dec 2026 09:53:32 GMT
- [營收速報 - 暉盛-創(7730)11月營收1.64億元年增率高達285.44％ - 鉅亨網](https://news.google.com/rss/articles/CBMiT0FVX3lxTE9KZFFpY3ZtUEY4c2ZtVUdYYnRNR0FJeHQzUkMzSVE0QmRtbUxyN2w0STVodXp6dW5iR2E4TzAtTmYzN3RWQjdEd1RsanpEZWs?oc=5) - Google News source discovery | 鉅亨網 Thu, 10 Dec 2026 09:54:36 GMT

## 資料缺口與需人工確認

- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=intl-markets，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=news，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=research，原因：HTTP Error 404: Not Found
- RSS 抓取失敗：https://tw.stock.yahoo.com/rss?category=tw-market，原因：HTTP Error 404: Not Found
