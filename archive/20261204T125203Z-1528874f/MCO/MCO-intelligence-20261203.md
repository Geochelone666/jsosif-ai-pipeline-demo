# MCO Intelligence Report

- ticker: **MCO**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/MCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MCO/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T13:06:28.841227+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 1, 'ai': 5, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/MCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 4 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 44.44%; oldest publication 2026-11-26

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 484.2700 |
| Return 1D (%) | -0.7481 |
| Return 1W (%) | -0.2924 |
| Return 1M (%) | -3.6452 |
| Return YTD (%) | -4.3615 |
| Return 1Y (%) | -0.6993 |
| Annualized volatility (%) | 29.0144 |
| Beta vs SPY | 0.5288 |
| Max drawdown (%) | -23.6059 |
| Sharpe (rf=0) | 0.1208 |
| Downside deviation (rf=0, %) | 20.7096 |
| Sortino (rf=0) | 0.1693 |
| Historical VaR 95% (1D, %) | 2.4795 |
| Historical ES 95% (1D, %) | 3.9934 |
| Correlation vs SPY | 0.2736 |
| Tracking error vs SPY (%) | 28.7901 |
| P/E (trailing) | 29.55 |
| P/B | 25.55 |
| EV/EBITDA | 22.14 |
| Revenue growth (%) | 0.80 |
| Forward P/E (estimate) | 26.04 |
| Gross margin (%) | 74.63 |
| Operating margin (%) | 46.04 |
| Return on equity (%) | 76.74 |
| Free cash flow yield (%) | 3.04 |
| MA50 | 480.3181 |
| Close vs MA50 (%) | 0.8228 |
| MA200 | 466.2473 |
| Close vs MA200 (%) | 3.8655 |
| RSI (14, Wilder) | 48.3156 |
| MACD (12,26) | -1.3145 |
| MACD signal (9) | 0.0001 |
| MACD histogram | -1.3146 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MCO': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 484.2700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.7481 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.2924 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.6452 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.3615 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -0.6993 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 29.0144 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 20.7096 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.1693 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.4795 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9934 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2736 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.7901 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5288 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -23.6059 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1208 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.0388 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.6330 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 46.0370 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 76.7410 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.0355 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 29.5467 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.3156 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.3146 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.8228 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 3.8655 -> Slightly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Moody's Corporation $MCO Shares Sold by Altarock Partners LP
- Summary: Moody's Corporation $MCO Shares Sold by Altarock Partners LP
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPbUl0NVN3anNLODh3NEFZV180Nl84WUJtY3gzZWp1R1BtYmQ3TmhqYXhzQ29LQlVrSVhsdFFDd1lOZGQ1SDQxYXhEM05uaGFPNGgxVy1UMVdZbDBnTXhFUTVjU3JVem5qNS1oRGV6RUU4QmpzZ2ZLNzB4OVg0SVQ5YVQ3MjFIWlFRVldwR3hRTk4xSkV4VWhLUmJ6bC1WTzNpWmlYakt0dll6ZzFaVFZaY0oyempRRHJCWHQ4?oc=5>

### Why Warren Buffett Kept Moody’s (MCO) for More Than 25 Years
- Summary: Long-term ownership by Warren Buffett signals confidence in Moody’s stability and prospects.
- Date: 2026-12-02 | Impact: high | Horizon: long | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOdmcxbWR4TzNqRjdaVV9POW5jVDVEX0xlTDJzeFVfc2ZXUkUwMDV0dWZKNGp1U213dDItWVlIMDZ6Qmk0MHFXbTFTYlA2RDZ4VXh2c0Y0Nl96ZDJVaktfaGUxZ1ZCdTlxaW9MLV9wWHAtUm5EcFdJYm04TklDY3gzVzF6Z0pGWHI3VzdTLTluU0NaSGFnbzh2S3BB?oc=5>

### Moody’s Local now covers countries representing over 90% of Latin America and the Caribbean’s economy.
- Summary: Expansion of Moody’s local coverage enhances market presence in Latin America and Caribbean.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxObU9oaUJKNWtteUI2TXdUNTM1QmpUY3U5Sk5UQi1GX3VwUzJOcmNiaVdCdHM5VGJZMjFvZnkyTHVDOE9VNkM2cTBybnZpNzFELU9IUzlXNFhpb2pwRVJCUk41MjFsQmI2Z2ZHTWhOU0R3aWFCWjFZc1BPQnhiOFlEWVltdzcwclVlOVMyRXRhMTRfclZQQVpFeWtTUFU2cUVJdDVLa2N3c3c5OGpSX3d5Ujd2RjE?oc=5>

### Moody's (NYSE:MCO) Stock: Insider Robert Fauber Sells 1,737 Shares
- Summary: Insider sale may signal short-term market movement concerns.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQMFQwVlYyRGpaT3ltaGRfeUhBblFac1l4aUo4WHFodVlqSWdXYjFUOWw1cEJSODJFUVpGenJDV2Z5SFp4dWRQajNuTDVKMWJfVGJvblFyTDVTWVRyZ1FpQzdpRjRpRlVTSGxWM3lMLXZwd2doOWMySGZVSDJKTS10Y3JHN2xITlpfdjVudTl2WDFnVjlQQU9GdmRHNHRhaF82c3pkdWN6bUdBOXVDWkp0TmFkYmNzNDFxbVlXMVpqSjE?oc=5>

### Moody's (NYSE:MCO) Stock Sale Revealed by Rep. William R. Keating
- Summary: Rep. Keating disclosed a stock sale involving Moody's shares.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNcV9ITFpob3NwcURJaUxNMHFwNXFCMGpRUEx6MDJTWEJTaEl0VXhONGFEX2EzT1VhaWRNQ0dIVnM5MTA5NWtKRGFfOHU4amhoSDVaVHEyaThVUk1LN05EZHViNUhNMFM0Y0dBTzVVOXAtWlRXT1R5NWRxV0d2WWFwalN3UlV0a3pOeENNT2I2UE1BQlBZcEJfZ3E4bzJtcEx1dzJ6TklXTm1GNlphOWRlZFRhYjZzVGFGRmFoalRqSWc?oc=5>

### Moody's (NYSE:MCO) Stock Price Expected to Rise, Morgan Stanley Analyst Says
- Summary: Morgan Stanley analyst predicts a rise in Moody's stock price.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxPNURHYkI1RDdmZ1FPbVJWV1RnRG9ZQkQta0l2R3VWa1ZlMHhYOF9HMGk5WUlIYW1LZlNZU09FbUNHbk9peTJmVlBkUFBMTU95YTN3cjRWb0dnTVREeTdqTkt6MmtxS0hJTzJfWU5mcWpVdjlFNGxwQUlvOHZMaHZsbnFYQ2hSSHhreUhGNFR4NEIydHBWQlgwak9tVEl0cXFyMDFaQkgtTTFzNEFWbUhoYW5jMUhqWmtoU3huR3A1dUwzOGJsU0JzRVVId08xVFU?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MCO** | **29.55** | **25.55** | **22.14** | **0.80** | **83,499,810,816.00 USD** | **-0.70** |
| SPGI | 27.54 | 6.78 | 17.88 | 6.80 | 133,664,194,560.00 USD | -1.62 |
| MSCI | 34.70 | -15.60 | 26.53 | 12.40 | 46,919,016,448.00 USD | 22.01 |
| FDS | 22.34 | 5.71 | 14.11 | 6.30 | 11,429,532,672.00 USD | 18.17 |

Peers fetched as_of: 2026-12-03; MCO reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-02-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 1,142,100,000.00 USD; period 2019-01-01/2019-03-31; fiscal year/reporting period 2019/Q1
- Net income (latest available single quarter): 734,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1059556/000162828026066731/mco-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPbUl0NVN3anNLODh3NEFZV180Nl84WUJtY3gzZWp1R1BtYmQ3TmhqYXhzQ29LQlVrSVhsdFFDd1lOZGQ1SDQxYXhEM05uaGFPNGgxVy1UMVdZbDBnTXhFUTVjU3JVem5qNS1oRGV6RUU4QmpzZ2ZLNzB4OVg0SVQ5YVQ3MjFIWlFRVldwR3hRTk4xSkV4VWhLUmJ6bC1WTzNpWmlYakt0dll6ZzFaVFZaY0oyempRRHJCWHQ4?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOdmcxbWR4TzNqRjdaVV9POW5jVDVEX0xlTDJzeFVfc2ZXUkUwMDV0dWZKNGp1U213dDItWVlIMDZ6Qmk0MHFXbTFTYlA2RDZ4VXh2c0Y0Nl96ZDJVaktfaGUxZ1ZCdTlxaW9MLV9wWHAtUm5EcFdJYm04TklDY3gzVzF6Z0pGWHI3VzdTLTluU0NaSGFnbzh2S3BB?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxObU9oaUJKNWtteUI2TXdUNTM1QmpUY3U5Sk5UQi1GX3VwUzJOcmNiaVdCdHM5VGJZMjFvZnkyTHVDOE9VNkM2cTBybnZpNzFELU9IUzlXNFhpb2pwRVJCUk41MjFsQmI2Z2ZHTWhOU0R3aWFCWjFZc1BPQnhiOFlEWVltdzcwclVlOVMyRXRhMTRfclZQQVpFeWtTUFU2cUVJdDVLa2N3c3c5OGpSX3d5Ujd2RjE?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQMFQwVlYyRGpaT3ltaGRfeUhBblFac1l4aUo4WHFodVlqSWdXYjFUOWw1cEJSODJFUVpGenJDV2Z5SFp4dWRQajNuTDVKMWJfVGJvblFyTDVTWVRyZ1FpQzdpRjRpRlVTSGxWM3lMLXZwd2doOWMySGZVSDJKTS10Y3JHN2xITlpfdjVudTl2WDFnVjlQQU9GdmRHNHRhaF82c3pkdWN6bUdBOXVDWkp0TmFkYmNzNDFxbVlXMVpqSjE?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNcV9ITFpob3NwcURJaUxNMHFwNXFCMGpRUEx6MDJTWEJTaEl0VXhONGFEX2EzT1VhaWRNQ0dIVnM5MTA5NWtKRGFfOHU4amhoSDVaVHEyaThVUk1LN05EZHViNUhNMFM0Y0dBTzVVOXAtWlRXT1R5NWRxV0d2WWFwalN3UlV0a3pOeENNT2I2UE1BQlBZcEJfZ3E4bzJtcEx1dzJ6TklXTm1GNlphOWRlZFRhYjZzVGFGRmFoalRqSWc?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxPNURHYkI1RDdmZ1FPbVJWV1RnRG9ZQkQta0l2R3VWa1ZlMHhYOF9HMGk5WUlIYW1LZlNZU09FbUNHbk9peTJmVlBkUFBMTU95YTN3cjRWb0dnTVREeTdqTkt6MmtxS0hJTzJfWU5mcWpVdjlFNGxwQUlvOHZMaHZsbnFYQ2hSSHhreUhGNFR4NEIydHBWQlgwak9tVEl0cXFyMDFaQkgtTTFzNEFWbUhoYW5jMUhqWmtoU3huR3A1dUwzOGJsU0JzRVVId08xVFU?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
