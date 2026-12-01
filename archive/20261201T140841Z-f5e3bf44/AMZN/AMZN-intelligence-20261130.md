# AMZN Intelligence Report

- ticker: **AMZN**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/AMZN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMZN/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:15:00.375845+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 9, 'ai': 13, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/AMZN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 10 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 32.0%; oldest publication 2026-11-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 258.7400 |
| Return 1D (%) | 1.8180 |
| Return 1W (%) | 1.3117 |
| Return 1M (%) | 7.6513 |
| Return YTD (%) | 12.0960 |
| Return 1Y (%) | 10.9425 |
| Annualized volatility (%) | 34.7992 |
| Beta vs SPY | 1.2608 |
| Max drawdown (%) | -19.6419 |
| Sharpe (rf=0) | 0.4628 |
| Downside deviation (rf=0, %) | 21.4954 |
| Sortino (rf=0) | 0.7492 |
| Historical VaR 95% (1D, %) | 3.2397 |
| Historical ES 95% (1D, %) | 4.1300 |
| Correlation vs SPY | 0.5444 |
| Tracking error vs SPY (%) | 29.4528 |
| P/E (trailing) | 20.92 |
| P/B | 4.56 |
| EV/EBITDA | 16.27 |
| Revenue growth (%) | 12.10 |
| Forward P/E (estimate) | 23.68 |
| Gross margin (%) | 51.37 |
| Operating margin (%) | 13.09 |
| Return on equity (%) | 27.42 |
| Free cash flow yield (%) | -1.24 |
| MA50 | 255.2750 |
| Close vs MA50 (%) | 1.3574 |
| MA200 | 246.3270 |
| Close vs MA200 (%) | 5.0392 |
| RSI (14, Wilder) | 51.5045 |
| MACD (12,26) | -0.6583 |
| MACD signal (9) | 0.2863 |
| MACD histogram | -0.9445 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMZN': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 258.7400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.8180 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.3117 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 7.6513 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 12.0960 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 10.9425 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.7992 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.4954 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.7492 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2397 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1300 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5444 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.4528 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2608 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.6419 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4628 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.6810 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 51.3740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 13.0870 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 27.4160 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -1.2414 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.9167 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.5045 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.9445 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.3574 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 5.0392 -> Clearly above the moving-average trend level.

## TAILWINDS

### Amazon Stock Pops on Black Friday Earnings, AI Expansion
- Summary: Amazon Stock Pops on Black Friday Earnings, AI Expansion
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNQTJ1RU5YNjYwN080N0RIamg4NUJ4Z1gyYmtCb0E1cmxQNmtRWjUzdjhwakpuYWZoT29nRWpCd2VEazViT3FhaW1HUWVnY1AzTERBYW12SExPQXIyWU5ZX3BRN2Q3MXhpdkVzTW5Sal9XWmFVVFJkSDRWck52N1FmQ1lPb2ZuMGtjYmRiZWsyQS1TaDhLOVFXaFdtNW9PSjBvRGhnLU00LXhaWTNKTVVJbUVZRUQ?oc=5>

### Amazon Stock Moves Higher: What's Going On?
- Summary: Amazon Stock Moves Higher: What's Going On?
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQdFN2RjNiUmNjblNkZXBYQ1h6NThmSThyUlNld3BzQ01FQjJKTVNpZ0JSb0VDcWZ6SnNVejRTN1VmeUVWamk4b0ZhaGx5NEJBWlZBRXFiYmZiRmpUMkF4ZFFPUm9ib3lvNzFrb1NhUml3RjFESDFzWWgyT3A4YXhxRGNYaXpZc3JXSUhrSkNJbWptU1ExY0xubnJVbWZGYkl4MmUzSVRn?oc=5>

### Amazon (NASDAQ:AMZN) Stock Jumps 4% as Thanksgiving Online Spending Hits Record $7.1 Billion
- Summary: Amazon (NASDAQ:AMZN) Stock Jumps 4% as Thanksgiving Online Spending Hits Record $7.1 Billion
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMieEFVX3lxTE52cmVhLUdXcXhuNnU2UXFEYmRzWDlxZDVHeF9majZZS1JvMzRteUN4ZEVfWng5VGtjVjBNN1dZVGFlSmtRY3hNZFkzUFdDMDllUWhnTG14cVFwWHdvSjIwczYya2I3bUhWWjM2QU9qYWhocVhSRnhQeQ?oc=5>

### Amazon Stock (AMZN) Rises 4.0% as Tech Stocks Rebound (Nov 27)
- Summary: Amazon Stock (AMZN) Rises 4.0% as Tech Stocks Rebound (Nov 27)
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxOQjVPZFRFYjBvSjFwcDhRRFFaa2s1bUFkYzNiWmQxSDl5NHk1cDBzVXBjNnMyN2twaFZmQjV2YVFjNGJxZG1rSENWMDdqRS0zWWR1eEVRNWVHTFNvZ0p6Z1k1Y1loVndqNHg3VGNqUFcxdnRRUjVFeDhiSUg5NTZVMA?oc=5>

### Amazon Stock Pops: What's Going On? - Amazon.com (NASDAQ:AMZN)
- Summary: Amazon Stock Pops: What's Going On? - Amazon.com (NASDAQ:AMZN)
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPZzNaYkdqazhvS254MUt3MjVTaFcxNzV6Q2NGYlZ2eHdaUm9XS3FyTkR5WkRHX3A1SjBEQ1QtY0djSC1iTUdpRkl2bUZudFRwM2ZUcDV1eHRhRVJObXNpRFBaYjMwZDdnNWhmdkVwZkpCa0xCRWtMNkZpX2xQLXg1eENFUjV6YXROaEQ2SlhJMk9KSVZhUGJKaw?oc=5>

### Amazon.com (NASDAQ:AMZN) Stock Jumps 1.8% - Still a Buy?
- Summary: Amazon.com (NASDAQ:AMZN) Stock Jumps 1.8% - Still a Buy?
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPUGE1ZGs5ZDlTcHlDZXZCeFpVYk91U3ZqM1d5OEJqT2x3RExkNy1MdzNkU0xWaUp6UXAyWHY0UU8xR3FNSDZ1NFBQdzE4V1NFSmRhRTZDbHZwVnQwUzZGTzkya21WVF9UOE5BeXBXbmxKQlhGWlVrYi1kQ1BsS2JnX2tVRFRGN0w2VEJZVGg5aHdIcF9qN1JNdUxDbHNnNXdicVU0ZHpZdlRudlJY?oc=5>

### What Amazon.com (AMZN)'s UK Car Marketplace Launch Means For Shareholders
- Summary: Launch of Amazon's UK car marketplace could benefit shareholders.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPRHA5dzBQWGtlckZQa1IxS3dzT2YtcmxXNTkxLThhYjk1T2NHRFByMmRSVS10QW43MDNxTktMdkhFX24wcWNlQ1JDNy1XbFNfY0J0dzFpYWZyTk5QNmV0Y2x5aDlzYTFhU0l4V1E5WUlINjFMYVN3ZkRoakJuWVBIQmdKdC00VFJlRmJJb1JUdWI?oc=5>

### Why Is Amazon Stock Surging on Friday?
- Summary: Amazon stock surge observed on Friday.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOajFLYlpISU9VMW1QMUhKR1R1dnZaeTE3cXR3Z1RKVTUzM2lyMEhHeWYycGhJVWZReURYU2Y0VEJjNWxUS1ZyT0hNck5LZFNHVmQ4bjAwQ3U2TktWUzFabEY1WkQ2am0wbllnXzFsaXZRX3g0ZHRKdFNYWThMbHVHNkxDUExZU2N4TEUwNUdNcTBuZWI5c0l6NzhhZ2wyVms?oc=5>

### Amazon has wall-to-wall free sports coverage on Black Friday (AMZN:NASDAQ)
- Summary: Amazon offers free sports coverage during Black Friday to boost customer engagement.
- Date: 2026-11-27 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPTURHTWk1QTRicjZNWE5lUVJPdGl2N1RKNXVNZFMycmsyM2tnYUxiMVVXTGtwNkotS0NEcHo1NW9YVnlqdU9HaXNGdWUxdkpOTXo3dWF2ejZ3aUNYejFIX1Y4LVNkX2txVVV3OF9VMnBqaUlnaEJlMDJ4TExiYUJ6bVMzWXplV1ZUTU5MTkFtbkVBeEp0Zk9rZURTRnVPRms?oc=5>

### Amazon Now Sells More Ads Than YouTube, But AI Agents Don't Look At Ads (NASDAQ:AMZN)
- Summary: Amazon's ad revenue surpasses YouTube, indicating strong advertising growth.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPSVlPN3c3QnAzZ0trWUxuXzkxVWxUTkdzN1RaT0Riem9LS05SeXozblNJbC0wMnJ0MnhWckhBYmJaakM5V1E4MnVOeGZwcXNMY3JxUVZscDJUYnJUY241QW5KY2FzLWdOV1JJT2tTanNKcnR2X29DNVhIUmMzNHJvVnUzTEREUzJRNHNzY1BGVkYtV1VKaGxQZy1XVnNGZ2FrZlJwbXRUMUNFMGxjZm8w?oc=5>

### Amazon takes aim at Microsoft Office, Google Workspace with AWS Quick expansion
- Summary: AWS Quick expansion targets Office and Workspace, expanding Amazon's cloud services.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxNeVdVUEFwUGNLQTRiYWVnQWZHTXdtSjVWSDBvN09lNS05WEw2UWhsTk9WenFTOGhjRlZyOHVOUk1YYmVHSHdUNWFpSWd0VHMwQ2FTNDZaXzV6NHc0MXoxeEpzVkJmaHAtdjR5dHBzYk9HckFlZDBzY0hKdW9xMlZsdzlFXzVUeFp2RHZSQzR5ZFRoUVIzNFZtcG5tSjRlbC15MGRNVnJTZVczSnAwcWFOUlR1ZEZxenc?oc=5>

## HEADWINDS

### Amazon’s advertising concerns complicate talks with Meta over Muse (AMZN:NASDAQ)
- Summary: Advertising issues hinder Amazon‑Meta Muse negotiations.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPRmlzcEFyOEU3Y1NsUGtza3NDT0Z5SXpwY01yem96aHdVR3pQbVFUcTNqRTcyLWdYSHdRQkN2WkJGcllBYnA0UTQ3bTlPZjhiYkJpakRlVVVNNGg1RzlwQlhyc1I5WWVldkxpdk5ta0d5cjM3Qnp1dUd1cktDbEpYSUtRVDZpR3RzUU5YTUFlQVZrYlVuQURCaHNEQ2p0anZ5elVKdTVR?oc=5>

### NFLX, AMZN, DIS, SKYD Stocks In Focus: UK Could Reportedly Make Netflix And Amazon Prime Subscribers Pay BBC License Fee
- Summary: UK policy may force Amazon Prime subscribers to pay BBC license fee, potentially reducing subscriptions.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOT2VIajd4VEpyMlhhNHFMaW1KZE01RWMzYmJnMHE0TFlBM081RnZfeDN4NjZDMi0wVXJQWHhVUVg1QVNQM1pxWmR4U0djSmNzZ0ZKaW1xeTBraUVMWnFXbXo4MkVBTnYzWTltUEVTOFloVWpmeE50blJKWTY1QUtGV3hmUkhXVlR0b2xtcGtoUGV3V3VxdTFaUg?oc=5>

## CATALYSTS

### Amazon Stock Gets Black Friday Boost As Analysts Size Up Holiday Spending
- Summary: Amazon Stock Gets Black Friday Boost As Analysts Size Up Holiday Spending
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQTU41NEI0dWtzYjhjT1hRSkFSd1Jkdm1RQV96dkwxZ09QWUlWY21CWFhGbUQxSVUxNXRXbThVcklCeTMzZFRFS0tBbEJHTFlBckpmUWdlcGNBWnp3SW9FcE16UWk1Q3lyNVd3enpFNkE5bmdsWlNIRkxMeUZPYm5PX0R6NDR6TFFuVFJ0Rzg2ci1CcFp5V3FWTmNzRUw5UHJxMGc?oc=5>

### Amazon's eero launches enterprise Wi-Fi service for businesses (AMZN:NASDAQ)
- Summary: Amazon's eero launches enterprise Wi-Fi service for businesses (AMZN:NASDAQ)
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxON0NVc1JSUHUtcVVzUjVYQnBjSWs5N21pT0RwUEV1OC00TXl4d3VFS3VzekxEa2hyczRtRm9YaHowZWJmWkR1TXEyTUF3OXhWVUIzOXZ5eXkzZmRlcFdTN3hPR05VR3VJc0JTNXVNSXJaRDQwM3JNWE5BOWQ4b2hDSS0wTTZOS2ExUW41QTJGcEdseGNFUGQxQ0ZPRzE1NVVZ?oc=5>

### Amazon.com, Inc. $AMZN Stock Bought by Walter Public Investments Inc.
- Summary: Amazon.com, Inc. $AMZN Stock Bought by Walter Public Investments Inc.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxQMWpKbm9SUHVSdmJJX0FRMU5hRHQ2TEQxSHFtMUptNEdmWkhFS2gyYXpydmNWR29kZkpoMmoyOGU1V0ZoZlZuNTFNZXdaVWZzcFVjaVYzRFZPM3FPSlplRU1RLUE5dVk4SGRKWW5WUUtpUG56QmhOLTNQZ0pNV2hsZmJkQWFuT1M4RDJJRTdobklNNUJTajY1QmpuaE5idm4wM0d0ZC1oSjVfTlVSOG5US1c2WUFlczRhc3VKVXhIczRfcFU?oc=5>

### Can Amazon Stock Extend Its Rally as Cyber Monday Spending Hits a New Record?
- Summary: Amazon's stock may rally as Cyber Monday sales reach record levels, potentially boosting investor confidence.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxONlJKZTNiblZFd296UGtzM1o4dXZPQ2tLc2NLNkFKOUdqc00yYVB3TzRtUGlPNzBSZTQ2UTZqa2NnSUZEaVBJcUlsX1RnVWwzWDBKM1dudjhQdExTS0NtZzRmckFSN1pjZU1Zd0lOOFk1b1NQbWdTdjhxYVZ3UGlySVZlUXFqTmVpODkwM1BVQlE1empyNWZ1X0Q4anhrRm1xQ29xWG5SWi1YYk5kbE82VU5pS2dOTEta0gG-AUFVX3lxTE1aVjNNU2Z2SkFUZlJyZTF5N0MzTDRLaTVITkk5VE5rWThYbWoteE83YnFNbDRmUnN4YkpDRUg3NTVRZnVvRmtCTGdsN3VrWFJyTmlIYkIxZ0RoVGtjNXBoOFBia3VmZExPd2ttcWdYUHRvRTlKZktSNnQ0YkJlRzZGRFBQSjZQaVFJNFFmdjIxVC1HZzE5MW9XTjE0YUtzb0o1YmstWFRZcnM0bmpXd0hVSnJnbFNJRDM2eG1DZ0E?oc=5>

### Can Record Black Friday Spending Lift Amazon Stock?
- Summary: Record Black Friday sales could lift Amazon's stock, reflecting strong consumer demand.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNZWhHWjl2bW4xcTVxcTZxVXFGNS15RmVjdTFpWWlPSE1xUGJUemx5cjIxU2Eyb0g3azV0cEdTTll1UERJOVhhTnZ1MUxZTmt3dm1UcEF5SHk2YmprN0ZZUkNGcDNOVUp0bk1PYnNkUXR3RHVCUHMxVGVwdjlDT3NvZjhoVlg0UlU3S0g3dTRZdjJ5bC15dEE?oc=5>

### Amazon said to target Nvidia with new AI chip business (AMZN:NASDAQ)
- Summary: Amazon plans to target Nvidia with a new AI chip venture, indicating a strategic partnership.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQQ1c3R2lFSWNwZmxQMS12NFQtSWprY2JlNVJaNHZHM1hnVE9yT1l4V1BjLUZpRUo1R0dKSVEzb3l0Zk1MeFRYakVETkdKVEdjNnZmOGJYbzc3bkZNQ1JLSXEtMy1tOUhoakYzNjJ4X1JxbFR2TjlwMnRYcVplR1FfRXdYZUlJNHA3eEJnVDc0TkpDdjF3ZWgw?oc=5>

### Amazon (NASDAQ:AMZN) Stock in Focus as Cyber Monday Spending Expected to Hit $15.1 Billion
- Summary: Amazon's stock is under scrutiny as Cyber Monday sales are projected to hit $15.1B, potentially driving price movement.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMifEFVX3lxTE9tNkZReUJqOUttVXp3Smo5SXNxa21fSnE4X1ByTmdtdXNhRDdhVE8zT2hEd0FLV0ZWb1ZxMzZWYU1vNHA5ZTFsZnFJbTVxVlBZbDJnZm1oaDZKWndsQWRvNTh6YnVGVzRBdElVMENGZVJHUUJZU0ZqdzRZeW8?oc=5>

### Amazon Prepares To Sell Its AI Chips To External Customers – Here’s How Trainium Stacks Up Against Google TPUs And Nvidia Vera Rubins
- Summary: Amazon plans to sell AI chips externally, expanding its hardware business.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPTlA3TFNkdjVlSEdwT0xzS29pLUNsR3p2WW5xRlFmbVpGTC0zdTgzN0JOUVhEZlhEQ19tSG44b1FGMENma1lNMm0yaDBBV1U0VUsyZlZ2bE9sMFExQ2VBQ0RCZDREZ1BRazRjVGRxc2JzaHRvS1pCNW9jbldNeGNpb2pIb2V6cFZCNVdBbHBKemFQU2dsaElXUA?oc=5>

## RISKS

### Amazon Still A Strong Buy Despite Elevated Risks (NASDAQ:AMZN)
- Summary: Analyst sees Amazon as a strong buy despite elevated risks.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQT3A3aVhYMDNncFl5amF3YW9qd3k2azlNSmNtYkRlOUhSbGZaMGlSVWlTZkRqU3ZBMzFsa19FaFZwdWJDUDhhNTFOWEotMGR6TkwxTTVWaXhaaWw1aC1HUGQtZ1RUVGpaUDg5aGd0UTVLRDVZZzZ4VkJZaGV4aEVTaE5HS1ZsQVBiWHk1dTN0NkVrMmM?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMZN** | **20.92** | **4.56** | **16.27** | **12.10** | **2,797,791,084,544.00 USD** | **10.94** |
| WMT | 47.11 | 10.51 | 22.71 | 5.20 | 1,034,788,995,072.00 USD | 18.65 |
| MSFT | 25.43 | 7.69 | 17.93 | 18.80 | 3,618,042,019,840.00 USD | -0.16 |
| GOOGL | 15.41 | 5.50 | 19.04 | 24.70 | 3,628,696,862,720.00 USD | -7.57 |

Peers fetched as_of: 2026-11-30; AMZN reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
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
- https://news.google.com/rss/articles/CBMieEFVX3lxTE52cmVhLUdXcXhuNnU2UXFEYmRzWDlxZDVHeF9majZZS1JvMzRteUN4ZEVfWng5VGtjVjBNN1dZVGFlSmtRY3hNZFkzUFdDMDllUWhnTG14cVFwWHdvSjIwczYya2I3bUhWWjM2QU9qYWhocVhSRnhQeQ?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxOQjVPZFRFYjBvSjFwcDhRRFFaa2s1bUFkYzNiWmQxSDl5NHk1cDBzVXBjNnMyN2twaFZmQjV2YVFjNGJxZG1rSENWMDdqRS0zWWR1eEVRNWVHTFNvZ0p6Z1k1Y1loVndqNHg3VGNqUFcxdnRRUjVFeDhiSUg5NTZVMA?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPZzNaYkdqazhvS254MUt3MjVTaFcxNzV6Q2NGYlZ2eHdaUm9XS3FyTkR5WkRHX3A1SjBEQ1QtY0djSC1iTUdpRkl2bUZudFRwM2ZUcDV1eHRhRVJObXNpRFBaYjMwZDdnNWhmdkVwZkpCa0xCRWtMNkZpX2xQLXg1eENFUjV6YXROaEQ2SlhJMk9KSVZhUGJKaw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPUGE1ZGs5ZDlTcHlDZXZCeFpVYk91U3ZqM1d5OEJqT2x3RExkNy1MdzNkU0xWaUp6UXAyWHY0UU8xR3FNSDZ1NFBQdzE4V1NFSmRhRTZDbHZwVnQwUzZGTzkya21WVF9UOE5BeXBXbmxKQlhGWlVrYi1kQ1BsS2JnX2tVRFRGN0w2VEJZVGg5aHdIcF9qN1JNdUxDbHNnNXdicVU0ZHpZdlRudlJY?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPRHA5dzBQWGtlckZQa1IxS3dzT2YtcmxXNTkxLThhYjk1T2NHRFByMmRSVS10QW43MDNxTktMdkhFX24wcWNlQ1JDNy1XbFNfY0J0dzFpYWZyTk5QNmV0Y2x5aDlzYTFhU0l4V1E5WUlINjFMYVN3ZkRoakJuWVBIQmdKdC00VFJlRmJJb1JUdWI?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOajFLYlpISU9VMW1QMUhKR1R1dnZaeTE3cXR3Z1RKVTUzM2lyMEhHeWYycGhJVWZReURYU2Y0VEJjNWxUS1ZyT0hNck5LZFNHVmQ4bjAwQ3U2TktWUzFabEY1WkQ2am0wbllnXzFsaXZRX3g0ZHRKdFNYWThMbHVHNkxDUExZU2N4TEUwNUdNcTBuZWI5c0l6NzhhZ2wyVms?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPTURHTWk1QTRicjZNWE5lUVJPdGl2N1RKNXVNZFMycmsyM2tnYUxiMVVXTGtwNkotS0NEcHo1NW9YVnlqdU9HaXNGdWUxdkpOTXo3dWF2ejZ3aUNYejFIX1Y4LVNkX2txVVV3OF9VMnBqaUlnaEJlMDJ4TExiYUJ6bVMzWXplV1ZUTU5MTkFtbkVBeEp0Zk9rZURTRnVPRms?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPSVlPN3c3QnAzZ0trWUxuXzkxVWxUTkdzN1RaT0Riem9LS05SeXozblNJbC0wMnJ0MnhWckhBYmJaakM5V1E4MnVOeGZwcXNMY3JxUVZscDJUYnJUY241QW5KY2FzLWdOV1JJT2tTanNKcnR2X29DNVhIUmMzNHJvVnUzTEREUzJRNHNzY1BGVkYtV1VKaGxQZy1XVnNGZ2FrZlJwbXRUMUNFMGxjZm8w?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxNeVdVUEFwUGNLQTRiYWVnQWZHTXdtSjVWSDBvN09lNS05WEw2UWhsTk9WenFTOGhjRlZyOHVOUk1YYmVHSHdUNWFpSWd0VHMwQ2FTNDZaXzV6NHc0MXoxeEpzVkJmaHAtdjR5dHBzYk9HckFlZDBzY0hKdW9xMlZsdzlFXzVUeFp2RHZSQzR5ZFRoUVIzNFZtcG5tSjRlbC15MGRNVnJTZVczSnAwcWFOUlR1ZEZxenc?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPRmlzcEFyOEU3Y1NsUGtza3NDT0Z5SXpwY01yem96aHdVR3pQbVFUcTNqRTcyLWdYSHdRQkN2WkJGcllBYnA0UTQ3bTlPZjhiYkJpakRlVVVNNGg1RzlwQlhyc1I5WWVldkxpdk5ta0d5cjM3Qnp1dUd1cktDbEpYSUtRVDZpR3RzUU5YTUFlQVZrYlVuQURCaHNEQ2p0anZ5elVKdTVR?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOT2VIajd4VEpyMlhhNHFMaW1KZE01RWMzYmJnMHE0TFlBM081RnZfeDN4NjZDMi0wVXJQWHhVUVg1QVNQM1pxWmR4U0djSmNzZ0ZKaW1xeTBraUVMWnFXbXo4MkVBTnYzWTltUEVTOFloVWpmeE50blJKWTY1QUtGV3hmUkhXVlR0b2xtcGtoUGV3V3VxdTFaUg?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQTU41NEI0dWtzYjhjT1hRSkFSd1Jkdm1RQV96dkwxZ09QWUlWY21CWFhGbUQxSVUxNXRXbThVcklCeTMzZFRFS0tBbEJHTFlBckpmUWdlcGNBWnp3SW9FcE16UWk1Q3lyNVd3enpFNkE5bmdsWlNIRkxMeUZPYm5PX0R6NDR6TFFuVFJ0Rzg2ci1CcFp5V3FWTmNzRUw5UHJxMGc?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxON0NVc1JSUHUtcVVzUjVYQnBjSWs5N21pT0RwUEV1OC00TXl4d3VFS3VzekxEa2hyczRtRm9YaHowZWJmWkR1TXEyTUF3OXhWVUIzOXZ5eXkzZmRlcFdTN3hPR05VR3VJc0JTNXVNSXJaRDQwM3JNWE5BOWQ4b2hDSS0wTTZOS2ExUW41QTJGcEdseGNFUGQxQ0ZPRzE1NVVZ?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxQMWpKbm9SUHVSdmJJX0FRMU5hRHQ2TEQxSHFtMUptNEdmWkhFS2gyYXpydmNWR29kZkpoMmoyOGU1V0ZoZlZuNTFNZXdaVWZzcFVjaVYzRFZPM3FPSlplRU1RLUE5dVk4SGRKWW5WUUtpUG56QmhOLTNQZ0pNV2hsZmJkQWFuT1M4RDJJRTdobklNNUJTajY1QmpuaE5idm4wM0d0ZC1oSjVfTlVSOG5US1c2WUFlczRhc3VKVXhIczRfcFU?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxONlJKZTNiblZFd296UGtzM1o4dXZPQ2tLc2NLNkFKOUdqc00yYVB3TzRtUGlPNzBSZTQ2UTZqa2NnSUZEaVBJcUlsX1RnVWwzWDBKM1dudjhQdExTS0NtZzRmckFSN1pjZU1Zd0lOOFk1b1NQbWdTdjhxYVZ3UGlySVZlUXFqTmVpODkwM1BVQlE1empyNWZ1X0Q4anhrRm1xQ29xWG5SWi1YYk5kbE82VU5pS2dOTEta0gG-AUFVX3lxTE1aVjNNU2Z2SkFUZlJyZTF5N0MzTDRLaTVITkk5VE5rWThYbWoteE83YnFNbDRmUnN4YkpDRUg3NTVRZnVvRmtCTGdsN3VrWFJyTmlIYkIxZ0RoVGtjNXBoOFBia3VmZExPd2ttcWdYUHRvRTlKZktSNnQ0YkJlRzZGRFBQSjZQaVFJNFFmdjIxVC1HZzE5MW9XTjE0YUtzb0o1YmstWFRZcnM0bmpXd0hVSnJnbFNJRDM2eG1DZ0E?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNZWhHWjl2bW4xcTVxcTZxVXFGNS15RmVjdTFpWWlPSE1xUGJUemx5cjIxU2Eyb0g3azV0cEdTTll1UERJOVhhTnZ1MUxZTmt3dm1UcEF5SHk2YmprN0ZZUkNGcDNOVUp0bk1PYnNkUXR3RHVCUHMxVGVwdjlDT3NvZjhoVlg0UlU3S0g3dTRZdjJ5bC15dEE?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQQ1c3R2lFSWNwZmxQMS12NFQtSWprY2JlNVJaNHZHM1hnVE9yT1l4V1BjLUZpRUo1R0dKSVEzb3l0Zk1MeFRYakVETkdKVEdjNnZmOGJYbzc3bkZNQ1JLSXEtMy1tOUhoakYzNjJ4X1JxbFR2TjlwMnRYcVplR1FfRXdYZUlJNHA3eEJnVDc0TkpDdjF3ZWgw?oc=5
- https://news.google.com/rss/articles/CBMifEFVX3lxTE9tNkZReUJqOUttVXp3Smo5SXNxa21fSnE4X1ByTmdtdXNhRDdhVE8zT2hEd0FLV0ZWb1ZxMzZWYU1vNHA5ZTFsZnFJbTVxVlBZbDJnZm1oaDZKWndsQWRvNTh6YnVGVzRBdElVMENGZVJHUUJZU0ZqdzRZeW8?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPTlA3TFNkdjVlSEdwT0xzS29pLUNsR3p2WW5xRlFmbVpGTC0zdTgzN0JOUVhEZlhEQ19tSG44b1FGMENma1lNMm0yaDBBV1U0VUsyZlZ2bE9sMFExQ2VBQ0RCZDREZ1BRazRjVGRxc2JzaHRvS1pCNW9jbldNeGNpb2pIb2V6cFZCNVdBbHBKemFQU2dsaElXUA?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQT3A3aVhYMDNncFl5amF3YW9qd3k2azlNSmNtYkRlOUhSbGZaMGlSVWlTZkRqU3ZBMzFsa19FaFZwdWJDUDhhNTFOWEotMGR6TkwxTTVWaXhaaWw1aC1HUGQtZ1RUVGpaUDg5aGd0UTVLRDVZZzZ4VkJZaGV4aEVTaE5HS1ZsQVBiWHk1dTN0NkVrMmM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
