# NTR.TO Intelligence Report

- ticker: **NTR.TO**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/NTR.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NTR.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:49:28.549754+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 4, 'rule': 0, 'ai': 1, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/NTR.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 4 unique headlines; 3 named publishers; 0 exact duplicates; 4 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 96.5200 |
| Return 1D (%) | -1.2785 |
| Return 1W (%) | 0.1764 |
| Return 1M (%) | -4.3030 |
| Return YTD (%) | 16.6835 |
| Return 1Y (%) | 19.5724 |
| Annualized volatility (%) | 31.9098 |
| Beta vs SPY | -0.1577 |
| Max drawdown (%) | -24.3405 |
| Sharpe (rf=0) | 0.7801 |
| Downside deviation (rf=0, %) | 21.8315 |
| Sortino (rf=0) | 1.1402 |
| Historical VaR 95% (1D, %) | 3.0297 |
| Historical ES 95% (1D, %) | 4.3263 |
| Correlation vs SPY | -0.0746 |
| Tracking error vs SPY (%) | 36.6613 |
| P/E (trailing) | 15.18 |
| P/B | 1.27 |
| EV/EBITDA | 10.66 |
| Revenue growth (%) | 1.20 |
| Forward P/E (estimate) | 13.24 |
| Gross margin (%) | 31.60 |
| Operating margin (%) | 12.96 |
| Return on equity (%) | 8.76 |
| Free cash flow yield (%) | N/A |
| MA50 | 98.2042 |
| Close vs MA50 (%) | -1.7150 |
| MA200 | 97.8998 |
| Close vs MA200 (%) | -1.4094 |
| RSI (14, Wilder) | 46.6783 |
| MACD (12,26) | -0.3926 |
| MACD signal (9) | -0.6888 |
| MACD histogram | 0.2962 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NTR.TO': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 96.5200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.2785 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.1764 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.3030 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 16.6835 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 19.5724 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.9098 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.8315 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.1402 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0297 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.3263 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0746 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.6613 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1577 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -24.3405 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7801 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 13.2414 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 31.5980 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 12.9650 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.7560 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.1761 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.6783 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.2962 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.7150 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.4094 -> Slightly below the moving-average trend level.

## TAILWINDS

### Nutrien to Outline Three-Year Plan to Deliver $1 Billion in Free Cash Flow Growth and Higher Shareholder Returns at Investor Day
- Summary: Nutrien announced a three‑year plan targeting $1B free cash flow growth and increased shareholder returns, presented at its Investor Day.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwJBVV95cUxQbFc4ZkFvMm9GVWptQURPaFJNT1F3RWdobjd5dHBFWWJxNC03OFlRbWM1UTU0Qm4yblRJQmc2Q3NMZWVTd2lHVkhGeWV1cF90dmMxcjNhVG1OMEZWX09KcHpBLTVSRUxBRUhiV0hnQ2tMQTNYWWpURnhONmlhWTg2MDZFN2pEbWZLUkJtQ21NcFRtcS1UNWVyR1dGUWJEbVpvZ0pralc5MVRDTUVFLWdMLWNfRmxhbDBwQkVGTUdRVXIzUXdMZkhWaVRZWWU3cEF1TndxVGxWV2g3SEZCYS1kb1I2Vi1Gai1tdWFvYUNMWXlYeTlXa2NyWTBzUHlpMDNjb0ZEVDlOQmhXYVk?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NTR.TO** | **15.18** | **1.27** | **10.66** | **1.20** | **45,763,092,480.00 CAD** | **19.57** |
| MOS | N/A | 0.59 | 10.33 | -10.20 | 6,615,574,528.00 USD | -8.53 |
| CF | 8.30 | 3.06 | 5.36 | 12.10 | 17,226,512,384.00 USD | 54.16 |
| IPI | 38.59 | 0.79 | 3.86 | -1.30 | 412,561,184.00 USD | 21.97 |

Peers fetched as_of: 2026-12-07; NTR.TO reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-17 (yfinance; expected dates may change)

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

- https://news.google.com/rss/articles/CBMiiwJBVV95cUxQbFc4ZkFvMm9GVWptQURPaFJNT1F3RWdobjd5dHBFWWJxNC03OFlRbWM1UTU0Qm4yblRJQmc2Q3NMZWVTd2lHVkhGeWV1cF90dmMxcjNhVG1OMEZWX09KcHpBLTVSRUxBRUhiV0hnQ2tMQTNYWWpURnhONmlhWTg2MDZFN2pEbWZLUkJtQ21NcFRtcS1UNWVyR1dGUWJEbVpvZ0pralc5MVRDTUVFLWdMLWNfRmxhbDBwQkVGTUdRVXIzUXdMZkhWaVRZWWU3cEF1TndxVGxWV2g3SEZCYS1kb1I2Vi1Gai1tdWFvYUNMWXlYeTlXa2NyWTBzUHlpMDNjb0ZEVDlOQmhXYVk?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
