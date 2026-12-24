# SCHW Intelligence Report

- ticker: **SCHW**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/SCHW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SCHW/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T05:14:01.798731+00:00**
- AI status: **N/A: AI unavailable: Groq HTTP 429; check account limits and retry guidance**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 16, 'rule': 2, 'ai': 5, 'unknown': 7, 'irrelevant': 2})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/SCHW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 16 unique headlines; 11 named publishers; 0 exact duplicates; 16 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 95.3300 |
| Return 1D (%) | 0.6121 |
| Return 1W (%) | 6.4902 |
| Return 1M (%) | 3.2045 |
| Return YTD (%) | -3.3008 |
| Return 1Y (%) | -4.5146 |
| Annualized volatility (%) | 26.1613 |
| Beta vs SPY | 0.4241 |
| Max drawdown (%) | -22.5253 |
| Sharpe (rf=0) | -0.0457 |
| Downside deviation (rf=0, %) | 19.7716 |
| Sortino (rf=0) | -0.0605 |
| Historical VaR 95% (1D, %) | 2.5277 |
| Historical ES 95% (1D, %) | 3.9438 |
| Correlation vs SPY | 0.2567 |
| Tracking error vs SPY (%) | 26.8795 |
| P/E (trailing) | 16.19 |
| P/B | 3.64 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 16.90 |
| Forward P/E (estimate) | 12.33 |
| Gross margin (%) | 97.51 |
| Operating margin (%) | 51.11 |
| Return on equity (%) | 21.11 |
| Free cash flow yield (%) | N/A |
| MA50 | 91.7535 |
| Close vs MA50 (%) | 3.8980 |
| MA200 | 95.8208 |
| Close vs MA200 (%) | -0.5122 |
| RSI (14, Wilder) | 59.4859 |
| MACD (12,26) | 0.3144 |
| MACD signal (9) | -0.1439 |
| MACD histogram | 0.4583 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SCHW': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 95.3300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.6121 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.4902 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.2045 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -3.3008 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -4.5146 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.1613 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.7716 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0605 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5277 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9438 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2567 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.8795 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4241 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -22.5253 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0457 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.3336 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.5060 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 51.1070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 21.1130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.1851 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 59.4859 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.4583 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.8980 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.5122 -> Slightly below the moving-average trend level.

## TAILWINDS

### Charles Schwab Stock Rises As Company Addresses Thinkorswim Outage
- Summary: Charles Schwab Stock Rises As Company Addresses Thinkorswim Outage
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxOZXZBOXcwZXlNb2loTlVwb1QxRGtncFlFRnBpaVd0MTBrNUNoeXMtOEVpMHJiV3QxbUp2WGF3OExSNGVXTnRZRHowMFBZSmhTcktJRS05c050YVNWRElsZjFGT2xqaElmblFGcUNzU3k1NVJRYzlWUjdfUWxxUFc5T1BFblNEZl8yTmpKcERSZGZNQjFEd3pHNnd3MVA4TWJRMk1YdFZCTjItRThwSWVaeUVuRXVuRkpqdktFRU9vWG1ZVlJkSlE?oc=5>

### Charles Schwab: Take Advantage Of The New Interest Rate Environment With This Stock
- Summary: Schwab promotes a stock as a good buy in the current interest rate climate.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQb0tib3UzMV9rbFRMS1FOS3NvSXJhdVZKOUFLa2VaZndhSUE4akdaRmV3ZzRkUTVnRm5jMlhWTk9oZjdkZWZjQjZxSEc0MHVtV1AzOHhTUUx6N3BCTVNaY2Uwa01mYk9GRks4ZTZsbVhrTzQ0Q2dJYnpfZlRPMVl6QVEyT0FKZlU2UFFLTC1RTzBPOGxwWnZrblVubGZZNEprTTBDVWFuU2tXNEhsMl9iYmRyUkxKYlJHTjZ2by1YV2E?oc=5>

## HEADWINDS

### Thinkorswim Trading Outage Linked To Suspicious Activity, Schwab Says
- Summary: Schwab’s Thinkorswim platform experienced an outage linked to suspicious activity.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPcVN3WHhUWDVDekdZZnJqN2RJSmVpbDBuVXBmbzR4ZkRJZF8zWUF6MEZjOW5aN2RFZ0FQVkR6RHpYTWxjbTF0RlNLa3ZZa1RON3Nmb01QWWpQd2ZJcERaQS1BdnBFNEhCMjN2c2l2cHVUbUZFZktoUzFSNkdDaW54RWNVbWJ6RzRNdU5aMHkyVUJHYTdwT1RvMw?oc=5>

### Charles Schwab’s Thinkorswim Platform Faces Outage – Company Says Other Trading Platforms Available, Retail Flags Hacking Concerns
- Summary: Thinkorswim outage with hacking concerns; alternative platforms offered.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOZmhnOXdfVG5QOVhyXzFjdHdpNHEwM09jZXRXTEdlWWZOUWxJdVlfY3ZHNnZrRTJqLWRIcTFtN0VyRVBvZFA4ZVZNZ181QWNNdlFieGRaRFREdVRzUGFaNVZYU2pwRGlHNVk3Vy1hTlRKR25kYXpaVzRGRjlCcWlYY3llTFlpdkJWeENXaHlQRVcwZ1hsU01LUGw4blRQZkxYaXlEY3pfblJ1Zw?oc=5>

## CATALYSTS

### Charles Schwab (SCHW) Stock Looks Like A Bargain On Earnings Power
- Summary: Charles Schwab (SCHW) Stock Looks Like A Bargain On Earnings Power
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQcXJhRDQ4VkJTcHdMU3k3bnNkNEpZYTBHR0RKZ3hzWS1FS1lJWkExWlJTck1DSVN0TjJicS1CNF92T0JSNXFBZ2x5UDg5eGFNb0ZhTEZ2T0QzN2lCdUJsclFiLU1nTXZXQkx2aHgxRVd5RE9lMGVNNkNEVU1ERVJhSVNGMFFETHhuajMxZ3NtRk5ZdXM0SWNYb1BuSGQ?oc=5>

## RISKS

### Why Charles Schwab (SCHW) Is Getting Attention Today
- Summary: Schwab is in focus due to recent operational and regulatory developments.
- Date: 2026-12-19 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxOcEVaWFlvR01kejZ4MUJjOWx5V0pWMnZ4VHIxR3RVWFdVS283ZGE0TjN3ODJSZVkwT00zbXk0aHJESFJRa19RcmRKdHduS2lwcjJZUmN5a000OFpCLXpZcHM3eG5saVA0cjRrOS1uZDZKdUR3dDBwUExNbVZIbzBtbzhEelRZbVp6UUt2Vk1uUk85WEZPUXo5cnBfdXd5anpvTnBOOEQtWmx1UkFJV1hoaFNyU0k3cmFjaTBOdUFkbkFwZ0tjN0JJYlFUWW1xNjNL0gHWAUFVX3lxTE1TbHd5SzlzazBBd2ZsbUVRUDhSZmlydkJpbGRVdVM2bHNXb2tHM0dEVHNtYXNXc29ISGRqMFZMekVvUmVKVW1ZWUdmMnlrZlVBMnBNM3BNejIwdVA4eHI4anQ2dWlHakl5cVRzWVRTeUI4MDhaMjhqMFRuWkNKYzRKMTJBbkwzY0VsVmppSHlqemJFVGhNRG1WaTJERVV1RUljNGY3c0Q1Ym1NMXVqU3NJQnNBQ3ViOUFVMllhOHEzSC14bWdpWjhScnZOVklIU0ZleTRwLWc?oc=5>

### Schwab takes 'thinkorswim' desktop offline after finding activity warranting review
- Summary: Service outage due to review of activity, causing temporary disruption.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxNUUdTMllETnRLTGFlNm5vSDhXOGxKdzIxTlBmTHNkSTNBSDYyUEVpMkxDOVloZWRTelVLT0E2c2ctbXJDVmNvZnZxNDdhSEJ1VGNpMzZvWHZwbXF2VjExWV8xZlBSVlptcjJUUUVsV0NCQ0k1TFBaYVNjZDVmQS1aenlVVzA2U1dwTW9kdmdYQjJKZm1mVGI0TVdPT044T29ndVB5ZE5SZ0JyQWlGVTNTZlRhWk9nUXBhQnhGVEJ0THVTblVBdG43dURMcy1aM0ZsQ2FoR2dGa2JGR1NY?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SCHW** | **16.19** | **3.64** | **N/A** | **16.90** | **164,540,317,696.00 USD** | **-4.51** |
| IBKR | 30.88 | 5.99 | N/A | 13.50 | 139,936,464,896.00 USD | 25.13 |
| HOOD | 35.07 | 6.83 | N/A | 11.80 | 68,221,218,816.00 USD | -38.46 |
| LPLA | 14.30 | 3.39 | N/A | 17.80 | 19,595,585,536.00 USD | -32.51 |

Peers fetched as_of: 2026-12-23; SCHW reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-23

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMixgFBVV95cUxOZXZBOXcwZXlNb2loTlVwb1QxRGtncFlFRnBpaVd0MTBrNUNoeXMtOEVpMHJiV3QxbUp2WGF3OExSNGVXTnRZRHowMFBZSmhTcktJRS05c050YVNWRElsZjFGT2xqaElmblFGcUNzU3k1NVJRYzlWUjdfUWxxUFc5T1BFblNEZl8yTmpKcERSZGZNQjFEd3pHNnd3MVA4TWJRMk1YdFZCTjItRThwSWVaeUVuRXVuRkpqdktFRU9vWG1ZVlJkSlE?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQb0tib3UzMV9rbFRMS1FOS3NvSXJhdVZKOUFLa2VaZndhSUE4akdaRmV3ZzRkUTVnRm5jMlhWTk9oZjdkZWZjQjZxSEc0MHVtV1AzOHhTUUx6N3BCTVNaY2Uwa01mYk9GRks4ZTZsbVhrTzQ0Q2dJYnpfZlRPMVl6QVEyT0FKZlU2UFFLTC1RTzBPOGxwWnZrblVubGZZNEprTTBDVWFuU2tXNEhsMl9iYmRyUkxKYlJHTjZ2by1YV2E?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPcVN3WHhUWDVDekdZZnJqN2RJSmVpbDBuVXBmbzR4ZkRJZF8zWUF6MEZjOW5aN2RFZ0FQVkR6RHpYTWxjbTF0RlNLa3ZZa1RON3Nmb01QWWpQd2ZJcERaQS1BdnBFNEhCMjN2c2l2cHVUbUZFZktoUzFSNkdDaW54RWNVbWJ6RzRNdU5aMHkyVUJHYTdwT1RvMw?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOZmhnOXdfVG5QOVhyXzFjdHdpNHEwM09jZXRXTEdlWWZOUWxJdVlfY3ZHNnZrRTJqLWRIcTFtN0VyRVBvZFA4ZVZNZ181QWNNdlFieGRaRFREdVRzUGFaNVZYU2pwRGlHNVk3Vy1hTlRKR25kYXpaVzRGRjlCcWlYY3llTFlpdkJWeENXaHlQRVcwZ1hsU01LUGw4blRQZkxYaXlEY3pfblJ1Zw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQcXJhRDQ4VkJTcHdMU3k3bnNkNEpZYTBHR0RKZ3hzWS1FS1lJWkExWlJTck1DSVN0TjJicS1CNF92T0JSNXFBZ2x5UDg5eGFNb0ZhTEZ2T0QzN2lCdUJsclFiLU1nTXZXQkx2aHgxRVd5RE9lMGVNNkNEVU1ERVJhSVNGMFFETHhuajMxZ3NtRk5ZdXM0SWNYb1BuSGQ?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxOcEVaWFlvR01kejZ4MUJjOWx5V0pWMnZ4VHIxR3RVWFdVS283ZGE0TjN3ODJSZVkwT00zbXk0aHJESFJRa19RcmRKdHduS2lwcjJZUmN5a000OFpCLXpZcHM3eG5saVA0cjRrOS1uZDZKdUR3dDBwUExNbVZIbzBtbzhEelRZbVp6UUt2Vk1uUk85WEZPUXo5cnBfdXd5anpvTnBOOEQtWmx1UkFJV1hoaFNyU0k3cmFjaTBOdUFkbkFwZ0tjN0JJYlFUWW1xNjNL0gHWAUFVX3lxTE1TbHd5SzlzazBBd2ZsbUVRUDhSZmlydkJpbGRVdVM2bHNXb2tHM0dEVHNtYXNXc29ISGRqMFZMekVvUmVKVW1ZWUdmMnlrZlVBMnBNM3BNejIwdVA4eHI4anQ2dWlHakl5cVRzWVRTeUI4MDhaMjhqMFRuWkNKYzRKMTJBbkwzY0VsVmppSHlqemJFVGhNRG1WaTJERVV1RUljNGY3c0Q1Ym1NMXVqU3NJQnNBQ3ViOUFVMllhOHEzSC14bWdpWjhScnZOVklIU0ZleTRwLWc?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxNUUdTMllETnRLTGFlNm5vSDhXOGxKdzIxTlBmTHNkSTNBSDYyUEVpMkxDOVloZWRTelVLT0E2c2ctbXJDVmNvZnZxNDdhSEJ1VGNpMzZvWHZwbXF2VjExWV8xZlBSVlptcjJUUUVsV0NCQ0k1TFBaYVNjZDVmQS1aenlVVzA2U1dwTW9kdmdYQjJKZm1mVGI0TVdPT044T29ndVB5ZE5SZ0JyQWlGVTNTZlRhWk9nUXBhQnhGVEJ0THVTblVBdG43dURMcy1aM0ZsQ2FoR2dGa2JGR1NY?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
