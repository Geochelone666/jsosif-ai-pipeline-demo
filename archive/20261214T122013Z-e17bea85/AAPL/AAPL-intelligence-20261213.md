# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2026-12-13**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2026-12-13**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-14T12:33:52.311073+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 2, 'ai': 2, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261213T113407Z-96ab3a02/AAPL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 9 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 11.11%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 338.6500 |
| Return 1D (%) | -0.8142 |
| Return 1W (%) | -2.0875 |
| Return 1M (%) | -4.7023 |
| Return YTD (%) | 25.0018 |
| Return 1Y (%) | 22.2277 |
| Annualized volatility (%) | 25.1872 |
| Beta vs SPY | 0.5766 |
| Max drawdown (%) | -12.7062 |
| Sharpe (rf=0) | 0.9262 |
| Downside deviation (rf=0, %) | 17.3165 |
| Sortino (rf=0) | 1.3472 |
| Historical VaR 95% (1D, %) | 2.1065 |
| Historical ES 95% (1D, %) | 3.5516 |
| Correlation vs SPY | 0.3526 |
| Tracking error vs SPY (%) | 24.4553 |
| P/E (trailing) | 37.71 |
| P/B | 43.91 |
| EV/EBITDA | 28.92 |
| Revenue growth (%) | 11.70 |
| Forward P/E (estimate) | 32.03 |
| Gross margin (%) | 48.79 |
| Operating margin (%) | 33.01 |
| Return on equity (%) | 142.26 |
| Free cash flow yield (%) | 2.15 |
| MA50 | 345.8193 |
| Close vs MA50 (%) | -2.0731 |
| MA200 | 308.5531 |
| Close vs MA200 (%) | 9.7542 |
| RSI (14, Wilder) | 40.6494 |
| MACD (12,26) | -0.2263 |
| MACD signal (9) | 1.4001 |
| MACD histogram | -1.6264 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AAPL': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 338.6500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.8142 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.0875 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.7023 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 25.0018 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 22.2277 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.1872 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.3165 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.3472 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5516 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3526 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.4553 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5766 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -12.7062 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9262 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 32.0299 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 48.7860 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.0100 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 142.2570 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.1470 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 37.7116 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 40.6494 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.6264 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.0731 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 9.7542 -> Clearly above the moving-average trend level.

## TAILWINDS

### Apple Is Up 29% This Year While Tech Slumps. Is It the New Coca-Cola for Long-Term Investors?
- Summary: Apple’s strong year‑to‑date performance amid tech slump.
- Date: 2026-12-10 | Impact: high | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxPSkxISy00LUkzd3FaalVDVGRnNnVLUXc2Sk5KNGtFakJrWkRRWW9KMW1HV2lZdjZ0dk9hdUFuVE9sTV9DRDFQVk8yV0dHQjRCUUswMWRqanU3WV9vY2dERS1DU1I4RV81Mm16eTZpTkxGM2N3LWhrRDRNcDRmWGpzdzN6bXJWMEZUZzJQWkdmbHdOSU0xY1AtaDhBMTZ4Tl9CanpzNDZzZWxMc3hJNTViai1DalRaTm1XaHV5R2NuUE1OYl9SY2pGbW1iM0JuSlk?oc=5>

## HEADWINDS

### Apple Stock Defies AI Selloff: Is It the Market's Safe Haven?
- Summary: Apple Stock Defies AI Selloff: Is It the Market's Safe Haven?
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiaEFVX3lxTE82a01DUHNCbGVoR3dxYWlCa2c3ZXNUdVFkVmV2MkFYWV9kVExUeDhFRWthMUJhOG1qOElLZjAzV3I2SFlwbk5LbFF1ZHpxV2gzSjZyVFo5N3hVc21YSzV1d0F0enFpd0c2?oc=5>

### Apple Stock (AAPL) Falls 3.1% as Inflation Data Hits Stocks (Dec 10)
- Summary: Apple Stock (AAPL) Falls 3.1% as Inflation Data Hits Stocks (Dec 10)
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE4zSjJpcFAwYW04eVFCYTdHMUJLbi05X290UW9lcWh0bGRBLUY0ZVhuS0xmM1lqeldtel85X2FKT2htWS1qZWpEdHljMzF0RXhXYl9OazBTN0YwOFpadE51U0xJa1J1bHc4X2ZySHAzVDVpWi1zTXhpNk1ReUtjV1k?oc=5>

## CATALYSTS

### Apple (AAPL) Is Fast Tracking A HomeView Robot For 2027
- Summary: Apple accelerates HomeView robot development, targeting 2027 launch, signaling future product expansion.
- Date: 2026-12-09 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOcEwzSXZtOXlRS3ZZUjJUcC1rNUI0OWI4TG5LMktIcU1GaXJ0UkJMX3ZQeEM1dnRFSHc1cnBhT3p0ZXNqX2wxTjFGYW5MeGIzYllUOERfWmYxUnFwVS1Za3JzNU8wU3cyQmNKdE5FSkhyTnFZTklwWkE4eV9xbXZBb2lEd3FXeWVoZUh1ODlXc3BBeDBsVDN4RFVNZ0pYdw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AAPL** | **37.71** | **43.91** | **28.92** | **11.70** | **4,921,323,159,552.00 USD** | **22.23** |
| MSFT | 22.96 | 6.94 | 16.22 | 18.80 | 3,266,857,140,224.00 USD | -8.26 |
| GOOGL | 14.04 | 5.01 | 17.30 | 24.70 | 3,305,241,837,568.00 USD | -13.71 |
| SONY | 18.95 | 2.74 | 0.29 | 10.30 | 147,645,104,128.00 USD | -5.01 |

Peers fetched as_of: 2026-12-13; AAPL reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-13

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 62,900,000,000.00 USD; period 2018-07-01/2018-09-29; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 29,789,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/aapl-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMizwFBVV95cUxPSkxISy00LUkzd3FaalVDVGRnNnVLUXc2Sk5KNGtFakJrWkRRWW9KMW1HV2lZdjZ0dk9hdUFuVE9sTV9DRDFQVk8yV0dHQjRCUUswMWRqanU3WV9vY2dERS1DU1I4RV81Mm16eTZpTkxGM2N3LWhrRDRNcDRmWGpzdzN6bXJWMEZUZzJQWkdmbHdOSU0xY1AtaDhBMTZ4Tl9CanpzNDZzZWxMc3hJNTViai1DalRaTm1XaHV5R2NuUE1OYl9SY2pGbW1iM0JuSlk?oc=5
- https://news.google.com/rss/articles/CBMiaEFVX3lxTE82a01DUHNCbGVoR3dxYWlCa2c3ZXNUdVFkVmV2MkFYWV9kVExUeDhFRWthMUJhOG1qOElLZjAzV3I2SFlwbk5LbFF1ZHpxV2gzSjZyVFo5N3hVc21YSzV1d0F0enFpd0c2?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE4zSjJpcFAwYW04eVFCYTdHMUJLbi05X290UW9lcWh0bGRBLUY0ZVhuS0xmM1lqeldtel85X2FKT2htWS1qZWpEdHljMzF0RXhXYl9OazBTN0YwOFpadE51U0xJa1J1bHc4X2ZySHAzVDVpWi1zTXhpNk1ReUtjV1k?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOcEwzSXZtOXlRS3ZZUjJUcC1rNUI0OWI4TG5LMktIcU1GaXJ0UkJMX3ZQeEM1dnRFSHc1cnBhT3p0ZXNqX2wxTjFGYW5MeGIzYllUOERfWmYxUnFwVS1Za3JzNU8wU3cyQmNKdE5FSkhyTnFZTklwWkE4eV9xbXZBb2lEd3FXeWVoZUh1ODlXc3BBeDBsVDN4RFVNZ0pYdw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
