# DIS Intelligence Report

- ticker: **DIS**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/DIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/DIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T10:04:34.993516+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 7, 'unknown': 0, 'irrelevant': 16})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/DIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **4**; {'directional_claim_without_event_type': 2, 'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 14 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 132.9400 |
| Return 1D (%) | 2.2379 |
| Return 1W (%) | 3.3828 |
| Return 1M (%) | 13.8672 |
| Return YTD (%) | 17.7451 |
| Return 1Y (%) | 28.0769 |
| Annualized volatility (%) | 26.5792 |
| Beta vs SPY | 0.5280 |
| Max drawdown (%) | -20.2451 |
| Sharpe (rf=0) | 0.9881 |
| Downside deviation (rf=0, %) | 17.4811 |
| Sortino (rf=0) | 1.5023 |
| Historical VaR 95% (1D, %) | 2.3432 |
| Historical ES 95% (1D, %) | 3.3566 |
| Correlation vs SPY | 0.3010 |
| Tracking error vs SPY (%) | 26.3362 |
| P/E (trailing) | 23.61 |
| P/B | 2.07 |
| EV/EBITDA | 12.21 |
| Revenue growth (%) | 15.50 |
| Forward P/E (estimate) | 15.53 |
| Gross margin (%) | 38.02 |
| Operating margin (%) | 16.57 |
| Return on equity (%) | 9.13 |
| Free cash flow yield (%) | 3.28 |
| MA50 | 115.1110 |
| Close vs MA50 (%) | 15.4885 |
| MA200 | 104.7979 |
| Close vs MA200 (%) | 26.8537 |
| RSI (14, Wilder) | 74.7400 |
| MACD (12,26) | 4.7554 |
| MACD signal (9) | 4.0799 |
| MACD histogram | 0.6756 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'DIS': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 132.9400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.2379 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.3828 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 13.8672 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 17.7451 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 28.0769 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.5792 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.4811 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5023 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.3432 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3566 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3010 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.3362 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5280 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.2451 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9881 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.5262 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 38.0230 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.5650 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.1270 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.2816 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.6128 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 74.7400 -> Overbought momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.6756 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 15.4885 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 26.8537 -> Clearly above the moving-average trend level.

## TAILWINDS

### Walt Disney Stock Climbs 11% On A 6-Day Winning Streak
- Summary: Walt Disney Stock Climbs 11% On A 6-Day Winning Streak
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQSGV6NDkzVXF4akRjSV9GM3FPMTY5TTNrSkR2cHdKb2FlVEdQNkJMLXBLQTZfRzJUS1BMblVOZXBUNExzTFU4VmJ3emJIdGZRaWtrWnhteTVsRlZUaFJ5d04tUF9kOEZNWDR2aVU0X1o2SGlzNFVUVElSSzhUbWVDQ2otWm5yTWxwM3NrZndNWFI0TVJLMFJlaExUVEZJc3NwYkNmRUMtNlc2czlMZHFPbVpfUQ?oc=5>

### Walt Disney continues gains for seven straight sessions
- Summary: Reports Disney shares rising for seven consecutive trading days.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxORzczamQyQmtGX19jc3MxTjYyZDZ2eWd2WFlTQk81a2RSTElpUnZSc1hiMFdaM0R1MmYtdmNtd0tfQVJ6SVZ5NlFLekprcWkwdVlmT284OUFkTkF3LVZMNndzUnBsTmpCZ09MbFd1Q2lNVllEUXRKSVk1RTkyWjl4RklfVkFUb0FzbXdadUROSWpJQVFsaTJRbmtpMl9PUkwxOEdqS2VPQU1FZ1BOYlNHZzRYWlh0SC1GbVE?oc=5>

### Walt Disney vs. Netflix: Netflix Is Growing Faster, but Disney Is Cheaper. Which Stock Wins in 2027?
- Summary: Compares growth and valuation of Disney and Netflix stocks.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxQeDZkNl9oYWZpMTlRZ05SMnE1NWo1aFV5NGVPX1o3OERIckt0Ymh5VFd6TkpaQ2JDWW51T2NDbnJKRnY4UFdYQ0xmU3RqUDRHSF9VWld2VGl3WDk1SmNrdUM3d2pEUFNxUVl2VUJnMkpYLTBrcFJTU3M2dElnT3FsTS14MVhFRVIzTE5SOUh6Qy1vMmI1Yk40MDlnY3FObjZ5ZVkxcG5wWHpzSURjOVd0MGhmUlN0NWZPUlhpMV9NdUo4NDN1TEdmRjFrZlpxZWkxSHoyM0xzSTBDZlJqZzhLdmFn?oc=5>

### Disney Has Ripped 23% in a Year. Josh Brown Expects Avengers to Be “Gigantic.” Is It Too Late to Buy?
- Summary: Disney’s stock surged 23% this year; analysts predict continued growth driven by Avengers releases.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxOS0d4bHRhRHNiQWZvWHI1bDJEb2k2WjhHX2xHZm1mYk05T1QyQmRESnBRdUtjajI5bVNNSExXUGR2LWQ5RkpEdUdiZ0pGelBmNzE2MUtzbWJ6Qk9OSV9TVF9ZZS1tLUNIdmZNTGpCdU13S3k2RF94V0RHZGR2SXYwazZPVjQ2dG5tUl9UY0tDWGxzaXpGN1p5Mm9leTVta2FUaW4wTFkwem05SW12NnNZeEIzdVpKaEw2NnIyNFJB?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Walt Disney Appoints Doug McMillon to Board
- Summary: Doug McMillon joins Disney’s board, expanding leadership.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNVzliVWlnVzA3ZDNrZ0M3R2ZIVC1TT3hwQ2JibVRnSEZQdHNTZFl2b2tPaVFnWEs3cTZBQy1QMUJsY2FmVXY3eTM0OW9URUdKc0lpbUh0SVlsTG5nRVhyUTNPT0VQOWd6eThwb3ozQm9OeHRPcWExNnFfN1QteXhxZTdHdHZ4YVZwbm9EZzdsYlgzYTR2dkFDSkwtM0ZxYm5zOEZwb05IMGlxSkNRVVYzSWNnNTJNMXJWeFFZMEJkX1NaVWNCTmc?oc=5>

### Disney Climbs 15.2% Year to Date: Should You Hold the Stock Now?
- Summary: Disney’s year‑to‑date gain of 15.2% highlights a strong rally, yet no new corporate announcement underlies the move.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQNHhZUm9oTHFGT2x6R0o5QlgyOFpvRjZBSFlUTlB2Z2YtTzFSalFoTGZiZFBKcExBMjY1dkpxWXhzR3p4enBhTXp6bHdidXdNeWctZ2pLWUpxN0dGSExxY2dfaDNuTkRRLXowaDk0S0xIdW5vRnl2MjlkNVBITTFvNjJNY2pXc2hDUUhldDhZbTRVZw?oc=5>

### Dividend Increase Might Change The Case For Investing In Disney (DIS)
- Summary: Disney’s dividend hike could alter investment appeal.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE55TndKQkhUcW16LXdXMjg0eExqSHVrLTdwd1lFbG1KVXpGajd3UmRDWTBSbklQN2NaSXJsLWJFNFNIdThNdTZyWEhoMkZiVjg3Zld3VFE0dXE?oc=5>

### Disney Is Up 16% in a Month and Just Hit a New High. Is There Room to Run?
- Summary: Disney shares surged 16% in a month, reaching a new high, driven by market sentiment rather than corporate action.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPdmp2UzVUZzg4WlZqdWJiSFZIaHo0TFhzTktUazM1ZGNMWVhZZEZUVm9YV2lIQkhKMWhON0tEUFJremRvRzlibHRNYXU1YjZ4TXJfeWZrUEswRTg4WjVBNVJMejhqemh0X2pGd24wSnZ1UkJGTDhDZnN1SHdtMmlRRTVkVVhnam1nVVRfQjhycWRqakRpLUllVVNoVWpVdw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **DIS** | **23.61** | **2.07** | **12.21** | **15.50** | **227,065,479,168.00 USD** | **28.08** |
| NFLX | 17.05 | 8.27 | 15.76 | 11.80 | 242,191,106,048.00 USD | -41.16 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| PSKY | N/A | 0.93 | 7.95 | 0.90 | 10,992,190,464.00 USD | N/A |

Peers fetched as_of: 2026-12-07; DIS reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-17
- Revenue (latest available single quarter): 25,248,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 2,638,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1744489/000174448926000066/dis-20261003.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiswFBVV95cUxQSGV6NDkzVXF4akRjSV9GM3FPMTY5TTNrSkR2cHdKb2FlVEdQNkJMLXBLQTZfRzJUS1BMblVOZXBUNExzTFU4VmJ3emJIdGZRaWtrWnhteTVsRlZUaFJ5d04tUF9kOEZNWDR2aVU0X1o2SGlzNFVUVElSSzhUbWVDQ2otWm5yTWxwM3NrZndNWFI0TVJLMFJlaExUVEZJc3NwYkNmRUMtNlc2czlMZHFPbVpfUQ?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxORzczamQyQmtGX19jc3MxTjYyZDZ2eWd2WFlTQk81a2RSTElpUnZSc1hiMFdaM0R1MmYtdmNtd0tfQVJ6SVZ5NlFLekprcWkwdVlmT284OUFkTkF3LVZMNndzUnBsTmpCZ09MbFd1Q2lNVllEUXRKSVk1RTkyWjl4RklfVkFUb0FzbXdadUROSWpJQVFsaTJRbmtpMl9PUkwxOEdqS2VPQU1FZ1BOYlNHZzRYWlh0SC1GbVE?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxQeDZkNl9oYWZpMTlRZ05SMnE1NWo1aFV5NGVPX1o3OERIckt0Ymh5VFd6TkpaQ2JDWW51T2NDbnJKRnY4UFdYQ0xmU3RqUDRHSF9VWld2VGl3WDk1SmNrdUM3d2pEUFNxUVl2VUJnMkpYLTBrcFJTU3M2dElnT3FsTS14MVhFRVIzTE5SOUh6Qy1vMmI1Yk40MDlnY3FObjZ5ZVkxcG5wWHpzSURjOVd0MGhmUlN0NWZPUlhpMV9NdUo4NDN1TEdmRjFrZlpxZWkxSHoyM0xzSTBDZlJqZzhLdmFn?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxOS0d4bHRhRHNiQWZvWHI1bDJEb2k2WjhHX2xHZm1mYk05T1QyQmRESnBRdUtjajI5bVNNSExXUGR2LWQ5RkpEdUdiZ0pGelBmNzE2MUtzbWJ6Qk9OSV9TVF9ZZS1tLUNIdmZNTGpCdU13S3k2RF94V0RHZGR2SXYwazZPVjQ2dG5tUl9UY0tDWGxzaXpGN1p5Mm9leTVta2FUaW4wTFkwem05SW12NnNZeEIzdVpKaEw2NnIyNFJB?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNVzliVWlnVzA3ZDNrZ0M3R2ZIVC1TT3hwQ2JibVRnSEZQdHNTZFl2b2tPaVFnWEs3cTZBQy1QMUJsY2FmVXY3eTM0OW9URUdKc0lpbUh0SVlsTG5nRVhyUTNPT0VQOWd6eThwb3ozQm9OeHRPcWExNnFfN1QteXhxZTdHdHZ4YVZwbm9EZzdsYlgzYTR2dkFDSkwtM0ZxYm5zOEZwb05IMGlxSkNRVVYzSWNnNTJNMXJWeFFZMEJkX1NaVWNCTmc?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQNHhZUm9oTHFGT2x6R0o5QlgyOFpvRjZBSFlUTlB2Z2YtTzFSalFoTGZiZFBKcExBMjY1dkpxWXhzR3p4enBhTXp6bHdidXdNeWctZ2pLWUpxN0dGSExxY2dfaDNuTkRRLXowaDk0S0xIdW5vRnl2MjlkNVBITTFvNjJNY2pXc2hDUUhldDhZbTRVZw?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE55TndKQkhUcW16LXdXMjg0eExqSHVrLTdwd1lFbG1KVXpGajd3UmRDWTBSbklQN2NaSXJsLWJFNFNIdThNdTZyWEhoMkZiVjg3Zld3VFE0dXE?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPdmp2UzVUZzg4WlZqdWJiSFZIaHo0TFhzTktUazM1ZGNMWVhZZEZUVm9YV2lIQkhKMWhON0tEUFJremRvRzlibHRNYXU1YjZ4TXJfeWZrUEswRTg4WjVBNVJMejhqemh0X2pGd24wSnZ1UkJGTDhDZnN1SHdtMmlRRTVkVVhnam1nVVRfQjhycWRqakRpLUllVVNoVWpVdw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
