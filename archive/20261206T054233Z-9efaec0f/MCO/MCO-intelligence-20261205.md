# MCO Intelligence Report

- ticker: **MCO**
- Report as_of: **2026-12-05**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/MCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MCO/key-statistics/
- AI analysis snapshot as_of: **2026-12-05**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-06T05:57:01.591525+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 5, 'rule': 0, 'ai': 4, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261205T055441Z-f4bf76bd/MCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 5 unique headlines; 3 named publishers; 0 exact duplicates; 5 HTTPS source links; largest publisher share 40.0%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 491.5700 |
| Return 1D (%) | 1.5074 |
| Return 1W (%) | 0.7439 |
| Return 1M (%) | -6.7560 |
| Return YTD (%) | -2.9198 |
| Return 1Y (%) | 1.3186 |
| Annualized volatility (%) | 29.0480 |
| Beta vs SPY | 0.5132 |
| Max drawdown (%) | -23.6059 |
| Sharpe (rf=0) | 0.1906 |
| Downside deviation (rf=0, %) | 20.7031 |
| Sortino (rf=0) | 0.2674 |
| Historical VaR 95% (1D, %) | 2.4795 |
| Historical ES 95% (1D, %) | 3.9934 |
| Correlation vs SPY | 0.2666 |
| Tracking error vs SPY (%) | 28.9445 |
| P/E (trailing) | 29.99 |
| P/B | 25.94 |
| EV/EBITDA | 22.45 |
| Revenue growth (%) | 0.80 |
| Forward P/E (estimate) | 26.43 |
| Gross margin (%) | 74.63 |
| Operating margin (%) | 46.04 |
| Return on equity (%) | 76.74 |
| Free cash flow yield (%) | 2.99 |
| MA50 | 480.8229 |
| Close vs MA50 (%) | 2.2351 |
| MA200 | 466.4785 |
| Close vs MA200 (%) | 5.3789 |
| RSI (14, Wilder) | 52.5945 |
| MACD (12,26) | -0.7515 |
| MACD signal (9) | -0.1502 |
| MACD histogram | -0.6013 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MCO': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 491.5700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.5074 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.7439 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.7560 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -2.9198 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 1.3186 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 29.0480 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 20.7031 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2674 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.4795 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9934 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2666 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.9445 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5132 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -23.6059 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1906 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.4313 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.6330 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 46.0370 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 76.7410 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.9904 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 29.9921 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.5945 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.6013 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.2351 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 5.3789 -> Clearly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Why Warren Buffett Kept Moody’s (MCO) for More Than 25 Years
- Summary: Long-term ownership by Warren Buffett signals confidence in Moody’s stability and prospects.
- Date: 2026-12-02 | Impact: high | Horizon: long | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOdmcxbWR4TzNqRjdaVV9POW5jVDVEX0xlTDJzeFVfc2ZXUkUwMDV0dWZKNGp1U213dDItWVlIMDZ6Qmk0MHFXbTFTYlA2RDZ4VXh2c0Y0Nl96ZDJVaktfaGUxZ1ZCdTlxaW9MLV9wWHAtUm5EcFdJYm04TklDY3gzVzF6Z0pGWHI3VzdTLTluU0NaSGFnbzh2S3BB?oc=5>

### Moody’s Local now covers countries representing over 90% of Latin America and the Caribbean’s economy.
- Summary: Expansion of Moody’s local coverage enhances market presence in Latin America and Caribbean.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxObU9oaUJKNWtteUI2TXdUNTM1QmpUY3U5Sk5UQi1GX3VwUzJOcmNiaVdCdHM5VGJZMjFvZnkyTHVDOE9VNkM2cTBybnZpNzFELU9IUzlXNFhpb2pwRVJCUk41MjFsQmI2Z2ZHTWhOU0R3aWFCWjFZc1BPQnhiOFlEWVltdzcwclVlOVMyRXRhMTRfclZQQVpFeWtTUFU2cUVJdDVLa2N3c3c5OGpSX3d5Ujd2RjE?oc=5>

### Moody's (NYSE:MCO) Stock Sale Revealed by Rep. William R. Keating
- Summary: Rep. Keating disclosed a stock sale involving Moody's shares.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNcV9ITFpob3NwcURJaUxNMHFwNXFCMGpRUEx6MDJTWEJTaEl0VXhONGFEX2EzT1VhaWRNQ0dIVnM5MTA5NWtKRGFfOHU4amhoSDVaVHEyaThVUk1LN05EZHViNUhNMFM0Y0dBTzVVOXAtWlRXT1R5NWRxV0d2WWFwalN3UlV0a3pOeENNT2I2UE1BQlBZcEJfZ3E4bzJtcEx1dzJ6TklXTm1GNlphOWRlZFRhYjZzVGFGRmFoalRqSWc?oc=5>

### Moody's (NYSE:MCO) Stock: Insider Robert Fauber Sells 1,737 Shares
- Summary: Insider sale may signal short-term market movement concerns.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQMFQwVlYyRGpaT3ltaGRfeUhBblFac1l4aUo4WHFodVlqSWdXYjFUOWw1cEJSODJFUVpGenJDV2Z5SFp4dWRQajNuTDVKMWJfVGJvblFyTDVTWVRyZ1FpQzdpRjRpRlVTSGxWM3lMLXZwd2doOWMySGZVSDJKTS10Y3JHN2xITlpfdjVudTl2WDFnVjlQQU9GdmRHNHRhaF82c3pkdWN6bUdBOXVDWkp0TmFkYmNzNDFxbVlXMVpqSjE?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MCO** | **29.99** | **25.94** | **22.45** | **0.80** | **84,758,503,424.00 USD** | **1.32** |
| SPGI | 28.03 | 6.90 | 18.16 | 6.80 | 136,009,482,240.00 USD | 0.69 |
| MSCI | 34.94 | -15.71 | 26.69 | 12.40 | 47,241,478,144.00 USD | 23.92 |
| FDS | 22.79 | 5.85 | 14.42 | 6.30 | 11,706,994,688.00 USD | 21.14 |

Peers fetched as_of: 2026-12-05; MCO reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-02-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-05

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

- https://news.google.com/rss/articles/CBMimgFBVV95cUxOdmcxbWR4TzNqRjdaVV9POW5jVDVEX0xlTDJzeFVfc2ZXUkUwMDV0dWZKNGp1U213dDItWVlIMDZ6Qmk0MHFXbTFTYlA2RDZ4VXh2c0Y0Nl96ZDJVaktfaGUxZ1ZCdTlxaW9MLV9wWHAtUm5EcFdJYm04TklDY3gzVzF6Z0pGWHI3VzdTLTluU0NaSGFnbzh2S3BB?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxObU9oaUJKNWtteUI2TXdUNTM1QmpUY3U5Sk5UQi1GX3VwUzJOcmNiaVdCdHM5VGJZMjFvZnkyTHVDOE9VNkM2cTBybnZpNzFELU9IUzlXNFhpb2pwRVJCUk41MjFsQmI2Z2ZHTWhOU0R3aWFCWjFZc1BPQnhiOFlEWVltdzcwclVlOVMyRXRhMTRfclZQQVpFeWtTUFU2cUVJdDVLa2N3c3c5OGpSX3d5Ujd2RjE?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNcV9ITFpob3NwcURJaUxNMHFwNXFCMGpRUEx6MDJTWEJTaEl0VXhONGFEX2EzT1VhaWRNQ0dIVnM5MTA5NWtKRGFfOHU4amhoSDVaVHEyaThVUk1LN05EZHViNUhNMFM0Y0dBTzVVOXAtWlRXT1R5NWRxV0d2WWFwalN3UlV0a3pOeENNT2I2UE1BQlBZcEJfZ3E4bzJtcEx1dzJ6TklXTm1GNlphOWRlZFRhYjZzVGFGRmFoalRqSWc?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQMFQwVlYyRGpaT3ltaGRfeUhBblFac1l4aUo4WHFodVlqSWdXYjFUOWw1cEJSODJFUVpGenJDV2Z5SFp4dWRQajNuTDVKMWJfVGJvblFyTDVTWVRyZ1FpQzdpRjRpRlVTSGxWM3lMLXZwd2doOWMySGZVSDJKTS10Y3JHN2xITlpfdjVudTl2WDFnVjlQQU9GdmRHNHRhaF82c3pkdWN6bUdBOXVDWkp0TmFkYmNzNDFxbVlXMVpqSjE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
