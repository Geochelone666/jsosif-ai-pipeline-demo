# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:18:02.503602+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 2, 'ai': 1, 'unknown': 20, 'irrelevant': 1})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 13 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 137.7700 |
| Return 1D (%) | 11.7537 |
| Return 1W (%) | 9.7157 |
| Return 1M (%) | -11.2375 |
| Return YTD (%) | -25.8375 |
| Return 1Y (%) | -19.0868 |
| Annualized volatility (%) | 54.8825 |
| Beta vs SPY | 2.5043 |
| Max drawdown (%) | -50.0876 |
| Sharpe (rf=0) | -0.1276 |
| Downside deviation (rf=0, %) | 33.8718 |
| Sortino (rf=0) | -0.2067 |
| Historical VaR 95% (1D, %) | 4.4086 |
| Historical ES 95% (1D, %) | 6.4509 |
| Correlation vs SPY | 0.7208 |
| Tracking error vs SPY (%) | 44.8527 |
| P/E (trailing) | 13.25 |
| P/B | 12.43 |
| EV/EBITDA | 13.44 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 8.29 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.34 |
| MA50 | 175.6937 |
| Close vs MA50 (%) | -21.5851 |
| MA200 | 198.6149 |
| Close vs MA200 (%) | -30.6346 |
| RSI (14, Wilder) | 43.8969 |
| MACD (12,26) | -13.6549 |
| MACD signal (9) | -14.7595 |
| MACD histogram | 1.1046 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 137.7700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 11.7537 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 9.7157 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -11.2375 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -25.8375 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -19.0868 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 54.8825 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.8718 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.2067 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4086 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.4509 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7208 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 44.8527 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.5043 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.0876 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1276 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.2882 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3390 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.2471 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 43.8969 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.1046 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -21.5851 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -30.6346 -> Clearly below the moving-average trend level.

## TAILWINDS

### Nvidia stock jumps nearly 12% on cloud business model report as AI trade rally reignites
- Summary: Nvidia stock jumps nearly 12% on cloud business model report as AI trade rally reignites
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNZkRwcE5LRWRpRkdPYm5WaTB1eFpzbm5VTWljV0x1N29heVVTcnBxdm5leXFqbDI0eThkSkVJWnpEdnVQb1hPOGhycEtFTV9hYU5EVUJOdWhQZnRFeUlPM3VJTmFzTkw3aDJRVF9ObFhEdlhpMXJ1MXlUbFhrSFNqZHNTSEZFVXNyMENmb0h2TUgyeFloMGF4VHB1M0ZWWmE3WFpOa1cycnZqaG9PWDRtdVN0NkNTdWJkZmxJZVBpb3hxZw?oc=5>

### Nvidia shares jump as Lutnick defends China chip controls
- Summary: Nvidia shares jump as Lutnick defends China chip controls
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxONmJLemlPaE03SzVpaGVvSWNBaGZ3SDZ4MXZMa09fc2pjVW9FZ292WGl5aEZlQ3hQNHVOSTB6REdoNUl3MGIwMFNXN2diZG16eFM0WHdMV3ZMWGhMd3FydU9VWTJlR3VUTVA1SVhHSmVfOHRCYWJyRUloWHgwdE5ZSkQ1T0NhRk16RzgtZEJvNlhaZFpzYmlWM0RkcXZzOFE2N2dBb2xfSVQ?oc=5>

### History favors Nvidia bulls: The stock's past 50% drops all ended in recovery
- Summary: Past 50% drops ended in recovery, suggesting bullish trend.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxORk1FZm5WbmdkWGRaUnk0Y2dzSFpUMVBrOWZ4d0c5S3dNdUZ5X3Z3enFHRkZJek5xSno3WUhkaEFYVTVoazhveVRLbGVkdmFNSUtCRjE3STdmUjZ1VDNQZWJhcXpVTkVPcjRKcF9FeHphZUlKMXpxUGZaZG50M3pCdUo4bEpSZlFmSWFqR1lQcm1wRWFKaC1nNFFhODhxdkNKeU1LY0Z5OU9pRlRDbi1tYjhvbjZtaGhHVlNOdjFERV9ZU19KN3MxMDg2dkltSXRFN1RpUQ?oc=5>

## HEADWINDS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## CATALYSTS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## RISKS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **13.25** | **12.43** | **13.44** | **103.20** | **3,306,480,205,824.00 USD** | **-19.09** |
| AMD | 108.37 | 12.16 | 74.06 | 44.70 | 839,416,152,064.00 USD | 156.01 |
| AVGO | 41.57 | 16.53 | 29.55 | 96.70 | 1,857,180,663,808.00 USD | 20.22 |
| INTC | N/A | 2.71 | 16.94 | 20.90 | 311,405,838,336.00 USD | 62.52 |

Peers fetched as_of: 2026-12-17; NVDA reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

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

- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNZkRwcE5LRWRpRkdPYm5WaTB1eFpzbm5VTWljV0x1N29heVVTcnBxdm5leXFqbDI0eThkSkVJWnpEdnVQb1hPOGhycEtFTV9hYU5EVUJOdWhQZnRFeUlPM3VJTmFzTkw3aDJRVF9ObFhEdlhpMXJ1MXlUbFhrSFNqZHNTSEZFVXNyMENmb0h2TUgyeFloMGF4VHB1M0ZWWmE3WFpOa1cycnZqaG9PWDRtdVN0NkNTdWJkZmxJZVBpb3hxZw?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxONmJLemlPaE03SzVpaGVvSWNBaGZ3SDZ4MXZMa09fc2pjVW9FZ292WGl5aEZlQ3hQNHVOSTB6REdoNUl3MGIwMFNXN2diZG16eFM0WHdMV3ZMWGhMd3FydU9VWTJlR3VUTVA1SVhHSmVfOHRCYWJyRUloWHgwdE5ZSkQ1T0NhRk16RzgtZEJvNlhaZFpzYmlWM0RkcXZzOFE2N2dBb2xfSVQ?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxORk1FZm5WbmdkWGRaUnk0Y2dzSFpUMVBrOWZ4d0c5S3dNdUZ5X3Z3enFHRkZJek5xSno3WUhkaEFYVTVoazhveVRLbGVkdmFNSUtCRjE3STdmUjZ1VDNQZWJhcXpVTkVPcjRKcF9FeHphZUlKMXpxUGZaZG50M3pCdUo4bEpSZlFmSWFqR1lQcm1wRWFKaC1nNFFhODhxdkNKeU1LY0Z5OU9pRlRDbi1tYjhvbjZtaGhHVlNOdjFERV9ZU19KN3MxMDg2dkltSXRFN1RpUQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
