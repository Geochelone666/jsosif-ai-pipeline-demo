# VRTX Intelligence Report

- ticker: **VRTX**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/VRTX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/VRTX/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T04:57:18.672436+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 13, 'rule': 0, 'ai': 8, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/VRTX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 13 unique headlines; 6 named publishers; 0 exact duplicates; 13 HTTPS source links; largest publisher share 46.15%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 522.2400 |
| Return 1D (%) | -0.0517 |
| Return 1W (%) | 0.9276 |
| Return 1M (%) | -2.3065 |
| Return YTD (%) | 15.1932 |
| Return 1Y (%) | 13.5848 |
| Annualized volatility (%) | 30.4168 |
| Beta vs SPY | 0.4176 |
| Max drawdown (%) | -15.2113 |
| Sharpe (rf=0) | 0.5709 |
| Downside deviation (rf=0, %) | 19.2631 |
| Sortino (rf=0) | 0.9014 |
| Historical VaR 95% (1D, %) | 2.9659 |
| Historical ES 95% (1D, %) | 3.6699 |
| Correlation vs SPY | 0.2176 |
| Tracking error vs SPY (%) | 31.0907 |
| P/E (trailing) | 33.98 |
| P/B | 6.33 |
| EV/EBITDA | 25.99 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 26.22 |
| Gross margin (%) | 54.81 |
| Operating margin (%) | 37.79 |
| Return on equity (%) | 20.80 |
| Free cash flow yield (%) | 1.77 |
| MA50 | 532.9256 |
| Close vs MA50 (%) | -2.0051 |
| MA200 | 491.7661 |
| Close vs MA200 (%) | 6.1968 |
| RSI (14, Wilder) | 46.5430 |
| MACD (12,26) | -3.3365 |
| MACD signal (9) | -2.7652 |
| MACD histogram | -0.5713 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'VRTX': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 522.2400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.0517 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.9276 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.3065 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 15.1932 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 13.5848 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 30.4168 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.2631 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.9014 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9659 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6699 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2176 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.0907 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4176 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.2113 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5709 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.2206 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.8090 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7920 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 20.8020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.7656 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 33.9779 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.5430 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.5713 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.0051 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.1968 -> Clearly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Vertex Pharmaceuticals (VRTX) Stock May Look Reasonable After VX 670 Trial Update
- Summary: Trial update on VX‑670 suggests potential benefits, possibly improving investor perception of the stock.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOOEw5UW83Nk51ejVtN3RWLURIV1R2RXI0MEFvTTFkTXBodzZLNGI5Vk9ia0U3c0xoV0RYbEoxOV8zR053b3JqdUZNRmRsNVEwMjhvZFpsUzg4REVqSk9nc1BZbmVuOTV4SlNnOUVFUHJuMm82YkUzYWRVWHhJYTFpbzdvZGI4WmNtNEFkSjJTZ00tWHdiSWRWYnBybl90LUJhZHF4MQ?oc=5>

### Vertex Pharmaceuticals (VRTX) Posts Fresh Pipeline Progress, Is It Still 11% Undervalued?
- Summary: Vertex reports new pipeline developments, prompting valuation discussion.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxNZU14cTZsRHlucXAtLUpvWDM0X19TQkd6NmM1MzBCU1UtclduYi1uUjdlWlpObENmXzVGZDZ3bG1oSHQtZmRKeTBvVEdvdmNxdXFtUHZsVEZKU2R2TzZqWUpSZTgxclhxMWdDdVlIQkpsTXRaVHd4eXVfOE1wVU5Xa3ZsV1dWX3ZJZkVQcnp3MFR6X2ZwNWxXTmxmZVd4QVJaVHpfM05RUElrdkd1OTRZa3dKTzE2eVg3elpVQ2NsNXFyVEtGS3RNN3R1UFY5MG0zSkRwRVE3TkphOXBySHdjVVMxMWdQSmUzNkF2adIB8gFBVV95cUxNNWJrWGcxVXdpZ0hwOTZldlVzNjJmMzB4SVdKX016VFhhZ1hsaURBX2RLdWdkY3FkSTlmdVJXY1pJWS03Z2dmSWRGdEVDR0k4QWlLdXA1ZDVSMjV4VmdERUl2SU1qR2JwbVc1cGlDWURLWERQdnByUXFnX1NiaDZqcDRmemJSTlJpT0kxd190alZxUnpNajlxOUVyWEp6M3VHZ0wtakg4U0tWWW9ndHZDdEZyWXJrWUNrMm5RN3pIdXZ6Z0UxRkp4clZNWXpITXR2bWwxYWtNMkdWTGw5cF9mbTBSVmpYelE3V3B0dkttbWpNZw?oc=5>

### Is Early DM1 Data Altering The Investment Case For Vertex Pharmaceuticals (VRTX)?
- Summary: Early DM1 data may change Vertex’s investment outlook.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxOTEc4MGNBU3MwX18xWUw4cjRSU1E5UW81N1h3SENhVGJyZ0ZrR0lSV191NjZZalFad2t5TDhOTzJLby1YLTJuQURsQlZpMjVXMGlzU3kwOHdONmJUVkhQYnpTTkF2MHJDNzN5LUR4N2lnSldwSUJoR2FoYVNJbnAxM3kxQklEaXZnT1E1aWVqd2Rla3Y5VEdnMjNSeWJxNlFOUGRoYWxqMHpHanF0Wno0bWdjbWFGdGdURldkMDdNX3d2eENrajFFS0VXektad0NNc3BjMVVpUEd3SG41QmtwdXlRX0RzdVY1VVQ4Q9IB8gFBVV95cUxQekstRDlMOFE5SFRmaGZSM3RYcGtDU1VKQ0RsUWx0MjRtVDBVTXNfOWFzdXJoY3F3M2FmZmpyQUlqWmNzX1JBY3dodzVjNjRBQmdCT2s3QXJGaTQ5YnhlU0ZZSGI3TzBjYUVYRThLMDJqZUJzVnI3YlMzZEJ1Wjg2NENHUmtsN1ByT1MySUFMYUpWTk1PUGtIdE85Nmh0U2MwWGp2Smx2LWgwdHZWdWJZVnZ2cHpaNjFIajR3b1E4QjU2enlSUC0taU04cmdiVGptYUgzVzhfaWQwbVZzY24zQThvMHlHb0MtTS1Sc2E2MHdhUQ?oc=5>

### Vertex Pharmaceuticals: Alyftrek Growth Strengthens The Bull Case (NASDAQ:VRTX)
- Summary: Alyftrek sales growth boosts Vertex’s valuation prospects.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQV0NlZFN6YnVEbV9ETndfbVZSTEdEMDNLcUNrOWE0dU5xajhtVHlEWWRFNFNhMmo3R1NPeW5rNHdLM29oZndBR1l3ZkZGaE5OTFJXX201LU03cy1QSU5YWjdjSklZQUtnMGUtRm1NN0FZRHlWb2lZWXg0RE93bjVXMHVfbm1iWlpXM2ZKMDlSWVNXLVZia3dlaXR1YnhzZ00yUlhmZ2ZsaFM?oc=5>

### Here is What to Know Beyond Why Vertex Pharmaceuticals Incorporated (VRTX) is a Trending Stock
- Summary: Highlights Vertex’s market appeal and growth drivers.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNMlBVNWJ4Mk9Pc2VEcVVNcE9fWExQTUtQN2E1a1BCV0NmbzhRZjhNNW14MUw4b082QkkwV19kdGlrbGtIYTdVTzUzSng1VlJvWUVwUF9PMkZvcjdVZHBPTmpZbjFERElOY05fNVJOLWVKdkwxR2l4RGt4V3R4Y3RkM1dqZkpSWV9yVXRyVkkyTFRKYnllcGM3V1hDcTE1ZlpVTTBiQTZ3?oc=5>

### Vertex Pharmaceuticals (VRTX) Posted 38.6% Splicing Correction In DM1 Trial
- Summary: DM1 trial shows significant splicing correction, supporting product pipeline.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE9zN185YnBPb0hiV0hwVzB6RlhUam41V1U2OVRlT05qaVdXYkYwV3BKUHM3Tmd1bGV1WnJVcjZYRm5TRXlKUzRvNjBlajZhSkUyQ0FvZ1hHaDI?oc=5>

### Does DM1 Trial Data Change The Bull Case For Vertex Pharmaceuticals (VRTX)?
- Summary: Analyzes DM1 trial impact on Vertex’s valuation.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQZ1d3Q2VKVWM4anVMV2VJczk4eGN0cE5RSE5DdE9ienM0S0hmUzlwdjg1bGJIa2tZMkdxSHdRb3JrbU42SGZMRDBBTm44aktrR1ZYU0d3N0wxamVlZ0U2QmhPN2FoSkhWODQ1bEhIeXBDMTI3enYtZHBPTVdHbENWTUEyMzJ6dkNQNWlJOUJDTmQ?oc=5>

### 38.6% Splicing Correction Puts Vertex Back in DM1 Conversation
- Summary: DM1 trial results re‑ignite investor interest in Vertex.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPMXoxN0FXeWxhV2J4TTl6Mld0TmtwYzRZQ1p6cTNNMDM4bW1OTFNUeXRaQ0FGVVNkZVhzSEUybzREUXpTeFE1Y2lRajYzbFVCWnFTNzdaSzN0dWc3aFhfejVjVHZ1MGd0TV9UQ0RRWTBNQVZVTWpkNldwOFBDR2E2VXEyRExZLXdSU0I3WGs0NXRZTzJR?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **VRTX** | **33.98** | **6.33** | **25.99** | **11.80** | **132,407,517,184.00 USD** | **13.58** |
| REGN | 23.17 | 3.14 | 17.46 | 36.30 | 108,418,531,328.00 USD | 34.94 |
| BIIB | 132.41 | 2.39 | 15.66 | 10.60 | 45,213,769,728.00 USD | 72.97 |
| AMGN | 27.63 | 17.96 | 16.94 | 8.50 | 257,792,999,424.00 USD | 48.39 |

Peers fetched as_of: 2026-12-29; VRTX reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-02-11 (yfinance; expected dates may change)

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
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 640,799,000.00 USD; period 2018-01-01/2018-03-31; fiscal year/reporting period 2018/Q1
- Net income (latest available single quarter): 653,600,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/875320/000087532026000291/vrtx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMipAFBVV95cUxOOEw5UW83Nk51ejVtN3RWLURIV1R2RXI0MEFvTTFkTXBodzZLNGI5Vk9ia0U3c0xoV0RYbEoxOV8zR053b3JqdUZNRmRsNVEwMjhvZFpsUzg4REVqSk9nc1BZbmVuOTV4SlNnOUVFUHJuMm82YkUzYWRVWHhJYTFpbzdvZGI4WmNtNEFkSjJTZ00tWHdiSWRWYnBybl90LUJhZHF4MQ?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxNZU14cTZsRHlucXAtLUpvWDM0X19TQkd6NmM1MzBCU1UtclduYi1uUjdlWlpObENmXzVGZDZ3bG1oSHQtZmRKeTBvVEdvdmNxdXFtUHZsVEZKU2R2TzZqWUpSZTgxclhxMWdDdVlIQkpsTXRaVHd4eXVfOE1wVU5Xa3ZsV1dWX3ZJZkVQcnp3MFR6X2ZwNWxXTmxmZVd4QVJaVHpfM05RUElrdkd1OTRZa3dKTzE2eVg3elpVQ2NsNXFyVEtGS3RNN3R1UFY5MG0zSkRwRVE3TkphOXBySHdjVVMxMWdQSmUzNkF2adIB8gFBVV95cUxNNWJrWGcxVXdpZ0hwOTZldlVzNjJmMzB4SVdKX016VFhhZ1hsaURBX2RLdWdkY3FkSTlmdVJXY1pJWS03Z2dmSWRGdEVDR0k4QWlLdXA1ZDVSMjV4VmdERUl2SU1qR2JwbVc1cGlDWURLWERQdnByUXFnX1NiaDZqcDRmemJSTlJpT0kxd190alZxUnpNajlxOUVyWEp6M3VHZ0wtakg4U0tWWW9ndHZDdEZyWXJrWUNrMm5RN3pIdXZ6Z0UxRkp4clZNWXpITXR2bWwxYWtNMkdWTGw5cF9mbTBSVmpYelE3V3B0dkttbWpNZw?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxOTEc4MGNBU3MwX18xWUw4cjRSU1E5UW81N1h3SENhVGJyZ0ZrR0lSV191NjZZalFad2t5TDhOTzJLby1YLTJuQURsQlZpMjVXMGlzU3kwOHdONmJUVkhQYnpTTkF2MHJDNzN5LUR4N2lnSldwSUJoR2FoYVNJbnAxM3kxQklEaXZnT1E1aWVqd2Rla3Y5VEdnMjNSeWJxNlFOUGRoYWxqMHpHanF0Wno0bWdjbWFGdGdURldkMDdNX3d2eENrajFFS0VXektad0NNc3BjMVVpUEd3SG41QmtwdXlRX0RzdVY1VVQ4Q9IB8gFBVV95cUxQekstRDlMOFE5SFRmaGZSM3RYcGtDU1VKQ0RsUWx0MjRtVDBVTXNfOWFzdXJoY3F3M2FmZmpyQUlqWmNzX1JBY3dodzVjNjRBQmdCT2s3QXJGaTQ5YnhlU0ZZSGI3TzBjYUVYRThLMDJqZUJzVnI3YlMzZEJ1Wjg2NENHUmtsN1ByT1MySUFMYUpWTk1PUGtIdE85Nmh0U2MwWGp2Smx2LWgwdHZWdWJZVnZ2cHpaNjFIajR3b1E4QjU2enlSUC0taU04cmdiVGptYUgzVzhfaWQwbVZzY24zQThvMHlHb0MtTS1Sc2E2MHdhUQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQV0NlZFN6YnVEbV9ETndfbVZSTEdEMDNLcUNrOWE0dU5xajhtVHlEWWRFNFNhMmo3R1NPeW5rNHdLM29oZndBR1l3ZkZGaE5OTFJXX201LU03cy1QSU5YWjdjSklZQUtnMGUtRm1NN0FZRHlWb2lZWXg0RE93bjVXMHVfbm1iWlpXM2ZKMDlSWVNXLVZia3dlaXR1YnhzZ00yUlhmZ2ZsaFM?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNMlBVNWJ4Mk9Pc2VEcVVNcE9fWExQTUtQN2E1a1BCV0NmbzhRZjhNNW14MUw4b082QkkwV19kdGlrbGtIYTdVTzUzSng1VlJvWUVwUF9PMkZvcjdVZHBPTmpZbjFERElOY05fNVJOLWVKdkwxR2l4RGt4V3R4Y3RkM1dqZkpSWV9yVXRyVkkyTFRKYnllcGM3V1hDcTE1ZlpVTTBiQTZ3?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE9zN185YnBPb0hiV0hwVzB6RlhUam41V1U2OVRlT05qaVdXYkYwV3BKUHM3Tmd1bGV1WnJVcjZYRm5TRXlKUzRvNjBlajZhSkUyQ0FvZ1hHaDI?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQZ1d3Q2VKVWM4anVMV2VJczk4eGN0cE5RSE5DdE9ienM0S0hmUzlwdjg1bGJIa2tZMkdxSHdRb3JrbU42SGZMRDBBTm44aktrR1ZYU0d3N0wxamVlZ0U2QmhPN2FoSkhWODQ1bEhIeXBDMTI3enYtZHBPTVdHbENWTUEyMzJ6dkNQNWlJOUJDTmQ?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPMXoxN0FXeWxhV2J4TTl6Mld0TmtwYzRZQ1p6cTNNMDM4bW1OTFNUeXRaQ0FGVVNkZVhzSEUybzREUXpTeFE1Y2lRajYzbFVCWnFTNzdaSzN0dWc3aFhfejVjVHZ1MGd0TV9UQ0RRWTBNQVZVTWpkNldwOFBDR2E2VXEyRExZLXdSU0I3WGs0NXRZTzJR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
