# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:57:48.372871+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 9, 'ai': 10, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **1** exact headline/source/date matches; prior report **20261210T125231Z-f6e71cad/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 12 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 30.43%; oldest publication 2026-12-06

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1066.3199 |
| Return 1D (%) | -1.3808 |
| Return 1W (%) | -2.6423 |
| Return 1M (%) | 2.8266 |
| Return YTD (%) | 27.8778 |
| Return 1Y (%) | 26.1126 |
| Annualized volatility (%) | 20.2184 |
| Beta vs SPY | -0.1428 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.2533 |
| Downside deviation (rf=0, %) | 13.4080 |
| Sortino (rf=0) | 1.8899 |
| Historical VaR 95% (1D, %) | 2.0425 |
| Historical ES 95% (1D, %) | 2.6746 |
| Correlation vs SPY | -0.1088 |
| Tracking error vs SPY (%) | 26.7155 |
| P/E (trailing) | 51.36 |
| P/B | 13.20 |
| EV/EBITDA | 32.53 |
| Revenue growth (%) | 11.10 |
| Forward P/E (estimate) | 42.55 |
| Gross margin (%) | 12.77 |
| Operating margin (%) | 3.80 |
| Return on equity (%) | 28.40 |
| Free cash flow yield (%) | 1.43 |
| MA50 | 1012.4003 |
| Close vs MA50 (%) | 5.3259 |
| MA200 | 957.7113 |
| Close vs MA200 (%) | 11.3404 |
| RSI (14, Wilder) | 52.3091 |
| MACD (12,26) | 19.6581 |
| MACD signal (9) | 25.6843 |
| MACD histogram | -6.0261 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1066.3199 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.3808 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.6423 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.8266 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 27.8778 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 26.1126 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.2184 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.4080 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8899 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0425 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6746 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1088 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.7155 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1428 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2533 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 42.5548 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.7660 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.7970 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 28.4020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.4269 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 51.3642 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.3091 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -6.0261 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.3259 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 11.3404 -> Clearly above the moving-average trend level.

## TAILWINDS

### Costco Earnings Rise Above Views On Surging Sales
- Summary: Costco Earnings Rise Above Views On Surging Sales
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNRHhQRjM2OFp2NjFsbl9GdnBtOHdJWThaak5EMXRPWjZSaGYyNlptVGxBNkJTWlpkTlpBM2t0OXEzZ1RfdldacnR3WTlqeGdrdTBpVnBKV095M292ai1TdFlwZzBYSmZrc1VEdy15THRDYkY5eV8wYjRmYXBQVWV6dlNWN0NocDktLXNheG1EazBjc3oy?oc=5>

### Costco Stock (COST) Loses Oppenheimer’s Top Pick Status Ahead of Q1 Earnings — Here’s Why
- Summary: Costco Stock (COST) Loses Oppenheimer’s Top Pick Status Ahead of Q1 Earnings — Here’s Why
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPV3llM09aZ0RDMm5qTEQtVXdQYS1EbVBkcGExSzF6a2FnV21DUzBPR1hLNlBsbGlBckpLTnk5TTVreE9CUERpdlBXQWl0SUtWNE82X3BtWFNkTkVXWU9GTUx3V0w1RzZkNHZ1eWVSeFFvMF9YdDZqVEJpWHIzVEF3ekhZN1hZZTJMTmhOSjk3Vk9IVFdOTHRUd3R5d01fQ0N5Nmt1TXc4R1JSNFlyVEdtWmp0SWpLOThNRkJHMXVlNA?oc=5>

### Costco tops sales estimates amid the recent 'stocking up' trend (COST:NASDAQ)
- Summary: Costco tops sales estimates amid the recent 'stocking up' trend (COST:NASDAQ)
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQN19SWG5LT05TRzBzMGJXdFlvN0FVWk1wS0tuNl91Y0VId2ZERm8zWS0xWVVMNEprWGxmdkdJWlNUcURVa250bmFLQ3dqR0FSN2pSbkU1a2tpRTVXa1NHemhEaDhnT0RxQzc1U09IU0xIeG1talRLTW00ZXU0WnJma3ZicHhIdkxmejJHUDlfbzVEcGFfWjUyT0JLMGlzYUh4?oc=5>

### Costco earnings beat expectations, boosted by gas sales and customers stocking up on emergency provisions
- Summary: Costco earnings beat expectations, boosted by gas sales and customers stocking up on emergency provisions
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi8wFBVV95cUxOYkR5Mi1oQzdBUURLT3k3NXVfSE5TY2ljQnhSRk1LeG1DckZTdEtWY1Z4RWZ0UlZOMWZSR2prV1BhbU91ZVdvY1kxMmpXaDFyZS1hdnhDZ050QWVzUDJoNGxqMDhWTnlIQ1Mzeks5QTNJY1NRYTRvRmgzVW9sZUhCaG1PWG5hRTJrSEdzbDRGRS14b2h0T2tzeHVFOHA3bmZKZjlnQTR1VkE1YWhicjNTMXJkdWpDV0VSYU1ScUwtX3VlVEZlWHZoYmV4R1lvUjF3THNJNGJlSTNURHhCcERQbTlGVGh2M1ppQjBEOG1oWkpLQnc?oc=5>

### Here's What Key Metrics Tell Us About Costco (COST) Q1 Earnings
- Summary: Analysis of Q1 metrics indicating potential strengths.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPeGpGdFZsME9UYXJVZkhmTUNnU0FlSEFBVGlYTGJPekNCRDBVd1ZwVTRVcm94T3ZWbGhaMzc4ZjRkT2Y3eGQyUGo3ZVpVUlZLSnUyMWNYQkZ3SVRPaGZyZ2NZUXpnUWQ4T3loVkh1RjRKUVR2UlN4YWtoT2s4WUgxaWhHUkhJQ01jbHlaWFFBbXc5MEVxak00?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Costco Last-Minute Earnings Alert: Here’s What Options Traders Expect for COST Stock
- Summary: Costco Last-Minute Earnings Alert: Here’s What Options Traders Expect for COST Stock
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQSjlHWUdxZ3otRUdCaFpTVHZwQThsN0VZb19qc2E3N3dZMXA0Vk5KbTRVWG42M2JvdTNVOFdIbUJReHpZcC0wUVFXREhTS0l1T0JSNGtVbERGNjBzdlQ3X1pBNjVqWUFGTDFmSlBPN04tMkw2bVl0WUdhcVF2MWVOTVh5OTFsWHA3NTMyYjRidEdvOXZ0QW0zMnhhdkpHQjh5Sm9yR3JEZmNqUTJvcUYzdjlB?oc=5>

### Costco Just Handed Shareholders Five Years of Dividends in One $30 Check. At 52x Earnings, Even a $1,200 Bull Pulled It From Top Picks.
- Summary: Costco Just Handed Shareholders Five Years of Dividends in One $30 Check. At 52x Earnings, Even a $1,200 Bull Pulled It From Top Picks.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPc3c4M2F5d0M5azRXU3NSYWFnbkdmUk93VXVlZnFFQVhoWlVWdmYtUURvbFhiMmVEdlVLYkJ5QzdZUE5ISXhEdWtWNk1QMlJ0djJWUWY3RTJkcVEzQ3UtZGpGRFRYN0J4bDFNLWpBaWxYNjVFaGxTZ2tFQ0NSSzhJTzBOZnFQWk5xWnE5bEZHVndDb0Job1pyNTVBaDNBQ1RaeVlR?oc=5>

### Costco (COST) Q1 Earnings and Revenues Surpass Estimates
- Summary: Costco (COST) Q1 Earnings and Revenues Surpass Estimates
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNTW9BZ2VxQzRNZW5Eclg3WjhLVGNESHZJY0FVVGZGU2pZOGhxR1FyRllnS09iUm5kODRrdTlEM3JORlM1ZUFyWnhFdHUyUUtJbndLY1YzSGhuZ3JZb0N4Sm5QYzhoVlRHM0l3bG1RVjIxSUdvTEtXNlo0YzlCeno2SXQ1YVpkLXFGTklYZ0Y2MTRMVUVwWUZ5MGdDUFVTQQ?oc=5>

### Costco (COST) Stock Sees Modest Fair Value Lift After Strong Q3 Sales Update
- Summary: Costco (COST) Stock Sees Modest Fair Value Lift After Strong Q3 Sales Update
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxQNDl1SklLRTUxNUxrM0o4dUM0LVNmdUJxa2VJRmh5RkJVUHNSc3BDYVlQU19kLWhTakRzaVZHNXNLc19KbHVnZDFHbDRDbXQxY2Q2TzJaRE91SGt5bG44WW03Y0lhZ25hVENjX3hPeWo2UkFBVC1pb0hodGtTa2lzNU9BTDc?oc=5>

### Costco Stock Is Near a Record at 53 Times Earnings. Time to Take Profits Before Thursday?
- Summary: Costco Stock Is Near a Record at 53 Times Earnings. Time to Take Profits Before Thursday?
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQbmNZQ3JzVlBKbS1fWWp5RkIwZ0hHNXpHZjYwbU50Z1RDaWZIOTFkNGVIc3VBNE9qSW5QMXlWLTY4ay1JSmZBLUxkc2JYN1I1SXVDOGN2NzhTQlFIeDB5bnltcmV4ZEE1NE5vQkdQdFVmdmFkVUNGUUJOYmtpemp1ZUlsSjJ0Zm5kYjNJQWZWZm9FbDhBZUNpYm83WHZfWWhYSnU5c3RNeWJ4Wm9icTNLV2hxZDdpczNJT190V0lTS09QNEtIbUtWcjFudw?oc=5>

### Costco Wholesale Corp. Q1 2027 Earnings Call: Recap of $COST Earnings, Stock Forecast
- Summary: Recap of Q1 earnings and stock forecast for Costco.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQYS1PWWNab294Ymdhdk1RU09fWU5lREpMZDhyRGVsa21JZ3JieFA1SUhDejJOYnYxWXpEcDUwVVpINEF2RFJ1Qms2WGFxb2ZDR3VNeVNKNDRyWWl4ck9xclRxOGZyOWU1NURKaW9jRVgxT2l4T1h2bHRFNGI5X3RpcXF3VUgzTGpxeW1MZzRUZ0V1UGxyY1JjcnpTWHdxVXQ5N2c?oc=5>

### Ahead of Costco Earnings, Here’s What Barchart Options Data Says Could Come Next for COST Stock
- Summary: Options data speculation ahead of earnings.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxOQnFVc0N0bWx5R0psWUloLTEyUnJaMVVVa1lCeXB6b2NPdml1OU1jdFlEZHNnenBKTGIzcUNEcXpXMDJ2NHdlTkNjc1VyZnR3WjVmc1RSQXRMQVpwTktjcDFrMDI2QTEyRm9YTmNCUU1GS0tsVEF1aUVaeEpzcTIzSi1pZ1BLNTFQYzdsMldmNFJBX1VJc1pYTUpSSUczbGZFTTQ3THFGdzFYUUUyRnN0YkgxZTE0R1llZUFLY0hzNlJNTnhkcXVCbHd5WWVQSzRoQjZR?oc=5>

### Costco’s (COST) Financial Results Beat Wall Street’s Expectations
- Summary: Costco beat earnings expectations.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPaUhPeF95RkE0aTRDdWQ1UkZzSWFDZ3BzUDJaQ1IwZmh5VmczX0huTU9hOWRubG9QbnZ2OUtZYURFdUM3UVR6b2kteWxMYmdDdnRUcExqSmFhZXZuNnc1TTQ0RTZvc2V6bTFsckc1bW9vTGI5Nlc5Rzc3U1ZpT0xXRWFpQm11cXJ2YVhTc1hVSmprNG4tWmhn?oc=5>

### Oppenheimer Pulls Costco Stock From Its Top Picks Before Earnings
- Summary: Analyst downgrade before earnings.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQcS1qS3pNdEx1N2Q5WDRzbzJ4Qm5OR0p0OG00blBycjc5SHpVWWdCQk5ZLVloczU2bG5EeDVUMjZnRmdLY3ZEWVkyZko5QWJSSk1BZ0NSX0hMdFpOc0RJNnZZZE5xTXl4NTFBWXBvRURiV1pGVTkwX1BVaUxnYk4xSnVfemdDNHY0dmdJRENybEZYY2JrUFdTNjVlSHQtWDM0XzlDOFF1dElha3lWemc?oc=5>

### Is Costco Stock a Buy Under $1,100?
- Summary: Valuation question suggesting potential upside.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxNbm1VN0Q3NFRfSWRPalAzSkJkT2pmQktsNkJ2dVZkOTdQbEEyd25JNnprTFhrMzFDYlRkRmJFYmI5YVh0cGF2SFlzeFlOX05FMjFwckhma0h0X3h1aGM0X0lndkhZMmtud1F6bURFemo3WDB0OEZXZndZSjl3N1k3alNyZGE3UQ?oc=5>

### Costco Stock Could Reach This Price by December 2027. But That's Not the Whole Story.
- Summary: Price target with caveats for future outlook.
- Date: 2026-12-06 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQNDNuN1lCLVNGYjA2WlZCR2RUMTVfX2VsTE5xZTZBeGlRVkZFY1hQSGVYRUFHaEdQZFo3T2p4aXhQMEFjaXk5UzRvaTZxVDdtcE93U1d0WjFHbDhMeEZxRS1XMmJlb2VVYkdhVnl4QWdCWDRsRGVOQ1NXU2lHc0d2OWNrSi14X1BESWZPc2RpS1NhbjNMS0NmRllnWmtRenM?oc=5>

### Costco Wholesale Corp. Q1 2027 Earnings Call: Live Updates of $COST Earnings, Stock Forecast
- Summary: Live earnings call for Q1 2027, discussing earnings and stock outlook.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNbXRVWko5cWxrN3E0Z1dqS01LVVh6bExkYnR6blJ5T0NPM2NOZVJsMkdiaGlISG0xbGhUTUktcEJUMktRcERYcmY0MGNKVXp1aUpkS3puY0FJS3d6Um9VNVkwUXlDd1FmeE4yRXZkVUZ4T1JEOHlJNGtnbHlOWDBjWEpWdDNpOTczeTVFd1NCSmR5MkE0NEM0SG1R?oc=5>

### Costco Wholesale Corp (NASDAQ:COST) Posts In-Line Q1 as Strong Comparable Sales and Membership Growth Drive Relief Rally
- Summary: Q1 earnings in line, driven by comparable sales and membership growth.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi_gFBVV95cUxNVVJnR3BFcTR1Ym0xNmExTDAycHpwUnJFNFl6M3pEREptYVpuMlNsTko2MUE4TmtmYWZzOEp6Vi14Y3M0YnpBNFl5RzRpWERya1JIVjd1eGVTSy1DN2RhMUZ0YVRKSE1SWElnQXVoN1dCYk9DZElrMkFSUHFlbG5tTjBJSjg2QlFmSVB2bmtpcWJWT1B1TGJLejRrUklxRDlOLWVsbUw1Q2kwRFcyZUQ1aU5aMzVqeFloRWQxMkZ4V3VHNmg5dTZ6MkVZc0hHTDkwUWhpTy01RXBXandJcEVNWlAyZFRkaWhleWJURTFudlJzMlowWUJnUlJvRk9GUQ?oc=5>

## RISKS

### Costco (COST): A 92.3% Renewal Rate, but Membership Growth Is Slowing
- Summary: Membership renewal high but growth slowing, indicating potential future revenue pressure.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQQW1DVXhfR2trTUJ1Q3Q4WTR1ZGxGSFNaSUNYSVJWUllEX29VZUpkSTBBa3pqeW9jVllxYkQwN1M1U2VsNTlkbWpnOEkwMG5uVDNlYTZCYkJjeC00VjVSMWxtek04QnFmaFgwMWJILVR6VUZ1T3IyMmM3YllkME1mLTF4Q3dLSkVZdEtJU0VKVENXd1E?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **COST** | **51.36** | **13.20** | **32.53** | **11.10** | **473,245,581,312.00 USD** | **26.11** |
| WMT | 45.15 | 10.08 | 23.17 | 5.20 | 986,799,800,320.00 USD | 11.03 |
| TGT | 15.51 | 4.07 | 10.08 | 7.10 | 74,697,932,800.00 USD | 80.44 |
| BJ | 20.08 | 5.41 | 15.31 | 17.50 | 13,036,612,608.00 USD | 15.20 |

Peers fetched as_of: 2026-12-10; COST reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-10
- Next expected earnings: 2027-03-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-10

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-10-07
- Revenue (latest available single quarter): 69,597,000,000.00 USD; period 2025-11-24/2026-02-15; fiscal year/reporting period 2026/Q2
- Net income (latest available single quarter): 2,192,000,000.00 USD; period 2026-02-16/2026-05-10; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/909832/000090983226000093/cost-20260830.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilAFBVV95cUxNRHhQRjM2OFp2NjFsbl9GdnBtOHdJWThaak5EMXRPWjZSaGYyNlptVGxBNkJTWlpkTlpBM2t0OXEzZ1RfdldacnR3WTlqeGdrdTBpVnBKV095M292ai1TdFlwZzBYSmZrc1VEdy15THRDYkY5eV8wYjRmYXBQVWV6dlNWN0NocDktLXNheG1EazBjc3oy?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPV3llM09aZ0RDMm5qTEQtVXdQYS1EbVBkcGExSzF6a2FnV21DUzBPR1hLNlBsbGlBckpLTnk5TTVreE9CUERpdlBXQWl0SUtWNE82X3BtWFNkTkVXWU9GTUx3V0w1RzZkNHZ1eWVSeFFvMF9YdDZqVEJpWHIzVEF3ekhZN1hZZTJMTmhOSjk3Vk9IVFdOTHRUd3R5d01fQ0N5Nmt1TXc4R1JSNFlyVEdtWmp0SWpLOThNRkJHMXVlNA?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQN19SWG5LT05TRzBzMGJXdFlvN0FVWk1wS0tuNl91Y0VId2ZERm8zWS0xWVVMNEprWGxmdkdJWlNUcURVa250bmFLQ3dqR0FSN2pSbkU1a2tpRTVXa1NHemhEaDhnT0RxQzc1U09IU0xIeG1talRLTW00ZXU0WnJma3ZicHhIdkxmejJHUDlfbzVEcGFfWjUyT0JLMGlzYUh4?oc=5
- https://news.google.com/rss/articles/CBMi8wFBVV95cUxOYkR5Mi1oQzdBUURLT3k3NXVfSE5TY2ljQnhSRk1LeG1DckZTdEtWY1Z4RWZ0UlZOMWZSR2prV1BhbU91ZVdvY1kxMmpXaDFyZS1hdnhDZ050QWVzUDJoNGxqMDhWTnlIQ1Mzeks5QTNJY1NRYTRvRmgzVW9sZUhCaG1PWG5hRTJrSEdzbDRGRS14b2h0T2tzeHVFOHA3bmZKZjlnQTR1VkE1YWhicjNTMXJkdWpDV0VSYU1ScUwtX3VlVEZlWHZoYmV4R1lvUjF3THNJNGJlSTNURHhCcERQbTlGVGh2M1ppQjBEOG1oWkpLQnc?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPeGpGdFZsME9UYXJVZkhmTUNnU0FlSEFBVGlYTGJPekNCRDBVd1ZwVTRVcm94T3ZWbGhaMzc4ZjRkT2Y3eGQyUGo3ZVpVUlZLSnUyMWNYQkZ3SVRPaGZyZ2NZUXpnUWQ4T3loVkh1RjRKUVR2UlN4YWtoT2s4WUgxaWhHUkhJQ01jbHlaWFFBbXc5MEVxak00?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQSjlHWUdxZ3otRUdCaFpTVHZwQThsN0VZb19qc2E3N3dZMXA0Vk5KbTRVWG42M2JvdTNVOFdIbUJReHpZcC0wUVFXREhTS0l1T0JSNGtVbERGNjBzdlQ3X1pBNjVqWUFGTDFmSlBPN04tMkw2bVl0WUdhcVF2MWVOTVh5OTFsWHA3NTMyYjRidEdvOXZ0QW0zMnhhdkpHQjh5Sm9yR3JEZmNqUTJvcUYzdjlB?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPc3c4M2F5d0M5azRXU3NSYWFnbkdmUk93VXVlZnFFQVhoWlVWdmYtUURvbFhiMmVEdlVLYkJ5QzdZUE5ISXhEdWtWNk1QMlJ0djJWUWY3RTJkcVEzQ3UtZGpGRFRYN0J4bDFNLWpBaWxYNjVFaGxTZ2tFQ0NSSzhJTzBOZnFQWk5xWnE5bEZHVndDb0Job1pyNTVBaDNBQ1RaeVlR?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNTW9BZ2VxQzRNZW5Eclg3WjhLVGNESHZJY0FVVGZGU2pZOGhxR1FyRllnS09iUm5kODRrdTlEM3JORlM1ZUFyWnhFdHUyUUtJbndLY1YzSGhuZ3JZb0N4Sm5QYzhoVlRHM0l3bG1RVjIxSUdvTEtXNlo0YzlCeno2SXQ1YVpkLXFGTklYZ0Y2MTRMVUVwWUZ5MGdDUFVTQQ?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxQNDl1SklLRTUxNUxrM0o4dUM0LVNmdUJxa2VJRmh5RkJVUHNSc3BDYVlQU19kLWhTakRzaVZHNXNLc19KbHVnZDFHbDRDbXQxY2Q2TzJaRE91SGt5bG44WW03Y0lhZ25hVENjX3hPeWo2UkFBVC1pb0hodGtTa2lzNU9BTDc?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQbmNZQ3JzVlBKbS1fWWp5RkIwZ0hHNXpHZjYwbU50Z1RDaWZIOTFkNGVIc3VBNE9qSW5QMXlWLTY4ay1JSmZBLUxkc2JYN1I1SXVDOGN2NzhTQlFIeDB5bnltcmV4ZEE1NE5vQkdQdFVmdmFkVUNGUUJOYmtpemp1ZUlsSjJ0Zm5kYjNJQWZWZm9FbDhBZUNpYm83WHZfWWhYSnU5c3RNeWJ4Wm9icTNLV2hxZDdpczNJT190V0lTS09QNEtIbUtWcjFudw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQYS1PWWNab294Ymdhdk1RU09fWU5lREpMZDhyRGVsa21JZ3JieFA1SUhDejJOYnYxWXpEcDUwVVpINEF2RFJ1Qms2WGFxb2ZDR3VNeVNKNDRyWWl4ck9xclRxOGZyOWU1NURKaW9jRVgxT2l4T1h2bHRFNGI5X3RpcXF3VUgzTGpxeW1MZzRUZ0V1UGxyY1JjcnpTWHdxVXQ5N2c?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxOQnFVc0N0bWx5R0psWUloLTEyUnJaMVVVa1lCeXB6b2NPdml1OU1jdFlEZHNnenBKTGIzcUNEcXpXMDJ2NHdlTkNjc1VyZnR3WjVmc1RSQXRMQVpwTktjcDFrMDI2QTEyRm9YTmNCUU1GS0tsVEF1aUVaeEpzcTIzSi1pZ1BLNTFQYzdsMldmNFJBX1VJc1pYTUpSSUczbGZFTTQ3THFGdzFYUUUyRnN0YkgxZTE0R1llZUFLY0hzNlJNTnhkcXVCbHd5WWVQSzRoQjZR?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPaUhPeF95RkE0aTRDdWQ1UkZzSWFDZ3BzUDJaQ1IwZmh5VmczX0huTU9hOWRubG9QbnZ2OUtZYURFdUM3UVR6b2kteWxMYmdDdnRUcExqSmFhZXZuNnc1TTQ0RTZvc2V6bTFsckc1bW9vTGI5Nlc5Rzc3U1ZpT0xXRWFpQm11cXJ2YVhTc1hVSmprNG4tWmhn?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxQcS1qS3pNdEx1N2Q5WDRzbzJ4Qm5OR0p0OG00blBycjc5SHpVWWdCQk5ZLVloczU2bG5EeDVUMjZnRmdLY3ZEWVkyZko5QWJSSk1BZ0NSX0hMdFpOc0RJNnZZZE5xTXl4NTFBWXBvRURiV1pGVTkwX1BVaUxnYk4xSnVfemdDNHY0dmdJRENybEZYY2JrUFdTNjVlSHQtWDM0XzlDOFF1dElha3lWemc?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxNbm1VN0Q3NFRfSWRPalAzSkJkT2pmQktsNkJ2dVZkOTdQbEEyd25JNnprTFhrMzFDYlRkRmJFYmI5YVh0cGF2SFlzeFlOX05FMjFwckhma0h0X3h1aGM0X0lndkhZMmtud1F6bURFemo3WDB0OEZXZndZSjl3N1k3alNyZGE3UQ?oc=5
- https://news.google.com/rss/articles/CBMia0FVX3lxTFA5UFR1cGNDLVdSTUd6Z0dXQmZrRnpvTFZHSVB5bGdib1lubHBwSDdWXzZteHZzUTBBdnlvb254SWQzT2VqMmlWcktVaXlHZkcxZjI0c3FwME5CQmlmQmNPeUJrdUJVaE5ISDZr?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQNDNuN1lCLVNGYjA2WlZCR2RUMTVfX2VsTE5xZTZBeGlRVkZFY1hQSGVYRUFHaEdQZFo3T2p4aXhQMEFjaXk5UzRvaTZxVDdtcE93U1d0WjFHbDhMeEZxRS1XMmJlb2VVYkdhVnl4QWdCWDRsRGVOQ1NXU2lHc0d2OWNrSi14X1BESWZPc2RpS1NhbjNMS0NmRllnWmtRenM?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxQRnFKRlFDbHA5Umd1ZlFSU05RSGdsbllKMDJiTlduNm5TSnlxbkU1VzhiYjdXeTVod0haRkd0Vjl5dTFRaUlncEZHekdESjFuT2VBelI5SGdWM0RyaTZoRUVDaVhUTld2Nm55OExyWUgwZ2F3eUVZRlVKTS1mdGJTdVhVdDJXU0NzakhUR09jVXV1ZENuRmNYVHJuWDFtcS1jYzQ2Wk96NzdpNTBZMFhIQXMxTHdJbkxuZ0oxcGxJRUxvb014?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNbXRVWko5cWxrN3E0Z1dqS01LVVh6bExkYnR6blJ5T0NPM2NOZVJsMkdiaGlISG0xbGhUTUktcEJUMktRcERYcmY0MGNKVXp1aUpkS3puY0FJS3d6Um9VNVkwUXlDd1FmeE4yRXZkVUZ4T1JEOHlJNGtnbHlOWDBjWEpWdDNpOTczeTVFd1NCSmR5MkE0NEM0SG1R?oc=5
- https://news.google.com/rss/articles/CBMi_gFBVV95cUxNVVJnR3BFcTR1Ym0xNmExTDAycHpwUnJFNFl6M3pEREptYVpuMlNsTko2MUE4TmtmYWZzOEp6Vi14Y3M0YnpBNFl5RzRpWERya1JIVjd1eGVTSy1DN2RhMUZ0YVRKSE1SWElnQXVoN1dCYk9DZElrMkFSUHFlbG5tTjBJSjg2QlFmSVB2bmtpcWJWT1B1TGJLejRrUklxRDlOLWVsbUw1Q2kwRFcyZUQ1aU5aMzVqeFloRWQxMkZ4V3VHNmg5dTZ6MkVZc0hHTDkwUWhpTy01RXBXandJcEVNWlAyZFRkaWhleWJURTFudlJzMlowWUJnUlJvRk9GUQ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQQW1DVXhfR2trTUJ1Q3Q4WTR1ZGxGSFNaSUNYSVJWUllEX29VZUpkSTBBa3pqeW9jVllxYkQwN1M1U2VsNTlkbWpnOEkwMG5uVDNlYTZCYkJjeC00VjVSMWxtek04QnFmaFgwMWJILVR6VUZ1T3IyMmM3YllkME1mLTF4Q3dLSkVZdEtJU0VKVENXd1E?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
