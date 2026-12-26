# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-25**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-25**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-26T04:42:35.427443+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 0, 'ai': 12, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261225T043327Z-982a3ef2/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **5**; {'directional_claim_without_event_type': 5}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 5 named publishers; 7 exact duplicates; 18 HTTPS source links; largest publisher share 61.11%; oldest publication 2026-12-21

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

### Is Berkshire Hathaway Stock a Buy Heading Into 2027?
- Summary: Analyst suggests Berkshire may be a good buy for 2027, indicating potential upside.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQemxoelJfNU0tVk1wVTVqcTdfQXREMDVhbzB1SWJCYnRJLW40SU04TFF6amc4QlFZRWE0NnFRM1phLXJDQ2NhUFctUlBfcERsTlp1ZmFYOFA2cDEwTkNtaUFfbVJ1cDZsckJfdDhoTWRlODBUVzFtREFndVdmSXk0eVlQV1RzdzZ2Z2lqblBTMUhadG1YLTF3ejNmbzNhM0tfeTVr?oc=5>

### Should You Invest $3,000 in the Company Warren Buffett Left Behind -- Berkshire Hathaway (BRKB) Stock -- Right Now?
- Summary: Investing $3,000 in Berkshire Hathaway may be attractive due to perceived undervaluation and Buffett’s legacy.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPWmM3NnJUcnZMekFKN2NsWHpzeXU3TzdKUnRhS205bDUxa0NDRlR4UGUwMkJ3ZEthZ3NrLU1YSV92SzRNMURTaG90RHhzOS02S2QzSEV0d1JHRVV0SFNvQy1iVUpNYW1CT2RhZlJNRV9CdlMzRm55UHZNWmM2czhCV0x0cUNkTjZvZWxkQThleXpyRkdCNW1n?oc=5>

### Should You Buy Berkshire Hathaway Stock While Bank Stocks Are in a Bear Market?
- Summary: Berkshire Hathaway could be a safer investment compared to banks during a bear market.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPYlZyNW5sMWpjUXA4TEx6bXhZMmoyTnZzdnRvc2hQV3Q3TjRzYUoxdGN6cjVtMndPaXl4VHpOdHQySGs4WkgxVVdCRml1cUxGVzZJLXRpeGlZV3B3cXMyaHF5RjUzck96dnF4Q0VwNWZoWVFLc1dlODRzWnpNWjVkc2hRWFFMbmotM3ZTZ0ttQm5RMDZfaWFnNGl2UG9pQ2lu?oc=5>

### Berkshire Hathaway (BRK.B) Stock Still Looks Undervalued Following Its 96% Run
- Summary: Berkshire Hathaway remains undervalued after a 96% price increase, suggesting potential upside.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNZ3VwMnhxT2dBeFlXdjk0aTE0RXZ0UTF4dTVaSTM3dVcyUTNMNUkwUjRveXQ2c0ZLR2JCcUhmY3BNcmxQUEJSQl9uUlh4aWM5RjgtZjkxaWdXcm1rQjUzUjF4WWc3bTlHb3V6LTNYNUdYcjc2ZVRyZmctd2U1ZkROM0MtZ2JiRGlvM0ZjN0ZaNVlpSE9wRTNEd3djOA?oc=5>

### Berkshire Hathaway (BRK-B) Stock Forecast & Price Prediction 2026–2030
- Summary: Future price predictions for Berkshire Hathaway indicate potential growth through 2030.
- Date: 2026-12-22 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiYEFVX3lxTE5hd0NBcUdlRnBUcDR0MnhCU2xlenpsdFFZaHJUQ0Y2WXV2XzcxMGJ3N3pZRVRhWkp2U0dUTFFCVEVZc0tmYWxEZ0tROHM3V3BEN3psRmUzS2ZJMmdqWmRvaw?oc=5>

### Berkshire Hathaway Inc. (BRK.B) is Attracting Investor Attention: Here is What You Should Know
- Summary: Berkshire Hathaway is drawing investor interest due to its strong fundamentals and Buffett’s reputation.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQZmhXb3RmT0tuRHRvUXhSTks4QW1kNkhZRW01amVRZ0Z2WGtieVI2WXA3elNaWWtpN25PNG9EcHlXbTNqV1BnRUpGTHMzbk5OQkl0Y2RuNHoxa3psRElfaFhSUHNtc3pXVXpMcC1oOXRpLXgzdTl6OWZrUlBtWE1nVUpVdzVBS1dFYXQyU1JPWkNQU3FqVGtIZw?oc=5>

### Berkshire Hathaway Stock Hasn’t Had a Losing Year Since 2015
- Summary: Berkshire Hathaway stock has consistently posted gains since 2015.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOUnl3OVcyZ2JTelRYc0RuMjFkS0FmSHFPNU9aQmo0aFhnaF9LaG4zSDFWTXdSV2pUYWF6eDFfUXhRT0JJY082UHlxY1lGOWlEVnRURmN6UWUxRjNkcXVzZG85QUtnbE5RY05Ha2tydG9veDFSN1Bqcjl6ODBfVGZUeXV1NUVTR2pnQ29MVC1MVE9icXZneUdkMWhNay0?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Forget Alphabet: Berkshire Hathaway's Biggest AI Opportunity Might Be Hiding in Plain Sight
- Summary: Highlights potential AI investment opportunities within Berkshire's portfolio.
- Date: 2026-12-25 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxNMHQ0NEdaaEcxaFpabmFlOHlzVkRYcW1QLU9jTzJLbmV3OUFLTFFYSUlOVXBJa3piV0M1ckZRaElDZ1h0Rlhqdmt2bno4VHctemNRS3RaUDNlQlUtMEpFaW92UTFoM2R1YWp4QUYyektkcEU0RnJYSWJFbU1aZjZ6U2NfMnVESmZzNGZIRFVQcnpPYnRkMF9NX1YzQnlFLVR3ZkNIcVFraS1KYWQ4RXZaVzAzR1JnS3ZScnhZZGNDMWtFeDVLMVlYdEJ3MzNTQQ?oc=5>

### Warren Buffett Said This Is the Best Investment for Most People, and It Could Turn $500 per Month Into $1.7 Million
- Summary: Buffett endorses a specific investment strategy, implying strong returns.
- Date: 2026-12-25 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQcnB2RjEwQ0h5SzFwZkRBUHVsNkk0SGVSZ0pOdEtxV2Z1U1d0U1JLYWs3RTVIWTZPSDM5Ym9RMm53OUJncUl5VV9GS1BsRlVwcWFJOWtJRXMySkxGRHdJMWdOcW5IWEh4VjMwbGpTbWx0Q0M1d19kRmlrWWE0cXZZZmVZdFdpMHZ5RWRDSnVLWGEzbjEyTVFyd1pacFFsOER4ZVE?oc=5>

### Berkshire Hathaway Puts 60% of Its Stock Portfolio in Just 4 Companies. Here’s What $100,000 in Each Did Over 10 Years
- Summary: Shows historical performance of concentrated portfolio, suggesting potential gains.
- Date: 2026-12-24 | Impact: medium | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNSHRpemVyNEJtclFUTXE3TWhWUUVmNHNlQnltSHBUbFFzZGl0TWdfY0poUXFZWlpEY2pHcUdpazlnNmFYM2FNT3lSdGY5MDBCUHBUVzI5WGFZYndTQ2pMdkVpOUduQ0ZGcVBGSDJQU3d6ZlVRNlRodTNreVJQU2dLSlFZUDNycTRPMjh5aGU4Q3RnVEkzbDhGQVd3OU5oZw?oc=5>

### Warren Buffett's Successor, Greg Abel, Is Entering 2027 With 56% of Berkshire Hathaway's $343 Billion Portfolio in 4 Proven Winners
- Summary: Abel's portfolio concentration indicates confidence in selected holdings.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQRVY5dTVwbV9EQmtHNE81S3VITV9veHVMYXUyT3RNX3B3cEZ1bnpaRUpGRHhGOUFNQlhaLXlPT3JrSWZHSk55S2U1ZUYzMlFEZVFmb3dCaXhoYzRCcF84bDFBZmllNVBKZzFZR092RGNmSWlCdXVYQnk4bGxUczhqZEdlblZ0MndpSzNSeDB5OGJ1ajc1SjZldzJxS3pHck5OekE?oc=5>

### Warren Buffett Is Gone and Berkshire Hathaway Is Crushing the S&P 500 — These 4 Dividend Stocks Are Must-Own Gems for 2027
- Summary: Berkshire Hathaway outperforms S&P 500; Buffett absent; highlights dividend stocks for 2027.
- Date: 2026-12-22 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxOSWNpY0llVlZfN3cxYmxHQy1NTDVMOVBJMVJxRl9YeWRhZ1o2ZXRwRVI4NFFNTThISWtjZlJkM0dBXzNoYk1VcXdvNFdKY0hIRFNlbVNZZml1Qzg1Q0o2VUk0Rjl6VVRuelhLM0hNYXpSWGdvSHBsbUZKcXE5OVNSbG0wOXctTU1OS0djUlFjUnZIZXlnNTRBSklhcFp0RU1KdkJ3ak13?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.45** | **0.00** | **-2.04** | **11.20** | **1,248,877,477,888.00 USD** | **17.25** |
| MKL | 13.42 | 1.25 | 7.70 | -11.20 | 23,063,236,608.00 USD | -13.61 |
| FFH.TO | 11.34 | 1.57 | 9.47 | 1.90 | 61,760,151,552.00 CAD | 16.13 |
| L | 14.71 | 1.18 | 8.38 | 1.90 | 21,508,675,584.00 USD | -0.68 |

Peers fetched as_of: 2026-12-25; BRK-B reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-25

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

- https://news.google.com/rss/articles/CBMiowFBVV95cUxQemxoelJfNU0tVk1wVTVqcTdfQXREMDVhbzB1SWJCYnRJLW40SU04TFF6amc4QlFZRWE0NnFRM1phLXJDQ2NhUFctUlBfcERsTlp1ZmFYOFA2cDEwTkNtaUFfbVJ1cDZsckJfdDhoTWRlODBUVzFtREFndVdmSXk0eVlQV1RzdzZ2Z2lqblBTMUhadG1YLTF3ejNmbzNhM0tfeTVr?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPTjdxcGFtME5RWmVXLURIUzJFbVlqME11dWZOMHFoczl6ZDZZcW9WdWlpYU53T3A3eUNEbElMVGFEMWtnR21wVlFjNDBZMFYtQVZfTE5xLWkycGpORldGLWNsNTB3cXFzVVIzdTBaSG5pcFJmWHE3U01JVFBsRzJDeEtHalBXcTI3SHZWZmduTTVRdmo5WDIxc0FR?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPWmM3NnJUcnZMekFKN2NsWHpzeXU3TzdKUnRhS205bDUxa0NDRlR4UGUwMkJ3ZEthZ3NrLU1YSV92SzRNMURTaG90RHhzOS02S2QzSEV0d1JHRVV0SFNvQy1iVUpNYW1CT2RhZlJNRV9CdlMzRm55UHZNWmM2czhCV0x0cUNkTjZvZWxkQThleXpyRkdCNW1n?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQdGZyV0JUb25XQkZRNEVZU0NVb0xyZ1FMMFk5RnBYcmpFejloZ25TMFczX2dpbmUyWVNNaWFBLWQ3V3cyakRWQmdPTXhkMXdxZ1FBZFFCQjF0ZW5jaUE0YTcyanJGUzJMc2h4cHFsT00tNXpGSEk5NDFQZk5Rck55TUhENlFPek4zQlhONzV0c0lJRnNvLTZzZ21MV0tPT2FObFVydU1ybXg5SkFzZU9mV3dHUVkzMzNCVEZr?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPYlZyNW5sMWpjUXA4TEx6bXhZMmoyTnZzdnRvc2hQV3Q3TjRzYUoxdGN6cjVtMndPaXl4VHpOdHQySGs4WkgxVVdCRml1cUxGVzZJLXRpeGlZV3B3cXMyaHF5RjUzck96dnF4Q0VwNWZoWVFLc1dlODRzWnpNWjVkc2hRWFFMbmotM3ZTZ0ttQm5RMDZfaWFnNGl2UG9pQ2lu?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQVFlneUpmWDV6MS0tLUZ1b01OWnVHc0pPemNncTR1dV8yMzRmTXdpaEVmT0dkcjBFa2phQVZzRFlVXzdJSGY4aW13dmVhSDliWlpmcFIwS2FHYWhBZWg3NTI4ay1EUUR2ZUdZb01JbGVvejBnWjBabkhBbVVnREh3dnNyU05RZEtKNHNpMjRkeDkwNWRuc2RYN1JYSEJpSVVpa19wVFZVUUVkUQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNZ3VwMnhxT2dBeFlXdjk0aTE0RXZ0UTF4dTVaSTM3dVcyUTNMNUkwUjRveXQ2c0ZLR2JCcUhmY3BNcmxQUEJSQl9uUlh4aWM5RjgtZjkxaWdXcm1rQjUzUjF4WWc3bTlHb3V6LTNYNUdYcjc2ZVRyZmctd2U1ZkROM0MtZ2JiRGlvM0ZjN0ZaNVlpSE9wRTNEd3djOA?oc=5
- https://news.google.com/rss/articles/CBMiYEFVX3lxTE5hd0NBcUdlRnBUcDR0MnhCU2xlenpsdFFZaHJUQ0Y2WXV2XzcxMGJ3N3pZRVRhWkp2U0dUTFFCVEVZc0tmYWxEZ0tROHM3V3BEN3psRmUzS2ZJMmdqWmRvaw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQZmhXb3RmT0tuRHRvUXhSTks4QW1kNkhZRW01amVRZ0Z2WGtieVI2WXA3elNaWWtpN25PNG9EcHlXbTNqV1BnRUpGTHMzbk5OQkl0Y2RuNHoxa3psRElfaFhSUHNtc3pXVXpMcC1oOXRpLXgzdTl6OWZrUlBtWE1nVUpVdzVBS1dFYXQyU1JPWkNQU3FqVGtIZw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOUnl3OVcyZ2JTelRYc0RuMjFkS0FmSHFPNU9aQmo0aFhnaF9LaG4zSDFWTXdSV2pUYWF6eDFfUXhRT0JJY082UHlxY1lGOWlEVnRURmN6UWUxRjNkcXVzZG85QUtnbE5RY05Ha2tydG9veDFSN1Bqcjl6ODBfVGZUeXV1NUVTR2pnQ29MVC1MVE9icXZneUdkMWhNay0?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxNMHQ0NEdaaEcxaFpabmFlOHlzVkRYcW1QLU9jTzJLbmV3OUFLTFFYSUlOVXBJa3piV0M1ckZRaElDZ1h0Rlhqdmt2bno4VHctemNRS3RaUDNlQlUtMEpFaW92UTFoM2R1YWp4QUYyektkcEU0RnJYSWJFbU1aZjZ6U2NfMnVESmZzNGZIRFVQcnpPYnRkMF9NX1YzQnlFLVR3ZkNIcVFraS1KYWQ4RXZaVzAzR1JnS3ZScnhZZGNDMWtFeDVLMVlYdEJ3MzNTQQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQcnB2RjEwQ0h5SzFwZkRBUHVsNkk0SGVSZ0pOdEtxV2Z1U1d0U1JLYWs3RTVIWTZPSDM5Ym9RMm53OUJncUl5VV9GS1BsRlVwcWFJOWtJRXMySkxGRHdJMWdOcW5IWEh4VjMwbGpTbWx0Q0M1d19kRmlrWWE0cXZZZmVZdFdpMHZ5RWRDSnVLWGEzbjEyTVFyd1pacFFsOER4ZVE?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNSHRpemVyNEJtclFUTXE3TWhWUUVmNHNlQnltSHBUbFFzZGl0TWdfY0poUXFZWlpEY2pHcUdpazlnNmFYM2FNT3lSdGY5MDBCUHBUVzI5WGFZYndTQ2pMdkVpOUduQ0ZGcVBGSDJQU3d6ZlVRNlRodTNreVJQU2dLSlFZUDNycTRPMjh5aGU4Q3RnVEkzbDhGQVd3OU5oZw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQRVY5dTVwbV9EQmtHNE81S3VITV9veHVMYXUyT3RNX3B3cEZ1bnpaRUpGRHhGOUFNQlhaLXlPT3JrSWZHSk55S2U1ZUYzMlFEZVFmb3dCaXhoYzRCcF84bDFBZmllNVBKZzFZR092RGNmSWlCdXVYQnk4bGxUczhqZEdlblZ0MndpSzNSeDB5OGJ1ajc1SjZldzJxS3pHck5OekE?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOSWNpY0llVlZfN3cxYmxHQy1NTDVMOVBJMVJxRl9YeWRhZ1o2ZXRwRVI4NFFNTThISWtjZlJkM0dBXzNoYk1VcXdvNFdKY0hIRFNlbVNZZml1Qzg1Q0o2VUk0Rjl6VVRuelhLM0hNYXpSWGdvSHBsbUZKcXE5OVNSbG0wOXctTU1OS0djUlFjUnZIZXlnNTRBSklhcFp0RU1KdkJ3ak13?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
