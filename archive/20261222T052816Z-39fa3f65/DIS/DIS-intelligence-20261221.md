# DIS Intelligence Report

- ticker: **DIS**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/DIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/DIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:33:14.730776+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 15, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/DIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **3**; {'directional_claim_without_event_type': 3}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 11 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 130.7300 |
| Return 1D (%) | 1.2469 |
| Return 1W (%) | -0.3513 |
| Return 1M (%) | 11.6677 |
| Return YTD (%) | 16.6873 |
| Return 1Y (%) | 19.3412 |
| Annualized volatility (%) | 26.6139 |
| Beta vs SPY | 0.4921 |
| Max drawdown (%) | -20.2451 |
| Sharpe (rf=0) | 0.7637 |
| Downside deviation (rf=0, %) | 17.6630 |
| Sortino (rf=0) | 1.1507 |
| Historical VaR 95% (1D, %) | 2.3432 |
| Historical ES 95% (1D, %) | 3.3566 |
| Correlation vs SPY | 0.2931 |
| Tracking error vs SPY (%) | 26.6887 |
| P/E (trailing) | N/A |
| P/B | N/A |
| EV/EBITDA | N/A |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | N/A |
| Operating margin (%) | N/A |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | N/A |
| MA50 | 119.4201 |
| Close vs MA50 (%) | 9.4707 |
| MA200 | 105.3541 |
| Close vs MA200 (%) | 24.0863 |
| RSI (14, Wilder) | 63.3221 |
| MACD (12,26) | 2.8914 |
| MACD signal (9) | 3.5970 |
| MACD histogram | -0.7056 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'DIS': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 130.7300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.2469 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.3513 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 11.6677 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 16.6873 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 19.3412 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.6139 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.6630 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.1507 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.3432 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3566 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2931 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.6887 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4921 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.2451 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7637 -> Modest risk-adjusted return.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 63.3221 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.7056 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 9.4707 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 24.0863 -> Clearly above the moving-average trend level.

## TAILWINDS

### Disney (DIS) Stock Looks Reasonable Despite Fresh Character AI News
- Summary: Disney stock appears fair amid new AI-driven character initiatives, suggesting potential upside.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOZEJJMExJX0hhbHByVTZLWm9hY2pvaTNUZDJ1Vm4wOVFZbWhWWmRHeHBLUXZrVUprcWJsMFR5eGh2cGItM01NX1YwZWR2RVhSM1VjV2RBc2lIRWtIc0VOZ29JR1N0RUhITzJ1cU9FZTZIbWkzcVNUWTVIWExmS0RFN3RTUU52aGFBVllua09yeDZScmJNOXlsQVVBc1FZSW8?oc=5>

### Better Entertainment Stock for 2027: Comcast vs. Walt Disney
- Summary: Disney considered a stronger entertainment investment for 2027 compared to Comcast.
- Date: 2026-12-18 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQNmtEWDZSOC1uem84QkhPMVlnRF8wSkpQeWtpYWpSY0lmSzlEa0tQdkVjMWlPV3doMWFvTG56YnhjMTM3QXF5bUpDblJIRVR1alZONng2YzFoaENKUVpvNW5iRVNXeWdwa2M1b1FBcnZLdUFXMzQyQ0RrNXdpT1BZZGI2S3Z6LUREUHA2Y0RZeWhaYnE4MnRSX0ZCcll3Z2tudlpIb1VKWHdNaFRqUmRaWA?oc=5>

### Walt Disney (DIS), Why Is This Fresh Development Drawing Attention?
- Summary: A new development at Disney is attracting attention, potentially boosting investor interest.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTFBIZ3I2SnZ3Z09EYzBnOEtwd0xKSFVvNjRsbTM2WHFhZzdCWHBBa2tyQ2UzN3JHeGFHcFRQbWRjdEc0NDF6WC1ybTRUUG9xbmtSakdMYXg2Qlk?oc=5>

### Disney extends Jimmy Kimmel Live another year (DIS)
- Summary: Renewal of popular show strengthens content lineup and audience retention.
- Date: 2026-12-16 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPNk4wbFM5b0NSSDFMMTI1OHVITElQdV81XzVWSmVXeFY0VDNrVjJUS2dmODBXQWo1TnVkai1IUzdtaEVRRmxrMmpfRGdEVktoc1hSY2hyMDFCZ0ZsVjhvMzBadUFfM2lhR3V4dXlHX09GdzNnOVBNTVZabkpzeEhfa2k2eTY5SGFILV9n?oc=5>

### Disney (DIS) Stock Looks Fairly Valued As Its 43% Run Continues
- Summary: Positive valuation view supports stock, suggesting continued growth momentum.
- Date: 2026-12-17 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxPTEo3M2pLUE9MOE1IZzNBZnlobmNzZGZlWXEwVVFuNzVpdmVwdW9sZi1FZEFKRXF5NzdQVU1PUXBvZVo2UWpLejByRXU3Q0J3b0d5amxlblFKV0hvS0lRTkhVZU9TMVFJUC12NjlKYjRGel9UaUlNX2R6Y1R3WExRajVtNG1ZRDU1dXVTdFlDQWpZM0NUOUFUMTJrWWxZejZBMEpxODk2eF9vOWF0SllqUjNDcDdRNXNrQUFuaW83bHhQUdIBxwFBVV95cUxPUHpsRjhEWHVBT1EwWVVXenBYb1NkNnY1MEdqeFpnSVNhSExBeU5PQTNVRm1iMEg5SHlLM25sTWF2ZUNWQUEwYmZDNGY4SC1XcjF6ZW82QkVabnAwdmZvQ21xaUFJMGtXZTl6VElWaW1fdnRzQnZGZXBVSUlSUjJPRWI1RElrYVk1QkNhQmRFaTFQcnZiQ0VVNlN0V1B4WnRVbU5iZTI0cVhvT01JaFZDaVVvVEtWLU1qemRncTdVZEwxY0ZFRlhF?oc=5>

### 'Avengers: Doomsday' outpaces 'Dune: Part Three' on opening day (DIS)
- Summary: Disney's 'Avengers: Doomsday' outperformed 'Dune: Part Three' on opening day, indicating strong box office performance for its franchise.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPV0NuWEI5cnV0dHRydU5TZGtncHZLMVVOQi0yTG8xbjZHQXRpRDRsWmRwaEs5bFp5ZjEtdzltNENzemxZNnZtcUoyNDZ2emNSRjY5eWZUc3ZrcFBpN21BUjltWHl4dGNyWUhmUzFESjFHenNtR01ZZmQxWTV6bmljalVLRkR4bHIwNGJFLVFfR1F2N2ZzQXNZNWNZcw?oc=5>

### Steve Jobs Owned Just 3 Disney Shares Before the Pixar Deal Closed. Afterward He Held 138,000,007 Shares Worth $4 Billion
- Summary: Steve Jobs initially owned 3 Disney shares, later holding 138 million shares worth $4B after Pixar deal.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogJBVV95cUxObEhSVHZ6R291c2thS0U1cXhBM0RMc0NpTUg3dXJJaFFRU0FvM3l6NWkxcnNkR09JMEpfWnNRZ181Q0FFaDVHaFZPZGI4VXBacDUxOUdRaGt1M0Mzcm9GTjBqY2xUeENXUm90ajlHX1ZDRF9QX2NKalVMMEx1VDNzT01EdDlkbFJlcnFITXhjdDFSNkU2YlVUVHlFUUhOYV85NExUS0tjQW5DVG5OUXVjRUt2aHdWS0ljNzRZempYaXlfRXN1bzJUVm9yNFVnZG5UVzVYUWFSRTEtc1lyQVZ6OFJCb1pzT21wZjdjM3FjTEFZVXI5TzlzUkVxWTB2VHRyUWdkTDNkb2NLd1VRUlBoNFRwdmJtMkx1M3pUSGFMejY3QQ?oc=5>

## HEADWINDS

### Rotten 'Avengers: Doomsday' Reviews Lash Disney Stock; Skydance Jumps
- Summary: Poor reviews hurt Disney’s film reputation, pressuring stock performance.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQczRmNWVJODBmeWM4QmdDSkN0amdoRVg0bXZwQTBXaWpFYzY4RTJlQUJncjBtUzgtejhFVHAyR2tyZ1JHRnBuR3JhM2NUUHUwV084cTczcHQydXpFM1lWVy1JNlVKUFY0Q1otcWhSTjNBWktfUXZlblJUSURJa3V4Nk5rSjA1Z09kQmY2b1J3REFCWmpFTUFyMlBkTTBIakpiNTl6cGFseE9kSkgxVnc?oc=5>

### Disney stock drops after 'Avengers: Doomsday' scores a record low on Rotten Tomatoes
- Summary: Poor film rating led to a sharp decline in Disney shares.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOSElqd2lhc1NoWWlmMWFpNkFIN3A3ZXZ3OXRWRnVYVDhRM3FvUHJVOGY1ckZOREJkblFfVFpDMzNyZEdoblF1ZEVyUURmUnk5TDhzWmtqZHJ6RjR5WXgtQXZjSTFmZ21TYTYwN2RnVmdaRjh3VWVucnhTa1hIb0Jhd1kteE9JNkNpLW9JRjZSSWRtemdSNXd6S3ZvUk9pYXhMTTQw?oc=5>

### 'Avengers: Doomsday' hits record-low 42% on Rotten Tomatoes — Disney stock drops nearly 6% in 48 hours as analysts weigh in
- Summary: Low ratings trigger stock decline, signaling weak market reception.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxOU3hsaERQR2lzYm9lLWJWV0VLM1BCb2dBY2RMRExzTk5lV3loM3otSjhnUmtKN3FjbzhGc2JQOVpFRW5RZEhJaEhLNGo3WU9FZjl6RDFJTUlFVFFWM1NTcU53NFdDdElLLVd6dHAxYl9WdC05QWhDQ2xwcjlaUnFwcTFOVTNfeEdaajdHeQ?oc=5>

## CATALYSTS

### Walt Disney (DIS) Expands Shanghai Disney Resort Digital Push With New China Partnership
- Summary: Walt Disney (DIS) Expands Shanghai Disney Resort Digital Push With New China Partnership
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPNHRRT0ljY2Utc0xTbTJ1VjY5dHg0bV9WOUNiejNYYktXejY1ZmNvVkw1czVfVVlKWTlPSm9memhXanItdjAtU0RMTzF3ckRyNGdIaFRieU55NGhzUEVad2hSTVdTWFNDcE1yS0hlTG5vVmhsSzVXek0wb1VZNWYzMmJacWh0TlFlb2RRT2pjYjhGUHBHTG9SaWZOMW1Gdw?oc=5>

### Is Walt Disney (DIS) Cheap On Its New Partnerships Push?
- Summary: Disney’s new partnership initiatives may be undervalued, suggesting potential upside for investors.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOSk5TZ1laUlh6ZU05LWdQTFV1M3FKSXBZOENZeTQzZzdpS05Yd1ppaVNmRktMdTVjX25YZzQ5UXo2TVZ5SHNIc052d2doMGN4dDNFOHUtMmRuV1dVcDZIZFROVWwxa2NiWkFyX19nT3pGZUIzTmlUb29uSXQtZDlZR2ttRS1tX1M4aE1RN2hvQmM5cTlxa0RNeWVqRWNtZnh5?oc=5>

### Disney Stock: Can Avengers: Doomsday Break the Opening Weekend Record?
- Summary: Potential record opening could drive stock higher.
- Date: 2026-12-19 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQSXd0TTBKX21rUVlJZDBLWW1JWEFDYlp3TTExdGJscVNfNEdEZVNEQk1Wd09FWVNxV3hCVURlcFFTUUo3OF9Bd1BZbzZRTFkxaFF4a3dXbTA1YjlBM3BWTUFLOUdEQTlBcTFJVHkxWERQZEY5TDNKOGZLOTgtUmk0dGI0bE9xNzA3aXNfLUxVckZuWjlxaGlLM3dxOTNMRTdBZ1VmbW40MGxZNElZdFR6ZA?oc=5>

### Walt Disney EVP Woodford Converts 222 Restricted Stock Units
- Summary: Disney EVP Woodford converts 222 restricted stock units, increasing share count and potentially diluting ownership. This corporate action may influence investor perception of equity value.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPRkxKZkwybWxQN3FoSUhpSmVRNUhSSEtQb0ZLUG4tZ3BpQnkwLUM2djN6MW9KckJkZDRJaGx5SUo1RHJxc2s0RmY3VEhqbUg4TUswdjFuY1h5SkJmVUMyeVhBM3FhSGZ1N3FyRXhCcmJMSDU1dGRaWl9OdHo0a2NvZDA0RWQtN19TSXRQQjhiX2ZhNDJTRXJONXRDTFRQdXp2WjA2ekFuRU1MVHc?oc=5>

### Disney President Walden Converts Restricted Stock Units
- Summary: Disney President Walden converts restricted stock units, adding shares to the market. The move could affect share dilution and investor sentiment.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOZ0ZiYzA0cDRqOGVOOE55LUEzZmZSSGtsaTZEcWlfU1hJcVJTNm9FcjI4cEhfTnp2bENVaS1nVEN6aUUwck50MGhZVUE4aXBrWXVscDByaUcyZ3pPZFVBdXEwY3FORnNHdnlIa0xOVUhXVjVEZUdCWkZoWWw1WlVPd1M2MjR2WW9KODdKMzR5cGNyem9veE9LbXZjRldGSm5xdl9VVE5HZnZXYmc?oc=5>

### Wall Street Forgot About Disney’s $60 Billion Parks Plan. 2027 Is When It Starts to Matter.
- Summary: Disney plans a $60B parks expansion starting 2027, potentially boosting long‑term revenue.
- Date: 2026-12-19 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxObGpDU1p4QmJUQktkYkljNkFXZFBHT053b2FmYUwzVlZVQnJrZnZrc2M4aUlHMkxHY0RiZEJ4QTRwUlJXYU10TUI1Vy1Rc2FYT0E2RVlnMGtNbURnTEFYWW5TejFaT09iTnV2WnFjTllBNlJGR2dmLTgzLW1aM3FUY2g0WUp5SVVBWmVuOEtPakFXeDVlU0lYMw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **DIS** | **N/A** | **N/A** | **N/A** | **N/A** | **N/A unknown currency** | **19.34** |
| NFLX | N/A | N/A | N/A | N/A | N/A unknown currency | -33.18 |
| WBD | N/A | N/A | N/A | N/A | N/A unknown currency | N/A |
| PSKY | N/A | N/A | N/A | N/A | N/A unknown currency | N/A |

Peers fetched as_of: 2026-12-21; DIS reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMinwFBVV95cUxOZEJJMExJX0hhbHByVTZLWm9hY2pvaTNUZDJ1Vm4wOVFZbWhWWmRHeHBLUXZrVUprcWJsMFR5eGh2cGItM01NX1YwZWR2RVhSM1VjV2RBc2lIRWtIc0VOZ29JR1N0RUhITzJ1cU9FZTZIbWkzcVNUWTVIWExmS0RFN3RTUU52aGFBVllua09yeDZScmJNOXlsQVVBc1FZSW8?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQNmtEWDZSOC1uem84QkhPMVlnRF8wSkpQeWtpYWpSY0lmSzlEa0tQdkVjMWlPV3doMWFvTG56YnhjMTM3QXF5bUpDblJIRVR1alZONng2YzFoaENKUVpvNW5iRVNXeWdwa2M1b1FBcnZLdUFXMzQyQ0RrNXdpT1BZZGI2S3Z6LUREUHA2Y0RZeWhaYnE4MnRSX0ZCcll3Z2tudlpIb1VKWHdNaFRqUmRaWA?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTFBIZ3I2SnZ3Z09EYzBnOEtwd0xKSFVvNjRsbTM2WHFhZzdCWHBBa2tyQ2UzN3JHeGFHcFRQbWRjdEc0NDF6WC1ybTRUUG9xbmtSakdMYXg2Qlk?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPNk4wbFM5b0NSSDFMMTI1OHVITElQdV81XzVWSmVXeFY0VDNrVjJUS2dmODBXQWo1TnVkai1IUzdtaEVRRmxrMmpfRGdEVktoc1hSY2hyMDFCZ0ZsVjhvMzBadUFfM2lhR3V4dXlHX09GdzNnOVBNTVZabkpzeEhfa2k2eTY5SGFILV9n?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxPTEo3M2pLUE9MOE1IZzNBZnlobmNzZGZlWXEwVVFuNzVpdmVwdW9sZi1FZEFKRXF5NzdQVU1PUXBvZVo2UWpLejByRXU3Q0J3b0d5amxlblFKV0hvS0lRTkhVZU9TMVFJUC12NjlKYjRGel9UaUlNX2R6Y1R3WExRajVtNG1ZRDU1dXVTdFlDQWpZM0NUOUFUMTJrWWxZejZBMEpxODk2eF9vOWF0SllqUjNDcDdRNXNrQUFuaW83bHhQUdIBxwFBVV95cUxPUHpsRjhEWHVBT1EwWVVXenBYb1NkNnY1MEdqeFpnSVNhSExBeU5PQTNVRm1iMEg5SHlLM25sTWF2ZUNWQUEwYmZDNGY4SC1XcjF6ZW82QkVabnAwdmZvQ21xaUFJMGtXZTl6VElWaW1fdnRzQnZGZXBVSUlSUjJPRWI1RElrYVk1QkNhQmRFaTFQcnZiQ0VVNlN0V1B4WnRVbU5iZTI0cVhvT01JaFZDaVVvVEtWLU1qemRncTdVZEwxY0ZFRlhF?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPV0NuWEI5cnV0dHRydU5TZGtncHZLMVVOQi0yTG8xbjZHQXRpRDRsWmRwaEs5bFp5ZjEtdzltNENzemxZNnZtcUoyNDZ2emNSRjY5eWZUc3ZrcFBpN21BUjltWHl4dGNyWUhmUzFESjFHenNtR01ZZmQxWTV6bmljalVLRkR4bHIwNGJFLVFfR1F2N2ZzQXNZNWNZcw?oc=5
- https://news.google.com/rss/articles/CBMiogJBVV95cUxObEhSVHZ6R291c2thS0U1cXhBM0RMc0NpTUg3dXJJaFFRU0FvM3l6NWkxcnNkR09JMEpfWnNRZ181Q0FFaDVHaFZPZGI4VXBacDUxOUdRaGt1M0Mzcm9GTjBqY2xUeENXUm90ajlHX1ZDRF9QX2NKalVMMEx1VDNzT01EdDlkbFJlcnFITXhjdDFSNkU2YlVUVHlFUUhOYV85NExUS0tjQW5DVG5OUXVjRUt2aHdWS0ljNzRZempYaXlfRXN1bzJUVm9yNFVnZG5UVzVYUWFSRTEtc1lyQVZ6OFJCb1pzT21wZjdjM3FjTEFZVXI5TzlzUkVxWTB2VHRyUWdkTDNkb2NLd1VRUlBoNFRwdmJtMkx1M3pUSGFMejY3QQ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxQczRmNWVJODBmeWM4QmdDSkN0amdoRVg0bXZwQTBXaWpFYzY4RTJlQUJncjBtUzgtejhFVHAyR2tyZ1JHRnBuR3JhM2NUUHUwV084cTczcHQydXpFM1lWVy1JNlVKUFY0Q1otcWhSTjNBWktfUXZlblJUSURJa3V4Nk5rSjA1Z09kQmY2b1J3REFCWmpFTUFyMlBkTTBIakpiNTl6cGFseE9kSkgxVnc?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOSElqd2lhc1NoWWlmMWFpNkFIN3A3ZXZ3OXRWRnVYVDhRM3FvUHJVOGY1ckZOREJkblFfVFpDMzNyZEdoblF1ZEVyUURmUnk5TDhzWmtqZHJ6RjR5WXgtQXZjSTFmZ21TYTYwN2RnVmdaRjh3VWVucnhTa1hIb0Jhd1kteE9JNkNpLW9JRjZSSWRtemdSNXd6S3ZvUk9pYXhMTTQw?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxOU3hsaERQR2lzYm9lLWJWV0VLM1BCb2dBY2RMRExzTk5lV3loM3otSjhnUmtKN3FjbzhGc2JQOVpFRW5RZEhJaEhLNGo3WU9FZjl6RDFJTUlFVFFWM1NTcU53NFdDdElLLVd6dHAxYl9WdC05QWhDQ2xwcjlaUnFwcTFOVTNfeEdaajdHeQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPNHRRT0ljY2Utc0xTbTJ1VjY5dHg0bV9WOUNiejNYYktXejY1ZmNvVkw1czVfVVlKWTlPSm9memhXanItdjAtU0RMTzF3ckRyNGdIaFRieU55NGhzUEVad2hSTVdTWFNDcE1yS0hlTG5vVmhsSzVXek0wb1VZNWYzMmJacWh0TlFlb2RRT2pjYjhGUHBHTG9SaWZOMW1Gdw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOSk5TZ1laUlh6ZU05LWdQTFV1M3FKSXBZOENZeTQzZzdpS05Yd1ppaVNmRktMdTVjX25YZzQ5UXo2TVZ5SHNIc052d2doMGN4dDNFOHUtMmRuV1dVcDZIZFROVWwxa2NiWkFyX19nT3pGZUIzTmlUb29uSXQtZDlZR2ttRS1tX1M4aE1RN2hvQmM5cTlxa0RNeWVqRWNtZnh5?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQSXd0TTBKX21rUVlJZDBLWW1JWEFDYlp3TTExdGJscVNfNEdEZVNEQk1Wd09FWVNxV3hCVURlcFFTUUo3OF9Bd1BZbzZRTFkxaFF4a3dXbTA1YjlBM3BWTUFLOUdEQTlBcTFJVHkxWERQZEY5TDNKOGZLOTgtUmk0dGI0bE9xNzA3aXNfLUxVckZuWjlxaGlLM3dxOTNMRTdBZ1VmbW40MGxZNElZdFR6ZA?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPRkxKZkwybWxQN3FoSUhpSmVRNUhSSEtQb0ZLUG4tZ3BpQnkwLUM2djN6MW9KckJkZDRJaGx5SUo1RHJxc2s0RmY3VEhqbUg4TUswdjFuY1h5SkJmVUMyeVhBM3FhSGZ1N3FyRXhCcmJMSDU1dGRaWl9OdHo0a2NvZDA0RWQtN19TSXRQQjhiX2ZhNDJTRXJONXRDTFRQdXp2WjA2ekFuRU1MVHc?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOZ0ZiYzA0cDRqOGVOOE55LUEzZmZSSGtsaTZEcWlfU1hJcVJTNm9FcjI4cEhfTnp2bENVaS1nVEN6aUUwck50MGhZVUE4aXBrWXVscDByaUcyZ3pPZFVBdXEwY3FORnNHdnlIa0xOVUhXVjVEZUdCWkZoWWw1WlVPd1M2MjR2WW9KODdKMzR5cGNyem9veE9LbXZjRldGSm5xdl9VVE5HZnZXYmc?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxObGpDU1p4QmJUQktkYkljNkFXZFBHT053b2FmYUwzVlZVQnJrZnZrc2M4aUlHMkxHY0RiZEJ4QTRwUlJXYU10TUI1Vy1Rc2FYT0E2RVlnMGtNbURnTEFYWW5TejFaT09iTnV2WnFjTllBNlJGR2dmLTgzLW1aM3FUY2g0WUp5SVVBWmVuOEtPakFXeDVlU0lYMw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
