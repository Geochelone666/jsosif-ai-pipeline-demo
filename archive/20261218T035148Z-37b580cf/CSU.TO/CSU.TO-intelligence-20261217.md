# CSU.TO Intelligence Report

- ticker: **CSU.TO**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/CSU.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CSU.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:02:15.978875+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 2, 'rule': 0, 'ai': 1, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **0** exact headline/source/date matches; prior report **N/A** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 2 unique headlines; 2 named publishers; 0 exact duplicates; 2 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 2812.4700 |
| Return 1D (%) | 1.5669 |
| Return 1W (%) | -5.6902 |
| Return 1M (%) | -15.2086 |
| Return YTD (%) | -14.6743 |
| Return 1Y (%) | -14.9891 |
| Annualized volatility (%) | 44.3526 |
| Beta vs SPY | 0.1644 |
| Max drawdown (%) | -33.0926 |
| Sharpe (rf=0) | -0.1473 |
| Downside deviation (rf=0, %) | 30.4728 |
| Sortino (rf=0) | -0.2143 |
| Historical VaR 95% (1D, %) | 4.4476 |
| Historical ES 95% (1D, %) | 5.4840 |
| Correlation vs SPY | 0.0585 |
| Tracking error vs SPY (%) | 46.5489 |
| P/E (trailing) | 44.59 |
| P/B | 9.85 |
| EV/EBITDA | 28.31 |
| Revenue growth (%) | 19.10 |
| Forward P/E (estimate) | 14.62 |
| Gross margin (%) | 37.29 |
| Operating margin (%) | 15.65 |
| Return on equity (%) | 24.22 |
| Free cash flow yield (%) | N/A |
| MA50 | 3211.3020 |
| Close vs MA50 (%) | -12.4196 |
| MA200 | 2880.7685 |
| Close vs MA200 (%) | -2.3708 |
| RSI (14, Wilder) | 30.9526 |
| MACD (12,26) | -105.0702 |
| MACD signal (9) | -74.8549 |
| MACD histogram | -30.2153 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CSU.TO': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 2812.4700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.5669 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.6902 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -15.2086 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -14.6743 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -14.9891 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.3526 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 30.4728 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.2143 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4476 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.4840 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0585 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 46.5489 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1644 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -33.0926 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1473 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.6213 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 37.2920 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 15.6470 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 24.2210 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 44.5858 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 30.9526 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -30.2153 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -12.4196 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.3708 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Constellation Software (TSX:CSU) Stock Could Be Pricey On Fresh Agriculture Software Deal
- Summary: Potential acquisition of Fresh Agriculture Software may inflate Constellation Software’s valuation, raising concerns about price justification.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxNamVSNDBaLU1Wd0RJSTJ3XzEtUlhtamw4dEZmcmpYQ1k5STRUUmtHTFhhWTlnaEhCR3o5SzJmWXM5R1EwR0tFNDF1ZXBiLVVjSjRZLVpaOU9CSFVZUms3bUJEU3VWTUt6MWVudVkwOEsxWU5Db2FqUHgwcVRWaUhnS0NLQ1kzVXk0QnNFUVVQWldNbTFnNGlUUDdtMTBrRzI3YjhCRTc3QWVXZVF6TjlCSlB0UUV3V0VOQjV4Q3RpQlV4aXVPdUR0VmxEU2FfaklKVDd6VjlSUGFEMVF20gHiAUFVX3lxTE9EYXNnVFh4Q1hTaG1hX0FnaGlrTUN6cW56SzRiNlE3eFd4Yy14bTBBUzQ1R3d4eTg5TEQxOFZpSTJBRzd4ZHdUd1psYks0eDFHbF94TGhXaVl2V3BKVWIxUlBRRkpFZ19CdS0zMXFlUXpjNU1lbTNpV0ZkVHhZUG5rYmJma2NaTHpiQUxnb0dRTEpwU3FCQVpVckxHMDJvUjFHeU9Jam52S2xHM1RlTVBvVXRjQTYwaWRGUnk2TVNkOGZtM1k4V0FwRjNJbjFGUXdxN1ZzQkFzbDlPLTVQa2NpNGc?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CSU.TO** | **44.59** | **9.85** | **28.31** | **19.10** | **59,600,543,744.00 CAD** | **-14.99** |
| DSG.TO | 40.79 | 4.53 | 30.77 | 16.30 | 10,822,483,968.00 CAD | 3.12 |
| OTEX.TO | 8.35 | 1.26 | 7.60 | -4.00 | 7,381,459,456.00 CAD | -30.43 |
| TOI.V | 32.31 | 8.18 | 24.67 | 14.70 | 18,929,176,576.00 CAD | -28.03 |

Peers fetched as_of: 2026-12-17; CSU.TO reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-05
- Next expected earnings: 2027-03-08 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: N/A
- Filing date: N/A
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: N/A

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi3AFBVV95cUxNamVSNDBaLU1Wd0RJSTJ3XzEtUlhtamw4dEZmcmpYQ1k5STRUUmtHTFhhWTlnaEhCR3o5SzJmWXM5R1EwR0tFNDF1ZXBiLVVjSjRZLVpaOU9CSFVZUms3bUJEU3VWTUt6MWVudVkwOEsxWU5Db2FqUHgwcVRWaUhnS0NLQ1kzVXk0QnNFUVVQWldNbTFnNGlUUDdtMTBrRzI3YjhCRTc3QWVXZVF6TjlCSlB0UUV3V0VOQjV4Q3RpQlV4aXVPdUR0VmxEU2FfaklKVDd6VjlSUGFEMVF20gHiAUFVX3lxTE9EYXNnVFh4Q1hTaG1hX0FnaGlrTUN6cW56SzRiNlE3eFd4Yy14bTBBUzQ1R3d4eTg5TEQxOFZpSTJBRzd4ZHdUd1psYks0eDFHbF94TGhXaVl2V3BKVWIxUlBRRkpFZ19CdS0zMXFlUXpjNU1lbTNpV0ZkVHhZUG5rYmJma2NaTHpiQUxnb0dRTEpwU3FCQVpVckxHMDJvUjFHeU9Jam52S2xHM1RlTVBvVXRjQTYwaWRGUnk2TVNkOGZtM1k4V0FwRjNJbjFGUXdxN1ZzQkFzbDlPLTVQa2NpNGc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
