# CSCO Intelligence Report

- ticker: **CSCO**
- Report as_of: **2026-12-24**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/CSCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CSCO/key-statistics/
- AI analysis snapshot as_of: **2026-12-24**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-25T04:37:51.631882+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 3, 'ai': 15, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261224T044910Z-2ea5d964/CSCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 13 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 21.74%; oldest publication 2026-12-18

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 133.2300 |
| Return 1D (%) | 1.6325 |
| Return 1W (%) | 6.3967 |
| Return 1M (%) | 41.7491 |
| Return YTD (%) | 76.1606 |
| Return 1Y (%) | 73.9253 |
| Annualized volatility (%) | 39.9188 |
| Beta vs SPY | 1.3054 |
| Max drawdown (%) | -29.7448 |
| Sharpe (rf=0) | 1.5926 |
| Downside deviation (rf=0, %) | 26.6312 |
| Sortino (rf=0) | 2.3873 |
| Historical VaR 95% (1D, %) | 3.4693 |
| Historical ES 95% (1D, %) | 5.6537 |
| Correlation vs SPY | 0.5184 |
| Tracking error vs SPY (%) | 34.4772 |
| P/E (trailing) | 35.43 |
| P/B | 10.16 |
| EV/EBITDA | 26.13 |
| Revenue growth (%) | 24.40 |
| Forward P/E (estimate) | 22.02 |
| Gross margin (%) | 64.07 |
| Operating margin (%) | 27.17 |
| Return on equity (%) | 30.38 |
| Free cash flow yield (%) | 1.98 |
| MA50 | 107.6628 |
| Close vs MA50 (%) | 23.7475 |
| MA200 | 106.1855 |
| Close vs MA200 (%) | 25.4691 |
| RSI (14, Wilder) | 76.4775 |
| MACD (12,26) | 7.7618 |
| MACD signal (9) | 6.0717 |
| MACD histogram | 1.6901 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CSCO': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 133.2300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.6325 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.3967 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 41.7491 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 76.1606 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 73.9253 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 39.9188 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.6312 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.3873 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.4693 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.6537 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5184 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.4772 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3054 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -29.7448 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.5926 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.0239 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 64.0740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 27.1720 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 30.3800 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.9820 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 35.4335 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 76.4775 -> Overbought momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.6901 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 23.7475 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 25.4691 -> Clearly above the moving-average trend level.

## TAILWINDS

### Cisco Stock Price Forecast — CSCO ($133.22) $142 Upside Target on $9B AI Revenue Goal and Record High
- Summary: Cisco Stock Price Forecast — CSCO ($133.22) $142 Upside Target on $9B AI Revenue Goal and Record High
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxQYjYyYmtoVTJEYlBpMHNYbVdhM1NFM2d0VVYzME81RTNhczBVN2VOSVZSazBZY0NVckc3OFRrUXg3aU8wc3hSQ0dDRGF0SlFJcmFSU1FEWEFfSkI5czNmalI4bF9ENnptcFdpUmxBTTczR0YzQkJ5XzlodVhFRFdDOUNXU0FfWHNJaFBvaXlkVlZHQ1dsVU5ESVExQ1N0cHNGaTZlTi1tRXBJeURpV290SkY5d0lRcVJlWnpiSmxYWVk1Q3B6UVlUZzNFVTNWTXRNdlRlWg?oc=5>

### Strength Seen in Cisco (CSCO): Can Its 4.2% Jump Turn into More Strength?
- Summary: Recent share price rise suggests investor confidence, potentially indicating stronger future performance.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNNklSY00zUUY1ak1LcmVKeFk2ZkYxMUlXVjFkSFo5UXk0YXBSblZsZTd4OUcxb3ZlaGlYYkplTU9nSWQzSDVrNGt0RHY4SEItUVdVeGJoOTU3UmprMnd5OGJHYnZ2cHhnUzFtemt5TGhraGMtVFBlRV9DZW9ySWd1MUthd2E5NDBiRGVkVmhuT18zbXFHMEE?oc=5>

### Jim Cramer Sees More Upside In CSCO, ANET Stocks After More Than 70% Rally This Year — Why This Strategist Is Buying Cisco For 2027
- Summary: Cramer predicts long‑term upside for Cisco, recommending purchase for 2027.
- Date: 2026-12-22 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxPMXE4WkFxNlNBV1VuZmU3QVRKYXB1SS1zS1I3bTFkT1dpb2FCOWU1MnJocDNBeFpWdXg5YTR0SnpFNmRBbERsT0xHWUdrMkN1WVFzN3pnckNPcFl5N0sxRHZ2R1N3X0ZlWThTdUE0T3hjMW9YVmE2QzJCcUxsdnp6Z2RRdWpUTUZGNmZoYURaOVlMVUhCdlRkOHpQRTcwYUh3WW5GYnZsUVhMWVY1T2djWFNOT3lkQnAyOGo0RmNVQUt4Y0p2SzRXMEdFUndOREdVQTJodEdCc3N0XzRVSFdz?oc=5>

### Where Does Cisco Systems (CSCO) Value Sit As AI Demand Builds?
- Summary: AI demand growth may justify higher valuation, supporting bullish sentiment.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNQnd0R1RNVmVLLUhtaE9EZ1dTaXp5Z3VVYzRIWUdqMHVqVGcxVHJGczlRcEZDdmlDWmhpUno2TTljM1M0bi1NMVJkdktpcUNxdWxhcGNGNHk0djJ1a2ZrWS1uYVAtZWZFTnlpVnNacWtvNXg5U2gwRWo1VGVDQmxxTUNSVDAxNGhfM3E3LWFEWFI0NlR4TzZfSS1R?oc=5>

### Jim Cramer’s Cheaper Way to Play the Cybersecurity Boom: Cisco and Arista Stock
- Summary: Analyst Jim Cramer highlights Cisco’s growth potential in cybersecurity, suggesting a positive outlook for investors.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNVDN6V2lCdkwxSXR0WlF0ZjJxMlBkQktyMy1CdmstRW9nRVZNcW1ua0tieDNDd0lXaUU4Y1dSaWJlZHg0OEZVQnFmcjV5aTRpcElEX1JnTjRuTnExczlfWlhSTTdSaERsczN1NlZWelpvcmZiSWN5Rm15NGlaSUFZcVVLbjNoUHBOQ0lKVzExZUlYdkdEVGZaV1NJVnJROEZrUFZhRlNsZTBZNnU5cm1fUkdZZVdxU05zYXdOc1J3?oc=5>

### Cisco Systems, Inc. (CSCO) is Attracting Investor Attention: Here is What You Should Know
- Summary: Investors are increasingly interested in Cisco, signaling potential upside.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOeW1SdUkyQ1pjR2Vod2VXck5xT1RIM1pvRkpPSThoYy1sNnV4djk5STBvb2tqMHh4ZnJaNG5BSWJ0N1pGWkQyUjc1cjZpTUxWeWdGY2paM0JHWkRRWFVIemtGVjZnZEJVSFhTNFVYcGI2blMwY1JGX1pVZlk2TFV1cjZZUkhYaFU2cTNQc2c5VGJsdDB4Tk5rS2VoYU80U00?oc=5>

### The AI Boom Could Put Cisco Back in the Spotlight
- Summary: Highlights potential growth from AI adoption, suggesting increased demand for Cisco’s networking solutions.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQd0JGUlhLeGZzc1FzSE1FU0h0MnpwS0xmbnpfN1B4X0duUXpvR0FOYzdyQXhub3hJenUxeFlfbEZpb1NwVlZEc0thbF9Vd2pIMEQ1T25zZUJCemZMaURWUk10RWhDYlh0UVFtSXNLWUVBeWdmYTgtVllJWVJEbXpnS1Z1SWthX3BvbDNWY1VkQnB5UTJweVlNdg?oc=5>

### Bull of the Day: Cisco Systems (CSCO)
- Summary: Daily bullish commentary highlights favorable market view for Cisco shares.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNVnZsNlVTMXJSWFBHQ3p3SkxuX1RvSTN5d2lvVHNESUVCbGs2UW91RkxGZUVSb3JEeEJieS1CTTVsSTRyR3NlSVJGMDAwT0JYbUstYVpEUzRRQUJVdzFBWXZ0WlZaYTIwNlBpZkFWU0FQT2lHWWNxVTlkNkQyVmFmVmVlc0t4dmZyeWIwMUJDVzRPMnVl?oc=5>

### CSCO Stock Heads For Best Year Since 2003 — Cisco Product Chief Warns AI Agents Could Push Cybersecurity Into A ‘Larger Market Than Coding’
- Summary: Cisco’s product chief highlights AI-driven cybersecurity growth, boosting stock outlook for best year since 2003.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxONnRIM3pOeC10aE9QTXBIR25MU3ljVmttRVA0dTFRSVQwS212WEd6M19mc1FpeXZ1M1c1Z041SEZuNjlZcFpvRFpNMU54TTZaanAzNEw0bF9sckxxVUhidE9yWUJWTTB2NTlPZ3BZRHAwUC0zbFhLWDVJSXRGM3VHeDRtaGljUmZOS2hybjAwUDRHcDctMk5Tbjl4WE9ac2M5b2h5MTZGMWZMd09RX2dqZ2p3Z0wxSTNLOXhBdW5qQ2xsbm9sRTdDTnljVDJ4Z0NVUmY5Q2V3?oc=5>

### Cisco Systems, Inc. (CSCO) Stock forecasts
- Summary: Analysts provide new stock price forecasts for Cisco.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNcVRFSmU5YWh0djFETXcySFQ2MmZJaTl0RDJvdTBMZGFEU1VybGFyNVNpR3BSOFA0UnlZcEtOdlBNZ1A2b0NOTHR3TEJyV1puNm45Z0hIOXJpSFJmODFfRWlrSXlCSHRuek1MZllmeXEwUW45aVItMGJTRzVuTEVSRWdRdEpKTDBwMmh1SVcxc1V1VWM?oc=5>

### Cisco Stock Touched New 52-Week High Amid AI Hardware Rotations and Breaches
- Summary: Cisco shares reached a new 52‑week high, driven by AI hardware and breach news.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxNYlYwLU9mdlBpOF9lZ2MyS0NrRHlpVFM5SnVJXzBUSEZlUTVXYndtZzB5TUphUU8wemhKUzkyMl9IVkFvbWRaM1FZbEI2LWF2a0QxTllINERaNWw1TW15R0V1MElzLVRVem83YlowejdHOU1weGtDSFhuQ2VuWi1yVmNmVUNhRGp6YUxyQ1l3SEhldUhYbHRCVWJSelV0M3hYeXJrbXVFVERNV3I5Sm9YUkY1SVdqNzhRSm9uSGdZZTZ6V3poMmluRkNEVUdPd1ZRTHkw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Cisco Stock Has Surged 73% in 2026 but Its Dividend Grew Just 2.4%
- Summary: Cisco Stock Has Surged 73% in 2026 but Its Dividend Grew Just 2.4%
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOb3ZHMVBDdzhwYlBWX0hldk0xT2Yyd0hjZFBtWG11WEVwOW5CQmJKaWRvMFpEbzYyTnBqQms3ZkdJM242TXFBd0ZCQlZuU3lGV1pOWVlpbld5SFN2cklMSkZtRnJsTzZoT1dMeDc3Y2xvbDkxOWxPQTNRdjA5QnFST3h2YjJwX3VwekRKMWlwYTE2M2Nib1lMejdrcmlfZHFya3pReUVfekRwZ3Nm?oc=5>

### Cisco Stock Is Up 70% in 2026 and Just Passed Its Average Price Target
- Summary: Cisco Stock Is Up 70% in 2026 and Just Passed Its Average Price Target
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxPYUxMUnFZWDU2d2lETFFpQldpZkozSjUwak5YbUhjdmE4TlJWLVlMa2owMXhzRnE3dE5icHdpd0NMYkd2SkNJMEJNeUdTaDhfUHVVdTc0MkhWUnI3WmFJdjJFWTdORmp2YmpzdTktbWdVd0otaWhpT0l5OHpyU0RqdDRXWFhtY3FiYjl5eVQ2bHR0dUxhYWVySjdCa0xOVjVKMV82NHEtSjUtVG9NYlN0MmRqRQ?oc=5>

### Cisco Systems (CSCO) Files Shelf Registration, Is The Stock Still Cheap?
- Summary: Cisco files a shelf registration, indicating potential future offerings and signaling confidence in its capital structure.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNaDJ0X3pCcnBlY0pkVWo1TkhpWFR6bnk2QnhyM1hPa1BFeEJTQ2YwaDVyZDZqd1o1YnhYTktuN09uVEhENHptcHNYRFRUQ0JCVWhkQzVUdGVvcHNXY0M3YW5FcEdFQWM0eDlTVTRFczFDVXZUM0dYbU4wN3JFalJrLVNnMVpaR3VCZjZQTEhVRjBuUi1KdGVuemhRSQ?oc=5>

### What Is Drawing Fresh Attention To Cisco Systems (CSCO)?
- Summary: Article discusses factors attracting new attention to Cisco, without specific event details.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPQXBSNGt5ZE84NVVNVDZmS2hJWmNMOFhkdkZfNmJsSmtwN0JaeWFMTHdBdUxpX0phaHkxZ1JNa2FpQnpyUS1KcjhjSGVvMGxvNnZBSDBNeUc4LWRMaHRoZEpQbTlhMUJ1eTl4TVZtZ2xLVzBtZVpkcDJEY2JYREQzUWFwV082TWdfSEoyZlpFYlM0ME1ocmZTUi1zQU41UDFXeUtUUGRpdGdGQ2tDM2ozSk1LNEZpdy0tMGlLYU930gHDAUFVX3lxTE4tZUNESWtaTDY5dFZQdEdpMk1qMTV4c1MzUjZFWHhwbHh2bnEtcGIwcF96QTJKWHMxc0p3blBoN1lWWUoyUV84WjFFZEVOSXBKLUxlcmlscXNPbV9PSjhXN3pTWjdxVWxtT1BITU14Y0pjQWZtSFVsUHZZNkFLNVNJUjZsYUd2SXVWUlVyRGFCWUYzUUVEVDlvMG9DWlBMeHhWUmZ5OUlGeGpkYnFSQ0dzR3UwSFotUVdxZ21YendTS0pZOA?oc=5>

### CSCO Stock Price Prediction 2026-2027 | Cisco Systems Forecast
- Summary: Forecasts Cisco stock price for 2026-2027.
- Date: 2026-12-23 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNcTJVQVk5bTlQQ3JsMzY1OHF2YkJ1dnI5aFVtRDR0VWJLR2V3Z2Nlb09qNm00R19qbTNyekNyNkVqRmpwb1NROEtuQXVTU285eEY2WG5zd19fV1pqc2lZR0NNN1NCSC1Yd3U4TjR3c0dxb3dDM25qZEVHWktlMXFuR0dSRFVIRG9pRjRXc3NPend5QQ?oc=5>

### Cisco Systems (CSCO) Up 0.4%: GF Value $82.66 vs $131.09
- Summary: Cisco shares rose 0.4% on the day.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOWDJsTzRGeE1QN0ZBYWVoVDZicWNLVUZJY0U1ejBEWW9MYzZ5T21sajEtZnhMUFBZX1BFMkplY3lFdnVrVkhmTWp2bGZlUUYzNTNmUkNCNmtfeTJwZG5TVElIS1pzenc1dXVvcl9DNlJoSzFrNUVVb0V0Z2U4Vl9KbVgxel92RnU4Wl9ZQXREZw?oc=5>

## RISKS

### Is Cisco Stock Riskier Than Its Run Suggests?
- Summary: Analysis questions Cisco's risk profile versus historical performance.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOdk1ORFEwVERUdl9FMjFPY1NLZHBCZHV6YmRjVE1KUDlHc2dxV1VCMXVsLVhWQ1pWLXpqc0VIWTdOYkVPdkRGRUdsdWwwRDdGa1hCcmhwOHhCb1BKMGhPSnM5WUgzOTlhSTZLUHV2RXdyaWI5T01YVERySDRGZnNhN0k5MlFpR1l1MVYyYmk3WWg0OGNtMU1xYThzc1c2cXBmcm1pMG1Ic1k?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CSCO** | **35.43** | **10.16** | **26.13** | **24.40** | **525,252,362,240.00 USD** | **73.93** |
| ANET | 62.88 | 18.02 | 53.16 | 58.50 | 296,318,369,792.00 USD | 79.35 |
| FFIV | 34.89 | 6.38 | 26.34 | 13.30 | 25,626,933,248.00 USD | 71.58 |
| HPE | 16.59 | 2.43 | 9.47 | 50.30 | 66,887,331,840.00 USD | 111.60 |

Peers fetched as_of: 2026-12-24; CSCO reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-24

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

- https://news.google.com/rss/articles/CBMi1AFBVV95cUxQYjYyYmtoVTJEYlBpMHNYbVdhM1NFM2d0VVYzME81RTNhczBVN2VOSVZSazBZY0NVckc3OFRrUXg3aU8wc3hSQ0dDRGF0SlFJcmFSU1FEWEFfSkI5czNmalI4bF9ENnptcFdpUmxBTTczR0YzQkJ5XzlodVhFRFdDOUNXU0FfWHNJaFBvaXlkVlZHQ1dsVU5ESVExQ1N0cHNGaTZlTi1tRXBJeURpV290SkY5d0lRcVJlWnpiSmxYWVk1Q3B6UVlUZzNFVTNWTXRNdlRlWg?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNNklSY00zUUY1ak1LcmVKeFk2ZkYxMUlXVjFkSFo5UXk0YXBSblZsZTd4OUcxb3ZlaGlYYkplTU9nSWQzSDVrNGt0RHY4SEItUVdVeGJoOTU3UmprMnd5OGJHYnZ2cHhnUzFtemt5TGhraGMtVFBlRV9DZW9ySWd1MUthd2E5NDBiRGVkVmhuT18zbXFHMEE?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxPMXE4WkFxNlNBV1VuZmU3QVRKYXB1SS1zS1I3bTFkT1dpb2FCOWU1MnJocDNBeFpWdXg5YTR0SnpFNmRBbERsT0xHWUdrMkN1WVFzN3pnckNPcFl5N0sxRHZ2R1N3X0ZlWThTdUE0T3hjMW9YVmE2QzJCcUxsdnp6Z2RRdWpUTUZGNmZoYURaOVlMVUhCdlRkOHpQRTcwYUh3WW5GYnZsUVhMWVY1T2djWFNOT3lkQnAyOGo0RmNVQUt4Y0p2SzRXMEdFUndOREdVQTJodEdCc3N0XzRVSFdz?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNQnd0R1RNVmVLLUhtaE9EZ1dTaXp5Z3VVYzRIWUdqMHVqVGcxVHJGczlRcEZDdmlDWmhpUno2TTljM1M0bi1NMVJkdktpcUNxdWxhcGNGNHk0djJ1a2ZrWS1uYVAtZWZFTnlpVnNacWtvNXg5U2gwRWo1VGVDQmxxTUNSVDAxNGhfM3E3LWFEWFI0NlR4TzZfSS1R?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNVDN6V2lCdkwxSXR0WlF0ZjJxMlBkQktyMy1CdmstRW9nRVZNcW1ua0tieDNDd0lXaUU4Y1dSaWJlZHg0OEZVQnFmcjV5aTRpcElEX1JnTjRuTnExczlfWlhSTTdSaERsczN1NlZWelpvcmZiSWN5Rm15NGlaSUFZcVVLbjNoUHBOQ0lKVzExZUlYdkdEVGZaV1NJVnJROEZrUFZhRlNsZTBZNnU5cm1fUkdZZVdxU05zYXdOc1J3?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOeW1SdUkyQ1pjR2Vod2VXck5xT1RIM1pvRkpPSThoYy1sNnV4djk5STBvb2tqMHh4ZnJaNG5BSWJ0N1pGWkQyUjc1cjZpTUxWeWdGY2paM0JHWkRRWFVIemtGVjZnZEJVSFhTNFVYcGI2blMwY1JGX1pVZlk2TFV1cjZZUkhYaFU2cTNQc2c5VGJsdDB4Tk5rS2VoYU80U00?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQd0JGUlhLeGZzc1FzSE1FU0h0MnpwS0xmbnpfN1B4X0duUXpvR0FOYzdyQXhub3hJenUxeFlfbEZpb1NwVlZEc0thbF9Vd2pIMEQ1T25zZUJCemZMaURWUk10RWhDYlh0UVFtSXNLWUVBeWdmYTgtVllJWVJEbXpnS1Z1SWthX3BvbDNWY1VkQnB5UTJweVlNdg?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNVnZsNlVTMXJSWFBHQ3p3SkxuX1RvSTN5d2lvVHNESUVCbGs2UW91RkxGZUVSb3JEeEJieS1CTTVsSTRyR3NlSVJGMDAwT0JYbUstYVpEUzRRQUJVdzFBWXZ0WlZaYTIwNlBpZkFWU0FQT2lHWWNxVTlkNkQyVmFmVmVlc0t4dmZyeWIwMUJDVzRPMnVl?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxONnRIM3pOeC10aE9QTXBIR25MU3ljVmttRVA0dTFRSVQwS212WEd6M19mc1FpeXZ1M1c1Z041SEZuNjlZcFpvRFpNMU54TTZaanAzNEw0bF9sckxxVUhidE9yWUJWTTB2NTlPZ3BZRHAwUC0zbFhLWDVJSXRGM3VHeDRtaGljUmZOS2hybjAwUDRHcDctMk5Tbjl4WE9ac2M5b2h5MTZGMWZMd09RX2dqZ2p3Z0wxSTNLOXhBdW5qQ2xsbm9sRTdDTnljVDJ4Z0NVUmY5Q2V3?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNcVRFSmU5YWh0djFETXcySFQ2MmZJaTl0RDJvdTBMZGFEU1VybGFyNVNpR3BSOFA0UnlZcEtOdlBNZ1A2b0NOTHR3TEJyV1puNm45Z0hIOXJpSFJmODFfRWlrSXlCSHRuek1MZllmeXEwUW45aVItMGJTRzVuTEVSRWdRdEpKTDBwMmh1SVcxc1V1VWM?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQOFdDYy02T1BGbGlmeEs0QnZLdk5VdWVma3RjZVA3Z2p4SWl0bnc2Tjd1VmZ6TmdkZDhKb1RpYl9PVzk1aERPZkNOU1F2UlB0OUFDTElacTl5eTRxN0ZwQm53ZlZ4SG85cWlkZXgxcFBRdnpWS3E0eThHd3Y4VHp2MDhPRHF6bUdRS2l6bXYyT1ZESDg?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxNYlYwLU9mdlBpOF9lZ2MyS0NrRHlpVFM5SnVJXzBUSEZlUTVXYndtZzB5TUphUU8wemhKUzkyMl9IVkFvbWRaM1FZbEI2LWF2a0QxTllINERaNWw1TW15R0V1MElzLVRVem83YlowejdHOU1weGtDSFhuQ2VuWi1yVmNmVUNhRGp6YUxyQ1l3SEhldUhYbHRCVWJSelV0M3hYeXJrbXVFVERNV3I5Sm9YUkY1SVdqNzhRSm9uSGdZZTZ6V3poMmluRkNEVUdPd1ZRTHkw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOb3ZHMVBDdzhwYlBWX0hldk0xT2Yyd0hjZFBtWG11WEVwOW5CQmJKaWRvMFpEbzYyTnBqQms3ZkdJM242TXFBd0ZCQlZuU3lGV1pOWVlpbld5SFN2cklMSkZtRnJsTzZoT1dMeDc3Y2xvbDkxOWxPQTNRdjA5QnFST3h2YjJwX3VwekRKMWlwYTE2M2Nib1lMejdrcmlfZHFya3pReUVfekRwZ3Nm?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxQSzNmZkxiNnpBU256R0U2YW5jNlN2My10SVBxN2ZJRDFVdXd3bVUwTDN6T19yMWZDSXRfcE1IZml0SGZ5NTFreS1Jd0lDNktjcTZ0SGtuMTdPSlNOQURrWEdCN0NZT3gzVU41TDBCMkhnX0tkUExZanR4alR0cVF2VkdPVk9KT0N0LW1iSHU4di1TcmRTMFRKaTVSNWo2ellVVmNXZEpPTjRTOUhaeEFVb0k2UmNDVDZxMmdtR185a1JrWTRhZ2xoY21KT1pvTmlLTmtuUFNGdHZNRU5LeWJyRlNn?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPYUxMUnFZWDU2d2lETFFpQldpZkozSjUwak5YbUhjdmE4TlJWLVlMa2owMXhzRnE3dE5icHdpd0NMYkd2SkNJMEJNeUdTaDhfUHVVdTc0MkhWUnI3WmFJdjJFWTdORmp2YmpzdTktbWdVd0otaWhpT0l5OHpyU0RqdDRXWFhtY3FiYjl5eVQ2bHR0dUxhYWVySjdCa0xOVjVKMV82NHEtSjUtVG9NYlN0MmRqRQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNaDJ0X3pCcnBlY0pkVWo1TkhpWFR6bnk2QnhyM1hPa1BFeEJTQ2YwaDVyZDZqd1o1YnhYTktuN09uVEhENHptcHNYRFRUQ0JCVWhkQzVUdGVvcHNXY0M3YW5FcEdFQWM0eDlTVTRFczFDVXZUM0dYbU4wN3JFalJrLVNnMVpaR3VCZjZQTEhVRjBuUi1KdGVuemhRSQ?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPQXBSNGt5ZE84NVVNVDZmS2hJWmNMOFhkdkZfNmJsSmtwN0JaeWFMTHdBdUxpX0phaHkxZ1JNa2FpQnpyUS1KcjhjSGVvMGxvNnZBSDBNeUc4LWRMaHRoZEpQbTlhMUJ1eTl4TVZtZ2xLVzBtZVpkcDJEY2JYREQzUWFwV082TWdfSEoyZlpFYlM0ME1ocmZTUi1zQU41UDFXeUtUUGRpdGdGQ2tDM2ozSk1LNEZpdy0tMGlLYU930gHDAUFVX3lxTE4tZUNESWtaTDY5dFZQdEdpMk1qMTV4c1MzUjZFWHhwbHh2bnEtcGIwcF96QTJKWHMxc0p3blBoN1lWWUoyUV84WjFFZEVOSXBKLUxlcmlscXNPbV9PSjhXN3pTWjdxVWxtT1BITU14Y0pjQWZtSFVsUHZZNkFLNVNJUjZsYUd2SXVWUlVyRGFCWUYzUUVEVDlvMG9DWlBMeHhWUmZ5OUlGeGpkYnFSQ0dzR3UwSFotUVdxZ21YendTS0pZOA?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNcTJVQVk5bTlQQ3JsMzY1OHF2YkJ1dnI5aFVtRDR0VWJLR2V3Z2Nlb09qNm00R19qbTNyekNyNkVqRmpwb1NROEtuQXVTU285eEY2WG5zd19fV1pqc2lZR0NNN1NCSC1Yd3U4TjR3c0dxb3dDM25qZEVHWktlMXFuR0dSRFVIRG9pRjRXc3NPend5QQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOWDJsTzRGeE1QN0ZBYWVoVDZicWNLVUZJY0U1ejBEWW9MYzZ5T21sajEtZnhMUFBZX1BFMkplY3lFdnVrVkhmTWp2bGZlUUYzNTNmUkNCNmtfeTJwZG5TVElIS1pzenc1dXVvcl9DNlJoSzFrNUVVb0V0Z2U4Vl9KbVgxel92RnU4Wl9ZQXREZw?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOdk1ORFEwVERUdl9FMjFPY1NLZHBCZHV6YmRjVE1KUDlHc2dxV1VCMXVsLVhWQ1pWLXpqc0VIWTdOYkVPdkRGRUdsdWwwRDdGa1hCcmhwOHhCb1BKMGhPSnM5WUgzOTlhSTZLUHV2RXdyaWI5T01YVERySDRGZnNhN0k5MlFpR1l1MVYyYmk3WWg0OGNtMU1xYThzc1c2cXBmcm1pMG1Ic1k?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
