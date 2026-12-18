# TD.TO Intelligence Report

- ticker: **TD.TO**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/TD.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TD.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T03:54:53.012751+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 5, 'rule': 0, 'ai': 2, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **1** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/TD.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 5 unique headlines; 4 named publishers; 0 exact duplicates; 5 HTTPS source links; largest publisher share 40.0%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 154.4100 |
| Return 1D (%) | 0.3901 |
| Return 1W (%) | -3.1426 |
| Return 1M (%) | -9.7440 |
| Return YTD (%) | 22.9652 |
| Return 1Y (%) | 26.4651 |
| Annualized volatility (%) | 18.7269 |
| Beta vs SPY | 0.6483 |
| Max drawdown (%) | -14.3352 |
| Sharpe (rf=0) | 1.3531 |
| Downside deviation (rf=0, %) | 13.5957 |
| Sortino (rf=0) | 1.8638 |
| Historical VaR 95% (1D, %) | 2.0592 |
| Historical ES 95% (1D, %) | 2.9093 |
| Correlation vs SPY | 0.5462 |
| Tracking error vs SPY (%) | 16.7616 |
| P/E (trailing) | 15.53 |
| P/B | 2.05 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 8.10 |
| Forward P/E (estimate) | 12.48 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 36.18 |
| Return on equity (%) | 13.53 |
| Free cash flow yield (%) | N/A |
| MA50 | 168.0032 |
| Close vs MA50 (%) | -8.0910 |
| MA200 | 158.1728 |
| Close vs MA200 (%) | -2.3789 |
| RSI (14, Wilder) | 31.6370 |
| MACD (12,26) | -4.1616 |
| MACD signal (9) | -3.4645 |
| MACD histogram | -0.6972 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TD.TO': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 154.4100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3901 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.1426 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -9.7440 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 22.9652 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 26.4651 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 18.7269 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.5957 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8638 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0592 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9093 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5462 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 16.7616 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.6483 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -14.3352 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3531 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.4800 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 36.1800 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 13.5270 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.5342 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 31.6370 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.6972 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -8.0910 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.3789 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### TD Bank to Redeem 3.06% Medium Term Notes due January 26, 2032...
- Summary: TD plans to redeem its 3.06% medium‑term notes due 2032, reducing debt maturity.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOOFllQkpuTkI5WVlvYm1OU0NvMy1ZUVZ4d2tjMGFKOWFRMGtzRWVJY3Zoalp0UHIzdmZCSGRmbVRBYVlwcVJiaVNYZERkS2N5NlFHNnNsLTBTZ2V3dTlmaVRFM3JGdHJPeXdyWFkxREpMNGVZblBwdXp2UHdBVTl2LXdQbGw0VG1JVUczVkJ4anp1bDJQNjNYY3p3?oc=5>

## RISKS

### TD: TD prices principal-at-risk notes tied to three US indices
- Summary: TD issues new principal‑at‑risk notes linked to US indices, adding structured debt to its portfolio.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQeF9VbWpneGZBdXFrSDFqR0hVcUltbU1KbEk4eXJSeDFxX2tNTDlhRWZTb2FjQnRfanh4XzltXzB1Y1dZWk91eXlJR0xfVUJJbDNBbDQzZlFqenhremFTMUdxV0cwcWR2N2NUaWVmU092a3FpS2cwWnR1SDJfSElMZnVmZlZUcUZfbnZQSWN1dw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TD.TO** | **15.53** | **2.05** | **N/A** | **8.10** | **250,638,991,360.00 CAD** | **26.47** |
| RY.TO | 16.25 | 2.66 | N/A | 7.00 | 354,524,758,016.00 CAD | 16.08 |
| BMO.TO | 16.57 | 1.71 | N/A | 4.30 | 145,209,671,680.00 CAD | 22.57 |
| BNS.TO | 13.94 | 1.58 | N/A | 6.30 | 137,286,451,200.00 CAD | 19.88 |

Peers fetched as_of: 2026-12-17; TD.TO reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-03
- Next expected earnings: 2027-02-25 (yfinance; expected dates may change)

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

- https://news.google.com/rss/articles/CBMimgFBVV95cUxOOFllQkpuTkI5WVlvYm1OU0NvMy1ZUVZ4d2tjMGFKOWFRMGtzRWVJY3Zoalp0UHIzdmZCSGRmbVRBYVlwcVJiaVNYZERkS2N5NlFHNnNsLTBTZ2V3dTlmaVRFM3JGdHJPeXdyWFkxREpMNGVZblBwdXp2UHdBVTl2LXdQbGw0VG1JVUczVkJ4anp1bDJQNjNYY3p3?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQeF9VbWpneGZBdXFrSDFqR0hVcUltbU1KbEk4eXJSeDFxX2tNTDlhRWZTb2FjQnRfanh4XzltXzB1Y1dZWk91eXlJR0xfVUJJbDNBbDQzZlFqenhremFTMUdxV0cwcWR2N2NUaWVmU092a3FpS2cwWnR1SDJfSElMZnVmZlZUcUZfbnZQSWN1dw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
