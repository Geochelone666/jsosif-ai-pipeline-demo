# NVO Intelligence Report

- ticker: **NVO**
- Report as_of: **2027-01-01**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/NVO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVO/key-statistics/
- AI analysis snapshot as_of: **2027-01-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-02T05:02:51.144191+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 1, 'ai': 7, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20270101T051715Z-58433a06/NVO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 5 named publishers; 0 exact duplicates; 11 HTTPS source links; largest publisher share 36.36%; oldest publication 2026-12-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 39.7000 |
| Return 1D (%) | -0.3264 |
| Return 1W (%) | 0.2272 |
| Return 1M (%) | -3.5002 |
| Return YTD (%) | -18.0780 |
| Return 1Y (%) | -18.0780 |
| Annualized volatility (%) | 44.0481 |
| Beta vs SPY | 0.7740 |
| Max drawdown (%) | -43.6699 |
| Sharpe (rf=0) | -0.2290 |
| Downside deviation (rf=0, %) | 33.6811 |
| Sortino (rf=0) | -0.2995 |
| Historical VaR 95% (1D, %) | 3.1211 |
| Historical ES 95% (1D, %) | 7.0669 |
| Correlation vs SPY | 0.2792 |
| Tracking error vs SPY (%) | 42.4492 |
| P/E (trailing) | 10.05 |
| P/B | 5.35 |
| EV/EBITDA | 1.45 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 11.30 |
| Gross margin (%) | 83.33 |
| Operating margin (%) | 50.78 |
| Return on equity (%) | 58.38 |
| Free cash flow yield (%) | N/A |
| MA50 | 40.1160 |
| Close vs MA50 (%) | -1.0370 |
| MA200 | 42.2662 |
| Close vs MA200 (%) | -6.0715 |
| RSI (14, Wilder) | 48.1533 |
| MACD (12,26) | -0.1615 |
| MACD signal (9) | -0.1870 |
| MACD histogram | 0.0255 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVO': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 39.7000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3264 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.2272 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.5002 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -18.0780 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -18.0780 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.0481 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.6811 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.2995 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1211 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 7.0669 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2792 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 42.4492 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7740 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.6699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.2290 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.3027 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 83.3330 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 50.7790 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 58.3840 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 10.0506 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.1533 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0255 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.0370 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.0715 -> Clearly below the moving-average trend level.

## TAILWINDS

### Novo Nordisk Could Make a Major Comeback in 2027. Here's What Needs to Go Right
- Summary: Positive outlook for 2027, highlighting factors needed for a major comeback.
- Date: 2027-01-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNRWIyTnNUZ3I4SHptZE9SR3ZzTjJLVUo5bEVLMTBvUW96RTF4THo2QUdzQWpwbHFYbWI3VF9MYW9xd3c1LUZVb2tHLThMRkxRME44Q3FVQkJuZDVvb1lmNnpwZFJ6VU0wVHh1VnpSZnhaQkpDZzEwalNpajVIVm4xR0FibWJMY3NjRkNkdHAxa3JfQW1GMUFGcTZRYi1EcUJWdXpMeDBLV05vVlV6d3BNSjBTekhqQnNtdmhqSVl3?oc=5>

### Novo Nordisk (NVO) Stock Forecast & Price Prediction for 2027, 2028, 2029–2030, 2040 and Beyond
- Summary: Long‑term price predictions suggesting sustained growth.
- Date: 2026-12-31 | Impact: medium | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxQZmZSUzFxWjlyX2Y5WVZVVWJEMTBYdGktcDJ5Yl9udkM2NGZlNkZGZ1NVaTRHdFlOekRpVnB0V2trNTBzRDk3VE1vQ3FEN3NBbGtZbDM2R0hVa1gxNHIyaVZ3VkpCZ19iZGZQQkdBNE9YRFQ5UUEza0Q3QXlRTnlMTUp4cFA?oc=5>

### Could Glemway Make Novo Nordisk the Comeback Stock of 2027?
- Summary: Positive speculation that Glemway could boost NVO’s comeback prospects.
- Date: 2027-01-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQcFZIbHU3UnJkZEdqRUh6SG9FcmJSUnB1TkpnSTFIY1ZuMEk3bzJiQmdaR1ZUSWtQMUhlWlpsSTh4S1FyUHJnak55ekhlNl9weEZDeVRBWnF4YUtkcnVRMlUyeXBLakxpYURhRkoxOXFkem9fYWhNSUFhUkc5UUtVZmMxU2VCYlV1bUVNQ2gwbHU2aUw4WE5jdFQtWFE5Q01ZTjh3?oc=5>

## HEADWINDS

### Why Novo Nordisk (NVO) Dipped More Than Broader Market Today
- Summary: Shares fell, outpacing the market, indicating short‑term weakness.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOSEZZa0NGUDY2SmJJQjVpUWJGSW5KV2FFcE9VQnlNdmFGR2tKaFRsRklxRDRtV3h5dWNqVmJuazRNTmN2QXRVem1vWGs5RUQxNVVXdHJ3VmhkdjJRejNSZUtiXzBBWmV5SWRwTHZzc3UzS29UZlA0NEFmN05mQkhLZkwtbktvWUFqbG5SS3Y3VGlrRlpHZkJ3?oc=5>

### Novo Nordisk (NYSE: NVO) Trades At Deep Valuation Discount As Earnings Outlook Darkens
- Summary: Negative earnings outlook leading to deep valuation discount.
- Date: 2027-01-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxONkVvV3NwbHBBcWp2U1U0R0hmRGJJd1ZDSkdXcHJ1NXZXYjlUeENxUmtqMHZ1RnVQOHE1OU9JUDdBNDU1SXIxY01BNXFHLUtDTElFOXZFcGJwYVowQk04cGpCaXJvckVKMVphMEZrVVNTYVA1S2d2RGdJN0pLa0tRN2c1b0I3Y2hsdGFUNzZ3OHhEYXEyWTFnalQzNC1aQjFraGhOd0pRd1RkTzlTY0JObGdTeG96WjR1QkZSZnEtWHc4U2xNc3pZWVQtcTQ?oc=5>

## CATALYSTS

### Novo Nordisk Lost Its Crown, Launched a Pill, and Everyone Left—I Can’t Stop Buying
- Summary: Novo Nordisk Lost Its Crown, Launched a Pill, and Everyone Left—I Can’t Stop Buying
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNYnZVQmQtMFZzOXJuVi13eENSV0Y0RWQySXZndkF0SndqLVk0MmYyQnM1YThtVU5SM1hEUTVTXzBEdUJ3SUphSm5LRlNfZ2hyNDlFQ0JocWFsOFB5VDdWU2NSNlcxZHhiUmVGVlJGQnpmNWd2dk1pVHUxX2d4SE81TUFwRnN6TF9xbmotbDlrQW5mNHdSN0wtMg?oc=5>

### What Is Novo Nordisk (NVO) Signaling With Its Higher 2026 Guidance?
- Summary: Company issued higher 2026 guidance.
- Date: 2026-12-31 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOS3dRc0l5RllCTVB5bmJqaWlMY01PV25ad1J4cVBBaFVjNF9BVjcwRDFmUV9rRTRpb3BOYU4yS0tiRUJ0bG1rOUw3TDBsR2p3SlowVFNTQ2dmUXF2X1dScFlRc1lrSDZibWsyZFBJZVBCNXlnWVRPN1ZRdks2RTZVZVhzQWsxZ05LQjRqaVdUaUpoTDduRGhjM1dn?oc=5>

### Novo Nordisk's Next Big Catalyst Arrives in January (Hint: It's a Weight-Loss Drug)
- Summary: Novo Nordisk announces a new weight‑loss drug expected to launch in January, potentially boosting sales and market share.
- Date: 2026-12-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNbDFrQmNVcWNWX0NsVjZxNGlXU2VkcXAxQXBjNWRLYTFCdGhoamVqa2x0d3B6ek83RUlhVkM2OWxCcWVZMmJOT0QzNGJGaFZrdC10N0hDdmFEeFVIM3pFckRYLXo5dXFQX1VCMjYwSF9UMDQ3dkJDTmJBN0NiRC1YelQxclA4SzFraF9BUFF1UF9sX3RaV2Q4QUdNdktYSW9jZDJGUDZFMDlOVHZSa2JQenpmejR4MDlKRm1PTDJ3LUM?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVO** | **10.05** | **5.35** | **1.45** | **5.60** | **174,736,244,736.00 USD** | **-18.08** |
| LLY | 43.06 | 29.36 | 26.38 | 38.60 | 1,181,778,182,144.00 USD | 24.20 |
| ROG.SW | N/A | N/A | N/A | N/A | N/A unknown currency | N/A |
| SAN.PA | 29.30 | 1.66 | 9.15 | 15.70 | 121,015,517,184.00 EUR | 28.64 |

Peers fetched as_of: 2027-01-01; NVO reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2027-01-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: N/A
- Filing date: N/A
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: N/A

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMivgFBVV95cUxNRWIyTnNUZ3I4SHptZE9SR3ZzTjJLVUo5bEVLMTBvUW96RTF4THo2QUdzQWpwbHFYbWI3VF9MYW9xd3c1LUZVb2tHLThMRkxRME44Q3FVQkJuZDVvb1lmNnpwZFJ6VU0wVHh1VnpSZnhaQkpDZzEwalNpajVIVm4xR0FibWJMY3NjRkNkdHAxa3JfQW1GMUFGcTZRYi1EcUJWdXpMeDBLV05vVlV6d3BNSjBTekhqQnNtdmhqSVl3?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxQZmZSUzFxWjlyX2Y5WVZVVWJEMTBYdGktcDJ5Yl9udkM2NGZlNkZGZ1NVaTRHdFlOekRpVnB0V2trNTBzRDk3VE1vQ3FEN3NBbGtZbDM2R0hVa1gxNHIyaVZ3VkpCZ19iZGZQQkdBNE9YRFQ5UUEza0Q3QXlRTnlMTUp4cFA?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQcFZIbHU3UnJkZEdqRUh6SG9FcmJSUnB1TkpnSTFIY1ZuMEk3bzJiQmdaR1ZUSWtQMUhlWlpsSTh4S1FyUHJnak55ekhlNl9weEZDeVRBWnF4YUtkcnVRMlUyeXBLakxpYURhRkoxOXFkem9fYWhNSUFhUkc5UUtVZmMxU2VCYlV1bUVNQ2gwbHU2aUw4WE5jdFQtWFE5Q01ZTjh3?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOSEZZa0NGUDY2SmJJQjVpUWJGSW5KV2FFcE9VQnlNdmFGR2tKaFRsRklxRDRtV3h5dWNqVmJuazRNTmN2QXRVem1vWGs5RUQxNVVXdHJ3VmhkdjJRejNSZUtiXzBBWmV5SWRwTHZzc3UzS29UZlA0NEFmN05mQkhLZkwtbktvWUFqbG5SS3Y3VGlrRlpHZkJ3?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxONkVvV3NwbHBBcWp2U1U0R0hmRGJJd1ZDSkdXcHJ1NXZXYjlUeENxUmtqMHZ1RnVQOHE1OU9JUDdBNDU1SXIxY01BNXFHLUtDTElFOXZFcGJwYVowQk04cGpCaXJvckVKMVphMEZrVVNTYVA1S2d2RGdJN0pLa0tRN2c1b0I3Y2hsdGFUNzZ3OHhEYXEyWTFnalQzNC1aQjFraGhOd0pRd1RkTzlTY0JObGdTeG96WjR1QkZSZnEtWHc4U2xNc3pZWVQtcTQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNYnZVQmQtMFZzOXJuVi13eENSV0Y0RWQySXZndkF0SndqLVk0MmYyQnM1YThtVU5SM1hEUTVTXzBEdUJ3SUphSm5LRlNfZ2hyNDlFQ0JocWFsOFB5VDdWU2NSNlcxZHhiUmVGVlJGQnpmNWd2dk1pVHUxX2d4SE81TUFwRnN6TF9xbmotbDlrQW5mNHdSN0wtMg?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOS3dRc0l5RllCTVB5bmJqaWlMY01PV25ad1J4cVBBaFVjNF9BVjcwRDFmUV9rRTRpb3BOYU4yS0tiRUJ0bG1rOUw3TDBsR2p3SlowVFNTQ2dmUXF2X1dScFlRc1lrSDZibWsyZFBJZVBCNXlnWVRPN1ZRdks2RTZVZVhzQWsxZ05LQjRqaVdUaUpoTDduRGhjM1dn?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNbDFrQmNVcWNWX0NsVjZxNGlXU2VkcXAxQXBjNWRLYTFCdGhoamVqa2x0d3B6ek83RUlhVkM2OWxCcWVZMmJOT0QzNGJGaFZrdC10N0hDdmFEeFVIM3pFckRYLXo5dXFQX1VCMjYwSF9UMDQ3dkJDTmJBN0NiRC1YelQxclA4SzFraF9BUFF1UF9sX3RaV2Q4QUdNdktYSW9jZDJGUDZFMDlOVHZSa2JQenpmejR4MDlKRm1PTDJ3LUM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
