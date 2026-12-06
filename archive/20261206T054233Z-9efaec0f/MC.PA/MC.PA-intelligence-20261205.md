# MC.PA Intelligence Report

- ticker: **MC.PA**
- Report as_of: **2026-12-05**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/MC.PA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MC.PA/key-statistics/
- AI analysis snapshot as_of: **2026-12-05**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-06T05:56:32.788361+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 6, 'rule': 0, 'ai': 3, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261205T055441Z-f4bf76bd/MC.PA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 6 unique headlines; 3 named publishers; 0 exact duplicates; 6 HTTPS source links; largest publisher share 66.67%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 396.6500 |
| Return 1D (%) | -0.5391 |
| Return 1W (%) | 0.3218 |
| Return 1M (%) | -3.3657 |
| Return YTD (%) | -36.6203 |
| Return 1Y (%) | -35.4290 |
| Annualized volatility (%) | 27.3657 |
| Beta vs SPY | 0.4448 |
| Max drawdown (%) | -41.0025 |
| Sharpe (rf=0) | -1.4415 |
| Downside deviation (rf=0, %) | 20.7193 |
| Sortino (rf=0) | -1.9039 |
| Historical VaR 95% (1D, %) | 2.7546 |
| Historical ES 95% (1D, %) | 3.9949 |
| Correlation vs SPY | 0.2480 |
| Tracking error vs SPY (%) | 27.6767 |
| P/E (trailing) | 17.98 |
| P/B | 2.87 |
| EV/EBITDA | 11.08 |
| Revenue growth (%) | -2.90 |
| Forward P/E (estimate) | 16.75 |
| Gross margin (%) | 66.36 |
| Operating margin (%) | 21.82 |
| Return on equity (%) | 16.59 |
| Free cash flow yield (%) | 5.93 |
| MA50 | 387.9789 |
| Close vs MA50 (%) | 2.2349 |
| MA200 | 443.3808 |
| Close vs MA200 (%) | -10.5396 |
| RSI (14, Wilder) | 53.4687 |
| MACD (12,26) | 1.2115 |
| MACD signal (9) | 0.2463 |
| MACD histogram | 0.9652 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MC.PA': 301, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 396.6500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.5391 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.3218 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.3657 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -36.6203 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -35.4290 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 27.3657 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 20.7193 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.9039 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.7546 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9949 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2480 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 27.6767 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4448 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -41.0025 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -1.4415 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.7494 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 66.3650 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 21.8230 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 16.5860 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.9284 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.9805 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.4687 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.9652 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.2349 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -10.5396 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Does Louis Vuitton CEO Change The Bull Case For LVMH (ENXTPA:MC)?
- Summary: Questioning whether a CEO change will alter LVMH's bullish outlook.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOc3E0Q3pIVG43cFBuMU5EWlZEWWVMdWM1aXE4ZkhWUXBxbjh4TDM3N1UwYXp0S2JoazN3cU92MU1abU9xNFJFY3BBWG44TGV5MHpSbjczRUpoN2tjQm1ndG1UMDFVNjc3Z3RBMXFiWG80bEU0UlNXTFhRQ1pNTFVodXlOX0VXMWNkS2RYN091NGlHcEkzV0RyQk9n?oc=5>

### LVMH (ENXTPA:MC) Could Be 25% Below Fair Value Following CEO Shake Up
- Summary: CEO shake-up may push LVMH 25% below fair value.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxOUFpieXN3RjhBWDBNNWVtMGhwZWwxSWlMQ2lENGNlam10X1FIX211LUhfbEZoeHYtaUpuS2M3S3dpbXZkcHd1Z3BBbk5lMlhLc3ZRSUhQT1lqRFNTYzRXdnNOVmg5ZE5nNGlqUWp1SjJBRC0xaUVBT0g5YU5mNmhWbXMtNHozdm16VE5mVTIwSkEyUQ?oc=5>

### LVMH (ENXTPA:MC) Names Gonzague De Pirey To Lead AI And Digital Shift
- Summary: New AI and digital leader appointed at LVMH.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPaXpEazVwY0ZCeWNYN0NqN3dfX1dmcVd1T2FiVEREdkJya2g2NjJsckp3NUlXQ2gzSHVfckZoUVpxSzdxYkh0OGFIZHJGUWNkLWR5c2R3Nm5rVXZYM0d5NGR0MUVOd01oUjlPZzhiTUFhTFBaSFNMVFlVN3Z5dkEyWmpORjYzVWE0aWNsZG12dnlXYk91WndjMw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MC.PA** | **17.98** | **2.87** | **11.08** | **-2.90** | **194,608,463,872.00 EUR** | **-35.43** |
| RMS.PA | 30.26 | 7.16 | 17.89 | 1.60 | 136,088,485,888.00 EUR | -38.04 |
| CFR.SW | 26.87 | 4.81 | 16.50 | 15.70 | 104,124,227,584.00 CHF | 4.97 |
| KER.PA | N/A | 1.49 | 12.67 | -2.90 | 21,583,652,864.00 EUR | -39.51 |

Peers fetched as_of: 2026-12-05; MC.PA reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: N/A
- Next expected earnings: 2027-01-26 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-05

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

- https://news.google.com/rss/articles/CBMimgFBVV95cUxOc3E0Q3pIVG43cFBuMU5EWlZEWWVMdWM1aXE4ZkhWUXBxbjh4TDM3N1UwYXp0S2JoazN3cU92MU1abU9xNFJFY3BBWG44TGV5MHpSbjczRUpoN2tjQm1ndG1UMDFVNjc3Z3RBMXFiWG80bEU0UlNXTFhRQ1pNTFVodXlOX0VXMWNkS2RYN091NGlHcEkzV0RyQk9n?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxOUFpieXN3RjhBWDBNNWVtMGhwZWwxSWlMQ2lENGNlam10X1FIX211LUhfbEZoeHYtaUpuS2M3S3dpbXZkcHd1Z3BBbk5lMlhLc3ZRSUhQT1lqRFNTYzRXdnNOVmg5ZE5nNGlqUWp1SjJBRC0xaUVBT0g5YU5mNmhWbXMtNHozdm16VE5mVTIwSkEyUQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPaXpEazVwY0ZCeWNYN0NqN3dfX1dmcVd1T2FiVEREdkJya2g2NjJsckp3NUlXQ2gzSHVfckZoUVpxSzdxYkh0OGFIZHJGUWNkLWR5c2R3Nm5rVXZYM0d5NGR0MUVOd01oUjlPZzhiTUFhTFBaSFNMVFlVN3Z5dkEyWmpORjYzVWE0aWNsZG12dnlXYk91WndjMw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
