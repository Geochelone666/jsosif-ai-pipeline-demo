# VRTX Intelligence Report

- ticker: **VRTX**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/VRTX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/VRTX/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T06:01:13.222188+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 13, 'rule': 0, 'ai': 6, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/VRTX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 13 unique headlines; 8 named publishers; 0 exact duplicates; 13 HTTPS source links; largest publisher share 30.77%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 522.5100 |
| Return 1D (%) | -0.5519 |
| Return 1W (%) | -0.3110 |
| Return 1M (%) | -2.2560 |
| Return YTD (%) | 15.2528 |
| Return 1Y (%) | 12.8775 |
| Annualized volatility (%) | 30.4776 |
| Beta vs SPY | 0.4176 |
| Max drawdown (%) | -15.2113 |
| Sharpe (rf=0) | 0.5737 |
| Downside deviation (rf=0, %) | 19.3015 |
| Sortino (rf=0) | 0.9059 |
| Historical VaR 95% (1D, %) | 2.9682 |
| Historical ES 95% (1D, %) | 3.6699 |
| Correlation vs SPY | 0.2176 |
| Tracking error vs SPY (%) | 31.1522 |
| P/E (trailing) | 34.00 |
| P/B | 6.34 |
| EV/EBITDA | 26.01 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 26.23 |
| Gross margin (%) | 54.81 |
| Operating margin (%) | 37.79 |
| Return on equity (%) | 20.80 |
| Free cash flow yield (%) | 1.76 |
| MA50 | 532.4756 |
| Close vs MA50 (%) | -1.8716 |
| MA200 | 491.5016 |
| Close vs MA200 (%) | 6.3089 |
| RSI (14, Wilder) | 46.6802 |
| MACD (12,26) | -3.3547 |
| MACD signal (9) | -2.6223 |
| MACD histogram | -0.7324 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'VRTX': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 522.5100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.5519 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.3110 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.2560 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 15.2528 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 12.8775 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 30.4776 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.3015 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.9059 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9682 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6699 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2176 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.1522 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4176 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.2113 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5737 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.2342 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.8090 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7920 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 20.8020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.7647 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 33.9954 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.6802 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.7324 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.8716 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.3089 -> Clearly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Vertex Pharmaceuticals (VRTX) Stock May Look Reasonable After VX 670 Trial Update
- Summary: Trial update on VX‑670 suggests potential benefits, possibly improving investor perception of the stock.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOOEw5UW83Nk51ejVtN3RWLURIV1R2RXI0MEFvTTFkTXBodzZLNGI5Vk9ia0U3c0xoV0RYbEoxOV8zR053b3JqdUZNRmRsNVEwMjhvZFpsUzg4REVqSk9nc1BZbmVuOTV4SlNnOUVFUHJuMm82YkUzYWRVWHhJYTFpbzdvZGI4WmNtNEFkSjJTZ00tWHdiSWRWYnBybl90LUJhZHF4MQ?oc=5>

### Does DM1 Trial Data Change The Bull Case For Vertex Pharmaceuticals (VRTX)?
- Summary: DM1 trial results may alter Vertex’s growth outlook.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQZ1d3Q2VKVWM4anVMV2VJczk4eGN0cE5RSE5DdE9ienM0S0hmUzlwdjg1bGJIa2tZMkdxSHdRb3JrbU42SGZMRDBBTm44aktrR1ZYU0d3N0wxamVlZ0U2QmhPN2FoSkhWODQ1bEhIeXBDMTI3enYtZHBPTVdHbENWTUEyMzJ6dkNQNWlJOUJDTmQ?oc=5>

### Is Early DM1 Data Altering The Investment Case For Vertex Pharmaceuticals (VRTX)?
- Summary: Early DM1 data may change Vertex’s investment outlook.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxOTEc4MGNBU3MwX18xWUw4cjRSU1E5UW81N1h3SENhVGJyZ0ZrR0lSV191NjZZalFad2t5TDhOTzJLby1YLTJuQURsQlZpMjVXMGlzU3kwOHdONmJUVkhQYnpTTkF2MHJDNzN5LUR4N2lnSldwSUJoR2FoYVNJbnAxM3kxQklEaXZnT1E1aWVqd2Rla3Y5VEdnMjNSeWJxNlFOUGRoYWxqMHpHanF0Wno0bWdjbWFGdGdURldkMDdNX3d2eENrajFFS0VXektad0NNc3BjMVVpUEd3SG41QmtwdXlRX0RzdVY1VVQ4Q9IB8gFBVV95cUxQekstRDlMOFE5SFRmaGZSM3RYcGtDU1VKQ0RsUWx0MjRtVDBVTXNfOWFzdXJoY3F3M2FmZmpyQUlqWmNzX1JBY3dodzVjNjRBQmdCT2s3QXJGaTQ5YnhlU0ZZSGI3TzBjYUVYRThLMDJqZUJzVnI3YlMzZEJ1Wjg2NENHUmtsN1ByT1MySUFMYUpWTk1PUGtIdE85Nmh0U2MwWGp2Smx2LWgwdHZWdWJZVnZ2cHpaNjFIajR3b1E4QjU2enlSUC0taU04cmdiVGptYUgzVzhfaWQwbVZzY24zQThvMHlHb0MtTS1Sc2E2MHdhUQ?oc=5>

### Vertex Pharmaceuticals (VRTX) Posted 38.6% Splicing Correction In DM1 Trial
- Summary: Vertex reports 38.6% splicing correction in DM1 trial, indicating strong therapeutic progress.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxONVdlb0xYZmgxdnZaSWJIajh6ZjJ2WjhyVkJBVXM4cHd2eEpHSTJHYm1iekRZalozQmJkY3dmdEwxYWV3djNTMS11OGl3WDdaaFZxUGNuV3BCUW4xX0FVN25rblFTTmhfbWJxZVp3ZFpBdlYtcTd4Ql9RWW9Yby1KRTNRbmlsMzFJNXdpWFZ2TUJkdmV0Sl9Ob0dRZmEtMU1aNUcyY0UwTE43T2VsNjZ3aUZIdk54dF84eXgycEZBQ3RZZV9WaWtiVnpqSl9DUEtKOWN0X2lOYVd6VXFvVzBHMXM4bVRsN1N3MTNhdtIB8gFBVV95cUxPMGVSOXB2Sm93Y216dVN6OFViRlJlV3F5T1JOcEpUZWwyc3ZlczhBUUg3bkdrWUpXYWQzMzZSRlhKT3RCTGR4eC01SUppQ0ZuWjdQdW9sUW9CSTF0bFd1MVprcklWWWdIbjZRd1cxTWN1SmZCdnM0QzVCcjYtdEhTaURQUm00ekR1ZmJOWWZ4cUJYT3hLWEE1cmJNMGNKTGM3SnJaVlYycklidzF5dXFNdGhnaXk2MEJvMGZCeEo2d3dJaWROYkR0WHVsZ2tFZTNGRGhNNXpvRTJwdWVzZ1RVbFJMaXRVdWtkQk12c0NnVVlSZw?oc=5>

### Vertex Pharmaceuticals (VRTX) Posts Fresh Pipeline Progress, Is It Still 11% Undervalued?
- Summary: Vertex reports new pipeline developments, prompting valuation discussion.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxNZU14cTZsRHlucXAtLUpvWDM0X19TQkd6NmM1MzBCU1UtclduYi1uUjdlWlpObENmXzVGZDZ3bG1oSHQtZmRKeTBvVEdvdmNxdXFtUHZsVEZKU2R2TzZqWUpSZTgxclhxMWdDdVlIQkpsTXRaVHd4eXVfOE1wVU5Xa3ZsV1dWX3ZJZkVQcnp3MFR6X2ZwNWxXTmxmZVd4QVJaVHpfM05RUElrdkd1OTRZa3dKTzE2eVg3elpVQ2NsNXFyVEtGS3RNN3R1UFY5MG0zSkRwRVE3TkphOXBySHdjVVMxMWdQSmUzNkF2adIB8gFBVV95cUxNNWJrWGcxVXdpZ0hwOTZldlVzNjJmMzB4SVdKX016VFhhZ1hsaURBX2RLdWdkY3FkSTlmdVJXY1pJWS03Z2dmSWRGdEVDR0k4QWlLdXA1ZDVSMjV4VmdERUl2SU1qR2JwbVc1cGlDWURLWERQdnByUXFnX1NiaDZqcDRmemJSTlJpT0kxd190alZxUnpNajlxOUVyWEp6M3VHZ0wtakg4U0tWWW9ndHZDdEZyWXJrWUNrMm5RN3pIdXZ6Z0UxRkp4clZNWXpITXR2bWwxYWtNMkdWTGw5cF9mbTBSVmpYelE3V3B0dkttbWpNZw?oc=5>

## RISKS

### VRTX Reports Mixed Data From Myotonic Dystrophy Type 1 Study of VX-670
- Summary: Mixed results from VX‑670 study raise concerns about efficacy and future development.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQOHFGTG5ycThiMUlKVTlmSklZQmJIQlZFcnhma3hFZjZ2N1FsNk15Y3lYWFBuOFZOR3B4NEhPS3hyR2pfa3J3OEFTOUVjbGwzNzdIM0doMXFlMVZuQXUzdDFiQThickVKSmF4ZFVvbXpHZERGWTR5YklXTDltYzZLaXFvSldFY1kxMy1walBETU5rM3RnYmRzN0ZB?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **VRTX** | **34.00** | **6.34** | **26.01** | **11.80** | **132,475,977,728.00 USD** | **12.88** |
| REGN | 22.99 | 3.11 | 17.32 | 36.30 | 107,585,773,568.00 USD | 33.14 |
| BIIB | 131.44 | 2.37 | 15.56 | 10.60 | 44,881,174,528.00 USD | 71.46 |
| AMGN | 27.43 | 17.90 | 16.88 | 8.50 | 256,840,990,720.00 USD | 46.38 |

Peers fetched as_of: 2026-12-28; VRTX reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-02-11 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-28

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 640,799,000.00 USD; period 2018-01-01/2018-03-31; fiscal year/reporting period 2018/Q1
- Net income (latest available single quarter): 653,600,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/875320/000087532026000291/vrtx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMipAFBVV95cUxOOEw5UW83Nk51ejVtN3RWLURIV1R2RXI0MEFvTTFkTXBodzZLNGI5Vk9ia0U3c0xoV0RYbEoxOV8zR053b3JqdUZNRmRsNVEwMjhvZFpsUzg4REVqSk9nc1BZbmVuOTV4SlNnOUVFUHJuMm82YkUzYWRVWHhJYTFpbzdvZGI4WmNtNEFkSjJTZ00tWHdiSWRWYnBybl90LUJhZHF4MQ?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQZ1d3Q2VKVWM4anVMV2VJczk4eGN0cE5RSE5DdE9ienM0S0hmUzlwdjg1bGJIa2tZMkdxSHdRb3JrbU42SGZMRDBBTm44aktrR1ZYU0d3N0wxamVlZ0U2QmhPN2FoSkhWODQ1bEhIeXBDMTI3enYtZHBPTVdHbENWTUEyMzJ6dkNQNWlJOUJDTmQ?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxOTEc4MGNBU3MwX18xWUw4cjRSU1E5UW81N1h3SENhVGJyZ0ZrR0lSV191NjZZalFad2t5TDhOTzJLby1YLTJuQURsQlZpMjVXMGlzU3kwOHdONmJUVkhQYnpTTkF2MHJDNzN5LUR4N2lnSldwSUJoR2FoYVNJbnAxM3kxQklEaXZnT1E1aWVqd2Rla3Y5VEdnMjNSeWJxNlFOUGRoYWxqMHpHanF0Wno0bWdjbWFGdGdURldkMDdNX3d2eENrajFFS0VXektad0NNc3BjMVVpUEd3SG41QmtwdXlRX0RzdVY1VVQ4Q9IB8gFBVV95cUxQekstRDlMOFE5SFRmaGZSM3RYcGtDU1VKQ0RsUWx0MjRtVDBVTXNfOWFzdXJoY3F3M2FmZmpyQUlqWmNzX1JBY3dodzVjNjRBQmdCT2s3QXJGaTQ5YnhlU0ZZSGI3TzBjYUVYRThLMDJqZUJzVnI3YlMzZEJ1Wjg2NENHUmtsN1ByT1MySUFMYUpWTk1PUGtIdE85Nmh0U2MwWGp2Smx2LWgwdHZWdWJZVnZ2cHpaNjFIajR3b1E4QjU2enlSUC0taU04cmdiVGptYUgzVzhfaWQwbVZzY24zQThvMHlHb0MtTS1Sc2E2MHdhUQ?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxONVdlb0xYZmgxdnZaSWJIajh6ZjJ2WjhyVkJBVXM4cHd2eEpHSTJHYm1iekRZalozQmJkY3dmdEwxYWV3djNTMS11OGl3WDdaaFZxUGNuV3BCUW4xX0FVN25rblFTTmhfbWJxZVp3ZFpBdlYtcTd4Ql9RWW9Yby1KRTNRbmlsMzFJNXdpWFZ2TUJkdmV0Sl9Ob0dRZmEtMU1aNUcyY0UwTE43T2VsNjZ3aUZIdk54dF84eXgycEZBQ3RZZV9WaWtiVnpqSl9DUEtKOWN0X2lOYVd6VXFvVzBHMXM4bVRsN1N3MTNhdtIB8gFBVV95cUxPMGVSOXB2Sm93Y216dVN6OFViRlJlV3F5T1JOcEpUZWwyc3ZlczhBUUg3bkdrWUpXYWQzMzZSRlhKT3RCTGR4eC01SUppQ0ZuWjdQdW9sUW9CSTF0bFd1MVprcklWWWdIbjZRd1cxTWN1SmZCdnM0QzVCcjYtdEhTaURQUm00ekR1ZmJOWWZ4cUJYT3hLWEE1cmJNMGNKTGM3SnJaVlYycklidzF5dXFNdGhnaXk2MEJvMGZCeEo2d3dJaWROYkR0WHVsZ2tFZTNGRGhNNXpvRTJwdWVzZ1RVbFJMaXRVdWtkQk12c0NnVVlSZw?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxNZU14cTZsRHlucXAtLUpvWDM0X19TQkd6NmM1MzBCU1UtclduYi1uUjdlWlpObENmXzVGZDZ3bG1oSHQtZmRKeTBvVEdvdmNxdXFtUHZsVEZKU2R2TzZqWUpSZTgxclhxMWdDdVlIQkpsTXRaVHd4eXVfOE1wVU5Xa3ZsV1dWX3ZJZkVQcnp3MFR6X2ZwNWxXTmxmZVd4QVJaVHpfM05RUElrdkd1OTRZa3dKTzE2eVg3elpVQ2NsNXFyVEtGS3RNN3R1UFY5MG0zSkRwRVE3TkphOXBySHdjVVMxMWdQSmUzNkF2adIB8gFBVV95cUxNNWJrWGcxVXdpZ0hwOTZldlVzNjJmMzB4SVdKX016VFhhZ1hsaURBX2RLdWdkY3FkSTlmdVJXY1pJWS03Z2dmSWRGdEVDR0k4QWlLdXA1ZDVSMjV4VmdERUl2SU1qR2JwbVc1cGlDWURLWERQdnByUXFnX1NiaDZqcDRmemJSTlJpT0kxd190alZxUnpNajlxOUVyWEp6M3VHZ0wtakg4U0tWWW9ndHZDdEZyWXJrWUNrMm5RN3pIdXZ6Z0UxRkp4clZNWXpITXR2bWwxYWtNMkdWTGw5cF9mbTBSVmpYelE3V3B0dkttbWpNZw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQOHFGTG5ycThiMUlKVTlmSklZQmJIQlZFcnhma3hFZjZ2N1FsNk15Y3lYWFBuOFZOR3B4NEhPS3hyR2pfa3J3OEFTOUVjbGwzNzdIM0doMXFlMVZuQXUzdDFiQThickVKSmF4ZFVvbXpHZERGWTR5YklXTDltYzZLaXFvSldFY1kxMy1walBETU5rM3RnYmRzN0ZB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
