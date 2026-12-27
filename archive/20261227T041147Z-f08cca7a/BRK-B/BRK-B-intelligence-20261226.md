# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-26**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-26**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-27T04:18:56.743470+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 0, 'ai': 14, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261226T043053Z-d5633168/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **5**; {'directional_claim_without_event_type': 3, 'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 8 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 45.45%; oldest publication 2026-12-23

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

### Berkshire Hathaway (BRK.B) Stock Still Looks Undervalued Following Its 96% Run
- Summary: Berkshire Hathaway remains undervalued after a 96% price increase, suggesting potential upside.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNZ3VwMnhxT2dBeFlXdjk0aTE0RXZ0UTF4dTVaSTM3dVcyUTNMNUkwUjRveXQ2c0ZLR2JCcUhmY3BNcmxQUEJSQl9uUlh4aWM5RjgtZjkxaWdXcm1rQjUzUjF4WWc3bTlHb3V6LTNYNUdYcjc2ZVRyZmctd2U1ZkROM0MtZ2JiRGlvM0ZjN0ZaNVlpSE9wRTNEd3djOA?oc=5>

### Berkshire Hathaway Inc. (BRK.B) is Attracting Investor Attention: Here is What You Should Know
- Summary: Berkshire Hathaway is drawing investor interest due to its strong fundamentals and Buffett’s reputation.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQZmhXb3RmT0tuRHRvUXhSTks4QW1kNkhZRW01amVRZ0Z2WGtieVI2WXA3elNaWWtpN25PNG9EcHlXbTNqV1BnRUpGTHMzbk5OQkl0Y2RuNHoxa3psRElfaFhSUHNtc3pXVXpMcC1oOXRpLXgzdTl6OWZrUlBtWE1nVUpVdzVBS1dFYXQyU1JPWkNQU3FqVGtIZw?oc=5>

### Berkshire Hathaway Owns 35 Stocks. Only 1 Is a Big Bet on Artificial Intelligence (AI)
- Summary: Berkshire’s portfolio includes 35 stocks, with a single significant AI investment.
- Date: 2026-12-26 | Impact: low | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOVXpZZEZDNlA0ZDJnMF9neFU5c1FZOVJOMWhyZ3lvUUUwWU5VaHJRWHNKOTFlejBKVm91MW1nSXkyMVoyVkRkanNWLUZQSnJpNzVxLUl0NTlGZ1ZZRkFQb3kyRnBwZ0dxMDlIMjM5LVBoQjBKTHhwWU8zcnRpVWVzUExYejNfdmxfbUU2Ni02RFNtWFMxQ3ViTW1QU0o3VmdQNURSTW9TYVhfX0ZETkRtYzRaS2pZWnZvQVpuQVd0U1VNRVVJ?oc=5>

### Forget Alphabet: Berkshire Hathaway's Biggest AI Opportunity Might Be Hiding in Plain Sight
- Summary: Potential AI opportunity for Berkshire may be hidden.
- Date: 2026-12-25 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPeU12RVZiS1cwTXhRWXlkdndlLXNlSkVxUUt5VkROUEpaNXJtcHFSRmFqZl9FT2JoZkJoZ1dYSENGLXlVTlN4U0g5NUIwNmVKanhuMVMzZzB4VElQQmFVTGtQLUloZ1hHU2pGTWEydkxrVU80UWNJU1VSZ2VWV0tZZ0hpQkxBV2xoTldBUXJGZ1dqeXUzeEd4V2tXUE1zeERCOS1mSXd0WHpxQjg?oc=5>

### Should You Invest $3,000 in the Company Warren Buffett Left Behind -- Berkshire Hathaway (BRKB) Stock -- Right Now?
- Summary: A recommendation to invest in Berkshire Hathaway stock, suggesting potential upside.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxPZlNoNXJXcGdsdXU0cm9Ob3hSdnB0SXFaVnVQVTBpVGJhSjBENlBEOEZucGVnQWFiZjVPVlBpeDdUM09QYTE0RUFqbHFqeHZEenY4VXJZMGxmZFJsWTlFazFXUVNWTTM5X2FYNmdINlIwb09oclF1a3RqSVFuZWpSUVJ0eUpOOHdHM1VrRlZ3U0YxNXg5WVc1QUR5ZVNMQ3k5M3Nva1FScjJYZnNQLXpCT1dMVjJVb3pOQ1pPamx0aC1WajMzRHAxMEQxNzNFdW5YaHUyUkppZF9qQQ?oc=5>

### Prediction: Berkshire Hathaway Stock Rises at Least 20% by the End of 2028
- Summary: Forecast that Berkshire Hathaway shares will increase by at least 20% by 2028.
- Date: 2026-12-24 | Impact: medium | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNRGxCUURzQ182ZngyTWpXQ3BXLWRTSks3eWdNMndrUkpWMWJqam8wMlJwRlE4REF2VUNTRVozc0ZaNDJMTTc0RUh5bW8tbi1EbTZwWUgxdzNmalV0VjhZLXlibmsyVXRNUVdJdEM1V2xfLVV3RTRLZmFCRmEydnVwak5xeHp4ZllueVJpWHNPZkIwdm51RWc?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Warren Buffett Said This Is the Best Investment for Most People, and It Could Turn $500 per Month Into $1.7 Million
- Summary: Buffett endorses a specific investment strategy, implying strong returns.
- Date: 2026-12-25 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQcnB2RjEwQ0h5SzFwZkRBUHVsNkk0SGVSZ0pOdEtxV2Z1U1d0U1JLYWs3RTVIWTZPSDM5Ym9RMm53OUJncUl5VV9GS1BsRlVwcWFJOWtJRXMySkxGRHdJMWdOcW5IWEh4VjMwbGpTbWx0Q0M1d19kRmlrWWE0cXZZZmVZdFdpMHZ5RWRDSnVLWGEzbjEyTVFyd1pacFFsOER4ZVE?oc=5>

### Warren Buffett's Successor, Greg Abel, Is Entering 2027 With 56% of Berkshire Hathaway's $343 Billion Portfolio in 4 Proven Winners
- Summary: Abel's portfolio concentration indicates confidence in selected holdings.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQRVY5dTVwbV9EQmtHNE81S3VITV9veHVMYXUyT3RNX3B3cEZ1bnpaRUpGRHhGOUFNQlhaLXlPT3JrSWZHSk55S2U1ZUYzMlFEZVFmb3dCaXhoYzRCcF84bDFBZmllNVBKZzFZR092RGNmSWlCdXVYQnk4bGxUczhqZEdlblZ0MndpSzNSeDB5OGJ1ajc1SjZldzJxS3pHck5OekE?oc=5>

### Berkshire Hathaway Puts 60% of Its Stock Portfolio in Just 4 Companies. Here’s What $100,000 in Each Did Over 10 Years
- Summary: Shows historical performance of concentrated portfolio, suggesting potential gains.
- Date: 2026-12-24 | Impact: medium | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNSHRpemVyNEJtclFUTXE3TWhWUUVmNHNlQnltSHBUbFFzZGl0TWdfY0poUXFZWlpEY2pHcUdpazlnNmFYM2FNT3lSdGY5MDBCUHBUVzI5WGFZYndTQ2pMdkVpOUduQ0ZGcVBGSDJQU3d6ZlVRNlRodTNreVJQU2dLSlFZUDNycTRPMjh5aGU4Q3RnVEkzbDhGQVd3OU5oZw?oc=5>

### Does Greg Abel Know Something Wall Street Doesn’t? Berkshire Hathaway’s Buying a Stock Just 13% of Analysts Rate a Buy.
- Summary: Berkshire is acquiring a new stock, a potential strategic investment.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQb2tsWU9nLVJXMVA3RFFaelRWZV9ZT285MHgtTUFiR0labWpoSllFd2p2UHNwZmg2TnI1OEplWWZVZXdSX0s2clBSRE80ald3V2F1UGhFZmd2dXU2b1g2WnVBekRkSnFDNmlKd0pDYnI3alhtQ3RpWW5KME5WSjh2S05QRXlDQl9yR1VrSE5wX2I2ODZLR0ZyMnJR?oc=5>

### Warren Buffett’s successor sends a $357 billion signal
- Summary: Signal indicates significant capital deployment by Berkshire’s leadership.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPU0dVbVl3d0ZyaktBUm8zLTRhakVFWmpXZmxtd3o1V2ZwdFlOSXhFak9nN2ozTHBpUUN3WDgxRlJha3VHdC1nSkJ2U0dPcW41ZUZRSE9RZWNrS2xJRDRUdGFfV0wySnhZX08tZE4yakVHcDFBb3ZZa1VwemZHUllmM0ZEOUJobGJtU2ZOVUxJN2FJQQ?oc=5>

### Moving $200 Billion From T-Bills Could Mean “an Extra $16 Billion” for Berkshire. Greg Abel Needs the Deals
- Summary: Shifting $200B from T-Bills could boost Berkshire’s returns.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNcmRKYmo3OGlIZGUzVm5tckQ2cUlfUlpQTXJjZXo3WGk2NkloV1RPWTJBblhXZTY1QlV4QVZXYTJJUlpicEtaTWZtbUtuZl9KMXNrTzJlV3duYVZzRnRtamdCWnFKZEFXdDNWelhwN0ZfR01CTUl6QUF6NEd4YXp5TU45SGRKYjJ6S0VHMGxaNWZCVEVIZ1NHdWh6c2FmVDhuY0p6azV6X2VZaHNzR01JWGxzb2w4bENCS3VmZ01iak0tWUFiZERJ?oc=5>

### Should You Buy Berkshire Hathaway Stock While Bank Stocks Are in a Bear Market?
- Summary: Advice to buy Berkshire stock amid bear market in banks.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPYlZyNW5sMWpjUXA4TEx6bXhZMmoyTnZzdnRvc2hQV3Q3TjRzYUoxdGN6cjVtMndPaXl4VHpOdHQySGs4WkgxVVdCRml1cUxGVzZJLXRpeGlZV3B3cXMyaHF5RjUzck96dnF4Q0VwNWZoWVFLc1dlODRzWnpNWjVkc2hRWFFMbmotM3ZTZ0ttQm5RMDZfaWFnNGl2UG9pQ2lu?oc=5>

### Greg Abel Plans to Put His Entire Salary Into Berkshire Stock Every Year. Are Shares Still a Buy?
- Summary: CEO Greg Abel plans to invest entire salary into Berkshire shares.
- Date: 2026-12-23 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNQVQxQjdKOUxjSEd3OGR4YVcxRGpYbUd5dXFOeTR4cTAxMjJBTHJJdENjT0tPaHg3eGVBZVE2Nzg0VFZWZ1d4WWdBUkIyYkExY2s1ejNwTW94cFdKWUJLQURWWlhjam5IcmJsRjFCU2RiVFNaMDNrWE5HX1F1OG1PVDg1QVRFdmgwRkZzV0J4eHpseC1FekE?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.45** | **0.00** | **-2.04** | **11.20** | **1,248,877,477,888.00 USD** | **17.25** |
| MKL | 13.42 | 1.25 | 7.70 | -11.20 | 23,063,236,608.00 USD | -13.61 |
| FFH.TO | 10.99 | 1.57 | 9.47 | 1.90 | 61,760,151,552.00 CAD | 16.13 |
| L | 14.71 | 1.18 | 8.38 | 1.90 | 21,508,675,584.00 USD | -0.68 |

Peers fetched as_of: 2026-12-26; BRK-B reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-26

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

- https://news.google.com/rss/articles/CBMimwFBVV95cUxNZ3VwMnhxT2dBeFlXdjk0aTE0RXZ0UTF4dTVaSTM3dVcyUTNMNUkwUjRveXQ2c0ZLR2JCcUhmY3BNcmxQUEJSQl9uUlh4aWM5RjgtZjkxaWdXcm1rQjUzUjF4WWc3bTlHb3V6LTNYNUdYcjc2ZVRyZmctd2U1ZkROM0MtZ2JiRGlvM0ZjN0ZaNVlpSE9wRTNEd3djOA?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQZmhXb3RmT0tuRHRvUXhSTks4QW1kNkhZRW01amVRZ0Z2WGtieVI2WXA3elNaWWtpN25PNG9EcHlXbTNqV1BnRUpGTHMzbk5OQkl0Y2RuNHoxa3psRElfaFhSUHNtc3pXVXpMcC1oOXRpLXgzdTl6OWZrUlBtWE1nVUpVdzVBS1dFYXQyU1JPWkNQU3FqVGtIZw?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxOVXpZZEZDNlA0ZDJnMF9neFU5c1FZOVJOMWhyZ3lvUUUwWU5VaHJRWHNKOTFlejBKVm91MW1nSXkyMVoyVkRkanNWLUZQSnJpNzVxLUl0NTlGZ1ZZRkFQb3kyRnBwZ0dxMDlIMjM5LVBoQjBKTHhwWU8zcnRpVWVzUExYejNfdmxfbUU2Ni02RFNtWFMxQ3ViTW1QU0o3VmdQNURSTW9TYVhfX0ZETkRtYzRaS2pZWnZvQVpuQVd0U1VNRVVJ?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPeU12RVZiS1cwTXhRWXlkdndlLXNlSkVxUUt5VkROUEpaNXJtcHFSRmFqZl9FT2JoZkJoZ1dYSENGLXlVTlN4U0g5NUIwNmVKanhuMVMzZzB4VElQQmFVTGtQLUloZ1hHU2pGTWEydkxrVU80UWNJU1VSZ2VWV0tZZ0hpQkxBV2xoTldBUXJGZ1dqeXUzeEd4V2tXUE1zeERCOS1mSXd0WHpxQjg?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxPZlNoNXJXcGdsdXU0cm9Ob3hSdnB0SXFaVnVQVTBpVGJhSjBENlBEOEZucGVnQWFiZjVPVlBpeDdUM09QYTE0RUFqbHFqeHZEenY4VXJZMGxmZFJsWTlFazFXUVNWTTM5X2FYNmdINlIwb09oclF1a3RqSVFuZWpSUVJ0eUpOOHdHM1VrRlZ3U0YxNXg5WVc1QUR5ZVNMQ3k5M3Nva1FScjJYZnNQLXpCT1dMVjJVb3pOQ1pPamx0aC1WajMzRHAxMEQxNzNFdW5YaHUyUkppZF9qQQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQdGZyV0JUb25XQkZRNEVZU0NVb0xyZ1FMMFk5RnBYcmpFejloZ25TMFczX2dpbmUyWVNNaWFBLWQ3V3cyakRWQmdPTXhkMXdxZ1FBZFFCQjF0ZW5jaUE0YTcyanJGUzJMc2h4cHFsT00tNXpGSEk5NDFQZk5Rck55TUhENlFPek4zQlhONzV0c0lJRnNvLTZzZ21MV0tPT2FObFVydU1ybXg5SkFzZU9mV3dHUVkzMzNCVEZr?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNRGxCUURzQ182ZngyTWpXQ3BXLWRTSks3eWdNMndrUkpWMWJqam8wMlJwRlE4REF2VUNTRVozc0ZaNDJMTTc0RUh5bW8tbi1EbTZwWUgxdzNmalV0VjhZLXlibmsyVXRNUVdJdEM1V2xfLVV3RTRLZmFCRmEydnVwak5xeHp4ZllueVJpWHNPZkIwdm51RWc?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQcnB2RjEwQ0h5SzFwZkRBUHVsNkk0SGVSZ0pOdEtxV2Z1U1d0U1JLYWs3RTVIWTZPSDM5Ym9RMm53OUJncUl5VV9GS1BsRlVwcWFJOWtJRXMySkxGRHdJMWdOcW5IWEh4VjMwbGpTbWx0Q0M1d19kRmlrWWE0cXZZZmVZdFdpMHZ5RWRDSnVLWGEzbjEyTVFyd1pacFFsOER4ZVE?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQRVY5dTVwbV9EQmtHNE81S3VITV9veHVMYXUyT3RNX3B3cEZ1bnpaRUpGRHhGOUFNQlhaLXlPT3JrSWZHSk55S2U1ZUYzMlFEZVFmb3dCaXhoYzRCcF84bDFBZmllNVBKZzFZR092RGNmSWlCdXVYQnk4bGxUczhqZEdlblZ0MndpSzNSeDB5OGJ1ajc1SjZldzJxS3pHck5OekE?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNSHRpemVyNEJtclFUTXE3TWhWUUVmNHNlQnltSHBUbFFzZGl0TWdfY0poUXFZWlpEY2pHcUdpazlnNmFYM2FNT3lSdGY5MDBCUHBUVzI5WGFZYndTQ2pMdkVpOUduQ0ZGcVBGSDJQU3d6ZlVRNlRodTNreVJQU2dLSlFZUDNycTRPMjh5aGU4Q3RnVEkzbDhGQVd3OU5oZw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQb2tsWU9nLVJXMVA3RFFaelRWZV9ZT285MHgtTUFiR0labWpoSllFd2p2UHNwZmg2TnI1OEplWWZVZXdSX0s2clBSRE80ald3V2F1UGhFZmd2dXU2b1g2WnVBekRkSnFDNmlKd0pDYnI3alhtQ3RpWW5KME5WSjh2S05QRXlDQl9yR1VrSE5wX2I2ODZLR0ZyMnJR?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPU0dVbVl3d0ZyaktBUm8zLTRhakVFWmpXZmxtd3o1V2ZwdFlOSXhFak9nN2ozTHBpUUN3WDgxRlJha3VHdC1nSkJ2U0dPcW41ZUZRSE9RZWNrS2xJRDRUdGFfV0wySnhZX08tZE4yakVHcDFBb3ZZa1VwemZHUllmM0ZEOUJobGJtU2ZOVUxJN2FJQQ?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNcmRKYmo3OGlIZGUzVm5tckQ2cUlfUlpQTXJjZXo3WGk2NkloV1RPWTJBblhXZTY1QlV4QVZXYTJJUlpicEtaTWZtbUtuZl9KMXNrTzJlV3duYVZzRnRtamdCWnFKZEFXdDNWelhwN0ZfR01CTUl6QUF6NEd4YXp5TU45SGRKYjJ6S0VHMGxaNWZCVEVIZ1NHdWh6c2FmVDhuY0p6azV6X2VZaHNzR01JWGxzb2w4bENCS3VmZ01iak0tWUFiZERJ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPYlZyNW5sMWpjUXA4TEx6bXhZMmoyTnZzdnRvc2hQV3Q3TjRzYUoxdGN6cjVtMndPaXl4VHpOdHQySGs4WkgxVVdCRml1cUxGVzZJLXRpeGlZV3B3cXMyaHF5RjUzck96dnF4Q0VwNWZoWVFLc1dlODRzWnpNWjVkc2hRWFFMbmotM3ZTZ0ttQm5RMDZfaWFnNGl2UG9pQ2lu?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQVFlneUpmWDV6MS0tLUZ1b01OWnVHc0pPemNncTR1dV8yMzRmTXdpaEVmT0dkcjBFa2phQVZzRFlVXzdJSGY4aW13dmVhSDliWlpmcFIwS2FHYWhBZWg3NTI4ay1EUUR2ZUdZb01JbGVvejBnWjBabkhBbVVnREh3dnNyU05RZEtKNHNpMjRkeDkwNWRuc2RYN1JYSEJpSVVpa19wVFZVUUVkUQ?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNQVQxQjdKOUxjSEd3OGR4YVcxRGpYbUd5dXFOeTR4cTAxMjJBTHJJdENjT0tPaHg3eGVBZVE2Nzg0VFZWZ1d4WWdBUkIyYkExY2s1ejNwTW94cFdKWUJLQURWWlhjam5IcmJsRjFCU2RiVFNaMDNrWE5HX1F1OG1PVDg1QVRFdmgwRkZzV0J4eHpseC1FekE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
