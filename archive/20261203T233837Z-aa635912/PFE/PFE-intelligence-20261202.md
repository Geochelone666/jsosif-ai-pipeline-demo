# PFE Intelligence Report

- ticker: **PFE**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/PFE/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PFE/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:41:32.196923+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 10, 'rule': 1, 'ai': 2, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/PFE** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 10 unique headlines; 9 named publishers; 0 exact duplicates; 10 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 28.6100 |
| Return 1D (%) | 1.2027 |
| Return 1W (%) | 0.5271 |
| Return 1M (%) | -5.3546 |
| Return YTD (%) | 22.5944 |
| Return 1Y (%) | 21.3757 |
| Annualized volatility (%) | 21.0771 |
| Beta vs SPY | 0.2070 |
| Max drawdown (%) | -15.7243 |
| Sharpe (rf=0) | 1.0279 |
| Downside deviation (rf=0, %) | 13.8206 |
| Sortino (rf=0) | 1.5676 |
| Historical VaR 95% (1D, %) | 2.0116 |
| Historical ES 95% (1D, %) | 2.6076 |
| Correlation vs SPY | 0.1475 |
| Tracking error vs SPY (%) | 24.0080 |
| P/E (trailing) | 40.46 |
| P/B | 1.81 |
| EV/EBITDA | 8.52 |
| Revenue growth (%) | -0.40 |
| Forward P/E (estimate) | 9.59 |
| Gross margin (%) | 74.90 |
| Operating margin (%) | 29.07 |
| Return on equity (%) | 4.47 |
| Free cash flow yield (%) | 8.06 |
| MA50 | 28.6446 |
| Close vs MA50 (%) | -0.1208 |
| MA200 | 26.3461 |
| Close vs MA200 (%) | 8.5930 |
| RSI (14, Wilder) | 50.2589 |
| MACD (12,26) | -0.1487 |
| MACD signal (9) | -0.1384 |
| MACD histogram | -0.0104 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PFE': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 28.6100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.2027 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.5271 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.3546 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 22.5944 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 21.3757 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 21.0771 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.8206 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5676 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0116 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6076 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1475 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.0080 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.2070 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.7243 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0279 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.5894 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.8980 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 29.0660 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 4.4680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 8.0579 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 40.4571 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.2589 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0104 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.1208 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 8.5930 -> Clearly above the moving-average trend level.

## TAILWINDS

### Pfizer Stock Rises: FDA Accepts LITFULO Application, Decision Expected in 2027
- Summary: Pfizer Stock Rises: FDA Accepts LITFULO Application, Decision Expected in 2027
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxOZzlrbHU0MWJkQmpORWlDR01CQUtTV1RaZlFMTkEweXF4cl81MnZEenB4NUFGUU9yX1VXQUxsNTFKTFQxOUZzUDcxNGRaa0ZVNGxSbmlqNjlxa2tBV1RQM1Ata1BLUDltZWhnSjZZSmhNeUlWZ2g0eGpfN1hIdkJrV0pxTjdDSDNWcHNLS2VaSXplVUxZZXRrWEI3N183d3FacTM1U0VsdVZIV2lYQkJhb1ZVLWVSVzlTWGRVMjBENVdTOUZvTVc5OEJXY0hUZDZ5VEJv?oc=5>

### FDA Approval for HYMPAVZI issued to PFIZER INC
- Summary: Pfizer receives FDA approval for HYMPAVZI, a new treatment.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQbG5oUmFHQ0lKTkVGOEo2SkZQYi1wWlZTd3dZRnZTNWYyLVVReC16YU4zX0pzMkVfYUlWcFN6dm0wWHhtRG1KamUyNFNGYjgtUk53bDA4RzgzUGFMQk5PaG9EaEs5amI3Y1A5ZzBNYzBKYWkxa1ZpaFZPODlrYy1OR1lrWUVieHZsNktwS25xQ0M3TlU?oc=5>

### Pfizer (PFE) Seeks FDA Review of Litfulo for Vitiligo Treatment
- Summary: Pfizer requests FDA review for Litfulo, a vitiligo therapy.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPNHRMaXRXOWUwYjgwNmZ6cGJQZTQ4WDB4SWpxZEpWWHNORHI2VTBCSlNzZnRvb0JBZG0xTXhGTVlpVHN2XzNUeGRvX0ZnNFlyUm9UdkFnQUtoVGNrOVJYUUpncXIxek1LSkJwY2ctcmRUMlNQZDlrMFlRaXlNa2NHYzZKcEZta1BzMkVTNnJlTTRfTk5kLTBwQ1M2V2FtcjBaR1E?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PFE** | **40.46** | **1.81** | **8.52** | **-0.40** | **161,419,853,824.00 USD** | **21.38** |
| MRK | 142.75 | 7.84 | 13.43 | 4.70 | 351,913,836,544.00 USD | 45.41 |
| JNJ | 40.12 | 7.81 | 19.46 | 5.90 | 636,444,737,536.00 USD | 32.99 |
| LLY | 45.15 | 30.78 | 27.99 | 38.60 | 1,238,981,804,032.00 USD | 35.65 |

Peers fetched as_of: 2026-12-02; PFE reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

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
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQbG5oUmFHQ0lKTkVGOEo2SkZQYi1wWlZTd3dZRnZTNWYyLVVReC16YU4zX0pzMkVfYUlWcFN6dm0wWHhtRG1KamUyNFNGYjgtUk53bDA4RzgzUGFMQk5PaG9EaEs5amI3Y1A5ZzBNYzBKYWkxa1ZpaFZPODlrYy1OR1lrWUVieHZsNktwS25xQ0M3TlU?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPNHRMaXRXOWUwYjgwNmZ6cGJQZTQ4WDB4SWpxZEpWWHNORHI2VTBCSlNzZnRvb0JBZG0xTXhGTVlpVHN2XzNUeGRvX0ZnNFlyUm9UdkFnQUtoVGNrOVJYUUpncXIxek1LSkJwY2ctcmRUMlNQZDlrMFlRaXlNa2NHYzZKcEZta1BzMkVTNnJlTTRfTk5kLTBwQ1M2V2FtcjBaR1E?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
