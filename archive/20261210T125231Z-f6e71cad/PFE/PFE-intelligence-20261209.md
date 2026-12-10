# PFE Intelligence Report

- ticker: **PFE**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/PFE/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PFE/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T13:09:32.600634+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 1, 'ai': 4, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/PFE** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 5 named publishers; 0 exact duplicates; 7 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 28.3700 |
| Return 1D (%) | -1.2530 |
| Return 1W (%) | -0.8389 |
| Return 1M (%) | -2.9422 |
| Return YTD (%) | 21.5660 |
| Return 1Y (%) | 19.5023 |
| Annualized volatility (%) | 21.0378 |
| Beta vs SPY | 0.1840 |
| Max drawdown (%) | -15.7243 |
| Sharpe (rf=0) | 0.9551 |
| Downside deviation (rf=0, %) | 13.7885 |
| Sortino (rf=0) | 1.4573 |
| Historical VaR 95% (1D, %) | 2.0116 |
| Historical ES 95% (1D, %) | 2.6076 |
| Correlation vs SPY | 0.1323 |
| Tracking error vs SPY (%) | 24.2316 |
| P/E (trailing) | 41.12 |
| P/B | 1.82 |
| EV/EBITDA | 8.47 |
| Revenue growth (%) | -0.40 |
| Forward P/E (estimate) | 9.64 |
| Gross margin (%) | 74.90 |
| Operating margin (%) | 29.07 |
| Return on equity (%) | 4.47 |
| Free cash flow yield (%) | 8.04 |
| MA50 | 28.6957 |
| Close vs MA50 (%) | -1.1349 |
| MA200 | 26.4185 |
| Close vs MA200 (%) | 7.3870 |
| RSI (14, Wilder) | 46.9037 |
| MACD (12,26) | -0.0550 |
| MACD signal (9) | -0.0930 |
| MACD histogram | 0.0380 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PFE': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 28.3700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.2530 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.8389 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.9422 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 21.5660 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 19.5023 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 21.0378 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.7885 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.4573 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0116 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6076 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1323 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.2316 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1840 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.7243 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9551 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.6356 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.8980 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 29.0660 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 4.4680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 8.0437 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 41.1159 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.9037 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0380 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.1349 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.3870 -> Clearly above the moving-average trend level.

## TAILWINDS

### Pfizer Stock Rises: FDA Accepts LITFULO Application, Decision Expected in 2027
- Summary: Pfizer Stock Rises: FDA Accepts LITFULO Application, Decision Expected in 2027
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxOZzlrbHU0MWJkQmpORWlDR01CQUtTV1RaZlFMTkEweXF4cl81MnZEenB4NUFGUU9yX1VXQUxsNTFKTFQxOUZzUDcxNGRaa0ZVNGxSbmlqNjlxa2tBV1RQM1Ata1BLUDltZWhnSjZZSmhNeUlWZ2g0eGpfN1hIdkJrV0pxTjdDSDNWcHNLS2VaSXplVUxZZXRrWEI3N183d3FacTM1U0VsdVZIV2lYQkJhb1ZVLWVSVzlTWGRVMjBENVdTOUZvTVc5OEJXY0hUZDZ5VEJv?oc=5>

## HEADWINDS

### Pfizer (PFE) Stock Slides as Market Rises: Facts to Know Before You Trade
- Summary: Pfizer shares fell amid broader market gains, reflecting investor caution and potential earnings concerns.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQeWNHekdTbnVhMXJXcU1QZkc0dVVoZkpBY2I4cXpqcHF1dlVmZUxRRG9WS1Nvb19mSXN5c3lsNnJSaW9FVVJqdnBkRHVYUDl0eGpXRzIxSk9iZTloMjFVZzVQSGlSQnA3Z1BCeDZNRkFyWTN2cnFzZHY4em52NF8tcUc0WXgxeXFrekp6cEtpS05XaGc0M01za1NXZw?oc=5>

## CATALYSTS

### Will FDA Vitiligo Filing Change Pfizer (PFE) Stock Narrative
- Summary: Pfizer’s FDA filing for a vitiligo treatment could alter investor perception of its drug pipeline and market potential.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxONmE0M1d1WGM1T3NHcEZiOFItZTI4RHZvNkdfell5LXZSUVRFTWwyMkpZdVFOaDg4VDNLOU1ldHcyNFhhSmx0Tzd4Tk84TmJsUHFqN3ZTVnAtWFFMR1dDZEhwRFR0WTNHa0N0WDRva013NG44dnJucTBWb2FlajMyT0tiMUw1Qko0TlM2a2c5bUkwMVdocjVJUTNjeWh3N2pNS0JNdEZTbHdGekVNekpOdERHbXpWZDVMSm5WcExKTDJyeEh5TXl2WGdGQXM4a04z0gHWAUFVX3lxTE0tVy15N0w3emh4eWhzdzY3VW1pU0NRdHJYWXdELUd6QUhnMkpvNVFfejJHNkFYYnhsZThnMGdfbHVzS3F2aFZWdXc5NVFsNGc4eTZZYWxWdHFJcVZNX3F0dExKQnNmeFJMb0N3V3pTeFg5dUV0dU5tZF9fTDdWR0puUm1VNlJIUHlXTUV2YU95cUJEamR6VWJuR0xJYm9jZlo4TElkdmRud2I1cHJITDcwckxFMUdwMWtLNHBNS3JOZUxwc05NTzZiTGFrSTRDbnlYQlJpNHc?oc=5>

### Pfizer (PFE) Uses AI Gateway Backed By $24.7 Million Funding Round
- Summary: Pfizer secures $24.7M to develop an AI gateway, enhancing its digital health capabilities and product pipeline.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOLUM0ck5pcjV2NE5nZFNfWWpkb1NCRy1iUUZFVzgxeUpmUGthNm9DTEdMTHBvT2s3TVl3b21LMzRCckh6eUtZQXVJYl83SlpsV3FSMXBjTkRDTUhpN01kMWNmajI4ZTUtSFpleUQyN0FUWno2WEJWZ1VWYU5qNUpjZ2NxdGUyQlNhQkNPOGhuU2pEVThz?oc=5>

### The public can tune in as Pfizer discusses its 2027 financial outlook
- Summary: Pfizer will present its 2027 financial outlook, providing guidance on future earnings and strategic direction.
- Date: 2026-12-08 | Impact: medium | Horizon: long | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxQT2VUUi1Qb1VPQVdvaFFLNkFJRnVETDF6dW5RWUxSbm1wdDJULWJwdElwTnBkUWN5LVZvOUxKcUZwdmw4a3hyOTc0dlJMTXliTkw1cnZ3ZnoyeTlhaGhUcmVRTXk3bm01TXp1ZF9SZ1dmSWtYNzBMT1d6VE41TVNOX25rLUx4eHhRWWlYZWZsY1F1aXdWNHBpbUs1dW1OV3prci05TW5YZ0JkTi1hTlFhNm1wZ25INUdjcFVDTA?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PFE** | **41.12** | **1.82** | **8.47** | **-0.40** | **161,704,853,504.00 USD** | **19.50** |
| MRK | 141.91 | 7.80 | 13.37 | 4.70 | 349,843,030,016.00 USD | 50.77 |
| JNJ | 40.64 | 7.87 | 19.39 | 5.90 | 641,740,767,232.00 USD | 36.14 |
| LLY | 46.21 | 31.15 | 27.93 | 38.60 | 1,253,892,816,896.00 USD | 44.18 |

Peers fetched as_of: 2026-12-09; PFE reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 16,583,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,242,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/78003/000007800326000127/pfe-20260927.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi0wFBVV95cUxOZzlrbHU0MWJkQmpORWlDR01CQUtTV1RaZlFMTkEweXF4cl81MnZEenB4NUFGUU9yX1VXQUxsNTFKTFQxOUZzUDcxNGRaa0ZVNGxSbmlqNjlxa2tBV1RQM1Ata1BLUDltZWhnSjZZSmhNeUlWZ2g0eGpfN1hIdkJrV0pxTjdDSDNWcHNLS2VaSXplVUxZZXRrWEI3N183d3FacTM1U0VsdVZIV2lYQkJhb1ZVLWVSVzlTWGRVMjBENVdTOUZvTVc5OEJXY0hUZDZ5VEJv?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQeWNHekdTbnVhMXJXcU1QZkc0dVVoZkpBY2I4cXpqcHF1dlVmZUxRRG9WS1Nvb19mSXN5c3lsNnJSaW9FVVJqdnBkRHVYUDl0eGpXRzIxSk9iZTloMjFVZzVQSGlSQnA3Z1BCeDZNRkFyWTN2cnFzZHY4em52NF8tcUc0WXgxeXFrekp6cEtpS05XaGc0M01za1NXZw?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxONmE0M1d1WGM1T3NHcEZiOFItZTI4RHZvNkdfell5LXZSUVRFTWwyMkpZdVFOaDg4VDNLOU1ldHcyNFhhSmx0Tzd4Tk84TmJsUHFqN3ZTVnAtWFFMR1dDZEhwRFR0WTNHa0N0WDRva013NG44dnJucTBWb2FlajMyT0tiMUw1Qko0TlM2a2c5bUkwMVdocjVJUTNjeWh3N2pNS0JNdEZTbHdGekVNekpOdERHbXpWZDVMSm5WcExKTDJyeEh5TXl2WGdGQXM4a04z0gHWAUFVX3lxTE0tVy15N0w3emh4eWhzdzY3VW1pU0NRdHJYWXdELUd6QUhnMkpvNVFfejJHNkFYYnhsZThnMGdfbHVzS3F2aFZWdXc5NVFsNGc4eTZZYWxWdHFJcVZNX3F0dExKQnNmeFJMb0N3V3pTeFg5dUV0dU5tZF9fTDdWR0puUm1VNlJIUHlXTUV2YU95cUJEamR6VWJuR0xJYm9jZlo4TElkdmRud2I1cHJITDcwckxFMUdwMWtLNHBNS3JOZUxwc05NTzZiTGFrSTRDbnlYQlJpNHc?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOLUM0ck5pcjV2NE5nZFNfWWpkb1NCRy1iUUZFVzgxeUpmUGthNm9DTEdMTHBvT2s3TVl3b21LMzRCckh6eUtZQXVJYl83SlpsV3FSMXBjTkRDTUhpN01kMWNmajI4ZTUtSFpleUQyN0FUWno2WEJWZ1VWYU5qNUpjZ2NxdGUyQlNhQkNPOGhuU2pEVThz?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxQT2VUUi1Qb1VPQVdvaFFLNkFJRnVETDF6dW5RWUxSbm1wdDJULWJwdElwTnBkUWN5LVZvOUxKcUZwdmw4a3hyOTc0dlJMTXliTkw1cnZ3ZnoyeTlhaGhUcmVRTXk3bm01TXp1ZF9SZ1dmSWtYNzBMT1d6VE41TVNOX25rLUx4eHhRWWlYZWZsY1F1aXdWNHBpbUs1dW1OV3prci05TW5YZ0JkTi1hTlFhNm1wZ25INUdjcFVDTA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
