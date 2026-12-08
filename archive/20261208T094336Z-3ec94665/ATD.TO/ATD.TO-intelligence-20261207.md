# ATD.TO Intelligence Report

- ticker: **ATD.TO**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/ATD.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ATD.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:59:37.705872+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 8, 'rule': 0, 'ai': 4, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/ATD.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 8 unique headlines; 4 named publishers; 0 exact duplicates; 8 HTTPS source links; largest publisher share 37.5%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 84.8800 |
| Return 1D (%) | -0.2351 |
| Return 1W (%) | 1.0169 |
| Return 1M (%) | 2.3039 |
| Return YTD (%) | 14.4320 |
| Return 1Y (%) | 15.6508 |
| Annualized volatility (%) | 25.9185 |
| Beta vs SPY | 0.0778 |
| Max drawdown (%) | -17.5708 |
| Sharpe (rf=0) | 0.7598 |
| Downside deviation (rf=0, %) | 15.3617 |
| Sortino (rf=0) | 1.2819 |
| Historical VaR 95% (1D, %) | 2.2758 |
| Historical ES 95% (1D, %) | 2.9356 |
| Correlation vs SPY | 0.0455 |
| Tracking error vs SPY (%) | 29.6032 |
| P/E (trailing) | 17.91 |
| P/B | 3.24 |
| EV/EBITDA | 13.89 |
| Revenue growth (%) | 26.20 |
| Forward P/E (estimate) | 17.08 |
| Gross margin (%) | 17.38 |
| Operating margin (%) | 5.60 |
| Return on equity (%) | 19.24 |
| Free cash flow yield (%) | N/A |
| MA50 | 81.7690 |
| Close vs MA50 (%) | 3.8046 |
| MA200 | 82.4385 |
| Close vs MA200 (%) | 2.9616 |
| RSI (14, Wilder) | 55.8946 |
| MACD (12,26) | 0.7315 |
| MACD signal (9) | 0.7037 |
| MACD histogram | 0.0278 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ATD.TO': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 84.8800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2351 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.0169 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.3039 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 14.4320 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 15.6508 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.9185 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 15.3617 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2819 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2758 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9356 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0455 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.6032 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.0778 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.5708 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7598 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.0824 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 17.3810 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 5.6040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 19.2410 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.9072 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.8946 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0278 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.8046 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.9616 -> Slightly above the moving-average trend level.

## TAILWINDS

### Alimentation Couche Tard (TSX:ATD) Lifts Dividend As It Releases Second Quarter Earnings
- Summary: ATD.TO raised its dividend following Q2 earnings release, signaling stronger financial performance.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOM0phdTY3Ml94NEZTRWRFeExCX2J6YUc2X193RkM2bnBYcjZmc2NKT1hMX3FtRDBVSUFaQzk5MXJnNTdZX0NDblJzdXJobGNZWC13S0lqWGYxVDBMVzZEcDB5YUprRFlxajVmVnY5dzBoQUYxOGZTTDQ5NmJ1SGtudVZLaGJRRDZoQUVOMEtBZ09wNUJjeUI3OWF1ejdWdw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Alimentation Couche Tard (TSX:ATD) Stock May Be Below Fair Value On Acquisition Talks
- Summary: Market analysts suggest ATD may be undervalued amid acquisition discussions.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQMEFpOXlRUXZEZkJTVDc3OHBjcnByR290VE00VG1sRTNJeFQwazh2cEhYNW9zVW5UcHBkMjQ0dXNSeEp2SktHbWxJWmlrVHVYM29BTUJVLUdoTHk2Y1c2eG1iU3cyRERFX3JzWGRkTWZRVzgyeUt6UUlkenN4VmVHSDZrWmtvbWZRU0V0dC1BYXdhY3UyaTBpSm5rRGtlUQ?oc=5>

### Alimentation Couche Tard (TSX:ATD) Could Be 50% Undervalued As Deal Talks Stir Debate
- Summary: ATD potentially undervalued by 50% during ongoing deal talks.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQQlRsSmdiUTBjNDFaLXJlVWw2VTJUeUlpY3d3UWxhelJCMVlqaG1nVFI2RWRGdjBROTFud2Z3UzllR3dCSnBGOThHVkxnR2hBbHFNSkdhWGhsVlVFZXhRNEYxMlM4elI1V1gwNzhwbFhKRkNmdVhYVHhZenhNTi1BdlIzdERXV3UzMmpCM0VPYTV5ZjdTRnBKSjNtbF9lZw?oc=5>

### Alimentation Couche-Tard Inc. (ATD.TO) Stock Price, News, Quote & History
- Summary: Provides current stock price and historical data for Alimentation Couche‑Tard. No specific corporate event is disclosed.
- Date: 2026-12-06 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiVEFVX3lxTE4ybmxsQ0F2eTh4a2x0c1g4WWs1RE40RktzQ2dIS0xyZ2dLUlRGcWtDS0hBRlJJS19SWjgwMUhKa2tydWZYTXJLdktLLWg2Ykp5NHNvcQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ATD.TO** | **17.91** | **3.24** | **13.89** | **26.20** | **77,917,069,312.00 CAD** | **15.65** |
| CASY | 34.04 | 6.49 | 18.49 | 24.30 | 26,557,728,768.00 USD | 27.15 |
| MUSA | 14.26 | 11.56 | 9.17 | 39.30 | 9,178,827,776.00 USD | 29.82 |
| SUN | 10.91 | 1.26 | 6.93 | 198.90 | 12,226,180,096.00 USD | 26.73 |

Peers fetched as_of: 2026-12-07; ATD.TO reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-24
- Next expected earnings: 2027-03-16 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMingFBVV95cUxOM0phdTY3Ml94NEZTRWRFeExCX2J6YUc2X193RkM2bnBYcjZmc2NKT1hMX3FtRDBVSUFaQzk5MXJnNTdZX0NDblJzdXJobGNZWC13S0lqWGYxVDBMVzZEcDB5YUprRFlxajVmVnY5dzBoQUYxOGZTTDQ5NmJ1SGtudVZLaGJRRDZoQUVOMEtBZ09wNUJjeUI3OWF1ejdWdw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQMEFpOXlRUXZEZkJTVDc3OHBjcnByR290VE00VG1sRTNJeFQwazh2cEhYNW9zVW5UcHBkMjQ0dXNSeEp2SktHbWxJWmlrVHVYM29BTUJVLUdoTHk2Y1c2eG1iU3cyRERFX3JzWGRkTWZRVzgyeUt6UUlkenN4VmVHSDZrWmtvbWZRU0V0dC1BYXdhY3UyaTBpSm5rRGtlUQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQQlRsSmdiUTBjNDFaLXJlVWw2VTJUeUlpY3d3UWxhelJCMVlqaG1nVFI2RWRGdjBROTFud2Z3UzllR3dCSnBGOThHVkxnR2hBbHFNSkdhWGhsVlVFZXhRNEYxMlM4elI1V1gwNzhwbFhKRkNmdVhYVHhZenhNTi1BdlIzdERXV3UzMmpCM0VPYTV5ZjdTRnBKSjNtbF9lZw?oc=5
- https://news.google.com/rss/articles/CBMiVEFVX3lxTE4ybmxsQ0F2eTh4a2x0c1g4WWs1RE40RktzQ2dIS0xyZ2dLUlRGcWtDS0hBRlJJS19SWjgwMUhKa2tydWZYTXJLdktLLWg2Ykp5NHNvcQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
