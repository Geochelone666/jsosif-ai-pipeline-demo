# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-27**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-27**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-28T04:55:52.108449+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 0, 'ai': 17, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261227T041147Z-f08cca7a/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **5**; {'directional_claim_without_event_type': 3, 'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 7 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 42.86%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 587.8400 |
| Return 1D (%) | 0.4134 |
| Return 1W (%) | 3.7450 |
| Return 1M (%) | 1.8416 |
| Return YTD (%) | 16.9482 |
| Return 1Y (%) | 17.2538 |
| Annualized volatility (%) | 15.1468 |
| Beta vs SPY | 0.1233 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 1.1308 |
| Downside deviation (rf=0, %) | 10.1156 |
| Sortino (rf=0) | 1.6933 |
| Historical VaR 95% (1D, %) | 1.4020 |
| Historical ES 95% (1D, %) | 2.0253 |
| Correlation vs SPY | 0.1290 |
| Tracking error vs SPY (%) | 20.4644 |
| P/E (trailing) | 16.45 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 25.76 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.20 |
| MA50 | 566.5332 |
| Close vs MA50 (%) | 3.7609 |
| MA200 | 511.3983 |
| Close vs MA200 (%) | 14.9476 |
| RSI (14, Wilder) | 64.1801 |
| MACD (12,26) | 3.8469 |
| MACD signal (9) | 2.3355 |
| MACD histogram | 1.5114 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 587.8400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.4134 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.7450 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.8416 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 16.9482 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 17.2538 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1468 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.1156 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6933 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4020 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0253 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1290 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.4644 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1233 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1308 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.7637 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2017 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.4523 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 64.1801 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.5114 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.7609 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 14.9476 -> Clearly above the moving-average trend level.

## TAILWINDS

### Berkshire Hathaway Owns 35 Stocks. Only 1 Is a Big Bet on Artificial Intelligence (AI)
- Summary: Berkshire’s portfolio includes 35 stocks, with a single significant AI investment.
- Date: 2026-12-26 | Impact: low | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOVXpZZEZDNlA0ZDJnMF9neFU5c1FZOVJOMWhyZ3lvUUUwWU5VaHJRWHNKOTFlejBKVm91MW1nSXkyMVoyVkRkanNWLUZQSnJpNzVxLUl0NTlGZ1ZZRkFQb3kyRnBwZ0dxMDlIMjM5LVBoQjBKTHhwWU8zcnRpVWVzUExYejNfdmxfbUU2Ni02RFNtWFMxQ3ViTW1QU0o3VmdQNURSTW9TYVhfX0ZETkRtYzRaS2pZWnZvQVpuQVd0U1VNRVVJ?oc=5>

### Forget Alphabet: Berkshire Hathaway's Biggest AI Opportunity Might Be Hiding in Plain Sight
- Summary: Potential AI opportunity for Berkshire may be hidden.
- Date: 2026-12-25 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPeU12RVZiS1cwTXhRWXlkdndlLXNlSkVxUUt5VkROUEpaNXJtcHFSRmFqZl9FT2JoZkJoZ1dYSENGLXlVTlN4U0g5NUIwNmVKanhuMVMzZzB4VElQQmFVTGtQLUloZ1hHU2pGTWEydkxrVU80UWNJU1VSZ2VWV0tZZ0hpQkxBV2xoTldBUXJGZ1dqeXUzeEd4V2tXUE1zeERCOS1mSXd0WHpxQjg?oc=5>

### Berkshire Hathaway (BRK.B) Stock Still Looks Undervalued Following Its 96% Run
- Summary: Berkshire Hathaway remains undervalued after a 96% price increase, suggesting potential upside.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNZ3VwMnhxT2dBeFlXdjk0aTE0RXZ0UTF4dTVaSTM3dVcyUTNMNUkwUjRveXQ2c0ZLR2JCcUhmY3BNcmxQUEJSQl9uUlh4aWM5RjgtZjkxaWdXcm1rQjUzUjF4WWc3bTlHb3V6LTNYNUdYcjc2ZVRyZmctd2U1ZkROM0MtZ2JiRGlvM0ZjN0ZaNVlpSE9wRTNEd3djOA?oc=5>

### Berkshire Hathaway Inc. (BRK.B) is Attracting Investor Attention: Here is What You Should Know
- Summary: Berkshire Hathaway is drawing investor interest due to its strong fundamentals and Buffett’s reputation.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQZmhXb3RmT0tuRHRvUXhSTks4QW1kNkhZRW01amVRZ0Z2WGtieVI2WXA3elNaWWtpN25PNG9EcHlXbTNqV1BnRUpGTHMzbk5OQkl0Y2RuNHoxa3psRElfaFhSUHNtc3pXVXpMcC1oOXRpLXgzdTl6OWZrUlBtWE1nVUpVdzVBS1dFYXQyU1JPWkNQU3FqVGtIZw?oc=5>

### Greg Abel’s First Year Running Berkshire Hathaway Has Turned $1,000 Into More Than $1,100, Well Ahead of the S&P 500
- Summary: Abel’s first year outperformed the S&P 500, boosting Berkshire’s value.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOSTVoM0tscVhnMGZKMTc0cVFHajhWbU15Um9UN1gyLVlvT1BsRm01V093WGhXYjgwNmtYNFpIU0c3RlU5NzhfeFhTU2N2VUFnUUZhVFBPTEM2anMtcFlDNWQtZkVNRVNEdlNYcmNXYzE2VDZEazhfSk9IMTBraTgxcGNmYm1SaElsRWc3dlI4aWpiS0ZUOUZnRENrZDRpM1k?oc=5>

### Greg Abel Bought About $14 Billion of Berkshire Near $500 a Share. Under $500 Is “a Completely Different Conversation”
- Summary: Abel’s large purchase signals confidence in Berkshire’s valuation.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPby1tR0FmNkZXWFNZWEdFR1hmVjduV1ZTTVlYdVBETU9HcWZKbGh0dmtLYUdtcmc2blpDVFpjaE5pSGFyUVY1QjZRT0JaQko3aEgtenprREFVcXVMUFZMWGlrVWRLYkIyRGU4bXowb2g2OTUtR1IwY0M4NlQ2d2E0Qlo4alE5VVJGTGZ3N1RPaG9YMWR5VHBv?oc=5>

## HEADWINDS

### Berkshire Hathaway (BRK.B) Is in Safe Hands After Buffett, but I’d Wait for a Better Price
- Summary: Cautious stance to wait for a lower price before buying.
- Date: 2026-12-27 | Impact: low | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOYW9Kb2pZSlRPRDhUNjd5U0g0WTZHNG9BUG5hUU9Wak15T3NDSGdvYVFnd2tEWHUyNlRJeXY1S3djUkxWM1FPWk52WWJGWlY4Q21OSl93Z0VMVTJMV3RxdVFKVUktTE9ueVZUck5WbUN5WXBmRm1JelRCWkE2b1Qzbndpa1JUZXNCd2t1TmRXYlFHTjdfQXh3N2xCd2FiQ21YQXF6bENjVUdjTVhnNGZkQ3pMdVRNbjdickN0VVl0U3p5QQ?oc=5>

### Is Berkshire Hathaway Stock a Buy Heading Into 2027?
- Summary: Uncertain outlook for Berkshire’s future performance.
- Date: 2026-12-25 | Impact: medium | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQemxoelJfNU0tVk1wVTVqcTdfQXREMDVhbzB1SWJCYnRJLW40SU04TFF6amc4QlFZRWE0NnFRM1phLXJDQ2NhUFctUlBfcERsTlp1ZmFYOFA2cDEwTkNtaUFfbVJ1cDZsckJfdDhoTWRlODBUVzFtREFndVdmSXk0eVlQV1RzdzZ2Z2lqblBTMUhadG1YLTF3ejNmbzNhM0tfeTVr?oc=5>

## CATALYSTS

### Warren Buffett’s successor sends a $357 billion signal
- Summary: Signal indicates significant capital deployment by Berkshire’s leadership.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPU0dVbVl3d0ZyaktBUm8zLTRhakVFWmpXZmxtd3o1V2ZwdFlOSXhFak9nN2ozTHBpUUN3WDgxRlJha3VHdC1nSkJ2U0dPcW41ZUZRSE9RZWNrS2xJRDRUdGFfV0wySnhZX08tZE4yakVHcDFBb3ZZa1VwemZHUllmM0ZEOUJobGJtU2ZOVUxJN2FJQQ?oc=5>

### Moving $200 Billion From T-Bills Could Mean “an Extra $16 Billion” for Berkshire. Greg Abel Needs the Deals
- Summary: Shifting $200B from T-Bills could boost Berkshire’s returns.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNcmRKYmo3OGlIZGUzVm5tckQ2cUlfUlpQTXJjZXo3WGk2NkloV1RPWTJBblhXZTY1QlV4QVZXYTJJUlpicEtaTWZtbUtuZl9KMXNrTzJlV3duYVZzRnRtamdCWnFKZEFXdDNWelhwN0ZfR01CTUl6QUF6NEd4YXp5TU45SGRKYjJ6S0VHMGxaNWZCVEVIZ1NHdWh6c2FmVDhuY0p6azV6X2VZaHNzR01JWGxzb2w4bENCS3VmZ01iak0tWUFiZERJ?oc=5>

### Does Greg Abel Know Something Wall Street Doesn’t? Berkshire Hathaway’s Buying a Stock Just 13% of Analysts Rate a Buy.
- Summary: Berkshire is acquiring a new stock, a potential strategic investment.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQb2tsWU9nLVJXMVA3RFFaelRWZV9ZT285MHgtTUFiR0labWpoSllFd2p2UHNwZmg2TnI1OEplWWZVZXdSX0s2clBSRE80ald3V2F1UGhFZmd2dXU2b1g2WnVBekRkSnFDNmlKd0pDYnI3alhtQ3RpWW5KME5WSjh2S05QRXlDQl9yR1VrSE5wX2I2ODZLR0ZyMnJR?oc=5>

### 3 Stocks I'd Be Comfortable Holding Forever, Starting With Berkshire Hathaway
- Summary: Positive recommendation to hold Berkshire long-term.
- Date: 2026-12-27 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPbVBFa3hNbVlJZTlzUUdmbG00dE5yQmQ0dnp3T05wd2ZHMFRIRERVVXFVOUFGWVZQbzlSZjBWQmJKR2hmV3lqbkw1NHZHLW1jR2dFdU1UQmtNQlVTMGF1dTU3ZWo5TGlNeGxsTkp1aTRQVHpTRkRzb25oS0JnVlNPMTlrUVd4QW5hb0RrWkZJV1FqRkFhRm1KZXVkS3FlOU9iRkVMSC1aYjhmQ0pJS1BFYThrXzlEMVFRaDg0?oc=5>

### Billionaire Warren Buffett’s Berkshire Sold 4 Million Shares of One Retail Giant While Buying More of Another
- Summary: Berkshire sold 4M shares of a retail giant and increased holdings in another company, signaling strategic portfolio adjustments.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOVHlCTVlKUGtUSk9ZQnRaLVI0NjhQNTJoWmp2SVBweVUwSEFjVTJhdEV5VmhNWm04T2l0U2ZYNWt0UnpkbVJ3V0t6Z3QxcEJUMGpCNzhFaXRiTGstXzJObmVwRkxEVzRTSHNrOEd6X3ZPVHB4SFpfQS1ydHRzTnhfYi1mMnIzWEtqR1lqaFh5LXFSdW9HWmRRQ2ZxdDNCNDJ1VS04VDl5cHpWZw?oc=5>

### Greg Abel's First Year Running Berkshire Hathaway Has Turned $1,000 Into More Than $1,100, Well Ahead of the S&P 500
- Summary: Abel's first year yielded a 10% return, outperforming the S&P 500, indicating strong management performance.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi6AFBVV95cUxQc2NpRVlmY2xuNDZaNWJiY3VraGdJek16T2Z1Vm9jUGFsN0sxMW5yZ2xBUV9SZVF2MUE1Vi1OdzhKYnV6WU4wcGFEZTd5eWpWRTdwLVVsQ0pmMXN6UllyVmo2MTFxTUV6cEhybFktYUtGSkowdktmZGhzNm1TdUlxa3BQR3NXQ2VqMEdfNHZaUVM2SWVSZzZLMmlSSHRLZ19KdGtwQjZaTDRXR1dsemY1NXRNLU1ZMmF0bEhrcFZvdUVMWmVpT3JEd3BkZGVqeWdNby1nYnFNUi02b25rcXh3LWkweXpuQjFJ?oc=5>

### Should You Invest $3,000 in the Company Warren Buffett Left Behind -- Berkshire Hathaway (BRKB) Stock -- Right Now?
- Summary: Questioning the attractiveness of investing $3,000 in Berkshire Hathaway stock post-Buffett era.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQdGZyV0JUb25XQkZRNEVZU0NVb0xyZ1FMMFk5RnBYcmpFejloZ25TMFczX2dpbmUyWVNNaWFBLWQ3V3cyakRWQmdPTXhkMXdxZ1FBZFFCQjF0ZW5jaUE0YTcyanJGUzJMc2h4cHFsT00tNXpGSEk5NDFQZk5Rck55TUhENlFPek4zQlhONzV0c0lJRnNvLTZzZ21MV0tPT2FObFVydU1ybXg5SkFzZU9mV3dHUVkzMzNCVEZr?oc=5>

### Billionaire Warren Buffett's Berkshire Sold 4 Million Shares of One Retail Giant While Buying More of Another
- Summary: Same as first: Berkshire sold 4M shares of a retail giant and increased holdings in another company.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi5wFBVV95cUxOd3pSZ1U4VWg1anhNdVBPWm5sMTRHMnRFNkJlMmNZNjdjNHkzTUdSWlN1TVpIT056RmtGVDhhZ00xNFpzelkyNTNvNWZrTUY3V2dwcGMybk4xTm9SVFNrZzBrSW80anJ6UElUNzZQc2t2bEZlSHMxOHJ6c0EwQ2ROMzJjbVhONUZhNlNBZ0NOUTJlQ1B0eGdiY0lOQllMNlJoMk44Ymh2dzN4ejE1VzdCMENYeTl6MDFXZDhuWEF0ZVdUWDAwZmhNbFdIUDRFa1NKN09IZEVzT2ZpY0VEMHdCMlVZcHl2VWc?oc=5>

### Warren Buffett Sold Airline Stocks in 2020. Berkshire Now Owns More Than 10% of One of Them, and It Could Keep Buying in 2027.
- Summary: Berkshire sold airline stocks in 2020, now holds >10% of a remaining airline, with potential future purchases in 2027.
- Date: 2026-12-27 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi-AFBVV95cUxPREQtRHc5aElGWG9zRWNlYXczT24zS3YxdnNUM3luME0wTzY5Z19GTUU3R0wyOGhiNXlkNjVxMlF4b3JYM1Z4YlpQOGotR0ptaVZGT3FsYm5TdVVFTlotclc1ZVh1SU5uX3BCV1hCcWU3WEhrckc0SG1ETmd2M1pDS3VUdHljZmw4Sl84OFcxcmV3R2R0YXNLc0lqSTJIblpiTmxXYlBhaUpudUxMR2dqU1h4eDdSV2d4Uk92MmNhRGpka3l0aTItSUdFYTEtVmR2cHQ4Ymx0a0F1dmFQdUdmMm9ZRms4NlNSOWI0VWU5Z0Zpb1ZHdW5uLQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.45** | **0.00** | **-2.04** | **11.20** | **1,248,877,477,888.00 USD** | **17.25** |
| MKL | 13.42 | 1.25 | 7.70 | -11.20 | 23,063,236,608.00 USD | -13.61 |
| FFH.TO | 11.34 | 1.57 | 9.47 | 1.90 | 61,760,151,552.00 CAD | 16.13 |
| L | 14.71 | 1.18 | 8.38 | 1.90 | 21,508,675,584.00 USD | -0.68 |

Peers fetched as_of: 2026-12-27; BRK-B reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-27

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMixAFBVV95cUxOVXpZZEZDNlA0ZDJnMF9neFU5c1FZOVJOMWhyZ3lvUUUwWU5VaHJRWHNKOTFlejBKVm91MW1nSXkyMVoyVkRkanNWLUZQSnJpNzVxLUl0NTlGZ1ZZRkFQb3kyRnBwZ0dxMDlIMjM5LVBoQjBKTHhwWU8zcnRpVWVzUExYejNfdmxfbUU2Ni02RFNtWFMxQ3ViTW1QU0o3VmdQNURSTW9TYVhfX0ZETkRtYzRaS2pZWnZvQVpuQVd0U1VNRVVJ?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPeU12RVZiS1cwTXhRWXlkdndlLXNlSkVxUUt5VkROUEpaNXJtcHFSRmFqZl9FT2JoZkJoZ1dYSENGLXlVTlN4U0g5NUIwNmVKanhuMVMzZzB4VElQQmFVTGtQLUloZ1hHU2pGTWEydkxrVU80UWNJU1VSZ2VWV0tZZ0hpQkxBV2xoTldBUXJGZ1dqeXUzeEd4V2tXUE1zeERCOS1mSXd0WHpxQjg?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNZ3VwMnhxT2dBeFlXdjk0aTE0RXZ0UTF4dTVaSTM3dVcyUTNMNUkwUjRveXQ2c0ZLR2JCcUhmY3BNcmxQUEJSQl9uUlh4aWM5RjgtZjkxaWdXcm1rQjUzUjF4WWc3bTlHb3V6LTNYNUdYcjc2ZVRyZmctd2U1ZkROM0MtZ2JiRGlvM0ZjN0ZaNVlpSE9wRTNEd3djOA?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQZmhXb3RmT0tuRHRvUXhSTks4QW1kNkhZRW01amVRZ0Z2WGtieVI2WXA3elNaWWtpN25PNG9EcHlXbTNqV1BnRUpGTHMzbk5OQkl0Y2RuNHoxa3psRElfaFhSUHNtc3pXVXpMcC1oOXRpLXgzdTl6OWZrUlBtWE1nVUpVdzVBS1dFYXQyU1JPWkNQU3FqVGtIZw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOSTVoM0tscVhnMGZKMTc0cVFHajhWbU15Um9UN1gyLVlvT1BsRm01V093WGhXYjgwNmtYNFpIU0c3RlU5NzhfeFhTU2N2VUFnUUZhVFBPTEM2anMtcFlDNWQtZkVNRVNEdlNYcmNXYzE2VDZEazhfSk9IMTBraTgxcGNmYm1SaElsRWc3dlI4aWpiS0ZUOUZnRENrZDRpM1k?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPby1tR0FmNkZXWFNZWEdFR1hmVjduV1ZTTVlYdVBETU9HcWZKbGh0dmtLYUdtcmc2blpDVFpjaE5pSGFyUVY1QjZRT0JaQko3aEgtenprREFVcXVMUFZMWGlrVWRLYkIyRGU4bXowb2g2OTUtR1IwY0M4NlQ2d2E0Qlo4alE5VVJGTGZ3N1RPaG9YMWR5VHBv?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOYW9Kb2pZSlRPRDhUNjd5U0g0WTZHNG9BUG5hUU9Wak15T3NDSGdvYVFnd2tEWHUyNlRJeXY1S3djUkxWM1FPWk52WWJGWlY4Q21OSl93Z0VMVTJMV3RxdVFKVUktTE9ueVZUck5WbUN5WXBmRm1JelRCWkE2b1Qzbndpa1JUZXNCd2t1TmRXYlFHTjdfQXh3N2xCd2FiQ21YQXF6bENjVUdjTVhnNGZkQ3pMdVRNbjdickN0VVl0U3p5QQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQemxoelJfNU0tVk1wVTVqcTdfQXREMDVhbzB1SWJCYnRJLW40SU04TFF6amc4QlFZRWE0NnFRM1phLXJDQ2NhUFctUlBfcERsTlp1ZmFYOFA2cDEwTkNtaUFfbVJ1cDZsckJfdDhoTWRlODBUVzFtREFndVdmSXk0eVlQV1RzdzZ2Z2lqblBTMUhadG1YLTF3ejNmbzNhM0tfeTVr?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPTjdxcGFtME5RWmVXLURIUzJFbVlqME11dWZOMHFoczl6ZDZZcW9WdWlpYU53T3A3eUNEbElMVGFEMWtnR21wVlFjNDBZMFYtQVZfTE5xLWkycGpORldGLWNsNTB3cXFzVVIzdTBaSG5pcFJmWHE3U01JVFBsRzJDeEtHalBXcTI3SHZWZmduTTVRdmo5WDIxc0FR?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPU0dVbVl3d0ZyaktBUm8zLTRhakVFWmpXZmxtd3o1V2ZwdFlOSXhFak9nN2ozTHBpUUN3WDgxRlJha3VHdC1nSkJ2U0dPcW41ZUZRSE9RZWNrS2xJRDRUdGFfV0wySnhZX08tZE4yakVHcDFBb3ZZa1VwemZHUllmM0ZEOUJobGJtU2ZOVUxJN2FJQQ?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNcmRKYmo3OGlIZGUzVm5tckQ2cUlfUlpQTXJjZXo3WGk2NkloV1RPWTJBblhXZTY1QlV4QVZXYTJJUlpicEtaTWZtbUtuZl9KMXNrTzJlV3duYVZzRnRtamdCWnFKZEFXdDNWelhwN0ZfR01CTUl6QUF6NEd4YXp5TU45SGRKYjJ6S0VHMGxaNWZCVEVIZ1NHdWh6c2FmVDhuY0p6azV6X2VZaHNzR01JWGxzb2w4bENCS3VmZ01iak0tWUFiZERJ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQb2tsWU9nLVJXMVA3RFFaelRWZV9ZT285MHgtTUFiR0labWpoSllFd2p2UHNwZmg2TnI1OEplWWZVZXdSX0s2clBSRE80ald3V2F1UGhFZmd2dXU2b1g2WnVBekRkSnFDNmlKd0pDYnI3alhtQ3RpWW5KME5WSjh2S05QRXlDQl9yR1VrSE5wX2I2ODZLR0ZyMnJR?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPbVBFa3hNbVlJZTlzUUdmbG00dE5yQmQ0dnp3T05wd2ZHMFRIRERVVXFVOUFGWVZQbzlSZjBWQmJKR2hmV3lqbkw1NHZHLW1jR2dFdU1UQmtNQlVTMGF1dTU3ZWo5TGlNeGxsTkp1aTRQVHpTRkRzb25oS0JnVlNPMTlrUVd4QW5hb0RrWkZJV1FqRkFhRm1KZXVkS3FlOU9iRkVMSC1aYjhmQ0pJS1BFYThrXzlEMVFRaDg0?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQMWVLVnZ4THNGS3h1TG9Ya0JtVVFzSXhlWTJ2ZGRQR1lZSEZWb1hKb2xkVWNVZl9nWks3QlpzeWVNX1Znc05zYmtYRmVSN0NWaDR2TXVDZG9BTW45bVY2ZTBPWlB3d0IzcWRDM1JNQXdfcjBCVEZfU0JEY0drUHg5LUZvRVVtRVJfUU10T3ZIVnd0X0c3NjVuaktTRjU?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOVHlCTVlKUGtUSk9ZQnRaLVI0NjhQNTJoWmp2SVBweVUwSEFjVTJhdEV5VmhNWm04T2l0U2ZYNWt0UnpkbVJ3V0t6Z3QxcEJUMGpCNzhFaXRiTGstXzJObmVwRkxEVzRTSHNrOEd6X3ZPVHB4SFpfQS1ydHRzTnhfYi1mMnIzWEtqR1lqaFh5LXFSdW9HWmRRQ2ZxdDNCNDJ1VS04VDl5cHpWZw?oc=5
- https://news.google.com/rss/articles/CBMi6AFBVV95cUxQc2NpRVlmY2xuNDZaNWJiY3VraGdJek16T2Z1Vm9jUGFsN0sxMW5yZ2xBUV9SZVF2MUE1Vi1OdzhKYnV6WU4wcGFEZTd5eWpWRTdwLVVsQ0pmMXN6UllyVmo2MTFxTUV6cEhybFktYUtGSkowdktmZGhzNm1TdUlxa3BQR3NXQ2VqMEdfNHZaUVM2SWVSZzZLMmlSSHRLZ19KdGtwQjZaTDRXR1dsemY1NXRNLU1ZMmF0bEhrcFZvdUVMWmVpT3JEd3BkZGVqeWdNby1nYnFNUi02b25rcXh3LWkweXpuQjFJ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQdGZyV0JUb25XQkZRNEVZU0NVb0xyZ1FMMFk5RnBYcmpFejloZ25TMFczX2dpbmUyWVNNaWFBLWQ3V3cyakRWQmdPTXhkMXdxZ1FBZFFCQjF0ZW5jaUE0YTcyanJGUzJMc2h4cHFsT00tNXpGSEk5NDFQZk5Rck55TUhENlFPek4zQlhONzV0c0lJRnNvLTZzZ21MV0tPT2FObFVydU1ybXg5SkFzZU9mV3dHUVkzMzNCVEZr?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxPZlNoNXJXcGdsdXU0cm9Ob3hSdnB0SXFaVnVQVTBpVGJhSjBENlBEOEZucGVnQWFiZjVPVlBpeDdUM09QYTE0RUFqbHFqeHZEenY4VXJZMGxmZFJsWTlFazFXUVNWTTM5X2FYNmdINlIwb09oclF1a3RqSVFuZWpSUVJ0eUpOOHdHM1VrRlZ3U0YxNXg5WVc1QUR5ZVNMQ3k5M3Nva1FScjJYZnNQLXpCT1dMVjJVb3pOQ1pPamx0aC1WajMzRHAxMEQxNzNFdW5YaHUyUkppZF9qQQ?oc=5
- https://news.google.com/rss/articles/CBMi5wFBVV95cUxOd3pSZ1U4VWg1anhNdVBPWm5sMTRHMnRFNkJlMmNZNjdjNHkzTUdSWlN1TVpIT056RmtGVDhhZ00xNFpzelkyNTNvNWZrTUY3V2dwcGMybk4xTm9SVFNrZzBrSW80anJ6UElUNzZQc2t2bEZlSHMxOHJ6c0EwQ2ROMzJjbVhONUZhNlNBZ0NOUTJlQ1B0eGdiY0lOQllMNlJoMk44Ymh2dzN4ejE1VzdCMENYeTl6MDFXZDhuWEF0ZVdUWDAwZmhNbFdIUDRFa1NKN09IZEVzT2ZpY0VEMHdCMlVZcHl2VWc?oc=5
- https://news.google.com/rss/articles/CBMi-AFBVV95cUxPREQtRHc5aElGWG9zRWNlYXczT24zS3YxdnNUM3luME0wTzY5Z19GTUU3R0wyOGhiNXlkNjVxMlF4b3JYM1Z4YlpQOGotR0ptaVZGT3FsYm5TdVVFTlotclc1ZVh1SU5uX3BCV1hCcWU3WEhrckc0SG1ETmd2M1pDS3VUdHljZmw4Sl84OFcxcmV3R2R0YXNLc0lqSTJIblpiTmxXYlBhaUpudUxMR2dqU1h4eDdSV2d4Uk92MmNhRGpka3l0aTItSUdFYTEtVmR2cHQ4Ymx0a0F1dmFQdUdmMm9ZRms4NlNSOWI0VWU5Z0Zpb1ZHdW5uLQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPSzVrMjZFZE9GZHJ5TEJqVi1yRVZmcXg3NF9FTzNIRFRfOW5RRGtFVjNIY251MWtUVFBqM3hWSVZSSGVLRnphT1BNUm5qZDZObi1hNlZYdktiTEplTGNqQmtZWERUbGFCWkRPaFpVSkxNOFNsOU9wc0RzaDhKSkNDNHl0MWR5eGN5SDRTWEl1bXp2MTRzUTBBMzMtYnhma0hu?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
