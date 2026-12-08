# MCO Intelligence Report

- ticker: **MCO**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/MCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MCO/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:46:10.362726+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 0, 'ai': 5, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/MCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 5 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 496.9500 |
| Return 1D (%) | 1.0945 |
| Return 1W (%) | 2.9564 |
| Return 1M (%) | -1.5094 |
| Return YTD (%) | -1.8573 |
| Return 1Y (%) | 0.9792 |
| Annualized volatility (%) | 29.0279 |
| Beta vs SPY | 0.5028 |
| Max drawdown (%) | -23.6059 |
| Sharpe (rf=0) | 0.2452 |
| Downside deviation (rf=0, %) | 20.6578 |
| Sortino (rf=0) | 0.3445 |
| Historical VaR 95% (1D, %) | 2.4807 |
| Historical ES 95% (1D, %) | 3.9934 |
| Correlation vs SPY | 0.2625 |
| Tracking error vs SPY (%) | 29.0054 |
| P/E (trailing) | 30.32 |
| P/B | 26.22 |
| EV/EBITDA | 22.68 |
| Revenue growth (%) | 0.80 |
| Forward P/E (estimate) | 26.72 |
| Gross margin (%) | 74.63 |
| Operating margin (%) | 46.04 |
| Return on equity (%) | 76.74 |
| Free cash flow yield (%) | 2.96 |
| MA50 | 481.4084 |
| Close vs MA50 (%) | 3.2284 |
| MA200 | 466.7438 |
| Close vs MA200 (%) | 6.4717 |
| RSI (14, Wilder) | 55.5173 |
| MACD (12,26) | 0.1273 |
| MACD signal (9) | -0.0947 |
| MACD histogram | 0.2220 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MCO': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 496.9500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.0945 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.9564 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.5094 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -1.8573 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 0.9792 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 29.0279 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 20.6578 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3445 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.4807 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9934 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2625 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.0054 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5028 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -23.6059 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2452 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.7206 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.6330 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 46.0370 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 76.7410 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.9580 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 30.3203 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.5173 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.2220 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.2284 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.4717 -> Clearly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Moody's (NYSE:MCO) Stock Sale Revealed by Rep. William R. Keating
- Summary: Rep. Keating disclosed a stock sale involving Moody's shares.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNcV9ITFpob3NwcURJaUxNMHFwNXFCMGpRUEx6MDJTWEJTaEl0VXhONGFEX2EzT1VhaWRNQ0dIVnM5MTA5NWtKRGFfOHU4amhoSDVaVHEyaThVUk1LN05EZHViNUhNMFM0Y0dBTzVVOXAtWlRXT1R5NWRxV0d2WWFwalN3UlV0a3pOeENNT2I2UE1BQlBZcEJfZ3E4bzJtcEx1dzJ6TklXTm1GNlphOWRlZFRhYjZzVGFGRmFoalRqSWc?oc=5>

### Moody’s Local now covers countries representing over 90% of Latin America and the Caribbean’s economy.
- Summary: Expansion of Moody’s local coverage enhances market presence in Latin America and Caribbean.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxObU9oaUJKNWtteUI2TXdUNTM1QmpUY3U5Sk5UQi1GX3VwUzJOcmNiaVdCdHM5VGJZMjFvZnkyTHVDOE9VNkM2cTBybnZpNzFELU9IUzlXNFhpb2pwRVJCUk41MjFsQmI2Z2ZHTWhOU0R3aWFCWjFZc1BPQnhiOFlEWVltdzcwclVlOVMyRXRhMTRfclZQQVpFeWtTUFU2cUVJdDVLa2N3c3c5OGpSX3d5Ujd2RjE?oc=5>

### Moody's (NYSE:MCO) Stock: Insider Robert Fauber Sells 1,737 Shares
- Summary: Insider sale may signal short-term market movement concerns.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQMFQwVlYyRGpaT3ltaGRfeUhBblFac1l4aUo4WHFodVlqSWdXYjFUOWw1cEJSODJFUVpGenJDV2Z5SFp4dWRQajNuTDVKMWJfVGJvblFyTDVTWVRyZ1FpQzdpRjRpRlVTSGxWM3lMLXZwd2doOWMySGZVSDJKTS10Y3JHN2xITlpfdjVudTl2WDFnVjlQQU9GdmRHNHRhaF82c3pkdWN6bUdBOXVDWkp0TmFkYmNzNDFxbVlXMVpqSjE?oc=5>

### Moody’s agreed to invest in Saudi Arabia’s first licensed firm to assess borrowers’ credit, pending approvals.
- Summary: Moody's plans to invest in a Saudi credit assessment firm, awaiting regulatory approval.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNUFlYYTJuUlRWb09ocmhBaEhtT2tHV3phS0pJUmVhVkhub0ZJR0gzR0Q3QzVIbHpBamJmY2ZlYjk5Z2xPRlVOTW1obm5UelRQbW83dmVpRktkU2hFVzBCSktZbUozOE5sRjdYb0NFcjBLaEhZWHZlTjNCSVNtcmFFVjFtaWtiWU1nM0ctX2JHVkx2X0F1S0JwMlVhV25NQjZuR280NmQ3c29OT1IySHk4Rlc0MURLRjhXQjFJMw?oc=5>

### Moody’s Analytics CEO will address strategic priorities in a live webcast Dec. 9.
- Summary: Moody's Analytics CEO to discuss strategic priorities in a December webcast.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOdE5zMGVsRFlNSE9kRWJ6YmE1MHZlLWl2VDFwYmFXLU4zbDF3QU9QZXVlZVlaQXltcVJhRDJDN1pndWVmUFdEZ3NpazR4TEVaVWZyNlR4Qnl5dExva1RwaTFlSzIzTGcyUzdJTGx3UjIxd3Nrb29pNWdpSTExOTJrTXB2M3VWa1pTWThpbnhySHJfQms4RkNOcXZoNk1tYWJDaTlMREVwWW1UeFZVX2duMXV3YWdKdw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MCO** | **30.32** | **26.22** | **22.68** | **0.80** | **85,686,149,120.00 USD** | **0.98** |
| SPGI | 28.39 | 6.99 | 18.38 | 6.80 | 137,798,156,288.00 USD | 1.70 |
| MSCI | 34.88 | -15.68 | 26.65 | 12.40 | 47,161,397,248.00 USD | 24.30 |
| FDS | 22.48 | 5.77 | 14.24 | 6.30 | 11,546,933,248.00 USD | 14.67 |

Peers fetched as_of: 2026-12-07; MCO reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-02-17 (yfinance; expected dates may change)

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
- Revenue (latest available single quarter): 1,142,100,000.00 USD; period 2019-01-01/2019-03-31; fiscal year/reporting period 2019/Q1
- Net income (latest available single quarter): 734,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1059556/000162828026066731/mco-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNcV9ITFpob3NwcURJaUxNMHFwNXFCMGpRUEx6MDJTWEJTaEl0VXhONGFEX2EzT1VhaWRNQ0dIVnM5MTA5NWtKRGFfOHU4amhoSDVaVHEyaThVUk1LN05EZHViNUhNMFM0Y0dBTzVVOXAtWlRXT1R5NWRxV0d2WWFwalN3UlV0a3pOeENNT2I2UE1BQlBZcEJfZ3E4bzJtcEx1dzJ6TklXTm1GNlphOWRlZFRhYjZzVGFGRmFoalRqSWc?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxObU9oaUJKNWtteUI2TXdUNTM1QmpUY3U5Sk5UQi1GX3VwUzJOcmNiaVdCdHM5VGJZMjFvZnkyTHVDOE9VNkM2cTBybnZpNzFELU9IUzlXNFhpb2pwRVJCUk41MjFsQmI2Z2ZHTWhOU0R3aWFCWjFZc1BPQnhiOFlEWVltdzcwclVlOVMyRXRhMTRfclZQQVpFeWtTUFU2cUVJdDVLa2N3c3c5OGpSX3d5Ujd2RjE?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQMFQwVlYyRGpaT3ltaGRfeUhBblFac1l4aUo4WHFodVlqSWdXYjFUOWw1cEJSODJFUVpGenJDV2Z5SFp4dWRQajNuTDVKMWJfVGJvblFyTDVTWVRyZ1FpQzdpRjRpRlVTSGxWM3lMLXZwd2doOWMySGZVSDJKTS10Y3JHN2xITlpfdjVudTl2WDFnVjlQQU9GdmRHNHRhaF82c3pkdWN6bUdBOXVDWkp0TmFkYmNzNDFxbVlXMVpqSjE?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNUFlYYTJuUlRWb09ocmhBaEhtT2tHV3phS0pJUmVhVkhub0ZJR0gzR0Q3QzVIbHpBamJmY2ZlYjk5Z2xPRlVOTW1obm5UelRQbW83dmVpRktkU2hFVzBCSktZbUozOE5sRjdYb0NFcjBLaEhZWHZlTjNCSVNtcmFFVjFtaWtiWU1nM0ctX2JHVkx2X0F1S0JwMlVhV25NQjZuR280NmQ3c29OT1IySHk4Rlc0MURLRjhXQjFJMw?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOdE5zMGVsRFlNSE9kRWJ6YmE1MHZlLWl2VDFwYmFXLU4zbDF3QU9QZXVlZVlaQXltcVJhRDJDN1pndWVmUFdEZ3NpazR4TEVaVWZyNlR4Qnl5dExva1RwaTFlSzIzTGcyUzdJTGx3UjIxd3Nrb29pNWdpSTExOTJrTXB2M3VWa1pTWThpbnhySHJfQms4RkNOcXZoNk1tYWJDaTlMREVwWW1UeFZVX2duMXV3YWdKdw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
