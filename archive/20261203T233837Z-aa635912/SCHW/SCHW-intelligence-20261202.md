# SCHW Intelligence Report

- ticker: **SCHW**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/SCHW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SCHW/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:42:46.204199+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 1, 'ai': 4, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/SCHW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 7 named publishers; 0 exact duplicates; 7 HTTPS source links; largest publisher share 14.29%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 92.3600 |
| Return 1D (%) | -1.2193 |
| Return 1W (%) | -1.1664 |
| Return 1M (%) | 4.4791 |
| Return YTD (%) | -6.3135 |
| Return 1Y (%) | 1.6642 |
| Annualized volatility (%) | 25.8714 |
| Beta vs SPY | 0.4176 |
| Max drawdown (%) | -22.5253 |
| Sharpe (rf=0) | 0.1942 |
| Downside deviation (rf=0, %) | 19.4684 |
| Sortino (rf=0) | 0.2581 |
| Historical VaR 95% (1D, %) | 2.5277 |
| Historical ES 95% (1D, %) | 3.9438 |
| Correlation vs SPY | 0.2424 |
| Tracking error vs SPY (%) | 26.5801 |
| P/E (trailing) | 15.48 |
| P/B | 3.45 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 16.90 |
| Forward P/E (estimate) | 11.61 |
| Gross margin (%) | 97.51 |
| Operating margin (%) | 51.11 |
| Return on equity (%) | 21.11 |
| Free cash flow yield (%) | N/A |
| MA50 | 93.3428 |
| Close vs MA50 (%) | -1.0529 |
| MA200 | 95.9582 |
| Close vs MA200 (%) | -3.7498 |
| RSI (14, Wilder) | 48.0797 |
| MACD (12,26) | 0.0178 |
| MACD signal (9) | -0.2858 |
| MACD histogram | 0.3036 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SCHW': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 92.3600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.2193 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.1664 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 4.4791 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -6.3135 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 1.6642 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.8714 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.4684 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2581 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5277 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9438 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2424 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.5801 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4176 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -22.5253 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1942 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.6116 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.5060 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 51.1070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 21.1130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.4752 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.0797 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3036 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.0529 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -3.7498 -> Slightly below the moving-average trend level.

## TAILWINDS

### Is Charles Schwab Corporation Stock Underperforming the Nasdaq?
- Summary: Schwab’s stock performance compared to Nasdaq, indicating potential underperformance.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOallFVVRqcE8tS1dpYk4wOVNiWGNPUzNPYTNxOGtzQnppckZPZ0JhUUY3d0FQQ1FIZFg4dTZSMW9ZdHZ2MjJ0SE9JX1VkeGJMRjczZ19XVG5sckk4QTk1Mk1QbEgwcHJlUXZIM1BIMndabkwwTVpjclRqRXBRNTNQRFNZMXE0WmZVTTlUVm1DNzM0QmFnV1dOUzcwbk9LTXROOFdSU2p3Vlkzdw?oc=5>

## HEADWINDS

### Charles Schwab (NYSE:SCHW) Stock Price Crosses Below 50-Day Moving Average - Should You Sell?
- Summary: Technical indicator suggests potential downside.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxOaUlVUkpRVDhGcF9TSGZJYTlaVlhrTzNuWFRnTEk0b01xRTJObUJNX2czc1RGX1JlRXdHUEtJb21mNUhPTTdyaHE4Zy1aQlBDOXJFSl9aQ24tYV9mZjc5eEw3RmlnNWhMd201R2JvZ2lWakxoQUVCcUlfTDB0ZGxtNjJZZTBlUHRNbnc2VFFYTzcxRFY2dmdIVTNVWVlDUEotUGJ6dFBVZDMzaWZZcGRleHRSOUlmd0lxUjZ1ZkNEb1BnbHRfNDJrT1lMV3VKMUNCaTNabUJNR3RSWTBoMGg3b0pn?oc=5>

## CATALYSTS

### Charles Schwab (SCHW) Unveils New AI Assistants For Retail Traders
- Summary: Charles Schwab (SCHW) Unveils New AI Assistants For Retail Traders
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPUXVLdTRDaDh6RWtZeDA5Tk9kS3pfZzJTb2dUb3hyd1Zua2MxenFmUzdncTdvTGtEUWtENlR2eENvQ0FodzFWZUtnWkZzSTluWE1SYWxuRk9hWmZrMEY5REIzdFZ4SDhuLXJ1MEZfVGdFdjJ3Y1lOckxRRVN4ZklqQ3dvTlV6eG12THNnLVhWWlRiTU1lSW5McGR3?oc=5>

### Charles Schwab Is Down More Than 10% Since Early August, and $1,000 From Five Years Ago Is Worth Roughly $1,200
- Summary: Schwab shares fell 10% since August, affecting long-term value.
- Date: 2026-11-25 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxQS29MY3puUDEwb0dMajNaVEE1M3hmMVgzMktKcXYzemc2ZmFkUktyZDZpcURnOXRNeG1mUlAxdDlxWmhtbzhNdUstMkw0VVZVbVByNlVGVl9CbG4zUW5PaFFmb1o2YlNLX1drU1J0Nzh0Wk1ndHpGclIzekhUd1l3QVVqUHpPdHdNNUdBcHEyell5NC1PLVcyX2Z3WWx5NU1zckFSTmtNa2RkOGEzeDVHWGFkNDhqeWFWemRjMk50LWFxVmFaU3VLeS0xNUc2MGtTZFV6djZwQXhYeGFYdHJERHNmRQ?oc=5>

## RISKS

### Charles Schwab (SCHW) won’t receive proceeds from any market-making sales by its broker-dealers.
- Summary: Schwab will not earn proceeds from broker‑dealer market‑making sales, limiting revenue streams.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNVnJiQTlMVVNKUGk5ZE5uNDg3RnUtS0hYbzRiWEhDMzJ4VWdXSkJ5bnhobFczRW52aDFVMjhzWWtmMGJtR0pieVhYWU5kY1dmR0pGb1EzQWNHWXlLdzlGWGtQSmxJajhtRlJnYmJKalhKdnVnajRmY1lickhpdHNrdHlIak9qcUtyZDJmT2U4M1B3TTFBUHFaZlktT09JM3dt?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SCHW** | **15.48** | **3.45** | **N/A** | **16.90** | **156,255,469,568.00 USD** | **1.66** |
| IBKR | 28.16 | 5.62 | N/A | 13.50 | 131,451,346,944.00 USD | 21.07 |
| HOOD | 33.73 | 6.59 | N/A | 11.80 | 65,915,957,248.00 USD | -40.12 |
| LPLA | 15.79 | 3.71 | N/A | 17.80 | 21,452,748,800.00 USD | -21.96 |

Peers fetched as_of: 2026-12-02; SCHW reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-06
- Revenue (latest available single quarter): 7,171,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 2,906,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/316709/000031670926000038/schw-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOallFVVRqcE8tS1dpYk4wOVNiWGNPUzNPYTNxOGtzQnppckZPZ0JhUUY3d0FQQ1FIZFg4dTZSMW9ZdHZ2MjJ0SE9JX1VkeGJMRjczZ19XVG5sckk4QTk1Mk1QbEgwcHJlUXZIM1BIMndabkwwTVpjclRqRXBRNTNQRFNZMXE0WmZVTTlUVm1DNzM0QmFnV1dOUzcwbk9LTXROOFdSU2p3Vlkzdw?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxOaUlVUkpRVDhGcF9TSGZJYTlaVlhrTzNuWFRnTEk0b01xRTJObUJNX2czc1RGX1JlRXdHUEtJb21mNUhPTTdyaHE4Zy1aQlBDOXJFSl9aQ24tYV9mZjc5eEw3RmlnNWhMd201R2JvZ2lWakxoQUVCcUlfTDB0ZGxtNjJZZTBlUHRNbnc2VFFYTzcxRFY2dmdIVTNVWVlDUEotUGJ6dFBVZDMzaWZZcGRleHRSOUlmd0lxUjZ1ZkNEb1BnbHRfNDJrT1lMV3VKMUNCaTNabUJNR3RSWTBoMGg3b0pn?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPUXVLdTRDaDh6RWtZeDA5Tk9kS3pfZzJTb2dUb3hyd1Zua2MxenFmUzdncTdvTGtEUWtENlR2eENvQ0FodzFWZUtnWkZzSTluWE1SYWxuRk9hWmZrMEY5REIzdFZ4SDhuLXJ1MEZfVGdFdjJ3Y1lOckxRRVN4ZklqQ3dvTlV6eG12THNnLVhWWlRiTU1lSW5McGR3?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxQS29MY3puUDEwb0dMajNaVEE1M3hmMVgzMktKcXYzemc2ZmFkUktyZDZpcURnOXRNeG1mUlAxdDlxWmhtbzhNdUstMkw0VVZVbVByNlVGVl9CbG4zUW5PaFFmb1o2YlNLX1drU1J0Nzh0Wk1ndHpGclIzekhUd1l3QVVqUHpPdHdNNUdBcHEyell5NC1PLVcyX2Z3WWx5NU1zckFSTmtNa2RkOGEzeDVHWGFkNDhqeWFWemRjMk50LWFxVmFaU3VLeS0xNUc2MGtTZFV6djZwQXhYeGFYdHJERHNmRQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNVnJiQTlMVVNKUGk5ZE5uNDg3RnUtS0hYbzRiWEhDMzJ4VWdXSkJ5bnhobFczRW52aDFVMjhzWWtmMGJtR0pieVhYWU5kY1dmR0pGb1EzQWNHWXlLdzlGWGtQSmxJajhtRlJnYmJKalhKdnVnajRmY1lickhpdHNrdHlIak9qcUtyZDJmT2U4M1B3TTFBUHFaZlktT09JM3dt?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
