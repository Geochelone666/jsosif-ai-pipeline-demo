# CSCO Intelligence Report

- ticker: **CSCO**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/CSCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CSCO/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T05:02:41.238146+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 1, 'ai': 16, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/CSCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 11 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 22.73%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 131.0900 |
| Return 1D (%) | 0.3598 |
| Return 1W (%) | 9.1053 |
| Return 1M (%) | 35.4235 |
| Return YTD (%) | 73.3311 |
| Return 1Y (%) | 71.1316 |
| Annualized volatility (%) | 39.8954 |
| Beta vs SPY | 1.3033 |
| Max drawdown (%) | -29.7448 |
| Sharpe (rf=0) | 1.5525 |
| Downside deviation (rf=0, %) | 26.6312 |
| Sortino (rf=0) | 2.3257 |
| Historical VaR 95% (1D, %) | 3.4693 |
| Historical ES 95% (1D, %) | 5.6537 |
| Correlation vs SPY | 0.5174 |
| Tracking error vs SPY (%) | 34.4760 |
| P/E (trailing) | 34.86 |
| P/B | 10.00 |
| EV/EBITDA | 25.72 |
| Revenue growth (%) | 24.40 |
| Forward P/E (estimate) | 21.67 |
| Gross margin (%) | 64.07 |
| Operating margin (%) | 27.17 |
| Return on equity (%) | 30.38 |
| Free cash flow yield (%) | 2.01 |
| MA50 | 107.2710 |
| Close vs MA50 (%) | 22.2045 |
| MA200 | 105.9048 |
| Close vs MA200 (%) | 23.7810 |
| RSI (14, Wilder) | 74.8992 |
| MACD (12,26) | 7.5046 |
| MACD signal (9) | 5.6492 |
| MACD histogram | 1.8554 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CSCO': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 131.0900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3598 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 9.1053 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 35.4235 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 73.3311 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 71.1316 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 39.8954 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.6312 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.3257 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.4693 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.6537 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5174 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.4760 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3033 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -29.7448 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.5525 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.6701 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 64.0740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 27.1720 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 30.3800 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.0143 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.8644 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 74.8992 -> Overbought momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.8554 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 22.2045 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 23.7810 -> Clearly above the moving-average trend level.

## TAILWINDS

### Jim Cramer’s Cheaper Way to Play the Cybersecurity Boom: Cisco and Arista Stock
- Summary: Analyst Jim Cramer highlights Cisco’s growth potential in cybersecurity, suggesting a positive outlook for investors.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNVDN6V2lCdkwxSXR0WlF0ZjJxMlBkQktyMy1CdmstRW9nRVZNcW1ua0tieDNDd0lXaUU4Y1dSaWJlZHg0OEZVQnFmcjV5aTRpcElEX1JnTjRuTnExczlfWlhSTTdSaERsczN1NlZWelpvcmZiSWN5Rm15NGlaSUFZcVVLbjNoUHBOQ0lKVzExZUlYdkdEVGZaV1NJVnJROEZrUFZhRlNsZTBZNnU5cm1fUkdZZVdxU05zYXdOc1J3?oc=5>

### Jim Cramer Sees More Upside In CSCO, ANET Stocks After More Than 70% Rally This Year — Why This Strategist Is Buying Cisco For 2027
- Summary: Cramer predicts long‑term upside for Cisco, recommending purchase for 2027.
- Date: 2026-12-22 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxPMXE4WkFxNlNBV1VuZmU3QVRKYXB1SS1zS1I3bTFkT1dpb2FCOWU1MnJocDNBeFpWdXg5YTR0SnpFNmRBbERsT0xHWUdrMkN1WVFzN3pnckNPcFl5N0sxRHZ2R1N3X0ZlWThTdUE0T3hjMW9YVmE2QzJCcUxsdnp6Z2RRdWpUTUZGNmZoYURaOVlMVUhCdlRkOHpQRTcwYUh3WW5GYnZsUVhMWVY1T2djWFNOT3lkQnAyOGo0RmNVQUt4Y0p2SzRXMEdFUndOREdVQTJodEdCc3N0XzRVSFdz?oc=5>

### The AI Boom Could Put Cisco Back in the Spotlight
- Summary: Highlights potential growth from AI adoption, suggesting increased demand for Cisco’s networking solutions.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQd0JGUlhLeGZzc1FzSE1FU0h0MnpwS0xmbnpfN1B4X0duUXpvR0FOYzdyQXhub3hJenUxeFlfbEZpb1NwVlZEc0thbF9Vd2pIMEQ1T25zZUJCemZMaURWUk10RWhDYlh0UVFtSXNLWUVBeWdmYTgtVllJWVJEbXpnS1Z1SWthX3BvbDNWY1VkQnB5UTJweVlNdg?oc=5>

### Cisco: Priced For A Quantum Refresh Before The Orders Show Up (NASDAQ:CSCO)
- Summary: Cisco is pricing a quantum refresh ahead of order confirmations, signaling anticipated product demand and revenue growth.
- Date: 2026-12-18 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNdFo2aURSWmZEeXlIbEVBWEhVUEt0OXBGVUl1NjRWZnV6Vi1YR1BIdHFKV1dRenlTcHY2ZnRieUZpUVg0aXRvUHBEcjV6YXYycnpLWU1RMFlYMmdwcE5pc3NhWHR6cUxBSjNiOFJJM1BQdWFSS25jVEthVUhCaDhHMVRGNkJiQ3JXUmpueFExYzREcFFoV0k5OTJTVWNXV3lrNGRR?oc=5>

### CSCO Stock Heads For Best Year Since 2003 — Cisco Product Chief Warns AI Agents Could Push Cybersecurity Into A ‘Larger Market Than Coding’
- Summary: Positive outlook for 2024, AI-driven demand could expand cybersecurity market, boosting Cisco's prospects.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxONnRIM3pOeC10aE9QTXBIR25MU3ljVmttRVA0dTFRSVQwS212WEd6M19mc1FpeXZ1M1c1Z041SEZuNjlZcFpvRFpNMU54TTZaanAzNEw0bF9sckxxVUhidE9yWUJWTTB2NTlPZ3BZRHAwUC0zbFhLWDVJSXRGM3VHeDRtaGljUmZOS2hybjAwUDRHcDctMk5Tbjl4WE9ac2M5b2h5MTZGMWZMd09RX2dqZ2p3Z0wxSTNLOXhBdW5qQ2xsbm9sRTdDTnljVDJ4Z0NVUmY5Q2V3?oc=5>

### Strength Seen in Cisco (CSCO): Can Its 4.2% Jump Turn into More Strength?
- Summary: Recent share price rise suggests investor confidence, potentially indicating stronger future performance.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNNklSY00zUUY1ak1LcmVKeFk2ZkYxMUlXVjFkSFo5UXk0YXBSblZsZTd4OUcxb3ZlaGlYYkplTU9nSWQzSDVrNGt0RHY4SEItUVdVeGJoOTU3UmprMnd5OGJHYnZ2cHhnUzFtemt5TGhraGMtVFBlRV9DZW9ySWd1MUthd2E5NDBiRGVkVmhuT18zbXFHMEE?oc=5>

### Where Does Cisco Systems (CSCO) Value Sit As AI Demand Builds?
- Summary: AI demand growth may justify higher valuation, supporting bullish sentiment.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNQnd0R1RNVmVLLUhtaE9EZ1dTaXp5Z3VVYzRIWUdqMHVqVGcxVHJGczlRcEZDdmlDWmhpUno2TTljM1M0bi1NMVJkdktpcUNxdWxhcGNGNHk0djJ1a2ZrWS1uYVAtZWZFTnlpVnNacWtvNXg5U2gwRWo1VGVDQmxxTUNSVDAxNGhfM3E3LWFEWFI0NlR4TzZfSS1R?oc=5>

### Bull of the Day: Cisco Systems (CSCO)
- Summary: Daily bullish commentary highlights favorable market view for Cisco shares.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNVnZsNlVTMXJSWFBHQ3p3SkxuX1RvSTN5d2lvVHNESUVCbGs2UW91RkxGZUVSb3JEeEJieS1CTTVsSTRyR3NlSVJGMDAwT0JYbUstYVpEUzRRQUJVdzFBWXZ0WlZaYTIwNlBpZkFWU0FQT2lHWWNxVTlkNkQyVmFmVmVlc0t4dmZyeWIwMUJDVzRPMnVl?oc=5>

### Cisco Systems, Inc. (CSCO) is Attracting Investor Attention: Here is What You Should Know
- Summary: Investors are increasingly interested in Cisco, signaling potential upside.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOeW1SdUkyQ1pjR2Vod2VXck5xT1RIM1pvRkpPSThoYy1sNnV4djk5STBvb2tqMHh4ZnJaNG5BSWJ0N1pGWkQyUjc1cjZpTUxWeWdGY2paM0JHWkRRWFVIemtGVjZnZEJVSFhTNFVYcGI2blMwY1JGX1pVZlk2TFV1cjZZUkhYaFU2cTNQc2c5VGJsdDB4Tk5rS2VoYU80U00?oc=5>

### Cisco Stock Is Making a Comeback Few Expected
- Summary: Cisco shares are rebounding unexpectedly, indicating renewed investor confidence.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQZEpOU2NWZjY5NW42MkNreUFIV1JHSEc0dTVYMzYxUTF5eVU0cG9zanFRSnM0SG1RTjQ0N3FRYTdZeWowYmVKV3ZSVS1iTzZ4SzJfVUYwckIyUVctM0phVmZwaHZmS1JxNzRRTWlSSGxLeklCSW8yeXNiQVNuSGRCUGtTV05jYUhRenBRYlVRN2tJRDRycWxVbGx6VDE?oc=5>

### Cisco Stock Touched New 52-Week High Amid AI Hardware Rotations and Breaches
- Summary: Shares hit a 52‑week peak, driven by AI hardware focus and recent security incidents.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 0.88
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxNYlYwLU9mdlBpOF9lZ2MyS0NrRHlpVFM5SnVJXzBUSEZlUTVXYndtZzB5TUphUU8wemhKUzkyMl9IVkFvbWRaM1FZbEI2LWF2a0QxTllINERaNWw1TW15R0V1MElzLVRVem83YlowejdHOU1weGtDSFhuQ2VuWi1yVmNmVUNhRGp6YUxyQ1l3SEhldUhYbHRCVWJSelV0M3hYeXJrbXVFVERNV3I5Sm9YUkY1SVdqNzhRSm9uSGdZZTZ6V3poMmluRkNEVUdPd1ZRTHkw?oc=5>

## HEADWINDS

### Is Cisco Systems (CSCO) Facing A Slower AI Data Center Buildout?
- Summary: Potential slowdown in AI data center expansion could limit growth.
- Date: 2026-12-22 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPRWYtVlduUEZPRkpyT0JhODQ4MWdlOU4wMGMtTnBWMnN6ZXpfMG9UbVZxWnQtRS1zTy1NblpMSW1FRXRvejVzTXhmWkVNcFlOQzRnOVNEZGNYTmhKQjdaT2ZIaWo5UnE2VXhaR3A5MExIQl9VX2RtY19EczNFRlhWVWVvNVotV3NYazd3M3kwN2swRVIxU2JsckRyMDk?oc=5>

## CATALYSTS

### Cisco Stock Is Up 70% in 2026 and Just Passed Its Average Price Target
- Summary: Cisco Stock Is Up 70% in 2026 and Just Passed Its Average Price Target
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxPYUxMUnFZWDU2d2lETFFpQldpZkozSjUwak5YbUhjdmE4TlJWLVlMa2owMXhzRnE3dE5icHdpd0NMYkd2SkNJMEJNeUdTaDhfUHVVdTc0MkhWUnI3WmFJdjJFWTdORmp2YmpzdTktbWdVd0otaWhpT0l5OHpyU0RqdDRXWFhtY3FiYjl5eVQ2bHR0dUxhYWVySjdCa0xOVjVKMV82NHEtSjUtVG9NYlN0MmRqRQ?oc=5>

### Cisco Systems (CSCO) Files Shelf Registration, Is The Stock Still Cheap?
- Summary: Cisco files a shelf registration, indicating potential future offerings and signaling confidence in its capital structure.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNaDJ0X3pCcnBlY0pkVWo1TkhpWFR6bnk2QnhyM1hPa1BFeEJTQ2YwaDVyZDZqd1o1YnhYTktuN09uVEhENHptcHNYRFRUQ0JCVWhkQzVUdGVvcHNXY0M3YW5FcEdFQWM0eDlTVTRFczFDVXZUM0dYbU4wN3JFalJrLVNnMVpaR3VCZjZQTEhVRjBuUi1KdGVuemhRSQ?oc=5>

### Cisco: Accelerating Growth Comes At A Price (NASDAQ:CSCO)
- Summary: Cisco reports growth but at higher costs, indicating potential earnings impact.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOaWdCbno5R0xfT3Frc0NtS3VCcnNLaExBZ2hOckZtZW5QVWlSNXJFNVpWaWFwdXdHaWhMNWVHR2lIMk5Oa2IxYWJBWmlraE5QbEdKQmk5Z2hTTmU2N0U3c3pVeXdmOUZjS1liNnRNU2JxcGEtOC14clJPOEZ5VkZUTEtJOGlrdlRreHhr?oc=5>

### Cisco Systems, Inc. (CSCO) Stock forecasts
- Summary: Analysts project future earnings and revenue growth for Cisco.
- Date: 2026-12-23 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNcVRFSmU5YWh0djFETXcySFQ2MmZJaTl0RDJvdTBMZGFEU1VybGFyNVNpR3BSOFA0UnlZcEtOdlBNZ1A2b0NOTHR3TEJyV1puNm45Z0hIOXJpSFJmODFfRWlrSXlCSHRuek1MZllmeXEwUW45aVItMGJTRzVuTEVSRWdRdEpKTDBwMmh1SVcxc1V1VWM?oc=5>

## RISKS

### Is Cisco Stock Riskier Than Its Run Suggests?
- Summary: Analysis questions Cisco's risk profile versus historical performance.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOdk1ORFEwVERUdl9FMjFPY1NLZHBCZHV6YmRjVE1KUDlHc2dxV1VCMXVsLVhWQ1pWLXpqc0VIWTdOYkVPdkRGRUdsdWwwRDdGa1hCcmhwOHhCb1BKMGhPSnM5WUgzOTlhSTZLUHV2RXdyaWI5T01YVERySDRGZnNhN0k5MlFpR1l1MVYyYmk3WWg0OGNtMU1xYThzc1c2cXBmcm1pMG1Ic1k?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CSCO** | **34.86** | **10.00** | **25.72** | **24.40** | **516,815,519,744.00 USD** | **71.13** |
| ANET | 60.37 | 17.81 | 52.51 | 58.50 | 292,894,572,544.00 USD | 73.10 |
| FFIV | 34.84 | 6.36 | 26.22 | 13.30 | 25,509,646,336.00 USD | 72.02 |
| HPE | 16.27 | 2.39 | 9.32 | 50.30 | 65,613,164,544.00 USD | 99.54 |

Peers fetched as_of: 2026-12-23; CSCO reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-23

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

- https://news.google.com/rss/articles/CBMivgFBVV95cUxNVDN6V2lCdkwxSXR0WlF0ZjJxMlBkQktyMy1CdmstRW9nRVZNcW1ua0tieDNDd0lXaUU4Y1dSaWJlZHg0OEZVQnFmcjV5aTRpcElEX1JnTjRuTnExczlfWlhSTTdSaERsczN1NlZWelpvcmZiSWN5Rm15NGlaSUFZcVVLbjNoUHBOQ0lKVzExZUlYdkdEVGZaV1NJVnJROEZrUFZhRlNsZTBZNnU5cm1fUkdZZVdxU05zYXdOc1J3?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxPMXE4WkFxNlNBV1VuZmU3QVRKYXB1SS1zS1I3bTFkT1dpb2FCOWU1MnJocDNBeFpWdXg5YTR0SnpFNmRBbERsT0xHWUdrMkN1WVFzN3pnckNPcFl5N0sxRHZ2R1N3X0ZlWThTdUE0T3hjMW9YVmE2QzJCcUxsdnp6Z2RRdWpUTUZGNmZoYURaOVlMVUhCdlRkOHpQRTcwYUh3WW5GYnZsUVhMWVY1T2djWFNOT3lkQnAyOGo0RmNVQUt4Y0p2SzRXMEdFUndOREdVQTJodEdCc3N0XzRVSFdz?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQd0JGUlhLeGZzc1FzSE1FU0h0MnpwS0xmbnpfN1B4X0duUXpvR0FOYzdyQXhub3hJenUxeFlfbEZpb1NwVlZEc0thbF9Vd2pIMEQ1T25zZUJCemZMaURWUk10RWhDYlh0UVFtSXNLWUVBeWdmYTgtVllJWVJEbXpnS1Z1SWthX3BvbDNWY1VkQnB5UTJweVlNdg?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNdFo2aURSWmZEeXlIbEVBWEhVUEt0OXBGVUl1NjRWZnV6Vi1YR1BIdHFKV1dRenlTcHY2ZnRieUZpUVg0aXRvUHBEcjV6YXYycnpLWU1RMFlYMmdwcE5pc3NhWHR6cUxBSjNiOFJJM1BQdWFSS25jVEthVUhCaDhHMVRGNkJiQ3JXUmpueFExYzREcFFoV0k5OTJTVWNXV3lrNGRR?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxONnRIM3pOeC10aE9QTXBIR25MU3ljVmttRVA0dTFRSVQwS212WEd6M19mc1FpeXZ1M1c1Z041SEZuNjlZcFpvRFpNMU54TTZaanAzNEw0bF9sckxxVUhidE9yWUJWTTB2NTlPZ3BZRHAwUC0zbFhLWDVJSXRGM3VHeDRtaGljUmZOS2hybjAwUDRHcDctMk5Tbjl4WE9ac2M5b2h5MTZGMWZMd09RX2dqZ2p3Z0wxSTNLOXhBdW5qQ2xsbm9sRTdDTnljVDJ4Z0NVUmY5Q2V3?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNNklSY00zUUY1ak1LcmVKeFk2ZkYxMUlXVjFkSFo5UXk0YXBSblZsZTd4OUcxb3ZlaGlYYkplTU9nSWQzSDVrNGt0RHY4SEItUVdVeGJoOTU3UmprMnd5OGJHYnZ2cHhnUzFtemt5TGhraGMtVFBlRV9DZW9ySWd1MUthd2E5NDBiRGVkVmhuT18zbXFHMEE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNQnd0R1RNVmVLLUhtaE9EZ1dTaXp5Z3VVYzRIWUdqMHVqVGcxVHJGczlRcEZDdmlDWmhpUno2TTljM1M0bi1NMVJkdktpcUNxdWxhcGNGNHk0djJ1a2ZrWS1uYVAtZWZFTnlpVnNacWtvNXg5U2gwRWo1VGVDQmxxTUNSVDAxNGhfM3E3LWFEWFI0NlR4TzZfSS1R?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNVnZsNlVTMXJSWFBHQ3p3SkxuX1RvSTN5d2lvVHNESUVCbGs2UW91RkxGZUVSb3JEeEJieS1CTTVsSTRyR3NlSVJGMDAwT0JYbUstYVpEUzRRQUJVdzFBWXZ0WlZaYTIwNlBpZkFWU0FQT2lHWWNxVTlkNkQyVmFmVmVlc0t4dmZyeWIwMUJDVzRPMnVl?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOeW1SdUkyQ1pjR2Vod2VXck5xT1RIM1pvRkpPSThoYy1sNnV4djk5STBvb2tqMHh4ZnJaNG5BSWJ0N1pGWkQyUjc1cjZpTUxWeWdGY2paM0JHWkRRWFVIemtGVjZnZEJVSFhTNFVYcGI2blMwY1JGX1pVZlk2TFV1cjZZUkhYaFU2cTNQc2c5VGJsdDB4Tk5rS2VoYU80U00?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQZEpOU2NWZjY5NW42MkNreUFIV1JHSEc0dTVYMzYxUTF5eVU0cG9zanFRSnM0SG1RTjQ0N3FRYTdZeWowYmVKV3ZSVS1iTzZ4SzJfVUYwckIyUVctM0phVmZwaHZmS1JxNzRRTWlSSGxLeklCSW8yeXNiQVNuSGRCUGtTV05jYUhRenBRYlVRN2tJRDRycWxVbGx6VDE?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxNYlYwLU9mdlBpOF9lZ2MyS0NrRHlpVFM5SnVJXzBUSEZlUTVXYndtZzB5TUphUU8wemhKUzkyMl9IVkFvbWRaM1FZbEI2LWF2a0QxTllINERaNWw1TW15R0V1MElzLVRVem83YlowejdHOU1weGtDSFhuQ2VuWi1yVmNmVUNhRGp6YUxyQ1l3SEhldUhYbHRCVWJSelV0M3hYeXJrbXVFVERNV3I5Sm9YUkY1SVdqNzhRSm9uSGdZZTZ6V3poMmluRkNEVUdPd1ZRTHkw?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxNNzlvSDl2SjhZeW0zNU80djdHQzZZNElDeGRDbkRnakMzd3VhX1NmS2ZTbHZ5NnhNTEdvSTZINnAwT3gwMnM1M1J1ekF6RWNNd3hoY1VkNUJlUTJydHhla196UmR2aVM1ZV8wRkVqRXIyM09OVUFpVDF4bWd2NFJ3T1ZBLWpqRDk4WFBvZFRWdW9UWVpZMzA5dWJrOXJ1MlpmZHFZLTZ6UXZGLXZxOVVMOXVGQXpRWEpKQ1lZSlF6V0JpTG40RVVJSlpEUDkwN0F3?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPRWYtVlduUEZPRkpyT0JhODQ4MWdlOU4wMGMtTnBWMnN6ZXpfMG9UbVZxWnQtRS1zTy1NblpMSW1FRXRvejVzTXhmWkVNcFlOQzRnOVNEZGNYTmhKQjdaT2ZIaWo5UnE2VXhaR3A5MExIQl9VX2RtY19EczNFRlhWVWVvNVotV3NYazd3M3kwN2swRVIxU2JsckRyMDk?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPYUxMUnFZWDU2d2lETFFpQldpZkozSjUwak5YbUhjdmE4TlJWLVlMa2owMXhzRnE3dE5icHdpd0NMYkd2SkNJMEJNeUdTaDhfUHVVdTc0MkhWUnI3WmFJdjJFWTdORmp2YmpzdTktbWdVd0otaWhpT0l5OHpyU0RqdDRXWFhtY3FiYjl5eVQ2bHR0dUxhYWVySjdCa0xOVjVKMV82NHEtSjUtVG9NYlN0MmRqRQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNaDJ0X3pCcnBlY0pkVWo1TkhpWFR6bnk2QnhyM1hPa1BFeEJTQ2YwaDVyZDZqd1o1YnhYTktuN09uVEhENHptcHNYRFRUQ0JCVWhkQzVUdGVvcHNXY0M3YW5FcEdFQWM0eDlTVTRFczFDVXZUM0dYbU4wN3JFalJrLVNnMVpaR3VCZjZQTEhVRjBuUi1KdGVuemhRSQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOaWdCbno5R0xfT3Frc0NtS3VCcnNLaExBZ2hOckZtZW5QVWlSNXJFNVpWaWFwdXdHaWhMNWVHR2lIMk5Oa2IxYWJBWmlraE5QbEdKQmk5Z2hTTmU2N0U3c3pVeXdmOUZjS1liNnRNU2JxcGEtOC14clJPOEZ5VkZUTEtJOGlrdlRreHhr?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNcVRFSmU5YWh0djFETXcySFQ2MmZJaTl0RDJvdTBMZGFEU1VybGFyNVNpR3BSOFA0UnlZcEtOdlBNZ1A2b0NOTHR3TEJyV1puNm45Z0hIOXJpSFJmODFfRWlrSXlCSHRuek1MZllmeXEwUW45aVItMGJTRzVuTEVSRWdRdEpKTDBwMmh1SVcxc1V1VWM?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPMmY5RG9QZlNLYUE3OUtiQjl5Y1Q4bjZIRVdwMzVOYUlleFRNWDl6b3BvejRvUzd6X2poa1hfQU5oUGp1dHZ0bWJmVHhSaTA4VWdSX202VjZTcGVDQ05MRWd3alFyWUdrZF92dk1qT3paMlQxaDZEbkFTYTFJX25ndGVGaURKQ2xIdmlKSDBoMDRMSUk?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOdk1ORFEwVERUdl9FMjFPY1NLZHBCZHV6YmRjVE1KUDlHc2dxV1VCMXVsLVhWQ1pWLXpqc0VIWTdOYkVPdkRGRUdsdWwwRDdGa1hCcmhwOHhCb1BKMGhPSnM5WUgzOTlhSTZLUHV2RXdyaWI5T01YVERySDRGZnNhN0k5MlFpR1l1MVYyYmk3WWg0OGNtMU1xYThzc1c2cXBmcm1pMG1Ic1k?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
