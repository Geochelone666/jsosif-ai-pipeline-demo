# T Intelligence Report

- ticker: **T**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/T/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/T/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:53:11.397813+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 19, 'rule': 4, 'ai': 8, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/T** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 19 unique headlines; 10 named publishers; 0 exact duplicates; 19 HTTPS source links; largest publisher share 26.32%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 22.9800 |
| Return 1D (%) | 0.3493 |
| Return 1W (%) | -0.5195 |
| Return 1M (%) | 6.2413 |
| Return YTD (%) | -3.0739 |
| Return 1Y (%) | -4.7609 |
| Annualized volatility (%) | 28.8011 |
| Beta vs SPY | -0.3221 |
| Max drawdown (%) | -28.8854 |
| Sharpe (rf=0) | 0.0361 |
| Downside deviation (rf=0, %) | 21.9340 |
| Sortino (rf=0) | 0.0474 |
| Historical VaR 95% (1D, %) | 2.8611 |
| Historical ES 95% (1D, %) | 4.6484 |
| Correlation vs SPY | -0.1695 |
| Tracking error vs SPY (%) | 34.7410 |
| P/E (trailing) | 12.29 |
| P/B | 1.46 |
| EV/EBITDA | 7.46 |
| Revenue growth (%) | 5.30 |
| Forward P/E (estimate) | 8.85 |
| Gross margin (%) | 59.74 |
| Operating margin (%) | 22.59 |
| Return on equity (%) | 11.61 |
| Free cash flow yield (%) | 7.73 |
| MA50 | 22.6147 |
| Close vs MA50 (%) | 1.6152 |
| MA200 | 24.0940 |
| Close vs MA200 (%) | -4.6236 |
| RSI (14, Wilder) | 56.5001 |
| MACD (12,26) | 0.1664 |
| MACD signal (9) | 0.0720 |
| MACD histogram | 0.0943 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'T': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 22.9800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3493 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.5195 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 6.2413 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -3.0739 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -4.7609 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 28.8011 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9340 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0474 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8611 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.6484 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1695 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.7410 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.3221 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8854 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0361 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.8455 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 59.7420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 22.5930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.6130 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.7270 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.2888 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.5001 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0943 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.6152 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -4.6236 -> Slightly below the moving-average trend level.

## TAILWINDS

### This AT&T Analyst Is No Longer Bearish; Here Are Top 5 Upgrades For Thursday
- Summary: An analyst shifts from bearish to bullish on AT&T, recommending upgrades. The change reflects optimism about the company's performance and future prospects.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxQUHM0bkpfY3Q1ZE5jbFdEX3UtMU9UUXhyT2J3dnpQVEZNUF9lSzRUWFA3ZzBCMDVkOExKYVB1dVBObk5wdlJYbVVPY3h2RUY2MjAwT01NRlJJZi1LQTVaTmtwMVlaYW5kUmsyNDU0ZGh0MlNvalZtZmk2b1IxakZZZTZjX21uaU9CMjFtOHBGZ3hMSklDcGFGaGFzSWZrdVpENFphd3NmMWw3QU8xNkRKRWlIMC0xQQ?oc=5>

### Verizon, T-Mobile, and AT&T: telecom stock picks amid SpaceX competition fears
- Summary: Analyst picks highlight AT&T as a favorable investment amid SpaceX competition concerns.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxOSG1OQ0pybXFRNzA5Zld6V25iLVlUeXhtVlR4X1F0OWVFbHBaMU53d28yR3p6dkxRNklFX0V2U1VVNUFQZlN1SDZ5R1BqZm91SmxWcDZ5bFR3SE1hN256SnNQd29MMUtGdEVESjNZbHZNMzgwSXNWZXBKRndmV0x1aGZGSGZWekVzYV8tdjFMUHY1VHFCS3EzZHNLdThSbVc0S0dKZE5zcEQ0TnU3dWlwdmZROGJkandxdTQ3V1RyVVdRMDNSRzJRZHA5a2lDdnJP?oc=5>

### AT&T: Improving Growth Prospects And An Attractive Valuation (NYSE:T)
- Summary: AT&T’s growth outlook and valuation are deemed attractive by analysts.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPNWJVUXUtTFNaM3JXZ1ZJTy1GZ0pmTWNmclNoWktVTkgzVFpTZDQxMWpUZ01GOHlmWDBfZHdRZ1hqZlJScm9KMGF3SV9GYkVkMnNoemt5ZzRZVDhhalFiRGpkdkNxd0ViQmx1UFBvb2Z6YWw5eWFyV2ZFNE1ua25tNVdCbklzM3JiVTk3MHZ4T0x0UWRfMnl1R1pYRFVCYllfTXR3Y0hmWQ?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### AT&T (T) Renews U.S. Soccer Deal On A Narrative That Sees Shares Below Fair Value
- Summary: AT&T (T) Renews U.S. Soccer Deal On A Narrative That Sees Shares Below Fair Value
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxQQVZtQ0RpX3VqWmI3SEhWU2lXYTUya1l0LTNVcWFTdTdCOENrYUV2RVVScXZlWVZGdTBjblRlc0NUX2hnVzgzQjZVQkJ0blVBX3JFSHU2WFFXV2t5MkM3WGRaaE1kbk5DLUpmakhlZ2lvcFh2Q3c1NjkzUEk2LVRpYnRnUW91bk44ZnVLOQ?oc=5>

### AT&T or BP: The One Dividend Stock I’d Hold for the Next 10 Years
- Summary: AT&T or BP: The One Dividend Stock I’d Hold for the Next 10 Years
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNdDlDakUxQTMxeTNueG5OcEIwcFpBZGFXYlZoNnF6dmZVMm1DM184a2xGdkFiRXZpRF9wQkZPZnV5QWRTRzZOelZNS1hHNWI1a0QzSkNTRUlqRVQtaXBLbHU2Sl9IeXJxaHMzbXIxYTJwVlB3eVFUcW5RZjd2SUFSZGpGWURWVkw2Z3VId1hsM1ZrZw?oc=5>

### AT&T (T) granted Sanders 23,876 stock units. She acquired 227 deferred units via payroll and a company match.
- Summary: AT&T (T) granted Sanders 23,876 stock units. She acquired 227 deferred units via payroll and a company match.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPWEJnLUpPdEpTNHdHNVRLbXhqMGNfemZER21oUnlTX0loalluZUVJOWdJeFpVR1FpbkJxeHlBMmFNQlgweTlYZHlsZHNCblZfM1g4eUJOaF9ZUXlHU1BZelZOQWhBSGF3Q2Vrd24tal90bGYtUW1YQW00ODM1eDVqWFlDTWhsbS02dTJEMUFCWGFYamZuRlBQTXlvcUMzWjVI?oc=5>

### AT&T (T) CFO Desroches acquired 1,939.032 deferred stock units via payroll deductions and a partial company match.
- Summary: AT&T (T) CFO Desroches acquired 1,939.032 deferred stock units via payroll deductions and a partial company match.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQb2N4ZXBEV0VVT1hPTVlCckZHSFJzWmVxcndOaGE5dmFUVnU3Q2hHZXVhMkdzRXNJU2p4NmdkQmlaeU5UWXl4U2QwT1VwOFJGNmpTYW1yRjNvYTFQUUVSTGhxOFpJVlVIREI3LW1xaENkRkk5U2hEaklDaUNDZnNQZ3ZXQkc5ZDlTY2FsNjNOX0lfRTRqTGVqSTByd0hjVGFm?oc=5>

### Free Cash Flow Outlook Could Be A Game Changer For AT&T Stock (T)
- Summary: AT&T’s free cash flow outlook may significantly influence its stock.
- Date: 2026-12-05 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPcGMzczhVN09GSk9qTWFrRlBmMzhUWHBOS1ZSN1JCS0l2a0xyZDVSMjh5dEFLQWEwdUtwVjdkUExVb0NROEdmR1hIRmhIMUJUSXVXQlN6YllKdVp6Qm9Venp5SnJpcFlzMDRULTA2ZmVsVklpR2hUbDVFOUVrVDNMWmZOaU9sUXdQUmhXcWdiVk1PUEk2OTdUWA?oc=5>

### The 540 stock units AT&T (T) director Luczo acquired pay out in cash after he leaves the board.
- Summary: Director Luczo received cash payout for stock units after board departure.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOMTh6VldXRkh3bFZaMk94Y3FNaXg2V0VMa1ZVSjh5bWVUTlJ6SWxPNWtUZ1Jqei1VTEpNNVVVRldUdHRZb2JVYmdvTEZWMkVPX3NOaWdvN0wzVm1iR09WN3YzRTdzRWpydTZ3TVB0eTh4eUM2UGt5UGhtQW45U2Q3a0dpbDdlWjNSSVhYUkFpUk9rV05pVDVGczN4TjlyY3pE?oc=5>

### With a partial company match, AT&T (T) officer Lori Lee acquired 389.612 stock units via payroll.
- Summary: Insider purchase by AT&T officer signals confidence in the company.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNUWhXeHJ0eUpiZmJXOUlVZ3lmNjNQYWRPeW5ORUdLNU5TSFFGMXVFTzR4Z3dFN2Z4aTA4SUJtZXJQOVdHbUpEbEdBZGxzZWQwWm4wNExlaTRpM1ktZWdXUi14WkNjY0VLMVppaG1ka1BoSHVpZ2V5QVlYRkVlQmNvT1pjNDFIeUwtSEJud09mQXR6bUc1UTVOU0xfSUlWM2Nw?oc=5>

### With payroll deductions and a partial company match, AT&T (T) COO McElfresh acquires 541.124 deferred stock units.
- Summary: AT&T COO McElfresh uses payroll deductions and company match to acquire 541.124 deferred stock units, enhancing employee ownership.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNWE9Pb3hvNzhDSzNueE1uNkoyRDdKVVRrS1hKeGtCblBoSVNmTGswN1VRc0JzcjM4am1lb2R5cFA3T1kzaWN6bFlVOUhwRno5U0NXYjQzMFMzNm9KaDJlbHJHYWVYeVhBclhEdjBqemlYT0tvcDV6LVd2VFNUNEt6eEhCNU5uSGJkM1FvbWM0ZTFjaVNRSGdxMU5xOTJwRkpt?oc=5>

## RISKS

### SPCX Stock Slips Overnight: AT&T Asks If Grain Was SpaceX’s ‘Stalking Horse’ In $8B Airwaves Bid
- Summary: AT&T’s inquiry into SpaceX’s bid raises competitive risk concerns.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQSlNKMlhmZk5Id3pJTTlqSEdvQUdZYV8zbjBJbDRBUVFvWGw3U0JtbnlDX25VV0R5QjRibmdkSkwtWEJfWm00ei1JSy1LclFRWGhOaGI3aDhNTWZGdnZDc3dIZUNHZ3dJai1fNWZobl9ld1ZwQXJiV1ZwV0UzdDR6clN3ZzRUWGxIZFdnRG16bk9vMm1fRDV0Tw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **T** | **12.29** | **1.46** | **7.46** | **5.30** | **154,804,158,464.00 USD** | **-4.76** |
| VZ | 12.43 | 1.91 | 7.57 | 1.50 | 201,924,837,376.00 USD | 24.64 |
| TMUS | 16.28 | 3.19 | 8.26 | 7.40 | 178,879,348,736.00 USD | -17.57 |
| BCE | 11.60 | 1.34 | 7.36 | 2.20 | 20,012,003,328.00 USD | -3.99 |

Peers fetched as_of: 2026-12-07; T reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 32,322,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 891,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/732717/000073271726000372/t-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMitgFBVV95cUxQUHM0bkpfY3Q1ZE5jbFdEX3UtMU9UUXhyT2J3dnpQVEZNUF9lSzRUWFA3ZzBCMDVkOExKYVB1dVBObk5wdlJYbVVPY3h2RUY2MjAwT01NRlJJZi1LQTVaTmtwMVlaYW5kUmsyNDU0ZGh0MlNvalZtZmk2b1IxakZZZTZjX21uaU9CMjFtOHBGZ3hMSklDcGFGaGFzSWZrdVpENFphd3NmMWw3QU8xNkRKRWlIMC0xQQ?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxOSG1OQ0pybXFRNzA5Zld6V25iLVlUeXhtVlR4X1F0OWVFbHBaMU53d28yR3p6dkxRNklFX0V2U1VVNUFQZlN1SDZ5R1BqZm91SmxWcDZ5bFR3SE1hN256SnNQd29MMUtGdEVESjNZbHZNMzgwSXNWZXBKRndmV0x1aGZGSGZWekVzYV8tdjFMUHY1VHFCS3EzZHNLdThSbVc0S0dKZE5zcEQ0TnU3dWlwdmZROGJkandxdTQ3V1RyVVdRMDNSRzJRZHA5a2lDdnJP?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPNWJVUXUtTFNaM3JXZ1ZJTy1GZ0pmTWNmclNoWktVTkgzVFpTZDQxMWpUZ01GOHlmWDBfZHdRZ1hqZlJScm9KMGF3SV9GYkVkMnNoemt5ZzRZVDhhalFiRGpkdkNxd0ViQmx1UFBvb2Z6YWw5eWFyV2ZFNE1ua25tNVdCbklzM3JiVTk3MHZ4T0x0UWRfMnl1R1pYRFVCYllfTXR3Y0hmWQ?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxQQVZtQ0RpX3VqWmI3SEhWU2lXYTUya1l0LTNVcWFTdTdCOENrYUV2RVVScXZlWVZGdTBjblRlc0NUX2hnVzgzQjZVQkJ0blVBX3JFSHU2WFFXV2t5MkM3WGRaaE1kbk5DLUpmakhlZ2lvcFh2Q3c1NjkzUEk2LVRpYnRnUW91bk44ZnVLOQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNdDlDakUxQTMxeTNueG5OcEIwcFpBZGFXYlZoNnF6dmZVMm1DM184a2xGdkFiRXZpRF9wQkZPZnV5QWRTRzZOelZNS1hHNWI1a0QzSkNTRUlqRVQtaXBLbHU2Sl9IeXJxaHMzbXIxYTJwVlB3eVFUcW5RZjd2SUFSZGpGWURWVkw2Z3VId1hsM1ZrZw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPWEJnLUpPdEpTNHdHNVRLbXhqMGNfemZER21oUnlTX0loalluZUVJOWdJeFpVR1FpbkJxeHlBMmFNQlgweTlYZHlsZHNCblZfM1g4eUJOaF9ZUXlHU1BZelZOQWhBSGF3Q2Vrd24tal90bGYtUW1YQW00ODM1eDVqWFlDTWhsbS02dTJEMUFCWGFYamZuRlBQTXlvcUMzWjVI?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQb2N4ZXBEV0VVT1hPTVlCckZHSFJzWmVxcndOaGE5dmFUVnU3Q2hHZXVhMkdzRXNJU2p4NmdkQmlaeU5UWXl4U2QwT1VwOFJGNmpTYW1yRjNvYTFQUUVSTGhxOFpJVlVIREI3LW1xaENkRkk5U2hEaklDaUNDZnNQZ3ZXQkc5ZDlTY2FsNjNOX0lfRTRqTGVqSTByd0hjVGFm?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPcGMzczhVN09GSk9qTWFrRlBmMzhUWHBOS1ZSN1JCS0l2a0xyZDVSMjh5dEFLQWEwdUtwVjdkUExVb0NROEdmR1hIRmhIMUJUSXVXQlN6YllKdVp6Qm9Venp5SnJpcFlzMDRULTA2ZmVsVklpR2hUbDVFOUVrVDNMWmZOaU9sUXdQUmhXcWdiVk1PUEk2OTdUWA?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOMTh6VldXRkh3bFZaMk94Y3FNaXg2V0VMa1ZVSjh5bWVUTlJ6SWxPNWtUZ1Jqei1VTEpNNVVVRldUdHRZb2JVYmdvTEZWMkVPX3NOaWdvN0wzVm1iR09WN3YzRTdzRWpydTZ3TVB0eTh4eUM2UGt5UGhtQW45U2Q3a0dpbDdlWjNSSVhYUkFpUk9rV05pVDVGczN4TjlyY3pE?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNUWhXeHJ0eUpiZmJXOUlVZ3lmNjNQYWRPeW5ORUdLNU5TSFFGMXVFTzR4Z3dFN2Z4aTA4SUJtZXJQOVdHbUpEbEdBZGxzZWQwWm4wNExlaTRpM1ktZWdXUi14WkNjY0VLMVppaG1ka1BoSHVpZ2V5QVlYRkVlQmNvT1pjNDFIeUwtSEJud09mQXR6bUc1UTVOU0xfSUlWM2Nw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNWE9Pb3hvNzhDSzNueE1uNkoyRDdKVVRrS1hKeGtCblBoSVNmTGswN1VRc0JzcjM4am1lb2R5cFA3T1kzaWN6bFlVOUhwRno5U0NXYjQzMFMzNm9KaDJlbHJHYWVYeVhBclhEdjBqemlYT0tvcDV6LVd2VFNUNEt6eEhCNU5uSGJkM1FvbWM0ZTFjaVNRSGdxMU5xOTJwRkpt?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQSlNKMlhmZk5Id3pJTTlqSEdvQUdZYV8zbjBJbDRBUVFvWGw3U0JtbnlDX25VV0R5QjRibmdkSkwtWEJfWm00ei1JSy1LclFRWGhOaGI3aDhNTWZGdnZDc3dIZUNHZ3dJai1fNWZobl9ld1ZwQXJiV1ZwV0UzdDR6clN3ZzRUWGxIZFdnRG16bk9vMm1fRDV0Tw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
