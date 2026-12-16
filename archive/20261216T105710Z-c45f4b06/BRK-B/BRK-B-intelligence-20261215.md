# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-15**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-15**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-16T10:59:17.497143+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 0, 'ai': 9, 'unknown': 0, 'irrelevant': 13})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 10 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-12-10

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
| P/E (trailing) | 15.71 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 24.29 |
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
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.2915 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.4564 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.7100 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 43.0256 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.5806 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.8097 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 10.4833 -> Clearly above the moving-average trend level.

## TAILWINDS

### Warren Buffett Predicted Berkshire Stock Would Rise After His Death. Here’s What Happens Now to His $157 Billion in Berkshire Shares and What It Means for BRK.B Stock.
- Summary: Buffett’s death prediction suggests future stock rise.
- Date: 2026-12-10 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOMzBhX0J2dHU4MklFZUFJdS1rOUdkNjJUaHhqYWJZVUJwaEk5WFdrcThPOFRoMUthR2hjUFFzWXRUYUhDUkpWcU14X3VoN0xLT3NLLUkxWERqeTJCa3RGLWh6TEQtMjNiQTVSa1h2RWxrbklnMWJTcXAzWlNKMnIzM3ItU0RXQVI3QXdLaGdfUDYyZUNBdWtjQjI2aGNmWlI5OXVkc1VLUFE?oc=5>

### 30.8% of Berkshire Hathaway's $342 Billion Portfolio Is Parked in 2 Artificial Intelligence (AI) Stocks
- Summary: Berkshire allocates 30.8% of its portfolio to two AI stocks, signaling confidence in AI growth.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxOajV1NFNrNnZuUWpMOEN6bjB3RmF0Rndjd1Bvd3dRT2FrSnpsUUtFaExBc2tvb0dKa1pMaGFobEtKUFhUTWtzY29FaGdFVTRCUzFRbm54RDhHYkxITTcwUHAtdTdJZmc2MzJiTUlCN0s1eXVuNk1IZ3ZCb3FVX3lwRUpuZjJDOUw3Z2Z2UkR4UjBDZEFsNlBWQkZFT01vQjhRODhqSmJINWk5d1FiMldTbUx5c1NtZjItUjQ0anRTYlBiWVNsVVBrVnAwNmpySTBJdnc?oc=5>

### Warren Buffett Made Around $7 Billion Betting On China's Biggest Car Maker. Now Michael Burry Calls It "The Most Advantaged Car Company In The World" And Says The Stock Is "As Cheap As It Has Been In A Long Time"
- Summary: Buffett’s $7B bet on a Chinese car maker is praised as a value play, boosting investor sentiment.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi1AJBVV95cUxQX2MxQXhsUlVxbWdfVlVvRGItVV9TRFAyeHJXU0tkR0Z2SlBrdFRNUzAzVWN4b3F0bGxlQjk2aUlVeHRNTDdCWl90WDBlV09xdVJYczBQTjBoZHE2bHBVUndkQ1hpT3I3ZWFHWXV2SkU4TmpwRm5MVVVJQ1dNa0hGTTZmaDY5aFlCRFlfMk1kY1dZVGdwaEY2Tk9CX2I4OW16eTBiMWVHRzJfc3U5c2tsTm1oVUVtcmxiZUc4aGxyQ0dhNWM0ZHN3YkNlZlFyazZfLW5aMmM1anVmc3lIZjExazJWNEZQRTFic2dFVThBSnV0Slo4SDQ3YWlKejRfaE1NSHlHVGtpZE9wNzhRY3JmNndRV2dIVkQtVWw0ZWpTU3UyelRybzZ4QktCUlNKZDZ0MGpyVTFwYU41ektoRGZYR2NGYXlTZ1gwdU9OcFBFUGMyQ3Q5?oc=5>

### Warren Buffett Leaves Millions of Dollars to Berkshire Hathaway (BRK.B) Employees
- Summary: Buffett gifts millions to employees, enhancing morale and retention.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPSWRleVVRZENnVHZqWnZnRVB1V3FjdUt2aXJwNnlPRHR2MEh3VFRyWWpBclFFOTcydmNKRHNXWHdkb1c1cXFxNnNGVWRMR1RLRlpxajJnTEUxakZNaVhxZEtGbDhrMVdyellGcTR1V244bTM3ZEp4NVE5V0REaDBhWkxINDBtOGlzWWhodzh0S3NQdV9pZEtKM2dnNnFfQXZXZDBmZjdrbDdrd3dWSlE?oc=5>

### Greg Abel's First Year Running Berkshire Hathaway Is Almost Over. 3 Things to Watch in 2027.
- Summary: Abel’s first year review highlights upcoming strategic focus areas for 2027.
- Date: 2026-12-15 | Impact: low | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNb3VaRHp2cjVnRlcwQUZiSGV1RkJSeWJBN0pZVi1pMjF3OEVTT0RnMEJ3eUwyUVNNOVBHTTZLZVFCbmJIOVVySXZ3ZVktR0pUUDE5ODI1OHdHcnZtWVN3R1BzVV9vaFNwb2RKZ2Q2MDdZTENkUVFvTVNwQUY1ME1CWWZ3aldTYjhFVjVaa1lZSzg3dVhjNzFRUlZ5SkFhYU5J?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Buffett’s Will Backs Up His Preference for Index Funds—and Privacy
- Summary: Warren Buffett’s will emphasizes his preference for index funds, indicating a long-term investment strategy for Berkshire Hathaway.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNYS1ZdUwxOGk3NVRuWFdGU3JFYnI3QVFoc0o2UDBOUkFIZkI4WEpfNjVZWWN0N0wza3JMS2pndGt0TlUzMlV4YURsRGFZMmdyTjRLV3lzZEhIZzdwbV9ubmhQQlZQMTl5RmZfTG04bmxRSmVSSnQxWXlaM2EwOUw4NTR2RDBQeXU2dHQ4OEZn?oc=5>

### Buffett's will gives his children eight years to give away his Berkshire shares
- Summary: Buffett’s will allows his children eight years to donate Berkshire shares, potentially influencing future ownership structure.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPMF9EaW5EZzNKMUIxVG9wMnJxa2R5eE5BTkJoejY2YmxzWkdYNWZ4VzNPRjFvMldROVFidXdhRU1BRE5JbmNfTUhvVHFVRjlDRkJsM3g5NEZjd0JVT0o3Q3Q4NUxsZFBPb0dudHQ4ZmEzTlRSM3lPWHAyTHF6OVcybkRmejc0QThiWE5WaXBR?oc=5>

### Warren Buffett's will directs millions to long-term Berkshire Hathaway employees - report (BRK.B)
- Summary: Buffett’s will allocates millions to long-term employees of Berkshire Hathaway, supporting employee retention and loyalty.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPbFE4Uks4VWpuQnpGUzJBd1lVTllpanZ0LUxsQTFhU0tac0NUdUlBWkZLNWk0Zzk4ajJXY3NQZVBoVDNoc1h4WHJDUUZkMDBkaDkzTlh5V0o3SHl0amRuUENyU1lnR0lnWGFwVHdzaVFhYUdtenVGa191LUtEeW9kejNQaFF2NjkzM040SHhMYmpBeHBLZjdkU204RWUzMFVTcmJiYm9meG1qQzFSNjI3SURyc0NsUWV4QWJtdVMwNnNDM1M4?oc=5>

### Berkshire Hathaway (BRKB) Stock Rose 34% in the Year After Charlie Munger Died. Can It Hold Up Without Warren Buffett?
- Summary: Berkshire’s Class B shares surged 34% after Munger’s death, raising questions about future performance.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQcnFFWXNYUmhDajVxWmo5Q3E0ZzZ5aGNkUWVBZS1uQWlSRzdEdXBXbm9MQ0NqMU1oQ2RrTUVGOUlEMDRXdUt4LXlJMVNFNTZlUmE4MkR3QUpDcHNLU01sLVdNUkJKeHVTaE51VkNlZmNzakYyWTRmOWZhWTctQXVlb1NkX2hVNWRTRmFHeWdGcmowdF9aN1A2M0xJUEFFWFhv?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **15.71** | **0.00** | **-2.04** | **11.20** | **1,177,514,803,200.00 USD** | **12.38** |
| MKL | 13.03 | 1.20 | 7.37 | -11.20 | 22,153,494,528.00 USD | -15.54 |
| FFH.TO | 10.22 | 1.46 | 8.91 | 1.90 | 57,435,566,080.00 CAD | 13.99 |
| L | 14.31 | 1.13 | 8.09 | 1.90 | 20,637,085,696.00 USD | -0.62 |

Peers fetched as_of: 2026-12-15; BRK-B reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-15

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

- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOMzBhX0J2dHU4MklFZUFJdS1rOUdkNjJUaHhqYWJZVUJwaEk5WFdrcThPOFRoMUthR2hjUFFzWXRUYUhDUkpWcU14X3VoN0xLT3NLLUkxWERqeTJCa3RGLWh6TEQtMjNiQTVSa1h2RWxrbklnMWJTcXAzWlNKMnIzM3ItU0RXQVI3QXdLaGdfUDYyZUNBdWtjQjI2aGNmWlI5OXVkc1VLUFE?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxOajV1NFNrNnZuUWpMOEN6bjB3RmF0Rndjd1Bvd3dRT2FrSnpsUUtFaExBc2tvb0dKa1pMaGFobEtKUFhUTWtzY29FaGdFVTRCUzFRbm54RDhHYkxITTcwUHAtdTdJZmc2MzJiTUlCN0s1eXVuNk1IZ3ZCb3FVX3lwRUpuZjJDOUw3Z2Z2UkR4UjBDZEFsNlBWQkZFT01vQjhRODhqSmJINWk5d1FiMldTbUx5c1NtZjItUjQ0anRTYlBiWVNsVVBrVnAwNmpySTBJdnc?oc=5
- https://news.google.com/rss/articles/CBMi1AJBVV95cUxQX2MxQXhsUlVxbWdfVlVvRGItVV9TRFAyeHJXU0tkR0Z2SlBrdFRNUzAzVWN4b3F0bGxlQjk2aUlVeHRNTDdCWl90WDBlV09xdVJYczBQTjBoZHE2bHBVUndkQ1hpT3I3ZWFHWXV2SkU4TmpwRm5MVVVJQ1dNa0hGTTZmaDY5aFlCRFlfMk1kY1dZVGdwaEY2Tk9CX2I4OW16eTBiMWVHRzJfc3U5c2tsTm1oVUVtcmxiZUc4aGxyQ0dhNWM0ZHN3YkNlZlFyazZfLW5aMmM1anVmc3lIZjExazJWNEZQRTFic2dFVThBSnV0Slo4SDQ3YWlKejRfaE1NSHlHVGtpZE9wNzhRY3JmNndRV2dIVkQtVWw0ZWpTU3UyelRybzZ4QktCUlNKZDZ0MGpyVTFwYU41ektoRGZYR2NGYXlTZ1gwdU9OcFBFUGMyQ3Q5?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPSWRleVVRZENnVHZqWnZnRVB1V3FjdUt2aXJwNnlPRHR2MEh3VFRyWWpBclFFOTcydmNKRHNXWHdkb1c1cXFxNnNGVWRMR1RLRlpxajJnTEUxakZNaVhxZEtGbDhrMVdyellGcTR1V244bTM3ZEp4NVE5V0REaDBhWkxINDBtOGlzWWhodzh0S3NQdV9pZEtKM2dnNnFfQXZXZDBmZjdrbDdrd3dWSlE?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNb3VaRHp2cjVnRlcwQUZiSGV1RkJSeWJBN0pZVi1pMjF3OEVTT0RnMEJ3eUwyUVNNOVBHTTZLZVFCbmJIOVVySXZ3ZVktR0pUUDE5ODI1OHdHcnZtWVN3R1BzVV9vaFNwb2RKZ2Q2MDdZTENkUVFvTVNwQUY1ME1CWWZ3aldTYjhFVjVaa1lZSzg3dVhjNzFRUlZ5SkFhYU5J?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxQSzJhUlR6Nl9oYnI4TUxiSTVrQ0dvaDQ2X3ZyakJMVk5MamI4bzFDdXZpQ3BoeVF3NklqVFNrSzNBZzNBQ2s4SHNtMExqbXpOejFVZ1lxRFdkUm8zdUJqQmIyNElubVp3VDBkbzVxaVB4anZQWmV0QlJuSzZ5SjZpYzJHVllFdWFGWjRyZmdRTzJRajJUMWI1bTY0UUsxeUtKSVJfSl9ZdGt6M0JfRjJmUDVHWlc2QVFESld6QmtxdWx6TTI2aEU1UUFJYUZaZw?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNYS1ZdUwxOGk3NVRuWFdGU3JFYnI3QVFoc0o2UDBOUkFIZkI4WEpfNjVZWWN0N0wza3JMS2pndGt0TlUzMlV4YURsRGFZMmdyTjRLV3lzZEhIZzdwbV9ubmhQQlZQMTl5RmZfTG04bmxRSmVSSnQxWXlaM2EwOUw4NTR2RDBQeXU2dHQ4OEZn?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPMF9EaW5EZzNKMUIxVG9wMnJxa2R5eE5BTkJoejY2YmxzWkdYNWZ4VzNPRjFvMldROVFidXdhRU1BRE5JbmNfTUhvVHFVRjlDRkJsM3g5NEZjd0JVT0o3Q3Q4NUxsZFBPb0dudHQ4ZmEzTlRSM3lPWHAyTHF6OVcybkRmejc0QThiWE5WaXBR?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPbFE4Uks4VWpuQnpGUzJBd1lVTllpanZ0LUxsQTFhU0tac0NUdUlBWkZLNWk0Zzk4ajJXY3NQZVBoVDNoc1h4WHJDUUZkMDBkaDkzTlh5V0o3SHl0amRuUENyU1lnR0lnWGFwVHdzaVFhYUdtenVGa191LUtEeW9kejNQaFF2NjkzM040SHhMYmpBeHBLZjdkU204RWUzMFVTcmJiYm9meG1qQzFSNjI3SURyc0NsUWV4QWJtdVMwNnNDM1M4?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQcnFFWXNYUmhDajVxWmo5Q3E0ZzZ5aGNkUWVBZS1uQWlSRzdEdXBXbm9MQ0NqMU1oQ2RrTUVGOUlEMDRXdUt4LXlJMVNFNTZlUmE4MkR3QUpDcHNLU01sLVdNUkJKeHVTaE51VkNlZmNzakYyWTRmOWZhWTctQXVlb1NkX2hVNWRTRmFHeWdGcmowdF9aN1A2M0xJUEFFWFhv?oc=5
- https://news.google.com/rss/articles/CBMipAJBVV95cUxNS25jRnZXaC16d0lEOTRfdktHRFBCR2lDM1ZnR1BVeWJsT00tcnlUazBWYm85QjYwVXdxUkk5cDUycTNjTjdtbWVZOFZWdnNDMGNYS3Q3Sk9fR0VmLV9nRHVRcmxrby13ZmJ1UFVGbnF3akJhTFhOVXI1MkpLRUNyU19hTVZkcUg2U0JTN04xazdyWURhMFZ5SU9JeTRVOWtVa2JMZDFaM0VUUU5kbWFnRFZuX1haMzF5WHQyY0R6X09tR0VWa0Vva25pd2NpZ25RX3hxTzNjVnJnLW9RN3B6T3BxMDlQaUlvNUZXS3J3b25zTF9wbEFaU21LVWppX2tESXNrZDJRUTUzTDZ1WlNEU04wdl9xU3FYWVNNRWlJcmZsY2Q0?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
