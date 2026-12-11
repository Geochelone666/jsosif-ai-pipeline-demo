# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:35:08.921662+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 4, 'ai': 10, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **0** exact headline/source/date matches; prior report **N/A** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 10 named publishers; 0 exact duplicates; 21 HTTPS source links; largest publisher share 42.86%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 341.4300 |
| Return 1D (%) | -3.0772 |
| Return 1W (%) | -1.5626 |
| Return 1M (%) | -1.9571 |
| Return YTD (%) | 26.0279 |
| Return 1Y (%) | 22.8996 |
| Annualized volatility (%) | 25.1733 |
| Beta vs SPY | 0.5772 |
| Max drawdown (%) | -12.7062 |
| Sharpe (rf=0) | 0.9485 |
| Downside deviation (rf=0, %) | 17.2994 |
| Sortino (rf=0) | 1.3802 |
| Historical VaR 95% (1D, %) | 2.1065 |
| Historical ES 95% (1D, %) | 3.5516 |
| Correlation vs SPY | 0.3531 |
| Tracking error vs SPY (%) | 24.4352 |
| P/E (trailing) | 38.02 |
| P/B | 44.27 |
| EV/EBITDA | 29.15 |
| Revenue growth (%) | 11.70 |
| Forward P/E (estimate) | 32.29 |
| Gross margin (%) | 48.79 |
| Operating margin (%) | 33.01 |
| Return on equity (%) | 142.26 |
| Free cash flow yield (%) | 2.13 |
| MA50 | 345.6477 |
| Close vs MA50 (%) | -1.2202 |
| MA200 | 308.2212 |
| Close vs MA200 (%) | 10.7744 |
| RSI (14, Wilder) | 42.8667 |
| MACD (12,26) | 0.6923 |
| MACD signal (9) | 1.8067 |
| MACD histogram | -1.1144 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AAPL': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 341.4300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -3.0772 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.5626 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.9571 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 26.0279 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 22.8996 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.1733 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.2994 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.3802 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5516 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3531 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.4352 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5772 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -12.7062 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9485 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 32.2928 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 48.7860 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.0100 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 142.2570 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.1295 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 38.0212 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.8667 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.1144 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.2202 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 10.7744 -> Clearly above the moving-average trend level.

## TAILWINDS

### Apple Is Up 29% This Year While Tech Slumps. Is It the New Coca-Cola for Long-Term Investors?
- Summary: Apple’s strong year‑to‑date performance amid tech slump.
- Date: 2026-12-10 | Impact: high | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxPSkxISy00LUkzd3FaalVDVGRnNnVLUXc2Sk5KNGtFakJrWkRRWW9KMW1HV2lZdjZ0dk9hdUFuVE9sTV9DRDFQVk8yV0dHQjRCUUswMWRqanU3WV9vY2dERS1DU1I4RV81Mm16eTZpTkxGM2N3LWhrRDRNcDRmWGpzdzN6bXJWMEZUZzJQWkdmbHdOSU0xY1AtaDhBMTZ4Tl9CanpzNDZzZWxMc3hJNTViai1DalRaTm1XaHV5R2NuUE1OYl9SY2pGbW1iM0JuSlk?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Apple (AAPL) Faces IPhone Duo Repair Part Shortages Six Weeks After Launch
- Summary: Apple (AAPL) Faces IPhone Duo Repair Part Shortages Six Weeks After Launch
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPZ0JJYUk0eWdRNGlaYkZaeFlWNU11YkVPYVpLQVF4YmtUYW1WdUFNV3gzdGRoTF9Yb1lBaGg2b3ZVVHFOM2JVN3dwUUU2M1dUcG8zdkItZDBQNzZPTXpsbmVmUnR3Z0FnT2pjZFNBMWlGMHlqNWlzQk9PbnZtSGV4b3JoNm1pVGtMNDR0cTlBang4OGlQOVY4?oc=5>

### Apple App Store saw 7% revenue growth in November, UBS says (AAPL:NASDAQ)
- Summary: Apple App Store saw 7% revenue growth in November, UBS says (AAPL:NASDAQ)
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOTE1jWmpjSFY3bTN4UktmZEFYejI0Y2JDVGx5NXVhUVJMUVpEa01hQWdIaTd1UVh3elBvaGNKYy1NazAybzFEWWEwZE5KVDlSNk5kSVJMLTdIOWlVUGNhNnZoYkpscVZ6dDNRdGZwZ2VOWEIyV2xNSUpRQ0R4d3VJcU1BVTc4RDdNS3JjM1pJb2tWSEFKTk9sS0ZNUQ?oc=5>

### Apple looks to launch robotic version of new HomeView device next year, Bloomberg reports
- Summary: Apple looks to launch robotic version of new HomeView device next year, Bloomberg reports
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxQbktYTUV3QnA0Ny1RUkN3N3N3RUJIUzJ0ZllKaEpfdHYzcnFqMTdqLW12VEFtbmRnRV9lTHVDSEdNYTV5WWpINDJjRDVrRHI2V3JyY2pzaGlxQ3NNTTQzWDlqbDNyaXNONlNsS0FtOGttbTRCLTNSWlRORnBObEJRTlhYdXZUQVRBM3lEeGhjWk51V1RRRk9pb1BpMGdsYTRxYU9OdUV5U3RlbzA5T0V6WnJMNnRiclhMWFRHWkUxbk16VGtJ?oc=5>

### How Much Is Apple Stock Up in 2026? AAPL and the Nasdaq-100
- Summary: Apple’s 2026 stock performance relative to Nasdaq-100.
- Date: 2026-12-09 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiV0FVX3lxTE92M2pHQ1AxT1M2eVh2UE1WNnRnVE85enB2eDgzOUhwVGs2US1BelV5WExqNWczbFoxbXdBelNWM2tDRF85TWVNR3VpRjlTQ21mTHNZUmpSTQ?oc=5>

### Apple: The $599 Million Test For Preserving Services Margins (NASDAQ:AAPL)
- Summary: Apple is testing a $599M strategy to maintain services profit margins, indicating focus on revenue growth and cost control.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNT2NwNEdqZnFrZDJ6bGZGQS10TjlaRXlVdmVtMjZlZUtaY283aEdoNzNkM0kzQ1U5S3loYXMzeEpfaTBybW1KSkhIQWpNeEFGUl81cEhDTDVzNU9LX2xVQmVaY1hTZHNKSnZoSFdDQzBVdHNRUWNiQnk1bEV0Z3JscFVtT1FtYVQzMHUyMTk4M0tkTUNKNWwwbFVCUm1LRThM?oc=5>

### Is Apple the new Coca-Cola? Wall Street analyst gives tech stock a surprising new label.
- Summary: Analyst compares Apple to Coca-Cola, labeling it as a new type of tech stock.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxOeEM0OTFvQ3c1RnhaNG1wU1B4QnJsVlNqMjhwU3dTejg1TVZOVi1EamdoQ0JPVjBoa0ZuVlR2bTdFV0k3eDY1dzZPQ00wZ2l2YWJwZUhkY2J3emtwRnZLMUZxUERPdU4xZ1M1US1zMnhDODlpTWpHZ1hxN0lhbnNsb2NYcnE5NlRHdGhZSmgzMUd5RlptLVcycmpETlJrdzd6ckNQTndkZ0RTVmw5V0s2Uzljdy15U1RJaGNfMTZTdGtGZkdsU3J1QTRrN21xVGxaUDBOa2JyOXRMUFNVYUVBSVZINnA?oc=5>

### Apple (AAPL), What Is Behind The Fresh Attention On This Stock?
- Summary: Questioning reasons for increased analyst focus on Apple.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPdlBtc3kzZjhscnN5NHRiVC0yaTR3OFNUSm9BY3FRbHFnVEo5Q3h2ZHF4ejlkVkxtMk8weFVSVW9UZGFNUjNFYXJOblpIUENnZ3NMNEFqODE5R25ZOWpwTUltXzFFZzkzeVZ6bVF5ajVPdEFtR19VbXh3M2p2a0ZXbm9PdVRJOVI3R1J0SlNPMjBMNjJFNndYZkFCSlB5RUE?oc=5>

### Apple (AAPL) Stock Could Be 31% Overvalued Following Encryption Push
- Summary: Analyst suggests Apple may be 31% overvalued due to encryption push.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQWThrTmRmeXVjczJ0RlplemJVMUpzZUxMR0FLcnFjT28zbWNNRmd4SjFoWGtvYmZaUHdzamp6bmhsOUJQV2t2R2kzQlpycmt2SThuZmt6VnU1a2FKMlE5S0t1MHBhcDBQWG9nNmY4cTVhd0NNTFBCTEhjRThuZzM3N2RvbVBCOHVMdXlUcWVBd3gzMms1?oc=5>

### Why Is Apple Inc. (AAPL) Attracting Billionaire Investors Despite Its Expensive Valuation?
- Summary: Apple’s high valuation still draws billionaire investors, indicating strong confidence in future growth.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOZTBORUFGZFR5Z00wcjRWWW1XYW5ZRlJWOFRvR3RsS1BOLURXdXdRYVpkY3RIMXRpZWFfVEhBNlRxdy1MbUVpNzdnVnhCTXpWOWx3QU5oRDFrQl91dnNId3kybEdBSVpoQlc2SzdnX1d5ek9qRzJreEJCM0xwcjlES3dFbWZEWmRjeXUtWXlMMnZUQmpuSFNFWWlB?oc=5>

### Siri, Buy Me an iPhone: What Apple’s Bet on AI Commerce Means for AAPL Stock
- Summary: Apple’s AI commerce strategy is expected to boost product relevance and drive stock performance.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNMm14dkRXS1ByZUxEdjFOUmlXa09HaDBiTnJ2VDhFUmg0N2x4cVBPNFYxd1lwTUVlQkdqSEt5SVlfcWpjc2pubEJJQk9tem9VZjNmWjJaVTVnUHV2NEc4dnVqRHZXbnF2T1NKUjk1SlZGeDhvc1VwemhVeFZ2NHd4a3BCZkV1R0lyaVJ5Q0x4NTU4VkU?oc=5>

### Apple (AAPL) Is Fast Tracking A HomeView Robot For 2027
- Summary: Apple accelerates HomeView robot development, targeting 2027 launch, signaling future product expansion.
- Date: 2026-12-09 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOcEwzSXZtOXlRS3ZZUjJUcC1rNUI0OWI4TG5LMktIcU1GaXJ0UkJMX3ZQeEM1dnRFSHc1cnBhT3p0ZXNqX2wxTjFGYW5MeGIzYllUOERfWmYxUnFwVS1Za3JzNU8wU3cyQmNKdE5FSkhyTnFZTklwWkE4eV9xbXZBb2lEd3FXeWVoZUh1ODlXc3BBeDBsVDN4RFVNZ0pYdw?oc=5>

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
| **AAPL** | **38.02** | **44.27** | **29.15** | **11.70** | **4,961,722,695,680.00 USD** | **22.90** |
| MSFT | 23.05 | 6.97 | 16.28 | 18.80 | 3,279,407,546,368.00 USD | -6.96 |
| GOOGL | 14.36 | 5.07 | 17.50 | 24.70 | 3,343,722,217,472.00 USD | -14.83 |
| SONY | 18.91 | 2.74 | 0.29 | 10.30 | 147,354,353,664.00 USD | -6.43 |

Peers fetched as_of: 2026-12-10; AAPL reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-10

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
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPZ0JJYUk0eWdRNGlaYkZaeFlWNU11YkVPYVpLQVF4YmtUYW1WdUFNV3gzdGRoTF9Yb1lBaGg2b3ZVVHFOM2JVN3dwUUU2M1dUcG8zdkItZDBQNzZPTXpsbmVmUnR3Z0FnT2pjZFNBMWlGMHlqNWlzQk9PbnZtSGV4b3JoNm1pVGtMNDR0cTlBang4OGlQOVY4?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOTE1jWmpjSFY3bTN4UktmZEFYejI0Y2JDVGx5NXVhUVJMUVpEa01hQWdIaTd1UVh3elBvaGNKYy1NazAybzFEWWEwZE5KVDlSNk5kSVJMLTdIOWlVUGNhNnZoYkpscVZ6dDNRdGZwZ2VOWEIyV2xNSUpRQ0R4d3VJcU1BVTc4RDdNS3JjM1pJb2tWSEFKTk9sS0ZNUQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxQbktYTUV3QnA0Ny1RUkN3N3N3RUJIUzJ0ZllKaEpfdHYzcnFqMTdqLW12VEFtbmRnRV9lTHVDSEdNYTV5WWpINDJjRDVrRHI2V3JyY2pzaGlxQ3NNTTQzWDlqbDNyaXNONlNsS0FtOGttbTRCLTNSWlRORnBObEJRTlhYdXZUQVRBM3lEeGhjWk51V1RRRk9pb1BpMGdsYTRxYU9OdUV5U3RlbzA5T0V6WnJMNnRiclhMWFRHWkUxbk16VGtJ?oc=5
- https://news.google.com/rss/articles/CBMiV0FVX3lxTE92M2pHQ1AxT1M2eVh2UE1WNnRnVE85enB2eDgzOUhwVGs2US1BelV5WExqNWczbFoxbXdBelNWM2tDRF85TWVNR3VpRjlTQ21mTHNZUmpSTQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNT2NwNEdqZnFrZDJ6bGZGQS10TjlaRXlVdmVtMjZlZUtaY283aEdoNzNkM0kzQ1U5S3loYXMzeEpfaTBybW1KSkhIQWpNeEFGUl81cEhDTDVzNU9LX2xVQmVaY1hTZHNKSnZoSFdDQzBVdHNRUWNiQnk1bEV0Z3JscFVtT1FtYVQzMHUyMTk4M0tkTUNKNWwwbFVCUm1LRThM?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxOeEM0OTFvQ3c1RnhaNG1wU1B4QnJsVlNqMjhwU3dTejg1TVZOVi1EamdoQ0JPVjBoa0ZuVlR2bTdFV0k3eDY1dzZPQ00wZ2l2YWJwZUhkY2J3emtwRnZLMUZxUERPdU4xZ1M1US1zMnhDODlpTWpHZ1hxN0lhbnNsb2NYcnE5NlRHdGhZSmgzMUd5RlptLVcycmpETlJrdzd6ckNQTndkZ0RTVmw5V0s2Uzljdy15U1RJaGNfMTZTdGtGZkdsU3J1QTRrN21xVGxaUDBOa2JyOXRMUFNVYUVBSVZINnA?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPdlBtc3kzZjhscnN5NHRiVC0yaTR3OFNUSm9BY3FRbHFnVEo5Q3h2ZHF4ejlkVkxtMk8weFVSVW9UZGFNUjNFYXJOblpIUENnZ3NMNEFqODE5R25ZOWpwTUltXzFFZzkzeVZ6bVF5ajVPdEFtR19VbXh3M2p2a0ZXbm9PdVRJOVI3R1J0SlNPMjBMNjJFNndYZkFCSlB5RUE?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQWThrTmRmeXVjczJ0RlplemJVMUpzZUxMR0FLcnFjT28zbWNNRmd4SjFoWGtvYmZaUHdzamp6bmhsOUJQV2t2R2kzQlpycmt2SThuZmt6VnU1a2FKMlE5S0t1MHBhcDBQWG9nNmY4cTVhd0NNTFBCTEhjRThuZzM3N2RvbVBCOHVMdXlUcWVBd3gzMms1?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOZTBORUFGZFR5Z00wcjRWWW1XYW5ZRlJWOFRvR3RsS1BOLURXdXdRYVpkY3RIMXRpZWFfVEhBNlRxdy1MbUVpNzdnVnhCTXpWOWx3QU5oRDFrQl91dnNId3kybEdBSVpoQlc2SzdnX1d5ek9qRzJreEJCM0xwcjlES3dFbWZEWmRjeXUtWXlMMnZUQmpuSFNFWWlB?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNMm14dkRXS1ByZUxEdjFOUmlXa09HaDBiTnJ2VDhFUmg0N2x4cVBPNFYxd1lwTUVlQkdqSEt5SVlfcWpjc2pubEJJQk9tem9VZjNmWjJaVTVnUHV2NEc4dnVqRHZXbnF2T1NKUjk1SlZGeDhvc1VwemhVeFZ2NHd4a3BCZkV1R0lyaVJ5Q0x4NTU4VkU?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOcEwzSXZtOXlRS3ZZUjJUcC1rNUI0OWI4TG5LMktIcU1GaXJ0UkJMX3ZQeEM1dnRFSHc1cnBhT3p0ZXNqX2wxTjFGYW5MeGIzYllUOERfWmYxUnFwVS1Za3JzNU8wU3cyQmNKdE5FSkhyTnFZTklwWkE4eV9xbXZBb2lEd3FXeWVoZUh1ODlXc3BBeDBsVDN4RFVNZ0pYdw?oc=5
- https://news.google.com/rss/articles/CBMihAJBVV95cUxOaFNLaC1FOV9xZXN0VTFSMUJUa3pfVkNicGtRV3dmWmo2a2gtOTdXZl9DQ1FBLUllR3RxYWkzNU44MHdlMVgxTEtJZkRnM2lKOUt1U0NMSXNtN0J3QTUxRmJZUFd1OVFHNFFKSkNBWlRwdTFQUzdqb0V3c2w2OFFMbC1SQTR4eWFKb04zMUNKNmFKQm9yb2pWVUN5SVdNX1doWEdRZlZfaXA1M3dPdmZXbHVQQkl1Ny1VcklfM3lGcEZBdy1jRS1jX2t1TzB0UkljXy14OXhOU3dUZUxhSEV6WGRodml2SllXZW9QSU1WVU50Y2theFJXN0RGZFFoSlhGaG9iWA?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQR0Y1bFczX0VWdUlneTFIRHNOTHdtU1Fac2MzZllHQXk2VUFxWTdremhsbFVOYkJMZldmV2I2TWhyT1JhU0ZXNndlUjVpQmlJWkdaWlFodlpDOFlTTEJGU0pUbjRBXzhMZFJTUlA1czRKRVVUbTByWUtoWTRtQ05RVG05c0kxZjJOd2hVSFZtd05sSmNiYndocUVDYVY?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
