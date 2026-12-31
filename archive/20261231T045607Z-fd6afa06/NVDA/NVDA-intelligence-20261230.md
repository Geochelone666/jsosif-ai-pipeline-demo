# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T04:59:58.298187+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 0, 'ai': 5, 'unknown': 0, 'irrelevant': 18})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **1** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **5**; {'low_uncalibrated_model_confidence': 5}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 7 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 52.17%; oldest publication 2026-12-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 136.6700 |
| Return 1D (%) | -2.4552 |
| Return 1W (%) | -2.9401 |
| Return 1M (%) | -10.2665 |
| Return YTD (%) | -26.4296 |
| Return 1Y (%) | -26.8376 |
| Annualized volatility (%) | 55.0714 |
| Beta vs SPY | 2.4970 |
| Max drawdown (%) | -50.0876 |
| Sharpe (rf=0) | -0.3087 |
| Downside deviation (rf=0, %) | 34.2699 |
| Sortino (rf=0) | -0.4960 |
| Historical VaR 95% (1D, %) | 4.4975 |
| Historical ES 95% (1D, %) | 6.4650 |
| Correlation vs SPY | 0.7201 |
| Tracking error vs SPY (%) | 45.0056 |
| P/E (trailing) | 14.68 |
| P/B | 12.33 |
| EV/EBITDA | 13.33 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 8.21 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.36 |
| MA50 | 162.4408 |
| Close vs MA50 (%) | -15.8647 |
| MA200 | 196.9316 |
| Close vs MA200 (%) | -30.6003 |
| RSI (14, Wilder) | 43.8359 |
| MACD (12,26) | -5.6614 |
| MACD signal (9) | -8.6076 |
| MACD histogram | 2.9462 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 136.6700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.4552 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.9401 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -10.2665 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -26.4296 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -26.8376 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 55.0714 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.2699 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.4960 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4975 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.4650 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7201 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 45.0056 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4970 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.0876 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.3087 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.2130 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3578 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 14.6799 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 43.8359 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.9462 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -15.8647 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -30.6003 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### I'm Calling It: Nvidia Will Be a Very Different Stock After Jan. 3, 2027 for 1 Reason
- Summary: Speculation that NVDA’s stock will change post‑Jan 3, 2027 due to an unspecified factor.
- Date: 2026-12-30 | Impact: medium | Horizon: long | Confidence: 0.3
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQd29raTNBWXE1ZGh3SDZfUTBBUmFHZUNCQTRVWG9PVG9qSWVMSmNyLWZXSHViSE42VGJaT1Rwb1B0ZVFmazdqYlpJaWNoVFBjNjNQV04tc3RFVTJxeExhQWZNYjVwU1dfWXpSc3NDcnh1TDFaVHNNMFRlSkpCamY5WjcxeFZEVzJJTkVBOW8xSzF6d2hLNlQtSWVmRHQzWjg4TXdJNHRqYWpsTE0?oc=5>

### Nvidia (NVDA) Rose $39.52 a Share When Jensen Huang Returned as CEO, Then Gave Back $30.12
- Summary: Shares surged after CEO return, then declined after a $30.12 buyback announcement.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.4
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPUjQ0QXNIUzBpbnVLc0pwaEp3blowUGF0RmJCTEkwalJQb0RiOHk1cVNMSXNEZkxrWnhPVzBJVXRYZXp0UWM4UVA0UVNHMUc3NTM3N29INDc0NENERmlrWE1OdHp2ZE54dFJlTi01T2hCMWItalNrQl9FX2RLWTFWRTdtUDBoU09vdEV4T0JtU2U?oc=5>

### Jensen Huang Wants Nvidia to Get Paid for the Same AI Chip for Years. Here’s the Catch for NVDA Stock.
- Summary: CEO plans to monetize recurring AI chip sales, potentially affecting future earnings.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.35
- Sources: <https://news.google.com/rss/articles/CBMikgJBVV95cUxOZmI0cDlpN09BZnF1SF9iYWVvekN1dGdjV3ptVWV2QVVfc0pfYk5WQVBSNEhSLUNLLUJfY3FHcTcwci0zM09aSF9JVDVXSmNhbWE3VUtpVUp4b3ZiOWdxcFZVSHZMVGNfQkNNY1IxV0VJczlUekY0UU1Pd2FjNFJRcVZyNjJRZ0FiZWdPV0NlWk4tQ3d1QVY5WHU0OVhxczlwME5ZSW1GOXNPNWRGRjRqY3JBamJlSDdSdzFwTUxJLXhHMWJHdGJ4V3FoUF9KWWpib1VMenlHQnI0LUpneWVaNHRESVZmUFBETGg5aE5tb0M4ZkUwQ3kzbFZMNUg5S0JYM2pfX2k3YU5ERk43cWxLVU53?oc=5>

### Nvidia Stock Could Double Next Year. Here's Why I Still Wouldn't Buy It.
- Summary: Opinion that NVDA shares may double, but author advises against purchase.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.25
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPeFNodS01X1B5WU5QN3c0QkVUVzlZU3BiY1RZV1B5WnE0dlZRQndPZEtKeU1DSzZHWElUUWd4Y2Z3YXBGTjFvN0NaMF96WHNwM3hKTjREQjFENTRKUmVXWTdBOEpUMzYzY0NnejF3TDBBeWtabVlGZENEQjdXYkpoSThLRHNqTUs2dFFUeFRPSjNmNWhvOXUxaEFjRm13OV85OVE?oc=5>

### One Nvidia Supplier Just Made a Move That Could Boost NVDA Stock in 2027
- Summary: Supplier action may positively influence NVDA’s 2027 stock performance.
- Date: 2026-12-27 | Impact: medium | Horizon: long | Confidence: 0.3
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPUUc3V3F5dS14MFJtRk96SFZBVnYxYjN0ZVpLS1pkOXM2bjJwUXBzZHJURUxtVjRpR0kwV0oyRnlwVTBaQnR3X3Q3aGNTODlTTHNLdDJJRUFXckhDb1JKUGZySFlHaWtNeHNfVklEemlWSnY1aTlFV2N3NHFaSVIyU3FMMW10NkNGN2o2SVl4dS1nTW1jNVVTd1p3?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **14.68** | **12.33** | **13.33** | **103.20** | **3,280,079,945,728.00 USD** | **-26.84** |
| AMD | 101.08 | 11.34 | 69.04 | 44.70 | 782,928,773,120.00 USD | 119.68 |
| AVGO | 42.29 | 16.74 | 29.93 | 96.70 | 1,883,403,714,560.00 USD | 13.36 |
| INTC | N/A | 2.61 | 16.38 | 20.90 | 300,669,534,208.00 USD | 51.66 |

Peers fetched as_of: 2026-12-30; NVDA reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-09
- Revenue (latest available single quarter): 115,844,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- Net income (latest available single quarter): 65,287,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQd29raTNBWXE1ZGh3SDZfUTBBUmFHZUNCQTRVWG9PVG9qSWVMSmNyLWZXSHViSE42VGJaT1Rwb1B0ZVFmazdqYlpJaWNoVFBjNjNQV04tc3RFVTJxeExhQWZNYjVwU1dfWXpSc3NDcnh1TDFaVHNNMFRlSkpCamY5WjcxeFZEVzJJTkVBOW8xSzF6d2hLNlQtSWVmRHQzWjg4TXdJNHRqYWpsTE0?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOLVFvYzh1OHdhMjA5OE5NSDd5emFFdE5jS0g2UzNxeTNkQk9aV0twZXlFWXE5Z1dKckpoa2VReDlXRVhIMzZGTkQ5UWpOVUZLNGJFWDZ4SU5wcTAzQ1YwNGhsS0psMFltT2NsQnZsaTM5aVZTdHFKYThQVzBxQUxZMk1vdmZKczVOSDZMWndld0VjaEh2LTZuYnBlLTBfdw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPUjQ0QXNIUzBpbnVLc0pwaEp3blowUGF0RmJCTEkwalJQb0RiOHk1cVNMSXNEZkxrWnhPVzBJVXRYZXp0UWM4UVA0UVNHMUc3NTM3N29INDc0NENERmlrWE1OdHp2ZE54dFJlTi01T2hCMWItalNrQl9FX2RLWTFWRTdtUDBoU09vdEV4T0JtU2U?oc=5
- https://news.google.com/rss/articles/CBMikgJBVV95cUxOZmI0cDlpN09BZnF1SF9iYWVvekN1dGdjV3ptVWV2QVVfc0pfYk5WQVBSNEhSLUNLLUJfY3FHcTcwci0zM09aSF9JVDVXSmNhbWE3VUtpVUp4b3ZiOWdxcFZVSHZMVGNfQkNNY1IxV0VJczlUekY0UU1Pd2FjNFJRcVZyNjJRZ0FiZWdPV0NlWk4tQ3d1QVY5WHU0OVhxczlwME5ZSW1GOXNPNWRGRjRqY3JBamJlSDdSdzFwTUxJLXhHMWJHdGJ4V3FoUF9KWWpib1VMenlHQnI0LUpneWVaNHRESVZmUFBETGg5aE5tb0M4ZkUwQ3kzbFZMNUg5S0JYM2pfX2k3YU5ERk43cWxLVU53?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPeFNodS01X1B5WU5QN3c0QkVUVzlZU3BiY1RZV1B5WnE0dlZRQndPZEtKeU1DSzZHWElUUWd4Y2Z3YXBGTjFvN0NaMF96WHNwM3hKTjREQjFENTRKUmVXWTdBOEpUMzYzY0NnejF3TDBBeWtabVlGZENEQjdXYkpoSThLRHNqTUs2dFFUeFRPSjNmNWhvOXUxaEFjRm13OV85OVE?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNOWFVZlQ5d2YxYWdVUF9zRVphVE9yWngxQU1IaE1UdTk4dXJ5ZndYS2VMREJTaXg2RFlwdFJaNkkxUnFPelhRdE1PVUdDMjBaUWdSVEticEdZOGc2OTRqaVRHYmZtcHVQMzVoVkNieWhRQ1d5XzRCSU9OY0VYeGV5UGdldnpIa3V4OWlRQVRtUTFHMHlldzJCbzV5SQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPUUc3V3F5dS14MFJtRk96SFZBVnYxYjN0ZVpLS1pkOXM2bjJwUXBzZHJURUxtVjRpR0kwV0oyRnlwVTBaQnR3X3Q3aGNTODlTTHNLdDJJRUFXckhDb1JKUGZySFlHaWtNeHNfVklEemlWSnY1aTlFV2N3NHFaSVIyU3FMMW10NkNGN2o2SVl4dS1nTW1jNVVTd1p3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
