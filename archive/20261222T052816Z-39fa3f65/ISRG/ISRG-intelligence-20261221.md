# ISRG Intelligence Report

- ticker: **ISRG**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/ISRG/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ISRG/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:34:35.259383+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 1, 'ai': 5, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/ISRG** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 9 named publishers; 1 exact duplicates; 12 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 429.9000 |
| Return 1D (%) | 2.9725 |
| Return 1W (%) | 4.7642 |
| Return 1M (%) | 7.7309 |
| Return YTD (%) | -24.0942 |
| Return 1Y (%) | -24.9044 |
| Annualized volatility (%) | 36.5362 |
| Beta vs SPY | 0.8486 |
| Max drawdown (%) | -43.9960 |
| Sharpe (rf=0) | -0.6409 |
| Downside deviation (rf=0, %) | 27.1331 |
| Sortino (rf=0) | -0.8630 |
| Historical VaR 95% (1D, %) | 3.3751 |
| Historical ES 95% (1D, %) | 5.1883 |
| Correlation vs SPY | 0.3682 |
| Tracking error vs SPY (%) | 34.0540 |
| P/E (trailing) | N/A |
| P/B | N/A |
| EV/EBITDA | N/A |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | N/A |
| Operating margin (%) | N/A |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | N/A |
| MA50 | 430.1484 |
| Close vs MA50 (%) | -0.0577 |
| MA200 | 419.8154 |
| Close vs MA200 (%) | 2.4021 |
| RSI (14, Wilder) | 55.2473 |
| MACD (12,26) | -3.8861 |
| MACD signal (9) | -5.3785 |
| MACD histogram | 1.4925 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ISRG': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 429.9000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.9725 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.7642 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 7.7309 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -24.0942 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -24.9044 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 36.5362 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 27.1331 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.8630 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3751 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.1883 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3682 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.0540 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.8486 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.9960 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.6409 -> Negative risk-adjusted return.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.2473 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.4925 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.0577 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.4021 -> Slightly above the moving-average trend level.

## TAILWINDS

### Intuitive Surgical stock rises amid sustained upward price move and buyer support
- Summary: Intuitive Surgical stock rises amid sustained upward price move and buyer support
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQNHpsdkkxYmFGYlZOX0Itb0NpQXZvTUo5THZKYUxjc2xyT2Y3UWJNMHdfSVFIckdkNE4tWkZTOGZPbEVIUVlOck14QnVENGMwdG5BWmdjZmJxZnpLaGlLaWRrM04yaGVvSUtmcGZ3M0JGYnczaXBQT1otU2FDSklmZUdzRy04a0FScHBndGVoMTBWa0dL?oc=5>

### Intuitive Surgical Shares Slid Even Though Sales Rose
- Summary: Shares fell despite sales growth, indicating market skepticism.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPZ2p1Mk5qUDY3R2FhTTh0YmMwdlFXR21lREdhNDRHZEVmRklTTWpIa2pNN2R5TzFrOUZRTDZTejd3aU8tc0t6ODBtSHlwdi1CZ3QtaldvdWNzVVRkNjd3XzBjWWhpd2c5dWZyanFFazBEMHZYMGIzcDMxaTVwbkttNTZRdkR5eEtUa1BvY1A3anUxdUFHbW9JN3pCV3RkZkdfVnc?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Intuitive Surgical (ISRG) Lands 24 Robot Order That Expands Its Newest Surgery Fleet
- Summary: ISRG secured 24 new robot orders, expanding its fleet and boosting sales prospects.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE1Gdlhyalp1OHNRLVFuUHBlV2JSWVJLZU92endNc1VMSjdWU2FTR0VhZFhSUzNUYWlCWG9WUlFZQlBxcC1zTU9sRVpGRGhMOGxOOFVSM2N3dlA?oc=5>

### ISRG Invests in AI and Digital Surgery: Can It Boost Revenues?
- Summary: ISRG invests in AI-driven digital surgery tools, aiming to enhance revenue streams and maintain market leadership.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPY0xYTHlhVzFrc216UGVwWUxnMlpWQUVVNEpPYl9pWm84RG5jTGNsLUc0anFNaW9rVm5IeVVmLTYyak9yNkJuZ2dMcFRQSk1mdzJxbzVpUWdQbkY0SlJ5M1EzbXVPb2RIUUFzcWk2aFVka05rMm1uLXBNNUtQRHMtbnFBa0hPWVItQ0VQTm5ZRkstSHM?oc=5>

### Intuitive Surgical (ISRG) Gets $80 Million Da Vinci 5 Backing From Major Customer
- Summary: A major customer commits $80M to ISRG’s Da Vinci 5, strengthening partnership and revenue prospects.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQYW5qdTB5dWcxNkF0VjJFWjFqcm1qN043TFIyQmxkWlNVeTJfRC1WNVFVNmphWlhRR2dFbHc5aDh2MDlhNUdlTEZ3aWY5U2kydVB3eDJwV3BvTUp1Zm1PSVVRSnlFVWc4dHBXZ1F0a21ZdExDMVRmUkNlZ3ozcDlTTWNpZFBWQmtSakJHWVRnUjY3M2pOWXFj?oc=5>

## RISKS

### Is Intuitive Surgical (ISRG) Fully Priced On AI Surgery Market Optimism?
- Summary: Questioning whether ISRG’s valuation fully reflects AI surgery market optimism.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxPenJTWVNEZWcxenE0Q3VTLU1uTEdpNE05Q3BqLXljQ1h5WmdBV2VtdXlaWV9QVGpDRnNrUjRuZ2wyUHdpaTNRQkpuOFc3WS1VRHhhWmRXLVM1T1BCOVNMUXdFN0M3Vk4zLTlvRFdBM1ZDVWg3S3BqNVZmcXQ1UGlnVXZvLTU0OXdWX21fa1lKNERPZnhqcGZQVkdYT0s4ZmVZdUpKWGlNRXBqQUVWYlZnLUFuRzd0dDJmUzZ0RjY3cmI1Tms4aFNvUzFmaUV5blBfWU9OYVJR?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ISRG** | **N/A** | **N/A** | **N/A** | **N/A** | **N/A unknown currency** | **-24.90** |
| MDT | N/A | N/A | N/A | N/A | N/A unknown currency | -2.90 |
| SYK | N/A | N/A | N/A | N/A | N/A unknown currency | -17.04 |
| BSX | N/A | N/A | N/A | N/A | N/A unknown currency | -52.37 |

Peers fetched as_of: 2026-12-21; ISRG reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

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

- https://news.google.com/rss/articles/CBMilAFBVV95cUxQNHpsdkkxYmFGYlZOX0Itb0NpQXZvTUo5THZKYUxjc2xyT2Y3UWJNMHdfSVFIckdkNE4tWkZTOGZPbEVIUVlOck14QnVENGMwdG5BWmdjZmJxZnpLaGlLaWRrM04yaGVvSUtmcGZ3M0JGYnczaXBQT1otU2FDSklmZUdzRy04a0FScHBndGVoMTBWa0dL?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPZ2p1Mk5qUDY3R2FhTTh0YmMwdlFXR21lREdhNDRHZEVmRklTTWpIa2pNN2R5TzFrOUZRTDZTejd3aU8tc0t6ODBtSHlwdi1CZ3QtaldvdWNzVVRkNjd3XzBjWWhpd2c5dWZyanFFazBEMHZYMGIzcDMxaTVwbkttNTZRdkR5eEtUa1BvY1A3anUxdUFHbW9JN3pCV3RkZkdfVnc?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE1Gdlhyalp1OHNRLVFuUHBlV2JSWVJLZU92endNc1VMSjdWU2FTR0VhZFhSUzNUYWlCWG9WUlFZQlBxcC1zTU9sRVpGRGhMOGxOOFVSM2N3dlA?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPY0xYTHlhVzFrc216UGVwWUxnMlpWQUVVNEpPYl9pWm84RG5jTGNsLUc0anFNaW9rVm5IeVVmLTYyak9yNkJuZ2dMcFRQSk1mdzJxbzVpUWdQbkY0SlJ5M1EzbXVPb2RIUUFzcWk2aFVka05rMm1uLXBNNUtQRHMtbnFBa0hPWVItQ0VQTm5ZRkstSHM?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOQlMteFBZTEYzS2JvUVExcUtBRkl0UzlncDVsVEtLTHNqRXQ3NDJ6eFhWS3doQXVUZFBVVk9CNE9ISDdXUUVQVzB2RlROWEd4R3l1S0ZwS0h1V2tsYVFuTHVHWTFQbzlVbnZzZHBXdEhNbENpb0xuM1ZnT0FfM3V6Y2NVZFh1N3U0OWlidFBBMXdlSUltVUtJY1hxRm9oZ0tTQ1dwSDhpR0dVOVRrMGVZZ2dMNlRrQQ?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQYW5qdTB5dWcxNkF0VjJFWjFqcm1qN043TFIyQmxkWlNVeTJfRC1WNVFVNmphWlhRR2dFbHc5aDh2MDlhNUdlTEZ3aWY5U2kydVB3eDJwV3BvTUp1Zm1PSVVRSnlFVWc4dHBXZ1F0a21ZdExDMVRmUkNlZ3ozcDlTTWNpZFBWQmtSakJHWVRnUjY3M2pOWXFj?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxPenJTWVNEZWcxenE0Q3VTLU1uTEdpNE05Q3BqLXljQ1h5WmdBV2VtdXlaWV9QVGpDRnNrUjRuZ2wyUHdpaTNRQkpuOFc3WS1VRHhhWmRXLVM1T1BCOVNMUXdFN0M3Vk4zLTlvRFdBM1ZDVWg3S3BqNVZmcXQ1UGlnVXZvLTU0OXdWX21fa1lKNERPZnhqcGZQVkdYT0s4ZmVZdUpKWGlNRXBqQUVWYlZnLUFuRzd0dDJmUzZ0RjY3cmI1Tms4aFNvUzFmaUV5blBfWU9OYVJR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
