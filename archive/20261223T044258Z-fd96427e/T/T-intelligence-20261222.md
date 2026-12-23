# T Intelligence Report

- ticker: **T**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/T/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/T/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:52:00.041264+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 2, 'ai': 8, 'unknown': 0, 'irrelevant': 14})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/T** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 18 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 12.5%; oldest publication 2026-12-15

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
| P/E (trailing) | 12.61 |
| P/B | 1.52 |
| EV/EBITDA | 7.60 |
| Revenue growth (%) | 5.30 |
| Forward P/E (estimate) | 9.23 |
| Gross margin (%) | 59.74 |
| Operating margin (%) | 22.59 |
| Return on equity (%) | 11.61 |
| Free cash flow yield (%) | 7.41 |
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
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.2311 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 59.7420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 22.5930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.6130 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.4141 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.6053 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 63.5837 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0801 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.4039 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.2259 -> Slightly below the moving-average trend level.

## TAILWINDS

### AT&T (NYSE:T) Stock Jumps 1.6% - Still a Buy?
- Summary: AT&T (NYSE:T) Stock Jumps 1.6% - Still a Buy?
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQODh3bDdGTTR2clY3aUt3Rm5EWHo3dU5YRW9nNUxwTTZqem1IZFBxRHJkOXBMVnY5ZEdOMFQtWVVnaUZZaTFJZ1JtOFZya3V2TnFHeHZRMlZHa1VnMTk5QklmbzZCZHJoM2ZUUGZRWTNfWTNVNVVrcG9SdFNuRG8wVVE3WFdIV29uMVhxejM2Z01Bb2RqZnpmWkxZMG9TQQ?oc=5>

### AT&T (T) Gains As Market Dips: What You Should Know
- Summary: AT&T shares rise while broader market falls, indicating a positive short‑term market move for the company.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQWEZhWjlJMG9PajRFMVlDTE9sY0JVdUJTV1BueVY3TXJtcWd3OE40ZnI0bzhLejRRQTRscDlQWFVBTFc4VHRvNzZGTjczODJ1NTl2dnNpU0NOVVREQnNjUEtnaEl1Nk9NOTZCY2dMMEZYeU4wU2ZVQ0xwa3Q0dzh3Y2lnRllxLWo5a0NkQ195WQ?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### AT&T (T) Stock Looks Reasonable After New Earnings And Return Plans
- Summary: AT&T (T) Stock Looks Reasonable After New Earnings And Return Plans
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPYm5hWlljaklRYkNldXdDU2ROaEQ2VlNJM1A5dmxyOHdobmdhVFN4RExodkdpM3ViTXh3ckNGTGVfXzlzYmZYc0JWd0lydlg3MWZhUVdCWkJsb2pyaktXckJfaGNFSFJ1bVhJTjd0N0pyLWR5V1piRTRKekRXMjVBX1FSaTJzdWFuZkIxTWRCZThTcXpQRHFTUXdzQnVKVG51dWxPTkdqMVFTeEFlZzJsMFc4ZHh4ZXfSAbwBQVVfeXFMTzBaNVZWRF9hc3BWTjR4WDNpV0JSYjluUFdsUjRGeFR5SkhUQmFfRmtUVW96TndfQi1nUjc0N0l4eUh1a3RUYWo5a3pPeEZzU2NyMjlmOUw1eHhMakFZREJmTkNEQ2pySXBGa2NmQTFIVmdQZ05uQzlMX1BVYUg0YmFRT3JpXzJrcW1EdHpZblREb0R2TVpzNHRmeGpBcHJzNHR0Yy1oUFRaQm9EQkJKSWl3WU9uX0N2XzFHRHE?oc=5>

### AT&T vs. Verizon Communications: Which Stock Is a Better Buy for 2027?
- Summary: Analyst comparison of AT&T and Verizon stocks for 2027.
- Date: 2026-12-18 | Impact: low | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQSmVOZVBhSnlGWkdGQXFtTTlmVjNidUVSdWdlREsteExxSWh3QzA0QVlUSlBvTWFQR3M1M3pSN0xMTEZ5MU96eTZzamw2QWlkMlNCNkg2a3lWb3JYc2dhTTRmZ3pBdDRlSW5ac2RvY2RCOTFUUV9nbmppREZydFgxcVFVSmMxTlpKUXVKNGx1UTFSRms?oc=5>

### AT&T agrees to $75M cybersecurity investment (T)
- Summary: AT&T will invest $75 million to enhance cybersecurity capabilities, strengthening its security posture and expanding services.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxNcUZVam5iV2RCWGVTNUY2TGZ4YjFpNGFKN19wOVFpeGJ2RzluSE5MTkFjdjl2UmQwb0Y0aWMxTUM0N3hRLUdXVFJBM2NyUWJuZHkyd0otMjMtTHZ3Uk5NZGVlVXQ2bGFIZEg1QUc4T2lfYV83SmlEY3RqX3ladWxxWHpNV183Rzg?oc=5>

### Is AST SpaceMobile Stock a Buy After AT&T, Verizon, and T-Mobile's Joint Venture Picked It as a Satellite Partner?
- Summary: AT&T’s selection of AST SpaceMobile as a satellite partner may boost the company’s satellite strategy.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxORUpZRWRJNXFNNUtIdUwySzZFMjBXVElPRXpSWUQ0OTZYdTZwY3VxblMtYnpUUFFkcWNOTlVXR3NTeUdLb1gwYVJBVGdaWFhPLWxYOU5NVF92SzFJOFZJTWNDUmU1VzBUWVRZZDlNa1JiSWxwcmlpTGptY1VYSnI5TUFqcC1JNFhTNWt1WmJGRWZFNXdNU2xoOWU5Tno1ZFpGeWNPV1E4UzZyUGJybU1QU1JFYw?oc=5>

### AST SpaceMobile Stock Jumps 26% After AT&T, Verizon and T-Mobile Pick It as Their Satellite Partner
- Summary: AT&T’s partnership with AST SpaceMobile drives a 26% jump in the partner’s stock, signaling a positive partnership catalyst.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxPTS1NMGpCbnlFV2E2d1B1UHh0aUE4NEg2RDI1d1JCekRMQ1ZJVTZ6elc2Vmx2bXljWlFZcXlFaHFBdTRKV1dIT3Jvc3lLY1Fya3pjaml4cVZXY0FOXzEtZi1Semt3NExBX0x6ZTFRTnJicXlfZzRHQUJtb25QZUlQcmVscW5tVEl2c0hkS1Z3V2V3WUhkM1pHdE56eFhuaUYyb2w4akdJa0VqWnZnaXpnT0xLQk5LVUZ5OGFWTDBidjNDczdiNklVZVVLamUwcTJJSHoxcV8wbw?oc=5>

### AT&T settles with state AGs over data breaches - updated (T)
- Summary: AT&T resolves data breach lawsuits with state attorneys general.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNU21KVG03NE5pM1NLWkpSY2RpSm9lNmhMSEdOOFVhdlNXaV90bzVOT2xVQmZ1Ml96cjA2WU1tS29rc00zZ0dHdF9rOEJ3Y2FvanJzSHgwOFRnRXdPcC1jY1BscWcyU2NyVk0zczBENWEwSWhlbXNFTDlrSEc4M2tFWEdnclo3Yy1zZFVn?oc=5>

## RISKS

### Broadcom, AT&T face UVA lawsuit over semiconductor patents (T)
- Summary: AT&T faces a lawsuit over semiconductor patents, presenting a legal risk to the company.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQRldoaVVTM1IwZ0tIcHB3eGRoaWRDaUhTdzdIbFk2eHZPZUJ1a3B6T1I5MjZzZXZEVURzc0VpeE5mdGtyRVdNMGRiQXROU2xrY0ZneFRpc0s2aEpqZzdmMnJwaFJWd3ZZcy1pNXRPb2ZNbi1GODVtRExYM29RRzFxVktCRkZERGNHREVpX0tYQmhGTEl2NlZ6ejhn?oc=5>

### Goldman Sachs Raises Its AT&T Target to $30. Is It Still Too Low?
- Summary: Analyst raises AT&T target price to $30.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQLXNlUS1VeDc0SW81ZXV4UUNOQlpsVGR2cGU4N2FXbmZZQjJhdUVnMGNUZURXTW1ibWRubnRwdFVzeGxWVGdFdzIzT0REOXN4U1dQc2MySTRTTFVNdDBrblNUNllsQV9LNjBJV1V6dm9qX0h6Zkx5Qzc3dnR2eFBMeW9XRGtoR1VZVWItR0FHWnFCUQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **T** | **12.61** | **1.52** | **7.60** | **5.30** | **161,338,540,032.00 USD** | **2.26** |
| VZ | 12.86 | 1.97 | 7.70 | 1.50 | 208,929,193,984.00 USD | 34.40 |
| TMUS | 16.30 | 3.19 | 8.27 | 7.40 | 179,064,733,696.00 USD | -12.33 |
| BCE | 11.30 | 1.31 | 7.30 | 2.20 | 19,499,114,496.00 USD | -3.59 |

Peers fetched as_of: 2026-12-22; T reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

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

- https://news.google.com/rss/articles/CBMingFBVV95cUxQODh3bDdGTTR2clY3aUt3Rm5EWHo3dU5YRW9nNUxwTTZqem1IZFBxRHJkOXBMVnY5ZEdOMFQtWVVnaUZZaTFJZ1JtOFZya3V2TnFHeHZRMlZHa1VnMTk5QklmbzZCZHJoM2ZUUGZRWTNfWTNVNVVrcG9SdFNuRG8wVVE3WFdIV29uMVhxejM2Z01Bb2RqZnpmWkxZMG9TQQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQWEZhWjlJMG9PajRFMVlDTE9sY0JVdUJTV1BueVY3TXJtcWd3OE40ZnI0bzhLejRRQTRscDlQWFVBTFc4VHRvNzZGTjczODJ1NTl2dnNpU0NOVVREQnNjUEtnaEl1Nk9NOTZCY2dMMEZYeU4wU2ZVQ0xwa3Q0dzh3Y2lnRllxLWo5a0NkQ195WQ?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPYm5hWlljaklRYkNldXdDU2ROaEQ2VlNJM1A5dmxyOHdobmdhVFN4RExodkdpM3ViTXh3ckNGTGVfXzlzYmZYc0JWd0lydlg3MWZhUVdCWkJsb2pyaktXckJfaGNFSFJ1bVhJTjd0N0pyLWR5V1piRTRKekRXMjVBX1FSaTJzdWFuZkIxTWRCZThTcXpQRHFTUXdzQnVKVG51dWxPTkdqMVFTeEFlZzJsMFc4ZHh4ZXfSAbwBQVVfeXFMTzBaNVZWRF9hc3BWTjR4WDNpV0JSYjluUFdsUjRGeFR5SkhUQmFfRmtUVW96TndfQi1nUjc0N0l4eUh1a3RUYWo5a3pPeEZzU2NyMjlmOUw1eHhMakFZREJmTkNEQ2pySXBGa2NmQTFIVmdQZ05uQzlMX1BVYUg0YmFRT3JpXzJrcW1EdHpZblREb0R2TVpzNHRmeGpBcHJzNHR0Yy1oUFRaQm9EQkJKSWl3WU9uX0N2XzFHRHE?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQSmVOZVBhSnlGWkdGQXFtTTlmVjNidUVSdWdlREsteExxSWh3QzA0QVlUSlBvTWFQR3M1M3pSN0xMTEZ5MU96eTZzamw2QWlkMlNCNkg2a3lWb3JYc2dhTTRmZ3pBdDRlSW5ac2RvY2RCOTFUUV9nbmppREZydFgxcVFVSmMxTlpKUXVKNGx1UTFSRms?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxNcUZVam5iV2RCWGVTNUY2TGZ4YjFpNGFKN19wOVFpeGJ2RzluSE5MTkFjdjl2UmQwb0Y0aWMxTUM0N3hRLUdXVFJBM2NyUWJuZHkyd0otMjMtTHZ3Uk5NZGVlVXQ2bGFIZEg1QUc4T2lfYV83SmlEY3RqX3ladWxxWHpNV183Rzg?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxORUpZRWRJNXFNNUtIdUwySzZFMjBXVElPRXpSWUQ0OTZYdTZwY3VxblMtYnpUUFFkcWNOTlVXR3NTeUdLb1gwYVJBVGdaWFhPLWxYOU5NVF92SzFJOFZJTWNDUmU1VzBUWVRZZDlNa1JiSWxwcmlpTGptY1VYSnI5TUFqcC1JNFhTNWt1WmJGRWZFNXdNU2xoOWU5Tno1ZFpGeWNPV1E4UzZyUGJybU1QU1JFYw?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxPTS1NMGpCbnlFV2E2d1B1UHh0aUE4NEg2RDI1d1JCekRMQ1ZJVTZ6elc2Vmx2bXljWlFZcXlFaHFBdTRKV1dIT3Jvc3lLY1Fya3pjaml4cVZXY0FOXzEtZi1Semt3NExBX0x6ZTFRTnJicXlfZzRHQUJtb25QZUlQcmVscW5tVEl2c0hkS1Z3V2V3WUhkM1pHdE56eFhuaUYyb2w4akdJa0VqWnZnaXpnT0xLQk5LVUZ5OGFWTDBidjNDczdiNklVZVVLamUwcTJJSHoxcV8wbw?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE11bEFoSGtLUFo5RmxTWE1JSWk1Vi16SWFmek40enBscTBvWDNJejdKNEt5MjZtWnQ1RlVVdU1UUXhpVmVFa2ZtUjdvNVhoalVZTVJGeDNUSENjX29HVFBFZUdLVHhwbzVBMDBQU2Y4ZHNZdE8ybFhMVzVnWEdYd28?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNU21KVG03NE5pM1NLWkpSY2RpSm9lNmhMSEdOOFVhdlNXaV90bzVOT2xVQmZ1Ml96cjA2WU1tS29rc00zZ0dHdF9rOEJ3Y2FvanJzSHgwOFRnRXdPcC1jY1BscWcyU2NyVk0zczBENWEwSWhlbXNFTDlrSEc4M2tFWEdnclo3Yy1zZFVn?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQRldoaVVTM1IwZ0tIcHB3eGRoaWRDaUhTdzdIbFk2eHZPZUJ1a3B6T1I5MjZzZXZEVURzc0VpeE5mdGtyRVdNMGRiQXROU2xrY0ZneFRpc0s2aEpqZzdmMnJwaFJWd3ZZcy1pNXRPb2ZNbi1GODVtRExYM29RRzFxVktCRkZERGNHREVpX0tYQmhGTEl2NlZ6ejhn?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQLXNlUS1VeDc0SW81ZXV4UUNOQlpsVGR2cGU4N2FXbmZZQjJhdUVnMGNUZURXTW1ibWRubnRwdFVzeGxWVGdFdzIzT0REOXN4U1dQc2MySTRTTFVNdDBrblNUNllsQV9LNjBJV1V6dm9qX0h6Zkx5Qzc3dnR2eFBMeW9XRGtoR1VZVWItR0FHWnFCUQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
