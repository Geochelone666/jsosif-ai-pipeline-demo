# SYY Intelligence Report

- ticker: **SYY**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/SYY/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SYY/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T03:53:52.548586+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 2, 'ai': 3, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **1** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/SYY** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 8 named publishers; 3 exact duplicates; 11 HTTPS source links; largest publisher share 36.36%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 75.8400 |
| Return 1D (%) | 0.2247 |
| Return 1W (%) | -4.1819 |
| Return 1M (%) | -2.7568 |
| Return YTD (%) | 5.9003 |
| Return 1Y (%) | 3.0203 |
| Annualized volatility (%) | 29.5929 |
| Beta vs SPY | 0.2292 |
| Max drawdown (%) | -23.9798 |
| Sharpe (rf=0) | 0.2525 |
| Downside deviation (rf=0, %) | 22.6369 |
| Sortino (rf=0) | 0.3301 |
| Historical VaR 95% (1D, %) | 2.2631 |
| Historical ES 95% (1D, %) | 4.3645 |
| Correlation vs SPY | 0.1224 |
| Tracking error vs SPY (%) | 31.7943 |
| P/E (trailing) | 20.33 |
| P/B | 9.23 |
| EV/EBITDA | 10.97 |
| Revenue growth (%) | 2.80 |
| Forward P/E (estimate) | 14.05 |
| Gross margin (%) | 18.54 |
| Operating margin (%) | 4.13 |
| Return on equity (%) | 58.74 |
| Free cash flow yield (%) | 6.45 |
| MA50 | 79.7568 |
| Close vs MA50 (%) | -4.9109 |
| MA200 | 78.7545 |
| Close vs MA200 (%) | -3.7007 |
| RSI (14, Wilder) | 36.6885 |
| MACD (12,26) | -0.7430 |
| MACD signal (9) | -0.0278 |
| MACD histogram | -0.7152 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SYY': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 75.8400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.2247 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.1819 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.7568 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 5.9003 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 3.0203 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 29.5929 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.6369 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3301 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2631 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.3645 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1224 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.7943 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.2292 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -23.9798 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2525 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.0515 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 18.5430 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 4.1330 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 58.7360 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 6.4489 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.3324 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 36.6885 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.7152 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -4.9109 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -3.7007 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Sysco Completes Acquisition of Jetro Restaurant Depot
- Summary: Sysco Completes Acquisition of Jetro Restaurant Depot
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxNRVl6dUdTZWZGUXoyMDJLUVZNWjFRaUJrRWZHbGtRX3BNOWNVem9kVW9ZME9wUURPb3BQT1hLN2x4Nkp6blhCYXhlUUNiRjNrWnpZdEtmSE1sNkw5MFNzQ2J4Y0xRa2o1RDltTUZiQ3RFZzFFbjZKSXEyV1RyeDA1ajgyWkdiaUpXbHNrc1BQdzI4RVh1NEJtZWtmWlNGV3lLSGFfTE5qVTZYcENJczg1Z0xmVThWMExRTElZQkZPLU5VeXlJR3dUWERWZ1BaaFczT2xwWUVB?oc=5>

### Sysco Corporation Completes Acquisition of Jetro Restaurant Depot for $21.6 billion and 91.5 million shares of Sysco Holdings Common Stock
- Summary: Sysco Corporation Completes Acquisition of Jetro Restaurant Depot for $21.6 billion and 91.5 million shares of Sysco Holdings Common Stock
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxQNUNxQXVMaTlicVktVmZsQXNwMlRYYXVudlgyTlBkblhHLV93eWt0azFiMnpJelNXZ0pfWnNOTzdIWDVXb3JSWDlndlNZd0ZXQWtJZnhCREVKbmdnTm5BNnJmQlliNTdNNGIwdUIwQVNnVjYxeGU5cExlbkw3cUF3Z1VydE1JMUEzb0tvVmpUV2lxWDN0elB1NTBVMXFkNGJGNTk4QlhmbHF2QVJUc2hzMzF4WWkwMWVlbGsxejBPZw?oc=5>

### Sysco Holdings (SYY): SEC Form S-8 POS filed by Sysco Corporation
- Summary: Sysco filed an S-8 POS registration statement to offer securities.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQUW1ValE2cU5RS0hZX3pBWFlEcDBtR0MyeDVWSk5zMjBLeEdhNTVfQ2IzUDNzT3hjaTM4aG9nTG9BblFsaUFsZEVwck1uekhGVy1QYkJQdkZLbGdmYVdleGR2andDZnFzOTNBSXhibWxPcmtFWUgxRFhMQ2ZTUFQ2Z1FseWRmYVVYc1E?oc=5>

### Sysco (SYY): New insider Melissa Kersey claimed no ownership of stock in the company (SEC Form 3)
- Summary: Insider Melissa Kersey disclosed no stock ownership.
- Date: 2026-12-15 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNUkZmOFpXZDh5TEozY1VndWx0UFVnOVpVSXBXNlZOUV9KSHNId1U5clQ5TkNMb19FcDF4VHdKZGFKVHIzdXdLU3FVdmJ6dUNiQnkzU29NVjFnbDA0cTJMaElNWHR0OEtqd2lJV3NoSkZaeUw5LVE0VVZIR1ZZRGhlRDdwMEcxUC1lVGZhOTVCYUhMdjJpVFRzblptUWIxdnptcmdFaw?oc=5>

### SYY: Sysco Corporation filed SEC Form 8-K: Completion of...
- Summary: Sysco filed an 8-K reporting a completion event.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOM2pmN0dqYWxtSDBtanZ1d1dESEI0WWZMLW82WHFIMXlldHpRSjk4TkN4RjlsUUhDZTl4QzlRdE1nTUtYTldDdzdaenRnQVJKSFZxLUFWR05HdVo1c2ZQOWRPWk1IcE96djdDODlnUE9mSk1mY0NFM0dqMGwzMzVRWE11Mll0MFlhQkxBaE44RkQ3ZUxZX0dzS2dyNXlQaVROLWhPbUFQcDFVYml5?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SYY** | **20.33** | **9.23** | **10.97** | **2.80** | **37,333,811,200.00 USD** | **3.02** |
| USFD | 30.24 | 5.36 | 14.99 | 2.10 | 23,244,677,120.00 USD | 42.40 |
| PFGC | 44.23 | 3.44 | 14.39 | 5.50 | 17,515,661,312.00 USD | 17.03 |
| CHEF | 49.09 | 6.80 | 20.96 | 11.20 | 4,971,286,016.00 USD | 78.05 |

Peers fetched as_of: 2026-12-17; SYY reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 21,744,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2027/Q1
- Net income (latest available single quarter): 526,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/96021/000009602126000050/syy-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi1gFBVV95cUxNRVl6dUdTZWZGUXoyMDJLUVZNWjFRaUJrRWZHbGtRX3BNOWNVem9kVW9ZME9wUURPb3BQT1hLN2x4Nkp6blhCYXhlUUNiRjNrWnpZdEtmSE1sNkw5MFNzQ2J4Y0xRa2o1RDltTUZiQ3RFZzFFbjZKSXEyV1RyeDA1ajgyWkdiaUpXbHNrc1BQdzI4RVh1NEJtZWtmWlNGV3lLSGFfTE5qVTZYcENJczg1Z0xmVThWMExRTElZQkZPLU5VeXlJR3dUWERWZ1BaaFczT2xwWUVB?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOSkltbDBPOGJGSUI5REhPQjFBR2dGeVV2QW1lcXdrUDlFcUVfbjNEZjlaUm9BMFZtWm1KTXBBbzVEUVBVaFNqNV9TVzJDWjFmcVdTRFRScFJMcUtmakRJWUQ3U1ZFUWtKUzhPNWpwRWZsV2I3OHZiUkZ3cy05QVlZQkFNLTF3ODBqQnBqbVhKWnBIbExaZ0NRWjdpa2FZTjA?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxQNUNxQXVMaTlicVktVmZsQXNwMlRYYXVudlgyTlBkblhHLV93eWt0azFiMnpJelNXZ0pfWnNOTzdIWDVXb3JSWDlndlNZd0ZXQWtJZnhCREVKbmdnTm5BNnJmQlliNTdNNGIwdUIwQVNnVjYxeGU5cExlbkw3cUF3Z1VydE1JMUEzb0tvVmpUV2lxWDN0elB1NTBVMXFkNGJGNTk4QlhmbHF2QVJUc2hzMzF4WWkwMWVlbGsxejBPZw?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxQUW1ValE2cU5RS0hZX3pBWFlEcDBtR0MyeDVWSk5zMjBLeEdhNTVfQ2IzUDNzT3hjaTM4aG9nTG9BblFsaUFsZEVwck1uekhGVy1QYkJQdkZLbGdmYVdleGR2andDZnFzOTNBSXhibWxPcmtFWUgxRFhMQ2ZTUFQ2Z1FseWRmYVVYc1E?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNUkZmOFpXZDh5TEozY1VndWx0UFVnOVpVSXBXNlZOUV9KSHNId1U5clQ5TkNMb19FcDF4VHdKZGFKVHIzdXdLU3FVdmJ6dUNiQnkzU29NVjFnbDA0cTJMaElNWHR0OEtqd2lJV3NoSkZaeUw5LVE0VVZIR1ZZRGhlRDdwMEcxUC1lVGZhOTVCYUhMdjJpVFRzblptUWIxdnptcmdFaw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOM2pmN0dqYWxtSDBtanZ1d1dESEI0WWZMLW82WHFIMXlldHpRSjk4TkN4RjlsUUhDZTl4QzlRdE1nTUtYTldDdzdaenRnQVJKSFZxLUFWR05HdVo1c2ZQOWRPWk1IcE96djdDODlnUE9mSk1mY0NFM0dqMGwzMzVRWE11Mll0MFlhQkxBaE44RkQ3ZUxZX0dzS2dyNXlQaVROLWhPbUFQcDFVYml5?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
