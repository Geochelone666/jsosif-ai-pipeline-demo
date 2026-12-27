# ENB Intelligence Report

- ticker: **ENB**
- Report as_of: **2026-12-26**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/ENB/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ENB/key-statistics/
- AI analysis snapshot as_of: **2026-12-26**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-27T04:22:30.660136+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 0, 'ai': 3, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261226T043053Z-d5633168/ENB** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 5 named publishers; 1 exact duplicates; 7 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 49.2900 |
| Return 1D (%) | 0.6124 |
| Return 1W (%) | 6.7114 |
| Return 1M (%) | 6.5960 |
| Return YTD (%) | 8.7546 |
| Return 1Y (%) | 9.6256 |
| Annualized volatility (%) | 18.7365 |
| Beta vs SPY | -0.0009 |
| Max drawdown (%) | -19.8462 |
| Sharpe (rf=0) | 0.5859 |
| Downside deviation (rf=0, %) | 12.9901 |
| Sortino (rf=0) | 0.8450 |
| Historical VaR 95% (1D, %) | 1.8065 |
| Historical ES 95% (1D, %) | 2.5284 |
| Correlation vs SPY | -0.0008 |
| Tracking error vs SPY (%) | 24.5531 |
| P/E (trailing) | 23.70 |
| P/B | 2.54 |
| EV/EBITDA | 13.32 |
| Revenue growth (%) | 44.00 |
| Forward P/E (estimate) | 22.33 |
| Gross margin (%) | 30.20 |
| Operating margin (%) | 12.82 |
| Return on equity (%) | 9.85 |
| Free cash flow yield (%) | N/A |
| MA50 | 47.4248 |
| Close vs MA50 (%) | 3.9330 |
| MA200 | 50.4201 |
| Close vs MA200 (%) | -2.2414 |
| RSI (14, Wilder) | 63.1422 |
| MACD (12,26) | 0.2853 |
| MACD signal (9) | 0.0714 |
| MACD histogram | 0.2139 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ENB': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 49.2900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.6124 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.7114 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 6.5960 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 8.7546 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 9.6256 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 18.7365 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 12.9901 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8450 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.5284 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0008 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5531 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0009 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.8462 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5859 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.3289 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 30.1950 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 12.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.8490 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.6971 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 63.1422 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.2139 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.9330 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.2414 -> Slightly below the moving-average trend level.

## TAILWINDS

### Enbridge Stock Offers a 5.8% Dividend Yield – Is It Worth Buying Today?
- Summary: Enbridge’s current dividend yield is 5.8%, indicating a potentially attractive income stream for investors.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi5wFBVV95cUxPbkswS1l3V2ZlVDQxSVRiLVlmdU82VUJ5Yll6aEpwTGNiZlotYWVoNzhMMnlSekRNNWxheUJhTWN2dUdKZUF6Z2tuZEtlS0ZhaHV5alZRaHR2dlIyWjN2Q1FyblN3bnNBMmhtYzhfeXc5NTUyT2F3V0Q3YjVRbi1HQ0NoeHh0UjFwU1VkYmxUT2VaQmg1Sm1yLTNvbEFUeU5HcUt2NG0tUHRrXzJ4eW5GakJodFJDd0dBalpMOEVxMVA3SXVxTnhrc1V4S3F5Z0FkLURqQUJ3RGI2cTVZUVNDR0lmX0tNVms?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### ATB Cormark Maintains Buy on Enbridge (ENB:CA) With C$84.00 Target
- Summary: Analyst maintains buy rating, target price C$84.00.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxPSWhmdnVxTDlLRElXTjk4VDJKb19EaGNQUkJ2dGQzd0g0dlhUbmpIa0NveDNOWkYzNEF0d3BjNzhVcUlpWGN0WlRqelA5Wi15SUVCYk5qbmJINW5iY1l1MUxKR3NuQUctYnIwR0pGaVFkLTRjSXhyMHRKTTZqQlZxdFgwZVpoVGhkdzk2RFNJb1Z1YVNNYUViRWFYWTduNFZVVGRkcUswTXZISjRRMVVtdTF0bUVVbDFxSWZteW5Pbmtwb1VxYXVPMmp6bXJhYUFFVzRLTDhpYVU1SjNmS202bFdR?oc=5>

## RISKS

### Too Late to Buy Enbridge (ENB) After 0.6% Rally?
- Summary: Questioning timing of purchase after recent rally.
- Date: 2026-12-25 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOOVNjdkhSU1NVUTE2eVVKc3M4RnVUSkNwWTBHTVZJd0JmLVlJemw0VURyY3dycUVpZEIxM0VkWTd6R0pYN3VFRWFvcThUREdFd05XdE1nWHMyTUpMWERKclJaVnZTNzlMc1RteEVCYnhtU2E0X3h3VGdzWVpuODZDQm44NV9PQUFwNkE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ENB** | **23.70** | **2.54** | **13.32** | **44.00** | **109,965,991,936.00 USD** | **9.63** |
| TRP.TO | 26.60 | 4.02 | 17.41 | 8.80 | 102,791,135,232.00 CAD | 34.69 |
| KMI | 21.02 | 2.40 | 14.27 | 9.30 | 75,875,983,360.00 USD | 29.99 |
| EPD | 12.47 | 2.71 | 11.01 | 49.30 | 82,317,606,912.00 USD | 26.31 |

Peers fetched as_of: 2026-12-26; ENB reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-06
- Next expected earnings: 2027-02-12 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-26

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-06
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/895728/000119312526450714/enb-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi5wFBVV95cUxPbkswS1l3V2ZlVDQxSVRiLVlmdU82VUJ5Yll6aEpwTGNiZlotYWVoNzhMMnlSekRNNWxheUJhTWN2dUdKZUF6Z2tuZEtlS0ZhaHV5alZRaHR2dlIyWjN2Q1FyblN3bnNBMmhtYzhfeXc5NTUyT2F3V0Q3YjVRbi1HQ0NoeHh0UjFwU1VkYmxUT2VaQmg1Sm1yLTNvbEFUeU5HcUt2NG0tUHRrXzJ4eW5GakJodFJDd0dBalpMOEVxMVA3SXVxTnhrc1V4S3F5Z0FkLURqQUJ3RGI2cTVZUVNDR0lmX0tNVms?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxPSWhmdnVxTDlLRElXTjk4VDJKb19EaGNQUkJ2dGQzd0g0dlhUbmpIa0NveDNOWkYzNEF0d3BjNzhVcUlpWGN0WlRqelA5Wi15SUVCYk5qbmJINW5iY1l1MUxKR3NuQUctYnIwR0pGaVFkLTRjSXhyMHRKTTZqQlZxdFgwZVpoVGhkdzk2RFNJb1Z1YVNNYUViRWFYWTduNFZVVGRkcUswTXZISjRRMVVtdTF0bUVVbDFxSWZteW5Pbmtwb1VxYXVPMmp6bXJhYUFFVzRLTDhpYVU1SjNmS202bFdR?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOOVNjdkhSU1NVUTE2eVVKc3M4RnVUSkNwWTBHTVZJd0JmLVlJemw0VURyY3dycUVpZEIxM0VkWTd6R0pYN3VFRWFvcThUREdFd05XdE1nWHMyTUpMWERKclJaVnZTNzlMc1RteEVCYnhtU2E0X3h3VGdzWVpuODZDQm44NV9PQUFwNkE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
