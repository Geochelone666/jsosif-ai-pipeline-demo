# ISRG Intelligence Report

- ticker: **ISRG**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/ISRG/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ISRG/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T05:05:22.896705+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 0, 'ai': 3, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/ISRG** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 8 named publishers; 0 exact duplicates; 11 HTTPS source links; largest publisher share 18.18%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 436.0000 |
| Return 1D (%) | 0.9914 |
| Return 1W (%) | 7.0806 |
| Return 1M (%) | 4.7498 |
| Return YTD (%) | -23.0172 |
| Return 1Y (%) | -24.4812 |
| Annualized volatility (%) | 36.4812 |
| Beta vs SPY | 0.8497 |
| Max drawdown (%) | -43.9960 |
| Sharpe (rf=0) | -0.5885 |
| Downside deviation (rf=0, %) | 27.0755 |
| Sortino (rf=0) | -0.7930 |
| Historical VaR 95% (1D, %) | 3.3733 |
| Historical ES 95% (1D, %) | 5.1883 |
| Correlation vs SPY | 0.3689 |
| Tracking error vs SPY (%) | 33.9916 |
| P/E (trailing) | 52.72 |
| P/B | 9.45 |
| EV/EBITDA | 32.93 |
| Revenue growth (%) | 21.70 |
| Forward P/E (estimate) | 34.97 |
| Gross margin (%) | 66.64 |
| Operating margin (%) | 31.70 |
| Return on equity (%) | 17.93 |
| Free cash flow yield (%) | 2.27 |
| MA50 | 430.5088 |
| Close vs MA50 (%) | 1.2755 |
| MA200 | 419.2570 |
| Close vs MA200 (%) | 3.9935 |
| RSI (14, Wilder) | 57.9183 |
| MACD (12,26) | -0.6526 |
| MACD signal (9) | -3.9374 |
| MACD histogram | 3.2848 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ISRG': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 436.0000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.9914 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 7.0806 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 4.7498 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -23.0172 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -24.4812 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 36.4812 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 27.0755 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.7930 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3733 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.1883 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3689 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 33.9916 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.8497 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.9960 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.5885 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 34.9692 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 66.6420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.7020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 17.9320 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.2726 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 52.7207 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.9183 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.2848 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.2755 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 3.9935 -> Slightly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Intuitive Surgical (ISRG) Lands 24 Robot Order That Expands Its Newest Surgery Fleet
- Summary: ISRG secured 24 new robot orders, expanding its fleet and boosting sales prospects.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE1Gdlhyalp1OHNRLVFuUHBlV2JSWVJLZU92endNc1VMSjdWU2FTR0VhZFhSUzNUYWlCWG9WUlFZQlBxcC1zTU9sRVpGRGhMOGxOOFVSM2N3dlA?oc=5>

### ISRG Invests in AI and Digital Surgery: Can It Boost Revenues?
- Summary: Intuitive Surgical is investing in AI and digital surgery technologies to potentially increase revenue streams and enhance surgical precision.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOQlMteFBZTEYzS2JvUVExcUtBRkl0UzlncDVsVEtLTHNqRXQ3NDJ6eFhWS3doQXVUZFBVVk9CNE9ISDdXUUVQVzB2RlROWEd4R3l1S0ZwS0h1V2tsYVFuTHVHWTFQbzlVbnZzZHBXdEhNbENpb0xuM1ZnT0FfM3V6Y2NVZFh1N3U0OWlidFBBMXdlSUltVUtJY1hxRm9oZ0tTQ1dwSDhpR0dVOVRrMGVZZ2dMNlRrQQ?oc=5>

## RISKS

### Is Intuitive Surgical (ISRG) Fully Priced On AI Surgery Market Optimism?
- Summary: Questioning whether ISRG’s valuation fully reflects AI surgery market optimism.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxPenJTWVNEZWcxenE0Q3VTLU1uTEdpNE05Q3BqLXljQ1h5WmdBV2VtdXlaWV9QVGpDRnNrUjRuZ2wyUHdpaTNRQkpuOFc3WS1VRHhhWmRXLVM1T1BCOVNMUXdFN0M3Vk4zLTlvRFdBM1ZDVWg3S3BqNVZmcXQ1UGlnVXZvLTU0OXdWX21fa1lKNERPZnhqcGZQVkdYT0s4ZmVZdUpKWGlNRXBqQUVWYlZnLUFuRzd0dDJmUzZ0RjY3cmI1Tms4aFNvUzFmaUV5blBfWU9OYVJR?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ISRG** | **52.72** | **9.45** | **32.93** | **21.70** | **151,136,665,600.00 USD** | **-24.48** |
| MDT | 17.98 | 2.42 | 13.07 | 4.50 | 114,471,739,392.00 USD | -0.29 |
| SYK | 31.40 | 4.79 | 16.60 | 7.60 | 112,471,351,296.00 USD | -15.81 |
| BSX | 19.63 | 2.63 | 14.19 | 1.40 | 67,443,990,528.00 USD | -51.58 |

Peers fetched as_of: 2026-12-23; ISRG reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-23

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 3,048,700,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 522,800,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1035267/000103526726000071/isrg-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiWEFVX3lxTE1Gdlhyalp1OHNRLVFuUHBlV2JSWVJLZU92endNc1VMSjdWU2FTR0VhZFhSUzNUYWlCWG9WUlFZQlBxcC1zTU9sRVpGRGhMOGxOOFVSM2N3dlA?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOQlMteFBZTEYzS2JvUVExcUtBRkl0UzlncDVsVEtLTHNqRXQ3NDJ6eFhWS3doQXVUZFBVVk9CNE9ISDdXUUVQVzB2RlROWEd4R3l1S0ZwS0h1V2tsYVFuTHVHWTFQbzlVbnZzZHBXdEhNbENpb0xuM1ZnT0FfM3V6Y2NVZFh1N3U0OWlidFBBMXdlSUltVUtJY1hxRm9oZ0tTQ1dwSDhpR0dVOVRrMGVZZ2dMNlRrQQ?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxPenJTWVNEZWcxenE0Q3VTLU1uTEdpNE05Q3BqLXljQ1h5WmdBV2VtdXlaWV9QVGpDRnNrUjRuZ2wyUHdpaTNRQkpuOFc3WS1VRHhhWmRXLVM1T1BCOVNMUXdFN0M3Vk4zLTlvRFdBM1ZDVWg3S3BqNVZmcXQ1UGlnVXZvLTU0OXdWX21fa1lKNERPZnhqcGZQVkdYT0s4ZmVZdUpKWGlNRXBqQUVWYlZnLUFuRzd0dDJmUzZ0RjY3cmI1Tms4aFNvUzFmaUV5blBfWU9OYVJR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
