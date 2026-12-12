# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2026-12-11**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2026-12-11**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-12T13:41:04.367083+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 5, 'ai': 8, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261211T133447Z-da411cdc/AAPL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 13 named publishers; 0 exact duplicates; 23 HTTPS source links; largest publisher share 26.09%; oldest publication 2026-12-05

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
| EV/EBITDA | 29.15 |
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

### AAPL Stock Drops 6% After Apple Passes AI-Driven Chip Costs to Consumers
- Summary: AAPL Stock Drops 6% After Apple Passes AI-Driven Chip Costs to Consumers
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMia0FVX3lxTE9NWEN4RG5nOWsteDVGcGZ4ZldKRHZvZnhtaWFfNjkwWXdCU1d3RTNjRzEzLVlOVU8zX0tqUFE4c1UzZW94X2h5V1VmTFhPeE01MmI5M3pNQk9IRWhMTERoVTNIZHlDRnVYSjE4?oc=5>

### Apple Stock (AAPL) Falls 3.1% as Inflation Data Hits Stocks (Dec 10)
- Summary: Apple Stock (AAPL) Falls 3.1% as Inflation Data Hits Stocks (Dec 10)
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE4zSjJpcFAwYW04eVFCYTdHMUJLbi05X290UW9lcWh0bGRBLUY0ZVhuS0xmM1lqeldtel85X2FKT2htWS1qZWpEdHljMzF0RXhXYl9OazBTN0YwOFpadE51U0xJa1J1bHc4X2ZySHAzVDVpWi1zTXhpNk1ReUtjV1k?oc=5>

## CATALYSTS

### Apple App Store saw 7% revenue growth in November, UBS says (AAPL:NASDAQ)
- Summary: Apple App Store saw 7% revenue growth in November, UBS says (AAPL:NASDAQ)
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOTE1jWmpjSFY3bTN4UktmZEFYejI0Y2JDVGx5NXVhUVJMUVpEa01hQWdIaTd1UVh3elBvaGNKYy1NazAybzFEWWEwZE5KVDlSNk5kSVJMLTdIOWlVUGNhNnZoYkpscVZ6dDNRdGZwZ2VOWEIyV2xNSUpRQ0R4d3VJcU1BVTc4RDdNS3JjM1pJb2tWSEFKTk9sS0ZNUQ?oc=5>

### Apple looks to launch robotic version of new HomeView device next year, Bloomberg reports
- Summary: Apple looks to launch robotic version of new HomeView device next year, Bloomberg reports
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxQbktYTUV3QnA0Ny1RUkN3N3N3RUJIUzJ0ZllKaEpfdHYzcnFqMTdqLW12VEFtbmRnRV9lTHVDSEdNYTV5WWpINDJjRDVrRHI2V3JyY2pzaGlxQ3NNTTQzWDlqbDNyaXNONlNsS0FtOGttbTRCLTNSWlRORnBObEJRTlhYdXZUQVRBM3lEeGhjWk51V1RRRk9pb1BpMGdsYTRxYU9OdUV5U3RlbzA5T0V6WnJMNnRiclhMWFRHWkUxbk16VGtJ?oc=5>

### Apple (AAPL), What Is Behind The Fresh Attention On This Stock?
- Summary: Questioning reasons for increased analyst focus on Apple.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPdlBtc3kzZjhscnN5NHRiVC0yaTR3OFNUSm9BY3FRbHFnVEo5Q3h2ZHF4ejlkVkxtMk8weFVSVW9UZGFNUjNFYXJOblpIUENnZ3NMNEFqODE5R25ZOWpwTUltXzFFZzkzeVZ6bVF5ajVPdEFtR19VbXh3M2p2a0ZXbm9PdVRJOVI3R1J0SlNPMjBMNjJFNndYZkFCSlB5RUE?oc=5>

### How Much Is Apple Stock Up in 2026? AAPL and the Nasdaq-100
- Summary: Apple’s 2026 stock performance relative to Nasdaq-100.
- Date: 2026-12-09 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiV0FVX3lxTE92M2pHQ1AxT1M2eVh2UE1WNnRnVE85enB2eDgzOUhwVGs2US1BelV5WExqNWczbFoxbXdBelNWM2tDRF85TWVNR3VpRjlTQ21mTHNZUmpSTQ?oc=5>

### Why Is Apple Inc. (AAPL) Attracting Billionaire Investors Despite Its Expensive Valuation?
- Summary: Apple’s high valuation still draws billionaire investors, indicating strong confidence in future growth.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOZTBORUFGZFR5Z00wcjRWWW1XYW5ZRlJWOFRvR3RsS1BOLURXdXdRYVpkY3RIMXRpZWFfVEhBNlRxdy1MbUVpNzdnVnhCTXpWOWx3QU5oRDFrQl91dnNId3kybEdBSVpoQlc2SzdnX1d5ek9qRzJreEJCM0xwcjlES3dFbWZEWmRjeXUtWXlMMnZUQmpuSFNFWWlB?oc=5>

### Apple (AAPL) Is Fast Tracking A HomeView Robot For 2027
- Summary: Apple accelerates HomeView robot development, targeting 2027 launch, signaling future product expansion.
- Date: 2026-12-09 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOcEwzSXZtOXlRS3ZZUjJUcC1rNUI0OWI4TG5LMktIcU1GaXJ0UkJMX3ZQeEM1dnRFSHc1cnBhT3p0ZXNqX2wxTjFGYW5MeGIzYllUOERfWmYxUnFwVS1Za3JzNU8wU3cyQmNKdE5FSkhyTnFZTklwWkE4eV9xbXZBb2lEd3FXeWVoZUh1ODlXc3BBeDBsVDN4RFVNZ0pYdw?oc=5>

### Siri, Buy Me an iPhone: What Apple’s Bet on AI Commerce Means for AAPL Stock
- Summary: Apple’s AI commerce strategy is expected to boost product relevance and drive stock performance.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNMm14dkRXS1ByZUxEdjFOUmlXa09HaDBiTnJ2VDhFUmg0N2x4cVBPNFYxd1lwTUVlQkdqSEt5SVlfcWpjc2pubEJJQk9tem9VZjNmWjJaVTVnUHV2NEc4dnVqRHZXbnF2T1NKUjk1SlZGeDhvc1VwemhVeFZ2NHd4a3BCZkV1R0lyaVJ5Q0x4NTU4VkU?oc=5>

### Apple: The $599 Million Test For Preserving Services Margins (NASDAQ:AAPL)
- Summary: Apple is testing a $599M strategy to maintain services profit margins, indicating focus on revenue growth and cost control.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNT2NwNEdqZnFrZDJ6bGZGQS10TjlaRXlVdmVtMjZlZUtaY283aEdoNzNkM0kzQ1U5S3loYXMzeEpfaTBybW1KSkhIQWpNeEFGUl81cEhDTDVzNU9LX2xVQmVaY1hTZHNKSnZoSFdDQzBVdHNRUWNiQnk1bEV0Z3JscFVtT1FtYVQzMHUyMTk4M0tkTUNKNWwwbFVCUm1LRThM?oc=5>

### Analysts’ Opinions Are Mixed on These Technology Stocks: UiPath (PATH), Apple (AAPL) and Box (BOX)
- Summary: Mixed analyst views on Apple and peers, reflecting market uncertainty.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAJBVV95cUxOaFNLaC1FOV9xZXN0VTFSMUJUa3pfVkNicGtRV3dmWmo2a2gtOTdXZl9DQ1FBLUllR3RxYWkzNU44MHdlMVgxTEtJZkRnM2lKOUt1U0NMSXNtN0J3QTUxRmJZUFd1OVFHNFFKSkNBWlRwdTFQUzdqb0V3c2w2OFFMbC1SQTR4eWFKb04zMUNKNmFKQm9yb2pWVUN5SVdNX1doWEdRZlZfaXA1M3dPdmZXbHVQQkl1Ny1VcklfM3lGcEZBdy1jRS1jX2t1TzB0UkljXy14OXhOU3dUZUxhSEV6WGRodml2SllXZW9QSU1WVU50Y2theFJXN0RGZFFoSlhGaG9iWA?oc=5>

## RISKS

### Apple challenges $2B EU antitrust fine over App Store rules (AAPL:NASDAQ)
- Summary: Apple challenges $2B EU antitrust fine over App Store rules (AAPL:NASDAQ)
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQR0Y1bFczX0VWdUlneTFIRHNOTHdtU1Fac2MzZllHQXk2VUFxWTdremhsbFVOYkJMZldmV2I2TWhyT1JhU0ZXNndlUjVpQmlJWkdaWlFodlpDOFlTTEJGU0pUbjRBXzhMZFJTUlA1czRKRVVUbTByWUtoWTRtQ05RVG05c0kxZjJOd2hVSFZtd05sSmNiYndocUVDYVY?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AAPL** | **37.71** | **43.91** | **29.15** | **11.70** | **4,921,323,159,552.00 USD** | **22.23** |
| MSFT | 22.96 | 6.94 | 16.28 | 18.80 | 3,266,857,140,224.00 USD | -8.26 |
| GOOGL | 14.19 | 5.01 | 17.50 | 24.70 | 3,305,241,837,568.00 USD | -13.71 |
| SONY | 18.95 | 2.74 | 0.29 | 10.30 | 147,645,104,128.00 USD | -5.01 |

Peers fetched as_of: 2026-12-11; AAPL reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-11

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
- https://news.google.com/rss/articles/CBMia0FVX3lxTE9NWEN4RG5nOWsteDVGcGZ4ZldKRHZvZnhtaWFfNjkwWXdCU1d3RTNjRzEzLVlOVU8zX0tqUFE4c1UzZW94X2h5V1VmTFhPeE01MmI5M3pNQk9IRWhMTERoVTNIZHlDRnVYSjE4?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE4zSjJpcFAwYW04eVFCYTdHMUJLbi05X290UW9lcWh0bGRBLUY0ZVhuS0xmM1lqeldtel85X2FKT2htWS1qZWpEdHljMzF0RXhXYl9OazBTN0YwOFpadE51U0xJa1J1bHc4X2ZySHAzVDVpWi1zTXhpNk1ReUtjV1k?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOTE1jWmpjSFY3bTN4UktmZEFYejI0Y2JDVGx5NXVhUVJMUVpEa01hQWdIaTd1UVh3elBvaGNKYy1NazAybzFEWWEwZE5KVDlSNk5kSVJMLTdIOWlVUGNhNnZoYkpscVZ6dDNRdGZwZ2VOWEIyV2xNSUpRQ0R4d3VJcU1BVTc4RDdNS3JjM1pJb2tWSEFKTk9sS0ZNUQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxQbktYTUV3QnA0Ny1RUkN3N3N3RUJIUzJ0ZllKaEpfdHYzcnFqMTdqLW12VEFtbmRnRV9lTHVDSEdNYTV5WWpINDJjRDVrRHI2V3JyY2pzaGlxQ3NNTTQzWDlqbDNyaXNONlNsS0FtOGttbTRCLTNSWlRORnBObEJRTlhYdXZUQVRBM3lEeGhjWk51V1RRRk9pb1BpMGdsYTRxYU9OdUV5U3RlbzA5T0V6WnJMNnRiclhMWFRHWkUxbk16VGtJ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPdlBtc3kzZjhscnN5NHRiVC0yaTR3OFNUSm9BY3FRbHFnVEo5Q3h2ZHF4ejlkVkxtMk8weFVSVW9UZGFNUjNFYXJOblpIUENnZ3NMNEFqODE5R25ZOWpwTUltXzFFZzkzeVZ6bVF5ajVPdEFtR19VbXh3M2p2a0ZXbm9PdVRJOVI3R1J0SlNPMjBMNjJFNndYZkFCSlB5RUE?oc=5
- https://news.google.com/rss/articles/CBMiV0FVX3lxTE92M2pHQ1AxT1M2eVh2UE1WNnRnVE85enB2eDgzOUhwVGs2US1BelV5WExqNWczbFoxbXdBelNWM2tDRF85TWVNR3VpRjlTQ21mTHNZUmpSTQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOZTBORUFGZFR5Z00wcjRWWW1XYW5ZRlJWOFRvR3RsS1BOLURXdXdRYVpkY3RIMXRpZWFfVEhBNlRxdy1MbUVpNzdnVnhCTXpWOWx3QU5oRDFrQl91dnNId3kybEdBSVpoQlc2SzdnX1d5ek9qRzJreEJCM0xwcjlES3dFbWZEWmRjeXUtWXlMMnZUQmpuSFNFWWlB?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOcEwzSXZtOXlRS3ZZUjJUcC1rNUI0OWI4TG5LMktIcU1GaXJ0UkJMX3ZQeEM1dnRFSHc1cnBhT3p0ZXNqX2wxTjFGYW5MeGIzYllUOERfWmYxUnFwVS1Za3JzNU8wU3cyQmNKdE5FSkhyTnFZTklwWkE4eV9xbXZBb2lEd3FXeWVoZUh1ODlXc3BBeDBsVDN4RFVNZ0pYdw?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNMm14dkRXS1ByZUxEdjFOUmlXa09HaDBiTnJ2VDhFUmg0N2x4cVBPNFYxd1lwTUVlQkdqSEt5SVlfcWpjc2pubEJJQk9tem9VZjNmWjJaVTVnUHV2NEc4dnVqRHZXbnF2T1NKUjk1SlZGeDhvc1VwemhVeFZ2NHd4a3BCZkV1R0lyaVJ5Q0x4NTU4VkU?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNT2NwNEdqZnFrZDJ6bGZGQS10TjlaRXlVdmVtMjZlZUtaY283aEdoNzNkM0kzQ1U5S3loYXMzeEpfaTBybW1KSkhIQWpNeEFGUl81cEhDTDVzNU9LX2xVQmVaY1hTZHNKSnZoSFdDQzBVdHNRUWNiQnk1bEV0Z3JscFVtT1FtYVQzMHUyMTk4M0tkTUNKNWwwbFVCUm1LRThM?oc=5
- https://news.google.com/rss/articles/CBMihAJBVV95cUxOaFNLaC1FOV9xZXN0VTFSMUJUa3pfVkNicGtRV3dmWmo2a2gtOTdXZl9DQ1FBLUllR3RxYWkzNU44MHdlMVgxTEtJZkRnM2lKOUt1U0NMSXNtN0J3QTUxRmJZUFd1OVFHNFFKSkNBWlRwdTFQUzdqb0V3c2w2OFFMbC1SQTR4eWFKb04zMUNKNmFKQm9yb2pWVUN5SVdNX1doWEdRZlZfaXA1M3dPdmZXbHVQQkl1Ny1VcklfM3lGcEZBdy1jRS1jX2t1TzB0UkljXy14OXhOU3dUZUxhSEV6WGRodml2SllXZW9QSU1WVU50Y2theFJXN0RGZFFoSlhGaG9iWA?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQR0Y1bFczX0VWdUlneTFIRHNOTHdtU1Fac2MzZllHQXk2VUFxWTdremhsbFVOYkJMZldmV2I2TWhyT1JhU0ZXNndlUjVpQmlJWkdaWlFodlpDOFlTTEJGU0pUbjRBXzhMZFJTUlA1czRKRVVUbTByWUtoWTRtQ05RVG05c0kxZjJOd2hVSFZtd05sSmNiYndocUVDYVY?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
