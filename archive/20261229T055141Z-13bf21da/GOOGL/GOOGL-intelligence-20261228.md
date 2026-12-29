# GOOGL Intelligence Report

- ticker: **GOOGL**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/GOOGL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GOOGL/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T06:09:31.987804+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 2, 'ai': 8, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/GOOGL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 10 named publishers; 1 exact duplicates; 21 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 290.1600 |
| Return 1D (%) | -0.9389 |
| Return 1W (%) | 0.0000 |
| Return 1M (%) | 5.6095 |
| Return YTD (%) | -7.0451 |
| Return 1Y (%) | -7.1964 |
| Annualized volatility (%) | 35.0089 |
| Beta vs SPY | 1.2561 |
| Max drawdown (%) | -34.6534 |
| Sharpe (rf=0) | -0.0404 |
| Downside deviation (rf=0, %) | 24.5244 |
| Sortino (rf=0) | -0.0577 |
| Historical VaR 95% (1D, %) | 3.3092 |
| Historical ES 95% (1D, %) | 4.8678 |
| Correlation vs SPY | 0.5698 |
| Tracking error vs SPY (%) | 29.0551 |
| P/E (trailing) | 15.17 |
| P/B | 5.41 |
| EV/EBITDA | 18.71 |
| Revenue growth (%) | 24.70 |
| Forward P/E (estimate) | 18.76 |
| Gross margin (%) | 60.86 |
| Operating margin (%) | 33.32 |
| Return on equity (%) | 44.29 |
| Free cash flow yield (%) | -0.03 |
| MA50 | 291.2826 |
| Close vs MA50 (%) | -0.3854 |
| MA200 | 333.3938 |
| Close vs MA200 (%) | -12.9678 |
| RSI (14, Wilder) | 53.7248 |
| MACD (12,26) | -0.6327 |
| MACD signal (9) | -3.5404 |
| MACD histogram | 2.9077 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GOOGL': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 290.1600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.9389 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.0000 -> Unchanged adjusted price over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.6095 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -7.0451 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -7.1964 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.0089 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 24.5244 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0577 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3092 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.8678 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5698 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.0551 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2561 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.6534 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0404 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.7607 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 60.8570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.3210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 44.2860 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -0.0326 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.1678 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.7248 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.9077 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.3854 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -12.9678 -> Clearly below the moving-average trend level.

## TAILWINDS

### Alphabet (GOOGL) Outpaces Stock Market Gains: What You Should Know
- Summary: Alphabet (GOOGL) Outpaces Stock Market Gains: What You Should Know
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOd2VWYUpnSUpUYWt2MjhBeGQwZkNrT1JEcktUYnpYdnJTbGtlRk5Rdy12bWZRekZlWnNfQmVnbGc3V1NTaDR3dHI1VUdDYkJ4RElxbDc2OHNzQklBdkxQMVBuUVB5ZGx6cHRLakZuWThxV0hGWmZtV2pveGtwcWNUMWxuTHN3WXVXbTc2QTg5MzB5U0Nna05aNlItUVphTTNpV1RB?oc=5>

### Why Alphabet (GOOGL) Stock Is Up Today: New Gemini Helium Model
- Summary: Alphabet’s new Gemini Helium model boosts investor confidence, driving stock gains.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNclNWb21NeXNtMW9yRlpSdWhucTZNQWJSNXdiY1FicnFOVW1iU1ZSNXNwa3hpR0pKeE1OYVdqZDlQb2VyN1hCV2pSSEtta3I3LVhaUVN3cFFJY2dlckZwOWNfM2k2bThCM3VFMnBlT3pyZWdaY1A2Y2sybW94QnFlNVZONm1FNXl2Wm04VTFZRkFtTTVIbFBfLURRN1lwUzhJ?oc=5>

## HEADWINDS

### Alphabet Stock Is Down About 27% From Its Record. Here's Where I Think It Will Be in 3 Years.
- Summary: Alphabet Stock Is Down About 27% From Its Record. Here's Where I Think It Will Be in 3 Years.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxQcVFaUUJ0UlBBc0pPUnV0bS1FMGRZdnkxcWtMOXlvOUk3NkxURXFja1FQXzVGbWVlZnhVNGk3T05rTUVBcUZEQUZwNlRSQ3lkck53eG1tci1CMDBacEg4MGs4Y3pJZGpPNmpTY2gxQ1ZsOEVGZHAxQ2c1U3hEcVB0TEw0M29QXzM4ZllkYnhtU0o5cW9xVFBOQ3Y5aE9OMTFQVUUtZVhCZTBCWmh0aGlTc1NNelAxZDBrUVN3ZFY1dHZyYU5IeFJxekQ0OE52UQ?oc=5>

## CATALYSTS

### Alphabet (GOOGL) Draws New Class Action Over June 2026 Stock Offerings
- Summary: Alphabet faces a new class-action lawsuit over June 2026 stock offerings.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxPSjVOSkJLZjhoeHFBLTQyMFVCYzFUMGhhOWduZjFUMElOWUZvZUs2aDR5MHc5VFlzN3ZUc1B5SW52eVJ2SkRfMF9pelF2LXdQWGRTc00zNU4tUlNZblBLdFBXUWVrNUtGUV9vOVBzMVlHS0JkTVdmdkFYaGhCUTNCR0s4NlZna2FSZmtBRk5sbkh1bDZHWkcxd2JyeUlxem96TTVaWURBdl9QTy00WGZoWk50Vm1LVGRGY0dONG9HWEk5WFnSAcgBQVVfeXFMUDhHV3lGaThlRGthQWV4dTFjT1U2QnZGUG1KZFlyZG1zOVZVZktiODJ1TXp1QVFZNFJ3TFlDY0FMNVBCMlo5SFV1YUJhMDFqSlI3aE9taWx4M3F3SlExdVIwYkNmZ2tzZWstUDk4QzhNWDhNQ3dtNkRFSlVWSVVjT0h6end2aWdPR1hmc2Fia21hdGJIb2x4OHc1V0t2YXQ5SlkwV0g0NUZsRU1LM3ZPWE51b00zRFVuTzlXcENsSzd3ZndhNUs0Y1k?oc=5>

### Alphabet Could End 2026 in Red. Here’s What GOOGL Stock Investors Can Expect in 2027.
- Summary: Forecasts Alphabet may finish 2026 in loss, projecting 2027 outlook.
- Date: 2026-12-26 | Impact: high | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPaGtmSU9OTXNOSUx2OHhyd2syaDFGemRPMXVBSVFueUU3TUpjZUVlbGRKTW80bHNUbEx6YVVNb2J2NUpjcGFFN1N2al92by1Wc1JTVHBvNjkzWUhsMGpSaFk4eEE5N0c5S3k0ZlE3WGJoWVVZU09OTGJ6QmdQa3JmQlJBNXVZTW1wSTVaQi1hZHhiR0pNaGtB?oc=5>

### What's Going On With Alphabet Stock Monday?
- Summary: Questioning current Alphabet stock performance on a specific day.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPZzZYZ25RWVBqWXJlci1OeHVJczEzek91OHdhaHBvMkE3Q2h4Q0t1Y1hDeGFmT1p2RVhIRjA4OFhQcnRuaDN1ZldkLTFuNlNyZVBnSFVIV1JVYTJwTHhuWDU0WDlmc0M5QUtFbE1mcUdYWGQ0Y2FFcXBmcUtNRlBLdHUxTE5VMnpWVl95TDM1a0dnTUZXZlhpNGFOTnY?oc=5>

### Alphabet: My Top AI Hyperscaler Bet For 2027 (NASDAQ:GOOG)
- Summary: Personal investment thesis on Alphabet as AI leader for 2027.
- Date: 2026-12-28 | Impact: high | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNQktlVmdRWmRhSUo5TVFDeWRMTGp4a2w4QmRGM0RvQzFSWEhzeEVuTm1UTTVEWmF6S3pYRGlFUDdqclVVclJ5YjB3YWlRajRDaWFuUmM1VE9ueEJxVzk2Y1IxOWd4T3RTVF95RkRha0h0OVA0UDJaUFJDNDRSRS1Qa2lzU3M2NHBORm9HUg?oc=5>

### Google Stock Is Back Near Its 2025 Bottom Valuation. Can It Rebound Again?
- Summary: Assessing Alphabet's valuation near 2025 low and potential rebound.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiakFVX3lxTE9Jdks5VTRTRVUxNzJvWFNYQWc3RklIdXBEbWVZS0EzRG96S0dVMmROR0VISWlHZjRGWTcyQ1hDYlRZT2dmXzBlQjZfQ1Bpa2R0TFF4Z2FUczRKOFE5czBZN0Rma2NOMmUtenc?oc=5>

### Alphabet Stock Is Headed for a Losing Year. History Says What Happens to "Magnificent Seven" Stocks After One.
- Summary: Predicting Alphabet may lose in upcoming year based on past patterns.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxOZVhCa1AyRF9rYUJoRTUzTDdHWWxhWVROMjFZWWRMT1N0VDZuRndnZk9HOE8wOUdlMlFHbkZmZGxOcDBtVmgwdDZQeUNTRE5hbE8zcmtVWVZWWE5USHkxRlVZOGR4alNiTnNPTGRUTjlwM0dCejNMN3U2RWs3ZWtUUndSQXUweXRyLTBYZW9JOXlxZUJraF95emVFUmZCSEY4NThsLWp6cGptdV82d3NZR1ZfQ3BUcG1uRmVSejBISlNaMDhCMkpMdXZBaE4xRmRSWTlkTXRGNTJCOTFFc1B4SkYxbw?oc=5>

## RISKS

### Alphabet (GOOGL) AI Debt Insurance Spike Puts $36 Billion Accounting Risk In Focus
- Summary: Alphabet faces a $36B accounting risk due to a spike in AI debt insurance, potentially impacting financial statements and investor confidence.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxOYzc2YTNRNGlRSGNKNTA5SGZVbEJ6N0pMMkFvblNxU05uSDJZVGx3QUZLMWVlcjROUGEyVllCSnZnLTdOSEJoaHNfakVRM2p0U3dJNlVLbm5RQXM5dmdSaU1Dc0kwbnNFcnFNaVFvd0g5RnU5SFg1ZnJyYnlIOXlyYTNMRWFpTXBBSXY0d0lmejVYSDJrMnY5QnZyeVFDT2Y2VVQ5TTFEQk9tdjB0ak9jSnVISXJ5bTZ2dXR4X3lWeVhRb3PSAcgBQVVfeXFMUDJRWjZQWk9uRDdhTkZtM0tlajVlUlZtbzdaSW5fR2UxSlFxdm84U3gtQlhjRHdsUUkwcDltWTRFWlJ0MVl2dWN3Q3Z0UU5FQU5sbV81Y251dDJkSVlYSFA3YkVKZWV3aG81VW9FNDVRSERPekRXQklwbHRBYUx5ZzBUUnVmWW5OQXJacGQtOHZ0WG5nMEE3ZTlyZ3BMTHFjckY2eHB4bWdoV0YyTk5IWjZzV0prU19mWC1DTWo2YjYwbTJ6cDZyTVo?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GOOGL** | **15.17** | **5.41** | **18.71** | **24.70** | **3,567,226,978,304.00 USD** | **-7.20** |
| META | 24.88 | 6.84 | 16.32 | 26.10 | 1,863,780,925,440.00 USD | 10.29 |
| MSFT | 24.20 | 7.32 | 17.08 | 18.80 | 3,443,749,289,984.00 USD | -4.13 |
| AMZN | 22.15 | 4.83 | 17.17 | 12.10 | 2,963,232,522,240.00 USD | 17.86 |

Peers fetched as_of: 2026-12-28; GOOGL reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-28

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-29
- Revenue (latest available single quarter): 127,577,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 26,468,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1652044/000165204426000084/goog-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiowFBVV95cUxOd2VWYUpnSUpUYWt2MjhBeGQwZkNrT1JEcktUYnpYdnJTbGtlRk5Rdy12bWZRekZlWnNfQmVnbGc3V1NTaDR3dHI1VUdDYkJ4RElxbDc2OHNzQklBdkxQMVBuUVB5ZGx6cHRLakZuWThxV0hGWmZtV2pveGtwcWNUMWxuTHN3WXVXbTc2QTg5MzB5U0Nna05aNlItUVphTTNpV1RB?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNclNWb21NeXNtMW9yRlpSdWhucTZNQWJSNXdiY1FicnFOVW1iU1ZSNXNwa3hpR0pKeE1OYVdqZDlQb2VyN1hCV2pSSEtta3I3LVhaUVN3cFFJY2dlckZwOWNfM2k2bThCM3VFMnBlT3pyZWdaY1A2Y2sybW94QnFlNVZONm1FNXl2Wm04VTFZRkFtTTVIbFBfLURRN1lwUzhJ?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxQcVFaUUJ0UlBBc0pPUnV0bS1FMGRZdnkxcWtMOXlvOUk3NkxURXFja1FQXzVGbWVlZnhVNGk3T05rTUVBcUZEQUZwNlRSQ3lkck53eG1tci1CMDBacEg4MGs4Y3pJZGpPNmpTY2gxQ1ZsOEVGZHAxQ2c1U3hEcVB0TEw0M29QXzM4ZllkYnhtU0o5cW9xVFBOQ3Y5aE9OMTFQVUUtZVhCZTBCWmh0aGlTc1NNelAxZDBrUVN3ZFY1dHZyYU5IeFJxekQ0OE52UQ?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPSjVOSkJLZjhoeHFBLTQyMFVCYzFUMGhhOWduZjFUMElOWUZvZUs2aDR5MHc5VFlzN3ZUc1B5SW52eVJ2SkRfMF9pelF2LXdQWGRTc00zNU4tUlNZblBLdFBXUWVrNUtGUV9vOVBzMVlHS0JkTVdmdkFYaGhCUTNCR0s4NlZna2FSZmtBRk5sbkh1bDZHWkcxd2JyeUlxem96TTVaWURBdl9QTy00WGZoWk50Vm1LVGRGY0dONG9HWEk5WFnSAcgBQVVfeXFMUDhHV3lGaThlRGthQWV4dTFjT1U2QnZGUG1KZFlyZG1zOVZVZktiODJ1TXp1QVFZNFJ3TFlDY0FMNVBCMlo5SFV1YUJhMDFqSlI3aE9taWx4M3F3SlExdVIwYkNmZ2tzZWstUDk4QzhNWDhNQ3dtNkRFSlVWSVVjT0h6end2aWdPR1hmc2Fia21hdGJIb2x4OHc1V0t2YXQ5SlkwV0g0NUZsRU1LM3ZPWE51b00zRFVuTzlXcENsSzd3ZndhNUs0Y1k?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPaGtmSU9OTXNOSUx2OHhyd2syaDFGemRPMXVBSVFueUU3TUpjZUVlbGRKTW80bHNUbEx6YVVNb2J2NUpjcGFFN1N2al92by1Wc1JTVHBvNjkzWUhsMGpSaFk4eEE5N0c5S3k0ZlE3WGJoWVVZU09OTGJ6QmdQa3JmQlJBNXVZTW1wSTVaQi1hZHhiR0pNaGtB?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPZzZYZ25RWVBqWXJlci1OeHVJczEzek91OHdhaHBvMkE3Q2h4Q0t1Y1hDeGFmT1p2RVhIRjA4OFhQcnRuaDN1ZldkLTFuNlNyZVBnSFVIV1JVYTJwTHhuWDU0WDlmc0M5QUtFbE1mcUdYWGQ0Y2FFcXBmcUtNRlBLdHUxTE5VMnpWVl95TDM1a0dnTUZXZlhpNGFOTnY?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNQktlVmdRWmRhSUo5TVFDeWRMTGp4a2w4QmRGM0RvQzFSWEhzeEVuTm1UTTVEWmF6S3pYRGlFUDdqclVVclJ5YjB3YWlRajRDaWFuUmM1VE9ueEJxVzk2Y1IxOWd4T3RTVF95RkRha0h0OVA0UDJaUFJDNDRSRS1Qa2lzU3M2NHBORm9HUg?oc=5
- https://news.google.com/rss/articles/CBMiakFVX3lxTE9Jdks5VTRTRVUxNzJvWFNYQWc3RklIdXBEbWVZS0EzRG96S0dVMmROR0VISWlHZjRGWTcyQ1hDYlRZT2dmXzBlQjZfQ1Bpa2R0TFF4Z2FUczRKOFE5czBZN0Rma2NOMmUtenc?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxOZVhCa1AyRF9rYUJoRTUzTDdHWWxhWVROMjFZWWRMT1N0VDZuRndnZk9HOE8wOUdlMlFHbkZmZGxOcDBtVmgwdDZQeUNTRE5hbE8zcmtVWVZWWE5USHkxRlVZOGR4alNiTnNPTGRUTjlwM0dCejNMN3U2RWs3ZWtUUndSQXUweXRyLTBYZW9JOXlxZUJraF95emVFUmZCSEY4NThsLWp6cGptdV82d3NZR1ZfQ3BUcG1uRmVSejBISlNaMDhCMkpMdXZBaE4xRmRSWTlkTXRGNTJCOTFFc1B4SkYxbw?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxOYzc2YTNRNGlRSGNKNTA5SGZVbEJ6N0pMMkFvblNxU05uSDJZVGx3QUZLMWVlcjROUGEyVllCSnZnLTdOSEJoaHNfakVRM2p0U3dJNlVLbm5RQXM5dmdSaU1Dc0kwbnNFcnFNaVFvd0g5RnU5SFg1ZnJyYnlIOXlyYTNMRWFpTXBBSXY0d0lmejVYSDJrMnY5QnZyeVFDT2Y2VVQ5TTFEQk9tdjB0ak9jSnVISXJ5bTZ2dXR4X3lWeVhRb3PSAcgBQVVfeXFMUDJRWjZQWk9uRDdhTkZtM0tlajVlUlZtbzdaSW5fR2UxSlFxdm84U3gtQlhjRHdsUUkwcDltWTRFWlJ0MVl2dWN3Q3Z0UU5FQU5sbV81Y251dDJkSVlYSFA3YkVKZWV3aG81VW9FNDVRSERPekRXQklwbHRBYUx5ZzBUUnVmWW5OQXJacGQtOHZ0WG5nMEE3ZTlyZ3BMTHFjckY2eHB4bWdoV0YyTk5IWjZzV0prU19mWC1DTWo2YjYwbTJ6cDZyTVo?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
