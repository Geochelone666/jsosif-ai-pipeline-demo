# NFLX Intelligence Report

- ticker: **NFLX**
- Report as_of: **2026-12-12**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/NFLX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NFLX/key-statistics/
- AI analysis snapshot as_of: **2026-12-12**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-13T11:43:14.122267+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 5, 'ai': 14, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261212T133627Z-f4c1c8fd/NFLX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 10 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 30.43%; oldest publication 2026-12-08

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 61.8900 |
| Return 1D (%) | 3.1672 |
| Return 1W (%) | 6.7437 |
| Return 1M (%) | -4.1060 |
| Return YTD (%) | -33.9910 |
| Return 1Y (%) | -34.2226 |
| Annualized volatility (%) | 35.3927 |
| Beta vs SPY | 0.3533 |
| Max drawdown (%) | -47.3699 |
| Sharpe (rf=0) | -1.0120 |
| Downside deviation (rf=0, %) | 25.3078 |
| Sortino (rf=0) | -1.4152 |
| Historical VaR 95% (1D, %) | 3.1881 |
| Historical ES 95% (1D, %) | 4.8608 |
| Correlation vs SPY | 0.1537 |
| Tracking error vs SPY (%) | 36.3626 |
| P/E (trailing) | 17.89 |
| P/B | 8.68 |
| EV/EBITDA | 16.51 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 16.47 |
| Gross margin (%) | 50.69 |
| Operating margin (%) | 31.30 |
| Return on equity (%) | 53.46 |
| Free cash flow yield (%) | 10.02 |
| MA50 | 63.7980 |
| Close vs MA50 (%) | -2.9907 |
| MA200 | 78.5784 |
| Close vs MA200 (%) | -21.2379 |
| RSI (14, Wilder) | 52.4816 |
| MACD (12,26) | -0.9949 |
| MACD signal (9) | -1.4576 |
| MACD histogram | 0.4627 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NFLX': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 61.8900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 3.1672 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.7437 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.1060 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -33.9910 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -34.2226 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.3927 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 25.3078 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.4152 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1881 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.8608 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1537 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.3626 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3533 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.3699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -1.0120 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.4661 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 50.6850 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.2960 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 53.4630 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 10.0243 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.8873 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.4816 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.4627 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.9907 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -21.2379 -> Clearly below the moving-average trend level.

## TAILWINDS

### NFLX Stock Jumps 4%: Netflix Reportedly Wins Streaming Rights For FIFA World Cup For Two Years, Outbidding Fox, Amazon
- Summary: NFLX Stock Jumps 4%: Netflix Reportedly Wins Streaming Rights For FIFA World Cup For Two Years, Outbidding Fox, Amazon
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQNUFZZEpPMzJlVW9zaTBnZUl0dzN6b3BxTzFuS1MwazhNZjlyX3dOQkpUY050NldDS0RaZEhyWXhOSHo2YzBOX09hbEdkVHlDdVlwbzJGZVd4cHlKVFBvMnUtM3hCS1h2TGk1eE9yeGl5dmJBbllNZXpzX2hDZ1l4Q2dqZHBtMzJBN2U4d1NCN1dYNGV2ek1nQk53?oc=5>

### Netflix Stock Has a New Growth Opportunity. Could Shares Reach $100?
- Summary: Highlights potential upside and growth prospects for Netflix shares.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOckFKaWlDM25xNXpuQjFMWXlyN082NElYSl9mdmFsRllWY09HanpDMEZNYVFRVHl5dlpyaGZ5WGlRemhDbTRwVnFWRkloOGRMV05tQU44dUVKVHFMUlFUMTZlT3hhZjlkTGNhc1hzWkRGWGtWYjNITFhfNGszY09WaUhPWnVFR3h4VkFDT0tLRjk1LV9hcnhNRFc3blcwYzJ6X01VblpVMk1CcDRELXc?oc=5>

### Is Netflix Stock a Buy After Reportedly Landing the Next 2 Men's World Cups?
- Summary: Netflix may benefit from securing rights to two upcoming World Cups, potentially boosting streaming demand.
- Date: 2026-12-12 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNdThSenFleUJQZi1xNXItTDFqX24tYTllc2N1TVdzdkFXWk9RTnktUFNHRVhJaVM2ZWd2RkN1c3UzLVAxdkdVXzVLdjhfeWNEMHlUWnhERTRUNXFaMkh2XzFGT1IwNXpKRzF4dnl5NVJwZkRKM2NRUVhFV0pWd0xZS3dsZWQzSE9IT0sweGRVU28wRjhURmhUUHB5Yk1HLWVtdjJB?oc=5>

### Netflix Just Won the World Cup Rights for 2030 and 2034
- Summary: Netflix secured streaming rights for 2030 and 2034 World Cups, expanding its sports content portfolio.
- Date: 2026-12-12 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxON3hNak1TVXYteHZSYXg4OTdWR2pXWDFHSFhnUnlBMjV3SFplQUpNcUw5UFlqWlZUT3hpcEROVWh0R2lqaGpOZkhjeHVJRlFQRG5yeEpfT2dLcTE0LWJQVkE0S3VxaWtHTmozOF9CcVJhRW9oOW53YWlnT21VMXRXTm1leEdBc2tZSWMtRnluRkkzcFMxSGUwVlQyRU5tWVZ4?oc=5>

### Stock Market Today, Dec. 11: Netflix Rises After Winning World Cup Streaming Rights
- Summary: Netflix shares rose after announcing World Cup streaming rights, reflecting investor optimism.
- Date: 2026-12-11 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxOVzlaNDhfWk1VdjcwODhkLWcyRVhUTVBGcjhGck93UllEcGhGUVctZkkzai0wQWI0Q2hiUmlPMTJmY05sN09oNnBPOTU3bUV2RkFydmxhSkFleXByeGJ1bVpRM01JdURvUGp4aFhUN3M1VlN4R0JBU1pyd3FXUGpwLXJkcWFOcl94VjJNS0lBdTJnNWFRQjZCT1Bud2dnX2thTTluYU53VXlaY0RWcHJOUVBNeGgweDRlcHV4c2JRdThKV3FyTkxvY0w4YWJ5dzB1OElGeFJ5cEM?oc=5>

## HEADWINDS

### Netflix Stock Downgraded As Viewer Engagement Wanes
- Summary: Netflix Stock Downgraded As Viewer Engagement Wanes
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOWmpHM01SZEs0bzZpQ3BWUGVCR3p4bkxiQmxjRFpPbV9NSVZJdzlQdmo3SkZBTmo3dnotazJWMDZzUG5UXzBRR3dPZzFKUF9DVVIwWVRJMDJhbG5LOTg0cWV1UnlLQXlsNnE1eS1rY3RRNklpbUhjSllFd0JaYmdZRmx1OWtvbjdwX01EaGRqdlNQbGRYYXc?oc=5>

### Is Netflix Stock Riskier Than It Looks?
- Summary: Questions the risk profile of Netflix stock, suggesting potential volatility.
- Date: 2026-12-09 | Impact: high | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPZ3YzYV8yVlh2c20xN3ZzclpVaVpabVQ1eUJ4elBlclJkRXR4ZWE5NzNpV21KNTNLTU1LV0hsdFdaMU9vcUR4OG45U1NwX0dJeHFuTFdzVGJvSmt1d3dmbHZKbFctX3hqYnBTVTRsOFIyTFJWcjRRVG1BTDhyM3Y3Qnp6dDVxQ20zc2NpeWlHRXc0RlNhRF96Nm1kVkFyS1kt?oc=5>

### Could Netflix Stock Lose Half Its Value Again?
- Summary: Speculates on a possible significant decline in Netflix shares.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQdHBCMG1rcEVRaDZCcnhEZkF6UFFsTGQxMkx2b0M2VTBsS0pHaklWNDVvQ3pMX1p6VTkxTU5Ja0VET3ROTjd1ZlFHc1RFbXRCQ0NVOGhLTHlFUGJrYm9KRDBjcXdGdmZ5TjZ1RGNPVmVXUnVuQ3daMkJxYUR0S24wQ01NQXpEMU50NERXdW9ZNEUyNHNkeWYwaF9EMGJtMjViUTRSTWY5U1AtUQ?oc=5>

### Netflix: Too Much Pessimism Reflected In Multiple (NASDAQ:NFLX)
- Summary: Analyst commentary highlighting negative market sentiment toward Netflix.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNd1M4NGxZRm9va1N6OE0zV2czMm4zRHU1ak5MRjRLRkJ0RXkwQlVpbHBYcHpwcVJha0JGbHBPOXBVVTluN1RpNndqdnZOVE1NRW5kTmRWTklPOXJkV3g4ZDBPUjVwV2QzaG1XaWhUNTM4X09WU3lKOUtOX0tJb3g2bGR6eVZEemtqOXFFSUdhNUVLOXM?oc=5>

### Josh Brown Says Netflix Has Been ‘Overly Punished’ With $15.75 Billion in Free Cash Flow Projected
- Summary: Analyst Josh Brown criticizes Netflix’s projected free cash flow, suggesting potential valuation concerns.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPLUZGa2dDVmN5VkxEa2pza1ZkR2tOUnNHcDRId1FUdmZ1VE5ZTVMxTlBxbVJ3RkhiUzJvVkZCYWtoZnd4RVdQd1l0M09Jc3FRbjVhT3I4a2tFZW5WbGFQZWFUdlMwRmdHcVZEcS1pVFNibl9BMDN3OUZUWUpLMFBhTHNjTHlXaklfNW4wZy0xaFktT3M3TXBpaC11SQ?oc=5>

## CATALYSTS

### Netflix (NFLX) Stock Sees Modest Fair Value Cut As Analysts Debate Engagement And Ad Growth
- Summary: Netflix (NFLX) Stock Sees Modest Fair Value Cut As Analysts Debate Engagement And Ad Growth
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNSHR3REMzdExaaDVWcTBrY3BJSGhPN1RwbmtqcmJqdTA0cjhGZ3NjZ2tnYVcwZFU5MTh2Z2E0M2RKd1hBX1UzZndGQ2hMVDRrTkJiMnVzcmhKSTJncVRZbDBVRE1WZFFmYllmRTF0MkRGNFdZdGVNUm45S0ROX2JSRXd3SE9GZzBURTdWSW5OeVZwS3hFd3NmbWE0dw?oc=5>

### Netflix (NFLX) Lands $3.5 Billion U.S. World Cup Rights Deal
- Summary: Netflix (NFLX) Lands $3.5 Billion U.S. World Cup Rights Deal
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOdVREYUEyRmNjUlFlX09hcWdLdU1BekVGRGhFVDR2MHlCUVIwb0RxMF8xcXQwMVRKeUFRSGhqcmpjNUZvWmZmT29vTmlCVHN3dVZoUTZfeUZ1MFBRX1hfNk04NTVGdmNCYWlvV0I5TTBITlF4ZVN1MjNfR0ZMWl9TZWQ2Y3dvMUhqZFFaalFRMnRGMGdG?oc=5>

### Netflix (NFLX) Loses Deal, Replaces Chair And Cuts 1,000 Jobs
- Summary: Netflix (NFLX) Loses Deal, Replaces Chair And Cuts 1,000 Jobs
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxOUjIxWUZERDBpV0xfYUxiLUQyZHRqTElrUTRJajlxS0ZIeXdqaHN0djFWdUx1NkhIZDNuaHpHZHBnN2EtUDVIM04zbEhJZ0ZDQVRrNEYxOFAwSGNqMFNxWEg1d1R6WGFqT1ZGZy1ycWNCVWhteVZTMlR3VHJvVndReU9oZGp1NldsV1U4bjJiM1BVWUJaNUZ1YmhrclpiT3hpQ3c?oc=5>

### Netflix Stock (NFLX) Rises Despite Piper Sandler’s Downgrade to “Hold.” Here’s Why
- Summary: Stock rises after Piper Sandler downgrade to Hold.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNMnRpeFJ0ako2Y2JXMXN2N2Frdk1RaXpJOWxVcm94Sk90b2tHRWt5S2dab3c0MzhZSE5lX3Q2WTBpbVFJeV9aYk9ZTmxhMDkyYW43R2phRjNGYkZyNWRyUDlmbGlGQkRXN205b1EzU25oYmJma2Z1b1loTEN6cjNSTlZVSklsV2lBblpTUE5UV0dZd21hN0tZZFo2SlJZamozQkctdzR5eXI?oc=5>

### Netflix: Wall Street Is Counting Views - I'm Counting Cash (NASDAQ:NFLX)
- Summary: Commentary on revenue vs cash focus.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOWnQ3UDBCWDNJcWJpaTl4cFFzX3k2RFZMZkRJNmV6eHRGMkVIYW4xTGo0TTBPOC1jamFxV0U2cFlyb3BFWkxwbUI2ZTFYdVVsbHU3REdzNUdNT0hNQUFXLXlPZ05JSjVHdUNPNlVVTnVwcVc4N1NwcldoOERva1U4MDFaUXZtcTctbi1oSEV2bGhicmQ5YnozQTd3WQ?oc=5>

### Piper Sandler downgrades Netflix to Neutral, cuts PT to $70 (NFLX:NASDAQ)
- Summary: Analyst downgrade cuts price target to $70, signaling weaker outlook.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOWW84WkN1MTNTbEFkbENDQ19UZUhwN3U3RjRMMUEzT3U2dlhCX292Vmw2am0wcHk0WGJOMUljTHUwX1FPY2JsUzJHSmVvWUF4RlVYektrWmc1ckNDQTBRTXhZbVhwS0tFbmhscGtmN2lsTXNhdHVYRDQtRGVUaWlXRGp5aVhRY21OSE53elZzb3hRWjgtWmxfV2F4dw?oc=5>

### Netflix Subscribers Stuck Around After Its Latest Price Hike. Is the Stock Finally a Buy?
- Summary: Price increase leads to stagnant subscriber growth, raising concerns about future revenue.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxNaVJUc3FDQ0h0LUJTTDRhekZBUXVhVEZ2WjdpdFZ1VFpsM0JQcTlsTVpJN1BxbXM4c3dkNDliaFF0emJINm5wNDNWTlJKblVDZTd2VHpFbHZteG0tR09YOVFZdEZwVFlZbUFINTBFZVRwQld4RWhlbEZFNkdZdUF5TkowM01LbTk0WXR4ZXNwZTN4Vjk5dHpyQnE0dXhlU1NkSHRJT3RUWGNpcXBFalRkN1J2Vm1jVnRncy1FTVZfRkh4OTVvVWFuOURxTQ?oc=5>

### Piper Sandler Cuts NFLX’s 12-month Price Target Despite Netflix Winning FIFA World Cup Rights
- Summary: Piper Sandler cuts price target after rights win.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNTk5pNXJvb0FRYjQtWUlJam1ob21mQnRjek1FSWczNkVqSkpmMHdnSmNnb3NOY2plUm9EVmw1QmxBRmxveWR0SUhWcENzdGZrMkJGT1BEbE5OOGozeVBrTmt5QVVpdzBnNzdacUZ4ajdNeFhiZV9JaWtOZ0k3MnJaRXRURFhyckJJWkM1dElreHpvR1NQTU40ZHVGbFVZNTBEb193eXhlU1FTUW52YVpuU0xqdWh0Q1VQQkktd9IB-AFBVV95cUxPT1UtZ3BlU2NkWUxjN1pGLURTTElJczZjcDNGczFHczdpYzJNNmN2ZFhVdUtLSWRFWGNRRWp4OV9LT3NXSkdmLXRJTDdReGV3UENYWUZ0ZVBCTmxXOHhjWlh1eHd2MzFrazNRXzNybXVSMmY0Y095d1M4a25kMEpMRndNVlFHSGxwLWR0T0xTT1BwX1hKVXI5WU1qNzRrclhGME9WaHluMDBxLUxxZ1k1a3REck5WMlRYa0xaU1VCOTQzTi1FQkFDT0NqMkl2T3lXbGtSRjZCbDlpZndTRm9lX1lnMTNjY0lhQTNvZnR3NXVlNE92WkNDQg?oc=5>

### Bill Ackman Recently Bought Netflix (NFLX) Stock. Should You?
- Summary: Investor Bill Ackman purchased Netflix shares, indicating institutional interest.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNc3gtb0ZCcTgwblNHaVFQSEVFVVowV2VzbXhKdnRodHlPTFd0ZDhyWUNTbW0yb3ZoVmxCSG1ZczNIbTFqbWF2MTdQWko2SWgweEY1cS02NEx5LU4yaFcwSFJTY2dmYTZEendTSHdJX1l6cWtGNThhSXRlZ2EtZlVJYkozc1hqXzh5dGlld1d3MXJJaTNOSEJYbXFkeWtNMjNGMlE?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NFLX** | **17.89** | **8.68** | **16.51** | **11.80** | **254,140,514,304.00 USD** | **-34.22** |
| DIS | 23.39 | 2.05 | 12.11 | 15.50 | 224,947,503,104.00 USD | 19.87 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| CMCSA | 8.35 | 1.01 | 5.17 | -6.10 | 93,675,544,576.00 USD | 7.45 |

Peers fetched as_of: 2026-12-12; NFLX reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-19 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-12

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

- https://news.google.com/rss/articles/CBMimgFBVV95cUxQNUFZZEpPMzJlVW9zaTBnZUl0dzN6b3BxTzFuS1MwazhNZjlyX3dOQkpUY050NldDS0RaZEhyWXhOSHo2YzBOX09hbEdkVHlDdVlwbzJGZVd4cHlKVFBvMnUtM3hCS1h2TGk1eE9yeGl5dmJBbllNZXpzX2hDZ1l4Q2dqZHBtMzJBN2U4d1NCN1dYNGV2ek1nQk53?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOckFKaWlDM25xNXpuQjFMWXlyN082NElYSl9mdmFsRllWY09HanpDMEZNYVFRVHl5dlpyaGZ5WGlRemhDbTRwVnFWRkloOGRMV05tQU44dUVKVHFMUlFUMTZlT3hhZjlkTGNhc1hzWkRGWGtWYjNITFhfNGszY09WaUhPWnVFR3h4VkFDT0tLRjk1LV9hcnhNRFc3blcwYzJ6X01VblpVMk1CcDRELXc?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNdThSenFleUJQZi1xNXItTDFqX24tYTllc2N1TVdzdkFXWk9RTnktUFNHRVhJaVM2ZWd2RkN1c3UzLVAxdkdVXzVLdjhfeWNEMHlUWnhERTRUNXFaMkh2XzFGT1IwNXpKRzF4dnl5NVJwZkRKM2NRUVhFV0pWd0xZS3dsZWQzSE9IT0sweGRVU28wRjhURmhUUHB5Yk1HLWVtdjJB?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxON3hNak1TVXYteHZSYXg4OTdWR2pXWDFHSFhnUnlBMjV3SFplQUpNcUw5UFlqWlZUT3hpcEROVWh0R2lqaGpOZkhjeHVJRlFQRG5yeEpfT2dLcTE0LWJQVkE0S3VxaWtHTmozOF9CcVJhRW9oOW53YWlnT21VMXRXTm1leEdBc2tZSWMtRnluRkkzcFMxSGUwVlQyRU5tWVZ4?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxOVzlaNDhfWk1VdjcwODhkLWcyRVhUTVBGcjhGck93UllEcGhGUVctZkkzai0wQWI0Q2hiUmlPMTJmY05sN09oNnBPOTU3bUV2RkFydmxhSkFleXByeGJ1bVpRM01JdURvUGp4aFhUN3M1VlN4R0JBU1pyd3FXUGpwLXJkcWFOcl94VjJNS0lBdTJnNWFRQjZCT1Bud2dnX2thTTluYU53VXlaY0RWcHJOUVBNeGgweDRlcHV4c2JRdThKV3FyTkxvY0w4YWJ5dzB1OElGeFJ5cEM?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOWmpHM01SZEs0bzZpQ3BWUGVCR3p4bkxiQmxjRFpPbV9NSVZJdzlQdmo3SkZBTmo3dnotazJWMDZzUG5UXzBRR3dPZzFKUF9DVVIwWVRJMDJhbG5LOTg0cWV1UnlLQXlsNnE1eS1rY3RRNklpbUhjSllFd0JaYmdZRmx1OWtvbjdwX01EaGRqdlNQbGRYYXc?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPZ3YzYV8yVlh2c20xN3ZzclpVaVpabVQ1eUJ4elBlclJkRXR4ZWE5NzNpV21KNTNLTU1LV0hsdFdaMU9vcUR4OG45U1NwX0dJeHFuTFdzVGJvSmt1d3dmbHZKbFctX3hqYnBTVTRsOFIyTFJWcjRRVG1BTDhyM3Y3Qnp6dDVxQ20zc2NpeWlHRXc0RlNhRF96Nm1kVkFyS1kt?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQdHBCMG1rcEVRaDZCcnhEZkF6UFFsTGQxMkx2b0M2VTBsS0pHaklWNDVvQ3pMX1p6VTkxTU5Ja0VET3ROTjd1ZlFHc1RFbXRCQ0NVOGhLTHlFUGJrYm9KRDBjcXdGdmZ5TjZ1RGNPVmVXUnVuQ3daMkJxYUR0S24wQ01NQXpEMU50NERXdW9ZNEUyNHNkeWYwaF9EMGJtMjViUTRSTWY5U1AtUQ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNd1M4NGxZRm9va1N6OE0zV2czMm4zRHU1ak5MRjRLRkJ0RXkwQlVpbHBYcHpwcVJha0JGbHBPOXBVVTluN1RpNndqdnZOVE1NRW5kTmRWTklPOXJkV3g4ZDBPUjVwV2QzaG1XaWhUNTM4X09WU3lKOUtOX0tJb3g2bGR6eVZEemtqOXFFSUdhNUVLOXM?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPLUZGa2dDVmN5VkxEa2pza1ZkR2tOUnNHcDRId1FUdmZ1VE5ZTVMxTlBxbVJ3RkhiUzJvVkZCYWtoZnd4RVdQd1l0M09Jc3FRbjVhT3I4a2tFZW5WbGFQZWFUdlMwRmdHcVZEcS1pVFNibl9BMDN3OUZUWUpLMFBhTHNjTHlXaklfNW4wZy0xaFktT3M3TXBpaC11SQ?oc=5
- https://news.google.com/rss/articles/CBMiiwJBVV95cUxNaEN0cUtBQ0lCd0IzNmJNVHZ6LWluZktVVXBjaGs3T3RkZkNGLXB2Q3MyWFJxeUJTcG1uRjVqZjlXRVc4MEtHSE92REc5bDlESjh2LWRUR0FPdTNsMl9zYmpMMDM1eUtlaEEwdkRNaWh3OFNlbUZIdHhWRXpBYkFlSE5KVjNQMVQ0YkpHU2JSMjJXRVBrOUJRMFB1RW5XU1luTGtXVmtpc21jQ2xsVWx3RWVNYnRvTWZuRHBHajFkbVAtcTJiUFVvZFg5SjFtVzd1QzZvOE5zdHUtaTUyUy1MSl9VcVdpcUhXb1ZZRGNqSUR2Vk1MMUF1Q2FScUUzVG9DTVFHMHBPZDNHbDA?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNSHR3REMzdExaaDVWcTBrY3BJSGhPN1RwbmtqcmJqdTA0cjhGZ3NjZ2tnYVcwZFU5MTh2Z2E0M2RKd1hBX1UzZndGQ2hMVDRrTkJiMnVzcmhKSTJncVRZbDBVRE1WZFFmYllmRTF0MkRGNFdZdGVNUm45S0ROX2JSRXd3SE9GZzBURTdWSW5OeVZwS3hFd3NmbWE0dw?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOdVREYUEyRmNjUlFlX09hcWdLdU1BekVGRGhFVDR2MHlCUVIwb0RxMF8xcXQwMVRKeUFRSGhqcmpjNUZvWmZmT29vTmlCVHN3dVZoUTZfeUZ1MFBRX1hfNk04NTVGdmNCYWlvV0I5TTBITlF4ZVN1MjNfR0ZMWl9TZWQ2Y3dvMUhqZFFaalFRMnRGMGdG?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxOUjIxWUZERDBpV0xfYUxiLUQyZHRqTElrUTRJajlxS0ZIeXdqaHN0djFWdUx1NkhIZDNuaHpHZHBnN2EtUDVIM04zbEhJZ0ZDQVRrNEYxOFAwSGNqMFNxWEg1d1R6WGFqT1ZGZy1ycWNCVWhteVZTMlR3VHJvVndReU9oZGp1NldsV1U4bjJiM1BVWUJaNUZ1YmhrclpiT3hpQ3c?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNMnRpeFJ0ako2Y2JXMXN2N2Frdk1RaXpJOWxVcm94Sk90b2tHRWt5S2dab3c0MzhZSE5lX3Q2WTBpbVFJeV9aYk9ZTmxhMDkyYW43R2phRjNGYkZyNWRyUDlmbGlGQkRXN205b1EzU25oYmJma2Z1b1loTEN6cjNSTlZVSklsV2lBblpTUE5UV0dZd21hN0tZZFo2SlJZamozQkctdzR5eXI?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOWnQ3UDBCWDNJcWJpaTl4cFFzX3k2RFZMZkRJNmV6eHRGMkVIYW4xTGo0TTBPOC1jamFxV0U2cFlyb3BFWkxwbUI2ZTFYdVVsbHU3REdzNUdNT0hNQUFXLXlPZ05JSjVHdUNPNlVVTnVwcVc4N1NwcldoOERva1U4MDFaUXZtcTctbi1oSEV2bGhicmQ5YnozQTd3WQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOWW84WkN1MTNTbEFkbENDQ19UZUhwN3U3RjRMMUEzT3U2dlhCX292Vmw2am0wcHk0WGJOMUljTHUwX1FPY2JsUzJHSmVvWUF4RlVYektrWmc1ckNDQTBRTXhZbVhwS0tFbmhscGtmN2lsTXNhdHVYRDQtRGVUaWlXRGp5aVhRY21OSE53elZzb3hRWjgtWmxfV2F4dw?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxNaVJUc3FDQ0h0LUJTTDRhekZBUXVhVEZ2WjdpdFZ1VFpsM0JQcTlsTVpJN1BxbXM4c3dkNDliaFF0emJINm5wNDNWTlJKblVDZTd2VHpFbHZteG0tR09YOVFZdEZwVFlZbUFINTBFZVRwQld4RWhlbEZFNkdZdUF5TkowM01LbTk0WXR4ZXNwZTN4Vjk5dHpyQnE0dXhlU1NkSHRJT3RUWGNpcXBFalRkN1J2Vm1jVnRncy1FTVZfRkh4OTVvVWFuOURxTQ?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNTk5pNXJvb0FRYjQtWUlJam1ob21mQnRjek1FSWczNkVqSkpmMHdnSmNnb3NOY2plUm9EVmw1QmxBRmxveWR0SUhWcENzdGZrMkJGT1BEbE5OOGozeVBrTmt5QVVpdzBnNzdacUZ4ajdNeFhiZV9JaWtOZ0k3MnJaRXRURFhyckJJWkM1dElreHpvR1NQTU40ZHVGbFVZNTBEb193eXhlU1FTUW52YVpuU0xqdWh0Q1VQQkktd9IB-AFBVV95cUxPT1UtZ3BlU2NkWUxjN1pGLURTTElJczZjcDNGczFHczdpYzJNNmN2ZFhVdUtLSWRFWGNRRWp4OV9LT3NXSkdmLXRJTDdReGV3UENYWUZ0ZVBCTmxXOHhjWlh1eHd2MzFrazNRXzNybXVSMmY0Y095d1M4a25kMEpMRndNVlFHSGxwLWR0T0xTT1BwX1hKVXI5WU1qNzRrclhGME9WaHluMDBxLUxxZ1k1a3REck5WMlRYa0xaU1VCOTQzTi1FQkFDT0NqMkl2T3lXbGtSRjZCbDlpZndTRm9lX1lnMTNjY0lhQTNvZnR3NXVlNE92WkNDQg?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNc3gtb0ZCcTgwblNHaVFQSEVFVVowV2VzbXhKdnRodHlPTFd0ZDhyWUNTbW0yb3ZoVmxCSG1ZczNIbTFqbWF2MTdQWko2SWgweEY1cS02NEx5LU4yaFcwSFJTY2dmYTZEendTSHdJX1l6cWtGNThhSXRlZ2EtZlVJYkozc1hqXzh5dGlld1d3MXJJaTNOSEJYbXFkeWtNMjNGMlE?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQX3pKUGxEdldNQTlvdzJNNHdHQXFHbkgwdUZXSzNmMUFyc1FUbGxWNm56M18ydmQ3UlpSYTJOaThTdkFwTEZMVFd0VlpleGFDWlo0ZnJpRGJUWENDMHVGdHp4UW9OZDJNb3FfWk9JdXJzbHFQUkRKZzQ3N29ILV9EVnB1YzFYTTVzOGpqQ09lNlRFalNRT0ctd2hrdEJLTzRmUkE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
