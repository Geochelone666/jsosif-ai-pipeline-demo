# CSCO Intelligence Report

- ticker: **CSCO**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/CSCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CSCO/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:56:46.702533+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 3, 'ai': 7, 'unknown': 6, 'irrelevant': 6})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/CSCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 12 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 18.18%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 120.1500 |
| Return 1D (%) | 1.4438 |
| Return 1W (%) | -0.3483 |
| Return 1M (%) | 27.1160 |
| Return YTD (%) | 58.8659 |
| Return 1Y (%) | 57.8006 |
| Annualized volatility (%) | 39.5596 |
| Beta vs SPY | 1.2960 |
| Max drawdown (%) | -29.7448 |
| Sharpe (rf=0) | 1.3561 |
| Downside deviation (rf=0, %) | 26.7011 |
| Sortino (rf=0) | 2.0092 |
| Historical VaR 95% (1D, %) | 3.4693 |
| Historical ES 95% (1D, %) | 5.6537 |
| Correlation vs SPY | 0.5076 |
| Tracking error vs SPY (%) | 34.3921 |
| P/E (trailing) | 31.95 |
| P/B | 9.16 |
| EV/EBITDA | 23.64 |
| Revenue growth (%) | 24.40 |
| Forward P/E (estimate) | 19.86 |
| Gross margin (%) | 64.07 |
| Operating margin (%) | 27.17 |
| Return on equity (%) | 30.38 |
| Free cash flow yield (%) | 2.20 |
| MA50 | 105.9046 |
| Close vs MA50 (%) | 13.4512 |
| MA200 | 104.5995 |
| Close vs MA200 (%) | 14.8667 |
| RSI (14, Wilder) | 67.7910 |
| MACD (12,26) | 4.9348 |
| MACD signal (9) | 3.0394 |
| MACD histogram | 1.8954 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CSCO': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 120.1500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.4438 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.3483 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 27.1160 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 58.8659 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 57.8006 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 39.5596 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.7011 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.0092 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.4693 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.6537 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5076 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.3921 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2960 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -29.7448 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3561 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.8616 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 64.0740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 27.1720 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 30.3800 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.1977 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 31.9548 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 67.7910 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.8954 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 13.4512 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 14.8667 -> Clearly above the moving-average trend level.

## TAILWINDS

### Cisco Systems Stock Rides A 5-Day Winning Streak To A 19% Gain
- Summary: Cisco Systems Stock Rides A 5-Day Winning Streak To A 19% Gain
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNeGZ4ZXVMbUJpeTBPMnVCMTRGV2M5UzctMmVUU1BwRmw4dldvbUdTaVhmTlMwRUxndFlNT0NYaHBEZTlfb1QxLVIxTlQwbWZQRFhVM0VJU3NmX2RLTGdaLWRxWGYzWkJTZEdPLUhhTEpHREo0RjQzc2dGckR0Y2tGRG1PYnFHWGl0cWVBQ2taallBaDlFd2R6LXkwcnJ0eWlyeWhTYzZiRnU5bzhKRmxIUDZsZ0JWOEFkNkw3akVmcw?oc=5>

### Cisco Systems (NASDAQ:CSCO) Shares Up 1.4% - Here's Why
- Summary: Cisco Systems (NASDAQ:CSCO) Shares Up 1.4% - Here's Why
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPallsd3htNWI2bGJicHd5c2tTQ2ZWQ0JoV29WY2h3Qk82cWtXZGUyNldMbkloX0stZnNockRtLVFOaThvV3BfTnhVTGc3TDh3SEpVLUtXUFhWMWdLWU1HWGZZNlFhU3o2aDhiMGFxLUZkN2RScXlObnBuSTA5YTRRSXBMODFkTEYxdUs1QzRMdlNYYUV0ZWJWZmJobG5zeW9oU0F0ell1V0ZoWmRN?oc=5>

### Does Cisco Stock’s Big Run Change What You Own?
- Summary: Analysis of Cisco’s recent stock performance and its impact on investors’ holdings.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNajZVWFh4ek9yWWZNYk9uQkdzS1QtbjdJM29ha1BvYW0tSEl4RVZCSkhZcVZfV2xfRE1WcmpMc1ZaTjNoMnZiMWd4bUpYZVd0NnpRVzZkTzZYQjVQcERCbXFPLWNhTkZ6WFhxaENTQTVQRTRqSnlIRFNYRWFvaUhlWnQ1dVJsampua2tmZjJjV1A5N2hzSW1HaDZCSURnVlFqdjZyUkJxN1NIOTQ?oc=5>

### Cisco Systems likely to keep benefiting from campus refresh, Morgan Stanley says (CSCO)
- Summary: Morgan Stanley predicts Cisco will continue to benefit from campus refresh initiatives, indicating sustained positive performance.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNUUhHM1RqS0VZRmJuRTNaLWl6blNlMU5oYkhNZmZTQ215NTE3aUdrMks0Nnk0VXVlbUpxLVF3QXVIZEkzaEptRGhTVDI3X1IxRGhHSDY0RlluZkJfSElTZ1pxUUFvYmVpOWlmaE5hTk5Pc0dsd0pyOHdVZ0JPMHpoNGd1WGQ0SXMzbzk0TmVCSzRiZjRGaFl6VzgtRVNfVUxLMGE2a2FtUE1odzU1MjVNc3hNcWhIeElz?oc=5>

### ATI, Cisco, ServiceNow and an Energy Stock on CNBC’s ‘Final Trades’
- Summary: Cisco featured in CNBC’s Final Trades segment alongside other stocks, indicating market interest.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNMGRVcDVFTGdYMEZRYi1MUWdyTG1HS1dwdzBwc2xkOTVqRE11bm9zTXRBeFVfa2FLNHc5bGpCM1JVM3I3NWdJQzNLaFhlcGlZLXhKWnVHejdzcDBxQ1lMY3VJLUVQdmdRZk5ELV9kNzRKaGN5Y2VNSU5ZdTR3bXI2NWQwemtFWU1yY0ZMOEdDTEE5WFdvTnlSRXJjSnJlWHd5SG93Z2ltdVlnZVpHcktRN0pBMVp2LXpjcmlQcUtsRDUzamNYX3c?oc=5>

### Is Cisco Systems (CSCO) Fully Priced After Its AI Push?
- Summary: Explores whether Cisco’s AI initiatives have fully reflected in its valuation.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOVnF3WGJvVDVvN0dfQllSZmNqRGhDREN2WWZrUks3WUEzQ2xTTkRweVlSdW1WVGlSaXc0MTRrbHJWel9kU0xzTHZ2d2k1R2hUX25pU0RWc19vNy02TzBhRTlIelNfVlc5Y251eGZFLW55eU5wa1RFZWVqSFF1djlnWVRkWlFUVV9vSFpFb1JTUThPcEgtZ0lKblFyM3Q?oc=5>

### Why Cisco Systems (CSCO) Stock Is Up Today
- Summary: Shares rise due to positive market sentiment and recent corporate developments.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPVE5VbVJIODNWLVJDRDVSZTR1R25wSUtnQUFBN0g2SENhNGtoc0dMVkliU2pmOWYxQWlpYlJXd0d0YWFWMzEwWEZIUWlyNlVTdVhKSWEwTmFaWHpkcEIwLVhOUjRDeF9qaVFSN1FmSXhDQkdoYS1PYmZVRjVzZzlCUWtnUHo3Zw?oc=5>

### What Was Cisco Telling You Before Its Stock Ran?
- Summary: Highlights Cisco's recent stock performance and investor sentiment.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxNUXljNEI4clJJbjUwdWtVb0dJcENDdkpWanVueGFwMWxYZ3BYb3RVMTFyQm5VQk54Tl9Yay1ZdjBxb1cwM3BHUDIwQ1Jkd0VneXVoX05PTVdoMnM0TzJTcVdJNnVKT3NvMzFhb05fTTJXOHJQVml2RllwUXh2cDI2aWhmby1rdFY4SlNJcE50SzhSV2R3MWxFVEJfeERVRk9GU051UWlFYXQ4YXZqdHNr?oc=5>

## HEADWINDS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## CATALYSTS

### Cisco Stock (CSCO): Revenue, AI Orders, Networking and News, Tracked
- Summary: Cisco Stock (CSCO): Revenue, AI Orders, Networking and News, Tracked
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiTEFVX3lxTE9veXRaWDZLTUlLYTlKU05tOFBabW5fMi0xcHpBbnRlRVJvUEs4djhUZEk0ekVaTDJHU0VXbTR1ZkN2MlQwNHNnUmM4NWk?oc=5>

## RISKS

### Cisco (CSCO) Gets Three Day Federal Patch Order Over Email Security Flaw
- Summary: Cisco receives a federal patch order for an email security flaw, highlighting a security risk.
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNb05fbHl0aWpodF8xN0ZZRFFIUnk5UHJaUHAwQ29yeW5wMUdfSF94NnJZbEFjRXdOam9lTUNjN1A4bW9Ra2pzTHZPSTBnM084UE1Ed04xZDNaWDhaRkd6SVhrX0lxdzB5Q0dvcDhnY2RRdXZ6VDcwajhvZkttcGZuSGVBbHEwc1g4Z2NQS0JkV3AxTklHa3NpUE9MWk9pOWNla1VBZU44eFIxZmFfQUhzNjdEXzF0UTBRb3hxN3NIU01NNzdyVzE00gHMAUFVX3lxTE42NTZVYS1KNS1LYi1CZUNVTjdObG5wTGRjVHBmMUpEbldIWUNDOVBaWjMyLXdkU0F4cWFrNEsxN2dSX3hTQ0lRY0VEdDZYODU5U1Yxa1Y1Y3Y2dTgxZzVrcXowXzJ4ZlA5TmQtZHpodmhZYUo2UXliRmw1Qll3cWFUVWZnc1Ixcm1JVXBEWi1uV2d2clZLczNoZk9LU1cyX21jZkFnZGVKajVrVUdYZDVncTFqZ0o0WVloQi1EcmZ0WXc2RUdJV21MNjNPUQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CSCO** | **31.95** | **9.16** | **23.64** | **24.40** | **473,685,164,032.00 USD** | **57.80** |
| ANET | 54.72 | 15.68 | 45.91 | 58.50 | 257,873,051,648.00 USD | 61.83 |
| FFIV | 33.87 | 6.20 | 25.53 | 13.30 | 24,878,223,360.00 USD | 69.19 |
| HPE | 14.45 | 2.12 | 8.47 | 50.30 | 58,270,269,440.00 USD | 86.52 |

Peers fetched as_of: 2026-12-16; CSCO reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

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
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPallsd3htNWI2bGJicHd5c2tTQ2ZWQ0JoV29WY2h3Qk82cWtXZGUyNldMbkloX0stZnNockRtLVFOaThvV3BfTnhVTGc3TDh3SEpVLUtXUFhWMWdLWU1HWGZZNlFhU3o2aDhiMGFxLUZkN2RScXlObnBuSTA5YTRRSXBMODFkTEYxdUs1QzRMdlNYYUV0ZWJWZmJobG5zeW9oU0F0ell1V0ZoWmRN?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNajZVWFh4ek9yWWZNYk9uQkdzS1QtbjdJM29ha1BvYW0tSEl4RVZCSkhZcVZfV2xfRE1WcmpMc1ZaTjNoMnZiMWd4bUpYZVd0NnpRVzZkTzZYQjVQcERCbXFPLWNhTkZ6WFhxaENTQTVQRTRqSnlIRFNYRWFvaUhlWnQ1dVJsampua2tmZjJjV1A5N2hzSW1HaDZCSURnVlFqdjZyUkJxN1NIOTQ?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNUUhHM1RqS0VZRmJuRTNaLWl6blNlMU5oYkhNZmZTQ215NTE3aUdrMks0Nnk0VXVlbUpxLVF3QXVIZEkzaEptRGhTVDI3X1IxRGhHSDY0RlluZkJfSElTZ1pxUUFvYmVpOWlmaE5hTk5Pc0dsd0pyOHdVZ0JPMHpoNGd1WGQ0SXMzbzk0TmVCSzRiZjRGaFl6VzgtRVNfVUxLMGE2a2FtUE1odzU1MjVNc3hNcWhIeElz?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNMGRVcDVFTGdYMEZRYi1MUWdyTG1HS1dwdzBwc2xkOTVqRE11bm9zTXRBeFVfa2FLNHc5bGpCM1JVM3I3NWdJQzNLaFhlcGlZLXhKWnVHejdzcDBxQ1lMY3VJLUVQdmdRZk5ELV9kNzRKaGN5Y2VNSU5ZdTR3bXI2NWQwemtFWU1yY0ZMOEdDTEE5WFdvTnlSRXJjSnJlWHd5SG93Z2ltdVlnZVpHcktRN0pBMVp2LXpjcmlQcUtsRDUzamNYX3c?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOVnF3WGJvVDVvN0dfQllSZmNqRGhDREN2WWZrUks3WUEzQ2xTTkRweVlSdW1WVGlSaXc0MTRrbHJWel9kU0xzTHZ2d2k1R2hUX25pU0RWc19vNy02TzBhRTlIelNfVlc5Y251eGZFLW55eU5wa1RFZWVqSFF1djlnWVRkWlFUVV9vSFpFb1JTUThPcEgtZ0lKblFyM3Q?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPVE5VbVJIODNWLVJDRDVSZTR1R25wSUtnQUFBN0g2SENhNGtoc0dMVkliU2pmOWYxQWlpYlJXd0d0YWFWMzEwWEZIUWlyNlVTdVhKSWEwTmFaWHpkcEIwLVhOUjRDeF9qaVFSN1FmSXhDQkdoYS1PYmZVRjVzZzlCUWtnUHo3Zw?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxNUXljNEI4clJJbjUwdWtVb0dJcENDdkpWanVueGFwMWxYZ3BYb3RVMTFyQm5VQk54Tl9Yay1ZdjBxb1cwM3BHUDIwQ1Jkd0VneXVoX05PTVdoMnM0TzJTcVdJNnVKT3NvMzFhb05fTTJXOHJQVml2RllwUXh2cDI2aWhmby1rdFY4SlNJcE50SzhSV2R3MWxFVEJfeERVRk9GU051UWlFYXQ4YXZqdHNr?oc=5
- https://news.google.com/rss/articles/CBMiTEFVX3lxTE9veXRaWDZLTUlLYTlKU05tOFBabW5fMi0xcHpBbnRlRVJvUEs4djhUZEk0ekVaTDJHU0VXbTR1ZkN2MlQwNHNnUmM4NWk?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNb05fbHl0aWpodF8xN0ZZRFFIUnk5UHJaUHAwQ29yeW5wMUdfSF94NnJZbEFjRXdOam9lTUNjN1A4bW9Ra2pzTHZPSTBnM084UE1Ed04xZDNaWDhaRkd6SVhrX0lxdzB5Q0dvcDhnY2RRdXZ6VDcwajhvZkttcGZuSGVBbHEwc1g4Z2NQS0JkV3AxTklHa3NpUE9MWk9pOWNla1VBZU44eFIxZmFfQUhzNjdEXzF0UTBRb3hxN3NIU01NNzdyVzE00gHMAUFVX3lxTE42NTZVYS1KNS1LYi1CZUNVTjdObG5wTGRjVHBmMUpEbldIWUNDOVBaWjMyLXdkU0F4cWFrNEsxN2dSX3hTQ0lRY0VEdDZYODU5U1Yxa1Y1Y3Y2dTgxZzVrcXowXzJ4ZlA5TmQtZHpodmhZYUo2UXliRmw1Qll3cWFUVWZnc1Ixcm1JVXBEWi1uV2d2clZLczNoZk9LU1cyX21jZkFnZGVKajVrVUdYZDVncTFqZ0o0WVloQi1EcmZ0WXc2RUdJV21MNjNPUQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
