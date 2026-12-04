# ISRG Intelligence Report

- ticker: **ISRG**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/ISRG/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ISRG/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T13:03:44.783336+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 13, 'rule': 0, 'ai': 2, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/ISRG** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 13 unique headlines; 10 named publishers; 0 exact duplicates; 13 HTTPS source links; largest publisher share 15.38%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 419.0000 |
| Return 1D (%) | -0.3543 |
| Return 1W (%) | -1.9149 |
| Return 1M (%) | -4.9348 |
| Return YTD (%) | -26.0188 |
| Return 1Y (%) | -26.4538 |
| Annualized volatility (%) | 36.1303 |
| Beta vs SPY | 0.8647 |
| Max drawdown (%) | -43.9960 |
| Sharpe (rf=0) | -0.6713 |
| Downside deviation (rf=0, %) | 26.7231 |
| Sortino (rf=0) | -0.9076 |
| Historical VaR 95% (1D, %) | 3.3061 |
| Historical ES 95% (1D, %) | 5.1297 |
| Correlation vs SPY | 0.3593 |
| Tracking error vs SPY (%) | 33.7783 |
| P/E (trailing) | 51.66 |
| P/B | 9.08 |
| EV/EBITDA | 31.61 |
| Revenue growth (%) | 21.70 |
| Forward P/E (estimate) | 33.60 |
| Gross margin (%) | 66.64 |
| Operating margin (%) | 31.70 |
| Return on equity (%) | 17.93 |
| Free cash flow yield (%) | 2.36 |
| MA50 | 429.0410 |
| Close vs MA50 (%) | -2.3403 |
| MA200 | 424.9953 |
| Close vs MA200 (%) | -1.4107 |
| RSI (14, Wilder) | 45.5042 |
| MACD (12,26) | -3.6532 |
| MACD signal (9) | -1.8028 |
| MACD histogram | -1.8504 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ISRG': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 419.0000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3543 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.9149 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.9348 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -26.0188 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -26.4538 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 36.1303 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.7231 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.9076 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3061 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.1297 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3593 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 33.7783 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.8647 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.9960 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.6713 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 33.6019 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 66.6420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.7020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 17.9320 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3649 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 51.6646 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.5042 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.8504 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.3403 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.4107 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Intuitive Surgical (ISRG) Stock May Be 11% Undervalued Following AI Surgery Growth News
- Summary: ISRG stock may be undervalued due to AI surgery growth prospects.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPeUdWdnBxSk0wUWNMRzl3N29pNGFlTmtFOHhlM2phZFY5R3BHMmQxVG5HNWtYSVBZbVZQTE85cWw5N0RaVHctV0RCRjFYNVlZTjdpSU1jaWllUTJncG4tOTdiaDRockt5Q3o4UDNGdHFYRkhVdHVHWV80V1NaTFdMMHZSZTRPVHdjeEpjblJPdTVWT1FWSGtYN0w4WjhnSnM?oc=5>

## RISKS

### Intuitive Surgical (NASDAQ:ISRG) Faces New Questions on Market Leadership
- Summary: Questions arise about ISRG's market leadership, potentially impacting investor confidence.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxQTDl5RWo4bmV2UGNnczNBZnJDY2Z3UHhTeHBScDl0bENndFE2eGluby1qelZnbTNnX0dpSGtxS3BwODFwdi1GaktPcVFhTFluQTZnUTRySUtZVjg0QnowR1QzVWFSMGxfbHVEbkFRNTh6WTdBM0tiRkdjazBud3I3cVUxa0ViaW9xVHJnZkFMUXY4WnFzQnlic0d6b19GOVc4blhlR0VuQnhTWmFKdFpsQmNYdExma1E?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ISRG** | **51.66** | **9.08** | **31.61** | **21.70** | **145,243,717,632.00 USD** | **-26.45** |
| MDT | 18.02 | 2.37 | 13.03 | 4.50 | 114,017,984,512.00 USD | -5.80 |
| SYK | 33.40 | 5.09 | 17.52 | 7.60 | 119,403,732,992.00 USD | -13.34 |
| BSX | 18.61 | 2.49 | 13.56 | 1.40 | 63,921,770,496.00 USD | -55.26 |

Peers fetched as_of: 2026-12-03; ISRG reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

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
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 3,048,700,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 522,800,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1035267/000103526726000071/isrg-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinwFBVV95cUxPeUdWdnBxSk0wUWNMRzl3N29pNGFlTmtFOHhlM2phZFY5R3BHMmQxVG5HNWtYSVBZbVZQTE85cWw5N0RaVHctV0RCRjFYNVlZTjdpSU1jaWllUTJncG4tOTdiaDRockt5Q3o4UDNGdHFYRkhVdHVHWV80V1NaTFdMMHZSZTRPVHdjeEpjblJPdTVWT1FWSGtYN0w4WjhnSnM?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxQTDl5RWo4bmV2UGNnczNBZnJDY2Z3UHhTeHBScDl0bENndFE2eGluby1qelZnbTNnX0dpSGtxS3BwODFwdi1GaktPcVFhTFluQTZnUTRySUtZVjg0QnowR1QzVWFSMGxfbHVEbkFRNTh6WTdBM0tiRkdjazBud3I3cVUxa0ViaW9xVHJnZkFMUXY4WnFzQnlic0d6b19GOVc4blhlR0VuQnhTWmFKdFpsQmNYdExma1E?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
