# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:36:48.794623+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 4, 'ai': 10, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 14 named publishers; 1 exact duplicates; 21 HTTPS source links; largest publisher share 14.29%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 722.4900 |
| Return 1D (%) | 1.4078 |
| Return 1W (%) | 9.6110 |
| Return 1M (%) | 28.9213 |
| Return YTD (%) | 9.8189 |
| Return 1Y (%) | 10.0389 |
| Annualized volatility (%) | 43.6650 |
| Beta vs SPY | 1.3373 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.4273 |
| Downside deviation (rf=0, %) | 28.6962 |
| Sortino (rf=0) | 0.6502 |
| Historical VaR 95% (1D, %) | 3.9718 |
| Historical ES 95% (1D, %) | 5.8106 |
| Correlation vs SPY | 0.4855 |
| Tracking error vs SPY (%) | 38.5459 |
| P/E (trailing) | N/A |
| P/B | N/A |
| EV/EBITDA | N/A |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | N/A |
| Operating margin (%) | N/A |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | N/A |
| MA50 | 649.3434 |
| Close vs MA50 (%) | 11.2647 |
| MA200 | 627.4563 |
| Close vs MA200 (%) | 15.1459 |
| RSI (14, Wilder) | 66.6521 |
| MACD (12,26) | 18.6610 |
| MACD signal (9) | 9.3672 |
| MACD histogram | 9.2938 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 722.4900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.4078 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 9.6110 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 28.9213 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 9.8189 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 10.0389 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.6650 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.6962 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6502 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.9718 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8106 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4855 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 38.5459 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3373 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4273 -> Modest risk-adjusted return.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 66.6521 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 9.2938 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 11.2647 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 15.1459 -> Clearly above the moving-average trend level.

## TAILWINDS

### Meta Stock Rises 3.8% as Tech Stocks Rally (Dec 17)
- Summary: Meta Stock Rises 3.8% as Tech Stocks Rally (Dec 17)
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTE42T0FMT0paNDJCdllPUWp3bHd2V1JrN0dWMERTOGhwN0Ewai1oQzBLVWNhVk1SUTJaT3hVdFFyVDY5dDg3YmhiRzNvZ3BKUVdmZ1M4UUhpSy12OS03ek9MUXhNdi03SmNuaEtTSV82by04dU5qSzRaWmJOd19yUQ?oc=5>

### Meta Platforms stock rises amid buyers dominating intraday price action
- Summary: Meta Platforms stock rises amid buyers dominating intraday price action
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPZndSTzh6Z1dPMFp3UzBpOFV0RjF5TVpWRmZJQzhXVUVheDd4RS1LUXIxcy1IeFhfTFYwLV83cnppNllkWXA3QkZ5LUctam4xVWY0aUlSNkhHTnJJRlZkUUZtTjhkS095a0tTZ2R6Q3B3UDdQRU5MUGhkaE5JMUJENzNxYWcxZTVSUzdlR0hsRQ?oc=5>

### Meta Platforms (NASDAQ:META) Stock Trading Up Today as Muse AI Agent Reaches India and the Tech Rebound Builds
- Summary: Meta Platforms (NASDAQ:META) Stock Trading Up Today as Muse AI Agent Reaches India and the Tech Rebound Builds
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxPYUpONWZGMzdrRXRlLUt0WHVqaDllMHlkZl9wbThuQzZyZ1pRZWp0VmNkWTdCN3pTSDljd21yU1lvQ3N3TlE0N3hQMnI2WFc3cVRjUlVKWWFUajNIUXNpTU9xZFFPTXM1eDJvUzJEZ1J3VFJ4T2tGeW41VEZBVDFjNkJVMkRKSnhkcENxbnlLd0FOWVNaMFNfOUdPbDhFdjNGOENST25lZEpQTU9IYjNTUzNxQXVTMFE4NkNGeXkwOUk3aHZ6b0RrMlEzdkN3TnYzWFdPWkxKbnJzN0U?oc=5>

### Meta’s new AI video tool sends a signal to Meta stock investors
- Summary: New AI video tool viewed favorably by investors.
- Date: 2026-12-19 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNSHdTWU5FeVplZGdsRHZHUURreVY2d09KN0IzNGU5SzdjUWNKSGNkNkNTTTB5QmZlSmpvdlVQNDBSejVHaFc0eWVrYTEtVFUySTk5S2VXaDVoRlQ2VGc3MEZnaVp1ZktwMmdmSldhOXZ6X1VSR3YxY0R4VVk0SWpuZDI1NEJnbzMxUTNpUXduSjQwdEU0eEFxZ2d4b3JjcGQ2U21ZZnVKUS0?oc=5>

### What's Going On With Meta Platforms Stock Monday?
- Summary: Meta stock movement discussed for Monday.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQOUhILUZDeDlTazV6Wm42MjhyWGlmVGZkUWFObF9OcTA1b0haWlU2cE1uc0Nqd0VfcWJDQzFpTXBmOWxyd20wdzBtVHdOdVNhbEJqQlBSY296VG1pWVlzdjJKVy1oaHhLSktyYThvRkFVcHptdnBGeDhBbDctZXFHWks4akxoclppeWtkejZNWi16RThVamZKcUJMYTQyQ3AtSDN4bA?oc=5>

### Meta Stock at $712: RBC Names It a Best Idea for 2027, a Week After JPMorgan
- Summary: RBC analyst upgrades Meta to best idea for 2027, boosting investor confidence.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNZWZRc2VsNGNwOTZSbGNUbG9meHRWLVBOQkJUZmtSM3NMVUtFTU1Ga2tqLXNCRTFITnM3aS01RGxrR2dNa0xDVEFid0YzWkNnemEtcXBsWGJYSUlqODV4ZjJGQXp3VGVMREk5bEVkVFNiM0Nyb1VJU0lJSEtHT2dMODM5d2s1YWNsazN2MUY1dHRtLWVtR2ZZM0pZcmR1WU9Q?oc=5>

### ETFs Bought $543.5M of Meta Platforms (META) on Dec. 18
- Summary: Institutional ETFs increased Meta holdings, indicating strong demand.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOUjFjbC1kU2c2TU9LVmY3dTdhX0trZ2M3SGJUYlNjazBfM2pYOTFBOUtvUHdLQTVHNm1nZ1FjdWFjNEpSXzNuRllNQXhDNC1oSjZpZGZTZ2lrR3BpcTB3c1dET1JZVmI3LVpkLU1HVWZYTloxaFI5RmZnbk9pSUUtRXZ6ZThsQVhYQVVnWVpwd2NfX1k?oc=5>

## HEADWINDS

### Meta Stock Slides After Weekend Outages, Wells Fargo Target Cut
- Summary: Meta Stock Slides After Weekend Outages, Wells Fargo Target Cut
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQbzFPMHpkV0ItSDBqeVotTjRvLU1sdS1CNWJJQ1VXdTc0OUR2ZzAtZUVjS3ZMSFROUTA2Z1c5QlNDaXJncnAtOVBqbzZUSG9pZV9rM1ZrVzRGTkNvMFdkUVNLeE5uWGJEUTRHLXBQT1M4dUJieEZCbm9lSnFBaFpNUWs1T05ETWI1eWJfYlBVZGhmVTc4TExTY2hhaUpMU0hOMV9lbnJ1Q3pISlpUUFVKSGNwY1lFYUdjY01JbmxIeHc?oc=5>

### Outages Hit Meta Platforms: How to Play META Stock After Facebook, Instagram, WhatsApp Went Down
- Summary: Major outages across Meta services disrupt user experience and revenue.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQZWlNdl84c3FmaXNCUGYzeXFsTUh2MmpvVWRSY29lMVJyc0dBVWZiMFRuUklFMU9wa1NNRVFfU3V6Q1JiM2E5MFZla1RvTzJjYWZweUJRUGY4cWlGU1JmTEtHNEZzeFRjdXJIQWlVdWllTDNCcUJwbXY3OGdZY25DUVhiQktXSEVhN3JhbVM5X0xFQUdRX0N1WUlBSFg?oc=5>

## CATALYSTS

### Why is Meta Platforms stock climbing today?
- Summary: Explains reasons behind Meta's current stock rise.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQYVVkbnRqSDVzeHRqU19EbzlNaFlMM184bHRTTlNhX1JOOXhGcjUtT2JoZkdhOFdDTVc0UFVQRVF5eU15VDBHZDhGQ1ZGOVoxUlIyVVBHX3c2eU1LdTNQYTE1WWVaWEVVaUtySkowZUVTVlJQTVljQl9qazV2MThUWm9meExWZ2kxSEVPS2dWTTlwWWMxajBwZHZzeTNUdG13eGM1RWVvMA?oc=5>

### 500 Million Reasons to Buy Meta Platforms Stock Today
- Summary: Promotes Meta stock as a buy opportunity.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxORFI0dUlhZkZ1SjV2UERiXzVlcUNPM1lLUmhNUGpDbmxCVnlOd3djMmxYWlNTdmNfbGlDcXhzYUhsbWw5SWR0cnRBd2JpOWo3WC1Nb1EzelJaQjM5c05SVW1FNzF6UDBiTXFfYk54dU44amliYW1hd0dORnhFR011bWVtX2tUdnpPSXA0M0VxT25DOVhkUVdXQw?oc=5>

### RBC Names Meta a 2027 Best Idea as Meta Stock Rises 3%
- Summary: RBC designates Meta as a top long-term investment.
- Date: 2026-12-21 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxOR2dsTUIzSmFqXzU3RDJOcDNFUkZuNVlWdDlLMU1XTFBpS2JPcjZqM0d2VHk4NmJvWHZENXN5MFFGaThEQmNfM1F5d2FfMl95TnBzS3dmLXFWM0Z5MDZpWENhWERpMkp5djd4X3RXUEN0U2pZc2UtRVdBa2VfTzl2c1h2T0hUSXctaElNSE9zUklWeUpBREJvYmdlYTc1N0QzRDZaaUxvZE5McExaN0loRUJSUQ?oc=5>

### Meta's paid release of Ember could 'propel' it to the frontier, Citizens says (META)
- Summary: Meta launches Ember, expected to boost growth.
- Date: 2026-12-21 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQZjFDT1F5QjBrSDdlR21qX0NZVkRZUlpxRlBzSmxRVllLbVNFNnJzdERQV0Y2WTNvZWdDZ1V1c0NZYjBYYnFPbzVzdHhMaUFneFJFZ2R1TlhJTy1jVDNRSVZBZlktMWlTeUtEMEx3YnoxY05UVS1JVE4wd2pPMFI5S2RPWTZXTXBYdlo4N2RMekVMZ2N4NDZmTHo4TFBWbzB5My16UVVPbHVnZHFUcVltRA?oc=5>

### Meta Stocks Rise as RBC Names It a Best Idea for 2027
- Summary: RBC labels Meta a top investment for 2027, boosting its stock price.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQeXB0cVlxT25LeUhPbDQ5YnNSUFMtLUFfVHR4RmYwckxsU0lkSEJBUTVIVnA2a1hIV2VEWjN1YXg3MnRPYVdDR1N3b3Y5b2NYQm13al9YSXN6bDRfSWJHVUhRQ2Y5QmNhaTFNTENrY1E3Q015NFFsS2dYWmR4amU3ZzVBT3VCMjVxOVdrdHVpVWthLWloQzV0VGhsR2p3SjAxTENPMXBOWjlIYnVPMUdMQmZtNA?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **N/A** | **N/A** | **N/A** | **N/A** | **N/A unknown currency** | **10.04** |
| GOOGL | N/A | N/A | N/A | N/A | N/A unknown currency | -5.28 |
| SNAP | N/A | N/A | N/A | N/A | N/A unknown currency | -23.25 |
| PINS | N/A | N/A | N/A | N/A | N/A unknown currency | -21.55 |

Peers fetched as_of: 2026-12-21; META reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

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

- https://news.google.com/rss/articles/CBMifkFVX3lxTE42T0FMT0paNDJCdllPUWp3bHd2V1JrN0dWMERTOGhwN0Ewai1oQzBLVWNhVk1SUTJaT3hVdFFyVDY5dDg3YmhiRzNvZ3BKUVdmZ1M4UUhpSy12OS03ek9MUXhNdi03SmNuaEtTSV82by04dU5qSzRaWmJOd19yUQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPZndSTzh6Z1dPMFp3UzBpOFV0RjF5TVpWRmZJQzhXVUVheDd4RS1LUXIxcy1IeFhfTFYwLV83cnppNllkWXA3QkZ5LUctam4xVWY0aUlSNkhHTnJJRlZkUUZtTjhkS095a0tTZ2R6Q3B3UDdQRU5MUGhkaE5JMUJENzNxYWcxZTVSUzdlR0hsRQ?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxPYUpONWZGMzdrRXRlLUt0WHVqaDllMHlkZl9wbThuQzZyZ1pRZWp0VmNkWTdCN3pTSDljd21yU1lvQ3N3TlE0N3hQMnI2WFc3cVRjUlVKWWFUajNIUXNpTU9xZFFPTXM1eDJvUzJEZ1J3VFJ4T2tGeW41VEZBVDFjNkJVMkRKSnhkcENxbnlLd0FOWVNaMFNfOUdPbDhFdjNGOENST25lZEpQTU9IYjNTUzNxQXVTMFE4NkNGeXkwOUk3aHZ6b0RrMlEzdkN3TnYzWFdPWkxKbnJzN0U?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNSHdTWU5FeVplZGdsRHZHUURreVY2d09KN0IzNGU5SzdjUWNKSGNkNkNTTTB5QmZlSmpvdlVQNDBSejVHaFc0eWVrYTEtVFUySTk5S2VXaDVoRlQ2VGc3MEZnaVp1ZktwMmdmSldhOXZ6X1VSR3YxY0R4VVk0SWpuZDI1NEJnbzMxUTNpUXduSjQwdEU0eEFxZ2d4b3JjcGQ2U21ZZnVKUS0?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQOUhILUZDeDlTazV6Wm42MjhyWGlmVGZkUWFObF9OcTA1b0haWlU2cE1uc0Nqd0VfcWJDQzFpTXBmOWxyd20wdzBtVHdOdVNhbEJqQlBSY296VG1pWVlzdjJKVy1oaHhLSktyYThvRkFVcHptdnBGeDhBbDctZXFHWks4akxoclppeWtkejZNWi16RThVamZKcUJMYTQyQ3AtSDN4bA?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQTmdYX0pheHMzamFMRnJKMkVMNlNickZaWTF2SkZFLTlwQVIteEQ5cjdoUWdHdzktWFh0YVBLOUdDdnJPbXdKQ1p2Z0VJU21iWmYxckhOMlg4TDJkTEhyWDI3U0daNElnTGNHSGs3VkdqeVhkMW5zaENudFRuelpOVUtmV1ZTbEtaUi1tOF8zRWIzNHk1OVpPcEtpdFFFQkRMNGstTU1VMWxKU1k?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNZWZRc2VsNGNwOTZSbGNUbG9meHRWLVBOQkJUZmtSM3NMVUtFTU1Ga2tqLXNCRTFITnM3aS01RGxrR2dNa0xDVEFid0YzWkNnemEtcXBsWGJYSUlqODV4ZjJGQXp3VGVMREk5bEVkVFNiM0Nyb1VJU0lJSEtHT2dMODM5d2s1YWNsazN2MUY1dHRtLWVtR2ZZM0pZcmR1WU9Q?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOUjFjbC1kU2c2TU9LVmY3dTdhX0trZ2M3SGJUYlNjazBfM2pYOTFBOUtvUHdLQTVHNm1nZ1FjdWFjNEpSXzNuRllNQXhDNC1oSjZpZGZTZ2lrR3BpcTB3c1dET1JZVmI3LVpkLU1HVWZYTloxaFI5RmZnbk9pSUUtRXZ6ZThsQVhYQVVnWVpwd2NfX1k?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQbzFPMHpkV0ItSDBqeVotTjRvLU1sdS1CNWJJQ1VXdTc0OUR2ZzAtZUVjS3ZMSFROUTA2Z1c5QlNDaXJncnAtOVBqbzZUSG9pZV9rM1ZrVzRGTkNvMFdkUVNLeE5uWGJEUTRHLXBQT1M4dUJieEZCbm9lSnFBaFpNUWs1T05ETWI1eWJfYlBVZGhmVTc4TExTY2hhaUpMU0hOMV9lbnJ1Q3pISlpUUFVKSGNwY1lFYUdjY01JbmxIeHc?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQZWlNdl84c3FmaXNCUGYzeXFsTUh2MmpvVWRSY29lMVJyc0dBVWZiMFRuUklFMU9wa1NNRVFfU3V6Q1JiM2E5MFZla1RvTzJjYWZweUJRUGY4cWlGU1JmTEtHNEZzeFRjdXJIQWlVdWllTDNCcUJwbXY3OGdZY25DUVhiQktXSEVhN3JhbVM5X0xFQUdRX0N1WUlBSFg?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQYVVkbnRqSDVzeHRqU19EbzlNaFlMM184bHRTTlNhX1JOOXhGcjUtT2JoZkdhOFdDTVc0UFVQRVF5eU15VDBHZDhGQ1ZGOVoxUlIyVVBHX3c2eU1LdTNQYTE1WWVaWEVVaUtySkowZUVTVlJQTVljQl9qazV2MThUWm9meExWZ2kxSEVPS2dWTTlwWWMxajBwZHZzeTNUdG13eGM1RWVvMA?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxORFI0dUlhZkZ1SjV2UERiXzVlcUNPM1lLUmhNUGpDbmxCVnlOd3djMmxYWlNTdmNfbGlDcXhzYUhsbWw5SWR0cnRBd2JpOWo3WC1Nb1EzelJaQjM5c05SVW1FNzF6UDBiTXFfYk54dU44amliYW1hd0dORnhFR011bWVtX2tUdnpPSXA0M0VxT25DOVhkUVdXQw?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxOR2dsTUIzSmFqXzU3RDJOcDNFUkZuNVlWdDlLMU1XTFBpS2JPcjZqM0d2VHk4NmJvWHZENXN5MFFGaThEQmNfM1F5d2FfMl95TnBzS3dmLXFWM0Z5MDZpWENhWERpMkp5djd4X3RXUEN0U2pZc2UtRVdBa2VfTzl2c1h2T0hUSXctaElNSE9zUklWeUpBREJvYmdlYTc1N0QzRDZaaUxvZE5McExaN0loRUJSUQ?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQZjFDT1F5QjBrSDdlR21qX0NZVkRZUlpxRlBzSmxRVllLbVNFNnJzdERQV0Y2WTNvZWdDZ1V1c0NZYjBYYnFPbzVzdHhMaUFneFJFZ2R1TlhJTy1jVDNRSVZBZlktMWlTeUtEMEx3YnoxY05UVS1JVE4wd2pPMFI5S2RPWTZXTXBYdlo4N2RMekVMZ2N4NDZmTHo4TFBWbzB5My16UVVPbHVnZHFUcVltRA?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQeXB0cVlxT25LeUhPbDQ5YnNSUFMtLUFfVHR4RmYwckxsU0lkSEJBUTVIVnA2a1hIV2VEWjN1YXg3MnRPYVdDR1N3b3Y5b2NYQm13al9YSXN6bDRfSWJHVUhRQ2Y5QmNhaTFNTENrY1E3Q015NFFsS2dYWmR4amU3ZzVBT3VCMjVxOVdrdHVpVWthLWloQzV0VGhsR2p3SjAxTENPMXBOWjlIYnVPMUdMQmZtNA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
