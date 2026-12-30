# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T05:00:03.740894+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 1, 'ai': 12, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 8 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-12-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 590.8800 |
| Return 1D (%) | 0.2868 |
| Return 1W (%) | 1.1486 |
| Return 1M (%) | 1.7373 |
| Return YTD (%) | 17.5530 |
| Return 1Y (%) | 17.9284 |
| Annualized volatility (%) | 15.1263 |
| Beta vs SPY | 0.1234 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 1.1703 |
| Downside deviation (rf=0, %) | 10.0974 |
| Sortino (rf=0) | 1.7531 |
| Historical VaR 95% (1D, %) | 1.4020 |
| Historical ES 95% (1D, %) | 2.0253 |
| Correlation vs SPY | 0.1294 |
| Tracking error vs SPY (%) | 20.4480 |
| P/E (trailing) | 16.54 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 25.90 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.18 |
| MA50 | 568.9806 |
| Close vs MA50 (%) | 3.8489 |
| MA200 | 512.3891 |
| Close vs MA200 (%) | 15.3186 |
| RSI (14, Wilder) | 66.0805 |
| MACD (12,26) | 5.3025 |
| MACD signal (9) | 3.2940 |
| MACD histogram | 2.0085 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 590.8800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.2868 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.1486 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.7373 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 17.5530 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 17.9284 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1263 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.0974 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.7531 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4020 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0253 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1294 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.4480 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1234 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1703 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.8969 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.1801 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.5374 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 66.0805 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.0085 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.8489 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 15.3186 -> Clearly above the moving-average trend level.

## TAILWINDS

### Warren Buffett’s Successor Added 5 New Stocks to Berkshire Hathaway in 2026, Here’s How They Performed
- Summary: New holdings by Buffett’s successor show potential growth drivers for Berkshire.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi9wFBVV95cUxORUNGSmhSZ3BaTEZGQlY2Mjd5RHVBZ09PYWdhWUlIOGFIRWtFTk9NVzc1SV92LUtvZndETVJqVWZvYlJ5QUJiT1ROQ19OcmxlbHBPRTF0TzdueXk0QnRpcEFId2drQkF5alR0NHFfcTByLTlMaXUtQUl2ZHlCMlZQZF9yelBJMXJRNjRKdnQ1QmtnZDJFV3ppOXg5Wkt4UFZVY292bGVaVDBuLUJuWkpxU3VnVUlJUTVMTlVCSGFDa29FNERzOFB2SUo4S3g3b1F1T0I1TVh3bk4taW9HRWVTeTNTWEJTZGhXN1hyX1B0dnFDQVBLQnV3?oc=5>

### Greg Abel’s First Year Running Berkshire Hathaway Has Turned $1,000 Into More Than $1,100, Well Ahead of the S&P 500
- Summary: Abel’s first year outperformed the S&P 500, boosting Berkshire’s value.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOSTVoM0tscVhnMGZKMTc0cVFHajhWbU15Um9UN1gyLVlvT1BsRm01V093WGhXYjgwNmtYNFpIU0c3RlU5NzhfeFhTU2N2VUFnUUZhVFBPTEM2anMtcFlDNWQtZkVNRVNEdlNYcmNXYzE2VDZEazhfSk9IMTBraTgxcGNmYm1SaElsRWc3dlI4aWpiS0ZUOUZnRENrZDRpM1k?oc=5>

### Berkshire Hathaway (BRK.B) Stock Still Looks Undervalued Following Its 96% Run
- Summary: Berkshire Hathaway remains undervalued after a 96% price increase, suggesting potential upside.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNZ3VwMnhxT2dBeFlXdjk0aTE0RXZ0UTF4dTVaSTM3dVcyUTNMNUkwUjRveXQ2c0ZLR2JCcUhmY3BNcmxQUEJSQl9uUlh4aWM5RjgtZjkxaWdXcm1rQjUzUjF4WWc3bTlHb3V6LTNYNUdYcjc2ZVRyZmctd2U1ZkROM0MtZ2JiRGlvM0ZjN0ZaNVlpSE9wRTNEd3djOA?oc=5>

### Berkshire Hathaway Is Closing Out the Year Near an All-Time High. Here’s What Could Power the Stock in 2027.
- Summary: Stock price near all‑time high, potential upside in 2027.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQSDBsaW1ORmszdXM0S3g3cWxfa2xWOWpjUkszemlUYUFocmc5T3hRZHhqVU5MQXlIUkN2OW5ILXNqQ3VGOGhoRFFpTl9RbjZOZWpjSW93VU56dGpxcDIzSnk3SnZwMTZyYU5zZ1VQMldrRW9mZEw1Nk1PVnBnd0dhXzhBYzc5N2UwdzVlUnBQTG5KcXZ1LUVSMWJOeTc4RTl2NUcw?oc=5>

## HEADWINDS

### Berkshire Hathaway (BRK.B) Is in Safe Hands After Buffett, but I’d Wait for a Better Price
- Summary: Cautious stance to wait for a lower price before buying.
- Date: 2026-12-27 | Impact: low | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOYW9Kb2pZSlRPRDhUNjd5U0g0WTZHNG9BUG5hUU9Wak15T3NDSGdvYVFnd2tEWHUyNlRJeXY1S3djUkxWM1FPWk52WWJGWlY4Q21OSl93Z0VMVTJMV3RxdVFKVUktTE9ueVZUck5WbUN5WXBmRm1JelRCWkE2b1Qzbndpa1JUZXNCd2t1TmRXYlFHTjdfQXh3N2xCd2FiQ21YQXF6bENjVUdjTVhnNGZkQ3pMdVRNbjdickN0VVl0U3p5QQ?oc=5>

## CATALYSTS

### Berkshire Hathaway's 9 Core Stock Holdings Paid It $2.5 Billion in Dividends Last Year, a 10% Yield on What It Bought Them For
- Summary: Berkshire Hathaway's 9 Core Stock Holdings Paid It $2.5 Billion in Dividends Last Year, a 10% Yield on What It Bought Them For
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNUjhzY01FMVNGY2NIZjI1bWZGMXVNMEZXa0tLUzA2dVdjUHk2M3dBekRqcEo1RlRwQWxkY294d1c0UGQtSWhJMXlncy0wd2RuS0JIR3E4cmtvbnhUdTVmREUxUUQ1aEpUVkxPMndxVEJWWG1YcjdOQWhrMWozVmxLWTVkV3hHaldWSHkzbG0tN3ROcEJrUmRGWFhOdEh2dw?oc=5>

### Billionaire Warren Buffett’s Berkshire Sold 4 Million Shares of One Retail Giant While Buying More of Another
- Summary: Berkshire sold 4M shares of a retail giant and increased holdings in another company, signaling strategic portfolio adjustments.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOVHlCTVlKUGtUSk9ZQnRaLVI0NjhQNTJoWmp2SVBweVUwSEFjVTJhdEV5VmhNWm04T2l0U2ZYNWt0UnpkbVJ3V0t6Z3QxcEJUMGpCNzhFaXRiTGstXzJObmVwRkxEVzRTSHNrOEd6X3ZPVHB4SFpfQS1ydHRzTnhfYi1mMnIzWEtqR1lqaFh5LXFSdW9HWmRRQ2ZxdDNCNDJ1VS04VDl5cHpWZw?oc=5>

### Warren Buffett Called Bank of America to Invest $5 Billion. The Employee Who Answered Didn’t Believe It Was Him
- Summary: Berkshire plans a $5B investment in Bank of America, signaling confidence in the bank's prospects.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOeDJYZlZzNmVMS0huNEYzR1BBU1J0MkZydEdJaTYwdlFPQzR5RmRmX2hwQzl6cmFkUWY4eXdTVFJ2WW1abVZadlZvTWhTQUN4aVZiZFVFVFdVMkIzSjQyTy1fSHZmNVpFV042enpBd3NlX1duU0ZrVXdXNFA5RDdyenk4NXJxWGZnNzhVM21EcmVNOUpENklmcHllX2ZsODha?oc=5>

### Berkshire Is Up 18.3% in Abel’s First Year as CEO: Take Profits, or Buy More?
- Summary: Berkshire’s stock rose 18.3% during Abel’s first year as CEO, reflecting strong performance and investor confidence.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOVTlRZ2xIM2JVLWF2anhSUTNFMnJzZ3VWRjhvMEtMbzNXWW05LUp3MGhXa2JHM2tWd2JkYWZ0V3ltcHZxVk5iSE85OWtJa1NQX0dpYzRleXAtWXdjOEFUQjZZd2xDU0RWRGQ1Y3ZPQnVUOXBxT1RIc0Izczh2STZnckJFZmYzVUV6aFdKSllCQTg0R0hCWl9kV0doMjBuNGs?oc=5>

### Berkshire Hathaway (BRK.B) Looks Pricey As The Valuation Debate Heats Up
- Summary: Berkshire’s valuation debate intensifies, raising concerns about its price-to-earnings ratio and potential overvaluation.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNaDlEbVBKU2JxeHdaMDFCQ25RZE1qc0NCNFpBN0lPdHJ4R0c3V1g3cnZ5QkROeWhmYkRFenJGajlpXzgtRjY5SDVKb0JUYXpaVjBxLVgzMm5pLXdUbGFMOXQ3ZFhQZF9XTGk5UHZIQ2IwS2oxbW5zM1F1MDNoSk95d3FmcXAzMmNEQTZBNVoxZ1NheVFOOXdFSFdIYw?oc=5>

### Greg Abel Plowed $14.4 Billion Into Warren Buffett's Favorite Stock During the First 9 Months of 2026, and He Might be Even More Aggressive in 2027
- Summary: Abel’s significant investment in Berkshire signals confidence and may lead to further share purchases in 2027.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi9wFBVV95cUxNOUNzdFhWV3RiWDQ0NWpwTW5qUmNZUlpJYjl3WHFiXzBmb3B2ZW9PVWlfQWdTaUI4N2lMTWd2OFlwcVlEWW50dXE1cjB1RkZuUTlrbkxYWXAtcVFlYk9EMUJXdjZFRWpEcUhPcHFWcTFud0o3bXhPdEVkSHo3UVQ5ZGFiTGRDMVd4bzBYRHNjcGRFa2d0a2VhUDBOYUl6QXVPM0tqaDFRR0VPNDBaSVdPU0lBOGRoZWxuTlltVDBtcVBYME9ndkhadnNZMmpPbmE2S2V6Yi1GMHNMcXhNcjlUZjdqcFdPN0tESi1mS05ENE16b05HeVhF?oc=5>

### Berkshire Hathaway Rides Nine-Session Rally Toward Buy Point
- Summary: Shares rally, signaling potential buying opportunity.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPT1N4TnNValhFWVpnOE5wRE9KSW9qWmp3VVQ1XzFNTDNPb1hlck5wWi1VbWUyNDNMT1RROUhFZm5IenpWLVJMSTZ5VkFrTVNNTXUtRVdDYVRiX2hiNTBhVW5Ca0xwZDZIbXkxd19DX1VCb3BsN0FDS19Ya2Y0VjBLTWFDVnA0ZTNhNnRHcUg5T2NBeGFxVUp6NzU5Nm9pNGRiOTVFb01YOGxKa1U?oc=5>

## RISKS

### Wall Street Hates Berkshire Hathaway. Is the Warren Buffett Premium Completely Gone?
- Summary: Negative sentiment, premium erosion concerns.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPTzJ4WUtmZnpMSnYycldkcVB4ZTN4bTlPZ0F5Rl9CVmgwQjc1TWZZa2EzeXpLVS0xY3FpekdENEtDMklrTWsxU1dHRlk4N29ZZjdiaU1KVWhfUzhvemg5R05LWWFESjd3M2tLNkNpWGUyQkJDcnpocTFaUWM0clN2ck1Wdy0xUEstSFIwM2lZUlJVek1LNWpnWTQzLXdhUTR1bW84?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.54** | **0.00** | **-2.04** | **11.20** | **1,255,335,919,616.00 USD** | **17.93** |
| MKL | 13.44 | 1.25 | 7.71 | -11.20 | 23,088,674,816.00 USD | -13.87 |
| FFH.TO | 11.05 | 1.58 | 9.51 | 1.90 | 62,059,524,096.00 CAD | 15.18 |
| L | 14.69 | 1.18 | 8.37 | 1.90 | 21,472,274,432.00 USD | 0.17 |

Peers fetched as_of: 2026-12-29; BRK-B reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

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

- https://news.google.com/rss/articles/CBMi9wFBVV95cUxORUNGSmhSZ3BaTEZGQlY2Mjd5RHVBZ09PYWdhWUlIOGFIRWtFTk9NVzc1SV92LUtvZndETVJqVWZvYlJ5QUJiT1ROQ19OcmxlbHBPRTF0TzdueXk0QnRpcEFId2drQkF5alR0NHFfcTByLTlMaXUtQUl2ZHlCMlZQZF9yelBJMXJRNjRKdnQ1QmtnZDJFV3ppOXg5Wkt4UFZVY292bGVaVDBuLUJuWkpxU3VnVUlJUTVMTlVCSGFDa29FNERzOFB2SUo4S3g3b1F1T0I1TVh3bk4taW9HRWVTeTNTWEJTZGhXN1hyX1B0dnFDQVBLQnV3?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOSTVoM0tscVhnMGZKMTc0cVFHajhWbU15Um9UN1gyLVlvT1BsRm01V093WGhXYjgwNmtYNFpIU0c3RlU5NzhfeFhTU2N2VUFnUUZhVFBPTEM2anMtcFlDNWQtZkVNRVNEdlNYcmNXYzE2VDZEazhfSk9IMTBraTgxcGNmYm1SaElsRWc3dlI4aWpiS0ZUOUZnRENrZDRpM1k?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNZ3VwMnhxT2dBeFlXdjk0aTE0RXZ0UTF4dTVaSTM3dVcyUTNMNUkwUjRveXQ2c0ZLR2JCcUhmY3BNcmxQUEJSQl9uUlh4aWM5RjgtZjkxaWdXcm1rQjUzUjF4WWc3bTlHb3V6LTNYNUdYcjc2ZVRyZmctd2U1ZkROM0MtZ2JiRGlvM0ZjN0ZaNVlpSE9wRTNEd3djOA?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQSDBsaW1ORmszdXM0S3g3cWxfa2xWOWpjUkszemlUYUFocmc5T3hRZHhqVU5MQXlIUkN2OW5ILXNqQ3VGOGhoRFFpTl9RbjZOZWpjSW93VU56dGpxcDIzSnk3SnZwMTZyYU5zZ1VQMldrRW9mZEw1Nk1PVnBnd0dhXzhBYzc5N2UwdzVlUnBQTG5KcXZ1LUVSMWJOeTc4RTl2NUcw?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOYW9Kb2pZSlRPRDhUNjd5U0g0WTZHNG9BUG5hUU9Wak15T3NDSGdvYVFnd2tEWHUyNlRJeXY1S3djUkxWM1FPWk52WWJGWlY4Q21OSl93Z0VMVTJMV3RxdVFKVUktTE9ueVZUck5WbUN5WXBmRm1JelRCWkE2b1Qzbndpa1JUZXNCd2t1TmRXYlFHTjdfQXh3N2xCd2FiQ21YQXF6bENjVUdjTVhnNGZkQ3pMdVRNbjdickN0VVl0U3p5QQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNUjhzY01FMVNGY2NIZjI1bWZGMXVNMEZXa0tLUzA2dVdjUHk2M3dBekRqcEo1RlRwQWxkY294d1c0UGQtSWhJMXlncy0wd2RuS0JIR3E4cmtvbnhUdTVmREUxUUQ1aEpUVkxPMndxVEJWWG1YcjdOQWhrMWozVmxLWTVkV3hHaldWSHkzbG0tN3ROcEJrUmRGWFhOdEh2dw?oc=5
- https://news.google.com/rss/articles/CBMi_gFBVV95cUxPbC1VYVZGbzVLdy1ROXdNblAxaFRsZjBhbnVucEdySVZVbjYyMU5zcUVVU051WmVBTl9UcUJmMmRkVmo0ektuLWhxR1JVdHp2Q0EwZVM3ejI0a0JfOTNDc2Z4VlpicXVqNFJwSFdjb01ZTDZlRkZXc3htZ2tmQm1LdldnM3NIYWlUVkFVVmVCNlh6ZmlKc1NkeE1FNmlTQ3RHQ2Y3VXJSbk9LZmYzcUJmZmZvSmtmdlRycjdyY21JT0tQOHpjQmVzeU5aWVU2NWNkRHB5cmNBQlMteVNuMWlTT3NUQ1pxVWtxd2kzR2l3eXNjQTVkX212Z1haX2haQQ?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOVHlCTVlKUGtUSk9ZQnRaLVI0NjhQNTJoWmp2SVBweVUwSEFjVTJhdEV5VmhNWm04T2l0U2ZYNWt0UnpkbVJ3V0t6Z3QxcEJUMGpCNzhFaXRiTGstXzJObmVwRkxEVzRTSHNrOEd6X3ZPVHB4SFpfQS1ydHRzTnhfYi1mMnIzWEtqR1lqaFh5LXFSdW9HWmRRQ2ZxdDNCNDJ1VS04VDl5cHpWZw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOeDJYZlZzNmVMS0huNEYzR1BBU1J0MkZydEdJaTYwdlFPQzR5RmRmX2hwQzl6cmFkUWY4eXdTVFJ2WW1abVZadlZvTWhTQUN4aVZiZFVFVFdVMkIzSjQyTy1fSHZmNVpFV042enpBd3NlX1duU0ZrVXdXNFA5RDdyenk4NXJxWGZnNzhVM21EcmVNOUpENklmcHllX2ZsODha?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOVTlRZ2xIM2JVLWF2anhSUTNFMnJzZ3VWRjhvMEtMbzNXWW05LUp3MGhXa2JHM2tWd2JkYWZ0V3ltcHZxVk5iSE85OWtJa1NQX0dpYzRleXAtWXdjOEFUQjZZd2xDU0RWRGQ1Y3ZPQnVUOXBxT1RIc0Izczh2STZnckJFZmYzVUV6aFdKSllCQTg0R0hCWl9kV0doMjBuNGs?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNaDlEbVBKU2JxeHdaMDFCQ25RZE1qc0NCNFpBN0lPdHJ4R0c3V1g3cnZ5QkROeWhmYkRFenJGajlpXzgtRjY5SDVKb0JUYXpaVjBxLVgzMm5pLXdUbGFMOXQ3ZFhQZF9XTGk5UHZIQ2IwS2oxbW5zM1F1MDNoSk95d3FmcXAzMmNEQTZBNVoxZ1NheVFOOXdFSFdIYw?oc=5
- https://news.google.com/rss/articles/CBMi9wFBVV95cUxNOUNzdFhWV3RiWDQ0NWpwTW5qUmNZUlpJYjl3WHFiXzBmb3B2ZW9PVWlfQWdTaUI4N2lMTWd2OFlwcVlEWW50dXE1cjB1RkZuUTlrbkxYWXAtcVFlYk9EMUJXdjZFRWpEcUhPcHFWcTFud0o3bXhPdEVkSHo3UVQ5ZGFiTGRDMVd4bzBYRHNjcGRFa2d0a2VhUDBOYUl6QXVPM0tqaDFRR0VPNDBaSVdPU0lBOGRoZWxuTlltVDBtcVBYME9ndkhadnNZMmpPbmE2S2V6Yi1GMHNMcXhNcjlUZjdqcFdPN0tESi1mS05ENE16b05HeVhF?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPT1N4TnNValhFWVpnOE5wRE9KSW9qWmp3VVQ1XzFNTDNPb1hlck5wWi1VbWUyNDNMT1RROUhFZm5IenpWLVJMSTZ5VkFrTVNNTXUtRVdDYVRiX2hiNTBhVW5Ca0xwZDZIbXkxd19DX1VCb3BsN0FDS19Ya2Y0VjBLTWFDVnA0ZTNhNnRHcUg5T2NBeGFxVUp6NzU5Nm9pNGRiOTVFb01YOGxKa1U?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPTzJ4WUtmZnpMSnYycldkcVB4ZTN4bTlPZ0F5Rl9CVmgwQjc1TWZZa2EzeXpLVS0xY3FpekdENEtDMklrTWsxU1dHRlk4N29ZZjdiaU1KVWhfUzhvemg5R05LWWFESjd3M2tLNkNpWGUyQkJDcnpocTFaUWM0clN2ck1Wdy0xUEstSFIwM2lZUlJVek1LNWpnWTQzLXdhUTR1bW84?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPdGhvLXNJejJhZkI1Y0t1RXZlUG5FSUozT2xnWU96aEQzcHVPd3FZckFYYmt5WlhFUmxVTXE0NnlJMV8xRXV5MnJWbDF4SnRQMG1LdEU1ZE1JN0hjWEY3MVNGMnlsNjJMYkJyblNiWjhLeGI3cE1OUFd0dDI4VEFOQXFQendVMzMyUGh3WC1pVFZpZHlIa3AtRS1PS2E3UTNRaTRoY2d6YzZNMlAyUDFPbUJNWW5fRTJSNVdZUmJZRnBLN3Ri?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
