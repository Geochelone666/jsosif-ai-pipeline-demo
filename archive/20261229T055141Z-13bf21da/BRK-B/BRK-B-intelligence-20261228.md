# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T06:04:11.936496+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 1, 'ai': 13, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 2}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 7 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 52.38%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 589.1900 |
| Return 1D (%) | 0.2297 |
| Return 1W (%) | 1.9819 |
| Return 1M (%) | 1.4463 |
| Return YTD (%) | 17.2168 |
| Return 1Y (%) | 18.2400 |
| Annualized volatility (%) | 15.1551 |
| Beta vs SPY | 0.1238 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 1.1537 |
| Downside deviation (rf=0, %) | 10.1175 |
| Sortino (rf=0) | 1.7281 |
| Historical VaR 95% (1D, %) | 1.4033 |
| Historical ES 95% (1D, %) | 2.0253 |
| Correlation vs SPY | 0.1297 |
| Tracking error vs SPY (%) | 20.4811 |
| P/E (trailing) | 16.49 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 25.82 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.19 |
| MA50 | 567.8034 |
| Close vs MA50 (%) | 3.7666 |
| MA200 | 511.8848 |
| Close vs MA200 (%) | 15.1021 |
| RSI (14, Wilder) | 65.0149 |
| MACD (12,26) | 4.6170 |
| MACD signal (9) | 2.7918 |
| MACD histogram | 1.8251 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 589.1900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.2297 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.9819 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.4463 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 17.2168 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 18.2400 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1551 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.1175 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.7281 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4033 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0253 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1297 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.4811 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1238 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1537 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.8228 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.1921 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.4901 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 65.0149 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.8251 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.7666 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 15.1021 -> Clearly above the moving-average trend level.

## TAILWINDS

### Greg Abel’s First Year Running Berkshire Hathaway Has Turned $1,000 Into More Than $1,100, Well Ahead of the S&P 500
- Summary: Abel’s first year outperformed the S&P 500, boosting Berkshire’s value.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOSTVoM0tscVhnMGZKMTc0cVFHajhWbU15Um9UN1gyLVlvT1BsRm01V093WGhXYjgwNmtYNFpIU0c3RlU5NzhfeFhTU2N2VUFnUUZhVFBPTEM2anMtcFlDNWQtZkVNRVNEdlNYcmNXYzE2VDZEazhfSk9IMTBraTgxcGNmYm1SaElsRWc3dlI4aWpiS0ZUOUZnRENrZDRpM1k?oc=5>

### Greg Abel Bought About $14 Billion of Berkshire Near $500 a Share. Under $500 Is “a Completely Different Conversation”
- Summary: Abel’s large purchase signals confidence in Berkshire’s valuation.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPby1tR0FmNkZXWFNZWEdFR1hmVjduV1ZTTVlYdVBETU9HcWZKbGh0dmtLYUdtcmc2blpDVFpjaE5pSGFyUVY1QjZRT0JaQko3aEgtenprREFVcXVMUFZMWGlrVWRLYkIyRGU4bXowb2g2OTUtR1IwY0M4NlQ2d2E0Qlo4alE5VVJGTGZ3N1RPaG9YMWR5VHBv?oc=5>

### Berkshire Hathaway Owns 35 Stocks. Only 1 Is a Big Bet on Artificial Intelligence (AI)
- Summary: Berkshire’s portfolio includes 35 stocks, with a single significant AI investment.
- Date: 2026-12-26 | Impact: low | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOVXpZZEZDNlA0ZDJnMF9neFU5c1FZOVJOMWhyZ3lvUUUwWU5VaHJRWHNKOTFlejBKVm91MW1nSXkyMVoyVkRkanNWLUZQSnJpNzVxLUl0NTlGZ1ZZRkFQb3kyRnBwZ0dxMDlIMjM5LVBoQjBKTHhwWU8zcnRpVWVzUExYejNfdmxfbUU2Ni02RFNtWFMxQ3ViTW1QU0o3VmdQNURSTW9TYVhfX0ZETkRtYzRaS2pZWnZvQVpuQVd0U1VNRVVJ?oc=5>

### Berkshire Hathaway (BRK.B) Stock Still Looks Undervalued Following Its 96% Run
- Summary: Berkshire Hathaway remains undervalued after a 96% price increase, suggesting potential upside.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNZ3VwMnhxT2dBeFlXdjk0aTE0RXZ0UTF4dTVaSTM3dVcyUTNMNUkwUjRveXQ2c0ZLR2JCcUhmY3BNcmxQUEJSQl9uUlh4aWM5RjgtZjkxaWdXcm1rQjUzUjF4WWc3bTlHb3V6LTNYNUdYcjc2ZVRyZmctd2U1ZkROM0MtZ2JiRGlvM0ZjN0ZaNVlpSE9wRTNEd3djOA?oc=5>

### Berkshire Hathaway Inc. (BRK.B) is Attracting Investor Attention: Here is What You Should Know
- Summary: Berkshire Hathaway is drawing investor interest due to its strong fundamentals and Buffett’s reputation.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQZmhXb3RmT0tuRHRvUXhSTks4QW1kNkhZRW01amVRZ0Z2WGtieVI2WXA3elNaWWtpN25PNG9EcHlXbTNqV1BnRUpGTHMzbk5OQkl0Y2RuNHoxa3psRElfaFhSUHNtc3pXVXpMcC1oOXRpLXgzdTl6OWZrUlBtWE1nVUpVdzVBS1dFYXQyU1JPWkNQU3FqVGtIZw?oc=5>

### Berkshire Hathaway Will Crush the S&P 500 This Year—Warren Buffett’s 4 Favorite Dividend Stocks Will Help
- Summary: Berkshire’s dividend strategy positions it to outperform the S&P 500 this year.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQS0d2NXN1UEtVMGtKdkQyWTR1NElwZGRkNjBZY3hnd2ZRYnpmZDdEb0dqVER1RGhWcFBnQ0hESjJfZEZhbE5UVV85Z2NqNlEyUmUxQWdZakZ4elN1MHB5RXJJeGZMTEN4QVdMT0hzb1FRdE1JWnpRNUtBUC1pZ2l3Mm5nTVlYbVpNTE5BaERNZTRSeUMxZm9ITzNGVQ?oc=5>

### Berkshire Hathaway Is Closing Out the Year Near an All-Time High. Here’s What Could Power the Stock in 2027.
- Summary: Year-end rally suggests strong future momentum for Berkshire stock.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQSDBsaW1ORmszdXM0S3g3cWxfa2xWOWpjUkszemlUYUFocmc5T3hRZHhqVU5MQXlIUkN2OW5ILXNqQ3VGOGhoRFFpTl9RbjZOZWpjSW93VU56dGpxcDIzSnk3SnZwMTZyYU5zZ1VQMldrRW9mZEw1Nk1PVnBnd0dhXzhBYzc5N2UwdzVlUnBQTG5KcXZ1LUVSMWJOeTc4RTl2NUcw?oc=5>

### Warren Buffett’s Successor Added 5 New Stocks to Berkshire Hathaway in 2026, Here’s How They Performed
- Summary: New holdings by Buffett’s successor show potential growth drivers for Berkshire.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi9wFBVV95cUxORUNGSmhSZ3BaTEZGQlY2Mjd5RHVBZ09PYWdhWUlIOGFIRWtFTk9NVzc1SV92LUtvZndETVJqVWZvYlJ5QUJiT1ROQ19OcmxlbHBPRTF0TzdueXk0QnRpcEFId2drQkF5alR0NHFfcTByLTlMaXUtQUl2ZHlCMlZQZF9yelBJMXJRNjRKdnQ1QmtnZDJFV3ppOXg5Wkt4UFZVY292bGVaVDBuLUJuWkpxU3VnVUlJUTVMTlVCSGFDa29FNERzOFB2SUo4S3g3b1F1T0I1TVh3bk4taW9HRWVTeTNTWEJTZGhXN1hyX1B0dnFDQVBLQnV3?oc=5>

## HEADWINDS

### Berkshire Hathaway (BRK.B) Is in Safe Hands After Buffett, but I’d Wait for a Better Price
- Summary: Cautious stance to wait for a lower price before buying.
- Date: 2026-12-27 | Impact: low | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOYW9Kb2pZSlRPRDhUNjd5U0g0WTZHNG9BUG5hUU9Wak15T3NDSGdvYVFnd2tEWHUyNlRJeXY1S3djUkxWM1FPWk52WWJGWlY4Q21OSl93Z0VMVTJMV3RxdVFKVUktTE9ueVZUck5WbUN5WXBmRm1JelRCWkE2b1Qzbndpa1JUZXNCd2t1TmRXYlFHTjdfQXh3N2xCd2FiQ21YQXF6bENjVUdjTVhnNGZkQ3pMdVRNbjdickN0VVl0U3p5QQ?oc=5>

### Wall Street Hates Berkshire Hathaway. Is the Warren Buffett Premium Completely Gone?
- Summary: Market skepticism may erode Berkshire’s premium valuation.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPdGhvLXNJejJhZkI1Y0t1RXZlUG5FSUozT2xnWU96aEQzcHVPd3FZckFYYmt5WlhFUmxVTXE0NnlJMV8xRXV5MnJWbDF4SnRQMG1LdEU1ZE1JN0hjWEY3MVNGMnlsNjJMYkJyblNiWjhLeGI3cE1OUFd0dDI4VEFOQXFQendVMzMyUGh3WC1pVFZpZHlIa3AtRS1PS2E3UTNRaTRoY2d6YzZNMlAyUDFPbUJNWW5fRTJSNVdZUmJZRnBLN3Ri?oc=5>

## CATALYSTS

### Berkshire Hathaway's 9 Core Stock Holdings Paid It $2.5 Billion in Dividends Last Year, a 10% Yield on What It Bought Them For
- Summary: Berkshire Hathaway's 9 Core Stock Holdings Paid It $2.5 Billion in Dividends Last Year, a 10% Yield on What It Bought Them For
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNUjhzY01FMVNGY2NIZjI1bWZGMXVNMEZXa0tLUzA2dVdjUHk2M3dBekRqcEo1RlRwQWxkY294d1c0UGQtSWhJMXlncy0wd2RuS0JIR3E4cmtvbnhUdTVmREUxUUQ1aEpUVkxPMndxVEJWWG1YcjdOQWhrMWozVmxLWTVkV3hHaldWSHkzbG0tN3ROcEJrUmRGWFhOdEh2dw?oc=5>

### Warren Buffett’s successor sends a $357 billion signal
- Summary: Signal indicates significant capital deployment by Berkshire’s leadership.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPU0dVbVl3d0ZyaktBUm8zLTRhakVFWmpXZmxtd3o1V2ZwdFlOSXhFak9nN2ozTHBpUUN3WDgxRlJha3VHdC1nSkJ2U0dPcW41ZUZRSE9RZWNrS2xJRDRUdGFfV0wySnhZX08tZE4yakVHcDFBb3ZZa1VwemZHUllmM0ZEOUJobGJtU2ZOVUxJN2FJQQ?oc=5>

### Billionaire Warren Buffett’s Berkshire Sold 4 Million Shares of One Retail Giant While Buying More of Another
- Summary: Berkshire sold 4M shares of a retail giant and increased holdings in another company, signaling strategic portfolio adjustments.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOVHlCTVlKUGtUSk9ZQnRaLVI0NjhQNTJoWmp2SVBweVUwSEFjVTJhdEV5VmhNWm04T2l0U2ZYNWt0UnpkbVJ3V0t6Z3QxcEJUMGpCNzhFaXRiTGstXzJObmVwRkxEVzRTSHNrOEd6X3ZPVHB4SFpfQS1ydHRzTnhfYi1mMnIzWEtqR1lqaFh5LXFSdW9HWmRRQ2ZxdDNCNDJ1VS04VDl5cHpWZw?oc=5>

### Does Greg Abel Know Something Wall Street Doesn’t? Berkshire Hathaway’s Buying a Stock Just 13% of Analysts Rate a Buy.
- Summary: Berkshire is acquiring a new stock, a potential strategic investment.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQb2tsWU9nLVJXMVA3RFFaelRWZV9ZT285MHgtTUFiR0labWpoSllFd2p2UHNwZmg2TnI1OEplWWZVZXdSX0s2clBSRE80ald3V2F1UGhFZmd2dXU2b1g2WnVBekRkSnFDNmlKd0pDYnI3alhtQ3RpWW5KME5WSjh2S05QRXlDQl9yR1VrSE5wX2I2ODZLR0ZyMnJR?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.49** | **0.00** | **-2.04** | **11.20** | **1,251,745,464,320.00 USD** | **18.24** |
| MKL | 13.44 | 1.25 | 7.70 | -11.20 | 23,077,056,512.00 USD | -13.50 |
| FFH.TO | 11.34 | 1.57 | 9.47 | 1.90 | 61,760,151,552.00 CAD | 16.13 |
| L | 14.68 | 1.18 | 8.38 | 1.90 | 21,490,475,008.00 USD | 0.11 |

Peers fetched as_of: 2026-12-28; BRK-B reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-28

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

- https://news.google.com/rss/articles/CBMinwFBVV95cUxOSTVoM0tscVhnMGZKMTc0cVFHajhWbU15Um9UN1gyLVlvT1BsRm01V093WGhXYjgwNmtYNFpIU0c3RlU5NzhfeFhTU2N2VUFnUUZhVFBPTEM2anMtcFlDNWQtZkVNRVNEdlNYcmNXYzE2VDZEazhfSk9IMTBraTgxcGNmYm1SaElsRWc3dlI4aWpiS0ZUOUZnRENrZDRpM1k?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPby1tR0FmNkZXWFNZWEdFR1hmVjduV1ZTTVlYdVBETU9HcWZKbGh0dmtLYUdtcmc2blpDVFpjaE5pSGFyUVY1QjZRT0JaQko3aEgtenprREFVcXVMUFZMWGlrVWRLYkIyRGU4bXowb2g2OTUtR1IwY0M4NlQ2d2E0Qlo4alE5VVJGTGZ3N1RPaG9YMWR5VHBv?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxOVXpZZEZDNlA0ZDJnMF9neFU5c1FZOVJOMWhyZ3lvUUUwWU5VaHJRWHNKOTFlejBKVm91MW1nSXkyMVoyVkRkanNWLUZQSnJpNzVxLUl0NTlGZ1ZZRkFQb3kyRnBwZ0dxMDlIMjM5LVBoQjBKTHhwWU8zcnRpVWVzUExYejNfdmxfbUU2Ni02RFNtWFMxQ3ViTW1QU0o3VmdQNURSTW9TYVhfX0ZETkRtYzRaS2pZWnZvQVpuQVd0U1VNRVVJ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNZ3VwMnhxT2dBeFlXdjk0aTE0RXZ0UTF4dTVaSTM3dVcyUTNMNUkwUjRveXQ2c0ZLR2JCcUhmY3BNcmxQUEJSQl9uUlh4aWM5RjgtZjkxaWdXcm1rQjUzUjF4WWc3bTlHb3V6LTNYNUdYcjc2ZVRyZmctd2U1ZkROM0MtZ2JiRGlvM0ZjN0ZaNVlpSE9wRTNEd3djOA?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQZmhXb3RmT0tuRHRvUXhSTks4QW1kNkhZRW01amVRZ0Z2WGtieVI2WXA3elNaWWtpN25PNG9EcHlXbTNqV1BnRUpGTHMzbk5OQkl0Y2RuNHoxa3psRElfaFhSUHNtc3pXVXpMcC1oOXRpLXgzdTl6OWZrUlBtWE1nVUpVdzVBS1dFYXQyU1JPWkNQU3FqVGtIZw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQS0d2NXN1UEtVMGtKdkQyWTR1NElwZGRkNjBZY3hnd2ZRYnpmZDdEb0dqVER1RGhWcFBnQ0hESjJfZEZhbE5UVV85Z2NqNlEyUmUxQWdZakZ4elN1MHB5RXJJeGZMTEN4QVdMT0hzb1FRdE1JWnpRNUtBUC1pZ2l3Mm5nTVlYbVpNTE5BaERNZTRSeUMxZm9ITzNGVQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQSDBsaW1ORmszdXM0S3g3cWxfa2xWOWpjUkszemlUYUFocmc5T3hRZHhqVU5MQXlIUkN2OW5ILXNqQ3VGOGhoRFFpTl9RbjZOZWpjSW93VU56dGpxcDIzSnk3SnZwMTZyYU5zZ1VQMldrRW9mZEw1Nk1PVnBnd0dhXzhBYzc5N2UwdzVlUnBQTG5KcXZ1LUVSMWJOeTc4RTl2NUcw?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxQNTJLLTR4RTQwLWU4eWN6VW5xVDFIQWQ5Q3ZDSXFDV0ljTWEwejVSMGpPUk9zR085QlpsanRrU0ttcjhxQ0xPY2N2WGlqNm9BcVlVS0UtNWJiTWRKTVJFekJCaUs5Mmg2akNuZUhHazYzbF9uaTdmaldZTWFoMUt2N1JpTUdiUmllTUU4V1luUUZaUTc1TE5UbVQ2UmxLN2h0SFQzVzl4UEtJaTA5VXhldmpuVlo5X0xHSHN5QlMzYVRVbm4yeW9wQzk1dXlQWmMxdmZsT0k4aFlIejROUEhxUlQ4MA?oc=5
- https://news.google.com/rss/articles/CBMi9wFBVV95cUxORUNGSmhSZ3BaTEZGQlY2Mjd5RHVBZ09PYWdhWUlIOGFIRWtFTk9NVzc1SV92LUtvZndETVJqVWZvYlJ5QUJiT1ROQ19OcmxlbHBPRTF0TzdueXk0QnRpcEFId2drQkF5alR0NHFfcTByLTlMaXUtQUl2ZHlCMlZQZF9yelBJMXJRNjRKdnQ1QmtnZDJFV3ppOXg5Wkt4UFZVY292bGVaVDBuLUJuWkpxU3VnVUlJUTVMTlVCSGFDa29FNERzOFB2SUo4S3g3b1F1T0I1TVh3bk4taW9HRWVTeTNTWEJTZGhXN1hyX1B0dnFDQVBLQnV3?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOYW9Kb2pZSlRPRDhUNjd5U0g0WTZHNG9BUG5hUU9Wak15T3NDSGdvYVFnd2tEWHUyNlRJeXY1S3djUkxWM1FPWk52WWJGWlY4Q21OSl93Z0VMVTJMV3RxdVFKVUktTE9ueVZUck5WbUN5WXBmRm1JelRCWkE2b1Qzbndpa1JUZXNCd2t1TmRXYlFHTjdfQXh3N2xCd2FiQ21YQXF6bENjVUdjTVhnNGZkQ3pMdVRNbjdickN0VVl0U3p5QQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPdGhvLXNJejJhZkI1Y0t1RXZlUG5FSUozT2xnWU96aEQzcHVPd3FZckFYYmt5WlhFUmxVTXE0NnlJMV8xRXV5MnJWbDF4SnRQMG1LdEU1ZE1JN0hjWEY3MVNGMnlsNjJMYkJyblNiWjhLeGI3cE1OUFd0dDI4VEFOQXFQendVMzMyUGh3WC1pVFZpZHlIa3AtRS1PS2E3UTNRaTRoY2d6YzZNMlAyUDFPbUJNWW5fRTJSNVdZUmJZRnBLN3Ri?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPTzJ4WUtmZnpMSnYycldkcVB4ZTN4bTlPZ0F5Rl9CVmgwQjc1TWZZa2EzeXpLVS0xY3FpekdENEtDMklrTWsxU1dHRlk4N29ZZjdiaU1KVWhfUzhvemg5R05LWWFESjd3M2tLNkNpWGUyQkJDcnpocTFaUWM0clN2ck1Wdy0xUEstSFIwM2lZUlJVek1LNWpnWTQzLXdhUTR1bW84?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNUjhzY01FMVNGY2NIZjI1bWZGMXVNMEZXa0tLUzA2dVdjUHk2M3dBekRqcEo1RlRwQWxkY294d1c0UGQtSWhJMXlncy0wd2RuS0JIR3E4cmtvbnhUdTVmREUxUUQ1aEpUVkxPMndxVEJWWG1YcjdOQWhrMWozVmxLWTVkV3hHaldWSHkzbG0tN3ROcEJrUmRGWFhOdEh2dw?oc=5
- https://news.google.com/rss/articles/CBMi_gFBVV95cUxPbC1VYVZGbzVLdy1ROXdNblAxaFRsZjBhbnVucEdySVZVbjYyMU5zcUVVU051WmVBTl9UcUJmMmRkVmo0ektuLWhxR1JVdHp2Q0EwZVM3ejI0a0JfOTNDc2Z4VlpicXVqNFJwSFdjb01ZTDZlRkZXc3htZ2tmQm1LdldnM3NIYWlUVkFVVmVCNlh6ZmlKc1NkeE1FNmlTQ3RHQ2Y3VXJSbk9LZmYzcUJmZmZvSmtmdlRycjdyY21JT0tQOHpjQmVzeU5aWVU2NWNkRHB5cmNBQlMteVNuMWlTT3NUQ1pxVWtxd2kzR2l3eXNjQTVkX212Z1haX2haQQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPU0dVbVl3d0ZyaktBUm8zLTRhakVFWmpXZmxtd3o1V2ZwdFlOSXhFak9nN2ozTHBpUUN3WDgxRlJha3VHdC1nSkJ2U0dPcW41ZUZRSE9RZWNrS2xJRDRUdGFfV0wySnhZX08tZE4yakVHcDFBb3ZZa1VwemZHUllmM0ZEOUJobGJtU2ZOVUxJN2FJQQ?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOVHlCTVlKUGtUSk9ZQnRaLVI0NjhQNTJoWmp2SVBweVUwSEFjVTJhdEV5VmhNWm04T2l0U2ZYNWt0UnpkbVJ3V0t6Z3QxcEJUMGpCNzhFaXRiTGstXzJObmVwRkxEVzRTSHNrOEd6X3ZPVHB4SFpfQS1ydHRzTnhfYi1mMnIzWEtqR1lqaFh5LXFSdW9HWmRRQ2ZxdDNCNDJ1VS04VDl5cHpWZw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQb2tsWU9nLVJXMVA3RFFaelRWZV9ZT285MHgtTUFiR0labWpoSllFd2p2UHNwZmg2TnI1OEplWWZVZXdSX0s2clBSRE80ald3V2F1UGhFZmd2dXU2b1g2WnVBekRkSnFDNmlKd0pDYnI3alhtQ3RpWW5KME5WSjh2S05QRXlDQl9yR1VrSE5wX2I2ODZLR0ZyMnJR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
