# BMO.TO Intelligence Report

- ticker: **BMO.TO**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/BMO.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BMO.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T12:57:38.215461+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 3, 'rule': 0, 'ai': 2, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **1** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/BMO.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 3 unique headlines; 2 named publishers; 0 exact duplicates; 3 HTTPS source links; largest publisher share 66.67%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 226.2700 |
| Return 1D (%) | -0.6193 |
| Return 1W (%) | -2.4320 |
| Return 1M (%) | -7.9380 |
| Return YTD (%) | 30.9102 |
| Return 1Y (%) | 33.1663 |
| Annualized volatility (%) | 20.4962 |
| Beta vs SPY | 0.7783 |
| Max drawdown (%) | -12.9757 |
| Sharpe (rf=0) | 1.5060 |
| Downside deviation (rf=0, %) | 13.9550 |
| Sortino (rf=0) | 2.2119 |
| Historical VaR 95% (1D, %) | 2.1035 |
| Historical ES 95% (1D, %) | 2.7378 |
| Correlation vs SPY | 0.5727 |
| Tracking error vs SPY (%) | 17.2785 |
| P/E (trailing) | 17.82 |
| P/B | 1.84 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 4.30 |
| Forward P/E (estimate) | 12.29 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 38.62 |
| Return on equity (%) | 10.76 |
| Free cash flow yield (%) | N/A |
| MA50 | 235.0110 |
| Close vs MA50 (%) | -3.7194 |
| MA200 | 225.7836 |
| Close vs MA200 (%) | 0.2154 |
| RSI (14, Wilder) | 41.5802 |
| MACD (12,26) | -3.0420 |
| MACD signal (9) | -2.9339 |
| MACD histogram | -0.1081 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BMO.TO': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 226.2700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.6193 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.4320 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.9380 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 30.9102 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 33.1663 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.4962 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.9550 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.2119 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1035 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7378 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5727 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 17.2785 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7783 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -12.9757 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.5060 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.2928 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.6210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.7570 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.8165 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.5802 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1081 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.7194 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 0.2154 -> Slightly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Earnings Flash (BMO.TO) BMO Financial Group Reports Q4 Revenue CA$9.67B, vs. FactSet Est of CA$9.82B
- Summary: BMO reported Q4 revenue of CA$9.67B, slightly below FactSet estimates, indicating a modest revenue shortfall.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxQSkZHcWxxMmVObVJHdkUtVjd4ZEZyRWY5OVZJS3VGMmstV2N4MVFxT2NVSk5QTW9vd2llWDR1Si1YQXBxMkpPV0p4QTh2Z1pwcDVISG9oN0lOSkhzb0xnUnN0MC1jZ3RIM1hWa3VpNWE3S0ZkSEpFMENLLUdWQ0MyTGowZ3JjZGVlZzViSWhPZlZDcm1MSHdJNG5xQWJ3TG5DWi1MNkpTNWJlRmFic1JVU1VhTlI0WTNDYWpDbjdQNC1rc2QtM1pqenhCeUtjbG9TQ0NvX2JoaDJSRTJ2MXJsOEo4WQ?oc=5>

### Earnings Flash (BMO.TO) BMO Financial Group Posts Q4 Adjusted EPS CA$3.74 vs. FactSet Est of CA$3.71
- Summary: BMO's Q4 adjusted EPS of CA$3.74 beat FactSet estimates of CA$3.71, showing stronger profitability.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxPMXBzbWQyX2ZDUFBpaGdELW4wZE1jWGtJT3RlcjU0Uy1sVy0zc3NDRFgwZVpkaFJtUUhkRURNZ0V3YVNPbklXcE0wMVBxYTZpMGNOMXNKZzVfVmxVS2dKU3MxZXdJaXlXbmRGVjY3LWtvZlFrSUpoMHM2WHc4Y2JGOG1NaVBaT294LXlVTUt6cGIzNjl2RjdEQ3YtdFhRSGVCNnNYTms4S2doNGFQelVEOWR6QlNxYXBraXYwUkhVc3dvZWtaZzMyU3dWVkZvRjJOOWszWG1tdXpxZTRfd3YtNGk4b1E?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BMO.TO** | **17.82** | **1.84** | **N/A** | **4.30** | **156,162,523,136.00 CAD** | **33.17** |
| RY.TO | 16.89 | 2.77 | N/A | 7.00 | 368,489,988,096.00 CAD | 21.63 |
| TD.TO | 16.19 | 2.14 | N/A | 8.10 | 261,173,575,680.00 CAD | 34.25 |
| BNS.TO | 14.51 | 1.65 | N/A | 6.30 | 142,986,543,104.00 CAD | 22.95 |

Peers fetched as_of: 2026-12-09; BMO.TO reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-02
- Next expected earnings: 2027-02-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMi4wFBVV95cUxQSkZHcWxxMmVObVJHdkUtVjd4ZEZyRWY5OVZJS3VGMmstV2N4MVFxT2NVSk5QTW9vd2llWDR1Si1YQXBxMkpPV0p4QTh2Z1pwcDVISG9oN0lOSkhzb0xnUnN0MC1jZ3RIM1hWa3VpNWE3S0ZkSEpFMENLLUdWQ0MyTGowZ3JjZGVlZzViSWhPZlZDcm1MSHdJNG5xQWJ3TG5DWi1MNkpTNWJlRmFic1JVU1VhTlI0WTNDYWpDbjdQNC1rc2QtM1pqenhCeUtjbG9TQ0NvX2JoaDJSRTJ2MXJsOEo4WQ?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxPMXBzbWQyX2ZDUFBpaGdELW4wZE1jWGtJT3RlcjU0Uy1sVy0zc3NDRFgwZVpkaFJtUUhkRURNZ0V3YVNPbklXcE0wMVBxYTZpMGNOMXNKZzVfVmxVS2dKU3MxZXdJaXlXbmRGVjY3LWtvZlFrSUpoMHM2WHc4Y2JGOG1NaVBaT294LXlVTUt6cGIzNjl2RjdEQ3YtdFhRSGVCNnNYTms4S2doNGFQelVEOWR6QlNxYXBraXYwUkhVc3dvZWtaZzMyU3dWVkZvRjJOOWszWG1tdXpxZTRfd3YtNGk4b1E?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
