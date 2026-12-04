# AMZN Intelligence Report

- ticker: **AMZN**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/AMZN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMZN/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T12:55:00.338459+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 10, 'ai': 12, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/AMZN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 11 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 28.0%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 258.7800 |
| Return 1D (%) | -1.4059 |
| Return 1W (%) | 5.8708 |
| Return 1M (%) | 3.2271 |
| Return YTD (%) | 12.1133 |
| Return 1Y (%) | 11.3607 |
| Annualized volatility (%) | 34.7755 |
| Beta vs SPY | 1.2639 |
| Max drawdown (%) | -19.6419 |
| Sharpe (rf=0) | 0.4807 |
| Downside deviation (rf=0, %) | 21.4811 |
| Sortino (rf=0) | 0.7782 |
| Historical VaR 95% (1D, %) | 3.2284 |
| Historical ES 95% (1D, %) | 4.1300 |
| Correlation vs SPY | 0.5456 |
| Tracking error vs SPY (%) | 29.4105 |
| P/E (trailing) | 20.92 |
| P/B | 4.56 |
| EV/EBITDA | 16.27 |
| Revenue growth (%) | 12.10 |
| Forward P/E (estimate) | 23.68 |
| Gross margin (%) | 51.37 |
| Operating margin (%) | 13.09 |
| Return on equity (%) | 27.42 |
| Free cash flow yield (%) | -1.24 |
| MA50 | 255.6956 |
| Close vs MA50 (%) | 1.2063 |
| MA200 | 247.2220 |
| Close vs MA200 (%) | 4.6751 |
| RSI (14, Wilder) | 51.0380 |
| MACD (12,26) | 0.4424 |
| MACD signal (9) | 0.2867 |
| MACD histogram | 0.1556 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMZN': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 258.7800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.4059 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 5.8708 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.2271 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 12.1133 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 11.3607 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.7755 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.4811 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.7782 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2284 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1300 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5456 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.4105 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2639 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.6419 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4807 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.6846 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 51.3740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 13.0870 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 27.4160 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -1.2412 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.9200 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.0380 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1556 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.2063 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 4.6751 -> Slightly above the moving-average trend level.

## TAILWINDS

### Amazon Stock Pops on Black Friday Earnings, AI Expansion
- Summary: Amazon Stock Pops on Black Friday Earnings, AI Expansion
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNQTJ1RU5YNjYwN080N0RIamg4NUJ4Z1gyYmtCb0E1cmxQNmtRWjUzdjhwakpuYWZoT29nRWpCd2VEazViT3FhaW1HUWVnY1AzTERBYW12SExPQXIyWU5ZX3BRN2Q3MXhpdkVzTW5Sal9XWmFVVFJkSDRWck52N1FmQ1lPb2ZuMGtjYmRiZWsyQS1TaDhLOVFXaFdtNW9PSjBvRGhnLU00LXhaWTNKTVVJbUVZRUQ?oc=5>

### Amazon Stock (AMZN) Rises 1.4% for 3rd Straight Session (Dec 1)
- Summary: Amazon Stock (AMZN) Rises 1.4% for 3rd Straight Session (Dec 1)
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE1TRTdROGFQN1Ezb3pqX19INmV1YkkzcTRfZndnYUVVSzZYMHVwaHNEM2lMbnFkUlBmNFc3aHlJWGlTSXltcGtFUmdqdE10d0UxQlNKQTF0d283bTRVcktteG5OcWtHRkJIdWpOOERtT2hxbUppcTJCczlkQjl3Njg?oc=5>

### AMZN Stock Rises Pre-Market: Rosenblatt Sees AWS Margins Nearing 40% By 2028, Encouraged By Trainium Progress
- Summary: AMZN Stock Rises Pre-Market: Rosenblatt Sees AWS Margins Nearing 40% By 2028, Encouraged By Trainium Progress
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQczB0WHkyYmg2cC1FNzhCWWFidWRrclRwa3VYbC1XY3k3dm5NOG5QUjIyMFZmSExiTGpxSlhDMFRlQ1dXdkJDX2Y0dzlWTEVxcjVtMmtGTW9Pdm9uNUp6ZTR0NlhwTThNdDNpNTJCYTVyc2p3eVNtMUxPWm5WeUlsb3JuSmFpTnVOckkwM0t3dDdwY0pMUWRJ?oc=5>

### Amazon Stock Rises: What's Going On?
- Summary: Amazon Stock Rises: What's Going On?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPcjA2bVhyWlhjREJRS0U3bGhRR05CNF9idHlFRE9lSlBNdzlvVWxvSTc3T01wdEx2bmp0RjM4VklmNU5FeHloc1RyOXBBU2pJQ0c4bWV0MGp0OWM3c2pNSUg2dTB1b2IxZ1dxWnZCT0Q0MVFEV3gwOHNjUUYxQkQ5VGxYUmZueVZpRmRLSFVMdDZFdGZpUVI2TGZTSTM?oc=5>

### Amazon Stock Moves Higher: What's Going On?
- Summary: Amazon Stock Moves Higher: What's Going On?
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQdFN2RjNiUmNjblNkZXBYQ1h6NThmSThyUlNld3BzQ01FQjJKTVNpZ0JSb0VDcWZ6SnNVejRTN1VmeUVWamk4b0ZhaGx5NEJBWlZBRXFiYmZiRmpUMkF4ZFFPUm9ib3lvNzFrb1NhUml3RjFESDFzWWgyT3A4YXhxRGNYaXpZc3JXSUhrSkNJbWptU1ExY0xubnJVbWZGYkl4MmUzSVRn?oc=5>

### Amazon Stock (AMZN) Rises 4.0% as Tech Stocks Rebound (Nov 27)
- Summary: Amazon Stock (AMZN) Rises 4.0% as Tech Stocks Rebound (Nov 27)
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxOQjVPZFRFYjBvSjFwcDhRRFFaa2s1bUFkYzNiWmQxSDl5NHk1cDBzVXBjNnMyN2twaFZmQjV2YVFjNGJxZG1rSENWMDdqRS0zWWR1eEVRNWVHTFNvZ0p6Z1k1Y1loVndqNHg3VGNqUFcxdnRRUjVFeDhiSUg5NTZVMA?oc=5>

### Amazon (AMZN) Stock May Be A Bargain After $13B AI Notes Sale
- Summary: Amazon sold $13B AI notes, potentially boosting stock value.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPekNtVE9LbGxRaVJOajR0dkRDalpxOUVBXzVYSzZfOUVVTjEwZkVZVUNsSlM0aEVkcE0zQy11bi1HaVBUS3hKckxRZ1dEcEs1TWdYRUhPb0xTMFd5elkyNFJLNWo4TUVoQzNhN01STUpkM1dDeHdQZWMtaWRqOUEzcE4wbWFiZzVOSjVLeGhzaUt4MF83Wmo2YU1R?oc=5>

### AMZN Stock: Amazon Ergo Model Takes On Cheap AI Rivals
- Summary: Amazon launches Ergo model, competing with low-cost AI rivals, boosting product portfolio.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidEFVX3lxTE1DanNJeW9QNFdTdDhOcUhfU09ZajY3cDRqQUM5SnBEVUpqOFJfd0F4dm9WN2lPdzR3a0NERmthaldLWnV3aWV2LUdFamFydE8xSG1QQ1pxWEE2dDExb2NnRUYzOGVXR2VmZkNicFdxOUpLcVVC?oc=5>

### Amazon Introduces Its New Inference Chip to the World. What This Means for AMZN Stock.
- Summary: Amazon unveils inference chip, enhancing AI capabilities and potentially increasing revenue.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPQzdCQjJ1SVJSVUpVQmpCY2VpM2NkOTJDQzhrZWRiTlU0LUItUGtHakdSZkE4TFRoVEdLT24tUHk3c3Z6MFYwREFZWm9jX0RQNkR4WkVXSkEtdFg3MWx5ZmczLU5xb2RlM0pyOE1lT0N2bFhsQ1A0TFRkd1JwYmcwWVZ0NnBRWVl1OWxOeFVPWEE2YnlleUJ1Y2I2UmlrNW15cEliUElXX0piZVFiY2g2SmVYZnpZSDVQYk5pdUhGeUM3RGN4UHFV?oc=5>

## HEADWINDS

### Amazon.com (NASDAQ:AMZN) Stock Falls 1.4% After Insider Selling
- Summary: Amazon.com (NASDAQ:AMZN) Stock Falls 1.4% After Insider Selling
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQNUtvM0Vybldkd2FkdWxjNkpjVzFQNm9VWGYya0dpM2pvS1lUTVlhVGhXcDc0SVk0U1ozMU9IcnN5b3c4M292OFJHT2M0ZENzRFJEcFdhWlFQei1hRWJTdmJaS2ZCaGtNYWFRNUdBeTA3clE3ekRhQkZlcmYzaENDMVhvRGc3ZVZBRlNvdk5JVEtoNEpaX3NTbWNGcmozcjI1MHVEVGJlWUtib0xyXzRBX2llTXFLX0V6Vnc?oc=5>

### Amazon's AWS Is Growing AT 39% YoY, But It Is Losing Market Share (Rating Downgrade)
- Summary: Amazon's AWS Is Growing AT 39% YoY, But It Is Losing Market Share (Rating Downgrade)
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNb2hfUnZCM2VzS3VrMlRFekMzVjZVT1FHcURtT3RKR1ZrQnQ2U1ZyaFVGSzZLQ0VGNFFjdUxOTTJ1X3AyZFZVd0pBRml0N3kzY2syaGxLQTI4d1dJLVI3YlVRdFlhTWN1MEh3UVZ3OTM3Qmh6OUszUnRXdHAxQVhtbXN0TzJVcG9JWWxOWGl1c0lVaExHVmJDUWY2ZWVnRVFQRmtBMnRqNzFibEktZVBkSGhQaUdZLVRSWnBBcmt3?oc=5>

### Amazon banning AI toys that discuss dangerous and inappropriate topics with children (AMZN:NASDAQ)
- Summary: Amazon bans certain AI toys, limiting product availability.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxOMkRUYmExcC1hYjhXblloR0c4WTVJNmdDVVNSVFhrTEVXdGxkSng0VnlEZmVzYU5UWTdYZGVzWlZKVThwV1RtUTlCaGg0VUJwNmhwMXNPM0YteEdweGhwU2NELWduR19oLVh2YUtLWU9aS3FWbmFodlExVUN2RWVudnJpOUNRd2NyTkloc0ZsbWhfNmotNlp1YVRhUzJnU1hDLXp3Z056XzZkQzl0TU9fYUx5cDNMTDhBU3pnMThfVQ?oc=5>

## CATALYSTS

### Amazon stock pares losses during AWS keynote as it unveils new AI model and chip
- Summary: Amazon stock pares losses during AWS keynote as it unveils new AI model and chip
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxONl9GamxoVDQxYlpYcDcwM2lEemFWRmFmZFRuVklHNEhsM2loZ08wSGo5WFBLZURtV2JPRnR1b1ptLUR2TEg5UFQ3X3FvdnFOcTd5dVBvcUZFOG43RFJaY1BKNERaSDFRSlhvcjlMNC1PaEdvUFhKOEttYUpJNklBVVVpSWVVQThYS2JXdkJjUnlnWUxaWkxfNVV2bTlqU1BnUG1YcWhFcWotbktKZ0dkZURKWUF2TWtuWXZLMXg5bEdjZUJlcW5XWTIzbkJiNEp3bDUxam11TQ?oc=5>

### Amazon Founder Jeff Bezos Just Delivered Great News for Anthropic
- Summary: Amazon Founder Jeff Bezos Just Delivered Great News for Anthropic
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxON01LQ0dSclB6S0pnTHV0WlNnbGVPMzBDb3plQ2JKYWRPYUFCdDRHNzQwZWt6MTVHakZXakNxZ25Yc2lfU1BMWUNaUkpKOE1LY2lJOEdLdWhfUGU4WGM5M1oyUlZYcXhsbVl0dk9SSm1tZlB6dUNPNlpxMzNCMzkwY3RMNVdpbTdRclBsdmtpSWcwbXhsSEpoNVFSRFk5V1N2VHBZNDRfWHh1MURW?oc=5>

### Amazon Stock Dips: What's Going On?
- Summary: Amazon shares dip; article explores causes.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPOWlEamdnQndUbHVvOE5iVVYyY3BYTlRNNzFaenIzeVFJOUNqazA0bndydFRySkNXcjNQdG13VFJiWERITmotS2NHZUVUVVJ4X1puS0tISXVmS1g3OW5LbElfN0VkSmhGSVhSYWlGNTRQVzk4QWppVGxrYjZveldNelgzc1hfMllrak1nR094cHNIdFRzMXQyRw?oc=5>

### Amazon: It's Hard To Be Bearish Now (NASDAQ:AMZN)
- Summary: Article argues bearish outlook is difficult for Amazon.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE5OSFVqU0FEaUpaTlE1aF9KQmFESkpzNTVqYlZPZG5EWENSREF6dzlqXzA4ay1ncXV1UU1oVGZNSnR0cUd4aXZPS0xOQWhSS09rMF9BYkcxQ2pObWJqMVV2aXZrdDE3OTFzSzF3ZmFhSV9VU2F3Q2dRVFN5OGpjb0U?oc=5>

### Amazon (NASDAQ:AMZN) Stock in Focus: What a $13 Billion Bond Plan Means for Shareholders
- Summary: Amazon's $13B bond plan is analyzed for shareholder impact.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE5LM3pRZnFoSUJfOExRMkQyUGNvMEIwN1BaTUhVYWVqQlpUb0lwZjVkTTU5NUdKYl9uZEhicWtDbU1mcTFuNjdiNzZyZVBJYXN3blExcTJwazZhdk54dFhTUlpVd2dGYjJvbWhkMnBjYm9walhFaWFUeUNfRlhvVUE?oc=5>

### Amazon said to target Nvidia with new AI chip business (AMZN:NASDAQ)
- Summary: Amazon plans to target Nvidia with a new AI chip venture, indicating a strategic partnership.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQQ1c3R2lFSWNwZmxQMS12NFQtSWprY2JlNVJaNHZHM1hnVE9yT1l4V1BjLUZpRUo1R0dKSVEzb3l0Zk1MeFRYakVETkdKVEdjNnZmOGJYbzc3bkZNQ1JLSXEtMy1tOUhoakYzNjJ4X1JxbFR2TjlwMnRYcVplR1FfRXdYZUlJNHA3eEJnVDc0TkpDdjF3ZWgw?oc=5>

### Amazon proposes $13B convertible debt sale (AMZN:NASDAQ)
- Summary: Amazon proposes $13B convertible debt sale.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPSm9nTFdvanllZE51a09jcWt2VWFiT1cwcGdDSHFKck94N3FQTzJ0NmVmYnhqYkZ3SUNXcVRoTXlTXzE1cmZtQlUtck5pZU1HQ21tdE5IajJYLXJqYlZ2aFdkNzN5bjZQUzZzYV9KN3FmNlFkeGUyTUxPOURlMmt5MEFJd3lNQQ?oc=5>

### Amazon's AI Spending May Slow, Then Grow Strongly Again (Rating Upgrade)
- Summary: Amazon forecasts a slowdown in AI spending before a strong rebound, indicating future investment potential.
- Date: 2026-12-02 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQUEM4Slc5VDhveWNnVV8xOEJtQ0QxeUZjdkU3UUQ0TGpMSnRDZ3o4V3NQZTFMaVk1Q21rNnk5VngzeE1Qb3gxb2E1RmIyYXBVMFdlekxVQU1uMEVkVzJVMFNmcVhoSzRqUGRwT3E5NEpQbTltMkJEQ29zSzFEZzVNeTlNMDdfMTlxVzN0WmN1UnRiblN0ZHdtcEtkSHFrbHJTUWc?oc=5>

### Why Is Amazon Stock Surging on Friday?
- Summary: Explains reasons behind Amazon's Friday stock surge.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOajFLYlpISU9VMW1QMUhKR1R1dnZaeTE3cXR3Z1RKVTUzM2lyMEhHeWYycGhJVWZReURYU2Y0VEJjNWxUS1ZyT0hNck5LZFNHVmQ4bjAwQ3U2TktWUzFabEY1WkQ2am0wbllnXzFsaXZRX3g0ZHRKdFNYWThMbHVHNkxDUExZU2N4TEUwNUdNcTBuZWI5c0l6NzhhZ2wyVms?oc=5>

### Amazon prices $13B convertible notes offering (AMZN:NASDAQ)
- Summary: Amazon issues $13B convertible notes to raise capital, expanding its financial flexibility.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQTjhBQnBWa2JmekVXd0NKaUxuYWVoN1I1RS0yVmVQTVJpanF0cjlHYk5QOGdsMUdNbUFaZDNYQ05vckMyVFdMajZiS3duYzFMeFlfS1JHWUp6SC1yenZ1aWFFVXEzaXdDM1JoQWNHaU5RcnAzcDZmMUpTTzlVeFd0TExQbU0tZnJ3dXc?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMZN** | **20.92** | **4.56** | **16.27** | **12.10** | **2,798,223,884,288.00 USD** | **11.36** |
| WMT | 45.67 | 10.19 | 23.41 | 5.20 | 998,044,008,448.00 USD | 11.09 |
| MSFT | 24.38 | 7.37 | 17.20 | 18.80 | 3,468,849,577,984.00 USD | -1.41 |
| GOOGL | 15.23 | 5.44 | 18.81 | 24.70 | 3,586,282,487,808.00 USD | -8.50 |

Peers fetched as_of: 2026-12-03; AMZN reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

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
- https://news.google.com/rss/articles/CBMif0FVX3lxTE1TRTdROGFQN1Ezb3pqX19INmV1YkkzcTRfZndnYUVVSzZYMHVwaHNEM2lMbnFkUlBmNFc3aHlJWGlTSXltcGtFUmdqdE10d0UxQlNKQTF0d283bTRVcktteG5OcWtHRkJIdWpOOERtT2hxbUppcTJCczlkQjl3Njg?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQczB0WHkyYmg2cC1FNzhCWWFidWRrclRwa3VYbC1XY3k3dm5NOG5QUjIyMFZmSExiTGpxSlhDMFRlQ1dXdkJDX2Y0dzlWTEVxcjVtMmtGTW9Pdm9uNUp6ZTR0NlhwTThNdDNpNTJCYTVyc2p3eVNtMUxPWm5WeUlsb3JuSmFpTnVOckkwM0t3dDdwY0pMUWRJ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPcjA2bVhyWlhjREJRS0U3bGhRR05CNF9idHlFRE9lSlBNdzlvVWxvSTc3T01wdEx2bmp0RjM4VklmNU5FeHloc1RyOXBBU2pJQ0c4bWV0MGp0OWM3c2pNSUg2dTB1b2IxZ1dxWnZCT0Q0MVFEV3gwOHNjUUYxQkQ5VGxYUmZueVZpRmRLSFVMdDZFdGZpUVI2TGZTSTM?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQdFN2RjNiUmNjblNkZXBYQ1h6NThmSThyUlNld3BzQ01FQjJKTVNpZ0JSb0VDcWZ6SnNVejRTN1VmeUVWamk4b0ZhaGx5NEJBWlZBRXFiYmZiRmpUMkF4ZFFPUm9ib3lvNzFrb1NhUml3RjFESDFzWWgyT3A4YXhxRGNYaXpZc3JXSUhrSkNJbWptU1ExY0xubnJVbWZGYkl4MmUzSVRn?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxOQjVPZFRFYjBvSjFwcDhRRFFaa2s1bUFkYzNiWmQxSDl5NHk1cDBzVXBjNnMyN2twaFZmQjV2YVFjNGJxZG1rSENWMDdqRS0zWWR1eEVRNWVHTFNvZ0p6Z1k1Y1loVndqNHg3VGNqUFcxdnRRUjVFeDhiSUg5NTZVMA?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPekNtVE9LbGxRaVJOajR0dkRDalpxOUVBXzVYSzZfOUVVTjEwZkVZVUNsSlM0aEVkcE0zQy11bi1HaVBUS3hKckxRZ1dEcEs1TWdYRUhPb0xTMFd5elkyNFJLNWo4TUVoQzNhN01STUpkM1dDeHdQZWMtaWRqOUEzcE4wbWFiZzVOSjVLeGhzaUt4MF83Wmo2YU1R?oc=5
- https://news.google.com/rss/articles/CBMidEFVX3lxTE1DanNJeW9QNFdTdDhOcUhfU09ZajY3cDRqQUM5SnBEVUpqOFJfd0F4dm9WN2lPdzR3a0NERmthaldLWnV3aWV2LUdFamFydE8xSG1QQ1pxWEE2dDExb2NnRUYzOGVXR2VmZkNicFdxOUpLcVVC?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPQzdCQjJ1SVJSVUpVQmpCY2VpM2NkOTJDQzhrZWRiTlU0LUItUGtHakdSZkE4TFRoVEdLT24tUHk3c3Z6MFYwREFZWm9jX0RQNkR4WkVXSkEtdFg3MWx5ZmczLU5xb2RlM0pyOE1lT0N2bFhsQ1A0TFRkd1JwYmcwWVZ0NnBRWVl1OWxOeFVPWEE2YnlleUJ1Y2I2UmlrNW15cEliUElXX0piZVFiY2g2SmVYZnpZSDVQYk5pdUhGeUM3RGN4UHFV?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQNUtvM0Vybldkd2FkdWxjNkpjVzFQNm9VWGYya0dpM2pvS1lUTVlhVGhXcDc0SVk0U1ozMU9IcnN5b3c4M292OFJHT2M0ZENzRFJEcFdhWlFQei1hRWJTdmJaS2ZCaGtNYWFRNUdBeTA3clE3ekRhQkZlcmYzaENDMVhvRGc3ZVZBRlNvdk5JVEtoNEpaX3NTbWNGcmozcjI1MHVEVGJlWUtib0xyXzRBX2llTXFLX0V6Vnc?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNb2hfUnZCM2VzS3VrMlRFekMzVjZVT1FHcURtT3RKR1ZrQnQ2U1ZyaFVGSzZLQ0VGNFFjdUxOTTJ1X3AyZFZVd0pBRml0N3kzY2syaGxLQTI4d1dJLVI3YlVRdFlhTWN1MEh3UVZ3OTM3Qmh6OUszUnRXdHAxQVhtbXN0TzJVcG9JWWxOWGl1c0lVaExHVmJDUWY2ZWVnRVFQRmtBMnRqNzFibEktZVBkSGhQaUdZLVRSWnBBcmt3?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxOMkRUYmExcC1hYjhXblloR0c4WTVJNmdDVVNSVFhrTEVXdGxkSng0VnlEZmVzYU5UWTdYZGVzWlZKVThwV1RtUTlCaGg0VUJwNmhwMXNPM0YteEdweGhwU2NELWduR19oLVh2YUtLWU9aS3FWbmFodlExVUN2RWVudnJpOUNRd2NyTkloc0ZsbWhfNmotNlp1YVRhUzJnU1hDLXp3Z056XzZkQzl0TU9fYUx5cDNMTDhBU3pnMThfVQ?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxONl9GamxoVDQxYlpYcDcwM2lEemFWRmFmZFRuVklHNEhsM2loZ08wSGo5WFBLZURtV2JPRnR1b1ptLUR2TEg5UFQ3X3FvdnFOcTd5dVBvcUZFOG43RFJaY1BKNERaSDFRSlhvcjlMNC1PaEdvUFhKOEttYUpJNklBVVVpSWVVQThYS2JXdkJjUnlnWUxaWkxfNVV2bTlqU1BnUG1YcWhFcWotbktKZ0dkZURKWUF2TWtuWXZLMXg5bEdjZUJlcW5XWTIzbkJiNEp3bDUxam11TQ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxON01LQ0dSclB6S0pnTHV0WlNnbGVPMzBDb3plQ2JKYWRPYUFCdDRHNzQwZWt6MTVHakZXakNxZ25Yc2lfU1BMWUNaUkpKOE1LY2lJOEdLdWhfUGU4WGM5M1oyUlZYcXhsbVl0dk9SSm1tZlB6dUNPNlpxMzNCMzkwY3RMNVdpbTdRclBsdmtpSWcwbXhsSEpoNVFSRFk5V1N2VHBZNDRfWHh1MURW?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPOWlEamdnQndUbHVvOE5iVVYyY3BYTlRNNzFaenIzeVFJOUNqazA0bndydFRySkNXcjNQdG13VFJiWERITmotS2NHZUVUVVJ4X1puS0tISXVmS1g3OW5LbElfN0VkSmhGSVhSYWlGNTRQVzk4QWppVGxrYjZveldNelgzc1hfMllrak1nR094cHNIdFRzMXQyRw?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5OSFVqU0FEaUpaTlE1aF9KQmFESkpzNTVqYlZPZG5EWENSREF6dzlqXzA4ay1ncXV1UU1oVGZNSnR0cUd4aXZPS0xOQWhSS09rMF9BYkcxQ2pObWJqMVV2aXZrdDE3OTFzSzF3ZmFhSV9VU2F3Q2dRVFN5OGpjb0U?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5LM3pRZnFoSUJfOExRMkQyUGNvMEIwN1BaTUhVYWVqQlpUb0lwZjVkTTU5NUdKYl9uZEhicWtDbU1mcTFuNjdiNzZyZVBJYXN3blExcTJwazZhdk54dFhTUlpVd2dGYjJvbWhkMnBjYm9walhFaWFUeUNfRlhvVUE?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQQ1c3R2lFSWNwZmxQMS12NFQtSWprY2JlNVJaNHZHM1hnVE9yT1l4V1BjLUZpRUo1R0dKSVEzb3l0Zk1MeFRYakVETkdKVEdjNnZmOGJYbzc3bkZNQ1JLSXEtMy1tOUhoakYzNjJ4X1JxbFR2TjlwMnRYcVplR1FfRXdYZUlJNHA3eEJnVDc0TkpDdjF3ZWgw?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPSm9nTFdvanllZE51a09jcWt2VWFiT1cwcGdDSHFKck94N3FQTzJ0NmVmYnhqYkZ3SUNXcVRoTXlTXzE1cmZtQlUtck5pZU1HQ21tdE5IajJYLXJqYlZ2aFdkNzN5bjZQUzZzYV9KN3FmNlFkeGUyTUxPOURlMmt5MEFJd3lNQQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQUEM4Slc5VDhveWNnVV8xOEJtQ0QxeUZjdkU3UUQ0TGpMSnRDZ3o4V3NQZTFMaVk1Q21rNnk5VngzeE1Qb3gxb2E1RmIyYXBVMFdlekxVQU1uMEVkVzJVMFNmcVhoSzRqUGRwT3E5NEpQbTltMkJEQ29zSzFEZzVNeTlNMDdfMTlxVzN0WmN1UnRiblN0ZHdtcEtkSHFrbHJTUWc?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOajFLYlpISU9VMW1QMUhKR1R1dnZaeTE3cXR3Z1RKVTUzM2lyMEhHeWYycGhJVWZReURYU2Y0VEJjNWxUS1ZyT0hNck5LZFNHVmQ4bjAwQ3U2TktWUzFabEY1WkQ2am0wbllnXzFsaXZRX3g0ZHRKdFNYWThMbHVHNkxDUExZU2N4TEUwNUdNcTBuZWI5c0l6NzhhZ2wyVms?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxQTjhBQnBWa2JmekVXd0NKaUxuYWVoN1I1RS0yVmVQTVJpanF0cjlHYk5QOGdsMUdNbUFaZDNYQ05vckMyVFdMajZiS3duYzFMeFlfS1JHWUp6SC1yenZ1aWFFVXEzaXdDM1JoQWNHaU5RcnAzcDZmMUpTTzlVeFd0TExQbU0tZnJ3dXc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
