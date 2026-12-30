# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T05:16:21.751496+00:00**
- AI status: **Partial: 1 headline remains unclassified and excluded from research conclusions**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 2, 'ai': 8, 'unknown': 1, 'irrelevant': 13})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 9 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 37.5%; oldest publication 2026-12-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 140.1100 |
| Return 1D (%) | -1.2267 |
| Return 1W (%) | 3.8390 |
| Return 1M (%) | -6.7487 |
| Return YTD (%) | -24.5778 |
| Return 1Y (%) | -25.2671 |
| Annualized volatility (%) | 55.0199 |
| Beta vs SPY | 2.4967 |
| Max drawdown (%) | -50.0876 |
| Sharpe (rf=0) | -0.2707 |
| Downside deviation (rf=0, %) | 34.1834 |
| Sortino (rf=0) | -0.4358 |
| Historical VaR 95% (1D, %) | 4.4975 |
| Historical ES 95% (1D, %) | 6.4650 |
| Correlation vs SPY | 0.7194 |
| Tracking error vs SPY (%) | 44.9822 |
| P/E (trailing) | 15.05 |
| P/B | 12.64 |
| EV/EBITDA | 13.67 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 8.42 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.30 |
| MA50 | 164.0423 |
| Close vs MA50 (%) | -14.5891 |
| MA200 | 197.1608 |
| Close vs MA200 (%) | -28.9362 |
| RSI (14, Wilder) | 46.2362 |
| MACD (12,26) | -5.9817 |
| MACD signal (9) | -9.3441 |
| MACD histogram | 3.3623 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 140.1100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.2267 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.8390 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.7487 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -24.5778 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -25.2671 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 55.0199 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.1834 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.4358 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4975 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.4650 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7194 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 44.9822 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4967 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.0876 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.2707 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.4198 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.2999 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.0494 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.2362 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.3623 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -14.5891 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -28.9362 -> Clearly below the moving-average trend level.

## TAILWINDS

### Not Nvidia. Not Broadcom. This Is the AI Chip Stock I Would Buy and Hold for the Next 10 Years
- Summary: Author recommends holding NVDA for long-term growth, citing AI chip dominance.
- Date: 2026-12-28 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxPa2tJYzdoUlE2eTFhQUxXeXBmbjJFM1RGQzRDY1lQZ1NWbkxfWDRBdmtIbVVkTXdRVFZwUkVTWnppbFN4ZTQwR0ZCZUE5akJFaG9yV2hld0M0a1pQcE5MZTBrR0VHNi1CSG4tVmpnX05uRmVsakptVEpEdUxNMDhadE01Qzk4TTV0MXRqSFZrVnhEaUtjOXVvdXRRcmFjdFUwT1FxamNkbUE2TXM1bTJ5RU1Ic3NJMEpWeGM2a1QzTVVNQzFJR3NHbHNLd2owVGRC?oc=5>

### Here’s What Solidifies NVIDIA’s (NVDA) Position in AI Workloads
- Summary: Highlights NVIDIA’s strengths in AI workloads, reinforcing its market leadership.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOOVZ5R2RESnMwd2tMWjAtNENmQ1psbVh2b2dJWFc2Y1pRMEhNVzJjbEpvbDQzNnIxNjRvdURtU0owX1JJdFdrTDBFVXdxSzcyRFJobi1XRzFEdjZGbHFoZjhNand3bjFFX0Rrby16S0hqcjhTME5qNDJxZTJUQmhNdFQydThWa1VCNEVXZkltS0E2N04xUUJFU2NfWGp1MmM?oc=5>

### Nvidia Stock Could Hit $400 by 2028. Here's What Has to Happen.
- Summary: Analysts forecast Nvidia’s stock could reach $400 by 2028 if certain growth and margin targets are met.
- Date: 2026-12-29 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPYmU2Vmp4TVNMYVBjTk9WWXpvSHE0SWJ0UHVKVFJPZUlhYklTY1Z4VE9GRUNfdF9HNjhSbXhVUGFYMUFkajJQSzVHQTFLZl9lZGJveVQxSmttYzlpejgyMkIxaHZkaWtHcHlEX1NpbXA2dXN0UVhiMWxxU3pUcTVjOVlqUjdjOFVrR2plRENB?oc=5>

## HEADWINDS

### Nvidia Was the Worst-Performing Mag 7 This Year. How to Play NVDA Stock in 2027.
- Summary: Nvidia Was the Worst-Performing Mag 7 This Year. How to Play NVDA Stock in 2027.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxOWWVoT0VEOWMwemh5YkFXcXpfMDJaajdVTkI3TS1wMDdfR3ZqTkJrSHZ3c0MyU1VNay0xQjliTU1UakZxZXp1aWIxdWtjRFFUVXdYX2tCS0Fwa1pILXBpU0dKTmNGeGNSUGJ3bkVTSDhUaEtlbHE2a2VmdkZxdTd3QUlVbmJpZXktWTVvSDEzc0FOcHpZNkk1QW5EcnFkZnJHbEtVdjc2RXRld3dQbjA1UjR1TnRNQlJ2TEZoRWl4OA?oc=5>

### Broadcom CEO Hock Tan Delivers Bad News for Nvidia Stock Investors. Is It Time to Sell?
- Summary: Broadcom CEO’s remarks are perceived as negative for NVIDIA investors.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOUlQwM0o1YjBkUDFJMnhmLWV6QWE0c0hmNl83YXpHN3BFRWd1S0FCMU5BVjdXOW5zUzRhOFZ5U2h5a0lyeFlQRkNqbmhIOVV3ZUMtRHg4VnlRYTVzeDdtNW1NYUF6c2Rta1p0SU9XR2o4RUdyc0xxTjRoSzZTN3AteVEyb0FBcmoyZlYxaC1qR0ZJSEVQNkVxa0VzTQ?oc=5>

## CATALYSTS

### Nvidia (NASDAQ:NVDA) Stock Left Out of Bank of America’s Top 5 Chip Picks for 2027 as Price Target Slashed 36%
- Summary: Nvidia (NASDAQ:NVDA) Stock Left Out of Bank of America’s Top 5 Chip Picks for 2027 as Price Target Slashed 36%
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTE40eUdBZlJIZTkxZl9iNThOeHdEXzhhQjVJVWswVkNhMEVJNWtncXYzNDJKSFNRc2lMdUdOWHRFTVdjM1NOa3ZGQnRDNFBwd1h5YzV0aTZzcTVSdTJDWEduMXU3alhiMUlJSUhiYzJ1UUx0bEZZTU1KdFppeTZBQQ?oc=5>

### Nvidia Stock: Wall Street Sees 61% Upside from Here as Valuation Looks Attractive
- Summary: Wall Street expects a 61% upside, valuing Nvidia attractively.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNclBKTGR5WnhRcjdLaUcwck5VbDN0ZzlWNllrR1RseVpldUx3R0x5S3h1QWV5ZHc2UUNuc1JtVXJyaWtvZ2RXRzlybzVLRXVzaEZmQXhOS2tpREtnTy01M3ZnUERZUnFyVHBvNlQwd3BWeDNTT1lVa3JOdDhHLTliQ1J2X1VjUlhqc3JpQjNBWGM0dlVmUXRkTkw5M2Ixa19YeXF0V1VHdXNpelNXQWwwcExrLTd2djFsbFZrd00xajQ?oc=5>

### NVIDIA (NVDA): Underweight Stance Detracts as AI Infrastructure Demand Fuels Share Rally
- Summary: Analyst underweight stance amid strong AI demand, suggesting mixed outlook.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOZjFYTGFWU1FvOU9nbGY5bHcwRzNFQjhubWt4LWhib1RjZGRjRHVQS0RtWkl6UkZlR3BKNl9MMjlZNUs2UEdwTjFSOGNSMFJ1TWxVVjJRSTVkREh5RkFJV05CNmdSMjRUNzRLSGp2R0lRRV9xdmoyRVFWMWVMU2JRaXJtSjFXZFJyT2thRWdlblUtQV9JMnJ1Vk1qWkpfdWowNkdQa0U3Zw?oc=5>

### One Nvidia Supplier Just Made a Move That Could Boost NVDA Stock in 2027
- Summary: A supplier’s recent action may enhance NVIDIA’s performance by 2027, potentially driving stock gains.
- Date: 2026-12-27 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPUUc3V3F5dS14MFJtRk96SFZBVnYxYjN0ZVpLS1pkOXM2bjJwUXBzZHJURUxtVjRpR0kwV0oyRnlwVTBaQnR3X3Q3aGNTODlTTHNLdDJJRUFXckhDb1JKUGZySFlHaWtNeHNfVklEemlWSnY1aTlFV2N3NHFaSVIyU3FMMW10NkNGN2o2SVl4dS1nTW1jNVVTd1p3?oc=5>

## RISKS

### Nvidia: 4 Big Risks Looming Over 2027 (Rating Upgrade) (NASDAQ:NVDA)
- Summary: Identifies four significant risks affecting NVIDIA through 2027.
- Date: 2026-12-29 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNSHBxelpFYnZXT0cySEdURjNRQWpwekk1RXFIRVhQRXRtWFhKcGhkWnNzN0Fvc1JYb1h0Mkx6Umg1WE1maU9jZFhmc0RpRFRBZF8yYzdzeThEZFFPQzRyQy1ZZ3c1aV9RSUVsdDdnUmo5Q2Z5WFhscFdMRmhyVlZITFp1RzdfWTdDUGhZdVBrWkNQempSYkY4?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **15.05** | **12.64** | **13.67** | **103.20** | **3,362,640,101,376.00 USD** | **-25.27** |
| AMD | 101.91 | 11.44 | 69.61 | 44.70 | 789,383,544,832.00 USD | 121.21 |
| AVGO | 42.75 | 16.93 | 30.25 | 96.70 | 1,903,926,968,320.00 USD | 14.75 |
| INTC | N/A | 2.66 | 16.64 | 20.90 | 305,612,488,704.00 USD | 56.76 |

Peers fetched as_of: 2026-12-29; NVDA reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-09
- Revenue (latest available single quarter): 115,844,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- Net income (latest available single quarter): 65,287,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi0AFBVV95cUxPa2tJYzdoUlE2eTFhQUxXeXBmbjJFM1RGQzRDY1lQZ1NWbkxfWDRBdmtIbVVkTXdRVFZwUkVTWnppbFN4ZTQwR0ZCZUE5akJFaG9yV2hld0M0a1pQcE5MZTBrR0VHNi1CSG4tVmpnX05uRmVsakptVEpEdUxNMDhadE01Qzk4TTV0MXRqSFZrVnhEaUtjOXVvdXRRcmFjdFUwT1FxamNkbUE2TXM1bTJ5RU1Ic3NJMEpWeGM2a1QzTVVNQzFJR3NHbHNLd2owVGRC?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOOVZ5R2RESnMwd2tMWjAtNENmQ1psbVh2b2dJWFc2Y1pRMEhNVzJjbEpvbDQzNnIxNjRvdURtU0owX1JJdFdrTDBFVXdxSzcyRFJobi1XRzFEdjZGbHFoZjhNand3bjFFX0Rrby16S0hqcjhTME5qNDJxZTJUQmhNdFQydThWa1VCNEVXZkltS0E2N04xUUJFU2NfWGp1MmM?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPYmU2Vmp4TVNMYVBjTk9WWXpvSHE0SWJ0UHVKVFJPZUlhYklTY1Z4VE9GRUNfdF9HNjhSbXhVUGFYMUFkajJQSzVHQTFLZl9lZGJveVQxSmttYzlpejgyMkIxaHZkaWtHcHlEX1NpbXA2dXN0UVhiMWxxU3pUcTVjOVlqUjdjOFVrR2plRENB?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPYkRiUG92T1R0MzhrR3JhUjVJS1lJZjkwRWIzdFBFX05PN0ZyNFdCdHEzN1Axa1RlTVNZak5BZmZaMUNsT2pheHVZZzBxMzhRclZ4Y2tFTVl3MWhGNm9jMHpzam40a3lFa19VNG1yenUyb0pmTThSLUE5WUZBUXdsZno5M2lNNDhGUFVHS05La2U4c1VTaUNCTllBeVBFS0RheGZwNkF4dXljUQ?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxOWWVoT0VEOWMwemh5YkFXcXpfMDJaajdVTkI3TS1wMDdfR3ZqTkJrSHZ3c0MyU1VNay0xQjliTU1UakZxZXp1aWIxdWtjRFFUVXdYX2tCS0Fwa1pILXBpU0dKTmNGeGNSUGJ3bkVTSDhUaEtlbHE2a2VmdkZxdTd3QUlVbmJpZXktWTVvSDEzc0FOcHpZNkk1QW5EcnFkZnJHbEtVdjc2RXRld3dQbjA1UjR1TnRNQlJ2TEZoRWl4OA?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOUlQwM0o1YjBkUDFJMnhmLWV6QWE0c0hmNl83YXpHN3BFRWd1S0FCMU5BVjdXOW5zUzRhOFZ5U2h5a0lyeFlQRkNqbmhIOVV3ZUMtRHg4VnlRYTVzeDdtNW1NYUF6c2Rta1p0SU9XR2o4RUdyc0xxTjRoSzZTN3AteVEyb0FBcmoyZlYxaC1qR0ZJSEVQNkVxa0VzTQ?oc=5
- https://news.google.com/rss/articles/CBMifkFVX3lxTE40eUdBZlJIZTkxZl9iNThOeHdEXzhhQjVJVWswVkNhMEVJNWtncXYzNDJKSFNRc2lMdUdOWHRFTVdjM1NOa3ZGQnRDNFBwd1h5YzV0aTZzcTVSdTJDWEduMXU3alhiMUlJSUhiYzJ1UUx0bEZZTU1KdFppeTZBQQ?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNclBKTGR5WnhRcjdLaUcwck5VbDN0ZzlWNllrR1RseVpldUx3R0x5S3h1QWV5ZHc2UUNuc1JtVXJyaWtvZ2RXRzlybzVLRXVzaEZmQXhOS2tpREtnTy01M3ZnUERZUnFyVHBvNlQwd3BWeDNTT1lVa3JOdDhHLTliQ1J2X1VjUlhqc3JpQjNBWGM0dlVmUXRkTkw5M2Ixa19YeXF0V1VHdXNpelNXQWwwcExrLTd2djFsbFZrd00xajQ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOZjFYTGFWU1FvOU9nbGY5bHcwRzNFQjhubWt4LWhib1RjZGRjRHVQS0RtWkl6UkZlR3BKNl9MMjlZNUs2UEdwTjFSOGNSMFJ1TWxVVjJRSTVkREh5RkFJV05CNmdSMjRUNzRLSGp2R0lRRV9xdmoyRVFWMWVMU2JRaXJtSjFXZFJyT2thRWdlblUtQV9JMnJ1Vk1qWkpfdWowNkdQa0U3Zw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPUUc3V3F5dS14MFJtRk96SFZBVnYxYjN0ZVpLS1pkOXM2bjJwUXBzZHJURUxtVjRpR0kwV0oyRnlwVTBaQnR3X3Q3aGNTODlTTHNLdDJJRUFXckhDb1JKUGZySFlHaWtNeHNfVklEemlWSnY1aTlFV2N3NHFaSVIyU3FMMW10NkNGN2o2SVl4dS1nTW1jNVVTd1p3?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNSHBxelpFYnZXT0cySEdURjNRQWpwekk1RXFIRVhQRXRtWFhKcGhkWnNzN0Fvc1JYb1h0Mkx6Umg1WE1maU9jZFhmc0RpRFRBZF8yYzdzeThEZFFPQzRyQy1ZZ3c1aV9RSUVsdDdnUmo5Q2Z5WFhscFdMRmhyVlZITFp1RzdfWTdDUGhZdVBrWkNQempSYkY4?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
