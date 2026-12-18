# NVO Intelligence Report

- ticker: **NVO**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/NVO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVO/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:18:14.721217+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 3, 'ai': 1, 'unknown': 4, 'irrelevant': 3})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/NVO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 10 named publishers; 0 exact duplicates; 11 HTTPS source links; largest publisher share 18.18%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 40.2100 |
| Return 1D (%) | 1.5148 |
| Return 1W (%) | -0.8874 |
| Return 1M (%) | -1.2039 |
| Return YTD (%) | -17.0256 |
| Return 1Y (%) | -11.6237 |
| Annualized volatility (%) | 44.3932 |
| Beta vs SPY | 0.8246 |
| Max drawdown (%) | -43.6699 |
| Sharpe (rf=0) | -0.0526 |
| Downside deviation (rf=0, %) | 33.4273 |
| Sortino (rf=0) | -0.0699 |
| Historical VaR 95% (1D, %) | 3.1053 |
| Historical ES 95% (1D, %) | 6.9779 |
| Correlation vs SPY | 0.2934 |
| Tracking error vs SPY (%) | 42.5292 |
| P/E (trailing) | 10.18 |
| P/B | 5.42 |
| EV/EBITDA | 1.46 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 11.45 |
| Gross margin (%) | 83.33 |
| Operating margin (%) | 50.78 |
| Return on equity (%) | 58.38 |
| Free cash flow yield (%) | N/A |
| MA50 | 39.9704 |
| Close vs MA50 (%) | 0.5994 |
| MA200 | 42.1499 |
| Close vs MA200 (%) | -4.6024 |
| RSI (14, Wilder) | 48.7846 |
| MACD (12,26) | -0.0444 |
| MACD signal (9) | 0.1004 |
| MACD histogram | -0.1448 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVO': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 40.2100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.5148 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.8874 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.2039 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -17.0256 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -11.6237 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.3932 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.4273 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0699 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1053 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.9779 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2934 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 42.5292 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.8246 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.6699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0526 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.4479 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 83.3330 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 50.7790 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 58.3840 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 10.1797 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.7846 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1448 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.5994 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -4.6024 -> Slightly below the moving-average trend level.

## TAILWINDS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## HEADWINDS

### Novo Nordisk (CPSE:NOVO B) Stock Looks Like A Bargain As Shares Fell 56%
- Summary: Novo Nordisk (CPSE:NOVO B) Stock Looks Like A Bargain As Shares Fell 56%
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNMTJCMGpMR3ZWTG45TlpEcXpKeGs5dXVqeVVIcTI4TC1VdXRtLXF0dTAwWFdtZlcxUnd0djFDbklvUW5UbS1DaTZHREJ0UlEwcENDeEtwcmhsaVU1eTVCX3p3djJaTlFSbUdOQ29LcFl0N1BUejM0VkV2blRnZHR3SmxIODFGMVJ1d2g5ekFPeTJKUzg?oc=5>

## CATALYSTS

### Novo Nordisk Buybacks Reach DKK 13.35B as of Dec. 11 | NVO SEC Filing - Form 6-K
- Summary: Novo Nordisk Buybacks Reach DKK 13.35B as of Dec. 11 | NVO SEC Filing - Form 6-K
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxOQ2ktZThoV1N1ZHVCckp5aWZJMGd1ZXhDbzJ0V1FDZnlGRl94YnNMMkxhVE00MzhXdUI1YUZGWXhUa1BmRFZXRnM0V0VxZ2ozTHYtNEdfOEJaTU84SnVXbHZKQUdrRzB6dzQzWkh1U0pKODJRRkJ1VjIzNUZ0dENPOUI5bEgtZWRqMlRGbno5Y0NDcVBhVVNwSkZDLUxuOXJwdkxTY2NoSTFmU09BSzdIbw?oc=5>

### Novo Nordisk (NVO) Hemophilia Data: Is the 4.39% Dividend Safe as Gurus Build Positions?
- Summary: Novo Nordisk (NVO) Hemophilia Data: Is the 4.39% Dividend Safe as Gurus Build Positions?
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxOYjlRbXVIVmVmVmVXOGVJNG9iNGxMLXQ0UVdkTXVMOHJHZnF0Z1dVbTlMMWFEWFRNaGZyVVZDWUNKY3A2RmNleGFLTXZadjdwRnlDSHhFM0o2aXUzWmtBUEszbUxneV9ScE5uV2Frbl82SmYxZm16UXRvX3BsMHZKRUs0UkNVVW5ocXNYVktoaFVmQVpMZHgtS0xDRjJtWV9xRktWTnNVYnpGd28xd3pGWFJmRDROdmlTa0t6RE5R?oc=5>

### Novo Nordisk: Catalysts For A Breakout (NYSE:NVO)
- Summary: Highlights potential catalysts for a breakout in Novo Nordisk’s stock.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxQRzFmNjZCXzNyZ01lQ1ZBRzVPWnFwcUtLelR3NHlqbUV4dXdzNk9BbjFDM2xVTlZqM3E2d3lmNzhWMzk2Y0ZBLVVuZ3plVldRQldQRzVTVzg1MFdjczU2LXZpNlhsV1ZqSzBYenFpb0VIUWVtX0VQb0lycG16T2JkSFpBZTg?oc=5>

## RISKS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVO** | **10.18** | **5.42** | **1.46** | **5.60** | **177,042,505,728.00 USD** | **-11.62** |
| LLY | 43.01 | 29.32 | 26.35 | 38.60 | 1,180,237,168,640.00 USD | 27.95 |
| ROG.SW | N/A | N/A | N/A | N/A | N/A unknown currency | N/A |
| SAN.PA | 27.87 | 1.59 | 8.80 | 15.70 | 115,803,586,560.00 EUR | 27.30 |

Peers fetched as_of: 2026-12-17; NVO reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMikwFBVV95cUxNMTJCMGpMR3ZWTG45TlpEcXpKeGs5dXVqeVVIcTI4TC1VdXRtLXF0dTAwWFdtZlcxUnd0djFDbklvUW5UbS1DaTZHREJ0UlEwcENDeEtwcmhsaVU1eTVCX3p3djJaTlFSbUdOQ29LcFl0N1BUejM0VkV2blRnZHR3SmxIODFGMVJ1d2g5ekFPeTJKUzg?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxOQ2ktZThoV1N1ZHVCckp5aWZJMGd1ZXhDbzJ0V1FDZnlGRl94YnNMMkxhVE00MzhXdUI1YUZGWXhUa1BmRFZXRnM0V0VxZ2ozTHYtNEdfOEJaTU84SnVXbHZKQUdrRzB6dzQzWkh1U0pKODJRRkJ1VjIzNUZ0dENPOUI5bEgtZWRqMlRGbno5Y0NDcVBhVVNwSkZDLUxuOXJwdkxTY2NoSTFmU09BSzdIbw?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxOYjlRbXVIVmVmVmVXOGVJNG9iNGxMLXQ0UVdkTXVMOHJHZnF0Z1dVbTlMMWFEWFRNaGZyVVZDWUNKY3A2RmNleGFLTXZadjdwRnlDSHhFM0o2aXUzWmtBUEszbUxneV9ScE5uV2Frbl82SmYxZm16UXRvX3BsMHZKRUs0UkNVVW5ocXNYVktoaFVmQVpMZHgtS0xDRjJtWV9xRktWTnNVYnpGd28xd3pGWFJmRDROdmlTa0t6RE5R?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxQRzFmNjZCXzNyZ01lQ1ZBRzVPWnFwcUtLelR3NHlqbUV4dXdzNk9BbjFDM2xVTlZqM3E2d3lmNzhWMzk2Y0ZBLVVuZ3plVldRQldQRzVTVzg1MFdjczU2LXZpNlhsV1ZqSzBYenFpb0VIUWVtX0VQb0lycG16T2JkSFpBZTg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
