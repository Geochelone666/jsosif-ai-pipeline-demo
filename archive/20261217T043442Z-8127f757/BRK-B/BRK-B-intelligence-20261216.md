# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:55:47.549580+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 4, 'ai': 5, 'unknown': 9, 'irrelevant': 6})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 10 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 45.83%; oldest publication 2026-12-13

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 558.1700 |
| Return 1D (%) | 0.7073 |
| Return 1W (%) | -2.3308 |
| Return 1M (%) | -5.8497 |
| Return YTD (%) | 11.0455 |
| Return 1Y (%) | 11.6697 |
| Annualized volatility (%) | 15.1156 |
| Beta vs SPY | 0.0903 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 0.8086 |
| Downside deviation (rf=0, %) | 10.2697 |
| Sortino (rf=0) | 1.1902 |
| Historical VaR 95% (1D, %) | 1.4206 |
| Historical ES 95% (1D, %) | 2.0519 |
| Correlation vs SPY | 0.0926 |
| Tracking error vs SPY (%) | 20.6188 |
| P/E (trailing) | 15.71 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 24.46 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.43 |
| MA50 | 558.9232 |
| Close vs MA50 (%) | -0.1348 |
| MA200 | 508.8674 |
| Close vs MA200 (%) | 9.6887 |
| RSI (14, Wilder) | 41.9771 |
| MACD (12,26) | -0.7971 |
| MACD signal (9) | 2.9979 |
| MACD histogram | -3.7950 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 558.1700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.7073 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.3308 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.8497 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 11.0455 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 11.6697 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1156 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.2697 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.1902 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4206 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0519 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0926 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.6188 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.0903 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8086 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.4633 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.4251 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.7098 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.9771 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.7950 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.1348 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 9.6887 -> Clearly above the moving-average trend level.

## TAILWINDS

### Berkshire Hathaway Stock Hit Record Highs During the AI Sell-Off. Is It a Buy for 2027?
- Summary: Berkshire Hathaway Stock Hit Record Highs During the AI Sell-Off. Is It a Buy for 2027?
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQRTN1MEhsMnE0RU50bjVyaXIyanZ1c3NUeGc4SHFWcXlzejRCemVZQVhvYVRhMFdYUHZ1TFVCX2xfMUFEV19oZnRoLXptLXFfQWRuR013RE1TR3JWbEtFaGhaTDVRblIzNWNtUkJKQXllenQxc2ZyYTVmYk84dWRCTTV5eG5PeUQ5OFN3Mno1YnczMUdzd0k1OG5oYWM1VVVPcHc?oc=5>

### 30.8% of Berkshire Hathaway's $342 Billion Portfolio Is Parked in 2 Artificial Intelligence (AI) Stocks
- Summary: Berkshire allocates 30.8% of its portfolio to two AI stocks, signaling confidence in AI growth.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxOajV1NFNrNnZuUWpMOEN6bjB3RmF0Rndjd1Bvd3dRT2FrSnpsUUtFaExBc2tvb0dKa1pMaGFobEtKUFhUTWtzY29FaGdFVTRCUzFRbm54RDhHYkxITTcwUHAtdTdJZmc2MzJiTUlCN0s1eXVuNk1IZ3ZCb3FVX3lwRUpuZjJDOUw3Z2Z2UkR4UjBDZEFsNlBWQkZFT01vQjhRODhqSmJINWk5d1FiMldTbUx5c1NtZjItUjQ0anRTYlBiWVNsVVBrVnAwNmpySTBJdnc?oc=5>

### Warren Buffett Leaves Millions of Dollars to Berkshire Hathaway (BRK.B) Employees
- Summary: Buffett gifts millions to employees, enhancing morale and retention.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPSWRleVVRZENnVHZqWnZnRVB1V3FjdUt2aXJwNnlPRHR2MEh3VFRyWWpBclFFOTcydmNKRHNXWHdkb1c1cXFxNnNGVWRMR1RLRlpxajJnTEUxakZNaVhxZEtGbDhrMVdyellGcTR1V244bTM3ZEp4NVE5V0REaDBhWkxINDBtOGlzWWhodzh0S3NQdV9pZEtKM2dnNnFfQXZXZDBmZjdrbDdrd3dWSlE?oc=5>

### Warren Buffett Made Around $7 Billion Betting On China's Biggest Car Maker. Now Michael Burry Calls It "The Most Advantaged Car Company In The World" And Says The Stock Is "As Cheap As It Has Been In A Long Time"
- Summary: Buffett’s $7B bet on a Chinese car maker is praised as a value play, boosting investor sentiment.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi1AJBVV95cUxQX2MxQXhsUlVxbWdfVlVvRGItVV9TRFAyeHJXU0tkR0Z2SlBrdFRNUzAzVWN4b3F0bGxlQjk2aUlVeHRNTDdCWl90WDBlV09xdVJYczBQTjBoZHE2bHBVUndkQ1hpT3I3ZWFHWXV2SkU4TmpwRm5MVVVJQ1dNa0hGTTZmaDY5aFlCRFlfMk1kY1dZVGdwaEY2Tk9CX2I4OW16eTBiMWVHRzJfc3U5c2tsTm1oVUVtcmxiZUc4aGxyQ0dhNWM0ZHN3YkNlZlFyazZfLW5aMmM1anVmc3lIZjExazJWNEZQRTFic2dFVThBSnV0Slo4SDQ3YWlKejRfaE1NSHlHVGtpZE9wNzhRY3JmNndRV2dIVkQtVWw0ZWpTU3UyelRybzZ4QktCUlNKZDZ0MGpyVTFwYU41ektoRGZYR2NGYXlTZ1gwdU9OcFBFUGMyQ3Q5?oc=5>

## HEADWINDS

### Berkshire Hathaway At $500 Would Be A Christmas Gift (Rating Downgrade) (NYSE:BRK.A)
- Summary: Berkshire Hathaway At $500 Would Be A Christmas Gift (Rating Downgrade) (NYSE:BRK.A)
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPTGZYRXdHaE9jR1ByeDQwaUlQVE1aLWc0M1hiZUxQMjl1S1h6dzhDVUxYdU5RT0JCYkt0eHdULUhCNVlkVmJfckRMbXFvM0dXQVEzN0hYV3hTWldMdU1lMlZETm9hbGhpcHpjSFdvUnBSWEFtTU9aOFc0Ym9pZ0wxRFpEZkEyZXRuanczOXlzdlFPWUtXcFNTX1lFUHlMSFBlM05lQldEOVlQV3JDOFE?oc=5>

## CATALYSTS

### Berkshire Hathaway Held These Energy and Materials Dividend Stocks. How Safe Are the Checks?
- Summary: Berkshire Hathaway Held These Energy and Materials Dividend Stocks. How Safe Are the Checks?
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPaGI5V2N0S1JfeF8wRDdSeXk5Sk91UE9tNW10Z0hkNFM5T0FRbTN4c0Y0UFRtMFJZVzhTNG5iQXBWVVhqQ3RSUGtLbEJuYUVicGZLNndJNnpBMnM5RXpUNlRGczRNck9kLXI1anl3emFrZmVPVVNEZklJQXF5TFpnSDdRajdhMTdfcEF4cW5OOG5hVjQ3VTBBdkNjUFp5ZGZGX1NpWHdHT04?oc=5>

### Berkshire Hathaway (BRK.A) Collected A $212 Million Dividend From A Core Holding
- Summary: Berkshire Hathaway (BRK.A) Collected A $212 Million Dividend From A Core Holding
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQNjhZV01tekw1cFpwQkIwTkMyVnVpTEZLQ1kxZ045YXh0R1UxUHNQM0dueHg4MTBRdURIelBESlZzMEpnUEM2T0g0Z09lZFZwTFdJQVVoVFdMZ2cyZDBXX0ZHalY3djRJbmREcGZaSFRKeTJlNmdKMzFyZnFUNExGa0liTS1XUnBuajRDaGI5MVlPZldtZUljdjdiV3FSWFlMa1pN?oc=5>

### Buffett's will gives his children eight years to give away his Berkshire shares
- Summary: Buffett’s will allows his children eight years to donate Berkshire shares, potentially influencing future ownership structure.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPMF9EaW5EZzNKMUIxVG9wMnJxa2R5eE5BTkJoejY2YmxzWkdYNWZ4VzNPRjFvMldROVFidXdhRU1BRE5JbmNfTUhvVHFVRjlDRkJsM3g5NEZjd0JVT0o3Q3Q4NUxsZFBPb0dudHQ4ZmEzTlRSM3lPWHAyTHF6OVcybkRmejc0QThiWE5WaXBR?oc=5>

### Warren Buffett's will directs millions to long-term Berkshire Hathaway employees - report (BRK.B)
- Summary: Buffett’s will allocates millions to long-term employees of Berkshire Hathaway, supporting employee retention and loyalty.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPbFE4Uks4VWpuQnpGUzJBd1lVTllpanZ0LUxsQTFhU0tac0NUdUlBWkZLNWk0Zzk4ajJXY3NQZVBoVDNoc1h4WHJDUUZkMDBkaDkzTlh5V0o3SHl0amRuUENyU1lnR0lnWGFwVHdzaVFhYUdtenVGa191LUtEeW9kejNQaFF2NjkzM040SHhMYmpBeHBLZjdkU204RWUzMFVTcmJiYm9meG1qQzFSNjI3SURyc0NsUWV4QWJtdVMwNnNDM1M4?oc=5>

## RISKS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **15.71** | **0.00** | **-2.04** | **11.20** | **1,185,842,855,936.00 USD** | **11.67** |
| MKL | 13.03 | 1.19 | 7.30 | -11.20 | 21,964,429,312.00 USD | -16.10 |
| FFH.TO | 10.19 | 1.46 | 8.89 | 1.90 | 57,248,849,920.00 CAD | 11.80 |
| L | 14.30 | 1.13 | 8.10 | 1.90 | 20,673,486,848.00 USD | -1.44 |

Peers fetched as_of: 2026-12-16; BRK-B reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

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
- Filing date: 2026-11-09
- Revenue (latest available single quarter): 105,647,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 22,112,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1067983/000119312526452412/brka-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiogFBVV95cUxQRTN1MEhsMnE0RU50bjVyaXIyanZ1c3NUeGc4SHFWcXlzejRCemVZQVhvYVRhMFdYUHZ1TFVCX2xfMUFEV19oZnRoLXptLXFfQWRuR013RE1TR3JWbEtFaGhaTDVRblIzNWNtUkJKQXllenQxc2ZyYTVmYk84dWRCTTV5eG5PeUQ5OFN3Mno1YnczMUdzd0k1OG5oYWM1VVVPcHc?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxOajV1NFNrNnZuUWpMOEN6bjB3RmF0Rndjd1Bvd3dRT2FrSnpsUUtFaExBc2tvb0dKa1pMaGFobEtKUFhUTWtzY29FaGdFVTRCUzFRbm54RDhHYkxITTcwUHAtdTdJZmc2MzJiTUlCN0s1eXVuNk1IZ3ZCb3FVX3lwRUpuZjJDOUw3Z2Z2UkR4UjBDZEFsNlBWQkZFT01vQjhRODhqSmJINWk5d1FiMldTbUx5c1NtZjItUjQ0anRTYlBiWVNsVVBrVnAwNmpySTBJdnc?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPSWRleVVRZENnVHZqWnZnRVB1V3FjdUt2aXJwNnlPRHR2MEh3VFRyWWpBclFFOTcydmNKRHNXWHdkb1c1cXFxNnNGVWRMR1RLRlpxajJnTEUxakZNaVhxZEtGbDhrMVdyellGcTR1V244bTM3ZEp4NVE5V0REaDBhWkxINDBtOGlzWWhodzh0S3NQdV9pZEtKM2dnNnFfQXZXZDBmZjdrbDdrd3dWSlE?oc=5
- https://news.google.com/rss/articles/CBMi1AJBVV95cUxQX2MxQXhsUlVxbWdfVlVvRGItVV9TRFAyeHJXU0tkR0Z2SlBrdFRNUzAzVWN4b3F0bGxlQjk2aUlVeHRNTDdCWl90WDBlV09xdVJYczBQTjBoZHE2bHBVUndkQ1hpT3I3ZWFHWXV2SkU4TmpwRm5MVVVJQ1dNa0hGTTZmaDY5aFlCRFlfMk1kY1dZVGdwaEY2Tk9CX2I4OW16eTBiMWVHRzJfc3U5c2tsTm1oVUVtcmxiZUc4aGxyQ0dhNWM0ZHN3YkNlZlFyazZfLW5aMmM1anVmc3lIZjExazJWNEZQRTFic2dFVThBSnV0Slo4SDQ3YWlKejRfaE1NSHlHVGtpZE9wNzhRY3JmNndRV2dIVkQtVWw0ZWpTU3UyelRybzZ4QktCUlNKZDZ0MGpyVTFwYU41ektoRGZYR2NGYXlTZ1gwdU9OcFBFUGMyQ3Q5?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPTGZYRXdHaE9jR1ByeDQwaUlQVE1aLWc0M1hiZUxQMjl1S1h6dzhDVUxYdU5RT0JCYkt0eHdULUhCNVlkVmJfckRMbXFvM0dXQVEzN0hYV3hTWldMdU1lMlZETm9hbGhpcHpjSFdvUnBSWEFtTU9aOFc0Ym9pZ0wxRFpEZkEyZXRuanczOXlzdlFPWUtXcFNTX1lFUHlMSFBlM05lQldEOVlQV3JDOFE?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPaGI5V2N0S1JfeF8wRDdSeXk5Sk91UE9tNW10Z0hkNFM5T0FRbTN4c0Y0UFRtMFJZVzhTNG5iQXBWVVhqQ3RSUGtLbEJuYUVicGZLNndJNnpBMnM5RXpUNlRGczRNck9kLXI1anl3emFrZmVPVVNEZklJQXF5TFpnSDdRajdhMTdfcEF4cW5OOG5hVjQ3VTBBdkNjUFp5ZGZGX1NpWHdHT04?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQNjhZV01tekw1cFpwQkIwTkMyVnVpTEZLQ1kxZ045YXh0R1UxUHNQM0dueHg4MTBRdURIelBESlZzMEpnUEM2T0g0Z09lZFZwTFdJQVVoVFdMZ2cyZDBXX0ZHalY3djRJbmREcGZaSFRKeTJlNmdKMzFyZnFUNExGa0liTS1XUnBuajRDaGI5MVlPZldtZUljdjdiV3FSWFlMa1pN?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPMF9EaW5EZzNKMUIxVG9wMnJxa2R5eE5BTkJoejY2YmxzWkdYNWZ4VzNPRjFvMldROVFidXdhRU1BRE5JbmNfTUhvVHFVRjlDRkJsM3g5NEZjd0JVT0o3Q3Q4NUxsZFBPb0dudHQ4ZmEzTlRSM3lPWHAyTHF6OVcybkRmejc0QThiWE5WaXBR?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPbFE4Uks4VWpuQnpGUzJBd1lVTllpanZ0LUxsQTFhU0tac0NUdUlBWkZLNWk0Zzk4ajJXY3NQZVBoVDNoc1h4WHJDUUZkMDBkaDkzTlh5V0o3SHl0amRuUENyU1lnR0lnWGFwVHdzaVFhYUdtenVGa191LUtEeW9kejNQaFF2NjkzM040SHhMYmpBeHBLZjdkU204RWUzMFVTcmJiYm9meG1qQzFSNjI3SURyc0NsUWV4QWJtdVMwNnNDM1M4?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
