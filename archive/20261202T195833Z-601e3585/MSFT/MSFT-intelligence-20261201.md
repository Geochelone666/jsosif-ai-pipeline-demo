# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:06:21.080752+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 2, 'ai': 6, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 10 named publishers; 0 exact duplicates; 18 HTTPS source links; largest publisher share 22.22%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 475.4600 |
| Return 1D (%) | -2.4097 |
| Return 1W (%) | -4.1662 |
| Return 1M (%) | -8.7240 |
| Return YTD (%) | -0.8724 |
| Return 1Y (%) | -1.5078 |
| Annualized volatility (%) | 34.0925 |
| Beta vs SPY | 0.9092 |
| Max drawdown (%) | -27.9702 |
| Sharpe (rf=0) | 0.1224 |
| Downside deviation (rf=0, %) | 21.9500 |
| Sortino (rf=0) | 0.1901 |
| Historical VaR 95% (1D, %) | 2.8530 |
| Historical ES 95% (1D, %) | 4.1000 |
| Correlation vs SPY | 0.4005 |
| Tracking error vs SPY (%) | 31.2690 |
| P/E (trailing) | 24.83 |
| P/B | 7.51 |
| EV/EBITDA | 17.50 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 19.66 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.08 |
| MA50 | 517.9494 |
| Close vs MA50 (%) | -8.2034 |
| MA200 | 444.5187 |
| Close vs MA200 (%) | 6.9606 |
| RSI (14, Wilder) | 34.3635 |
| MACD (12,26) | -10.5417 |
| MACD signal (9) | -6.8177 |
| MACD histogram | -3.7240 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 475.4600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.4097 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.1662 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -8.7240 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -0.8724 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -1.5078 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.0925 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9500 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.1901 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8530 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1000 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4005 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.2690 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9092 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.9702 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1224 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.6593 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0847 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.8346 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 34.3635 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.7240 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -8.2034 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.9606 -> Clearly above the moving-average trend level.

## TAILWINDS

### Microsoft Stock (MSFT) Rises 0.7% to $496.13 (Nov 24)
- Summary: Microsoft Stock (MSFT) Rises 0.7% to $496.13 (Nov 24)
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxQM0luQzAyX0lFeUV4bmJjZk9IRk94QlJyQms0OTl1SXpmeVBaSDdkcmJqVXF3YzhSZHJVY0xmeC05SlBld1RmbUg3N2ExaDhQa0thLUF6VXVjeDg2dEpQckJaSzhnV0ZDTWdTTzdrY2JyRVRJQndfQVdMdUdRRTlLa1FuLTM?oc=5>

### Microsoft: The CapEx Is Turning Into $196 Billion Of Cash From Operations
- Summary: Microsoft’s capital expenditures are generating significant cash flow, indicating strong operational efficiency.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxNQWFJd3hGSlp5YnRSeEhtQ2ZxMDlvc1FkN01BY3VnVnI4UnRYdGNpcThjWks0UFhxazA1cnd2X1pkRUVmOTZjb2QyNGtLRlE3VWtTQmJrYjFSYUpLd2Q1LVVydE5BZVh5REVLQzJmY1FUTGxscWlUOGJWZ3dxRzI0WXdrQUU3TWJtbXNTX3NpaE9WMEh0VEpNR2Y1aldIRHhmdHVDcGxKWjNVanBIcVZCTmlR?oc=5>

## HEADWINDS

### Microsoft Stock (MSFT) Falls 1.1% to $487.20 (Nov 30)
- Summary: Microsoft Stock (MSFT) Falls 1.1% to $487.20 (Nov 30)
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxPWjd4bU5EdHZuT3lNSEYycmFhRUF5bnU1cWgzMXkxN1RFTjlLWGw3QXFwSnBtVGtBeE0tY1lzWjFyRF9FOU51QUhuUzJLWnVWVnhJdkoyaGtReTNyRnZnRmtqZS14Rk9QYmJvbEFEU01yOGNmRnNfNFRLRkw4MDZqcVNNZw?oc=5>

### Cloud Outage Might Change Microsoft (MSFT) Stock Narrative
- Summary: A cloud outage could negatively affect MSFT’s stock narrative.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNZWFuWEYxZnpmZ0h5aTE4TGpqZ1VwV2ZxRE9LSnNiYmRIY21nMFhKTWRlLVZabF9SVDBLT3VRc3p5cVNZMmFjVFBkLTF3UERQaWhUUktLV2QwazVHUHBuMk9qUU00UDM5MjdYNlRDVl8yQWVicE02R0NPbnYwWUFCMWRCN2Vzd0FKbG5YUG5yXzRla0NoMVF0NjBoNEp4NlFoQVI4WnMtMmVVVGZ6a2tmOFRzTW1ZeGY5UlA4SkVFX0J6UdIBxwFBVV95cUxQYXNEWnh3XzhqWl9sLVhaekhvbjNsWnM1WHZUSzk1aHBubjR1ZEN4b21oaGNTejgzY3RHTzNmZ3ZrTGUyQWR4TmxXOXp4Zzl2RVNBWTB6VTIwWmc5V1YyZkd0cU0yUEFtam5FTWtlLS03blY0QXRLajJnQ1ZmcE12dU1SNEt6ckFVSi02S2pTZ2hfWUlnb3FYbmh1eEpCQkUtbGNPYUZvRzRRYXoxU0NzZjZ2VmNlejIzUFVzQ1R6YjJ3a1RfbVcw?oc=5>

## CATALYSTS

### Microsoft weighs Arkane Lyon sale as Blade development faces delays (MSFT:NASDAQ)
- Summary: Microsoft considers selling Arkane Lyon amid Blade development delays.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOaUxNOGJPQ1dpWk01NDFvVWl6ZG1VYi1BQnFIN1AtWjg1NDlfNEx4WGxjVWpTaGh4SWFPcHFLRUpTVV9LNzFqdkhpS0dfNlN2UnJkMDNKYjV1UXFWVDZjMlh6d3ZKREhxeXBKR2lnZHlFWlBnWmlXbmlOOFRmbHRQRlpxOWlUSEswemZYZ1BnRFp1TEVEeFpEU1V2a19ER1Rwb0UtN2txT2I?oc=5>

### Microsoft (MSFT) accounting chief Jolla held 80,677 shares after giving up 442 for the exercise price or taxes.
- Summary: Accounting chief Jolla retained 80,677 shares after exercising options.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPQS1naGpveThsR3hlU1JFenMxYVJlRmQxTHRqck1vVWk0LVlLd1VPQjM0NzJUVDQ1ZnU4R1BNMkZ4NHpxTGdCV1RYeGUzY3BrMXZybkNJc0gwZkMtTENLQ3Fsd0tQQmd0SXNXNWpwZXYxcDFrRUlLdEJkV2lTVmZ5VnI0MnR4VFFjLWoyTmJXYkE0eXRrY0xfcjRwYmp2R1ZkMUNqcHRUZ3ZwTUNC?oc=5>

### Amy Coleman gave up 449 shares of Microsoft (MSFT) at $492.85 each to cover the exercise price or a tax liability.
- Summary: Amy Coleman forfeited 449 shares to cover exercise price or taxes.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPT3VjV3dBOGJlLXZoRTlyVXJvemJYN0Rsa2V5SHByS3k5V3NqOExleEtmR0p5ejF2N2IzVVpEZVhGdTBTZXlGZ2NsTDcyNkNxdUptYUlEeHA5RFlqX25FcUtLMWFXVXFJb2REYlBaOE4xQ3R1QkR5NDdrN0R4cm84ODdPSE4yVHhiNGxUT3dDTzd4LUVQeFhHY05CZzlNMGxiWHFKT1RhY1lYWkpP?oc=5>

### Bill Gates Parted With Most of His Microsoft Shares. Steve Ballmer Kept Most of His Through a 33% Fall, and They Now Pay Him About $3 Million a Day
- Summary: Bill Gates sold most shares; Ballmer retained majority amid share price drop.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgJBVV95cUxQd1Bta25oY19IVlp3azNuLWRBdElOVkU1TDB4Q3dUbUY5Q1JlMXFZRk16cVdqRHR4aHdYTlFIb3pVaWU5cDRCWkllX2NoMjlzVVRyT3BYamZuOTFBc3Bhc2VZTV9ENms5OEJUZkVpZmV1UUE3bWJfRGhlOE1hUEZYSHZFRDVhNURLVVpKMVYwLTctVkwxUkZ3N1lnMnB1d3gtQUQzWXJmRUFYdHlDcVFDSVNnX3pjeG0yaEwtbVRoUFJFbktmLXNoakxDc3RyaGdKOWJKVnhncTdQWHFNUnowOHgwUFpUN0RMU25xNGhfMjFZRFpMdnJGSTR1ZlMwTnVERDhFcFA3d0t4eERXQ1cwR1JPVGJMdw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **24.83** | **7.51** | **17.50** | **18.80** | **3,533,605,961,728.00 USD** | **-1.51** |
| ORCL | 17.15 | 5.29 | 13.58 | 29.60 | 337,460,723,712.00 USD | -44.91 |
| GOOGL | 15.18 | 5.45 | 19.36 | 24.70 | 3,597,224,378,368.00 USD | -4.49 |
| AMZN | 21.15 | 4.61 | 16.49 | 12.10 | 2,828,771,000,320.00 USD | 12.23 |

Peers fetched as_of: 2026-12-01; MSFT reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 19,953,000,000.00 USD; period 2010-10-01/2010-12-31; fiscal year/reporting period 2011/Q2
- Net income (latest available single quarter): 36,629,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMihAFBVV95cUxQM0luQzAyX0lFeUV4bmJjZk9IRk94QlJyQms0OTl1SXpmeVBaSDdkcmJqVXF3YzhSZHJVY0xmeC05SlBld1RmbUg3N2ExaDhQa0thLUF6VXVjeDg2dEpQckJaSzhnV0ZDTWdTTzdrY2JyRVRJQndfQVdMdUdRRTlLa1FuLTM?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxNQWFJd3hGSlp5YnRSeEhtQ2ZxMDlvc1FkN01BY3VnVnI4UnRYdGNpcThjWks0UFhxazA1cnd2X1pkRUVmOTZjb2QyNGtLRlE3VWtTQmJrYjFSYUpLd2Q1LVVydE5BZVh5REVLQzJmY1FUTGxscWlUOGJWZ3dxRzI0WXdrQUU3TWJtbXNTX3NpaE9WMEh0VEpNR2Y1aldIRHhmdHVDcGxKWjNVanBIcVZCTmlR?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxPWjd4bU5EdHZuT3lNSEYycmFhRUF5bnU1cWgzMXkxN1RFTjlLWGw3QXFwSnBtVGtBeE0tY1lzWjFyRF9FOU51QUhuUzJLWnVWVnhJdkoyaGtReTNyRnZnRmtqZS14Rk9QYmJvbEFEU01yOGNmRnNfNFRLRkw4MDZqcVNNZw?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNZWFuWEYxZnpmZ0h5aTE4TGpqZ1VwV2ZxRE9LSnNiYmRIY21nMFhKTWRlLVZabF9SVDBLT3VRc3p5cVNZMmFjVFBkLTF3UERQaWhUUktLV2QwazVHUHBuMk9qUU00UDM5MjdYNlRDVl8yQWVicE02R0NPbnYwWUFCMWRCN2Vzd0FKbG5YUG5yXzRla0NoMVF0NjBoNEp4NlFoQVI4WnMtMmVVVGZ6a2tmOFRzTW1ZeGY5UlA4SkVFX0J6UdIBxwFBVV95cUxQYXNEWnh3XzhqWl9sLVhaekhvbjNsWnM1WHZUSzk1aHBubjR1ZEN4b21oaGNTejgzY3RHTzNmZ3ZrTGUyQWR4TmxXOXp4Zzl2RVNBWTB6VTIwWmc5V1YyZkd0cU0yUEFtam5FTWtlLS03blY0QXRLajJnQ1ZmcE12dU1SNEt6ckFVSi02S2pTZ2hfWUlnb3FYbmh1eEpCQkUtbGNPYUZvRzRRYXoxU0NzZjZ2VmNlejIzUFVzQ1R6YjJ3a1RfbVcw?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOaUxNOGJPQ1dpWk01NDFvVWl6ZG1VYi1BQnFIN1AtWjg1NDlfNEx4WGxjVWpTaGh4SWFPcHFLRUpTVV9LNzFqdkhpS0dfNlN2UnJkMDNKYjV1UXFWVDZjMlh6d3ZKREhxeXBKR2lnZHlFWlBnWmlXbmlOOFRmbHRQRlpxOWlUSEswemZYZ1BnRFp1TEVEeFpEU1V2a19ER1Rwb0UtN2txT2I?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPQS1naGpveThsR3hlU1JFenMxYVJlRmQxTHRqck1vVWk0LVlLd1VPQjM0NzJUVDQ1ZnU4R1BNMkZ4NHpxTGdCV1RYeGUzY3BrMXZybkNJc0gwZkMtTENLQ3Fsd0tQQmd0SXNXNWpwZXYxcDFrRUlLdEJkV2lTVmZ5VnI0MnR4VFFjLWoyTmJXYkE0eXRrY0xfcjRwYmp2R1ZkMUNqcHRUZ3ZwTUNC?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPT3VjV3dBOGJlLXZoRTlyVXJvemJYN0Rsa2V5SHByS3k5V3NqOExleEtmR0p5ejF2N2IzVVpEZVhGdTBTZXlGZ2NsTDcyNkNxdUptYUlEeHA5RFlqX25FcUtLMWFXVXFJb2REYlBaOE4xQ3R1QkR5NDdrN0R4cm84ODdPSE4yVHhiNGxUT3dDTzd4LUVQeFhHY05CZzlNMGxiWHFKT1RhY1lYWkpP?oc=5
- https://news.google.com/rss/articles/CBMilgJBVV95cUxQd1Bta25oY19IVlp3azNuLWRBdElOVkU1TDB4Q3dUbUY5Q1JlMXFZRk16cVdqRHR4aHdYTlFIb3pVaWU5cDRCWkllX2NoMjlzVVRyT3BYamZuOTFBc3Bhc2VZTV9ENms5OEJUZkVpZmV1UUE3bWJfRGhlOE1hUEZYSHZFRDVhNURLVVpKMVYwLTctVkwxUkZ3N1lnMnB1d3gtQUQzWXJmRUFYdHlDcVFDSVNnX3pjeG0yaEwtbVRoUFJFbktmLXNoakxDc3RyaGdKOWJKVnhncTdQWHFNUnowOHgwUFpUN0RMU25xNGhfMjFZRFpMdnJGSTR1ZlMwTnVERDhFcFA3d0t4eERXQ1cwR1JPVGJMdw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
