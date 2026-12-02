# ENB Intelligence Report

- ticker: **ENB**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/ENB/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ENB/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:22:08.768084+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 14, 'rule': 3, 'ai': 8, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/ENB** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 14 unique headlines; 10 named publishers; 1 exact duplicates; 14 HTTPS source links; largest publisher share 21.43%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 48.1100 |
| Return 1D (%) | 1.2629 |
| Return 1W (%) | 4.0441 |
| Return 1M (%) | -1.3349 |
| Return YTD (%) | 6.1510 |
| Return 1Y (%) | 3.8496 |
| Annualized volatility (%) | 18.3712 |
| Beta vs SPY | -0.0784 |
| Max drawdown (%) | -19.8462 |
| Sharpe (rf=0) | 0.2980 |
| Downside deviation (rf=0, %) | 12.9555 |
| Sortino (rf=0) | 0.4225 |
| Historical VaR 95% (1D, %) | 1.8065 |
| Historical ES 95% (1D, %) | 2.5127 |
| Correlation vs SPY | -0.0641 |
| Tracking error vs SPY (%) | 24.4613 |
| P/E (trailing) | 23.15 |
| P/B | 2.50 |
| EV/EBITDA | 13.16 |
| Revenue growth (%) | 44.00 |
| Forward P/E (estimate) | 21.89 |
| Gross margin (%) | 30.20 |
| Operating margin (%) | 12.82 |
| Return on equity (%) | 9.85 |
| Free cash flow yield (%) | N/A |
| MA50 | 46.8573 |
| Close vs MA50 (%) | 2.6735 |
| MA200 | 50.6762 |
| Close vs MA200 (%) | -5.0640 |
| RSI (14, Wilder) | 59.3823 |
| MACD (12,26) | -0.0441 |
| MACD signal (9) | -0.1631 |
| MACD histogram | 0.1190 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ENB': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 48.1100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.2629 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.0441 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.3349 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 6.1510 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 3.8496 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 18.3712 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 12.9555 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.4225 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.5127 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0641 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.4613 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0784 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.8462 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2980 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.8918 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 30.1950 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 12.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.8490 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.1500 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 59.3823 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1190 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.6735 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.0640 -> Clearly below the moving-average trend level.

## TAILWINDS

### Enbridge Inc (ENB) is Attracting Investor Attention: Here is What You Should Know
- Summary: Investor interest in Enbridge is growing, highlighting potential upside.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxPZjRBOW5FWXZuMmZmSGNQOGd6RzJjV3VjdzlYUFJiRUFZaHhpcDBjQlQ0REx5bmhwT3B2cGVIazM5TUUwRDNzZEJDUVRnT0t6SXdJVDZmcWhCWEh6N19oU3k2eDVsazI0QjBldWkyZjFrNUF5cEZxZkw2djRaM25CRDNLZUZubWhMVENCbVdMUzZVUEh4UGpJT3FhX3E0V3ZpQnowZE5kVVlxZE9qS21ITnEwQU16R3kyTTNRQ2lzN2VmUURBQ09obDNuUW5XLU5RZDVIaU9nVXhpYUdrUm4zcEQ3UVZqcW4xempLckNmdTBGZw?oc=5>

### Enbridge (NYSE:ENB) Stock Price Breaks Above Fifty Day Moving Average - Here's Why
- Summary: Stock surpassed 50‑day MA, indicating bullish momentum.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxNR2VoRW85eGV4ckc4eV9qWUVKUm11dWpORzVtQy1hZ2ZiM1pXTF9IUzNJZzE2NTNSZ2xxaTdQdlBkeUZreFVzanR1Z204Z1FONmxTRWVfbVZlcnVFZG1jeWlRa1VtM2Rjd1kzZ2Mzc1hIYVk1NnpJRk9VSGczYlVrWUcwQ3BrNG9raDQzZ2pYQnFEaVk5M2NaRXlnbXNOYXpMN2VxV3JOc0NURmZ6SkNvSGY3dWN0U3pONW9rWVNTWE1CdmxFMzAwYjJVYWxZWERTTm5j?oc=5>

### Enbridge (TSX:ENB) Stock Looks About Right Following Line 3 Stake Sale Talks
- Summary: Stock remains stable after Line 3 stake sale discussions.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxORkgxcjgyekN5SzdvN1M1aGJxLTl5ZTE3aHVWZkpjU1BDdTByQlZBekl2NzFZQWFFWkFFUDNoS1locUhaMk4wd0YtdlBJXzlCVmdQQkVzTE9zVDE0MG95MlRrOHRJekpqZDdZNEU1SW1WbENVOExsWU9sWTQxaWFWS2NOOThXX1gtOUdRYkJPQ1h4c1E1ZHZuUVRQLXYzOVlyU1dlTWRoUlAxWXZEVnVMbFd3cWJ3NDA4TWNtM1lwYXo3dG4zUFRn0gHMAUFVX3lxTE9iNEU0ZkJFSnNaemRIbUFSNEJSVFNpYVVCakh1cXhtM2o4d0dfNDlpSUhINUw0aGZJWmRYSDZseTdEaGRXd2t5TzN5MGVVa0xmMkc2N0RNMU1peWdPTWRXdTl3NVJGUnhzdWdQRHdGR1gwS0tyQkpKcnlNUm9FNEhnOGJCQ0loTWdFamxSaDVkLUVLTFFDcTBVZ3dxMHpLeXhZUW9KRTIyWncwMUZkSC1mUS1xamFvNHZNWEtOU2xtX21LaFdPYnRhc0dZNg?oc=5>

### Why Enbridge (TSX:ENB) climbed on the S&P/TSX Composite: energy stocks led the index higher
- Summary: Enbridge benefited from broader energy sector rally.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.88
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxQVXFsOWg1eGxRQmNNZFpabW5fb0RlOEZqME9lbTlGN21rNk1CSllnX2FTUXlYQ0JlSFR1UUx0ZlliSXRKQnpqRlZybU1DdlRyYl9VYlR1WS1reEROeVkxNmtyMmVKRGM3NjZwUnluaUk4Uk1YdXBPVy05cTBocFlDdjYzbkJMVTlzVmdEc3N3S1ZnM3dYa0g3dWlTZmV1SGpfQXdfUWxpZklQamJtZThKZ2ZIcHc5Y1U?oc=5>

## HEADWINDS

### Enbridge stock could be at risk of falling to $61.5 despite strong revenue growth
- Summary: Potential downside to $61.5 amid market concerns.
- Date: 2026-11-26 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxPUnl4N24yZHJJckl2SXh1MGFESU1IVVJaaVhPc0k4MFI5dVdvVUZfRE5qNmR2aTVkQ3N0YkJvemNrR09VSHZOVUxWLVNTOTJSV0wwU1lHei1BRkxJVmxTM3dmTlkzRzY1QUZCTEVUV19YVVVVVVB0cGh5cjVvU1Nna0IxSXE3NUQzNURwY01qVFZyZy00N2R5alZqeEQ2UEJqSnZVdDZOVnBVSTRWcmlBNVJ5ZjZoQXQ3b3kwTk4tRFpBazVNeEFCWGp2YkRwV2NtU1lV?oc=5>

## CATALYSTS

### Enbridge in talks for C$1.5B pipeline deal with indigenous communities- report (ENB:NYSE)
- Summary: Enbridge in talks for C$1.5B pipeline deal with indigenous communities- report (ENB:NYSE)
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxOdmhESDhiblBaUmxaanpMaG80VnkwQ0t6NDl3VnBtdVI1ejBuYWw5TjdLSllJQ01sV2Q0bFczQXdDSU5jcktwRFdpdGpndzhLdkY3cnlmbUN2Q2JvUURJTFlTSmhaSDM2NUw3VDRJQ0QwdlNwckV6bWE0b0RZZnJla2JwQ3E5aGc3R0d2OVhaVnZkOE9PWFoyVTdmVkRMZmtQNGdPSXNnRjg4am5manJ2N0VoWWk?oc=5>

### Enbridge Inc $ENB Stock Bought by Goldman Sachs Group Inc.
- Summary: Enbridge Inc $ENB Stock Bought by Goldman Sachs Group Inc.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNOUF0dzRocXNTSnhTN1J1bV92T3JQdkp4ejExbkNIcl9LRklZZUZvLXpFMmMzV2dmQTR1aUREeW5DclA3SEt2N19Gd19NZE5nemUxR1YzQUxIdUZETGNJQ1FZTG8zNzNYNzlJNkNUdUJudWRTeWVfZ085ek4yM3cybkhaTG9uTWNUUEdUOFB5MGlIT3QwV1cwbldCM2x3QTJlTkdaTktpV0pJeWJXSEV6NUZqUWNSemtL?oc=5>

### Enbridge Inc. (TSE:ENB) Stock Now Rated "Moderate Buy" by Wall Street Analysts
- Summary: Enbridge Inc. (TSE:ENB) Stock Now Rated "Moderate Buy" by Wall Street Analysts
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxPUktydVZlNVZsZGpKLXhuV0J1MWVCMTE3VlQzeGtiVDJhaWVuNUFzVnI3a1B3aHZzbXlfdVYzVDNBR3RQMVV4N0dFWVhySS03OXhVZWtybHVjWE5VaVI0dmhLOURTRS13aURiNHZfcm05Z1hSUXJobzRRaVZPQ1FvVHJFU2tCTXFBbG0tSzNDZUpMOWhUWkYzcWI0dXladjFnaEx3Vm1MaW1KbXQycTdhQ3ItLU9NYm1IY0tSTnpKS3JsRmh3T0FLRHBYMEVIWDc5Zkdv?oc=5>

### Enbridge: Yield Is Very Attractive, But Performance Is Underwhelming (NYSE:ENB)
- Summary: Analyst notes attractive dividend yield but weak performance, suggesting cautious investment.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQWENkQ3JydFBJb2JlejRXUFhHYjRzRjdBczRzSWdfU1NEVENHQkVXNzllczNKN1ZodXptakZiZnZxa0I4OU5oVWpGendfai1tT2Z3OTBqSzdlU2xKQzBObzIwVXY5NzdNTm5LSmJwWU5xRkY4S3JYT3JsY3VrQUZMMzhLdFliWkVjSDRqTWctcUNYaDU0SUE3LUthaG9SQm1xUmYyVkFOYmFkdUk?oc=5>

### Enbridge Inc. and Westcoast Energy Inc. Announce Debt Exchange Proposal
- Summary: Enbridge and Westcoast Energy propose exchanging debt, potentially restructuring obligations and impacting capital structure.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOSFBkUVgtQUVRN1ZKbmEtR1dYdFJ0ck5fZ05CLVVmUVJvUkFtaDFUZTg5bTJWbllUdHNvUTVHWHlXRVpYSnctQnBlZkhkOFFFWjlPdXpNY2xIQndlV29vTFltYmFRMUItdTNPNmNOOHZRLUdVbHJoUkR2WmJBcDNnbTNFSFdsVnllenZRSXJzYmM0UU1ubDhCUWh0MlVZLTRXdEpPX0gwX202SGMx?oc=5>

## RISKS

### Westcoast noteholders could swap their debt for Enbridge notes on the same terms
- Summary: Potential debt swap could bind holders, creating risk for Enbridge.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPM1NJcmJBMWRZMlB6X3FEQUVnekpWa0N4c3ZzMHBDdG5ybGlySm1NRmp1WjlGQURIZnNYeDFBQ0l6ZU5nNEQ1TE5fLVc3VHUtTlQ2QVBJUmIwRXl1SEhFLXFYdkZFamxjR3dPRGg3RFFsTGJfNkFhWUwxOEJVanM5aG5ZaWZLUS1ZT1JaY3ZiSDJIdzdHUktDVTFic0UwSFF6NHJhUDliVWkzODZwLVdMTXMzYjI?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ENB** | **23.15** | **2.50** | **13.16** | **44.00** | **108,357,394,432.00 USD** | **3.85** |
| TRP.TO | 25.43 | 3.89 | 16.84 | 8.80 | 99,613,753,344.00 CAD | 27.77 |
| KMI | 20.21 | 2.37 | 13.91 | 9.30 | 74,728,710,144.00 USD | 24.80 |
| EPD | 12.47 | 2.67 | 10.90 | 49.30 | 81,217,740,800.00 USD | 21.82 |

Peers fetched as_of: 2026-12-01; ENB reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-06
- Next expected earnings: 2027-02-12 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMi8gFBVV95cUxPZjRBOW5FWXZuMmZmSGNQOGd6RzJjV3VjdzlYUFJiRUFZaHhpcDBjQlQ0REx5bmhwT3B2cGVIazM5TUUwRDNzZEJDUVRnT0t6SXdJVDZmcWhCWEh6N19oU3k2eDVsazI0QjBldWkyZjFrNUF5cEZxZkw2djRaM25CRDNLZUZubWhMVENCbVdMUzZVUEh4UGpJT3FhX3E0V3ZpQnowZE5kVVlxZE9qS21ITnEwQU16R3kyTTNRQ2lzN2VmUURBQ09obDNuUW5XLU5RZDVIaU9nVXhpYUdrUm4zcEQ3UVZqcW4xempLckNmdTBGZw?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxNR2VoRW85eGV4ckc4eV9qWUVKUm11dWpORzVtQy1hZ2ZiM1pXTF9IUzNJZzE2NTNSZ2xxaTdQdlBkeUZreFVzanR1Z204Z1FONmxTRWVfbVZlcnVFZG1jeWlRa1VtM2Rjd1kzZ2Mzc1hIYVk1NnpJRk9VSGczYlVrWUcwQ3BrNG9raDQzZ2pYQnFEaVk5M2NaRXlnbXNOYXpMN2VxV3JOc0NURmZ6SkNvSGY3dWN0U3pONW9rWVNTWE1CdmxFMzAwYjJVYWxZWERTTm5j?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxORkgxcjgyekN5SzdvN1M1aGJxLTl5ZTE3aHVWZkpjU1BDdTByQlZBekl2NzFZQWFFWkFFUDNoS1locUhaMk4wd0YtdlBJXzlCVmdQQkVzTE9zVDE0MG95MlRrOHRJekpqZDdZNEU1SW1WbENVOExsWU9sWTQxaWFWS2NOOThXX1gtOUdRYkJPQ1h4c1E1ZHZuUVRQLXYzOVlyU1dlTWRoUlAxWXZEVnVMbFd3cWJ3NDA4TWNtM1lwYXo3dG4zUFRn0gHMAUFVX3lxTE9iNEU0ZkJFSnNaemRIbUFSNEJSVFNpYVVCakh1cXhtM2o4d0dfNDlpSUhINUw0aGZJWmRYSDZseTdEaGRXd2t5TzN5MGVVa0xmMkc2N0RNMU1peWdPTWRXdTl3NVJGUnhzdWdQRHdGR1gwS0tyQkpKcnlNUm9FNEhnOGJCQ0loTWdFamxSaDVkLUVLTFFDcTBVZ3dxMHpLeXhZUW9KRTIyWncwMUZkSC1mUS1xamFvNHZNWEtOU2xtX21LaFdPYnRhc0dZNg?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxQVXFsOWg1eGxRQmNNZFpabW5fb0RlOEZqME9lbTlGN21rNk1CSllnX2FTUXlYQ0JlSFR1UUx0ZlliSXRKQnpqRlZybU1DdlRyYl9VYlR1WS1reEROeVkxNmtyMmVKRGM3NjZwUnluaUk4Uk1YdXBPVy05cTBocFlDdjYzbkJMVTlzVmdEc3N3S1ZnM3dYa0g3dWlTZmV1SGpfQXdfUWxpZklQamJtZThKZ2ZIcHc5Y1U?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxPUnl4N24yZHJJckl2SXh1MGFESU1IVVJaaVhPc0k4MFI5dVdvVUZfRE5qNmR2aTVkQ3N0YkJvemNrR09VSHZOVUxWLVNTOTJSV0wwU1lHei1BRkxJVmxTM3dmTlkzRzY1QUZCTEVUV19YVVVVVVB0cGh5cjVvU1Nna0IxSXE3NUQzNURwY01qVFZyZy00N2R5alZqeEQ2UEJqSnZVdDZOVnBVSTRWcmlBNVJ5ZjZoQXQ3b3kwTk4tRFpBazVNeEFCWGp2YkRwV2NtU1lV?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxOdmhESDhiblBaUmxaanpMaG80VnkwQ0t6NDl3VnBtdVI1ejBuYWw5TjdLSllJQ01sV2Q0bFczQXdDSU5jcktwRFdpdGpndzhLdkY3cnlmbUN2Q2JvUURJTFlTSmhaSDM2NUw3VDRJQ0QwdlNwckV6bWE0b0RZZnJla2JwQ3E5aGc3R0d2OVhaVnZkOE9PWFoyVTdmVkRMZmtQNGdPSXNnRjg4am5manJ2N0VoWWk?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNOUF0dzRocXNTSnhTN1J1bV92T3JQdkp4ejExbkNIcl9LRklZZUZvLXpFMmMzV2dmQTR1aUREeW5DclA3SEt2N19Gd19NZE5nemUxR1YzQUxIdUZETGNJQ1FZTG8zNzNYNzlJNkNUdUJudWRTeWVfZ085ek4yM3cybkhaTG9uTWNUUEdUOFB5MGlIT3QwV1cwbldCM2x3QTJlTkdaTktpV0pJeWJXSEV6NUZqUWNSemtL?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxPUktydVZlNVZsZGpKLXhuV0J1MWVCMTE3VlQzeGtiVDJhaWVuNUFzVnI3a1B3aHZzbXlfdVYzVDNBR3RQMVV4N0dFWVhySS03OXhVZWtybHVjWE5VaVI0dmhLOURTRS13aURiNHZfcm05Z1hSUXJobzRRaVZPQ1FvVHJFU2tCTXFBbG0tSzNDZUpMOWhUWkYzcWI0dXladjFnaEx3Vm1MaW1KbXQycTdhQ3ItLU9NYm1IY0tSTnpKS3JsRmh3T0FLRHBYMEVIWDc5Zkdv?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQWENkQ3JydFBJb2JlejRXUFhHYjRzRjdBczRzSWdfU1NEVENHQkVXNzllczNKN1ZodXptakZiZnZxa0I4OU5oVWpGendfai1tT2Z3OTBqSzdlU2xKQzBObzIwVXY5NzdNTm5LSmJwWU5xRkY4S3JYT3JsY3VrQUZMMzhLdFliWkVjSDRqTWctcUNYaDU0SUE3LUthaG9SQm1xUmYyVkFOYmFkdUk?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOSFBkUVgtQUVRN1ZKbmEtR1dYdFJ0ck5fZ05CLVVmUVJvUkFtaDFUZTg5bTJWbllUdHNvUTVHWHlXRVpYSnctQnBlZkhkOFFFWjlPdXpNY2xIQndlV29vTFltYmFRMUItdTNPNmNOOHZRLUdVbHJoUkR2WmJBcDNnbTNFSFdsVnllenZRSXJzYmM0UU1ubDhCUWh0MlVZLTRXdEpPX0gwX202SGMx?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQZzQ1dllRcnV6RG1namlWckRkSk5acTRQTVVxZmN1MElfX3FyUEJmNXl1SzRDaEpNMThQdHJoUHcxbzhOcks2ZlNyOU9zYTRqczhQb0ZkZGpxaU01N2lCbGNFa1ZaWmtOQzVKamVaTmp1MDdwb0hmUk5YRlpMR0JzMGZqSW8yNDlla1NjcW5MSzRfSlNvRVFWYUJXZzVGS185R2pkM1hycTNndkg2LXpWaHZn?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPM1NJcmJBMWRZMlB6X3FEQUVnekpWa0N4c3ZzMHBDdG5ybGlySm1NRmp1WjlGQURIZnNYeDFBQ0l6ZU5nNEQ1TE5fLVc3VHUtTlQ2QVBJUmIwRXl1SEhFLXFYdkZFamxjR3dPRGg3RFFsTGJfNkFhWUwxOEJVanM5aG5ZaWZLUS1ZT1JaY3ZiSDJIdzdHUktDVTFic0UwSFF6NHJhUDliVWkzODZwLVdMTXMzYjI?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
