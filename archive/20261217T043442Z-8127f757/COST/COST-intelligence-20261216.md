# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:56:23.335193+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 7, 'ai': 6, 'unknown': 9})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 9 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 40.91%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1013.5100 |
| Return 1D (%) | 0.1680 |
| Return 1W (%) | -6.2650 |
| Return 1M (%) | -6.4430 |
| Return YTD (%) | 21.5446 |
| Return 1Y (%) | 21.8200 |
| Annualized volatility (%) | 20.2632 |
| Beta vs SPY | -0.1265 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.0792 |
| Downside deviation (rf=0, %) | 13.4994 |
| Sortino (rf=0) | 1.6200 |
| Historical VaR 95% (1D, %) | 2.0425 |
| Historical ES 95% (1D, %) | 2.6503 |
| Correlation vs SPY | -0.0968 |
| Tracking error vs SPY (%) | 26.6715 |
| P/E (trailing) | 48.82 |
| P/B | 12.55 |
| EV/EBITDA | 29.59 |
| Revenue growth (%) | 12.60 |
| Forward P/E (estimate) | 40.45 |
| Gross margin (%) | 12.73 |
| Operating margin (%) | 3.84 |
| Return on equity (%) | 35.96 |
| Free cash flow yield (%) | 4.42 |
| MA50 | 1022.8450 |
| Close vs MA50 (%) | -0.9126 |
| MA200 | 958.8602 |
| Close vs MA200 (%) | 5.6995 |
| RSI (14, Wilder) | 36.7775 |
| MACD (12,26) | 1.5036 |
| MACD signal (9) | 14.7778 |
| MACD histogram | -13.2742 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1013.5100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.1680 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -6.2650 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.4430 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 21.5446 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 21.8200 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.2632 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.4994 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6200 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0425 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6503 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0968 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.6715 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1265 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0792 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 40.4472 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.7300 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.8410 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 35.9580 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.4246 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 48.8203 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 36.7775 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -13.2742 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.9126 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 5.6995 -> Clearly above the moving-average trend level.

## TAILWINDS

### Costco (COST) Stock Cools As Q1 Results Meet Tariff And Valuation Risks
- Summary: Q1 earnings met expectations but tariff and valuation risks temper enthusiasm.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOS1ZjdkdVeHpmemlhcDRFdmtOdl90TEg1Ymk5OWZXampnVmdNQXJmbTdRb3h3Q25qOUxqQ3NybU5Hbmp5Zk5takFtRTduWlEzLVRwQ2JjV0hFUDV4ZXN4WkNpMWJzQzFDSzhURE4xMmZvY0Nfc2hzTE94eTNEalIwWEhtWTVkUENjaEJyOVBTUTI0MVRsN0E?oc=5>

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

## CATALYSTS

### Costco Stock Faces Reality Check After Worst Week Since May – Here’s What Analysts See Ahead
- Summary: Costco Stock Faces Reality Check After Worst Week Since May – Here’s What Analysts See Ahead
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5gFBVV95cUxPeUpGVndXY3FIbHBhU0syNVUtWTBfcktjcV8xTUM4Ym43UE9FTl9xWVdwNndKbllTRTN0cWR4WTI0aWRMdjAzeGozVkNyaXhydnRsSDZnY3A0M3lZMjRoQWdHWjZBX3l2d2c5MEtCbldfM2FiZEdaaXlWQW1UTHl2TjJic1NicngwVWtCZFEtb2FuTjlMUHdBNUxOM2sxTFR5bThzZnFhaURNa09pMEFnb0k4YTFLS3VadWEwZm9GcGIwLWEyMl9jSmY2SGx3MXV0OGhSYlJVSkMtRTExTmFDLXNYMXZHdw?oc=5>

### Costco Remains A Favorite Dividend Growth Stock, Still A Sell At 46x Earnings (COST)
- Summary: Costco Remains A Favorite Dividend Growth Stock, Still A Sell At 46x Earnings (COST)
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPT05GeTZTTTVxN3pXZjdJSlZWSnhkTFYwcGN4ZVI2VFlxV3dMdGlSc3FJM3NrVFFPWXlOc0RhLWtBQmlVMGNscFBPbVNBc0hPeko2Uk9jME9lV2JiTmp1dUlaQnpwY21ERmlMYVJldmp6WjdVZG1HeFJNOXZnanozZjc5VFp3a1ZDLTNxTjRWdWk4ZThCMXBZc2c3UExyYlNLcjZMTWJCc25jX0E?oc=5>

### Costco (COST) Stock Sees Modest Fair Value Lift After Strong Q3 Sales Update
- Summary: Costco (COST) Stock Sees Modest Fair Value Lift After Strong Q3 Sales Update
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOWHdyaTR6UHR5eGRFV0Q4TUpyNVhFYUk2UERYTk5DejhjWGc4VThxZEZpT2dPNUhTWGRxTGtkMG9fdUh3X2lRNEZFVFhGd1hucXYxNEd2QkZ0RWNQUVl3WWxpV3I0MnVFYm5uUy1TYnNNV3ZHaHB4RVJNMkJ4ek5tOERvVmNNWE1mUFBHY0t5MWdTQlRFdi1NdkFR?oc=5>

### Costco Keeps Paying Special Dividends Instead of Splitting Its Stock. Will That Change in 2027?
- Summary: Costco Keeps Paying Special Dividends Instead of Splitting Its Stock. Will That Change in 2027?
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxPLUMzdXV1aFFGdVV6UlZieXFSMVJ3UzljZG1nZTUtVWFiRGI2MFN1TnZEUXYzblBrLXppaVhubHQ4NmUtX3VVTVZkVnMwanhCclNqdnE1TU1QVFgwRFJ6M0FuVndiS2M3VU1wSmNSWDFYTGp6cF8xU0JuSlVlSVV6YUpNdkFJakp6Z2xXZ3lXYWNJLTVZcjE4RDkzaFZRSEJaWVpEYnVXMG1ZZXBNNUZ3WlZ0RmFKTkhZVVRoclM3TEk5SmhZTUZCa1luU3pOTi1pRm5Z?oc=5>

### Costco Is Outlining a New Growth Plan. What That Means for COST Stock Investors Here.
- Summary: Details Costco’s new growth strategy and its potential benefits for shareholders.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQZzVyckkwUzdaUFF1eDUxOHpEY0wyRllrdHNIakZZQkJIWF9DT3c3eGVpXzNRRDFlWFhCZndTTHlnZWVDbEdTdDlxX3dSWnZPS2Q2a3JCVlJIY2Z4OG5XdmtnTDVPbDI5WC12UGF2MEltYy1JaU4zU1cyVzBBSzdlNkV6Y0lJcDlTUUpJXzF4WEhOMm1PNVJkWnVUejltQ1N1UWptZExyWDg2R1N1cWNIMG9ubVJ6eDg0cGdwUFhyZlczMUlpUVE?oc=5>

### Costco (COST) Members Keep Renewing. Is the Stock Worth Its Premium Price?
- Summary: Examines member renewal rates and their implications for Costco’s stock valuation.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOT0tCV1JkWnY2ZGdfYWNSenF6V29BRjFRLVN1a3hjQ2NteEJoaVU0RjFqaWpDVy1QeF92bGFuLTdNQl9oMUhpdDR4VHlZcF9QYmp6UUF2OXlDX0NwTnNNUHdxRUFCN085VEg5ZVRxTUJEU2hIVWxITGR5SURTRGxFSmJ6X0s3N2dYU3AxN24wRURUN1k3Qi1uY3pmeTBGR0U?oc=5>

### Is Costco (COST)’s Premium Price Tag Still Worth Paying?
- Summary: Questions the value of Costco’s premium pricing strategy and its impact on investor perception.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNSFlzZDh3d3ZHNC04UFlONVZsOUFqS1BFVW9MUVdGbW9HYUpLWDNzNm5GcVlEbGp2c2hVcXVPam5SWEtHM0Ftd2NyYzdiazRodVFUbk5hejAwWWpzLVdFVlBkY0stcFJzVk9kRHZDN280MlF0aXpReUd6LUFCdkZVeUc4T09NX09Gc1hSbkFBVGtFYjkteDNMN3VR?oc=5>

### Costco's $30 Dividend Is Paid—Now Investors May Get a Better Entry Point
- Summary: Costco paid a $30 dividend, potentially offering a favorable entry point for investors.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNWDdCdlc2d25FWnNMenA3NFk5eDBTTldKOEg5R3BaYkRWMjdXWWFvYzlZclk4OTV5TmgxQ1hReTNWd2RwY2pmcXVzS3YtNncwQS1ERXk1a2x6dEVmMnJkSy1yOTd2dzA0TkYzUFZYX2VOZ1ZnTkJIUnEzTVd5S2hLcWNGeE80ZE5HMHBxQ3R5N2J0RnJTUTNyRA?oc=5>

### Costco Wholesale Corporation (COST) Stock Forecasts
- Summary: Forecasts for Costco stock performance, indicating analyst expectations for future price movements.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxOVkhicUY1bDhFOUJCTEFNMjlHNkp6S2JwbXJ2MS10SjFkYl95V1ZqblBJUVB2LTRyY1BwaVRwTm84dE5lUHBpeHhRY2tGWWx0c0ljUGxjdWZBYW1mdmliZmdtMVZfZXkyZU5SOHI0bFpMeDF4d2JkWW1yUXRWam9QcXlTTVVpd3ph?oc=5>

## RISKS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **COST** | **48.82** | **12.55** | **29.59** | **12.60** | **449,796,734,976.00 USD** | **21.82** |
| WMT | 43.27 | 9.66 | 22.27 | 5.20 | 945,702,895,616.00 USD | 4.34 |
| TGT | 15.49 | 4.00 | 9.94 | 7.10 | 73,511,739,392.00 USD | 72.02 |
| BJ | 19.31 | 5.03 | 14.41 | 17.50 | 12,119,768,064.00 USD | 2.52 |

Peers fetched as_of: 2026-12-16; COST reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-10
- Next expected earnings: 2027-03-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-16
- Revenue (latest available single quarter): 69,597,000,000.00 USD; period 2025-11-24/2026-02-15; fiscal year/reporting period 2026/Q2
- Net income (latest available single quarter): 2,514,000,000.00 USD; period 2026-08-31/2026-11-22; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/909832/000090983226000185/cost-20261122.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilgFBVV95cUxOS1ZjdkdVeHpmemlhcDRFdmtOdl90TEg1Ymk5OWZXampnVmdNQXJmbTdRb3h3Q25qOUxqQ3NybU5Hbmp5Zk5takFtRTduWlEzLVRwQ2JjV0hFUDV4ZXN4WkNpMWJzQzFDSzhURE4xMmZvY0Nfc2hzTE94eTNEalIwWEhtWTVkUENjaEJyOVBTUTI0MVRsN0E?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNRHhQRjM2OFp2NjFsbl9GdnBtOHdJWThaak5EMXRPWjZSaGYyNlptVGxBNkJTWlpkTlpBM2t0OXEzZ1RfdldacnR3WTlqeGdrdTBpVnBKV095M292ai1TdFlwZzBYSmZrc1VEdy15THRDYkY5eV8wYjRmYXBQVWV6dlNWN0NocDktLXNheG1EazBjc3oy?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE9yNWFpbGc3OWo1ZGFJUmwydkFUUzNMR1pBZnRydXUwQUJmR2hvY1JXRkwxTGd6RGk5YXpiQWtRX0dTUHB4eW95QWlQUEpmTnlDcXVUUnM5TDZMdHc4OC1wVExtUTNjd1oyUjN6blVFS0stbTdLaGVzdnpn?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPUTZ2S2VlM0x2YjB0dEt2YjVXeVJvREVTcUt0cEVOLXFZcm81OXVTemotakxsSjJpdmx5VjlBOUxTUnlLVkRiX3NuZXRzYlhERDZLX0Zfa1dwY0N1Wk1BTFE0bFNiS2ViaXYxQXFtcHQtRWxTT2p2SXdiUHd2WnVMeFdLYURXeTdNUGJ4WVBlTV92SEhoeGtpZkZxLVdKWU0?oc=5
- https://news.google.com/rss/articles/CBMi5gFBVV95cUxPeUpGVndXY3FIbHBhU0syNVUtWTBfcktjcV8xTUM4Ym43UE9FTl9xWVdwNndKbllTRTN0cWR4WTI0aWRMdjAzeGozVkNyaXhydnRsSDZnY3A0M3lZMjRoQWdHWjZBX3l2d2c5MEtCbldfM2FiZEdaaXlWQW1UTHl2TjJic1NicngwVWtCZFEtb2FuTjlMUHdBNUxOM2sxTFR5bThzZnFhaURNa09pMEFnb0k4YTFLS3VadWEwZm9GcGIwLWEyMl9jSmY2SGx3MXV0OGhSYlJVSkMtRTExTmFDLXNYMXZHdw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQek1rWWhPX0ZUeDloZDRlaXFMRXNxTjU5UzRRdW5ZTXl1N05KNW1CNHZHbzNxbjlLQUtPVmIySkIzMjViRTVMYmNpWjV0Q3Z0NVc4ZUxZX19UMDhQeFVDVl9QSGNYbGQwN2xOZjdwRVFYQ1NyME9VcndOd2JYT0E4T29oUlY1bjJ3QmR4ZnYwWmwyU29mejNici1odVBNQQ?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPT05GeTZTTTVxN3pXZjdJSlZWSnhkTFYwcGN4ZVI2VFlxV3dMdGlSc3FJM3NrVFFPWXlOc0RhLWtBQmlVMGNscFBPbVNBc0hPeko2Uk9jME9lV2JiTmp1dUlaQnpwY21ERmlMYVJldmp6WjdVZG1HeFJNOXZnanozZjc5VFp3a1ZDLTNxTjRWdWk4ZThCMXBZc2c3UExyYlNLcjZMTWJCc25jX0E?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOWHdyaTR6UHR5eGRFV0Q4TUpyNVhFYUk2UERYTk5DejhjWGc4VThxZEZpT2dPNUhTWGRxTGtkMG9fdUh3X2lRNEZFVFhGd1hucXYxNEd2QkZ0RWNQUVl3WWxpV3I0MnVFYm5uUy1TYnNNV3ZHaHB4RVJNMkJ4ek5tOERvVmNNWE1mUFBHY0t5MWdTQlRFdi1NdkFR?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxPLUMzdXV1aFFGdVV6UlZieXFSMVJ3UzljZG1nZTUtVWFiRGI2MFN1TnZEUXYzblBrLXppaVhubHQ4NmUtX3VVTVZkVnMwanhCclNqdnE1TU1QVFgwRFJ6M0FuVndiS2M3VU1wSmNSWDFYTGp6cF8xU0JuSlVlSVV6YUpNdkFJakp6Z2xXZ3lXYWNJLTVZcjE4RDkzaFZRSEJaWVpEYnVXMG1ZZXBNNUZ3WlZ0RmFKTkhZVVRoclM3TEk5SmhZTUZCa1luU3pOTi1pRm5Z?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQZzVyckkwUzdaUFF1eDUxOHpEY0wyRllrdHNIakZZQkJIWF9DT3c3eGVpXzNRRDFlWFhCZndTTHlnZWVDbEdTdDlxX3dSWnZPS2Q2a3JCVlJIY2Z4OG5XdmtnTDVPbDI5WC12UGF2MEltYy1JaU4zU1cyVzBBSzdlNkV6Y0lJcDlTUUpJXzF4WEhOMm1PNVJkWnVUejltQ1N1UWptZExyWDg2R1N1cWNIMG9ubVJ6eDg0cGdwUFhyZlczMUlpUVE?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOT0tCV1JkWnY2ZGdfYWNSenF6V29BRjFRLVN1a3hjQ2NteEJoaVU0RjFqaWpDVy1QeF92bGFuLTdNQl9oMUhpdDR4VHlZcF9QYmp6UUF2OXlDX0NwTnNNUHdxRUFCN085VEg5ZVRxTUJEU2hIVWxITGR5SURTRGxFSmJ6X0s3N2dYU3AxN24wRURUN1k3Qi1uY3pmeTBGR0U?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNSFlzZDh3d3ZHNC04UFlONVZsOUFqS1BFVW9MUVdGbW9HYUpLWDNzNm5GcVlEbGp2c2hVcXVPam5SWEtHM0Ftd2NyYzdiazRodVFUbk5hejAwWWpzLVdFVlBkY0stcFJzVk9kRHZDN280MlF0aXpReUd6LUFCdkZVeUc4T09NX09Gc1hSbkFBVGtFYjkteDNMN3VR?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNWDdCdlc2d25FWnNMenA3NFk5eDBTTldKOEg5R3BaYkRWMjdXWWFvYzlZclk4OTV5TmgxQ1hReTNWd2RwY2pmcXVzS3YtNncwQS1ERXk1a2x6dEVmMnJkSy1yOTd2dzA0TkYzUFZYX2VOZ1ZnTkJIUnEzTVd5S2hLcWNGeE80ZE5HMHBxQ3R5N2J0RnJTUTNyRA?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxOVkhicUY1bDhFOUJCTEFNMjlHNkp6S2JwbXJ2MS10SjFkYl95V1ZqblBJUVB2LTRyY1BwaVRwTm84dE5lUHBpeHhRY2tGWWx0c0ljUGxjdWZBYW1mdmliZmdtMVZfZXkyZU5SOHI0bFpMeDF4d2JkWW1yUXRWam9QcXlTTVVpd3ph?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
