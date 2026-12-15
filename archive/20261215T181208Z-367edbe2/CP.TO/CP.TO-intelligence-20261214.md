# CP.TO Intelligence Report

- ticker: **CP.TO**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/CP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:23:25.755408+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 10, 'rule': 0, 'ai': 3, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/CP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 10 unique headlines; 8 named publishers; 0 exact duplicates; 10 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-12-08

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 128.9800 |
| Return 1D (%) | -0.3785 |
| Return 1W (%) | -4.2678 |
| Return 1M (%) | -3.8754 |
| Return YTD (%) | 28.4627 |
| Return 1Y (%) | 25.8737 |
| Annualized volatility (%) | 22.1566 |
| Beta vs SPY | 0.3529 |
| Max drawdown (%) | -11.9692 |
| Sharpe (rf=0) | 1.1970 |
| Downside deviation (rf=0, %) | 14.8735 |
| Sortino (rf=0) | 1.7831 |
| Historical VaR 95% (1D, %) | 1.8907 |
| Historical ES 95% (1D, %) | 3.0271 |
| Correlation vs SPY | 0.2453 |
| Tracking error vs SPY (%) | 23.8712 |
| P/E (trailing) | 29.47 |
| P/B | 2.43 |
| EV/EBITDA | 16.41 |
| Revenue growth (%) | 15.20 |
| Forward P/E (estimate) | 21.60 |
| Gross margin (%) | 52.76 |
| Operating margin (%) | 39.78 |
| Return on equity (%) | 8.27 |
| Free cash flow yield (%) | 2.47 |
| MA50 | 129.0220 |
| Close vs MA50 (%) | -0.0326 |
| MA200 | 122.8599 |
| Close vs MA200 (%) | 4.9814 |
| RSI (14, Wilder) | 42.1268 |
| MACD (12,26) | 0.2172 |
| MACD signal (9) | 1.1431 |
| MACD histogram | -0.9259 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CP.TO': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 128.9800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3785 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.2678 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.8754 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 28.4627 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.8737 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.1566 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8735 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.7831 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8907 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0271 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2453 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 23.8712 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3529 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -11.9692 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1970 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.6003 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.7640 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 39.7760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.2680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.4666 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 29.4711 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.1268 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.9259 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.0326 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 4.9814 -> Slightly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Jefferies downgrades Canadian Pacific Kansas City stock rating to Hold on valuation
- Summary: Jefferies lowered CP's rating to Hold, citing valuation concerns.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxPdlYyZTlwRmNvYVVGVTZCTGNHR0Q0bnpPNjN1OEFBQ1BZSDI3blFuLVQ1Y2ZLcGhpY1gwS3p2c3VzTW9MRF9tLTB4X1dBcmYwRnlSRGVCNjZaNUFELWx6X0YtUHlkVzliOFJtb1NNR1pSUjJabWNIZWU0R2pmVHpNUVRQQi1xVXVKOW1lZnl0blBqSXlNMDhRdUNQS1NiNElaUEFOSlI1d1FjcFFNQXhBaFBTMXBNMm9fcjhfeTkyZHZuT1hMVm5YWFhYM25QQTBwREpKTkYxRFJxWDQ?oc=5>

### Canadian Pacific Kansas City (TSX:CP) Stock Forecast & Analyst Predictions
- Summary: Analysts provide CP stock forecasts and predictions.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNNXBsU3BYZzNKem5sOHY2WGNkUnRlb2RvX0ZNQWNGamZQQ0JEcVZSYTJPa3R3QkQ0SmFNV2JmUkFaQllRMzFvRDUyckVzQzFJaXlKNGpnQmxZak1pcHVuN2swcEl4NzlPSk9iU21YMXdEaENEUmM3dFoxam9UVm11eWNiUjNpcDFqd19Zd3NmNGt2MG9hMUpGTzRaeTc?oc=5>

## CATALYSTS

### Canadian Pacific price target lowered to C$147 from C$150 at JPMorgan
- Summary: JPMorgan reduced its price target for CP.TO to C$147, indicating a more cautious outlook.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxOSW5kR2d3TU11aXliLVV0eHp4cFBMcmswRjh2T3RrOEVoNVd0SmlEZFZRYW1KNUFFNkJzU3ZpX0tycnJmamtwUVhFQXhoQmdsYW92SDBEbEgtVThkQy0zM2pGZmtrUnZvUU5uYWZ2SjlxM2E4TVctMmotbFBCTTNKaEdZSGRXdTBYZngtZkg0WTNVNzR2LURRMU9SNDY0YUtUek5QSkh3X25rcUM2QXMxRjBWZXlZR1ZG?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CP.TO** | **29.47** | **2.43** | **16.41** | **15.20** | **111,069,003,776.00 CAD** | **25.87** |
| CNR.TO | 21.66 | 4.70 | 13.55 | 14.60 | 103,010,467,840.00 CAD | 31.84 |
| UNP | 21.88 | 7.57 | 14.83 | 15.30 | 166,687,244,288.00 USD | 20.80 |
| NSC | 26.38 | 4.22 | 14.97 | 13.60 | 70,679,576,576.00 USD | 8.51 |

Peers fetched as_of: 2026-12-14; CP.TO reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-14

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-29
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/16875/000001687526000033/cp-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi2wFBVV95cUxPdlYyZTlwRmNvYVVGVTZCTGNHR0Q0bnpPNjN1OEFBQ1BZSDI3blFuLVQ1Y2ZLcGhpY1gwS3p2c3VzTW9MRF9tLTB4X1dBcmYwRnlSRGVCNjZaNUFELWx6X0YtUHlkVzliOFJtb1NNR1pSUjJabWNIZWU0R2pmVHpNUVRQQi1xVXVKOW1lZnl0blBqSXlNMDhRdUNQS1NiNElaUEFOSlI1d1FjcFFNQXhBaFBTMXBNMm9fcjhfeTkyZHZuT1hMVm5YWFhYM25QQTBwREpKTkYxRFJxWDQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNNXBsU3BYZzNKem5sOHY2WGNkUnRlb2RvX0ZNQWNGamZQQ0JEcVZSYTJPa3R3QkQ0SmFNV2JmUkFaQllRMzFvRDUyckVzQzFJaXlKNGpnQmxZak1pcHVuN2swcEl4NzlPSk9iU21YMXdEaENEUmM3dFoxam9UVm11eWNiUjNpcDFqd19Zd3NmNGt2MG9hMUpGTzRaeTc?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxOSW5kR2d3TU11aXliLVV0eHp4cFBMcmswRjh2T3RrOEVoNVd0SmlEZFZRYW1KNUFFNkJzU3ZpX0tycnJmamtwUVhFQXhoQmdsYW92SDBEbEgtVThkQy0zM2pGZmtrUnZvUU5uYWZ2SjlxM2E4TVctMmotbFBCTTNKaEdZSGRXdTBYZngtZkg0WTNVNzR2LURRMU9SNDY0YUtUek5QSkh3X25rcUM2QXMxRjBWZXlZR1ZG?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
