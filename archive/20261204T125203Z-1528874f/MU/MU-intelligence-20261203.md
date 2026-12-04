# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T12:52:12.067203+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 13, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 10 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 761.1000 |
| Return 1D (%) | 5.7803 |
| Return 1W (%) | 26.5863 |
| Return 1M (%) | -10.9929 |
| Return YTD (%) | 166.8641 |
| Return 1Y (%) | 225.4033 |
| Annualized volatility (%) | 88.1786 |
| Beta vs SPY | 3.4984 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.7811 |
| Downside deviation (rf=0, %) | 54.7808 |
| Sortino (rf=0) | 2.8670 |
| Historical VaR 95% (1D, %) | 7.6794 |
| Historical ES 95% (1D, %) | 10.8712 |
| Correlation vs SPY | 0.5956 |
| Tracking error vs SPY (%) | 80.1486 |
| P/E (trailing) | 9.68 |
| P/B | 6.22 |
| EV/EBITDA | 7.56 |
| Revenue growth (%) | 379.30 |
| Forward P/E (estimate) | 3.73 |
| Gross margin (%) | 80.72 |
| Operating margin (%) | 74.59 |
| Return on equity (%) | 88.26 |
| Free cash flow yield (%) | 3.37 |
| MA50 | 862.3149 |
| Close vs MA50 (%) | -11.7376 |
| MA200 | 783.7731 |
| Close vs MA200 (%) | -2.8928 |
| RSI (14, Wilder) | 50.8079 |
| MACD (12,26) | -41.4387 |
| MACD signal (9) | -56.9992 |
| MACD histogram | 15.5605 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 761.1000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 5.7803 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 26.5863 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -10.9929 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 166.8641 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 225.4033 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 88.1786 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 54.7808 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.8670 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6794 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8712 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5956 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.1486 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.4984 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.7811 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.7330 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 80.7160 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 74.5860 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 88.2600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.3735 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 9.6795 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.8079 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 15.5605 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -11.7376 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.8928 -> Slightly below the moving-average trend level.

## TAILWINDS

### Micron Technology (NASDAQ:MU) Stock: 7% Gain Follows Goldman Sachs Upgrade, With 75% of 2027 HBM Capacity Sold
- Summary: Micron Technology (NASDAQ:MU) Stock: 7% Gain Follows Goldman Sachs Upgrade, With 75% of 2027 HBM Capacity Sold
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxPMFZseUQwQXdJVzA2c0oxSzF1M0Zlc3hnUDBLbXRjTWpTckhtS25RalNqNERLdjFUVS1KMmNIbHNBeUFzS296ZUtQdzJCQTRORTZTMWxna2lLb216eDNVNi1neXpDWWlRc3ZBVEVfVm5hZUFva0lQRGQ4TVByUEQ2cTljM1J5RnBraDBKemFER0JSdkRXRlBhLUwxYlVzRHpXbV9qbHdPNGJNMjdGX0pXN2R5MHZnYzd4bjI3SkdFTTRmbG1IdE4xOGllWURpbU5EaFFDSzhGSG9uUQ?oc=5>

### Micron Stock Surges Again Tuesday: What's Going On?
- Summary: MU shares surged, reflecting positive market sentiment.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPSUZqUTd0RnVFZ2JDNkFraXVJMTZvZHdBRHR1ZzhCalVUaEJpZmpudm9vWF9QRElSdDFoSVNNS01UT0I4Rjg5Q015LTdLMDZvTG0xS3NmQVlEZ2xtak1wWkVFeUM5cEM0eHlRbjE0RDN1X0kzSDI3NlAyYXFVMHFBSXc5SmJKeEJlbDh0T2xYYWFaSWZuOXMwTEIyUlN6RUQzUWdv?oc=5>

### Micron Just Gained 16% in a Week. Will MU Stock Hit $500 or $1,000 First?
- Summary: Micron's share price rose 16% over a week, indicating strong short‑term momentum.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxPT3pXSzBNbks0MU9YclVIcEZfXzF3YXl5NWFYRFpsRDltZElyanBvZ2dMZnZwQXJEbWl6eHg2aklXRXgxeF9xVUpqWkllVUt6cV9lNDB0MUtvQUdnNTNWNnJscDJ5bFBsY0ZfVVQ4ZndsNmJhdml1LXJXZWxZcGFhQ2ROcE9qaVJ3RlhtOGcyWWpQamFrX2s3RWxYUks2eEFmQTFocTlYTFFuTi1wWkJqbw?oc=5>

### Micron’s Bumper Memory Demand Lifts the Stock. How Long the CEO Sees the Boom Lasting.
- Summary: Strong memory demand boosts stock; CEO projects sustained boom.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE92djdrWlRjRWFReng5bEo3T3JvU3Jrb25LdTA5YVJLNnFHSGhQYmVGWG4wOHVZVUxkalN1c3hwVFpVQlJuQ3ZueDFoOGJXZkFpZ0xPMFpWM2hyT1NKbEU1WUFLMXltZVNZcGhkZ0hNYk81N0V4Yy1SUE5hT0dXdEk?oc=5>

### Micron (MU): Is Wall Street Underestimating the AI Memory Supercycle?
- Summary: Speculation that AI memory demand could boost Micron’s growth.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNc0RPTmo0VjUxSkM1MnhUVFprT3N3cWxqcXg3NVdUdEExVXYtTUZNT3Z5ZjFDWjFQT24xbnNsanRPYm1PYU1yZnlnd044a1BLbEN2dXVIMFFLOERjSFlFazVMb0RXWHVzY2RZQWlXdjBUWTFWZTFvc0ZLZEhHa3huRy1XX3ItZ2NnYjhaa2FPN1NnX21RM0JxdUw2aUZPZEV6UnFV?oc=5>

### Micron vs. Sandisk: The AI Memory Boom Is Big Enough for Both. Here's the Better Buy.
- Summary: Analyst recommends Micron over Sandisk amid AI memory boom.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxOUXdBRjFPMTlLcDdUbjMtRWhKSkY5VkdhZXJGRTUxMi0zOXRpMlg5d1pVbDZiYzUxZXlIeFV1TU1VMFVOMjJHODhndE1zUm1YYkFMODhQN2lTalhLNXlMNHJLWWtoeEtJVHhmcUE5ZkE0ZTZ6Z0dlNkpuLTRjUHpmZk03SUwzWU0xUzBzamNLRDFxQUk3dkozQnAxVWhxQ2pDWmtYejQwb2N3d3RuajNELTdsVk5lTXhBZG1LcWpHLTE?oc=5>

### Micron (MU) Stock Gets Fair Value Trim As Analysts Split On AI Memory Demand
- Summary: Analysts debate AI memory demand, leading to a fair value trim for Micron shares.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNWTN1X1gzZk5ibDVrX3BNWEtuaEpWaFBBWnNkTE5DLWpPd2pKR3k5ZjVNWjFzOWpqcm0yOGxnUTBIZklYSXdIRldnbjZZdkhFalJWSDFGWHB2WDREaW1kT2xtdERJTThxcFhXOVIyMHhiRlIwekhSSk1pOHNzX3VtcE4wYzdoUVJ2MnVpUGtYUUlucFJt?oc=5>

### Micron Stock Gained More Than 20% in 3 Trading Days. History Says What Usually Comes Next.
- Summary: Micron shares surged over 20% in three days, prompting speculation on future performance.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxOaS1YY3FQXzBMZTlzUndoUDZseFZ5M24zSEQ2N0I1bGs4RVROS1B6UHJjbWM2a3dUbC02TmVjZjJPMzJQNFNIdVZGclFvVlRmZU53bWZzdno5Um5JdDFyLWRHZmdINkI0UlBsV05XUC1OVUQ4SGxpSGJ3SGFES1dOZlg1TXZkSFBVUVpPSUpGUDBybElzUHZuQW1lbldBNlpnUmNmT2tzYjF2dndwQjRrVC1SRl9hajlycHg3dXo5dFZiS056TGdkbXZR?oc=5>

## HEADWINDS

### China Is Claiming More of the Memory Market. What That Means for Micron Stock.
- Summary: China's increased market share poses competitive pressure on Micron.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPQTE2OVctNTRHTUQzOFF6c1BycngxbTlzNGpUVFRtQmhjUVhXZWp5eHVVNWRTbUE2ODZVZ3ZjVEdIT1RqNmFVenRTQW5yS3lYS2tjdE11QmZQa3JFWjJENWRsWkFwLWJkT3o3TG5DZTZZYzF2N18yNmtoZ2w3TjhwM0NXby1MUQ?oc=5>

### Micron Falls 24% in Three Months: Why Investors Should Hold MU Stock
- Summary: Stock decline signals potential downside risk.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNeTBwRnFGQ3JUWmIzaFpGcWdHRXRscEVCOTdUWHNaN3NsMDlsWi1YckZLdFRPWTBsV3Rod0FDZTg0YVFXT0tEdzJUbnJOTzFYYVhNQTM5M2FhYzJ4cFdCSk14T2hiY1IycmJRX3B1Y0ZrRVdaYzhmdlVRX0owTXNZNk5CV2lCWG5jeFlSNGxaN3A5SXlWQUl4aA?oc=5>

### Micron Stock Has a New Skeptic on Wall Street
- Summary: New Wall Street skeptic raises concerns about Micron.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPT0tONVdRaWxURTdvcGRrZldlTXV1R1NuY1doSWNlZGg5VVdBWU9wU0Z4RFVGMExZTzV6YkZrbzU1c19GV1RKMVY3My14MDc2OFowTFZ2Z2dlZzFSLWxqMTJWMlBycHRzQ3J2NC1FdFNMTnotLS1FTS1iOV9CbV9tVXM4Rm5sY1dnY090TGZCWEZiWXNpbWZHUTV3QU1sZw?oc=5>

## CATALYSTS

### Attention Micron Stock Fans: Mark Your Calendars for December 9. A Massive $35 Billion Catalyst Is About to Kick In.
- Summary: Upcoming event expected to significantly impact valuation.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxNSDZnNHNwT0RSVk9BaHJlU3doX0dOcVNhRU5tWC13SHdpYjJSNmR6UVV2eHFseW11alhiNWhZRjVqZWtHdzA0aGdncE8wdlVBbHdudWt4MFJ4eGJHR0hpVFpkUzMwNHhDdG5PVTlrc3U1OTdlVXRsaHVLZ1BqVGN0VXJyc29lcmphd3VURUd2OWo0RjJYUzBjZ2NKMnlZbEFEcGNPa2VKSVZsemVDWlZibk13MDZ3YkNwV2ZRTG93MTNuQ2dyZ1hYZTVTTnp6TXRYUGxxLThrcjAyaHBMTWc2SVFaOWVmQnZUSEFsNw?oc=5>

### Micron: A P/E Of 4x And Strong Guidance Make It A Strong Buy (NASDAQ:MU)
- Summary: Strong guidance and low P/E suggest bullish outlook.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOdDJ5Mlp5clF6X0pNUXp4cE5uOGNWc0xadVlmajA0LTdFNnZMX3lVbXE4MjdNV0JCV05wN01iNnROSEx5aXBrN0RQcnRzRkppU0Q2U3g2V1hRbWl5djM3TTY1WFkzTDFEZXBBaXVjVmQ1RGhldTN1enAzeWhJbGFhbnp5U3dVenZDMTd6U2czMlJlTDRES2pjLUdha0hRR0lE?oc=5>

### Micron: A 17% Cash Flow Yield, With Earnings Up Next (NASDAQ:MU)
- Summary: Micron reports a 17% cash flow yield and upcoming earnings, indicating financial strength.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNdFFUNGlRSTVQX0dqRjU1Z2YxazB5aWxZYkZhaG5KWl9LTThESHlPRENtVWdRbkgzMFp1SUJwMmxEOUU1ZkwwaFVCQ29GT25kVmZ2a21rRG80QkhLTzhDcGljTkc2bnE3bGhBZWp6ZE0wV0gwR0JVUkZEd3lpV2VOS3RaU1FuSmtnRzAweGVERC1qTWlXZUtxSC1NYl9IUkE?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **9.68** | **6.22** | **7.56** | **379.30** | **863,798,427,648.00 USD** | **225.40** |
| WDC | 11.37 | 13.19 | 19.50 | 55.50 | 123,444,322,304.00 USD | 112.35 |
| STX | 30.50 | 38.70 | 23.00 | 61.00 | 133,533,401,088.00 USD | 126.20 |
| NXPI | 22.57 | 5.98 | 14.80 | 19.30 | 72,293,842,944.00 USD | 28.27 |

Peers fetched as_of: 2026-12-03; MU reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-30
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-10-09
- Revenue (latest available single quarter): 8,440,000,000.00 USD; period 2018-06-01/2018-08-30; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 28,243,000,000.00 USD; period 2026-02-27/2026-05-28; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi2gFBVV95cUxPMFZseUQwQXdJVzA2c0oxSzF1M0Zlc3hnUDBLbXRjTWpTckhtS25RalNqNERLdjFUVS1KMmNIbHNBeUFzS296ZUtQdzJCQTRORTZTMWxna2lLb216eDNVNi1neXpDWWlRc3ZBVEVfVm5hZUFva0lQRGQ4TVByUEQ2cTljM1J5RnBraDBKemFER0JSdkRXRlBhLUwxYlVzRHpXbV9qbHdPNGJNMjdGX0pXN2R5MHZnYzd4bjI3SkdFTTRmbG1IdE4xOGllWURpbU5EaFFDSzhGSG9uUQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPSUZqUTd0RnVFZ2JDNkFraXVJMTZvZHdBRHR1ZzhCalVUaEJpZmpudm9vWF9QRElSdDFoSVNNS01UT0I4Rjg5Q015LTdLMDZvTG0xS3NmQVlEZ2xtak1wWkVFeUM5cEM0eHlRbjE0RDN1X0kzSDI3NlAyYXFVMHFBSXc5SmJKeEJlbDh0T2xYYWFaSWZuOXMwTEIyUlN6RUQzUWdv?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxPT3pXSzBNbks0MU9YclVIcEZfXzF3YXl5NWFYRFpsRDltZElyanBvZ2dMZnZwQXJEbWl6eHg2aklXRXgxeF9xVUpqWkllVUt6cV9lNDB0MUtvQUdnNTNWNnJscDJ5bFBsY0ZfVVQ4ZndsNmJhdml1LXJXZWxZcGFhQ2ROcE9qaVJ3RlhtOGcyWWpQamFrX2s3RWxYUks2eEFmQTFocTlYTFFuTi1wWkJqbw?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE92djdrWlRjRWFReng5bEo3T3JvU3Jrb25LdTA5YVJLNnFHSGhQYmVGWG4wOHVZVUxkalN1c3hwVFpVQlJuQ3ZueDFoOGJXZkFpZ0xPMFpWM2hyT1NKbEU1WUFLMXltZVNZcGhkZ0hNYk81N0V4Yy1SUE5hT0dXdEk?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNc0RPTmo0VjUxSkM1MnhUVFprT3N3cWxqcXg3NVdUdEExVXYtTUZNT3Z5ZjFDWjFQT24xbnNsanRPYm1PYU1yZnlnd044a1BLbEN2dXVIMFFLOERjSFlFazVMb0RXWHVzY2RZQWlXdjBUWTFWZTFvc0ZLZEhHa3huRy1XX3ItZ2NnYjhaa2FPN1NnX21RM0JxdUw2aUZPZEV6UnFV?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxOUXdBRjFPMTlLcDdUbjMtRWhKSkY5VkdhZXJGRTUxMi0zOXRpMlg5d1pVbDZiYzUxZXlIeFV1TU1VMFVOMjJHODhndE1zUm1YYkFMODhQN2lTalhLNXlMNHJLWWtoeEtJVHhmcUE5ZkE0ZTZ6Z0dlNkpuLTRjUHpmZk03SUwzWU0xUzBzamNLRDFxQUk3dkozQnAxVWhxQ2pDWmtYejQwb2N3d3RuajNELTdsVk5lTXhBZG1LcWpHLTE?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNWTN1X1gzZk5ibDVrX3BNWEtuaEpWaFBBWnNkTE5DLWpPd2pKR3k5ZjVNWjFzOWpqcm0yOGxnUTBIZklYSXdIRldnbjZZdkhFalJWSDFGWHB2WDREaW1kT2xtdERJTThxcFhXOVIyMHhiRlIwekhSSk1pOHNzX3VtcE4wYzdoUVJ2MnVpUGtYUUlucFJt?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxOaS1YY3FQXzBMZTlzUndoUDZseFZ5M24zSEQ2N0I1bGs4RVROS1B6UHJjbWM2a3dUbC02TmVjZjJPMzJQNFNIdVZGclFvVlRmZU53bWZzdno5Um5JdDFyLWRHZmdINkI0UlBsV05XUC1OVUQ4SGxpSGJ3SGFES1dOZlg1TXZkSFBVUVpPSUpGUDBybElzUHZuQW1lbldBNlpnUmNmT2tzYjF2dndwQjRrVC1SRl9hajlycHg3dXo5dFZiS056TGdkbXZR?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPQTE2OVctNTRHTUQzOFF6c1BycngxbTlzNGpUVFRtQmhjUVhXZWp5eHVVNWRTbUE2ODZVZ3ZjVEdIT1RqNmFVenRTQW5yS3lYS2tjdE11QmZQa3JFWjJENWRsWkFwLWJkT3o3TG5DZTZZYzF2N18yNmtoZ2w3TjhwM0NXby1MUQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNeTBwRnFGQ3JUWmIzaFpGcWdHRXRscEVCOTdUWHNaN3NsMDlsWi1YckZLdFRPWTBsV3Rod0FDZTg0YVFXT0tEdzJUbnJOTzFYYVhNQTM5M2FhYzJ4cFdCSk14T2hiY1IycmJRX3B1Y0ZrRVdaYzhmdlVRX0owTXNZNk5CV2lCWG5jeFlSNGxaN3A5SXlWQUl4aA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPT0tONVdRaWxURTdvcGRrZldlTXV1R1NuY1doSWNlZGg5VVdBWU9wU0Z4RFVGMExZTzV6YkZrbzU1c19GV1RKMVY3My14MDc2OFowTFZ2Z2dlZzFSLWxqMTJWMlBycHRzQ3J2NC1FdFNMTnotLS1FTS1iOV9CbV9tVXM4Rm5sY1dnY090TGZCWEZiWXNpbWZHUTV3QU1sZw?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxNSDZnNHNwT0RSVk9BaHJlU3doX0dOcVNhRU5tWC13SHdpYjJSNmR6UVV2eHFseW11alhiNWhZRjVqZWtHdzA0aGdncE8wdlVBbHdudWt4MFJ4eGJHR0hpVFpkUzMwNHhDdG5PVTlrc3U1OTdlVXRsaHVLZ1BqVGN0VXJyc29lcmphd3VURUd2OWo0RjJYUzBjZ2NKMnlZbEFEcGNPa2VKSVZsemVDWlZibk13MDZ3YkNwV2ZRTG93MTNuQ2dyZ1hYZTVTTnp6TXRYUGxxLThrcjAyaHBMTWc2SVFaOWVmQnZUSEFsNw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOdDJ5Mlp5clF6X0pNUXp4cE5uOGNWc0xadVlmajA0LTdFNnZMX3lVbXE4MjdNV0JCV05wN01iNnROSEx5aXBrN0RQcnRzRkppU0Q2U3g2V1hRbWl5djM3TTY1WFkzTDFEZXBBaXVjVmQ1RGhldTN1enAzeWhJbGFhbnp5U3dVenZDMTd6U2czMlJlTDRES2pjLUdha0hRR0lE?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNdFFUNGlRSTVQX0dqRjU1Z2YxazB5aWxZYkZhaG5KWl9LTThESHlPRENtVWdRbkgzMFp1SUJwMmxEOUU1ZkwwaFVCQ29GT25kVmZ2a21rRG80QkhLTzhDcGljTkc2bnE3bGhBZWp6ZE0wV0gwR0JVUkZEd3lpV2VOS3RaU1FuSmtnRzAweGVERC1qTWlXZUtxSC1NYl9IUkE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
