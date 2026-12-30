# TMC Intelligence Report

- ticker: **TMC**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/TMC/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TMC/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T04:54:32.290874+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 1, 'ai': 6, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/TMC** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 9 named publishers; 3 exact duplicates; 12 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 2.4000 |
| Return 1D (%) | -6.6148 |
| Return 1W (%) | 16.5049 |
| Return 1M (%) | 13.7441 |
| Return YTD (%) | -61.1021 |
| Return 1Y (%) | -62.0253 |
| Annualized volatility (%) | 96.1537 |
| Beta vs SPY | 3.1147 |
| Max drawdown (%) | -83.8983 |
| Sharpe (rf=0) | -0.5389 |
| Downside deviation (rf=0, %) | 63.6369 |
| Sortino (rf=0) | -0.8143 |
| Historical VaR 95% (1D, %) | 8.6844 |
| Historical ES 95% (1D, %) | 11.5949 |
| Correlation vs SPY | 0.5136 |
| Tracking error vs SPY (%) | 89.0564 |
| P/E (trailing) | N/A |
| P/B | -24.24 |
| EV/EBITDA | -5.35 |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 0.00 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 0.37 |
| MA50 | 2.2145 |
| Close vs MA50 (%) | 8.3766 |
| MA200 | 3.9836 |
| Close vs MA200 (%) | -39.7534 |
| RSI (14, Wilder) | 56.2935 |
| MACD (12,26) | 0.0125 |
| MACD signal (9) | -0.0560 |
| MACD histogram | 0.0685 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TMC': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 2.4000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -6.6148 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 16.5049 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 13.7441 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -61.1021 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -62.0253 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 96.1537 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 63.6369 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.8143 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 8.6844 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 11.5949 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5136 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 89.0564 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.1147 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -83.8983 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.5389 -> Negative risk-adjusted return.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.3696 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.2935 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0685 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 8.3766 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -39.7534 -> Clearly below the moving-average trend level.

## TAILWINDS

### The Metals Company (TMC) Stock Is Up 14.1% Today: Rare-Earth Stocks Rally
- Summary: The Metals Company (TMC) Stock Is Up 14.1% Today: Rare-Earth Stocks Rally
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPcTlkaTFrRUxaWkVOejVsY1NQZlVzY1NjcTk2YjVSOEFCLVFSQ09GQTBYWng5QlRteFZqbnVwd3dDOVduN2xYM3JTcHNHMHMtVmE1ZWp4Q3dxWmpocVp2UnVUdGZMUU1YRHkyeGFnSEttY00zT1l5TlhONGg3WDZvd3VPVF84cXg4OWUxeHYxejl0eDFyV0xIWEVxdGZPMGJPVzlCWXp6cks2Zw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### TMC the metals company: Certified, But Not Yet Cleared To Dive
- Summary: TMC has received certification for deep‑sea mining but still awaits final clearance, indicating progress toward operational readiness.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQeE9vN3FTazAtTXppMjJTU1V4OFFRV09IRjlxbGtJbHNaQlExUUlDR0oxdzNoU2V2SGxZRTJFcWFkM2tGMHVNVnY4QnA2UHg2SlgyYTFyRFVEamU2SDA1UFhkSXUxWmtHd2M5a05nUjJ6b24xN3JmdUdxVjhtZDliU3BnNEZBSXJVVnZ4UUw5WmhseEdocFNfM2V3bXBUdw?oc=5>

### TMC Q3: A Leaner Path to First Production
- Summary: TMC reported Q3 results, outlining a streamlined approach to reach first production, signaling operational efficiency.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPNjFNc1lYaU5HaGg3QVpOcm9qN0NCcmxOSUkzVzVvS3V1NTBiTy1NcHhnY2VCTTlaWGhTNmtpZFBhX3h4cTVkbEV0Y3NtLTBqUVE4aWw4dzJXZWlsb3pmZ0Fnc3U3UEJ5WEFoUVhLbmtydUtTZGotUmN0emstOThPcDRldzNOS0xpeGtobVFUTTVKTEV6UmN5NmpjSQ?oc=5>

### Why Is TMC Stock Gaining Tuesday?
- Summary: TMC shares rise on Tuesday, indicating positive market sentiment.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxOWnZpTmV4MTZHbTBiX3RSakpHVHpEVlk5TkFZVXMwMzdDRnY4VFNlWWdOUUF2NGYwNUNFeFlwTmFOdHV4c2NsZHFLQl93cWJqakZIdThnTXFWMUdrWThLRDZ6OU9oQ1F0Mm1nak8xdXp3eE5vVWVqRkxRZzRXQWRuZTlpemktZFRZRjZkMlNZTmVXQ3lHcWd3Vms2Q0dxNERNMDNJXzlfdmd1dm9RR1VGV1RvdW1UaFZu?oc=5>

### Why The Metals Company Stock Rocketed Higher Today
- Summary: TMC stock jumps today, reflecting strong investor interest.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPQmVabGZldGRWbDljYUtkSW01RUVjZHJROFRBMlZrYmUtSTlIZ3ZuNi1OXzRzS2FXckJReDEwSlhvcE85T0NBYnVqYVdpT0tYbWlIUU16TGZINFY2YTYzLW1sb250Mno4YmJNUWV0SWJXSkNUbDFieUVrVk1DTTRqVWMxU1pnbnBqdTA4ZmNlb3BLcm92NTh4TktVLXFrUQ?oc=5>

### The Metals Company Falls 1% as Early Gains Fade
- Summary: TMC shares dip 1%, showing a slight pullback.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxPV3ZMTHZYNnJGRmk0aFNndFZzSUtKeElsMDlQS2pmbElTQXFCZlhNYnpSQWxQNjEyQXR4aE9kUmQ2M1lLVExqdWlkbWFzeXdITjFxalBnTTZ1cHo3RXRXUFVMb255bWl0dWxLcUpsWW5jbl9tZjZMR093Wk9pc2MtbTNOV1Q?oc=5>

### Why the Metals Company (NASDAQ:TMC) Rocketed as Deep-Sea Minerals Rode the Rare-Earth Wave
- Summary: TMC’s stock surged due to deep‑sea mineral prospects and rare‑earth demand, boosting investor confidence.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxORno0a3N1QzRtYUFpb0ozM3hNUWZVSXY5SXVhRDd0cEJVMXo2VHRrNWVfcllHUTRFdXQ1TjZLRzFfcFd3a0xtVTZ4dzQtcVQyZXdZQWhoWHlGM0J0clB0ZjNTeFJoUlZBS2ctcVRFMk5GeGlTVkJjMG5VellIRWI1cXpianIwYkc1c3R1bGJVb2tQVUR5dUw3RDV6Rm9ObEgzRjRPMVhPNDgyUU9KVUlVenk0bzU0TWtlNDFn?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TMC** | **N/A** | **-24.24** | **-5.35** | **N/A** | **1,358,383,104.00 USD** | **-62.03** |
| MP | N/A | 3.91 | 123.29 | 190.90 | 7,624,521,216.00 USD | -17.64 |
| LAC | 3.26 | 0.28 | -21.12 | N/A | 430,161,600.00 USD | -74.78 |
| VALE | 60.25 | 1.06 | 1.85 | -3.90 | 41,025,564,672.00 USD | -23.26 |

Peers fetched as_of: 2026-12-29; TMC reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-03-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-12
- Revenue (latest available single quarter): 410,000.00 USD; period 2024-04-01/2024-06-30; fiscal year/reporting period 2024/Q2
- Net income (latest available single quarter): -28,361,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1798562/000162828026073463/tmc-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPcTlkaTFrRUxaWkVOejVsY1NQZlVzY1NjcTk2YjVSOEFCLVFSQ09GQTBYWng5QlRteFZqbnVwd3dDOVduN2xYM3JTcHNHMHMtVmE1ZWp4Q3dxWmpocVp2UnVUdGZMUU1YRHkyeGFnSEttY00zT1l5TlhONGg3WDZvd3VPVF84cXg4OWUxeHYxejl0eDFyV0xIWEVxdGZPMGJPVzlCWXp6cks2Zw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQeE9vN3FTazAtTXppMjJTU1V4OFFRV09IRjlxbGtJbHNaQlExUUlDR0oxdzNoU2V2SGxZRTJFcWFkM2tGMHVNVnY4QnA2UHg2SlgyYTFyRFVEamU2SDA1UFhkSXUxWmtHd2M5a05nUjJ6b24xN3JmdUdxVjhtZDliU3BnNEZBSXJVVnZ4UUw5WmhseEdocFNfM2V3bXBUdw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPNjFNc1lYaU5HaGg3QVpOcm9qN0NCcmxOSUkzVzVvS3V1NTBiTy1NcHhnY2VCTTlaWGhTNmtpZFBhX3h4cTVkbEV0Y3NtLTBqUVE4aWw4dzJXZWlsb3pmZ0Fnc3U3UEJ5WEFoUVhLbmtydUtTZGotUmN0emstOThPcDRldzNOS0xpeGtobVFUTTVKTEV6UmN5NmpjSQ?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxOWnZpTmV4MTZHbTBiX3RSakpHVHpEVlk5TkFZVXMwMzdDRnY4VFNlWWdOUUF2NGYwNUNFeFlwTmFOdHV4c2NsZHFLQl93cWJqakZIdThnTXFWMUdrWThLRDZ6OU9oQ1F0Mm1nak8xdXp3eE5vVWVqRkxRZzRXQWRuZTlpemktZFRZRjZkMlNZTmVXQ3lHcWd3Vms2Q0dxNERNMDNJXzlfdmd1dm9RR1VGV1RvdW1UaFZu?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPOVpHZzNTNHlWcDFFSEp5Mkh2SmdBYVk5ZnctV2xjOWNNTmdXbnA1WGdnVUhDdnVNZXZ6aHM5YWtERV84SkJKVTZHcXFMTTg4MldFenh3SGhMVms4bG9ieVNuN25UbXljcnBnS2Vqek0wUnlxa3pOLTB4OGp5YmxKN0FWeWxKODg4Ni1tWHlmOWlOM3I3Rnc?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPQmVabGZldGRWbDljYUtkSW01RUVjZHJROFRBMlZrYmUtSTlIZ3ZuNi1OXzRzS2FXckJReDEwSlhvcE85T0NBYnVqYVdpT0tYbWlIUU16TGZINFY2YTYzLW1sb250Mno4YmJNUWV0SWJXSkNUbDFieUVrVk1DTTRqVWMxU1pnbnBqdTA4ZmNlb3BLcm92NTh4TktVLXFrUQ?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxQNXkwbHd2TFZYOEV3QTdjb1BQUU5MXzhUNTZhVl85dDEzRDVpWHAxbkU2bW9rcGlhSTA2QzBkM0dRN0hQTzBJMTEwUktSVlAzcmdBdnJ4eU9pWkR0RWR2WjAxLXVhQXh4TXhhVV9tRWVMTnhORGFoRDUyLVBxRjc5YUV3?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxPV3ZMTHZYNnJGRmk0aFNndFZzSUtKeElsMDlQS2pmbElTQXFCZlhNYnpSQWxQNjEyQXR4aE9kUmQ2M1lLVExqdWlkbWFzeXdITjFxalBnTTZ1cHo3RXRXUFVMb255bWl0dWxLcUpsWW5jbl9tZjZMR093Wk9pc2MtbTNOV1Q?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxORno0a3N1QzRtYUFpb0ozM3hNUWZVSXY5SXVhRDd0cEJVMXo2VHRrNWVfcllHUTRFdXQ1TjZLRzFfcFd3a0xtVTZ4dzQtcVQyZXdZQWhoWHlGM0J0clB0ZjNTeFJoUlZBS2ctcVRFMk5GeGlTVkJjMG5VellIRWI1cXpianIwYkc1c3R1bGJVb2tQVUR5dUw3RDV6Rm9ObEgzRjRPMVhPNDgyUU9KVUlVenk0bzU0TWtlNDFn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
