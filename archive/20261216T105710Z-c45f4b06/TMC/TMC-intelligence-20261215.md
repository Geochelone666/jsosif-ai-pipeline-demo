# TMC Intelligence Report

- ticker: **TMC**
- Report as_of: **2026-12-15**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/TMC/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TMC/key-statistics/
- AI analysis snapshot as_of: **2026-12-15**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-16T11:15:20.683820+00:00**
- AI status: **N/A: AI unavailable: Groq HTTP 429; check account limits and retry guidance**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 2, 'ai': 4, 'unknown': 5, 'irrelevant': 1})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/TMC** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 9 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1.8500 |
| Return 1D (%) | -4.6392 |
| Return 1W (%) | -13.1455 |
| Return 1M (%) | -19.9134 |
| Return YTD (%) | -70.0162 |
| Return 1Y (%) | -72.1386 |
| Annualized volatility (%) | 93.8935 |
| Beta vs SPY | 3.3251 |
| Max drawdown (%) | -83.8983 |
| Sharpe (rf=0) | -0.8806 |
| Downside deviation (rf=0, %) | 64.2424 |
| Sortino (rf=0) | -1.2870 |
| Historical VaR 95% (1D, %) | 8.7111 |
| Historical ES 95% (1D, %) | 11.7324 |
| Correlation vs SPY | 0.5466 |
| Tracking error vs SPY (%) | 86.4296 |
| P/E (trailing) | N/A |
| P/B | -18.99 |
| EV/EBITDA | -4.09 |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 0.00 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 0.47 |
| MA50 | 2.4191 |
| Close vs MA50 (%) | -23.5253 |
| MA200 | 4.1857 |
| Close vs MA200 (%) | -55.8016 |
| RSI (14, Wilder) | 39.7801 |
| MACD (12,26) | -0.1077 |
| MACD signal (9) | -0.1207 |
| MACD histogram | 0.0130 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TMC': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1.8500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -4.6392 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -13.1455 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -19.9134 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -70.0162 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -72.1386 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 93.8935 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 64.2424 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.2870 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 8.7111 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 11.7324 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5466 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 86.4296 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.3251 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -83.8983 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.8806 -> Negative risk-adjusted return.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.4719 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 39.7801 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0130 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -23.5253 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -55.8016 -> Clearly below the moving-average trend level.

## TAILWINDS

### The Metals Company Rises 13% With Seabed Application Certification
- Summary: The Metals Company Rises 13% With Seabed Application Certification
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOYkFHcEYxYXBnWThLTVJVRk5yRTlweW1wU0dJRVN1YzVSLVZwZ09kdi1EcldtcDdwSC1oN2tKNjlzSVN3Wk1XUnJTUThZdldGU2F0bHV6M2h6YnFubnVKYlRlX3RNbnFqdWxrM1hBQUhaQklfbF83bEV1RFpvejJ6MER5M1Y?oc=5>

## HEADWINDS

N/A: AI unavailable: Groq HTTP 429; check account limits and retry guidance

## CATALYSTS

### TMC the metals company faces earnings test as NOAA decision looms
- Summary: TMC the metals company faces earnings test as NOAA decision looms
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNZmZUbUtmRFI2MVd6ZGtKQ1Vsd3JOZGxCSTVUd0hIT0dtOUp5TjV2MWh1LTEzcGdHX01na19EX0RRZnVya1pVaE42aWtwNnRrZk8yQXU1WjNGTDNFbE1SLW8zbWVHT2ZxT2NVYlUxYm9udlVWVEdrdlhUQVdEUnppSzlIeEdLUjljWHhvX3JZREtMbDF0OHV6S1BmSi13d2c5M05tMVRONUNLb3JydEIxVlRnOVBPQzNKMk1XR2YyNTd5bGV2?oc=5>

### Earnings Flash (TMC) TMC the metals company Posts Q3 Per-Share Loss $0.06, vs. FactSet Est. of $0.07 Loss
- Summary: Q3 earnings miss: TMC reports a $0.06 per-share loss versus a $0.07 loss estimate, indicating weaker profitability.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxQLV84OTRneUlWTk1VaFpNTXhrQjZPdFVWZGp3NEEwTy1SU0RJODJDeHE2YW9yRE1BY0ItQjhmSV9JVERJOWZ5YzhMamNBM2J3MjFnSF8zRlQ0eS1xdzMtbFAtZXR1a1V3RklTeXV2S2psN2E4ejNZak03Umdyc1kxSFVKTTR5dmFzZWxLZzlZNmNUSGlNN2lrVVFUdDBJanhDU0gzOC12My1vQjIxNTAwRVFFUTdITkxDeXo2SUVUWjJtbkVSZk1FbUs1N0tOa0VfWDF1c1hEUnpfOUN5cTRZ?oc=5>

### TMC the metals Co Director Hess Gets 2.5M Stock Options
- Summary: Director Hess receives 2.5M stock options, boosting ownership incentives.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNY2hEaVNzQi1VREpqT0xNbVY0cFNkbDhRS2pMd0l5S3drZkNIRmF5OFhtQTVOV01zNzZrRGhnNFR3YmdDbTRTU0NpSGNfeGUyV2FTWldkN0lHRG5Sa1ZhYW1qb3NsdHJNOVZ3NW42dElpMUhvRzVjWHZGVUowdmtaOGRyT3FMZkNZR1hRREF6MVlEMFNTVTgyQU5TMHBrRHppeVFIRzhsa3lDcWtGNG1GRzZKcWU?oc=5>

### Independent Director of TMC the metals Picks Up 48% More Stock
- Summary: Director purchases additional shares, indicating confidence in company prospects.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxPVEx3dTF2YXFWN1JHV0M5VVlRdVg4bmgzci1FX013MlVPbGx2TWhaQWtNaWdGYllYQjUzRVVRTUhPS3NHVXBONV90eTcxSG9JQTVvZmNTTUNvQ1BFNHJPbTBsbTJsTHMyTzBKT2dkVlZEMU1iblJlejRXRmxJVU8zRzJtTWZWTEdVLXpFb0pLWU1UVF9UajlLc0V3TzdzTEJ1WlhIYzdyOWhZM3NCczk3eXRlcWxXbmZjYzhocGg5RzNCdlotUnJfTTc5SjhhUdIB0wFBVV95cUxQbjE3Y2hmNWNXVWl5OUtFX2RBbXhyUW9jV0ItQ04zVzJQN0dUbTB3bkJnLTJRcXM0OFZqOXRwajVpcGV5X0FuLUJ1eGlDYzFpZmZLN3BfcXp0cHlHa2VQN0xueFpXdzdaaXN3TEc0MHpzLWl6djNuLWFORndxeTFGLTdBbFUxNkN5VlowU3FWZTVxZWlfOVIwZENFbXNkREJONjRhQ3pCRVF2S255Ulk5RUZxVUpkdDV5amJVUzBNWVI2UFBfZ2lqSEFVeVFOb1RNQzlN?oc=5>

### Form 4 TMC the metals Co Inc. For: 12 October By Investing.com
- Summary: Insider filing of a Form 4 transaction by TMC, indicating a recent share trade.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPUDNkZWxzWENJV2wyRXlFZWZJeWtYcDBodzM1eEFBWEVndk1scVlLSE1iQVllemdZU0tCd1ZqeGN2a1dSX3pzOVNvd2NtdWhnMG8tcldYeWZJRWxGZ1F5bzNtNUJmVFl6VXhOUmRSejk2akdveEVmY3BtMndHMmNlOFBZeE4zSGw4eGxEUmotNmJ2ZDczRWlnZzJSTnUzTTBqMU1CMmhkNA?oc=5>

## RISKS

N/A: AI unavailable: Groq HTTP 429; check account limits and retry guidance

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TMC** | **N/A** | **-18.99** | **-4.09** | **N/A** | **1,064,066,752.00 USD** | **-72.14** |
| MP | N/A | 3.03 | 95.86 | 190.90 | 5,914,931,200.00 USD | -39.99 |
| LAC | 2.92 | 0.26 | -20.59 | N/A | 396,201,472.00 USD | -78.32 |
| VALE | 59.44 | 1.04 | 1.85 | -3.90 | 40,472,313,856.00 USD | -22.43 |

Peers fetched as_of: 2026-12-15; TMC reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-03-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-15

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-12
- Revenue (latest available single quarter): 410,000.00 USD; period 2024-04-01/2024-06-30; fiscal year/reporting period 2024/Q2
- Net income (latest available single quarter): -28,361,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1798562/000162828026073463/tmc-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMihAFBVV95cUxOYkFHcEYxYXBnWThLTVJVRk5yRTlweW1wU0dJRVN1YzVSLVZwZ09kdi1EcldtcDdwSC1oN2tKNjlzSVN3Wk1XUnJTUThZdldGU2F0bHV6M2h6YnFubnVKYlRlX3RNbnFqdWxrM1hBQUhaQklfbF83bEV1RFpvejJ6MER5M1Y?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNZmZUbUtmRFI2MVd6ZGtKQ1Vsd3JOZGxCSTVUd0hIT0dtOUp5TjV2MWh1LTEzcGdHX01na19EX0RRZnVya1pVaE42aWtwNnRrZk8yQXU1WjNGTDNFbE1SLW8zbWVHT2ZxT2NVYlUxYm9udlVWVEdrdlhUQVdEUnppSzlIeEdLUjljWHhvX3JZREtMbDF0OHV6S1BmSi13d2c5M05tMVRONUNLb3JydEIxVlRnOVBPQzNKMk1XR2YyNTd5bGV2?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxQLV84OTRneUlWTk1VaFpNTXhrQjZPdFVWZGp3NEEwTy1SU0RJODJDeHE2YW9yRE1BY0ItQjhmSV9JVERJOWZ5YzhMamNBM2J3MjFnSF8zRlQ0eS1xdzMtbFAtZXR1a1V3RklTeXV2S2psN2E4ejNZak03Umdyc1kxSFVKTTR5dmFzZWxLZzlZNmNUSGlNN2lrVVFUdDBJanhDU0gzOC12My1vQjIxNTAwRVFFUTdITkxDeXo2SUVUWjJtbkVSZk1FbUs1N0tOa0VfWDF1c1hEUnpfOUN5cTRZ?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNY2hEaVNzQi1VREpqT0xNbVY0cFNkbDhRS2pMd0l5S3drZkNIRmF5OFhtQTVOV01zNzZrRGhnNFR3YmdDbTRTU0NpSGNfeGUyV2FTWldkN0lHRG5Sa1ZhYW1qb3NsdHJNOVZ3NW42dElpMUhvRzVjWHZGVUowdmtaOGRyT3FMZkNZR1hRREF6MVlEMFNTVTgyQU5TMHBrRHppeVFIRzhsa3lDcWtGNG1GRzZKcWU?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxPVEx3dTF2YXFWN1JHV0M5VVlRdVg4bmgzci1FX013MlVPbGx2TWhaQWtNaWdGYllYQjUzRVVRTUhPS3NHVXBONV90eTcxSG9JQTVvZmNTTUNvQ1BFNHJPbTBsbTJsTHMyTzBKT2dkVlZEMU1iblJlejRXRmxJVU8zRzJtTWZWTEdVLXpFb0pLWU1UVF9UajlLc0V3TzdzTEJ1WlhIYzdyOWhZM3NCczk3eXRlcWxXbmZjYzhocGg5RzNCdlotUnJfTTc5SjhhUdIB0wFBVV95cUxQbjE3Y2hmNWNXVWl5OUtFX2RBbXhyUW9jV0ItQ04zVzJQN0dUbTB3bkJnLTJRcXM0OFZqOXRwajVpcGV5X0FuLUJ1eGlDYzFpZmZLN3BfcXp0cHlHa2VQN0xueFpXdzdaaXN3TEc0MHpzLWl6djNuLWFORndxeTFGLTdBbFUxNkN5VlowU3FWZTVxZWlfOVIwZENFbXNkREJONjRhQ3pCRVF2S255Ulk5RUZxVUpkdDV5amJVUzBNWVI2UFBfZ2lqSEFVeVFOb1RNQzlN?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPUDNkZWxzWENJV2wyRXlFZWZJeWtYcDBodzM1eEFBWEVndk1scVlLSE1iQVllemdZU0tCd1ZqeGN2a1dSX3pzOVNvd2NtdWhnMG8tcldYeWZJRWxGZ1F5bzNtNUJmVFl6VXhOUmRSejk2akdveEVmY3BtMndHMmNlOFBZeE4zSGw4eGxEUmotNmJ2ZDczRWlnZzJSTnUzTTBqMU1CMmhkNA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
