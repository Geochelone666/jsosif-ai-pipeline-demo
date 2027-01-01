# T Intelligence Report

- ticker: **T**
- Report as_of: **2026-12-31**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/T/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/T/key-statistics/
- AI analysis snapshot as_of: **2026-12-31**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-01T05:26:43.105598+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 2, 'ai': 8, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261231T045607Z-fd6afa06/T** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **6**; {'directional_claim_without_event_type': 6}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 9 named publishers; 4 exact duplicates; 15 HTTPS source links; largest publisher share 26.67%; oldest publication 2026-12-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 24.2700 |
| Return 1D (%) | 0.2478 |
| Return 1W (%) | -0.6956 |
| Return 1M (%) | 5.0649 |
| Return YTD (%) | 2.3671 |
| Return 1Y (%) | 2.3671 |
| Annualized volatility (%) | 29.1055 |
| Beta vs SPY | -0.2357 |
| Max drawdown (%) | -28.8854 |
| Sharpe (rf=0) | 0.2275 |
| Downside deviation (rf=0, %) | 21.9696 |
| Sortino (rf=0) | 0.3014 |
| Historical VaR 95% (1D, %) | 2.8546 |
| Historical ES 95% (1D, %) | 4.6484 |
| Correlation vs SPY | -0.1287 |
| Tracking error vs SPY (%) | 34.9075 |
| P/E (trailing) | 12.98 |
| P/B | 1.54 |
| EV/EBITDA | 7.65 |
| Revenue growth (%) | 5.30 |
| Forward P/E (estimate) | 9.35 |
| Gross margin (%) | 59.74 |
| Operating margin (%) | 22.59 |
| Return on equity (%) | 11.61 |
| Free cash flow yield (%) | 7.32 |
| MA50 | 22.5214 |
| Close vs MA50 (%) | 7.7642 |
| MA200 | 23.7800 |
| Close vs MA200 (%) | 2.0608 |
| RSI (14, Wilder) | 66.7582 |
| MACD (12,26) | 0.4845 |
| MACD signal (9) | 0.3612 |
| MACD histogram | 0.1233 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'T': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 24.2700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.2478 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.6956 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.0649 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 2.3671 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 2.3671 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 29.1055 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9696 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3014 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8546 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.6484 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1287 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.9075 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.2357 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8854 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2275 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.3544 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 59.7420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 22.5930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.6130 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.3163 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.9786 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 66.7582 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1233 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 7.7642 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.0608 -> Slightly above the moving-average trend level.

## TAILWINDS

### What Is AT&T Stock’s Biggest Opportunity Now?
- Summary: Explores potential growth drivers for AT&T stock, highlighting opportunities for investors.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOcVZVMDZHVGxqUERqbmYtUjZwUG4yZV9Oc2VFOFdXdVFQOWlvS29ONUZCUWpNOFlIM09OVEwwa1phWExuMmhCTi1wREN6RF9ISkFVUi1CNFRidF9BR3J4TU81Q01mTExWS2lTWW02dHd6NFN5TlE3N3QyZC1pVkRDQWNBX3FqaEtaRTFlQ2pzTnV2SWNpQ2VPWmtzbFZGZTRJX1BnZw?oc=5>

### AT&T Stock Needs 43 Cents by New Year’s Eve to Avoid a Losing Year
- Summary: AT&T stock must rise 43 cents by New Year’s Eve to prevent a yearly loss.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxNd2dDaUdubmc5TV9yUlEwdjJfQWJjZmFYNGFJd3pGLW0xMjU0bURMQzZFNHpqT2s1eXN2X3d5V1hYU1lxeThSVUZJcFY4NHZRLU1KYXdoQlJMNHAta3FvOVcyMjQ1aDk0cnBIWDFXYXRmaWNuQzA5RVlaRjZ6VXlCRGwyS3FUZng2WC1CWFczeVV1VWUtWUxTeThRa3FfZHFwWWM0WTYyMFBNOHdB?oc=5>

### Her Father Gave Her $6,626 of AT&T Stock Between 1955 and 1962. She Reinvested the Dividends and Kept Every Spinoff. By 1999 She Had 10 Stocks Worth More Than $1 Million
- Summary: Long-term AT&T stock investment grew to over $1M by 1999 through dividends and spinoffs.
- Date: 2026-12-28 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugJBVV95cUxOYlZBMkZTS25NYTV2ZjZPRk9YWGtqbzRCX3JRdVJUWGpvU1Y4alRnWXRZdE02el9KZFhkQThVN3VBTkFSU25JSWNkenA2NWs5a184bjBlMGRjSWJoMW9vWC04OHlGR2ZGRTlDLV9UOVFBNlRIVVdLWUdUdVhHWER6ZHRoQnlrUUJTc2NSb1dKZDYyNER6ZVdybFpQUlBvUW9hYXFXOVpqV2FrZEpHOHpHOE9GdE1Xdk45bjhCcDZ1dWpKQ01xUmRERFh6R0RwTEdUTjZQcTdMQ2gyNVpZVWxCZmxSV0tmZUZQRzhXd21lTnBsNlhpWk1zX1JPSFdIalJkUkJNTnBNa2hlV1ZMNy1pV3UtT0xPanF3YUxKYzRvc0I4cWZxWlk4SVQyLU9DMVpPWkxrZS1rc0dQQQ?oc=5>

### Is AT&T Stock Stronger Than It Looks?
- Summary: Questioning the true strength of AT&T stock performance.
- Date: 2026-12-28 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPR2g5bE9kVHh4QTJXaWlkb2pOSDlhVG05SlFnSTAtdjgyVHYxXzI2NUhDSlQwUHBVUkJpWVY3cnJkaEc4elRkVWhScTJ6cVdiYWZ3a3N1eWh3UnhsRzFUME5XLUE4ajg1alB2YnpPMXlPWTZYQU04WTZpUy12bzBtZnBSMzBxX3ZVckZTa1JwSVI?oc=5>

### Want $2,000 a Month In Passive Income? Here’s How Much AT&T Stock It Takes
- Summary: Calculates AT&T shares needed for $2,000 monthly passive income.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxOOVZYSjNpR1JhVDlYNGFIX3Q4bnlyUUFOVW5ZMzlXa1hjNGxXMXJ0Zl9iNmFjT2lzQWQ4cFFNM0dMOWlEMFVsSmd5ZXZ5WDlROFdWUjZZYVpYOWdvUjdVeVI1VF9CbGhhdktmMDFJUWhLWTdMU0UyWkFvbUpRTFdvTjZvRVpmYmVRWFBZVU1WSjgwY1VnanQ2Nko2Q3p4SzhJeG5WVjdNRmdnRUk2ZVdpamszTQ?oc=5>

### Better Dividend Stock: AT&T vs. Chevron
- Summary: Compares dividend yields of AT&T and Chevron.
- Date: 2026-12-31 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMib0FVX3lxTE11bTlUdlZQb3ktWUYtX044NE0zaFJ3eXFLYTlJdHRibUxhWVN0bHVsdG9QOFZjcTJEaGw4VWVrZ2tRNE85bEpJSWdSS19Xbm5jX1U3TVJXX2RQVEtvbjh3UXI5SEQxekJxdFhBeXhJMA?oc=5>

## HEADWINDS

### AT&T (T) Stock Looks Reasonable After Security Costs Come Into View
- Summary: Security costs increase, negatively affecting stock outlook.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE1NeEFaZnpwTFNHZXJMdjdCT096anpENkpEdGQ0Ukc1U0FpZjhNUE5vbWlzU0hNenA3RnZJOGpEVHZaVWt2bm9mSmZ1bVoxUVZob0dlQWxuVmo?oc=5>

### AT&T (T) Registers a Bigger Fall Than the Market: Important Facts to Note
- Summary: Stock decline exceeds market, indicating negative performance.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOSlEyTFZNbXhYSkU0LUktQ1dNTnl2MDJIb2pDT3FtYzVqeFh5WVA0LTN2WFBXNWlNbmkxVjl1Tnk2aUtWS042cGRITEJidkhvaUVDNGM4aDd5UW5ITS1VWFNmZE5ybnBCdWwwRUZqa3l1eGNMMlNCTVFzWjNTclRxRUxGVVM0OG1vZmozMTR0dl9rNTN2?oc=5>

## CATALYSTS

### AT&T (T) Stock Looks Like A Bargain On Earnings
- Summary: AT&T (T) Stock Looks Like A Bargain On Earnings
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNOWRDME02ZUZNU280dGFNb21qMDVKYkE3ZVFUZ2tEdUEtQXhaWFdYSV85TEJ1d3hOSVhkZm5DNmlHSWJEaEJUX3Jpd1NPY1RkZ1B4TC1YaldVUDVRb1NVb3UyVjVRc1NuN0JvQjE2M1ZFVldJR0FiSWlmdHNydXhlbk5mdmF4NzE5a19UMHVyclZ5UQ?oc=5>

### AT&T $177M Breach Deal: No Stock Move Confirmed
- Summary: AT&T $177M Breach Deal: No Stock Move Confirmed
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOb1RHOG1SYXFUd1B5bnNOZUd5cU9GSUhaM3VjYXZRTUxFR1BjTWtNWk9DZG9ZcUpsRDR2WXZOc1Q3UUJMdWRvVVlqMnhUcDdWazNEMW1PM01LcW9nZndSX1BKcXNvdF9nejVzWVRZNjFsY3l2V3ltQXQ4eWkzM1U1SHFEVXpzem5tUURMckdpbHI0Snd2THFpeHkxWlA1a0pacm53?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **T** | **12.98** | **1.54** | **7.65** | **5.30** | **163,494,215,680.00 USD** | **2.37** |
| VZ | 13.05 | 2.00 | 7.76 | 1.50 | 212,037,648,384.00 USD | 33.97 |
| TMUS | 16.28 | 3.19 | 8.26 | 7.40 | 178,821,103,616.00 USD | -14.92 |
| BCE | 11.24 | 1.29 | 7.27 | 2.20 | 19,182,055,424.00 USD | -8.93 |

Peers fetched as_of: 2026-12-31; T reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-31

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 32,322,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 891,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/732717/000073271726000372/t-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMipAFBVV95cUxOcVZVMDZHVGxqUERqbmYtUjZwUG4yZV9Oc2VFOFdXdVFQOWlvS29ONUZCUWpNOFlIM09OVEwwa1phWExuMmhCTi1wREN6RF9ISkFVUi1CNFRidF9BR3J4TU81Q01mTExWS2lTWW02dHd6NFN5TlE3N3QyZC1pVkRDQWNBX3FqaEtaRTFlQ2pzTnV2SWNpQ2VPWmtzbFZGZTRJX1BnZw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNd2dDaUdubmc5TV9yUlEwdjJfQWJjZmFYNGFJd3pGLW0xMjU0bURMQzZFNHpqT2s1eXN2X3d5V1hYU1lxeThSVUZJcFY4NHZRLU1KYXdoQlJMNHAta3FvOVcyMjQ1aDk0cnBIWDFXYXRmaWNuQzA5RVlaRjZ6VXlCRGwyS3FUZng2WC1CWFczeVV1VWUtWUxTeThRa3FfZHFwWWM0WTYyMFBNOHdB?oc=5
- https://news.google.com/rss/articles/CBMidEFVX3lxTE0xZGJwRFdZcmdmZktEbFBZSU1ueVRNNGRPNVVqanFsVGVNM3ZuMnZTT052UVFOSjZPTEttNzJtREV6RG9vMDljcVpwNGY0V1M4b1ZJMVN3YnpZY3Q1SWpvVDRrTXdEM1F6T2lMX1BwNGp6aXhT?oc=5
- https://news.google.com/rss/articles/CBMiugJBVV95cUxOYlZBMkZTS25NYTV2ZjZPRk9YWGtqbzRCX3JRdVJUWGpvU1Y4alRnWXRZdE02el9KZFhkQThVN3VBTkFSU25JSWNkenA2NWs5a184bjBlMGRjSWJoMW9vWC04OHlGR2ZGRTlDLV9UOVFBNlRIVVdLWUdUdVhHWER6ZHRoQnlrUUJTc2NSb1dKZDYyNER6ZVdybFpQUlBvUW9hYXFXOVpqV2FrZEpHOHpHOE9GdE1Xdk45bjhCcDZ1dWpKQ01xUmRERFh6R0RwTEdUTjZQcTdMQ2gyNVpZVWxCZmxSV0tmZUZQRzhXd21lTnBsNlhpWk1zX1JPSFdIalJkUkJNTnBNa2hlV1ZMNy1pV3UtT0xPanF3YUxKYzRvc0I4cWZxWlk4SVQyLU9DMVpPWkxrZS1rc0dQQQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOMmI2SmlFT3pZc1VxUFlZckQ0RjFCbGVTT29WdVNRN2tRd1l5SVBrY1l0YzlrRnN1UGMzNUVJeUxyMnpqa0Z5YWpjZmFMbEtKcnY1THRCNjJrWTBaSWhjWGJUUXpJVUl4cFB0TkhKN3VudjBwRUE0UGh5RjNjeUtqQVhqc085YlpvN3BkUEZIbw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPR2g5bE9kVHh4QTJXaWlkb2pOSDlhVG05SlFnSTAtdjgyVHYxXzI2NUhDSlQwUHBVUkJpWVY3cnJkaEc4elRkVWhScTJ6cVdiYWZ3a3N1eWh3UnhsRzFUME5XLUE4ajg1alB2YnpPMXlPWTZYQU04WTZpUy12bzBtZnBSMzBxX3ZVckZTa1JwSVI?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxOOVZYSjNpR1JhVDlYNGFIX3Q4bnlyUUFOVW5ZMzlXa1hjNGxXMXJ0Zl9iNmFjT2lzQWQ4cFFNM0dMOWlEMFVsSmd5ZXZ5WDlROFdWUjZZYVpYOWdvUjdVeVI1VF9CbGhhdktmMDFJUWhLWTdMU0UyWkFvbUpRTFdvTjZvRVpmYmVRWFBZVU1WSjgwY1VnanQ2Nko2Q3p4SzhJeG5WVjdNRmdnRUk2ZVdpamszTQ?oc=5
- https://news.google.com/rss/articles/CBMi5gFBVV95cUxPWGNrUnM2dGUxblhDaGIwbVRmYlRsZ3UxLXYyNDhmVEFhZFhWMDBuVUwyX3JndnVhT0lmVmFLR1VjUnVWOUxWaUpmOVVYcDl5SUM4a2lELWZrX3F6aFNuQk1NeHdhWHlxeEF4Z0MxVjNWanZHVFJVT2tab254ZWpJbzVZQ0tZODRObHZuY3dVNHNZazdoelVrNFhoSVQtVE1RUHFQTmFmMVFUTjhlVjFWdU9vOEM5NEI1bEtUNURxc0NacHdTSS1zSldiRFRxdGJDUEVWbERxT1ZYeGpVVnotd2Zwd3d4UQ?oc=5
- https://news.google.com/rss/articles/CBMib0FVX3lxTE11bTlUdlZQb3ktWUYtX044NE0zaFJ3eXFLYTlJdHRibUxhWVN0bHVsdG9QOFZjcTJEaGw4VWVrZ2tRNE85bEpJSWdSS19Xbm5jX1U3TVJXX2RQVEtvbjh3UXI5SEQxekJxdFhBeXhJMA?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE1NeEFaZnpwTFNHZXJMdjdCT096anpENkpEdGQ0Ukc1U0FpZjhNUE5vbWlzU0hNenA3RnZJOGpEVHZaVWt2bm9mSmZ1bVoxUVZob0dlQWxuVmo?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxNaVl3eEhvQmFhc2ZiTkdpandReU9SNUo4dDF2QnZfbERoYkNYR2Y3Vm1jZjRpU3J3TU9qbGN0ZUJMTGZ0eVlaWFRKTThFVE9rZ3NzZGNBTHY2a1EzcEdrWGxVTy1TTFMyR2VmbDhoTUhTcjBtU0JoVEl3U1hYYkRfaWdxNmJEVWlxcGVXRS1PZXRZSWU2bGZ5d3h5eHhxUHVfWEZxYXNtWXR3ZC0wSkU2WFFHOEYxUdIBuwFBVV95cUxPTWdqNUktcHdjaTY2VlF0d1h3dmxDcFBQeXVMcFJyNXg3aUFEMHVWTEVjd0VrUklvQ2oxZldnbi1WOGc3N2otN0VBZ2RUUU5vRkdKajd5bmluaUR2WS1SM0FOd1ByQl9acXM4Tl9oaG9MQ3FBU3lBT2xkd2RFSURMVDVxMG1CNXNSMGl1Y1pOZm4tSVdQMGZSa2czeklSWk1USDdWdlZwNXdmTDRIUnFUR1g3TFY3alROTnJz?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOSlEyTFZNbXhYSkU0LUktQ1dNTnl2MDJIb2pDT3FtYzVqeFh5WVA0LTN2WFBXNWlNbmkxVjl1Tnk2aUtWS042cGRITEJidkhvaUVDNGM4aDd5UW5ITS1VWFNmZE5ybnBCdWwwRUZqa3l1eGNMMlNCTVFzWjNTclRxRUxGVVM0OG1vZmozMTR0dl9rNTN2?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNOWRDME02ZUZNU280dGFNb21qMDVKYkE3ZVFUZ2tEdUEtQXhaWFdYSV85TEJ1d3hOSVhkZm5DNmlHSWJEaEJUX3Jpd1NPY1RkZ1B4TC1YaldVUDVRb1NVb3UyVjVRc1NuN0JvQjE2M1ZFVldJR0FiSWlmdHNydXhlbk5mdmF4NzE5a19UMHVyclZ5UQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOb1RHOG1SYXFUd1B5bnNOZUd5cU9GSUhaM3VjYXZRTUxFR1BjTWtNWk9DZG9ZcUpsRDR2WXZOc1Q3UUJMdWRvVVlqMnhUcDdWazNEMW1PM01LcW9nZndSX1BKcXNvdF9nejVzWVRZNjFsY3l2V3ltQXQ4eWkzM1U1SHFEVXpzem5tUURMckdpbHI0Snd2THFpeHkxWlA1a0pacm53?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
