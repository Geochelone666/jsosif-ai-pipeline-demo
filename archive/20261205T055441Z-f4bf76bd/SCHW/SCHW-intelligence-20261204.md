# SCHW Intelligence Report

- ticker: **SCHW**
- Report as_of: **2026-12-04**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/SCHW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SCHW/key-statistics/
- AI analysis snapshot as_of: **2026-12-04**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-05T06:05:02.024494+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 1, 'ai': 4, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261204T125203Z-1528874f/SCHW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 7 named publishers; 0 exact duplicates; 7 HTTPS source links; largest publisher share 14.29%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 89.8900 |
| Return 1D (%) | -0.7069 |
| Return 1W (%) | -4.4333 |
| Return 1M (%) | -3.3900 |
| Return YTD (%) | -8.8190 |
| Return 1Y (%) | -4.1366 |
| Annualized volatility (%) | 25.8510 |
| Beta vs SPY | 0.4152 |
| Max drawdown (%) | -22.5253 |
| Sharpe (rf=0) | -0.0340 |
| Downside deviation (rf=0, %) | 19.5822 |
| Sortino (rf=0) | -0.0449 |
| Historical VaR 95% (1D, %) | 2.5277 |
| Historical ES 95% (1D, %) | 3.9438 |
| Correlation vs SPY | 0.2424 |
| Tracking error vs SPY (%) | 26.5878 |
| P/E (trailing) | 15.47 |
| P/B | 3.43 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 16.90 |
| Forward P/E (estimate) | 11.53 |
| Gross margin (%) | 97.51 |
| Operating margin (%) | 51.11 |
| Return on equity (%) | 21.11 |
| Free cash flow yield (%) | N/A |
| MA50 | 92.9853 |
| Close vs MA50 (%) | -3.3288 |
| MA200 | 95.9235 |
| Close vs MA200 (%) | -6.2899 |
| RSI (14, Wilder) | 40.0849 |
| MACD (12,26) | -0.3595 |
| MACD signal (9) | -0.2814 |
| MACD histogram | -0.0781 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SCHW': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 89.8900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.7069 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.4333 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.3900 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -8.8190 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -4.1366 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.8510 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.5822 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0449 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5277 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9438 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2424 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.5878 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4152 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -22.5253 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0340 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.5295 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.5060 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 51.1070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 21.1130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.4716 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 40.0849 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0781 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.3288 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.2899 -> Clearly below the moving-average trend level.

## TAILWINDS

### Is Charles Schwab Corporation Stock Underperforming the Nasdaq?
- Summary: Schwab’s stock performance compared to Nasdaq, indicating potential underperformance.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOallFVVRqcE8tS1dpYk4wOVNiWGNPUzNPYTNxOGtzQnppckZPZ0JhUUY3d0FQQ1FIZFg4dTZSMW9ZdHZ2MjJ0SE9JX1VkeGJMRjczZ19XVG5sckk4QTk1Mk1QbEgwcHJlUXZIM1BIMndabkwwTVpjclRqRXBRNTNQRFNZMXE0WmZVTTlUVm1DNzM0QmFnV1dOUzcwbk9LTXROOFdSU2p3Vlkzdw?oc=5>

### Charles Schwab (SCHW) Could Be 23% Undervalued After Its New Shelf Registration
- Summary: New shelf registration may signal future growth, suggesting Schwab is undervalued.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxQZnFGbUZ4cXF5SEpwbUpDcUR3X2xwY3dNaWI2dnYzY3pUdXJ0cm1rNExpNk1sVEF6bVJlTHZrNWg1cUlNbFNqNkpCOTE5MUVUaEVnUGJzaHp4WlJOVjk3a0dIWG5CemdQall6WlZEQlJkY2NvUkJQYUdtU2ZVWlY5RkItUnpBNndNUmNLYVctYVM3dlRnTEtmVk11NGdnMUZtVS10WmNwQ2liSC1DNmtJSVUycFBYZGg4MDZrZDBIejVEaHpsd3hKekVRLVFNa0JYLVZjcm9vbFVmbVZJT0HSAeMBQVVfeXFMTXItNGpleFVDSy1FcFd2OGhCbm51eFF1ZUx2X1lOWDJVT3NiZ1c3VVduUnd6bWM5LWRyOEpodVh0dHJqSm9mZm9zTTYtQjBMUlhXRlpGTThlOHVvQndJNkttZmV0bnhhaWdnUlRpcTJpaXlYblk1YnFpMzFZWVVoU0o0Q09DazlhWEdXRDVGTGdWT01DcnR4b01tSlBhaDlGeWVLbUpHSVV6SXlSU25odmZrVmhyM2RPSmk0QWNzU2FZMWFkMjZpRm95cEsweXlDYVNMeVV4Y2ljQmNNVGROM0kzVDg?oc=5>

## HEADWINDS

### Charles Schwab (NYSE:SCHW) Stock Price Crosses Below 50-Day Moving Average - Should You Sell?
- Summary: Technical indicator suggests potential downside.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxOaUlVUkpRVDhGcF9TSGZJYTlaVlhrTzNuWFRnTEk0b01xRTJObUJNX2czc1RGX1JlRXdHUEtJb21mNUhPTTdyaHE4Zy1aQlBDOXJFSl9aQ24tYV9mZjc5eEw3RmlnNWhMd201R2JvZ2lWakxoQUVCcUlfTDB0ZGxtNjJZZTBlUHRNbnc2VFFYTzcxRFY2dmdIVTNVWVlDUEotUGJ6dFBVZDMzaWZZcGRleHRSOUlmd0lxUjZ1ZkNEb1BnbHRfNDJrT1lMV3VKMUNCaTNabUJNR3RSWTBoMGg3b0pn?oc=5>

## CATALYSTS

### Charles Schwab (NYSE:SCHW) Posts Record Earnings as Client Assets Top Thirteen
- Summary: Charles Schwab (NYSE:SCHW) Posts Record Earnings as Client Assets Top Thirteen
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNQ0MtN2ZyUThXUWh3T0NVYUdRNkx3U1RPYWJoNUcyS2dQNzRMSkNJNk5sT0p2TkcxbXhJNzZJdGJ0T3JacExoZzdvZ291cnpvSmpBcGczTjM0ZlhkMVhsY2JGR1lXS2dfUVJGelJlZEJnSXJOeHBXbnN2TnlILTdzd2t5WHU3bE4tdm4xeWdpWjFHbm5YTlQ3ZHpLMmtaNm5Cd0RIekV5M0RvbDg0MVVXRk43UTl4N1RGRzZCTQ?oc=5>

### Charles Schwab (SCHW) Gets a Buy from Truist Financial
- Summary: Schwab acquires assets from Truist, potentially expanding its portfolio.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxOTEItNUVrUFpMM2tiZ2RXeWp3ZzgtV0xMdFRWVkVINncxc254WVljZlh1d1VEYU9IWWowQjBIRWZtNm1YNU9ENFpEdnNmZVlzMFd3YjFZT2JhTC16aERiSTk0cml4Umc2SVE2UUZpVFNtc1hYSi1FRnl4TnMzV2Y5c3otbTE0UjY2MUx6cHpJNFFfYUd0eXlHZEhjbzBPZDdIRS13Slp0MVk4SXQ1Ykc5WmtwRkVnNFlHRDVwX05PUlIxblNyOTF1d0lTNFhNQQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SCHW** | **15.47** | **3.43** | **N/A** | **16.90** | **155,150,827,520.00 USD** | **-4.14** |
| IBKR | 27.39 | 5.47 | N/A | 13.50 | 127,856,238,592.00 USD | 14.34 |
| HOOD | 33.69 | 6.22 | N/A | 11.80 | 62,187,925,504.00 USD | -49.62 |
| LPLA | 15.78 | 3.67 | N/A | 17.80 | 21,188,773,888.00 USD | -26.01 |

Peers fetched as_of: 2026-12-04; SCHW reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-04

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-06
- Revenue (latest available single quarter): 7,171,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 2,906,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/316709/000031670926000038/schw-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOallFVVRqcE8tS1dpYk4wOVNiWGNPUzNPYTNxOGtzQnppckZPZ0JhUUY3d0FQQ1FIZFg4dTZSMW9ZdHZ2MjJ0SE9JX1VkeGJMRjczZ19XVG5sckk4QTk1Mk1QbEgwcHJlUXZIM1BIMndabkwwTVpjclRqRXBRNTNQRFNZMXE0WmZVTTlUVm1DNzM0QmFnV1dOUzcwbk9LTXROOFdSU2p3Vlkzdw?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQZnFGbUZ4cXF5SEpwbUpDcUR3X2xwY3dNaWI2dnYzY3pUdXJ0cm1rNExpNk1sVEF6bVJlTHZrNWg1cUlNbFNqNkpCOTE5MUVUaEVnUGJzaHp4WlJOVjk3a0dIWG5CemdQall6WlZEQlJkY2NvUkJQYUdtU2ZVWlY5RkItUnpBNndNUmNLYVctYVM3dlRnTEtmVk11NGdnMUZtVS10WmNwQ2liSC1DNmtJSVUycFBYZGg4MDZrZDBIejVEaHpsd3hKekVRLVFNa0JYLVZjcm9vbFVmbVZJT0HSAeMBQVVfeXFMTXItNGpleFVDSy1FcFd2OGhCbm51eFF1ZUx2X1lOWDJVT3NiZ1c3VVduUnd6bWM5LWRyOEpodVh0dHJqSm9mZm9zTTYtQjBMUlhXRlpGTThlOHVvQndJNkttZmV0bnhhaWdnUlRpcTJpaXlYblk1YnFpMzFZWVVoU0o0Q09DazlhWEdXRDVGTGdWT01DcnR4b01tSlBhaDlGeWVLbUpHSVV6SXlSU25odmZrVmhyM2RPSmk0QWNzU2FZMWFkMjZpRm95cEsweXlDYVNMeVV4Y2ljQmNNVGROM0kzVDg?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxOaUlVUkpRVDhGcF9TSGZJYTlaVlhrTzNuWFRnTEk0b01xRTJObUJNX2czc1RGX1JlRXdHUEtJb21mNUhPTTdyaHE4Zy1aQlBDOXJFSl9aQ24tYV9mZjc5eEw3RmlnNWhMd201R2JvZ2lWakxoQUVCcUlfTDB0ZGxtNjJZZTBlUHRNbnc2VFFYTzcxRFY2dmdIVTNVWVlDUEotUGJ6dFBVZDMzaWZZcGRleHRSOUlmd0lxUjZ1ZkNEb1BnbHRfNDJrT1lMV3VKMUNCaTNabUJNR3RSWTBoMGg3b0pn?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNQ0MtN2ZyUThXUWh3T0NVYUdRNkx3U1RPYWJoNUcyS2dQNzRMSkNJNk5sT0p2TkcxbXhJNzZJdGJ0T3JacExoZzdvZ291cnpvSmpBcGczTjM0ZlhkMVhsY2JGR1lXS2dfUVJGelJlZEJnSXJOeHBXbnN2TnlILTdzd2t5WHU3bE4tdm4xeWdpWjFHbm5YTlQ3ZHpLMmtaNm5Cd0RIekV5M0RvbDg0MVVXRk43UTl4N1RGRzZCTQ?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxOTEItNUVrUFpMM2tiZ2RXeWp3ZzgtV0xMdFRWVkVINncxc254WVljZlh1d1VEYU9IWWowQjBIRWZtNm1YNU9ENFpEdnNmZVlzMFd3YjFZT2JhTC16aERiSTk0cml4Umc2SVE2UUZpVFNtc1hYSi1FRnl4TnMzV2Y5c3otbTE0UjY2MUx6cHpJNFFfYUd0eXlHZEhjbzBPZDdIRS13Slp0MVk4SXQ1Ykc5WmtwRkVnNFlHRDVwX05PUlIxblNyOTF1d0lTNFhNQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
