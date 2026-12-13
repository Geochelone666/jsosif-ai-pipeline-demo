# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-12**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-12**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-13T11:35:59.721861+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 1, 'ai': 11, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261212T133627Z-f4c1c8fd/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 6 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 63.64%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 560.7200 |
| Return 1D (%) | -0.5022 |
| Return 1W (%) | -3.6481 |
| Return 1M (%) | -4.6784 |
| Return YTD (%) | 11.5528 |
| Return 1Y (%) | 13.0826 |
| Annualized volatility (%) | 15.1770 |
| Beta vs SPY | 0.0790 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 0.8892 |
| Downside deviation (rf=0, %) | 10.2724 |
| Sortino (rf=0) | 1.3137 |
| Historical VaR 95% (1D, %) | 1.4206 |
| Historical ES 95% (1D, %) | 2.0519 |
| Correlation vs SPY | 0.0802 |
| Tracking error vs SPY (%) | 20.7379 |
| P/E (trailing) | 15.69 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 24.58 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.40 |
| MA50 | 555.6962 |
| Close vs MA50 (%) | 0.9040 |
| MA200 | 507.8308 |
| Close vs MA200 (%) | 10.4147 |
| RSI (14, Wilder) | 42.3439 |
| MACD (12,26) | 2.3805 |
| MACD signal (9) | 5.8348 |
| MACD histogram | -3.4543 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 560.7200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.5022 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.6481 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.6784 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 11.5528 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 13.0826 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1770 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.2724 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.3137 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4206 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0519 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0802 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.7379 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.0790 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8892 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.5751 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.4049 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.6933 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.3439 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.4543 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.9040 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 10.4147 -> Clearly above the moving-average trend level.

## TAILWINDS

### Berkshire Hathaway (BRK.B): A Defensive Moat Trading at 24x Forward Earning
- Summary: Valuation analysis suggests Berkshire has a strong moat and is trading at a reasonable multiple, indicating potential upside.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPclR2dVZaOUhzX0NMdmZFSTQ0TzRkRTVKY1pFeXRzQklOdTd4QzJGbXVYVnlNX1JTQjg3aTF4Q0JvakhmTGVrLTFIZzZBSWJCS3l3MjZYVnQxc01sSU9rUVNyLVRZV2xaTU1aSDVuODUxa0UxbU1RbjVFS3Btb3QxQlpfVVNaUWRwWHJzUVByUHJGV1Q2bUotT0pKMkxnU1Rz?oc=5>

### Berkshire Hathaway Inc. (BRK.B) Is a Trending Stock: Facts to Know Before Betting on It
- Summary: Highlights Berkshire as a trending stock, suggesting positive market sentiment.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNQzQxTWhGS3NFYi1oVURHeUJiNEdHOXFSYUxaaEk2c1QyQmllS0FYNEtoTUE3eVBvVk5jeFlRSnlydExiVVlpRllnWHdldjZUTmVQSWJnaDZiUHlRQzQtRXRNRkNCMnlnOXg1emE5Q2RhRDZKNVJsN2lTTEpubkdMR1FJdXl0SnpPMEN6OEVlTjVISTN5U2ZoUw?oc=5>

### Warren Buffett's Successor, Greg Abel, Has 61% of Berkshire Hathaway's $355 Billion Portfolio Invested in 5 Time-Tested Stocks
- Summary: Abel’s concentrated portfolio in five proven stocks may strengthen Berkshire’s performance.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxPTTk5SVpDdnhoOThjemxBZXNtQzl6NmtZVUxoZ2ZsVkpmRDYtMnB2LUNKMDRfbTNGRk1FN1MyRnB2YnZ0T2E5Vkp5RVhxMVFJdGpGMkIzR1Z6UnpUcm9NWnFneEVJNVg3czdIMVQ0RmlQd3UxQ2FReGxnMl9LbXZPM2s0bFp4UHMtVmk1bGxXSThwbFpIOUpLLVNOak1iRVZNeTk0cmxudmNmN3RaTGdRRkk1emdpWS0wYm9XZXg1VW02djh2QUxDbFg5bXJ2dE1NVmdWd2hoVUFwUQ?oc=5>

### Why Is Berkshire Hathaway B (BRK.B) Up 1.9% Since Last Earnings Report?
- Summary: Shares rose 1.9% following the latest earnings release, reflecting positive market sentiment.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQY0tVNzFMMVp5NTlNUUE1a0dTM2J6QXpQY1lsUU15OXJqRldsWEoyS1lpVzAyU0gzVFloTkZzSzhpbFhWc2cwWUxwNlp6ME4ydmRScnNMUHd6XzAxeTJrWXIyWV96aktDNXRaaWdGNS12ZGYwQ2dpS2x5VkVQbmRtX1dlNy1GUkhUZWVGaHdQYXpUMzBUSnRCZA?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Berkshire Hathaway Gets a 65% Yield From Coca-Cola's Dividend on a Cost Basis
- Summary: Berkshire Hathaway Gets a 65% Yield From Coca-Cola's Dividend on a Cost Basis
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNMEFMdzRpcFNhSGlmdWZhWlgtRFZ1OWl1RXhZa0xMNkh1LVNQYUpZTmxnT3E2S2pKM18xTWowTWNSVi1CT2czRlVHcldkNWx4djlCeWo0SmhvZzJHY2NYQ0MyODV0aXFtdm9wVlpabmdEQ0xoSGhCQ3JXelhudzMtTXk2X18wcE5HLTBLMGN1RW02QmdTU2pSSnJBaTZxUQ?oc=5>

### Warren Buffett Predicted Berkshire Stock Would Rise After His Death. Here’s What Happens Now to His $157 Billion in Berkshire Shares and What It Means for BRK.B Stock.
- Summary: Buffett forecasts post‑death stock rise; outlines potential share disposition and implications for BRK.B.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOMzBhX0J2dHU4MklFZUFJdS1rOUdkNjJUaHhqYWJZVUJwaEk5WFdrcThPOFRoMUthR2hjUFFzWXRUYUhDUkpWcU14X3VoN0xLT3NLLUkxWERqeTJCa3RGLWh6TEQtMjNiQTVSa1h2RWxrbklnMWJTcXAzWlNKMnIzM3ItU0RXQVI3QXdLaGdfUDYyZUNBdWtjQjI2aGNmWlI5OXVkc1VLUFE?oc=5>

### If You Invested $10,000 Alongside Warren Buffett in Moody’s in 2000, You’d Have This Much Today
- Summary: Historical performance of Moody’s under Buffett’s investment.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNNVFqWDI0LWZMQ2R1bWpNZ0JkcWc4TEEzQks3OTI0VjgwcXJJUjNzT3ZZMURIN0FnY0hFOWxBbExYLVl2bXdfX0RoTGVWVDAtU1FjbDltV3BZMERtYlhBTGdQbHVQemhOTG1aTE15MGtDQzk5VFp0ZEljeUhPbG51YWxOZ0FrMDFwNTNXa0JwSUkzMDBvRy1YWTFUczl1UQ?oc=5>

### Warren Buffett’s Favorite Compounders: 3 Stocks to Hold Forever
- Summary: Buffett lists three stocks he recommends holding indefinitely.
- Date: 2026-12-10 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPN2luVkZrMkpvMVpNMDBpeExPMEE5UHg0NEhvcnR3ekJUakZfYnFtaW04ZXJqOG4tQzI1a1JiX0NmbzRmWDA4M2FvRy16Nk5mQjFDY3paSGt3blhKckpwWEo5c082UHJ4bnBZa29fd0c4c2dvdzROQ2xlU1oyeHpCcGw1dTE5Z1ZPbUc0R0hWUU0wTHJoMWJRb19oRmVVMWVscmEyTQ?oc=5>

### Greg Abel Is Buying Back Berkshire Stock Faster Than Warren Buffett Did. What It Means for 2027.
- Summary: Abel’s accelerated buyback signals confidence and may support the stock price.
- Date: 2026-12-12 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOZU5vRWF5S2w5TnVsY3BnVXdTX29IcjRxaEJfY2tsbDNITXlfcWlLU09uZ0o5NzFzOWpvU3VGckxnTGxJaC1WdDA2NW1BR0drMmlkWkxJalRlanVlc0FGUmh6UlRNVmJmWmxhcDJpNHdoSGhSbWh5a3Exa2JpcWhTMlduWW5UUXpEQWR1UE9KVUtqWkFJTU4yWVkybWM?oc=5>

### This Warren Buffett Quote From 1993 Explains Exactly Why Berkshire Hathaway Made Alphabet Its Biggest Investment of 2026
- Summary: Berkshire’s significant stake in Alphabet signals a strategic tech investment, boosting portfolio value.
- Date: 2026-12-12 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQQzZTanJXUENoakJpdnh3bW5uN0JROGRfZkI2eVJoSHR4UzhzUEFKeERoeTlMbGpibFFGeDVBc3hYNFM5Q1ltaHlyeWN4V3JLMFIxd0FhMS1PaVFrUTdGSi1ySnVzWmZBNV9SNG0zbFNMeVBSVmRHSXhWamJVTXFSR2ZnRmNhZGtSSjYyS2NwNkxHcHYtYnlNb192dUh2VGNn?oc=5>

## RISKS

### Berkshire Hathaway (BRK.B) is Amongst the Trillion Dollar Names to Watch Out in 2027
- Summary: Highlights BRK.B as a major 2027 market player, implying potential volatility.
- Date: 2026-12-11 | Impact: medium | Horizon: medium | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNZW10dUpJTnJwNktXSUVEU0RVYmNpZThwdUl1R2lJaU5PTS1VNngyWGEzQjE3T012aG9wT0Nzdkw1ZGlORm5qdF9EZmFrUFB2QUJrbjFIZDlDQ2JsZ3BJVGdISHVkR2pheWJUbGt2QXIzdXZCYnZGZ1FZWVNMTDZDVXZGUmZuellvX19KRlNsME5jVXlwd083Um5FdzhGZw?oc=5>

### Buffett's death may leave Berkshire Hathaway more vulnerable to activists, WSJ reports
- Summary: Buffett’s passing could expose Berkshire to activist pressure.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxOSTF6TWtTbmxvOVZEYWdiYnAzOXFLcXBwM2NkTmRodjJGOG9mQ0RFb043d0psejBwM3JwR05oOEdjZjAtYW5NUGxYRG9qZ0ZybVBUSGRGN3RYcTlFN2JXS01TSFdiR1R0WHVVNHNSdmR3VEVXQkRSSFdLZXo5S0tNN2x5SXFTMzRaVUtCeC1BZUM1LVhYdHFITzhKcjZqcUVjb1HSAacBQVVfeXFMTWFMMWw5REcwZ2pibU4wNy1fd1VkTXowN0Ntb0QyZXhocXRFcEprSDRJbUdFNFRJcHU1TG0weDJ5RUQ4eTc0WERLeUE2SjBzLVZMWlRqR201V3hRYTRZZUo0UF9uQld3M2xCY1NhMmVjMFZrMEZJdWl2UndySEJZLWdMWTk2dXd1STZXbTFMbXpaRm5TRnRIeFF4NWE2aVpuaXFhUkFVUHM?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **15.69** | **0.00** | **-2.04** | **11.20** | **1,191,260,454,912.00 USD** | **13.08** |
| MKL | 13.07 | 1.22 | 7.48 | -11.20 | 22,464,487,424.00 USD | -13.59 |
| FFH.TO | 10.35 | 1.48 | 9.01 | 1.90 | 58,141,773,824.00 CAD | 16.12 |
| L | 14.57 | 1.17 | 8.31 | 1.90 | 21,300,383,744.00 USD | 0.88 |

Peers fetched as_of: 2026-12-12; BRK-B reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-12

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

- https://news.google.com/rss/articles/CBMioAFBVV95cUxPclR2dVZaOUhzX0NMdmZFSTQ0TzRkRTVKY1pFeXRzQklOdTd4QzJGbXVYVnlNX1JTQjg3aTF4Q0JvakhmTGVrLTFIZzZBSWJCS3l3MjZYVnQxc01sSU9rUVNyLVRZV2xaTU1aSDVuODUxa0UxbU1RbjVFS3Btb3QxQlpfVVNaUWRwWHJzUVByUHJGV1Q2bUotT0pKMkxnU1Rz?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNQzQxTWhGS3NFYi1oVURHeUJiNEdHOXFSYUxaaEk2c1QyQmllS0FYNEtoTUE3eVBvVk5jeFlRSnlydExiVVlpRllnWHdldjZUTmVQSWJnaDZiUHlRQzQtRXRNRkNCMnlnOXg1emE5Q2RhRDZKNVJsN2lTTEpubkdMR1FJdXl0SnpPMEN6OEVlTjVISTN5U2ZoUw?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxPTTk5SVpDdnhoOThjemxBZXNtQzl6NmtZVUxoZ2ZsVkpmRDYtMnB2LUNKMDRfbTNGRk1FN1MyRnB2YnZ0T2E5Vkp5RVhxMVFJdGpGMkIzR1Z6UnpUcm9NWnFneEVJNVg3czdIMVQ0RmlQd3UxQ2FReGxnMl9LbXZPM2s0bFp4UHMtVmk1bGxXSThwbFpIOUpLLVNOak1iRVZNeTk0cmxudmNmN3RaTGdRRkk1emdpWS0wYm9XZXg1VW02djh2QUxDbFg5bXJ2dE1NVmdWd2hoVUFwUQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQY0tVNzFMMVp5NTlNUUE1a0dTM2J6QXpQY1lsUU15OXJqRldsWEoyS1lpVzAyU0gzVFloTkZzSzhpbFhWc2cwWUxwNlp6ME4ydmRScnNMUHd6XzAxeTJrWXIyWV96aktDNXRaaWdGNS12ZGYwQ2dpS2x5VkVQbmRtX1dlNy1GUkhUZWVGaHdQYXpUMzBUSnRCZA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNMEFMdzRpcFNhSGlmdWZhWlgtRFZ1OWl1RXhZa0xMNkh1LVNQYUpZTmxnT3E2S2pKM18xTWowTWNSVi1CT2czRlVHcldkNWx4djlCeWo0SmhvZzJHY2NYQ0MyODV0aXFtdm9wVlpabmdEQ0xoSGhCQ3JXelhudzMtTXk2X18wcE5HLTBLMGN1RW02QmdTU2pSSnJBaTZxUQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOMzBhX0J2dHU4MklFZUFJdS1rOUdkNjJUaHhqYWJZVUJwaEk5WFdrcThPOFRoMUthR2hjUFFzWXRUYUhDUkpWcU14X3VoN0xLT3NLLUkxWERqeTJCa3RGLWh6TEQtMjNiQTVSa1h2RWxrbklnMWJTcXAzWlNKMnIzM3ItU0RXQVI3QXdLaGdfUDYyZUNBdWtjQjI2aGNmWlI5OXVkc1VLUFE?oc=5
- https://news.google.com/rss/articles/CBMisAJBVV95cUxQS3VYd1pFVXFkLWFWdmw5X2NMQXY3eHVNVHhZdkRiZlFfampoRWN4UEVWQ0N6RWVMNHhMci1ZWDl4NGJpUUZsd0dLaVVuR0tVZkp3eHh6Y1RVX0JEWTZzSXNYZm42MUJCRjlzV3lNeG9EbGZocnhpaVk3MlcxOS1jTFhrSUdOempyZTRmZmxYMXhTQWhYWVZKbGRuYlVxZk55YTNUSTN0dkJLRmY0SnFoSnhqMWc1d1pjVXFKVUVEUWgzSlZkSzJKWTQ5V01td2pxdm1va0N6SDNzaXYzSGN4Rmx3UWRxR2hENTlvY1hXWDZyRy1ybXF3Z1NnSTA5ZEN0eDdaV3BRc0JMY3dFejVSbnpZamVyMUpLcWpkM0FMbVFndmI1MUJpZ3F2WDBrXzlY?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNNVFqWDI0LWZMQ2R1bWpNZ0JkcWc4TEEzQks3OTI0VjgwcXJJUjNzT3ZZMURIN0FnY0hFOWxBbExYLVl2bXdfX0RoTGVWVDAtU1FjbDltV3BZMERtYlhBTGdQbHVQemhOTG1aTE15MGtDQzk5VFp0ZEljeUhPbG51YWxOZ0FrMDFwNTNXa0JwSUkzMDBvRy1YWTFUczl1UQ?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPN2luVkZrMkpvMVpNMDBpeExPMEE5UHg0NEhvcnR3ekJUakZfYnFtaW04ZXJqOG4tQzI1a1JiX0NmbzRmWDA4M2FvRy16Nk5mQjFDY3paSGt3blhKckpwWEo5c082UHJ4bnBZa29fd0c4c2dvdzROQ2xlU1oyeHpCcGw1dTE5Z1ZPbUc0R0hWUU0wTHJoMWJRb19oRmVVMWVscmEyTQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOZU5vRWF5S2w5TnVsY3BnVXdTX29IcjRxaEJfY2tsbDNITXlfcWlLU09uZ0o5NzFzOWpvU3VGckxnTGxJaC1WdDA2NW1BR0drMmlkWkxJalRlanVlc0FGUmh6UlRNVmJmWmxhcDJpNHdoSGhSbWh5a3Exa2JpcWhTMlduWW5UUXpEQWR1UE9KVUtqWkFJTU4yWVkybWM?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNN1ZiNmJDZ1Z5QlRwUDRNY2hhRWFZLTZFdTdPUXBjMHdwU2hGakJoSzBGU2ZSRFRNT3J1d2xfc1ZMdHY2M1RDVnZRWjVHUGpuM3NvNGJ4MmppSHMtOVZIRTZsS3RhZHVVSHI5a1o5cXFsbG1DUlNSdW0ySXRlYW5ZV3ZQVUVINnJCWHVyTjdRODd4TG5UbnVNenR4UGRXLW5uM1IxLVh6VzI5clBINksxTE0tSVdhbUlSLVN5RWRoazc?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQQzZTanJXUENoakJpdnh3bW5uN0JROGRfZkI2eVJoSHR4UzhzUEFKeERoeTlMbGpibFFGeDVBc3hYNFM5Q1ltaHlyeWN4V3JLMFIxd0FhMS1PaVFrUTdGSi1ySnVzWmZBNV9SNG0zbFNMeVBSVmRHSXhWamJVTXFSR2ZnRmNhZGtSSjYyS2NwNkxHcHYtYnlNb192dUh2VGNn?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNZW10dUpJTnJwNktXSUVEU0RVYmNpZThwdUl1R2lJaU5PTS1VNngyWGEzQjE3T012aG9wT0Nzdkw1ZGlORm5qdF9EZmFrUFB2QUJrbjFIZDlDQ2JsZ3BJVGdISHVkR2pheWJUbGt2QXIzdXZCYnZGZ1FZWVNMTDZDVXZGUmZuellvX19KRlNsME5jVXlwd083Um5FdzhGZw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxOSTF6TWtTbmxvOVZEYWdiYnAzOXFLcXBwM2NkTmRodjJGOG9mQ0RFb043d0psejBwM3JwR05oOEdjZjAtYW5NUGxYRG9qZ0ZybVBUSGRGN3RYcTlFN2JXS01TSFdiR1R0WHVVNHNSdmR3VEVXQkRSSFdLZXo5S0tNN2x5SXFTMzRaVUtCeC1BZUM1LVhYdHFITzhKcjZqcUVjb1HSAacBQVVfeXFMTWFMMWw5REcwZ2pibU4wNy1fd1VkTXowN0Ntb0QyZXhocXRFcEprSDRJbUdFNFRJcHU1TG0weDJ5RUQ4eTc0WERLeUE2SjBzLVZMWlRqR201V3hRYTRZZUo0UF9uQld3M2xCY1NhMmVjMFZrMEZJdWl2UndySEJZLWdMWTk2dXd1STZXbTFMbXpaRm5TRnRIeFF4NWE2aVpuaXFhUkFVUHM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
