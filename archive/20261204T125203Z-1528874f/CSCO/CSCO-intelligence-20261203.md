# CSCO Intelligence Report

- ticker: **CSCO**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/CSCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CSCO/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T13:01:29.845578+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 11, 'ai': 4, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/CSCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 15 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-11-28

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 109.0600 |
| Return 1D (%) | 7.5118 |
| Return 1W (%) | 15.7749 |
| Return 1M (%) | 5.9143 |
| Return YTD (%) | 44.2023 |
| Return 1Y (%) | 42.8670 |
| Annualized volatility (%) | 38.9159 |
| Beta vs SPY | 1.3273 |
| Max drawdown (%) | -29.7448 |
| Sharpe (rf=0) | 1.1153 |
| Downside deviation (rf=0, %) | 26.5434 |
| Sortino (rf=0) | 1.6351 |
| Historical VaR 95% (1D, %) | 3.2126 |
| Historical ES 95% (1D, %) | 5.6237 |
| Correlation vs SPY | 0.5120 |
| Tracking error vs SPY (%) | 33.7862 |
| P/E (trailing) | 29.01 |
| P/B | 8.32 |
| EV/EBITDA | 21.53 |
| Revenue growth (%) | 24.40 |
| Forward P/E (estimate) | 18.01 |
| Gross margin (%) | 64.07 |
| Operating margin (%) | 27.17 |
| Return on equity (%) | 30.38 |
| Free cash flow yield (%) | 2.42 |
| MA50 | 104.6101 |
| Close vs MA50 (%) | 4.2538 |
| MA200 | 102.8525 |
| Close vs MA200 (%) | 6.0353 |
| RSI (14, Wilder) | 62.0973 |
| MACD (12,26) | -0.6676 |
| MACD signal (9) | -2.3443 |
| MACD histogram | 1.6766 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CSCO': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 109.0600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 7.5118 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 15.7749 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.9143 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 44.2023 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 42.8670 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 38.9159 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.5434 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6351 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2126 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.6237 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5120 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 33.7862 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3273 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -29.7448 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1153 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.0061 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 64.0740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 27.1720 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 30.3800 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.4212 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 29.0053 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 62.0973 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.6766 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 4.2538 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.0353 -> Clearly above the moving-average trend level.

## TAILWINDS

### Cisco Stock Gains After NSA Pushes Post-Quantum Security Shift
- Summary: Cisco Stock Gains After NSA Pushes Post-Quantum Security Shift
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQel9RNUJSanV3c2cwUDlzbHVNMnU2bERVdUYwbzBSakhKTFgtMG5uelZSQl9aa21iX2NxMERERENQc1lBa3VVUlBiYkRmY0RVVGM0NnpEaWZ3MUpiT0g5TkRYdjA4QWh1cXBRNHMyWlNqTURUaEJ5NVBmNE14N0w4YjF6akJtM2RzbDVXbTdkVERYd21SR3ZzT2Y5X1hFc1ljNlc5SHRJWW5LQkltb1ZYcXFSVjB6WUNzSmRjVTJTSm8?oc=5>

### Cisco Systems (NASDAQ:CSCO) Stock Price Up 7.5% - What's Next?
- Summary: Cisco Systems (NASDAQ:CSCO) Stock Price Up 7.5% - What's Next?
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPd0djTWhObjVaeVJ4T3lCNW5lTDUwMnBiNHZQRzRYY2dsLXplZjBLeHMxbVZPMUFqc1F5RDA0c21IWkZqcEN0ZER2ZTlDNUlkUHpoNUppbDN0TE95M2hsUDNRX1JnbVp0TnpJYUJoTEY3c1lMd1pKR2RBeGhXUWgzU1plRGhUVWpZV3p1bDZjMGg4TTdsaXdZdjZFUFhNbE9ra0tDX3F4WXA1cjc5dnVOZ0dLZ24?oc=5>

### Cisco Systems (NASDAQ:CSCO) Shares Climb 3.7% - What's Next?
- Summary: Cisco Systems (NASDAQ:CSCO) Shares Climb 3.7% - What's Next?
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPeDc3cG1DNWR3cFJ2bm9LaWNCUHJ3dTFrdVRqakYzX3BraTJPT043V2NRZ0JSWFE2T1RURHdhMkJkQmhxNDNqUUFtcURNc0ZWdGY0dnlUWkY1dTFXWXJtd3pGYVNNcGFCb3NNVll2TGhNZHJjdjhaZXgwZ05IUEg4NEtyYWNYcDVtOVVPTDhwR095WlkteGZ2WHdwdkJyMVZqS2Y2WFFPeGFaWk90SVM2NE9B?oc=5>

### Cisco stock climbs while rebound potential builds amid balanced technical setup
- Summary: Cisco stock climbs while rebound potential builds amid balanced technical setup
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxOdzFoZWdKeHZRNC1EMkxiUFFJYjRpdlBlZjFqQzhrUUliMnJoOGZTUUdoR1BaX2R3M2gyem16Uk9TSG5LMG1yUlFZX3BMNjl4TURoeWhMS2R1UFdrUWxyVEtfRlRTaTg4NHdDZ0c2OFhTaV8yTGk0cENFQ1ltRWdnZkFheU5WRkEyX09JTTA5LVg?oc=5>

### Cisco Systems Inc Stock (CSCO) Moved Up by 3.73% on Dec 1: Facts Behind the Movement
- Summary: Cisco Systems Inc Stock (CSCO) Moved Up by 3.73% on Dec 1: Facts Behind the Movement
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPNUV2ZFdjRkYzTjRWVXBjTlRWcGF2R21zZHZJWlZDZlJvdGJ0WkJYems1Q20wbEF5cXA5S05ZdlZyZWFkRVBuSE9UR1ZzRnJWWE1BY0pUeGxHUkFvY1R1a2lDckhuYUJUS1BfX2RNMFJoaFdIYjVaZTFEdnZYRFdEUFVwRzU1NHBsU1lN?oc=5>

### Cisco Systems (NASDAQ:CSCO) Shares Up 1.1% - Here's Why
- Summary: Cisco Systems (NASDAQ:CSCO) Shares Up 1.1% - Here's Why
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxNUk9YVjFFWXFMZjJoTWp6U25KdnBYX3AtZEhtWjZmYThacUpnMTFGSWZlLWpZdHdNR1FYMmdMMlduWVNRdDBFYnBKdFBVaE1GY2dOWFBEenNKZ1JQWWNqaWt6ODdjSG5Zby1aYXJJTVB0aXR3U2RPV2tEYWpua3p2bFU4Yy1JYzlWXzdIbjRKYmlGNnJ5d1JlYm5WVlJsWWtwY0lJM2hfOXRzNmIw?oc=5>

### Cisco (CSCO) Stock Jumps 5.1% Premarket: No Company News
- Summary: Cisco (CSCO) Stock Jumps 5.1% Premarket: No Company News
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPUVpoRzZta21ObDllN3lOaDM5Mkk5endfREswMGxCb25kV0VqYVUzcUFKbTN4LU5xTy1vRmxzUzc1RUNJRVRIVXZoUXlTOFo0LVFfQl9UZEFmRUx1UEFsc0ZFdkMyak5nZExTT2MydjVBYkJVY05OOVFaZDJRXzhtV3pZbkQ5UHk2LWV5SENuUHJfclZS?oc=5>

### Cisco Systems (CSCO) Stock Jumps 8% as Shares Snap Four-Day Win Streak
- Summary: Cisco Systems (CSCO) Stock Jumps 8% as Shares Snap Four-Day Win Streak
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQaFJTZFZIR3IwQmtOZUM4U2p4OVVjRGoyc3ZjQ01PYnlRRV8tdHlxMFYzSURnLTJMMTNkSVFQLWVqenpwZS1ZeGNHaFN5czFXZXY1UkV6ZUttREtzbmVhZ0VuMmR1a3ZCdlFablBMQ09EenFrTEZETlhhZVdSSnhaOFd4eGVIZEhTcnpzcXZfY21uYTE3V0F3dU9XZ2dfQmFtbUM4cTQyQWg?oc=5>

### Cisco Systems Stock Looks Attractive to Value Players - What Are Some Good CSCO Plays?
- Summary: Value investors see Cisco as a compelling buy, citing solid fundamentals and attractive valuation.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNQ3g0YkY2ZVZLUjB4Sy1xQ0RESWpKZ0ZkZXk5ZHFrMU5LTVhmclVqaU5OZkZNWXV4TWtnVGFLSndSajBlMHRYSVQyMHljdU40UFV6eTdMSnAtd1hGWnhhbTJDajQ5Y09ybDBOZWltWENmdF9tM08xN1RfYUZ2UzlvdklxMVlOd3B4cWdiNXV0U1lJYjB0V0R4dnVNbV9oZnRnTHBMdHd1dVJWcnZ1OGE1dk1TR3ZqR1VKSWY5cmZKbE9oSDRaVVE?oc=5>

### Cisco (NASDAQ:CSCO) Climbs on Heavy Volume. What's Next?
- Summary: Cisco shares rise on strong volume, suggesting renewed investor interest and potential upside.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPSHNLZkctNF82aU1lS1F3dHhMMUhfYllTYkJvRXNieGdLb25YTDJHT1p3VjI4dWZHZi1xcVlDeEpCR3BCclVXU1FEMG0tUU5wTmUxdmItVFJEVVdsNjh3NU8zNTB2V1VEVUFlMDNMY1Y1ZXhKZDUzZjVIX2Rxdkdxbnlrb1ptM3JGRTRNOEZSSWlKNTRHWlh5YVVEMWY?oc=5>

## HEADWINDS

### Cisco Layoffs: What to Know About CSCO Stock Amid a Fresh Wave of Job Cuts
- Summary: Cisco Layoffs: What to Know About CSCO Stock Amid a Fresh Wave of Job Cuts
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxOU1ZEdF9paGtTTklpMG03RlhtX2U4dFpJN0JuWDlqZkREaUstck95LXFHSWdNYm5mYTB6dUozR0pSY0M3NVpkNEpBTkwzdjhsNGpSUTlPdGp1Tm9HRjNjM2ZRZTNub25GbXpES2dvdEpkLWhfeG9uakhvd2JlaFlPa1lRaGFBQkNmQXZ0WkJzUnJjVG5ndmFoM1ZZT0ZLRnJ2T1UwblRJMlNmbFVoenNUZHpyWElINHBP?oc=5>

## CATALYSTS

### Cisco Systems, Inc. $CSCO Stock Bought by Worldquant Millennium Advisors LLC
- Summary: Cisco Systems, Inc. $CSCO Stock Bought by Worldquant Millennium Advisors LLC
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQLU5oTGk2T2ZjMVl1SmdTYnUwZGY1bWZxcDFvNjdXZ09WNU9RX1dpV21TV24wZ1kxLVprZ2VUNWdneUhQSk14U2tZa1p3SU0xemNrRmlDUUN4QVI5VWNDLXlzX3NvOHFZM3EzT3BVTjlkV21Yd3JHX3BjY1RXNGJ1d3BQdmVSZ2Z3NnRfX0llSVpibG9VSUpJNVdkclNhWnRqZnR4V0RmZHgxOEQwMFRtY2VTTzA3Rm1adEw0bE92MkFTMjB5UTdNd3pBdXlFVmM?oc=5>

### Cisco Launches Security Operations Solution with AWS for the Agentic Era
- Summary: Cisco Launches Security Operations Solution with AWS for the Agentic Era
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQakVYa1c4Qi1oRGpDdHpUU3c5enB3cUg0dTVTVlNPNGFKMnFvbmRoUmtXRmpRTWpsZUROVlA0Skc4d3RsUGd0YnBUamE3ZkJhYVBJNEd1bUJDUzhYYkpXWTVUMGQ5eHZPQmxYaWpSa3Z1OU9aTjZEdWM1VXpSZ1FNVTFrOGxWQzZkcm14dmtQU2JvQkZPYXA0ZHdJTzFNcXZLWkxmUWpnV3p0em42ZzdNWg?oc=5>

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
| **CSCO** | **29.01** | **8.32** | **21.53** | **24.40** | **429,963,378,688.00 USD** | **42.87** |
| ANET | 53.93 | 15.45 | 45.20 | 58.50 | 254,133,370,880.00 USD | 57.39 |
| FFIV | 31.30 | 5.56 | 22.75 | 13.30 | 22,313,252,864.00 USD | 62.86 |
| HPE | 15.64 | 2.29 | 9.06 | 50.30 | 63,181,156,352.00 USD | 119.57 |

Peers fetched as_of: 2026-12-03; CSCO reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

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

- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQel9RNUJSanV3c2cwUDlzbHVNMnU2bERVdUYwbzBSakhKTFgtMG5uelZSQl9aa21iX2NxMERERENQc1lBa3VVUlBiYkRmY0RVVGM0NnpEaWZ3MUpiT0g5TkRYdjA4QWh1cXBRNHMyWlNqTURUaEJ5NVBmNE14N0w4YjF6akJtM2RzbDVXbTdkVERYd21SR3ZzT2Y5X1hFc1ljNlc5SHRJWW5LQkltb1ZYcXFSVjB6WUNzSmRjVTJTSm8?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPd0djTWhObjVaeVJ4T3lCNW5lTDUwMnBiNHZQRzRYY2dsLXplZjBLeHMxbVZPMUFqc1F5RDA0c21IWkZqcEN0ZER2ZTlDNUlkUHpoNUppbDN0TE95M2hsUDNRX1JnbVp0TnpJYUJoTEY3c1lMd1pKR2RBeGhXUWgzU1plRGhUVWpZV3p1bDZjMGg4TTdsaXdZdjZFUFhNbE9ra0tDX3F4WXA1cjc5dnVOZ0dLZ24?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPeDc3cG1DNWR3cFJ2bm9LaWNCUHJ3dTFrdVRqakYzX3BraTJPT043V2NRZ0JSWFE2T1RURHdhMkJkQmhxNDNqUUFtcURNc0ZWdGY0dnlUWkY1dTFXWXJtd3pGYVNNcGFCb3NNVll2TGhNZHJjdjhaZXgwZ05IUEg4NEtyYWNYcDVtOVVPTDhwR095WlkteGZ2WHdwdkJyMVZqS2Y2WFFPeGFaWk90SVM2NE9B?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxOdzFoZWdKeHZRNC1EMkxiUFFJYjRpdlBlZjFqQzhrUUliMnJoOGZTUUdoR1BaX2R3M2gyem16Uk9TSG5LMG1yUlFZX3BMNjl4TURoeWhMS2R1UFdrUWxyVEtfRlRTaTg4NHdDZ0c2OFhTaV8yTGk0cENFQ1ltRWdnZkFheU5WRkEyX09JTTA5LVg?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPNUV2ZFdjRkYzTjRWVXBjTlRWcGF2R21zZHZJWlZDZlJvdGJ0WkJYems1Q20wbEF5cXA5S05ZdlZyZWFkRVBuSE9UR1ZzRnJWWE1BY0pUeGxHUkFvY1R1a2lDckhuYUJUS1BfX2RNMFJoaFdIYjVaZTFEdnZYRFdEUFVwRzU1NHBsU1lN?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNUk9YVjFFWXFMZjJoTWp6U25KdnBYX3AtZEhtWjZmYThacUpnMTFGSWZlLWpZdHdNR1FYMmdMMlduWVNRdDBFYnBKdFBVaE1GY2dOWFBEenNKZ1JQWWNqaWt6ODdjSG5Zby1aYXJJTVB0aXR3U2RPV2tEYWpua3p2bFU4Yy1JYzlWXzdIbjRKYmlGNnJ5d1JlYm5WVlJsWWtwY0lJM2hfOXRzNmIw?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPUVpoRzZta21ObDllN3lOaDM5Mkk5endfREswMGxCb25kV0VqYVUzcUFKbTN4LU5xTy1vRmxzUzc1RUNJRVRIVXZoUXlTOFo0LVFfQl9UZEFmRUx1UEFsc0ZFdkMyak5nZExTT2MydjVBYkJVY05OOVFaZDJRXzhtV3pZbkQ5UHk2LWV5SENuUHJfclZS?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQaFJTZFZIR3IwQmtOZUM4U2p4OVVjRGoyc3ZjQ01PYnlRRV8tdHlxMFYzSURnLTJMMTNkSVFQLWVqenpwZS1ZeGNHaFN5czFXZXY1UkV6ZUttREtzbmVhZ0VuMmR1a3ZCdlFablBMQ09EenFrTEZETlhhZVdSSnhaOFd4eGVIZEhTcnpzcXZfY21uYTE3V0F3dU9XZ2dfQmFtbUM4cTQyQWg?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNQ3g0YkY2ZVZLUjB4Sy1xQ0RESWpKZ0ZkZXk5ZHFrMU5LTVhmclVqaU5OZkZNWXV4TWtnVGFLSndSajBlMHRYSVQyMHljdU40UFV6eTdMSnAtd1hGWnhhbTJDajQ5Y09ybDBOZWltWENmdF9tM08xN1RfYUZ2UzlvdklxMVlOd3B4cWdiNXV0U1lJYjB0V0R4dnVNbV9oZnRnTHBMdHd1dVJWcnZ1OGE1dk1TR3ZqR1VKSWY5cmZKbE9oSDRaVVE?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPSHNLZkctNF82aU1lS1F3dHhMMUhfYllTYkJvRXNieGdLb25YTDJHT1p3VjI4dWZHZi1xcVlDeEpCR3BCclVXU1FEMG0tUU5wTmUxdmItVFJEVVdsNjh3NU8zNTB2V1VEVUFlMDNMY1Y1ZXhKZDUzZjVIX2Rxdkdxbnlrb1ptM3JGRTRNOEZSSWlKNTRHWlh5YVVEMWY?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxOU1ZEdF9paGtTTklpMG03RlhtX2U4dFpJN0JuWDlqZkREaUstck95LXFHSWdNYm5mYTB6dUozR0pSY0M3NVpkNEpBTkwzdjhsNGpSUTlPdGp1Tm9HRjNjM2ZRZTNub25GbXpES2dvdEpkLWhfeG9uakhvd2JlaFlPa1lRaGFBQkNmQXZ0WkJzUnJjVG5ndmFoM1ZZT0ZLRnJ2T1UwblRJMlNmbFVoenNUZHpyWElINHBP?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQLU5oTGk2T2ZjMVl1SmdTYnUwZGY1bWZxcDFvNjdXZ09WNU9RX1dpV21TV24wZ1kxLVprZ2VUNWdneUhQSk14U2tZa1p3SU0xemNrRmlDUUN4QVI5VWNDLXlzX3NvOHFZM3EzT3BVTjlkV21Yd3JHX3BjY1RXNGJ1d3BQdmVSZ2Z3NnRfX0llSVpibG9VSUpJNVdkclNhWnRqZnR4V0RmZHgxOEQwMFRtY2VTTzA3Rm1adEw0bE92MkFTMjB5UTdNd3pBdXlFVmM?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQakVYa1c4Qi1oRGpDdHpUU3c5enB3cUg0dTVTVlNPNGFKMnFvbmRoUmtXRmpRTWpsZUROVlA0Skc4d3RsUGd0YnBUamE3ZkJhYVBJNEd1bUJDUzhYYkpXWTVUMGQ5eHZPQmxYaWpSa3Z1OU9aTjZEdWM1VXpSZ1FNVTFrOGxWQzZkcm14dmtQU2JvQkZPYXA0ZHdJTzFNcXZLWkxmUWpnV3p0em42ZzdNWg?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPcWtVS2Jpckh1NDZ0Q01FNWpHMHhpOHVkWm5kODFXOEZubTV2MHpheFRtVjN5UkRTZG5KM1JLLTdKemhMRHNBczZKNzZvbkJuUWFQVkl0UW5OSWdYZDRhVVByVHA3WU9EdHd1NHQ4dVdHbGEtVHlSTEI2SlloZUh6ejNidXFDMUsxMzNwMFhCUDFsTE1IeVE2MWNrU01kZW51OUJ4ZTRwWWp2cnNhb1pUZjlIcnI5M2hyaVVKZW5lcGY?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxOajkwMm5RTTllcktibHdYMVRrSF9ZdWN3WWVmRU5wcmZSNlNaQXVNWmxJcW1WLU81QVBwQ1dCXzZuZWpJeC1HMmtmUjFGWC14azU2bWVNeXNWUkd3Qnh6Q1cweGdtYkRHdENpLTRYUXB5YmNWbEpNd3RqVHltWGhYZUZ1MkY3c21xWGpJa3E4Ri1qYlZKZmFPQ2ZNNmNIRGVDOFh3Q0VwX0Y4eXBkUklib0paMWRLWDluWE9sYkNDTEw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
