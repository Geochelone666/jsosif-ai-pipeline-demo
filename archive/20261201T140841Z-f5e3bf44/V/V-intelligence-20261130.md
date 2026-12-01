# V Intelligence Report

- ticker: **V**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/V/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/V/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:39:04.173062+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 19, 'rule': 4, 'ai': 11, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/V** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 19 unique headlines; 8 named publishers; 0 exact duplicates; 19 HTTPS source links; largest publisher share 36.84%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 428.7500 |
| Return 1D (%) | -0.1886 |
| Return 1W (%) | 4.7264 |
| Return 1M (%) | 3.8574 |
| Return YTD (%) | 23.2138 |
| Return 1Y (%) | 29.2079 |
| Annualized volatility (%) | 23.2944 |
| Beta vs SPY | 0.3259 |
| Max drawdown (%) | -17.1805 |
| Sharpe (rf=0) | 1.2773 |
| Downside deviation (rf=0, %) | 14.4306 |
| Sortino (rf=0) | 2.0619 |
| Historical VaR 95% (1D, %) | 1.8438 |
| Historical ES 95% (1D, %) | 2.9273 |
| Correlation vs SPY | 0.2102 |
| Tracking error vs SPY (%) | 24.9251 |
| P/E (trailing) | 34.66 |
| P/B | 22.28 |
| EV/EBITDA | 24.96 |
| Revenue growth (%) | 13.20 |
| Forward P/E (estimate) | 24.92 |
| Gross margin (%) | 97.68 |
| Operating margin (%) | 66.31 |
| Return on equity (%) | 63.51 |
| Free cash flow yield (%) | 2.63 |
| MA50 | 399.0938 |
| Close vs MA50 (%) | 7.4309 |
| MA200 | 350.3528 |
| Close vs MA200 (%) | 22.3766 |
| RSI (14, Wilder) | 61.3300 |
| MACD (12,26) | 5.4012 |
| MACD signal (9) | 5.6937 |
| MACD histogram | -0.2925 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'V': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 428.7500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.1886 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.7264 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.8574 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 23.2138 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 29.2079 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 23.2944 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.4306 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.0619 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8438 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9273 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2102 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.9251 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3259 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.1805 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2773 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.9154 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.6780 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.3070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 63.5070 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.6334 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.6640 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 61.3300 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2925 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 7.4309 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 22.3766 -> Clearly above the moving-average trend level.

## TAILWINDS

### Visa (NYSE:V) Stock Price Up 2% - Still a Buy?
- Summary: Visa (NYSE:V) Stock Price Up 2% - Still a Buy?
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNb0txc0pfOU9wa0Rrd3hxbXJmSHA5dExXR0RpcGs4N3p1NkREX2taSDU5YW5WbUczU3lqVjB5aTNreWlTR0Noc1o2c2VMalM2T2wzTVlMLWRrajgwU2FzY19STUpSV1NRZHkxR1ZGV2hJMkJlOTF4bkdpbklPSHp0bXAtOTNhSE8ydnpmckRJSVM0VXc3MEhtMHlrZWpaWVJyUUE?oc=5>

### Visa Inc. $V Stock Holdings Raised by Empowered Funds LLC
- Summary: Empowered Funds LLC increased Visa holdings.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxNcWU5T0lTdGdiSVlsV3FhVWR1ejZjQjFmclhmU29UU0dDSHkyLU92RXU3TVltTGZZbm1iZDlIc3hpNUV2ZUNIZy1xM2dvZkRfaFFkNzZEcFhDZzJFUUY3M1pEVVlBWXhUTlMwMU9DNjhXWGlRUUdPT0U4Y3VOaUU4aUUzczAtV0NSalBRNXBpX0Mza00zcWpoajVaYTZzX29uRkVTcVNNUjRZY3h2ZTZXdEpRdWVyaFk?oc=5>

### Visa Stock: Is V Outperforming the Financial Sector?
- Summary: Visa's stock performance compared to the broader financial sector, highlighting potential outperformance.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNREpMdm5CMEhycHdyNmRlcjE3TE5UTmRBX2FmbjFCU1dvN0VvN1ZhS3Z1cXp0Mmc2MkxLcTU1YUVvcGpuOWNkVTJqOXNFRUZFNThGNm9zMF9qUHQyRURZb0hfaV9XUTZEdmhJSTBtTzUtVHNOQmQ5Si1oVjN6UWV4Ul9wUVppeEVDTURBQm8tMzBRR2FQQzgyRlVn?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Visa Inc. $V Stock: Caprock Group LLC Reduces Stake
- Summary: Visa Inc. $V Stock: Caprock Group LLC Reduces Stake
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOUUJVZ0M3cjl5eTY0S3lHUUZBNXVHMlF0WUdDQ0JsQ1E3dHJkWHgyb1VLNFNhRHB2b3JVUFhfQ1hWZ0xJNlRpWHBmLXRTV1lvLUtCTklyN0xad2NaZzZfY0dCTEg5UjZ0TDd6elNDdWgwSExabkYzR0FwX2lQbVl3bEQ1N2YtakU1N2tyMG8ySHR4MWpZTlFXeGZiSUdzaEQ0TFVCNlFTbkQ5MkxLOWc?oc=5>

### Visa Inc. $V Stock: Unisphere Establishment Cuts Stake
- Summary: Visa Inc. $V Stock: Unisphere Establishment Cuts Stake
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQSmc0VldVOUdLMEdrTGIzaE5FQzd4T25hQ3d3dUdYVENjUFdHNEJBSTcyY19kSGUyM2xGcV9VblFKamVoa2Rsb05tVVZBTVg1a3NVLU1hMTVPVFNyNTZlUVYzcGZ4VGNNWmFSN0xob3g3X0N4aG5FQjBPU2JicjAtR1p5bTlSU2xEZGNIa19IbEFERGh6NTktS1V2S0c1UkxzM05WUk5SRlV5eE40azdCRl93?oc=5>

### Visa Inc. $V Stock Purchased by Toronto Dominion Bank
- Summary: Visa Inc. $V Stock Purchased by Toronto Dominion Bank
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQVjdVTTNkdlhLYklHSjlGT19ubTAzUk9tMHZZell6aUt6WHh0MEJBdThsWjE4SzE1ZG5Lc1hpcV9WR0hhN0FsZkZQZTgwN0NQelA0SmNQeTBKMEpqYjBQZEN4SGc1eDVuejMxd0l6X1JjUjZMTnJsZ0pRMFBOaDR5X2tfXzlhZFlaeFZYOGJhSDl2TnlQTlJIOS0tb0RxU3Rqb0pIZVdESlpMNzlTbnRKZFh3?oc=5>

### Visa (V) Stock May Be 15% Undervalued After Swipe Fee Delay
- Summary: Visa’s stock may be undervalued due to a delay in swipe fee implementation, potentially affecting investor perception.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxPNzRKVWJlZDl6aDM3dHFBQ05oanJ2QURnR25lUDh1RVdUZGlwTUR1OVU5SEd5bUFEU0pCVDg3NGZ2azRoUzRBOHEycWlZa1Ftam95NmMwWnE4S0J2cWY1ajd5SEJtM2tGTS1YcW90VjNtMlNTWlFSa3NPVEFXNExiRU9WSHNCNzIzb01YTQ?oc=5>

### Visa Has Huge, Unusual Call Options Activity - Will a Rate Hike Spoil Christmas or Is V Stock Too Cheap?
- Summary: Visa’s call option volume spikes, raising questions about future price moves amid potential rate hikes.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxNeWhSM1ZKU3pkbUYyYXZvSDRIa0liYy1ZMUFIQU1jX0pZNnlodDlrQ3hLTEotRXRpdnFuRnFIZXg3ZXBIVVVsWW90bXRQNVRDWUkzVjVuN2tITldJRTJDTUJ3dzRBaUhrVGpQUXVMclJERGFsT2lLeWhKZFZJbWtRTnU0eWtOdHNrdm8xVVlxV01xcHNMWjhkU0h3NzZ2QTVUVjVxdGtNQ2t3NGZGUEZmcVlkVU5lVFBmYmFkSnNsaUlobjgxVGxDZTFDTzJxeWgzRjlGeTZlVDNMcXJE?oc=5>

### Visa (NYSE:V) Puts Capital Efficiency In The Spotlight. What's Next?
- Summary: Visa highlights capital efficiency, hints future actions.
- Date: 2026-11-27 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPX2QycHJ6VzZVektBaXVkTHMwczU3b1NLbW5veWwwZkpYNUkyOVdmX2xuUy10Vy1ickxiTnFvR3RRNndxQ0p3WUFZeXZTZUl4dFEwQXFjdENaR2IzRlFKRjRoSHJmNkpJdFYyMDFrVkluN3BHSkpzd1MwUWJuc2NraGNCNXpmX2pabmprMGVhVUZrNmIwTUIxWGFnMklnVDl4VHZiNHRwcmdPRW8?oc=5>

### Visa (V) Stock Price Prediction: Visa holds above short-term trend support as analysts keep nudging targets higher
- Summary: Analysts raise Visa price targets, suggesting bullish outlook amid strong short-term support.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOMXVuanhLREh5dEdlYjNUTHp4b0VsUnZyTmlHSW5hSTRGREZvTk9kdXBITkl4SERERFZDOFB1VXByRWlHbDc2djItM24xMWUyRDdiM2kwTWNiZnY3QUlGU2NyeWRxekN2NUY3Q0dmUFBycVpyLVpNd25tWDNwRnNJSG40eXN0dHJ5VzVZLVpSam5nTk1k?oc=5>

### Visa (V) Up 5.9% Since Last Earnings Report: Can It Continue?
- Summary: Visa shares rose 5.9% post-earnings, questioning sustainability of gains.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxNVFY0VTdGbERtRDFtSHhqZlVmNXhmUlY2VDZ4UEJaOVU3RWJGU3VYbXV2bWpEdXFCUGdBUWtod05DQ0RvMmxwTzlPZmlQN1g4aUxiOXFHMlB0OTJ0M1U2QmV3SGVkZFpKR0JKXzAxaTJRQlNPU1ktZUpqV0dzeHd6UndlRmd4OW5o?oc=5>

### Visa Inc. $V Stock Position Cut by Anomaly Capital Management LP
- Summary: Anomaly Capital reduced its Visa holdings, indicating a potential shift in investor sentiment.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPOFNhdTdFRjI4VWFLV1djV1J3NEJDdHVGQ3NxT1FjanI0SVJtYVduR3MzRGQ5OEZlVnE5TEFGV0d1SDNLVnN5LWdkQmpSMWpsTGdDWGwtc0l1eXMxNC1CSkVXRXVwR1ltTEhHeWJMcHhITXJlNTVwaDRkMWhMNHNOa043NVBvSVp3QmFIYVlnT1oxSi02ZTFtWTRjaTNVZzRURV9hbnlDcFFpU3dYT0VPYlAwLUI1U1dCUzdTZHRJRUg?oc=5>

### Visa (V) Stock Price Prediction: Visa holds above key moving averages as analysts turn more constructive
- Summary: Analysts remain constructive, noting Visa's price above key moving averages.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQa2k5RHN1aWt5a1Z3OFl3SlBCS3hfSDhEdWNVb2JzbkNHa0Z6eFQyWXkwd0JkVTFXQ18xZjBLZTZ4aW91eGVXckhzSm1QOW50WUJ0VEtDOXY3OXE3X19iTFRPeEFpekttV2k4MW5MOGNXanVodUdTZnI4RkNTNm15d19YTlZWZWw3dG9nWWJicFRmNUszTVNSQg?oc=5>

### Visa (V) Stock Price Prediction: Visa holds above short-term averages as analyst targets stay constructive
- Summary: Visa's price stays above short-term averages, with analysts maintaining constructive targets.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPUXVNRWtoWF94QTQ0dTF4UFg3cjhGeGluczlYWXctdEJIZnUtRHBmVXVuX3BUbHVBcFBSN3l2eWNnSDNvd29DRHQxcnY3bzZBOGVob1pvclc2QUxBY3N6VmNPbmpENUlveFk3R1VhSjFDOHVXQ1dDdDA0YkdHTS0tNGRtb0FhSFpwYVg2anBWN3F1b0xmUi00Qw?oc=5>

## RISKS

### Is Visa Stock Increasing Your Market Risk?
- Summary: Analysis suggests Visa’s stock may add volatility to a portfolio.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNb2RoR25icm1sZHA2RzhoMWVGRkJYUHY5bE9GSG5sRS1YajBrNmdJUHN1czNVa0E3LWxzbVRRb1VGZUU5Y2Z3V3pxd2VkeGVRYXBZOVQ2LWtDQUh3Tzd6M3VQSUZOTnRvWm9hNE5fQVVJU2VfbGM1cWhDR1dIdnRnYW5veGJyWjdycmRVN1dlcUpSOE16MjYwZkozcUNrVU9pWXFV?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **V** | **34.66** | **22.28** | **24.96** | **13.20** | **796,808,577,024.00 USD** | **29.21** |
| MA | 34.76 | 85.79 | 25.70 | 14.00 | 578,678,751,232.00 USD | 21.34 |
| PYPL | 11.30 | 2.54 | 8.14 | 2.00 | 49,170,817,024.00 USD | -4.80 |
| AXP | 17.78 | 5.92 | N/A | 11.30 | 211,679,854,592.00 USD | -12.56 |

Peers fetched as_of: 2026-11-30; V reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-01-26 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-05
- Revenue (latest available single quarter): 5,840,000,000.00 USD; period 2019-04-01/2019-06-30; fiscal year/reporting period 2019/Q3
- Net income (latest available single quarter): 5,628,000,000.00 USD; period 2026-04-01/2026-06-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1403161/000140316126000134/v-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiogFBVV95cUxNb0txc0pfOU9wa0Rrd3hxbXJmSHA5dExXR0RpcGs4N3p1NkREX2taSDU5YW5WbUczU3lqVjB5aTNreWlTR0Noc1o2c2VMalM2T2wzTVlMLWRrajgwU2FzY19STUpSV1NRZHkxR1ZGV2hJMkJlOTF4bkdpbklPSHp0bXAtOTNhSE8ydnpmckRJSVM0VXc3MEhtMHlrZWpaWVJyUUE?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxNcWU5T0lTdGdiSVlsV3FhVWR1ejZjQjFmclhmU29UU0dDSHkyLU92RXU3TVltTGZZbm1iZDlIc3hpNUV2ZUNIZy1xM2dvZkRfaFFkNzZEcFhDZzJFUUY3M1pEVVlBWXhUTlMwMU9DNjhXWGlRUUdPT0U4Y3VOaUU4aUUzczAtV0NSalBRNXBpX0Mza00zcWpoajVaYTZzX29uRkVTcVNNUjRZY3h2ZTZXdEpRdWVyaFk?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNREpMdm5CMEhycHdyNmRlcjE3TE5UTmRBX2FmbjFCU1dvN0VvN1ZhS3Z1cXp0Mmc2MkxLcTU1YUVvcGpuOWNkVTJqOXNFRUZFNThGNm9zMF9qUHQyRURZb0hfaV9XUTZEdmhJSTBtTzUtVHNOQmQ5Si1oVjN6UWV4Ul9wUVppeEVDTURBQm8tMzBRR2FQQzgyRlVn?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOUUJVZ0M3cjl5eTY0S3lHUUZBNXVHMlF0WUdDQ0JsQ1E3dHJkWHgyb1VLNFNhRHB2b3JVUFhfQ1hWZ0xJNlRpWHBmLXRTV1lvLUtCTklyN0xad2NaZzZfY0dCTEg5UjZ0TDd6elNDdWgwSExabkYzR0FwX2lQbVl3bEQ1N2YtakU1N2tyMG8ySHR4MWpZTlFXeGZiSUdzaEQ0TFVCNlFTbkQ5MkxLOWc?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQSmc0VldVOUdLMEdrTGIzaE5FQzd4T25hQ3d3dUdYVENjUFdHNEJBSTcyY19kSGUyM2xGcV9VblFKamVoa2Rsb05tVVZBTVg1a3NVLU1hMTVPVFNyNTZlUVYzcGZ4VGNNWmFSN0xob3g3X0N4aG5FQjBPU2JicjAtR1p5bTlSU2xEZGNIa19IbEFERGh6NTktS1V2S0c1UkxzM05WUk5SRlV5eE40azdCRl93?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQVjdVTTNkdlhLYklHSjlGT19ubTAzUk9tMHZZell6aUt6WHh0MEJBdThsWjE4SzE1ZG5Lc1hpcV9WR0hhN0FsZkZQZTgwN0NQelA0SmNQeTBKMEpqYjBQZEN4SGc1eDVuejMxd0l6X1JjUjZMTnJsZ0pRMFBOaDR5X2tfXzlhZFlaeFZYOGJhSDl2TnlQTlJIOS0tb0RxU3Rqb0pIZVdESlpMNzlTbnRKZFh3?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxPNzRKVWJlZDl6aDM3dHFBQ05oanJ2QURnR25lUDh1RVdUZGlwTUR1OVU5SEd5bUFEU0pCVDg3NGZ2azRoUzRBOHEycWlZa1Ftam95NmMwWnE4S0J2cWY1ajd5SEJtM2tGTS1YcW90VjNtMlNTWlFSa3NPVEFXNExiRU9WSHNCNzIzb01YTQ?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxNeWhSM1ZKU3pkbUYyYXZvSDRIa0liYy1ZMUFIQU1jX0pZNnlodDlrQ3hLTEotRXRpdnFuRnFIZXg3ZXBIVVVsWW90bXRQNVRDWUkzVjVuN2tITldJRTJDTUJ3dzRBaUhrVGpQUXVMclJERGFsT2lLeWhKZFZJbWtRTnU0eWtOdHNrdm8xVVlxV01xcHNMWjhkU0h3NzZ2QTVUVjVxdGtNQ2t3NGZGUEZmcVlkVU5lVFBmYmFkSnNsaUlobjgxVGxDZTFDTzJxeWgzRjlGeTZlVDNMcXJE?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPX2QycHJ6VzZVektBaXVkTHMwczU3b1NLbW5veWwwZkpYNUkyOVdmX2xuUy10Vy1ickxiTnFvR3RRNndxQ0p3WUFZeXZTZUl4dFEwQXFjdENaR2IzRlFKRjRoSHJmNkpJdFYyMDFrVkluN3BHSkpzd1MwUWJuc2NraGNCNXpmX2pabmprMGVhVUZrNmIwTUIxWGFnMklnVDl4VHZiNHRwcmdPRW8?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOMXVuanhLREh5dEdlYjNUTHp4b0VsUnZyTmlHSW5hSTRGREZvTk9kdXBITkl4SERERFZDOFB1VXByRWlHbDc2djItM24xMWUyRDdiM2kwTWNiZnY3QUlGU2NyeWRxekN2NUY3Q0dmUFBycVpyLVpNd25tWDNwRnNJSG40eXN0dHJ5VzVZLVpSam5nTk1k?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxNVFY0VTdGbERtRDFtSHhqZlVmNXhmUlY2VDZ4UEJaOVU3RWJGU3VYbXV2bWpEdXFCUGdBUWtod05DQ0RvMmxwTzlPZmlQN1g4aUxiOXFHMlB0OTJ0M1U2QmV3SGVkZFpKR0JKXzAxaTJRQlNPU1ktZUpqV0dzeHd6UndlRmd4OW5o?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPOFNhdTdFRjI4VWFLV1djV1J3NEJDdHVGQ3NxT1FjanI0SVJtYVduR3MzRGQ5OEZlVnE5TEFGV0d1SDNLVnN5LWdkQmpSMWpsTGdDWGwtc0l1eXMxNC1CSkVXRXVwR1ltTEhHeWJMcHhITXJlNTVwaDRkMWhMNHNOa043NVBvSVp3QmFIYVlnT1oxSi02ZTFtWTRjaTNVZzRURV9hbnlDcFFpU3dYT0VPYlAwLUI1U1dCUzdTZHRJRUg?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQa2k5RHN1aWt5a1Z3OFl3SlBCS3hfSDhEdWNVb2JzbkNHa0Z6eFQyWXkwd0JkVTFXQ18xZjBLZTZ4aW91eGVXckhzSm1QOW50WUJ0VEtDOXY3OXE3X19iTFRPeEFpekttV2k4MW5MOGNXanVodUdTZnI4RkNTNm15d19YTlZWZWw3dG9nWWJicFRmNUszTVNSQg?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPUXVNRWtoWF94QTQ0dTF4UFg3cjhGeGluczlYWXctdEJIZnUtRHBmVXVuX3BUbHVBcFBSN3l2eWNnSDNvd29DRHQxcnY3bzZBOGVob1pvclc2QUxBY3N6VmNPbmpENUlveFk3R1VhSjFDOHVXQ1dDdDA0YkdHTS0tNGRtb0FhSFpwYVg2anBWN3F1b0xmUi00Qw?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNb2RoR25icm1sZHA2RzhoMWVGRkJYUHY5bE9GSG5sRS1YajBrNmdJUHN1czNVa0E3LWxzbVRRb1VGZUU5Y2Z3V3pxd2VkeGVRYXBZOVQ2LWtDQUh3Tzd6M3VQSUZOTnRvWm9hNE5fQVVJU2VfbGM1cWhDR1dIdnRnYW5veGJyWjdycmRVN1dlcUpSOE16MjYwZkozcUNrVU9pWXFV?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
