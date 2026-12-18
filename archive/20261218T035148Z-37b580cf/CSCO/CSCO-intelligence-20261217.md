# CSCO Intelligence Report

- ticker: **CSCO**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/CSCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CSCO/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:00:58.269377+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 2, 'ai': 16, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/CSCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **3**; {'low_uncalibrated_model_confidence': 2, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 13 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 26.09%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 125.2200 |
| Return 1D (%) | 4.2197 |
| Return 1W (%) | 7.8739 |
| Return 1M (%) | 31.6581 |
| Return YTD (%) | 65.5696 |
| Return 1Y (%) | 67.8135 |
| Annualized volatility (%) | 39.6996 |
| Beta vs SPY | 1.2893 |
| Max drawdown (%) | -29.7448 |
| Sharpe (rf=0) | 1.5086 |
| Downside deviation (rf=0, %) | 26.6259 |
| Sortino (rf=0) | 2.2494 |
| Historical VaR 95% (1D, %) | 3.4693 |
| Historical ES 95% (1D, %) | 5.6537 |
| Correlation vs SPY | 0.5130 |
| Tracking error vs SPY (%) | 34.3821 |
| P/E (trailing) | 33.30 |
| P/B | 9.55 |
| EV/EBITDA | 24.60 |
| Revenue growth (%) | 24.40 |
| Forward P/E (estimate) | 20.70 |
| Gross margin (%) | 64.07 |
| Operating margin (%) | 27.17 |
| Return on equity (%) | 30.38 |
| Free cash flow yield (%) | 2.11 |
| MA50 | 106.0612 |
| Close vs MA50 (%) | 18.0639 |
| MA200 | 104.8265 |
| Close vs MA200 (%) | 19.4545 |
| RSI (14, Wilder) | 72.1270 |
| MACD (12,26) | 5.4918 |
| MACD signal (9) | 3.5299 |
| MACD histogram | 1.9619 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CSCO': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 125.2200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 4.2197 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 7.8739 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 31.6581 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 65.5696 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 67.8135 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 39.6996 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.6259 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.2494 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.4693 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.6537 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5130 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.3821 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2893 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -29.7448 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.5086 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.6997 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 64.0740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 27.1720 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 30.3800 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.1087 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 33.3032 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 72.1270 -> Overbought momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.9619 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 18.0639 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 19.4545 -> Clearly above the moving-average trend level.

## TAILWINDS

### Cisco Systems Stock Rides A 5-Day Winning Streak To A 19% Gain
- Summary: Cisco Systems Stock Rides A 5-Day Winning Streak To A 19% Gain
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNeGZ4ZXVMbUJpeTBPMnVCMTRGV2M5UzctMmVUU1BwRmw4dldvbUdTaVhmTlMwRUxndFlNT0NYaHBEZTlfb1QxLVIxTlQwbWZQRFhVM0VJU3NmX2RLTGdaLWRxWGYzWkJTZEdPLUhhTEpHREo0RjQzc2dGckR0Y2tGRG1PYnFHWGl0cWVBQ2taallBaDlFd2R6LXkwcnJ0eWlyeWhTYzZiRnU5bzhKRmxIUDZsZ0JWOEFkNkw3akVmcw?oc=5>

### Does Cisco Stock’s Big Run Change What You Own?
- Summary: Analysis of Cisco’s recent stock performance and its impact on investors’ holdings.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNajZVWFh4ek9yWWZNYk9uQkdzS1QtbjdJM29ha1BvYW0tSEl4RVZCSkhZcVZfV2xfRE1WcmpMc1ZaTjNoMnZiMWd4bUpYZVd0NnpRVzZkTzZYQjVQcERCbXFPLWNhTkZ6WFhxaENTQTVQRTRqSnlIRFNYRWFvaUhlWnQ1dVJsampua2tmZjJjV1A5N2hzSW1HaDZCSURnVlFqdjZyUkJxN1NIOTQ?oc=5>

### Cisco Systems likely to keep benefiting from campus refresh, Morgan Stanley says (CSCO)
- Summary: Morgan Stanley predicts Cisco will continue to benefit from campus refresh initiatives, indicating sustained positive performance.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNUUhHM1RqS0VZRmJuRTNaLWl6blNlMU5oYkhNZmZTQ215NTE3aUdrMks0Nnk0VXVlbUpxLVF3QXVIZEkzaEptRGhTVDI3X1IxRGhHSDY0RlluZkJfSElTZ1pxUUFvYmVpOWlmaE5hTk5Pc0dsd0pyOHdVZ0JPMHpoNGd1WGQ0SXMzbzk0TmVCSzRiZjRGaFl6VzgtRVNfVUxLMGE2a2FtUE1odzU1MjVNc3hNcWhIeElz?oc=5>

### Why Cisco Systems (CSCO) Stock Is Up Today
- Summary: Shares rise due to positive market sentiment and recent corporate developments.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPVE5VbVJIODNWLVJDRDVSZTR1R25wSUtnQUFBN0g2SENhNGtoc0dMVkliU2pmOWYxQWlpYlJXd0d0YWFWMzEwWEZIUWlyNlVTdVhKSWEwTmFaWHpkcEIwLVhOUjRDeF9qaVFSN1FmSXhDQkdoYS1PYmZVRjVzZzlCUWtnUHo3Zw?oc=5>

### Cisco Director Johnson Is Granted Two Stock Awards
- Summary: Cisco director receives two stock awards, indicating management confidence and alignment with shareholder interests.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQRHIyeFBrM2pENkdvR0RsOGM0UDBiX0xaWXlFUVFHR3RKSmZZQkJNQ3RRUHpMOEZfRFNTR284MS1yTWIyOHRRd3hCdHRhTEJOZU9QRWIzc2tVTF9ZTWltNXlMUUk0bVFYc2ZkcElSRGY0TTNUNDlZczlHNDd6OG1EUmpHaWJaLVNncVZMdEk3SGFTQmpaMU5sODJKRVVGQ2dLR0hoMklKQnRfQ2hwcmtUUg?oc=5>

### Cisco Director Capellas Is Awarded 2,279 Shares
- Summary: Cisco director awarded 2,279 shares, reflecting executive compensation and incentive alignment.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxPZTdGZllqbnNMVWwxQm1QaS01aTVIV0FyTkJyTllSRHFFa2JYcm1Eejk3NVg0azRMQlpLekE2aFItbEpVSmpMZVpLZ3o3RW1hNUd0S2xlbVQ3OGFINDU2QTFmZ3Y3SS1zT3pRVnBhMjVoUE5Tcm5TQzBGdmRhNUtpdkxKdHJDMHBTWGdEcmJkVVJqX3Q4Sm5EM1JYeVY5VS04eHhTNjlQMVZtTFdwOWlKdQ?oc=5>

### Cisco Director Weil Receives Deferred Stock Awards
- Summary: Cisco director receives deferred stock awards, a form of long-term incentive compensation.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxOZUtXcnNKV0FRMWx3SDhiZGZYMzZEc21xNk1lMTF4M1FZbE5UTlkzNXhjak1icUNuWUdVS3ZlbzA1UDJVclR4R2RzNDhJM1B4WEVra0JvWEdNZkJ0dk9PNGhVTFJocXFOaElpS1QzVDd3dzZFWm50WFRSLWdDNmJaeW56Njc1OWtWSVZfRHVUdmtkbVRsdm5MQ3JaemlXTTV0ZXRzQlptZ0JidnVWV1kwTw?oc=5>

### Cisco Director Rishi Gets Deferred Stock Awards
- Summary: Cisco director awarded deferred stock, aligning future performance with company goals.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxPakx0ZVpxNlIxbGRBRHRGX0VGSld4UEdlazZreEpXdzBLOG44Vm0tZVh0UExZUmNZWndsalFDQ3ljZkZYa1I3Rml5OGhWWW9XYWRwVUNVbnpZb25jVi13NFlRcWU2aTVIRTZjeGkzY2JrYUlHZjVtWGJJN2lvY0UyeHJBTDdFQnVHT0pjWmpZY1BpNkhEVk1BWUk4M2E0dXk3SkdpSjF3T2dZOXU2ZU5GZg?oc=5>

### Cisco Systems Inc Stock (CSCO) Moved Up by 4.17% on Dec 17: What Signal Does It Send?
- Summary: Stock price rise may reflect positive market sentiment.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPWHQ2cW15dTRVZ0ptZm5PMDlGSEVRTlVWTmlfdWpvSVdZWEcyMlhkTXlydnlDUlcwMXZCS3kwMmdxQVdwemNBSmZtdnlnOFdBOHR0TUh5MG12TWJYSWVPTXF3bGpxSTc1YnhhTGJPckk3MlNUUmdRYWpCVHdQNlU2eUNjRlJPeWVsc3J3?oc=5>

### Cisco Stock Is Making a Comeback Few Expected
- Summary: Positive market sentiment as Cisco stock rebounds, indicating renewed investor confidence.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPWU1LLXFXaVU1RHBHV1RsZ1R3YkFBNlhacF94eW03NUJNQ3FNRW1sdmtWX05jXzNKcmIwdWhCSXp3UFIxRC1vN044ZEV2UUhwR3VhOTBTTEZja2dsckZDLWljQzhOWENMamZCaDQtWHp1NUhpYzZRdllqQ1NCdWd2M1Nua19yeHd5ZmZqcmIyLU9EN3M?oc=5>

### Cisco Beat Its Dot-com Bubble High in 2026. Here's Why the Stock Is Still a Buying Opportunity.
- Summary: Cisco surpasses 2026 highs, suggesting strong fundamentals and growth prospects.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPbWxBeXJWX18xejEwWEtDcml6UkZtb3p1ZHk4OHJnMzJnZUVLSTdfb2VpU245enFOaDYtYjhnd2hCUTVtdzNyMkZibDJ0OHB2WEpXdHpJQ0VHQWZBTExCV3BjcWFOM0tJM2JQYzg5bWF6QUpvVlhHRzFwc2hzTGJVVVJjbXV2Skc4ZGxxdWkxRGxabzN5NmNUYTFQUS1BVlpoV2JCdTZWQXJFUXF4VFZaUWxB?oc=5>

### Cisco Systems (CSCO) Expands Agentic AI Research, Is The Stock Still Undervalued?
- Summary: Expansion into agentic AI signals innovation, potentially boosting future earnings.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQd09wR2VPdWxGRlhSdmYxcVFEaEY3UmtxOWRZdmwtX3NNd0RnUlZ0dTdQVkFHWmR3RDRqcGRhTHhNTVZkQ25qbm91Q1ZtdW9QVjZLdmFMZ3Nvb1VTQW9oUFRSN0R2VHpWaFNOX3dVNmhFbjMzemktMFcyMC1NQUJkaXRBLXZmMGtnZ0tSZ0lqNDFlbDJPUmtRSFNyd1dsRzdfbUJuQjU0WFdRVllza001WWYtbVJzNEZyVTA3SWxRdFdwSjVIT0HSAcsBQVVfeXFMTk1scnlkZjhGbU12WVlpZ2IxZE05ZG04WVFhaENsX2tVdzdXSjBqaVRYSlJUel8yUTRoZzlibDFxNEdndEkyQWNGZXo3a0twd29rTjRCaEplYlNCT0l6cnZmX0dPVU9pS25JNHhPNTNjN0J2R3otWmlwNzdOWmotN0pqNkxfOTZlY3FoMlNoOWlSX2l3bWdHRjRtOVRPR1l4aUhVbHFlV0RmTVJESmZxQUNESG1BaW96dHROX1dmb0ZjbmJFN0hZZHJrQms?oc=5>

### Cisco (CSCO) Sees $99.8 Million in Net ETF Buying on Tuesday
- Summary: Significant ETF inflows reflect institutional confidence in Cisco’s valuation.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPSkhqZ2U0d3JCbGV1SUJyUk9zdl9NdHYtNjhzOHdIR0RMbWpNV2kwbThtcUsyYXpTenE0akttTS1FRGs0YmY1clB6eHFZWllzNkNjTC1xOF95MTZ2VWh5YV9LOEVYRGhjN0pVX21GWWlkcXlxZGxhZ0pRcXdDVG5XNkhyMHhfREVzMG82c0VkUTBaUWVGaWI5Y2xpaw?oc=5>

### Cisco Systems (NASDAQ:CSCO) Stock Jumps 4.2% - Should You Buy?
- Summary: Stock surge indicates positive market reception and potential upside.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOakNYV3BSMDlVSjd6aElpNWtzenUxMDNRandCNThyY0d5T2hfcEVMNzlzODNyM0xVVTJxZGZVZ2dXVlZnN09CT0I3ZmFBZV84eDc0bnpRZnpsTmxocnZvdDVnbmlBeEl4NjFaVUkzRkdNZ19nWWVsb2YyUHlCX1JGZFRsMUNrQy1sMEtWV3NmbVVadFdKOXlPbGk4NEhGdzhuTjJFQmVBUDF1c3NBQUVIaFpUa2xoZw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Cisco Stock (CSCO): Revenue, AI Orders, Networking and News, Tracked
- Summary: Cisco Stock (CSCO): Revenue, AI Orders, Networking and News, Tracked
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiTEFVX3lxTE9veXRaWDZLTUlLYTlKU05tOFBabW5fMi0xcHpBbnRlRVJvUEs4djhUZEk0ekVaTDJHU0VXbTR1ZkN2MlQwNHNnUmM4NWk?oc=5>

### Cisco: Accelerating Growth Comes At A Price (NASDAQ:CSCO)
- Summary: Cisco reports growth but at higher costs, indicating potential earnings impact.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOaWdCbno5R0xfT3Frc0NtS3VCcnNLaExBZ2hOckZtZW5QVWlSNXJFNVpWaWFwdXdHaWhMNWVHR2lIMk5Oa2IxYWJBWmlraE5QbEdKQmk5Z2hTTmU2N0U3c3pVeXdmOUZjS1liNnRNU2JxcGEtOC14clJPOEZ5VkZUTEtJOGlrdlRreHhr?oc=5>

### Cisco Director Tessel Receives 255 Shares in Lieu of Cash Fees
- Summary: Director receives shares instead of cash fees, indicating internal share allocation.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxPN2dqRXAydm8zV0NsWHowcVVGVDd3Z2x6aE5xNzlDSGZSbTg2TDRGWXRYMjIwOEpKUnFYYThmN2N3MkdiRjlRbFRYNGc4eXBuY0JzdkE0S2Z0UWRlWTdmaW13Y0psTG1UT0FTMURRNUFNLTFTUEU3MGdlVlQ1RHQ2VHdxYjBhaFpnWGoyUnp6VUtsNWdFRUlVeDhiXzJaVTgwSTM1MWItTUtiWGdMSGIyRg?oc=5>

## RISKS

### Is Cisco Systems (CSCO) Overvalued After 4.2% Rally?
- Summary: Market concerns about Cisco's valuation after recent rally.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQb3ZEbDZqRUw1dXJoYUVFNXk1Zmo2VjJZUTh4anZwZ1VNRlZSMXNGcXVWc001bXEyZjBVUXpGVzB2ZGgxTzI3UTRMUW1mZlU0X0FUQU1zVkJacVNRb2RkTjc3UHJWbzB4N3c5SHpKYWd0QlA2bTBmOVZpZl9mVjhFN1NIRHFEYnBWZDVhc1NQSQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CSCO** | **33.30** | **9.55** | **24.60** | **24.40** | **493,673,349,120.00 USD** | **67.81** |
| ANET | 58.89 | 16.87 | 49.62 | 58.50 | 277,531,590,656.00 USD | 61.83 |
| FFIV | 34.25 | 6.27 | 25.83 | 13.30 | 25,157,210,112.00 USD | 72.55 |
| HPE | 15.36 | 2.25 | 8.90 | 50.30 | 61,935,149,056.00 USD | 86.52 |

Peers fetched as_of: 2026-12-17; CSCO reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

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

- https://news.google.com/rss/articles/CBMivwFBVV95cUxNeGZ4ZXVMbUJpeTBPMnVCMTRGV2M5UzctMmVUU1BwRmw4dldvbUdTaVhmTlMwRUxndFlNT0NYaHBEZTlfb1QxLVIxTlQwbWZQRFhVM0VJU3NmX2RLTGdaLWRxWGYzWkJTZEdPLUhhTEpHREo0RjQzc2dGckR0Y2tGRG1PYnFHWGl0cWVBQ2taallBaDlFd2R6LXkwcnJ0eWlyeWhTYzZiRnU5bzhKRmxIUDZsZ0JWOEFkNkw3akVmcw?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNajZVWFh4ek9yWWZNYk9uQkdzS1QtbjdJM29ha1BvYW0tSEl4RVZCSkhZcVZfV2xfRE1WcmpMc1ZaTjNoMnZiMWd4bUpYZVd0NnpRVzZkTzZYQjVQcERCbXFPLWNhTkZ6WFhxaENTQTVQRTRqSnlIRFNYRWFvaUhlWnQ1dVJsampua2tmZjJjV1A5N2hzSW1HaDZCSURnVlFqdjZyUkJxN1NIOTQ?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNUUhHM1RqS0VZRmJuRTNaLWl6blNlMU5oYkhNZmZTQ215NTE3aUdrMks0Nnk0VXVlbUpxLVF3QXVIZEkzaEptRGhTVDI3X1IxRGhHSDY0RlluZkJfSElTZ1pxUUFvYmVpOWlmaE5hTk5Pc0dsd0pyOHdVZ0JPMHpoNGd1WGQ0SXMzbzk0TmVCSzRiZjRGaFl6VzgtRVNfVUxLMGE2a2FtUE1odzU1MjVNc3hNcWhIeElz?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPVE5VbVJIODNWLVJDRDVSZTR1R25wSUtnQUFBN0g2SENhNGtoc0dMVkliU2pmOWYxQWlpYlJXd0d0YWFWMzEwWEZIUWlyNlVTdVhKSWEwTmFaWHpkcEIwLVhOUjRDeF9qaVFSN1FmSXhDQkdoYS1PYmZVRjVzZzlCUWtnUHo3Zw?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQRHIyeFBrM2pENkdvR0RsOGM0UDBiX0xaWXlFUVFHR3RKSmZZQkJNQ3RRUHpMOEZfRFNTR284MS1yTWIyOHRRd3hCdHRhTEJOZU9QRWIzc2tVTF9ZTWltNXlMUUk0bVFYc2ZkcElSRGY0TTNUNDlZczlHNDd6OG1EUmpHaWJaLVNncVZMdEk3SGFTQmpaMU5sODJKRVVGQ2dLR0hoMklKQnRfQ2hwcmtUUg?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxPZTdGZllqbnNMVWwxQm1QaS01aTVIV0FyTkJyTllSRHFFa2JYcm1Eejk3NVg0azRMQlpLekE2aFItbEpVSmpMZVpLZ3o3RW1hNUd0S2xlbVQ3OGFINDU2QTFmZ3Y3SS1zT3pRVnBhMjVoUE5Tcm5TQzBGdmRhNUtpdkxKdHJDMHBTWGdEcmJkVVJqX3Q4Sm5EM1JYeVY5VS04eHhTNjlQMVZtTFdwOWlKdQ?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxOZUtXcnNKV0FRMWx3SDhiZGZYMzZEc21xNk1lMTF4M1FZbE5UTlkzNXhjak1icUNuWUdVS3ZlbzA1UDJVclR4R2RzNDhJM1B4WEVra0JvWEdNZkJ0dk9PNGhVTFJocXFOaElpS1QzVDd3dzZFWm50WFRSLWdDNmJaeW56Njc1OWtWSVZfRHVUdmtkbVRsdm5MQ3JaemlXTTV0ZXRzQlptZ0JidnVWV1kwTw?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxPakx0ZVpxNlIxbGRBRHRGX0VGSld4UEdlazZreEpXdzBLOG44Vm0tZVh0UExZUmNZWndsalFDQ3ljZkZYa1I3Rml5OGhWWW9XYWRwVUNVbnpZb25jVi13NFlRcWU2aTVIRTZjeGkzY2JrYUlHZjVtWGJJN2lvY0UyeHJBTDdFQnVHT0pjWmpZY1BpNkhEVk1BWUk4M2E0dXk3SkdpSjF3T2dZOXU2ZU5GZg?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPWHQ2cW15dTRVZ0ptZm5PMDlGSEVRTlVWTmlfdWpvSVdZWEcyMlhkTXlydnlDUlcwMXZCS3kwMmdxQVdwemNBSmZtdnlnOFdBOHR0TUh5MG12TWJYSWVPTXF3bGpxSTc1YnhhTGJPckk3MlNUUmdRYWpCVHdQNlU2eUNjRlJPeWVsc3J3?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPWU1LLXFXaVU1RHBHV1RsZ1R3YkFBNlhacF94eW03NUJNQ3FNRW1sdmtWX05jXzNKcmIwdWhCSXp3UFIxRC1vN044ZEV2UUhwR3VhOTBTTEZja2dsckZDLWljQzhOWENMamZCaDQtWHp1NUhpYzZRdllqQ1NCdWd2M1Nua19yeHd5ZmZqcmIyLU9EN3M?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPbWxBeXJWX18xejEwWEtDcml6UkZtb3p1ZHk4OHJnMzJnZUVLSTdfb2VpU245enFOaDYtYjhnd2hCUTVtdzNyMkZibDJ0OHB2WEpXdHpJQ0VHQWZBTExCV3BjcWFOM0tJM2JQYzg5bWF6QUpvVlhHRzFwc2hzTGJVVVJjbXV2Skc4ZGxxdWkxRGxabzN5NmNUYTFQUS1BVlpoV2JCdTZWQXJFUXF4VFZaUWxB?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPNFMtOHE5dWFmY3dKbEFZUkdzLXhOV1VSUk9scEZ0ZThnR3RfdGJ6d3ZNYkwyRmVNX3ZxdWoyMGdESlQ0MERqdFJOTDJ0dkQ3aHFwV2xzVjNmbjRNVVFWUENDVG1GdlFETHlRR0RXTnBNRnM3MERxY2RLZThnNnFBQnFJbnd5XzdwXzdZajEwMVNIN2Jo?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQd09wR2VPdWxGRlhSdmYxcVFEaEY3UmtxOWRZdmwtX3NNd0RnUlZ0dTdQVkFHWmR3RDRqcGRhTHhNTVZkQ25qbm91Q1ZtdW9QVjZLdmFMZ3Nvb1VTQW9oUFRSN0R2VHpWaFNOX3dVNmhFbjMzemktMFcyMC1NQUJkaXRBLXZmMGtnZ0tSZ0lqNDFlbDJPUmtRSFNyd1dsRzdfbUJuQjU0WFdRVllza001WWYtbVJzNEZyVTA3SWxRdFdwSjVIT0HSAcsBQVVfeXFMTk1scnlkZjhGbU12WVlpZ2IxZE05ZG04WVFhaENsX2tVdzdXSjBqaVRYSlJUel8yUTRoZzlibDFxNEdndEkyQWNGZXo3a0twd29rTjRCaEplYlNCT0l6cnZmX0dPVU9pS25JNHhPNTNjN0J2R3otWmlwNzdOWmotN0pqNkxfOTZlY3FoMlNoOWlSX2l3bWdHRjRtOVRPR1l4aUhVbHFlV0RmTVJESmZxQUNESG1BaW96dHROX1dmb0ZjbmJFN0hZZHJrQms?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPSkhqZ2U0d3JCbGV1SUJyUk9zdl9NdHYtNjhzOHdIR0RMbWpNV2kwbThtcUsyYXpTenE0akttTS1FRGs0YmY1clB6eHFZWllzNkNjTC1xOF95MTZ2VWh5YV9LOEVYRGhjN0pVX21GWWlkcXlxZGxhZ0pRcXdDVG5XNkhyMHhfREVzMG82c0VkUTBaUWVGaWI5Y2xpaw?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOakNYV3BSMDlVSjd6aElpNWtzenUxMDNRandCNThyY0d5T2hfcEVMNzlzODNyM0xVVTJxZGZVZ2dXVlZnN09CT0I3ZmFBZV84eDc0bnpRZnpsTmxocnZvdDVnbmlBeEl4NjFaVUkzRkdNZ19nWWVsb2YyUHlCX1JGZFRsMUNrQy1sMEtWV3NmbVVadFdKOXlPbGk4NEhGdzhuTjJFQmVBUDF1c3NBQUVIaFpUa2xoZw?oc=5
- https://news.google.com/rss/articles/CBMiTEFVX3lxTE9veXRaWDZLTUlLYTlKU05tOFBabW5fMi0xcHpBbnRlRVJvUEs4djhUZEk0ekVaTDJHU0VXbTR1ZkN2MlQwNHNnUmM4NWk?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOaWdCbno5R0xfT3Frc0NtS3VCcnNLaExBZ2hOckZtZW5QVWlSNXJFNVpWaWFwdXdHaWhMNWVHR2lIMk5Oa2IxYWJBWmlraE5QbEdKQmk5Z2hTTmU2N0U3c3pVeXdmOUZjS1liNnRNU2JxcGEtOC14clJPOEZ5VkZUTEtJOGlrdlRreHhr?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxPN2dqRXAydm8zV0NsWHowcVVGVDd3Z2x6aE5xNzlDSGZSbTg2TDRGWXRYMjIwOEpKUnFYYThmN2N3MkdiRjlRbFRYNGc4eXBuY0JzdkE0S2Z0UWRlWTdmaW13Y0psTG1UT0FTMURRNUFNLTFTUEU3MGdlVlQ1RHQ2VHdxYjBhaFpnWGoyUnp6VUtsNWdFRUlVeDhiXzJaVTgwSTM1MWItTUtiWGdMSGIyRg?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQb3ZEbDZqRUw1dXJoYUVFNXk1Zmo2VjJZUTh4anZwZ1VNRlZSMXNGcXVWc001bXEyZjBVUXpGVzB2ZGgxTzI3UTRMUW1mZlU0X0FUQU1zVkJacVNRb2RkTjc3UHJWbzB4N3c5SHpKYWd0QlA2bTBmOVZpZl9mVjhFN1NIRHFEYnBWZDVhc1NQSQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
