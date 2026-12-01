# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:28:28.395945+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 19, 'rule': 2, 'ai': 9, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **3**; {'low_uncalibrated_model_confidence': 2, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 19 unique headlines; 11 named publishers; 0 exact duplicates; 19 HTTPS source links; largest publisher share 21.05%; oldest publication 2026-11-26

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 487.2000 |
| Return 1D (%) | -1.1464 |
| Return 1W (%) | -1.0761 |
| Return 1M (%) | -6.4702 |
| Return YTD (%) | 1.5752 |
| Return 1Y (%) | -0.1569 |
| Annualized volatility (%) | 34.0732 |
| Beta vs SPY | 0.9204 |
| Max drawdown (%) | -27.9702 |
| Sharpe (rf=0) | 0.1943 |
| Downside deviation (rf=0, %) | 21.8604 |
| Sortino (rf=0) | 0.3028 |
| Historical VaR 95% (1D, %) | 2.8549 |
| Historical ES 95% (1D, %) | 4.1000 |
| Correlation vs SPY | 0.4059 |
| Tracking error vs SPY (%) | 31.1630 |
| P/E (trailing) | 25.43 |
| P/B | 7.69 |
| EV/EBITDA | 17.93 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 20.11 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.08 |
| MA50 | 518.4530 |
| Close vs MA50 (%) | -6.0281 |
| MA200 | 444.1315 |
| Close vs MA200 (%) | 9.6972 |
| RSI (14, Wilder) | 38.4746 |
| MACD (12,26) | -9.2460 |
| MACD signal (9) | -5.8867 |
| MACD histogram | -3.3594 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 487.2000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.1464 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.0761 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.4702 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 1.5752 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -0.1569 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.0732 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.8604 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3028 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8549 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1000 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4059 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.1630 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9204 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.9702 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1943 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.1091 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0828 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 25.4280 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 38.4746 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.3594 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.0281 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 9.6972 -> Clearly above the moving-average trend level.

## TAILWINDS

### Microsoft: The CapEx Is Turning Into $196 Billion Of Cash From Operations
- Summary: Microsoft’s capital expenditures are generating significant cash flow, indicating strong operational efficiency.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxNQWFJd3hGSlp5YnRSeEhtQ2ZxMDlvc1FkN01BY3VnVnI4UnRYdGNpcThjWks0UFhxazA1cnd2X1pkRUVmOTZjb2QyNGtLRlE3VWtTQmJrYjFSYUpLd2Q1LVVydE5BZVh5REVLQzJmY1FUTGxscWlUOGJWZ3dxRzI0WXdrQUU3TWJtbXNTX3NpaE9WMEh0VEpNR2Y1aldIRHhmdHVDcGxKWjNVanBIcVZCTmlR?oc=5>

### Microsoft (MSFT) Stock Price Prediction: Microsoft holds above key support as AI optimism meets softer momentum
- Summary: Positive AI sentiment keeps MSFT above support, suggesting potential upside.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNOEhNUlhwRGE4YTBTZk9lelh6TlUyOU54b2UtYkFhYTlfUGhWakZCMEM2X2dJXy1zdHo1OVFXVjViLUJPaG1raUxrcmRtNUFDdHBtMU84QW5leEpidVc1VHc0WXhkWi00MzVRakRMazVlM01rUWQ3MkRSemZRbWtoa0lMc2k2MkgzXzZqXzJrMjEtZUhNOU9jYUpSTkc?oc=5>

### Microsoft to pay dividends next week; Here’s how much 100 MSFT shares will earn
- Summary: Microsoft will distribute dividends next week, providing a return to shareholders.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPUVBRWkNpTFVrN0Foa2FsRlc1VmtoRmRZN2N4Z1NSdGVGU3lnYnE1S2lUYUVhMHJRTHFKOWxncldubEpPUUVGcW1FXzNwMlJPVUNjM2VWZUJzUlYzZnlSLVVqOWNUYzhLRy01d25qY2NfMjZaUTNmN0RSY0tUTmliYW52RUtDQ1ppUkZIbmFmSUI1UkpkZGotazlIOTZlaTFBNWc?oc=5>

## HEADWINDS

### Microsoft Stock (NASDAQ:MSFT) Slips, Telnet on the Way Out
- Summary: Microsoft Stock (NASDAQ:MSFT) Slips, Telnet on the Way Out
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxQcGV6cWk1ajRRS0NsQk9hX1I1TXU3c2hia3lkdmUwelQtdE5yeFJvZmtpMjI4bDJUaWwycFpvUlVvTnZIdnFVenpSUkRFRGtyQk4tNXppWkF1REFvSGF4SXo3b2FrUUNndnNBZG9za2xYUGNiNS1Kekh2cm4yOWZsUXBvOVVGNnk3VF9raA?oc=5>

### Microsoft (MSFT) Stock Falls 1.25% (November 25, 2026): Down 3.6% in Five Sessions
- Summary: Microsoft (MSFT) Stock Falls 1.25% (November 25, 2026): Down 3.6% in Five Sessions
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNdXJYaENYSUFBeHBPZFg5OU12VkdBYVVaNlU5ZVh2YWRfUnowT1BZX0FFUU5yMGpIWTEtS19XLTNRWFdQejdpZG8wVUtFNXJsdk8teV9tOV9VTzJ5TUpzM2NOLWFlUEFOVDlTM1NoenFqTk5pMXhtZzh2S21TcGpOVmkxVTZYamtYcU1sNXI1RU5fNUhXN3VfQUhaMzllVFR0eV84QkdEMG9oOTFqSkdLTUlIVQ?oc=5>

### Cloud Outage Might Change Microsoft (MSFT) Stock Narrative
- Summary: A cloud outage could negatively affect MSFT’s stock narrative.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNZWFuWEYxZnpmZ0h5aTE4TGpqZ1VwV2ZxRE9LSnNiYmRIY21nMFhKTWRlLVZabF9SVDBLT3VRc3p5cVNZMmFjVFBkLTF3UERQaWhUUktLV2QwazVHUHBuMk9qUU00UDM5MjdYNlRDVl8yQWVicE02R0NPbnYwWUFCMWRCN2Vzd0FKbG5YUG5yXzRla0NoMVF0NjBoNEp4NlFoQVI4WnMtMmVVVGZ6a2tmOFRzTW1ZeGY5UlA4SkVFX0J6UdIBxwFBVV95cUxQYXNEWnh3XzhqWl9sLVhaekhvbjNsWnM1WHZUSzk1aHBubjR1ZEN4b21oaGNTejgzY3RHTzNmZ3ZrTGUyQWR4TmxXOXp4Zzl2RVNBWTB6VTIwWmc5V1YyZkd0cU0yUEFtam5FTWtlLS03blY0QXRLajJnQ1ZmcE12dU1SNEt6ckFVSi02S2pTZ2hfWUlnb3FYbmh1eEpCQkUtbGNPYUZvRzRRYXoxU0NzZjZ2VmNlejIzUFVzQ1R6YjJ3a1RfbVcw?oc=5>

### Microsoft, Apple Pay and FAA: A Recap of November's worst tech days (MSFT:NASDAQ)
- Summary: Recap highlights MSFT’s involvement in tech downturns.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNWDBxY2gyV1RHR284b2RYQnJvT2JkTWFqWktLQ3hYSWw4VjlsRElFUUlDLUZJdWEzNmZnVzRHbXpkeHk5V1hiUmFqckdwQWYySk1IZFBkNFR6VnlOMjdFVkxncDlpNVJNb1J0eUtKcnVjQW5nSGdxZWh3ZURBNDZXTVYya3ZiTkZ6VUJfaFV0cUMtYVJ2SEV2bi02NjBVUDZLTHktXw?oc=5>

### Microsoft (MSFT) Tied To US Air Force Cloud One Cybersecurity Breach
- Summary: Cyber breach linked to MSFT raises security concerns.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQaXpBclpEQnRaUzBJWl93bkVJZ1B4N0o4Q0xXaU9xVlNtUzZLUVJLRDFPVHRBUmtEOVhwYkZqallaTU9UZExPaUxoTG1TRGhLQVVaVzRuWVJjWDI3SjM1YnYzUWFiVGpUS1hISnhqcTBta2hIbkxDYnVuQWFDV2E2UGNDS2FDZWhyT1UzeFROdVZ2eDc2TmZMTnUtUDRxM3hWWGw5UllGZjFXT0lUX1RILThIUFNTQ29vM1Rld2YyZ3dyaHBQVHfSAcsBQVVfeXFMTlc1ZmJzZWNsYkwtNElvUllEek5EaGJNUlp4TzYtQjZkeHprM0IwM283ZFN5X0tfRmRxYVBxRG91VXJrcnBqbDVkUlhQdkdSb1dPbmROVGF4SVZOdFc1b0wxaTRwdzl0Tl95YlByZ25BS21RZDhGeFdFbUNjbzBuRGJmTVNEaWM3WkVUTDUxUHJqMGo0aUc0dm96SWY3SGtLMXpTR0NDVWI3MWx0aU1Jd2VFTHFWUnR6WmFDVlBFWDBJeVBoY3djYWR5R3M?oc=5>

### Microsoft (MSFT) Stock Price Prediction: AI-strength narrative meets a technically fragile pullback
- Summary: AI optimism faces pullback, potentially dampening MSFT’s outlook.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNTkxYbEw2YzZfUVZ1Nm9rSW9OWG5Lck5UaE9wa3p6WXBMMjZ5MU0zYkpLTlNmQ2o5U2pGeHdsTUNadlZkVlYzRVUwV3JfaHFxNDRNdU9HN3llM1EyWWh2bHU2R1FMUk1TUm9hMHRLd0VZRXRfdmpyUVQwMWs0bURBOTN0LVdkNjVrc2ZrRWhNMzBpOFFkUThySnNFQ1FocUdlTnZv?oc=5>

## CATALYSTS

### Microsoft stock consolidates near $497.38 resistance while intraday buyers show dominance
- Summary: Stock price is holding near resistance, showing mixed buying pressure.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQWlRzN0lfSDBvZ0xCbXVMSkJ1QnBxcm5lXzNmS08yV0Nmek1lNnlQWmJ3MFpwSDM3THktYUtzM3F4Yi1tY2swcGlRNlR4Q0l1ZnZ3bWY1OFNIdmpBbXo1RERqY01nOHZaRk01eVY3R0xDbjVlWTdtOFM1S0d2OWJSQ1JEay1ISDYxOVVkaDUydC1hZw?oc=5>

## RISKS

### Why Is Microsoft (MSFT) Down 7.6% Since Last Earnings Report?
- Summary: Shares fell 7.6% after earnings, reflecting investor concerns about performance.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNNHFVMmZSRUw3SnZ0YmZrQmlXcjFOWFQ5bi10U1pKSlR3ZlZYNWN3dkZZSnh5bHJlX2xSaFJvdWR1WW9xcjAxTXZ4U0NKcDFGaXAxZHo3aHJrQ3VkUmJwdmY5YnZpTkJLYlV4d2g3aG5kS1NHTzFKTVJSb0JtMWFBT1ZwMjBVVWtzX2lqbHZmMDlWTnV0?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **25.43** | **7.69** | **17.93** | **18.80** | **3,618,042,019,840.00 USD** | **-0.16** |
| ORCL | 17.31 | 5.40 | 13.69 | 29.60 | 344,319,688,704.00 USD | -44.58 |
| GOOGL | 15.41 | 5.50 | 19.04 | 24.70 | 3,628,696,862,720.00 USD | -7.57 |
| AMZN | 20.92 | 4.56 | 16.27 | 12.10 | 2,797,791,084,544.00 USD | 10.94 |

Peers fetched as_of: 2026-11-30; MSFT reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 19,953,000,000.00 USD; period 2010-10-01/2010-12-31; fiscal year/reporting period 2011/Q2
- Net income (latest available single quarter): 36,629,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMisgFBVV95cUxNQWFJd3hGSlp5YnRSeEhtQ2ZxMDlvc1FkN01BY3VnVnI4UnRYdGNpcThjWks0UFhxazA1cnd2X1pkRUVmOTZjb2QyNGtLRlE3VWtTQmJrYjFSYUpLd2Q1LVVydE5BZVh5REVLQzJmY1FUTGxscWlUOGJWZ3dxRzI0WXdrQUU3TWJtbXNTX3NpaE9WMEh0VEpNR2Y1aldIRHhmdHVDcGxKWjNVanBIcVZCTmlR?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNOEhNUlhwRGE4YTBTZk9lelh6TlUyOU54b2UtYkFhYTlfUGhWakZCMEM2X2dJXy1zdHo1OVFXVjViLUJPaG1raUxrcmRtNUFDdHBtMU84QW5leEpidVc1VHc0WXhkWi00MzVRakRMazVlM01rUWQ3MkRSemZRbWtoa0lMc2k2MkgzXzZqXzJrMjEtZUhNOU9jYUpSTkc?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPUVBRWkNpTFVrN0Foa2FsRlc1VmtoRmRZN2N4Z1NSdGVGU3lnYnE1S2lUYUVhMHJRTHFKOWxncldubEpPUUVGcW1FXzNwMlJPVUNjM2VWZUJzUlYzZnlSLVVqOWNUYzhLRy01d25qY2NfMjZaUTNmN0RSY0tUTmliYW52RUtDQ1ppUkZIbmFmSUI1UkpkZGotazlIOTZlaTFBNWc?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxQcGV6cWk1ajRRS0NsQk9hX1I1TXU3c2hia3lkdmUwelQtdE5yeFJvZmtpMjI4bDJUaWwycFpvUlVvTnZIdnFVenpSUkRFRGtyQk4tNXppWkF1REFvSGF4SXo3b2FrUUNndnNBZG9za2xYUGNiNS1Kekh2cm4yOWZsUXBvOVVGNnk3VF9raA?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNdXJYaENYSUFBeHBPZFg5OU12VkdBYVVaNlU5ZVh2YWRfUnowT1BZX0FFUU5yMGpIWTEtS19XLTNRWFdQejdpZG8wVUtFNXJsdk8teV9tOV9VTzJ5TUpzM2NOLWFlUEFOVDlTM1NoenFqTk5pMXhtZzh2S21TcGpOVmkxVTZYamtYcU1sNXI1RU5fNUhXN3VfQUhaMzllVFR0eV84QkdEMG9oOTFqSkdLTUlIVQ?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNZWFuWEYxZnpmZ0h5aTE4TGpqZ1VwV2ZxRE9LSnNiYmRIY21nMFhKTWRlLVZabF9SVDBLT3VRc3p5cVNZMmFjVFBkLTF3UERQaWhUUktLV2QwazVHUHBuMk9qUU00UDM5MjdYNlRDVl8yQWVicE02R0NPbnYwWUFCMWRCN2Vzd0FKbG5YUG5yXzRla0NoMVF0NjBoNEp4NlFoQVI4WnMtMmVVVGZ6a2tmOFRzTW1ZeGY5UlA4SkVFX0J6UdIBxwFBVV95cUxQYXNEWnh3XzhqWl9sLVhaekhvbjNsWnM1WHZUSzk1aHBubjR1ZEN4b21oaGNTejgzY3RHTzNmZ3ZrTGUyQWR4TmxXOXp4Zzl2RVNBWTB6VTIwWmc5V1YyZkd0cU0yUEFtam5FTWtlLS03blY0QXRLajJnQ1ZmcE12dU1SNEt6ckFVSi02S2pTZ2hfWUlnb3FYbmh1eEpCQkUtbGNPYUZvRzRRYXoxU0NzZjZ2VmNlejIzUFVzQ1R6YjJ3a1RfbVcw?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNWDBxY2gyV1RHR284b2RYQnJvT2JkTWFqWktLQ3hYSWw4VjlsRElFUUlDLUZJdWEzNmZnVzRHbXpkeHk5V1hiUmFqckdwQWYySk1IZFBkNFR6VnlOMjdFVkxncDlpNVJNb1J0eUtKcnVjQW5nSGdxZWh3ZURBNDZXTVYya3ZiTkZ6VUJfaFV0cUMtYVJ2SEV2bi02NjBVUDZLTHktXw?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQaXpBclpEQnRaUzBJWl93bkVJZ1B4N0o4Q0xXaU9xVlNtUzZLUVJLRDFPVHRBUmtEOVhwYkZqallaTU9UZExPaUxoTG1TRGhLQVVaVzRuWVJjWDI3SjM1YnYzUWFiVGpUS1hISnhqcTBta2hIbkxDYnVuQWFDV2E2UGNDS2FDZWhyT1UzeFROdVZ2eDc2TmZMTnUtUDRxM3hWWGw5UllGZjFXT0lUX1RILThIUFNTQ29vM1Rld2YyZ3dyaHBQVHfSAcsBQVVfeXFMTlc1ZmJzZWNsYkwtNElvUllEek5EaGJNUlp4TzYtQjZkeHprM0IwM283ZFN5X0tfRmRxYVBxRG91VXJrcnBqbDVkUlhQdkdSb1dPbmROVGF4SVZOdFc1b0wxaTRwdzl0Tl95YlByZ25BS21RZDhGeFdFbUNjbzBuRGJmTVNEaWM3WkVUTDUxUHJqMGo0aUc0dm96SWY3SGtLMXpTR0NDVWI3MWx0aU1Jd2VFTHFWUnR6WmFDVlBFWDBJeVBoY3djYWR5R3M?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNTkxYbEw2YzZfUVZ1Nm9rSW9OWG5Lck5UaE9wa3p6WXBMMjZ5MU0zYkpLTlNmQ2o5U2pGeHdsTUNadlZkVlYzRVUwV3JfaHFxNDRNdU9HN3llM1EyWWh2bHU2R1FMUk1TUm9hMHRLd0VZRXRfdmpyUVQwMWs0bURBOTN0LVdkNjVrc2ZrRWhNMzBpOFFkUThySnNFQ1FocUdlTnZv?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQWlRzN0lfSDBvZ0xCbXVMSkJ1QnBxcm5lXzNmS08yV0Nmek1lNnlQWmJ3MFpwSDM3THktYUtzM3F4Yi1tY2swcGlRNlR4Q0l1ZnZ3bWY1OFNIdmpBbXo1RERqY01nOHZaRk01eVY3R0xDbjVlWTdtOFM1S0d2OWJSQ1JEay1ISDYxOVVkaDUydC1hZw?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNNHFVMmZSRUw3SnZ0YmZrQmlXcjFOWFQ5bi10U1pKSlR3ZlZYNWN3dkZZSnh5bHJlX2xSaFJvdWR1WW9xcjAxTXZ4U0NKcDFGaXAxZHo3aHJrQ3VkUmJwdmY5YnZpTkJLYlV4d2g3aG5kS1NHTzFKTVJSb0JtMWFBT1ZwMjBVVWtzX2lqbHZmMDlWTnV0?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
