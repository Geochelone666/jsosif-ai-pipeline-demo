# VRTX Intelligence Report

- ticker: **VRTX**
- Report as_of: **2027-01-01**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/VRTX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/VRTX/key-statistics/
- AI analysis snapshot as_of: **2027-01-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-02T04:48:42.648375+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 0, 'ai': 6, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20270101T051715Z-58433a06/VRTX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **4**; {'directional_claim_without_event_type': 3, 'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 4 named publishers; 0 exact duplicates; 7 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 512.5100 |
| Return 1D (%) | -0.2608 |
| Return 1W (%) | -2.4552 |
| Return 1M (%) | -1.0082 |
| Return YTD (%) | 13.0470 |
| Return 1Y (%) | 13.0470 |
| Annualized volatility (%) | 30.4331 |
| Beta vs SPY | 0.4219 |
| Max drawdown (%) | -15.2113 |
| Sharpe (rf=0) | 0.5551 |
| Downside deviation (rf=0, %) | 19.2870 |
| Sortino (rf=0) | 0.8759 |
| Historical VaR 95% (1D, %) | 2.9659 |
| Historical ES 95% (1D, %) | 3.6699 |
| Correlation vs SPY | 0.2203 |
| Tracking error vs SPY (%) | 31.0738 |
| P/E (trailing) | 33.34 |
| P/B | 6.21 |
| EV/EBITDA | 25.51 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 25.73 |
| Gross margin (%) | 54.81 |
| Operating margin (%) | 37.79 |
| Return on equity (%) | 20.80 |
| Free cash flow yield (%) | 1.80 |
| MA50 | 533.1208 |
| Close vs MA50 (%) | -3.8661 |
| MA200 | 492.2549 |
| Close vs MA200 (%) | 4.1148 |
| RSI (14, Wilder) | 41.7318 |
| MACD (12,26) | -4.4987 |
| MACD signal (9) | -3.3020 |
| MACD histogram | -1.1967 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'VRTX': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 512.5100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2608 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.4552 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.0082 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 13.0470 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 13.0470 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 30.4331 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.2870 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8759 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9659 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6699 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2203 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.0738 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4219 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.2113 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5551 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.7321 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.8090 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7920 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 20.8020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.7991 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 33.3448 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.7318 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.1967 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.8661 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 4.1148 -> Slightly above the moving-average trend level.

## TAILWINDS

### Vertex Pharmaceuticals (VRTX) Dips More Than Broader Market: What You Should Know
- Summary: Vertex shares fell more than the broader market, indicating a short-term dip.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPNElrZW5LeTZabWxaVnVDSEtyaDd2Zi1iMDVTLWtuaF9sTVh5Q2g3QzZUaDJVNVdHVTNHSDNsRTF0U0dQN1JtMENtSGs3QUR0ZWN2ZnowWHJIVnlISnpycVhhclNudnVyS1dmNmJMRFBieUdSX3VyaG1YNWdIV2NXbno5aDZlOElLbkU2Yl9YYzhJOUY0R3pUN0hPNzNSYy1DMHRoVw?oc=5>

### Vertex Pharmaceuticals (VRTX) Stock Still Looks Undervalued After Pipeline Progress
- Summary: Investors see Vertex’s pipeline as undervalued, boosting confidence in future growth.
- Date: 2027-01-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxPSmhnX0d4Q2w0WEpyTTNLZldJZlg4bFQyZkRMZlRrcFBWaDBGMXhseTVpT2RIenFsellvQTNIeEVBYXZjY2RQQTljTDhXYVBJVmNaTUp1VXdYdW9vREstbkpCV0FtQ1FrSm9OLVV2Vzhid2Q2UWdwTDd1eDlOMVE5YmplRjhTem9NOThWM1JNcDE5dms4bmxCT1Rqc1VPa1RYb1U5aG5IRHVueHNxSFB4MERWNjdWaUJMSXhKZWREUURPT3kzTE1FcU5ObHFrNHFqTFhNUWktSFJEQmliNkpzakxwN0RjQWtIbGtIR9IB8gFBVV95cUxOeHhMLU8wdGhLNTUzV0xNQ21mZC1GZ1NiMFlEak9nYXRQdXJCRENRcDhFdWl5dWJRaGRUdHAzSFJuSFdTaERraUJiVGJRbXYwenhnNGxjRHZXZlI5eGR0VWZIbC12ZEZSTU1KUVdOZzh2aDBnTy1pMDdRaHllRWcwX1FMWTZvR0ZmODl6SlBnTEFrb3Foc2FLamxtN1UzSlZVVzFnUnd5YlhfVnNIeElHaTVla3VJcV9fRHdBTmhsYmlhX01PYTgzOWhRRW9fYlVhZFJWSUlwcklIdkxoNlZVeHRGQzY1WW1zQ2t1NHd1NXdEZw?oc=5>

### Vertex Pharmaceuticals: The Market Is Watching The Wrong Kidney Drug (NASDAQ:VRTX)
- Summary: Market focus on a less promising kidney drug may overlook Vertex’s stronger portfolio.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOTFd0Sy1HdGVGV25KTHdUdXRQcEZMLWg2cUcwWEZCVkhicllOYlpXamFkTnZVWUVWc3ROMzZacEdrUDRGeXp4a2dOUVRxWHFsaC01TElpcEl3Q2VBb2VhQ1JEcGJleVVZQmNaYi1lOW1pUXhJX3hpRFV1REdCckpSbG5IVDBzWmNLRmZySXRKekc1MUZOSk5VVXBRS3Z2UQ?oc=5>

### Here is What to Know Beyond Why Vertex Pharmaceuticals Incorporated (VRTX) is a Trending Stock
- Summary: Vertex’s rising popularity signals positive investor sentiment and potential upside.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNMlBVNWJ4Mk9Pc2VEcVVNcE9fWExQTUtQN2E1a1BCV0NmbzhRZjhNNW14MUw4b082QkkwV19kdGlrbGtIYTdVTzUzSng1VlJvWUVwUF9PMkZvcjdVZHBPTmpZbjFERElOY05fNVJOLWVKdkwxR2l4RGt4V3R4Y3RkM1dqZkpSWV9yVXRyVkkyTFRKYnllcGM3V1hDcTE1ZlpVTTBiQTZ3?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Vertex Pharmaceuticals: Alyftrek Growth Strengthens The Bull Case (NASDAQ:VRTX)
- Summary: Alyftrek sales growth boosts Vertex’s valuation prospects.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQV0NlZFN6YnVEbV9ETndfbVZSTEdEMDNLcUNrOWE0dU5xajhtVHlEWWRFNFNhMmo3R1NPeW5rNHdLM29oZndBR1l3ZkZGaE5OTFJXX201LU03cy1QSU5YWjdjSklZQUtnMGUtRm1NN0FZRHlWb2lZWXg0RE93bjVXMHVfbm1iWlpXM2ZKMDlSWVNXLVZia3dlaXR1YnhzZ00yUlhmZ2ZsaFM?oc=5>

### Vertex Pharmaceuticals (VRTX) Posts Fresh Pipeline Progress, Is It Still 11% Undervalued?
- Summary: Vertex reports new pipeline developments, prompting valuation discussion.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxNZU14cTZsRHlucXAtLUpvWDM0X19TQkd6NmM1MzBCU1UtclduYi1uUjdlWlpObENmXzVGZDZ3bG1oSHQtZmRKeTBvVEdvdmNxdXFtUHZsVEZKU2R2TzZqWUpSZTgxclhxMWdDdVlIQkpsTXRaVHd4eXVfOE1wVU5Xa3ZsV1dWX3ZJZkVQcnp3MFR6X2ZwNWxXTmxmZVd4QVJaVHpfM05RUElrdkd1OTRZa3dKTzE2eVg3elpVQ2NsNXFyVEtGS3RNN3R1UFY5MG0zSkRwRVE3TkphOXBySHdjVVMxMWdQSmUzNkF2adIB8gFBVV95cUxNNWJrWGcxVXdpZ0hwOTZldlVzNjJmMzB4SVdKX016VFhhZ1hsaURBX2RLdWdkY3FkSTlmdVJXY1pJWS03Z2dmSWRGdEVDR0k4QWlLdXA1ZDVSMjV4VmdERUl2SU1qR2JwbVc1cGlDWURLWERQdnByUXFnX1NiaDZqcDRmemJSTlJpT0kxd190alZxUnpNajlxOUVyWEp6M3VHZ0wtakg4U0tWWW9ndHZDdEZyWXJrWUNrMm5RN3pIdXZ6Z0UxRkp4clZNWXpITXR2bWwxYWtNMkdWTGw5cF9mbTBSVmpYelE3V3B0dkttbWpNZw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **VRTX** | **33.34** | **6.21** | **25.51** | **11.80** | **129,940,602,880.00 USD** | **13.05** |
| REGN | 22.70 | 3.07 | 17.08 | 36.30 | 106,213,015,552.00 USD | 33.67 |
| BIIB | 131.03 | 2.36 | 15.52 | 10.60 | 44,743,704,576.00 USD | 71.99 |
| AMGN | 27.27 | 17.73 | 16.74 | 8.50 | 254,406,885,376.00 USD | 47.48 |

Peers fetched as_of: 2027-01-01; VRTX reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-02-11 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2027-01-01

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

- https://news.google.com/rss/articles/CBMipAFBVV95cUxPNElrZW5LeTZabWxaVnVDSEtyaDd2Zi1iMDVTLWtuaF9sTVh5Q2g3QzZUaDJVNVdHVTNHSDNsRTF0U0dQN1JtMENtSGs3QUR0ZWN2ZnowWHJIVnlISnpycVhhclNudnVyS1dmNmJMRFBieUdSX3VyaG1YNWdIV2NXbno5aDZlOElLbkU2Yl9YYzhJOUY0R3pUN0hPNzNSYy1DMHRoVw?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxPSmhnX0d4Q2w0WEpyTTNLZldJZlg4bFQyZkRMZlRrcFBWaDBGMXhseTVpT2RIenFsellvQTNIeEVBYXZjY2RQQTljTDhXYVBJVmNaTUp1VXdYdW9vREstbkpCV0FtQ1FrSm9OLVV2Vzhid2Q2UWdwTDd1eDlOMVE5YmplRjhTem9NOThWM1JNcDE5dms4bmxCT1Rqc1VPa1RYb1U5aG5IRHVueHNxSFB4MERWNjdWaUJMSXhKZWREUURPT3kzTE1FcU5ObHFrNHFqTFhNUWktSFJEQmliNkpzakxwN0RjQWtIbGtIR9IB8gFBVV95cUxOeHhMLU8wdGhLNTUzV0xNQ21mZC1GZ1NiMFlEak9nYXRQdXJCRENRcDhFdWl5dWJRaGRUdHAzSFJuSFdTaERraUJiVGJRbXYwenhnNGxjRHZXZlI5eGR0VWZIbC12ZEZSTU1KUVdOZzh2aDBnTy1pMDdRaHllRWcwX1FMWTZvR0ZmODl6SlBnTEFrb3Foc2FLamxtN1UzSlZVVzFnUnd5YlhfVnNIeElHaTVla3VJcV9fRHdBTmhsYmlhX01PYTgzOWhRRW9fYlVhZFJWSUlwcklIdkxoNlZVeHRGQzY1WW1zQ2t1NHd1NXdEZw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOTFd0Sy1HdGVGV25KTHdUdXRQcEZMLWg2cUcwWEZCVkhicllOYlpXamFkTnZVWUVWc3ROMzZacEdrUDRGeXp4a2dOUVRxWHFsaC01TElpcEl3Q2VBb2VhQ1JEcGJleVVZQmNaYi1lOW1pUXhJX3hpRFV1REdCckpSbG5IVDBzWmNLRmZySXRKekc1MUZOSk5VVXBRS3Z2UQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNMlBVNWJ4Mk9Pc2VEcVVNcE9fWExQTUtQN2E1a1BCV0NmbzhRZjhNNW14MUw4b082QkkwV19kdGlrbGtIYTdVTzUzSng1VlJvWUVwUF9PMkZvcjdVZHBPTmpZbjFERElOY05fNVJOLWVKdkwxR2l4RGt4V3R4Y3RkM1dqZkpSWV9yVXRyVkkyTFRKYnllcGM3V1hDcTE1ZlpVTTBiQTZ3?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQV0NlZFN6YnVEbV9ETndfbVZSTEdEMDNLcUNrOWE0dU5xajhtVHlEWWRFNFNhMmo3R1NPeW5rNHdLM29oZndBR1l3ZkZGaE5OTFJXX201LU03cy1QSU5YWjdjSklZQUtnMGUtRm1NN0FZRHlWb2lZWXg0RE93bjVXMHVfbm1iWlpXM2ZKMDlSWVNXLVZia3dlaXR1YnhzZ00yUlhmZ2ZsaFM?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxNZU14cTZsRHlucXAtLUpvWDM0X19TQkd6NmM1MzBCU1UtclduYi1uUjdlWlpObENmXzVGZDZ3bG1oSHQtZmRKeTBvVEdvdmNxdXFtUHZsVEZKU2R2TzZqWUpSZTgxclhxMWdDdVlIQkpsTXRaVHd4eXVfOE1wVU5Xa3ZsV1dWX3ZJZkVQcnp3MFR6X2ZwNWxXTmxmZVd4QVJaVHpfM05RUElrdkd1OTRZa3dKTzE2eVg3elpVQ2NsNXFyVEtGS3RNN3R1UFY5MG0zSkRwRVE3TkphOXBySHdjVVMxMWdQSmUzNkF2adIB8gFBVV95cUxNNWJrWGcxVXdpZ0hwOTZldlVzNjJmMzB4SVdKX016VFhhZ1hsaURBX2RLdWdkY3FkSTlmdVJXY1pJWS03Z2dmSWRGdEVDR0k4QWlLdXA1ZDVSMjV4VmdERUl2SU1qR2JwbVc1cGlDWURLWERQdnByUXFnX1NiaDZqcDRmemJSTlJpT0kxd190alZxUnpNajlxOUVyWEp6M3VHZ0wtakg4U0tWWW9ndHZDdEZyWXJrWUNrMm5RN3pIdXZ6Z0UxRkp4clZNWXpITXR2bWwxYWtNMkdWTGw5cF9mbTBSVmpYelE3V3B0dkttbWpNZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
