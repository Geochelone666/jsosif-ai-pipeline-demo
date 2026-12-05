# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-04**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-04**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-05T06:00:06.086847+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 4, 'ai': 7, 'unknown': 0, 'irrelevant': 12})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261204T125203Z-1528874f/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 12 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 21.74%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 450.0000 |
| Return 1D (%) | -3.6629 |
| Return 1W (%) | -8.6943 |
| Return 1M (%) | -18.8792 |
| Return YTD (%) | -6.1805 |
| Return 1Y (%) | -5.6381 |
| Annualized volatility (%) | 34.2446 |
| Beta vs SPY | 0.9279 |
| Max drawdown (%) | -27.9702 |
| Sharpe (rf=0) | -0.0022 |
| Downside deviation (rf=0, %) | 22.2016 |
| Sortino (rf=0) | -0.0034 |
| Historical VaR 95% (1D, %) | 2.9551 |
| Historical ES 95% (1D, %) | 4.1609 |
| Correlation vs SPY | 0.4090 |
| Tracking error vs SPY (%) | 31.2691 |
| P/E (trailing) | 23.49 |
| P/B | 7.10 |
| EV/EBITDA | 16.58 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 18.59 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 515.9497 |
| Close vs MA50 (%) | -12.7822 |
| MA200 | 445.5569 |
| Close vs MA200 (%) | 0.9972 |
| RSI (14, Wilder) | 27.1512 |
| MACD (12,26) | -14.8129 |
| MACD signal (9) | -9.9233 |
| MACD histogram | -4.8897 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 450.0000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -3.6629 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -8.6943 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -18.8792 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -6.1805 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -5.6381 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.2446 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.2016 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0034 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9551 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1609 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4090 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.2691 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9279 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.9702 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0022 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.5922 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0896 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.4864 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 27.1512 -> Oversold momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -4.8897 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -12.7822 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 0.9972 -> Slightly above the moving-average trend level.

## TAILWINDS

### Microsoft Stock At Risk Of Giving Up Gains Amid Potential 'AI Winter'. Is Microsoft A Sell Now?
- Summary: Microsoft Stock At Risk Of Giving Up Gains Amid Potential 'AI Winter'. Is Microsoft A Sell Now?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOa0gwSU9aQnA0b3NCMy1HS1AtM3F6b0RiUWhYOENucFNWa3Z6M1FEQ05DcG9wSFhqMUtfQktTQmZjd1ZSQmV6VWQ3TnRYbVFKa0d4WmswUnFiM1Juc0pSZWd1N05jRm00S09Kc2hZTm53UWRpUC13UU8xbE1SWEhwcHpuU1M?oc=5>

## HEADWINDS

### Microsoft Stock Was Dodging the AI Selloff. Not Anymore.
- Summary: Microsoft Stock Was Dodging the AI Selloff. Not Anymore.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOVTB2cGJnLXZTOWJZX2RESW1uenhHWERmOXV2Nl81RWU4V0U0T1RLeC05NFFsZGVOUDVsWVdfY2s0c0RPWS1UbW5mdmtjM0VfeDFqYW5qSEJ5X2pNWm1mQ3JxR19UV2p5M29KcEZUOXMtWUx0MTIzbmk2Rl9lcUhBam0wbnNYYUVuOUdj?oc=5>

### Microsoft Stock (MSFT) Falls 2.0% as NSA Warning Hits Tech (Dec 3)
- Summary: Microsoft Stock (MSFT) Falls 2.0% as NSA Warning Hits Tech (Dec 3)
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxOdURISWtvTWpqWjlOdjlRZERVN0RfaTFQa3JDYTFEcVpfZWlxTzd5NDNTNlpfU01BYnJwd0wzZFlwWHRxZ2JTeFFxTmZfSEVZY2NUaFoyVjVXRjBhd0ZwU3VueV83MWd0S0VCei1HeDNhaWRHY0g5cmdmblFRbEFuNXhxUQ?oc=5>

### Microsoft Stock (MSFT) Falls 1.1% to $487.20 (Nov 30)
- Summary: Microsoft Stock (MSFT) Falls 1.1% to $487.20 (Nov 30)
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxPWjd4bU5EdHZuT3lNSEYycmFhRUF5bnU1cWgzMXkxN1RFTjlLWGw3QXFwSnBtVGtBeE0tY1lzWjFyRF9FOU51QUhuUzJLWnVWVnhJdkoyaGtReTNyRnZnRmtqZS14Rk9QYmJvbEFEU01yOGNmRnNfNFRLRkw4MDZqcVNNZw?oc=5>

## CATALYSTS

### Microsoft (MSFT) Stock Sinks As Market Gains: What You Should Know
- Summary: MSFT shares fell while the broader market rose, indicating a short‑term sell‑off.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmJYN2dpOVhseV8tb1puWHpzUlRkN3hsUUMxZ1FxbkZjcHluVER1Rjh0d2NwTXpVdFZYNGpyVzBQUWhYckRkSGtVTUFsa2ZFdlllWFZVT2tKcjFISDAyMUF1MVg1aU9zNjRqQk0yaktWNGxlUUFxdmtwVDF0eWl1TlRJS25GSmhsTVZkcTYwSldKRDhuRjM1NTBSbXJ6cnc?oc=5>

### Can Microsoft (MSFT) Be Undervalued If AI Spending Keeps Rising?
- Summary: Analysts question if rising AI spend keeps MSFT undervalued.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNbzRRUEhySHlkMHh5OUtWeXlfYjA3S1M2TkZsdF9HSU1aZkN5RzNPaktRU0VNX0swZFcwQUlwV0ZzclNMczVTN1QydEYyWjdrcllxZ0FZMzV3LVdTUElRUnVLMHZ5V0hDNE5FX2M4S1hVRVFvMHllT1I4WjdWZ3VtRkR3dXZHb05NTFZURkppUzF4SE82YXZTemRzeVdFNEVPODJGajNn?oc=5>

### Microsoft: Brace For The Second Wave Of SaaS Apocalypse, Possibly In 2027 (NASDAQ:MSFT)
- Summary: Microsoft signals potential future SaaS downturn around 2027, indicating strategic caution.
- Date: 2026-12-03 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQaXgyT20zVmlQMmt0b25MN3RKY1pkMzViOFVzTlM0ZzhVTXZua05VNDkySmxYY2VVQmxLZGhERklfMUtTQURWT1lXZ2pxckJDRzl6NjhTdmhtbWxCMW5yZXQ2TEZyYS0zV0EySl9EVVpVV2dIakdmMnByVWdCd05wakpSQnYtX25tYzJaT3AtWjlhVWRSNVpLQ1FiVUJoeW9mUVdVR2xWbUpvS1hE?oc=5>

### Microsoft’s (MSFT) Cloud Momentum Appears Priced In for 2027
- Summary: Microsoft’s cloud growth outlook for 2027 is reflected in current valuation, indicating positive market expectations.
- Date: 2026-12-04 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOZ0dhSjRkd0h1eUZ6UFJIX2lzWkxSZTluN3RIZ05ScXhhY1VyUDZjTGFhZ3VyaVh2M2RLYXZBQ2YtZUYzSDNJZFpTNGRLdGJMQWZsVmhCNnpLNFBjVk0tdFBJSHpjeFhsbXBwQVN0dWJ3cTVNcmNzbHZmb2szSWNRVkVMVzNUTTltRHRRZ0lJbXRGQUFkTDNjRjl2SkJNcHQybjZEcA?oc=5>

## RISKS

### Microsoft (MSFT) Is Under Fresh Pressure In AI Office Software
- Summary: Microsoft faces pressure in AI office software, indicating potential challenges in product performance.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOcEF2V1R2ZEI3cWc2TUxFTFpPRnVzUkVnR3haSzhwNkxGb1VBZWVhSmxTcEpLLWhKSFZjSXJWaGloU1ZmdFNiV3JHZmVSS1l0Y2hBV3NPVGl1S19YNkpDYWxGbFotZ2F2LUcxQ1dsNlJXNkxnWWlsenRsM1U2dUtqc2RpTnBUbXpJR2ZuWC05WW1MLUF0TngtaVo4WU9PMzg4?oc=5>

### Microsoft Has A $184 Billion Problem Few Are Talking About (NASDAQ:MSFT)
- Summary: Microsoft grapples with a $184B issue, signaling significant risk.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNY1dCNGxnUnZ1RjJDcVQ0Y25wTUdVV0JtSG5IRWtTQVlKbHo3MmdJR0ZiRGo5VGhXX2h2M29lc1NXQlQzN0ZRZGh5clhXM24yWkhJOGQwXzFiSWxnRUJoYnhkc3pxT2JFZWFySG5DR1llcGh0TFA4WTFMcUNQTXc1SmpoR19YblNKdUZXRnhTVnR3ZmtjUDJEblpJelBJVGs?oc=5>

### Microsoft Outlook outage seen costing up to $500M (MSFT:NASDAQ)
- Summary: Outage in Outlook could cost up to $500M, posing high risk.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOS2JFMHhSQ3lLM0ZNN3F5X0RtVElxMGdWUUNubkRxTThEOXF2S2UtOWtnMWJxWUZJdENUcm1NeURuZUk2MXNyRHVodFRpaWJfY3lBeUFzVkMwUHhMODdkYU1Tcmxwc3dmc1VuR1dLT05Qb1FCaldhakxYLW8xa2FQUHduaGJYNkwta0JneV9Ybw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **23.49** | **7.10** | **16.58** | **18.80** | **3,341,787,594,752.00 USD** | **-5.64** |
| ORCL | 16.87 | 4.77 | 12.55 | 29.60 | 304,038,871,040.00 USD | -53.89 |
| GOOGL | 14.80 | 5.32 | 18.39 | 24.70 | 3,508,584,841,216.00 USD | -9.91 |
| AMZN | 20.58 | 4.48 | 16.02 | 12.10 | 2,752,159,940,608.00 USD | 11.09 |

Peers fetched as_of: 2026-12-04; MSFT reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-04

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMihAFBVV95cUxOa0gwSU9aQnA0b3NCMy1HS1AtM3F6b0RiUWhYOENucFNWa3Z6M1FEQ05DcG9wSFhqMUtfQktTQmZjd1ZSQmV6VWQ3TnRYbVFKa0d4WmswUnFiM1Juc0pSZWd1N05jRm00S09Kc2hZTm53UWRpUC13UU8xbE1SWEhwcHpuU1M?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOVTB2cGJnLXZTOWJZX2RESW1uenhHWERmOXV2Nl81RWU4V0U0T1RLeC05NFFsZGVOUDVsWVdfY2s0c0RPWS1UbW5mdmtjM0VfeDFqYW5qSEJ5X2pNWm1mQ3JxR19UV2p5M29KcEZUOXMtWUx0MTIzbmk2Rl9lcUhBam0wbnNYYUVuOUdj?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxOdURISWtvTWpqWjlOdjlRZERVN0RfaTFQa3JDYTFEcVpfZWlxTzd5NDNTNlpfU01BYnJwd0wzZFlwWHRxZ2JTeFFxTmZfSEVZY2NUaFoyVjVXRjBhd0ZwU3VueV83MWd0S0VCei1HeDNhaWRHY0g5cmdmblFRbEFuNXhxUQ?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxPWjd4bU5EdHZuT3lNSEYycmFhRUF5bnU1cWgzMXkxN1RFTjlLWGw3QXFwSnBtVGtBeE0tY1lzWjFyRF9FOU51QUhuUzJLWnVWVnhJdkoyaGtReTNyRnZnRmtqZS14Rk9QYmJvbEFEU01yOGNmRnNfNFRLRkw4MDZqcVNNZw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmJYN2dpOVhseV8tb1puWHpzUlRkN3hsUUMxZ1FxbkZjcHluVER1Rjh0d2NwTXpVdFZYNGpyVzBQUWhYckRkSGtVTUFsa2ZFdlllWFZVT2tKcjFISDAyMUF1MVg1aU9zNjRqQk0yaktWNGxlUUFxdmtwVDF0eWl1TlRJS25GSmhsTVZkcTYwSldKRDhuRjM1NTBSbXJ6cnc?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNbzRRUEhySHlkMHh5OUtWeXlfYjA3S1M2TkZsdF9HSU1aZkN5RzNPaktRU0VNX0swZFcwQUlwV0ZzclNMczVTN1QydEYyWjdrcllxZ0FZMzV3LVdTUElRUnVLMHZ5V0hDNE5FX2M4S1hVRVFvMHllT1I4WjdWZ3VtRkR3dXZHb05NTFZURkppUzF4SE82YXZTemRzeVdFNEVPODJGajNn?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQaXgyT20zVmlQMmt0b25MN3RKY1pkMzViOFVzTlM0ZzhVTXZua05VNDkySmxYY2VVQmxLZGhERklfMUtTQURWT1lXZ2pxckJDRzl6NjhTdmhtbWxCMW5yZXQ2TEZyYS0zV0EySl9EVVpVV2dIakdmMnByVWdCd05wakpSQnYtX25tYzJaT3AtWjlhVWRSNVpLQ1FiVUJoeW9mUVdVR2xWbUpvS1hE?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOZ0dhSjRkd0h1eUZ6UFJIX2lzWkxSZTluN3RIZ05ScXhhY1VyUDZjTGFhZ3VyaVh2M2RLYXZBQ2YtZUYzSDNJZFpTNGRLdGJMQWZsVmhCNnpLNFBjVk0tdFBJSHpjeFhsbXBwQVN0dWJ3cTVNcmNzbHZmb2szSWNRVkVMVzNUTTltRHRRZ0lJbXRGQUFkTDNjRjl2SkJNcHQybjZEcA?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOcEF2V1R2ZEI3cWc2TUxFTFpPRnVzUkVnR3haSzhwNkxGb1VBZWVhSmxTcEpLLWhKSFZjSXJWaGloU1ZmdFNiV3JHZmVSS1l0Y2hBV3NPVGl1S19YNkpDYWxGbFotZ2F2LUcxQ1dsNlJXNkxnWWlsenRsM1U2dUtqc2RpTnBUbXpJR2ZuWC05WW1MLUF0TngtaVo4WU9PMzg4?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNY1dCNGxnUnZ1RjJDcVQ0Y25wTUdVV0JtSG5IRWtTQVlKbHo3MmdJR0ZiRGo5VGhXX2h2M29lc1NXQlQzN0ZRZGh5clhXM24yWkhJOGQwXzFiSWxnRUJoYnhkc3pxT2JFZWFySG5DR1llcGh0TFA4WTFMcUNQTXc1SmpoR19YblNKdUZXRnhTVnR3ZmtjUDJEblpJelBJVGs?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOS2JFMHhSQ3lLM0ZNN3F5X0RtVElxMGdWUUNubkRxTThEOXF2S2UtOWtnMWJxWUZJdENUcm1NeURuZUk2MXNyRHVodFRpaWJfY3lBeUFzVkMwUHhMODdkYU1Tcmxwc3dmc1VuR1dLT05Qb1FCaldhakxYLW8xa2FQUHduaGJYNkwta0JneV9Ybw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
