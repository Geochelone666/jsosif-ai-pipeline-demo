# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:23:11.768195+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 9, 'ai': 10, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **3**; {'directional_claim_without_event_type': 2, 'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 11 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 36.36%; oldest publication 2026-12-08

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1036.5601 |
| Return 1D (%) | -1.1746 |
| Return 1W (%) | -5.4863 |
| Return 1M (%) | -3.6639 |
| Return YTD (%) | 24.3088 |
| Return 1Y (%) | 21.1986 |
| Annualized volatility (%) | 20.1503 |
| Beta vs SPY | -0.1418 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.1997 |
| Downside deviation (rf=0, %) | 13.3122 |
| Sortino (rf=0) | 1.8159 |
| Historical VaR 95% (1D, %) | 2.0365 |
| Historical ES 95% (1D, %) | 2.6235 |
| Correlation vs SPY | -0.1086 |
| Tracking error vs SPY (%) | 26.6797 |
| P/E (trailing) | 46.39 |
| P/B | 18.91 |
| EV/EBITDA | 30.28 |
| Revenue growth (%) | 12.60 |
| Forward P/E (estimate) | 40.52 |
| Gross margin (%) | 12.73 |
| Operating margin (%) | 3.84 |
| Return on equity (%) | 35.96 |
| Free cash flow yield (%) | 4.41 |
| MA50 | 1018.4531 |
| Close vs MA50 (%) | 1.7779 |
| MA200 | 958.4675 |
| Close vs MA200 (%) | 8.1476 |
| RSI (14, Wilder) | 42.4393 |
| MACD (12,26) | 11.2524 |
| MACD signal (9) | 21.1837 |
| MACD histogram | -9.9313 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1036.5601 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.1746 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.4863 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.6639 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 24.3088 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 21.1986 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.1503 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.3122 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8159 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0365 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6235 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1086 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.6797 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1418 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1997 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 40.5243 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.7300 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.8410 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 35.9580 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.4097 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 46.3933 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.4393 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -9.9313 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.7779 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 8.1476 -> Clearly above the moving-average trend level.

## TAILWINDS

### Costco (COST) Stock Cools As Q1 Results Meet Tariff And Valuation Risks
- Summary: Q1 earnings met expectations but tariff and valuation risks temper enthusiasm.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOS1ZjdkdVeHpmemlhcDRFdmtOdl90TEg1Ymk5OWZXampnVmdNQXJmbTdRb3h3Q25qOUxqQ3NybU5Hbmp5Zk5takFtRTduWlEzLVRwQ2JjV0hFUDV4ZXN4WkNpMWJzQzFDSzhURE4xMmZvY0Nfc2hzTE94eTNEalIwWEhtWTVkUENjaEJyOVBTUTI0MVRsN0E?oc=5>

### Is Costco Stock a Buy Under $1,100?
- Summary: Analyst consensus suggests buying opportunities below $1,100.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMia0FVX3lxTFA5UFR1cGNDLVdSTUd6Z0dXQmZrRnpvTFZHSVB5bGdib1lubHBwSDdWXzZteHZzUTBBdnlvb254SWQzT2VqMmlWcktVaXlHZkcxZjI0c3FwME5CQmlmQmNPeUJrdUJVaE5ISDZr?oc=5>

### Costco Stock Outlook: 3 Analysts Weigh In After Strong Q1 Earnings
- Summary: Three analysts remain bullish following strong Q1 results.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxQeUtSMzZuT2p3d1RLcnU3WWVSdHJXSFFtQUROQTdScXhuYWI4bzVxeTM4VUdSQ3dLQ1dvQ2tVY1dWemp4ZHlVTnl5d09XTEZTVldhcE55c09RdUZsNnFPcV9wMElUdjVsdE1SSUotUl9qTE84YnlRZjBNTDRKZjluYVFyN2RnNWQyZlJxOUhmN1Y5LWcza2s1TE4tNF9HbzY5d1FNSWVMWmE2MndYTDRmLWVoY3hBTERvc2JQSkh2U3AtdFRyMjdPYmlLLWRVcXU1QUprNy14WlE?oc=5>

### How Investors Should Play Costco Stock Ahead of Q1 Earnings Report?
- Summary: Guidance on investment strategies for Costco stock before Q1 earnings release.
- Date: 2026-12-09 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOcDR4SHlSY2czMmlUUjdNQVRoZDJ0RFVuSk5vR1ZhUDFHMW9QSURKVjdPckZuTXFsWDJWS1Q3N0lmc0xyUWtFY0dOQVdqZXlpc3NQLUk5anJTMUw3dXlGblRJQjZLLTBvSEQwRS1qbm9CaWhEbjNJZmRTV0FnR2ZqSFNERnRDNVlPMXpoRTBrZW9KRjJtTDkxd0U1MA?oc=5>

### What's Going On With Costco Stock Friday? - Costco Wholesale (NASDAQ:COST)
- Summary: Explores recent movements and factors affecting Costco stock on a specific Friday.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQR056NkVDNmJYMXdPdUQ4ZHJKdUZWTW84QWl1X3pfbmQwcWg0a19lVzR4NUhYU0ctbFphN0M0ZnItT0lmakxGQmlhTWJIbHpLWV9jYThRamJZWnRDM2pDbGhWektlUF8zTXBNV3lwd1l4dUdXN1BKVE9UYUtlR0dvazFHdndTY0FlNGZoQ2RsLU40WEFCeFB4NTl4QmlJQ0g0RGVCMDV0dl9CaDh5TnRMYzk2WDlPd25lOEE?oc=5>

## HEADWINDS

### Costco Stock Falls As Investors Digest Earnings Beat, Surging Sales
- Summary: Costco Stock Falls As Investors Digest Earnings Beat, Surging Sales
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNRHhQRjM2OFp2NjFsbl9GdnBtOHdJWThaak5EMXRPWjZSaGYyNlptVGxBNkJTWlpkTlpBM2t0OXEzZ1RfdldacnR3WTlqeGdrdTBpVnBKV095M292ai1TdFlwZzBYSmZrc1VEdy15THRDYkY5eV8wYjRmYXBQVWV6dlNWN0NocDktLXNheG1EazBjc3oy?oc=5>

### Costco Stock Gets a Downgrade. Why Its Rally May Have Run Out of Road.
- Summary: Costco Stock Gets a Downgrade. Why Its Rally May Have Run Out of Road.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE9yNWFpbGc3OWo1ZGFJUmwydkFUUzNMR1pBZnRydXUwQUJmR2hvY1JXRkwxTGd6RGk5YXpiQWtRX0dTUHB4eW95QWlQUEpmTnlDcXVUUnM5TDZMdHc4OC1wVExtUTNjd1oyUjN6blVFS0stbTdLaGVzdnpn?oc=5>

### COST Stock Edges Up Overnight: Costco Plans To Use $305M Q1 Tariff Refund To Lower Prices
- Summary: COST Stock Edges Up Overnight: Costco Plans To Use $305M Q1 Tariff Refund To Lower Prices
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPUTZ2S2VlM0x2YjB0dEt2YjVXeVJvREVTcUt0cEVOLXFZcm81OXVTemotakxsSjJpdmx5VjlBOUxTUnlLVkRiX3NuZXRzYlhERDZLX0Zfa1dwY0N1Wk1BTFE0bFNiS2ViaXYxQXFtcHQtRWxTT2p2SXdiUHd2WnVMeFdLYURXeTdNUGJ4WVBlTV92SEhoeGtpZkZxLVdKWU0?oc=5>

### Costco Stock Slips Despite Earnings Beat
- Summary: Costco Stock Slips Despite Earnings Beat
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPUkZ0NTZRamRFdHdKWGE5aU5CNEh1YmxLMVNLS1pkZnB2emFCbHZ3S0lyYXM0Ykx6OTRHNG52Y2dobnB5Sm5UTTdmWHJfSVVJRjdKY3h0SlBzR2dfMjBkODR5T2pjaFZQV3I2WmFMbGFNaEloWkNaREpiTUpENkhNV0x6RVRrT2h0ckJjVXFHV0pnQ3AzbXBLSkZJV1p3b29C?oc=5>

### Is Costco Stock Overvalued At 45 Times Expected Earnings?
- Summary: Valuation concerns highlight potential overpricing at 45x earnings.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQSW1DS1BfT3NWZWZodWNhbG5uRTZ4UDhwZnFnUTZ4d0V2aXpNVV90X2l1WHZuc2VLNHVIQlFYN05IbEZkVk9UZUl2Sk9YLVdheUVydVVpZnJZa3VjLVVnbl9yUFQ3dENIWWQ1cmVoYk81eG1TOW0xNm9obTNCeXBFRWc5S0hvbFRaZU1PYXl3SzV1OFVzY09pZ0ZwU1g5UWZ5VG5IdjYwT01VRGd4?oc=5>

## CATALYSTS

### Costco Stock Faces Reality Check After Worst Week Since May – Here’s What Analysts See Ahead
- Summary: Costco Stock Faces Reality Check After Worst Week Since May – Here’s What Analysts See Ahead
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5gFBVV95cUxPeUpGVndXY3FIbHBhU0syNVUtWTBfcktjcV8xTUM4Ym43UE9FTl9xWVdwNndKbllTRTN0cWR4WTI0aWRMdjAzeGozVkNyaXhydnRsSDZnY3A0M3lZMjRoQWdHWjZBX3l2d2c5MEtCbldfM2FiZEdaaXlWQW1UTHl2TjJic1NicngwVWtCZFEtb2FuTjlMUHdBNUxOM2sxTFR5bThzZnFhaURNa09pMEFnb0k4YTFLS3VadWEwZm9GcGIwLWEyMl9jSmY2SGx3MXV0OGhSYlJVSkMtRTExTmFDLXNYMXZHdw?oc=5>

### Costco (COST) Stock Sees Modest Fair Value Lift After Strong Q3 Sales Update
- Summary: Costco (COST) Stock Sees Modest Fair Value Lift After Strong Q3 Sales Update
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOWHdyaTR6UHR5eGRFV0Q4TUpyNVhFYUk2UERYTk5DejhjWGc4VThxZEZpT2dPNUhTWGRxTGtkMG9fdUh3X2lRNEZFVFhGd1hucXYxNEd2QkZ0RWNQUVl3WWxpV3I0MnVFYm5uUy1TYnNNV3ZHaHB4RVJNMkJ4ek5tOERvVmNNWE1mUFBHY0t5MWdTQlRFdi1NdkFR?oc=5>

### Costco Keeps Paying Special Dividends Instead of Splitting Its Stock. Will That Change in 2027?
- Summary: Costco Keeps Paying Special Dividends Instead of Splitting Its Stock. Will That Change in 2027?
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxPLUMzdXV1aFFGdVV6UlZieXFSMVJ3UzljZG1nZTUtVWFiRGI2MFN1TnZEUXYzblBrLXppaVhubHQ4NmUtX3VVTVZkVnMwanhCclNqdnE1TU1QVFgwRFJ6M0FuVndiS2M3VU1wSmNSWDFYTGp6cF8xU0JuSlVlSVV6YUpNdkFJakp6Z2xXZ3lXYWNJLTVZcjE4RDkzaFZRSEJaWVpEYnVXMG1ZZXBNNUZ3WlZ0RmFKTkhZVVRoclM3TEk5SmhZTUZCa1luU3pOTi1pRm5Z?oc=5>

### Costco Is Launching Its Own Line of Prebiotic Sodas. What This Means for COST Stock.
- Summary: Costco Is Launching Its Own Line of Prebiotic Sodas. What This Means for COST Stock.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOU0xSQlE0WU51b3oweTd1SEpVSjRTRlJrQzFOUjI0SEFBbEZpZ01USlB0aDNIc3pRV2pOc3lJMFU3NWtUSGJaRk55dkFfc0o3bVdiT0NGU2pSQk5yeUZSYU5LbkxXUFh5N2ltdFp4cmE4Qms4bWo4SXo0UzFfQkZXY3lwQ3VNV0ZjbTRWMzUwQ3VkcW12MGk2U3F2MUNiM3pKZC1GbDd1M0xxRHlZa3RobC1LclJYd1VJY1Bndk50c1ZtVGxQ?oc=5>

### Costco Q1 Earnings Call Highlights Price Cuts and Growth Priorities
- Summary: Costco Q1 Earnings Call Highlights Price Cuts and Growth Priorities
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPSXM1NnBNUmp2cDNVYUZDc1A3WXBPMFVnU0ZXRkQxdUN2a0QtWkp1VUY3VkRsbkplUklCaF9FQzRBdExTd0w4SW9hQ1BJZ3d6Y1hxUHJ6dERyM1p3VV9ldmtKdExjdEFtN2xKN19PTV95Y1huYjdlZy1xV0x6bGNQajZHZmg3azl0cVl1d0w0Y3prd0Z1c21nUmlYNjNiU1Vw?oc=5>

### Costco Wholesale Corp. Q1 2027 Earnings Call: Live Updates of $COST Earnings, Stock Forecast
- Summary: Live earnings call for Q1 2027, discussing earnings and stock outlook.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNbXRVWko5cWxrN3E0Z1dqS01LVVh6bExkYnR6blJ5T0NPM2NOZVJsMkdiaGlISG0xbGhUTUktcEJUMktRcERYcmY0MGNKVXp1aUpkS3puY0FJS3d6Um9VNVkwUXlDd1FmeE4yRXZkVUZ4T1JEOHlJNGtnbHlOWDBjWEpWdDNpOTczeTVFd1NCSmR5MkE0NEM0SG1R?oc=5>

### Costco's $30 Dividend Is Paid—Now Investors May Get a Better Entry Point
- Summary: Costco paid a $30 dividend, potentially offering a favorable entry point for investors.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNWDdCdlc2d25FWnNMenA3NFk5eDBTTldKOEg5R3BaYkRWMjdXWWFvYzlZclk4OTV5TmgxQ1hReTNWd2RwY2pmcXVzS3YtNncwQS1ERXk1a2x6dEVmMnJkSy1yOTd2dzA0TkYzUFZYX2VOZ1ZnTkJIUnEzTVd5S2hLcWNGeE80ZE5HMHBxQ3R5N2J0RnJTUTNyRA?oc=5>

### What Is Costco (COST) Asking Of Its Wellness Push With This Online Launch?
- Summary: Costco is launching an online wellness platform, expanding its product offerings.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPbmFVMXRXWU9lcVRaQWRyUkV4ZWdSSUxFYVhTU3dVM2tCdTdEdGwzSFB2UXdMZ3c0Yy1IclBaY2ZmV1pDVkplNHZ0VVZ1Q1RTQ3hkWlVfNkhCS1BZRko2OS1jX1U3TGJFUkxWRVJBQWtaVEZPNXhHcGpfUXdWY2xRLUUtaExmUnVTZTE3dlQzUHJUdlRBUExmQ29JbEUxQQ?oc=5>

## RISKS

### Jefferies cools on Costco with the upside considered already priced in (COST)
- Summary: Jefferies downgraded Costco, citing overvalued upside.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQNkVmUjlhN0dRVXRGY3V4NzRmc3Q0UGQtQUYtaTB2UWg0MVdJS3ZVeVRjOVpYMW93NTJjMjMyUzlQak1ZLTNHcC0xNFZJLTFSTWkwNmU0VHpLSEF2MkdyRGdpNF9lQWpIeXNpei05VjU2YU1mRDhUUDVXX1NMTmdmVHg5TEV2SkxHd29wQVloODhLRjR1UzdKdEpaREUyaEtnR081ZUlKRzg?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **COST** | **46.39** | **18.91** | **30.28** | **12.60** | **451,318,972,416.00 USD** | **21.20** |
| WMT | 45.94 | 9.55 | 22.82 | 5.20 | 956,788,768,768.00 USD | 5.94 |
| TGT | 14.92 | 3.96 | 9.97 | 7.10 | 72,703,598,592.00 USD | 73.59 |
| BJ | 18.72 | 5.05 | 14.89 | 17.50 | 12,175,966,208.00 USD | 7.20 |

Peers fetched as_of: 2026-12-14; COST reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-10
- Next expected earnings: 2027-03-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-14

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

- https://news.google.com/rss/articles/CBMilgFBVV95cUxOS1ZjdkdVeHpmemlhcDRFdmtOdl90TEg1Ymk5OWZXampnVmdNQXJmbTdRb3h3Q25qOUxqQ3NybU5Hbmp5Zk5takFtRTduWlEzLVRwQ2JjV0hFUDV4ZXN4WkNpMWJzQzFDSzhURE4xMmZvY0Nfc2hzTE94eTNEalIwWEhtWTVkUENjaEJyOVBTUTI0MVRsN0E?oc=5
- https://news.google.com/rss/articles/CBMia0FVX3lxTFA5UFR1cGNDLVdSTUd6Z0dXQmZrRnpvTFZHSVB5bGdib1lubHBwSDdWXzZteHZzUTBBdnlvb254SWQzT2VqMmlWcktVaXlHZkcxZjI0c3FwME5CQmlmQmNPeUJrdUJVaE5ISDZr?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxNbm1VN0Q3NFRfSWRPalAzSkJkT2pmQktsNkJ2dVZkOTdQbEEyd25JNnprTFhrMzFDYlRkRmJFYmI5YVh0cGF2SFlzeFlOX05FMjFwckhma0h0X3h1aGM0X0lndkhZMmtud1F6bURFemo3WDB0OEZXZndZSjl3N1k3alNyZGE3UQ?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxQeUtSMzZuT2p3d1RLcnU3WWVSdHJXSFFtQUROQTdScXhuYWI4bzVxeTM4VUdSQ3dLQ1dvQ2tVY1dWemp4ZHlVTnl5d09XTEZTVldhcE55c09RdUZsNnFPcV9wMElUdjVsdE1SSUotUl9qTE84YnlRZjBNTDRKZjluYVFyN2RnNWQyZlJxOUhmN1Y5LWcza2s1TE4tNF9HbzY5d1FNSWVMWmE2MndYTDRmLWVoY3hBTERvc2JQSkh2U3AtdFRyMjdPYmlLLWRVcXU1QUprNy14WlE?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOcDR4SHlSY2czMmlUUjdNQVRoZDJ0RFVuSk5vR1ZhUDFHMW9QSURKVjdPckZuTXFsWDJWS1Q3N0lmc0xyUWtFY0dOQVdqZXlpc3NQLUk5anJTMUw3dXlGblRJQjZLLTBvSEQwRS1qbm9CaWhEbjNJZmRTV0FnR2ZqSFNERnRDNVlPMXpoRTBrZW9KRjJtTDkxd0U1MA?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQR056NkVDNmJYMXdPdUQ4ZHJKdUZWTW84QWl1X3pfbmQwcWg0a19lVzR4NUhYU0ctbFphN0M0ZnItT0lmakxGQmlhTWJIbHpLWV9jYThRamJZWnRDM2pDbGhWektlUF8zTXBNV3lwd1l4dUdXN1BKVE9UYUtlR0dvazFHdndTY0FlNGZoQ2RsLU40WEFCeFB4NTl4QmlJQ0g0RGVCMDV0dl9CaDh5TnRMYzk2WDlPd25lOEE?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNRHhQRjM2OFp2NjFsbl9GdnBtOHdJWThaak5EMXRPWjZSaGYyNlptVGxBNkJTWlpkTlpBM2t0OXEzZ1RfdldacnR3WTlqeGdrdTBpVnBKV095M292ai1TdFlwZzBYSmZrc1VEdy15THRDYkY5eV8wYjRmYXBQVWV6dlNWN0NocDktLXNheG1EazBjc3oy?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE9yNWFpbGc3OWo1ZGFJUmwydkFUUzNMR1pBZnRydXUwQUJmR2hvY1JXRkwxTGd6RGk5YXpiQWtRX0dTUHB4eW95QWlQUEpmTnlDcXVUUnM5TDZMdHc4OC1wVExtUTNjd1oyUjN6blVFS0stbTdLaGVzdnpn?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPUTZ2S2VlM0x2YjB0dEt2YjVXeVJvREVTcUt0cEVOLXFZcm81OXVTemotakxsSjJpdmx5VjlBOUxTUnlLVkRiX3NuZXRzYlhERDZLX0Zfa1dwY0N1Wk1BTFE0bFNiS2ViaXYxQXFtcHQtRWxTT2p2SXdiUHd2WnVMeFdLYURXeTdNUGJ4WVBlTV92SEhoeGtpZkZxLVdKWU0?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPUkZ0NTZRamRFdHdKWGE5aU5CNEh1YmxLMVNLS1pkZnB2emFCbHZ3S0lyYXM0Ykx6OTRHNG52Y2dobnB5Sm5UTTdmWHJfSVVJRjdKY3h0SlBzR2dfMjBkODR5T2pjaFZQV3I2WmFMbGFNaEloWkNaREpiTUpENkhNV0x6RVRrT2h0ckJjVXFHV0pnQ3AzbXBLSkZJV1p3b29C?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQSW1DS1BfT3NWZWZodWNhbG5uRTZ4UDhwZnFnUTZ4d0V2aXpNVV90X2l1WHZuc2VLNHVIQlFYN05IbEZkVk9UZUl2Sk9YLVdheUVydVVpZnJZa3VjLVVnbl9yUFQ3dENIWWQ1cmVoYk81eG1TOW0xNm9obTNCeXBFRWc5S0hvbFRaZU1PYXl3SzV1OFVzY09pZ0ZwU1g5UWZ5VG5IdjYwT01VRGd4?oc=5
- https://news.google.com/rss/articles/CBMi5gFBVV95cUxPeUpGVndXY3FIbHBhU0syNVUtWTBfcktjcV8xTUM4Ym43UE9FTl9xWVdwNndKbllTRTN0cWR4WTI0aWRMdjAzeGozVkNyaXhydnRsSDZnY3A0M3lZMjRoQWdHWjZBX3l2d2c5MEtCbldfM2FiZEdaaXlWQW1UTHl2TjJic1NicngwVWtCZFEtb2FuTjlMUHdBNUxOM2sxTFR5bThzZnFhaURNa09pMEFnb0k4YTFLS3VadWEwZm9GcGIwLWEyMl9jSmY2SGx3MXV0OGhSYlJVSkMtRTExTmFDLXNYMXZHdw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQek1rWWhPX0ZUeDloZDRlaXFMRXNxTjU5UzRRdW5ZTXl1N05KNW1CNHZHbzNxbjlLQUtPVmIySkIzMjViRTVMYmNpWjV0Q3Z0NVc4ZUxZX19UMDhQeFVDVl9QSGNYbGQwN2xOZjdwRVFYQ1NyME9VcndOd2JYT0E4T29oUlY1bjJ3QmR4ZnYwWmwyU29mejNici1odVBNQQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOWHdyaTR6UHR5eGRFV0Q4TUpyNVhFYUk2UERYTk5DejhjWGc4VThxZEZpT2dPNUhTWGRxTGtkMG9fdUh3X2lRNEZFVFhGd1hucXYxNEd2QkZ0RWNQUVl3WWxpV3I0MnVFYm5uUy1TYnNNV3ZHaHB4RVJNMkJ4ek5tOERvVmNNWE1mUFBHY0t5MWdTQlRFdi1NdkFR?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxPLUMzdXV1aFFGdVV6UlZieXFSMVJ3UzljZG1nZTUtVWFiRGI2MFN1TnZEUXYzblBrLXppaVhubHQ4NmUtX3VVTVZkVnMwanhCclNqdnE1TU1QVFgwRFJ6M0FuVndiS2M3VU1wSmNSWDFYTGp6cF8xU0JuSlVlSVV6YUpNdkFJakp6Z2xXZ3lXYWNJLTVZcjE4RDkzaFZRSEJaWVpEYnVXMG1ZZXBNNUZ3WlZ0RmFKTkhZVVRoclM3TEk5SmhZTUZCa1luU3pOTi1pRm5Z?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxOU0xSQlE0WU51b3oweTd1SEpVSjRTRlJrQzFOUjI0SEFBbEZpZ01USlB0aDNIc3pRV2pOc3lJMFU3NWtUSGJaRk55dkFfc0o3bVdiT0NGU2pSQk5yeUZSYU5LbkxXUFh5N2ltdFp4cmE4Qms4bWo4SXo0UzFfQkZXY3lwQ3VNV0ZjbTRWMzUwQ3VkcW12MGk2U3F2MUNiM3pKZC1GbDd1M0xxRHlZa3RobC1LclJYd1VJY1Bndk50c1ZtVGxQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPSXM1NnBNUmp2cDNVYUZDc1A3WXBPMFVnU0ZXRkQxdUN2a0QtWkp1VUY3VkRsbkplUklCaF9FQzRBdExTd0w4SW9hQ1BJZ3d6Y1hxUHJ6dERyM1p3VV9ldmtKdExjdEFtN2xKN19PTV95Y1huYjdlZy1xV0x6bGNQajZHZmg3azl0cVl1d0w0Y3prd0Z1c21nUmlYNjNiU1Vw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNbXRVWko5cWxrN3E0Z1dqS01LVVh6bExkYnR6blJ5T0NPM2NOZVJsMkdiaGlISG0xbGhUTUktcEJUMktRcERYcmY0MGNKVXp1aUpkS3puY0FJS3d6Um9VNVkwUXlDd1FmeE4yRXZkVUZ4T1JEOHlJNGtnbHlOWDBjWEpWdDNpOTczeTVFd1NCSmR5MkE0NEM0SG1R?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNWDdCdlc2d25FWnNMenA3NFk5eDBTTldKOEg5R3BaYkRWMjdXWWFvYzlZclk4OTV5TmgxQ1hReTNWd2RwY2pmcXVzS3YtNncwQS1ERXk1a2x6dEVmMnJkSy1yOTd2dzA0TkYzUFZYX2VOZ1ZnTkJIUnEzTVd5S2hLcWNGeE80ZE5HMHBxQ3R5N2J0RnJTUTNyRA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPbmFVMXRXWU9lcVRaQWRyUkV4ZWdSSUxFYVhTU3dVM2tCdTdEdGwzSFB2UXdMZ3c0Yy1IclBaY2ZmV1pDVkplNHZ0VVZ1Q1RTQ3hkWlVfNkhCS1BZRko2OS1jX1U3TGJFUkxWRVJBQWtaVEZPNXhHcGpfUXdWY2xRLUUtaExmUnVTZTE3dlQzUHJUdlRBUExmQ29JbEUxQQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQNkVmUjlhN0dRVXRGY3V4NzRmc3Q0UGQtQUYtaTB2UWg0MVdJS3ZVeVRjOVpYMW93NTJjMjMyUzlQak1ZLTNHcC0xNFZJLTFSTWkwNmU0VHpLSEF2MkdyRGdpNF9lQWpIeXNpei05VjU2YU1mRDhUUDVXX1NMTmdmVHg5TEV2SkxHd29wQVloODhLRjR1UzdKdEpaREUyaEtnR081ZUlKRzg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
