# DIS Intelligence Report

- ticker: **DIS**
- Report as_of: **2026-12-31**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/DIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/DIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-31**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-01T05:36:25.180201+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 0, 'ai': 21, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **16** exact headline/source/date matches; prior report **20261231T045607Z-fd6afa06/DIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **5**; {'directional_claim_without_event_type': 3, 'short_term_price_move_in_structural_risks': 2}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 11 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-12-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 133.1200 |
| Return 1D (%) | -1.2902 |
| Return 1W (%) | -2.3116 |
| Return 1M (%) | 4.3271 |
| Return YTD (%) | 18.8205 |
| Return 1Y (%) | 18.8205 |
| Annualized volatility (%) | 26.6576 |
| Beta vs SPY | 0.4982 |
| Max drawdown (%) | -20.2451 |
| Sharpe (rf=0) | 0.7823 |
| Downside deviation (rf=0, %) | 17.6551 |
| Sortino (rf=0) | 1.1812 |
| Historical VaR 95% (1D, %) | 2.3418 |
| Historical ES 95% (1D, %) | 3.3566 |
| Correlation vs SPY | 0.2969 |
| Tracking error vs SPY (%) | 26.6748 |
| P/E (trailing) | 23.64 |
| P/B | 2.07 |
| EV/EBITDA | 12.22 |
| Revenue growth (%) | 15.50 |
| Forward P/E (estimate) | 15.48 |
| Gross margin (%) | 38.02 |
| Operating margin (%) | 16.57 |
| Return on equity (%) | 9.13 |
| Free cash flow yield (%) | 3.28 |
| MA50 | 123.0096 |
| Close vs MA50 (%) | 8.2192 |
| MA200 | 106.6105 |
| Close vs MA200 (%) | 24.8657 |
| RSI (14, Wilder) | 60.7074 |
| MACD (12,26) | 3.2562 |
| MACD signal (9) | 3.4184 |
| MACD histogram | -0.1622 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'DIS': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 133.1200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.2902 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.3116 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 4.3271 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 18.8205 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 18.8205 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.6576 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.6551 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.1812 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.3418 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3566 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2969 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.6748 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4982 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.2451 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7823 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.4822 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 38.0230 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.5650 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.1270 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.2772 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.6448 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 60.7074 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1622 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 8.2192 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 24.8657 -> Clearly above the moving-average trend level.

## TAILWINDS

### Short Sellers Haven’t Bet This Much Against Disney Stock Since 2019
- Summary: Low short interest indicates bullish investor confidence.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxNdk5mc3hFZDhTb3N2RmNHS25uQk5yZHcyWlJDNWNvT1p4UjkwUXhZRXJrS18tVUdYdHB4M3hxSlF6Q09uTzR6MVh0VEliaHdKWk1HY25CazFqY195Mi16RzdUV0hyM2Y0RVR3UTNuUjBfaFQ5QVJqdndISHRxZWxiSmpoV3ZaUENoYWh6cThJaTB0Y0JFbzhEOHFrYWN2QnNRMmpOTlFlRnRpVzZvOGp3?oc=5>

### Morgan Stanley Says Disney Is Safe From AI. Why DIS Stock Just Hit a 52-Week High.
- Summary: Morgan Stanley's AI reassurance boosts Disney stock to a 52‑week peak.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNNXlsdTlLMFBtM1R5aU1LcDlqWk83M0Y4ZUgtcVRWcGhRVVlqNEQyNk9qLVZ3cnQxemhuSUpsQ2M4aXg2RlgzYl91bEhEN2RxTjFkLWhxa1lOODdaT29wSmEzVTY4SF9rNTJub2wwRC12eUJpczc2eGhTWmhNYlNJUnJ4b3dvS3pBemxvb1VsRXVsSS1aNWxxRTgyeDcwUFJacmc3V0U5eEU0WjdvYXd0QU5QR01ybTZVbmVwbENiX0F1dw?oc=5>

### Walt Disney (DIS) Is Getting Fresh Attention, What Is Behind It?
- Summary: Positive market attention suggests potential upside.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNUjgxSk1JVjdLN1gzckFpNy1ydnB5UlFsTFB1M243bkFIc3JYNnBxRTJ0YXhHU3NzMm1WTFM2WXBfcjFvdkJGaDJWM0J0ZFJ4ZkxDcUdsTWFvcEU0bktrY1hpNGk0WFhUdVdTckhOQVlydFlPenNhVzA2bE9yNzNwOGRqUnFWcmNud3dERnVuTWNNdmVITWEwMXBB?oc=5>

### The Walt Disney Company (DIS) Is a Trending Stock: Facts to Know Before Betting on It
- Summary: Highlights key facts for investors, implying potential interest.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxQY0MyU2Q5UTVRTl9MYlFUYkctSjhhODU0NFVhTnVDSV96VFlUUDF5NDVWeFQtYldIMGdNRm5vUThrcGdXTTV4WE5WY2YxWWctSkRnWGRtWVI2cE1rVG9sRUZCbnNYY1MtLW9rU2VYWFFHUjcxcTRPbjMxSllBSVlZOTU4V3hFMGxm?oc=5>

### Needham Just Named Disney a Top Pick for 2027. Why DIS Stock Looks Set to Outperform.
- Summary: Needham rates Disney highly for 2027, suggesting strong future performance.
- Date: 2026-12-29 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPQnZPYzFRMmNOT3V2emJiSGctUTR3TlRhUmpnMjdCa1RKeHBRNnpCODV5YkhPNmJ3VlZqV244RUVfNGhLWkQ5NTN2Tk9zQW1GN1kzX3cyU3dmbnF3STRGVnhVdjJVMldBdmlJbHdCejBlcUZ3RldwM2J2empSZnhVQVJKbnNkRHVFT3RtUkRpTDdvTjNORm5WdERn?oc=5>

### The Call Walt Disney (DIS) Bulls Got Right
- Summary: Positive market sentiment as analysts praise Disney's performance.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNVG5VWW9oZ3huWTNBRU8tME1IQ0swZUhjSlNseWstYk02VFJKanozNXFjWXBjcHFhc3RJRmVVYjdDT1BnTWNGSGdmS1M5dDdFUC1XZUs5RnZNaUYzWHhkNnFTSWhid0Naa3FjMzBUZEVoMFpibXN5SGlkeHdlQzBKeDg5ZHFLT2lwMmdyNUlsLXQ3NUxRS3c?oc=5>

### Can Disney's Strong Cash Flow Fuel Its Next Phase of Expansion?
- Summary: Strong cash flow could support future expansion plans.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNcklEa0lqc1hieUxfbXZNZ0hCQklXZ3NmZWMzTGdyV2JYWHdTcHRJbmhVNlhFTWt0OXdmVWp5RnVscjZsVjVoamp0bE5ZeTJ6WUVpSndpNF9mOXFsMFhrNV9STF9GSndMVUQ3RmxmdG5XQi1GMjJ5Zm82cW5SaVZPSnowd1ZQVXlmc0R0WG1rek9MR200Uno0aWd3Zm1JNEVLQWt2OWh2cEJ6MHEzVkF3bE52SHlFT3NQbVE?oc=5>

### My Disney Call Is In Play, But I Am Looking For Further Upside (DIS)
- Summary: Analyst sees upside potential for Disney, encouraging bullish stance.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQSlRuZExiSUtjZFBFdlQ3SzNmRVBHc2tGMGRXYzFZWjhyRERfalI5OGhwMEhzR0JxREhodUlaZ1FzYnRRRVpVeUFnS0x1NnUxcDh4UFBWOFVfYVdHZEZ5RlE3aV9mb3NUb3d1OW9mSU9TSERuYjF0bWtoOFVZb2tDSXY0NG1tbEI5WDNJQk9SeXVMUDNIQ1JZZDAxT21YLU5NNzdJYg?oc=5>

### Disney Stock: Buy, Sell, or Hold in 2027?
- Summary: Analyst recommendation for long-term positioning.
- Date: 2026-12-25 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidEFVX3lxTE5VTlgzWHBjeDdPMnF6QlhFblZwUHRuV3B1M3loTUZmblBrbTJPemtfMVVkajFDcW9sVUQ3VjhKSmQ3VnZYeEl1QzVUTDZzUzM4RzY1dE1xYjNZS0dvTXk5U0xPUGpOcGtDS2RhNVB1YmVfWnB4?oc=5>

### Walt Disney (DIS) is a Top-Ranked Growth Stock: Should You Buy?
- Summary: Analyst labels Disney as a top growth stock, suggesting potential upside.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNOEp6TGNMclM0bHZxeDdHdXcyUERSLVk2d1haU0tvNHdERGhvaGpDeXhzQ2JYc1N0dFlMcEhXMWl5V1JGWE45S3dENzlRby1tbXN4QU1JeXRxeXE0Uzh3aXdfLWtYTEZoTmtNQkhsOUNUTGxwWHJZYXhsWVo0VzV5NFZBRWk3X2NBSWhTR1RGVHBZUQ?oc=5>

### Disney Outperformed The S&P 500: Why I Am Downgrading (NYSE:DIS)
- Summary: Despite outperformance, analyst downgrades Disney, indicating mixed outlook.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQaUVRV25HYWxYblVRXzBESzEtUGplRGlGMEE2X01jLVo1TXM3U2twQ25OYlI0NUx1UEZ6d3VOb196NllQek5tRi02TWRNVF9sNkxNZFhFRkdqd2lUV0R5dGx5UEhLM0gwYWVPVnZnMjd5dGV4UUpodWE4c1pYUXBOUjRGNF9VQ3JWMmltMGxXa3JmZDBmdUY0?oc=5>

### Disney Stock Signal Could Mean More Gains in 2027
- Summary: Technical signal points to possible gains through 2027.
- Date: 2026-12-28 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxPQUNJZGQtNzMwVjBlX0FUaGVNOXFncUlXWURNUVphZ0FOMk03bDBXc0Zyd2xvVmROM0p2SjRUZDdZc25zNV9SQUhtSHBKSmFvZ2trMmh1ZUVTQUtzbVNWaUJLSTI0eVM3VGhxWGlXMHpZRWVYemJQMFNWZ2QzS1Rwb2NZTGR1cVk?oc=5>

### What's Going On With Walt Disney Stock Monday? - Walt Disney (NYSE:DIS)
- Summary: Weekly update on Disney stock activity and market sentiment.
- Date: 2026-12-28 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNOXlFZGNpby1obXlwN29URmx2UmpSbWNNbm5HVU1lWlZFLWx4Y2tzTnNGN0pfbzMtcHNfZWxlb0NkVHlKN2NYcnE5dnpBODFVRTNNMzlOS3EtaDVSU1hLTWEzUFdweWp5SmlVc1d6NHRITjFQY3MyZEtoYnFOUTF3QjNzb2JFLThfS242dlFuRDhQaWVvdjJzb1M2TnN0VmZYeDVhTQ?oc=5>

### Disney: Breakout Is Here - Successful One Disney Strategy With Overbought Risks
- Summary: Breakout signal noted, but overbought risks highlighted.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNUGl1UFlrbnNXUUZJQ1VJeGRHNEpqbUptWTQtbGw3aWEyMER0RW9kdG5pUERtUzRoWjFleUpLRkd3UTJDLWN2S3R3VzZPcjl1SGhuaFZnYmx5VzRDRXdoTVVVWWlXUFRjX1lyYzFlNFd5ekhzbFprblNUN19oWko3djZXelJKVFdwd2x2VzFQd0pSRllHd3NEclM1Y2ZaaHV1bUc4cnFicmUwbXRoMG1vZm1CTUtkVk9V?oc=5>

## HEADWINDS

### Disney: The Bull Case Is Playing Out, But The Upside Is Fading (Rating Downgrade) (DIS)
- Summary: Rating downgrade signals reduced upside potential.
- Date: 2026-12-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxOclU0YjltV2RyNmwzdzVSUi1kNktmS2hmd1VqanVXQWZidE9jcG5OZkhLYlJHWm4ycTBLbDZaSk55a1BDS1Z1aTFNWk9FcDhtT3RmQ0g0SmV0aElWV2tSN2ZkTlo1eTJQaS14SjBETTMzSndzeVMtbzEzZm44MnFFMkdqRURpb05tUDIweUxiaWE1NGhNMEVSQTZCeHN4eHpwekYtRktQcVNIR1lla2RMNFRZUHdjQkdHTWVoX3BXYWlhYjJJTnl0blBVbUpIY2dXQzFjY2hYTWc2OUE?oc=5>

## CATALYSTS

### Disney (DIS) Stock Sees Modest Fair Value Lift As Analysts Split On Earnings Path
- Summary: Analysts split on earnings path, modest fair value lift for Disney stock.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNckZVREZGUE9Ob3FJQ3d1U2VNamhSVEFjUGwyR3hoS09HcFNBT2N4ekd1czV5TE9FQzVuV3hoZW91QUIwenB1c2ppSU56clh6TmV3SUJUcVc2Um42RXh3RFJydVZwUG5tcGZNRHR6NUdvOFp1YnB4alBNQVZhYnFzNW1wOXJHQzFPbk5GWnBKSkF3S1VFM0pjVA?oc=5>

### Disney's hot streak may continue with the Super Bowl on tap (DIS)
- Summary: Disney may benefit from Super Bowl broadcast rights, boosting content appeal.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQVU1NdlFaRGxvS1hKUUlHaW1kMC1ra2w0Uk9nU2ZpemVVNFowV3N3cXRBakw2VzA1NTQwaWlsT3NtVTg0V0NQWDhKMzFLYWg3UUd5SEJ2R2dNZ0hqZnRXUDBKV25MN1YxSHc0MUZRYkcxN0ltSk80UjgwOFFpWTc3RHF6Sk14VUY5THJWUERudjNZWUZSclJNTk5GWng?oc=5>

### Avengers: Doomsday powers Disney to $6B 2026 box office (DIS)
- Summary: New Avengers film projected to generate $6B box office by 2026, boosting Disney’s long‑term revenue prospects.
- Date: 2026-12-28 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOV3VJQjFvYW9VZDJTOWNqMUE5My1CVVNwdUhJbXU0WnJNSF9FbFNjRkVZTFNxTExyaXNfMFJ1OHJXVF9GUVMtTUJUZFpDLTludHM0UHhPQTJDU1duellyZGUxek13V0FsMENKaWJzSzRGelMxdkxvRFNWLTZEOXFHS3FPdE5Uelh6NzRhN1R3SXo5bUQ5c1E?oc=5>

### Walt Disney (DIS) Could Be 4% Undervalued After Its $6b Box Office Run
- Summary: Disney may be undervalued by 4% following a $6B box office performance, suggesting potential upside for investors.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQSlBiR3RvN2hFSG1MSklTUXc1Tm9Wc04tdlVQNXB0SmFfNnhaT2k3cVYtc3JsZVlWQU1pTkE5VWNSV1ozNXJLNUZvSlhHdzFncUxiRGY1dTJqdWJ1S0NpOE1JRkFTUFFlTTdLcVhQdDZEazRVbDVjelhTVWd6SFZhclYyV2l2azkycVZYWV9wbG11MWloT2xlbzYyUlJhNHNFNTVLeE1wYmRhV1VuYmZOX01xbU93Y3VTYXhWeHNVTjRaZ9IBxwFBVV95cUxNVmpQV0NVbHRnU1ZfR2xzeUI4b1lncWpRMkRMck4za2tRTzJvNE93ZU41NGtyaHhsVHBlQ0lfOXNqSGJ3MFd4TVJnTFdZYlBwUVhXdXhHY203M0M3MUo1Y1J5Y3VJcThOVGtJOVd1aEFITFlJNUdCSWdpMGRUWTlnN2RKbmU2SUxEZnhEWUdOb0lyYVRZNTJFbkoxbDNMbWZwUGVHMFFsSkljaWtvSWd6dnctZ1cxcld5MkkweVBULWxnQXlhRHZV?oc=5>

## RISKS

### The Walt Disney (DIS) Up 0.1%, GF Value Says Overvalued
- Summary: Disney shares rose 0.1% while analysts flagged overvaluation, indicating potential downside risk.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPYkpJejBLZ1pJLTVwYUtCRlhPQzRkRFdIaktYbzYwNWp0VnZGRHF3WWFfeFhEaFBnZFJsdXExM3FZWHpIVUVheGtDZFRwYkxrbUxvTnE3YkYtY1d0ckpWTmdyamYtS0g2STc5ZDYzTzVJbHRhWVpnRlpRa1EzakpHRG5KUktjekpDaWtPV1F1Y2pEc0U?oc=5>

### The Walt Disney (DIS) Falls 0.7%, GF Value Says Overvalued
- Summary: Disney shares dropped 0.7% as analysts flagged overvaluation concerns.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQZHlzRXB3bzhIV1c5Y1RGb3VDcjMwbzRucTU2NUIxN3ptb25ibVJxd2c2UzZ3WWdiQ1B6Vl9QOHNQVkd2QmVVaHNhTi1pM09VbFNRX3lLREp6MUJkS0FTaU12Wks2STFBRUVpT0ctNzEtcXZYbXA5R2xzUHRDTlluTFVMVzJIdThuYXMtam5oaXJxeFFMRnpN?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **DIS** | **23.64** | **2.07** | **12.22** | **15.50** | **227,372,908,544.00 USD** | **18.82** |
| NFLX | 18.02 | 8.74 | 16.63 | 11.80 | 255,988,367,360.00 USD | -33.51 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| PSKY | N/A | 0.93 | 7.95 | 0.90 | 10,992,190,464.00 USD | N/A |

Peers fetched as_of: 2026-12-31; DIS reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-31

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-17
- Revenue (latest available single quarter): 25,248,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 2,638,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1744489/000174448926000066/dis-20261003.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMirwFBVV95cUxNdk5mc3hFZDhTb3N2RmNHS25uQk5yZHcyWlJDNWNvT1p4UjkwUXhZRXJrS18tVUdYdHB4M3hxSlF6Q09uTzR6MVh0VEliaHdKWk1HY25CazFqY195Mi16RzdUV0hyM2Y0RVR3UTNuUjBfaFQ5QVJqdndISHRxZWxiSmpoV3ZaUENoYWh6cThJaTB0Y0JFbzhEOHFrYWN2QnNRMmpOTlFlRnRpVzZvOGp3?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNNXlsdTlLMFBtM1R5aU1LcDlqWk83M0Y4ZUgtcVRWcGhRVVlqNEQyNk9qLVZ3cnQxemhuSUpsQ2M4aXg2RlgzYl91bEhEN2RxTjFkLWhxa1lOODdaT29wSmEzVTY4SF9rNTJub2wwRC12eUJpczc2eGhTWmhNYlNJUnJ4b3dvS3pBemxvb1VsRXVsSS1aNWxxRTgyeDcwUFJacmc3V0U5eEU0WjdvYXd0QU5QR01ybTZVbmVwbENiX0F1dw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNUjgxSk1JVjdLN1gzckFpNy1ydnB5UlFsTFB1M243bkFIc3JYNnBxRTJ0YXhHU3NzMm1WTFM2WXBfcjFvdkJGaDJWM0J0ZFJ4ZkxDcUdsTWFvcEU0bktrY1hpNGk0WFhUdVdTckhOQVlydFlPenNhVzA2bE9yNzNwOGRqUnFWcmNud3dERnVuTWNNdmVITWEwMXBB?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxQY0MyU2Q5UTVRTl9MYlFUYkctSjhhODU0NFVhTnVDSV96VFlUUDF5NDVWeFQtYldIMGdNRm5vUThrcGdXTTV4WE5WY2YxWWctSkRnWGRtWVI2cE1rVG9sRUZCbnNYY1MtLW9rU2VYWFFHUjcxcTRPbjMxSllBSVlZOTU4V3hFMGxm?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPQnZPYzFRMmNOT3V2emJiSGctUTR3TlRhUmpnMjdCa1RKeHBRNnpCODV5YkhPNmJ3VlZqV244RUVfNGhLWkQ5NTN2Tk9zQW1GN1kzX3cyU3dmbnF3STRGVnhVdjJVMldBdmlJbHdCejBlcUZ3RldwM2J2empSZnhVQVJKbnNkRHVFT3RtUkRpTDdvTjNORm5WdERn?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNVG5VWW9oZ3huWTNBRU8tME1IQ0swZUhjSlNseWstYk02VFJKanozNXFjWXBjcHFhc3RJRmVVYjdDT1BnTWNGSGdmS1M5dDdFUC1XZUs5RnZNaUYzWHhkNnFTSWhid0Naa3FjMzBUZEVoMFpibXN5SGlkeHdlQzBKeDg5ZHFLT2lwMmdyNUlsLXQ3NUxRS3c?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNcklEa0lqc1hieUxfbXZNZ0hCQklXZ3NmZWMzTGdyV2JYWHdTcHRJbmhVNlhFTWt0OXdmVWp5RnVscjZsVjVoamp0bE5ZeTJ6WUVpSndpNF9mOXFsMFhrNV9STF9GSndMVUQ3RmxmdG5XQi1GMjJ5Zm82cW5SaVZPSnowd1ZQVXlmc0R0WG1rek9MR200Uno0aWd3Zm1JNEVLQWt2OWh2cEJ6MHEzVkF3bE52SHlFT3NQbVE?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQSlRuZExiSUtjZFBFdlQ3SzNmRVBHc2tGMGRXYzFZWjhyRERfalI5OGhwMEhzR0JxREhodUlaZ1FzYnRRRVpVeUFnS0x1NnUxcDh4UFBWOFVfYVdHZEZ5RlE3aV9mb3NUb3d1OW9mSU9TSERuYjF0bWtoOFVZb2tDSXY0NG1tbEI5WDNJQk9SeXVMUDNIQ1JZZDAxT21YLU5NNzdJYg?oc=5
- https://news.google.com/rss/articles/CBMidEFVX3lxTE5VTlgzWHBjeDdPMnF6QlhFblZwUHRuV3B1M3loTUZmblBrbTJPemtfMVVkajFDcW9sVUQ3VjhKSmQ3VnZYeEl1QzVUTDZzUzM4RzY1dE1xYjNZS0dvTXk5U0xPUGpOcGtDS2RhNVB1YmVfWnB4?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNOEp6TGNMclM0bHZxeDdHdXcyUERSLVk2d1haU0tvNHdERGhvaGpDeXhzQ2JYc1N0dFlMcEhXMWl5V1JGWE45S3dENzlRby1tbXN4QU1JeXRxeXE0Uzh3aXdfLWtYTEZoTmtNQkhsOUNUTGxwWHJZYXhsWVo0VzV5NFZBRWk3X2NBSWhTR1RGVHBZUQ?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQaUVRV25HYWxYblVRXzBESzEtUGplRGlGMEE2X01jLVo1TXM3U2twQ25OYlI0NUx1UEZ6d3VOb196NllQek5tRi02TWRNVF9sNkxNZFhFRkdqd2lUV0R5dGx5UEhLM0gwYWVPVnZnMjd5dGV4UUpodWE4c1pYUXBOUjRGNF9VQ3JWMmltMGxXa3JmZDBmdUY0?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxPQUNJZGQtNzMwVjBlX0FUaGVNOXFncUlXWURNUVphZ0FOMk03bDBXc0Zyd2xvVmROM0p2SjRUZDdZc25zNV9SQUhtSHBKSmFvZ2trMmh1ZUVTQUtzbVNWaUJLSTI0eVM3VGhxWGlXMHpZRWVYemJQMFNWZ2QzS1Rwb2NZTGR1cVk?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNOXlFZGNpby1obXlwN29URmx2UmpSbWNNbm5HVU1lWlZFLWx4Y2tzTnNGN0pfbzMtcHNfZWxlb0NkVHlKN2NYcnE5dnpBODFVRTNNMzlOS3EtaDVSU1hLTWEzUFdweWp5SmlVc1d6NHRITjFQY3MyZEtoYnFOUTF3QjNzb2JFLThfS242dlFuRDhQaWVvdjJzb1M2TnN0VmZYeDVhTQ?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNUGl1UFlrbnNXUUZJQ1VJeGRHNEpqbUptWTQtbGw3aWEyMER0RW9kdG5pUERtUzRoWjFleUpLRkd3UTJDLWN2S3R3VzZPcjl1SGhuaFZnYmx5VzRDRXdoTVVVWWlXUFRjX1lyYzFlNFd5ekhzbFprblNUN19oWko3djZXelJKVFdwd2x2VzFQd0pSRllHd3NEclM1Y2ZaaHV1bUc4cnFicmUwbXRoMG1vZm1CTUtkVk9V?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxOclU0YjltV2RyNmwzdzVSUi1kNktmS2hmd1VqanVXQWZidE9jcG5OZkhLYlJHWm4ycTBLbDZaSk55a1BDS1Z1aTFNWk9FcDhtT3RmQ0g0SmV0aElWV2tSN2ZkTlo1eTJQaS14SjBETTMzSndzeVMtbzEzZm44MnFFMkdqRURpb05tUDIweUxiaWE1NGhNMEVSQTZCeHN4eHpwekYtRktQcVNIR1lla2RMNFRZUHdjQkdHTWVoX3BXYWlhYjJJTnl0blBVbUpIY2dXQzFjY2hYTWc2OUE?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNckZVREZGUE9Ob3FJQ3d1U2VNamhSVEFjUGwyR3hoS09HcFNBT2N4ekd1czV5TE9FQzVuV3hoZW91QUIwenB1c2ppSU56clh6TmV3SUJUcVc2Um42RXh3RFJydVZwUG5tcGZNRHR6NUdvOFp1YnB4alBNQVZhYnFzNW1wOXJHQzFPbk5GWnBKSkF3S1VFM0pjVA?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQVU1NdlFaRGxvS1hKUUlHaW1kMC1ra2w0Uk9nU2ZpemVVNFowV3N3cXRBakw2VzA1NTQwaWlsT3NtVTg0V0NQWDhKMzFLYWg3UUd5SEJ2R2dNZ0hqZnRXUDBKV25MN1YxSHc0MUZRYkcxN0ltSk80UjgwOFFpWTc3RHF6Sk14VUY5THJWUERudjNZWUZSclJNTk5GWng?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOV3VJQjFvYW9VZDJTOWNqMUE5My1CVVNwdUhJbXU0WnJNSF9FbFNjRkVZTFNxTExyaXNfMFJ1OHJXVF9GUVMtTUJUZFpDLTludHM0UHhPQTJDU1duellyZGUxek13V0FsMENKaWJzSzRGelMxdkxvRFNWLTZEOXFHS3FPdE5Uelh6NzRhN1R3SXo5bUQ5c1E?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQSlBiR3RvN2hFSG1MSklTUXc1Tm9Wc04tdlVQNXB0SmFfNnhaT2k3cVYtc3JsZVlWQU1pTkE5VWNSV1ozNXJLNUZvSlhHdzFncUxiRGY1dTJqdWJ1S0NpOE1JRkFTUFFlTTdLcVhQdDZEazRVbDVjelhTVWd6SFZhclYyV2l2azkycVZYWV9wbG11MWloT2xlbzYyUlJhNHNFNTVLeE1wYmRhV1VuYmZOX01xbU93Y3VTYXhWeHNVTjRaZ9IBxwFBVV95cUxNVmpQV0NVbHRnU1ZfR2xzeUI4b1lncWpRMkRMck4za2tRTzJvNE93ZU41NGtyaHhsVHBlQ0lfOXNqSGJ3MFd4TVJnTFdZYlBwUVhXdXhHY203M0M3MUo1Y1J5Y3VJcThOVGtJOVd1aEFITFlJNUdCSWdpMGRUWTlnN2RKbmU2SUxEZnhEWUdOb0lyYVRZNTJFbkoxbDNMbWZwUGVHMFFsSkljaWtvSWd6dnctZ1cxcld5MkkweVBULWxnQXlhRHZV?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPYkpJejBLZ1pJLTVwYUtCRlhPQzRkRFdIaktYbzYwNWp0VnZGRHF3WWFfeFhEaFBnZFJsdXExM3FZWHpIVUVheGtDZFRwYkxrbUxvTnE3YkYtY1d0ckpWTmdyamYtS0g2STc5ZDYzTzVJbHRhWVpnRlpRa1EzakpHRG5KUktjekpDaWtPV1F1Y2pEc0U?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQZHlzRXB3bzhIV1c5Y1RGb3VDcjMwbzRucTU2NUIxN3ptb25ibVJxd2c2UzZ3WWdiQ1B6Vl9QOHNQVkd2QmVVaHNhTi1pM09VbFNRX3lLREp6MUJkS0FTaU12Wks2STFBRUVpT0ctNzEtcXZYbXA5R2xzUHRDTlluTFVMVzJIdThuYXMtam5oaXJxeFFMRnpN?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
