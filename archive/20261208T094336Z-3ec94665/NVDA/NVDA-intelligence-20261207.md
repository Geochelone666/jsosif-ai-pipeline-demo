# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:50:07.449464+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 6, 'ai': 13, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 10 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 54.17%; oldest publication 2026-12-04

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 130.8700 |
| Return 1D (%) | -5.7201 |
| Return 1W (%) | -14.0746 |
| Return 1M (%) | -29.7690 |
| Return YTD (%) | -29.5518 |
| Return 1Y (%) | -27.9722 |
| Annualized volatility (%) | 53.2905 |
| Beta vs SPY | 2.4704 |
| Max drawdown (%) | -47.5297 |
| Sharpe (rf=0) | -0.4004 |
| Downside deviation (rf=0, %) | 33.5764 |
| Sortino (rf=0) | -0.6355 |
| Historical VaR 95% (1D, %) | 4.3901 |
| Historical ES 95% (1D, %) | 6.3693 |
| Correlation vs SPY | 0.7023 |
| Tracking error vs SPY (%) | 43.9923 |
| P/E (trailing) | 14.06 |
| P/B | 11.83 |
| EV/EBITDA | 12.72 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 7.88 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 3.14 |
| MA50 | 192.5382 |
| Close vs MA50 (%) | -32.0291 |
| MA200 | 200.9254 |
| Close vs MA200 (%) | -34.8664 |
| RSI (14, Wilder) | 31.8649 |
| MACD (12,26) | -14.2249 |
| MACD signal (9) | -14.5525 |
| MACD histogram | 0.3276 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 130.8700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -5.7201 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -14.0746 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -29.7690 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -29.5518 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -27.9722 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 53.2905 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.5764 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.6355 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.3901 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3693 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7023 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 43.9923 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4704 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.5297 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.4004 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 7.8812 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.1404 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 14.0569 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 31.8649 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3276 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -32.0291 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -34.8664 -> Clearly below the moving-average trend level.

## TAILWINDS

### Nvidia stock erases most of Jensen Huang return gains as Polymarket exit odds hit 40%
- Summary: Nvidia stock erases most of Jensen Huang return gains as Polymarket exit odds hit 40%
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxNRkFvTC1QZjlBQWtucnJGbVR5T1VWdDVUdnB5OHpFMlFmUWVKT1R5b2x3cHA5WVV6Uk9PbVZwUHVyajBBYzUySUdsUjZBWk5XcVdMRUxvZnF0LUl6ZGxGZFlFLWQ2Q3M5ZEJlMHdCV0wzRXF2YV9HYmRsNWhLT2VqTzBhQVVVUGJCS3JQNzRTdTNpcGN3TXBSOEJsWFVNSDkxY2lFRnVjMjdHYklVOVhEdkRCRVNzUENHdTM2VjZvN1hmM0ZFQWpmcmFUNUZuS3dPMnFxeFJ0b1U?oc=5>

## HEADWINDS

### Nvidia shares fall amid delayed SEC filing (NVDA:NASDAQ)
- Summary: Nvidia shares fall amid delayed SEC filing (NVDA:NASDAQ)
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxNSm9UOEg0TmMxbEtVbUJxS0FDdjdJTFpZNERsTU9yZU1VcUN4NExCX21OWjRvQlhqTnpqOXhVMlUxTllWLWJqVVVjZXN1Vkw0UW5kTDh0N0RlaEdRdEVLNUE4Q3NKcHU0MUhKRkRIMlFZdVRGbGpjbEh0NU9zMURJN013dlp6OTg?oc=5>

### Nvidia stock leads chip sector lower as Micron gets a downgrade
- Summary: Nvidia stock leads chip sector lower as Micron gets a downgrade
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxNcEdETFVqbnRSOG1HV3VoejA5TjZFMkFucm5qejNhb1FQdWZINFBUUm1EUFVIWGZFX1pQV3o5elg0OE1ReGtXVlFNWjQ0RDAtSGpLNU5Za2ZOblEzM1F2UjZkLWk3SE1Ea3FoYlg1VnRWeTlMdzl4VFE1OEgwMmM4cUYzOTNka0Y5Y0ZqUlhjbmtNaFcyUlk0cjN4QmdDWG4tQXZVUmNRYUZuOFBlVldpSQ?oc=5>

### NVDA Stock Alert: How to Play NVDA as U.S. Authorities Subpoena Nvidia
- Summary: U.S. authorities subpoena Nvidia, signaling legal scrutiny that could negatively affect investor sentiment.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPWXRqd3ZaYzcxM1NjV28ySk4xNndzSFRyX0dnellOT2JRbkxWOERYWDB5Q3RLR3AwblI5dTJCN2RnTWRDekFhYWtvbm5xYzNxcVVfenZsOERLQ2E3OGI4SDA1Vm9JRk5rdVhnZ0dqdC1PWUx5U01NMTBTR20ycVd5bjc1NlVmdzJkeUZsZ2NldlAya0F6Nnc?oc=5>

## CATALYSTS

### Nvidia stock warning: Citi cuts price target 20% on governance worries and AI chip curbs
- Summary: Nvidia stock warning: Citi cuts price target 20% on governance worries and AI chip curbs
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxNWE93X2lYeFhOVWdKWnFuRzJLOG9nUUVqLUU4TUhQUWoxNnJXOFNKdDlHZmZzMERtaTNocjBuclZISElJaTVWREZMZ2VxM3BfcnFmT2FHbjNCTk93Q3IwZWx5NWZyQ3l0TjhQSmwwN0NMa25tR3luck4zZm9sOHh2T0Qxa1UyNmUySUdDcEVVQS1zV3hBc0ktSGVQSkVJSm43MkxzMHd2RVhnaHc5LWUzTm0yYmtNNWhGN1d1Y2RlYWlaNjJhTE9mdXJIc3A3U1lDSlpCRWNpWFYtNlpPTzFhRXVNTm0?oc=5>

### Nvidia Shares Plunge as Secret China Deal Surfaces, Board Sued Over Jensen Huang’s Return
- Summary: Nvidia Shares Plunge as Secret China Deal Surfaces, Board Sued Over Jensen Huang’s Return
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQSEZER0xUVEViRG1sZFZqZ015NU81RkdBWTV1LXRnRTNpOURRRnRTTHY1QnVoVXBWN24tQzBTSWdRQVJjR0RjR2hLYnN6cjBLendaNnhENkpwMTdmeExOd050TFl1LU5INHAzYnpTc0tYVDhXS1habGlNQll4VnRmQjJZSF9rN0tSNFV3eUh5YWk5dXhwVVNYRmh3bnAxLTg?oc=5>

### Goldman Sachs Nvidia stock rating: NVDA Buy despite regulatory risks
- Summary: Analyst upgrade signals confidence in growth prospects.
- Date: 2026-12-06 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPNkpZVDN1eTgzMVlRejBfSEJtay1KODYwN2tKd3ZqU1pKemVtM01FR2NIS2ZyRjFtT29jRjNQYlM2ZHZRY0lld1Q1Q1U1Q2c2c0JNMFd2dm9EU1FxbXpjV0g4Y1RhVWJaeEc0NjNNSVFmVzFsQ3ZGMWZHQ3BuYmtWRDdhai1ZY2NhVWpmbXA5LVFyRHc?oc=5>

### Nvidia Stock (NVDA) Dives over 7% Despite Praise from Goldman Sachs
- Summary: Shares fell 7% after Goldman Sachs praise, indicating market volatility.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNRkZRV2FucjBQRFc0RUpCbVRoOVFKaUltMF9RUGNEc0NtSk9ucERmQzNSLTVDYWItaGo1QWxfOFJlVnJ4R3NCXzkzVThDd0dWdi1kaWlvdkVaNmVnMmVjXzd6YTV5SVVER3k4YmpRNmpEQi1uSnEtS19Fdnh6YzI1bGJ2cThEZGY2bjlnWDhXNkRqbjhVTXY0eQ?oc=5>

### Nvidia’s Stock Is Under the Microscope. Here’s a Close Look at What Its Moves Mean to Your Money
- Summary: Analytical piece on NVDA stock movements and investor implications.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxPTnlPRkRETGdRWG5Dc2ZwMzFkTDJQUE82U0JjZFROejM4RXlOSmlCbUxTSEx4NThWMnVwQWlMVUJhQnRBdjFzeGZnZWd1cFU4VXZ4bWUtUXRYWlhhNkFNTnJYN1BMLW1SbFhnb2VLbkp4M2IxQ2RSTnpWMndyS1RQSDRfSWhiZVlScjBOWmk5cHZFZ28wRzlYdnpJTnB0eU9IZU5uY19lVFJRLWlJZTFLajFFTkhtNV8tSWtxRTBNaHd4enVWYTVWRjVPMC1wTDJ1SGhacQ?oc=5>

### Nvidia Shares Extend Losses as Accounts, Huang Future in Focus
- Summary: Shares continued to decline amid concerns over accounts and leadership future.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNTDZwcUtoZUJzWWkwcE41c1dFUDhmVVpvdklKenNfWjdGRnJ4LXJvOUYxeG5ITnZVTTJ3UklUUXRBY1FjZUY4cEgzNUFlbWlzZnV4ci1HQmt0c1RlNWxFb0NvR3FRQzdFS1E5bWRXVWZLWnJzcmVNcHNZdUR6VlZvekpvME1SMjltM01kOG11ZkZsWFh0M2thM3hrWC1KN0p1UzVIcG90clQ?oc=5>

### Prediction: This Is How Nvidia Stock Will Do in 2027
- Summary: Forecasts Nvidia’s stock trajectory through 2027, highlighting potential gains and risks.
- Date: 2026-12-07 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifEFVX3lxTE5FUnJUUFhmSUpPbEtZR3NNd3ViN2k3clpHWE1id2FHbGNKNmV6ZE1JM3lnaUpSWExRb1pTV1draFVlSHJueGo2NUNtRU9ZTmpyNm51d2F4R0tnM05hSFozNHNuaGNXZDd2SGdwWDMxbkdDcl9aU1NJRTU2MzY?oc=5>

### A 65-Year-Old Who Bought 1,000 NVIDIA Shares at $47 Just Watched It Sink 8% in What Dan Ives Calls a ‘Category Five Storm.’ Here’s What’s Left of His $92,000 Gain
- Summary: Shares fell 8%, reducing a $92,000 gain for a 65‑year‑old investor.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxQX2g2b2ZUaWM4SVpKaHhPOVVoSXZZQlRNNWtoN3RHWWJ4R1BLdjZ3c0lRZmZVVzlsekFRSm4wdWh3WTNCSWhYaHhTQi1Bc2RQejNRRHFJdzJWZ3Ffc1hUQURkOW5NYkwyTmo1Z09GdnZMTFJfVEdTTUM3Y09WeFhfY2hsdEZSWkhDUC1IcQ?oc=5>

### Not Nvidia. Not Broadcom. This Is the Artificial Intelligence (AI) Chip Stock Wall Street Is Underestimating for 2027.
- Summary: Highlights an AI chip stock other than Nvidia, implying Nvidia may be undervalued.
- Date: 2026-12-07 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOc3hYbzl2NTFJRENPSlNVM3g4WDgxTEpxbXVZVjc3NHBLcDkwUWZRbENkcExtRk9sVzFIeWJqTGFyMEtkS1NRZjhCaTlYaVZWZzRUYXh0blYyS25nLXV4WW9KcWx3QWxyeVctaGtkWXZGMC1fbW51RU9maFhndVFDVGJBLXpyemtaS191Rnp1X25QdTRiTDFtX1hHVWp3YW8?oc=5>

### Should investors expect Nvidia stock to suffer further?
- Summary: Questions potential future decline in Nvidia’s stock price.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNWElkV3d6S0RVRm1PMDZYRmRzUEs3RE5BMkhzcnBINl9kTEFHb09hdE1JcEQ3V3VYOFYyTXNfd2xQSzI0MXZJM3JTeFcweHFyU0VFRVB6U2RCNTB0dmdGUmhWckdNdkpQUG1jbFRNMkxQRUliUUd0RThqNjZQVjJQZXhqRU1CT3Mtc1d4eWNnSHNtU2lwOFFMVXRWUXZCV3BSRGZR?oc=5>

### Why Nvidia Stock Dropped on Monday
- Summary: Explains the factors behind Nvidia’s recent stock price decline.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOQVpJSldqLWtmeEVJaUxYbnRhalZrZTJ2d054Ul9CYWo2bHNHVnItOWVJaEptVkNhRGYwR2V3eWxMU2Y4Y0IxM0N3czc2RXBsdE9CWWVqOFpwY085Y0Fralo2UkwxV3BqYUNXRGExRzRzamlaOVFKMG1TYTY3Y2RjdGNqSHhKbkRvNzZ1UXVpZm1aYy1OYUt4QXpRaHQ?oc=5>

### ‘It’s Probably Not Too Late’: Trump Eyes a Stake in Nvidia as Polymarket Puts the Odds at 50%. What It Means for NVDA Stock.
- Summary: Trump may acquire a stake in NVIDIA, potentially influencing company control and stock dynamics.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi8wFBVV95cUxPbld3dkN0cVVDb0J0MnlGemxiMHM2MWhaSWo2Smx4Z1pBaEJQNmlrWXQyNjNaYjFDU19BbDZZNndGZi12d3owYlRSaWZUQ01EOTNuR0JoaVg3bG9feXJZd1VoQVMyLTk3UWVIdjhjWmZQSm11Y0N5OGc4eXI3ZFBBTkU0Z3JTN1B3MmQ2S1A2OG5mT09URDF4OEpXZ3hGOTZoUTNRd1lEQTI1Nk9XMFNTU1dQX1lSS2JLdDBxRHNXeEFJR3JkajRDWWYzRWlPd3JZazJzNzlwb2F1TEhSQS0xWTdQZ1hXWFEtX0VUYU9ucDRTaFE?oc=5>

## RISKS

### Nvidia's 'secret agreement,' shareholder lawsuit send stock lower
- Summary: Nvidia's 'secret agreement,' shareholder lawsuit send stock lower
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPVDd4SnJ0aTNMam5NVzlWMGlBM19vZFV5Ql80TnBnLUV6QW1vMUw5VkpzLUZxUnRuUUtFTnExNVVPTnpYbFVIUF9hTmlUeFlBRTg0ZDc1OEFPRGdlVXBUM2xGUERFLURWSkpFb1o3ZW5YNV8wSlVOUUZnaGthaXZIUHg0M1dkMHlIX1p1UzZDanE4WUtHRkxQa0g4WDlXRWtXT1pNcnhNNnZ5UGxmM1puT0xhTHM2OFZfR2dwbm1R?oc=5>

### Nvidia Just Missed Its 10-Q Deadline. Here's What I'm Doing With the Stock
- Summary: NVDA failed to file its 10‑Q on time, potentially delaying earnings disclosure and affecting investor confidence.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxOS09wa2c3Qkp4eFFpREFNV3ZWX2tvMXQ4aXdnMjVVZDc4Y01VWXRkUXVxVW5IT3g2RlFBcS1XQ2tLZmZodVV1d2pOTmpUVHZ4cUQ3TUZaQlFkaXpFNzd5NU9MSU1EeWlDSVpNTkhPdUJlNElvUzV0R1FYMlF5bVl2UWE3bEM0cmdQSWRrZDNVTnV0bFJoMFZWVEpWalEyTFZsa0FMdVBxanpqbE12eF96bTYzbzFXdGM?oc=5>

### A Delayed 10-Q Filing Is Pushing NVDA Stock to a Death Cross on the Chart. How to Play Nvidia Here
- Summary: The 10‑Q delay pushes NVDA into a death cross, signaling possible downside pressure.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxPVkJTdzFzWnFhSTdzRHZLOTlrN1ZqM25OZGJPem9BeFdMeG9jbmdPUlNwb2l0dklSQ1F3RFVmTFVCSUJlQ3c2MXRkN3doOEItdGZURHBQS1RteWZXdXp6NG1uQ2lIcVNLTTdjMklTd3F1dFo1RzBkRllQZ1BsR2xOSHAzYnc1S3F5OU52TzctcUZyUzJPdDFyS2swU0RRd21GanBWeVdRV0d4VUR1TUlGRThTYWhtZ2RoYzZxM0UyOFFiSWZqcDZQMzkyZ2duM0JfaGV6a0hRNFo?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **14.06** | **11.83** | **12.72** | **103.20** | **3,160,117,608,448.00 USD** | **-27.97** |
| AMD | 91.60 | 10.28 | 62.51 | 44.70 | 709,510,103,040.00 USD | 96.67 |
| AVGO | 37.60 | 14.86 | 29.02 | 85.50 | 1,480,875,442,176.00 USD | -19.91 |
| INTC | N/A | 2.57 | 16.12 | 20.90 | 295,726,579,712.00 USD | 34.36 |

Peers fetched as_of: 2026-12-07; NVDA reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-08-26
- Revenue (latest available single quarter): 96,221,000,000.00 USD; period 2026-04-27/2026-07-26; fiscal year/reporting period 2027/Q2
- Net income (latest available single quarter): 59,688,000,000.00 USD; period 2026-04-27/2026-07-26; fiscal year/reporting period 2027/Q2
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000075/nvda-20260726.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi2AFBVV95cUxNRkFvTC1QZjlBQWtucnJGbVR5T1VWdDVUdnB5OHpFMlFmUWVKT1R5b2x3cHA5WVV6Uk9PbVZwUHVyajBBYzUySUdsUjZBWk5XcVdMRUxvZnF0LUl6ZGxGZFlFLWQ2Q3M5ZEJlMHdCV0wzRXF2YV9HYmRsNWhLT2VqTzBhQVVVUGJCS3JQNzRTdTNpcGN3TXBSOEJsWFVNSDkxY2lFRnVjMjdHYklVOVhEdkRCRVNzUENHdTM2VjZvN1hmM0ZFQWpmcmFUNUZuS3dPMnFxeFJ0b1U?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxNSm9UOEg0TmMxbEtVbUJxS0FDdjdJTFpZNERsTU9yZU1VcUN4NExCX21OWjRvQlhqTnpqOXhVMlUxTllWLWJqVVVjZXN1Vkw0UW5kTDh0N0RlaEdRdEVLNUE4Q3NKcHU0MUhKRkRIMlFZdVRGbGpjbEh0NU9zMURJN013dlp6OTg?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxNcEdETFVqbnRSOG1HV3VoejA5TjZFMkFucm5qejNhb1FQdWZINFBUUm1EUFVIWGZFX1pQV3o5elg0OE1ReGtXVlFNWjQ0RDAtSGpLNU5Za2ZOblEzM1F2UjZkLWk3SE1Ea3FoYlg1VnRWeTlMdzl4VFE1OEgwMmM4cUYzOTNka0Y5Y0ZqUlhjbmtNaFcyUlk0cjN4QmdDWG4tQXZVUmNRYUZuOFBlVldpSQ?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPWXRqd3ZaYzcxM1NjV28ySk4xNndzSFRyX0dnellOT2JRbkxWOERYWDB5Q3RLR3AwblI5dTJCN2RnTWRDekFhYWtvbm5xYzNxcVVfenZsOERLQ2E3OGI4SDA1Vm9JRk5rdVhnZ0dqdC1PWUx5U01NMTBTR20ycVd5bjc1NlVmdzJkeUZsZ2NldlAya0F6Nnc?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxNWE93X2lYeFhOVWdKWnFuRzJLOG9nUUVqLUU4TUhQUWoxNnJXOFNKdDlHZmZzMERtaTNocjBuclZISElJaTVWREZMZ2VxM3BfcnFmT2FHbjNCTk93Q3IwZWx5NWZyQ3l0TjhQSmwwN0NMa25tR3luck4zZm9sOHh2T0Qxa1UyNmUySUdDcEVVQS1zV3hBc0ktSGVQSkVJSm43MkxzMHd2RVhnaHc5LWUzTm0yYmtNNWhGN1d1Y2RlYWlaNjJhTE9mdXJIc3A3U1lDSlpCRWNpWFYtNlpPTzFhRXVNTm0?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQSEZER0xUVEViRG1sZFZqZ015NU81RkdBWTV1LXRnRTNpOURRRnRTTHY1QnVoVXBWN24tQzBTSWdRQVJjR0RjR2hLYnN6cjBLendaNnhENkpwMTdmeExOd050TFl1LU5INHAzYnpTc0tYVDhXS1habGlNQll4VnRmQjJZSF9rN0tSNFV3eUh5YWk5dXhwVVNYRmh3bnAxLTg?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPNkpZVDN1eTgzMVlRejBfSEJtay1KODYwN2tKd3ZqU1pKemVtM01FR2NIS2ZyRjFtT29jRjNQYlM2ZHZRY0lld1Q1Q1U1Q2c2c0JNMFd2dm9EU1FxbXpjV0g4Y1RhVWJaeEc0NjNNSVFmVzFsQ3ZGMWZHQ3BuYmtWRDdhai1ZY2NhVWpmbXA5LVFyRHc?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNRkZRV2FucjBQRFc0RUpCbVRoOVFKaUltMF9RUGNEc0NtSk9ucERmQzNSLTVDYWItaGo1QWxfOFJlVnJ4R3NCXzkzVThDd0dWdi1kaWlvdkVaNmVnMmVjXzd6YTV5SVVER3k4YmpRNmpEQi1uSnEtS19Fdnh6YzI1bGJ2cThEZGY2bjlnWDhXNkRqbjhVTXY0eQ?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxPTnlPRkRETGdRWG5Dc2ZwMzFkTDJQUE82U0JjZFROejM4RXlOSmlCbUxTSEx4NThWMnVwQWlMVUJhQnRBdjFzeGZnZWd1cFU4VXZ4bWUtUXRYWlhhNkFNTnJYN1BMLW1SbFhnb2VLbkp4M2IxQ2RSTnpWMndyS1RQSDRfSWhiZVlScjBOWmk5cHZFZ28wRzlYdnpJTnB0eU9IZU5uY19lVFJRLWlJZTFLajFFTkhtNV8tSWtxRTBNaHd4enVWYTVWRjVPMC1wTDJ1SGhacQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNTDZwcUtoZUJzWWkwcE41c1dFUDhmVVpvdklKenNfWjdGRnJ4LXJvOUYxeG5ITnZVTTJ3UklUUXRBY1FjZUY4cEgzNUFlbWlzZnV4ci1HQmt0c1RlNWxFb0NvR3FRQzdFS1E5bWRXVWZLWnJzcmVNcHNZdUR6VlZvekpvME1SMjltM01kOG11ZkZsWFh0M2thM3hrWC1KN0p1UzVIcG90clQ?oc=5
- https://news.google.com/rss/articles/CBMifEFVX3lxTE5FUnJUUFhmSUpPbEtZR3NNd3ViN2k3clpHWE1id2FHbGNKNmV6ZE1JM3lnaUpSWExRb1pTV1draFVlSHJueGo2NUNtRU9ZTmpyNm51d2F4R0tnM05hSFozNHNuaGNXZDd2SGdwWDMxbkdDcl9aU1NJRTU2MzY?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxONHRINldVcjRpN2pyZDZtSEkzTDgyVkdnVVRCWGRvZm1Ub0xLSm9sRE40b1N1NWRWVGNsVXZnTm9WenliLXpoQ3hnQ2prRk5oWEFzWmJzVXNvQ1hPcXVJV0VvcExVQ01rNzlXMlNUWEpjR00tbFNDQTlpajJQYTVCOWtlV2wtZ0xKQU5qT1Mwc1g1WkJscWlRZ3V3?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxQX2g2b2ZUaWM4SVpKaHhPOVVoSXZZQlRNNWtoN3RHWWJ4R1BLdjZ3c0lRZmZVVzlsekFRSm4wdWh3WTNCSWhYaHhTQi1Bc2RQejNRRHFJdzJWZ3Ffc1hUQURkOW5NYkwyTmo1Z09GdnZMTFJfVEdTTUM3Y09WeFhfY2hsdEZSWkhDUC1IcQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOc3hYbzl2NTFJRENPSlNVM3g4WDgxTEpxbXVZVjc3NHBLcDkwUWZRbENkcExtRk9sVzFIeWJqTGFyMEtkS1NRZjhCaTlYaVZWZzRUYXh0blYyS25nLXV4WW9KcWx3QWxyeVctaGtkWXZGMC1fbW51RU9maFhndVFDVGJBLXpyemtaS191Rnp1X25QdTRiTDFtX1hHVWp3YW8?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNWElkV3d6S0RVRm1PMDZYRmRzUEs3RE5BMkhzcnBINl9kTEFHb09hdE1JcEQ3V3VYOFYyTXNfd2xQSzI0MXZJM3JTeFcweHFyU0VFRVB6U2RCNTB0dmdGUmhWckdNdkpQUG1jbFRNMkxQRUliUUd0RThqNjZQVjJQZXhqRU1CT3Mtc1d4eWNnSHNtU2lwOFFMVXRWUXZCV3BSRGZR?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOQVpJSldqLWtmeEVJaUxYbnRhalZrZTJ2d054Ul9CYWo2bHNHVnItOWVJaEptVkNhRGYwR2V3eWxMU2Y4Y0IxM0N3czc2RXBsdE9CWWVqOFpwY085Y0Fralo2UkwxV3BqYUNXRGExRzRzamlaOVFKMG1TYTY3Y2RjdGNqSHhKbkRvNzZ1UXVpZm1aYy1OYUt4QXpRaHQ?oc=5
- https://news.google.com/rss/articles/CBMi8wFBVV95cUxPbld3dkN0cVVDb0J0MnlGemxiMHM2MWhaSWo2Smx4Z1pBaEJQNmlrWXQyNjNaYjFDU19BbDZZNndGZi12d3owYlRSaWZUQ01EOTNuR0JoaVg3bG9feXJZd1VoQVMyLTk3UWVIdjhjWmZQSm11Y0N5OGc4eXI3ZFBBTkU0Z3JTN1B3MmQ2S1A2OG5mT09URDF4OEpXZ3hGOTZoUTNRd1lEQTI1Nk9XMFNTU1dQX1lSS2JLdDBxRHNXeEFJR3JkajRDWWYzRWlPd3JZazJzNzlwb2F1TEhSQS0xWTdQZ1hXWFEtX0VUYU9ucDRTaFE?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPVDd4SnJ0aTNMam5NVzlWMGlBM19vZFV5Ql80TnBnLUV6QW1vMUw5VkpzLUZxUnRuUUtFTnExNVVPTnpYbFVIUF9hTmlUeFlBRTg0ZDc1OEFPRGdlVXBUM2xGUERFLURWSkpFb1o3ZW5YNV8wSlVOUUZnaGthaXZIUHg0M1dkMHlIX1p1UzZDanE4WUtHRkxQa0g4WDlXRWtXT1pNcnhNNnZ5UGxmM1puT0xhTHM2OFZfR2dwbm1R?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxOS09wa2c3Qkp4eFFpREFNV3ZWX2tvMXQ4aXdnMjVVZDc4Y01VWXRkUXVxVW5IT3g2RlFBcS1XQ2tLZmZodVV1d2pOTmpUVHZ4cUQ3TUZaQlFkaXpFNzd5NU9MSU1EeWlDSVpNTkhPdUJlNElvUzV0R1FYMlF5bVl2UWE3bEM0cmdQSWRrZDNVTnV0bFJoMFZWVEpWalEyTFZsa0FMdVBxanpqbE12eF96bTYzbzFXdGM?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxPVkJTdzFzWnFhSTdzRHZLOTlrN1ZqM25OZGJPem9BeFdMeG9jbmdPUlNwb2l0dklSQ1F3RFVmTFVCSUJlQ3c2MXRkN3doOEItdGZURHBQS1RteWZXdXp6NG1uQ2lIcVNLTTdjMklTd3F1dFo1RzBkRllQZ1BsR2xOSHAzYnc1S3F5OU52TzctcUZyUzJPdDFyS2swU0RRd21GanBWeVdRV0d4VUR1TUlGRThTYWhtZ2RoYzZxM0UyOFFiSWZqcDZQMzkyZ2duM0JfaGV6a0hRNFo?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
