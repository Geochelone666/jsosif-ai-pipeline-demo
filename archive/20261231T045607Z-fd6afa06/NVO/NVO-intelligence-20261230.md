# NVO Intelligence Report

- ticker: **NVO**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/NVO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVO/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:10:16.914303+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 1, 'ai': 7, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/NVO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 9 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 39.8300 |
| Return 1D (%) | -1.1908 |
| Return 1W (%) | 1.4002 |
| Return 1M (%) | -3.1842 |
| Return YTD (%) | -17.8098 |
| Return 1Y (%) | -18.3554 |
| Annualized volatility (%) | 44.0517 |
| Beta vs SPY | 0.7755 |
| Max drawdown (%) | -43.6699 |
| Sharpe (rf=0) | -0.2367 |
| Downside deviation (rf=0, %) | 33.6861 |
| Sortino (rf=0) | -0.3095 |
| Historical VaR 95% (1D, %) | 3.1211 |
| Historical ES 95% (1D, %) | 7.0669 |
| Correlation vs SPY | 0.2796 |
| Tracking error vs SPY (%) | 42.4452 |
| P/E (trailing) | 10.08 |
| P/B | 5.37 |
| EV/EBITDA | 1.45 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 11.34 |
| Gross margin (%) | 83.33 |
| Operating margin (%) | 50.78 |
| Return on equity (%) | 58.38 |
| Free cash flow yield (%) | N/A |
| MA50 | 40.1090 |
| Close vs MA50 (%) | -0.6956 |
| MA200 | 42.2507 |
| Close vs MA200 (%) | -5.7294 |
| RSI (14, Wilder) | 48.9738 |
| MACD (12,26) | -0.1647 |
| MACD signal (9) | -0.1934 |
| MACD histogram | 0.0287 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVO': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 39.8300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.1908 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.4002 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.1842 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -17.8098 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -18.3554 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.0517 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.6861 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.3095 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1211 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 7.0669 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2796 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 42.4452 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7755 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.6699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.2367 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.3397 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 83.3330 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 50.7790 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 58.3840 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 10.0835 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.9738 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0287 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.6956 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.7294 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Why Novo Nordisk (NVO) Dipped More Than Broader Market Today
- Summary: Shares fell, outpacing the market, indicating short‑term weakness.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOSEZZa0NGUDY2SmJJQjVpUWJGSW5KV2FFcE9VQnlNdmFGR2tKaFRsRklxRDRtV3h5dWNqVmJuazRNTmN2QXRVem1vWGs5RUQxNVVXdHJ3VmhkdjJRejNSZUtiXzBBWmV5SWRwTHZzc3UzS29UZlA0NEFmN05mQkhLZkwtbktvWUFqbG5SS3Y3VGlrRlpHZkJ3?oc=5>

### Will Novo Nordisk stock break above resistance as buyer support continues?
- Summary: Questioning upside potential, suggesting uncertainty in price action.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxQeE1MeE1fZ1RUS21mVnJSZWlGNzVlaFppeDdxWFlDZnVpN3ludHpFS3RFSzIwN2x4T1c0Z3ZVaHhxTmpMNjd0Y1UxRV80cVVlZG9QXzFPdjl6Z24tWmx4OTFjNUZTbDBRSWxDSTlLZWtMcURqR3JyUG1yblhiRUxyUlRpSGtjZ2Jv?oc=5>

### Option traders moderately bearish in Novo Nordisk with shares down 1.1%
- Summary: Bearish option activity signals short‑term downside pressure.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxOQkRscUVPcmVmc0pzVHl5Ul8zVmdwS1prSlZzbXEwMzVXSTFGU19xUVc2LWp4RVNaTVY0TUVoTC1HVHZPQ2QtZlJ5c2R4RllpM2RLZDFwdnhKTjR4TmFkd1R3MVlfNnhUM1ItY21jNk8zV21iQXQ3X2VXRGdDYVhrX252QnhobFluYWFzMTRKMDRPc2JFQWczaXNhU1ZzUzQ4d09OSlY3c0p2UFZuMjhBQXZvWVE0TGF3eVgwVg?oc=5>

### Novo Nordisk (NVO) Stock Forecast & Price Prediction for 2026, 2027, 2028–2030, 2040 and Beyond
- Summary: Long‑term price projections create speculative sentiment.
- Date: 2026-12-24 | Impact: low | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxQZmZSUzFxWjlyX2Y5WVZVVWJEMTBYdGktcDJ5Yl9udkM2NGZlNkZGZ1NVaTRHdFlOekRpVnB0V2trNTBzRDk3VE1vQ3FEN3NBbGtZbDM2R0hVa1gxNHIyaVZ3VkpCZ19iZGZQQkdBNE9YRFQ5UUEza0Q3QXlRTnlMTUp4cFA?oc=5>

## CATALYSTS

### Novo Nordisk Lost Its Crown, Launched a Pill, and Everyone Left—I Can’t Stop Buying
- Summary: Novo Nordisk Lost Its Crown, Launched a Pill, and Everyone Left—I Can’t Stop Buying
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi9gFBVV95cUxQcVZVN053M1RSTEpkY3RPczhFTk9nb0Z1V3B0cWZEOFF4WERlQW85ODVNMERwd1ZFNFF2QkVoSnBLNmdXbUZWaWhKVFRranpEXzJROEJfY09WbHZhVUhYLXdtTGRVekZSR196QTZRdVZBbldfVUdMLTl4YTNlTDVqdk9GWnVBcnJySnpiQmRIem1jRThVcVdrd1NJeHNieXBfajJiSlRlVkRCbEdKYXk4TlRDM2dnQkY2QVM0QUlMM0RDbFFtVThSZGJ5U19fTVFrMTBVcnVidkgzSWNPeEV2R1hEYmxaTzhfNUZzQW1mRVkxM3NQY3c?oc=5>

### Novo Nordisk's Next Big Catalyst Arrives in January (Hint: It's a Weight-Loss Drug)
- Summary: Novo Nordisk announces a new weight‑loss drug expected to launch in January, potentially boosting sales and market share.
- Date: 2026-12-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNbDFrQmNVcWNWX0NsVjZxNGlXU2VkcXAxQXBjNWRLYTFCdGhoamVqa2x0d3B6ek83RUlhVkM2OWxCcWVZMmJOT0QzNGJGaFZrdC10N0hDdmFEeFVIM3pFckRYLXo5dXFQX1VCMjYwSF9UMDQ3dkJDTmJBN0NiRC1YelQxclA4SzFraF9BUFF1UF9sX3RaV2Q4QUdNdktYSW9jZDJGUDZFMDlOVHZSa2JQenpmejR4MDlKRm1PTDJ3LUM?oc=5>

### Novo Nordisk's New Weight Loss Drug Is Here. Is the Stock Finally a Buy?
- Summary: Novo Nordisk launches a new weight‑loss medication, potentially expanding its product portfolio and revenue streams.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQY0FXUzJhRlZ3VDdqN1VXMmtWb0ZCM3U4Q0xMN2E3dzFaQU1YQk1UYmVybVJQbWhnWHFrYTlRdlJUYzlOQ3gwX1ZhQ0RwQkRORGlWQWY5bXQ1R3FEdjBURnl3Z2tiN3RjYXJxLUltOGlDQ0syQUlCR284VXRNSll3TmlydkZ1Z2hGbl9HaldWc3RCcmtoMEdVSkRqeDhyMEMzcUN5aVlQR01iWDhBU2tiOUhncw?oc=5>

## RISKS

### NVO: SEC Form 6-K filed by Novo Nordisk A/S
- Summary: SEC filing provides updates on company operations and financials, offering transparency but no immediate market impact.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxNMjJHdTlRNG5SRnNuSV8tN3Zxem1GSVMyRGNpWDF1NDJMamFDUmpiUkJuZUZLZHZxMkZFajZRVWNrQzdvM01tcWtqOUpiVG9KMEZWRjJKUVhVamN4dTBFOWJoYnBKNC1zQThiWWZTZzFnRk1ncHVWUzMtUk1pZFFfX2JtSGZ1dTQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVO** | **10.08** | **5.37** | **1.45** | **5.60** | **175,308,439,552.00 USD** | **-18.36** |
| LLY | 43.47 | 29.64 | 26.62 | 38.60 | 1,192,930,312,192.00 USD | 24.78 |
| ROG.SW | N/A | N/A | N/A | N/A | N/A unknown currency | N/A |
| SAN.PA | 29.23 | 1.66 | 9.13 | 15.70 | 120,751,341,568.00 EUR | 29.04 |

Peers fetched as_of: 2026-12-30; NVO reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-30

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

- https://news.google.com/rss/articles/CBMilwFBVV95cUxOSEZZa0NGUDY2SmJJQjVpUWJGSW5KV2FFcE9VQnlNdmFGR2tKaFRsRklxRDRtV3h5dWNqVmJuazRNTmN2QXRVem1vWGs5RUQxNVVXdHJ3VmhkdjJRejNSZUtiXzBBWmV5SWRwTHZzc3UzS29UZlA0NEFmN05mQkhLZkwtbktvWUFqbG5SS3Y3VGlrRlpHZkJ3?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxQeE1MeE1fZ1RUS21mVnJSZWlGNzVlaFppeDdxWFlDZnVpN3ludHpFS3RFSzIwN2x4T1c0Z3ZVaHhxTmpMNjd0Y1UxRV80cVVlZG9QXzFPdjl6Z24tWmx4OTFjNUZTbDBRSWxDSTlLZWtMcURqR3JyUG1yblhiRUxyUlRpSGtjZ2Jv?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxOQkRscUVPcmVmc0pzVHl5Ul8zVmdwS1prSlZzbXEwMzVXSTFGU19xUVc2LWp4RVNaTVY0TUVoTC1HVHZPQ2QtZlJ5c2R4RllpM2RLZDFwdnhKTjR4TmFkd1R3MVlfNnhUM1ItY21jNk8zV21iQXQ3X2VXRGdDYVhrX252QnhobFluYWFzMTRKMDRPc2JFQWczaXNhU1ZzUzQ4d09OSlY3c0p2UFZuMjhBQXZvWVE0TGF3eVgwVg?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxQZmZSUzFxWjlyX2Y5WVZVVWJEMTBYdGktcDJ5Yl9udkM2NGZlNkZGZ1NVaTRHdFlOekRpVnB0V2trNTBzRDk3VE1vQ3FEN3NBbGtZbDM2R0hVa1gxNHIyaVZ3VkpCZ19iZGZQQkdBNE9YRFQ5UUEza0Q3QXlRTnlMTUp4cFA?oc=5
- https://news.google.com/rss/articles/CBMi9gFBVV95cUxQcVZVN053M1RSTEpkY3RPczhFTk9nb0Z1V3B0cWZEOFF4WERlQW85ODVNMERwd1ZFNFF2QkVoSnBLNmdXbUZWaWhKVFRranpEXzJROEJfY09WbHZhVUhYLXdtTGRVekZSR196QTZRdVZBbldfVUdMLTl4YTNlTDVqdk9GWnVBcnJySnpiQmRIem1jRThVcVdrd1NJeHNieXBfajJiSlRlVkRCbEdKYXk4TlRDM2dnQkY2QVM0QUlMM0RDbFFtVThSZGJ5U19fTVFrMTBVcnVidkgzSWNPeEV2R1hEYmxaTzhfNUZzQW1mRVkxM3NQY3c?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNbDFrQmNVcWNWX0NsVjZxNGlXU2VkcXAxQXBjNWRLYTFCdGhoamVqa2x0d3B6ek83RUlhVkM2OWxCcWVZMmJOT0QzNGJGaFZrdC10N0hDdmFEeFVIM3pFckRYLXo5dXFQX1VCMjYwSF9UMDQ3dkJDTmJBN0NiRC1YelQxclA4SzFraF9BUFF1UF9sX3RaV2Q4QUdNdktYSW9jZDJGUDZFMDlOVHZSa2JQenpmejR4MDlKRm1PTDJ3LUM?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQY0FXUzJhRlZ3VDdqN1VXMmtWb0ZCM3U4Q0xMN2E3dzFaQU1YQk1UYmVybVJQbWhnWHFrYTlRdlJUYzlOQ3gwX1ZhQ0RwQkRORGlWQWY5bXQ1R3FEdjBURnl3Z2tiN3RjYXJxLUltOGlDQ0syQUlCR284VXRNSll3TmlydkZ1Z2hGbl9HaldWc3RCcmtoMEdVSkRqeDhyMEMzcUN5aVlQR01iWDhBU2tiOUhncw?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxNMjJHdTlRNG5SRnNuSV8tN3Zxem1GSVMyRGNpWDF1NDJMamFDUmpiUkJuZUZLZHZxMkZFajZRVWNrQzdvM01tcWtqOUpiVG9KMEZWRjJKUVhVamN4dTBFOWJoYnBKNC1zQThiWWZTZzFnRk1ncHVWUzMtUk1pZFFfX2JtSGZ1dTQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
