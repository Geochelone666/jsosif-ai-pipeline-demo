# PFE Intelligence Report

- ticker: **PFE**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/PFE/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PFE/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T05:57:47.068332+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 1, 'ai': 1, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/PFE** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 5 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 44.44%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 26.7200 |
| Return 1D (%) | 0.0374 |
| Return 1W (%) | 2.3363 |
| Return 1M (%) | -6.3114 |
| Return YTD (%) | 14.4957 |
| Return 1Y (%) | 13.6286 |
| Annualized volatility (%) | 21.6853 |
| Beta vs SPY | 0.1973 |
| Max drawdown (%) | -15.9717 |
| Sharpe (rf=0) | 0.7188 |
| Downside deviation (rf=0, %) | 14.7460 |
| Sortino (rf=0) | 1.0570 |
| Historical VaR 95% (1D, %) | 2.1033 |
| Historical ES 95% (1D, %) | 2.8763 |
| Correlation vs SPY | 0.1445 |
| Tracking error vs SPY (%) | 24.9589 |
| P/E (trailing) | 38.17 |
| P/B | 1.71 |
| EV/EBITDA | 8.09 |
| Revenue growth (%) | -0.40 |
| Forward P/E (estimate) | 9.28 |
| Gross margin (%) | 74.90 |
| Operating margin (%) | 29.07 |
| Return on equity (%) | 4.47 |
| Free cash flow yield (%) | 8.54 |
| MA50 | 28.4154 |
| Close vs MA50 (%) | -5.9665 |
| MA200 | 26.4742 |
| Close vs MA200 (%) | 0.9285 |
| RSI (14, Wilder) | 42.0419 |
| MACD (12,26) | -0.5924 |
| MACD signal (9) | -0.5493 |
| MACD histogram | -0.0431 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PFE': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 26.7200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.0374 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.3363 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.3114 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 14.4957 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 13.6286 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 21.6853 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.7460 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0570 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1033 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.8763 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1445 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.9589 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1973 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.9717 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7188 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.2801 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.8980 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 29.0660 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 4.4680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 8.5404 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 38.1714 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.0419 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0431 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -5.9665 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 0.9285 -> Slightly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Pfizer (PFE) On Its HitGen Deal And The Case For An Undervalued Pipeline
- Summary: Pfizer (PFE) On Its HitGen Deal And The Case For An Undervalued Pipeline
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPcXlHVGtBbEpJMWZDdFRWT3JmcENBX0N1Q3hFVm1zYkR0RFdQQTY5ZVI3TGprTkxTSjI1UnBUSmt5dUtZNi1BVm1wZzRKMlhsVWs5S2xkc3FMNVF5Zm5aU1A4elBuYm0yQnVPREIxNmkwcUQ1ZFVKVVFGV05MU0FLZ01Wd1gyVFpFTGhiUER4QXFBZw?oc=5>

### Pfizer (PFE) Stock Looks About Right Despite ELREXFIO Trial Progress
- Summary: Pfizer’s stock appears fairly priced amid ongoing ELREXFIO trial progress.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOY3FjUmVqZXdwck5ZS2szWk9fMGhDTVdRTGVteTM5QmNZSU91aUdsVGlkNnZvdVpSWW4zQm9ZMzk5c09ucnFodHFKVTJydWZUa09pN08yUVBpV002TGJ3anVTM2M5Z1l1MUJhZWt1UFdxY2VUUDJtRUM5bzFGN1RfaEZaREhybnRrcXc1N1FtZGdWREktUGMxekw1aw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PFE** | **38.17** | **1.71** | **8.09** | **-0.40** | **152,300,093,440.00 USD** | **13.63** |
| MRK | 139.62 | 7.59 | 13.06 | 4.70 | 340,746,272,768.00 USD | 32.96 |
| JNJ | 39.50 | 7.65 | 18.88 | 5.90 | 623,806,316,544.00 USD | 27.44 |
| LLY | 43.58 | 29.79 | 26.75 | 38.60 | 1,199,156,625,408.00 USD | 25.67 |

Peers fetched as_of: 2026-12-28; PFE reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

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
- Revenue (latest available single quarter): 16,583,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,242,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/78003/000007800326000127/pfe-20260927.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMikgFBVV95cUxPcXlHVGtBbEpJMWZDdFRWT3JmcENBX0N1Q3hFVm1zYkR0RFdQQTY5ZVI3TGprTkxTSjI1UnBUSmt5dUtZNi1BVm1wZzRKMlhsVWs5S2xkc3FMNVF5Zm5aU1A4elBuYm0yQnVPREIxNmkwcUQ1ZFVKVVFGV05MU0FLZ01Wd1gyVFpFTGhiUER4QXFBZw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOY3FjUmVqZXdwck5ZS2szWk9fMGhDTVdRTGVteTM5QmNZSU91aUdsVGlkNnZvdVpSWW4zQm9ZMzk5c09ucnFodHFKVTJydWZUa09pN08yUVBpV002TGJ3anVTM2M5Z1l1MUJhZWt1UFdxY2VUUDJtRUM5bzFGN1RfaEZaREhybnRrcXc1N1FtZGdWREktUGMxekw1aw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
