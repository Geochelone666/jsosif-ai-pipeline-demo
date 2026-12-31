# DIS Intelligence Report

- ticker: **DIS**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/DIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/DIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:04:01.149122+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 0, 'ai': 21, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/DIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **6**; {'directional_claim_without_event_type': 4, 'short_term_price_move_in_structural_risks': 2}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 13 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 26.09%; oldest publication 2026-12-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 134.8600 |
| Return 1D (%) | -0.4723 |
| Return 1W (%) | -0.0593 |
| Return 1M (%) | 5.6907 |
| Return YTD (%) | 20.3736 |
| Return 1Y (%) | 19.3040 |
| Annualized volatility (%) | 26.6397 |
| Beta vs SPY | 0.4967 |
| Max drawdown (%) | -20.2451 |
| Sharpe (rf=0) | 0.7979 |
| Downside deviation (rf=0, %) | 17.6302 |
| Sortino (rf=0) | 1.2057 |
| Historical VaR 95% (1D, %) | 2.3418 |
| Historical ES 95% (1D, %) | 3.3566 |
| Correlation vs SPY | 0.2961 |
| Tracking error vs SPY (%) | 26.6710 |
| P/E (trailing) | 23.95 |
| P/B | 2.10 |
| EV/EBITDA | 12.35 |
| Revenue growth (%) | 15.50 |
| Forward P/E (estimate) | 15.68 |
| Gross margin (%) | 38.02 |
| Operating margin (%) | 16.57 |
| Return on equity (%) | 9.13 |
| Free cash flow yield (%) | 3.23 |
| MA50 | 122.5634 |
| Close vs MA50 (%) | 10.0329 |
| MA200 | 106.4388 |
| Close vs MA200 (%) | 26.7020 |
| RSI (14, Wilder) | 66.7359 |
| MACD (12,26) | 3.4827 |
| MACD signal (9) | 3.4590 |
| MACD histogram | 0.0237 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'DIS': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 134.8600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.4723 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.0593 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.6907 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 20.3736 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 19.3040 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.6397 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.6302 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2057 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.3418 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3566 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2961 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.6710 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4967 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.2451 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7979 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.6846 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 38.0230 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.5650 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.1270 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.2349 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.9538 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 66.7359 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0237 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 10.0329 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 26.7020 -> Clearly above the moving-average trend level.

## TAILWINDS

### Disney Stock Signal Could Mean More Gains in 2027
- Summary: Analysts project potential long‑term upside for Disney stock.
- Date: 2026-12-28 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxNNjBjbnRKNndJeXpDVDY5eHNPTXZuVjBwZmVrUXhwZER0QmJDUWdTY1pJQWc5X2paZlhnR1ZrUmJ1YXJGWHVrOGJvTTR0S2Z6NkxTQWlQWFJFWmhXWXlsT0dPdk51LTlLN1RVUUhRYXp6TWR4TzBFRllNdGdLS3hMaUFwd0RuT3JVUkxfbWpnRXR0YmN0Mkw3TnVpREg1eGpwWGZHTVdyemcwOUR6Z0VoalVB?oc=5>

### Short Sellers Haven’t Bet This Much Against Disney Stock Since 2019
- Summary: Low short interest indicates bullish investor confidence.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxNdk5mc3hFZDhTb3N2RmNHS25uQk5yZHcyWlJDNWNvT1p4UjkwUXhZRXJrS18tVUdYdHB4M3hxSlF6Q09uTzR6MVh0VEliaHdKWk1HY25CazFqY195Mi16RzdUV0hyM2Y0RVR3UTNuUjBfaFQ5QVJqdndISHRxZWxiSmpoV3ZaUENoYWh6cThJaTB0Y0JFbzhEOHFrYWN2QnNRMmpOTlFlRnRpVzZvOGp3?oc=5>

### Morgan Stanley Says Disney Is Safe From AI. Why DIS Stock Just Hit a 52-Week High.
- Summary: Morgan Stanley's AI reassurance boosts Disney stock to a 52‑week peak.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNNXlsdTlLMFBtM1R5aU1LcDlqWk83M0Y4ZUgtcVRWcGhRVVlqNEQyNk9qLVZ3cnQxemhuSUpsQ2M4aXg2RlgzYl91bEhEN2RxTjFkLWhxa1lOODdaT29wSmEzVTY4SF9rNTJub2wwRC12eUJpczc2eGhTWmhNYlNJUnJ4b3dvS3pBemxvb1VsRXVsSS1aNWxxRTgyeDcwUFJacmc3V0U5eEU0WjdvYXd0QU5QR01ybTZVbmVwbENiX0F1dw?oc=5>

### The Walt Disney Company (DIS) Is a Trending Stock: Facts to Know Before Betting on It
- Summary: Highlights key facts for investors, implying potential interest.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxQY0MyU2Q5UTVRTl9MYlFUYkctSjhhODU0NFVhTnVDSV96VFlUUDF5NDVWeFQtYldIMGdNRm5vUThrcGdXTTV4WE5WY2YxWWctSkRnWGRtWVI2cE1rVG9sRUZCbnNYY1MtLW9rU2VYWFFHUjcxcTRPbjMxSllBSVlZOTU4V3hFMGxm?oc=5>

### The Call Walt Disney (DIS) Bulls Got Right
- Summary: Positive market sentiment as analysts praise Disney's performance.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNVG5VWW9oZ3huWTNBRU8tME1IQ0swZUhjSlNseWstYk02VFJKanozNXFjWXBjcHFhc3RJRmVVYjdDT1BnTWNGSGdmS1M5dDdFUC1XZUs5RnZNaUYzWHhkNnFTSWhid0Naa3FjMzBUZEVoMFpibXN5SGlkeHdlQzBKeDg5ZHFLT2lwMmdyNUlsLXQ3NUxRS3c?oc=5>

### Needham Just Named Disney a Top Pick for 2027. Why DIS Stock Looks Set to Outperform.
- Summary: Needham rates Disney highly for 2027, suggesting strong future performance.
- Date: 2026-12-29 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPQnZPYzFRMmNOT3V2emJiSGctUTR3TlRhUmpnMjdCa1RKeHBRNnpCODV5YkhPNmJ3VlZqV244RUVfNGhLWkQ5NTN2Tk9zQW1GN1kzX3cyU3dmbnF3STRGVnhVdjJVMldBdmlJbHdCejBlcUZ3RldwM2J2empSZnhVQVJKbnNkRHVFT3RtUkRpTDdvTjNORm5WdERn?oc=5>

### My Disney Call Is In Play, But I Am Looking For Further Upside (DIS)
- Summary: Analyst sees upside potential for Disney, encouraging bullish stance.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQSlRuZExiSUtjZFBFdlQ3SzNmRVBHc2tGMGRXYzFZWjhyRERfalI5OGhwMEhzR0JxREhodUlaZ1FzYnRRRVpVeUFnS0x1NnUxcDh4UFBWOFVfYVdHZEZ5RlE3aV9mb3NUb3d1OW9mSU9TSERuYjF0bWtoOFVZb2tDSXY0NG1tbEI5WDNJQk9SeXVMUDNIQ1JZZDAxT21YLU5NNzdJYg?oc=5>

### Disney's 'Avengers' dominates Christmas weekend box office (DIS)
- Summary: Disney’s Avengers franchise leads the Christmas weekend box office, indicating strong consumer demand and potential revenue boost.
- Date: 2026-12-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNRUdiYnhOWGxTN1JSTmNHUHg1WWtuZ2NEaXBvT3JuYl9LcVhEVXloRElXYUI0V3k4cFJvbFhXdDA5NkQtZU1Xb0pzUTRMUW1QQUx1Q2EtMnF5MmFBTkc2VllIWG5vX1RKNmZpLWw5U1ZKOTlFaXNsM1MyLVBMM21wa1NOZXpqMXlXSE0tcThNdFlSNmtzc0FDdQ?oc=5>

### Disney (DIS) Stock Looks Fairly Valued As Its 56% Run Continues
- Summary: Disney stock appears fairly valued with continued 56% run.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOcGdhUUw0WklBODIwVTBBQ213ZDJtdXBwM1pMX0k3VjJwNlBnMHpqLVN1Vzl4ZVo5YjlQX2RsMTNGUFZsVmNyTVUweGprTmpQXzJrbkN5aV9ZcWxVR29YenZLRUN3ZXJ1bGxwV3NzbXVWenRqa3NRUThGOUROaW5YX3NFSlJEendSd1VzNWdfNmhMQ01ZM0R3NTVxY2x3bzZRTjlFOThubW5BUnJ0YkZEczNpOE1mQnpjYnR3OFBTcm4td9IBxwFBVV95cUxPcktuZVF6S21jSjJ4bDYxTXVXSHhCeC1XRmpsV1NNLXFpZ3p5TUFlUjBWQVBEVUdBaHh3RUkxTk1WZ2ppaDhXcXNWX3czSkdPNnFXanY0TFhzRnNjaWdHSVZBNVlWZTNTMjlBT2dCTDVoV203WmN3WEh6X2ZtYTYzM2xoOFhXUXRCeVBXMWQ5WjljUk5aMkpTZDE2RzNCdGNlcVNISXZ2dlRfMElhcktlUVBudTRBQ1FIUTE5MjE1ZWZaM1B5ek5n?oc=5>

### Walt Disney (DIS) Is Getting Fresh Attention, What Is Behind It?
- Summary: Positive market attention suggests potential upside.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNUjgxSk1JVjdLN1gzckFpNy1ydnB5UlFsTFB1M243bkFIc3JYNnBxRTJ0YXhHU3NzMm1WTFM2WXBfcjFvdkJGaDJWM0J0ZFJ4ZkxDcUdsTWFvcEU0bktrY1hpNGk0WFhUdVdTckhOQVlydFlPenNhVzA2bE9yNzNwOGRqUnFWcmNud3dERnVuTWNNdmVITWEwMXBB?oc=5>

### Can Disney's Strong Cash Flow Fuel Its Next Phase of Expansion?
- Summary: Strong cash flow could support future expansion plans.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNcklEa0lqc1hieUxfbXZNZ0hCQklXZ3NmZWMzTGdyV2JYWHdTcHRJbmhVNlhFTWt0OXdmVWp5RnVscjZsVjVoamp0bE5ZeTJ6WUVpSndpNF9mOXFsMFhrNV9STF9GSndMVUQ3RmxmdG5XQi1GMjJ5Zm82cW5SaVZPSnowd1ZQVXlmc0R0WG1rek9MR200Uno0aWd3Zm1JNEVLQWt2OWh2cEJ6MHEzVkF3bE52SHlFT3NQbVE?oc=5>

### What's Going On With Walt Disney Stock Monday?
- Summary: Daily market activity may indicate short-term volatility.
- Date: 2026-12-28 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNOXlFZGNpby1obXlwN29URmx2UmpSbWNNbm5HVU1lWlZFLWx4Y2tzTnNGN0pfbzMtcHNfZWxlb0NkVHlKN2NYcnE5dnpBODFVRTNNMzlOS3EtaDVSU1hLTWEzUFdweWp5SmlVc1d6NHRITjFQY3MyZEtoYnFOUTF3QjNzb2JFLThfS242dlFuRDhQaWVvdjJzb1M2TnN0VmZYeDVhTQ?oc=5>

### Disney Stock: Buy, Sell, or Hold in 2027?
- Summary: Analyst recommendation for long-term positioning.
- Date: 2026-12-25 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidEFVX3lxTE5VTlgzWHBjeDdPMnF6QlhFblZwUHRuV3B1M3loTUZmblBrbTJPemtfMVVkajFDcW9sVUQ3VjhKSmQ3VnZYeEl1QzVUTDZzUzM4RzY1dE1xYjNZS0dvTXk5U0xPUGpOcGtDS2RhNVB1YmVfWnB4?oc=5>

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

### What Is The Biggest Threat To DIS Stock?
- Summary: An analysis of potential risks facing Disney stock, questioning its future performance.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPNE50QUJRVFZtMmZnM2Qya2p1ZnZHUW9XbENidk4xNGtHZnFjem9KR201VUplTGdJWGRwTzBic1ZwVGFMOGJoMFBfQktXWk5JZVN0WWRuWGstMlBrMjFZeFZKRTlhVE5jQWJkSnVFVjc3MW5aajR1YUpuTkRIUG1OQjlod19CeTdzcGxtMzNlUm94SzdRbXJRLVZvenNZU0d3?oc=5>

### Disney Stock Hits Its Highest Since 2022 as 3 Firms Raise Their Targets
- Summary: Stock reached peak; analysts raised price targets.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQY0h4dmthZ0tSUk9JUDk2TGxrZzVvMWx2dlM3Y2ZaMFNRcEJJcUlKQ2M4b1lwckt4b25KWDY4b2d3elV3dWc1QjVEcmg2eGIzdWNKSzhRLTU1bXlyMEp0MFVJZ3M0aU8taVFDN2RKQkhSQk5PZ1RmR0VzRFFHQjJjVlpvMFdyclgxMW1GZUtTaXBzd2R0c09kM2k0OUw?oc=5>

### Avengers: Doomsday powers Disney to $6B 2026 box office (DIS)
- Summary: New Avengers film projected to generate $6B box office by 2026, boosting Disney’s long‑term revenue prospects.
- Date: 2026-12-28 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOV3VJQjFvYW9VZDJTOWNqMUE5My1CVVNwdUhJbXU0WnJNSF9FbFNjRkVZTFNxTExyaXNfMFJ1OHJXVF9GUVMtTUJUZFpDLTludHM0UHhPQTJDU1duellyZGUxek13V0FsMENKaWJzSzRGelMxdkxvRFNWLTZEOXFHS3FPdE5Uelh6NzRhN1R3SXo5bUQ5c1E?oc=5>

## RISKS

### The Walt Disney (DIS) Falls 0.7%, GF Value Says Overvalued
- Summary: Disney shares dropped 0.7% as analysts flagged overvaluation concerns.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQZHlzRXB3bzhIV1c5Y1RGb3VDcjMwbzRucTU2NUIxN3ptb25ibVJxd2c2UzZ3WWdiQ1B6Vl9QOHNQVkd2QmVVaHNhTi1pM09VbFNRX3lLREp6MUJkS0FTaU12Wks2STFBRUVpT0ctNzEtcXZYbXA5R2xzUHRDTlluTFVMVzJIdThuYXMtam5oaXJxeFFMRnpN?oc=5>

### The Walt Disney (DIS) Up 0.1%, GF Value Says Overvalued
- Summary: Disney shares rose 0.1% while analysts flagged overvaluation, indicating potential downside risk.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPYkpJejBLZ1pJLTVwYUtCRlhPQzRkRFdIaktYbzYwNWp0VnZGRHF3WWFfeFhEaFBnZFJsdXExM3FZWHpIVUVheGtDZFRwYkxrbUxvTnE3YkYtY1d0ckpWTmdyamYtS0g2STc5ZDYzTzVJbHRhWVpnRlpRa1EzakpHRG5KUktjekpDaWtPV1F1Y2pEc0U?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **DIS** | **23.95** | **2.10** | **12.35** | **15.50** | **230,344,884,224.00 USD** | **19.30** |
| NFLX | 18.00 | 8.73 | 16.61 | 11.80 | 255,741,984,768.00 USD | -33.59 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| PSKY | N/A | 0.93 | 7.95 | 0.90 | 10,992,190,464.00 USD | N/A |

Peers fetched as_of: 2026-12-30; DIS reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-30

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

- https://news.google.com/rss/articles/CBMisgFBVV95cUxNNjBjbnRKNndJeXpDVDY5eHNPTXZuVjBwZmVrUXhwZER0QmJDUWdTY1pJQWc5X2paZlhnR1ZrUmJ1YXJGWHVrOGJvTTR0S2Z6NkxTQWlQWFJFWmhXWXlsT0dPdk51LTlLN1RVUUhRYXp6TWR4TzBFRllNdGdLS3hMaUFwd0RuT3JVUkxfbWpnRXR0YmN0Mkw3TnVpREg1eGpwWGZHTVdyemcwOUR6Z0VoalVB?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxNdk5mc3hFZDhTb3N2RmNHS25uQk5yZHcyWlJDNWNvT1p4UjkwUXhZRXJrS18tVUdYdHB4M3hxSlF6Q09uTzR6MVh0VEliaHdKWk1HY25CazFqY195Mi16RzdUV0hyM2Y0RVR3UTNuUjBfaFQ5QVJqdndISHRxZWxiSmpoV3ZaUENoYWh6cThJaTB0Y0JFbzhEOHFrYWN2QnNRMmpOTlFlRnRpVzZvOGp3?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNNXlsdTlLMFBtM1R5aU1LcDlqWk83M0Y4ZUgtcVRWcGhRVVlqNEQyNk9qLVZ3cnQxemhuSUpsQ2M4aXg2RlgzYl91bEhEN2RxTjFkLWhxa1lOODdaT29wSmEzVTY4SF9rNTJub2wwRC12eUJpczc2eGhTWmhNYlNJUnJ4b3dvS3pBemxvb1VsRXVsSS1aNWxxRTgyeDcwUFJacmc3V0U5eEU0WjdvYXd0QU5QR01ybTZVbmVwbENiX0F1dw?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxQY0MyU2Q5UTVRTl9MYlFUYkctSjhhODU0NFVhTnVDSV96VFlUUDF5NDVWeFQtYldIMGdNRm5vUThrcGdXTTV4WE5WY2YxWWctSkRnWGRtWVI2cE1rVG9sRUZCbnNYY1MtLW9rU2VYWFFHUjcxcTRPbjMxSllBSVlZOTU4V3hFMGxm?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNVG5VWW9oZ3huWTNBRU8tME1IQ0swZUhjSlNseWstYk02VFJKanozNXFjWXBjcHFhc3RJRmVVYjdDT1BnTWNGSGdmS1M5dDdFUC1XZUs5RnZNaUYzWHhkNnFTSWhid0Naa3FjMzBUZEVoMFpibXN5SGlkeHdlQzBKeDg5ZHFLT2lwMmdyNUlsLXQ3NUxRS3c?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPQnZPYzFRMmNOT3V2emJiSGctUTR3TlRhUmpnMjdCa1RKeHBRNnpCODV5YkhPNmJ3VlZqV244RUVfNGhLWkQ5NTN2Tk9zQW1GN1kzX3cyU3dmbnF3STRGVnhVdjJVMldBdmlJbHdCejBlcUZ3RldwM2J2empSZnhVQVJKbnNkRHVFT3RtUkRpTDdvTjNORm5WdERn?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQSlRuZExiSUtjZFBFdlQ3SzNmRVBHc2tGMGRXYzFZWjhyRERfalI5OGhwMEhzR0JxREhodUlaZ1FzYnRRRVpVeUFnS0x1NnUxcDh4UFBWOFVfYVdHZEZ5RlE3aV9mb3NUb3d1OW9mSU9TSERuYjF0bWtoOFVZb2tDSXY0NG1tbEI5WDNJQk9SeXVMUDNIQ1JZZDAxT21YLU5NNzdJYg?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNRUdiYnhOWGxTN1JSTmNHUHg1WWtuZ2NEaXBvT3JuYl9LcVhEVXloRElXYUI0V3k4cFJvbFhXdDA5NkQtZU1Xb0pzUTRMUW1QQUx1Q2EtMnF5MmFBTkc2VllIWG5vX1RKNmZpLWw5U1ZKOTlFaXNsM1MyLVBMM21wa1NOZXpqMXlXSE0tcThNdFlSNmtzc0FDdQ?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOcGdhUUw0WklBODIwVTBBQ213ZDJtdXBwM1pMX0k3VjJwNlBnMHpqLVN1Vzl4ZVo5YjlQX2RsMTNGUFZsVmNyTVUweGprTmpQXzJrbkN5aV9ZcWxVR29YenZLRUN3ZXJ1bGxwV3NzbXVWenRqa3NRUThGOUROaW5YX3NFSlJEendSd1VzNWdfNmhMQ01ZM0R3NTVxY2x3bzZRTjlFOThubW5BUnJ0YkZEczNpOE1mQnpjYnR3OFBTcm4td9IBxwFBVV95cUxPcktuZVF6S21jSjJ4bDYxTXVXSHhCeC1XRmpsV1NNLXFpZ3p5TUFlUjBWQVBEVUdBaHh3RUkxTk1WZ2ppaDhXcXNWX3czSkdPNnFXanY0TFhzRnNjaWdHSVZBNVlWZTNTMjlBT2dCTDVoV203WmN3WEh6X2ZtYTYzM2xoOFhXUXRCeVBXMWQ5WjljUk5aMkpTZDE2RzNCdGNlcVNISXZ2dlRfMElhcktlUVBudTRBQ1FIUTE5MjE1ZWZaM1B5ek5n?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNUjgxSk1JVjdLN1gzckFpNy1ydnB5UlFsTFB1M243bkFIc3JYNnBxRTJ0YXhHU3NzMm1WTFM2WXBfcjFvdkJGaDJWM0J0ZFJ4ZkxDcUdsTWFvcEU0bktrY1hpNGk0WFhUdVdTckhOQVlydFlPenNhVzA2bE9yNzNwOGRqUnFWcmNud3dERnVuTWNNdmVITWEwMXBB?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNcklEa0lqc1hieUxfbXZNZ0hCQklXZ3NmZWMzTGdyV2JYWHdTcHRJbmhVNlhFTWt0OXdmVWp5RnVscjZsVjVoamp0bE5ZeTJ6WUVpSndpNF9mOXFsMFhrNV9STF9GSndMVUQ3RmxmdG5XQi1GMjJ5Zm82cW5SaVZPSnowd1ZQVXlmc0R0WG1rek9MR200Uno0aWd3Zm1JNEVLQWt2OWh2cEJ6MHEzVkF3bE52SHlFT3NQbVE?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNOXlFZGNpby1obXlwN29URmx2UmpSbWNNbm5HVU1lWlZFLWx4Y2tzTnNGN0pfbzMtcHNfZWxlb0NkVHlKN2NYcnE5dnpBODFVRTNNMzlOS3EtaDVSU1hLTWEzUFdweWp5SmlVc1d6NHRITjFQY3MyZEtoYnFOUTF3QjNzb2JFLThfS242dlFuRDhQaWVvdjJzb1M2TnN0VmZYeDVhTQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQWmxtNGVuZ2lTMkl0N182T0NFX0ZjYmdRRzhvZk52M0dkNGRzLUUydTYzUlBXSnRkcEwtTXlsbk9kOFA4bzltRFMwS1BDQ2pvZWNubDNRRUlFQUhnSWJPdWN3Y3FRLV9IWWxIcDF1Y29rOUlKZml5U1NRRDlNVUdrN3M1SGtrMlZtTmRObTg3ZVZlWU9qVFNBUlYwS2wzNlY0Vllz?oc=5
- https://news.google.com/rss/articles/CBMidEFVX3lxTE5VTlgzWHBjeDdPMnF6QlhFblZwUHRuV3B1M3loTUZmblBrbTJPemtfMVVkajFDcW9sVUQ3VjhKSmQ3VnZYeEl1QzVUTDZzUzM4RzY1dE1xYjNZS0dvTXk5U0xPUGpOcGtDS2RhNVB1YmVfWnB4?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxOclU0YjltV2RyNmwzdzVSUi1kNktmS2hmd1VqanVXQWZidE9jcG5OZkhLYlJHWm4ycTBLbDZaSk55a1BDS1Z1aTFNWk9FcDhtT3RmQ0g0SmV0aElWV2tSN2ZkTlo1eTJQaS14SjBETTMzSndzeVMtbzEzZm44MnFFMkdqRURpb05tUDIweUxiaWE1NGhNMEVSQTZCeHN4eHpwekYtRktQcVNIR1lla2RMNFRZUHdjQkdHTWVoX3BXYWlhYjJJTnl0blBVbUpIY2dXQzFjY2hYTWc2OUE?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNckZVREZGUE9Ob3FJQ3d1U2VNamhSVEFjUGwyR3hoS09HcFNBT2N4ekd1czV5TE9FQzVuV3hoZW91QUIwenB1c2ppSU56clh6TmV3SUJUcVc2Um42RXh3RFJydVZwUG5tcGZNRHR6NUdvOFp1YnB4alBNQVZhYnFzNW1wOXJHQzFPbk5GWnBKSkF3S1VFM0pjVA?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQVU1NdlFaRGxvS1hKUUlHaW1kMC1ra2w0Uk9nU2ZpemVVNFowV3N3cXRBakw2VzA1NTQwaWlsT3NtVTg0V0NQWDhKMzFLYWg3UUd5SEJ2R2dNZ0hqZnRXUDBKV25MN1YxSHc0MUZRYkcxN0ltSk80UjgwOFFpWTc3RHF6Sk14VUY5THJWUERudjNZWUZSclJNTk5GWng?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPNE50QUJRVFZtMmZnM2Qya2p1ZnZHUW9XbENidk4xNGtHZnFjem9KR201VUplTGdJWGRwTzBic1ZwVGFMOGJoMFBfQktXWk5JZVN0WWRuWGstMlBrMjFZeFZKRTlhVE5jQWJkSnVFVjc3MW5aajR1YUpuTkRIUG1OQjlod19CeTdzcGxtMzNlUm94SzdRbXJRLVZvenNZU0d3?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQY0h4dmthZ0tSUk9JUDk2TGxrZzVvMWx2dlM3Y2ZaMFNRcEJJcUlKQ2M4b1lwckt4b25KWDY4b2d3elV3dWc1QjVEcmg2eGIzdWNKSzhRLTU1bXlyMEp0MFVJZ3M0aU8taVFDN2RKQkhSQk5PZ1RmR0VzRFFHQjJjVlpvMFdyclgxMW1GZUtTaXBzd2R0c09kM2k0OUw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOV3VJQjFvYW9VZDJTOWNqMUE5My1CVVNwdUhJbXU0WnJNSF9FbFNjRkVZTFNxTExyaXNfMFJ1OHJXVF9GUVMtTUJUZFpDLTludHM0UHhPQTJDU1duellyZGUxek13V0FsMENKaWJzSzRGelMxdkxvRFNWLTZEOXFHS3FPdE5Uelh6NzRhN1R3SXo5bUQ5c1E?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQZHlzRXB3bzhIV1c5Y1RGb3VDcjMwbzRucTU2NUIxN3ptb25ibVJxd2c2UzZ3WWdiQ1B6Vl9QOHNQVkd2QmVVaHNhTi1pM09VbFNRX3lLREp6MUJkS0FTaU12Wks2STFBRUVpT0ctNzEtcXZYbXA5R2xzUHRDTlluTFVMVzJIdThuYXMtam5oaXJxeFFMRnpN?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPYkpJejBLZ1pJLTVwYUtCRlhPQzRkRFdIaktYbzYwNWp0VnZGRHF3WWFfeFhEaFBnZFJsdXExM3FZWHpIVUVheGtDZFRwYkxrbUxvTnE3YkYtY1d0ckpWTmdyamYtS0g2STc5ZDYzTzVJbHRhWVpnRlpRa1EzakpHRG5KUktjekpDaWtPV1F1Y2pEc0U?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
