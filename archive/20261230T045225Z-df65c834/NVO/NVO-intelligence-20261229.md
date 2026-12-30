# NVO Intelligence Report

- ticker: **NVO**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/NVO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVO/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T05:17:54.280868+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 0, 'ai': 3, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/NVO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 6 named publishers; 0 exact duplicates; 7 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 40.3100 |
| Return 1D (%) | -0.5919 |
| Return 1W (%) | 3.9721 |
| Return 1M (%) | -1.8505 |
| Return YTD (%) | -16.8193 |
| Return 1Y (%) | -17.7728 |
| Annualized volatility (%) | 44.0388 |
| Beta vs SPY | 0.7741 |
| Max drawdown (%) | -43.6699 |
| Sharpe (rf=0) | -0.2207 |
| Downside deviation (rf=0, %) | 33.6685 |
| Sortino (rf=0) | -0.2886 |
| Historical VaR 95% (1D, %) | 3.1211 |
| Historical ES 95% (1D, %) | 7.0669 |
| Correlation vs SPY | 0.2787 |
| Tracking error vs SPY (%) | 42.4457 |
| P/E (trailing) | 10.21 |
| P/B | 5.43 |
| EV/EBITDA | 1.46 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 11.48 |
| Gross margin (%) | 83.33 |
| Operating margin (%) | 50.78 |
| Return on equity (%) | 58.38 |
| Free cash flow yield (%) | N/A |
| MA50 | 40.0808 |
| Close vs MA50 (%) | 0.5718 |
| MA200 | 42.2353 |
| Close vs MA200 (%) | -4.5584 |
| RSI (14, Wilder) | 52.0128 |
| MACD (12,26) | -0.1796 |
| MACD signal (9) | -0.2006 |
| MACD histogram | 0.0210 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVO': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 40.3100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.5919 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.9721 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.8505 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -16.8193 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -17.7728 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.0388 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.6685 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.2886 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1211 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 7.0669 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2787 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 42.4457 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7741 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.6699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.2207 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.4764 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 83.3330 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 50.7790 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 58.3840 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 10.2051 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.0128 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0210 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.5718 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -4.5584 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Novo Nordisk's New Weight Loss Drug Is Here. Is the Stock Finally a Buy?
- Summary: Novo Nordisk launches a new weight‑loss medication, potentially expanding its product portfolio and revenue streams.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQY0FXUzJhRlZ3VDdqN1VXMmtWb0ZCM3U4Q0xMN2E3dzFaQU1YQk1UYmVybVJQbWhnWHFrYTlRdlJUYzlOQ3gwX1ZhQ0RwQkRORGlWQWY5bXQ1R3FEdjBURnl3Z2tiN3RjYXJxLUltOGlDQ0syQUlCR284VXRNSll3TmlydkZ1Z2hGbl9HaldWc3RCcmtoMEdVSkRqeDhyMEMzcUN5aVlQR01iWDhBU2tiOUhncw?oc=5>

### Novo Nordisk's Next Big Catalyst Arrives in January (Hint: It's a Weight-Loss Drug)
- Summary: Novo Nordisk announces a new weight‑loss drug expected to launch in January, potentially boosting sales and market share.
- Date: 2026-12-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNbDFrQmNVcWNWX0NsVjZxNGlXU2VkcXAxQXBjNWRLYTFCdGhoamVqa2x0d3B6ek83RUlhVkM2OWxCcWVZMmJOT0QzNGJGaFZrdC10N0hDdmFEeFVIM3pFckRYLXo5dXFQX1VCMjYwSF9UMDQ3dkJDTmJBN0NiRC1YelQxclA4SzFraF9BUFF1UF9sX3RaV2Q4QUdNdktYSW9jZDJGUDZFMDlOVHZSa2JQenpmejR4MDlKRm1PTDJ3LUM?oc=5>

## RISKS

### NVO: SEC Form 6-K filed by Novo Nordisk A/S
- Summary: SEC filing provides updates on company operations and financials, offering transparency but no immediate market impact.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxNMjJHdTlRNG5SRnNuSV8tN3Zxem1GSVMyRGNpWDF1NDJMamFDUmpiUkJuZUZLZHZxMkZFajZRVWNrQzdvM01tcWtqOUpiVG9KMEZWRjJKUVhVamN4dTBFOWJoYnBKNC1zQThiWWZTZzFnRk1ncHVWUzMtUk1pZFFfX2JtSGZ1dTQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVO** | **10.21** | **5.43** | **1.46** | **5.60** | **177,421,107,200.00 USD** | **-17.77** |
| LLY | 43.83 | 29.88 | 26.83 | 38.60 | 1,202,853,249,024.00 USD | 25.94 |
| ROG.SW | N/A | N/A | N/A | N/A | N/A unknown currency | N/A |
| SAN.PA | 29.22 | 1.65 | 9.13 | 15.70 | 120,679,292,928.00 EUR | 30.26 |

Peers fetched as_of: 2026-12-29; NVO reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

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

- https://news.google.com/rss/articles/CBMiswFBVV95cUxQY0FXUzJhRlZ3VDdqN1VXMmtWb0ZCM3U4Q0xMN2E3dzFaQU1YQk1UYmVybVJQbWhnWHFrYTlRdlJUYzlOQ3gwX1ZhQ0RwQkRORGlWQWY5bXQ1R3FEdjBURnl3Z2tiN3RjYXJxLUltOGlDQ0syQUlCR284VXRNSll3TmlydkZ1Z2hGbl9HaldWc3RCcmtoMEdVSkRqeDhyMEMzcUN5aVlQR01iWDhBU2tiOUhncw?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNbDFrQmNVcWNWX0NsVjZxNGlXU2VkcXAxQXBjNWRLYTFCdGhoamVqa2x0d3B6ek83RUlhVkM2OWxCcWVZMmJOT0QzNGJGaFZrdC10N0hDdmFEeFVIM3pFckRYLXo5dXFQX1VCMjYwSF9UMDQ3dkJDTmJBN0NiRC1YelQxclA4SzFraF9BUFF1UF9sX3RaV2Q4QUdNdktYSW9jZDJGUDZFMDlOVHZSa2JQenpmejR4MDlKRm1PTDJ3LUM?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxNMjJHdTlRNG5SRnNuSV8tN3Zxem1GSVMyRGNpWDF1NDJMamFDUmpiUkJuZUZLZHZxMkZFajZRVWNrQzdvM01tcWtqOUpiVG9KMEZWRjJKUVhVamN4dTBFOWJoYnBKNC1zQThiWWZTZzFnRk1ncHVWUzMtUk1pZFFfX2JtSGZ1dTQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
