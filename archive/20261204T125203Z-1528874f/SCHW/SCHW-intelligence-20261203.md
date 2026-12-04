# SCHW Intelligence Report

- ticker: **SCHW**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/SCHW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SCHW/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T13:12:22.073934+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 8, 'rule': 0, 'ai': 7, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/SCHW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 8 unique headlines; 3 named publishers; 0 exact duplicates; 8 HTTPS source links; largest publisher share 75.0%; oldest publication 2026-11-26

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 90.5300 |
| Return 1D (%) | -1.9814 |
| Return 1W (%) | -3.1247 |
| Return 1M (%) | 1.7551 |
| Return YTD (%) | -8.1698 |
| Return 1Y (%) | -2.3858 |
| Annualized volatility (%) | 25.8651 |
| Beta vs SPY | 0.4149 |
| Max drawdown (%) | -22.5253 |
| Sharpe (rf=0) | 0.0364 |
| Downside deviation (rf=0, %) | 19.5694 |
| Sortino (rf=0) | 0.0481 |
| Historical VaR 95% (1D, %) | 2.5277 |
| Historical ES 95% (1D, %) | 3.9438 |
| Correlation vs SPY | 0.2408 |
| Tracking error vs SPY (%) | 26.5964 |
| P/E (trailing) | 15.80 |
| P/B | 3.45 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 16.90 |
| Forward P/E (estimate) | 11.61 |
| Gross margin (%) | 97.51 |
| Operating margin (%) | 51.11 |
| Return on equity (%) | 21.11 |
| Free cash flow yield (%) | N/A |
| MA50 | 93.1704 |
| Close vs MA50 (%) | -2.8339 |
| MA200 | 95.9387 |
| Close vs MA200 (%) | -5.6377 |
| RSI (14, Wilder) | 41.9953 |
| MACD (12,26) | -0.1662 |
| MACD signal (9) | -0.2619 |
| MACD histogram | 0.0957 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SCHW': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 90.5300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.9814 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.1247 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.7551 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -8.1698 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -2.3858 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.8651 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.5694 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0481 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5277 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9438 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2408 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.5964 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4149 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -22.5253 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0364 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.6116 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.5060 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 51.1070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 21.1130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.7993 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.9953 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0957 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.8339 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.6377 -> Clearly below the moving-average trend level.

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

### The Charles Schwab Corporation $SCHW Stock Purchased by Regal Partners Ltd
- Summary: Regal Partners Ltd purchased Charles Schwab shares, indicating external investor interest.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxNMzM2QmRJZmRDVkJqWlE3eXdWcHliTzkzOHpHXzZ2UE5rQVEzNFRSdVJCWDMzR0F6V0gwTnpuUjVMLUNLTE5iUzZQa2M1emotMk5xV3VTcVZEd0N6dzRxUkJQSnVNM0hfYzN3ZE0ySXQ1N1pZMHBTaE5seEZvbU0ySDBnMU9EWkNuRXNZSFcxQVd6Q2dVQVB2UkZ1a1dQT0RzOU0xTlNiRGhhYzRobXk3S2w2M3gzNElfTmxQUkJFTHlJQWwzdWkyaG50akNxWW8?oc=5>

### 1,692,131 Shares in The Charles Schwab Corporation $SCHW Bought by CapitalatWork S.A.
- Summary: CapitalatWork S.A. acquired 1.69 million Schwab shares, reflecting investor activity.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxQbUNiMm9hUE9QVlVIMWZBdGlqT2VuNjNHV1BQcnE2a1RQTW1vMzRhWnl4RjJlUHBzVnZsVmw3UlZNQkJSd0Q5T2VfS0U2REticVREcG82c204emVobVhBcjYtSEh3RE1qdE01MXBPQVhKSUQ5aGIwSlVDSllCeE8wTkxkMnpXWEszRVhoSUx0cHdrX3pRWGdzSzNYVGQ5NXJIUlgzOFpITEREancyVjZLUTlCNS1lTEo3SHVtdUtWLUdDR21qRkdJZUJaS1E2aUVVSGpLY1ZsNFo?oc=5>

### The Charles Schwab Corporation $SCHW Shares Newly Acquired by Prana Capital Management LP
- Summary: Prana Capital Management LP added Schwab shares to its portfolio.
- Date: 2026-11-29 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxNU045NHNpcElJeHRlZWJvVXdNMEtuak1pUGMwSUwzN2tZeVRiX2xoVU1WQUZUZHo4OXNxZVlNdHIzTWsxMVpMWXljcmNGS1BoN05VVFh1UlB3Z3pyem01ZmYxQmRWVFVaOEgwenY4TUI1Zkt3aFR2ZG5GbHlZUUhnOHd1VklGdTFqdU1ZQXFrMDhyTXNFU3ZBMVhyeGg5S3F2Z29rNFpJY2s0WUx6YkhtYl8tYTlEUEMzdEZ5YXNWWEZQVkNnLTkwTVdEeFQ1LTQ0bldMMEM2cmRBNGpYd1ZJQUF6aw?oc=5>

### 974,474 The Charles Schwab Corporation $SCHW Shares Bought by Worldquant Millennium Advisors LLC
- Summary: Worldquant Millennium Advisors LLC purchased 974,474 Schwab shares.
- Date: 2026-11-28 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxPYUVxREtETEJLOWJ1WkNQVmMwbHZoamRtNHE3MUpkbEM4b05NRDhOdVRHdnNYdVpQMkZvMmNlcGxWVnhUWEJ1X2RBWmxoR09LV1J5Q3ZfSmRSU3c0U3RZLXdyY045OXRrdlE2cllTNko2N2dQX1hkRF9uRzVqeXptVEc1aEN3c0wxeDNnbEtTTEl2M2ZCQURUX0FTd1JjNk9mUE12a3U4OFg3QzJuUW0wX25ZMTM4eXZzN2VRcFRSTWkxUHowdi1URTZ2Y3hUMnQwVFlVZlJmUTEzZlp0ME1vcjhudGhyV2NNRUFN?oc=5>

### 3,134,652 The Charles Schwab Corporation $SCHW Shares Sold by Dodge & Cox
- Summary: Dodge & Cox sold 3.13 million Schwab shares, indicating portfolio rebalancing.
- Date: 2026-11-26 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxOZUgtd0xOdE9mLWdfQVhzSkpZdGc0SnI0ZC1jc3pvcTdvbUtNeWF5d3BSczZ5SkZqMHZzM0pjNnlyb3J0cGxBN2kzNTQ0dUpWeVZZczRsR2NfeGxiR0xGX1FHNXhTUHY0VlpfX01KcEgwRTlVa2tORFoxX25lMGRFdlpwaVZtNk1SRXF3bjBCRHI3YnJYNFJERlRsTjU1WmhKek51U2hNbWpvbUNHRlBFSUpwcy01d1RnUjNvVktNZklRZndMa0R2Tg?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SCHW** | **15.80** | **3.45** | **N/A** | **16.90** | **156,255,469,568.00 USD** | **-2.39** |
| IBKR | 28.16 | 5.62 | N/A | 13.50 | 131,451,346,944.00 USD | 19.35 |
| HOOD | 34.69 | 6.59 | N/A | 11.80 | 65,915,957,248.00 USD | -45.23 |
| LPLA | 15.83 | 3.71 | N/A | 17.80 | 21,452,748,800.00 USD | -23.44 |

Peers fetched as_of: 2026-12-03; SCHW reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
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
- Filing date: 2026-11-06
- Revenue (latest available single quarter): 7,171,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 2,906,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/316709/000031670926000038/schw-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOallFVVRqcE8tS1dpYk4wOVNiWGNPUzNPYTNxOGtzQnppckZPZ0JhUUY3d0FQQ1FIZFg4dTZSMW9ZdHZ2MjJ0SE9JX1VkeGJMRjczZ19XVG5sckk4QTk1Mk1QbEgwcHJlUXZIM1BIMndabkwwTVpjclRqRXBRNTNQRFNZMXE0WmZVTTlUVm1DNzM0QmFnV1dOUzcwbk9LTXROOFdSU2p3Vlkzdw?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxOaUlVUkpRVDhGcF9TSGZJYTlaVlhrTzNuWFRnTEk0b01xRTJObUJNX2czc1RGX1JlRXdHUEtJb21mNUhPTTdyaHE4Zy1aQlBDOXJFSl9aQ24tYV9mZjc5eEw3RmlnNWhMd201R2JvZ2lWakxoQUVCcUlfTDB0ZGxtNjJZZTBlUHRNbnc2VFFYTzcxRFY2dmdIVTNVWVlDUEotUGJ6dFBVZDMzaWZZcGRleHRSOUlmd0lxUjZ1ZkNEb1BnbHRfNDJrT1lMV3VKMUNCaTNabUJNR3RSWTBoMGg3b0pn?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxNMzM2QmRJZmRDVkJqWlE3eXdWcHliTzkzOHpHXzZ2UE5rQVEzNFRSdVJCWDMzR0F6V0gwTnpuUjVMLUNLTE5iUzZQa2M1emotMk5xV3VTcVZEd0N6dzRxUkJQSnVNM0hfYzN3ZE0ySXQ1N1pZMHBTaE5seEZvbU0ySDBnMU9EWkNuRXNZSFcxQVd6Q2dVQVB2UkZ1a1dQT0RzOU0xTlNiRGhhYzRobXk3S2w2M3gzNElfTmxQUkJFTHlJQWwzdWkyaG50akNxWW8?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxQbUNiMm9hUE9QVlVIMWZBdGlqT2VuNjNHV1BQcnE2a1RQTW1vMzRhWnl4RjJlUHBzVnZsVmw3UlZNQkJSd0Q5T2VfS0U2REticVREcG82c204emVobVhBcjYtSEh3RE1qdE01MXBPQVhKSUQ5aGIwSlVDSllCeE8wTkxkMnpXWEszRVhoSUx0cHdrX3pRWGdzSzNYVGQ5NXJIUlgzOFpITEREancyVjZLUTlCNS1lTEo3SHVtdUtWLUdDR21qRkdJZUJaS1E2aUVVSGpLY1ZsNFo?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxNU045NHNpcElJeHRlZWJvVXdNMEtuak1pUGMwSUwzN2tZeVRiX2xoVU1WQUZUZHo4OXNxZVlNdHIzTWsxMVpMWXljcmNGS1BoN05VVFh1UlB3Z3pyem01ZmYxQmRWVFVaOEgwenY4TUI1Zkt3aFR2ZG5GbHlZUUhnOHd1VklGdTFqdU1ZQXFrMDhyTXNFU3ZBMVhyeGg5S3F2Z29rNFpJY2s0WUx6YkhtYl8tYTlEUEMzdEZ5YXNWWEZQVkNnLTkwTVdEeFQ1LTQ0bldMMEM2cmRBNGpYd1ZJQUF6aw?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxPYUVxREtETEJLOWJ1WkNQVmMwbHZoamRtNHE3MUpkbEM4b05NRDhOdVRHdnNYdVpQMkZvMmNlcGxWVnhUWEJ1X2RBWmxoR09LV1J5Q3ZfSmRSU3c0U3RZLXdyY045OXRrdlE2cllTNko2N2dQX1hkRF9uRzVqeXptVEc1aEN3c0wxeDNnbEtTTEl2M2ZCQURUX0FTd1JjNk9mUE12a3U4OFg3QzJuUW0wX25ZMTM4eXZzN2VRcFRSTWkxUHowdi1URTZ2Y3hUMnQwVFlVZlJmUTEzZlp0ME1vcjhudGhyV2NNRUFN?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxOZUgtd0xOdE9mLWdfQVhzSkpZdGc0SnI0ZC1jc3pvcTdvbUtNeWF5d3BSczZ5SkZqMHZzM0pjNnlyb3J0cGxBN2kzNTQ0dUpWeVZZczRsR2NfeGxiR0xGX1FHNXhTUHY0VlpfX01KcEgwRTlVa2tORFoxX25lMGRFdlpwaVZtNk1SRXF3bjBCRHI3YnJYNFJERlRsTjU1WmhKek51U2hNbWpvbUNHRlBFSUpwcy01d1RnUjNvVktNZklRZndMa0R2Tg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
