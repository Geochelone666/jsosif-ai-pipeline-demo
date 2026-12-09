# PFE Intelligence Report

- ticker: **PFE**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/PFE/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PFE/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:31:34.468583+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 3, 'ai': 2, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/PFE** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 8 named publishers; 0 exact duplicates; 11 HTTPS source links; largest publisher share 18.18%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 28.7300 |
| Return 1D (%) | -0.6570 |
| Return 1W (%) | 1.6272 |
| Return 1M (%) | -2.2457 |
| Return YTD (%) | 23.1086 |
| Return 1Y (%) | 18.9524 |
| Annualized volatility (%) | 21.0717 |
| Beta vs SPY | 0.1851 |
| Max drawdown (%) | -15.7243 |
| Sharpe (rf=0) | 0.9319 |
| Downside deviation (rf=0, %) | 13.8374 |
| Sortino (rf=0) | 1.4192 |
| Historical VaR 95% (1D, %) | 2.0116 |
| Historical ES 95% (1D, %) | 2.6076 |
| Correlation vs SPY | 0.1328 |
| Tracking error vs SPY (%) | 24.2513 |
| P/E (trailing) | 41.64 |
| P/B | 1.84 |
| EV/EBITDA | 8.55 |
| Revenue growth (%) | -0.40 |
| Forward P/E (estimate) | 9.73 |
| Gross margin (%) | 74.90 |
| Operating margin (%) | 29.07 |
| Return on equity (%) | 4.47 |
| Free cash flow yield (%) | 7.94 |
| MA50 | 28.6944 |
| Close vs MA50 (%) | 0.1241 |
| MA200 | 26.4059 |
| Close vs MA200 (%) | 8.8013 |
| RSI (14, Wilder) | 51.4326 |
| MACD (12,26) | -0.0412 |
| MACD signal (9) | -0.1025 |
| MACD histogram | 0.0613 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PFE': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 28.7300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.6570 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.6272 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.2457 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 23.1086 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 18.9524 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 21.0717 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.8374 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.4192 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0116 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6076 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1328 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.2513 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1851 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.7243 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9319 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.7317 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.8980 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 29.0660 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 4.4680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.9429 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 41.6377 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.4326 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0613 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.1241 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 8.8013 -> Clearly above the moving-average trend level.

## TAILWINDS

### Pfizer (PFE) Stock on Friday: Rises 1.91%, Up 1.2% in Five Sessions
- Summary: Pfizer (PFE) Stock on Friday: Rises 1.91%, Up 1.2% in Five Sessions
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPbDhFMGNsRWlmRFV6QmlQVmhQX0NPV0FzdjhwTkdGZ3U3OWVmN1QwYktTUjlXQnByT0Z6ZjhtNjRBVHU3SXRzWmRRLU9hQ0d3UzFhcXA2T2o0dlBQUHR4TjlNc2F1WUNORGZic3FUWmxjNjBIcUxqMktfSlU4dU0xS1BNTS0xRzA1V2hvODhCYWhXWlpwd0t6ZkNyc1RCTVpPaUE?oc=5>

### Pfizer Stock Rises: FDA Accepts LITFULO Application, Decision Expected in 2027
- Summary: Pfizer Stock Rises: FDA Accepts LITFULO Application, Decision Expected in 2027
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxOZzlrbHU0MWJkQmpORWlDR01CQUtTV1RaZlFMTkEweXF4cl81MnZEenB4NUFGUU9yX1VXQUxsNTFKTFQxOUZzUDcxNGRaa0ZVNGxSbmlqNjlxa2tBV1RQM1Ata1BLUDltZWhnSjZZSmhNeUlWZ2g0eGpfN1hIdkJrV0pxTjdDSDNWcHNLS2VaSXplVUxZZXRrWEI3N183d3FacTM1U0VsdVZIV2lYQkJhb1ZVLWVSVzlTWGRVMjBENVdTOUZvTVc5OEJXY0hUZDZ5VEJv?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Pfizer (PFE) earnings date: Dec 15, 2026
- Summary: Pfizer (PFE) earnings date: Dec 15, 2026
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiUEFVX3lxTE9VTkF1eTlHZjUzWTBERFlTZG1jN2RrOS1WZ2xxRUM0alM0bmY3eWtqTFdtaXBjUlV6di1ULV9PZi1WSGU3enNZa2JweHYyT0JC?oc=5>

### Will FDA Vitiligo Filing Change Pfizer (PFE) Stock Narrative
- Summary: Pfizer’s FDA filing for a vitiligo treatment could alter investor perception of its drug pipeline and market potential.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxONmE0M1d1WGM1T3NHcEZiOFItZTI4RHZvNkdfell5LXZSUVRFTWwyMkpZdVFOaDg4VDNLOU1ldHcyNFhhSmx0Tzd4Tk84TmJsUHFqN3ZTVnAtWFFMR1dDZEhwRFR0WTNHa0N0WDRva013NG44dnJucTBWb2FlajMyT0tiMUw1Qko0TlM2a2c5bUkwMVdocjVJUTNjeWh3N2pNS0JNdEZTbHdGekVNekpOdERHbXpWZDVMSm5WcExKTDJyeEh5TXl2WGdGQXM4a04z0gHWAUFVX3lxTE0tVy15N0w3emh4eWhzdzY3VW1pU0NRdHJYWXdELUd6QUhnMkpvNVFfejJHNkFYYnhsZThnMGdfbHVzS3F2aFZWdXc5NVFsNGc4eTZZYWxWdHFJcVZNX3F0dExKQnNmeFJMb0N3V3pTeFg5dUV0dU5tZF9fTDdWR0puUm1VNlJIUHlXTUV2YU95cUJEamR6VWJuR0xJYm9jZlo4TElkdmRud2I1cHJITDcwckxFMUdwMWtLNHBNS3JOZUxwc05NTzZiTGFrSTRDbnlYQlJpNHc?oc=5>

### Pfizer Invites Public to View and Listen to Webcast of December 15...
- Summary: Pfizer will hold a webcast on December 15 to discuss upcoming financial results and guidance.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPU1B4TDFackw0THBtX3EtV1VIQk9XcTNFR1VjYXlRNnlqZEFWZ0dfVEhfZ2pRWGp2SkVCdzRlMmNONFdFcGhyYnc0VjNGTndoeDBnbUZDaXVCSzk1VlJPTHFBZU5VY1VnZTlBbEVIaFE4V3VjbmV0REFQNjZnWW5JejhmS2VuZHluNHh5bkdnZHUwVlg4Y1llTHdQaGRtZw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PFE** | **41.64** | **1.84** | **8.55** | **-0.40** | **163,756,802,048.00 USD** | **18.95** |
| MRK | 143.85 | 7.90 | 13.53 | 4.70 | 354,625,617,920.00 USD | 49.68 |
| JNJ | 40.64 | 7.91 | 19.48 | 5.90 | 644,773,969,920.00 USD | 35.65 |
| LLY | 46.37 | 31.52 | 28.25 | 38.60 | 1,268,509,966,336.00 USD | 43.62 |

Peers fetched as_of: 2026-12-08; PFE reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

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

- https://news.google.com/rss/articles/CBMiogFBVV95cUxPbDhFMGNsRWlmRFV6QmlQVmhQX0NPV0FzdjhwTkdGZ3U3OWVmN1QwYktTUjlXQnByT0Z6ZjhtNjRBVHU3SXRzWmRRLU9hQ0d3UzFhcXA2T2o0dlBQUHR4TjlNc2F1WUNORGZic3FUWmxjNjBIcUxqMktfSlU4dU0xS1BNTS0xRzA1V2hvODhCYWhXWlpwd0t6ZkNyc1RCTVpPaUE?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxOZzlrbHU0MWJkQmpORWlDR01CQUtTV1RaZlFMTkEweXF4cl81MnZEenB4NUFGUU9yX1VXQUxsNTFKTFQxOUZzUDcxNGRaa0ZVNGxSbmlqNjlxa2tBV1RQM1Ata1BLUDltZWhnSjZZSmhNeUlWZ2g0eGpfN1hIdkJrV0pxTjdDSDNWcHNLS2VaSXplVUxZZXRrWEI3N183d3FacTM1U0VsdVZIV2lYQkJhb1ZVLWVSVzlTWGRVMjBENVdTOUZvTVc5OEJXY0hUZDZ5VEJv?oc=5
- https://news.google.com/rss/articles/CBMiUEFVX3lxTE9VTkF1eTlHZjUzWTBERFlTZG1jN2RrOS1WZ2xxRUM0alM0bmY3eWtqTFdtaXBjUlV6di1ULV9PZi1WSGU3enNZa2JweHYyT0JC?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxONmE0M1d1WGM1T3NHcEZiOFItZTI4RHZvNkdfell5LXZSUVRFTWwyMkpZdVFOaDg4VDNLOU1ldHcyNFhhSmx0Tzd4Tk84TmJsUHFqN3ZTVnAtWFFMR1dDZEhwRFR0WTNHa0N0WDRva013NG44dnJucTBWb2FlajMyT0tiMUw1Qko0TlM2a2c5bUkwMVdocjVJUTNjeWh3N2pNS0JNdEZTbHdGekVNekpOdERHbXpWZDVMSm5WcExKTDJyeEh5TXl2WGdGQXM4a04z0gHWAUFVX3lxTE0tVy15N0w3emh4eWhzdzY3VW1pU0NRdHJYWXdELUd6QUhnMkpvNVFfejJHNkFYYnhsZThnMGdfbHVzS3F2aFZWdXc5NVFsNGc4eTZZYWxWdHFJcVZNX3F0dExKQnNmeFJMb0N3V3pTeFg5dUV0dU5tZF9fTDdWR0puUm1VNlJIUHlXTUV2YU95cUJEamR6VWJuR0xJYm9jZlo4TElkdmRud2I1cHJITDcwckxFMUdwMWtLNHBNS3JOZUxwc05NTzZiTGFrSTRDbnlYQlJpNHc?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPU1B4TDFackw0THBtX3EtV1VIQk9XcTNFR1VjYXlRNnlqZEFWZ0dfVEhfZ2pRWGp2SkVCdzRlMmNONFdFcGhyYnc0VjNGTndoeDBnbUZDaXVCSzk1VlJPTHFBZU5VY1VnZTlBbEVIaFE4V3VjbmV0REFQNjZnWW5JejhmS2VuZHluNHh5bkdnZHUwVlg4Y1llTHdQaGRtZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
