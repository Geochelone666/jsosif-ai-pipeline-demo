# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2026-12-24**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2026-12-24**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-25T04:51:39.884361+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 19, 'rule': 2, 'ai': 10, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261224T044910Z-2ea5d964/AAPL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **3**; {'low_uncalibrated_model_confidence': 2, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 19 unique headlines; 12 named publishers; 1 exact duplicates; 19 HTTPS source links; largest publisher share 15.79%; oldest publication 2026-12-18

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 345.6700 |
| Return 1D (%) | 0.9462 |
| Return 1W (%) | 5.1532 |
| Return 1M (%) | -2.3724 |
| Return YTD (%) | 27.5930 |
| Return 1Y (%) | 26.6843 |
| Annualized volatility (%) | 25.3899 |
| Beta vs SPY | 0.5814 |
| Max drawdown (%) | -12.7062 |
| Sharpe (rf=0) | 1.0626 |
| Downside deviation (rf=0, %) | 17.3532 |
| Sortino (rf=0) | 1.5547 |
| Historical VaR 95% (1D, %) | 2.1065 |
| Historical ES 95% (1D, %) | 3.5516 |
| Correlation vs SPY | 0.3630 |
| Tracking error vs SPY (%) | 24.5706 |
| P/E (trailing) | 38.49 |
| P/B | 44.82 |
| EV/EBITDA | 29.51 |
| Revenue growth (%) | 11.70 |
| Forward P/E (estimate) | 32.69 |
| Gross margin (%) | 48.79 |
| Operating margin (%) | 33.01 |
| Return on equity (%) | 142.26 |
| Free cash flow yield (%) | 2.10 |
| MA50 | 345.5839 |
| Close vs MA50 (%) | 0.0249 |
| MA200 | 311.9361 |
| Close vs MA200 (%) | 10.8144 |
| RSI (14, Wilder) | 53.0823 |
| MACD (12,26) | -1.9809 |
| MACD signal (9) | -2.3980 |
| MACD histogram | 0.4172 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AAPL': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 345.6700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.9462 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 5.1532 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.3724 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 27.5930 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 26.6843 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.3899 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.3532 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5547 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5516 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3630 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5706 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5814 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -12.7062 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0626 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 32.6938 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 48.7860 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.0100 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 142.2570 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.1033 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 38.4933 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.0823 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.4172 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.0249 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 10.8144 -> Clearly above the moving-average trend level.

## TAILWINDS

### AAPL Stock Heads For 4th Year Of Gains: Yorkville Ives Calls Apple A ‘Toll Collector’ On The ‘AI Highway’, Sees 17% Upside
- Summary: AAPL Stock Heads For 4th Year Of Gains: Yorkville Ives Calls Apple A ‘Toll Collector’ On The ‘AI Highway’, Sees 17% Upside
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihwJBVV95cUxNNzYySnNJTlNxUTM1U09EOUlxdHJrVFVYd1h5U2ZQdjgzc0pUb2pJd3hvZ1h6cy1EcFdEc0pXcXFNUFBOQlMwQXZRb0RGTHpMU0JsMEJYZlJ0N0NsdUYyZVlMVzI2UldCNFV2djNVN3pkRXJoWG1mUll5T204UGZiZUE3cWNMcWZqcU4yQUdMUTE3MExnNGdaQ3A5cFJRdU5HWXctTnViVzVvdEVIQURxM1h4WWNhSnNGUXR1VDVJMDIwcEZDLXRsZm5nNDFfSE5SamItaUZKM3hOX1R5Q0hoVHVGSjdsTm10LURKaFJTenVCdGU2TmIzdV9GNl9nbC1oRmk3RkRjcw?oc=5>

### Apple in focus as Yorkville Ives reiterates Outperform rating on product cycle, Siri AI (AAPL)
- Summary: Yorkville Ives maintains an Outperform rating, highlighting Apple’s product cycle and Siri AI developments.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNTnFGUkdRQndsekx0NldZVWx5eVRlRjUydTN4OTZzREJfeHBBaUZwSE1fai1VaFBMa0hoYnN5UVBMNzUwSWFfRHdfU2JCMW1OLXBldGdyZU5YcU1yMmpUZGYwazNka0pieUM0d29CZnl3enRUcUxxQUtmSGJVeXJLLWJyckZoSUdaZmxPdDBxd01SQXhKMDRCMFNjTGxXb3NiVEYyRWR1WV9HQmFlZzFZdURwOWpBUENhRnRHQ3E3NmxCZw?oc=5>

### Apple Inc. (AAPL) is Attracting Investor Attention: Here is What You Should Know
- Summary: Apple is drawing investor interest, indicating positive market sentiment.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPc0FYRVhnRjFuQk02YUM2bWFNMGFsOGNMTnM0elBiYVpvR2p0WTA3bUQ1ZFZHa2tKVFY2Mzg0ZU5ZN1VxcTBaRnpEZlNrSDZLdnJoR0Z2TlFfbDlWZ0JtWnEwUnBmT3lwcDkxSkd5cVlhS3pZUzJ0bE9LSjdNblpxSkg2c1dxWDVidEVV?oc=5>

### Apple(AAPL) Stock Price Today | Quotes & News
- Summary: Apple shares traded today, reflecting market sentiment and recent company developments.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi_wJBVV95cUxOUVlGN2ZEWEZnZlFuajZpZDVGVGFVWEtEUHVQRzlWdjl1Uk9mM2UtT3FNeTR6RGNSXzV4UEstZ0hlRWNnZ1NXaWRuLUpGcWNEXzZEdVpUcFREV2hkZEQxcEVNM3U5SHBRbGtObjBDS1JOOVlndjk4Uno3MkZUMFhpZ2pGdkpRdXZlNU5iVzVJMC1GWElGanZfYzdPR1UyWEFRdWh2NHZIR1VfOFM4NWFvY0x1UkNIR2tfWk52UW96WnQ5SmdaNU5ZU01tQzNHQWY3WTltUTFVQVJDZUY1bDdkSDhSWDFmWnpLRzRlRWhOMWlyQklYSzVyQktjQUhtOHQ5SW5qQjQtOFRfMVdON19QaHJ0Nm5sdjBlbGJFcEpENHNZVy13a2lmSVNoMFVoUEoyMl9PVWxLQnFiZ3VrSHRLQWtjanAzWnJVNmsxcnpiOVlNRktIS1oyT284RkZiS2NDa2tPVXhlZnlQVmdNcGt2a3l4RjlvS01yaHRpd3JBcw?oc=5>

### Apple (AAPL) Jumps 0.3%, GF Score 93/100
- Summary: Apple stock rose 0.3% today, with a strong GF score indicating positive analyst outlook.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTFAxTFgzMmtXclVGeTNZRkd3TnU1ZXJaOFMyelNEZUwzcHlMYUluaC1VTlBvaU9fZG5aVzFtZlZSX2RQSEplMUsxeVBrVTdUS2lRcnQ0WjJUNmJieWtVVzBDU1BoQXB4eW5fVWh6eFViZWdRb0JTN2R2ek9NTWNpdw?oc=5>

## HEADWINDS

### Apple: The Memory Crisis Is Handing It The Smartphone Market (NASDAQ:AAPL)
- Summary: A memory shortage is negatively impacting Apple’s smartphone market share.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNSGFDdFo3czRUYTFyMDJ1YnpvWXZXdU44cUFINDFMNW96MmxPcXVpNnNiTnlyYnNSa2pzcFRfUGpXcTNmVWNfMVo0Y2xKUzZMSlV6MG92aXpzZFZ2RFZtQ1BYdWkybW5HMTY0aE5zSmtUblNCVXlNZjZiQmtkYXhHYUx2c3Nod0pORHk2d2hmdWN4TDZ6MExDcjJXV2Y0ODc4Y3c?oc=5>

## CATALYSTS

### AAPL Stock: Veteran Bank Sees Apple Selling 10 Million iPhone Duos
- Summary: AAPL Stock: Veteran Bank Sees Apple Selling 10 Million iPhone Duos
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNM0sySXRqMk51eXRmOTZKT2MyTzRNMWhFdElkNTZNVEI4R2JDb25udWxSVGlES2NjQkZrSjBONjktakRtTmRBNjlLemlLU01FQkM0enp1WG05ZElubENxZWF3UDNDc19vak9JSzc2cEphTkxSeklzS2VtX2VHVUUzQTBMXzkwUmhQeWlFYk9YNklHNnkzMFU0SktKcHZPQWptR3JjYmllcnlTWWN4N0RaUzJTdVdCTFZUTG1fZWoyZ1BrcTA?oc=5>

### How US Made 5G Memory Will Impact Apple (AAPL) Stock
- Summary: US-made 5G memory could influence Apple’s supply chain and product performance, potentially affecting its stock value.
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPekVYb0hPSW1XMHpxZENtNlFFZEVkMXZ2X3hkT3V4TUFmSEpVUjVlWDVfd0FSbzFmamZ0c1ltLWtpWkdxZFNNN016VFhLR2FUemgxTTFLaTVxR2NPNHpOSjh6VTk2Tzd5dWpucEdDYkVvSXF6N2lxeTlSUG9VaFdJOHZZQXFvU1JTN0hpQVFMR1JqUmxGdTBwN3pnbVpSMWZXQ18tWnI1bk9DQ0ZjbnNF0gG0AUFVX3lxTE9lekFrcEVIOFBIYTZSelhEaXh6WlV4Z2s0d0RzSW1WWG00U1AyVXJLMURCTmctc0tVQVN3VUJtNFd4OFFXVnllbVJqNXkxXzhjSm5XMUtZdGRfU0JORFozenh5Q25SQUJWNUVGUEZWZlRxdjFQd25SVTBfZldXd1dsZEoxNVpET0l2aGVzYXRrWGVfZ09VY3VYYkV2YXotWTNMbWNvQkRXSE5LcDRTUWYyM0ZIMg?oc=5>

### Apple (AAPL) Stock Trades At A Premium As Its 96% Run Stretches Cash Flow
- Summary: Apple stock trades at a premium, reflecting strong cash flow run.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPSXZlbHE2aEVoNVYxTnlBeE9hSmpZTDA3LWVMdUJFclBWM3dtbHJMTmtLbnVZRTVIVlJOYWc2NDVHS3hONEwzclBlV3dDSmVUdkhHdzVVVUhoZkNVbDFUNDktNUszbzE4NXc3S1pqOFpLTk1aTVNzSzg2bE8wVEh0aFY0Qkc4bVN4aEx5UFBvVE1VMnBBYWJocDZ2Z1V6OVRLWWFoYUZvNzNQWmRGdWpiWnQ0a0x5UWIwN1Fpb9IBwgFBVV95cUxQaEtGS0NBTXpfS1g4cks0RGR4S2E2SjJNbS03eGVTWjI5SGp1Mms5UndLWng5dTEtekZBWWh2VzdCcjZKd3NOSDZEQmxpYUFzM2FWelVjUjBkcnNHNnBteXJhVnBleDA3aVBBaVN3WHNRY1B3dnBJR2RKbGE2cjFzSF84S3pnUGx3ZGZOVUUwRE5iSEhDMkNIbHBFRnF2M09SZFZmUkpEOFZfLTdrQUhHZWNPdEhIaUlxNkZ2azdOYXVpUQ?oc=5>

### Apple Stock Forecast: Top Analyst Calls AAPL the ‘Toll Collector on the AI Highway,’ Sees 17% Upside Ahead
- Summary: Analyst predicts significant upside for Apple, citing AI opportunities.
- Date: 2026-12-24 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOTGVQdFJXWHJfdEhmLWE3NXU1Rm9ydkt5ajJlNmJJZEdnUXB2T3B4WC1qNjJRbTVWb1dXMm1LdU5DRGN4Zlh4MXVpeXhfVGdwUXRoejdlNWZZXzVMUnBaa2wzS3RuaHFLNlpaNVN2WF8zOGxsT0J4ZDBBYmpsT01Zc2FjRGZWTjJFWjhoSm5XMXJXeU0?oc=5>

## RISKS

### Apple (AAPL) Stock Could Be 36% Overvalued Despite A Fresh Chip Deal
- Summary: Apple’s stock may be overvalued even after a new chip partnership, indicating potential downside risk.
- Date: 2026-12-18 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQQ2JzSmZxQkI2bXFXSGlaUlZ5a3d0WEx0eENfZW5td3VxN1BqcS1GWWhGSmNMWktCTkpOX2dLNXhuV2JMMFZMZmluNDA1OEZVTHdDMUpqeE54ZXFEWURKdUNodDUyTFlSU0ZjeHQybjJtOVlqM1ZmVUZyMEo0czVjcHVKclhVQ3ZXUlFDa2dmb19yZkJO?oc=5>

### Is Apple (AAPL) Fully Valued As AI Devices And Services Lift Sentiment?
- Summary: Uncertainty about Apple’s valuation amid AI device and service growth.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPeDBLOUtWcHdLR3BoNW1hU1A5dGhDNGtFTGtLSng0djJlVWZkdkxHY1czLXZoc3FqU1FfWnY4aUZRSzZOaGp4T0RMa0FKUEFoaGVVWnZGcE13b1MySUFzN2JNTmVTT3g0T041Y3Y3YVFDU3lVdHo4RGRuc3JrWVQxTjZtc05rd0R6SnBELXpzM1IwZV9FTGc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AAPL** | **38.49** | **44.82** | **29.51** | **11.70** | **5,023,339,642,880.00 USD** | **26.68** |
| MSFT | 24.35 | 7.37 | 17.18 | 18.80 | 3,465,285,206,016.00 USD | -3.59 |
| GOOGL | 15.15 | 5.46 | 18.89 | 24.70 | 3,601,035,427,840.00 USD | -6.49 |
| SONY | 19.82 | 2.87 | 0.30 | 10.30 | 154,535,428,096.00 USD | 3.35 |

Peers fetched as_of: 2026-12-24; AAPL reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-24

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

- https://news.google.com/rss/articles/CBMihwJBVV95cUxNNzYySnNJTlNxUTM1U09EOUlxdHJrVFVYd1h5U2ZQdjgzc0pUb2pJd3hvZ1h6cy1EcFdEc0pXcXFNUFBOQlMwQXZRb0RGTHpMU0JsMEJYZlJ0N0NsdUYyZVlMVzI2UldCNFV2djNVN3pkRXJoWG1mUll5T204UGZiZUE3cWNMcWZqcU4yQUdMUTE3MExnNGdaQ3A5cFJRdU5HWXctTnViVzVvdEVIQURxM1h4WWNhSnNGUXR1VDVJMDIwcEZDLXRsZm5nNDFfSE5SamItaUZKM3hOX1R5Q0hoVHVGSjdsTm10LURKaFJTenVCdGU2TmIzdV9GNl9nbC1oRmk3RkRjcw?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxOZjdZTjdhQVJlQTlqR3ZqQXRabTF2TFZMeFV0TWE2cm4wVmpCZGNVWjlsU1JCNk1BSjg4V2xEazI1N3ZIRmFLQWxNRWotZDhCRVI3ZW5hZnAyVkV0V01DZlZIZ1M5aHZqVG51d3lkazkydTlmMGJFWVUxZ1RpQW5pUlluaDIyZnZkMkRGWWVQaHdKRjczRTZ4bmxZSDB4UTE3dDMzcWQ5b0dQSnV3cDN1NnJ2Y3pFd2stX0dXLWk5dmk4ZEZLT0I3MUtyd3hDR1BJ?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNTnFGUkdRQndsekx0NldZVWx5eVRlRjUydTN4OTZzREJfeHBBaUZwSE1fai1VaFBMa0hoYnN5UVBMNzUwSWFfRHdfU2JCMW1OLXBldGdyZU5YcU1yMmpUZGYwazNka0pieUM0d29CZnl3enRUcUxxQUtmSGJVeXJLLWJyckZoSUdaZmxPdDBxd01SQXhKMDRCMFNjTGxXb3NiVEYyRWR1WV9HQmFlZzFZdURwOWpBUENhRnRHQ3E3NmxCZw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPc0FYRVhnRjFuQk02YUM2bWFNMGFsOGNMTnM0elBiYVpvR2p0WTA3bUQ1ZFZHa2tKVFY2Mzg0ZU5ZN1VxcTBaRnpEZlNrSDZLdnJoR0Z2TlFfbDlWZ0JtWnEwUnBmT3lwcDkxSkd5cVlhS3pZUzJ0bE9LSjdNblpxSkg2c1dxWDVidEVV?oc=5
- https://news.google.com/rss/articles/CBMi_wJBVV95cUxOUVlGN2ZEWEZnZlFuajZpZDVGVGFVWEtEUHVQRzlWdjl1Uk9mM2UtT3FNeTR6RGNSXzV4UEstZ0hlRWNnZ1NXaWRuLUpGcWNEXzZEdVpUcFREV2hkZEQxcEVNM3U5SHBRbGtObjBDS1JOOVlndjk4Uno3MkZUMFhpZ2pGdkpRdXZlNU5iVzVJMC1GWElGanZfYzdPR1UyWEFRdWh2NHZIR1VfOFM4NWFvY0x1UkNIR2tfWk52UW96WnQ5SmdaNU5ZU01tQzNHQWY3WTltUTFVQVJDZUY1bDdkSDhSWDFmWnpLRzRlRWhOMWlyQklYSzVyQktjQUhtOHQ5SW5qQjQtOFRfMVdON19QaHJ0Nm5sdjBlbGJFcEpENHNZVy13a2lmSVNoMFVoUEoyMl9PVWxLQnFiZ3VrSHRLQWtjanAzWnJVNmsxcnpiOVlNRktIS1oyT284RkZiS2NDa2tPVXhlZnlQVmdNcGt2a3l4RjlvS01yaHRpd3JBcw?oc=5
- https://news.google.com/rss/articles/CBMifkFVX3lxTFAxTFgzMmtXclVGeTNZRkd3TnU1ZXJaOFMyelNEZUwzcHlMYUluaC1VTlBvaU9fZG5aVzFtZlZSX2RQSEplMUsxeVBrVTdUS2lRcnQ0WjJUNmJieWtVVzBDU1BoQXB4eW5fVWh6eFViZWdRb0JTN2R2ek9NTWNpdw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNSGFDdFo3czRUYTFyMDJ1YnpvWXZXdU44cUFINDFMNW96MmxPcXVpNnNiTnlyYnNSa2pzcFRfUGpXcTNmVWNfMVo0Y2xKUzZMSlV6MG92aXpzZFZ2RFZtQ1BYdWkybW5HMTY0aE5zSmtUblNCVXlNZjZiQmtkYXhHYUx2c3Nod0pORHk2d2hmdWN4TDZ6MExDcjJXV2Y0ODc4Y3c?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNM0sySXRqMk51eXRmOTZKT2MyTzRNMWhFdElkNTZNVEI4R2JDb25udWxSVGlES2NjQkZrSjBONjktakRtTmRBNjlLemlLU01FQkM0enp1WG05ZElubENxZWF3UDNDc19vak9JSzc2cEphTkxSeklzS2VtX2VHVUUzQTBMXzkwUmhQeWlFYk9YNklHNnkzMFU0SktKcHZPQWptR3JjYmllcnlTWWN4N0RaUzJTdVdCTFZUTG1fZWoyZ1BrcTA?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPekVYb0hPSW1XMHpxZENtNlFFZEVkMXZ2X3hkT3V4TUFmSEpVUjVlWDVfd0FSbzFmamZ0c1ltLWtpWkdxZFNNN016VFhLR2FUemgxTTFLaTVxR2NPNHpOSjh6VTk2Tzd5dWpucEdDYkVvSXF6N2lxeTlSUG9VaFdJOHZZQXFvU1JTN0hpQVFMR1JqUmxGdTBwN3pnbVpSMWZXQ18tWnI1bk9DQ0ZjbnNF0gG0AUFVX3lxTE9lekFrcEVIOFBIYTZSelhEaXh6WlV4Z2s0d0RzSW1WWG00U1AyVXJLMURCTmctc0tVQVN3VUJtNFd4OFFXVnllbVJqNXkxXzhjSm5XMUtZdGRfU0JORFozenh5Q25SQUJWNUVGUEZWZlRxdjFQd25SVTBfZldXd1dsZEoxNVpET0l2aGVzYXRrWGVfZ09VY3VYYkV2YXotWTNMbWNvQkRXSE5LcDRTUWYyM0ZIMg?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPSXZlbHE2aEVoNVYxTnlBeE9hSmpZTDA3LWVMdUJFclBWM3dtbHJMTmtLbnVZRTVIVlJOYWc2NDVHS3hONEwzclBlV3dDSmVUdkhHdzVVVUhoZkNVbDFUNDktNUszbzE4NXc3S1pqOFpLTk1aTVNzSzg2bE8wVEh0aFY0Qkc4bVN4aEx5UFBvVE1VMnBBYWJocDZ2Z1V6OVRLWWFoYUZvNzNQWmRGdWpiWnQ0a0x5UWIwN1Fpb9IBwgFBVV95cUxQaEtGS0NBTXpfS1g4cks0RGR4S2E2SjJNbS03eGVTWjI5SGp1Mms5UndLWng5dTEtekZBWWh2VzdCcjZKd3NOSDZEQmxpYUFzM2FWelVjUjBkcnNHNnBteXJhVnBleDA3aVBBaVN3WHNRY1B3dnBJR2RKbGE2cjFzSF84S3pnUGx3ZGZOVUUwRE5iSEhDMkNIbHBFRnF2M09SZFZmUkpEOFZfLTdrQUhHZWNPdEhIaUlxNkZ2azdOYXVpUQ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOTGVQdFJXWHJfdEhmLWE3NXU1Rm9ydkt5ajJlNmJJZEdnUXB2T3B4WC1qNjJRbTVWb1dXMm1LdU5DRGN4Zlh4MXVpeXhfVGdwUXRoejdlNWZZXzVMUnBaa2wzS3RuaHFLNlpaNVN2WF8zOGxsT0J4ZDBBYmpsT01Zc2FjRGZWTjJFWjhoSm5XMXJXeU0?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQQ2JzSmZxQkI2bXFXSGlaUlZ5a3d0WEx0eENfZW5td3VxN1BqcS1GWWhGSmNMWktCTkpOX2dLNXhuV2JMMFZMZmluNDA1OEZVTHdDMUpqeE54ZXFEWURKdUNodDUyTFlSU0ZjeHQybjJtOVlqM1ZmVUZyMEo0czVjcHVKclhVQ3ZXUlFDa2dmb19yZkJO?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPeDBLOUtWcHdLR3BoNW1hU1A5dGhDNGtFTGtLSng0djJlVWZkdkxHY1czLXZoc3FqU1FfWnY4aUZRSzZOaGp4T0RMa0FKUEFoaGVVWnZGcE13b1MySUFzN2JNTmVTT3g0T041Y3Y3YVFDU3lVdHo4RGRuc3JrWVQxTjZtc05rd0R6SnBELXpzM1IwZV9FTGc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
