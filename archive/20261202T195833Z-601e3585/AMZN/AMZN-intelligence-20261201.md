# AMZN Intelligence Report

- ticker: **AMZN**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/AMZN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMZN/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:17:51.506044+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 11, 'ai': 14, 'unknown': 0})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/AMZN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 12 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 32.0%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 262.4800 |
| Return 1D (%) | 1.4455 |
| Return 1W (%) | 4.0390 |
| Return 1M (%) | 9.2074 |
| Return YTD (%) | 13.7163 |
| Return 1Y (%) | 12.2285 |
| Annualized volatility (%) | 34.7571 |
| Beta vs SPY | 1.2621 |
| Max drawdown (%) | -19.6419 |
| Sharpe (rf=0) | 0.5032 |
| Downside deviation (rf=0, %) | 21.4526 |
| Sortino (rf=0) | 0.8153 |
| Historical VaR 95% (1D, %) | 3.2284 |
| Historical ES 95% (1D, %) | 4.1300 |
| Correlation vs SPY | 0.5453 |
| Tracking error vs SPY (%) | 29.3997 |
| P/E (trailing) | 21.17 |
| P/B | 4.61 |
| EV/EBITDA | 16.49 |
| Revenue growth (%) | 12.10 |
| Forward P/E (estimate) | 23.96 |
| Gross margin (%) | 51.37 |
| Operating margin (%) | 13.09 |
| Return on equity (%) | 27.42 |
| Free cash flow yield (%) | -1.23 |
| MA50 | 255.3556 |
| Close vs MA50 (%) | 2.7900 |
| MA200 | 246.6454 |
| Close vs MA200 (%) | 6.4200 |
| RSI (14, Wilder) | 53.7547 |
| MACD (12,26) | -0.0746 |
| MACD signal (9) | 0.2141 |
| MACD histogram | -0.2887 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMZN': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 262.4800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.4455 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.0390 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 9.2074 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 13.7163 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 12.2285 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.7571 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.4526 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8153 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2284 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1300 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5453 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.3997 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2621 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.6419 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5032 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.9642 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 51.3740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 13.0870 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 27.4160 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -1.2267 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.1669 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.7547 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2887 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.7900 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.4200 -> Clearly above the moving-average trend level.

## TAILWINDS

### Amazon Stock Pops on Black Friday Earnings, AI Expansion
- Summary: Amazon Stock Pops on Black Friday Earnings, AI Expansion
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNQTJ1RU5YNjYwN080N0RIamg4NUJ4Z1gyYmtCb0E1cmxQNmtRWjUzdjhwakpuYWZoT29nRWpCd2VEazViT3FhaW1HUWVnY1AzTERBYW12SExPQXIyWU5ZX3BRN2Q3MXhpdkVzTW5Sal9XWmFVVFJkSDRWck52N1FmQ1lPb2ZuMGtjYmRiZWsyQS1TaDhLOVFXaFdtNW9PSjBvRGhnLU00LXhaWTNKTVVJbUVZRUQ?oc=5>

### Amazon Stock Moves Higher: What's Going On?
- Summary: Amazon Stock Moves Higher: What's Going On?
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQdFN2RjNiUmNjblNkZXBYQ1h6NThmSThyUlNld3BzQ01FQjJKTVNpZ0JSb0VDcWZ6SnNVejRTN1VmeUVWamk4b0ZhaGx5NEJBWlZBRXFiYmZiRmpUMkF4ZFFPUm9ib3lvNzFrb1NhUml3RjFESDFzWWgyT3A4YXhxRGNYaXpZc3JXSUhrSkNJbWptU1ExY0xubnJVbWZGYkl4MmUzSVRn?oc=5>

### Amazon Stock (AMZN) Rises 4.0% as Tech Stocks Rebound (Nov 27)
- Summary: Amazon Stock (AMZN) Rises 4.0% as Tech Stocks Rebound (Nov 27)
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxOQjVPZFRFYjBvSjFwcDhRRFFaa2s1bUFkYzNiWmQxSDl5NHk1cDBzVXBjNnMyN2twaFZmQjV2YVFjNGJxZG1rSENWMDdqRS0zWWR1eEVRNWVHTFNvZ0p6Z1k1Y1loVndqNHg3VGNqUFcxdnRRUjVFeDhiSUg5NTZVMA?oc=5>

### Amazon.com (NASDAQ:AMZN) Stock Price Up 1.4% - Here's Why
- Summary: Amazon.com (NASDAQ:AMZN) Stock Price Up 1.4% - Here's Why
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNYnlEeTg3dWpDcS1qOV8xamlGOFZIb21yS2ZMV0dwdF9YcnVISlFPVUgwRmQ3eGY1QUFoRy1FZUF6ME0zV1Z5ems5V0V1ZEpVNVU2UWh0S3Jhd2tZNmhfMUtFTFhuS1lFNmZZQ0ZURWRNZGxIbi1qS0hoeFctT1hlU19vMnpRU0VoYVRnMHA4QVpMbXk2S2VHZW5lRkJ5cDJhQ2ZJU0E2RjJyYVFrcmc?oc=5>

### Amazon.com (NASDAQ:AMZN) Stock Jumps 1.8% - Still a Buy?
- Summary: Amazon.com (NASDAQ:AMZN) Stock Jumps 1.8% - Still a Buy?
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPUGE1ZGs5ZDlTcHlDZXZCeFpVYk91U3ZqM1d5OEJqT2x3RExkNy1MdzNkU0xWaUp6UXAyWHY0UU8xR3FNSDZ1NFBQdzE4V1NFSmRhRTZDbHZwVnQwUzZGTzkya21WVF9UOE5BeXBXbmxKQlhGWlVrYi1kQ1BsS2JnX2tVRFRGN0w2VEJZVGg5aHdIcF9qN1JNdUxDbHNnNXdicVU0ZHpZdlRudlJY?oc=5>

### Amazon Now Sells More Ads Than YouTube, But AI Agents Don't Look At Ads (NASDAQ:AMZN)
- Summary: Amazon's ad revenue surpasses YouTube, indicating strong advertising growth.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPSVlPN3c3QnAzZ0trWUxuXzkxVWxUTkdzN1RaT0Riem9LS05SeXozblNJbC0wMnJ0MnhWckhBYmJaakM5V1E4MnVOeGZwcXNMY3JxUVZscDJUYnJUY241QW5KY2FzLWdOV1JJT2tTanNKcnR2X29DNVhIUmMzNHJvVnUzTEREUzJRNHNzY1BGVkYtV1VKaGxQZy1XVnNGZ2FrZlJwbXRUMUNFMGxjZm8w?oc=5>

## HEADWINDS

### Amazon's AWS Is Growing AT 39% YoY, But It Is Losing Market Share (Rating Downgrade)
- Summary: Amazon's AWS Is Growing AT 39% YoY, But It Is Losing Market Share (Rating Downgrade)
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNb2hfUnZCM2VzS3VrMlRFekMzVjZVT1FHcURtT3RKR1ZrQnQ2U1ZyaFVGSzZLQ0VGNFFjdUxOTTJ1X3AyZFZVd0pBRml0N3kzY2syaGxLQTI4d1dJLVI3YlVRdFlhTWN1MEh3UVZ3OTM3Qmh6OUszUnRXdHAxQVhtbXN0TzJVcG9JWWxOWGl1c0lVaExHVmJDUWY2ZWVnRVFQRmtBMnRqNzFibEktZVBkSGhQaUdZLVRSWnBBcmt3?oc=5>

### Amazon stock slips after $13 billion convertible notes offering
- Summary: Amazon stock slips after $13 billion convertible notes offering
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNc09DcTFUTVVlMmNWLUREVTVzS0VNb3lUempTcHM4R2ZFQUVYTFVtODhWaVByQmFsOGo0UEVJY1JvWl9SanRpSWRnM3pJRHExRllNeGdiOVFneUltcFhlbWxfTTk3VGNucTBEZno5VXNtZFUyLUc5V0t4MEFWX1NXR2lYU09YeTdMTnp1bVFTa3doR3FyWHl6ZlhWX054ZFA5VE8ybWJyTWl2WGhyTjdjejJOb0NRVzJfaUpVRU52alg2QQ?oc=5>

### NFLX, AMZN, DIS, SKYD Stocks In Focus: UK Could Reportedly Make Netflix And Amazon Prime Subscribers Pay BBC License Fee
- Summary: UK policy may force Amazon Prime subscribers to pay BBC license fee, potentially reducing subscriptions.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOT2VIajd4VEpyMlhhNHFMaW1KZE01RWMzYmJnMHE0TFlBM081RnZfeDN4NjZDMi0wVXJQWHhVUVg1QVNQM1pxWmR4U0djSmNzZ0ZKaW1xeTBraUVMWnFXbXo4MkVBTnYzWTltUEVTOFloVWpmeE50blJKWTY1QUtGV3hmUkhXVlR0b2xtcGtoUGV3V3VxdTFaUg?oc=5>

## CATALYSTS

### Amazon stock pares losses during AWS keynote as it unveils new AI model and chip
- Summary: Amazon stock pares losses during AWS keynote as it unveils new AI model and chip
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxONl9GamxoVDQxYlpYcDcwM2lEemFWRmFmZFRuVklHNEhsM2loZ08wSGo5WFBLZURtV2JPRnR1b1ptLUR2TEg5UFQ3X3FvdnFOcTd5dVBvcUZFOG43RFJaY1BKNERaSDFRSlhvcjlMNC1PaEdvUFhKOEttYUpJNklBVVVpSWVVQThYS2JXdkJjUnlnWUxaWkxfNVV2bTlqU1BnUG1YcWhFcWotbktKZ0dkZURKWUF2TWtuWXZLMXg5bEdjZUJlcW5XWTIzbkJiNEp3bDUxam11TQ?oc=5>

### Amazon Stock Gets Black Friday Boost As Analysts Size Up Holiday Spending
- Summary: Amazon Stock Gets Black Friday Boost As Analysts Size Up Holiday Spending
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQTU41NEI0dWtzYjhjT1hRSkFSd1Jkdm1RQV96dkwxZ09QWUlWY21CWFhGbUQxSVUxNXRXbThVcklCeTMzZFRFS0tBbEJHTFlBckpmUWdlcGNBWnp3SW9FcE16UWk1Q3lyNVd3enpFNkE5bmdsWlNIRkxMeUZPYm5PX0R6NDR6TFFuVFJ0Rzg2ci1CcFp5V3FWTmNzRUw5UHJxMGc?oc=5>

### Amazon's AWS unveils Project C2 bugfinder after finding ~800 open-source bugs (AMZN:NASDAQ)
- Summary: Amazon's AWS unveils Project C2 bugfinder after finding ~800 open-source bugs (AMZN:NASDAQ)
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxOT3UtaEFCVWQzbDBJelJocE9zblY2N3hlbXNOdHNPSHRxUkp3Nmtnb0xPMTM5Tk82OEFHZEUwUXZOV2YwYWxWdFFvRmU2OERRLWhwZGVjOGFHc0g2R01YN2FkMUZpRUdoNzh4Tk1PMkFQWnFVTG0tVDNQMmNOODdLbGpMYm1UdHgycVgtZHpuZ3lXR0JIWGJLb2lXZGowbTI3VENMWGFpNzBKakdjU0xHYXZrbw?oc=5>

### Amazon's eero launches enterprise Wi-Fi service for businesses (AMZN:NASDAQ)
- Summary: Amazon's eero launches enterprise Wi-Fi service for businesses (AMZN:NASDAQ)
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxON0NVc1JSUHUtcVVzUjVYQnBjSWs5N21pT0RwUEV1OC00TXl4d3VFS3VzekxEa2hyczRtRm9YaHowZWJmWkR1TXEyTUF3OXhWVUIzOXZ5eXkzZmRlcFdTN3hPR05VR3VJc0JTNXVNSXJaRDQwM3JNWE5BOWQ4b2hDSS0wTTZOS2ExUW41QTJGcEdseGNFUGQxQ0ZPRzE1NVVZ?oc=5>

### Amazon said to target Nvidia with new AI chip business (AMZN:NASDAQ)
- Summary: Amazon plans to target Nvidia with a new AI chip venture, indicating a strategic partnership.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQQ1c3R2lFSWNwZmxQMS12NFQtSWprY2JlNVJaNHZHM1hnVE9yT1l4V1BjLUZpRUo1R0dKSVEzb3l0Zk1MeFRYakVETkdKVEdjNnZmOGJYbzc3bkZNQ1JLSXEtMy1tOUhoakYzNjJ4X1JxbFR2TjlwMnRYcVplR1FfRXdYZUlJNHA3eEJnVDc0TkpDdjF3ZWgw?oc=5>

### Amazon (NASDAQ:AMZN) Stock in Focus as Cyber Monday Spending Expected to Hit $15.1 Billion
- Summary: Amazon's stock is under scrutiny as Cyber Monday sales are projected to hit $15.1B, potentially driving price movement.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMifEFVX3lxTE9tNkZReUJqOUttVXp3Smo5SXNxa21fSnE4X1ByTmdtdXNhRDdhVE8zT2hEd0FLV0ZWb1ZxMzZWYU1vNHA5ZTFsZnFJbTVxVlBZbDJnZm1oaDZKWndsQWRvNTh6YnVGVzRBdElVMENGZVJHUUJZU0ZqdzRZeW8?oc=5>

### Amazon (NASDAQ:AMZN) Stock in Focus: What a $13 Billion Bond Plan Means for Shareholders
- Summary: Amazon's $13B bond plan is analyzed for shareholder impact.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE5LM3pRZnFoSUJfOExRMkQyUGNvMEIwN1BaTUhVYWVqQlpUb0lwZjVkTTU5NUdKYl9uZEhicWtDbU1mcTFuNjdiNzZyZVBJYXN3blExcTJwazZhdk54dFhTUlpVd2dGYjJvbWhkMnBjYm9walhFaWFUeUNfRlhvVUE?oc=5>

### Amazon Stock Dips: What's Going On?
- Summary: Amazon shares dip; article explores causes.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPOWlEamdnQndUbHVvOE5iVVYyY3BYTlRNNzFaenIzeVFJOUNqazA0bndydFRySkNXcjNQdG13VFJiWERITmotS2NHZUVUVVJ4X1puS0tISXVmS1g3OW5LbElfN0VkSmhGSVhSYWlGNTRQVzk4QWppVGxrYjZveldNelgzc1hfMllrak1nR094cHNIdFRzMXQyRw?oc=5>

### Amazon: It's Hard To Be Bearish Now (NASDAQ:AMZN)
- Summary: Article argues bearish outlook is difficult for Amazon.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE5OSFVqU0FEaUpaTlE1aF9KQmFESkpzNTVqYlZPZG5EWENSREF6dzlqXzA4ay1ncXV1UU1oVGZNSnR0cUd4aXZPS0xOQWhSS09rMF9BYkcxQ2pObWJqMVV2aXZrdDE3OTFzSzF3ZmFhSV9VU2F3Q2dRVFN5OGpjb0U?oc=5>

### Why Is Amazon Stock Surging on Friday?
- Summary: Explains reasons behind Amazon's Friday stock surge.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOajFLYlpISU9VMW1QMUhKR1R1dnZaeTE3cXR3Z1RKVTUzM2lyMEhHeWYycGhJVWZReURYU2Y0VEJjNWxUS1ZyT0hNck5LZFNHVmQ4bjAwQ3U2TktWUzFabEY1WkQ2am0wbllnXzFsaXZRX3g0ZHRKdFNYWThMbHVHNkxDUExZU2N4TEUwNUdNcTBuZWI5c0l6NzhhZ2wyVms?oc=5>

### Amazon proposes $13B convertible debt sale (AMZN:NASDAQ)
- Summary: Amazon proposes $13B convertible debt sale.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPSm9nTFdvanllZE51a09jcWt2VWFiT1cwcGdDSHFKck94N3FQTzJ0NmVmYnhqYkZ3SUNXcVRoTXlTXzE1cmZtQlUtck5pZU1HQ21tdE5IajJYLXJqYlZ2aFdkNzN5bjZQUzZzYV9KN3FmNlFkeGUyTUxPOURlMmt5MEFJd3lNQQ?oc=5>

### Can Amazon Stock Extend Its Rally as Cyber Monday Spending Hits a New Record?
- Summary: Amazon’s stock rally may continue as Cyber Monday sales reach record levels, potentially boosting investor confidence.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxONlJKZTNiblZFd296UGtzM1o4dXZPQ2tLc2NLNkFKOUdqc00yYVB3TzRtUGlPNzBSZTQ2UTZqa2NnSUZEaVBJcUlsX1RnVWwzWDBKM1dudjhQdExTS0NtZzRmckFSN1pjZU1Zd0lOOFk1b1NQbWdTdjhxYVZ3UGlySVZlUXFqTmVpODkwM1BVQlE1empyNWZ1X0Q4anhrRm1xQ29xWG5SWi1YYk5kbE82VU5pS2dOTEta0gG-AUFVX3lxTE1aVjNNU2Z2SkFUZlJyZTF5N0MzTDRLaTVITkk5VE5rWThYbWoteE83YnFNbDRmUnN4YkpDRUg3NTVRZnVvRmtCTGdsN3VrWFJyTmlIYkIxZ0RoVGtjNXBoOFBia3VmZExPd2ttcWdYUHRvRTlKZktSNnQ0YkJlRzZGRFBQSjZQaVFJNFFmdjIxVC1HZzE5MW9XTjE0YUtzb0o1YmstWFRZcnM0bmpXd0hVSnJnbFNJRDM2eG1DZ0E?oc=5>

### Amazon plans $13 billion in bonds that can convert into shares
- Summary: Amazon will issue $13B convertible bonds, allowing bondholders to convert into shares, potentially diluting existing shareholders.
- Date: 2026-12-01 | Impact: medium | Horizon: medium | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQMnFnYm0yNlVUcjJsVjZZWENtTnVQNE44YXozTFViLWFmNUJ3OFBwQVFuREw0YW1pT0lfRHFLMUJsamtFTEd0d0lGSFBYeHFrVW5haFdYdnJBamhQNV8wa3NsNExWaEZiUnEyZlJVRXBqVC1KN0s0RmV0MzJ2MExRRVRJRzlNeU9aSW8tZlVlRndWUkR6X1owRUlEdkRkdjg4Z2RrM0VYVTNsaWdaTWVJSV93Y01LVDdGRUJaMWJmaEQ?oc=5>

### CBRS Pares Some Nvidia Deal Gains After Amazon Unveils Chip System To Go ‘Head-To-Head’ With Cerebras
- Summary: Amazon launches a new chip system competing with Cerebras, impacting Nvidia’s market gains.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxPbS15d1JhT0ZFZnpUUFZUMjlDOGpLM183NFhmWWd3WlJ1eTByRm5LaGQtWjZJODVmMHNnUnVKRm9ZVHM2XzMyZjlaUWhmQnhLRXI5b1lMTk9fbGZSdjNGb1EzQmtnc29YZ1R3UHh6eUhDVzhodlJVSmpfWlpJblA5TTZoNkJHcUdvNzhQNnhKREZOQXlKdDdkLU1KWUZDeExBSW1DOFExSjVxMFVtcXlRQTJtd05aaWZYdG5UdkUtWEZNbm5LeVdtUWkzVUE5ajE4TVQ1OTNHV1p4OWo3emtUOVR3ZGhJczd6SWFTbWcwZmVYUQ?oc=5>

### Amazon.com (NASDAQ:AMZN) Stock Breaks Above 50 Day Moving Average - Here's Why
- Summary: Amazon’s stock surpasses the 50-day moving average, indicating a potential bullish trend.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxPMUxZRzBDSDUzQWtjcHRQR2t3T3cwNlFQS2ZYTDA0QmJ0ZHNxOEhPVFdCTjJhSnhXbVZIdWYwQ0FwdGxENTROb2dYVks2aTM3dTJpaGpzNlBFNjEwU0ZsOWdKMWdObXpZU0RNVl84UHlxUktvUWRlc0Yzb1NzN0RCY0dLeG5GMGpHNV9IMU1yaVdfRWhnRVgtZjJ4TFRQTWhCbHFoQW1LaDdWMU1XXzhyZTVNaFZnRU1CMHVwaUMxYzJmVV9IZDZ4aDFZQjA?oc=5>

## RISKS

### Amazon Still A Strong Buy Despite Elevated Risks (NASDAQ:AMZN)
- Summary: Analyst sees Amazon as a strong buy despite elevated risks.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQT3A3aVhYMDNncFl5amF3YW9qd3k2azlNSmNtYkRlOUhSbGZaMGlSVWlTZkRqU3ZBMzFsa19FaFZwdWJDUDhhNTFOWEotMGR6TkwxTTVWaXhaaWw1aC1HUGQtZ1RUVGpaUDg5aGd0UTVLRDVZZzZ4VkJZaGV4aEVTaE5HS1ZsQVBiWHk1dTN0NkVrMmM?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMZN** | **21.17** | **4.61** | **16.49** | **12.10** | **2,831,257,960,448.00 USD** | **12.23** |
| WMT | 48.15 | 10.06 | 23.64 | 5.20 | 1,006,516,764,672.00 USD | 15.15 |
| MSFT | 24.89 | 7.53 | 17.50 | 18.80 | 3,541,997,715,456.00 USD | -1.51 |
| GOOGL | 15.16 | 5.45 | 19.36 | 24.70 | 3,593,167,175,680.00 USD | -4.49 |

Peers fetched as_of: 2026-12-01; AMZN reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-30
- Revenue (latest available single quarter): 201,944,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 20,685,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1018724/000101872426000040/amzn-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMitAFBVV95cUxNQTJ1RU5YNjYwN080N0RIamg4NUJ4Z1gyYmtCb0E1cmxQNmtRWjUzdjhwakpuYWZoT29nRWpCd2VEazViT3FhaW1HUWVnY1AzTERBYW12SExPQXIyWU5ZX3BRN2Q3MXhpdkVzTW5Sal9XWmFVVFJkSDRWck52N1FmQ1lPb2ZuMGtjYmRiZWsyQS1TaDhLOVFXaFdtNW9PSjBvRGhnLU00LXhaWTNKTVVJbUVZRUQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQdFN2RjNiUmNjblNkZXBYQ1h6NThmSThyUlNld3BzQ01FQjJKTVNpZ0JSb0VDcWZ6SnNVejRTN1VmeUVWamk4b0ZhaGx5NEJBWlZBRXFiYmZiRmpUMkF4ZFFPUm9ib3lvNzFrb1NhUml3RjFESDFzWWgyT3A4YXhxRGNYaXpZc3JXSUhrSkNJbWptU1ExY0xubnJVbWZGYkl4MmUzSVRn?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxOQjVPZFRFYjBvSjFwcDhRRFFaa2s1bUFkYzNiWmQxSDl5NHk1cDBzVXBjNnMyN2twaFZmQjV2YVFjNGJxZG1rSENWMDdqRS0zWWR1eEVRNWVHTFNvZ0p6Z1k1Y1loVndqNHg3VGNqUFcxdnRRUjVFeDhiSUg5NTZVMA?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNYnlEeTg3dWpDcS1qOV8xamlGOFZIb21yS2ZMV0dwdF9YcnVISlFPVUgwRmQ3eGY1QUFoRy1FZUF6ME0zV1Z5ems5V0V1ZEpVNVU2UWh0S3Jhd2tZNmhfMUtFTFhuS1lFNmZZQ0ZURWRNZGxIbi1qS0hoeFctT1hlU19vMnpRU0VoYVRnMHA4QVpMbXk2S2VHZW5lRkJ5cDJhQ2ZJU0E2RjJyYVFrcmc?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPUGE1ZGs5ZDlTcHlDZXZCeFpVYk91U3ZqM1d5OEJqT2x3RExkNy1MdzNkU0xWaUp6UXAyWHY0UU8xR3FNSDZ1NFBQdzE4V1NFSmRhRTZDbHZwVnQwUzZGTzkya21WVF9UOE5BeXBXbmxKQlhGWlVrYi1kQ1BsS2JnX2tVRFRGN0w2VEJZVGg5aHdIcF9qN1JNdUxDbHNnNXdicVU0ZHpZdlRudlJY?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPSVlPN3c3QnAzZ0trWUxuXzkxVWxUTkdzN1RaT0Riem9LS05SeXozblNJbC0wMnJ0MnhWckhBYmJaakM5V1E4MnVOeGZwcXNMY3JxUVZscDJUYnJUY241QW5KY2FzLWdOV1JJT2tTanNKcnR2X29DNVhIUmMzNHJvVnUzTEREUzJRNHNzY1BGVkYtV1VKaGxQZy1XVnNGZ2FrZlJwbXRUMUNFMGxjZm8w?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNb2hfUnZCM2VzS3VrMlRFekMzVjZVT1FHcURtT3RKR1ZrQnQ2U1ZyaFVGSzZLQ0VGNFFjdUxOTTJ1X3AyZFZVd0pBRml0N3kzY2syaGxLQTI4d1dJLVI3YlVRdFlhTWN1MEh3UVZ3OTM3Qmh6OUszUnRXdHAxQVhtbXN0TzJVcG9JWWxOWGl1c0lVaExHVmJDUWY2ZWVnRVFQRmtBMnRqNzFibEktZVBkSGhQaUdZLVRSWnBBcmt3?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNc09DcTFUTVVlMmNWLUREVTVzS0VNb3lUempTcHM4R2ZFQUVYTFVtODhWaVByQmFsOGo0UEVJY1JvWl9SanRpSWRnM3pJRHExRllNeGdiOVFneUltcFhlbWxfTTk3VGNucTBEZno5VXNtZFUyLUc5V0t4MEFWX1NXR2lYU09YeTdMTnp1bVFTa3doR3FyWHl6ZlhWX054ZFA5VE8ybWJyTWl2WGhyTjdjejJOb0NRVzJfaUpVRU52alg2QQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOT2VIajd4VEpyMlhhNHFMaW1KZE01RWMzYmJnMHE0TFlBM081RnZfeDN4NjZDMi0wVXJQWHhVUVg1QVNQM1pxWmR4U0djSmNzZ0ZKaW1xeTBraUVMWnFXbXo4MkVBTnYzWTltUEVTOFloVWpmeE50blJKWTY1QUtGV3hmUkhXVlR0b2xtcGtoUGV3V3VxdTFaUg?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxONl9GamxoVDQxYlpYcDcwM2lEemFWRmFmZFRuVklHNEhsM2loZ08wSGo5WFBLZURtV2JPRnR1b1ptLUR2TEg5UFQ3X3FvdnFOcTd5dVBvcUZFOG43RFJaY1BKNERaSDFRSlhvcjlMNC1PaEdvUFhKOEttYUpJNklBVVVpSWVVQThYS2JXdkJjUnlnWUxaWkxfNVV2bTlqU1BnUG1YcWhFcWotbktKZ0dkZURKWUF2TWtuWXZLMXg5bEdjZUJlcW5XWTIzbkJiNEp3bDUxam11TQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQTU41NEI0dWtzYjhjT1hRSkFSd1Jkdm1RQV96dkwxZ09QWUlWY21CWFhGbUQxSVUxNXRXbThVcklCeTMzZFRFS0tBbEJHTFlBckpmUWdlcGNBWnp3SW9FcE16UWk1Q3lyNVd3enpFNkE5bmdsWlNIRkxMeUZPYm5PX0R6NDR6TFFuVFJ0Rzg2ci1CcFp5V3FWTmNzRUw5UHJxMGc?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxOT3UtaEFCVWQzbDBJelJocE9zblY2N3hlbXNOdHNPSHRxUkp3Nmtnb0xPMTM5Tk82OEFHZEUwUXZOV2YwYWxWdFFvRmU2OERRLWhwZGVjOGFHc0g2R01YN2FkMUZpRUdoNzh4Tk1PMkFQWnFVTG0tVDNQMmNOODdLbGpMYm1UdHgycVgtZHpuZ3lXR0JIWGJLb2lXZGowbTI3VENMWGFpNzBKakdjU0xHYXZrbw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxON0NVc1JSUHUtcVVzUjVYQnBjSWs5N21pT0RwUEV1OC00TXl4d3VFS3VzekxEa2hyczRtRm9YaHowZWJmWkR1TXEyTUF3OXhWVUIzOXZ5eXkzZmRlcFdTN3hPR05VR3VJc0JTNXVNSXJaRDQwM3JNWE5BOWQ4b2hDSS0wTTZOS2ExUW41QTJGcEdseGNFUGQxQ0ZPRzE1NVVZ?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQQ1c3R2lFSWNwZmxQMS12NFQtSWprY2JlNVJaNHZHM1hnVE9yT1l4V1BjLUZpRUo1R0dKSVEzb3l0Zk1MeFRYakVETkdKVEdjNnZmOGJYbzc3bkZNQ1JLSXEtMy1tOUhoakYzNjJ4X1JxbFR2TjlwMnRYcVplR1FfRXdYZUlJNHA3eEJnVDc0TkpDdjF3ZWgw?oc=5
- https://news.google.com/rss/articles/CBMifEFVX3lxTE9tNkZReUJqOUttVXp3Smo5SXNxa21fSnE4X1ByTmdtdXNhRDdhVE8zT2hEd0FLV0ZWb1ZxMzZWYU1vNHA5ZTFsZnFJbTVxVlBZbDJnZm1oaDZKWndsQWRvNTh6YnVGVzRBdElVMENGZVJHUUJZU0ZqdzRZeW8?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5LM3pRZnFoSUJfOExRMkQyUGNvMEIwN1BaTUhVYWVqQlpUb0lwZjVkTTU5NUdKYl9uZEhicWtDbU1mcTFuNjdiNzZyZVBJYXN3blExcTJwazZhdk54dFhTUlpVd2dGYjJvbWhkMnBjYm9walhFaWFUeUNfRlhvVUE?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPOWlEamdnQndUbHVvOE5iVVYyY3BYTlRNNzFaenIzeVFJOUNqazA0bndydFRySkNXcjNQdG13VFJiWERITmotS2NHZUVUVVJ4X1puS0tISXVmS1g3OW5LbElfN0VkSmhGSVhSYWlGNTRQVzk4QWppVGxrYjZveldNelgzc1hfMllrak1nR094cHNIdFRzMXQyRw?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5OSFVqU0FEaUpaTlE1aF9KQmFESkpzNTVqYlZPZG5EWENSREF6dzlqXzA4ay1ncXV1UU1oVGZNSnR0cUd4aXZPS0xOQWhSS09rMF9BYkcxQ2pObWJqMVV2aXZrdDE3OTFzSzF3ZmFhSV9VU2F3Q2dRVFN5OGpjb0U?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOajFLYlpISU9VMW1QMUhKR1R1dnZaeTE3cXR3Z1RKVTUzM2lyMEhHeWYycGhJVWZReURYU2Y0VEJjNWxUS1ZyT0hNck5LZFNHVmQ4bjAwQ3U2TktWUzFabEY1WkQ2am0wbllnXzFsaXZRX3g0ZHRKdFNYWThMbHVHNkxDUExZU2N4TEUwNUdNcTBuZWI5c0l6NzhhZ2wyVms?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPSm9nTFdvanllZE51a09jcWt2VWFiT1cwcGdDSHFKck94N3FQTzJ0NmVmYnhqYkZ3SUNXcVRoTXlTXzE1cmZtQlUtck5pZU1HQ21tdE5IajJYLXJqYlZ2aFdkNzN5bjZQUzZzYV9KN3FmNlFkeGUyTUxPOURlMmt5MEFJd3lNQQ?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxONlJKZTNiblZFd296UGtzM1o4dXZPQ2tLc2NLNkFKOUdqc00yYVB3TzRtUGlPNzBSZTQ2UTZqa2NnSUZEaVBJcUlsX1RnVWwzWDBKM1dudjhQdExTS0NtZzRmckFSN1pjZU1Zd0lOOFk1b1NQbWdTdjhxYVZ3UGlySVZlUXFqTmVpODkwM1BVQlE1empyNWZ1X0Q4anhrRm1xQ29xWG5SWi1YYk5kbE82VU5pS2dOTEta0gG-AUFVX3lxTE1aVjNNU2Z2SkFUZlJyZTF5N0MzTDRLaTVITkk5VE5rWThYbWoteE83YnFNbDRmUnN4YkpDRUg3NTVRZnVvRmtCTGdsN3VrWFJyTmlIYkIxZ0RoVGtjNXBoOFBia3VmZExPd2ttcWdYUHRvRTlKZktSNnQ0YkJlRzZGRFBQSjZQaVFJNFFmdjIxVC1HZzE5MW9XTjE0YUtzb0o1YmstWFRZcnM0bmpXd0hVSnJnbFNJRDM2eG1DZ0E?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQMnFnYm0yNlVUcjJsVjZZWENtTnVQNE44YXozTFViLWFmNUJ3OFBwQVFuREw0YW1pT0lfRHFLMUJsamtFTEd0d0lGSFBYeHFrVW5haFdYdnJBamhQNV8wa3NsNExWaEZiUnEyZlJVRXBqVC1KN0s0RmV0MzJ2MExRRVRJRzlNeU9aSW8tZlVlRndWUkR6X1owRUlEdkRkdjg4Z2RrM0VYVTNsaWdaTWVJSV93Y01LVDdGRUJaMWJmaEQ?oc=5
- https://news.google.com/rss/articles/CBMi8gFBVV95cUxPbS15d1JhT0ZFZnpUUFZUMjlDOGpLM183NFhmWWd3WlJ1eTByRm5LaGQtWjZJODVmMHNnUnVKRm9ZVHM2XzMyZjlaUWhmQnhLRXI5b1lMTk9fbGZSdjNGb1EzQmtnc29YZ1R3UHh6eUhDVzhodlJVSmpfWlpJblA5TTZoNkJHcUdvNzhQNnhKREZOQXlKdDdkLU1KWUZDeExBSW1DOFExSjVxMFVtcXlRQTJtd05aaWZYdG5UdkUtWEZNbm5LeVdtUWkzVUE5ajE4TVQ1OTNHV1p4OWo3emtUOVR3ZGhJczd6SWFTbWcwZmVYUQ?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxPMUxZRzBDSDUzQWtjcHRQR2t3T3cwNlFQS2ZYTDA0QmJ0ZHNxOEhPVFdCTjJhSnhXbVZIdWYwQ0FwdGxENTROb2dYVks2aTM3dTJpaGpzNlBFNjEwU0ZsOWdKMWdObXpZU0RNVl84UHlxUktvUWRlc0Yzb1NzN0RCY0dLeG5GMGpHNV9IMU1yaVdfRWhnRVgtZjJ4TFRQTWhCbHFoQW1LaDdWMU1XXzhyZTVNaFZnRU1CMHVwaUMxYzJmVV9IZDZ4aDFZQjA?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQT3A3aVhYMDNncFl5amF3YW9qd3k2azlNSmNtYkRlOUhSbGZaMGlSVWlTZkRqU3ZBMzFsa19FaFZwdWJDUDhhNTFOWEotMGR6TkwxTTVWaXhaaWw1aC1HUGQtZ1RUVGpaUDg5aGd0UTVLRDVZZzZ4VkJZaGV4aEVTaE5HS1ZsQVBiWHk1dTN0NkVrMmM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
