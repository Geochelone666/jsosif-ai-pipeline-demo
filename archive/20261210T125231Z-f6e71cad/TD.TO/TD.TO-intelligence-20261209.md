# TD.TO Intelligence Report

- ticker: **TD.TO**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/TD.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TD.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T13:12:16.322507+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 8, 'rule': 0, 'ai': 6, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/TD.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 8 unique headlines; 8 named publishers; 0 exact duplicates; 8 HTTPS source links; largest publisher share 12.5%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 160.9000 |
| Return 1D (%) | -0.3777 |
| Return 1W (%) | -3.6296 |
| Return 1M (%) | -8.3348 |
| Return YTD (%) | 28.1335 |
| Return 1Y (%) | 34.2460 |
| Annualized volatility (%) | 18.5947 |
| Beta vs SPY | 0.6915 |
| Max drawdown (%) | -11.0434 |
| Sharpe (rf=0) | 1.6841 |
| Downside deviation (rf=0, %) | 13.3020 |
| Sortino (rf=0) | 2.3542 |
| Historical VaR 95% (1D, %) | 2.0076 |
| Historical ES 95% (1D, %) | 2.9076 |
| Correlation vs SPY | 0.5615 |
| Tracking error vs SPY (%) | 16.1956 |
| P/E (trailing) | 16.19 |
| P/B | 2.14 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 8.10 |
| Forward P/E (estimate) | 12.98 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 36.18 |
| Return on equity (%) | 13.53 |
| Free cash flow yield (%) | N/A |
| MA50 | 169.2681 |
| Close vs MA50 (%) | -4.9437 |
| MA200 | 157.4541 |
| Close vs MA200 (%) | 2.1885 |
| RSI (14, Wilder) | 38.3263 |
| MACD (12,26) | -2.8763 |
| MACD signal (9) | -2.3388 |
| MACD histogram | -0.5374 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TD.TO': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 160.9000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3777 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.6296 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -8.3348 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 28.1335 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 34.2460 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 18.5947 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.3020 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.3542 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0076 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9076 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5615 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 16.1956 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.6915 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -11.0434 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.6841 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.9808 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 36.1800 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 13.5270 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.1871 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 38.3263 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.5374 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -4.9437 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.1885 -> Slightly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### The Toronto-Dominion Bank Amends its TSX Normal Course Issuer Bid
- Summary: TD modifies its TSX issuer bid, indicating a strategic adjustment in its capital structure.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOdXRBU3g3VGVEN2YzN25TLTYzMWthd3J2SC05aGkxX2FNMnU2RUdyRVUxWnZ0T2FFWnNnMm9MR2VwRWJEbUtDTWRPTUhITHp1WWtpZEFRSjlVQVMtUmlESU8zOGY5eWE3QldGcEVfXzk5TW9EeElBTG9kYk9DS3RTSmF1SmhXeGZnYmtLQmpGUVZVRmZ6VkszVi1xdlhsZFhiSHNF?oc=5>

### Why Did Toronto Dominion Bank (TSX:TD) Raise Its Share Repurchase Limit?
- Summary: TD increases share repurchase limit, boosting buyback capacity.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxNUjJ5R2RkcENCaUVkNm1KTmM5cEROYTl3SWlaRVhwUFlQa0doSG1mR1JmR3hZV2MtTG1Cd2ZOZ2RTTFZyd09vMVNuSTNuUldwM1NvNHk4YmJUNHhvRVpCUWZCUlJDNW9rOFJMQ0VtZDE5UU1kclNHQm1WbllUWnJqUFd3QmRQRnduVVpianJWWXpaSnBEYnJkbDd4Z0FHRUxWTFR4aEp1YmxJcjRPUmlCejdFUjFMSURjRTU2N05qMXU0TDZaejFOMWZwUjNmWUJ0YVlOZl9n0gHbAUFVX3lxTE1QTGZuX1NpYmZINF9OZXdueWtUZlhYekNteGdWUld1Mk1pQ1d4bjhXSG5JaFZDWlYwQWhsejcyd0xsVWpiSENrNUFMUjlRbEpJVjNKZDZPZkpEc01iY3l6QmVhVGZEaTFqdG16bzVhX1pQd01YX0QwWDJFbElEU3pSTS1uYVpuRlRLdFJuN0w5RjZMZXVQSEFKb2prYzRReHpzUll5WWdYWG9sOEhacVEweXNoc0hwdkxnek4yM0JhdXNqeGFuQXpaVkRVOGZDMktRTzV1Y0FNcnI5VQ?oc=5>

### The C$10B buyback budget cap stays put as Toronto-Dominion Bank (TD) gets approval to raise its share limit.
- Summary: TD secures approval to increase its buyback limit, maintaining a C$10B cap, signaling confidence in share repurchase plans.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOSVdWcVpuTUZfN1RkT0J2TUd1NXExMEt4c0lWMG1Bd0oxc3hKSFowVzJ0Vll1QnE2OVotVDViLXF5NnpEZ2NuV1VmY1J5Z1VSUlY2UXkzcXBMM1NUUG93YUM4NUU1enc3aUdQbWtITDAyRl96aVFKWTRRS2dwR2JKM1pHbHQ0MVpjWWVFdkRuNy1xaEVXQWRkUHBfbW9Nc2pSMmY2RHRyN0lnSVJNX0hNbUpmNUNSUQ?oc=5>

### Toronto-dominion Bank Stock Price Forecast. Should You Buy TD.TO?
- Summary: Analyst predicts future TD stock price, offering buying advice.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiSkFVX3lxTE52NGdBeUNVN2piS3czRWRJN0dZSUFLc0Fxd3B6R3FaLS03Q0RGOFVGSGdoSTd4NFZtZjJrS1BIQ2R1VUxVZFk0ckN3?oc=5>

### Toronto-Dominion Bank (TD) Stock Forecast and Price Target 2026 $TD
- Summary: Projected TD stock price target for 2026 released.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiX0FVX3lxTE44Y3dvZ1hGQm93bzRrNHM4TkxqbldtejFxSzJzT1phTVd2ZEVKRHhaUFEwWl8tN0ViQTBiV1lSZ255TzBjcEF5T0pyVWRjbmpoSVV1Nk9nYUp2OURHYlFv?oc=5>

## RISKS

### Earnings Flash (TD.TO) The Toronto-Dominion Bank Posts Q4 Adjusted EPS CA$2.44 vs. FactSet Est of CA$2.49
- Summary: Q4 adjusted EPS below estimates.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxQSUNVNmhHOTRqNlQteTRDUlB1RUQwWDk4cGh5dkU0T2pwbThDTUZSZ1NXWWdMSTY1ZHBFX1R0Z0lhQ3kzRkZtTFpySWIzLU40RE9IendrNVpKVjJCVWFoRzJkZTU2OXdWTU5CMy1TaEVpSmZxSjkyOU1iUm1Wb0I4ZC1kX0lkSmJZZER5RWJpN1V1VFc2UmhXMExKQ0NkUTlvcW04VnBzOXlPZ21aRV9HT1RfSnk0VGtSYUJqWWh3S3RZeHB6VkZBbk9STWpMTFF1Y2trN2xRTGdWTU5pWWFDc0VjMW8?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TD.TO** | **16.19** | **2.14** | **N/A** | **8.10** | **261,173,575,680.00 CAD** | **34.25** |
| RY.TO | 16.89 | 2.77 | N/A | 7.00 | 368,489,988,096.00 CAD | 21.63 |
| BMO.TO | 17.82 | 1.84 | N/A | 4.30 | 156,162,523,136.00 CAD | 33.17 |
| BNS.TO | 14.51 | 1.65 | N/A | 6.30 | 142,986,543,104.00 CAD | 22.95 |

Peers fetched as_of: 2026-12-09; TD.TO reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-03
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

- https://news.google.com/rss/articles/CBMiowFBVV95cUxOdXRBU3g3VGVEN2YzN25TLTYzMWthd3J2SC05aGkxX2FNMnU2RUdyRVUxWnZ0T2FFWnNnMm9MR2VwRWJEbUtDTWRPTUhITHp1WWtpZEFRSjlVQVMtUmlESU8zOGY5eWE3QldGcEVfXzk5TW9EeElBTG9kYk9DS3RTSmF1SmhXeGZnYmtLQmpGUVZVRmZ6VkszVi1xdlhsZFhiSHNF?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxNUjJ5R2RkcENCaUVkNm1KTmM5cEROYTl3SWlaRVhwUFlQa0doSG1mR1JmR3hZV2MtTG1Cd2ZOZ2RTTFZyd09vMVNuSTNuUldwM1NvNHk4YmJUNHhvRVpCUWZCUlJDNW9rOFJMQ0VtZDE5UU1kclNHQm1WbllUWnJqUFd3QmRQRnduVVpianJWWXpaSnBEYnJkbDd4Z0FHRUxWTFR4aEp1YmxJcjRPUmlCejdFUjFMSURjRTU2N05qMXU0TDZaejFOMWZwUjNmWUJ0YVlOZl9n0gHbAUFVX3lxTE1QTGZuX1NpYmZINF9OZXdueWtUZlhYekNteGdWUld1Mk1pQ1d4bjhXSG5JaFZDWlYwQWhsejcyd0xsVWpiSENrNUFMUjlRbEpJVjNKZDZPZkpEc01iY3l6QmVhVGZEaTFqdG16bzVhX1pQd01YX0QwWDJFbElEU3pSTS1uYVpuRlRLdFJuN0w5RjZMZXVQSEFKb2prYzRReHpzUll5WWdYWG9sOEhacVEweXNoc0hwdkxnek4yM0JhdXNqeGFuQXpaVkRVOGZDMktRTzV1Y0FNcnI5VQ?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOSVdWcVpuTUZfN1RkT0J2TUd1NXExMEt4c0lWMG1Bd0oxc3hKSFowVzJ0Vll1QnE2OVotVDViLXF5NnpEZ2NuV1VmY1J5Z1VSUlY2UXkzcXBMM1NUUG93YUM4NUU1enc3aUdQbWtITDAyRl96aVFKWTRRS2dwR2JKM1pHbHQ0MVpjWWVFdkRuNy1xaEVXQWRkUHBfbW9Nc2pSMmY2RHRyN0lnSVJNX0hNbUpmNUNSUQ?oc=5
- https://news.google.com/rss/articles/CBMiSkFVX3lxTE52NGdBeUNVN2piS3czRWRJN0dZSUFLc0Fxd3B6R3FaLS03Q0RGOFVGSGdoSTd4NFZtZjJrS1BIQ2R1VUxVZFk0ckN3?oc=5
- https://news.google.com/rss/articles/CBMiX0FVX3lxTE44Y3dvZ1hGQm93bzRrNHM4TkxqbldtejFxSzJzT1phTVd2ZEVKRHhaUFEwWl8tN0ViQTBiV1lSZ255TzBjcEF5T0pyVWRjbmpoSVV1Nk9nYUp2OURHYlFv?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxQSUNVNmhHOTRqNlQteTRDUlB1RUQwWDk4cGh5dkU0T2pwbThDTUZSZ1NXWWdMSTY1ZHBFX1R0Z0lhQ3kzRkZtTFpySWIzLU40RE9IendrNVpKVjJCVWFoRzJkZTU2OXdWTU5CMy1TaEVpSmZxSjkyOU1iUm1Wb0I4ZC1kX0lkSmJZZER5RWJpN1V1VFc2UmhXMExKQ0NkUTlvcW04VnBzOXlPZ21aRV9HT1RfSnk0VGtSYUJqWWh3S3RZeHB6VkZBbk9STWpMTFF1Y2trN2xRTGdWTU5pWWFDc0VjMW8?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
