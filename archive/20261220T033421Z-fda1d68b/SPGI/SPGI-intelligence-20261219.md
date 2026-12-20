# SPGI Intelligence Report

- ticker: **SPGI**
- Report as_of: **2026-12-19**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/SPGI/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SPGI/key-statistics/
- AI analysis snapshot as_of: **2026-12-19**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-20T03:44:25.077773+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 1, 'ai': 8, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261219T034735Z-e959ac0c/SPGI** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 11 named publishers; 2 exact duplicates; 18 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-13

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 461.3300 |
| Return 1D (%) | 1.6190 |
| Return 1W (%) | 0.3131 |
| Return 1M (%) | 3.5699 |
| Return YTD (%) | -5.8448 |
| Return 1Y (%) | -2.8941 |
| Annualized volatility (%) | 31.7353 |
| Beta vs SPY | 0.4423 |
| Max drawdown (%) | -28.4781 |
| Sharpe (rf=0) | 0.0673 |
| Downside deviation (rf=0, %) | 23.8331 |
| Sortino (rf=0) | 0.0896 |
| Historical VaR 95% (1D, %) | 2.9939 |
| Historical ES 95% (1D, %) | 4.7303 |
| Correlation vs SPY | 0.2209 |
| Tracking error vs SPY (%) | 32.1886 |
| P/E (trailing) | 27.56 |
| P/B | 6.79 |
| EV/EBITDA | 17.89 |
| Revenue growth (%) | 6.80 |
| Forward P/E (estimate) | 22.87 |
| Gross margin (%) | 70.99 |
| Operating margin (%) | 44.09 |
| Return on equity (%) | 17.88 |
| Free cash flow yield (%) | 4.52 |
| MA50 | 453.5244 |
| Close vs MA50 (%) | 1.7211 |
| MA200 | 419.1601 |
| Close vs MA200 (%) | 10.0606 |
| RSI (14, Wilder) | 52.4869 |
| MACD (12,26) | 0.0295 |
| MACD signal (9) | 1.9821 |
| MACD histogram | -1.9526 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SPGI': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 461.3300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.6190 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.3131 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.5699 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -5.8448 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -2.8941 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.7353 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 23.8331 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0896 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9939 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.7303 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2209 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 32.1886 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4423 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.4781 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0673 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.8666 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 70.9940 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.0930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 17.8760 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.5154 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 27.5585 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.4869 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.9526 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.7211 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 10.0606 -> Clearly above the moving-average trend level.

## TAILWINDS

### No AI Disruption: This Moat Stock Is Up 23% During the Nasdaq Correction
- Summary: SPGI shares rose 23% amid Nasdaq downturn, indicating resilience and investor confidence.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNUGhCTnNxNDc0TE5Qa0U2SGtzcHFvQUV6MnFyeFlKSjByRWU5MjNpbWFQUExZWUtucURlYi1wTVdoakhabmNrNnR6Q2paS0VMd1BsdHZqMEdIcnJBN0hHRU5faGhjVDU1cERxam9Fdm1LN3Q4NXZ4QnRBLTFYTWlTcHNjeFNQcUlkQ0RwWkZQVVNidF9MdVJ1S0dVc0FkQ2pHZnFwMWtCWllWckk5Vmw2dlVjOA?oc=5>

### S&P Global (SPGI) Takes Majority Stake In African Ratings Firm
- Summary: S&P Global acquires majority stake in African ratings firm, expanding its global footprint.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTFB6eUc1RENMU0Q1c3Q3c0dDMnpJWVoxUkR0RG5NMElTaHg3WEtiUTFkamVZbGtwN0NCZ054cXlkOTdOeW9sZW5JZmU3ZEczLXRWNWJPNEM3NFE?oc=5>

### How Private Markets Data Expansion Will Impact S&P Global (SPGI) Investors
- Summary: S&P Global plans to expand private markets data offerings, potentially boosting investor value.
- Date: 2026-12-19 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxNNl9yeTdoa3pLWnpWdUJPZVFObnZpcmpTNnQwaGxCRmhHREs1SGRoUVZQc0ZIQWh2cENFQjNqN0RLVHgxZWlOQmdGTURMZS1qZ0l1cUVHanpLWUpVd25RcE54QTZZQVY1WFpZR1BJV3pzcGhaM2ZhMTQ3aFBRQTlwWnl2NW1GWFVVQ1VKUWhXSnBsMVJjSXVpWG5mYXhXc01Cd0JHS1lvRVJKbVUtOUtjOHdabmRjaUNCVy1panFHaTNBbFVmSk5YaDZlUElhRXZDLVZyVWN5Y9IB3AFBVV95cUxPTGNxX0oxV1gyUTNkOGRtOFRPT2czV1BTN0s3TUdJVk1XZ1IzZGNHZHNDSEVOdUVMblJxYThHTEQtVm8tc2FIaTRIVndrSkVkdjRzeFlfYjB2Ym9ySUFqUzRkUDFUMDg3QlNXQUptaXhtcW83ZXliU2tJcDNnNFRnNjBUSmFjMXNfbF9OUXY2d09KbzkxbHFtWTdwOGNTeS1oam1TUGhtQUNiRlNRaWxVdGdTbGhhU3RpWHZhRFgtZERaY1BJUHZXZGhGME5QbTJLb01tV2FSS1VkUkw3?oc=5>

### Private Markets Data Push Could Be A Turning Point For S&P Global Stock
- Summary: S&P Global's private markets data push may become a key growth driver for its stock.
- Date: 2026-12-17 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQYVU4UzRvSTBkWUdCOTkyRFRDWDhnUUZIbGk5dS1WSTVPaTRvZTRJRmVxVWtiTHdCcFE0dzVnX3Z1bk9KNzBMa0E5N0Q2dUNiS3lPMzUwWXhZLUVTWVlYTnRPMUZPSmVWUFhMUHItYUxJeHpoZ2NCWWJiUkJHU1FuN0w3eTVzMl9PdEFFNk1sc284QUtRMkVZeDd3Rmo?oc=5>

### S&P Global Inc. stock outperforms competitors on strong trading day
- Summary: S&P Global stock outperformed peers during a robust trading day.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxNWktRTWJoMjlYcGJGc185eHN2cTRIVGFoUTJzSVRHTUUtOHBNbUk2bEtLZk04SktXdVpzQzlEbUM0bU54VXpJUlluMG1YZE9pak1Vam5oeFZJNFUxUFVvOUVjSlR1Rl9BTE94Z19iRlhoajRIUnpNN2pGT1JNcmQ1aXJMQ1lJS0R3ZVZxMEpocl9ycTBoNzh2UG5tWnRJd0xwNUdRcEg4QnpFVnF1WkF3RHR3RlVoWkdqWThOb2JqSHdablg4SmlMWFk2YmlGY0FVTVNCUWpIenlBc3F4?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### S&P Global stock price target held at $513 by BMO on weaker debt issuance
- Summary: S&P Global stock price target held at $513 by BMO on weaker debt issuance
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxPR3NaUGh3VWlvVWRRXzJMcWQyZllSb0d4RVV0RjBfVjJPZWZjNjI0NmdScjJfMEpDX2dNREJPVFNZcUJwNENXdmhZNTBScGtfTkhlQmhEWGNLcVJmazBCZjdpQkxOd285V0dvNS1NNk9LamlxMHg0WWpkT25HOTcxVmx6MUhCXzdrbm9nUWFFRW0ydFpBSGt4bGhHUnZPYzFhWEFGZ2d0ZzM2MVd4M1lMZUpWQU1ydlBfVGNyaUtqOGNhZDBIUTFRZ2lTWQ?oc=5>

### Mastercard vs. S&P Global: Which Financial Stock Is a Better Buy for 2027?
- Summary: Analyst comparison of Mastercard and S&P Global for 2027 investment potential.
- Date: 2026-12-15 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNUTlzUWEwdE12VEo0OGRUREY0TVl1bUxsVUF6Ty1Gc3FzRURsdUtHR1RyV0VYYWtwejVRUVpEZDJaUjhCVEZnVDlhMEFYbWtwRG5DMV9KY3NDdlpTNGU1QXFGbXVzODBlXzZBM0xqcmtYYUtPS2xJN1M5SXZ3SHBDYmFGQjRiY1ljSkVOaGJUazdRa3J1S0VRTzRYY2VWX2Vka21ZRnhJSDNpSU5naWRudHdENWR5bjQ5UzRqdklXaUlhRFpkemZz?oc=5>

### S&P Global Buys Majority Stake in Agusto & Co.
- Summary: SPGI acquired a majority stake in Agusto & Co., expanding its portfolio and market reach.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPSDBZWTF1bVk4T3F4N0NKd1hhLVJjQ0prWFlxRHdZNVdZMkFRcjlITkkySEtqNFFGOHZKcVBpV0ZZSDVXUDZYLTk0UUd6a2VSSHJ4dGc2ZmJPWE83M3oyOVJvcDBEcXp3YXJOU3FCRVJXVDM2cEhLT3VUWmRBcUM2WjE5REpzOTRsbVhGVVczR0t1ZHljcFZFbXI4em9PSmJUcGFPWmFCZTB5a25FenFEY2lWM0NzUE5ydjI0?oc=5>

### S&P Global completes majority stake investment in Agusto & Company...
- Summary: S&P Global completes majority stake investment in Agusto & Company.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPTGJidC1kYzZkQjVDU1dQRFFlT2dCTHFYaG1yckhhWVZHOWd1ZlYxNmRabXR4NU9wOExNRTlvdlBxSXVXZUZQZlhRT21XdENxQ3BCZk9SWUFvdDZtX3lGRXhVUjNzU2ZHMzdNTVBQSFgxTlZFU0Z6eG9ObjlILWVJbmZqaDB6NGFTeEVGVlE3bmdldWc5VFFNMTFRRVB4ZUlzZXRwTjVGaU1CM3VDX19CR0lfRFg?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SPGI** | **27.56** | **6.79** | **17.89** | **6.80** | **133,739,560,960.00 USD** | **-2.89** |
| MCO | 28.37 | 24.87 | 21.59 | 0.80 | 81,258,291,200.00 USD | -4.47 |
| MSCI | 33.34 | -15.11 | 25.81 | 12.40 | 45,458,984,960.00 USD | 14.67 |
| FDS | 20.83 | 5.35 | 12.86 | 5.90 | 10,699,740,160.00 USD | 12.96 |

Peers fetched as_of: 2026-12-19; SPGI reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-19

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 1,567,000,000.00 USD; period 2018-01-01/2018-03-31; fiscal year/reporting period 2018/Q1
- Net income (latest available single quarter): 1,240,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/64040/000006404026000058/spgi-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiswFBVV95cUxNUGhCTnNxNDc0TE5Qa0U2SGtzcHFvQUV6MnFyeFlKSjByRWU5MjNpbWFQUExZWUtucURlYi1wTVdoakhabmNrNnR6Q2paS0VMd1BsdHZqMEdIcnJBN0hHRU5faGhjVDU1cERxam9Fdm1LN3Q4NXZ4QnRBLTFYTWlTcHNjeFNQcUlkQ0RwWkZQVVNidF9MdVJ1S0dVc0FkQ2pHZnFwMWtCWllWckk5Vmw2dlVjOA?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTFB6eUc1RENMU0Q1c3Q3c0dDMnpJWVoxUkR0RG5NMElTaHg3WEtiUTFkamVZbGtwN0NCZ054cXlkOTdOeW9sZW5JZmU3ZEczLXRWNWJPNEM3NFE?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxOV295eWRXVUNJTUlsZ1VXRHRsT3EwV1Jyb2dpMnJzbTQwMkhhZ3Q5YVRBUTFneUFPNnhwTlY5MlJhYWJ2SkQxTzJCQTJVZDY2N1VXRG5CNmRwb0VHbzhfYUl2UUJWOC1YRGk1M216ang4Tl8yVDRyQlNmcVRTZ3k5WkpQOFRPQTlJS0stS2xHS0RDaWpWRGpzbDN1UHVRYTZsQXk1M1BROVZGVllXcVFfMXVRTmNaTkxQRzh6cFFCOXVZZVQ4SElKQzhIODdLUFpSclkwM2Zn0gHbAUFVX3lxTE53YlNyekhPb25UYVZaVXRPNE5zclhKZ082ajJ6WlV6UWlOa1FpREpJeHUyWGM4Y1ZXVGk4eVU2bHpjQ0RJR2dwR2RBM29OVjJCMk0xZUFWQjQxaG1taXFaTGpvcHNZYU05MTI2QjhkdEVKX1Nldy1NMVoxUnluOTZ3Q0NVUm5iU3pOaUVYVWlNcHRqSnk5QUhCb3k3TUtJazgxT3ZwdHdWaGNRWkh2LU9JU090dE9sUU4zUUlGLVc0dEp3YWkzWWlickQwaGFmNnFFLVdKY21IYzUzQQ?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxNNl9yeTdoa3pLWnpWdUJPZVFObnZpcmpTNnQwaGxCRmhHREs1SGRoUVZQc0ZIQWh2cENFQjNqN0RLVHgxZWlOQmdGTURMZS1qZ0l1cUVHanpLWUpVd25RcE54QTZZQVY1WFpZR1BJV3pzcGhaM2ZhMTQ3aFBRQTlwWnl2NW1GWFVVQ1VKUWhXSnBsMVJjSXVpWG5mYXhXc01Cd0JHS1lvRVJKbVUtOUtjOHdabmRjaUNCVy1panFHaTNBbFVmSk5YaDZlUElhRXZDLVZyVWN5Y9IB3AFBVV95cUxPTGNxX0oxV1gyUTNkOGRtOFRPT2czV1BTN0s3TUdJVk1XZ1IzZGNHZHNDSEVOdUVMblJxYThHTEQtVm8tc2FIaTRIVndrSkVkdjRzeFlfYjB2Ym9ySUFqUzRkUDFUMDg3QlNXQUptaXhtcW83ZXliU2tJcDNnNFRnNjBUSmFjMXNfbF9OUXY2d09KbzkxbHFtWTdwOGNTeS1oam1TUGhtQUNiRlNRaWxVdGdTbGhhU3RpWHZhRFgtZERaY1BJUHZXZGhGME5QbTJLb01tV2FSS1VkUkw3?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQYVU4UzRvSTBkWUdCOTkyRFRDWDhnUUZIbGk5dS1WSTVPaTRvZTRJRmVxVWtiTHdCcFE0dzVnX3Z1bk9KNzBMa0E5N0Q2dUNiS3lPMzUwWXhZLUVTWVlYTnRPMUZPSmVWUFhMUHItYUxJeHpoZ2NCWWJiUkJHU1FuN0w3eTVzMl9PdEFFNk1sc284QUtRMkVZeDd3Rmo?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxNWktRTWJoMjlYcGJGc185eHN2cTRIVGFoUTJzSVRHTUUtOHBNbUk2bEtLZk04SktXdVpzQzlEbUM0bU54VXpJUlluMG1YZE9pak1Vam5oeFZJNFUxUFVvOUVjSlR1Rl9BTE94Z19iRlhoajRIUnpNN2pGT1JNcmQ1aXJMQ1lJS0R3ZVZxMEpocl9ycTBoNzh2UG5tWnRJd0xwNUdRcEg4QnpFVnF1WkF3RHR3RlVoWkdqWThOb2JqSHdablg4SmlMWFk2YmlGY0FVTVNCUWpIenlBc3F4?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxPR3NaUGh3VWlvVWRRXzJMcWQyZllSb0d4RVV0RjBfVjJPZWZjNjI0NmdScjJfMEpDX2dNREJPVFNZcUJwNENXdmhZNTBScGtfTkhlQmhEWGNLcVJmazBCZjdpQkxOd285V0dvNS1NNk9LamlxMHg0WWpkT25HOTcxVmx6MUhCXzdrbm9nUWFFRW0ydFpBSGt4bGhHUnZPYzFhWEFGZ2d0ZzM2MVd4M1lMZUpWQU1ydlBfVGNyaUtqOGNhZDBIUTFRZ2lTWQ?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNUTlzUWEwdE12VEo0OGRUREY0TVl1bUxsVUF6Ty1Gc3FzRURsdUtHR1RyV0VYYWtwejVRUVpEZDJaUjhCVEZnVDlhMEFYbWtwRG5DMV9KY3NDdlpTNGU1QXFGbXVzODBlXzZBM0xqcmtYYUtPS2xJN1M5SXZ3SHBDYmFGQjRiY1ljSkVOaGJUazdRa3J1S0VRTzRYY2VWX2Vka21ZRnhJSDNpSU5naWRudHdENWR5bjQ5UzRqdklXaUlhRFpkemZz?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPSDBZWTF1bVk4T3F4N0NKd1hhLVJjQ0prWFlxRHdZNVdZMkFRcjlITkkySEtqNFFGOHZKcVBpV0ZZSDVXUDZYLTk0UUd6a2VSSHJ4dGc2ZmJPWE83M3oyOVJvcDBEcXp3YXJOU3FCRVJXVDM2cEhLT3VUWmRBcUM2WjE5REpzOTRsbVhGVVczR0t1ZHljcFZFbXI4em9PSmJUcGFPWmFCZTB5a25FenFEY2lWM0NzUE5ydjI0?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPTGJidC1kYzZkQjVDU1dQRFFlT2dCTHFYaG1yckhhWVZHOWd1ZlYxNmRabXR4NU9wOExNRTlvdlBxSXVXZUZQZlhRT21XdENxQ3BCZk9SWUFvdDZtX3lGRXhVUjNzU2ZHMzdNTVBQSFgxTlZFU0Z6eG9ObjlILWVJbmZqaDB6NGFTeEVGVlE3bmdldWc5VFFNMTFRRVB4ZUlzZXRwTjVGaU1CM3VDX19CR0lfRFg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
