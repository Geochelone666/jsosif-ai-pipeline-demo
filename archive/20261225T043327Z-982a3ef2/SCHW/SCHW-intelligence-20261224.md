# SCHW Intelligence Report

- ticker: **SCHW**
- Report as_of: **2026-12-24**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/SCHW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SCHW/key-statistics/
- AI analysis snapshot as_of: **2026-12-24**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-25T04:34:09.917610+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 13, 'rule': 3, 'ai': 7, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/SCHW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 13 unique headlines; 10 named publishers; 0 exact duplicates; 13 HTTPS source links; largest publisher share 30.77%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 95.5400 |
| Return 1D (%) | 0.2203 |
| Return 1W (%) | 3.8930 |
| Return 1M (%) | 1.7357 |
| Return YTD (%) | -3.0878 |
| Return 1Y (%) | -4.9338 |
| Annualized volatility (%) | 26.1537 |
| Beta vs SPY | 0.4231 |
| Max drawdown (%) | -22.5253 |
| Sharpe (rf=0) | -0.0627 |
| Downside deviation (rf=0, %) | 19.7716 |
| Sortino (rf=0) | -0.0829 |
| Historical VaR 95% (1D, %) | 2.5277 |
| Historical ES 95% (1D, %) | 3.9438 |
| Correlation vs SPY | 0.2565 |
| Tracking error vs SPY (%) | 26.8824 |
| P/E (trailing) | 16.33 |
| P/B | 3.64 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 16.90 |
| Forward P/E (estimate) | 12.36 |
| Gross margin (%) | 97.51 |
| Operating margin (%) | 51.11 |
| Return on equity (%) | 21.11 |
| Free cash flow yield (%) | N/A |
| MA50 | 91.7350 |
| Close vs MA50 (%) | 4.1478 |
| MA200 | 95.8397 |
| Close vs MA200 (%) | -0.3127 |
| RSI (14, Wilder) | 60.0526 |
| MACD (12,26) | 0.5076 |
| MACD signal (9) | -0.0136 |
| MACD histogram | 0.5212 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SCHW': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 95.5400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.2203 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.8930 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.7357 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -3.0878 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -4.9338 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.1537 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.7716 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0829 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5277 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9438 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2565 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.8824 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4231 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -22.5253 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0627 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.3608 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.5060 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 51.1070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 21.1130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.3316 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 60.0526 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.5212 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 4.1478 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.3127 -> Slightly below the moving-average trend level.

## TAILWINDS

### Charles Schwab Stock Rises As Company Addresses Thinkorswim Outage
- Summary: Charles Schwab Stock Rises As Company Addresses Thinkorswim Outage
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxOZXZBOXcwZXlNb2loTlVwb1QxRGtncFlFRnBpaVd0MTBrNUNoeXMtOEVpMHJiV3QxbUp2WGF3OExSNGVXTnRZRHowMFBZSmhTcktJRS05c050YVNWRElsZjFGT2xqaElmblFGcUNzU3k1NVJRYzlWUjdfUWxxUFc5T1BFblNEZl8yTmpKcERSZGZNQjFEd3pHNnd3MVA4TWJRMk1YdFZCTjItRThwSWVaeUVuRXVuRkpqdktFRU9vWG1ZVlJkSlE?oc=5>

### Charles Schwab: Take Advantage Of The New Interest Rate Environment With This Stock
- Summary: Schwab promotes a stock as a good buy in the current interest rate climate.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQb0tib3UzMV9rbFRMS1FOS3NvSXJhdVZKOUFLa2VaZndhSUE4akdaRmV3ZzRkUTVnRm5jMlhWTk9oZjdkZWZjQjZxSEc0MHVtV1AzOHhTUUx6N3BCTVNaY2Uwa01mYk9GRks4ZTZsbVhrTzQ0Q2dJYnpfZlRPMVl6QVEyT0FKZlU2UFFLTC1RTzBPOGxwWnZrblVubGZZNEprTTBDVWFuU2tXNEhsMl9iYmRyUkxKYlJHTjZ2by1YV2E?oc=5>

### Charles Schwab Says Thinkorswim Issues Fixed After Platform Faces Second Reported Disruption In A Week — Retail Traders Are Talking About Switching Brokers
- Summary: Schwab confirms Thinkorswim platform issues were resolved after a second disruption this week, addressing trader concerns about switching brokers.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxOODBSTVdVbjZ3dG1LWXpBOUw2aUdqUmdTOU1EU3pfc0JZc2VDZm9EWnMtY24yZHMwbXZlcTJlRVdYQS1XQkdTajgwcG0yUGMyNm1PODJ1Z2xOQ3Z6MkRSUlhSeFZaWkFubFN2RE5xeG14TmtnOVMzSkFkMTRGUHVTVjVxcGFlYlFTSjFBLUc2S08yRXU0N0tYSHFwREZBalJ4Qk01d1BB?oc=5>

## HEADWINDS

### Thinkorswim Trading Outage Linked To Suspicious Activity, Schwab Says
- Summary: Schwab’s Thinkorswim platform experienced an outage linked to suspicious activity.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPcVN3WHhUWDVDekdZZnJqN2RJSmVpbDBuVXBmbzR4ZkRJZF8zWUF6MEZjOW5aN2RFZ0FQVkR6RHpYTWxjbTF0RlNLa3ZZa1RON3Nmb01QWWpQd2ZJcERaQS1BdnBFNEhCMjN2c2l2cHVUbUZFZktoUzFSNkdDaW54RWNVbWJ6RzRNdU5aMHkyVUJHYTdwT1RvMw?oc=5>

### What Charles Schwab (SCHW)'s Thinkorswim Outages Mean For Shareholders
- Summary: Service outages on Thinkorswim platform negatively impact shareholders' experience and confidence.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQZjJId19LcGVhdHNkX3JTSnlETTAyVDdRUlNEX1EzUnNuRjVKVFM1VFNrM1hSM2NLS3NXT3RCWWdUNDVoaGhyRThtdXVyY1dYNEM5Z0xHVE90LVZqTWRmQTBJM1pITDBGQ3ZnaVNZZnladEU3V3d2RE1abnUtdEg1LTRKalZxdFQ1SjZmRDFxZzZKMG9sT1Uyc3FLVXNiZGlxZzItX2I4MA?oc=5>

### Charles Schwab (SCHW) Hit By Another Thinkorswim Outage, Is The Stock Still Cheap?
- Summary: Repeated Thinkorswim outages raise concerns about platform reliability and shareholder value.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPRm1WZWtFSjRReDg3TzJQWWR1Vmd2MHA2b2Z4UEgzRnljVUtQcHpBeGtMMlhBeXJQRlhOZ0RsdzNwMDVZaHNYWWtlYU1GcUY0SFNxQzhncnR5MXJwU2liWUNqVzF6bzVZcnhTZzhuTVNNVFUwNW1OUDlObV9CN3FyQmNFNHZ1MjIwdHhYLVpxMHR0T3J0dVpxSldBZ0g?oc=5>

## CATALYSTS

### Charles Schwab (SCHW) Stock Looks Like A Bargain On Earnings Power
- Summary: Charles Schwab (SCHW) Stock Looks Like A Bargain On Earnings Power
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQcXJhRDQ4VkJTcHdMU3k3bnNkNEpZYTBHR0RKZ3hzWS1FS1lJWkExWlJTck1DSVN0TjJicS1CNF92T0JSNXFBZ2x5UDg5eGFNb0ZhTEZ2T0QzN2lCdUJsclFiLU1nTXZXQkx2aHgxRVd5RE9lMGVNNkNEVU1ERVJhSVNGMFFETHhuajMxZ3NtRk5ZdXM0SWNYb1BuSGQ?oc=5>

### Charles Schwab (NYSE:SCHW) Shares Bought by Rep.
- Summary: Charles Schwab (NYSE:SCHW) Shares Bought by Rep.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxNVDhpbExxaXFEaDdKN25zaXlqamQ1ck9uWi1YWE9QRnFBODctWUVGUkU1c1k3RGNOZFdtNzExNmlRdGVDTEw4MVRCMi1FNTBhUFpMUmR2Zm4tSGw3YjhsX0lLN09DTGFDNEcyVzZ4YU5FMGJhbzZ6UGJVVE5Gd28xYkdRN3hZNG1YQkZuLXQybVpJVGRZVFJWNF9ieWNfeXNseXdkbi1NYjQ5RHpL?oc=5>

### Charles Schwab Sold $208M of SCHW Stock; Now Worth $198M
- Summary: Schwab sold $208M of its own shares, reducing treasury holdings and altering ownership structure.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxNT0hJSS1NanExWE1GdTlORWstVkFMRGVPUXFHWDdyV3M4RUFibW9Wc0JJa0czTTUxeFRzVFpULTJEaE41MGwxS1hnMi1xck15QjNYMG5tVjI2elNHYWhUYmZHODlvSHR5MVZtNTI1dlhXX0dRN2trV044eF9WdEJxMzNXcjhSRzB2?oc=5>

## RISKS

### Why Charles Schwab (SCHW) Is Getting Attention Today
- Summary: Schwab is in focus due to recent operational and regulatory developments.
- Date: 2026-12-19 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxOcEVaWFlvR01kejZ4MUJjOWx5V0pWMnZ4VHIxR3RVWFdVS283ZGE0TjN3ODJSZVkwT00zbXk0aHJESFJRa19RcmRKdHduS2lwcjJZUmN5a000OFpCLXpZcHM3eG5saVA0cjRrOS1uZDZKdUR3dDBwUExNbVZIbzBtbzhEelRZbVp6UUt2Vk1uUk85WEZPUXo5cnBfdXd5anpvTnBOOEQtWmx1UkFJV1hoaFNyU0k3cmFjaTBOdUFkbkFwZ0tjN0JJYlFUWW1xNjNL0gHWAUFVX3lxTE1TbHd5SzlzazBBd2ZsbUVRUDhSZmlydkJpbGRVdVM2bHNXb2tHM0dEVHNtYXNXc29ISGRqMFZMekVvUmVKVW1ZWUdmMnlrZlVBMnBNM3BNejIwdVA4eHI4anQ2dWlHakl5cVRzWVRTeUI4MDhaMjhqMFRuWkNKYzRKMTJBbkwzY0VsVmppSHlqemJFVGhNRG1WaTJERVV1RUljNGY3c0Q1Ym1NMXVqU3NJQnNBQ3ViOUFVMllhOHEzSC14bWdpWjhScnZOVklIU0ZleTRwLWc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SCHW** | **16.33** | **3.64** | **N/A** | **16.90** | **164,902,780,928.00 USD** | **-4.93** |
| IBKR | 31.15 | 6.04 | N/A | 13.50 | 141,197,328,384.00 USD | 26.21 |
| HOOD | 35.32 | 6.90 | N/A | 11.80 | 69,013,651,456.00 USD | -36.37 |
| LPLA | 14.43 | 3.46 | N/A | 17.80 | 19,971,692,544.00 USD | -31.05 |

Peers fetched as_of: 2026-12-24; SCHW reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-24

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
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOODBSTVdVbjZ3dG1LWXpBOUw2aUdqUmdTOU1EU3pfc0JZc2VDZm9EWnMtY24yZHMwbXZlcTJlRVdYQS1XQkdTajgwcG0yUGMyNm1PODJ1Z2xOQ3Z6MkRSUlhSeFZaWkFubFN2RE5xeG14TmtnOVMzSkFkMTRGUHVTVjVxcGFlYlFTSjFBLUc2S08yRXU0N0tYSHFwREZBalJ4Qk01d1BB?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPcVN3WHhUWDVDekdZZnJqN2RJSmVpbDBuVXBmbzR4ZkRJZF8zWUF6MEZjOW5aN2RFZ0FQVkR6RHpYTWxjbTF0RlNLa3ZZa1RON3Nmb01QWWpQd2ZJcERaQS1BdnBFNEhCMjN2c2l2cHVUbUZFZktoUzFSNkdDaW54RWNVbWJ6RzRNdU5aMHkyVUJHYTdwT1RvMw?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQZjJId19LcGVhdHNkX3JTSnlETTAyVDdRUlNEX1EzUnNuRjVKVFM1VFNrM1hSM2NLS3NXT3RCWWdUNDVoaGhyRThtdXVyY1dYNEM5Z0xHVE90LVZqTWRmQTBJM1pITDBGQ3ZnaVNZZnladEU3V3d2RE1abnUtdEg1LTRKalZxdFQ1SjZmRDFxZzZKMG9sT1Uyc3FLVXNiZGlxZzItX2I4MA?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPRm1WZWtFSjRReDg3TzJQWWR1Vmd2MHA2b2Z4UEgzRnljVUtQcHpBeGtMMlhBeXJQRlhOZ0RsdzNwMDVZaHNYWWtlYU1GcUY0SFNxQzhncnR5MXJwU2liWUNqVzF6bzVZcnhTZzhuTVNNVFUwNW1OUDlObV9CN3FyQmNFNHZ1MjIwdHhYLVpxMHR0T3J0dVpxSldBZ0g?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQcXJhRDQ4VkJTcHdMU3k3bnNkNEpZYTBHR0RKZ3hzWS1FS1lJWkExWlJTck1DSVN0TjJicS1CNF92T0JSNXFBZ2x5UDg5eGFNb0ZhTEZ2T0QzN2lCdUJsclFiLU1nTXZXQkx2aHgxRVd5RE9lMGVNNkNEVU1ERVJhSVNGMFFETHhuajMxZ3NtRk5ZdXM0SWNYb1BuSGQ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNVDhpbExxaXFEaDdKN25zaXlqamQ1ck9uWi1YWE9QRnFBODctWUVGUkU1c1k3RGNOZFdtNzExNmlRdGVDTEw4MVRCMi1FNTBhUFpMUmR2Zm4tSGw3YjhsX0lLN09DTGFDNEcyVzZ4YU5FMGJhbzZ6UGJVVE5Gd28xYkdRN3hZNG1YQkZuLXQybVpJVGRZVFJWNF9ieWNfeXNseXdkbi1NYjQ5RHpL?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxNT0hJSS1NanExWE1GdTlORWstVkFMRGVPUXFHWDdyV3M4RUFibW9Wc0JJa0czTTUxeFRzVFpULTJEaE41MGwxS1hnMi1xck15QjNYMG5tVjI2elNHYWhUYmZHODlvSHR5MVZtNTI1dlhXX0dRN2trV044eF9WdEJxMzNXcjhSRzB2?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxOcEVaWFlvR01kejZ4MUJjOWx5V0pWMnZ4VHIxR3RVWFdVS283ZGE0TjN3ODJSZVkwT00zbXk0aHJESFJRa19RcmRKdHduS2lwcjJZUmN5a000OFpCLXpZcHM3eG5saVA0cjRrOS1uZDZKdUR3dDBwUExNbVZIbzBtbzhEelRZbVp6UUt2Vk1uUk85WEZPUXo5cnBfdXd5anpvTnBOOEQtWmx1UkFJV1hoaFNyU0k3cmFjaTBOdUFkbkFwZ0tjN0JJYlFUWW1xNjNL0gHWAUFVX3lxTE1TbHd5SzlzazBBd2ZsbUVRUDhSZmlydkJpbGRVdVM2bHNXb2tHM0dEVHNtYXNXc29ISGRqMFZMekVvUmVKVW1ZWUdmMnlrZlVBMnBNM3BNejIwdVA4eHI4anQ2dWlHakl5cVRzWVRTeUI4MDhaMjhqMFRuWkNKYzRKMTJBbkwzY0VsVmppSHlqemJFVGhNRG1WaTJERVV1RUljNGY3c0Q1Ym1NMXVqU3NJQnNBQ3ViOUFVMllhOHEzSC14bWdpWjhScnZOVklIU0ZleTRwLWc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
