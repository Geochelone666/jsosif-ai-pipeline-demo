# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:42:18.817211+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 11, 'unknown': 0, 'irrelevant': 12})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 7 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 62.5%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 577.3700 |
| Return 1D (%) | 0.1891 |
| Return 1W (%) | 0.6362 |
| Return 1M (%) | 1.1351 |
| Return YTD (%) | 14.8652 |
| Return 1Y (%) | 16.1173 |
| Annualized volatility (%) | 15.1468 |
| Beta vs SPY | 0.0646 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 1.0663 |
| Downside deviation (rf=0, %) | 10.1832 |
| Sortino (rf=0) | 1.5860 |
| Historical VaR 95% (1D, %) | 1.4206 |
| Historical ES 95% (1D, %) | 2.0519 |
| Correlation vs SPY | 0.0645 |
| Tracking error vs SPY (%) | 20.7046 |
| P/E (trailing) | 16.13 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 25.30 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.28 |
| MA50 | 551.7970 |
| Close vs MA50 (%) | 4.6345 |
| MA200 | 506.8079 |
| Close vs MA200 (%) | 13.9229 |
| RSI (14, Wilder) | 56.9961 |
| MACD (12,26) | 5.9379 |
| MACD signal (9) | 8.0348 |
| MACD histogram | -2.0969 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 577.3700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.1891 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.6362 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.1351 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 14.8652 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 16.1173 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1468 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.1832 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5860 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4206 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0519 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0645 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.7046 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.0646 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0663 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.3048 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2779 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.1277 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.9961 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.0969 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 4.6345 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 13.9229 -> Clearly above the moving-average trend level.

## TAILWINDS

### Warren Buffett Is Protecting Berkshire Hathaway From Beyond The Grave (NYSE:BRK.A)
- Summary: Buffett is taking steps to safeguard Berkshire’s future, indicating proactive risk management.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxNSmZwNHd0NXR6UFZJZjZ6TGZCVU0tX3VYYWZnTlZLS0hELUJ5TkcyVzh3Z192N2FMOGU5a0pZY1VDVnJRRnVGLWVXNXFlRmlhQ3dTRU9uYnE1REtoc2R0U2NCcV9iem1iLTdYUWRfRmRMbG90R0xsVWc5azhScWRidnNfbDVyM3Etc3ZsS0VLaVhmRG9sRkRPcVV0YTA2c0pReTllbWJodzl2VWhLLTl3?oc=5>

### Why Is Berkshire Hathaway B (BRK.B) Up 1.9% Since Last Earnings Report?
- Summary: Berkshire Hathaway B shares rose 1.9% following the latest earnings release, reflecting positive market sentiment.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQY0tVNzFMMVp5NTlNUUE1a0dTM2J6QXpQY1lsUU15OXJqRldsWEoyS1lpVzAyU0gzVFloTkZzSzhpbFhWc2cwWUxwNlp6ME4ydmRScnNMUHd6XzAxeTJrWXIyWV96aktDNXRaaWdGNS12ZGYwQ2dpS2x5VkVQbmRtX1dlNy1GUkhUZWVGaHdQYXpUMzBUSnRCZA?oc=5>

### Berkshire Hathaway Stock Could Reach the $650s by Late 2027 if the Economy Keeps Humming
- Summary: Forecast that Berkshire stock may hit $650s by 2027 if economic conditions remain favorable.
- Date: 2026-12-08 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQdmdkMC1NLTF3bXV4aUdfbGhfanZPUzNwRHpYWTVxZHN1dlhvNmVqcHA4Ykt1LXJCN1RTWEs1NldVOGZWUjJ1RnFpc1RNRUZaYkw2WFlkeFR6cDdLN3FwalNMZEljMGdCTG5kTnBvbnNtM1gybF9sOU1KUG1pamxqV1lFMDBKQ1BtZkJFR1Q3blVjZGtiN2hSYXQzQmxuMlVzZ2dz?oc=5>

## HEADWINDS

### Warren Buffett Warned That Many Companies Will Do Better Than Berkshire Hathaway in the Decades Ahead. Should You Still Buy the Stock?
- Summary: Buffett cautions that competitors may outperform Berkshire in the long term, raising concerns for investors.
- Date: 2026-12-06 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNN3lFTFpiRUFud08zS0E0cWYyRUZuU0tsRVY1c25Wcl9MOHlOZ2pNcWJkbDVHdXhaUlFLSmtid0N3blZaZHlvdjBwNTlGWTZKUFA4WE1zMnZReldpazdEdXdoQkkzY1dfdDA0VjRieDZ3ckwzQ0V0VEJKME1aclhyTWZSYUJiOG4yUmlWbnNEU21FSUJzbF9UWjIyOE5nWG1IazVJ?oc=5>

## CATALYSTS

### Berkshire Hathaway Paid 1 Cash Dividend in Warren Buffett's 60 Years in Charge. Here's What Shareholders Got in Return.
- Summary: Berkshire Hathaway Paid 1 Cash Dividend in Warren Buffett's 60 Years in Charge. Here's What Shareholders Got in Return.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxOT1lrUms4emctbjRCWFNtSG51U3F0a1JkYUk2cldMa1QzRmZHcDQ2R0EydVFuN2Q0ZjFfZC1xSUlKVWdHUDZORnIxbi1CTEVkMFlzYnY2ZWpRNGZ2UUNwaUV4c0Z6Z1I3ZnRUc2JlQzItMHd2QVNaV2hCOUhlMVkza3FKWXRORkpTZzdGeXY2QXVpWGl0UzhxdVU3RTJ0NlUwWTlTanE2bzZtT2NyNWFUZ2FBamlVNlBjakp4M1ZjS1pON0ZMZ041X01mVVcxUzRQMnljTlZMVVpwa0MzeWQxWTBQQTNoUEUtWFhLcQ?oc=5>

### In 1967, Warren Buffett Paid Berkshire Shareholders 10 Cents a Share. It Was the Only Dividend He Ever Paid
- Summary: Historical dividend of 10¢ per share paid in 1967, the sole dividend Buffett ever issued to Berkshire shareholders.
- Date: 2026-12-06 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQN3E3X0YwaTNFQ21pZ1pVVjVZRk5ZQVMzWmpUbGF6Sy1YNVU0TWZyallucjlUMTlHN3ZHUEFwckNDcXQ0MDJGWjZqRXRDVk1Sck85VWFOS3I2ZTh0UGxjWkNES09ueklMczR6TlMwVEgxczVDVG9OTWNmdnZNXzNGUkRKSUx2RElpZmJKZk0td1dmV3FmU3NHUE13bVhiR2FF?oc=5>

### Warren Buffett Turned $1.3 Billion Into More Than $37 Billion With 1 Stock You Already Know
- Summary: Buffett’s investment grew $1.3B to $37B, highlighting his stock selection skill.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPMFp5dHV4c1VKNlRpWldvS1E4Y3d5endDWF9OMHAtRXZ5ZzYxWGMyWTVOLUxxYkFIZV95aGFxZ2YybzNId0V6YlNUdE41NXp3a2lQSWtvbmk5Q3NvMjY4Y1d3NFA3dUJUUzhTWDFuUS05YXJmdUwwSENYRHczR2xjZUZpN3huYTczTHVwa1FoalhkYmdw?oc=5>

### Remembering Warren Buffett and the Berkshire Hathaway He Built: Is BRK.B Stock a Buy?
- Summary: Article discusses whether BRK.B stock is a good buy, reflecting on Buffett's legacy.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQTVpFOG14WE9CV0I2bmU1YWsxSWdUX09hU0V0NG9FSjdua0l2TGdHSTdsdXpPZFdmaDJLQXRtUzh2V3l1RFlSTnBpek9fR1R1bzd4U2x0aVZaTjVEUXlYQTI2cHIyZFJ3aTVzRjZPNUF1WFM5TWgwQ2puNWRKby1TaU4zZTdSNTlkel9iYndkQ1ZNYkh3R213OTZRdHBiQjBPclpEOXVhVmdMTm14N2c0?oc=5>

### Warren Buffett’s $157 Billion Berkshire Hathaway Stake Is Headed to Charity. Here’s What It Means for Shareholders.
- Summary: Buffett’s stake to be donated, potentially affecting shareholder value.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNNUFHRHhMMEhBLV9rWGdJbXBDdjNrYUtDNVdpZ2hMUkF2Z0c3RlZNRVVBOW1CUEZvazJVTWZ2NGdBQjZCcVluOVpWY1RoYVFlRDFrMWc3QUdsd1JKalQ2d3U4TklYNE9VYzhhWmF3SFUzZVNBamRfNkZRbDdvT0ptSDVRSUpQbXVYUjRXTHFJenlrNFlkWGxjeTVFSEJ4TElUMmpv?oc=5>

## RISKS

### Warren Buffett’s $160 Billion Fortune Comes With a 2034 Deadline. Berkshire Hathaway Investors Should Be Paying Attention
- Summary: Buffett’s fortune has a 2034 deadline, raising concerns for investors.
- Date: 2026-12-07 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPaVVUbzFub0JTODN6RzhyUk82THRiNUtpM0hCcjlSX3lUbWpHcThBVDB5Z2ktVV9BTTcwbndpWEpsQmlfOGF0X0RueWc0WmR2YUN1ZjhTMWVBa0VIM1VkWTBPSGZfUTRrVFFwREkyVFIzWUh5N0F4WEVPdlNaWXNoWHpLV3NBb1lZeXRjWHBiVlRuOGMyTF8zM0t4WlNaS2tR?oc=5>

### Dividends Incoming? How Greg Abel Could Break From Warren Buffett’s Berkshire Hathaway Playbook
- Summary: Speculation that Greg Abel may initiate dividends, diverging from Buffett's policy.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.4
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPbjVRWXlnaGQ1WTNfZ20wc0RMWWNoUS14NzB4VS1UX2RtUUo4NVp3R3VtalJTRE9CTWtZOGIxYkV3V2hVRG9Ib0ZaSFUtTUw2THozNWtxcDVYbWZYcjE0UmgzbnBRODVIY1NUYkNHcDZxZkFMU09UTTZJQVRJUVpuZUJmNi1NWkFzNWc1SmdUT0dNaE81a3lfUTQzM05BaTNtU0lIRFRoTGN5NDlYUTBsbV9Mc3RLenBPRTBPOEw1a08?oc=5>

### Berkshire Hathaway (BRK.B) Enters Its Post Buffett Leadership Era
- Summary: Transition to new leadership after Buffett, marking a governance shift.
- Date: 2026-12-06 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPdm05bGJHRUVobkoxdDV5dUZIOE15RkNfVk5uR2x0M1RmWXZGYTNMUXFHcnpuYVpDVXM2ZDBpS0VJb3I3OWFlWEkzZUt2bmd6UXVMUjJSdUVfemI3NFduY3RUcS1NODdIRlFCVHlnb1NfTENJTlk1d0RUYWNET0x3VHJzZktrQXRPNlpzdmdCTUlqbHRyNkZjVkktLU0?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.13** | **0.00** | **-2.04** | **11.20** | **1,226,633,641,984.00 USD** | **16.12** |
| MKL | 13.57 | 1.27 | 7.83 | -11.20 | 23,440,758,784.00 USD | -7.14 |
| FFH.TO | 10.34 | 1.48 | 9.00 | 1.90 | 58,089,910,272.00 CAD | 16.11 |
| L | 15.06 | 1.21 | 8.59 | 1.90 | 22,103,218,176.00 USD | 8.03 |

Peers fetched as_of: 2026-12-08; BRK-B reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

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
- Filing date: 2026-11-09
- Revenue (latest available single quarter): 105,647,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 22,112,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1067983/000119312526452412/brka-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMirwFBVV95cUxNSmZwNHd0NXR6UFZJZjZ6TGZCVU0tX3VYYWZnTlZLS0hELUJ5TkcyVzh3Z192N2FMOGU5a0pZY1VDVnJRRnVGLWVXNXFlRmlhQ3dTRU9uYnE1REtoc2R0U2NCcV9iem1iLTdYUWRfRmRMbG90R0xsVWc5azhScWRidnNfbDVyM3Etc3ZsS0VLaVhmRG9sRkRPcVV0YTA2c0pReTllbWJodzl2VWhLLTl3?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQY0tVNzFMMVp5NTlNUUE1a0dTM2J6QXpQY1lsUU15OXJqRldsWEoyS1lpVzAyU0gzVFloTkZzSzhpbFhWc2cwWUxwNlp6ME4ydmRScnNMUHd6XzAxeTJrWXIyWV96aktDNXRaaWdGNS12ZGYwQ2dpS2x5VkVQbmRtX1dlNy1GUkhUZWVGaHdQYXpUMzBUSnRCZA?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQdmdkMC1NLTF3bXV4aUdfbGhfanZPUzNwRHpYWTVxZHN1dlhvNmVqcHA4Ykt1LXJCN1RTWEs1NldVOGZWUjJ1RnFpc1RNRUZaYkw2WFlkeFR6cDdLN3FwalNMZEljMGdCTG5kTnBvbnNtM1gybF9sOU1KUG1pamxqV1lFMDBKQ1BtZkJFR1Q3blVjZGtiN2hSYXQzQmxuMlVzZ2dz?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOcjR2dWF0TnNZSlR1dFRMVmNobXVQd01raVE0R056Y2JCV3hJMEVueE4tMVdKbkI2SHNLeUoxOWxWa2V3ZllvTDVPai12LURVM3RyZWxSR2lKZDZwcFVsMHJTTmVqSVk5eXdKLVEzVEdxT0dwbTc3YWgzOGlnbGpUdTRKSGlUb2t5cjFIS2hOVVN5WHp0WmJjVnZpMUpaSDFzMEptUjk4anVoYVpy?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNN3lFTFpiRUFud08zS0E0cWYyRUZuU0tsRVY1c25Wcl9MOHlOZ2pNcWJkbDVHdXhaUlFLSmtid0N3blZaZHlvdjBwNTlGWTZKUFA4WE1zMnZReldpazdEdXdoQkkzY1dfdDA0VjRieDZ3ckwzQ0V0VEJKME1aclhyTWZSYUJiOG4yUmlWbnNEU21FSUJzbF9UWjIyOE5nWG1IazVJ?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxOT1lrUms4emctbjRCWFNtSG51U3F0a1JkYUk2cldMa1QzRmZHcDQ2R0EydVFuN2Q0ZjFfZC1xSUlKVWdHUDZORnIxbi1CTEVkMFlzYnY2ZWpRNGZ2UUNwaUV4c0Z6Z1I3ZnRUc2JlQzItMHd2QVNaV2hCOUhlMVkza3FKWXRORkpTZzdGeXY2QXVpWGl0UzhxdVU3RTJ0NlUwWTlTanE2bzZtT2NyNWFUZ2FBamlVNlBjakp4M1ZjS1pON0ZMZ041X01mVVcxUzRQMnljTlZMVVpwa0MzeWQxWTBQQTNoUEUtWFhLcQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQN3E3X0YwaTNFQ21pZ1pVVjVZRk5ZQVMzWmpUbGF6Sy1YNVU0TWZyallucjlUMTlHN3ZHUEFwckNDcXQ0MDJGWjZqRXRDVk1Sck85VWFOS3I2ZTh0UGxjWkNES09ueklMczR6TlMwVEgxczVDVG9OTWNmdnZNXzNGUkRKSUx2RElpZmJKZk0td1dmV3FmU3NHUE13bVhiR2FF?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPMFp5dHV4c1VKNlRpWldvS1E4Y3d5endDWF9OMHAtRXZ5ZzYxWGMyWTVOLUxxYkFIZV95aGFxZ2YybzNId0V6YlNUdE41NXp3a2lQSWtvbmk5Q3NvMjY4Y1d3NFA3dUJUUzhTWDFuUS05YXJmdUwwSENYRHczR2xjZUZpN3huYTczTHVwa1FoalhkYmdw?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQTVpFOG14WE9CV0I2bmU1YWsxSWdUX09hU0V0NG9FSjdua0l2TGdHSTdsdXpPZFdmaDJLQXRtUzh2V3l1RFlSTnBpek9fR1R1bzd4U2x0aVZaTjVEUXlYQTI2cHIyZFJ3aTVzRjZPNUF1WFM5TWgwQ2puNWRKby1TaU4zZTdSNTlkel9iYndkQ1ZNYkh3R213OTZRdHBiQjBPclpEOXVhVmdMTm14N2c0?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNNUFHRHhMMEhBLV9rWGdJbXBDdjNrYUtDNVdpZ2hMUkF2Z0c3RlZNRVVBOW1CUEZvazJVTWZ2NGdBQjZCcVluOVpWY1RoYVFlRDFrMWc3QUdsd1JKalQ2d3U4TklYNE9VYzhhWmF3SFUzZVNBamRfNkZRbDdvT0ptSDVRSUpQbXVYUjRXTHFJenlrNFlkWGxjeTVFSEJ4TElUMmpv?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPaVVUbzFub0JTODN6RzhyUk82THRiNUtpM0hCcjlSX3lUbWpHcThBVDB5Z2ktVV9BTTcwbndpWEpsQmlfOGF0X0RueWc0WmR2YUN1ZjhTMWVBa0VIM1VkWTBPSGZfUTRrVFFwREkyVFIzWUh5N0F4WEVPdlNaWXNoWHpLV3NBb1lZeXRjWHBiVlRuOGMyTF8zM0t4WlNaS2tR?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPbjVRWXlnaGQ1WTNfZ20wc0RMWWNoUS14NzB4VS1UX2RtUUo4NVp3R3VtalJTRE9CTWtZOGIxYkV3V2hVRG9Ib0ZaSFUtTUw2THozNWtxcDVYbWZYcjE0UmgzbnBRODVIY1NUYkNHcDZxZkFMU09UTTZJQVRJUVpuZUJmNi1NWkFzNWc1SmdUT0dNaE81a3lfUTQzM05BaTNtU0lIRFRoTGN5NDlYUTBsbV9Mc3RLenBPRTBPOEw1a08?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPdm05bGJHRUVobkoxdDV5dUZIOE15RkNfVk5uR2x0M1RmWXZGYTNMUXFHcnpuYVpDVXM2ZDBpS0VJb3I3OWFlWEkzZUt2bmd6UXVMUjJSdUVfemI3NFduY3RUcS1NODdIRlFCVHlnb1NfTENJTlk1d0RUYWNET0x3VHJzZktrQXRPNlpzdmdCTUlqbHRyNkZjVkktLU0?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
