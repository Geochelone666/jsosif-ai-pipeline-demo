# ENB Intelligence Report

- ticker: **ENB**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/ENB/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ENB/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:45:52.761423+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 5, 'ai': 6, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/ENB** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 8 named publishers; 1 exact duplicates; 12 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 48.7100 |
| Return 1D (%) | 0.4951 |
| Return 1W (%) | 1.2471 |
| Return 1M (%) | 5.3708 |
| Return YTD (%) | 7.4749 |
| Return 1Y (%) | 6.6720 |
| Annualized volatility (%) | 18.3316 |
| Beta vs SPY | -0.0753 |
| Max drawdown (%) | -19.8462 |
| Sharpe (rf=0) | 0.4451 |
| Downside deviation (rf=0, %) | 12.8532 |
| Sortino (rf=0) | 0.6348 |
| Historical VaR 95% (1D, %) | 1.8065 |
| Historical ES 95% (1D, %) | 2.5127 |
| Correlation vs SPY | -0.0621 |
| Tracking error vs SPY (%) | 24.4807 |
| P/E (trailing) | 23.31 |
| P/B | 2.51 |
| EV/EBITDA | 13.24 |
| Revenue growth (%) | 44.00 |
| Forward P/E (estimate) | 22.02 |
| Gross margin (%) | 30.20 |
| Operating margin (%) | 12.82 |
| Return on equity (%) | 9.85 |
| Free cash flow yield (%) | N/A |
| MA50 | 47.0494 |
| Close vs MA50 (%) | 3.5294 |
| MA200 | 50.6539 |
| Close vs MA200 (%) | -3.8375 |
| RSI (14, Wilder) | 61.5159 |
| MACD (12,26) | 0.3659 |
| MACD signal (9) | 0.1311 |
| MACD histogram | 0.2349 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ENB': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 48.7100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.4951 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.2471 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.3708 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 7.4749 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 6.6720 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 18.3316 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 12.8532 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6348 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.5127 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0621 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.4807 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0753 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.8462 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4451 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.0160 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 30.1950 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 12.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.8490 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.3062 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 61.5159 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.2349 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.5294 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -3.8375 -> Slightly below the moving-average trend level.

## TAILWINDS

### Enbridge forecasts higher 2027 core profit, reaffirms medium-term growth targets (ENB:NYSE)
- Summary: Enbridge forecasts higher 2027 core profit, reaffirms medium-term growth targets (ENB:NYSE)
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxORnpOdmgtaExxS1FtVnNhUFlDek5tYlZIV3ZWZFVaU3hYN2RIZW5JSXdBUmZjMDRUWHNkSHZsTnlBeE5DalZBelJtcE1ISF9GaWRxbGpoV3Vyczk4R0FuSHVmWTFZN2tLUXZmZ3N4Um1zZ1R6d2JOOEg0V1hwOXhIOERNMGtEOW9KYXVmRk5VejRpUnVGZExFcE9BZVZyUmEyYmNfeGtVY2p2akdCOTh1TkU2U3luMG9K?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Enbridge Announces 2027 Guidance and Dividend Increase
- Summary: Enbridge Announces 2027 Guidance and Dividend Increase
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxPMmZxc2lQWVd5aGxqbjdnUlhhRzY2S0lZNUw0S1hPRWl1czZ4d3BhQ3VzZTNZV0FtWUUxbEhCZFNfUmlXXzZLR1NWeUlaX2hhN2MzS2JFSTQxaW1zekpmejJtdWVBdmJUVkpIOG4taWJUVHNrZVNhN2o2d21nRHBqalptSVBFbXJaNVE5V2RkaUJpMktfcFdrQWJCVjJ5SnZDNU1vQmNKZjVETVdGaVNwcGhzbVpJcFlGR2NHSlJWNkUxOFl0Q0V4eUlxRG9YUlJpVVVQZnZTWQ?oc=5>

### Enbridge Raised Its Dividend for the 32nd Straight Year. Here's What Its 2027 Guidance Says About the High-Yielding Payout.
- Summary: Enbridge Raised Its Dividend for the 32nd Straight Year. Here's What Its 2027 Guidance Says About the High-Yielding Payout.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNTWhtOFBzR2wxUzl4NXd4WG1aSDlfMHVOSnZVSDdHRndnMllVQVlTMU1zaUVMclJySzBOQkxPckI1eUNtN21OWXF4R1RpTktZamx6N25zYTVXdWhZbU1CRGtfMmUtN1VJZkliLWZ6aVhacXBWbUtDd01zZ0lZLWVra3RiYTNUbU9rTW0tOG56UnFoazV5eVlmckk4Rk5Hb2w4WlIwYWZ3?oc=5>

### Enbridge Raises Dividend by 3.1%, Unveils 2027 Financial Guidance
- Summary: Enbridge Raises Dividend by 3.1%, Unveils 2027 Financial Guidance
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxOMXU4ZWVoZ1dhMTcxYlNSVUZCU0FaTmhiTXg0cVZTZEtudmstaVpGMXBqNUc1S3p0ZzF0ZWlvRjIzRk5xMG9YRU0teXVfVUtiekNHTVRFUklncDRBQWRQNDByY2hIaW9Cd214bkw3akN3d2llYzg2aTdHSFBRUkJvQkVwbG5BdUdURmI1aWF4UC05aDR1RDNTV0JVU2JsT3NaU09RMXZXWkpHQ2w3STJxcVh5UlN6UzBmMldz?oc=5>

### Enbridge Inc. (ENB) Raises Quarterly Dividend 3.1% to $1.00 per Share
- Summary: Enbridge Inc. (ENB) Raises Quarterly Dividend 3.1% to $1.00 per Share
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOODYyWGdoN044RGIxNWVTeE81RGhJclZNWVM1ajJtTjBoQldCa2dhTklnOG5TQ2U3RjhMbkxKZ1ZUdldfeDJnQlJtMFZNcTBnRUhLX1NxNHJHQ0R1bTNHbFkyTGZudkN4akUzcnExay1UbWN3NHpZMjFLVXpiclI0by0tRHJBcTAtVlB0SG1nTFF6aGZxZlJsa1JJQ2ZnSUw5UWZTTFN3b0ROYkNOYTlwSXpwOWxjR0NfekpvUXZ2Q3g2cFZG?oc=5>

### Enbridge Inc (ENB) Stock forecasts
- Summary: Enbridge releases stock forecasts, indicating future performance expectations.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxOcXZFbklRV1pleXJGYnJSdTItTndqbnN2UXNxaHpHMlhXOENmU1hldEZSZnFaMUF0M3RkYTYtMmh3VjBGUzZIZWNIWHQ0N1FFaXVMLVhGRXhPaml6emhoR0hXS1UtajNvWEVPVWFDSDQ1eWxIMmpNbXlwZDJoTWRkSzZIOVhfdDBNNnFMU1ZkeVg?oc=5>

### Analysts Offer Insights on Energy Companies: Enbridge (ENB) and Williams Co (WMB)
- Summary: Analysts discuss Enbridge’s strategy and outlook.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi9AFBVV95cUxQR01yYVpQVUk2NmdHdll6bzNaX0k5Uk9rNVBwR210YjloMkFWZFpnX01JTU1keVhoZUxTenhKTnBwdmZ2Tlp6QUJSWEE4ZXViMG9qTV85YXZvaXIwUkF4NTd4dEY3bFhSYVdhcldHc2RzdE8zMUpJX296QVRZT01telZDZDVRb0RsdXVzM1FjRnAwbVp4Q1hQQmQ2SG5KS0txNkxPSjdqb0Q3ZUMwQlNYd0Q3QUJ5VHB6dVB2ZU92WlpKTHVXYTNabGdJTVRQOWdSRGE0T0x1LXd1aTVhUjM1ay1ZeUcyaWRyN01nclRtbUJlby1N?oc=5>

### Enbridge Inc. (ENB:CA) CIBC Maintains “Outperform” Rating on Adjusted Guidance
- Summary: CIBC keeps an Outperform rating for Enbridge, citing stable guidance and solid fundamentals.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7wFBVV95cUxNSnpzYjdSU1lYTzMtaW1rSjJBbUphVHRsZ0hjbnRqTjlCTl82RFF2X0V5X1lDcmotLUlaSnRwNS04VVRYem9ZWXZVcGlNcG9nY2tjSTV4NWFQbXhzeDdoRTBxNnFkZDdMOC1rVFFCMkxUQ3A2Smo0OC1Ha0puMUxKc1ViVXBJWDFHdlRRUGdPNmV5ZXBuTTBxWFYtdEpFMERYYjVxS2ZmOWdVbUZYSzBvMU13SE1Va1lmWlpPVW9iMGlaVno4a2JGcTFJd1pITFo3bElReGJrdGVoUUdIY1pKS3FsdExWWUNBMEQtNFBPYw?oc=5>

### Enbridge may participate in Canada’s Pacific Link pipeline if numbers work, CEO says (ENB:NYSE)
- Summary: Enbridge CEO indicates potential participation in Pacific Link pipeline contingent on financial feasibility.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxOaFR0UGQwdExSTEUyQ3Nfem1sNjMwZFZVdFRJTzlITzVJN19tRElXZmF2RHJFbnpTRjFkdk9hME9KWHRTZ2d2cDNia2tXMXpLWGVORGlrNmUzRDV2dUFxS09EcjFoVlpfanREVEkyYzVSLWRvUG1MUFNvSms3MEVuNktqaUNGbVRHS24yR2prc1F0eGFnaFNGNkJhWXZoUXp2TTNGTTdPTjU0a3ZvbW9MVHdYSUZKR0hrQUxhZQ?oc=5>

### For the 32nd straight year, Enbridge (ENB) is raising its dividend, effective March 1, 2027.
- Summary: Enbridge announces a dividend increase effective March 1, 2027, marking its 32nd consecutive year of raises.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNY09oY0Y4VGpTd1N2X0VvVFZvVkM4UnZCWUhYcEE5UnhpT01UNWRUamxXMXYtOHZZODNMWUU3UVBHUHY1VVNhRmRSelNTT09FU2NDQ3IzU3hvSm1LVzlvR1dLc0pjVkN6Zlp5Tmh3UDlxUEx3SEI2TTNhTGFxd3ZTWURjRFE1RHhVSldtT1FNV2F5cU5vQlhXM3licDB6NjBMU2c?oc=5>

### Why Enbridge (TSX:ENB) Shares Gained After It Forecast Higher Core Profit for 2027
- Summary: Enbridge raised 2027 core profit forecast, boosting shares.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPM0ZjTFFvdVBYRUV6TXJlUjFxNVdJNWtkTU5fMWJCR3Vjcy1fcENJTG01cHNsU05ScEZWdzNSZDVnSVdteVFlSGRBMmxObGU5a3l5UFNCRlNhOTBjOWRBMFdBdjNLNDdlYmJQTEYxOUtmdkdDQ2s2T1hzZHZxbnNPRmJFaWlMN2FOMDVCOEswbXNaQXg5V0xkd056VWdzcV9ZMTJDdkl6cGZKOGtsZGhv?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ENB** | **23.31** | **2.51** | **13.24** | **44.00** | **108,672,008,192.00 USD** | **6.67** |
| TRP.TO | 25.70 | 3.88 | 17.07 | 8.80 | 99,332,472,832.00 CAD | 31.14 |
| KMI | 20.41 | 2.35 | 14.04 | 9.30 | 74,116,087,808.00 USD | 26.51 |
| EPD | 12.37 | 2.65 | 10.84 | 49.30 | 80,549,191,680.00 USD | 21.22 |

Peers fetched as_of: 2026-12-08; ENB reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-06
- Next expected earnings: 2027-02-12 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-06
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/895728/000119312526450714/enb-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiuAFBVV95cUxORnpOdmgtaExxS1FtVnNhUFlDek5tYlZIV3ZWZFVaU3hYN2RIZW5JSXdBUmZjMDRUWHNkSHZsTnlBeE5DalZBelJtcE1ISF9GaWRxbGpoV3Vyczk4R0FuSHVmWTFZN2tLUXZmZ3N4Um1zZ1R6d2JOOEg0V1hwOXhIOERNMGtEOW9KYXVmRk5VejRpUnVGZExFcE9BZVZyUmEyYmNfeGtVY2p2akdCOTh1TkU2U3luMG9K?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxPMmZxc2lQWVd5aGxqbjdnUlhhRzY2S0lZNUw0S1hPRWl1czZ4d3BhQ3VzZTNZV0FtWUUxbEhCZFNfUmlXXzZLR1NWeUlaX2hhN2MzS2JFSTQxaW1zekpmejJtdWVBdmJUVkpIOG4taWJUVHNrZVNhN2o2d21nRHBqalptSVBFbXJaNVE5V2RkaUJpMktfcFdrQWJCVjJ5SnZDNU1vQmNKZjVETVdGaVNwcGhzbVpJcFlGR2NHSlJWNkUxOFl0Q0V4eUlxRG9YUlJpVVVQZnZTWQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNTWhtOFBzR2wxUzl4NXd4WG1aSDlfMHVOSnZVSDdHRndnMllVQVlTMU1zaUVMclJySzBOQkxPckI1eUNtN21OWXF4R1RpTktZamx6N25zYTVXdWhZbU1CRGtfMmUtN1VJZkliLWZ6aVhacXBWbUtDd01zZ0lZLWVra3RiYTNUbU9rTW0tOG56UnFoazV5eVlmckk4Rk5Hb2w4WlIwYWZ3?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxQUkJ3b00zb1VRc1BUMFJnLVh6TUhmcHAwUVJnMV8tVjZ3NzVtQU9ONm12dnd2alpEdlJ2Z3NlcVZaOGtkellEQ0FDaFNIQTMzU2JiRUJJOUlWSUdxdXJnMDBLWGpyVllXY202a2Nvd1VOaGd0bTNsRFJuTmpMYUhybUN3S19GQmtpa016SlJvaUFVME5RUVQ2SU9XekZWUG84V29acWNSWU5JWlZ1TGJmVmpOY2ZldWtZN0dvZjZfdFlXbkhILU10VDdsOTNMdnVoSzNPMFNpXzY?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxOMXU4ZWVoZ1dhMTcxYlNSVUZCU0FaTmhiTXg0cVZTZEtudmstaVpGMXBqNUc1S3p0ZzF0ZWlvRjIzRk5xMG9YRU0teXVfVUtiekNHTVRFUklncDRBQWRQNDByY2hIaW9Cd214bkw3akN3d2llYzg2aTdHSFBRUkJvQkVwbG5BdUdURmI1aWF4UC05aDR1RDNTV0JVU2JsT3NaU09RMXZXWkpHQ2w3STJxcVh5UlN6UzBmMldz?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxOODYyWGdoN044RGIxNWVTeE81RGhJclZNWVM1ajJtTjBoQldCa2dhTklnOG5TQ2U3RjhMbkxKZ1ZUdldfeDJnQlJtMFZNcTBnRUhLX1NxNHJHQ0R1bTNHbFkyTGZudkN4akUzcnExay1UbWN3NHpZMjFLVXpiclI0by0tRHJBcTAtVlB0SG1nTFF6aGZxZlJsa1JJQ2ZnSUw5UWZTTFN3b0ROYkNOYTlwSXpwOWxjR0NfekpvUXZ2Q3g2cFZG?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxOcXZFbklRV1pleXJGYnJSdTItTndqbnN2UXNxaHpHMlhXOENmU1hldEZSZnFaMUF0M3RkYTYtMmh3VjBGUzZIZWNIWHQ0N1FFaXVMLVhGRXhPaml6emhoR0hXS1UtajNvWEVPVWFDSDQ1eWxIMmpNbXlwZDJoTWRkSzZIOVhfdDBNNnFMU1ZkeVg?oc=5
- https://news.google.com/rss/articles/CBMi9AFBVV95cUxQR01yYVpQVUk2NmdHdll6bzNaX0k5Uk9rNVBwR210YjloMkFWZFpnX01JTU1keVhoZUxTenhKTnBwdmZ2Tlp6QUJSWEE4ZXViMG9qTV85YXZvaXIwUkF4NTd4dEY3bFhSYVdhcldHc2RzdE8zMUpJX296QVRZT01telZDZDVRb0RsdXVzM1FjRnAwbVp4Q1hQQmQ2SG5KS0txNkxPSjdqb0Q3ZUMwQlNYd0Q3QUJ5VHB6dVB2ZU92WlpKTHVXYTNabGdJTVRQOWdSRGE0T0x1LXd1aTVhUjM1ay1ZeUcyaWRyN01nclRtbUJlby1N?oc=5
- https://news.google.com/rss/articles/CBMi7wFBVV95cUxNSnpzYjdSU1lYTzMtaW1rSjJBbUphVHRsZ0hjbnRqTjlCTl82RFF2X0V5X1lDcmotLUlaSnRwNS04VVRYem9ZWXZVcGlNcG9nY2tjSTV4NWFQbXhzeDdoRTBxNnFkZDdMOC1rVFFCMkxUQ3A2Smo0OC1Ha0puMUxKc1ViVXBJWDFHdlRRUGdPNmV5ZXBuTTBxWFYtdEpFMERYYjVxS2ZmOWdVbUZYSzBvMU13SE1Va1lmWlpPVW9iMGlaVno4a2JGcTFJd1pITFo3bElReGJrdGVoUUdIY1pKS3FsdExWWUNBMEQtNFBPYw?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxOaFR0UGQwdExSTEUyQ3Nfem1sNjMwZFZVdFRJTzlITzVJN19tRElXZmF2RHJFbnpTRjFkdk9hME9KWHRTZ2d2cDNia2tXMXpLWGVORGlrNmUzRDV2dUFxS09EcjFoVlpfanREVEkyYzVSLWRvUG1MUFNvSms3MEVuNktqaUNGbVRHS24yR2prc1F0eGFnaFNGNkJhWXZoUXp2TTNGTTdPTjU0a3ZvbW9MVHdYSUZKR0hrQUxhZQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNY09oY0Y4VGpTd1N2X0VvVFZvVkM4UnZCWUhYcEE5UnhpT01UNWRUamxXMXYtOHZZODNMWUU3UVBHUHY1VVNhRmRSelNTT09FU2NDQ3IzU3hvSm1LVzlvR1dLc0pjVkN6Zlp5Tmh3UDlxUEx3SEI2TTNhTGFxd3ZTWURjRFE1RHhVSldtT1FNV2F5cU5vQlhXM3licDB6NjBMU2c?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPM0ZjTFFvdVBYRUV6TXJlUjFxNVdJNWtkTU5fMWJCR3Vjcy1fcENJTG01cHNsU05ScEZWdzNSZDVnSVdteVFlSGRBMmxObGU5a3l5UFNCRlNhOTBjOWRBMFdBdjNLNDdlYmJQTEYxOUtmdkdDQ2s2T1hzZHZxbnNPRmJFaWlMN2FOMDVCOEswbXNaQXg5V0xkd056VWdzcV9ZMTJDdkl6cGZKOGtsZGhv?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
