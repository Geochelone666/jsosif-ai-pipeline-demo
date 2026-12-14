# TMC Intelligence Report

- ticker: **TMC**
- Report as_of: **2026-12-13**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/TMC/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TMC/key-statistics/
- AI analysis snapshot as_of: **2026-12-13**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-14T12:20:31.265148+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 5, 'rule': 1, 'ai': 3, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261212T133627Z-f4c1c8fd/TMC** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 5 unique headlines; 4 named publishers; 0 exact duplicates; 5 HTTPS source links; largest publisher share 40.0%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1.9400 |
| Return 1D (%) | -1.5228 |
| Return 1W (%) | -15.6522 |
| Return 1M (%) | -20.9776 |
| Return YTD (%) | -68.5575 |
| Return 1Y (%) | -73.6771 |
| Annualized volatility (%) | 94.1201 |
| Beta vs SPY | 3.3512 |
| Max drawdown (%) | -83.8983 |
| Sharpe (rf=0) | -0.9568 |
| Downside deviation (rf=0, %) | 64.7562 |
| Sortino (rf=0) | -1.3907 |
| Historical VaR 95% (1D, %) | 8.8909 |
| Historical ES 95% (1D, %) | 11.8242 |
| Correlation vs SPY | 0.5484 |
| Tracking error vs SPY (%) | 86.6373 |
| P/E (trailing) | N/A |
| P/B | -19.60 |
| EV/EBITDA | -4.24 |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 0.00 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 0.46 |
| MA50 | 2.4579 |
| Close vs MA50 (%) | -21.0708 |
| MA200 | 4.2078 |
| Close vs MA200 (%) | -53.8949 |
| RSI (14, Wilder) | 41.8998 |
| MACD (12,26) | -0.0940 |
| MACD signal (9) | -0.1239 |
| MACD histogram | 0.0299 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TMC': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1.9400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.5228 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -15.6522 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -20.9776 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -68.5575 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -73.6771 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 94.1201 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 64.7562 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.3907 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 8.8909 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 11.8242 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5484 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 86.6373 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.3512 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -83.8983 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.9568 -> Negative risk-adjusted return.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.4573 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.8998 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0299 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -21.0708 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -53.8949 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### TMC the metals company faces earnings test as NOAA decision looms
- Summary: TMC the metals company faces earnings test as NOAA decision looms
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNZmZUbUtmRFI2MVd6ZGtKQ1Vsd3JOZGxCSTVUd0hIT0dtOUp5TjV2MWh1LTEzcGdHX01na19EX0RRZnVya1pVaE42aWtwNnRrZk8yQXU1WjNGTDNFbE1SLW8zbWVHT2ZxT2NVYlUxYm9udlVWVEdrdlhUQVdEUnppSzlIeEdLUjljWHhvX3JZREtMbDF0OHV6S1BmSi13d2c5M05tMVRONUNLb3JydEIxVlRnOVBPQzNKMk1XR2YyNTd5bGV2?oc=5>

### Earnings Flash (TMC) TMC the metals company Posts Q3 Per-Share Loss $0.06, vs. FactSet Est. of $0.07 Loss
- Summary: Q3 earnings miss: TMC reports a $0.06 per-share loss versus a $0.07 loss estimate, indicating weaker profitability.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxQLV84OTRneUlWTk1VaFpNTXhrQjZPdFVWZGp3NEEwTy1SU0RJODJDeHE2YW9yRE1BY0ItQjhmSV9JVERJOWZ5YzhMamNBM2J3MjFnSF8zRlQ0eS1xdzMtbFAtZXR1a1V3RklTeXV2S2psN2E4ejNZak03Umdyc1kxSFVKTTR5dmFzZWxLZzlZNmNUSGlNN2lrVVFUdDBJanhDU0gzOC12My1vQjIxNTAwRVFFUTdITkxDeXo2SUVUWjJtbkVSZk1FbUs1N0tOa0VfWDF1c1hEUnpfOUN5cTRZ?oc=5>

### TMC the metals Co (TMC) director Sheila Khama buys 3,700 shares at $2.52 apiece.
- Summary: Director Sheila Khama purchases 3,700 shares of TMC at $2.52 each, indicating personal investment in the company.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxOUWVDZUx5YktfZkpFLVY0V0s0eGNYaWROU2Yxdk5jR0hnOHk2eWZrekZBbWxZcUdjM1M0bkZpUFhZWUdtQVhIV1JSQ2ozRzF1UW40ZkR3RUwwZzVMdUI2OVROQllCNW1FaUxTQjlnaWw4VjFHZFZ3M1g5eXBCWDBRVWtqUnBsRndGa1ZPV2JpRXRxbTBLYTYwTzJ5T19WY3BiMEhvdExOMHNMbXFSVGdBNmdnOG4?oc=5>

### Independent Director of TMC the metals Picks Up 48% More Stock
- Summary: Director purchases additional shares, indicating confidence in company prospects.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxPVEx3dTF2YXFWN1JHV0M5VVlRdVg4bmgzci1FX013MlVPbGx2TWhaQWtNaWdGYllYQjUzRVVRTUhPS3NHVXBONV90eTcxSG9JQTVvZmNTTUNvQ1BFNHJPbTBsbTJsTHMyTzBKT2dkVlZEMU1iblJlejRXRmxJVU8zRzJtTWZWTEdVLXpFb0pLWU1UVF9UajlLc0V3TzdzTEJ1WlhIYzdyOWhZM3NCczk3eXRlcWxXbmZjYzhocGg5RzNCdlotUnJfTTc5SjhhUdIB0wFBVV95cUxQbjE3Y2hmNWNXVWl5OUtFX2RBbXhyUW9jV0ItQ04zVzJQN0dUbTB3bkJnLTJRcXM0OFZqOXRwajVpcGV5X0FuLUJ1eGlDYzFpZmZLN3BfcXp0cHlHa2VQN0xueFpXdzdaaXN3TEc0MHpzLWl6djNuLWFORndxeTFGLTdBbFUxNkN5VlowU3FWZTVxZWlfOVIwZENFbXNkREJONjRhQ3pCRVF2S255Ulk5RUZxVUpkdDV5amJVUzBNWVI2UFBfZ2lqSEFVeVFOb1RNQzlN?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TMC** | **N/A** | **-19.60** | **-4.24** | **N/A** | **1,098,026,368.00 USD** | **-73.68** |
| MP | N/A | 3.22 | 101.72 | 190.90 | 6,280,380,416.00 USD | -41.29 |
| LAC | 3.11 | 0.27 | -21.00 | N/A | 422,614,912.00 USD | -78.99 |
| VALE | 63.00 | 1.11 | 1.88 | -3.90 | 42,898,096,128.00 USD | -17.86 |

Peers fetched as_of: 2026-12-13; TMC reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-03-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-13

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

- https://news.google.com/rss/articles/CBMixAFBVV95cUxNZmZUbUtmRFI2MVd6ZGtKQ1Vsd3JOZGxCSTVUd0hIT0dtOUp5TjV2MWh1LTEzcGdHX01na19EX0RRZnVya1pVaE42aWtwNnRrZk8yQXU1WjNGTDNFbE1SLW8zbWVHT2ZxT2NVYlUxYm9udlVWVEdrdlhUQVdEUnppSzlIeEdLUjljWHhvX3JZREtMbDF0OHV6S1BmSi13d2c5M05tMVRONUNLb3JydEIxVlRnOVBPQzNKMk1XR2YyNTd5bGV2?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxQLV84OTRneUlWTk1VaFpNTXhrQjZPdFVWZGp3NEEwTy1SU0RJODJDeHE2YW9yRE1BY0ItQjhmSV9JVERJOWZ5YzhMamNBM2J3MjFnSF8zRlQ0eS1xdzMtbFAtZXR1a1V3RklTeXV2S2psN2E4ejNZak03Umdyc1kxSFVKTTR5dmFzZWxLZzlZNmNUSGlNN2lrVVFUdDBJanhDU0gzOC12My1vQjIxNTAwRVFFUTdITkxDeXo2SUVUWjJtbkVSZk1FbUs1N0tOa0VfWDF1c1hEUnpfOUN5cTRZ?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxOUWVDZUx5YktfZkpFLVY0V0s0eGNYaWROU2Yxdk5jR0hnOHk2eWZrekZBbWxZcUdjM1M0bkZpUFhZWUdtQVhIV1JSQ2ozRzF1UW40ZkR3RUwwZzVMdUI2OVROQllCNW1FaUxTQjlnaWw4VjFHZFZ3M1g5eXBCWDBRVWtqUnBsRndGa1ZPV2JpRXRxbTBLYTYwTzJ5T19WY3BiMEhvdExOMHNMbXFSVGdBNmdnOG4?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxPVEx3dTF2YXFWN1JHV0M5VVlRdVg4bmgzci1FX013MlVPbGx2TWhaQWtNaWdGYllYQjUzRVVRTUhPS3NHVXBONV90eTcxSG9JQTVvZmNTTUNvQ1BFNHJPbTBsbTJsTHMyTzBKT2dkVlZEMU1iblJlejRXRmxJVU8zRzJtTWZWTEdVLXpFb0pLWU1UVF9UajlLc0V3TzdzTEJ1WlhIYzdyOWhZM3NCczk3eXRlcWxXbmZjYzhocGg5RzNCdlotUnJfTTc5SjhhUdIB0wFBVV95cUxQbjE3Y2hmNWNXVWl5OUtFX2RBbXhyUW9jV0ItQ04zVzJQN0dUbTB3bkJnLTJRcXM0OFZqOXRwajVpcGV5X0FuLUJ1eGlDYzFpZmZLN3BfcXp0cHlHa2VQN0xueFpXdzdaaXN3TEc0MHpzLWl6djNuLWFORndxeTFGLTdBbFUxNkN5VlowU3FWZTVxZWlfOVIwZENFbXNkREJONjRhQ3pCRVF2S255Ulk5RUZxVUpkdDV5amJVUzBNWVI2UFBfZ2lqSEFVeVFOb1RNQzlN?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
