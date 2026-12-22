# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:30:20.050948+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 3, 'ai': 10, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 6 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 47.62%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 577.7400 |
| Return 1D (%) | 0.2725 |
| Return 1W (%) | 2.9142 |
| Return 1M (%) | 1.3579 |
| Return YTD (%) | 14.9388 |
| Return 1Y (%) | 16.8261 |
| Annualized volatility (%) | 15.1362 |
| Beta vs SPY | 0.1242 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 1.0388 |
| Downside deviation (rf=0, %) | 10.1358 |
| Sortino (rf=0) | 1.5512 |
| Historical VaR 95% (1D, %) | 1.4033 |
| Historical ES 95% (1D, %) | 2.0253 |
| Correlation vs SPY | 0.1301 |
| Tracking error vs SPY (%) | 20.4440 |
| P/E (trailing) | N/A |
| P/B | N/A |
| EV/EBITDA | N/A |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | N/A |
| Operating margin (%) | N/A |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | N/A |
| MA50 | 562.6754 |
| Close vs MA50 (%) | 2.6773 |
| MA200 | 510.0357 |
| Close vs MA200 (%) | 13.2744 |
| RSI (14, Wilder) | 57.8708 |
| MACD (12,26) | 0.8884 |
| MACD signal (9) | 1.6387 |
| MACD histogram | -0.7503 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 577.7400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.2725 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.9142 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.3579 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 14.9388 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 16.8261 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1362 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.1358 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5512 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4033 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0253 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1301 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.4440 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1242 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0388 -> Strong risk-adjusted return.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.8708 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.7503 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.6773 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 13.2744 -> Clearly above the moving-average trend level.

## TAILWINDS

### Berkshire Hathaway Vs. The S&P 500: Five Years Later (NYSE:BRK.B)
- Summary: Comparison of Berkshire’s performance versus S&P 500 over five years, highlighting relative returns.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPdjhXR1hEUF94TUNNX1FQZjV0bEVNMWtIMkxrNWVpZS1aMU9XM0t6bkw4LXBxZDd0ZVV0VkZ6RzFCcERFVnpBSlZMSFNxQ3VlUVVlTG1LcmoxWS1IbHVsdThFLS1RYmNqaE1fS0dJRFcyaGVMWFItb0ZkY1FlYUhZMzlVenpRZWROclN2TXo1OA?oc=5>

### Berkshire Buys More Delta Shares: What Makes the Airline Stand Out?
- Summary: Berkshire increases Delta holdings, strengthening its investment in the airline.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQYk92R0J3QUdiT0lNWndwMGlQRFB4V3J4VDlGbm9sT01BZ0FVMXBPVUxsZzlaaXl4b2hUbHJSZUNUOThyRkxtVEd2NVBZZUFYNzlPT0lqaVVOWi04N3ZZNDVyQklPdzcwX0swT3VDMmd6RkREQXF4SlNGMVRyNWZ2anJWX3BHWlNMRXBOeFEydmV5U2phdW9ONzloQTVCUQ?oc=5>

### Berkshire Hathaway Can’t Stop Buying Delta Stock. It Now Owns More Than 10%
- Summary: Berkshire continues to acquire Delta shares, boosting its stake in the carrier.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxOeTBZRWdMVFhPdkZ0dWxWam82STRFdEU5RU8wRFBaX2lmcEtZb2FQRUFRSlAwajZRLXQ4OEVRVVlNNmNSbl8tVUlGN25WZ2dmS0QyX0Y4ZGl1NElySHFDNTA4UmNKVjNHS0VPRlRLdlpzS0tmQktIRTBJN2ZNWWN5MExkbXNsTFdZV1luSUhGVjg1a01WM2tiRDE0S000bVh5SkFpNDNDUFZaQi1hM0RPODFGV2owNm8?oc=5>

## HEADWINDS

### Berkshire Hathaway Stock Fell Less Than the Nasdaq in Every Correction Since 1992. History Says It Usually Lags the Rebound.
- Summary: Berkshire Hathaway Stock Fell Less Than the Nasdaq in Every Correction Since 1992. History Says It Usually Lags the Rebound.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi-AFBVV95cUxQcTM4cXpWSENqb2l5UkdGN1ZtZ2dKZG1IMDdCT2c3V2o3alBSNUxZeVlNelRnZk1qYkhUZ2lzeGplWm5rWWJZY2owdzVpVVBwTzhoekRMaXVFSDVsMTB6MjRzWkVqRVZXamtZZTRta0d1YVJqTnktRERZTWV5eG9TM080YnlIN3JOVDdMMjU1aDVnSldKeXhQN1RIOEdwZjVVWFJhMEd1dHFYUXhPU19nYUVUc212aWhlRXItVVdQWDBQVzFndVpJdGNZRktuZGMtZF9TTVRoSGRIWjJ1My1xdy0wUVdIR0dibFNhTkwwcVBtTElWak5uRg?oc=5>

### 51% of Berkshire Hathaway's $304 Billion Portfolio Is in Just 3 Stocks
- Summary: High concentration in three stocks increases portfolio risk.
- Date: 2026-12-19 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOakhzbE5YTTF6SGVfSFVSeFF0Y2x4TUxjRUdUOHRsTGZJbVdxQUwwczB0VloyeDNXWGlxT1A3RTR5bFN6WVotREpGOG1tNTlhRk9ocVRPYmh0bmszQXJaNTB5YnFXRVJCSHlLYllpNFA4RTFod00yN0JSRnltSDFJUHlNMzBDTmdENk5tQV9PR1M1eW5fR3dhWVFId2hJR1ZH?oc=5>

## CATALYSTS

### Berkshire Hathaway Collects $600 Million a Year in Chevron Dividends. Retirees Can Build the Same Paycheck With $300,000
- Summary: Berkshire Hathaway Collects $600 Million a Year in Chevron Dividends. Retirees Can Build the Same Paycheck With $300,000
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxNblJsbVY5cTZXMWlscjRNbDlwS0hPa2kya0hVVXc0Ykd2eUlXQWZYQndNLXlHUnVFUm1JMUF4Y0Q1NmdzazJLWWI3dThDUkF2dExDaW1NSjhhSUw0b3lwbGUxNkk3UlVmYUYwb21DSy04Skp5amNleUhoVC1WTTQ3a0ExazZnOHBTU1g4Mk1sWTJuaC1GVEthdVd3empEZFJmV01OdzNxMTdSVHdIc2QxLXJzeTEwM0Z2YzJCUkZOMFF1WE14WEpETXM5X1FNUmcwbll0cFpvUEFOdE9hTlFWMUZrU0ZRZk5Fd1RZN09sTmFGUQ?oc=5>

### Berkshire Hathaway (BRK.A) Is Turning Rate Hikes Into Bigger Buybacks
- Summary: Berkshire Hathaway (BRK.A) Is Turning Rate Hikes Into Bigger Buybacks
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQeENzQXVsSjQxZzRTdUFpWmwyakhHZU9vVl9ERGFobGFTVktaemwtLXg4NjFicVJMTk15b0dTdEk3WF8wV0s2WjVzR3RIR0ZCSWprT2JYN2toTnZ6Snlyc1p2dXRhZzNwSi0tMFp2U2I5dVM4cVpuR1dWckg1a2p2RWVKVzg5VGJ0RWttRWdnRUh1a09UMVh5REU1dS1WR2Z0bGc?oc=5>

### Berkshire Hathaway Owns Alphabet. Here's Why Warren Buffett's Successor Might Buy More.
- Summary: Potential future acquisition of Alphabet shares.
- Date: 2026-12-20 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNWjBwRFFEQzlTQ2t2bkdZZUxxNmwtS3JRR2IybHRqbU5xUHRCYWVxM2NSSmQwek5YZkhRajgyQ2xsTW1hUGtlbHpMR3NFQVM4bFdUeHMzT0NpdGdGci1ZN1ZISTlnVVM4eDJmNTNIaTZDbFhpTTNfSlYydmtiVEcyeGF4MWsxWUU1bUVHaVJjeVNtejhHZUdfZnJjUFB6VlprTWV1ZkpR?oc=5>

### Berkshire Hathaway now owns 10% of Delta Air Lines
- Summary: Berkshire now owns 10% of Delta Air Lines.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNZktzeTk2VG5ELVpDcm9fbi1WWUd3cC1PLW9QcHF5Mm9uVFB0TXZnNTdRaVQ5dFNDbFFVLVd5YjFfZm5jS2FCVHlKSFNHdnkxUFlfVWNWemk3Qjd5SE0wb0x2THNqeGlHT2JGZlhad3JQd3MtVkpscXk5bVNrNG9sMDNZZjNfUEplajluNU40Ym5ZbGRBOEtsZVN5NTlNam5hOWdrekVwaEM5VGJFVkNtYURFcw?oc=5>

### Berkshire boosts stake in Delta Air Lines to 10.6% (BRK.B)
- Summary: Berkshire boosts stake in Delta Air Lines to 10.6%.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxONzh0OXVxMHZUYjdDdFNnZmlqajhTUG9KRkxjU3d1SERUWThTX1hxM3hkOVpjRjd0SjhLZkxTSmlrWHRiWjhiTTQzczVfNFROb1ppTUEzVzNDY0o5WC1FMUJwVEJPS2ZTcWZMaGpGVEZBbURRckFOMExTbi1jV1AzVUhsZVZEdw?oc=5>

### Berkshire Hathaway Stock Hasn’t Had a Losing Year Since 2015
- Summary: Consistent positive stock performance indicates strong market confidence.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOUnl3OVcyZ2JTelRYc0RuMjFkS0FmSHFPNU9aQmo0aFhnaF9LaG4zSDFWTXdSV2pUYWF6eDFfUXhRT0JJY082UHlxY1lGOWlEVnRURmN6UWUxRjNkcXVzZG85QUtnbE5RY05Ha2tydG9veDFSN1Bqcjl6ODBfVGZUeXV1NUVTR2pnQ29MVC1MVE9icXZneUdkMWhNay0?oc=5>

### Warren Buffett’s Former Right-Hand Man Shares 1-10 Scale for Evaluating Deals: ‘It Was All About the Moat
- Summary: Buffett’s former aide outlines a deal evaluation scale, emphasizing moat importance.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxOQnRKR0VrY3pDeUNUZ3ZaMjQwb1FSdjNsTi1sWkJFaWFac3RMSXJpNWJKOVlTamtKekxYdERuckdIVVV0RjJyeHEzQmhnb3BlTVNRSklnRmNZcV9JckRNY3Fud3U5MUhia3RCYmlUeHFVZUdnZWRsVm9jVG5SRFFNUXZpWWtZRk1nbS1MaVhWSUF2dmtKZll2eUpsX01ZVEtfV3ozR1BHLXh0VHVpYTgyd2RRVkp4RmxLQ0lPczdyRG1EZkswRjBOZ1ZoSTdHUkJrUlpBLUtzTHUxZUhlakV4dGJweTlfV3hhMkdVZzh3U2VGdw?oc=5>

## RISKS

### Berkshire Hathaway (BRKB) Stock Rose 34% in the Year After Charlie Munger Died. Can It Hold Up Without Warren Buffett?
- Summary: Stock surged post-Munger; future stability questioned.
- Date: 2026-12-15 | Impact: high | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPNld1Q1BocHdROFFIbTlZT2JOUzlESFI4ZUZSWVA2ZDhaT0JLXzBFakpGZjM4SHQzOFo3bU9ENE9aVUtqa2ZJQUtidXNHdDBWb1RYQjJqZ1JIZ1BJNk05RUptRzd6VVEwdmpYTU93dWFiQVM0REp3c1g5WURySGVNV1pIbjZTc1BObnR6Tk5KNXJLVVJUaVpSU2stMmRFaGJtNy1MSU42ajhqdkJZQWVGeFBUbTEwVHUyUGk1WHl2Q2o?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **N/A** | **N/A** | **N/A** | **N/A** | **N/A unknown currency** | **16.83** |
| MKL | N/A | N/A | N/A | N/A | N/A unknown currency | -15.13 |
| FFH.TO | N/A | N/A | N/A | N/A | N/A unknown currency | 16.25 |
| L | N/A | N/A | N/A | N/A | N/A unknown currency | -2.27 |

Peers fetched as_of: 2026-12-21; BRK-B reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-09
- Revenue (latest available single quarter): 105,647,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 22,112,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1067983/000119312526452412/brka-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMijwFBVV95cUxPdjhXR1hEUF94TUNNX1FQZjV0bEVNMWtIMkxrNWVpZS1aMU9XM0t6bkw4LXBxZDd0ZVV0VkZ6RzFCcERFVnpBSlZMSFNxQ3VlUVVlTG1LcmoxWS1IbHVsdThFLS1RYmNqaE1fS0dJRFcyaGVMWFItb0ZkY1FlYUhZMzlVenpRZWROclN2TXo1OA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQYk92R0J3QUdiT0lNWndwMGlQRFB4V3J4VDlGbm9sT01BZ0FVMXBPVUxsZzlaaXl4b2hUbHJSZUNUOThyRkxtVEd2NVBZZUFYNzlPT0lqaVVOWi04N3ZZNDVyQklPdzcwX0swT3VDMmd6RkREQXF4SlNGMVRyNWZ2anJWX3BHWlNMRXBOeFEydmV5U2phdW9ONzloQTVCUQ?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxOcmNJeWtqLVoxc2tkUVltVzhrdnp4dGRSZExTTE9TOEV5MlJrSjJQRXJBYkNfb1ZPT2dQS3hHRnFSeGgxMVJ2dXRUWVpxd09tMktmbVpBdmRsbTJuTERFeTUwVVhFQ2dHdk5JN0tiUnJoM05MdHRxZ3FpRW9lVFFKV2RJVGcyN2RXaGRUZ0t5MURDYXVtN1pCQVNfUjFOYWNsXzdNcFlnSTFzV25DbHFxcHhvNHhXOWgwYWNFTHdR?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxOeTBZRWdMVFhPdkZ0dWxWam82STRFdEU5RU8wRFBaX2lmcEtZb2FQRUFRSlAwajZRLXQ4OEVRVVlNNmNSbl8tVUlGN25WZ2dmS0QyX0Y4ZGl1NElySHFDNTA4UmNKVjNHS0VPRlRLdlpzS0tmQktIRTBJN2ZNWWN5MExkbXNsTFdZV1luSUhGVjg1a01WM2tiRDE0S000bVh5SkFpNDNDUFZaQi1hM0RPODFGV2owNm8?oc=5
- https://news.google.com/rss/articles/CBMi-AFBVV95cUxQcTM4cXpWSENqb2l5UkdGN1ZtZ2dKZG1IMDdCT2c3V2o3alBSNUxZeVlNelRnZk1qYkhUZ2lzeGplWm5rWWJZY2owdzVpVVBwTzhoekRMaXVFSDVsMTB6MjRzWkVqRVZXamtZZTRta0d1YVJqTnktRERZTWV5eG9TM080YnlIN3JOVDdMMjU1aDVnSldKeXhQN1RIOEdwZjVVWFJhMEd1dHFYUXhPU19nYUVUc212aWhlRXItVVdQWDBQVzFndVpJdGNZRktuZGMtZF9TTVRoSGRIWjJ1My1xdy0wUVdIR0dibFNhTkwwcVBtTElWak5uRg?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOSEo3SUZkUVhZYXdxZXVuYWtLTU9hZU9GNnpKY0Rtczg2TUxyV3NvVFctTktCdk9FQzJCbjUyVjNfdG80UE9jcHJTYXZZVDIxWUFWYVlxVElKZUlJZlIzY203dnZDMWVoWHE0YkdLWm5WUmdMaW00cm1kbGNKVFQwRGFMV3MxQi1oYlRqRk5Oai1jMjJpYmxFenNma0hqLUQt?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOakhzbE5YTTF6SGVfSFVSeFF0Y2x4TUxjRUdUOHRsTGZJbVdxQUwwczB0VloyeDNXWGlxT1A3RTR5bFN6WVotREpGOG1tNTlhRk9ocVRPYmh0bmszQXJaNTB5YnFXRVJCSHlLYllpNFA4RTFod00yN0JSRnltSDFJUHlNMzBDTmdENk5tQV9PR1M1eW5fR3dhWVFId2hJR1ZH?oc=5
- https://news.google.com/rss/articles/CBMi8gFBVV95cUxNblJsbVY5cTZXMWlscjRNbDlwS0hPa2kya0hVVXc0Ykd2eUlXQWZYQndNLXlHUnVFUm1JMUF4Y0Q1NmdzazJLWWI3dThDUkF2dExDaW1NSjhhSUw0b3lwbGUxNkk3UlVmYUYwb21DSy04Skp5amNleUhoVC1WTTQ3a0ExazZnOHBTU1g4Mk1sWTJuaC1GVEthdVd3empEZFJmV01OdzNxMTdSVHdIc2QxLXJzeTEwM0Z2YzJCUkZOMFF1WE14WEpETXM5X1FNUmcwbll0cFpvUEFOdE9hTlFWMUZrU0ZRZk5Fd1RZN09sTmFGUQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQeENzQXVsSjQxZzRTdUFpWmwyakhHZU9vVl9ERGFobGFTVktaemwtLXg4NjFicVJMTk15b0dTdEk3WF8wV0s2WjVzR3RIR0ZCSWprT2JYN2toTnZ6Snlyc1p2dXRhZzNwSi0tMFp2U2I5dVM4cVpuR1dWckg1a2p2RWVKVzg5VGJ0RWttRWdnRUh1a09UMVh5REU1dS1WR2Z0bGc?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNWjBwRFFEQzlTQ2t2bkdZZUxxNmwtS3JRR2IybHRqbU5xUHRCYWVxM2NSSmQwek5YZkhRajgyQ2xsTW1hUGtlbHpMR3NFQVM4bFdUeHMzT0NpdGdGci1ZN1ZISTlnVVM4eDJmNTNIaTZDbFhpTTNfSlYydmtiVEcyeGF4MWsxWUU1bUVHaVJjeVNtejhHZUdfZnJjUFB6VlprTWV1ZkpR?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNZktzeTk2VG5ELVpDcm9fbi1WWUd3cC1PLW9QcHF5Mm9uVFB0TXZnNTdRaVQ5dFNDbFFVLVd5YjFfZm5jS2FCVHlKSFNHdnkxUFlfVWNWemk3Qjd5SE0wb0x2THNqeGlHT2JGZlhad3JQd3MtVkpscXk5bVNrNG9sMDNZZjNfUEplajluNU40Ym5ZbGRBOEtsZVN5NTlNam5hOWdrekVwaEM5VGJFVkNtYURFcw?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxONzh0OXVxMHZUYjdDdFNnZmlqajhTUG9KRkxjU3d1SERUWThTX1hxM3hkOVpjRjd0SjhLZkxTSmlrWHRiWjhiTTQzczVfNFROb1ppTUEzVzNDY0o5WC1FMUJwVEJPS2ZTcWZMaGpGVEZBbURRckFOMExTbi1jV1AzVUhsZVZEdw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOUnl3OVcyZ2JTelRYc0RuMjFkS0FmSHFPNU9aQmo0aFhnaF9LaG4zSDFWTXdSV2pUYWF6eDFfUXhRT0JJY082UHlxY1lGOWlEVnRURmN6UWUxRjNkcXVzZG85QUtnbE5RY05Ha2tydG9veDFSN1Bqcjl6ODBfVGZUeXV1NUVTR2pnQ29MVC1MVE9icXZneUdkMWhNay0?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOcjJHM2JSMkRJeEstSHIycWZub3luTHJEV0wxZ0pvN2YzSnBTNFQxallPeG9ET1VDRDhHZjc3SlNHSlp1MWE3aFlCQXVNc2hiY0UwOHc0RmdOLUhSbG9IQXFaQzhsUXF3MXI4QlBicDNReG5IaV93azVtTE50RGJTcHlvZWpmSFhCMVl3MDBUTWxpR183VlBiZGFULVpYQVhsbThtN2xR?oc=5
- https://news.google.com/rss/articles/CBMi8gFBVV95cUxOQnRKR0VrY3pDeUNUZ3ZaMjQwb1FSdjNsTi1sWkJFaWFac3RMSXJpNWJKOVlTamtKekxYdERuckdIVVV0RjJyeHEzQmhnb3BlTVNRSklnRmNZcV9JckRNY3Fud3U5MUhia3RCYmlUeHFVZUdnZWRsVm9jVG5SRFFNUXZpWWtZRk1nbS1MaVhWSUF2dmtKZll2eUpsX01ZVEtfV3ozR1BHLXh0VHVpYTgyd2RRVkp4RmxLQ0lPczdyRG1EZkswRjBOZ1ZoSTdHUkJrUlpBLUtzTHUxZUhlakV4dGJweTlfV3hhMkdVZzh3U2VGdw?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPNld1Q1BocHdROFFIbTlZT2JOUzlESFI4ZUZSWVA2ZDhaT0JLXzBFakpGZjM4SHQzOFo3bU9ENE9aVUtqa2ZJQUtidXNHdDBWb1RYQjJqZ1JIZ1BJNk05RUptRzd6VVEwdmpYTU93dWFiQVM0REp3c1g5WURySGVNV1pIbjZTc1BObnR6Tk5KNXJLVVJUaVpSU2stMmRFaGJtNy1MSU42ajhqdkJZQWVGeFBUbTEwVHUyUGk1WHl2Q2o?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
