# PFE Intelligence Report

- ticker: **PFE**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/PFE/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PFE/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T13:12:03.988147+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 10, 'rule': 1, 'ai': 2, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/PFE** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 10 unique headlines; 7 named publishers; 0 exact duplicates; 10 HTTPS source links; largest publisher share 40.0%; oldest publication 2026-11-26

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 28.3200 |
| Return 1D (%) | -1.0136 |
| Return 1W (%) | -0.4919 |
| Return 1M (%) | -4.2217 |
| Return YTD (%) | 21.3517 |
| Return 1Y (%) | 18.1720 |
| Annualized volatility (%) | 21.0453 |
| Beta vs SPY | 0.2049 |
| Max drawdown (%) | -15.7243 |
| Sharpe (rf=0) | 0.9014 |
| Downside deviation (rf=0, %) | 13.8579 |
| Sortino (rf=0) | 1.3690 |
| Historical VaR 95% (1D, %) | 2.0116 |
| Historical ES 95% (1D, %) | 2.6076 |
| Correlation vs SPY | 0.1462 |
| Tracking error vs SPY (%) | 23.9987 |
| P/E (trailing) | 41.04 |
| P/B | 1.81 |
| EV/EBITDA | 8.46 |
| Revenue growth (%) | -0.40 |
| Forward P/E (estimate) | 9.59 |
| Gross margin (%) | 74.90 |
| Operating margin (%) | 29.07 |
| Return on equity (%) | 4.47 |
| Free cash flow yield (%) | 8.06 |
| MA50 | 28.6555 |
| Close vs MA50 (%) | -1.1708 |
| MA200 | 26.3573 |
| Close vs MA200 (%) | 7.4466 |
| RSI (14, Wilder) | 46.7267 |
| MACD (12,26) | -0.1473 |
| MACD signal (9) | -0.1402 |
| MACD histogram | -0.0071 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PFE': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 28.3200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.0136 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.4919 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.2217 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 21.3517 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 18.1720 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 21.0453 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.8579 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.3690 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0116 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6076 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1462 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 23.9987 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.2049 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.7243 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9014 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.5928 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.8980 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 29.0660 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 4.4680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 8.0579 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 41.0435 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.7267 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0071 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.1708 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.4466 -> Clearly above the moving-average trend level.

## TAILWINDS

### Pfizer Stock Rises: FDA Accepts LITFULO Application, Decision Expected in 2027
- Summary: Pfizer Stock Rises: FDA Accepts LITFULO Application, Decision Expected in 2027
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxOZzlrbHU0MWJkQmpORWlDR01CQUtTV1RaZlFMTkEweXF4cl81MnZEenB4NUFGUU9yX1VXQUxsNTFKTFQxOUZzUDcxNGRaa0ZVNGxSbmlqNjlxa2tBV1RQM1Ata1BLUDltZWhnSjZZSmhNeUlWZ2g0eGpfN1hIdkJrV0pxTjdDSDNWcHNLS2VaSXplVUxZZXRrWEI3N183d3FacTM1U0VsdVZIV2lYQkJhb1ZVLWVSVzlTWGRVMjBENVdTOUZvTVc5OEJXY0hUZDZ5VEJv?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Pfizer (PFE) Holds Its Infant Pneumonia Vaccine Edge After Rival Setback
- Summary: Pfizer maintains its infant pneumonia vaccine advantage following a competitor setback.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQdXlQVWY3dW1Ta0piR2Z6V2dJeHQ1RmFHM0k3V0wwTUN3Z3VjQmkzUGNUOG5yWmxWbTlQTzN6Q1A3UTQyNUJXLVRhMmxuWC1hQUFtWThNSDhyUXhUVmp5dFllVkZ5ZEpnNTEyY0hkSWZZRE1JS29teEl2eUtZc2ZybVB5ZFVSNThXUUpDRGVLclpnU1IyR29ZMzN3?oc=5>

## RISKS

### Why Is Pfizer (PFE) Down 7.1% Since Last Earnings Report?
- Summary: Pfizer’s share price dropped 7.1% post-earnings, reflecting investor unease.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQUkJ5bDBTSXRvTjMtWTFyTHZQTHBnSk5pN016LVBIN09NcDRtVTdNLXlKWHU3NnJoM2dValRVSzR4U2Y5bjY0SXA2SFU4dUtRM1VKMXhEUEFtQ19iR3RST2dTSGlITTNTSkxfTUZyN3FmNlZHQXhBV0JLR3BQaEwwdkhiVHpyclNfRWc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PFE** | **41.04** | **1.81** | **8.46** | **-0.40** | **161,419,853,824.00 USD** | **18.17** |
| MRK | 144.19 | 7.84 | 13.44 | 4.70 | 351,913,836,544.00 USD | 43.68 |
| JNJ | 40.61 | 7.81 | 19.24 | 5.90 | 636,444,737,536.00 USD | 31.48 |
| LLY | 45.79 | 30.78 | 27.61 | 38.60 | 1,238,981,804,032.00 USD | 35.39 |

Peers fetched as_of: 2026-12-03; PFE reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 16,583,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,242,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/78003/000007800326000127/pfe-20260927.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi0wFBVV95cUxOZzlrbHU0MWJkQmpORWlDR01CQUtTV1RaZlFMTkEweXF4cl81MnZEenB4NUFGUU9yX1VXQUxsNTFKTFQxOUZzUDcxNGRaa0ZVNGxSbmlqNjlxa2tBV1RQM1Ata1BLUDltZWhnSjZZSmhNeUlWZ2g0eGpfN1hIdkJrV0pxTjdDSDNWcHNLS2VaSXplVUxZZXRrWEI3N183d3FacTM1U0VsdVZIV2lYQkJhb1ZVLWVSVzlTWGRVMjBENVdTOUZvTVc5OEJXY0hUZDZ5VEJv?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQdXlQVWY3dW1Ta0piR2Z6V2dJeHQ1RmFHM0k3V0wwTUN3Z3VjQmkzUGNUOG5yWmxWbTlQTzN6Q1A3UTQyNUJXLVRhMmxuWC1hQUFtWThNSDhyUXhUVmp5dFllVkZ5ZEpnNTEyY0hkSWZZRE1JS29teEl2eUtZc2ZybVB5ZFVSNThXUUpDRGVLclpnU1IyR29ZMzN3?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxQUkJ5bDBTSXRvTjMtWTFyTHZQTHBnSk5pN016LVBIN09NcDRtVTdNLXlKWHU3NnJoM2dValRVSzR4U2Y5bjY0SXA2SFU4dUtRM1VKMXhEUEFtQ19iR3RST2dTSGlITTNTSkxfTUZyN3FmNlZHQXhBV0JLR3BQaEwwdkhiVHpyclNfRWc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
