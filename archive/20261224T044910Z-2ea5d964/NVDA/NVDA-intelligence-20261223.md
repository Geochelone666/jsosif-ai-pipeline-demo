# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T05:10:32.001718+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 5, 'ai': 9, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **4**; {'directional_claim_without_event_type': 2, 'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 8 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 140.8100 |
| Return 1D (%) | 4.3578 |
| Return 1W (%) | 14.2197 |
| Return 1M (%) | -14.5501 |
| Return YTD (%) | -24.2010 |
| Return 1Y (%) | -25.2867 |
| Annualized volatility (%) | 55.0251 |
| Beta vs SPY | 2.4991 |
| Max drawdown (%) | -50.0876 |
| Sharpe (rf=0) | -0.2712 |
| Downside deviation (rf=0, %) | 34.1844 |
| Sortino (rf=0) | -0.4365 |
| Historical VaR 95% (1D, %) | 4.4975 |
| Historical ES 95% (1D, %) | 6.4650 |
| Correlation vs SPY | 0.7193 |
| Tracking error vs SPY (%) | 44.9977 |
| P/E (trailing) | 15.86 |
| P/B | 12.71 |
| EV/EBITDA | 13.73 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 8.47 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.29 |
| MA50 | 168.5989 |
| Close vs MA50 (%) | -16.4822 |
| MA200 | 197.7783 |
| Close vs MA200 (%) | -28.8041 |
| RSI (14, Wilder) | 46.7310 |
| MACD (12,26) | -8.6774 |
| MACD signal (9) | -11.9362 |
| MACD histogram | 3.2588 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 140.8100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 4.3578 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 14.2197 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -14.5501 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -24.2010 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -25.2867 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 55.0251 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.1844 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.4365 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4975 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.4650 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7193 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 44.9977 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4991 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.0876 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.2712 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.4711 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.2885 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.8570 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.7310 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.2588 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -16.4822 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -28.8041 -> Clearly below the moving-average trend level.

## TAILWINDS

### Nvidia, SpaceX Reportedly Draw Closer To $250B Chip Deal - SPCX, NVDA Stocks Gain Premarket
- Summary: Nvidia, SpaceX Reportedly Draw Closer To $250B Chip Deal - SPCX, NVDA Stocks Gain Premarket
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxPVGhqNm52WGJYN19keThUVHpsLU1QdW5JdWRLdmZrS2JLNkNHRWxyZ09sMW52aTZ6VVJUSUp3S0xKbzFXWGROWDNMcHBncXNOWnoyb2FiWGJGZGl3UnRhU05EWkppTzgtRkhKcXRraFRfNmpxYTFjd0FyQ2czaGx6MFRjY0c2d0s3V0R6cndfYXlBRFNxQlZOWURCcy1nNW9SMUZqd2R3RG5CTjJxY1h1OGJzZFFQMm9SbE10RG9zTnJSS0s4ZkplZHN3X1VDekZGN01iSFBrYjFFRklFT3RDRg?oc=5>

### Prediction: A $10,000 Investment in Nvidia Made Now Will Be Worth This Much by the End of 2027
- Summary: Predicts Nvidia stock value by end of 2027.
- Date: 2026-12-23 | Impact: medium | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxPbk5rV2NYSVNmeW5IOG80SndBaFQtVXFUYmpaY1h1QjRud0cyYzIwcEtFOS1oUzU0OXEwQVV0RklLbVB3VjV1c2pEeHplTW9MMFljRGF2Z1JRcWFyS2pDbFZWRnpLQUhPRlZjMW5iUGZuMml5ci1ZUVl5cTRGaDZfU05adEI2Z19wMWpGTTRRMXNELXVHYVRWekpLd2diM1V1MFdNcFFPbEVRM1Z5RGZDcHFJdjJyZlQtVW5yT0hsc0FzOGFFaG1qeVF1bGhDM1ppQ01TeQ?oc=5>

### NVIDIA (NVDA) Stock: A Hidden Value Trap? Unpacking the Risks and Rewards
- Summary: Analyzes Nvidia as potential value trap, discussing risks and rewards.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPY0tqVDdNUWV4MDlEem1PQkNCVWpxVkpyU0tBZUdwb0Z1OVhGX1JGY1o3MUpEb1d4c19Ed2VwMllCUThYZlNlQ2VmZHFydm5ET01abFJPR0pQN3FkLW41TjNaTHVadWNCSFpRUUg0SGgta2xZZ2l6ZnZsaDBvaWNXc0h5TTZpcUp6TWZCMnpDZ0E2UTJVRGJkTURKakVYelNPcDY0OFd3QThicmhS?oc=5>

### Stock Market Today, Dec. 23: Nvidia Rises on Reports of $250 Billion SpaceX Chip Order
- Summary: Nvidia shares climb after reports of a $250B SpaceX chip order, signaling strong partnership prospects.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxOWXlDRVIwY2I2WmxZdThYaVc2LVJZemV6djJTTUY4cm91Y3JyRFQySEhZaFlQc21NbklScGZpV01xVldEUE9WSDZCMzhELTVMbnJwMGNFczhSOUJnMTZKZkpJdmZJU3ZMeUtnSkRfNm91Yjg5WmdGVGVRcWh1aF9MXzYtWHI4eHF0TFFmd1lFWmZZamJfWmlva0xNX2xtOGJ4Qm1SdjAwVjNMTnB1cnFtLUZfeTYzdXhtaEJNRXdJRWhMdVhlTEpzbE5yOE05TEszekJBN0NvWjJYVDdERUZj?oc=5>

## HEADWINDS

### Nvidia Stock Is Down 41%. Should You Buy the Dip, or Run for the Hills?
- Summary: Nvidia Stock Is Down 41%. Should You Buy the Dip, or Run for the Hills?
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxQbUQ4UU51cU1MNnI0enprLTZHMGFIbjhLS2hxbmtkYnV0RVNZckF0SjYwSXdKSFNMQW8zYXMtcDRmbWU4c2tDVjJUU3JJUDFVTkY0MEc1Ql9WbkpUWnV2LVd4RXc1VmNodTMzbnpkb0tHNVhfc2cweWpicFZFdzlPbTVCb0wwNnRDQUp4UQ?oc=5>

### Nvidia stock faces 'a lot of headwinds' heading into 2027, tech investor Dan Niles says
- Summary: Investor Dan Niles warns of significant headwinds for Nvidia stock through 2027, indicating potential market challenges.
- Date: 2026-12-21 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxQUUFCNDdaMGdhUzNNQ1M0THlvWVJyRmFjWnpoZzgxX0ZTajI4MGlQU214cGZSSjNHTTFSTnlJdEoyb0ZfeGdTOWVKM05FaXY5OU5qcVctMmh1cVctR0VHMEJXUUd2N21PT0htajhTOTVrTWlvV1J3QldnSWZSY2VXNnplcTMteFZ1LWtkdXdsNGpBdVdRSldxc1NhYkl6QXd1MExsV0dPMU03dFJaVmppZjAzYlJUUmczcGlnYkFmZ0lHdld1T0NQcGdOdjVBeEJjbFVra3hzel90TVNF?oc=5>

## CATALYSTS

### NVDA Stock Sees Price Target Cut, But Analyst Says Recent Valuation Compression Creates ‘Compelling Opportunity’
- Summary: NVDA Stock Sees Price Target Cut, But Analyst Says Recent Valuation Compression Creates ‘Compelling Opportunity’
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOcEVqRXpOQ2NSeklfaGJTQ2xWVVdId2pxQjhzYVRieDBLWFRScTZqQ2RRc3llWlRRazgzRlQtRmRhMF9hN3RHU2FLNnBPQnhHbkd1WEFIMzZSLXR2UDB6OEpMd1FmUHFGaW45c3NIM3ZZT09xU0RkYlNETjAyRjNUT3RDUzAxcndyT1lIaVpQNXhTbkVCdUhXXw?oc=5>

### Nvidia (NVDA) Stock Looks Like A Bargain On Earnings
- Summary: Nvidia (NVDA) Stock Looks Like A Bargain On Earnings
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQeDYxc1RyN0VhOG8tRjY4SFNpN250YWU5MzMxeXJuekEzVEhZWkw1SzRlWXdZRFRvLUw5T0RJa2xTUUR5empaMWt5YW9DWk1RZDIyQ1p0TnBicUMzSWM2V0hGS1dRR1hrVnFrOFBUUHNPNXZsOU51UkI0MU9oNjR6WUlUTVhyb253bURpWG1wMi1ZUm1CbDhSdDk1U1k?oc=5>

### NVIDIA Corporation (NVDA) Expects Revenue Growth to Remain Strong as AI Spending Continues
- Summary: NVIDIA Corporation (NVDA) Expects Revenue Growth to Remain Strong as AI Spending Continues
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQa2NhTUZEN1ZLTGtob3gyZDNoUTZzelJ6VFJiX3BOTFpiVm4zMEVOd3BqVThoQ0V0b1VVTTBuQkFTdUpnY0I3MjBkUEhTWTdHcHFUMWNmZGFuUk1sV19fbDFMTTlkVDN5clN0UzZkTnJxLWtzRGt0SjRFLWpMV1J1ZUdkc25CdGZsdDJlclVwbVh2SEFnZW5JRVJTVXR5NnBDM3J3RjR3?oc=5>

### Nvidia Stock Is Doing Something for Only the 7th Time in History, and It Signals a Big Move in 2027
- Summary: NVIDIA stock's rare 7th occurrence signals a significant upcoming move in 2027.
- Date: 2026-12-23 | Impact: high | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPQ2YwOUE3aFRuZ1plVFMyU2g4OE1RbU14WG9TSGk4ZEZFdk11NlFNQm9rd0J5YnlDVDh3V0NPTDRMU2hoNlNHenRzTzd4T3BmN0xuZzM4cmY0Q2UwNjBOTkFMMjlXOU9Ec3lfSnR3RTJzN2RZUURRZGxZLUtfbloxWW5ZZDg3Y2o1UnhGSlQtbXlkOGM5THVSX0ZB?oc=5>

### Prediction: A $10,000 Investment in Nvidia Made Now Will Be Worth This Much by the End of 2027 in a Worst-Case Scenario
- Summary: Forecast predicts $10,000 NVIDIA investment could grow to X by 2027 worst case.
- Date: 2026-12-23 | Impact: low | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxQVVRvWXpnWGd4cURvSzZfYW5YT09ibkMyVG9rakpSM0psRFJoZlBRaGUxRFVfRWgtYUtMUlhTZkFoOHlNXzNPN000cHVqOUdhVTJiQ2tfR2d0c1A5MTFLRXZDaS1mS2RJVlRYQzZ5cXphTjZmZWNGWE5RQkpLbnEtel9qRmoweUFPdk1OUS1GcThZUXlDcTZoVHo5YUZVQlh4WmctN3ZRblFuRHd4U3NycW5LVnlsX25xYzBoZ0k4X0xXR2h3WjNyd1lwU3F0Z3ZrMXA3eFd4RE5vcm1hUEE?oc=5>

### Nvidia (NVDA) Has A Reported $250 Billion Order From A Major Customer
- Summary: NVIDIA secured a $250 billion order from a major customer, indicating strong demand for its products.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPODRNZk0xRmpuTERpM0lHeHN3My1MeG1YX0xJeW1KVTVQMEdjOEIxZDZKdjJfMGJxenduXzdvQjJDSy1nS2ZqZ0JXMHNnNFl1N0xfcFlzS0twZGNhMXJ1LUlQdnlMM1c3LXMzRzMyTG9aNlBteG9reENaMVk5SmRfSTlHT29UWno0VkxTVGlXX0VQMFp4QllNRkpjODE?oc=5>

## RISKS

### NVIDIA (NVDA) Faces Governance Pressure, Is The 39% Undervaluation Case Still Intact?
- Summary: Governance pressure on NVIDIA may threaten its valuation, raising concerns about board changes and shareholder rights.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPRmlyTEFTaVZhTDZVcU1VU1VvcllWMy0xUWtsWHQ0VFR2U3JBelFFdmNibXJrODVROU1KUVQ3Q1dYV0QzMklTXzVnamR0bTQ2MFNDMENQdVMxcUZsM2hTSm5wU0E1ZlNySDEwSFE4bmxIOVQtZVFyb1ZtbjN0dlNVWll6V1cwRDVXVlNOZmhkTzRWTFM3bjlQZ3VhWXhHdHo2RHQ3WQ?oc=5>

### Activist Investors Want to Change These 2 Things at Nvidia. What That Means for NVDA Stock.
- Summary: Activist investors seek two changes at NVIDIA, potentially impacting governance and shareholder value.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPS0Q4c0M1bThhSVg5RDExWFBoVDZZZWh2V2tZMXMzU3JGM09HT2g4enRpWDNtaHRpVHZMNFBHbWJYVzdNT1l6N3I2QjJKbHdRdjFpZG03ZktZbkVBWmdGazRycmU1dUJ4dG9qSlJFdXhZWVBTOGJlb3Z5eG9SUl9yMkRXMWUxQ3FBdEo4OG5ES0dHc3B0ODZNM2hIakkxZw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **15.86** | **12.71** | **13.73** | **103.20** | **3,379,439,861,760.00 USD** | **-25.29** |
| AMD | 104.19 | 11.69 | 71.18 | 44.70 | 807,043,072,000.00 USD | 126.91 |
| AVGO | 42.93 | 17.00 | 30.38 | 96.70 | 1,911,916,199,936.00 USD | 15.25 |
| INTC | N/A | 2.68 | 16.78 | 20.90 | 308,269,973,504.00 USD | 59.56 |

Peers fetched as_of: 2026-12-23; NVDA reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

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
- Filing date: 2026-12-09
- Revenue (latest available single quarter): 115,844,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- Net income (latest available single quarter): 65,287,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi4AFBVV95cUxPVGhqNm52WGJYN19keThUVHpsLU1QdW5JdWRLdmZrS2JLNkNHRWxyZ09sMW52aTZ6VVJUSUp3S0xKbzFXWGROWDNMcHBncXNOWnoyb2FiWGJGZGl3UnRhU05EWkppTzgtRkhKcXRraFRfNmpxYTFjd0FyQ2czaGx6MFRjY0c2d0s3V0R6cndfYXlBRFNxQlZOWURCcy1nNW9SMUZqd2R3RG5CTjJxY1h1OGJzZFFQMm9SbE10RG9zTnJSS0s4ZkplZHN3X1VDekZGN01iSFBrYjFFRklFT3RDRg?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPQkw1cDE1SmR2Z0dCNTNnX3VsQkh3ZHNyTVprN1dranJscmw0RHJfNXI1WktpZWJGMkhkOHZHaXljOUJrWVc2aFRpTmdYTjg2OVljVmtyN01EWU1zS0g4aEtuaUlvcU5DVXlybkxEemx1UWpqZVNfTGNRRjV3SFdRQzlXdEZGcDIyU29iNUMwUWdvN3hGNWYwVEc4Y2xKSXVNMHc?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxPbk5rV2NYSVNmeW5IOG80SndBaFQtVXFUYmpaY1h1QjRud0cyYzIwcEtFOS1oUzU0OXEwQVV0RklLbVB3VjV1c2pEeHplTW9MMFljRGF2Z1JRcWFyS2pDbFZWRnpLQUhPRlZjMW5iUGZuMml5ci1ZUVl5cTRGaDZfU05adEI2Z19wMWpGTTRRMXNELXVHYVRWekpLd2diM1V1MFdNcFFPbEVRM1Z5RGZDcHFJdjJyZlQtVW5yT0hsc0FzOGFFaG1qeVF1bGhDM1ppQ01TeQ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPY0tqVDdNUWV4MDlEem1PQkNCVWpxVkpyU0tBZUdwb0Z1OVhGX1JGY1o3MUpEb1d4c19Ed2VwMllCUThYZlNlQ2VmZHFydm5ET01abFJPR0pQN3FkLW41TjNaTHVadWNCSFpRUUg0SGgta2xZZ2l6ZnZsaDBvaWNXc0h5TTZpcUp6TWZCMnpDZ0E2UTJVRGJkTURKakVYelNPcDY0OFd3QThicmhS?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxOWXlDRVIwY2I2WmxZdThYaVc2LVJZemV6djJTTUY4cm91Y3JyRFQySEhZaFlQc21NbklScGZpV01xVldEUE9WSDZCMzhELTVMbnJwMGNFczhSOUJnMTZKZkpJdmZJU3ZMeUtnSkRfNm91Yjg5WmdGVGVRcWh1aF9MXzYtWHI4eHF0TFFmd1lFWmZZamJfWmlva0xNX2xtOGJ4Qm1SdjAwVjNMTnB1cnFtLUZfeTYzdXhtaEJNRXdJRWhMdVhlTEpzbE5yOE05TEszekJBN0NvWjJYVDdERUZj?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxQbUQ4UU51cU1MNnI0enprLTZHMGFIbjhLS2hxbmtkYnV0RVNZckF0SjYwSXdKSFNMQW8zYXMtcDRmbWU4c2tDVjJUU3JJUDFVTkY0MEc1Ql9WbkpUWnV2LVd4RXc1VmNodTMzbnpkb0tHNVhfc2cweWpicFZFdzlPbTVCb0wwNnRDQUp4UQ?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxQUUFCNDdaMGdhUzNNQ1M0THlvWVJyRmFjWnpoZzgxX0ZTajI4MGlQU214cGZSSjNHTTFSTnlJdEoyb0ZfeGdTOWVKM05FaXY5OU5qcVctMmh1cVctR0VHMEJXUUd2N21PT0htajhTOTVrTWlvV1J3QldnSWZSY2VXNnplcTMteFZ1LWtkdXdsNGpBdVdRSldxc1NhYkl6QXd1MExsV0dPMU03dFJaVmppZjAzYlJUUmczcGlnYkFmZ0lHdld1T0NQcGdOdjVBeEJjbFVra3hzel90TVNF?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOcEVqRXpOQ2NSeklfaGJTQ2xWVVdId2pxQjhzYVRieDBLWFRScTZqQ2RRc3llWlRRazgzRlQtRmRhMF9hN3RHU2FLNnBPQnhHbkd1WEFIMzZSLXR2UDB6OEpMd1FmUHFGaW45c3NIM3ZZT09xU0RkYlNETjAyRjNUT3RDUzAxcndyT1lIaVpQNXhTbkVCdUhXXw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQeDYxc1RyN0VhOG8tRjY4SFNpN250YWU5MzMxeXJuekEzVEhZWkw1SzRlWXdZRFRvLUw5T0RJa2xTUUR5empaMWt5YW9DWk1RZDIyQ1p0TnBicUMzSWM2V0hGS1dRR1hrVnFrOFBUUHNPNXZsOU51UkI0MU9oNjR6WUlUTVhyb253bURpWG1wMi1ZUm1CbDhSdDk1U1k?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQa2NhTUZEN1ZLTGtob3gyZDNoUTZzelJ6VFJiX3BOTFpiVm4zMEVOd3BqVThoQ0V0b1VVTTBuQkFTdUpnY0I3MjBkUEhTWTdHcHFUMWNmZGFuUk1sV19fbDFMTTlkVDN5clN0UzZkTnJxLWtzRGt0SjRFLWpMV1J1ZUdkc25CdGZsdDJlclVwbVh2SEFnZW5JRVJTVXR5NnBDM3J3RjR3?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPQ2YwOUE3aFRuZ1plVFMyU2g4OE1RbU14WG9TSGk4ZEZFdk11NlFNQm9rd0J5YnlDVDh3V0NPTDRMU2hoNlNHenRzTzd4T3BmN0xuZzM4cmY0Q2UwNjBOTkFMMjlXOU9Ec3lfSnR3RTJzN2RZUURRZGxZLUtfbloxWW5ZZDg3Y2o1UnhGSlQtbXlkOGM5THVSX0ZB?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQVVRvWXpnWGd4cURvSzZfYW5YT09ibkMyVG9rakpSM0psRFJoZlBRaGUxRFVfRWgtYUtMUlhTZkFoOHlNXzNPN000cHVqOUdhVTJiQ2tfR2d0c1A5MTFLRXZDaS1mS2RJVlRYQzZ5cXphTjZmZWNGWE5RQkpLbnEtel9qRmoweUFPdk1OUS1GcThZUXlDcTZoVHo5YUZVQlh4WmctN3ZRblFuRHd4U3NycW5LVnlsX25xYzBoZ0k4X0xXR2h3WjNyd1lwU3F0Z3ZrMXA3eFd4RE5vcm1hUEE?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPODRNZk0xRmpuTERpM0lHeHN3My1MeG1YX0xJeW1KVTVQMEdjOEIxZDZKdjJfMGJxenduXzdvQjJDSy1nS2ZqZ0JXMHNnNFl1N0xfcFlzS0twZGNhMXJ1LUlQdnlMM1c3LXMzRzMyTG9aNlBteG9reENaMVk5SmRfSTlHT29UWno0VkxTVGlXX0VQMFp4QllNRkpjODE?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPRmlyTEFTaVZhTDZVcU1VU1VvcllWMy0xUWtsWHQ0VFR2U3JBelFFdmNibXJrODVROU1KUVQ3Q1dYV0QzMklTXzVnamR0bTQ2MFNDMENQdVMxcUZsM2hTSm5wU0E1ZlNySDEwSFE4bmxIOVQtZVFyb1ZtbjN0dlNVWll6V1cwRDVXVlNOZmhkTzRWTFM3bjlQZ3VhWXhHdHo2RHQ3WQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPS0Q4c0M1bThhSVg5RDExWFBoVDZZZWh2V2tZMXMzU3JGM09HT2g4enRpWDNtaHRpVHZMNFBHbWJYVzdNT1l6N3I2QjJKbHdRdjFpZG03ZktZbkVBWmdGazRycmU1dUJ4dG9qSlJFdXhZWVBTOGJlb3Z5eG9SUl9yMkRXMWUxQ3FBdEo4OG5ES0dHc3B0ODZNM2hIakkxZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
