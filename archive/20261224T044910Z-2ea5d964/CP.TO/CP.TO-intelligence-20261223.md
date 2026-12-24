# CP.TO Intelligence Report

- ticker: **CP.TO**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/CP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T05:02:26.371121+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 3, 'ai': 4, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/CP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 10 named publishers; 3 exact duplicates; 15 HTTPS source links; largest publisher share 26.67%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 133.1800 |
| Return 1D (%) | 1.9989 |
| Return 1W (%) | 6.0773 |
| Return 1M (%) | 2.2495 |
| Return YTD (%) | 32.6459 |
| Return 1Y (%) | 31.7313 |
| Annualized volatility (%) | 22.3064 |
| Beta vs SPY | 0.3619 |
| Max drawdown (%) | -11.9692 |
| Sharpe (rf=0) | 1.3521 |
| Downside deviation (rf=0, %) | 14.8873 |
| Sortino (rf=0) | 2.0259 |
| Historical VaR 95% (1D, %) | 1.8884 |
| Historical ES 95% (1D, %) | 3.0271 |
| Correlation vs SPY | 0.2565 |
| Tracking error vs SPY (%) | 23.9966 |
| P/E (trailing) | 31.34 |
| P/B | 2.53 |
| EV/EBITDA | 16.84 |
| Revenue growth (%) | 15.20 |
| Forward P/E (estimate) | 22.54 |
| Gross margin (%) | 52.76 |
| Operating margin (%) | 39.78 |
| Return on equity (%) | 8.27 |
| Free cash flow yield (%) | 2.36 |
| MA50 | 130.0740 |
| Close vs MA50 (%) | 2.3879 |
| MA200 | 123.3012 |
| Close vs MA200 (%) | 8.0119 |
| RSI (14, Wilder) | 56.9821 |
| MACD (12,26) | -0.3682 |
| MACD signal (9) | -0.2734 |
| MACD histogram | -0.0948 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CP.TO': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 133.1800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.9989 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.0773 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.2495 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 32.6459 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 31.7313 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.3064 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8873 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.0259 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8884 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0271 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2565 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 23.9966 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3619 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -11.9692 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3521 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.5391 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.7640 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 39.7760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.2680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3634 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 31.3365 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.9821 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0948 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.3879 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 8.0119 -> Clearly above the moving-average trend level.

## TAILWINDS

### Canadian Pacific Kansas City Ltd. stock rises Thursday, outperforms market
- Summary: Canadian Pacific Kansas City Ltd. stock rises Thursday, outperforms market
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxOQU01M1lNS21EOHMxLWlGTzJGMlI0bWEtckxkV2VLQjI0TTBnYmhsbmotZEpMMXJwV2pramptWXJMdld5RHN6MWlVTnFMdlljUlo4X2tkRGlwa1pielZJbU9zUVNRZlZUemVpOHZUVmRjMW03ekhYczQ2VlFrLXVDcHRBZHQwd193TkctcGhRdWNpcHBKZjk2X1QwYkhSZDhYZU5uQ2tMYkdrWjFHc2xNTHJOM0FlcElWWVZXNGx4aXJIcl9LdGNqbkN0NFI?oc=5>

### Canadian Pacific Kansas City price target raised to $103 from $96 at Evercore ISI
- Summary: Canadian Pacific Kansas City price target raised to $103 from $96 at Evercore ISI
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxPOUFaSWU0aVFsRXlLYUVoT0hucXZOeV81RG92YXl1bTd0S1BtZVZTYUQxYy1ha1k4dkxPSG9TYU1KMk9LNFBhYVA0SGNJSHVHVWNOVnYwOWpLLUp4a1pUOVpBUE1jRXB4LXFvbkJMWUVZbm9xblZ2WEE0VnV1d1BuMTZRcmZ2N0NSODZYOG0wd1U0U2EtZ2xoeWtjNmtOYjVTeWlFQTBqb1VST1IxSXhLMzFibVFpa2IwRkVkR1RnWEJkSHJVN1AzUQ?oc=5>

### CPKC Stock: RBC Raises Price Target to 150 Dollars
- Summary: RBC lifts CP.TO price target to $150, signaling bullish outlook.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxNSTdFNTVaQWNyMExYX1NKNkwxRjM1VnVwdmcyWU9SalFuQTFweUMwMU5DNGFnaGNIOFdWa2dUXzI1d2szUnU1ME5SUUg2N1U0V1ZFRGV3djAtYzMycTFTQmdnWC1iWk1uSWhNUFBBNWJ0OHVnZWNHRU5MNjRIRUpyNVd4M0ZUMlU?oc=5>

## HEADWINDS

### Why Did Canadian Pacific Kansas City (TSX:CP) Fall 1.651% on December 15, 2026?
- Summary: CP.TO shares dropped 1.65% on Dec 15, 2026, reflecting short‑term market pressure.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPd2o3bnB5UmZaYUxNb2M4d0J1WlFLTkxmUzQ3WDR1Mk91Y1ZsUXlGZ0k4WFJ2LXN5ZHJPcVNfUWlGbDNRYXJxSmVQQTdqd2J3NW9DU1dDdjBwV2RyRWtoNmsyX01kdVhSQVNDT3ZJcVVZb0FLVXdkWFh1NWYtdm00OU9iU1JiT292UTU2UklVVUpwMThYMW9RZERuVnpucmxMTnRlX0JMcE02RTc5?oc=5>

## CATALYSTS

### Canadian Pacific Kansas City (CP) earnings date, results and history
- Summary: Canadian Pacific Kansas City (CP) earnings date, results and history
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiT0FVX3lxTE5ON3hmOGtxWUZMcUd0LUZqMXNYelJzUk1sM1gzNUZrRHZ6WDQ2alZEODFyLTBxWnB4UlJNWnJaMzczcm4wVFhvZF9QWGhsenc?oc=5>

### CPKC to report fourth-quarter and full-year 2026 earnings results on January 27
- Summary: CPKC will announce Q4 and full-year 2026 earnings on Jan 27.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxObW96ZzBFb2gtTFdieS1EeFJ1WE9mSnl6RHhfeVdUU3VYX0dmU05ieXRQZ3hVRlB5VC1OdG1TX1JuRmdjbFJGUno3RWZQc3M4MVZhajBtNXl4MHQ3Nm9FbHMzQ24xNmRjU2x6VmNzQ3pUbENvc3BIZDlQYmFfcDhTa2FhUWtMMC12T1ZDTGs2ZTdKLTJvdWxHbUYwS3I?oc=5>

### CPKC Sets Jan. 27, 2027 for Q4 and Full-Year 2026 Results
- Summary: CPKC scheduled Q4 and full-year 2026 earnings release for Jan 27, 2027.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPT09JcEN2WE03UnBfY3Rob3lmNkdlTmRQV002cmx3WGVZMk9WendBazhuRk5FMXJidWpESTlMLVRsZkV5S0tvdlRMamFvZTFvTVZNM0dac01RQUl3Z3JaSXlSQzZiU0JFbEotMzhkb3RHVVJKaUdDXzAyYjlOdjNGNnBkLXhVYjM2emxlUm9BbkRpWGt4eWZ5LTE5NWNQS2hfa1owSFF4bXVkQUZXZnJTNlk3Wm4zLU9lR3R0cHpB?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CP.TO** | **31.34** | **2.53** | **16.84** | **15.20** | **115,917,004,800.00 CAD** | **31.73** |
| CNR.TO | 22.12 | 4.82 | 13.70 | 14.60 | 105,595,174,912.00 CAD | 33.12 |
| UNP | 22.36 | 7.80 | 15.04 | 15.30 | 171,678,941,184.00 USD | 25.84 |
| NSC | 27.64 | 4.43 | 15.47 | 13.60 | 74,074,087,424.00 USD | 14.90 |

Peers fetched as_of: 2026-12-23; CP.TO reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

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
- Filing date: 2026-10-29
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/16875/000001687526000033/cp-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMizAFBVV95cUxOQU01M1lNS21EOHMxLWlGTzJGMlI0bWEtckxkV2VLQjI0TTBnYmhsbmotZEpMMXJwV2pramptWXJMdld5RHN6MWlVTnFMdlljUlo4X2tkRGlwa1pielZJbU9zUVNRZlZUemVpOHZUVmRjMW03ekhYczQ2VlFrLXVDcHRBZHQwd193TkctcGhRdWNpcHBKZjk2X1QwYkhSZDhYZU5uQ2tMYkdrWjFHc2xNTHJOM0FlcElWWVZXNGx4aXJIcl9LdGNqbkN0NFI?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxPOUFaSWU0aVFsRXlLYUVoT0hucXZOeV81RG92YXl1bTd0S1BtZVZTYUQxYy1ha1k4dkxPSG9TYU1KMk9LNFBhYVA0SGNJSHVHVWNOVnYwOWpLLUp4a1pUOVpBUE1jRXB4LXFvbkJMWUVZbm9xblZ2WEE0VnV1d1BuMTZRcmZ2N0NSODZYOG0wd1U0U2EtZ2xoeWtjNmtOYjVTeWlFQTBqb1VST1IxSXhLMzFibVFpa2IwRkVkR1RnWEJkSHJVN1AzUQ?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxNSTdFNTVaQWNyMExYX1NKNkwxRjM1VnVwdmcyWU9SalFuQTFweUMwMU5DNGFnaGNIOFdWa2dUXzI1d2szUnU1ME5SUUg2N1U0V1ZFRGV3djAtYzMycTFTQmdnWC1iWk1uSWhNUFBBNWJ0OHVnZWNHRU5MNjRIRUpyNVd4M0ZUMlU?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPd2o3bnB5UmZaYUxNb2M4d0J1WlFLTkxmUzQ3WDR1Mk91Y1ZsUXlGZ0k4WFJ2LXN5ZHJPcVNfUWlGbDNRYXJxSmVQQTdqd2J3NW9DU1dDdjBwV2RyRWtoNmsyX01kdVhSQVNDT3ZJcVVZb0FLVXdkWFh1NWYtdm00OU9iU1JiT292UTU2UklVVUpwMThYMW9RZERuVnpucmxMTnRlX0JMcE02RTc5?oc=5
- https://news.google.com/rss/articles/CBMiT0FVX3lxTE5ON3hmOGtxWUZMcUd0LUZqMXNYelJzUk1sM1gzNUZrRHZ6WDQ2alZEODFyLTBxWnB4UlJNWnJaMzczcm4wVFhvZF9QWGhsenc?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxObW96ZzBFb2gtTFdieS1EeFJ1WE9mSnl6RHhfeVdUU3VYX0dmU05ieXRQZ3hVRlB5VC1OdG1TX1JuRmdjbFJGUno3RWZQc3M4MVZhajBtNXl4MHQ3Nm9FbHMzQ24xNmRjU2x6VmNzQ3pUbENvc3BIZDlQYmFfcDhTa2FhUWtMMC12T1ZDTGs2ZTdKLTJvdWxHbUYwS3I?oc=5
- https://news.google.com/rss/articles/CBMiO0FVX3lxTFBxUk5LM1hINm51QnZJSnJORERtSkZycHF1RVFRdjVXTVdsSEJBSWRXbmN0X2FrcW5GTWQw?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPT09JcEN2WE03UnBfY3Rob3lmNkdlTmRQV002cmx3WGVZMk9WendBazhuRk5FMXJidWpESTlMLVRsZkV5S0tvdlRMamFvZTFvTVZNM0dac01RQUl3Z3JaSXlSQzZiU0JFbEotMzhkb3RHVVJKaUdDXzAyYjlOdjNGNnBkLXhVYjM2emxlUm9BbkRpWGt4eWZ5LTE5NWNQS2hfa1owSFF4bXVkQUZXZnJTNlk3Wm4zLU9lR3R0cHpB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
