# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:21:11.359377+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 10, 'unknown': 0, 'irrelevant': 13})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 8 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 561.3800 |
| Return 1D (%) | 0.1177 |
| Return 1W (%) | -2.5856 |
| Return 1M (%) | -5.3226 |
| Return YTD (%) | 11.6841 |
| Return 1Y (%) | 12.3839 |
| Annualized volatility (%) | 15.1332 |
| Beta vs SPY | 0.0828 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 0.7624 |
| Downside deviation (rf=0, %) | 10.2929 |
| Sortino (rf=0) | 1.1209 |
| Historical VaR 95% (1D, %) | 1.4212 |
| Historical ES 95% (1D, %) | 2.0519 |
| Correlation vs SPY | 0.0845 |
| Tracking error vs SPY (%) | 20.6826 |
| P/E (trailing) | 15.50 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 24.28 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.46 |
| MA50 | 556.8708 |
| Close vs MA50 (%) | 0.8097 |
| MA200 | 508.1129 |
| Close vs MA200 (%) | 10.4833 |
| RSI (14, Wilder) | 43.0256 |
| MACD (12,26) | 1.3591 |
| MACD signal (9) | 4.9397 |
| MACD histogram | -3.5806 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 561.3800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.1177 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.5856 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.3226 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 11.6841 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 12.3839 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1332 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.2929 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.1209 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4212 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0519 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0845 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.6826 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.0828 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7624 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.2779 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.4588 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.5035 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 43.0256 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.5806 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.8097 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 10.4833 -> Clearly above the moving-average trend level.

## TAILWINDS

### Warren Buffett Paid $1.3 Billion for His Coca-Cola Shares. They Now Pay Berkshire About $848 Million a Year in Dividends
- Summary: Berkshire receives $848M annual dividends from Coca‑Cola shares.
- Date: 2026-12-12 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxONThhTFgtYm1tdC1BOUpvZE5jOXF6Q2xhUFlpbmk5Q0REN09GOE1yQ0Jfb0pneFU2Q0xGbUY0Nmh4UDhOYVlTbVZieGxQVmNjbGF6QW5yTUtnM1pxRmxxQVJFN2ZENy1zaTctVHdJVlRnZ0lSa0x2Ry00RXE2Y0NFUUNFaVY0SG9vQk8ybEJGSVl6Zw?oc=5>

### Berkshire Hathaway Inc. (BRK.B) Is a Trending Stock: Facts to Know Before Betting on It
- Summary: Highlights Berkshire as a trending stock, suggesting positive market sentiment.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNQzQxTWhGS3NFYi1oVURHeUJiNEdHOXFSYUxaaEk2c1QyQmllS0FYNEtoTUE3eVBvVk5jeFlRSnlydExiVVlpRllnWHdldjZUTmVQSWJnaDZiUHlRQzQtRXRNRkNCMnlnOXg1emE5Q2RhRDZKNVJsN2lTTEpubkdMR1FJdXl0SnpPMEN6OEVlTjVISTN5U2ZoUw?oc=5>

### Warren Buffett Predicted Berkshire Stock Would Rise After His Death. Here’s What Happens Now to His $157 Billion in Berkshire Shares and What It Means for BRK.B Stock.
- Summary: Buffett’s death prediction suggests future stock rise.
- Date: 2026-12-10 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOMzBhX0J2dHU4MklFZUFJdS1rOUdkNjJUaHhqYWJZVUJwaEk5WFdrcThPOFRoMUthR2hjUFFzWXRUYUhDUkpWcU14X3VoN0xLT3NLLUkxWERqeTJCa3RGLWh6TEQtMjNiQTVSa1h2RWxrbklnMWJTcXAzWlNKMnIzM3ItU0RXQVI3QXdLaGdfUDYyZUNBdWtjQjI2aGNmWlI5OXVkc1VLUFE?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Berkshire Hathaway Gets a 65% Yield From Coca-Cola's Dividend on a Cost Basis
- Summary: Berkshire Hathaway Gets a 65% Yield From Coca-Cola's Dividend on a Cost Basis
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNMEFMdzRpcFNhSGlmdWZhWlgtRFZ1OWl1RXhZa0xMNkh1LVNQYUpZTmxnT3E2S2pKM18xTWowTWNSVi1CT2czRlVHcldkNWx4djlCeWo0SmhvZzJHY2NYQ0MyODV0aXFtdm9wVlpabmdEQ0xoSGhCQ3JXelhudzMtTXk2X18wcE5HLTBLMGN1RW02QmdTU2pSSnJBaTZxUQ?oc=5>

### Warren Buffett Made Around $7 Billion Betting On China’s Biggest Car Maker. Now Michael Burry Calls It “The Most Advantaged Car Company In The World” And Says The Stock Is “As Cheap As It Has Been In A Long Time”
- Summary: Burry praises Buffett’s investment in Chinese car maker, calling it highly advantageous and cheap.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQS3I1QkJjb2ZfTDUxRlczOVNNUlRHRXg3dUQwTEZ2NVJTTGZZbEtvQVF6U1A5WmVmelFCZnAxMjlFdjdPeFViQmFINUhIRExNX2Q3LTVLUjZvZnRaLVdGRVNlRHp6ZExVOXlfTzFCMVR3NTRlMHFaYnRHMWI3U184N25QZHdjRGYwZ2Q4N2p6TnBzOGE4dlFGVQ?oc=5>

### Greg Abel Is Buying Back Berkshire Stock Faster Than Warren Buffett Did. What It Means for 2027.
- Summary: Greg Abel is accelerating Berkshire stock buyback, potentially boosting share value by 2027.
- Date: 2026-12-12 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOZU5vRWF5S2w5TnVsY3BnVXdTX29IcjRxaEJfY2tsbDNITXlfcWlLU09uZ0o5NzFzOWpvU3VGckxnTGxJaC1WdDA2NW1BR0drMmlkWkxJalRlanVlc0FGUmh6UlRNVmJmWmxhcDJpNHdoSGhSbWh5a3Exa2JpcWhTMlduWW5UUXpEQWR1UE9KVUtqWkFJTU4yWVkybWM?oc=5>

### Warren Buffett Bought $78 Billion of His Favorite Stock Over 6 Years, and His Successor, Greg Abel, Will Likely Spend Billions Purchasing It in 2027
- Summary: Buffett and successor plan large purchases of Berkshire stock, indicating strong confidence and potential share price support.
- Date: 2026-12-14 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi6gFBVV95cUxOQXZiYTQ5cWRwVnJwS2pQQkRrQXY3RC1acVVqYjBMTkVkdHdZY2Y4SDdxdW4zNGp6aUpta1JfV1lvaEhpYnBLTk5rZ2hkZEZoeDRaSnlHOUJ3dHNJdk5RV1YyYU1xVFFIRWpsZTVXbUxLZW5uY2RFSEdIQXN0VHJzdzdPUk1mWW1KYy1aVWZzTUJOR3Iwd2FqTTVrWWN4MjkyZnRZWFBlZnI3NG0xSUZEb1pHVGM1R3V6cjB6cG5ncVpHWWczaUJJYUxUb0xYSmlvMGJUM1BQSEZJNXBvUE1UUFc2QVozZXVqZWc?oc=5>

### Buffett’s Will Backs Up His Preference for Index Funds—and Privacy
- Summary: Warren Buffett’s will emphasizes his preference for index funds, indicating a long-term investment strategy for Berkshire Hathaway.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNYS1ZdUwxOGk3NVRuWFdGU3JFYnI3QVFoc0o2UDBOUkFIZkI4WEpfNjVZWWN0N0wza3JMS2pndGt0TlUzMlV4YURsRGFZMmdyTjRLV3lzZEhIZzdwbV9ubmhQQlZQMTl5RmZfTG04bmxRSmVSSnQxWXlaM2EwOUw4NTR2RDBQeXU2dHQ4OEZn?oc=5>

### Warren Buffett's will directs millions to long-term Berkshire Hathaway employees - report (BRK.B)
- Summary: Buffett’s will allocates millions to long-term employees of Berkshire Hathaway, supporting employee retention and loyalty.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPbFE4Uks4VWpuQnpGUzJBd1lVTllpanZ0LUxsQTFhU0tac0NUdUlBWkZLNWk0Zzk4ajJXY3NQZVBoVDNoc1h4WHJDUUZkMDBkaDkzTlh5V0o3SHl0amRuUENyU1lnR0lnWGFwVHdzaVFhYUdtenVGa191LUtEeW9kejNQaFF2NjkzM040SHhMYmpBeHBLZjdkU204RWUzMFVTcmJiYm9meG1qQzFSNjI3SURyc0NsUWV4QWJtdVMwNnNDM1M4?oc=5>

### Buffett's will gives his children eight years to give away his Berkshire shares
- Summary: Buffett’s will allows his children eight years to donate Berkshire shares, potentially influencing future ownership structure.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPMF9EaW5EZzNKMUIxVG9wMnJxa2R5eE5BTkJoejY2YmxzWkdYNWZ4VzNPRjFvMldROVFidXdhRU1BRE5JbmNfTUhvVHFVRjlDRkJsM3g5NEZjd0JVT0o3Q3Q4NUxsZFBPb0dudHQ4ZmEzTlRSM3lPWHAyTHF6OVcybkRmejc0QThiWE5WaXBR?oc=5>

## RISKS

### Buffett's death may leave Berkshire Hathaway more vulnerable to activists, WSJ reports
- Summary: Buffett’s passing could expose Berkshire to activist pressure.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxOSTF6TWtTbmxvOVZEYWdiYnAzOXFLcXBwM2NkTmRodjJGOG9mQ0RFb043d0psejBwM3JwR05oOEdjZjAtYW5NUGxYRG9qZ0ZybVBUSGRGN3RYcTlFN2JXS01TSFdiR1R0WHVVNHNSdmR3VEVXQkRSSFdLZXo5S0tNN2x5SXFTMzRaVUtCeC1BZUM1LVhYdHFITzhKcjZqcUVjb1HSAacBQVVfeXFMTWFMMWw5REcwZ2pibU4wNy1fd1VkTXowN0Ntb0QyZXhocXRFcEprSDRJbUdFNFRJcHU1TG0weDJ5RUQ4eTc0WERLeUE2SjBzLVZMWlRqR201V3hRYTRZZUo0UF9uQld3M2xCY1NhMmVjMFZrMEZJdWl2UndySEJZLWdMWTk2dXd1STZXbTFMbXpaRm5TRnRIeFF4NWE2aVpuaXFhUkFVUHM?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **15.50** | **0.00** | **-2.04** | **11.20** | **1,176,856,166,400.00 USD** | **12.38** |
| MKL | 12.95 | 1.20 | 7.46 | -11.20 | 22,258,913,280.00 USD | -15.54 |
| FFH.TO | 10.19 | 1.46 | 8.92 | 1.90 | 57,226,031,104.00 CAD | 13.99 |
| L | 14.25 | 1.14 | 8.18 | 1.90 | 20,832,980,992.00 USD | -0.62 |

Peers fetched as_of: 2026-12-14; BRK-B reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-14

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

- https://news.google.com/rss/articles/CBMikgFBVV95cUxONThhTFgtYm1tdC1BOUpvZE5jOXF6Q2xhUFlpbmk5Q0REN09GOE1yQ0Jfb0pneFU2Q0xGbUY0Nmh4UDhOYVlTbVZieGxQVmNjbGF6QW5yTUtnM1pxRmxxQVJFN2ZENy1zaTctVHdJVlRnZ0lSa0x2Ry00RXE2Y0NFUUNFaVY0SG9vQk8ybEJGSVl6Zw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNQzQxTWhGS3NFYi1oVURHeUJiNEdHOXFSYUxaaEk2c1QyQmllS0FYNEtoTUE3eVBvVk5jeFlRSnlydExiVVlpRllnWHdldjZUTmVQSWJnaDZiUHlRQzQtRXRNRkNCMnlnOXg1emE5Q2RhRDZKNVJsN2lTTEpubkdMR1FJdXl0SnpPMEN6OEVlTjVISTN5U2ZoUw?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOMzBhX0J2dHU4MklFZUFJdS1rOUdkNjJUaHhqYWJZVUJwaEk5WFdrcThPOFRoMUthR2hjUFFzWXRUYUhDUkpWcU14X3VoN0xLT3NLLUkxWERqeTJCa3RGLWh6TEQtMjNiQTVSa1h2RWxrbklnMWJTcXAzWlNKMnIzM3ItU0RXQVI3QXdLaGdfUDYyZUNBdWtjQjI2aGNmWlI5OXVkc1VLUFE?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNMEFMdzRpcFNhSGlmdWZhWlgtRFZ1OWl1RXhZa0xMNkh1LVNQYUpZTmxnT3E2S2pKM18xTWowTWNSVi1CT2czRlVHcldkNWx4djlCeWo0SmhvZzJHY2NYQ0MyODV0aXFtdm9wVlpabmdEQ0xoSGhCQ3JXelhudzMtTXk2X18wcE5HLTBLMGN1RW02QmdTU2pSSnJBaTZxUQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQS3I1QkJjb2ZfTDUxRlczOVNNUlRHRXg3dUQwTEZ2NVJTTGZZbEtvQVF6U1A5WmVmelFCZnAxMjlFdjdPeFViQmFINUhIRExNX2Q3LTVLUjZvZnRaLVdGRVNlRHp6ZExVOXlfTzFCMVR3NTRlMHFaYnRHMWI3U184N25QZHdjRGYwZ2Q4N2p6TnBzOGE4dlFGVQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOZU5vRWF5S2w5TnVsY3BnVXdTX29IcjRxaEJfY2tsbDNITXlfcWlLU09uZ0o5NzFzOWpvU3VGckxnTGxJaC1WdDA2NW1BR0drMmlkWkxJalRlanVlc0FGUmh6UlRNVmJmWmxhcDJpNHdoSGhSbWh5a3Exa2JpcWhTMlduWW5UUXpEQWR1UE9KVUtqWkFJTU4yWVkybWM?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNN1ZiNmJDZ1Z5QlRwUDRNY2hhRWFZLTZFdTdPUXBjMHdwU2hGakJoSzBGU2ZSRFRNT3J1d2xfc1ZMdHY2M1RDVnZRWjVHUGpuM3NvNGJ4MmppSHMtOVZIRTZsS3RhZHVVSHI5a1o5cXFsbG1DUlNSdW0ySXRlYW5ZV3ZQVUVINnJCWHVyTjdRODd4TG5UbnVNenR4UGRXLW5uM1IxLVh6VzI5clBINksxTE0tSVdhbUlSLVN5RWRoazc?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxOQXZiYTQ5cWRwVnJwS2pQQkRrQXY3RC1acVVqYjBMTkVkdHdZY2Y4SDdxdW4zNGp6aUpta1JfV1lvaEhpYnBLTk5rZ2hkZEZoeDRaSnlHOUJ3dHNJdk5RV1YyYU1xVFFIRWpsZTVXbUxLZW5uY2RFSEdIQXN0VHJzdzdPUk1mWW1KYy1aVWZzTUJOR3Iwd2FqTTVrWWN4MjkyZnRZWFBlZnI3NG0xSUZEb1pHVGM1R3V6cjB6cG5ncVpHWWczaUJJYUxUb0xYSmlvMGJUM1BQSEZJNXBvUE1UUFc2QVozZXVqZWc?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNYS1ZdUwxOGk3NVRuWFdGU3JFYnI3QVFoc0o2UDBOUkFIZkI4WEpfNjVZWWN0N0wza3JMS2pndGt0TlUzMlV4YURsRGFZMmdyTjRLV3lzZEhIZzdwbV9ubmhQQlZQMTl5RmZfTG04bmxRSmVSSnQxWXlaM2EwOUw4NTR2RDBQeXU2dHQ4OEZn?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPbFE4Uks4VWpuQnpGUzJBd1lVTllpanZ0LUxsQTFhU0tac0NUdUlBWkZLNWk0Zzk4ajJXY3NQZVBoVDNoc1h4WHJDUUZkMDBkaDkzTlh5V0o3SHl0amRuUENyU1lnR0lnWGFwVHdzaVFhYUdtenVGa191LUtEeW9kejNQaFF2NjkzM040SHhMYmpBeHBLZjdkU204RWUzMFVTcmJiYm9meG1qQzFSNjI3SURyc0NsUWV4QWJtdVMwNnNDM1M4?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPMF9EaW5EZzNKMUIxVG9wMnJxa2R5eE5BTkJoejY2YmxzWkdYNWZ4VzNPRjFvMldROVFidXdhRU1BRE5JbmNfTUhvVHFVRjlDRkJsM3g5NEZjd0JVT0o3Q3Q4NUxsZFBPb0dudHQ4ZmEzTlRSM3lPWHAyTHF6OVcybkRmejc0QThiWE5WaXBR?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxOSTF6TWtTbmxvOVZEYWdiYnAzOXFLcXBwM2NkTmRodjJGOG9mQ0RFb043d0psejBwM3JwR05oOEdjZjAtYW5NUGxYRG9qZ0ZybVBUSGRGN3RYcTlFN2JXS01TSFdiR1R0WHVVNHNSdmR3VEVXQkRSSFdLZXo5S0tNN2x5SXFTMzRaVUtCeC1BZUM1LVhYdHFITzhKcjZqcUVjb1HSAacBQVVfeXFMTWFMMWw5REcwZ2pibU4wNy1fd1VkTXowN0Ntb0QyZXhocXRFcEprSDRJbUdFNFRJcHU1TG0weDJ5RUQ4eTc0WERLeUE2SjBzLVZMWlRqR201V3hRYTRZZUo0UF9uQld3M2xCY1NhMmVjMFZrMEZJdWl2UndySEJZLWdMWTk2dXd1STZXbTFMbXpaRm5TRnRIeFF4NWE2aVpuaXFhUkFVUHM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
