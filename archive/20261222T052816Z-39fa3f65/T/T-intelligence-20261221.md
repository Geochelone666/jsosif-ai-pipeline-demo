# T Intelligence Report

- ticker: **T**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/T/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/T/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:44:18.375979+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 2, 'ai': 3, 'unknown': 0, 'irrelevant': 18})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/T** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 19 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 13.04%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 23.5700 |
| Return 1D (%) | -0.2117 |
| Return 1W (%) | 4.5233 |
| Return 1M (%) | 5.6477 |
| Return YTD (%) | -0.5854 |
| Return 1Y (%) | 2.2550 |
| Annualized volatility (%) | 29.0926 |
| Beta vs SPY | -0.2428 |
| Max drawdown (%) | -28.8854 |
| Sharpe (rf=0) | 0.2026 |
| Downside deviation (rf=0, %) | 21.9963 |
| Sortino (rf=0) | 0.2679 |
| Historical VaR 95% (1D, %) | 2.8611 |
| Historical ES 95% (1D, %) | 4.6484 |
| Correlation vs SPY | -0.1323 |
| Tracking error vs SPY (%) | 34.9243 |
| P/E (trailing) | N/A |
| P/B | N/A |
| EV/EBITDA | N/A |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | N/A |
| Operating margin (%) | N/A |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | N/A |
| MA50 | 22.3616 |
| Close vs MA50 (%) | 5.4039 |
| MA200 | 23.8625 |
| Close vs MA200 (%) | -1.2259 |
| RSI (14, Wilder) | 63.5837 |
| MACD (12,26) | 0.1624 |
| MACD signal (9) | 0.0823 |
| MACD histogram | 0.0801 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'T': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 23.5700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2117 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.5233 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.6477 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -0.5854 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 2.2550 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 29.0926 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9963 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2679 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8611 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.6484 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1323 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.9243 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.2428 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8854 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2026 -> Modest risk-adjusted return.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 63.5837 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0801 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.4039 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.2259 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### AT&T (T) Stock Looks Reasonable After New Earnings And Return Plans
- Summary: AT&T (T) Stock Looks Reasonable After New Earnings And Return Plans
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE1pTk4zSVhidmxheGluQkRJSThaRnBJQ1JPWjhUOUV3ekhkcG82OXJkZS11YzcxMXZSMkxZN3lnLVZ4TEJiRDJGQnp2THFiQlM3ZjVDbG01TkY?oc=5>

### AT&T or Starbucks: The One Dividend Stock I’d Hold for the Next 20 Years
- Summary: AT&T or Starbucks: The One Dividend Stock I’d Hold for the Next 20 Years
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQUEwteUtmWjNlbXBOdWtISUVNYXJjVy14QTExMGo3Nm1wZXNGZGhoek9zVHJ5WU12OHI3Q3ZQT3UtT3UyUTdtbU1RZnBKRUh2SmZOdE5FVEhRWFhYTWNWYzRMU0c5NWNxTDlnX3hDN0xLd0hwUmpIVVFJVGJOYkN1YksyamdPaEVsckhOUEFkdndkRUVJQXhrUlI0Zw?oc=5>

### AT&T vs. Verizon Communications: Which Stock Is a Better Buy for 2027?
- Summary: Analyst comparison of AT&T and Verizon stocks for 2027.
- Date: 2026-12-18 | Impact: low | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQSmVOZVBhSnlGWkdGQXFtTTlmVjNidUVSdWdlREsteExxSWh3QzA0QVlUSlBvTWFQR3M1M3pSN0xMTEZ5MU96eTZzamw2QWlkMlNCNkg2a3lWb3JYc2dhTTRmZ3pBdDRlSW5ac2RvY2RCOTFUUV9nbmppREZydFgxcVFVSmMxTlpKUXVKNGx1UTFSRms?oc=5>

### AT&T agrees to $75M cybersecurity investment (T)
- Summary: AT&T will invest $75 million to enhance cybersecurity capabilities, strengthening its security posture and expanding services.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxNcUZVam5iV2RCWGVTNUY2TGZ4YjFpNGFKN19wOVFpeGJ2RzluSE5MTkFjdjl2UmQwb0Y0aWMxTUM0N3hRLUdXVFJBM2NyUWJuZHkyd0otMjMtTHZ3Uk5NZGVlVXQ2bGFIZEg1QUc4T2lfYV83SmlEY3RqX3ladWxxWHpNV183Rzg?oc=5>

## RISKS

### AT&T settles with state AGs over data breaches (T)
- Summary: AT&T settles data breach lawsuits with state attorneys general.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxNbEtabXoyWGdZYjRKeU4wbTM4NVNOME9jR0lBanQ0Z2hQSHptZlhxSXVydmpBZEkyc0R3NTV4MUQ1SVA0NC1ncnBycXhwS3djMHczRkhQb0hJTHRWR3doTnRqWE95bjlUcmVpWlBia05JaGtTNEJReldLc2NhemtnVHN2RV84bFZkQm1SWU5kZzFuX1Z5Zlg5dHlGWWhFamtHdkJENUl5T3kxbzhsQjJCUjQyTi1oaEJDVXROZGNsLWN3TzdHTjVOeUtJb0xZMVhoR0NKa3BMbHJuWXBNZkIxR013?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **T** | **N/A** | **N/A** | **N/A** | **N/A** | **N/A unknown currency** | **2.26** |
| VZ | 12.74 | 1.96 | 7.68 | 1.50 | 207,975,940,096.00 USD | 34.40 |
| TMUS | 16.61 | 3.18 | 8.26 | 7.40 | 178,540,396,544.00 USD | -12.33 |
| BCE | 11.41 | 1.31 | 7.30 | 2.20 | 19,471,138,816.00 USD | -3.59 |

Peers fetched as_of: 2026-12-21; T reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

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

- https://news.google.com/rss/articles/CBMiWEFVX3lxTE1pTk4zSVhidmxheGluQkRJSThaRnBJQ1JPWjhUOUV3ekhkcG82OXJkZS11YzcxMXZSMkxZN3lnLVZ4TEJiRDJGQnp2THFiQlM3ZjVDbG01TkY?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPYm5hWlljaklRYkNldXdDU2ROaEQ2VlNJM1A5dmxyOHdobmdhVFN4RExodkdpM3ViTXh3ckNGTGVfXzlzYmZYc0JWd0lydlg3MWZhUVdCWkJsb2pyaktXckJfaGNFSFJ1bVhJTjd0N0pyLWR5V1piRTRKekRXMjVBX1FSaTJzdWFuZkIxTWRCZThTcXpQRHFTUXdzQnVKVG51dWxPTkdqMVFTeEFlZzJsMFc4ZHh4ZXfSAbwBQVVfeXFMTzBaNVZWRF9hc3BWTjR4WDNpV0JSYjluUFdsUjRGeFR5SkhUQmFfRmtUVW96TndfQi1nUjc0N0l4eUh1a3RUYWo5a3pPeEZzU2NyMjlmOUw1eHhMakFZREJmTkNEQ2pySXBGa2NmQTFIVmdQZ05uQzlMX1BVYUg0YmFRT3JpXzJrcW1EdHpZblREb0R2TVpzNHRmeGpBcHJzNHR0Yy1oUFRaQm9EQkJKSWl3WU9uX0N2XzFHRHE?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQUEwteUtmWjNlbXBOdWtISUVNYXJjVy14QTExMGo3Nm1wZXNGZGhoek9zVHJ5WU12OHI3Q3ZQT3UtT3UyUTdtbU1RZnBKRUh2SmZOdE5FVEhRWFhYTWNWYzRMU0c5NWNxTDlnX3hDN0xLd0hwUmpIVVFJVGJOYkN1YksyamdPaEVsckhOUEFkdndkRUVJQXhrUlI0Zw?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQSmVOZVBhSnlGWkdGQXFtTTlmVjNidUVSdWdlREsteExxSWh3QzA0QVlUSlBvTWFQR3M1M3pSN0xMTEZ5MU96eTZzamw2QWlkMlNCNkg2a3lWb3JYc2dhTTRmZ3pBdDRlSW5ac2RvY2RCOTFUUV9nbmppREZydFgxcVFVSmMxTlpKUXVKNGx1UTFSRms?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxNcUZVam5iV2RCWGVTNUY2TGZ4YjFpNGFKN19wOVFpeGJ2RzluSE5MTkFjdjl2UmQwb0Y0aWMxTUM0N3hRLUdXVFJBM2NyUWJuZHkyd0otMjMtTHZ3Uk5NZGVlVXQ2bGFIZEg1QUc4T2lfYV83SmlEY3RqX3ladWxxWHpNV183Rzg?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxNbEtabXoyWGdZYjRKeU4wbTM4NVNOME9jR0lBanQ0Z2hQSHptZlhxSXVydmpBZEkyc0R3NTV4MUQ1SVA0NC1ncnBycXhwS3djMHczRkhQb0hJTHRWR3doTnRqWE95bjlUcmVpWlBia05JaGtTNEJReldLc2NhemtnVHN2RV84bFZkQm1SWU5kZzFuX1Z5Zlg5dHlGWWhFamtHdkJENUl5T3kxbzhsQjJCUjQyTi1oaEJDVXROZGNsLWN3TzdHTjVOeUtJb0xZMVhoR0NKa3BMbHJuWXBNZkIxR013?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
