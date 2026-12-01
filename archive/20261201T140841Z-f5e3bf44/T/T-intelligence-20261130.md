# T Intelligence Report

- ticker: **T**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/T/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/T/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:37:59.008501+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 8, 'rule': 3, 'ai': 2, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/T** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 8 unique headlines; 4 named publishers; 0 exact duplicates; 8 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 23.1000 |
| Return 1D (%) | -0.4739 |
| Return 1W (%) | 3.5874 |
| Return 1M (%) | 7.8935 |
| Return YTD (%) | -2.5678 |
| Return 1Y (%) | -6.9863 |
| Annualized volatility (%) | 28.8157 |
| Beta vs SPY | -0.3196 |
| Max drawdown (%) | -28.8854 |
| Sharpe (rf=0) | -0.0768 |
| Downside deviation (rf=0, %) | 21.9892 |
| Sortino (rf=0) | -0.1007 |
| Historical VaR 95% (1D, %) | 2.8611 |
| Historical ES 95% (1D, %) | 4.6484 |
| Correlation vs SPY | -0.1667 |
| Tracking error vs SPY (%) | 34.6472 |
| P/E (trailing) | 12.30 |
| P/B | 1.46 |
| EV/EBITDA | 7.48 |
| Revenue growth (%) | 5.30 |
| Forward P/E (estimate) | 8.86 |
| Gross margin (%) | 59.74 |
| Operating margin (%) | 22.59 |
| Return on equity (%) | 11.61 |
| Free cash flow yield (%) | 7.72 |
| MA50 | 22.8282 |
| Close vs MA50 (%) | 1.1906 |
| MA200 | 24.2024 |
| Close vs MA200 (%) | -4.5548 |
| RSI (14, Wilder) | 59.8010 |
| MACD (12,26) | 0.1097 |
| MACD signal (9) | -0.0940 |
| MACD histogram | 0.2037 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'T': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 23.1000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.4739 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.5874 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 7.8935 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -2.5678 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -6.9863 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 28.8157 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9892 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1007 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8611 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.6484 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1667 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.6472 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.3196 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8854 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0768 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.8585 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 59.7420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 22.5930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.6130 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.7220 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.2968 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 59.8010 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.2037 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.1906 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -4.5548 -> Slightly below the moving-average trend level.

## TAILWINDS

### AT&T: 9.67 Times Earnings And A Debt Load The FCF Can Handle (NYSE:T)
- Summary: AT&T’s strong earnings multiple and manageable debt suggest a solid financial position, potentially boosting investor confidence.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQN0xPOXg4WTVKX2RGNnd2NTZkaWdIelNDQjgzUzdvbUQ0bk5rRWtOLVpVNk95eGNyVG1sSGU1M0ctYjc1dVg1eGVpaGNVZnhTS2R3VHFjcWlDTG12YzhUcHZwdW1sSjJLUk1zX0NyQkpwSEY0ZDBLNTEyRzc3SWpOazZqVzBNVGFoWWhSaG9BSndPU00?oc=5>

## HEADWINDS

### AT&T downgraded by Arete with a new price target
- Summary: AT&T downgraded by Arete with a new price target
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQWDZDeFVQZm9HQzhtbVVCVklOUEtmZHVtYmVYblpmZk5aei1fZ2ZzMVFKek9QRkhPaUVva1dxU0dGbmhVQXdkQWhpRlNsdURsc09CQmVaSng3NWlDTW4tZ2JsRnQ1VUZyOU1ocDJCeUgtZzlfRmJtc0xvZWR3aEw1ZnRNejZxWHNLd2tJT01KbzlTREls?oc=5>

### AT&T (T) Stock Could Trade Below Fair Value Even Now
- Summary: AT&T stock may be undervalued, suggesting potential downside risk for investors.
- Date: 2026-11-25 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQdUxaQ2tPUG0zNGxhVUpYbHdIbEEyZ25RdXNvOTBMZzN5aVhjbER6SWdueVNHa3NOQXRkNFhkc2RwU0tzMVBORG9QamFOeEVYNEZTTjE3OVhtUmUzWTVBcUt5MjZOUFB6OVVNc2tZazNrY0JPUC1CTmtlUTdpTDNGb0xDeFpwNjA3RF9PYk04cw?oc=5>

## CATALYSTS

### AT&T Is A Black Friday Bargain With A Nice Dividend Yield
- Summary: AT&T Is A Black Friday Bargain With A Nice Dividend Yield
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQSkh6WmF3elNMeThXSWR3UEVwc05Ebk5fNlYyaDRiVXF1UTdTSDNOaHZIU2Z2SGNQdGRoLUVyQkVHMzdnQzBKakZxemMwdlNyN1NBMDdicndUSTVwYVFUcXYxTXpwbW8xMjRZQUpnUlVINFMybmtMNW9Lc1M3WGV1eE1vYjU3Y2hIanhGR3h2U3ROLUlldnRiRTVaSQ?oc=5>

### AT&T stock cut to Sell by Arete with USD 19 price target
- Summary: AT&T stock cut to Sell by Arete with USD 19 price target
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxOOHpXU1RIQmFqbTFpNDk3WndzSGNrQnM0ZmtWZGdtblZiMlRhYjc3V2JmMGtBdjBLWEZ2blJRUVhvdXJ1UlRuSFJFajY0bS1PMm0zMjRncUZtbUktR3RFVTRwYzA3cldYa3NkeFRJelV6dzgwWndHWW9vMHZXM01oaWJwWnh5RE9jeEl0UmJKUmpWcG5KWVdNWlpMcEFZaUk1VEFxck5aMTBuR1pOdUtmaWhBVERMRmQ1Y0hF?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **T** | **12.30** | **1.46** | **7.48** | **5.30** | **154,905,214,976.00 USD** | **-6.99** |
| VZ | 11.98 | 1.84 | 7.45 | 1.50 | 194,672,197,632.00 USD | 22.58 |
| TMUS | 16.16 | 3.16 | 8.27 | 7.40 | 177,507,598,336.00 USD | -17.21 |
| BCE | 11.72 | 1.34 | 7.36 | 2.20 | 20,002,678,784.00 USD | -3.87 |

Peers fetched as_of: 2026-11-30; T reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 32,322,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 891,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/732717/000073271726000372/t-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMikwFBVV95cUxQN0xPOXg4WTVKX2RGNnd2NTZkaWdIelNDQjgzUzdvbUQ0bk5rRWtOLVpVNk95eGNyVG1sSGU1M0ctYjc1dVg1eGVpaGNVZnhTS2R3VHFjcWlDTG12YzhUcHZwdW1sSjJLUk1zX0NyQkpwSEY0ZDBLNTEyRzc3SWpOazZqVzBNVGFoWWhSaG9BSndPU00?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQWDZDeFVQZm9HQzhtbVVCVklOUEtmZHVtYmVYblpmZk5aei1fZ2ZzMVFKek9QRkhPaUVva1dxU0dGbmhVQXdkQWhpRlNsdURsc09CQmVaSng3NWlDTW4tZ2JsRnQ1VUZyOU1ocDJCeUgtZzlfRmJtc0xvZWR3aEw1ZnRNejZxWHNLd2tJT01KbzlTREls?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQdUxaQ2tPUG0zNGxhVUpYbHdIbEEyZ25RdXNvOTBMZzN5aVhjbER6SWdueVNHa3NOQXRkNFhkc2RwU0tzMVBORG9QamFOeEVYNEZTTjE3OVhtUmUzWTVBcUt5MjZOUFB6OVVNc2tZazNrY0JPUC1CTmtlUTdpTDNGb0xDeFpwNjA3RF9PYk04cw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQSkh6WmF3elNMeThXSWR3UEVwc05Ebk5fNlYyaDRiVXF1UTdTSDNOaHZIU2Z2SGNQdGRoLUVyQkVHMzdnQzBKakZxemMwdlNyN1NBMDdicndUSTVwYVFUcXYxTXpwbW8xMjRZQUpnUlVINFMybmtMNW9Lc1M3WGV1eE1vYjU3Y2hIanhGR3h2U3ROLUlldnRiRTVaSQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxOOHpXU1RIQmFqbTFpNDk3WndzSGNrQnM0ZmtWZGdtblZiMlRhYjc3V2JmMGtBdjBLWEZ2blJRUVhvdXJ1UlRuSFJFajY0bS1PMm0zMjRncUZtbUktR3RFVTRwYzA3cldYa3NkeFRJelV6dzgwWndHWW9vMHZXM01oaWJwWnh5RE9jeEl0UmJKUmpWcG5KWVdNWlpMcEFZaUk1VEFxck5aMTBuR1pOdUtmaWhBVERMRmQ1Y0hF?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
