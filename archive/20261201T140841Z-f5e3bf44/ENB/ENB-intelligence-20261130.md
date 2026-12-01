# ENB Intelligence Report

- ticker: **ENB**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/ENB/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ENB/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:20:31.875051+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 5, 'ai': 7, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/ENB** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 10 named publishers; 1 exact duplicates; 18 HTTPS source links; largest publisher share 22.22%; oldest publication 2026-11-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 47.5100 |
| Return 1D (%) | 1.0206 |
| Return 1W (%) | 4.7168 |
| Return 1M (%) | -2.5654 |
| Return YTD (%) | 4.8272 |
| Return 1Y (%) | 2.7857 |
| Annualized volatility (%) | 18.3655 |
| Beta vs SPY | -0.0830 |
| Max drawdown (%) | -19.8462 |
| Sharpe (rf=0) | 0.2300 |
| Downside deviation (rf=0, %) | 12.9814 |
| Sortino (rf=0) | 0.3253 |
| Historical VaR 95% (1D, %) | 1.8097 |
| Historical ES 95% (1D, %) | 2.5127 |
| Correlation vs SPY | -0.0679 |
| Tracking error vs SPY (%) | 24.5062 |
| P/E (trailing) | 22.95 |
| P/B | 2.45 |
| EV/EBITDA | 13.09 |
| Revenue growth (%) | 44.00 |
| Forward P/E (estimate) | 21.39 |
| Gross margin (%) | 30.20 |
| Operating margin (%) | 12.82 |
| Return on equity (%) | 9.85 |
| Free cash flow yield (%) | N/A |
| MA50 | 46.8454 |
| Close vs MA50 (%) | 1.4186 |
| MA200 | 50.6910 |
| Close vs MA200 (%) | -6.2752 |
| RSI (14, Wilder) | 54.8688 |
| MACD (12,26) | -0.1594 |
| MACD signal (9) | -0.1928 |
| MACD histogram | 0.0334 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ENB': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 47.5100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.0206 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.7168 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.5654 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 4.8272 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 2.7857 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 18.3655 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 12.9814 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3253 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8097 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.5127 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0679 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5062 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0830 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.8462 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2300 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.3942 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 30.1950 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 12.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.8490 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.9517 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.8688 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0334 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.4186 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.2752 -> Clearly below the moving-average trend level.

## TAILWINDS

### Enbridge stock rises as buyer demand builds amid C$1.5 billion Line 3 stake sale talks
- Summary: Enbridge stock rises as buyer demand builds amid C$1.5 billion Line 3 stake sale talks
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQMHh6RkFtaDBfWUZrUVdXZlhlOEhKaTUyVUllVHdRdUhnWkQ4U2o3LXVlZlB3VEFod1laTmNybWNyV05JSHdoMWtNMjd2ZGZEalhRZnBLb0ctWjhVUXJsWlh2ZGVJSnFnLU5GV2MwR2d3cEVDbm1yeEFQVWJfMVN6N0JXN2NTQmVQRTk0V3g4cEpSS044?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Enbridge sees large fund acquisition: ENB remains range-bound
- Summary: Enbridge sees large fund acquisition: ENB remains range-bound
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPS0FoRnJaaGtLakkxeTNhYTRQNjU1VC1VanpYYlRmWnlpNzZWNEtER05GR1BOR1VHMXJUNTRmczFPaTNBTEJZM1ZYM04zb0oyWE5mNEFjUmZPZ01xWlIzcjdlN0dJY2NXMVIyUEdkLUhPX1NBREtRU3pRbm80bVU4eVFlSWYtOWVtTjZWd0tycVMtWDg?oc=5>

### Enbridge in talks for C$1.5B pipeline deal with indigenous communities- report (ENB:NYSE)
- Summary: Enbridge in talks for C$1.5B pipeline deal with indigenous communities- report (ENB:NYSE)
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxOdmhESDhiblBaUmxaanpMaG80VnkwQ0t6NDl3VnBtdVI1ejBuYWw5TjdLSllJQ01sV2Q0bFczQXdDSU5jcktwRFdpdGpndzhLdkY3cnlmbUN2Q2JvUURJTFlTSmhaSDM2NUw3VDRJQ0QwdlNwckV6bWE0b0RZZnJla2JwQ3E5aGc3R0d2OVhaVnZkOE9PWFoyVTdmVkRMZmtQNGdPSXNnRjg4am5manJ2N0VoWWk?oc=5>

### Enbridge reaffirms 2026 guidance and raises dividend: ENB tests C$65.94 resistance
- Summary: Enbridge reaffirms 2026 guidance and raises dividend: ENB tests C$65.94 resistance
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQaTRha1ljQjNDVHRGQkVwdDJ2bTVLeG11clk5cE4za2E5V284c3ZzWUpQWlc0cUtvRnRwTDFkYlFCYURkOFFyVU1Lc1hCTk5aZ2tIcnZOY2R1amJhTko0SDFGUFBOcjdKXzBxNTJtZWx4eWpWdHJUTm8yWHZ0dlAxc2w0bUVDdXJVQ2pNaUtPRU5KV2Nza0E?oc=5>

### Enbridge Inc $ENB Stock Bought by Goldman Sachs Group Inc.
- Summary: Enbridge Inc $ENB Stock Bought by Goldman Sachs Group Inc.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNOUF0dzRocXNTSnhTN1J1bV92T3JQdkp4ejExbkNIcl9LRklZZUZvLXpFMmMzV2dmQTR1aUREeW5DclA3SEt2N19Gd19NZE5nemUxR1YzQUxIdUZETGNJQ1FZTG8zNzNYNzlJNkNUdUJudWRTeWVfZ085ek4yM3cybkhaTG9uTWNUUEdUOFB5MGlIT3QwV1cwbldCM2x3QTJlTkdaTktpV0pJeWJXSEV6NUZqUWNSemtL?oc=5>

### Enbridge: Yield Is Very Attractive, But Performance Is Underwhelming (NYSE:ENB)
- Summary: Analyst notes attractive dividend yield but weak performance, suggesting cautious investment.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQWENkQ3JydFBJb2JlejRXUFhHYjRzRjdBczRzSWdfU1NEVENHQkVXNzllczNKN1ZodXptakZiZnZxa0I4OU5oVWpGendfai1tT2Z3OTBqSzdlU2xKQzBObzIwVXY5NzdNTm5LSmJwWU5xRkY4S3JYT3JsY3VrQUZMMzhLdFliWkVjSDRqTWctcUNYaDU0SUE3LUthaG9SQm1xUmYyVkFOYmFkdUk?oc=5>

### Enbridge Inc. and Westcoast Energy Inc. Announce Debt Exchange Proposal
- Summary: Enbridge and Westcoast Energy propose exchanging debt, potentially altering capital structure.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOSFBkUVgtQUVRN1ZKbmEtR1dYdFJ0ck5fZ05CLVVmUVJvUkFtaDFUZTg5bTJWbllUdHNvUTVHWHlXRVpYSnctQnBlZkhkOFFFWjlPdXpNY2xIQndlV29vTFltYmFRMUItdTNPNmNOOHZRLUdVbHJoUkR2WmJBcDNnbTNFSFdsVnllenZRSXJzYmM0UU1ubDhCUWh0MlVZLTRXdEpPX0gwX202SGMx?oc=5>

### Enbridge Inc (ENB) is Attracting Investor Attention: Here is What You Should Know
- Summary: Investor attention noted, indicating market interest.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOQzZLd2M0M2tPcHh6aDUtWXhiRkxUMml5TTRHempES2NHR05SNWpHMXZBRTBSemZEZTFEQTZwWk1BVExyLUJMa29jY2hnU2o1cVBwQmU4U0h3Rk5zdmFSMnl1VUhBVWtZdmdmb001TVg2UlhXazNlNk1QZkxiN3hoR0p0S3ZKN3k5d3NaZ2otMEpaZ3Vlemd0MU1BTENlRVV4VW1r?oc=5>

### Will Enbridge stock break higher as consolidation holds near C$72.58 resistance?
- Summary: Speculation on stock price movement near resistance level.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNVGp0bGNRVXIyemhzQXM1MFJZVkNVWkxqQWJjYjVEek9za1J5ajEycW4xX0xyaGdwZ1FCdDJVZU1naHZGZmROR25GVVpCR2Zlb2pKbVZWaUFmdUVvT3ZKcHBGU2ltbExHOV9IdXo5cVhKN0ZXcnZ0VFRieXRPQ2NtVWVPWlNZVEg2U09VS1NRYVladEJm?oc=5>

## RISKS

### Enbridge stock could be at risk of falling to $61.5 despite strong revenue growth
- Summary: Enbridge shares may drop to $61.5 amid strong revenue growth.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxQTS1lSTJlSlgwanBmSkVZaDZ6ekRCdU04YjVXNE5vUnR1VENzRmZUOFZ5WjM4Und3c1RpZUdjZExhVkEwTWFYTEM3WWo5SDFIZk5NZVkzbXd3eDgwWXJoRGdHYVNLVFUyWEpIdGhXWk1VTzFZWHFHbnFyZ2FKYldnOF9QdmJmUjBjYW02R2VOaDFaaVJWaW9RMmdfaTY5QmotZG5IT1BPUWRETmN5ckE3d094dkYxM0dnV29qQWdkYVN6dGhGekFYVlEwaWZrLW9JZ0hZeFNYR1JpNkpQZGZtaEYzNVdHTGtQLUdIZw?oc=5>

### Westcoast noteholders could swap their debt for Enbridge notes on the same terms
- Summary: Potential debt swap could bind holders, creating risk for Enbridge.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPM1NJcmJBMWRZMlB6X3FEQUVnekpWa0N4c3ZzMHBDdG5ybGlySm1NRmp1WjlGQURIZnNYeDFBQ0l6ZU5nNEQ1TE5fLVc3VHUtTlQ2QVBJUmIwRXl1SEhFLXFYdkZFamxjR3dPRGg3RFFsTGJfNkFhWUwxOEJVanM5aG5ZaWZLUS1ZT1JaY3ZiSDJIdzdHUktDVTFic0UwSFF6NHJhUDliVWkzODZwLVdMTXMzYjI?oc=5>

### If the swap into Enbridge (ENB) notes takes effect, even holders who don’t consent would be bound.
- Summary: Non-consensual binding of holders if swap occurs, increasing risk.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPNGQtQUdocHJBaXlVN0JfcE5XcXNEV3BVMVJkd0VKTXVZNDg1NzIyTTQ5SS1hR0E3VVU1Yk0ySGp2ZHFISjNydF9oUU5RUmVuSnBtaGFDWnlyQ21WUHJRR1Z4N3AySUhPQzNBdVY4NldhdkpaRHJEV2FtNTFnOUVfdi11Q3p0cl83UXY5T2ZNM1Q?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ENB** | **22.95** | **2.45** | **13.09** | **44.00** | **105,894,469,632.00 USD** | **2.79** |
| TRP.TO | 25.41 | 3.75 | 16.72 | 8.80 | 95,842,557,952.00 CAD | 26.93 |
| KMI | 19.74 | 2.25 | 13.67 | 9.30 | 71,242,334,208.00 USD | 21.47 |
| EPD | 12.08 | 2.59 | 10.73 | 49.30 | 78,694,514,688.00 USD | 18.32 |

Peers fetched as_of: 2026-11-30; ENB reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-06
- Next expected earnings: 2027-02-12 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-06
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/895728/000119312526450714/enb-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilAFBVV95cUxQMHh6RkFtaDBfWUZrUVdXZlhlOEhKaTUyVUllVHdRdUhnWkQ4U2o3LXVlZlB3VEFod1laTmNybWNyV05JSHdoMWtNMjd2ZGZEalhRZnBLb0ctWjhVUXJsWlh2ZGVJSnFnLU5GV2MwR2d3cEVDbm1yeEFQVWJfMVN6N0JXN2NTQmVQRTk0V3g4cEpSS044?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPS0FoRnJaaGtLakkxeTNhYTRQNjU1VC1VanpYYlRmWnlpNzZWNEtER05GR1BOR1VHMXJUNTRmczFPaTNBTEJZM1ZYM04zb0oyWE5mNEFjUmZPZ01xWlIzcjdlN0dJY2NXMVIyUEdkLUhPX1NBREtRU3pRbm80bVU4eVFlSWYtOWVtTjZWd0tycVMtWDg?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxOdmhESDhiblBaUmxaanpMaG80VnkwQ0t6NDl3VnBtdVI1ejBuYWw5TjdLSllJQ01sV2Q0bFczQXdDSU5jcktwRFdpdGpndzhLdkY3cnlmbUN2Q2JvUURJTFlTSmhaSDM2NUw3VDRJQ0QwdlNwckV6bWE0b0RZZnJla2JwQ3E5aGc3R0d2OVhaVnZkOE9PWFoyVTdmVkRMZmtQNGdPSXNnRjg4am5manJ2N0VoWWk?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQaTRha1ljQjNDVHRGQkVwdDJ2bTVLeG11clk5cE4za2E5V284c3ZzWUpQWlc0cUtvRnRwTDFkYlFCYURkOFFyVU1Lc1hCTk5aZ2tIcnZOY2R1amJhTko0SDFGUFBOcjdKXzBxNTJtZWx4eWpWdHJUTm8yWHZ0dlAxc2w0bUVDdXJVQ2pNaUtPRU5KV2Nza0E?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNOUF0dzRocXNTSnhTN1J1bV92T3JQdkp4ejExbkNIcl9LRklZZUZvLXpFMmMzV2dmQTR1aUREeW5DclA3SEt2N19Gd19NZE5nemUxR1YzQUxIdUZETGNJQ1FZTG8zNzNYNzlJNkNUdUJudWRTeWVfZ085ek4yM3cybkhaTG9uTWNUUEdUOFB5MGlIT3QwV1cwbldCM2x3QTJlTkdaTktpV0pJeWJXSEV6NUZqUWNSemtL?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQWENkQ3JydFBJb2JlejRXUFhHYjRzRjdBczRzSWdfU1NEVENHQkVXNzllczNKN1ZodXptakZiZnZxa0I4OU5oVWpGendfai1tT2Z3OTBqSzdlU2xKQzBObzIwVXY5NzdNTm5LSmJwWU5xRkY4S3JYT3JsY3VrQUZMMzhLdFliWkVjSDRqTWctcUNYaDU0SUE3LUthaG9SQm1xUmYyVkFOYmFkdUk?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOSFBkUVgtQUVRN1ZKbmEtR1dYdFJ0ck5fZ05CLVVmUVJvUkFtaDFUZTg5bTJWbllUdHNvUTVHWHlXRVpYSnctQnBlZkhkOFFFWjlPdXpNY2xIQndlV29vTFltYmFRMUItdTNPNmNOOHZRLUdVbHJoUkR2WmJBcDNnbTNFSFdsVnllenZRSXJzYmM0UU1ubDhCUWh0MlVZLTRXdEpPX0gwX202SGMx?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQZzQ1dllRcnV6RG1namlWckRkSk5acTRQTVVxZmN1MElfX3FyUEJmNXl1SzRDaEpNMThQdHJoUHcxbzhOcks2ZlNyOU9zYTRqczhQb0ZkZGpxaU01N2lCbGNFa1ZaWmtOQzVKamVaTmp1MDdwb0hmUk5YRlpMR0JzMGZqSW8yNDlla1NjcW5MSzRfSlNvRVFWYUJXZzVGS185R2pkM1hycTNndkg2LXpWaHZn?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOQzZLd2M0M2tPcHh6aDUtWXhiRkxUMml5TTRHempES2NHR05SNWpHMXZBRTBSemZEZTFEQTZwWk1BVExyLUJMa29jY2hnU2o1cVBwQmU4U0h3Rk5zdmFSMnl1VUhBVWtZdmdmb001TVg2UlhXazNlNk1QZkxiN3hoR0p0S3ZKN3k5d3NaZ2otMEpaZ3Vlemd0MU1BTENlRVV4VW1r?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNVGp0bGNRVXIyemhzQXM1MFJZVkNVWkxqQWJjYjVEek9za1J5ajEycW4xX0xyaGdwZ1FCdDJVZU1naHZGZmROR25GVVpCR2Zlb2pKbVZWaUFmdUVvT3ZKcHBGU2ltbExHOV9IdXo5cVhKN0ZXcnZ0VFRieXRPQ2NtVWVPWlNZVEg2U09VS1NRYVladEJm?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxQTS1lSTJlSlgwanBmSkVZaDZ6ekRCdU04YjVXNE5vUnR1VENzRmZUOFZ5WjM4Und3c1RpZUdjZExhVkEwTWFYTEM3WWo5SDFIZk5NZVkzbXd3eDgwWXJoRGdHYVNLVFUyWEpIdGhXWk1VTzFZWHFHbnFyZ2FKYldnOF9QdmJmUjBjYW02R2VOaDFaaVJWaW9RMmdfaTY5QmotZG5IT1BPUWRETmN5ckE3d094dkYxM0dnV29qQWdkYVN6dGhGekFYVlEwaWZrLW9JZ0hZeFNYR1JpNkpQZGZtaEYzNVdHTGtQLUdIZw?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPM1NJcmJBMWRZMlB6X3FEQUVnekpWa0N4c3ZzMHBDdG5ybGlySm1NRmp1WjlGQURIZnNYeDFBQ0l6ZU5nNEQ1TE5fLVc3VHUtTlQ2QVBJUmIwRXl1SEhFLXFYdkZFamxjR3dPRGg3RFFsTGJfNkFhWUwxOEJVanM5aG5ZaWZLUS1ZT1JaY3ZiSDJIdzdHUktDVTFic0UwSFF6NHJhUDliVWkzODZwLVdMTXMzYjI?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPNGQtQUdocHJBaXlVN0JfcE5XcXNEV3BVMVJkd0VKTXVZNDg1NzIyTTQ5SS1hR0E3VVU1Yk0ySGp2ZHFISjNydF9oUU5RUmVuSnBtaGFDWnlyQ21WUHJRR1Z4N3AySUhPQzNBdVY4NldhdkpaRHJEV2FtNTFnOUVfdi11Q3p0cl83UXY5T2ZNM1Q?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
