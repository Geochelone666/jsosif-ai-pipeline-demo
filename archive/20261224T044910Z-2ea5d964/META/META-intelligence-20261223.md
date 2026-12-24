# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-22**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T05:06:23.375587+00:00**
- AI status: **Partial: 1 headline remains unclassified and excluded from research conclusions**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 5, 'ai': 10, 'unknown': 1, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 12 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 30.43%; oldest publication 2026-12-18

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 732.0400 |
| Return 1D (%) | 1.3218 |
| Return 1W (%) | 11.2996 |
| Return 1M (%) | 30.6254 |
| Return YTD (%) | 11.2705 |
| Return 1Y (%) | 11.0333 |
| Annualized volatility (%) | 43.5955 |
| Beta vs SPY | 1.3343 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.4567 |
| Downside deviation (rf=0, %) | 28.6390 |
| Sortino (rf=0) | 0.6952 |
| Historical VaR 95% (1D, %) | 3.9703 |
| Historical ES 95% (1D, %) | 5.8106 |
| Correlation vs SPY | 0.4844 |
| Tracking error vs SPY (%) | 38.5049 |
| P/E (trailing) | 24.91 |
| P/B | 6.85 |
| EV/EBITDA | 16.34 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 20.54 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 0.90 |
| MA50 | 649.1364 |
| Close vs MA50 (%) | 12.7714 |
| MA200 | 627.8903 |
| Close vs MA200 (%) | 16.5872 |
| RSI (14, Wilder) | 68.2215 |
| MACD (12,26) | 21.6438 |
| MACD signal (9) | 11.8225 |
| MACD histogram | 9.8213 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 308, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 732.0400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.3218 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 11.2996 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 30.6254 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 11.2705 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 11.0333 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.5955 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.6390 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6952 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.9703 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8106 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4844 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 38.5049 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3343 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4567 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.5360 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9026 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.9137 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 68.2215 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 9.8213 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 12.7714 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 16.5872 -> Clearly above the moving-average trend level.

## TAILWINDS

### Meta Stock Has Jumped 11% in 7 Trading Days as Regulators Target Its Big AI Bet. Should You Buy Now or Wait?
- Summary: Meta Stock Has Jumped 11% in 7 Trading Days as Regulators Target Its Big AI Bet. Should You Buy Now or Wait?
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxQdXhTUWRvaHBxOHpNWTA2eUJ4eTV4TXItT0FsRjhjREwzdk1CM3hGR2JBVjh3UzE1UmhJSWNUVXRRRUZ6RUJkZkFOVHkzZU1UNndnUnhQUlEyY3RjN2tIUlR2ODRIQnp2ZjZYMFVvV255WU1xZm1wZXlVUWkzeC1BRmFUTDZXcFRNMkpfX0h3Ukd2dFcwcWRoeEhiVW1JLTVkNlhwaW1oY2M5VlV3RkpKUWpOcGtFT2tIYnZyQjNRdElVYVBEaWRMZmYtZ1FaR1hjaDRNVG5BM0tMWHdVT2pnWlJR?oc=5>

### Why the Market Dipped But Meta Platforms (META) Gained Today
- Summary: Meta’s stock rose today despite a broader market dip.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNSzNKb1UxQmVJc0g2ZnZBSTdZbVlNcG01ZjhqWmVDczNDYTRadkdaTTA1UUtoRVBQNXJVbU1Nd0RZelZjZ09QR3o1Q3A0SXEwMnd2S3NDSWdfd1VUTGVsOUYxcGtNSkgzVG1UQl80bzVYZGJkbEhiMXhqaGoybzBlWEtVMzBVT0gwT091MQ?oc=5>

### Meta Just Gained 11% in a Week as AI Stocks Bounced: Take Profits, or Buy More?
- Summary: Meta shares rose 11% amid AI rally, prompting profit-taking debate.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQcjZiYW9wTVJJekEza0VqS1FUbW5hY3hkTkZNekVKTHZjaGZwNFR0Vk12Um9Pdk5wQkhtMWtVRVM5ZDNiMXdRT2ZpY0t5TFpJdTZIUkRDbzhISlI5YWpWM0FOZlhmV1VVcFdMTlYyRDh4RWtLbTZHTi1BaWdiTEE4QXNTZ19scVJVZUZPVlRxRGFhTDNhNmNkdDgtSXFUTDkwa245QnYyUWIxLTl6UzhRS3VncmI?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Meta Stock Rides Winning Streak. Why Analyst Says Rising Muse Costs Could Be Good Thing.
- Summary: Meta Stock Rides Winning Streak. Why Analyst Says Rising Muse Costs Could Be Good Thing.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxOZ1QzbXA2bURsb1BmV0tKbkYtWUhuV0ZSRWZWZkR1NTJWS0JKblJWZndtY0U5dVlSLXZ0eDFUSVZfZ01sNFA0cVR6a0otWldwaXZBU0hJdFFDU0Q3S3FsdUxhQ2ZlblpjalhDb2lFZ0RKbEZSS1pRSE5GMk1EQXQ1M0pR?oc=5>

### Meta Platforms, Inc. (NASDAQ:META) Stock Has Average Price Target of $831.14 According to Analysts
- Summary: Meta Platforms, Inc. (NASDAQ:META) Stock Has Average Price Target of $831.14 According to Analysts
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxOY3BpUUV3NUVMSTZVOTdaS1NsX3U2blcyTFdwZTdvUFkzMjBFT1dsbFZfOWVfM28zS2o1WUlRV2w5RFJDTnptTnA3MW13QWdxb2FXTThnOC1RSVpwSXBSYi1EZ0JUVnhFQWhtRFNiZTJPTXpNUjJRdlE4X3NyZE1xM1hOX1c4d00yZkJ4dlpOZkxsR1ZYMHVUV2ZodFlzLUlENG1FWG9oREh0MWFLeVcyZzFjLXdxVXlscm9aM2ExUVJpbHZTTm1pWHpMWS1sSkR6Nmx1bWlnTG16NGdBam5QcXBLdFluelc2VnYyNQ?oc=5>

### Meta Stock Rises Despite Price Target Cut on Muse AI Costs
- Summary: Meta Stock Rises Despite Price Target Cut on Muse AI Costs
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQb2RYZGZnMXd6M0MtMWEzMWthTGQxSFE0U2NVWi1JRjN0aTUyeDRfNkNyXy1fY2JMMExIb2hwNjNkMVY4TWFMaVpMbU9jZl9Ga2JPUTJwd2dnbEdHYm5yaVpFYThNbDgzdDhJSElWWTlid2RyNXpsTWk3dDloVjlwempZbmdBeGg4TVhBMkx4elAtdWEtYnJCYzBGbEpXR0pjTjVNeHoxQXNOeGx0TUhWMU1WRGVHNUEwaVl3?oc=5>

### Meta’s 2027 Enterprise AI Push: Big Market, But Long Road to Revenue
- Summary: Meta’s 2027 Enterprise AI Push: Big Market, But Long Road to Revenue
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQRGRMTzdLZklPQVU5S2FObW1uU3ZKWm05aXFYZ0VVc3BMXzFvVmQxWnVtYnRWcHdzSURfRkc0Q29HRnZpRk11Mnh4bGRsVUxZZUZIVVIzMWk1ZXNvd25wSko4T3EwWG0zUXVaRHdNR2VuQmQtNjVtR1d3U3RBbDJkcU5td21MMThZcS1GenV1WmJ3NGNXSWtv?oc=5>

### What's Going On With Meta Platforms Stock Monday?
- Summary: Discussion of Meta's stock performance on a specific day.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQOUhILUZDeDlTazV6Wm42MjhyWGlmVGZkUWFObF9OcTA1b0haWlU2cE1uc0Nqd0VfcWJDQzFpTXBmOWxyd20wdzBtVHdOdVNhbEJqQlBSY296VG1pWVlzdjJKVy1oaHhLSktyYThvRkFVcHptdnBGeDhBbDctZXFHWks4akxoclppeWtkejZNWi16RThVamZKcUJMYTQyQ3AtSDN4bA?oc=5>

### Meta Platforms, Inc. (META) Is a Trending Stock: Facts to Know Before Betting on It
- Summary: Overview of Meta's current market status.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOU3g4VXpQdkV1YVI5OTN2dkhFWEh5Y0RFQnlUY2RyUjVpdHJfTmhfSHFBMFpfeUxXeHU2dXo1TTh3Qks2UHJna3g3RG1lSHJGOHlrSkpuNF9aeVdQc3l6VTJycnZiN3lLSVY2U0ZzWjFJdW82VEFlVjV2bzZQX2lpc1JpcVp2d0ZiMlJGQUVCMmU3VUJBNWpzeTJvWE12dw?oc=5>

### Meta Stock and 2 AI Infrastructure Leaders Backed by Data Center Spending
- Summary: Meta's data center investment alongside AI leaders.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPcG1rbzRQU3NqWm5TXzl2bU1lMHhpX2swNE5uWnJjZzJNYVotSlJwRG81NG9NNkNTam81eXJoaWd1SElLMmZVbE1XWURGSzRQLXU2dWdYeG5TUDQxLU5YbG9zLUR2dXZVUHBIbTkwcGNtcTkzWlltbDFIeFBiZmtQV3k1dDVWTDhqR25BME1tS3lIVW5ZdWlfcGJR?oc=5>

### 6 AI Stocks to Buy for 2027, According to Citi: Amazon, Alphabet, Meta, 3 Surprises
- Summary: Citi recommends Meta as a 2027 AI investment, highlighting its growth prospects.
- Date: 2026-12-23 | Impact: medium | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxOYjhEZ216bzV5RlV4SS1GSHVfUUJqekc4MFRhMmNjQUFFVGhLS0JWWEFhV1dYa3lXTC1LWDkyYWplZDhwMWo5ZWV4QWJyQ05iWHQ0YTJ4a1VFVF8xWkdJMEp3UThNOG51blF2UGxUdFZJckM3YmFoamptS3BpLVVlYnFieVFPN0FVYTBHZ3hyeGUwYWVIazBYLWRYdGgzaHZkaTAtQkZB?oc=5>

### Apple vs. Meta Platforms: Which AI Stock Has the Edge Right Now?
- Summary: Analyst comparison positions Meta favorably in current AI market.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQcnQ1UGdEcUVsdWYyVmhyMGM5YlBObVhsRndKb0lHWlhTYUkwUGpwQV8tT2lMREdWMzRXaVlvWC1XaGtwc3RNN2VJcWNjTndlaDBuaTJZekVrNUZBVWNuZkVINnJLVHluLURNQ2p4WGRSVGRpY1FjSDZIbzFOXzhhSlEwSkdqdlNEQUctM1pud3FpQmJtbmtxekM1R1d6aVFxejdkUQ?oc=5>

### Meta Platforms (META) Is Drawing Fresh Attention So What Is Behind It?
- Summary: Explores factors driving renewed investor interest in Meta.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOQTVaaHZna1F4RkpDc01YeFJhMGJDY3Uxd1BFQ2lNLWFlWTVpMTkwQU4tcGJldWg1d25vRDNraWtRdHZqQ2hFZTVfLTNkc3duOHp2eUVzRGxuUGVOZ0VkS2w3M2VrNFpDUWY1SFZXSjNJcFNTajA4YUJLMHg2cHdHWWxLYXJubFVxa3NQcnlVZWVGczdTSHRFZzZzVmN3eHc?oc=5>

### RBC Names Meta a 2027 Best Idea as Meta Stock Rises 3%
- Summary: RBC designates Meta as top 2027 pick, citing strong fundamentals.
- Date: 2026-12-21 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPNnk5bEh6RkswdC1rSXFXT1A3dVRtNGg3VGtmbHpKbDM0eDN5VUFPc1hzclI3RVk2LUEzeGVsVHNoOU9Lc0dSTHhzVHNrMDQ1OXF6MXpNQjI5aGNuUWpGa0hmSUh5SVFJUWZIYWRXWXlTMUFVcW9LRUxQY01ORDhGUFpQOVYtQ0FfSW9SdXhSWm04S0E?oc=5>

### Morgan Stanley ties Meta stock’s 2027 test to an AT&T bond gap
- Summary: Morgan Stanley links Meta’s 2027 outlook to AT&T bond market dynamics.
- Date: 2026-12-23 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQd3g4Y2FSSW10dHlrVVg2el9wcDhNMFl3T0VhRml4dkhZMHRXT0NJSElqX29HS3NRN2VsUkY3SWJ0S0FqNEY2ajMyOFM3cVpWQjRzNmdITlZ6SkNET1dnYlBkWHVUalQ4NzdlRG1FMDRoNFgtUmxLbk9jVjEtWDFyOWp5TE55TlVSRnU1Z1R6eW9ZX0dwaUE?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **24.91** | **6.85** | **16.34** | **26.10** | **1,866,618,372,096.00 USD** | **11.03** |
| GOOGL | 15.13 | 5.39 | 18.66 | 24.70 | 3,558,129,532,928.00 USD | -7.68 |
| SNAP | N/A | 4.48 | 60.22 | 14.30 | 10,048,676,864.00 USD | -25.94 |
| PINS | 85.25 | 3.77 | 38.70 | 11.90 | 11,733,969,920.00 USD | -21.56 |

Peers fetched as_of: 2026-12-23; META reuses existing data (market data as_of: 2026-12-22); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-23

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-22
- Revenue (latest available single quarter): 13,727,000,000.00 USD; period 2018-07-01/2018-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 9,860,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi4gFBVV95cUxQdXhTUWRvaHBxOHpNWTA2eUJ4eTV4TXItT0FsRjhjREwzdk1CM3hGR2JBVjh3UzE1UmhJSWNUVXRRRUZ6RUJkZkFOVHkzZU1UNndnUnhQUlEyY3RjN2tIUlR2ODRIQnp2ZjZYMFVvV255WU1xZm1wZXlVUWkzeC1BRmFUTDZXcFRNMkpfX0h3Ukd2dFcwcWRoeEhiVW1JLTVkNlhwaW1oY2M5VlV3RkpKUWpOcGtFT2tIYnZyQjNRdElVYVBEaWRMZmYtZ1FaR1hjaDRNVG5BM0tMWHdVT2pnWlJR?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNSzNKb1UxQmVJc0g2ZnZBSTdZbVlNcG01ZjhqWmVDczNDYTRadkdaTTA1UUtoRVBQNXJVbU1Nd0RZelZjZ09QR3o1Q3A0SXEwMnd2S3NDSWdfd1VUTGVsOUYxcGtNSkgzVG1UQl80bzVYZGJkbEhiMXhqaGoybzBlWEtVMzBVT0gwT091MQ?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQcjZiYW9wTVJJekEza0VqS1FUbW5hY3hkTkZNekVKTHZjaGZwNFR0Vk12Um9Pdk5wQkhtMWtVRVM5ZDNiMXdRT2ZpY0t5TFpJdTZIUkRDbzhISlI5YWpWM0FOZlhmV1VVcFdMTlYyRDh4RWtLbTZHTi1BaWdiTEE4QXNTZ19scVJVZUZPVlRxRGFhTDNhNmNkdDgtSXFUTDkwa245QnYyUWIxLTl6UzhRS3VncmI?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxOZ1QzbXA2bURsb1BmV0tKbkYtWUhuV0ZSRWZWZkR1NTJWS0JKblJWZndtY0U5dVlSLXZ0eDFUSVZfZ01sNFA0cVR6a0otWldwaXZBU0hJdFFDU0Q3S3FsdUxhQ2ZlblpjalhDb2lFZ0RKbEZSS1pRSE5GMk1EQXQ1M0pR?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxOY3BpUUV3NUVMSTZVOTdaS1NsX3U2blcyTFdwZTdvUFkzMjBFT1dsbFZfOWVfM28zS2o1WUlRV2w5RFJDTnptTnA3MW13QWdxb2FXTThnOC1RSVpwSXBSYi1EZ0JUVnhFQWhtRFNiZTJPTXpNUjJRdlE4X3NyZE1xM1hOX1c4d00yZkJ4dlpOZkxsR1ZYMHVUV2ZodFlzLUlENG1FWG9oREh0MWFLeVcyZzFjLXdxVXlscm9aM2ExUVJpbHZTTm1pWHpMWS1sSkR6Nmx1bWlnTG16NGdBam5QcXBLdFluelc2VnYyNQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQb2RYZGZnMXd6M0MtMWEzMWthTGQxSFE0U2NVWi1JRjN0aTUyeDRfNkNyXy1fY2JMMExIb2hwNjNkMVY4TWFMaVpMbU9jZl9Ga2JPUTJwd2dnbEdHYm5yaVpFYThNbDgzdDhJSElWWTlid2RyNXpsTWk3dDloVjlwempZbmdBeGg4TVhBMkx4elAtdWEtYnJCYzBGbEpXR0pjTjVNeHoxQXNOeGx0TUhWMU1WRGVHNUEwaVl3?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQRGRMTzdLZklPQVU5S2FObW1uU3ZKWm05aXFYZ0VVc3BMXzFvVmQxWnVtYnRWcHdzSURfRkc0Q29HRnZpRk11Mnh4bGRsVUxZZUZIVVIzMWk1ZXNvd25wSko4T3EwWG0zUXVaRHdNR2VuQmQtNjVtR1d3U3RBbDJkcU5td21MMThZcS1GenV1WmJ3NGNXSWtv?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQOUhILUZDeDlTazV6Wm42MjhyWGlmVGZkUWFObF9OcTA1b0haWlU2cE1uc0Nqd0VfcWJDQzFpTXBmOWxyd20wdzBtVHdOdVNhbEJqQlBSY296VG1pWVlzdjJKVy1oaHhLSktyYThvRkFVcHptdnBGeDhBbDctZXFHWks4akxoclppeWtkejZNWi16RThVamZKcUJMYTQyQ3AtSDN4bA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOU3g4VXpQdkV1YVI5OTN2dkhFWEh5Y0RFQnlUY2RyUjVpdHJfTmhfSHFBMFpfeUxXeHU2dXo1TTh3Qks2UHJna3g3RG1lSHJGOHlrSkpuNF9aeVdQc3l6VTJycnZiN3lLSVY2U0ZzWjFJdW82VEFlVjV2bzZQX2lpc1JpcVp2d0ZiMlJGQUVCMmU3VUJBNWpzeTJvWE12dw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPcG1rbzRQU3NqWm5TXzl2bU1lMHhpX2swNE5uWnJjZzJNYVotSlJwRG81NG9NNkNTam81eXJoaWd1SElLMmZVbE1XWURGSzRQLXU2dWdYeG5TUDQxLU5YbG9zLUR2dXZVUHBIbTkwcGNtcTkzWlltbDFIeFBiZmtQV3k1dDVWTDhqR25BME1tS3lIVW5ZdWlfcGJR?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOYjhEZ216bzV5RlV4SS1GSHVfUUJqekc4MFRhMmNjQUFFVGhLS0JWWEFhV1dYa3lXTC1LWDkyYWplZDhwMWo5ZWV4QWJyQ05iWHQ0YTJ4a1VFVF8xWkdJMEp3UThNOG51blF2UGxUdFZJckM3YmFoamptS3BpLVVlYnFieVFPN0FVYTBHZ3hyeGUwYWVIazBYLWRYdGgzaHZkaTAtQkZB?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQcnQ1UGdEcUVsdWYyVmhyMGM5YlBObVhsRndKb0lHWlhTYUkwUGpwQV8tT2lMREdWMzRXaVlvWC1XaGtwc3RNN2VJcWNjTndlaDBuaTJZekVrNUZBVWNuZkVINnJLVHluLURNQ2p4WGRSVGRpY1FjSDZIbzFOXzhhSlEwSkdqdlNEQUctM1pud3FpQmJtbmtxekM1R1d6aVFxejdkUQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOQTVaaHZna1F4RkpDc01YeFJhMGJDY3Uxd1BFQ2lNLWFlWTVpMTkwQU4tcGJldWg1d25vRDNraWtRdHZqQ2hFZTVfLTNkc3duOHp2eUVzRGxuUGVOZ0VkS2w3M2VrNFpDUWY1SFZXSjNJcFNTajA4YUJLMHg2cHdHWWxLYXJubFVxa3NQcnlVZWVGczdTSHRFZzZzVmN3eHc?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPNnk5bEh6RkswdC1rSXFXT1A3dVRtNGg3VGtmbHpKbDM0eDN5VUFPc1hzclI3RVk2LUEzeGVsVHNoOU9Lc0dSTHhzVHNrMDQ1OXF6MXpNQjI5aGNuUWpGa0hmSUh5SVFJUWZIYWRXWXlTMUFVcW9LRUxQY01ORDhGUFpQOVYtQ0FfSW9SdXhSWm04S0E?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQd3g4Y2FSSW10dHlrVVg2el9wcDhNMFl3T0VhRml4dkhZMHRXT0NJSElqX29HS3NRN2VsUkY3SWJ0S0FqNEY2ajMyOFM3cVpWQjRzNmdITlZ6SkNET1dnYlBkWHVUalQ4NzdlRG1FMDRoNFgtUmxLbk9jVjEtWDFyOWp5TE55TlVSRnU1Z1R6eW9ZX0dwaUE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
