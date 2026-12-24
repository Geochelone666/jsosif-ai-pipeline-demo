# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T05:07:05.025291+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 3, 'ai': 13, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 13 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 24.0%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 460.2100 |
| Return 1D (%) | 0.2833 |
| Return 1W (%) | 8.9796 |
| Return 1M (%) | -6.5563 |
| Return YTD (%) | -4.0519 |
| Return 1Y (%) | -4.6884 |
| Annualized volatility (%) | 35.2293 |
| Beta vs SPY | 0.9732 |
| Max drawdown (%) | -27.3798 |
| Sharpe (rf=0) | 0.0361 |
| Downside deviation (rf=0, %) | 22.8366 |
| Sortino (rf=0) | 0.0556 |
| Historical VaR 95% (1D, %) | 3.1721 |
| Historical ES 95% (1D, %) | 4.2637 |
| Correlation vs SPY | 0.4375 |
| Tracking error vs SPY (%) | 31.6812 |
| P/E (trailing) | 24.02 |
| P/B | 7.26 |
| EV/EBITDA | 16.95 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 19.01 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 496.4669 |
| Close vs MA50 (%) | -7.3030 |
| MA200 | 448.7550 |
| Close vs MA200 (%) | 2.5526 |
| RSI (14, Wilder) | 46.7663 |
| MACD (12,26) | -13.4294 |
| MACD signal (9) | -16.9079 |
| MACD histogram | 3.4786 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 460.2100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.2833 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 8.9796 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.5563 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.0519 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -4.6884 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.2293 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.8366 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0556 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1721 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2637 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4375 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.6812 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9732 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.3798 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0361 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.0140 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0876 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.0193 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.7663 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.4786 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.3030 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.5526 -> Slightly above the moving-average trend level.

## TAILWINDS

### Microsoft (MSFT) Stock Looks Reasonable After A 44% Cash Flow Gap
- Summary: Microsoft’s stock appears fair after a 44% cash flow shortfall, suggesting potential upside.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPWlNBdTE4d3Z1d1FSRi0tVjVpTTROQ1YxLVRDQzVFQTRRUjFZOEFRcC0tSU1yRnVtZjNGVG92Wi1KdXhyeG45czNzQ25FLWNOTVpFbi1GNjMxZGQ1eUJiR3liR21tR1E3TDlUdTdZQlQ3ZjE2NmZsMUFXZ01kRVVWMkI0RXVBdFQ0TjZWRVZSbGtRZzRNdW8tTm1iS3hhNHdVVUtjWA?oc=5>

### Microsoft, Palantir, Apple among Yorkville Ives favorite stocks for 2027 (MSFT)
- Summary: Yorkville Ives names MSFT among 2027 favorites, indicating positive long‑term outlook.
- Date: 2026-12-21 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOTFgtUUxkengycklYakpIOU9pT0RuY0l4ZlU5aVk4al90ZUdIQlAyOFEtWEpRZEdDYVJTWHdQeWF3b0g3MWFkdS1rZVNIV25aaU1Hei0wLUlNNElfbmpsMUFNNDdqam9GWnVHMkRJaG13SnhzLTF3X0I2TnJVcmN1TmVqUmhMMERTUUoxQUtVaDR5Rm1vNGd0WThsUjJhREZESWxrSXBWQkNCdDBD?oc=5>

### MSFT Stock In 2027: Is A Rebound To $625 Realistic?
- Summary: Questions if MSFT can reach $625 by 2027, implying a bullish outlook.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNaUZQOUtEalZDT05RZkpVdDFycGZESzNaUWF6cTdYMUcyODZpcHJFSmxHU0tVTzU1NTJuM2pFNG1fZ2JsWGUybG5lV25MaGdkcVNTOXY1dUpsYk1GWWlIZk1kcGV5ZUxtZFdQVk5VMG13dWdiR1hDZUtteWRyU2wzdmhWQzl5MURsSERLbVdjVTZLRFloNUEyMXpUdjhSRWp4TUNlTHdjbUNySG1USmc?oc=5>

### Microsoft: AI Consumption Wins And Huge Backlog Create Healthy FCF To Offset Capex (MSFT)
- Summary: Microsoft reports strong AI usage and backlog, boosting free cash flow to cover capital expenditures.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPTnJxdExxSGpOcDlEVUxsdmd1VE1FUnBvQjFJWW5GUmFjQ2xxbFd5eHN0NEU2bDEwZ3lIbUF1WVB0YzZyVkpYOTlPRGp6SjhTWW9YWFUxdWxRajk2TFJNYUNTWE1EV0hBcVJPYm9feEJBWmpKbmt2YWlELUtMTXlvcHY0OExZRzN0Q0dFa3U0TEZ1SlotdzduX2pQTTJYM3Jid2hRbkt3TGR4Rk9GXzdaM3FNLVlXN3VvMUs0dmF4OA?oc=5>

### Azure Cloud Strength and AI Adoption Propel Microsoft (MSFT) to Top Portfolio Contributor
- Summary: Azure cloud growth and AI adoption boost MSFT’s portfolio contribution.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOTGdQMDNZUldIUEM1WmowMmVjUElfbkNNZ0xWTFd1aUJJOS1HZE1lTGhYLUVEbUNONUlVYzVSX0RMcVBWSHNJWTNlcTFTSnM0RzM5SVBYQThpdElBT1BaNmVndWFXY3JtV3l4eTNjSWxSLTI3SmFob0dRZi1nSEFYY3hvZXYydERMMmJkZGlCRWltMy1NcHZRbXpvRHVZQQ?oc=5>

## HEADWINDS

### Microsoft Plans for Office’s Future in an AI World, Microsoft Stock (NASDAQ:MSFT) Slips
- Summary: Microsoft Plans for Office’s Future in an AI World, Microsoft Stock (NASDAQ:MSFT) Slips
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxNRG4tY3R6M2VVdkl6RGdmMk5yczZqRjlXcURVTEI5Q1lqYzhDLWZCSEZHeGxUS1czamo5UDh3Z2VTREt5aGZuaVFtRVRUajNTWVlxM1lNeC0wLUZTcVB5SzZuaTJhcWkycHI2dm5BMS1zZWkyRWhQWGZEZ0Q1V1lKNzVSZlFQVTljcFB0akNrVEs0T1UzdG9XRlZLMlEtam4wcGlHZWJ6QUdQTS1SYl8xNEVn?oc=5>

### Microsoft Stock (NASDAQ:MSFT) Slips amid Suggestions to Reinstall Windows After December Update Failures
- Summary: Microsoft Stock (NASDAQ:MSFT) Slips amid Suggestions to Reinstall Windows After December Update Failures
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxPd1N4dTU5dldVZkhKZ3l2d1VYWTdKeWd3ZG5aUjhvcnhNSi1ZV0s4anBMSHUtaHdFZHNPZDUtRGtpcGVtUFdYOWExT3ZDTVpvZGFuRTE2bWZ2cFhid3BxYnY5M1dKUWNwTWNrZWMwTkRvWFRLUkxXcjI0UE92dmszdzFpUlB4akhCbnFTbEh5eF9vOXQ1eThQY2JGelZYeXhkcy1PR2FRWlY3YUJ5OVFycUV5N0Nad09WRGdfT3IydzlRdkc3cFZ4cEdTWQ?oc=5>

### Citi Trims Its Microsoft Stock Target to $650 and Stays a Buyer
- Summary: Citi lowered MSFT target to $650 while maintaining a buyer stance, indicating a cautious view.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNMklubXJLWVAtdTF2cGhzOHVPRHR2OHFkYTFjd0FQTFhHRkYwTXdoQlZzdkJLbi1uT19MSU9pWTFlaDNKQnJmc0ZJUi1mOVYyWXMtRThhX21vWXo5R3BXVFpONUt6b1dXSlB1bjhaYkI2VkJLanhfbzg1TnBwSnl4bDRVT2JvTWFWZTd3cHc3YUM5V2RsSDlzeEd3M2tNZ0c2VlFISHZqNDNOa1ctazkyUVVrbkRYV0dyb2g3WHZXSQ?oc=5>

### Are You Overpaying For Microsoft Stock Versus Its Rivals?
- Summary: Questioning MSFT’s valuation relative to peers.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPUXMwWmFXVmFjTnY0UWJtck9qVXR0QWpRVnlRR3RtMmxpdDRjNlNzTVBZZ3NQY085cHpidnNDVnhxcEtFOHlMNHhObTBrWmdKSXFYZUxLYjZ6Ti0wMHZxUXZLamtYUU05Wkdtc0d3ZzBNUzhndDhHRWJSSmI0eVJvV0l3ZHRNMUZXQm5yejVrQU5saWFGVkdaNExiWkZKOEg5SW52ZU4zdnhRZzJaa2JqbGZxVy1sQ0h5Ylg4?oc=5>

### What's Going on With Microsoft Stock on Tuesday? - Microsoft (NASDAQ:MSFT)
- Summary: Uncertain short‑term stock movement.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNcjBJS2s0TjFUZGhMZkZWNnFVT1JMVEhrLTR1SUtER3JyNU1Tb1BQVU0welE1VE5rRWlpNTNGOGMtbXFQV21jMzJNbDRyc0tSRkh1Y2hHX00wWUtqSTJzY2FvaUVOd3pCZXR4Vnd5bENFMnpyU01JVVQ2Q1k2ZDlXVkx1VkVfY285LVNqWW5CVWp3emtoWV8wRmo3d3lGYjN4dzlmRFJWSWd4cFh3Smc?oc=5>

## CATALYSTS

### Microsoft Investors Lost 10% in a Month. One Analyst Predicts a 57% Surge From Here
- Summary: Microsoft Investors Lost 10% in a Month. One Analyst Predicts a 57% Surge From Here
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQVVRUMm9xc0N2Unh0c0VidnpuYkI5dl9qYV9xUGpSX2xGUUhOd0wwLUZ0dGFidU5iZDZ4aEV6Y2o4ZGZEcWxIWS1UQ0c0UDZxcjY3R2pfUnNGYWx1VnZ5ZlhTNlJtT0R3YVlMcVBjYXBISWM2UU9FS2VkbU9rSlpEajBYRXcxMGFPbXA5SDhvX3NVM0pNdzRxXzBTQW1SbHhHemxOa0FHWXJWOHhvVEw3SHhxTVNyOUo1TmVrV0hvX0hjZw?oc=5>

### Microsoft (MSFT) Stock May Be 39% Discounted Following Quantum Safe Security Push
- Summary: Stock may be 39% discounted after quantum safe security push.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQcFU1OFJYNWJuUnU1blo0NXhsM1hTQmdSdWkyNHFJMFB1NXFodEYza2ExNl9fR3FBb0YxQlRUNlVxSXZmMXZuUld6X2x1YzRTYXdSX3NDU2I0NTRza1VTN1pPYmk4UGh6bk1ycGhfWm5DMWJwOVQ4MFdRYVZRVjZjOFhmcS1seWZNOHQyNk1EckwyT0lOX091RkFkYW1Bb1ZBTVRVbG1QdGJvdzZtSkFsSzlzcDhpaDVpdzh4c1dOcVRWNEhBMkHSAcsBQVVfeXFMT3JMcV9wZXQtdEZLNVRrYVY5Zy0tVndMY3hUYjFaYU1hMWJwTzhDT2s3UF96M1ZKRmE3Y3gwcTR1QjJYNmFZcF93VXJxaUwzMFF0dlZNWGQ1OFpLODFreG5ROHE4UjE4Tnk5OGlRaDFLNHNMVm1ZY3RpbVBVWTZhUHFRaEhhZjRZb1J3OEV0UktJLWt5SzdMQWZjcWdkMy1aOGFiVjB4akZ0V2xrdVlZOUtSaTNMTlAxM19UMHpldGtLVmJpbU10WGg1N0U?oc=5>

### Microsoft: The Market Is Mispricing Copilot (NASDAQ:MSFT)
- Summary: Market mispricing of Copilot product.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNWDY2VC1ocFNRMVk1Y1ZNVGg4MW5PbDRQVkJZa04tZ3IyaThqTkJUSXhNY0Y5cWRvMDZjNGlpSnVSZnZvR0VlcTEyZGxFbThxZjdhb2ZqWjJISXcyaUZoRllMOU9EdHNBWVlBY3NzU1E4ZHZxMEhhQ2pjeFRPSjhfOFB0NDBvLXlubGtF?oc=5>

### Microsoft (MSFT) and Skydance (SKYD) Slip Despite Halo and Warcraft Plans
- Summary: MSFT and Skydance stocks slip despite Halo and Warcraft plans.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPdHB2TUZ4cndnUXhIQmpXT1BsSzlVUndyODJ6V3VDaDdNV1dRYWtNRTVUY2htMWhvMFU5dUNRQUVDZWREZmNOYU4zbnZTakdtc0JOYnlvTHZ5M0dBR1VtcnRzVlRjSEN0VVpZSXlBZUZhckpDRkpBcEw5aDRXWUxyNWFVMWdocUtFbjJ2blQ4LTh6cS1tS0JZTTlRNEI5Rkw1?oc=5>

## RISKS

### How Investors Are Reacting To Microsoft (MSFT) AI Cyber Threat Warning
- Summary: Investors react to AI cyber threat warning for Microsoft, indicating potential security concerns.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPR1pJRnIwMEEtYWVFaV84d3c4X0hDX2k4c3J1MlQ1XzV5bG1yaGJBZTVERHg4b2x5Rjg5Z0tfY0hSMnFJMnRjUTFWalI0dms3TnY5X1oxMG5pOUxvekNiSmZGdktFdEctX3lhMVp2WlBCTEhHcjBxcTJXYWRNVlVwbW9DNkMxS2c5U1Q5SXRpM0xwcHdIR0lnVlBsSFZUNjZQTl9F?oc=5>

### Unusual Put Option Activity in Microsoft Ahead of Earnings Next Month - Is MSFT Too Cheap Here?
- Summary: Put activity suggests potential downside before earnings.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxQUDF2UzNjQ3hGMWZRNTVxYlc1eHdxNWlESklhWld5OGl3MUVlbEl0RDFmeDliY1FZRVpkZWZHTVY5Z2xPMVprLXJEcmwwUHE0enVRZjdjQklvbUFaczdlcm1EWC1haHh2bjZWRUpEN1lESGNLaE04RWZSSWhjeG5MN0dfbzJBQUE5d0g5TDFhMGpOMGZBZUM3SVhxX19aU3NFNTdqejFqUkUzUC1QQkZPRENHVUNUM0FpWU9EZXFEOWpfbVVxdXlXa2RZRXFObjRpQUE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **24.02** | **7.26** | **16.95** | **18.80** | **3,417,608,814,592.00 USD** | **-4.69** |
| ORCL | 20.07 | 4.85 | 13.33 | 37.60 | 369,889,640,448.00 USD | -38.88 |
| GOOGL | 15.13 | 5.39 | 18.66 | 24.70 | 3,558,129,532,928.00 USD | -7.68 |
| AMZN | 22.09 | 4.81 | 17.12 | 12.10 | 2,954,581,770,240.00 USD | 17.70 |

Peers fetched as_of: 2026-12-23; MSFT reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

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
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 19,953,000,000.00 USD; period 2010-10-01/2010-12-31; fiscal year/reporting period 2011/Q2
- Net income (latest available single quarter): 36,629,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMipAFBVV95cUxPWlNBdTE4d3Z1d1FSRi0tVjVpTTROQ1YxLVRDQzVFQTRRUjFZOEFRcC0tSU1yRnVtZjNGVG92Wi1KdXhyeG45czNzQ25FLWNOTVpFbi1GNjMxZGQ1eUJiR3liR21tR1E3TDlUdTdZQlQ3ZjE2NmZsMUFXZ01kRVVWMkI0RXVBdFQ0TjZWRVZSbGtRZzRNdW8tTm1iS3hhNHdVVUtjWA?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOTFgtUUxkengycklYakpIOU9pT0RuY0l4ZlU5aVk4al90ZUdIQlAyOFEtWEpRZEdDYVJTWHdQeWF3b0g3MWFkdS1rZVNIV25aaU1Hei0wLUlNNElfbmpsMUFNNDdqam9GWnVHMkRJaG13SnhzLTF3X0I2TnJVcmN1TmVqUmhMMERTUUoxQUtVaDR5Rm1vNGd0WThsUjJhREZESWxrSXBWQkNCdDBD?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNaUZQOUtEalZDT05RZkpVdDFycGZESzNaUWF6cTdYMUcyODZpcHJFSmxHU0tVTzU1NTJuM2pFNG1fZ2JsWGUybG5lV25MaGdkcVNTOXY1dUpsYk1GWWlIZk1kcGV5ZUxtZFdQVk5VMG13dWdiR1hDZUtteWRyU2wzdmhWQzl5MURsSERLbVdjVTZLRFloNUEyMXpUdjhSRWp4TUNlTHdjbUNySG1USmc?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPTnJxdExxSGpOcDlEVUxsdmd1VE1FUnBvQjFJWW5GUmFjQ2xxbFd5eHN0NEU2bDEwZ3lIbUF1WVB0YzZyVkpYOTlPRGp6SjhTWW9YWFUxdWxRajk2TFJNYUNTWE1EV0hBcVJPYm9feEJBWmpKbmt2YWlELUtMTXlvcHY0OExZRzN0Q0dFa3U0TEZ1SlotdzduX2pQTTJYM3Jid2hRbkt3TGR4Rk9GXzdaM3FNLVlXN3VvMUs0dmF4OA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOTGdQMDNZUldIUEM1WmowMmVjUElfbkNNZ0xWTFd1aUJJOS1HZE1lTGhYLUVEbUNONUlVYzVSX0RMcVBWSHNJWTNlcTFTSnM0RzM5SVBYQThpdElBT1BaNmVndWFXY3JtV3l4eTNjSWxSLTI3SmFob0dRZi1nSEFYY3hvZXYydERMMmJkZGlCRWltMy1NcHZRbXpvRHVZQQ?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxNRG4tY3R6M2VVdkl6RGdmMk5yczZqRjlXcURVTEI5Q1lqYzhDLWZCSEZHeGxUS1czamo5UDh3Z2VTREt5aGZuaVFtRVRUajNTWVlxM1lNeC0wLUZTcVB5SzZuaTJhcWkycHI2dm5BMS1zZWkyRWhQWGZEZ0Q1V1lKNzVSZlFQVTljcFB0akNrVEs0T1UzdG9XRlZLMlEtam4wcGlHZWJ6QUdQTS1SYl8xNEVn?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxPd1N4dTU5dldVZkhKZ3l2d1VYWTdKeWd3ZG5aUjhvcnhNSi1ZV0s4anBMSHUtaHdFZHNPZDUtRGtpcGVtUFdYOWExT3ZDTVpvZGFuRTE2bWZ2cFhid3BxYnY5M1dKUWNwTWNrZWMwTkRvWFRLUkxXcjI0UE92dmszdzFpUlB4akhCbnFTbEh5eF9vOXQ1eThQY2JGelZYeXhkcy1PR2FRWlY3YUJ5OVFycUV5N0Nad09WRGdfT3IydzlRdkc3cFZ4cEdTWQ?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNMklubXJLWVAtdTF2cGhzOHVPRHR2OHFkYTFjd0FQTFhHRkYwTXdoQlZzdkJLbi1uT19MSU9pWTFlaDNKQnJmc0ZJUi1mOVYyWXMtRThhX21vWXo5R3BXVFpONUt6b1dXSlB1bjhaYkI2VkJLanhfbzg1TnBwSnl4bDRVT2JvTWFWZTd3cHc3YUM5V2RsSDlzeEd3M2tNZ0c2VlFISHZqNDNOa1ctazkyUVVrbkRYV0dyb2g3WHZXSQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPUXMwWmFXVmFjTnY0UWJtck9qVXR0QWpRVnlRR3RtMmxpdDRjNlNzTVBZZ3NQY085cHpidnNDVnhxcEtFOHlMNHhObTBrWmdKSXFYZUxLYjZ6Ti0wMHZxUXZLamtYUU05Wkdtc0d3ZzBNUzhndDhHRWJSSmI0eVJvV0l3ZHRNMUZXQm5yejVrQU5saWFGVkdaNExiWkZKOEg5SW52ZU4zdnhRZzJaa2JqbGZxVy1sQ0h5Ylg4?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNcjBJS2s0TjFUZGhMZkZWNnFVT1JMVEhrLTR1SUtER3JyNU1Tb1BQVU0welE1VE5rRWlpNTNGOGMtbXFQV21jMzJNbDRyc0tSRkh1Y2hHX00wWUtqSTJzY2FvaUVOd3pCZXR4Vnd5bENFMnpyU01JVVQ2Q1k2ZDlXVkx1VkVfY285LVNqWW5CVWp3emtoWV8wRmo3d3lGYjN4dzlmRFJWSWd4cFh3Smc?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQVVRUMm9xc0N2Unh0c0VidnpuYkI5dl9qYV9xUGpSX2xGUUhOd0wwLUZ0dGFidU5iZDZ4aEV6Y2o4ZGZEcWxIWS1UQ0c0UDZxcjY3R2pfUnNGYWx1VnZ5ZlhTNlJtT0R3YVlMcVBjYXBISWM2UU9FS2VkbU9rSlpEajBYRXcxMGFPbXA5SDhvX3NVM0pNdzRxXzBTQW1SbHhHemxOa0FHWXJWOHhvVEw3SHhxTVNyOUo1TmVrV0hvX0hjZw?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQcFU1OFJYNWJuUnU1blo0NXhsM1hTQmdSdWkyNHFJMFB1NXFodEYza2ExNl9fR3FBb0YxQlRUNlVxSXZmMXZuUld6X2x1YzRTYXdSX3NDU2I0NTRza1VTN1pPYmk4UGh6bk1ycGhfWm5DMWJwOVQ4MFdRYVZRVjZjOFhmcS1seWZNOHQyNk1EckwyT0lOX091RkFkYW1Bb1ZBTVRVbG1QdGJvdzZtSkFsSzlzcDhpaDVpdzh4c1dOcVRWNEhBMkHSAcsBQVVfeXFMT3JMcV9wZXQtdEZLNVRrYVY5Zy0tVndMY3hUYjFaYU1hMWJwTzhDT2s3UF96M1ZKRmE3Y3gwcTR1QjJYNmFZcF93VXJxaUwzMFF0dlZNWGQ1OFpLODFreG5ROHE4UjE4Tnk5OGlRaDFLNHNMVm1ZY3RpbVBVWTZhUHFRaEhhZjRZb1J3OEV0UktJLWt5SzdMQWZjcWdkMy1aOGFiVjB4akZ0V2xrdVlZOUtSaTNMTlAxM19UMHpldGtLVmJpbU10WGg1N0U?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNWDY2VC1ocFNRMVk1Y1ZNVGg4MW5PbDRQVkJZa04tZ3IyaThqTkJUSXhNY0Y5cWRvMDZjNGlpSnVSZnZvR0VlcTEyZGxFbThxZjdhb2ZqWjJISXcyaUZoRllMOU9EdHNBWVlBY3NzU1E4ZHZxMEhhQ2pjeFRPSjhfOFB0NDBvLXlubGtF?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPdHB2TUZ4cndnUXhIQmpXT1BsSzlVUndyODJ6V3VDaDdNV1dRYWtNRTVUY2htMWhvMFU5dUNRQUVDZWREZmNOYU4zbnZTakdtc0JOYnlvTHZ5M0dBR1VtcnRzVlRjSEN0VVpZSXlBZUZhckpDRkpBcEw5aDRXWUxyNWFVMWdocUtFbjJ2blQ4LTh6cS1tS0JZTTlRNEI5Rkw1?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPR1pJRnIwMEEtYWVFaV84d3c4X0hDX2k4c3J1MlQ1XzV5bG1yaGJBZTVERHg4b2x5Rjg5Z0tfY0hSMnFJMnRjUTFWalI0dms3TnY5X1oxMG5pOUxvekNiSmZGdktFdEctX3lhMVp2WlBCTEhHcjBxcTJXYWRNVlVwbW9DNkMxS2c5U1Q5SXRpM0xwcHdIR0lnVlBsSFZUNjZQTl9F?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxQUDF2UzNjQ3hGMWZRNTVxYlc1eHdxNWlESklhWld5OGl3MUVlbEl0RDFmeDliY1FZRVpkZWZHTVY5Z2xPMVprLXJEcmwwUHE0enVRZjdjQklvbUFaczdlcm1EWC1haHh2bjZWRUpEN1lESGNLaE04RWZSSWhjeG5MN0dfbzJBQUE5d0g5TDFhMGpOMGZBZUM3SVhxX19aU3NFNTdqejFqUkUzUC1QQkZPRENHVUNUM0FpWU9EZXFEOWpfbVVxdXlXa2RZRXFObjRpQUE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
