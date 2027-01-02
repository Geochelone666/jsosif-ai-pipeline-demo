# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2027-01-01**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2027-01-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-02T04:59:35.537158+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 2, 'ai': 15, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20270101T051715Z-58433a06/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'short_term_price_move_in_structural_risks': 2}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 9 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 32.0%; oldest publication 2026-12-29

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 680.0300 |
| Return 1D (%) | -2.6052 |
| Return 1W (%) | -10.5271 |
| Return 1M (%) | -1.4911 |
| Return YTD (%) | 138.4856 |
| Return 1Y (%) | 138.4856 |
| Annualized volatility (%) | 89.0460 |
| Beta vs SPY | 3.2327 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.4200 |
| Downside deviation (rf=0, %) | 55.6419 |
| Sortino (rf=0) | 2.2725 |
| Historical VaR 95% (1D, %) | 7.6794 |
| Historical ES 95% (1D, %) | 10.8712 |
| Correlation vs SPY | 0.5768 |
| Tracking error vs SPY (%) | 80.9301 |
| P/E (trailing) | 6.13 |
| P/B | 4.19 |
| EV/EBITDA | 4.48 |
| Revenue growth (%) | 366.30 |
| Forward P/E (estimate) | 3.27 |
| Gross margin (%) | 84.64 |
| Operating margin (%) | 79.70 |
| Return on equity (%) | 104.48 |
| Free cash flow yield (%) | 6.16 |
| MA50 | 760.6183 |
| Close vs MA50 (%) | -10.5951 |
| MA200 | 815.2480 |
| Close vs MA200 (%) | -16.5861 |
| RSI (14, Wilder) | 41.4771 |
| MACD (12,26) | -9.0752 |
| MACD signal (9) | -2.2099 |
| MACD histogram | -6.8653 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 680.0300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.6052 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -10.5271 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.4911 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 138.4856 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 138.4856 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 89.0460 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 55.6419 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.2725 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6794 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8712 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5768 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.9301 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2327 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.4200 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.2689 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 84.6390 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 79.6950 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 104.4760 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 6.1555 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 6.1341 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.4771 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -6.8653 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -10.5951 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -16.5861 -> Clearly below the moving-average trend level.

## TAILWINDS

### Micron Technology, Inc. (MU) Stock Forecasts
- Summary: Analysts project upward price movement based on earnings outlook.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPR1A2LTRvUmFBdDhuam9TbGdJZGx4QTFyWDc0ZVFYSWpKSm45bTR3U3Z1amRkWjN5Q1lnbG95U24ybEhHbXlNYnFscVltblp2MllJcjJSSXdSMzF4ZnFhTDQwV01IXzdya296LVZ1RnMwSWY1aThVTzgxdllEQ2gyOUZTdS16M09rMFJfM09yVFM?oc=5>

### Micron (NASDAQ:MU) Stock Falls 42% From Its Peak, but Wall Street Sees 91% Potential Upside in 2027
- Summary: Micron’s stock dropped 42% from its peak, yet analysts project a 91% upside by 2027, indicating potential long‑term growth despite short‑term decline.
- Date: 2026-12-31 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE1ndXRSamdEd2NCbzc1NlNWdHQzNEl3MlBaaUhIeGowR3Q0R0NqM3BtY3FYMGZRSFpLaXcwQ3dHa1lGSTMyMENPUkY1OVo0aFVqbVNJMnRhTV9KdkYyX2NVbjdUSDh4Y0d5ZlU5ZjBoRjNhQVQwNDYwck5RLTZobEE?oc=5>

## HEADWINDS

### Micron Technology Stock Slides 21% Over 9 Straight Down Days
- Summary: Micron Technology Stock Slides 21% Over 9 Straight Down Days
- Date: 2027-01-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNWjh5UmVMcDdBaS1kNjBSWWRndWNNakh2cEZ6TEotSkJxNGtYMG8yU0RiOUZaVmNTbnpiSUctZjJOUFFCTTR1OHg0SnhXX2NRN1BGQ3ZMdldQdmpIRnZYOUlmS1NwQjdBT2YzWXdrVjIyNkZJY054TVpCQWxaVXJEbVh6MW45STJEY25TZUEzVk01ZnVmNDExbFlQQzVZRkp6QjM2N1hSdzJmTkc3V1FGWWtGX0F3QkoxLXc?oc=5>

### Why Micron Stock Keeps Falling
- Summary: Micron shares continue to decline, reflecting investor concerns about earnings and market conditions.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQMUZIQXZ3b1Z0UERKZkt5UmtwMFFrZWVyR2c4bndaV2dGVU80NmVhYXh2U3pROE4yRkRHLTRYTVd3d01UVEpSUGQxVlJQMWdjM0E3aDlKdTJUNmVnLU5TbEx3bGJxUTI2TTkwczNEVk13aTJTRHk3WEZkQTJvZkF2LUIzY3h2MmZsaDg5QzlzZlhRTjFuczU2UGw2NA?oc=5>

### Micron stock on track for first 9-day losing streak since 2015 (MU)
- Summary: Micron shares are falling, entering a nine‑day losing streak, the longest since 2015.
- Date: 2026-12-31 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxOdHFpS25UeGhJblNHeEZKcTU5ajdHTi1lTGNCZjlzaTlhR1oxcklDX2pHLThYZVNtekNHZGJ2N0pXVmlvTEd5U00tQWhGM0puQ3dfSGFyV0F6ZENtWE1zd2ZOVU9vRXU0cHlMR3VEcVRSOFFnM19NS1FWdHcwa0g1TGtvM3FCUzdyUGt5dU04RGxVV3pqN3pVbE5COWswaTUyRUE?oc=5>

### 6 Red Days In A Row: Micron Technology Stock Is Down 13%
- Summary: Micron stock falls 13% over six days, reflecting market sell‑off.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxPaUJiZTJHMnVpRWJUNEFQVjFneDdrd0NvWG1zcXd1UTRfd3EwZ3Nkck5WMkh1M2ZhV25ZTW92dm01dEd0WTdyUjViei1ESy1ScWtxT2daRG9vMkgyUE5EY1dqRFBqdVJxV182S3VCaG5zTnhRdTNRLTdoeWZQT09xNFVsdzRBdE44d1BYQTY3Mk1Pa3JQcVE5SlBPVFdfdjl4MEE0SXhuaUxVNGI5MURXV2RGSQ?oc=5>

### An 8-Day Losing Streak Has Micron Technology Stock Down 19%
- Summary: Micron shares dropped 19% over an eight‑day losing streak, indicating a sharp decline.
- Date: 2026-12-31 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNem9fbnZxcTNDV00wWGJUMS0zVFlPbF9SYXkzQVhxMHV0SFJyNjBPTmdodlI0Y0pXenlkVHY5VUJrRFA4UTJVeDJDSEIxaHB3SEZlclRrVHRHQmpGZ1doX0pOYXBJNjBhYnhCRDRrNDdtZmkzQWVfT2NKWWpMWHFXa3BGOHhTY19YOWFTQjBMdmpHREQxV3pIUkdSWE9UNF9EUVNmMHdLeVNicnBHMFlwdWE0TjF1c19u?oc=5>

### Micron Made $47 Billion in Just 3 Months. So Why Are Investors Selling the Stock?
- Summary: Investors sell Micron shares despite $47B revenue, raising concerns.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPeFY1cktac3ZsWVlSVUpEUDM1YkhZYjZnN0VkZ3FCbDZ6WnFvR19uTnAtRm9TdjN6NVdpbTduNF9EREljUjhvVTN2NU1IME81dGpmMEFfUUhhRzBGZjBjY21FOVlmcUZqTHNNTENRZmx3WS16VmxZcElJTU9ubFl3dFNWQjF4eFROenUyUDBGX3pReGZ5MnZB?oc=5>

### Micron Director MaryAnn Wright Sold Nearly $4 Million of Stock Last Week. Now the Memory Giant Has Fallen 7% in a Week as a China Chip Deadline Looms
- Summary: Director sale and 7% share decline amid looming China chip deadline.
- Date: 2026-12-30 | Impact: high | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxONWVZUHJxRjh0OXdMZW5PeGE3czR4bGNfSzVqd2tBMHBVbFZXUG9RSHdiSzljOHB5QktBUlpQbDVteFl2RkZvMkVoaHBDQUE1b0h2X29iVlpObEdZcTVMVFQtQ3RCNUdvZ3d2a2ZLbmwyclVDTDltN2loLUJGV0RjcUhDR3J2ejRKZGI4WmRnQV91N2JRdGVNbjRkZ3VQYkRPTlE?oc=5>

### Micron Technology (MU) Keeps Declining. Here’s What’s Happening
- Summary: Micron shares fall, reflecting broader market concerns.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOOWYyM09icUh2X3BkX1RhNzVUUFMtaklJMGItcFlKbUd4Z3JBN2lLZ19EREk5Skh6NXhhM0VsYzc2WnFxOVJES2VNbV82ajBkdmdHME1KNy1kWG9IUzJhaGtnMGh0S2RNNkNqOTVFemFValhNRlJpbUNqX0VjQUV5NHpSRUViU2hOSFlMSUpCRzY0dWljYTdudmUySm15bFdMOHpJ?oc=5>

### Micron (MU) Stock Sees Fair Value Cut As Analysts Weigh AI Demand And Margin Risks
- Summary: Analysts lower valuation due to AI demand and margin risks.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNSXRpZjdfQzh0dEpOdE1fejRvaDJUa1hVNll6UDRHSHlJS3ZDWXRtakYtQkVxM21fSzljT0JaN25zNkg4NjJDY2NRVmJZLUdaSEhoSkk3cDJvR1kyS1JGM0pTYnNfcGQyRnQ2WENxMTM2Q2RfamxqTlQyakJHdm5mMWtXRng1UTJWUXZsbW42TGRTaDRX?oc=5>

### Micron Technology: MaryAnn Wright Sells $4 Million In Stock
- Summary: Insider sells $4M of shares, indicating potential confidence shift.
- Date: 2027-01-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOcVNlZUZMbl90bjVlM2pPUEIzWThVcWlVTUdUOHlReDdhdW1wWHVId0hyS3ozVkNTUkR4dVhTRmJJcTlJQmFFbnZzaFJ4QnlhdVFGelBtQ2dxWmJfcVRLR1hqaVhfVjhvUHFWVjFvS1pTN09MTGZCUnZoa0V1MGRfXzFYMWdnQWZlRkcxc3hIRDZDdGpNWGFrcGYtQjR2SWtNcnpILTNVSjAwWmdVcmc3R1g0aWdYdWxGUl8zeUhLY2pjMHU2?oc=5>

## CATALYSTS

### Micron Technology (NASDAQ:MU) Delivers High Growth and Improving Fundamentals Across Earnings, Sales, and Cash Flow
- Summary: Micron Technology (NASDAQ:MU) Delivers High Growth and Improving Fundamentals Across Earnings, Sales, and Cash Flow
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxOVmVPdTgxSE5SOS1rRFFzWklGdnhTb3I3eUZwdjJpN0lMWEFQRHU2MFJ3SkhDakJPRm0ySHpndV9wdWxfeXlVVjFLXzJVSnMwTjlrRjBxaFFfVUJfZnBNa1dWeHFUb2Vkd3BNNHNxQ1lrczkzRmpjUldCa3k0bFFvM25aYWFGTnZuRDZ1Y1ZFX1A3M1VNZ3lTX01kTWV3ZlhRTG14SjNzTXNRbEotWFVEYmk2Tmc5S1BjSkROZlota3QtNmlvZnNhSkxibE1zNHkzenpJZFNKUmRyYmFJcUxZYUhHaEQ1NmRtTWY4bUw3ZGZ0dw?oc=5>

### Micron Technology (MU) Gets Big Customer Funding Locked In For Memory Supply
- Summary: Micron secures substantial customer funding for memory supply, strengthening its revenue pipeline and market position.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQMW9WcWtIMUFKeklhX2xUUXdobGlJbWg2Sl9oTUpDTFJwdEpLelZBT1Z0SlhwSEgxVnBxVlc3cEYxb3QzbUdmZktZdWRNcGNUbk9lblFkcHBVQTNCSFVzdGpkckxxcFZwZGhnUFl5NVgxN1ZGcGh4RjNick1NVVVtcVNrX3lxWEVoTE9MaWh5eDBoalhCOVdmMVNB?oc=5>

### Micron Surged 139% in 2026 as AI Demand Delivered Record Revenue and Sold Out Its High-Bandwidth Memory for 2027
- Summary: Micron's 139% surge driven by AI demand and high‑bandwidth memory sales.
- Date: 2027-01-01 | Impact: high | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxNbXdmMi1zQzhnZGswbWw3QmdScWdfSm9jbWE0R0RPV0paOVUtNXJCTmhYYmY2TFZCcGY3Wk1KZEV0OEo2SHdsbGF6VVM5YmdTNGJSUWVmTkRmUE53NldVcTJsTEw4X2FXUEU3dldDekZodHV1R1JFdEwyVTdqdjI4ZU1ZSVlwU1ZzYkFlSi16YWhRZTd1R0FFRW5rR2d6T3BqVnEwdURYWWtuLUVROHZmVUpMWlJzX0FkUDM5T25qa3pXX0Y4MnVWQ1RBTGQtZ1pmb2pfRVF3Q191YXM4RTJEYi1DeVY1NzZJQjQw?oc=5>

## RISKS

### Micron Stock Slips for 8th Straight Day: What's Going On?
- Summary: Micron shares fall for eighth consecutive day, indicating market concern.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxQa0lLRFF6V2s4cU1sdkd0VHBkcEN4TFV1YU1jUDVBcXdqZGYtZDVoWTJwZUdKRGp0aDdsOXoyQWtXMWJOYXdnNHlsbXBMcEpCMnJqSm15QTg3akh1WXZYNmNjYmpHeFpVSDFIQk16N2c3T19nZFU0Yjdwb1RpT1FBbGh6Yk9MUHhFdTVNMTJGNHVZeXFPRzhCWFFJcjdDN0V3ODJzd3Vncnc2RzNseFJWc3RncE94dw?oc=5>

### Did AI Demand And Export Curbs Just Shift Micron's (MU) Investment Narrative?
- Summary: AI demand shifts and export curbs may alter Micron's investment outlook, introducing uncertainty in market perception.
- Date: 2027-01-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQREhiM2NOU2xPbGhXNmxlLVMtaVJPNFNVUmFjYTF4dHdUQlpZbEJrT2NKY2JRcHBJZmV3NnVSbTloYUlnSl9OLWotMkpDSjIycVVlTXVlSER3akVkOG1fdnVPM2s3R0w2S0ZXUkFlUGNDdkxvNUYzWk1xU24xZS1HOGZmVG43cXVMODhFRXJIMEhSSU5DY2c?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **6.13** | **4.19** | **4.48** | **366.30** | **768,879,427,584.00 USD** | **138.49** |
| WDC | 12.17 | 13.84 | 20.46 | 55.50 | 129,534,558,208.00 USD | 101.20 |
| STX | 31.46 | 39.91 | 23.71 | 61.00 | 137,720,594,432.00 USD | 118.84 |
| NXPI | 20.60 | 5.46 | 13.62 | 19.30 | 65,982,431,232.00 USD | 22.67 |

Peers fetched as_of: 2027-01-01; MU reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-17
- Next expected earnings: 2027-03-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2027-01-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-18
- Revenue (latest available single quarter): 8,440,000,000.00 USD; period 2018-06-01/2018-08-30; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 47,211,000,000.00 USD; period 2026-09-04/2026-12-03; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/723125/000072312526000044/mu-20261203.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMikAFBVV95cUxPR1A2LTRvUmFBdDhuam9TbGdJZGx4QTFyWDc0ZVFYSWpKSm45bTR3U3Z1amRkWjN5Q1lnbG95U24ybEhHbXlNYnFscVltblp2MllJcjJSSXdSMzF4ZnFhTDQwV01IXzdya296LVZ1RnMwSWY1aThVTzgxdllEQ2gyOUZTdS16M09rMFJfM09yVFM?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE1ndXRSamdEd2NCbzc1NlNWdHQzNEl3MlBaaUhIeGowR3Q0R0NqM3BtY3FYMGZRSFpLaXcwQ3dHa1lGSTMyMENPUkY1OVo0aFVqbVNJMnRhTV9KdkYyX2NVbjdUSDh4Y0d5ZlU5ZjBoRjNhQVQwNDYwck5RLTZobEE?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNWjh5UmVMcDdBaS1kNjBSWWRndWNNakh2cEZ6TEotSkJxNGtYMG8yU0RiOUZaVmNTbnpiSUctZjJOUFFCTTR1OHg0SnhXX2NRN1BGQ3ZMdldQdmpIRnZYOUlmS1NwQjdBT2YzWXdrVjIyNkZJY054TVpCQWxaVXJEbVh6MW45STJEY25TZUEzVk01ZnVmNDExbFlQQzVZRkp6QjM2N1hSdzJmTkc3V1FGWWtGX0F3QkoxLXc?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQMUZIQXZ3b1Z0UERKZkt5UmtwMFFrZWVyR2c4bndaV2dGVU80NmVhYXh2U3pROE4yRkRHLTRYTVd3d01UVEpSUGQxVlJQMWdjM0E3aDlKdTJUNmVnLU5TbEx3bGJxUTI2TTkwczNEVk13aTJTRHk3WEZkQTJvZkF2LUIzY3h2MmZsaDg5QzlzZlhRTjFuczU2UGw2NA?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxOdHFpS25UeGhJblNHeEZKcTU5ajdHTi1lTGNCZjlzaTlhR1oxcklDX2pHLThYZVNtekNHZGJ2N0pXVmlvTEd5U00tQWhGM0puQ3dfSGFyV0F6ZENtWE1zd2ZOVU9vRXU0cHlMR3VEcVRSOFFnM19NS1FWdHcwa0g1TGtvM3FCUzdyUGt5dU04RGxVV3pqN3pVbE5COWswaTUyRUE?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPaUJiZTJHMnVpRWJUNEFQVjFneDdrd0NvWG1zcXd1UTRfd3EwZ3Nkck5WMkh1M2ZhV25ZTW92dm01dEd0WTdyUjViei1ESy1ScWtxT2daRG9vMkgyUE5EY1dqRFBqdVJxV182S3VCaG5zTnhRdTNRLTdoeWZQT09xNFVsdzRBdE44d1BYQTY3Mk1Pa3JQcVE5SlBPVFdfdjl4MEE0SXhuaUxVNGI5MURXV2RGSQ?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNem9fbnZxcTNDV00wWGJUMS0zVFlPbF9SYXkzQVhxMHV0SFJyNjBPTmdodlI0Y0pXenlkVHY5VUJrRFA4UTJVeDJDSEIxaHB3SEZlclRrVHRHQmpGZ1doX0pOYXBJNjBhYnhCRDRrNDdtZmkzQWVfT2NKWWpMWHFXa3BGOHhTY19YOWFTQjBMdmpHREQxV3pIUkdSWE9UNF9EUVNmMHdLeVNicnBHMFlwdWE0TjF1c19u?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPeFY1cktac3ZsWVlSVUpEUDM1YkhZYjZnN0VkZ3FCbDZ6WnFvR19uTnAtRm9TdjN6NVdpbTduNF9EREljUjhvVTN2NU1IME81dGpmMEFfUUhhRzBGZjBjY21FOVlmcUZqTHNNTENRZmx3WS16VmxZcElJTU9ubFl3dFNWQjF4eFROenUyUDBGX3pReGZ5MnZB?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxONWVZUHJxRjh0OXdMZW5PeGE3czR4bGNfSzVqd2tBMHBVbFZXUG9RSHdiSzljOHB5QktBUlpQbDVteFl2RkZvMkVoaHBDQUE1b0h2X29iVlpObEdZcTVMVFQtQ3RCNUdvZ3d2a2ZLbmwyclVDTDltN2loLUJGV0RjcUhDR3J2ejRKZGI4WmRnQV91N2JRdGVNbjRkZ3VQYkRPTlE?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOOWYyM09icUh2X3BkX1RhNzVUUFMtaklJMGItcFlKbUd4Z3JBN2lLZ19EREk5Skh6NXhhM0VsYzc2WnFxOVJES2VNbV82ajBkdmdHME1KNy1kWG9IUzJhaGtnMGh0S2RNNkNqOTVFemFValhNRlJpbUNqX0VjQUV5NHpSRUViU2hOSFlMSUpCRzY0dWljYTdudmUySm15bFdMOHpJ?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNSXRpZjdfQzh0dEpOdE1fejRvaDJUa1hVNll6UDRHSHlJS3ZDWXRtakYtQkVxM21fSzljT0JaN25zNkg4NjJDY2NRVmJZLUdaSEhoSkk3cDJvR1kyS1JGM0pTYnNfcGQyRnQ2WENxMTM2Q2RfamxqTlQyakJHdm5mMWtXRng1UTJWUXZsbW42TGRTaDRX?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxOcVNlZUZMbl90bjVlM2pPUEIzWThVcWlVTUdUOHlReDdhdW1wWHVId0hyS3ozVkNTUkR4dVhTRmJJcTlJQmFFbnZzaFJ4QnlhdVFGelBtQ2dxWmJfcVRLR1hqaVhfVjhvUHFWVjFvS1pTN09MTGZCUnZoa0V1MGRfXzFYMWdnQWZlRkcxc3hIRDZDdGpNWGFrcGYtQjR2SWtNcnpILTNVSjAwWmdVcmc3R1g0aWdYdWxGUl8zeUhLY2pjMHU2?oc=5
- https://news.google.com/rss/articles/CBMi8gFBVV95cUxOVmVPdTgxSE5SOS1rRFFzWklGdnhTb3I3eUZwdjJpN0lMWEFQRHU2MFJ3SkhDakJPRm0ySHpndV9wdWxfeXlVVjFLXzJVSnMwTjlrRjBxaFFfVUJfZnBNa1dWeHFUb2Vkd3BNNHNxQ1lrczkzRmpjUldCa3k0bFFvM25aYWFGTnZuRDZ1Y1ZFX1A3M1VNZ3lTX01kTWV3ZlhRTG14SjNzTXNRbEotWFVEYmk2Tmc5S1BjSkROZlota3QtNmlvZnNhSkxibE1zNHkzenpJZFNKUmRyYmFJcUxZYUhHaEQ1NmRtTWY4bUw3ZGZ0dw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQMW9WcWtIMUFKeklhX2xUUXdobGlJbWg2Sl9oTUpDTFJwdEpLelZBT1Z0SlhwSEgxVnBxVlc3cEYxb3QzbUdmZktZdWRNcGNUbk9lblFkcHBVQTNCSFVzdGpkckxxcFZwZGhnUFl5NVgxN1ZGcGh4RjNick1NVVVtcVNrX3lxWEVoTE9MaWh5eDBoalhCOVdmMVNB?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxNbXdmMi1zQzhnZGswbWw3QmdScWdfSm9jbWE0R0RPV0paOVUtNXJCTmhYYmY2TFZCcGY3Wk1KZEV0OEo2SHdsbGF6VVM5YmdTNGJSUWVmTkRmUE53NldVcTJsTEw4X2FXUEU3dldDekZodHV1R1JFdEwyVTdqdjI4ZU1ZSVlwU1ZzYkFlSi16YWhRZTd1R0FFRW5rR2d6T3BqVnEwdURYWWtuLUVROHZmVUpMWlJzX0FkUDM5T25qa3pXX0Y4MnVWQ1RBTGQtZ1pmb2pfRVF3Q191YXM4RTJEYi1DeVY1NzZJQjQw?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxQa0lLRFF6V2s4cU1sdkd0VHBkcEN4TFV1YU1jUDVBcXdqZGYtZDVoWTJwZUdKRGp0aDdsOXoyQWtXMWJOYXdnNHlsbXBMcEpCMnJqSm15QTg3akh1WXZYNmNjYmpHeFpVSDFIQk16N2c3T19nZFU0Yjdwb1RpT1FBbGh6Yk9MUHhFdTVNMTJGNHVZeXFPRzhCWFFJcjdDN0V3ODJzd3Vncnc2RzNseFJWc3RncE94dw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQREhiM2NOU2xPbGhXNmxlLVMtaVJPNFNVUmFjYTF4dHdUQlpZbEJrT2NKY2JRcHBJZmV3NnVSbTloYUlnSl9OLWotMkpDSjIycVVlTXVlSER3akVkOG1fdnVPM2s3R0w2S0ZXUkFlUGNDdkxvNUYzWk1xU24xZS1HOGZmVG43cXVMODhFRXJIMEhSSU5DY2c?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
