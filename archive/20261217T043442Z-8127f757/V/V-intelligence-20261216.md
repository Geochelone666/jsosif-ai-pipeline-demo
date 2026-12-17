# V Intelligence Report

- ticker: **V**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/V/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/V/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:40:20.953863+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 3, 'ai': 4, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/V** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 8 named publishers; 2 exact duplicates; 12 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 418.9600 |
| Return 1D (%) | 0.4556 |
| Return 1W (%) | -4.7212 |
| Return 1M (%) | -1.7587 |
| Return YTD (%) | 20.4003 |
| Return 1Y (%) | 22.3540 |
| Annualized volatility (%) | 22.7583 |
| Beta vs SPY | 0.3407 |
| Max drawdown (%) | -17.1805 |
| Sharpe (rf=0) | 1.0031 |
| Downside deviation (rf=0, %) | 14.7541 |
| Sortino (rf=0) | 1.5473 |
| Historical VaR 95% (1D, %) | 1.9864 |
| Historical ES 95% (1D, %) | 3.0086 |
| Correlation vs SPY | 0.2319 |
| Tracking error vs SPY (%) | 24.3810 |
| P/E (trailing) | 34.01 |
| P/B | 21.86 |
| EV/EBITDA | 24.39 |
| Revenue growth (%) | 13.20 |
| Forward P/E (estimate) | 24.44 |
| Gross margin (%) | 97.68 |
| Operating margin (%) | 66.31 |
| Return on equity (%) | 63.51 |
| Free cash flow yield (%) | 2.69 |
| MA50 | 414.6972 |
| Close vs MA50 (%) | 1.0279 |
| MA200 | 357.2426 |
| Close vs MA200 (%) | 17.2760 |
| RSI (14, Wilder) | 46.9644 |
| MACD (12,26) | 3.4077 |
| MACD signal (9) | 5.4963 |
| MACD histogram | -2.0886 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'V': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 418.9600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.4556 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.7212 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.7587 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 20.4003 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 22.3540 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.7583 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.7541 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5473 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.9864 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0086 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2319 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.3810 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3407 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.1805 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0031 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.4428 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.6780 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.3070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 63.5070 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.6865 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.0065 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.9644 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.0886 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.0279 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 17.2760 -> Clearly above the moving-average trend level.

## TAILWINDS

### Visa to Sponsor Rawayana’s 3 Comeback Shows in Venezuela
- Summary: Visa sponsors entertainment shows in Venezuela, boosting brand visibility.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxNU0ZCaDNNMHdOMlZPMUJMSDNOTy00dVNOeUZIOHZrV3JzeklPX0kwWENQTGlRT0RZTUtNZFlSa3NRVmd0QkdnZTdnYmd3ZWZLc1l2UDNPSmNPRjV6ZDQ2dDl2dDdJSnpILVdxcGFhUGNwSkRvR3FMaW5lc3VqZDgxR2d2cGhCNjJkTFVLMy1sQW55WlNpTnVfNC1FV0pSMGM1Ujd4WWRkbXYtTnNscVNiS2x3?oc=5>

### Visa CEO McInerney’s Trust Gifts 16,820 Shares
- Summary: CEO gifts shares to trust, reflecting confidence in company value.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOaXJQOGszYmJfM09PZ0hIQ0MtMERfZUdERm1MZm55TUNzMkVDQ3Ftang4ZVdhamxUWG5SbWtMSlJfSDRQcGpYZS01N1dyb0N2NnVTYnF6M3JQb1dPR09zSHBud0lJcVRhOHJKNHI5U1JuVDZtUlRsNU9lV3RVeUstRDRCMm9PczNJM0pmaVZhLWVnR1hWSnNxQjlCOEZRTjZO?oc=5>

### Visa Tap to Phone Tops 1 Billion Transactions in 2026
- Summary: Visa’s tap‑to‑phone transactions surpassed 1 billion in 2026, indicating strong product adoption and revenue growth potential.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPSnpPYTBpNW1pSlBFYWRFUjl2UHVmcGtHMHA0WXdmMzBIbnh2UWV0Z0pBVDVxbUFsT19KODNHaUJjeVhwVE5yR3FOT3BmVl85V1FZeUxzemRsdzhCd3NvaHFMUk0yblU0a3h3c3czVVdVLWdZUFd4bEVDdV9mU2JEQ1psMVlfYnVxZXZTY3dtSTRPa3pTTXhwVkRfUkk4YmZMM0h6Nk9HN0JxbTVhNFFrdWphOGI?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Visa (V) Stock Sees Modest Fair Value Lift After Higher Analyst Targets
- Summary: Visa (V) Stock Sees Modest Fair Value Lift After Higher Analyst Targets
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNOFllZ3k2ai1jZi1vQUhiTUI0dG9QU1ktOTV0QllnelhmR2hadGZMVWpFWndLblZVYW5CT0E3UVI5UmhZVi0zeldmOTBhd0tONHNuVGZ4dmc1c04xaEgxcExMTzRsazlFMWhTZ2plcTZvREVNTER1RUg2eHlDMTRWVmZvREROUllLUDBrbDRlOXExeGc?oc=5>

### Visa Raised Its Dividend 16% After Buying Back $20.5 Billion of Stock
- Summary: Visa Raised Its Dividend 16% After Buying Back $20.5 Billion of Stock
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQLTRaUDlkbXo1TG91OTdTTUJJQlhhc3d3elB4NEp6V19xY3djamZxdjVjT2NqZEt1ODVBTHQ2SjFJbjE2M2E5dzN3dkxyaGVpTWNXYTRPSkxaR3V0am5BVXhHNUo4R3VJTjJ6X0JTcUU0dEI0c04xMHh6TjJzbW1QWnlmV1NIRDNSRjNrc3RBSUpnT094N1lnMmJSUWxOZWJ5X2RTQzN5QS1qVUw1TTl0NnpNZw?oc=5>

### Visa (V) Stock Looks Near Fair Value Today
- Summary: Visa (V) Stock Looks Near Fair Value Today
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNOExjWjNDcllUNkp4WmVIdkpmWTRiUHRla1AxNlV0bHRsZG4yOEVyNVYxb2dWdk93RE93RkJJRXpoN1ZnNXA3RWJDSjl1UUtRTDJGWGJzdEhOTUdwR3JieUxLRmtEb3hJQW9uZklIclJZTWcyaWlNMmRManctRlBCOGliTmM5T1BtUml0OGtYWTV2Zw?oc=5>

### Visa, Top Picks For 2027 With Upside To 56% — And What We Think
- Summary: Analysts project Visa’s stock could rise 56% by 2027 based on growth prospects.
- Date: 2026-12-11 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPZ1kxWGl3MzNHZDRVcmpNOWZTSGNfbnpjV0RWRXdINXcxOHpOMHgwMGhPYURIRUdrMmFlbGlNUERuNWdfNmVKa2xqTmtPVm84dWZYamNvc05sNVlQVVJnMUM3SktKMGJRM29IY3ZxVUcxd3Y3WXY3NExwdG1ma3k5cUJIRHRkWm9rcy1mV3ZRd0hHSDg?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **V** | **34.01** | **21.86** | **24.39** | **13.20** | **781,066,764,288.00 USD** | **22.35** |
| MA | 33.63 | 83.00 | 24.89 | 14.00 | 559,852,617,728.00 USD | 14.27 |
| PYPL | 10.24 | 2.31 | 7.45 | 2.00 | 44,581,429,248.00 USD | -11.50 |
| AXP | 16.29 | 5.42 | N/A | 11.30 | 193,836,466,176.00 USD | -23.22 |

Peers fetched as_of: 2026-12-16; V reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-01-26 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-05
- Revenue (latest available single quarter): 5,840,000,000.00 USD; period 2019-04-01/2019-06-30; fiscal year/reporting period 2019/Q3
- Net income (latest available single quarter): 5,628,000,000.00 USD; period 2026-04-01/2026-06-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1403161/000140316126000134/v-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMisgFBVV95cUxNU0ZCaDNNMHdOMlZPMUJMSDNOTy00dVNOeUZIOHZrV3JzeklPX0kwWENQTGlRT0RZTUtNZFlSa3NRVmd0QkdnZTdnYmd3ZWZLc1l2UDNPSmNPRjV6ZDQ2dDl2dDdJSnpILVdxcGFhUGNwSkRvR3FMaW5lc3VqZDgxR2d2cGhCNjJkTFVLMy1sQW55WlNpTnVfNC1FV0pSMGM1Ujd4WWRkbXYtTnNscVNiS2x3?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOaXJQOGszYmJfM09PZ0hIQ0MtMERfZUdERm1MZm55TUNzMkVDQ3Ftang4ZVdhamxUWG5SbWtMSlJfSDRQcGpYZS01N1dyb0N2NnVTYnF6M3JQb1dPR09zSHBud0lJcVRhOHJKNHI5U1JuVDZtUlRsNU9lV3RVeUstRDRCMm9PczNJM0pmaVZhLWVnR1hWSnNxQjlCOEZRTjZO?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPSnpPYTBpNW1pSlBFYWRFUjl2UHVmcGtHMHA0WXdmMzBIbnh2UWV0Z0pBVDVxbUFsT19KODNHaUJjeVhwVE5yR3FOT3BmVl85V1FZeUxzemRsdzhCd3NvaHFMUk0yblU0a3h3c3czVVdVLWdZUFd4bEVDdV9mU2JEQ1psMVlfYnVxZXZTY3dtSTRPa3pTTXhwVkRfUkk4YmZMM0h6Nk9HN0JxbTVhNFFrdWphOGI?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNOFllZ3k2ai1jZi1vQUhiTUI0dG9QU1ktOTV0QllnelhmR2hadGZMVWpFWndLblZVYW5CT0E3UVI5UmhZVi0zeldmOTBhd0tONHNuVGZ4dmc1c04xaEgxcExMTzRsazlFMWhTZ2plcTZvREVNTER1RUg2eHlDMTRWVmZvREROUllLUDBrbDRlOXExeGc?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQLTRaUDlkbXo1TG91OTdTTUJJQlhhc3d3elB4NEp6V19xY3djamZxdjVjT2NqZEt1ODVBTHQ2SjFJbjE2M2E5dzN3dkxyaGVpTWNXYTRPSkxaR3V0am5BVXhHNUo4R3VJTjJ6X0JTcUU0dEI0c04xMHh6TjJzbW1QWnlmV1NIRDNSRjNrc3RBSUpnT094N1lnMmJSUWxOZWJ5X2RTQzN5QS1qVUw1TTl0NnpNZw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQWnBHcjNibG85LTR2M0Z4ZldIbGVmdGloc0FPOS1NYlFldnNBbUFMRHBOVUhnSG55NjctLVlWaVZBUFI0NXc0N1kxNTY4SGhLWkNhMms2ZnVHOXM2aGFGemd0cHJ1S0xwZVl3eVFzdFBlYnBxQ2lSM1FycUFyZVIyUnB0NTV3TGRqcnV6Q0RPRmphQ0J5VmV0Q0dyWQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNOExjWjNDcllUNkp4WmVIdkpmWTRiUHRla1AxNlV0bHRsZG4yOEVyNVYxb2dWdk93RE93RkJJRXpoN1ZnNXA3RWJDSjl1UUtRTDJGWGJzdEhOTUdwR3JieUxLRmtEb3hJQW9uZklIclJZTWcyaWlNMmRManctRlBCOGliTmM5T1BtUml0OGtYWTV2Zw?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPZ1kxWGl3MzNHZDRVcmpNOWZTSGNfbnpjV0RWRXdINXcxOHpOMHgwMGhPYURIRUdrMmFlbGlNUERuNWdfNmVKa2xqTmtPVm84dWZYamNvc05sNVlQVVJnMUM3SktKMGJRM29IY3ZxVUcxd3Y3WXY3NExwdG1ma3k5cUJIRHRkWm9rcy1mV3ZRd0hHSDg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
