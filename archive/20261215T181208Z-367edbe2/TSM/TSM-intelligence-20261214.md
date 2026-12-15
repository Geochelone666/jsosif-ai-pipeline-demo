# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:14:56.216656+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 5, 'ai': 5, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 10 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-08

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 323.2000 |
| Return 1D (%) | -2.3476 |
| Return 1W (%) | -4.8690 |
| Return 1M (%) | -18.6902 |
| Return YTD (%) | 7.5243 |
| Return 1Y (%) | 11.8873 |
| Annualized volatility (%) | 46.8023 |
| Beta vs SPY | 2.3288 |
| Max drawdown (%) | -34.3948 |
| Sharpe (rf=0) | 0.5068 |
| Downside deviation (rf=0, %) | 32.3278 |
| Sortino (rf=0) | 0.7337 |
| Historical VaR 95% (1D, %) | 4.5118 |
| Historical ES 95% (1D, %) | 6.3861 |
| Correlation vs SPY | 0.7680 |
| Tracking error vs SPY (%) | 36.3207 |
| P/E (trailing) | 20.70 |
| P/B | 61.34 |
| EV/EBITDA | 2.92 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 13.64 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 392.9404 |
| Close vs MA50 (%) | -17.7483 |
| MA200 | 399.8746 |
| Close vs MA200 (%) | -19.1747 |
| RSI (14, Wilder) | 37.7108 |
| MACD (12,26) | -16.7593 |
| MACD signal (9) | -15.3514 |
| MACD histogram | -1.4078 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 323.2000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.3476 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.8690 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -18.6902 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 7.5243 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 11.8873 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 46.8023 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.3278 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.7337 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5118 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3861 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7680 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.3207 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.3288 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.3948 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5068 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 13.6389 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.6973 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 37.7108 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.4078 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -17.7483 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -19.1747 -> Clearly below the moving-average trend level.

## TAILWINDS

### TSMC Reportedly Plans 10% Price Hike As Chip Demand Tightens, Stock Ticks Higher Overnight
- Summary: TSMC Reportedly Plans 10% Price Hike As Chip Demand Tightens, Stock Ticks Higher Overnight
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPZXB4X3FLZkhKNFJWNUFoSnpMdTRJbDBPbEQyeDVhQ042UlRrUzg4QUhZSy1JTTNXMjdOcENMVFJhcWVsTERHc0ZDdF9xY2RRN1I4OTlHM3Q0M3ZzMFBRQjgyQklHWUh6c0M1TUNtVlFnTldoU3lBaW1aMmYzYVRQTVpwNlBHc3UwVFNZTExEN3NHWl9HUjAxdVhIWQ?oc=5>

### TSMC November Sales Jumps 64%, But Stock Keeps Sliding
- Summary: TSMC November Sales Jumps 64%, But Stock Keeps Sliding
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNdjd2OWw0dDBkVkNQbEtTX2JrSXVVMjhFQ1FqaldQZ2NkcHB6YmRfYy0ydHFUWFdBU0U2YllBcWI4c0ZKbkRzMmJrWGFzMlBmRTJISmU4eFFkcUtvOWJRNTlUMW5ZZlQzbndfUm95dGlpNWFsMWVzSmJoMVh1Y0Vyd1RaaGVyWWFfbHJYQm8wUFZCNUN2U1NaQg?oc=5>

## HEADWINDS

### TSMC Shares Fall 1.47% Premarket as November Revenue Declines - Taiwan Semiconductor (NYSE:TSM)
- Summary: TSMC Shares Fall 1.47% Premarket as November Revenue Declines - Taiwan Semiconductor (NYSE:TSM)
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQdWRBakl6TTlFQWlKcWh3b2U0WGhDZFNZSDB4cGZ5c3VzMHZrYzVZVHRzTTdvaGYxNS1JNkNvXzdlSFk1YWkyN1VKbmxxLU9vaVN0NGJZc3Y0VzJuZkdkVm1QVU9QNmVDb0tSSmE1QVl4Z2gzZEFRU1FZY3htMnlDSXFlUmYtM1R1TzVnQzdhT2xaRVJYUTY2Zm5Jc3VRcWJicVp4b1lnWk9xaE1X?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) Stock Trends in Pre-Market After Monthly Revenue Falls 4.3%
- Summary: Taiwan Semiconductor Manufacturing (TSM) Stock Trends in Pre-Market After Monthly Revenue Falls 4.3%
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxPbDJBN203Z2RMUUZmREZQX3ZmYUNRUS1scFdqdW81MmwxMlBDczRLSTVoZVRWTlZGYUxENjNRRkpYMjNKa2M1MUZLdU9jMGtoaVVibm5lZGdlUXZzWjMySG1DclBoeTdOVnMwRWdHbS1IeU5qR05haTlWQk5rdFhZdXBHb0kwWU9kdFI2cUVVUXBSd3duZFhaTnVIWXY4TTk2TlFySlhYWjhibElCeDItY1B0bF9IVWpqdVV6Q1Q4bE9zN1R3cEY1LTZXeXBVaG9RejdvcjN5cXZFUWxlTDhYUjFxR1NKQnh5WVZTYQ?oc=5>

### What's Going On With TSMC Stock Thursday? - Taiwan Semiconductor (NYSE:TSM)
- Summary: Discussion of recent market movements affecting TSMC stock, noting volatility and potential short-term risks.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPcHdILWZITG1IUXdPcXlDXzlTc3FzRktIV1ZCU2xCYnlwR1dSN3V4MkVOd1U4dld6Q0lyWnZxRVE5MHd4MjA3SWtKM29Da0N5T1gyQVBYMmk0OUlkRElVYUppeFlOSG9GZEFGMlRVUFQ0T24xTzd1WEFrUHNZeWNlLTNRZHNFekJQVjdpQWRtbGxZRjU1b2NjOGx2VlBnX1BmQlljNF9GRFB5Y1NwQkJ1STd5M0V4VGsxUXlj?oc=5>

### Taiwan Semiconductor Is Down 21% in Six Months Despite a Reported 10% Price Hike Plan. What Will It Take to Get TSM Stock Back to $400?
- Summary: TSM shares fell 21% over six months amid a 10% price hike plan, raising concerns about future recovery to $400.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwJBVV95cUxPRUZvOW9mRDR1bmRwNlRDUVcybWMwWEtIaE1KcGROV1lqUkVfYUF2aXFFcmdwUmlzdmN5WVAySzlEdGduVUZtVjY1Um1JWnlGZ2ZJRkQzc2xadVluVUFRNzVmQk5nMExybjBfVXdlX3VCR0ZPeUhVNzEtSkIzRVNmcWlocXN2MkN3SURtdEVycTdmbmhfa3d1ZHJyNVZra3VzQmZmWU9IZVZMajBYazM0OW5BckN2U3A5RW92aFRwWmtVZFBSMUpXSVJlNXJFQ0lGUmxFRkZmRW5BM2NPLUdZdDl5T1Jfc3h0Z2sxOFVZcW5CNkpnZnpCQkpad25PaFdERVY5T2xpN0JwaEY1b1c1Y0ozbnU5WGhadXlmaUFKMkFVSTdiN0hScGhxbDhQNF9tY2N0c0lWRDFybFU?oc=5>

## CATALYSTS

### Taiwan Semiconductor Manufacturing Company Limited Reports November 2026 Net Revenue of NT$561.91 billion
- Summary: Taiwan Semiconductor Manufacturing Company Limited Reports November 2026 Net Revenue of NT$561.91 billion
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQSENia0NFTEQ3VEhLLVFXQVV1NkhrU1hSR3ZlYzQydXJ5cXYzVFc3QzlQZ0t2dUFTdENXbWV0N0FwRmE0SlZUS3ItSVM0emF0ZjUwcFNRRkhjeG9MZndmWjhKXzEwaXRSeTdxdkR3YVlNNXJuYmt5bGxVUHBYZTNPbGhTUDJNV2JQVDl2UTZBQV9DVm5WMERodFVqMzBYeDIyLVF6WTBNZG1XSG1CclU4MFY3RWE4UDFDN0NB?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) is One of the Most Interesting Trillion Dollar Picks
- Summary: Analyst endorses TSM as a top trillion-dollar pick.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPb3FKVmxlXzRHZHNOVFFsaUJ1SFVjY0VNdnc5a0llY0djMEZBSjFzSXF5SVctREl6Qi1OQ2o5bmNCUkdPLVdLRUlVdHpoQU1sSXg0VjJUalBkYlNjTWttRTFtcFU3YU9WR1lGeXNMeG0ybTB0OHZTMG5vcEl0Z28xS3B4bWVIZjgwSTVlYlNTVkxPNXpkMERPcUVUbmJtUlpBQ3VHcmlISEZtcW8?oc=5>

### Taiwan Semiconductor's November sales show AI spending continues, Wedbush says (TSM:NYSE)
- Summary: TSM's November sales rise, driven by AI demand, per Wedbush analysis.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNOXg0SVo5UEVtQWpYM3IxSXJLUGJoWXRoYUotb1dGTlVjSFlQbGZ0Nm1ERS1vMzlwQm1JZWdyZGdIeEpzUW9DeWZleTI4aWMwcXpBOGtoWUF4RkRfeWZBeGZWa0YwQXQyeUZxYWZXNllEMmJ4WU1ZdVAxeE41d3BpSk9rMFo5dlVtUjlBSFJWUm1sUENYOTBSZ3pXOU9VWDFvM3VIcldkYWdlYkhVeXZLYllJcGU?oc=5>

## RISKS

### TSMC: What A 50% Nvidia Cut Would Really Do To The Stock (NYSE:TSM)
- Summary: Analysis of a hypothetical 50% reduction in Nvidia orders and its potential negative impact on TSMC's revenue.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPY3NHNGZrbm1BVkxsVEVpcHZMeWZRa0hiMUs3dWVXUWdnSzNmX3pRMHVPX3ZieWxRYXpLMTduR0ttSmlEVFFnZzJYOGFNUGgtR3JlU1VwZ3h6XzNOSWdGMDJHSHgtX2U0a0pyaDdhT280N3Rob044NmFjR3pLNmZ5d3hQN1BxY1NqX2wwZDFsOExNRExMOUU2VzQwT3BfQjNDM3prbnRR?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **20.70** | **61.34** | **2.92** | **50.90** | **1,656,351,883,264.00 USD** | **11.89** |
| UMC | 11.43 | 2.11 | -0.34 | 25.60 | 30,724,022,272.00 USD | 60.46 |
| GFS | 104.03 | 1.70 | 9.57 | 12.50 | 20,296,710,144.00 USD | -7.28 |
| INTC | N/A | 2.42 | 15.07 | 20.90 | 277,841,608,704.00 USD | 37.16 |

Peers fetched as_of: 2026-12-14; TSM reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-14

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMimwFBVV95cUxPZXB4X3FLZkhKNFJWNUFoSnpMdTRJbDBPbEQyeDVhQ042UlRrUzg4QUhZSy1JTTNXMjdOcENMVFJhcWVsTERHc0ZDdF9xY2RRN1I4OTlHM3Q0M3ZzMFBRQjgyQklHWUh6c0M1TUNtVlFnTldoU3lBaW1aMmYzYVRQTVpwNlBHc3UwVFNZTExEN3NHWl9HUjAxdVhIWQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNdjd2OWw0dDBkVkNQbEtTX2JrSXVVMjhFQ1FqaldQZ2NkcHB6YmRfYy0ydHFUWFdBU0U2YllBcWI4c0ZKbkRzMmJrWGFzMlBmRTJISmU4eFFkcUtvOWJRNTlUMW5ZZlQzbndfUm95dGlpNWFsMWVzSmJoMVh1Y0Vyd1RaaGVyWWFfbHJYQm8wUFZCNUN2U1NaQg?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQdWRBakl6TTlFQWlKcWh3b2U0WGhDZFNZSDB4cGZ5c3VzMHZrYzVZVHRzTTdvaGYxNS1JNkNvXzdlSFk1YWkyN1VKbmxxLU9vaVN0NGJZc3Y0VzJuZkdkVm1QVU9QNmVDb0tSSmE1QVl4Z2gzZEFRU1FZY3htMnlDSXFlUmYtM1R1TzVnQzdhT2xaRVJYUTY2Zm5Jc3VRcWJicVp4b1lnWk9xaE1X?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxPbDJBN203Z2RMUUZmREZQX3ZmYUNRUS1scFdqdW81MmwxMlBDczRLSTVoZVRWTlZGYUxENjNRRkpYMjNKa2M1MUZLdU9jMGtoaVVibm5lZGdlUXZzWjMySG1DclBoeTdOVnMwRWdHbS1IeU5qR05haTlWQk5rdFhZdXBHb0kwWU9kdFI2cUVVUXBSd3duZFhaTnVIWXY4TTk2TlFySlhYWjhibElCeDItY1B0bF9IVWpqdVV6Q1Q4bE9zN1R3cEY1LTZXeXBVaG9RejdvcjN5cXZFUWxlTDhYUjFxR1NKQnh5WVZTYQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPcHdILWZITG1IUXdPcXlDXzlTc3FzRktIV1ZCU2xCYnlwR1dSN3V4MkVOd1U4dld6Q0lyWnZxRVE5MHd4MjA3SWtKM29Da0N5T1gyQVBYMmk0OUlkRElVYUppeFlOSG9GZEFGMlRVUFQ0T24xTzd1WEFrUHNZeWNlLTNRZHNFekJQVjdpQWRtbGxZRjU1b2NjOGx2VlBnX1BmQlljNF9GRFB5Y1NwQkJ1STd5M0V4VGsxUXlj?oc=5
- https://news.google.com/rss/articles/CBMiuwJBVV95cUxPRUZvOW9mRDR1bmRwNlRDUVcybWMwWEtIaE1KcGROV1lqUkVfYUF2aXFFcmdwUmlzdmN5WVAySzlEdGduVUZtVjY1Um1JWnlGZ2ZJRkQzc2xadVluVUFRNzVmQk5nMExybjBfVXdlX3VCR0ZPeUhVNzEtSkIzRVNmcWlocXN2MkN3SURtdEVycTdmbmhfa3d1ZHJyNVZra3VzQmZmWU9IZVZMajBYazM0OW5BckN2U3A5RW92aFRwWmtVZFBSMUpXSVJlNXJFQ0lGUmxFRkZmRW5BM2NPLUdZdDl5T1Jfc3h0Z2sxOFVZcW5CNkpnZnpCQkpad25PaFdERVY5T2xpN0JwaEY1b1c1Y0ozbnU5WGhadXlmaUFKMkFVSTdiN0hScGhxbDhQNF9tY2N0c0lWRDFybFU?oc=5
- https://news.google.com/rss/articles/CBMiswJBVV95cUxQVlozRm5yNVVzM21wQUNiNzEyV0VMMnRKQm1xWkhBWHhxd3VnbVpVaHZDU3hmTUxPMXVXR2ktYnV3UnMzYTB0QnJDbEpBVTFoM1hXUzdrNGQwVkNtdTd3QnBnNksyeUhSalJyci1vU3RqWWtYWmNJS1ViYmlnWE9zOVoyZjhXazlSS1VVT2tvTVVwTUsxQlZLSEZWdENRNmswMVNMUEk1S0lpNXY4S1M0dTQyZVZ6R2JLd3JtVnh6RHFCc2NjLU8yamoxR3U5V09LdzAzdnQ3ejVNdUZYdjVPeUkwMUNFWFo4MWp2TFp3Qmp6bzgyWEMwLUdVUldxeU9IYk1ScTYtNHNhNDlRYVBwU09lbVgtU2xkUldsdHpCZTJEZ2VhMnRoenBTcXNJdVZqbzVr?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQSENia0NFTEQ3VEhLLVFXQVV1NkhrU1hSR3ZlYzQydXJ5cXYzVFc3QzlQZ0t2dUFTdENXbWV0N0FwRmE0SlZUS3ItSVM0emF0ZjUwcFNRRkhjeG9MZndmWjhKXzEwaXRSeTdxdkR3YVlNNXJuYmt5bGxVUHBYZTNPbGhTUDJNV2JQVDl2UTZBQV9DVm5WMERodFVqMzBYeDIyLVF6WTBNZG1XSG1CclU4MFY3RWE4UDFDN0NB?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPb3FKVmxlXzRHZHNOVFFsaUJ1SFVjY0VNdnc5a0llY0djMEZBSjFzSXF5SVctREl6Qi1OQ2o5bmNCUkdPLVdLRUlVdHpoQU1sSXg0VjJUalBkYlNjTWttRTFtcFU3YU9WR1lGeXNMeG0ybTB0OHZTMG5vcEl0Z28xS3B4bWVIZjgwSTVlYlNTVkxPNXpkMERPcUVUbmJtUlpBQ3VHcmlISEZtcW8?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNOXg0SVo5UEVtQWpYM3IxSXJLUGJoWXRoYUotb1dGTlVjSFlQbGZ0Nm1ERS1vMzlwQm1JZWdyZGdIeEpzUW9DeWZleTI4aWMwcXpBOGtoWUF4RkRfeWZBeGZWa0YwQXQyeUZxYWZXNllEMmJ4WU1ZdVAxeE41d3BpSk9rMFo5dlVtUjlBSFJWUm1sUENYOTBSZ3pXOU9VWDFvM3VIcldkYWdlYkhVeXZLYllJcGU?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPY3NHNGZrbm1BVkxsVEVpcHZMeWZRa0hiMUs3dWVXUWdnSzNmX3pRMHVPX3ZieWxRYXpLMTduR0ttSmlEVFFnZzJYOGFNUGgtR3JlU1VwZ3h6XzNOSWdGMDJHSHgtX2U0a0pyaDdhT280N3Rob044NmFjR3pLNmZ5d3hQN1BxY1NqX2wwZDFsOExNRExMOUU2VzQwT3BfQjNDM3prbnRR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
