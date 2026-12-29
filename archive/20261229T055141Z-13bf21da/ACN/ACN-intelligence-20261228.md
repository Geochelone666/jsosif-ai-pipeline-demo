# ACN Intelligence Report

- ticker: **ACN**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/ACN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ACN/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T06:01:58.308418+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 0, 'ai': 3, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/ACN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 7 named publishers; 0 exact duplicates; 7 HTTPS source links; largest publisher share 14.29%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 227.4200 |
| Return 1D (%) | 0.7353 |
| Return 1W (%) | 3.9824 |
| Return 1M (%) | -5.9626 |
| Return YTD (%) | -12.7960 |
| Return 1Y (%) | -13.6935 |
| Annualized volatility (%) | 51.7384 |
| Beta vs SPY | -0.0185 |
| Max drawdown (%) | -56.5068 |
| Sharpe (rf=0) | -0.0292 |
| Downside deviation (rf=0, %) | 36.3782 |
| Sortino (rf=0) | -0.0415 |
| Historical VaR 95% (1D, %) | 4.7187 |
| Historical ES 95% (1D, %) | 6.8166 |
| Correlation vs SPY | -0.0057 |
| Tracking error vs SPY (%) | 54.2073 |
| P/E (trailing) | 16.15 |
| P/B | 4.21 |
| EV/EBITDA | 10.52 |
| Revenue growth (%) | 3.70 |
| Forward P/E (estimate) | 14.53 |
| Gross margin (%) | 32.08 |
| Operating margin (%) | 16.48 |
| Return on equity (%) | 26.72 |
| Free cash flow yield (%) | 7.08 |
| MA50 | 240.3510 |
| Close vs MA50 (%) | -5.3800 |
| MA200 | 190.2139 |
| Close vs MA200 (%) | 19.5602 |
| RSI (14, Wilder) | 46.8182 |
| MACD (12,26) | -4.0852 |
| MACD signal (9) | -3.1556 |
| MACD histogram | -0.9296 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ACN': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 227.4200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.7353 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.9824 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.9626 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -12.7960 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -13.6935 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 51.7384 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 36.3782 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0415 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7187 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.8166 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0057 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 54.2073 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0185 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -56.5068 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0292 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.5252 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 32.0760 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.4760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 26.7200 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.0818 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.1520 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.8182 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.9296 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -5.3800 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 19.5602 -> Clearly above the moving-average trend level.

## TAILWINDS

### Accenture (ACN), What Is Behind The Fresh Attention?
- Summary: Explores reasons for recent investor interest in Accenture.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxQSHAyQzNOYnF0RThueVFNd3ViQkhFa1doaGVLNjVla04xMzBYNVBsVHVGUTBnX0NBcTV1Mk1jVjhjbVRBOFJ0Z2ZXdTc1SFpPdUNERXB5ejNFakxBb3R0Um1QdWJHSFdxQjJ6ODhCSFVsWkhHSFhaY3REYnJDd1dTTHpBZG5PTGlDLXM2YklsZlppazhBUXJuaVRZeENRMGptTVR6VVNrVk56eVQzVkd3M1loWUxuQdIBuwFBVV95cUxPTDZRNWRMb3AxYjB0Z01ETTVsbi0wY3BXSW1BUFd5RXEtdWhrYUpSYVpCVFFLcWZJNS1HeEc2U0pDWUZaX1UwVDNEbjBodWhEX0NMMnhvU09QUlNaR3F6d2xEV29ySEprY2lqRmxXdlBjc2VGNjY0dlp6S3lmVHhpS09mc3lyaG1BSGx3eDFTeVI3Z3Z0c3c2SjZrWVk2UG5zWTU0SnZjNkpIR2FEQTNqUUMzUm9kRjJwU2o0?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Earnings Hold Firm Could Be A Game Changer For Accenture (ACN)
- Summary: Accenture’s earnings remain strong, potentially boosting investor confidence and stock performance.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPSGw4dVdfcVlXdWhkUkRNYWNSc0xjZWlucm9hQ2hFR3BmczQyUmFGTEd4UmZUY3lLekVmaXVfM2k4UmxMVWtsT2FCcHFfSGNuMDRMUjRJVXJHbXpTYUd3MU5aWVF0S25hejNMakZpZjQycS1yNTVwZjhWY0RXcGgtUjJrLWt5YklLWXQtS3hfb0V2VFY1eEZjMFFn?oc=5>

### Accenture (ACN) Reliance on International Sales: What Investors Need to Know
- Summary: Highlights Accenture’s dependence on global markets, informing investment decisions.
- Date: 2026-12-21 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxObzZBVDNaNjJqYkZVZmlHb1ZzQlVyOE5PV0ZEWUhBMmlfSmdaTDFhZnJDMjNrVkpxUHJGb3hkOElsMTBqYmVWTDhyZktiZ1o5TnhIOTFTYlA0bWtPUFBPUUt1VWdIQlliNXJBYzdqd1ViOTVkRGV1cVJfY25ubDAzdkExcWRpVGRQbjY0RUdmenQ3ZnI2VzFiYzUxenJaTnJ3SGhFOEVfQlZ3YkZEcTN6VXU2TUE3c04yVThoZEtvZ1ZnVmNVV1V0Y19RZnlEVHQtV3NLaTc1RzlhUU9GYUJaRHkyRQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ACN** | **16.15** | **4.21** | **10.52** | **3.70** | **134,129,885,184.00 USD** | **-13.69** |
| IBM | 24.04 | 7.49 | 19.42 | 4.70 | 266,325,606,400.00 USD | -5.10 |
| CTSH | 11.18 | 1.86 | 6.79 | 4.60 | 27,295,678,464.00 USD | -26.97 |
| INFY | 14.59 | 9.27 | 18.93 | 1.40 | 47,878,799,360.00 USD | -35.73 |

Peers fetched as_of: 2026-12-28; ACN reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-17
- Next expected earnings: 2027-03-18 (yfinance; expected dates may change)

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
- Filing date: 2026-12-17
- Revenue (latest available single quarter): 19,436,395,000.00 USD; period 2026-09-01/2026-11-30; fiscal year/reporting period 2027/Q1
- Net income (latest available single quarter): 2,439,118,000.00 USD; period 2026-09-01/2026-11-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/1467373/000146737326000057/acn-20261130.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMitgFBVV95cUxQSHAyQzNOYnF0RThueVFNd3ViQkhFa1doaGVLNjVla04xMzBYNVBsVHVGUTBnX0NBcTV1Mk1jVjhjbVRBOFJ0Z2ZXdTc1SFpPdUNERXB5ejNFakxBb3R0Um1QdWJHSFdxQjJ6ODhCSFVsWkhHSFhaY3REYnJDd1dTTHpBZG5PTGlDLXM2YklsZlppazhBUXJuaVRZeENRMGptTVR6VVNrVk56eVQzVkd3M1loWUxuQdIBuwFBVV95cUxPTDZRNWRMb3AxYjB0Z01ETTVsbi0wY3BXSW1BUFd5RXEtdWhrYUpSYVpCVFFLcWZJNS1HeEc2U0pDWUZaX1UwVDNEbjBodWhEX0NMMnhvU09QUlNaR3F6d2xEV29ySEprY2lqRmxXdlBjc2VGNjY0dlp6S3lmVHhpS09mc3lyaG1BSGx3eDFTeVI3Z3Z0c3c2SjZrWVk2UG5zWTU0SnZjNkpIR2FEQTNqUUMzUm9kRjJwU2o0?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPSGw4dVdfcVlXdWhkUkRNYWNSc0xjZWlucm9hQ2hFR3BmczQyUmFGTEd4UmZUY3lLekVmaXVfM2k4UmxMVWtsT2FCcHFfSGNuMDRMUjRJVXJHbXpTYUd3MU5aWVF0S25hejNMakZpZjQycS1yNTVwZjhWY0RXcGgtUjJrLWt5YklLWXQtS3hfb0V2VFY1eEZjMFFn?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxObzZBVDNaNjJqYkZVZmlHb1ZzQlVyOE5PV0ZEWUhBMmlfSmdaTDFhZnJDMjNrVkpxUHJGb3hkOElsMTBqYmVWTDhyZktiZ1o5TnhIOTFTYlA0bWtPUFBPUUt1VWdIQlliNXJBYzdqd1ViOTVkRGV1cVJfY25ubDAzdkExcWRpVGRQbjY0RUdmenQ3ZnI2VzFiYzUxenJaTnJ3SGhFOEVfQlZ3YkZEcTN6VXU2TUE3c04yVThoZEtvZ1ZnVmNVV1V0Y19RZnlEVHQtV3NLaTc1RzlhUU9GYUJaRHkyRQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
