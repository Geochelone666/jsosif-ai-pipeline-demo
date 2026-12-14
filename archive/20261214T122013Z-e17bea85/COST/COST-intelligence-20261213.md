# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2026-12-13**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2026-12-13**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-14T12:37:20.461292+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 8, 'ai': 10, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261213T113407Z-96ab3a02/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **3**; {'directional_claim_without_event_type': 2, 'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 9 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 45.83%; oldest publication 2026-12-06

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1048.8800 |
| Return 1D (%) | -1.6355 |
| Return 1W (%) | -5.0822 |
| Return 1M (%) | -0.8518 |
| Return YTD (%) | 25.7863 |
| Return 1Y (%) | 22.6377 |
| Annualized volatility (%) | 20.2652 |
| Beta vs SPY | -0.1455 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.1123 |
| Downside deviation (rf=0, %) | 13.5078 |
| Sortino (rf=0) | 1.6687 |
| Historical VaR 95% (1D, %) | 2.0425 |
| Historical ES 95% (1D, %) | 2.6746 |
| Correlation vs SPY | -0.1106 |
| Tracking error vs SPY (%) | 26.7750 |
| P/E (trailing) | 47.85 |
| P/B | 19.50 |
| EV/EBITDA | 30.65 |
| Revenue growth (%) | 12.60 |
| Forward P/E (estimate) | 41.80 |
| Gross margin (%) | 12.73 |
| Operating margin (%) | 3.84 |
| Return on equity (%) | 35.96 |
| Free cash flow yield (%) | 4.28 |
| MA50 | 1015.6054 |
| Close vs MA50 (%) | 3.2763 |
| MA200 | 958.1785 |
| Close vs MA200 (%) | 9.4660 |
| RSI (14, Wilder) | 46.2061 |
| MACD (12,26) | 15.5957 |
| MACD signal (9) | 23.6666 |
| MACD histogram | -8.0708 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1048.8800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.6355 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.0822 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.8518 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 25.7863 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 22.6377 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.2652 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.5078 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6687 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0425 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6746 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1106 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.7750 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1455 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1123 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 41.7971 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.7300 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.8410 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 35.9580 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2754 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 47.8504 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.2061 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -8.0708 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.2763 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 9.4660 -> Clearly above the moving-average trend level.

## TAILWINDS

### Costco Beat Estimates as Holiday Demand Held Up. Is the Stock Still a Buy After a 28% Run This Year?
- Summary: Costco Beat Estimates as Holiday Demand Held Up. Is the Stock Still a Buy After a 28% Run This Year?
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNOXZzY3FNdV9BRTZXeS1NRkUyaUFHMkYxLVNfVWpCZElFMnNLNy03eWtQVEFOUHZOUmNUQ1FtVURqOXREN25XQ3lieG04SENjNmdHU09xNTE5a3ZFeUMxN1dNU0JrYXRRcEViclRuQ0dldk9rdkZ5cVVLcnExb1RvVTYtOHZXbUhHU2ljczMxWTZSYU5MTm45a0hMUkJ6STctTFk0?oc=5>

### Costco tops quarterly estimates on resilient demand heading into holidays
- Summary: Costco tops quarterly estimates on resilient demand heading into holidays
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxNbnhDSF93VUllRkViRnhLbExEMEYtVDBuaWtUZW5VT2hnMXBFWEZGY3hrNzBLOENhU1RsWVdpY3lQSmZ0SnpZWTZxLURNNHBZTDhhOUF4cVV6VURDYi0zVTNGcEZZZ0tpeFZGcnQwREtEU0RsVmxPV2k2ZzZXeF9CelVRYmFtVEtlSW83WFBvSV92eDhuVm1xWG5OcUVfRk9yRFVoa1RYUzFHODhPOUk4?oc=5>

### Costco Q1 Earnings Beat Estimates, Membership and Digital Sales Surge
- Summary: Costco Q1 Earnings Beat Estimates, Membership and Digital Sales Surge
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNNFJTQmVWSjBLMVhuby1sWTBBV0kya1IwdjNGcUtwYlBmNHo3NUgzZHV5TGdIYzBSR3ltcTRrVzgyaHYwa29zSWJRUlhoeGlPUlo2V1gwRmtMYzlWVFAtWksxQTdsMkpObkVVWFdLLTZPZTFZQS1tRkk1RnBNX0VsM2FVMXFCaTEwOEFxdFdrOUJydG1lYWRralZSaGhxZUhvckE?oc=5>

### Costco (COST) Stock Cools As Q1 Results Meet Tariff And Valuation Risks
- Summary: Q1 earnings met expectations but tariff and valuation risks temper enthusiasm.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOS1ZjdkdVeHpmemlhcDRFdmtOdl90TEg1Ymk5OWZXampnVmdNQXJmbTdRb3h3Q25qOUxqQ3NybU5Hbmp5Zk5takFtRTduWlEzLVRwQ2JjV0hFUDV4ZXN4WkNpMWJzQzFDSzhURE4xMmZvY0Nfc2hzTE94eTNEalIwWEhtWTVkUENjaEJyOVBTUTI0MVRsN0E?oc=5>

### Costco Wholesale Corp (COST) Stock Price and Data
- Summary: Current stock price and basic data presented without new catalysts.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiaEFVX3lxTFAtTEkzdmtnSExiWjFMaVRtSS15SF83OGFHV3NvQjYxZjZ2V3ZNajEtWHh2OHQ4VnlmbTRaMXV6OTlVQnBORjNnUVhoZHpETmxXM2oxODM2V1FlWUttVGpSMFNBakdMX003?oc=5>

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

### What Costco Wholesale (COST) Said on Its Q1 Earnings Call
- Summary: Costco reported Q1 earnings, detailing revenue, membership growth, and cost management. The company highlighted continued demand and operational efficiencies.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNRlBvdjBnR0tQM3V0alJuYWdBM2owMDRYX1MtNl9ZbkQ1eGxOcG1hUmJINUFZNWpWck14b1dBYlBQZmVDeTZvNkF5M09BQl9tb01qWGxOb0RuUHFqcC0yZ0Z5aU1VdncwX3dBRkJxWWJ0Rmk4aWVBdzVqTTNkbGF4RER3ZDdQWHRzZWRGZjVtOGhpOU9QUlNVT2lB?oc=5>

## HEADWINDS

### Costco Stock Falls As Investors Digest Earnings Beat, Surging Sales
- Summary: Costco Stock Falls As Investors Digest Earnings Beat, Surging Sales
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNRHhQRjM2OFp2NjFsbl9GdnBtOHdJWThaak5EMXRPWjZSaGYyNlptVGxBNkJTWlpkTlpBM2t0OXEzZ1RfdldacnR3WTlqeGdrdTBpVnBKV095M292ai1TdFlwZzBYSmZrc1VEdy15THRDYkY5eV8wYjRmYXBQVWV6dlNWN0NocDktLXNheG1EazBjc3oy?oc=5>

### Costco Stock Slips Despite Earnings Beat
- Summary: Costco Stock Slips Despite Earnings Beat
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPUkZ0NTZRamRFdHdKWGE5aU5CNEh1YmxLMVNLS1pkZnB2emFCbHZ3S0lyYXM0Ykx6OTRHNG52Y2dobnB5Sm5UTTdmWHJfSVVJRjdKY3h0SlBzR2dfMjBkODR5T2pjaFZQV3I2WmFMbGFNaEloWkNaREpiTUpENkhNV0x6RVRrT2h0ckJjVXFHV0pnQ3AzbXBLSkZJV1p3b29C?oc=5>

### COST Stock Edges Up Overnight: Costco Plans To Use $305M Q1 Tariff Refund To Lower Prices
- Summary: COST Stock Edges Up Overnight: Costco Plans To Use $305M Q1 Tariff Refund To Lower Prices
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPUTZ2S2VlM0x2YjB0dEt2YjVXeVJvREVTcUt0cEVOLXFZcm81OXVTemotakxsSjJpdmx5VjlBOUxTUnlLVkRiX3NuZXRzYlhERDZLX0Zfa1dwY0N1Wk1BTFE0bFNiS2ViaXYxQXFtcHQtRWxTT2p2SXdiUHd2WnVMeFdLYURXeTdNUGJ4WVBlTV92SEhoeGtpZkZxLVdKWU0?oc=5>

### Is Costco Stock Overvalued At 45 Times Expected Earnings?
- Summary: Valuation concerns highlight potential overpricing at 45x earnings.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQSW1DS1BfT3NWZWZodWNhbG5uRTZ4UDhwZnFnUTZ4d0V2aXpNVV90X2l1WHZuc2VLNHVIQlFYN05IbEZkVk9UZUl2Sk9YLVdheUVydVVpZnJZa3VjLVVnbl9yUFQ3dENIWWQ1cmVoYk81eG1TOW0xNm9obTNCeXBFRWc5S0hvbFRaZU1PYXl3SzV1OFVzY09pZ0ZwU1g5UWZ5VG5IdjYwT01VRGd4?oc=5>

## CATALYSTS

### Costco (COST) Stock Sees Modest Fair Value Lift After Strong Q3 Sales Update
- Summary: Costco (COST) Stock Sees Modest Fair Value Lift After Strong Q3 Sales Update
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOWHdyaTR6UHR5eGRFV0Q4TUpyNVhFYUk2UERYTk5DejhjWGc4VThxZEZpT2dPNUhTWGRxTGtkMG9fdUh3X2lRNEZFVFhGd1hucXYxNEd2QkZ0RWNQUVl3WWxpV3I0MnVFYm5uUy1TYnNNV3ZHaHB4RVJNMkJ4ek5tOERvVmNNWE1mUFBHY0t5MWdTQlRFdi1NdkFR?oc=5>

### Costco (COST) Q1 Earnings and Revenues Surpass Estimates
- Summary: Costco (COST) Q1 Earnings and Revenues Surpass Estimates
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNTW9BZ2VxQzRNZW5Eclg3WjhLVGNESHZJY0FVVGZGU2pZOGhxR1FyRllnS09iUm5kODRrdTlEM3JORlM1ZUFyWnhFdHUyUUtJbndLY1YzSGhuZ3JZb0N4Sm5QYzhoVlRHM0l3bG1RVjIxSUdvTEtXNlo0YzlCeno2SXQ1YVpkLXFGTklYZ0Y2MTRMVUVwWUZ5MGdDUFVTQQ?oc=5>

### Costco Wholesale Corp. Q1 2027 Earnings Call: Live Updates of $COST Earnings, Stock Forecast
- Summary: Live earnings call for Q1 2027, discussing earnings and stock outlook.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNbXRVWko5cWxrN3E0Z1dqS01LVVh6bExkYnR6blJ5T0NPM2NOZVJsMkdiaGlISG0xbGhUTUktcEJUMktRcERYcmY0MGNKVXp1aUpkS3puY0FJS3d6Um9VNVkwUXlDd1FmeE4yRXZkVUZ4T1JEOHlJNGtnbHlOWDBjWEpWdDNpOTczeTVFd1NCSmR5MkE0NEM0SG1R?oc=5>

### Costco's $30 Dividend Is Paid—Now Investors May Get a Better Entry Point
- Summary: Costco paid a $30 dividend, potentially offering a favorable entry point for investors.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNWDdCdlc2d25FWnNMenA3NFk5eDBTTldKOEg5R3BaYkRWMjdXWWFvYzlZclk4OTV5TmgxQ1hReTNWd2RwY2pmcXVzS3YtNncwQS1ERXk1a2x6dEVmMnJkSy1yOTd2dzA0TkYzUFZYX2VOZ1ZnTkJIUnEzTVd5S2hLcWNGeE80ZE5HMHBxQ3R5N2J0RnJTUTNyRA?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **COST** | **47.85** | **19.50** | **30.65** | **12.60** | **465,493,983,232.00 USD** | **22.64** |
| WMT | 47.21 | 9.82 | 23.09 | 5.20 | 983,236,411,392.00 USD | 8.61 |
| TGT | 15.27 | 4.05 | 10.04 | 7.10 | 74,385,539,072.00 USD | 75.33 |
| BJ | 19.85 | 5.36 | 15.18 | 17.50 | 12,907,799,552.00 USD | 10.65 |

Peers fetched as_of: 2026-12-13; COST reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-10
- Next expected earnings: 2027-03-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-13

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

- https://news.google.com/rss/articles/CBMiowFBVV95cUxNOXZzY3FNdV9BRTZXeS1NRkUyaUFHMkYxLVNfVWpCZElFMnNLNy03eWtQVEFOUHZOUmNUQ1FtVURqOXREN25XQ3lieG04SENjNmdHU09xNTE5a3ZFeUMxN1dNU0JrYXRRcEViclRuQ0dldk9rdkZ5cVVLcnExb1RvVTYtOHZXbUhHU2ljczMxWTZSYU5MTm45a0hMUkJ6STctTFk0?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxNbnhDSF93VUllRkViRnhLbExEMEYtVDBuaWtUZW5VT2hnMXBFWEZGY3hrNzBLOENhU1RsWVdpY3lQSmZ0SnpZWTZxLURNNHBZTDhhOUF4cVV6VURDYi0zVTNGcEZZZ0tpeFZGcnQwREtEU0RsVmxPV2k2ZzZXeF9CelVRYmFtVEtlSW83WFBvSV92eDhuVm1xWG5OcUVfRk9yRFVoa1RYUzFHODhPOUk4?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNNFJTQmVWSjBLMVhuby1sWTBBV0kya1IwdjNGcUtwYlBmNHo3NUgzZHV5TGdIYzBSR3ltcTRrVzgyaHYwa29zSWJRUlhoeGlPUlo2V1gwRmtMYzlWVFAtWksxQTdsMkpObkVVWFdLLTZPZTFZQS1tRkk1RnBNX0VsM2FVMXFCaTEwOEFxdFdrOUJydG1lYWRralZSaGhxZUhvckE?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOS1ZjdkdVeHpmemlhcDRFdmtOdl90TEg1Ymk5OWZXampnVmdNQXJmbTdRb3h3Q25qOUxqQ3NybU5Hbmp5Zk5takFtRTduWlEzLVRwQ2JjV0hFUDV4ZXN4WkNpMWJzQzFDSzhURE4xMmZvY0Nfc2hzTE94eTNEalIwWEhtWTVkUENjaEJyOVBTUTI0MVRsN0E?oc=5
- https://news.google.com/rss/articles/CBMiaEFVX3lxTFAtTEkzdmtnSExiWjFMaVRtSS15SF83OGFHV3NvQjYxZjZ2V3ZNajEtWHh2OHQ4VnlmbTRaMXV6OTlVQnBORjNnUVhoZHpETmxXM2oxODM2V1FlWUttVGpSMFNBakdMX003?oc=5
- https://news.google.com/rss/articles/CBMia0FVX3lxTFA5UFR1cGNDLVdSTUd6Z0dXQmZrRnpvTFZHSVB5bGdib1lubHBwSDdWXzZteHZzUTBBdnlvb254SWQzT2VqMmlWcktVaXlHZkcxZjI0c3FwME5CQmlmQmNPeUJrdUJVaE5ISDZr?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxQeUtSMzZuT2p3d1RLcnU3WWVSdHJXSFFtQUROQTdScXhuYWI4bzVxeTM4VUdSQ3dLQ1dvQ2tVY1dWemp4ZHlVTnl5d09XTEZTVldhcE55c09RdUZsNnFPcV9wMElUdjVsdE1SSUotUl9qTE84YnlRZjBNTDRKZjluYVFyN2RnNWQyZlJxOUhmN1Y5LWcza2s1TE4tNF9HbzY5d1FNSWVMWmE2MndYTDRmLWVoY3hBTERvc2JQSkh2U3AtdFRyMjdPYmlLLWRVcXU1QUprNy14WlE?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOcDR4SHlSY2czMmlUUjdNQVRoZDJ0RFVuSk5vR1ZhUDFHMW9QSURKVjdPckZuTXFsWDJWS1Q3N0lmc0xyUWtFY0dOQVdqZXlpc3NQLUk5anJTMUw3dXlGblRJQjZLLTBvSEQwRS1qbm9CaWhEbjNJZmRTV0FnR2ZqSFNERnRDNVlPMXpoRTBrZW9KRjJtTDkxd0U1MA?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQR056NkVDNmJYMXdPdUQ4ZHJKdUZWTW84QWl1X3pfbmQwcWg0a19lVzR4NUhYU0ctbFphN0M0ZnItT0lmakxGQmlhTWJIbHpLWV9jYThRamJZWnRDM2pDbGhWektlUF8zTXBNV3lwd1l4dUdXN1BKVE9UYUtlR0dvazFHdndTY0FlNGZoQ2RsLU40WEFCeFB4NTl4QmlJQ0g0RGVCMDV0dl9CaDh5TnRMYzk2WDlPd25lOEE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNRlBvdjBnR0tQM3V0alJuYWdBM2owMDRYX1MtNl9ZbkQ1eGxOcG1hUmJINUFZNWpWck14b1dBYlBQZmVDeTZvNkF5M09BQl9tb01qWGxOb0RuUHFqcC0yZ0Z5aU1VdncwX3dBRkJxWWJ0Rmk4aWVBdzVqTTNkbGF4RER3ZDdQWHRzZWRGZjVtOGhpOU9QUlNVT2lB?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNRHhQRjM2OFp2NjFsbl9GdnBtOHdJWThaak5EMXRPWjZSaGYyNlptVGxBNkJTWlpkTlpBM2t0OXEzZ1RfdldacnR3WTlqeGdrdTBpVnBKV095M292ai1TdFlwZzBYSmZrc1VEdy15THRDYkY5eV8wYjRmYXBQVWV6dlNWN0NocDktLXNheG1EazBjc3oy?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPUkZ0NTZRamRFdHdKWGE5aU5CNEh1YmxLMVNLS1pkZnB2emFCbHZ3S0lyYXM0Ykx6OTRHNG52Y2dobnB5Sm5UTTdmWHJfSVVJRjdKY3h0SlBzR2dfMjBkODR5T2pjaFZQV3I2WmFMbGFNaEloWkNaREpiTUpENkhNV0x6RVRrT2h0ckJjVXFHV0pnQ3AzbXBLSkZJV1p3b29C?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPUTZ2S2VlM0x2YjB0dEt2YjVXeVJvREVTcUt0cEVOLXFZcm81OXVTemotakxsSjJpdmx5VjlBOUxTUnlLVkRiX3NuZXRzYlhERDZLX0Zfa1dwY0N1Wk1BTFE0bFNiS2ViaXYxQXFtcHQtRWxTT2p2SXdiUHd2WnVMeFdLYURXeTdNUGJ4WVBlTV92SEhoeGtpZkZxLVdKWU0?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQSW1DS1BfT3NWZWZodWNhbG5uRTZ4UDhwZnFnUTZ4d0V2aXpNVV90X2l1WHZuc2VLNHVIQlFYN05IbEZkVk9UZUl2Sk9YLVdheUVydVVpZnJZa3VjLVVnbl9yUFQ3dENIWWQ1cmVoYk81eG1TOW0xNm9obTNCeXBFRWc5S0hvbFRaZU1PYXl3SzV1OFVzY09pZ0ZwU1g5UWZ5VG5IdjYwT01VRGd4?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOWHdyaTR6UHR5eGRFV0Q4TUpyNVhFYUk2UERYTk5DejhjWGc4VThxZEZpT2dPNUhTWGRxTGtkMG9fdUh3X2lRNEZFVFhGd1hucXYxNEd2QkZ0RWNQUVl3WWxpV3I0MnVFYm5uUy1TYnNNV3ZHaHB4RVJNMkJ4ek5tOERvVmNNWE1mUFBHY0t5MWdTQlRFdi1NdkFR?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNTW9BZ2VxQzRNZW5Eclg3WjhLVGNESHZJY0FVVGZGU2pZOGhxR1FyRllnS09iUm5kODRrdTlEM3JORlM1ZUFyWnhFdHUyUUtJbndLY1YzSGhuZ3JZb0N4Sm5QYzhoVlRHM0l3bG1RVjIxSUdvTEtXNlo0YzlCeno2SXQ1YVpkLXFGTklYZ0Y2MTRMVUVwWUZ5MGdDUFVTQQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNbXRVWko5cWxrN3E0Z1dqS01LVVh6bExkYnR6blJ5T0NPM2NOZVJsMkdiaGlISG0xbGhUTUktcEJUMktRcERYcmY0MGNKVXp1aUpkS3puY0FJS3d6Um9VNVkwUXlDd1FmeE4yRXZkVUZ4T1JEOHlJNGtnbHlOWDBjWEpWdDNpOTczeTVFd1NCSmR5MkE0NEM0SG1R?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNWDdCdlc2d25FWnNMenA3NFk5eDBTTldKOEg5R3BaYkRWMjdXWWFvYzlZclk4OTV5TmgxQ1hReTNWd2RwY2pmcXVzS3YtNncwQS1ERXk1a2x6dEVmMnJkSy1yOTd2dzA0TkYzUFZYX2VOZ1ZnTkJIUnEzTVd5S2hLcWNGeE80ZE5HMHBxQ3R5N2J0RnJTUTNyRA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
