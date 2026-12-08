# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:47:39.668731+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 4, 'ai': 5, 'unknown': 0, 'irrelevant': 14})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 12 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 26.09%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 458.5700 |
| Return 1D (%) | 1.9044 |
| Return 1W (%) | -5.8764 |
| Return 1M (%) | -13.4099 |
| Return YTD (%) | -4.3938 |
| Return 1Y (%) | -4.3028 |
| Annualized volatility (%) | 34.3243 |
| Beta vs SPY | 0.9183 |
| Max drawdown (%) | -27.9702 |
| Sharpe (rf=0) | -0.0082 |
| Downside deviation (rf=0, %) | 22.2459 |
| Sortino (rf=0) | -0.0127 |
| Historical VaR 95% (1D, %) | 2.9634 |
| Historical ES 95% (1D, %) | 4.1609 |
| Correlation vs SPY | 0.4053 |
| Tracking error vs SPY (%) | 31.4029 |
| P/E (trailing) | 23.93 |
| P/B | 7.24 |
| EV/EBITDA | 16.89 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 18.93 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 514.8176 |
| Close vs MA50 (%) | -10.9257 |
| MA200 | 445.8755 |
| Close vs MA200 (%) | 2.8471 |
| RSI (14, Wilder) | 32.5734 |
| MACD (12,26) | -15.6886 |
| MACD signal (9) | -11.0763 |
| MACD histogram | -4.6123 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 458.5700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.9044 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.8764 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -13.4099 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.3938 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -4.3028 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.3243 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.2459 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0127 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9634 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1609 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4053 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.4029 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9183 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.9702 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0082 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.9274 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0879 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.9337 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 32.5734 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -4.6123 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -10.9257 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.8471 -> Slightly above the moving-average trend level.

## TAILWINDS

### Microsoft Stock At Risk Of Giving Up Gains Amid Potential 'AI Winter'. Is Microsoft A Sell Now?
- Summary: Microsoft Stock At Risk Of Giving Up Gains Amid Potential 'AI Winter'. Is Microsoft A Sell Now?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOa0gwSU9aQnA0b3NCMy1HS1AtM3F6b0RiUWhYOENucFNWa3Z6M1FEQ05DcG9wSFhqMUtfQktTQmZjd1ZSQmV6VWQ3TnRYbVFKa0d4WmswUnFiM1Juc0pSZWd1N05jRm00S09Kc2hZTm53UWRpUC13UU8xbE1SWEhwcHpuU1M?oc=5>

### Microsoft (MSFT) Backed New Global AI Safeguards At King Charles Summit
- Summary: Microsoft supports global AI safeguards, enhancing its reputation for responsible AI.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNTkZpVzd3dy1jeXRvbVZBbEgySWgtaXRKa01JS2JPS0t4bERjbHprOFRTdWRFTVNOWHJLQkZ4djJWanJlalVGUnowcUFWdEl2VzJYR2o3WFZpT2NIV0VCbGRNdDVyQ0NDcUpqa3dvSUk3UTFoUThfMmZoVFA3S0w0RW9fVlhCRTRyamItd0lwY0JoYVVtbHpOQ2tUcnV3dEpPV2VzbGJpdzkySVNRWTBnay1sLXdtRDBMX2R2OEVNOTdBS3Z1NlVR0gHMAUFVX3lxTE5na3FQeTVyV1hPbTg2SU5QUWNiT25JeU1TQ0tDUkw0UTRXQ3pIYjd4RTlDLXRDNl9DQldFYXFPbUFKbmh1YXRaUm9nbGFIcDUxV21NZDBsd05XYVV4UXd2V19YY29IOFBxcElBcTRpVEwyNGpCZ184UmRTMnFNQm9hRzQ1dGtWMThFVzhwMko1YjAxakNfR2toSS14RktnY1gtQUpWNXEwRXI2bU5NWEFJdTZpRTZUY0dMTUlHVGxFM2k1OGZrT1V1S1NUVg?oc=5>

## HEADWINDS

### Microsoft Stock Just Had Its Worst Week Since March 2020
- Summary: Microsoft Stock Just Had Its Worst Week Since March 2020
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNOGJZTjkzQWV1T0JOYXBUeXFQbHFoS0VIRDRGUWE3eTlpdlB4ZG5zZlAycDNIekdYN3FYeGpEV0REX1kzWUp3dmRVYXBTSzhucDY1WFVkbG1tRjBaT1diR3NSY2FkX1BISzEtWnVYamNfMlh4Rkw4U2RkeXNzanB1RzBfaVo3WnVCdVlRUnR6OVh2azRSMHpsSzBLVFlmMTVlQUE?oc=5>

### Microsoft Stock Just Had Its Worst Week Since 2020 as Nadella Posts AI Essay
- Summary: Microsoft Stock Just Had Its Worst Week Since 2020 as Nadella Posts AI Essay
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxORDNhcV9jRU9IWE9tM3I5YjZRdEVmSDVqbDY0c1FrRkVWV2prSUtIbUZVYnJvWGhQN3Z3VjFpMWotNG9aMG55dXdycXVtOTlLQzFBMm9QME02TVRJZkZPYmdhNFhyNTB6Y09fSDl6SmwyVjZScEVseFl6cEJmSDVhWktQZ0cxWFd3MzM1eEEydmVlTkEwNEt0LVJoSGFURlRlMmtnWDdqOFNBaTlJMGxxd2pTOU1IOW9GMlZ2dg?oc=5>

### Microsoft Stock (MSFT) Falls 2.0% as NSA Warning Hits Tech (Dec 3)
- Summary: Microsoft Stock (MSFT) Falls 2.0% as NSA Warning Hits Tech (Dec 3)
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxOdURISWtvTWpqWjlOdjlRZERVN0RfaTFQa3JDYTFEcVpfZWlxTzd5NDNTNlpfU01BYnJwd0wzZFlwWHRxZ2JTeFFxTmZfSEVZY2NUaFoyVjVXRjBhd0ZwU3VueV83MWd0S0VCei1HeDNhaWRHY0g5cmdmblFRbEFuNXhxUQ?oc=5>

### Microsoft Trades at 18x and Apple at 33x. Bloomberg Intelligence Says “the Delta Is Just Too Wide”
- Summary: Bloomberg notes Microsoft’s valuation is lower than Apple’s, raising concerns.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxQV3NKc1l0TDBHdV9lSWhSSDdJdkgwTTJydzlPODlFZTdKV3NOX1RHUU9ncS1HTUdEdFdiekVYdGVNQW81Y2lYV2lOQldjR3dvUWN3Uk5hd2NEYVVvSEN2SDJqRnhYdnk5OG0tVkFRclo0UGEwbi1zYkJnRDRmdEYwWkZLaTNKcU9IaE40ZnpMUXVzdUhZMFVrSWZULWRFdURTdXVfVHZrWEFYcFAzc21RUWNGYzk0Q2gwMmNKSC1n?oc=5>

## CATALYSTS

### Microsoft (MSFT) Stock Sinks As Market Gains: What You Should Know
- Summary: MSFT shares fell while the broader market rose, indicating a short‑term sell‑off.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmJYN2dpOVhseV8tb1puWHpzUlRkN3hsUUMxZ1FxbkZjcHluVER1Rjh0d2NwTXpVdFZYNGpyVzBQUWhYckRkSGtVTUFsa2ZFdlllWFZVT2tKcjFISDAyMUF1MVg1aU9zNjRqQk0yaktWNGxlUUFxdmtwVDF0eWl1TlRJS25GSmhsTVZkcTYwSldKRDhuRjM1NTBSbXJ6cnc?oc=5>

### Can Microsoft (MSFT) Be Undervalued If AI Spending Keeps Rising?
- Summary: Investors question if rising AI spend keeps MSFT undervalued.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNbzRRUEhySHlkMHh5OUtWeXlfYjA3S1M2TkZsdF9HSU1aZkN5RzNPaktRU0VNX0swZFcwQUlwV0ZzclNMczVTN1QydEYyWjdrcllxZ0FZMzV3LVdTUElRUnVLMHZ5V0hDNE5FX2M4S1hVRVFvMHllT1I4WjdWZ3VtRkR3dXZHb05NTFZURkppUzF4SE82YXZTemRzeVdFNEVPODJGajNn?oc=5>

### Microsoft’s (MSFT) Cloud Momentum Appears Priced In for 2027
- Summary: Microsoft’s cloud growth outlook for 2027 is reflected in current valuation, indicating positive market expectations.
- Date: 2026-12-04 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOZ0dhSjRkd0h1eUZ6UFJIX2lzWkxSZTluN3RIZ05ScXhhY1VyUDZjTGFhZ3VyaVh2M2RLYXZBQ2YtZUYzSDNJZFpTNGRLdGJMQWZsVmhCNnpLNFBjVk0tdFBJSHpjeFhsbXBwQVN0dWJ3cTVNcmNzbHZmb2szSWNRVkVMVzNUTTltRHRRZ0lJbXRGQUFkTDNjRjl2SkJNcHQybjZEcA?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **23.93** | **7.24** | **16.89** | **18.80** | **3,405,430,128,640.00 USD** | **-4.30** |
| ORCL | 14.86 | 4.64 | 12.32 | 29.60 | 295,558,742,016.00 USD | -55.85 |
| GOOGL | 15.03 | 5.36 | 18.55 | 24.70 | 3,537,598,414,848.00 USD | -10.13 |
| AMZN | 20.64 | 4.50 | 16.06 | 12.10 | 2,760,161,624,064.00 USD | 11.21 |

Peers fetched as_of: 2026-12-07; MSFT reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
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
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 19,953,000,000.00 USD; period 2010-10-01/2010-12-31; fiscal year/reporting period 2011/Q2
- Net income (latest available single quarter): 36,629,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMihAFBVV95cUxOa0gwSU9aQnA0b3NCMy1HS1AtM3F6b0RiUWhYOENucFNWa3Z6M1FEQ05DcG9wSFhqMUtfQktTQmZjd1ZSQmV6VWQ3TnRYbVFKa0d4WmswUnFiM1Juc0pSZWd1N05jRm00S09Kc2hZTm53UWRpUC13UU8xbE1SWEhwcHpuU1M?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNTkZpVzd3dy1jeXRvbVZBbEgySWgtaXRKa01JS2JPS0t4bERjbHprOFRTdWRFTVNOWHJLQkZ4djJWanJlalVGUnowcUFWdEl2VzJYR2o3WFZpT2NIV0VCbGRNdDVyQ0NDcUpqa3dvSUk3UTFoUThfMmZoVFA3S0w0RW9fVlhCRTRyamItd0lwY0JoYVVtbHpOQ2tUcnV3dEpPV2VzbGJpdzkySVNRWTBnay1sLXdtRDBMX2R2OEVNOTdBS3Z1NlVR0gHMAUFVX3lxTE5na3FQeTVyV1hPbTg2SU5QUWNiT25JeU1TQ0tDUkw0UTRXQ3pIYjd4RTlDLXRDNl9DQldFYXFPbUFKbmh1YXRaUm9nbGFIcDUxV21NZDBsd05XYVV4UXd2V19YY29IOFBxcElBcTRpVEwyNGpCZ184UmRTMnFNQm9hRzQ1dGtWMThFVzhwMko1YjAxakNfR2toSS14RktnY1gtQUpWNXEwRXI2bU5NWEFJdTZpRTZUY0dMTUlHVGxFM2k1OGZrT1V1S1NUVg?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNOGJZTjkzQWV1T0JOYXBUeXFQbHFoS0VIRDRGUWE3eTlpdlB4ZG5zZlAycDNIekdYN3FYeGpEV0REX1kzWUp3dmRVYXBTSzhucDY1WFVkbG1tRjBaT1diR3NSY2FkX1BISzEtWnVYamNfMlh4Rkw4U2RkeXNzanB1RzBfaVo3WnVCdVlRUnR6OVh2azRSMHpsSzBLVFlmMTVlQUE?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxORDNhcV9jRU9IWE9tM3I5YjZRdEVmSDVqbDY0c1FrRkVWV2prSUtIbUZVYnJvWGhQN3Z3VjFpMWotNG9aMG55dXdycXVtOTlLQzFBMm9QME02TVRJZkZPYmdhNFhyNTB6Y09fSDl6SmwyVjZScEVseFl6cEJmSDVhWktQZ0cxWFd3MzM1eEEydmVlTkEwNEt0LVJoSGFURlRlMmtnWDdqOFNBaTlJMGxxd2pTOU1IOW9GMlZ2dg?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxOdURISWtvTWpqWjlOdjlRZERVN0RfaTFQa3JDYTFEcVpfZWlxTzd5NDNTNlpfU01BYnJwd0wzZFlwWHRxZ2JTeFFxTmZfSEVZY2NUaFoyVjVXRjBhd0ZwU3VueV83MWd0S0VCei1HeDNhaWRHY0g5cmdmblFRbEFuNXhxUQ?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxQV3NKc1l0TDBHdV9lSWhSSDdJdkgwTTJydzlPODlFZTdKV3NOX1RHUU9ncS1HTUdEdFdiekVYdGVNQW81Y2lYV2lOQldjR3dvUWN3Uk5hd2NEYVVvSEN2SDJqRnhYdnk5OG0tVkFRclo0UGEwbi1zYkJnRDRmdEYwWkZLaTNKcU9IaE40ZnpMUXVzdUhZMFVrSWZULWRFdURTdXVfVHZrWEFYcFAzc21RUWNGYzk0Q2gwMmNKSC1n?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmJYN2dpOVhseV8tb1puWHpzUlRkN3hsUUMxZ1FxbkZjcHluVER1Rjh0d2NwTXpVdFZYNGpyVzBQUWhYckRkSGtVTUFsa2ZFdlllWFZVT2tKcjFISDAyMUF1MVg1aU9zNjRqQk0yaktWNGxlUUFxdmtwVDF0eWl1TlRJS25GSmhsTVZkcTYwSldKRDhuRjM1NTBSbXJ6cnc?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNbzRRUEhySHlkMHh5OUtWeXlfYjA3S1M2TkZsdF9HSU1aZkN5RzNPaktRU0VNX0swZFcwQUlwV0ZzclNMczVTN1QydEYyWjdrcllxZ0FZMzV3LVdTUElRUnVLMHZ5V0hDNE5FX2M4S1hVRVFvMHllT1I4WjdWZ3VtRkR3dXZHb05NTFZURkppUzF4SE82YXZTemRzeVdFNEVPODJGajNn?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOZ0dhSjRkd0h1eUZ6UFJIX2lzWkxSZTluN3RIZ05ScXhhY1VyUDZjTGFhZ3VyaVh2M2RLYXZBQ2YtZUYzSDNJZFpTNGRLdGJMQWZsVmhCNnpLNFBjVk0tdFBJSHpjeFhsbXBwQVN0dWJ3cTVNcmNzbHZmb2szSWNRVkVMVzNUTTltRHRRZ0lJbXRGQUFkTDNjRjl2SkJNcHQybjZEcA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
