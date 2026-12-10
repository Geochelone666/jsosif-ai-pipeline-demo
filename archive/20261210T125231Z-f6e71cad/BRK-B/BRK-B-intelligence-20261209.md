# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T12:57:59.483409+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 2, 'ai': 13, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 6 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 66.67%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 571.4900 |
| Return 1D (%) | -1.0184 |
| Return 1W (%) | -0.7761 |
| Return 1M (%) | -0.6536 |
| Return YTD (%) | 13.6954 |
| Return 1Y (%) | 16.2912 |
| Annualized volatility (%) | 15.1354 |
| Beta vs SPY | 0.0638 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 1.0769 |
| Downside deviation (rf=0, %) | 10.1672 |
| Sortino (rf=0) | 1.6031 |
| Historical VaR 95% (1D, %) | 1.4206 |
| Historical ES 95% (1D, %) | 2.0519 |
| Correlation vs SPY | 0.0638 |
| Tracking error vs SPY (%) | 20.7041 |
| P/E (trailing) | 16.16 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 25.05 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.32 |
| MA50 | 553.1798 |
| Close vs MA50 (%) | 3.3100 |
| MA200 | 507.1928 |
| Close vs MA200 (%) | 12.6771 |
| RSI (14, Wilder) | 51.1236 |
| MACD (12,26) | 5.0801 |
| MACD signal (9) | 7.4438 |
| MACD histogram | -2.3637 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 571.4900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.0184 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.7761 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.6536 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 13.6954 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 16.2912 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1354 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.1672 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6031 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4206 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0519 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0638 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.7041 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.0638 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0769 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.0471 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.3219 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.1575 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.1236 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.3637 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.3100 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 12.6771 -> Clearly above the moving-average trend level.

## TAILWINDS

### Warren Buffett Said in 2017 That This Basket of Stocks Was "Virtually Certain" to Be Worth Far More. Here's What Happened Next.
- Summary: Buffett’s 2017 stock basket outperformed expectations, boosting Berkshire’s portfolio value.
- Date: 2026-12-09 | Impact: high | Horizon: long | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMi-gFBVV95cUxPYUhROUw3MENyNVg5bkhsQUh6U0RUOGlacGp3c0RLUU14d0RzeG1JeG90c1lveDZreFV6VWZLTEdfUnlPUHhmd3JPRzJqOTlwX2taUzFGb21MU2UtRTgzdVdsWlo0bjA0dUp2QmotQVBfX3lNckJ5M0JuazBRWGZrM09DRHZVUW9QaGlTVmF5b1lBdTRPOVNUa1pxeVVyb3NlZlI5T0lqalItS3YzbDhkVXFKRUg5aWYzMFpxaXBmdUZNWjVaNGsweWxpSG1ZOFU1R3lGZmtiSzJhREZkQWFZb2Zud3MtLU1aWEU4Z0xiMGM4MnFtQjdZd2Jn?oc=5>

### 31.4% of Berkshire's Portfolio Is Parked in 3 AI Stocks. Here's the One I'd Buy Today.
- Summary: Berkshire holds significant AI exposure, indicating confidence in future growth.
- Date: 2026-12-09 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQcEdMeDRELUlucEtrNFQyQTd6Qml4TFY5LXQwa1JNbUFIRXk0UjAxSFpXV3U4NzVmMWVfa0paTUw2OFBEblEtdFAyTjFrby1VaDlzTFo0TVdtT0JlZ2MxcThBVF8tcjNUZC1GS2hRTFl0TlZaZDVCel85YzZXa1MzUjBuTWF2U3VUX1luS0ZkSUNrX250ZHgwYnE4U1c?oc=5>

### Warren Buffett Wanted Berkshire Owners Who Think in Decades. Its Stock Has Been Higher After Every 10-Year Stretch Since 1980.
- Summary: Long-term performance underscores Buffett’s investment philosophy and shareholder value.
- Date: 2026-12-09 | Impact: high | Horizon: long | Confidence: 0.92
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPMFRnUHdJeHNnSGZWVkFCc2F1d2lWQXM0UktMWTRPcHBlSDlpcS1NNTZZQU54R055dXg3ZDhlQjBUV1BmVHVtdC1BQXROVTZrUm8zeDJBblJnNmRMZVFBYjdFQ3JDSXhWek9LRzRmd0hXMHNyamg5LXk4R3BRZm9udWI0UTlqVDZ4eXRKMndwVV9jMFNyaEd2b0VvVS1TYlRjTXVoOGlB?oc=5>

### $1,000 Invested in Berkshire Hathaway When Warren Buffett Took Control Is Worth About $70 Million Today
- Summary: Early investment in Berkshire has yielded extraordinary returns.
- Date: 2026-12-09 | Impact: high | Horizon: long | Confidence: 0.93
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxORGloQ09Sa0ZsZ2QzeGRtZlBEcDUyRU4wYUlmaEpHQmtMRUZXeV9sVkZyUWZPR2xpUUFTeFd3UVJjR0tkWUFaSEF6bmh2QldJYWswYUJ3MGlTeEJ5VTk4bFZBZWcwV2ZlcWNYdFlTZjJ6WEZZLXJzYklsY2lfOUZyaENSdm1HcWxnR0t4bjBwZWo0Y0FFUUp6REFPM01vcms?oc=5>

### Warren Buffett Never Touched His American Express Stock Since 1995—Here’s What $10,000 Invested 25 Years Ago Is Worth Today
- Summary: Long-term holding of AmEx stock demonstrates Buffett’s patience and value creation.
- Date: 2026-12-09 | Impact: medium | Horizon: long | Confidence: 0.88
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNMzBRUFRkVUFQak9TQk9VOHBaYVNna0dtT0JuSzNCZEpDcGlrTlBrOUppUTNtckJiUlZuUU1MZ05ITS0zRmtZb3RYamo5eDl4bGhnTTdXQU5rVENFMXg2OFowV0s0aXpaczdaRnpUYkE5OUNJaVRFQlQ2Uy1ZWWM1WG5ZeWtNVHI3Yl94eUl0MU9ZaDZzYTFPbGV4Y3ppYnM5YTJnbQ?oc=5>

### Berkshire Hathaway Stock Could Reach the $650s by Late 2027 if the Economy Keeps Humming
- Summary: Forecasts Berkshire stock to hit $650s by late 2027 if economic conditions remain favorable.
- Date: 2026-12-08 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQdmdkMC1NLTF3bXV4aUdfbGhfanZPUzNwRHpYWTVxZHN1dlhvNmVqcHA4Ykt1LXJCN1RTWEs1NldVOGZWUjJ1RnFpc1RNRUZaYkw2WFlkeFR6cDdLN3FwalNMZEljMGdCTG5kTnBvbnNtM1gybF9sOU1KUG1pamxqV1lFMDBKQ1BtZkJFR1Q3blVjZGtiN2hSYXQzQmxuMlVzZ2dz?oc=5>

### Berkshire Hathaway Inc. (BRK.B) Is a Trending Stock: Facts to Know Before Betting on It
- Summary: Highlights Berkshire as a trending stock, suggesting positive market sentiment.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNQzQxTWhGS3NFYi1oVURHeUJiNEdHOXFSYUxaaEk2c1QyQmllS0FYNEtoTUE3eVBvVk5jeFlRSnlydExiVVlpRllnWHdldjZUTmVQSWJnaDZiUHlRQzQtRXRNRkNCMnlnOXg1emE5Q2RhRDZKNVJsN2lTTEpubkdMR1FJdXl0SnpPMEN6OEVlTjVISTN5U2ZoUw?oc=5>

### Warren Buffett Laid Out a Simple Strategy to Beat Most Investment Professionals in 1994. Decades of Data Back Him Up.
- Summary: Reveals Buffett's long‑term strategy that outperforms professionals, indicating strong management guidance.
- Date: 2026-12-09 | Impact: high | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxNUl8zYTM5RFVyZXhYeVZsb0JPNE9TaTcxNld6WnZhZE9SUDBKVnhvdHNjSlY4VmZBNU1VdmlDYWhLM3kzRVdUQkdQMHRiRHBhUV9Yd293OHhpU2tQeXgyX25GeTAxWFl2bjV5ckd1U2s5bWJ0eXRUcVhWblJCTmRnZEJvd25kOVhaNlByVHR4d1liSXd2SlBINTlYYVRjSU9malJ5SnliMlBHNkFONGJjZW1iUkozNF8zTzZkSC11eVA2Z0FmNjV2Q3pKTTJvaTZBTkhQcTBtR2o?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Berkshire Hathaway Held These Consumer Dividend Stocks. Here’s What Each One Pays
- Summary: Berkshire Hathaway Held These Consumer Dividend Stocks. Here’s What Each One Pays
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQdnNqUGRqZlZUZFBVcFFDeU1LLUozMTZaQUhxNVN5ZVVGUlBsNDJ1V3NLczZ0TTduYU5wSUQxNm1QYnBEYUtGdWN0cVVNcm9zNW5XQU5RYjJVVFItSVhnUndGanpJQ3o4SUxKSGE5LV9HOW9fRE9qTkxkZ2lQbmRaak5Kd01icVc1d1N1b0lTNG54UDhrbHAxZFpZWlc0a3pKS0pjQV9Fbk9hX3Z2ak5DMHZxd1BZdWI0RE5MZUNSckY?oc=5>

### Berkshire Hathaway Paid 1 Cash Dividend in Warren Buffett's 60 Years in Charge. Here's What Shareholders Got in Return.
- Summary: Berkshire Hathaway Paid 1 Cash Dividend in Warren Buffett's 60 Years in Charge. Here's What Shareholders Got in Return.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxOT1lrUms4emctbjRCWFNtSG51U3F0a1JkYUk2cldMa1QzRmZHcDQ2R0EydVFuN2Q0ZjFfZC1xSUlKVWdHUDZORnIxbi1CTEVkMFlzYnY2ZWpRNGZ2UUNwaUV4c0Z6Z1I3ZnRUc2JlQzItMHd2QVNaV2hCOUhlMVkza3FKWXRORkpTZzdGeXY2QXVpWGl0UzhxdVU3RTJ0NlUwWTlTanE2bzZtT2NyNWFUZ2FBamlVNlBjakp4M1ZjS1pON0ZMZ041X01mVVcxUzRQMnljTlZMVVpwa0MzeWQxWTBQQTNoUEUtWFhLcQ?oc=5>

### Warren Buffett’s $157 Billion Berkshire Hathaway Stake Is Headed to Charity. Here’s What It Means for Shareholders.
- Summary: Buffett’s stake to be donated, potentially affecting shareholder value.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNNUFHRHhMMEhBLV9rWGdJbXBDdjNrYUtDNVdpZ2hMUkF2Z0c3RlZNRVVBOW1CUEZvazJVTWZ2NGdBQjZCcVluOVpWY1RoYVFlRDFrMWc3QUdsd1JKalQ2d3U4TklYNE9VYzhhWmF3SFUzZVNBamRfNkZRbDdvT0ptSDVRSUpQbXVYUjRXTHFJenlrNFlkWGxjeTVFSEJ4TElUMmpv?oc=5>

### Did Greg Abel Buy the November Dip? 2 Key Dates for Berkshire Investors in 2027.
- Summary: Insider Greg Abel may purchase shares during a November dip, potentially influencing Berkshire's share price.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNN2lobXQ0c3NnVmpuOFdtSmNXMDQ1VHh0eHVrRi01Zm1LTUhHZGViU2VtRjZjdFVZWk5IcUtQYXBQcFpUXzhLOVZNV2M4bXFXQVlZNXJRMGhpdEppQTZwRV9BQ29LLXZtdU5vS0RTemdOOFhDVV9zNFAzU2lpU1FiWHV3cFBpSmVtejg5dHVqTW9mdS1fYXc?oc=5>

## RISKS

### Warren Buffett’s $160 Billion Fortune Comes With a 2034 Deadline. Berkshire Hathaway Investors Should Be Paying Attention
- Summary: Buffett’s fortune has a 2034 deadline, raising concerns for investors.
- Date: 2026-12-07 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPaVVUbzFub0JTODN6RzhyUk82THRiNUtpM0hCcjlSX3lUbWpHcThBVDB5Z2ktVV9BTTcwbndpWEpsQmlfOGF0X0RueWc0WmR2YUN1ZjhTMWVBa0VIM1VkWTBPSGZfUTRrVFFwREkyVFIzWUh5N0F4WEVPdlNaWXNoWHpLV3NBb1lZeXRjWHBiVlRuOGMyTF8zM0t4WlNaS2tR?oc=5>

### Dividends Incoming? How Greg Abel Could Break From Warren Buffett’s Berkshire Hathaway Playbook
- Summary: Speculation that Greg Abel may initiate dividends, diverging from Buffett's policy.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.4
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPbjVRWXlnaGQ1WTNfZ20wc0RMWWNoUS14NzB4VS1UX2RtUUo4NVp3R3VtalJTRE9CTWtZOGIxYkV3V2hVRG9Ib0ZaSFUtTUw2THozNWtxcDVYbWZYcjE0UmgzbnBRODVIY1NUYkNHcDZxZkFMU09UTTZJQVRJUVpuZUJmNi1NWkFzNWc1SmdUT0dNaE81a3lfUTQzM05BaTNtU0lIRFRoTGN5NDlYUTBsbV9Mc3RLenBPRTBPOEw1a08?oc=5>

### 22% of Berkshire Hathaway's Portfolio Is in 1 Unstoppable Stock. Here's What It Says About Warren Buffett.
- Summary: High concentration in a single stock poses portfolio risk for Berkshire.
- Date: 2026-12-09 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNYmVSZHM3UEFiYlF4TEJzRnJyd1haNGxGandTZm1uYW1yU2hQWEloOEl0R2VVdUVJV2JXSTVzUGw3UzgxSU9zTndnVFNGeHVPLVJ5c3g0VlBFcy1ZMjN6d2ZCMC1NUWluSUYxV3UwS1piZFRmN21pNDVObHVRQXktOGJwUFU1MGtGZnN2YVpCVm16TzVNWDV1TUM1UFJFbUhk?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.16** | **0.00** | **-2.04** | **11.20** | **1,214,141,562,880.00 USD** | **16.29** |
| MKL | 13.64 | 1.26 | 7.76 | -11.20 | 23,253,770,240.00 USD | -8.06 |
| FFH.TO | 10.23 | 1.48 | 9.01 | 1.90 | 58,186,379,264.00 CAD | 17.75 |
| L | 15.11 | 1.21 | 8.57 | 1.90 | 22,058,729,472.00 USD | 6.60 |

Peers fetched as_of: 2026-12-09; BRK-B reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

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

- https://news.google.com/rss/articles/CBMi-gFBVV95cUxPYUhROUw3MENyNVg5bkhsQUh6U0RUOGlacGp3c0RLUU14d0RzeG1JeG90c1lveDZreFV6VWZLTEdfUnlPUHhmd3JPRzJqOTlwX2taUzFGb21MU2UtRTgzdVdsWlo0bjA0dUp2QmotQVBfX3lNckJ5M0JuazBRWGZrM09DRHZVUW9QaGlTVmF5b1lBdTRPOVNUa1pxeVVyb3NlZlI5T0lqalItS3YzbDhkVXFKRUg5aWYzMFpxaXBmdUZNWjVaNGsweWxpSG1ZOFU1R3lGZmtiSzJhREZkQWFZb2Zud3MtLU1aWEU4Z0xiMGM4MnFtQjdZd2Jn?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQcEdMeDRELUlucEtrNFQyQTd6Qml4TFY5LXQwa1JNbUFIRXk0UjAxSFpXV3U4NzVmMWVfa0paTUw2OFBEblEtdFAyTjFrby1VaDlzTFo0TVdtT0JlZ2MxcThBVF8tcjNUZC1GS2hRTFl0TlZaZDVCel85YzZXa1MzUjBuTWF2U3VUX1luS0ZkSUNrX250ZHgwYnE4U1c?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPMFRnUHdJeHNnSGZWVkFCc2F1d2lWQXM0UktMWTRPcHBlSDlpcS1NNTZZQU54R055dXg3ZDhlQjBUV1BmVHVtdC1BQXROVTZrUm8zeDJBblJnNmRMZVFBYjdFQ3JDSXhWek9LRzRmd0hXMHNyamg5LXk4R3BRZm9udWI0UTlqVDZ4eXRKMndwVV9jMFNyaEd2b0VvVS1TYlRjTXVoOGlB?oc=5
- https://news.google.com/rss/articles/CBMi-wFBVV95cUxPQU96ZFAwSEQwemE5R1YzSF8xTFpDNmdCbldLQjBjMlYxejFTWVpnQnk1NlZhWUtCeW5WRmFjZExiZG8tVFBmWnR2N0RZY1FucTdwdk5UMmFXcXZwaFRKcUM0bU5JZmcwblVLWjBNM0czcm5NY3hTS092VHhJb2oxTko3TzNnWmhJb0k1UHZVQ0hMajdWUDgxLWRCSzFqbzlEaEM5bFBMb2dIajEzXzR1bzVxeFRwZHRZeTAtWmlYb3NGU0txcjB0VjJDeUFLLVdBeTVDVHAwak0xSXhEUDZRUjYxeG1CUTlXSkxyZkN5M3plWnVnc29nU1Fmdw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxORGloQ09Sa0ZsZ2QzeGRtZlBEcDUyRU4wYUlmaEpHQmtMRUZXeV9sVkZyUWZPR2xpUUFTeFd3UVJjR0tkWUFaSEF6bmh2QldJYWswYUJ3MGlTeEJ5VTk4bFZBZWcwV2ZlcWNYdFlTZjJ6WEZZLXJzYklsY2lfOUZyaENSdm1HcWxnR0t4bjBwZWo0Y0FFUUp6REFPM01vcms?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNMzBRUFRkVUFQak9TQk9VOHBaYVNna0dtT0JuSzNCZEpDcGlrTlBrOUppUTNtckJiUlZuUU1MZ05ITS0zRmtZb3RYamo5eDl4bGhnTTdXQU5rVENFMXg2OFowV0s0aXpaczdaRnpUYkE5OUNJaVRFQlQ2Uy1ZWWM1WG5ZeWtNVHI3Yl94eUl0MU9ZaDZzYTFPbGV4Y3ppYnM5YTJnbQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQdmdkMC1NLTF3bXV4aUdfbGhfanZPUzNwRHpYWTVxZHN1dlhvNmVqcHA4Ykt1LXJCN1RTWEs1NldVOGZWUjJ1RnFpc1RNRUZaYkw2WFlkeFR6cDdLN3FwalNMZEljMGdCTG5kTnBvbnNtM1gybF9sOU1KUG1pamxqV1lFMDBKQ1BtZkJFR1Q3blVjZGtiN2hSYXQzQmxuMlVzZ2dz?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOcjR2dWF0TnNZSlR1dFRMVmNobXVQd01raVE0R056Y2JCV3hJMEVueE4tMVdKbkI2SHNLeUoxOWxWa2V3ZllvTDVPai12LURVM3RyZWxSR2lKZDZwcFVsMHJTTmVqSVk5eXdKLVEzVEdxT0dwbTc3YWgzOGlnbGpUdTRKSGlUb2t5cjFIS2hOVVN5WHp0WmJjVnZpMUpaSDFzMEptUjk4anVoYVpy?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNQzQxTWhGS3NFYi1oVURHeUJiNEdHOXFSYUxaaEk2c1QyQmllS0FYNEtoTUE3eVBvVk5jeFlRSnlydExiVVlpRllnWHdldjZUTmVQSWJnaDZiUHlRQzQtRXRNRkNCMnlnOXg1emE5Q2RhRDZKNVJsN2lTTEpubkdMR1FJdXl0SnpPMEN6OEVlTjVISTN5U2ZoUw?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxNUl8zYTM5RFVyZXhYeVZsb0JPNE9TaTcxNld6WnZhZE9SUDBKVnhvdHNjSlY4VmZBNU1VdmlDYWhLM3kzRVdUQkdQMHRiRHBhUV9Yd293OHhpU2tQeXgyX25GeTAxWFl2bjV5ckd1U2s5bWJ0eXRUcVhWblJCTmRnZEJvd25kOVhaNlByVHR4d1liSXd2SlBINTlYYVRjSU9malJ5SnliMlBHNkFONGJjZW1iUkozNF8zTzZkSC11eVA2Z0FmNjV2Q3pKTTJvaTZBTkhQcTBtR2o?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQdnNqUGRqZlZUZFBVcFFDeU1LLUozMTZaQUhxNVN5ZVVGUlBsNDJ1V3NLczZ0TTduYU5wSUQxNm1QYnBEYUtGdWN0cVVNcm9zNW5XQU5RYjJVVFItSVhnUndGanpJQ3o4SUxKSGE5LV9HOW9fRE9qTkxkZ2lQbmRaak5Kd01icVc1d1N1b0lTNG54UDhrbHAxZFpZWlc0a3pKS0pjQV9Fbk9hX3Z2ak5DMHZxd1BZdWI0RE5MZUNSckY?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNM1FYWGpwOEpzclRQOE1Ubms4Tko2ZXBseTV2enBidHJkdV9va2JqQW5lbVZOMDVfbzlIeDhxTlhYZWpieXhkOVVab0VZd1JyVEVCWHl5S0JpNEJ2VFBHalJEdGU0S3diZDhMVEhIRzR0VUdTR20zRTdyX3g3ZzJGb0xSd0F6RGJYTHJZUGhKc2lnb2VBLXpwTjJ1bGlJMW5VcElRa21qX29LUQ?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxOT1lrUms4emctbjRCWFNtSG51U3F0a1JkYUk2cldMa1QzRmZHcDQ2R0EydVFuN2Q0ZjFfZC1xSUlKVWdHUDZORnIxbi1CTEVkMFlzYnY2ZWpRNGZ2UUNwaUV4c0Z6Z1I3ZnRUc2JlQzItMHd2QVNaV2hCOUhlMVkza3FKWXRORkpTZzdGeXY2QXVpWGl0UzhxdVU3RTJ0NlUwWTlTanE2bzZtT2NyNWFUZ2FBamlVNlBjakp4M1ZjS1pON0ZMZ041X01mVVcxUzRQMnljTlZMVVpwa0MzeWQxWTBQQTNoUEUtWFhLcQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNNUFHRHhMMEhBLV9rWGdJbXBDdjNrYUtDNVdpZ2hMUkF2Z0c3RlZNRVVBOW1CUEZvazJVTWZ2NGdBQjZCcVluOVpWY1RoYVFlRDFrMWc3QUdsd1JKalQ2d3U4TklYNE9VYzhhWmF3SFUzZVNBamRfNkZRbDdvT0ptSDVRSUpQbXVYUjRXTHFJenlrNFlkWGxjeTVFSEJ4TElUMmpv?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNN2lobXQ0c3NnVmpuOFdtSmNXMDQ1VHh0eHVrRi01Zm1LTUhHZGViU2VtRjZjdFVZWk5IcUtQYXBQcFpUXzhLOVZNV2M4bXFXQVlZNXJRMGhpdEppQTZwRV9BQ29LLXZtdU5vS0RTemdOOFhDVV9zNFAzU2lpU1FiWHV3cFBpSmVtejg5dHVqTW9mdS1fYXc?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPTWhjUlJMZmNxVTBKRk5PWFJjMXJuTFZvUzFURmQtQlhPUHN2TV9peWViVTF0dGtQZzFZUExqclRvc2ZabmJqZ3ViZERlNk5uNWdNM0tUZVJMbDVia2l1cjFWSWcxdEtUWTg3NkJGQ1R4TFF3SV91eFUxOWN1ZkQybThsMUdwZkVGTENIdVJwMmM0eE5wMGhiXy1xOWY3RENlbmI0VW0zZnZVc2owcTZLUS1QTTRkZjRCZHZveWh3?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPaVVUbzFub0JTODN6RzhyUk82THRiNUtpM0hCcjlSX3lUbWpHcThBVDB5Z2ktVV9BTTcwbndpWEpsQmlfOGF0X0RueWc0WmR2YUN1ZjhTMWVBa0VIM1VkWTBPSGZfUTRrVFFwREkyVFIzWUh5N0F4WEVPdlNaWXNoWHpLV3NBb1lZeXRjWHBiVlRuOGMyTF8zM0t4WlNaS2tR?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPbjVRWXlnaGQ1WTNfZ20wc0RMWWNoUS14NzB4VS1UX2RtUUo4NVp3R3VtalJTRE9CTWtZOGIxYkV3V2hVRG9Ib0ZaSFUtTUw2THozNWtxcDVYbWZYcjE0UmgzbnBRODVIY1NUYkNHcDZxZkFMU09UTTZJQVRJUVpuZUJmNi1NWkFzNWc1SmdUT0dNaE81a3lfUTQzM05BaTNtU0lIRFRoTGN5NDlYUTBsbV9Mc3RLenBPRTBPOEw1a08?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNYmVSZHM3UEFiYlF4TEJzRnJyd1haNGxGandTZm1uYW1yU2hQWEloOEl0R2VVdUVJV2JXSTVzUGw3UzgxSU9zTndnVFNGeHVPLVJ5c3g0VlBFcy1ZMjN6d2ZCMC1NUWluSUYxV3UwS1piZFRmN21pNDVObHVRQXktOGJwUFU1MGtGZnN2YVpCVm16TzVNWDV1TUM1UFJFbUhk?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
