# NFLX Intelligence Report

- ticker: **NFLX**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/NFLX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NFLX/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:47:04.954245+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 3, 'ai': 9, 'unknown': 0, 'irrelevant': 13})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/NFLX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 14 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 24.0%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 63.0700 |
| Return 1D (%) | 2.5028 |
| Return 1W (%) | 6.1606 |
| Return 1M (%) | 11.1757 |
| Return YTD (%) | -32.7325 |
| Return 1Y (%) | -33.1815 |
| Annualized volatility (%) | 35.8418 |
| Beta vs SPY | 0.4158 |
| Max drawdown (%) | -47.3699 |
| Sharpe (rf=0) | -0.9207 |
| Downside deviation (rf=0, %) | 25.6277 |
| Sortino (rf=0) | -1.2876 |
| Historical VaR 95% (1D, %) | 3.2553 |
| Historical ES 95% (1D, %) | 4.9209 |
| Correlation vs SPY | 0.1839 |
| Tracking error vs SPY (%) | 36.4275 |
| P/E (trailing) | 18.21 |
| P/B | 8.86 |
| EV/EBITDA | 16.85 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 16.82 |
| Gross margin (%) | 50.69 |
| Operating margin (%) | 31.30 |
| Return on equity (%) | 53.46 |
| Free cash flow yield (%) | 9.82 |
| MA50 | 62.7548 |
| Close vs MA50 (%) | 0.5023 |
| MA200 | 77.4523 |
| Close vs MA200 (%) | -18.5692 |
| RSI (14, Wilder) | 57.2057 |
| MACD (12,26) | -0.3654 |
| MACD signal (9) | -0.9135 |
| MACD histogram | 0.5481 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NFLX': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 63.0700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.5028 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.1606 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 11.1757 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -32.7325 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -33.1815 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.8418 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 25.6277 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.2876 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2553 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9209 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1839 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.4275 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4158 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.3699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.9207 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.8157 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 50.6850 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.2960 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 53.4630 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 9.8165 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 18.2133 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.2057 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.5481 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.5023 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -18.5692 -> Clearly below the moving-average trend level.

## TAILWINDS

### Netflix Shares Edge Higher as Barron’s Highlights Valuation and Evercore Assesses FIFA World Cup Rights Agreement
- Summary: Netflix Shares Edge Higher as Barron’s Highlights Valuation and Evercore Assesses FIFA World Cup Rights Agreement
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQc005NHczZDVwYV9qbmdQQ3Z1aExmQ0ZkSU5NNlg0cHdHRWxvR3pReElUM1ZOaC1CLXV4YkRlZy01ZUtfTUVrN2pTNnpZMjc1dGJPTnJmaUt3alRJLVJidl9MS3dRZ09kRFlRQk1ac3d5RUlzdVM4TDNTR3ROUlpaci1ucHBWR3NXUXg1LThzUUVNR2x6SUdHZnFhUU1VbThkaGxj?oc=5>

### Netflix stock rises after Barron’s highlights buying opportunity
- Summary: Netflix stock rises after Barron’s highlights buying opportunity
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxPYkpoREV1MGVHelBIMFlVRjI5Q29KWVRZRDRmazNqcTF2UEhrQ3pPM3RxMGs1Wkgyc0lSR0ZXc2otWVExdXdxZngtUm52blV5am54T3F2Umc2MFRTR1NUbDh2XzNJUzJVQkMyU0EtUzNqZ1VvcW5YOGotMFVsTUJ6SENzTlVuYmJoZ0twVHV4SFFmZm1aMVhUWEsyYk5hek9lRk5tYXQ3b1I2Zkc2ZnB6aGRETG5DV1BKMThZVTQyOFVESUU?oc=5>

### World Cup goes to Netflix: Exclusive U.S. rights for 2030, 2034 (NFLX)
- Summary: Netflix secures exclusive U.S. rights to FIFA World Cup 2030 and 2034, expanding content library and attracting viewers.
- Date: 2026-12-18 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOMWU2SXVHTzR0R1ZNOHhIZnNQOXVZdzA5Skh1YnN1aHRJQjNnUUhrMmtEZjVsbV8tUVFiaWI0X1Y2SmZFcnRlLTZZMjBoQW1PZEQxUDhpWWxST194YVJMcjBlSEtNVFdjYThtdzhaemJ1dHpXMGNkaWFud3p6aWlXRGwwT2hZQ3VWakJ5QnFoVi1qazlaM1pQZTc2M0tYUQ?oc=5>

### Will Netflix Bounce Back in 2027? Hollywood Execs Think It's a Buy.
- Summary: Analysts view 2027 growth positively, boosting investor sentiment.
- Date: 2026-12-22 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPRjNybjNHUnZVUzlfc1VSQy1JUktrNmVVRnVsRlhZZURsd0ZkZTdzY3FJWTN0WG0tQjFCVTRMYUlZVzNkdWgxUTNHSjM5M0l0akJqSHI0eXBZcnVhTE53eHNpTnFZWHBRRXlVZzMxRXNETmRpZHZrT3VMd0RqTUxJeTZWaHRmRHp0QkNHUlNjNnl3Ry1mQTlTOW90RnBfbHg2?oc=5>

### Will Netflix's Disciplined Capex Plans Keep Lifting the Stock in 2027?
- Summary: Capex discipline expected to support future earnings, encouraging optimism.
- Date: 2026-12-17 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNS0tLUUd3MTBkblB4Y3h3RzU4NzAyWFh0T3NtUk14LUVVQ3B4X1J3QVp0TlhVRmR5NzZyQnBNQThmWmh5WjFHNWZlX0NYeUluYV85OVVHTUVMVGxEaVJhNkZtNmVoZ1FtcGZRcHpvZmVQT2JPSk9uVXVRWU1POXhsUkwtYzVVQ1ctNGYzS3RseTZWR0pVSTN1V3hud0VwazJhWF9CbA?oc=5>

### Netflix (NFLX) Recently Broke Out Above the 50-Day Moving Average
- Summary: Short‑term technical breakout suggests bullish momentum.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQX2J4MmU4U1gwODFSaGZMRkpaa0ZibVhQS1FtQ3NSQU41NE1BdDZNdFVLNGNibHpqbm9MUW4yZHByVzJKOVZPdUI3anFlVHdCMjdlWS1PQmtfRDd3ZU5lSDUyOTl1YTFiOW43OVBCeXJETUZUdFZUaWEtcnlLQy1OX21IU25sZDVzV09pYy12RGo4TEVTd0xyRzFoc2h1YWc?oc=5>

## HEADWINDS

### Lawmakers take aim at Netflix's FIFA World Cup deal (NFLX)
- Summary: Regulatory scrutiny could limit revenue from FIFA deal.
- Date: 2026-12-22 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPREFtWE0wcEhxZjhZSmxGaG1lekpWbEJwWXlEVUxJQTVKLTNQdlA4OTBVOTM4NEVXYi1jcUxmVDV3aXNOTDhqQnJhWEZ2X0g5dUdCeWVNTm43R0R1UlRBRDVFV1lUV1VaY2NXbmR2Y3hKVGUtd0JmYVRwZmNlLWZ4Z3FRSUpOcWtZLVJMVXZrZm85QQ?oc=5>

### Netflix Stock Has Fallen 45% and Trades Cheap, But Here’s Why Caution Is Warranted
- Summary: Recent sharp decline raises concerns about valuation and growth.
- Date: 2026-12-20 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTFBTcjJkRHpDMUJlWG9US3l4ZHZMQVJVVXdQWTFDbUNrb0RRNXFwVl90Q0x2Wm5WTGR6cFRTQmp5bFAzODRsdWowc0licWFnZF8wSF9lM1RaYW4?oc=5>

## CATALYSTS

### Netflix stock nears a death cross as analysts slash price targets for 2027
- Summary: Netflix stock nears a death cross as analysts slash price targets for 2027
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxNVEQtTU85WUNVazFQaGtwMlBXdl9ZdklLZzZkVFJIR1Etakx0RDJPRWgzVXIyQ1ROLXRYZExHUFdoWE0zSWlpZjdWcDltMGJaY0FTMXdOM2hNTzg5M1NQbThTZnhoSWEwWE5CQU5TVW04ejgxektDUTJ5eFprQVNxbVpBMThDbzlLYnMtZGhkWnZMV1FoZXdGai1DSFU4bGhjNkk3ZHpMTk9DUnBLSEhwRG5pRDJvMU4xNVVpMUZYOHZ0ajZJVGVYZlVNZw?oc=5>

### Netflix Stock Is Now Cheaper Than Disney — Can Its $4B World Cup Bet Help Unlock 38% Upside?
- Summary: Netflix's $4B World Cup bet could unlock significant upside.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPVVhQRHE2ZUY5eFFVZUlzRVh5b0t4cWRzRDNISWNURjBUeVp1RmJtVndTWVBCRllHRGhpOVc3Ni1DU2dmYW1xR2dDM3o0Ql9vY2Q4ZmxpT1Y5X3hJdUMyekJsZ3BWSDdtTWNmbDh0M1pzQ093aGppbWNFVklCa21uSFBSUjUwV29LLXBQZVZsVGptNWxoYURnNnl6WEdueEg4bUhr?oc=5>

### Netflix, Inc. (NFLX) Stock Forecasts
- Summary: Analysts project future earnings and subscriber growth for Netflix.
- Date: 2026-12-21 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPOG1XVEs4XzhPb2RramR5VjdDTzNtbmhPdkhFT3k5SFVPODg4UExZYTAwaVRKRTNJZDhMTG94OWlOQ3hWUUpGLTVqeWJwV1liV0dtSXhla0tLNnBaXzJYa3F2b0JtRU5LMHFFdVRmRVpYeEJOMHBPbU9WRVduMjZVV3h5cy1ZamZ2N2c?oc=5>

## RISKS

### Is Netflix (NFLX) Fully Priced After Its $3.5B World Cup Bet?
- Summary: The $3.5B World Cup bet could expose Netflix to significant financial risk if outcomes are unfavorable.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNRWtfUGJraUpNRGF5cXQ1RHhvQnJWVFdEYzZpdTB4RDZQdzh4bE03TGdYZ2p3VndLOHY3SVl4MDdDSVZWU1k5TlB5dlZTTC1xUV9Fb1NzT19JZ0dCcG1sWV9WdFNESmswR2tDUG5CaTVwZkVtcENzMTZXdVJFTV9UTm9NeEVsUXl5MlFJdVFobUlLeGdoaFJF?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NFLX** | **18.21** | **8.86** | **16.85** | **11.80** | **259,519,807,488.00 USD** | **-33.18** |
| DIS | 23.22 | 2.05 | 12.15 | 15.50 | 225,716,109,312.00 USD | 19.34 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| CMCSA | 8.31 | 1.03 | 5.23 | -6.10 | 95,628,599,296.00 USD | -0.28 |

Peers fetched as_of: 2026-12-22; NFLX reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 12,874,176,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,663,927,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1065280/000106528026000291/nflx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiowFBVV95cUxQc005NHczZDVwYV9qbmdQQ3Z1aExmQ0ZkSU5NNlg0cHdHRWxvR3pReElUM1ZOaC1CLXV4YkRlZy01ZUtfTUVrN2pTNnpZMjc1dGJPTnJmaUt3alRJLVJidl9MS3dRZ09kRFlRQk1ac3d5RUlzdVM4TDNTR3ROUlpaci1ucHBWR3NXUXg1LThzUUVNR2x6SUdHZnFhUU1VbThkaGxj?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPYkpoREV1MGVHelBIMFlVRjI5Q29KWVRZRDRmazNqcTF2UEhrQ3pPM3RxMGs1Wkgyc0lSR0ZXc2otWVExdXdxZngtUm52blV5am54T3F2Umc2MFRTR1NUbDh2XzNJUzJVQkMyU0EtUzNqZ1VvcW5YOGotMFVsTUJ6SENzTlVuYmJoZ0twVHV4SFFmZm1aMVhUWEsyYk5hek9lRk5tYXQ3b1I2Zkc2ZnB6aGRETG5DV1BKMThZVTQyOFVESUU?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOMWU2SXVHTzR0R1ZNOHhIZnNQOXVZdzA5Skh1YnN1aHRJQjNnUUhrMmtEZjVsbV8tUVFiaWI0X1Y2SmZFcnRlLTZZMjBoQW1PZEQxUDhpWWxST194YVJMcjBlSEtNVFdjYThtdzhaemJ1dHpXMGNkaWFud3p6aWlXRGwwT2hZQ3VWakJ5QnFoVi1qazlaM1pQZTc2M0tYUQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPRjNybjNHUnZVUzlfc1VSQy1JUktrNmVVRnVsRlhZZURsd0ZkZTdzY3FJWTN0WG0tQjFCVTRMYUlZVzNkdWgxUTNHSjM5M0l0akJqSHI0eXBZcnVhTE53eHNpTnFZWHBRRXlVZzMxRXNETmRpZHZrT3VMd0RqTUxJeTZWaHRmRHp0QkNHUlNjNnl3Ry1mQTlTOW90RnBfbHg2?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNS0tLUUd3MTBkblB4Y3h3RzU4NzAyWFh0T3NtUk14LUVVQ3B4X1J3QVp0TlhVRmR5NzZyQnBNQThmWmh5WjFHNWZlX0NYeUluYV85OVVHTUVMVGxEaVJhNkZtNmVoZ1FtcGZRcHpvZmVQT2JPSk9uVXVRWU1POXhsUkwtYzVVQ1ctNGYzS3RseTZWR0pVSTN1V3hud0VwazJhWF9CbA?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQX2J4MmU4U1gwODFSaGZMRkpaa0ZibVhQS1FtQ3NSQU41NE1BdDZNdFVLNGNibHpqbm9MUW4yZHByVzJKOVZPdUI3anFlVHdCMjdlWS1PQmtfRDd3ZU5lSDUyOTl1YTFiOW43OVBCeXJETUZUdFZUaWEtcnlLQy1OX21IU25sZDVzV09pYy12RGo4TEVTd0xyRzFoc2h1YWc?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPREFtWE0wcEhxZjhZSmxGaG1lekpWbEJwWXlEVUxJQTVKLTNQdlA4OTBVOTM4NEVXYi1jcUxmVDV3aXNOTDhqQnJhWEZ2X0g5dUdCeWVNTm43R0R1UlRBRDVFV1lUV1VaY2NXbmR2Y3hKVGUtd0JmYVRwZmNlLWZ4Z3FRSUpOcWtZLVJMVXZrZm85QQ?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTFBTcjJkRHpDMUJlWG9US3l4ZHZMQVJVVXdQWTFDbUNrb0RRNXFwVl90Q0x2Wm5WTGR6cFRTQmp5bFAzODRsdWowc0licWFnZF8wSF9lM1RaYW4?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxNVEQtTU85WUNVazFQaGtwMlBXdl9ZdklLZzZkVFJIR1Etakx0RDJPRWgzVXIyQ1ROLXRYZExHUFdoWE0zSWlpZjdWcDltMGJaY0FTMXdOM2hNTzg5M1NQbThTZnhoSWEwWE5CQU5TVW04ejgxektDUTJ5eFprQVNxbVpBMThDbzlLYnMtZGhkWnZMV1FoZXdGai1DSFU4bGhjNkk3ZHpMTk9DUnBLSEhwRG5pRDJvMU4xNVVpMUZYOHZ0ajZJVGVYZlVNZw?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPVVhQRHE2ZUY5eFFVZUlzRVh5b0t4cWRzRDNISWNURjBUeVp1RmJtVndTWVBCRllHRGhpOVc3Ni1DU2dmYW1xR2dDM3o0Ql9vY2Q4ZmxpT1Y5X3hJdUMyekJsZ3BWSDdtTWNmbDh0M1pzQ093aGppbWNFVklCa21uSFBSUjUwV29LLXBQZVZsVGptNWxoYURnNnl6WEdueEg4bUhr?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPOG1XVEs4XzhPb2RramR5VjdDTzNtbmhPdkhFT3k5SFVPODg4UExZYTAwaVRKRTNJZDhMTG94OWlOQ3hWUUpGLTVqeWJwV1liV0dtSXhla0tLNnBaXzJYa3F2b0JtRU5LMHFFdVRmRVpYeEJOMHBPbU9WRVduMjZVV3h5cy1ZamZ2N2c?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNRWtfUGJraUpNRGF5cXQ1RHhvQnJWVFdEYzZpdTB4RDZQdzh4bE03TGdYZ2p3VndLOHY3SVl4MDdDSVZWU1k5TlB5dlZTTC1xUV9Fb1NzT19JZ0dCcG1sWV9WdFNESmswR2tDUG5CaTVwZkVtcENzMTZXdVJFTV9UTm9NeEVsUXl5MlFJdVFobUlLeGdoaFJF?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
