# CSCO Intelligence Report

- ticker: **CSCO**
- Report as_of: **2027-01-01**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/CSCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CSCO/key-statistics/
- AI analysis snapshot as_of: **2027-01-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-02T04:54:57.538776+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 3, 'ai': 14, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20270101T051715Z-58433a06/CSCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 13 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 18.18%; oldest publication 2026-12-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 134.3100 |
| Return 1D (%) | -2.2347 |
| Return 1W (%) | 0.8106 |
| Return 1M (%) | 36.8695 |
| Return YTD (%) | 77.5886 |
| Return 1Y (%) | 77.5886 |
| Annualized volatility (%) | 40.0615 |
| Beta vs SPY | 1.2974 |
| Max drawdown (%) | -29.7448 |
| Sharpe (rf=0) | 1.6408 |
| Downside deviation (rf=0, %) | 26.7232 |
| Sortino (rf=0) | 2.4597 |
| Historical VaR 95% (1D, %) | 3.4693 |
| Historical ES 95% (1D, %) | 5.6537 |
| Correlation vs SPY | 0.5145 |
| Tracking error vs SPY (%) | 34.6754 |
| P/E (trailing) | 35.72 |
| P/B | 10.24 |
| EV/EBITDA | 26.34 |
| Revenue growth (%) | 24.40 |
| Forward P/E (estimate) | 22.20 |
| Gross margin (%) | 64.07 |
| Operating margin (%) | 27.17 |
| Return on equity (%) | 30.38 |
| Free cash flow yield (%) | 1.97 |
| MA50 | 109.8306 |
| Close vs MA50 (%) | 22.2883 |
| MA200 | 107.3288 |
| Close vs MA200 (%) | 25.1388 |
| RSI (14, Wilder) | 70.8900 |
| MACD (12,26) | 8.0098 |
| MACD signal (9) | 7.2117 |
| MACD histogram | 0.7982 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CSCO': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 134.3100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.2347 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.8106 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 36.8695 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 77.5886 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 77.5886 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 40.0615 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.7232 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.4597 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.4693 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.6537 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5145 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.6754 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2974 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -29.7448 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.6408 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.2024 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 64.0740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 27.1720 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 30.3800 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.9660 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 35.7207 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 70.8900 -> Overbought momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.7982 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 22.2883 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 25.1388 -> Clearly above the moving-average trend level.

## TAILWINDS

### Cisco Systems Just Hit a New All-Time High. Is the Stock a Buy for 2027?
- Summary: Cisco Systems Just Hit a New All-Time High. Is the Stock a Buy for 2027?
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7gFBVV95cUxOMVVKaG94MVdXTFl1SXBVYVluRDIyNWdWWnhaUXIxLVRpOUhDWnlrdTFMWjdPTjlLcDAxMm1ENkQ0RC1jWHVGdkdRVEJUb00zM3F4TWZ0c3NFTXF2Mm5ZeG11MDdoZDV3aE5BbHplN2xHQW1rMFdaTXJuWFYyaWhJQnNrRjR2YVcwQmtyaVBTcEhtN2g2aW1DcmV1Q1F3bjFDX1laSjVhVUZtb2tndlJ5N2dpclFTMUdPNnNYMUJzQmtNYmJOOTRxUldsTE1IZ3hrUzdPNjdBMERkU0VNNGNCMEU2U2NWNzE2YllNYlF3?oc=5>

### Cisco Stock Hits All-Time High As Cybersecurity Concerns Lift Networking Stocks
- Summary: Cisco Stock Hits All-Time High As Cybersecurity Concerns Lift Networking Stocks
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxQNU4tdmFteUw2NnpzNnNOR3gxemV4Tkl6LVBoT1RVQzBlMzQ4QnFaLWlTRnNyczZySkFtTTFpd2QxN1BCd1FmblFYRUxYRkhGWU9teDlaWmZEOWVzeVNrRmdZS1QyT255N3poQ2VUMnV2SEI4bGxNSlFXUGNRWHhfdFlJZzVFejhaSEgtd1hTY2NVWXUtN0JMTF9tRzFZRFR6MVljU0xYc3FGYkhCNmVldjZqSEtQNURpa1ViclF2S3NzN1NYV1AxUF9aeXdKYWpIQUQ0d0xfQQ?oc=5>

### Cisco Systems: Will This Year’s Best Dow Jones Stock Continue Soaring?
- Summary: Cisco is considered a top performer in the Dow Jones, raising expectations for continued growth.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE1kb0RmSFdaZ05sdVF1REdQZ09ET1psaEh5N3NmeTJLMzZCOUl3ZzNlM1ZTN3JkRWozMEs5d3JEcnNsWWZMRllKSjM3YTZKdllGZFM5clFVaXg?oc=5>

### Cisco Stock Hits New 52-Week High: What's Going On?
- Summary: Cisco shares reached a new 52-week peak, reflecting investor optimism.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQT0wyUk1fcFlPcTRMX3pGMUdZRzFfcF9rdVZtWkhRaGlMSnkxdjRRT2pMZDhYeE1fekNPZVo3N2psLWdrUGZfYVdUdHN2RTd1ZzhtTGtjVnNXaDVhMEdQZGU3Z0l6NEtVTlcyV2VGeGJuN0tOb0txUkFaRXZqOGVtNFdiUTlJQ2tXVjdYM1pTcXE3MjBoZEJ1V0hXNy0ySjlEd1FYbjVMYkxoTnYydVE?oc=5>

### Cisco Stock Hits a Record as AI Sales Head Toward $9 Billion
- Summary: Cisco's stock surged to a record high, driven by strong AI sales momentum.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNWVpMcWJHMzhqaGxwYWFUbW9Yc3dvc0k2TTJjWWFBcC1tbWx0bHYtemdvT25VQ0w5bGdRNm1fVTNCVDlIZVFfMFFDQy01MXFoNFlmZFp4eS1oUnlWbmhhTDJPM2JpVUt4WUFHTFBzTmUyT0h0d2RlcGlaWlZ6cDBKbDkxWlp1Q2NEQTF5WFFHSDlBNVJkb1BRUXlxSUFaT0FNNFc2V2V1WFhoNnBrOGVBOHZGN2ZvQ0t5bFhn?oc=5>

## HEADWINDS

### Cisco (CSCO) Shares Slip as Options Turn Defensive
- Summary: Cisco (CSCO) Shares Slip as Options Turn Defensive
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxOLVJTeWoycTZxNW10LXlvVEJMTXdsLVMyVzhKclcwaVF1TmJETkFpblVkV1V4d2QwYnVrS1NrVHVqNC1vTWVTbV9zVGNkTmtxb0tURlpSa2FFWGM4TW5MOWIzdDdsaFdoQmI5Qm1NRFM3LUJBRC03T2FfMmljMHZvLVJ0YzBtczRNTVFkaUdkazM?oc=5>

## CATALYSTS

### Cisco Earns Top Dow Stock of 2026 Status, By Far
- Summary: Cisco tops Dow list for 2026, indicating strong performance.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQOXdiNWhjaUFSUnZyU3pMa1ZSLXR0Q1R2MDh6WjR1OGZYMTJHbjVIcjRIVFFfallGZmQwVFFEbW9DbTFENzc1aDNDbWN0ckNsYzdYMnA1akoyRTVkSk1UMlQ0NVZpa2dsZ0tyV1JlemE5UHZMdUh0dDlMeThCeEliZEpkNUEzTXR4TnhoMTdfVndTeGxOb3dLcmRfcnBiQ3FFZndsVjRXc1oxS2VmRlJj?oc=5>

### Cisco Stock Finally Beat Its Dot-Com Peak… Sort Of
- Summary: Cisco shares surpass previous highs, signaling potential upside.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQd2lONUt2M3JXM0RiUkhvOUkwMlJaSE51Z1hoMTU1SF8wQms2MF9ySDZvRWk3OG4yYVNDbmlKSExib2Jpd0ZNeG9QQ2VQaEJHdHlKMlBucmg4R09wV1Q4LThOTURDUU0xU1lHcFowZWk5UzhqS0JFWklUNE9hUVB1MS1EN3lONE50Ql9UdmRWRWg0ZFBwbHhrQg?oc=5>

### Cisco Systems (CSCO)'s Technical Outlook is Bright After Key Golden Cross
- Summary: Cisco's technical analysis signals a bullish trend after a key golden cross, suggesting potential upside momentum.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPdGxfSk5FU2ZnSTh3bVA1LWNjN3lUUXhvbWU4ZzJxbDR4Slc3T29ZOV9ySUw1cTFLR0NFY0h1OWppLUtkV1FuTndhbjdFRDMtSE44ekMxRHloelZxTTVaNVQ5RXBveTVXQ0hDaE1wUlU5Ym43QzZNSmVkanpVM0hIaW8wemctcDZnNWxrZU1JMUJuTzgtQ05MVXVaSURPaFBwaVhV?oc=5>

### Cisco Stock Passes HSBC's $133 Target. Where Does Growth Come From Now?
- Summary: Cisco exceeds HSBC target, raising questions on future growth drivers.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNSG8zcVlZeENLaV9YLU80TlVyb3VBSTVkSmtXeEVGVlVEOGdkS01oVnFMLU5GU3Z5cUgzN2FXUVBNNFJUZ2pWaXB4T3dWbldFeTNNWnE2WTdMZDZDU2VRa3FOQzVnNllWTDI2cHcwUHpFWmpENlFxS2dOWHc2TGNGNVlQOTBDUXNVNzZvYWpyeW13SllicElyX1k4TXdxM3lZQ1gydldSUFhYY0ZpZTNTUkt5MzZVVkZRTXNKSWNnbl92d2YtN1Jz?oc=5>

### Why is Cisco Systems stock surging to an all-time high today?
- Summary: Cisco's stock reached an all-time high, reflecting strong market enthusiasm and positive investor sentiment.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNN1dSeVNDb3AtSkx0cDJRTXF3eWpLUjlaUHUwbFB2bHc3Z3U2amVHdmtNZ0NscHhJdW9jclFpeWtaSzByY3ZkNjZ6dUxEZU8xSGRKVF9RRGdrOGpFdnNMMzhiRS1WSlpEcktIbThoT3FHaEJHcm1oTGtIZjEzemk5c2gzZXZBYnRSNUtFM05VTUhJcmVhaW5iWGNna1E5cDNFVHQyYzF5RW1zQTVURE5HcE5HWWVaOFpqM01ySl9R?oc=5>

### Is AI Infrastructure Demand Altering The Investment Case For Cisco Stock (CSCO)?
- Summary: AI infrastructure demand may reshape Cisco's investment appeal.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPd2R2QTB6YUhHNC1HVkJITEFZTUstaElVMjVDSWpOeU5kMXlIbTVvTnRCZXlXSVFGWGkybUk2Mk1wOGxrWTdaXzEwbE9GY1pIaU9LYU9jQmxPRDk0R2pNbjBiT2IxaDAyN2gyWGFzX1JPcGVDMEtJd3Q5c0hjRnhwdXYxRWx4dllXOV9MMjFIb2x1TmdjVVFFbklBTVZYa1ZUM2V4bXdNT1dDSFl3MFVMWTVvOXVtSlRtcXhIUTNRR3hqUVFQRmVr0gHMAUFVX3lxTE1qei1SMlAxM0lBZ1dDWlc5WjlFOUZQMzN4XzhQZVJxNGROdnNyRk1BWEVoRWt6LW9ybXhjRHc2ZUh3NEJoVGpyUEk0dVdUQ2dPbExjT2NuVE9hSmpYVXoyMFl4bGd0Q3lfeklJaGQtX1cyUlF0LXNYS2xIcEJrMHJSYUwxbnFSM2JzQjZ1QWxPTXQxOEdod1kwaVlfQTNOcEpzMzBJdmRqMHdCclhwSTVpWXBfR19Gc1BONTBwbVpRWXVNTEs1NC1GT0haRQ?oc=5>

### Why Cisco Stock Bumped Higher Today
- Summary: Cisco shares rose today, reflecting positive market sentiment.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE44dUtqaUVuTGwyOEZ2dmd1ak41V2tYRFlSbUZpaW9RZzljN0dnMUZHWUtobWh4WGxvUEEwMmd3dm9TQUU4RXFxaWdyUy1WbGFJWHZRVzlDaGsyejdsQ3kzNG93RWF5WHlvYU9GTWlrWnZKbXFoTnc?oc=5>

### Cisco Systems (CSCO) Sees Fresh Cybersecurity Demand From AI Security Concerns
- Summary: Cisco anticipates increased demand for cybersecurity amid AI concerns.
- Date: 2026-12-31 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNUTA5cFRNRDI3ZS1ZVzRYQW9nZGYtcWtGc09fYW5LcDdBRGVrelQ2WmJyR3VXSVpua2FMVG5TMUlVeGZLM29XT01oZ2dXMkxrb1FsYmVCeDBCa2hDQWZ6bkRReTczWk96VURMWVVjZWlIN2Q4SmZTSS1GN1Y2RlRZTkRUeVdYbGJiTnNKdWhXT3hidnNiOWJoTQ?oc=5>

### Cisco Stock (CSCO): $1,000 at the 2000 Peak Is Now $1,716
- Summary: Cisco stock price comparison to 2000 peak noted.
- Date: 2026-12-31 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMie0FVX3lxTE5fZ21XeUo3ak5xcXdma3UxN0F6OFdrUHRlbXZ1LVhiQW5jZlBobnBoajdZekdGZWRaNHZ5NlpXLVZtbkFZeUI2OXMzaFh4d3VyYXB3SDVDdEU5cXVxOVNidUEzYVFISldyb1JDTlRTYWtDQ1BlNmloZ0ZwYw?oc=5>

### Cisco’s Next Big Move Could Catch Wall Street Off Guard
- Summary: Cisco's upcoming strategic move may surprise investors.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOaExLUWlsWEZpZkNBRnFJYzluZk9vMGpWeWtxWjNCVWxLMnpjTUY5S2NQZm1vWnV4R3JpUzR2UEg0TXdIczJoZXU3b29jbXV2ZjRjaWpFZmFjSWY1eVlYemZjc3RTRHdDWTc0OExIWGdrdzFqaDlJbkRvdUhmVmxKMGFGM2pjRm5OTDhBVWlpbGp6Mzl6R1ZTbDJPVEFoYkE?oc=5>

### Cisco's Networking Growth Accelerates: Can it Beat ANET & NVDA?
- Summary: Cisco's networking growth compared to competitors ANET and NVDA.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQNEpYb2ZrSExIOXpZVzJOVTBvRTBoMFNSWEVFazB3bVhSZTctaXNSaFQyX0s5a3hHWlIwYmRfbmdZakY1Z2J3eFB6VjRMeGJqcl8tM0JGZ0VJZjZRcmMzbjhoazNRdUxWOVI3UGc5TmJXZlprQUh5Uk5LdmZfb0lrdmt3UUV0ekxidDhHcWJRaGNNemdiT3lUa0U4VHMtWmdGLTlNMGx0T041dXVWUExzejBHeFA?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CSCO** | **35.72** | **10.24** | **26.34** | **24.40** | **529,510,203,392.00 USD** | **77.59** |
| ANET | 61.13 | 17.52 | 51.60 | 58.50 | 288,081,018,880.00 USD | 74.02 |
| FFIV | 37.24 | 6.61 | 27.34 | 13.30 | 26,548,158,464.00 USD | 82.67 |
| HPE | 15.86 | 2.33 | 9.13 | 50.30 | 63,958,052,864.00 USD | 105.87 |

Peers fetched as_of: 2027-01-01; CSCO reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2027-01-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-17
- Revenue (latest available single quarter): 12,844,000,000.00 USD; period 2018-04-29/2018-07-28; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 4,552,000,000.00 USD; period 2026-07-26/2026-10-24; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/858877/000085887726000185/csco-20261024.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi7gFBVV95cUxOMVVKaG94MVdXTFl1SXBVYVluRDIyNWdWWnhaUXIxLVRpOUhDWnlrdTFMWjdPTjlLcDAxMm1ENkQ0RC1jWHVGdkdRVEJUb00zM3F4TWZ0c3NFTXF2Mm5ZeG11MDdoZDV3aE5BbHplN2xHQW1rMFdaTXJuWFYyaWhJQnNrRjR2YVcwQmtyaVBTcEhtN2g2aW1DcmV1Q1F3bjFDX1laSjVhVUZtb2tndlJ5N2dpclFTMUdPNnNYMUJzQmtNYmJOOTRxUldsTE1IZ3hrUzdPNjdBMERkU0VNNGNCMEU2U2NWNzE2YllNYlF3?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPNTBIOFkzaWJ1WmZPUHhGZWdBNWNwMmxoX3JyUTdydWM4SHJuZUsxWUtOdXBwcVF6WURxcVRhVGllWUQxRXZrUVVVeHVnR3VBaDRJVVdKWmdvLWkxUG8wTGNXNnhXeHRWOF9rLU5DMDFfZ1dOVTlNMHJSV3pNalBhd0dWTWdMZFhnVWlBZ19QVmhFTFZVZE5hTHRxdTlERUFabXcxNXRrNGNzVnNWUDMwTHF5cw?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxQNU4tdmFteUw2NnpzNnNOR3gxemV4Tkl6LVBoT1RVQzBlMzQ4QnFaLWlTRnNyczZySkFtTTFpd2QxN1BCd1FmblFYRUxYRkhGWU9teDlaWmZEOWVzeVNrRmdZS1QyT255N3poQ2VUMnV2SEI4bGxNSlFXUGNRWHhfdFlJZzVFejhaSEgtd1hTY2NVWXUtN0JMTF9tRzFZRFR6MVljU0xYc3FGYkhCNmVldjZqSEtQNURpa1ViclF2S3NzN1NYV1AxUF9aeXdKYWpIQUQ0d0xfQQ?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE1kb0RmSFdaZ05sdVF1REdQZ09ET1psaEh5N3NmeTJLMzZCOUl3ZzNlM1ZTN3JkRWozMEs5d3JEcnNsWWZMRllKSjM3YTZKdllGZFM5clFVaXg?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxQT0wyUk1fcFlPcTRMX3pGMUdZRzFfcF9rdVZtWkhRaGlMSnkxdjRRT2pMZDhYeE1fekNPZVo3N2psLWdrUGZfYVdUdHN2RTd1ZzhtTGtjVnNXaDVhMEdQZGU3Z0l6NEtVTlcyV2VGeGJuN0tOb0txUkFaRXZqOGVtNFdiUTlJQ2tXVjdYM1pTcXE3MjBoZEJ1V0hXNy0ySjlEd1FYbjVMYkxoTnYydVE?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNWVpMcWJHMzhqaGxwYWFUbW9Yc3dvc0k2TTJjWWFBcC1tbWx0bHYtemdvT25VQ0w5bGdRNm1fVTNCVDlIZVFfMFFDQy01MXFoNFlmZFp4eS1oUnlWbmhhTDJPM2JpVUt4WUFHTFBzTmUyT0h0d2RlcGlaWlZ6cDBKbDkxWlp1Q2NEQTF5WFFHSDlBNVJkb1BRUXlxSUFaT0FNNFc2V2V1WFhoNnBrOGVBOHZGN2ZvQ0t5bFhn?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxOLVJTeWoycTZxNW10LXlvVEJMTXdsLVMyVzhKclcwaVF1TmJETkFpblVkV1V4d2QwYnVrS1NrVHVqNC1vTWVTbV9zVGNkTmtxb0tURlpSa2FFWGM4TW5MOWIzdDdsaFdoQmI5Qm1NRFM3LUJBRC03T2FfMmljMHZvLVJ0YzBtczRNTVFkaUdkazM?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQOXdiNWhjaUFSUnZyU3pMa1ZSLXR0Q1R2MDh6WjR1OGZYMTJHbjVIcjRIVFFfallGZmQwVFFEbW9DbTFENzc1aDNDbWN0ckNsYzdYMnA1akoyRTVkSk1UMlQ0NVZpa2dsZ0tyV1JlemE5UHZMdUh0dDlMeThCeEliZEpkNUEzTXR4TnhoMTdfVndTeGxOb3dLcmRfcnBiQ3FFZndsVjRXc1oxS2VmRlJj?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNZE9pT0JxQUpGU2dqMG9LUmp5WlRwSHVzWjg3MmdiUS1HTUVoQVRtMHE4QXowNGhwS3hsQ3VpMm5ZaFRaeXBocXFQM3ljZHg3R1lYY2w4bmwyYUNHTDNhRkptbWYzRGRwS0dGd3N2VkpnOGhnYW92T1RrVDRod0ZXdG1rMlI?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQd2lONUt2M3JXM0RiUkhvOUkwMlJaSE51Z1hoMTU1SF8wQms2MF9ySDZvRWk3OG4yYVNDbmlKSExib2Jpd0ZNeG9QQ2VQaEJHdHlKMlBucmg4R09wV1Q4LThOTURDUU0xU1lHcFowZWk5UzhqS0JFWklUNE9hUVB1MS1EN3lONE50Ql9UdmRWRWg0ZFBwbHhrQg?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPdGxfSk5FU2ZnSTh3bVA1LWNjN3lUUXhvbWU4ZzJxbDR4Slc3T29ZOV9ySUw1cTFLR0NFY0h1OWppLUtkV1FuTndhbjdFRDMtSE44ekMxRHloelZxTTVaNVQ5RXBveTVXQ0hDaE1wUlU5Ym43QzZNSmVkanpVM0hIaW8wemctcDZnNWxrZU1JMUJuTzgtQ05MVXVaSURPaFBwaVhV?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNSG8zcVlZeENLaV9YLU80TlVyb3VBSTVkSmtXeEVGVlVEOGdkS01oVnFMLU5GU3Z5cUgzN2FXUVBNNFJUZ2pWaXB4T3dWbldFeTNNWnE2WTdMZDZDU2VRa3FOQzVnNllWTDI2cHcwUHpFWmpENlFxS2dOWHc2TGNGNVlQOTBDUXNVNzZvYWpyeW13SllicElyX1k4TXdxM3lZQ1gydldSUFhYY0ZpZTNTUkt5MzZVVkZRTXNKSWNnbl92d2YtN1Jz?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNN1dSeVNDb3AtSkx0cDJRTXF3eWpLUjlaUHUwbFB2bHc3Z3U2amVHdmtNZ0NscHhJdW9jclFpeWtaSzByY3ZkNjZ6dUxEZU8xSGRKVF9RRGdrOGpFdnNMMzhiRS1WSlpEcktIbThoT3FHaEJHcm1oTGtIZjEzemk5c2gzZXZBYnRSNUtFM05VTUhJcmVhaW5iWGNna1E5cDNFVHQyYzF5RW1zQTVURE5HcE5HWWVaOFpqM01ySl9R?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPd2R2QTB6YUhHNC1HVkJITEFZTUstaElVMjVDSWpOeU5kMXlIbTVvTnRCZXlXSVFGWGkybUk2Mk1wOGxrWTdaXzEwbE9GY1pIaU9LYU9jQmxPRDk0R2pNbjBiT2IxaDAyN2gyWGFzX1JPcGVDMEtJd3Q5c0hjRnhwdXYxRWx4dllXOV9MMjFIb2x1TmdjVVFFbklBTVZYa1ZUM2V4bXdNT1dDSFl3MFVMWTVvOXVtSlRtcXhIUTNRR3hqUVFQRmVr0gHMAUFVX3lxTE1qei1SMlAxM0lBZ1dDWlc5WjlFOUZQMzN4XzhQZVJxNGROdnNyRk1BWEVoRWt6LW9ybXhjRHc2ZUh3NEJoVGpyUEk0dVdUQ2dPbExjT2NuVE9hSmpYVXoyMFl4bGd0Q3lfeklJaGQtX1cyUlF0LXNYS2xIcEJrMHJSYUwxbnFSM2JzQjZ1QWxPTXQxOEdod1kwaVlfQTNOcEpzMzBJdmRqMHdCclhwSTVpWXBfR19Gc1BONTBwbVpRWXVNTEs1NC1GT0haRQ?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE44dUtqaUVuTGwyOEZ2dmd1ak41V2tYRFlSbUZpaW9RZzljN0dnMUZHWUtobWh4WGxvUEEwMmd3dm9TQUU4RXFxaWdyUy1WbGFJWHZRVzlDaGsyejdsQ3kzNG93RWF5WHlvYU9GTWlrWnZKbXFoTnc?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxOZ2RzbzVQckM4SWNrR3JsUGZsMG9iNmY0OE53c2dkZHNkZUlyd1JlRUU1VWxSQlFqYmdtVENlT01NMVBadXVmcHZ1VndGZ1RsYjI5Y1R4MFFqcnExRFR5T2paRmlBSzhfc05FY2NkYVZGM2RmUHRkTEpleHdrNVhUaUZlRE8?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNUTA5cFRNRDI3ZS1ZVzRYQW9nZGYtcWtGc09fYW5LcDdBRGVrelQ2WmJyR3VXSVpua2FMVG5TMUlVeGZLM29XT01oZ2dXMkxrb1FsYmVCeDBCa2hDQWZ6bkRReTczWk96VURMWVVjZWlIN2Q4SmZTSS1GN1Y2RlRZTkRUeVdYbGJiTnNKdWhXT3hidnNiOWJoTQ?oc=5
- https://news.google.com/rss/articles/CBMie0FVX3lxTE5fZ21XeUo3ak5xcXdma3UxN0F6OFdrUHRlbXZ1LVhiQW5jZlBobnBoajdZekdGZWRaNHZ5NlpXLVZtbkFZeUI2OXMzaFh4d3VyYXB3SDVDdEU5cXVxOVNidUEzYVFISldyb1JDTlRTYWtDQ1BlNmloZ0ZwYw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOaExLUWlsWEZpZkNBRnFJYzluZk9vMGpWeWtxWjNCVWxLMnpjTUY5S2NQZm1vWnV4R3JpUzR2UEg0TXdIczJoZXU3b29jbXV2ZjRjaWpFZmFjSWY1eVlYemZjc3RTRHdDWTc0OExIWGdrdzFqaDlJbkRvdUhmVmxKMGFGM2pjRm5OTDhBVWlpbGp6Mzl6R1ZTbDJPVEFoYkE?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQNEpYb2ZrSExIOXpZVzJOVTBvRTBoMFNSWEVFazB3bVhSZTctaXNSaFQyX0s5a3hHWlIwYmRfbmdZakY1Z2J3eFB6VjRMeGJqcl8tM0JGZ0VJZjZRcmMzbjhoazNRdUxWOVI3UGc5TmJXZlprQUh5Uk5LdmZfb0lrdmt3UUV0ekxidDhHcWJRaGNNemdiT3lUa0U4VHMtWmdGLTlNMGx0T041dXVWUExzejBHeFA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
