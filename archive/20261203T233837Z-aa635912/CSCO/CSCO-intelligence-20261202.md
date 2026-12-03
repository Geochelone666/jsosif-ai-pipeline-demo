# CSCO Intelligence Report

- ticker: **CSCO**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/CSCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CSCO/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:52:57.200366+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 16, 'rule': 6, 'ai': 8, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/CSCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 16 unique headlines; 11 named publishers; 0 exact duplicates; 16 HTTPS source links; largest publisher share 18.75%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 101.4400 |
| Return 1D (%) | -0.2360 |
| Return 1W (%) | 7.6858 |
| Return 1M (%) | -0.1673 |
| Return YTD (%) | 34.1270 |
| Return 1Y (%) | 34.4061 |
| Annualized volatility (%) | 38.2222 |
| Beta vs SPY | 1.3280 |
| Max drawdown (%) | -29.7448 |
| Sharpe (rf=0) | 0.9683 |
| Downside deviation (rf=0, %) | 26.5434 |
| Sortino (rf=0) | 1.3943 |
| Historical VaR 95% (1D, %) | 3.2126 |
| Historical ES 95% (1D, %) | 5.6237 |
| Correlation vs SPY | 0.5217 |
| Tracking error vs SPY (%) | 32.9777 |
| P/E (trailing) | 29.01 |
| P/B | 8.32 |
| EV/EBITDA | 20.07 |
| Revenue growth (%) | 24.40 |
| Forward P/E (estimate) | 18.03 |
| Gross margin (%) | 64.07 |
| Operating margin (%) | 27.17 |
| Return on equity (%) | 30.38 |
| Free cash flow yield (%) | 2.42 |
| MA50 | 104.5493 |
| Close vs MA50 (%) | -2.9740 |
| MA200 | 102.6931 |
| Close vs MA200 (%) | -1.2202 |
| RSI (14, Wilder) | 52.6623 |
| MACD (12,26) | -1.6754 |
| MACD signal (9) | -2.7634 |
| MACD histogram | 1.0880 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CSCO': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 101.4400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2360 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 7.6858 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.1673 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 34.1270 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 34.4061 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 38.2222 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.5434 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.3943 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2126 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.6237 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5217 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 32.9777 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3280 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -29.7448 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9683 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.0284 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 64.0740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 27.1720 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 30.3800 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.4212 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 29.0053 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.6623 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.0880 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.9740 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.2202 -> Slightly below the moving-average trend level.

## TAILWINDS

### Cisco Systems (NASDAQ:CSCO) Shares Climb 3.7% - What's Next?
- Summary: Cisco Systems (NASDAQ:CSCO) Shares Climb 3.7% - What's Next?
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPeDc3cG1DNWR3cFJ2bm9LaWNCUHJ3dTFrdVRqakYzX3BraTJPT043V2NRZ0JSWFE2T1RURHdhMkJkQmhxNDNqUUFtcURNc0ZWdGY0dnlUWkY1dTFXWXJtd3pGYVNNcGFCb3NNVll2TGhNZHJjdjhaZXgwZ05IUEg4NEtyYWNYcDVtOVVPTDhwR095WlkteGZ2WHdwdkJyMVZqS2Y2WFFPeGFaWk90SVM2NE9B?oc=5>

### Cisco Systems Inc Stock (CSCO) Moved Up by 3.73% on Dec 1: Facts Behind the Movement
- Summary: Cisco Systems Inc Stock (CSCO) Moved Up by 3.73% on Dec 1: Facts Behind the Movement
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPNUV2ZFdjRkYzTjRWVXBjTlRWcGF2R21zZHZJWlZDZlJvdGJ0WkJYems1Q20wbEF5cXA5S05ZdlZyZWFkRVBuSE9UR1ZzRnJWWE1BY0pUeGxHUkFvY1R1a2lDckhuYUJUS1BfX2RNMFJoaFdIYjVaZTFEdnZYRFdEUFVwRzU1NHBsU1lN?oc=5>

### Cisco Systems (NASDAQ:CSCO) Shares Up 1.1% - Here's Why
- Summary: Cisco Systems (NASDAQ:CSCO) Shares Up 1.1% - Here's Why
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxNUk9YVjFFWXFMZjJoTWp6U25KdnBYX3AtZEhtWjZmYThacUpnMTFGSWZlLWpZdHdNR1FYMmdMMlduWVNRdDBFYnBKdFBVaE1GY2dOWFBEenNKZ1JQWWNqaWt6ODdjSG5Zby1aYXJJTVB0aXR3U2RPV2tEYWpua3p2bFU4Yy1JYzlWXzdIbjRKYmlGNnJ5d1JlYm5WVlJsWWtwY0lJM2hfOXRzNmIw?oc=5>

### Cisco Systems Stock Looks Attractive to Value Players - What Are Some Good CSCO Plays?
- Summary: Value investors see Cisco as a compelling buy, citing solid fundamentals and attractive valuation.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNQ3g0YkY2ZVZLUjB4Sy1xQ0RESWpKZ0ZkZXk5ZHFrMU5LTVhmclVqaU5OZkZNWXV4TWtnVGFLSndSajBlMHRYSVQyMHljdU40UFV6eTdMSnAtd1hGWnhhbTJDajQ5Y09ybDBOZWltWENmdF9tM08xN1RfYUZ2UzlvdklxMVlOd3B4cWdiNXV0U1lJYjB0V0R4dnVNbV9oZnRnTHBMdHd1dVJWcnZ1OGE1dk1TR3ZqR1VKSWY5cmZKbE9oSDRaVVE?oc=5>

### Cisco (CSCO) Stock May Be 29% Undervalued As AI Security News Builds
- Summary: Analysts suggest CSCO may be undervalued by 29% amid growing AI security demand.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxOYWQwYmJ5a2plUENjZmVDMFFoemhxWnRHYTd1Um5xamxIbHM1TGJfVEdXaWJycFluY1A4NUhEM2FqNVgyQnQ1YUtiVUs2VHBESkk1UHFUOWJUZU92cVUwSXc1VEN1aHF4ODFnOGxhWnhReDlxdzN1R1NyeGJ1Vk5Dd3BteDZEbzBrSlJTbWpPN0s5dw?oc=5>

### Cisco (NASDAQ:CSCO) Climbs on Heavy Volume. What's Next?
- Summary: Cisco shares rise on strong volume, suggesting renewed investor interest and potential upside.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPSHNLZkctNF82aU1lS1F3dHhMMUhfYllTYkJvRXNieGdLb25YTDJHT1p3VjI4dWZHZi1xcVlDeEpCR3BCclVXU1FEMG0tUU5wTmUxdmItVFJEVVdsNjh3NU8zNTB2V1VEVUFlMDNMY1Y1ZXhKZDUzZjVIX2Rxdkdxbnlrb1ptM3JGRTRNOEZSSWlKNTRHWlh5YVVEMWY?oc=5>

### Cisco Systems (CSCO) Stock Price Prediction: Earnings strength meets a mixed short-term tape
- Summary: Earnings strength noted, but short-term market reaction remains mixed.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPbU94RjkxeGRGampkN2lFUGI1ZDFTX0cyNUhNRGFuMDJ2akI1WlEwanRUNmozajU0MllqNG5JanZIVTZYQ2NnWXFLa3V3T093TEJjd3RCc0RnUHpzLVZHU1RLQWsxaUNkU1lrTEQtTnJWVWhPdG5TQUhmelE5Nm9ITjF6SC1HZTVSWW1yN2pFNlFERlM3Qy1WcDAtX2NoQQ?oc=5>

### Cisco Systems (CSCO) Stock Price Prediction: Earnings beat resets the debate, but momentum is still fighting overhead resistance
- Summary: Earnings beat sparks debate, yet price faces resistance, limiting momentum.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQMnRWNWVrRHZGbngybHZ0c1NiYUNpV3Y3S3M2VkQwak9mRU9DeS02Y09yRDJKRTd3U2hrYzV6NVc0VU1uZGJQVXN6a0I0OUszNDJPeHJJZjlPamMxZ19GbWNiOE4wZjYzdjBxVWtnU3JCc0tFUW5pcHdEMHh0RHNkNm5MeVJKcFFuc1FPZXBLNk94MUhid3FzOG82cw?oc=5>

### A Look at Cisco Systems Inc (CSCO) After 3.6% Gain -- GF Value $81.70 vs Price $101.68
- Summary: Cisco shares rose 3.6%, reflecting a positive short‑term market reaction.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPUmkwTG5aUEh5V01DZmtXLVBOUGNJMDVTbV85Ujh5eHBfc05WRExhblFsZk5rSEM3dGxYNXRFcEpqSjNQTGFkblh0SlMxbHpNcnF6TjdOWXZ1MWJBVHNZRFRxWm5zakFjQ2ZFQThpTnFhSDNJeVpCZXYzdVdVbG5MTzlCUG1ZQTNQcHNqd0hNaW1HdERFbkRBT0NQelVZeGRQRThNU0JJM21RaUlLVjNBSl9nT1M?oc=5>

## HEADWINDS

### Cisco Layoffs: What to Know About CSCO Stock Amid a Fresh Wave of Job Cuts
- Summary: Cisco Layoffs: What to Know About CSCO Stock Amid a Fresh Wave of Job Cuts
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxOU1ZEdF9paGtTTklpMG03RlhtX2U4dFpJN0JuWDlqZkREaUstck95LXFHSWdNYm5mYTB6dUozR0pSY0M3NVpkNEpBTkwzdjhsNGpSUTlPdGp1Tm9HRjNjM2ZRZTNub25GbXpES2dvdEpkLWhfeG9uakhvd2JlaFlPa1lRaGFBQkNmQXZ0WkJzUnJjVG5ndmFoM1ZZT0ZLRnJ2T1UwblRJMlNmbFVoenNUZHpyWElINHBP?oc=5>

## CATALYSTS

### Cisco Launches Security Operations Solution with AWS for the Agentic Era
- Summary: Cisco Launches Security Operations Solution with AWS for the Agentic Era
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQakVYa1c4Qi1oRGpDdHpUU3c5enB3cUg0dTVTVlNPNGFKMnFvbmRoUmtXRmpRTWpsZUROVlA0Skc4d3RsUGd0YnBUamE3ZkJhYVBJNEd1bUJDUzhYYkpXWTVUMGQ5eHZPQmxYaWpSa3Z1OU9aTjZEdWM1VXpSZ1FNVTFrOGxWQzZkcm14dmtQU2JvQkZPYXA0ZHdJTzFNcXZLWkxmUWpnV3p0em42ZzdNWg?oc=5>

### Cisco Systems, Inc. (CSCO) Stock: Cisco Expands AWS Partnership With Agentic AI Security
- Summary: Cisco Systems, Inc. (CSCO) Stock: Cisco Expands AWS Partnership With Agentic AI Security
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPQjU0dTZRamZ4UW9TMnhrUk1MVmZjZTltLWtBVFRWbGxXX3UtcUY5U01Mc0YtNVU4ZlFZTlNhOEZQaGRKOF9nZUlIZGVXdXp5clFuRW5HSmo2a1BRMmNPR1lUdHc5eUJYOThFVVl0SllKZ3NGekpSNDQtY2lXYXkyM25pUzU3RVdod1NoSmg2VDV2RW1zRy1FZGFBQkNSZk82SWR2V1ZHTnoxVmc?oc=5>

### Cisco and AWS's new tool lets AI agents investigate cyber threats; analysts keep decision power.
- Summary: Cisco and AWS launched a tool enabling AI agents to probe cyber threats, while analysts retain control.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPcWtVS2Jpckh1NDZ0Q01FNWpHMHhpOHVkWm5kODFXOEZubTV2MHpheFRtVjN5UkRTZG5KM1JLLTdKemhMRHNBczZKNzZvbkJuUWFQVkl0UW5OSWdYZDRhVVByVHA3WU9EdHd1NHQ4dVdHbGEtVHlSTEI2SlloZUh6ejNidXFDMUsxMzNwMFhCUDFsTE1IeVE2MWNrU01kZW51OUJ4ZTRwWWp2cnNhb1pUZjlIcnI5M2hyaVVKZW5lcGY?oc=5>

### CSM Advisors LLC Sells 325,604 Shares of Cisco Systems, Inc. $CSCO
- Summary: CSM Advisors LLC sold 325,604 shares of Cisco, indicating a short-term market activity.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxOajkwMm5RTTllcktibHdYMVRrSF9ZdWN3WWVmRU5wcmZSNlNaQXVNWmxJcW1WLU81QVBwQ1dCXzZuZWpJeC1HMmtmUjFGWC14azU2bWVNeXNWUkd3Qnh6Q1cweGdtYkRHdENpLTRYUXB5YmNWbEpNd3RqVHltWGhYZUZ1MkY3c21xWGpJa3E4Ri1qYlZKZmFPQ2ZNNmNIRGVDOFh3Q0VwX0Y4eXBkUklib0paMWRLWDluWE9sYkNDTEw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CSCO** | **29.01** | **8.32** | **20.07** | **24.40** | **429,963,378,688.00 USD** | **34.41** |
| ANET | 50.67 | 15.45 | 45.20 | 58.50 | 254,133,370,880.00 USD | 56.33 |
| FFIV | 31.30 | 5.56 | 22.75 | 13.30 | 22,313,252,864.00 USD | 39.07 |
| HPE | 15.64 | 2.29 | 9.06 | 50.30 | 63,181,156,352.00 USD | 114.24 |

Peers fetched as_of: 2026-12-02; CSCO reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-17
- Revenue (latest available single quarter): 12,844,000,000.00 USD; period 2018-04-29/2018-07-28; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 4,552,000,000.00 USD; period 2026-07-26/2026-10-24; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/858877/000085887726000185/csco-20261024.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMisgFBVV95cUxPeDc3cG1DNWR3cFJ2bm9LaWNCUHJ3dTFrdVRqakYzX3BraTJPT043V2NRZ0JSWFE2T1RURHdhMkJkQmhxNDNqUUFtcURNc0ZWdGY0dnlUWkY1dTFXWXJtd3pGYVNNcGFCb3NNVll2TGhNZHJjdjhaZXgwZ05IUEg4NEtyYWNYcDVtOVVPTDhwR095WlkteGZ2WHdwdkJyMVZqS2Y2WFFPeGFaWk90SVM2NE9B?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPNUV2ZFdjRkYzTjRWVXBjTlRWcGF2R21zZHZJWlZDZlJvdGJ0WkJYems1Q20wbEF5cXA5S05ZdlZyZWFkRVBuSE9UR1ZzRnJWWE1BY0pUeGxHUkFvY1R1a2lDckhuYUJUS1BfX2RNMFJoaFdIYjVaZTFEdnZYRFdEUFVwRzU1NHBsU1lN?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNUk9YVjFFWXFMZjJoTWp6U25KdnBYX3AtZEhtWjZmYThacUpnMTFGSWZlLWpZdHdNR1FYMmdMMlduWVNRdDBFYnBKdFBVaE1GY2dOWFBEenNKZ1JQWWNqaWt6ODdjSG5Zby1aYXJJTVB0aXR3U2RPV2tEYWpua3p2bFU4Yy1JYzlWXzdIbjRKYmlGNnJ5d1JlYm5WVlJsWWtwY0lJM2hfOXRzNmIw?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNQ3g0YkY2ZVZLUjB4Sy1xQ0RESWpKZ0ZkZXk5ZHFrMU5LTVhmclVqaU5OZkZNWXV4TWtnVGFLSndSajBlMHRYSVQyMHljdU40UFV6eTdMSnAtd1hGWnhhbTJDajQ5Y09ybDBOZWltWENmdF9tM08xN1RfYUZ2UzlvdklxMVlOd3B4cWdiNXV0U1lJYjB0V0R4dnVNbV9oZnRnTHBMdHd1dVJWcnZ1OGE1dk1TR3ZqR1VKSWY5cmZKbE9oSDRaVVE?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxOYWQwYmJ5a2plUENjZmVDMFFoemhxWnRHYTd1Um5xamxIbHM1TGJfVEdXaWJycFluY1A4NUhEM2FqNVgyQnQ1YUtiVUs2VHBESkk1UHFUOWJUZU92cVUwSXc1VEN1aHF4ODFnOGxhWnhReDlxdzN1R1NyeGJ1Vk5Dd3BteDZEbzBrSlJTbWpPN0s5dw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPSHNLZkctNF82aU1lS1F3dHhMMUhfYllTYkJvRXNieGdLb25YTDJHT1p3VjI4dWZHZi1xcVlDeEpCR3BCclVXU1FEMG0tUU5wTmUxdmItVFJEVVdsNjh3NU8zNTB2V1VEVUFlMDNMY1Y1ZXhKZDUzZjVIX2Rxdkdxbnlrb1ptM3JGRTRNOEZSSWlKNTRHWlh5YVVEMWY?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPbU94RjkxeGRGampkN2lFUGI1ZDFTX0cyNUhNRGFuMDJ2akI1WlEwanRUNmozajU0MllqNG5JanZIVTZYQ2NnWXFLa3V3T093TEJjd3RCc0RnUHpzLVZHU1RLQWsxaUNkU1lrTEQtTnJWVWhPdG5TQUhmelE5Nm9ITjF6SC1HZTVSWW1yN2pFNlFERlM3Qy1WcDAtX2NoQQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQMnRWNWVrRHZGbngybHZ0c1NiYUNpV3Y3S3M2VkQwak9mRU9DeS02Y09yRDJKRTd3U2hrYzV6NVc0VU1uZGJQVXN6a0I0OUszNDJPeHJJZjlPamMxZ19GbWNiOE4wZjYzdjBxVWtnU3JCc0tFUW5pcHdEMHh0RHNkNm5MeVJKcFFuc1FPZXBLNk94MUhid3FzOG82cw?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPUmkwTG5aUEh5V01DZmtXLVBOUGNJMDVTbV85Ujh5eHBfc05WRExhblFsZk5rSEM3dGxYNXRFcEpqSjNQTGFkblh0SlMxbHpNcnF6TjdOWXZ1MWJBVHNZRFRxWm5zakFjQ2ZFQThpTnFhSDNJeVpCZXYzdVdVbG5MTzlCUG1ZQTNQcHNqd0hNaW1HdERFbkRBT0NQelVZeGRQRThNU0JJM21RaUlLVjNBSl9nT1M?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxOU1ZEdF9paGtTTklpMG03RlhtX2U4dFpJN0JuWDlqZkREaUstck95LXFHSWdNYm5mYTB6dUozR0pSY0M3NVpkNEpBTkwzdjhsNGpSUTlPdGp1Tm9HRjNjM2ZRZTNub25GbXpES2dvdEpkLWhfeG9uakhvd2JlaFlPa1lRaGFBQkNmQXZ0WkJzUnJjVG5ndmFoM1ZZT0ZLRnJ2T1UwblRJMlNmbFVoenNUZHpyWElINHBP?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQakVYa1c4Qi1oRGpDdHpUU3c5enB3cUg0dTVTVlNPNGFKMnFvbmRoUmtXRmpRTWpsZUROVlA0Skc4d3RsUGd0YnBUamE3ZkJhYVBJNEd1bUJDUzhYYkpXWTVUMGQ5eHZPQmxYaWpSa3Z1OU9aTjZEdWM1VXpSZ1FNVTFrOGxWQzZkcm14dmtQU2JvQkZPYXA0ZHdJTzFNcXZLWkxmUWpnV3p0em42ZzdNWg?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPQjU0dTZRamZ4UW9TMnhrUk1MVmZjZTltLWtBVFRWbGxXX3UtcUY5U01Mc0YtNVU4ZlFZTlNhOEZQaGRKOF9nZUlIZGVXdXp5clFuRW5HSmo2a1BRMmNPR1lUdHc5eUJYOThFVVl0SllKZ3NGekpSNDQtY2lXYXkyM25pUzU3RVdod1NoSmg2VDV2RW1zRy1FZGFBQkNSZk82SWR2V1ZHTnoxVmc?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPcWtVS2Jpckh1NDZ0Q01FNWpHMHhpOHVkWm5kODFXOEZubTV2MHpheFRtVjN5UkRTZG5KM1JLLTdKemhMRHNBczZKNzZvbkJuUWFQVkl0UW5OSWdYZDRhVVByVHA3WU9EdHd1NHQ4dVdHbGEtVHlSTEI2SlloZUh6ejNidXFDMUsxMzNwMFhCUDFsTE1IeVE2MWNrU01kZW51OUJ4ZTRwWWp2cnNhb1pUZjlIcnI5M2hyaVVKZW5lcGY?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxOajkwMm5RTTllcktibHdYMVRrSF9ZdWN3WWVmRU5wcmZSNlNaQXVNWmxJcW1WLU81QVBwQ1dCXzZuZWpJeC1HMmtmUjFGWC14azU2bWVNeXNWUkd3Qnh6Q1cweGdtYkRHdENpLTRYUXB5YmNWbEpNd3RqVHltWGhYZUZ1MkY3c21xWGpJa3E4Ri1qYlZKZmFPQ2ZNNmNIRGVDOFh3Q0VwX0Y4eXBkUklib0paMWRLWDluWE9sYkNDTEw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
