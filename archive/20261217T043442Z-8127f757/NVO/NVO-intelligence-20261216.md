# NVO Intelligence Report

- ticker: **NVO**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/NVO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVO/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:51:55.035347+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 13, 'rule': 3, 'ai': 5, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/NVO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'short_term_price_move_in_structural_risks': 2}
- RSS source audit (metadata only, not article fact-checking): 13 unique headlines; 10 named publishers; 0 exact duplicates; 13 HTTPS source links; largest publisher share 23.08%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 39.6100 |
| Return 1D (%) | -0.7019 |
| Return 1W (%) | -4.5772 |
| Return 1M (%) | -4.7836 |
| Return YTD (%) | -18.2637 |
| Return 1Y (%) | -15.0584 |
| Annualized volatility (%) | 44.4326 |
| Beta vs SPY | 0.8477 |
| Max drawdown (%) | -43.6699 |
| Sharpe (rf=0) | -0.1417 |
| Downside deviation (rf=0, %) | 33.5159 |
| Sortino (rf=0) | -0.1879 |
| Historical VaR 95% (1D, %) | 3.1053 |
| Historical ES 95% (1D, %) | 6.9779 |
| Correlation vs SPY | 0.2956 |
| Tracking error vs SPY (%) | 42.5128 |
| P/E (trailing) | 10.03 |
| P/B | 5.34 |
| EV/EBITDA | 1.45 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 11.28 |
| Gross margin (%) | 83.33 |
| Operating margin (%) | 50.78 |
| Return on equity (%) | 58.38 |
| Free cash flow yield (%) | N/A |
| MA50 | 39.9314 |
| Close vs MA50 (%) | -0.8049 |
| MA200 | 42.1322 |
| Close vs MA200 (%) | -5.9864 |
| RSI (14, Wilder) | 44.5843 |
| MACD (12,26) | -0.0343 |
| MACD signal (9) | 0.1366 |
| MACD histogram | -0.1709 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVO': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 39.6100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.7019 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.5772 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.7836 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -18.2637 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -15.0584 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.4326 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.5159 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1879 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1053 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.9779 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2956 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 42.5128 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.8477 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.6699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1417 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.2771 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 83.3330 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 50.7790 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 58.3840 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 10.0278 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.5843 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1709 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.8049 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.9864 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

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

### Novo signs $260M deal with U.K. to expand obesity and diabetes studies
- Summary: Novo secured a $260M partnership with a UK entity to broaden obesity and diabetes research.
- Date: 2026-12-11 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxOVVpINjRwT2hJRTg4SU9jVUJkdVNSakFBaFZxSVh0UGlpU2QyS3F4ZW1qVFl3QUlHbjlEbzdEVnVfVGJpbXZPNHJuLTd4cEl6SG1vZVk2eFFsY0Ffb2pHbjFMcDc3MHlUa0xJTWprdnUzS0FVTTdPeVNKWWVfd2NNck9uOTJUc2labHhpYXd3?oc=5>

### Novo, NIH join hands to study GLP-1 potential in long COVID
- Summary: Novo partners with NIH to explore GLP-1 for long COVID.
- Date: 2026-12-10 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPd2JCa192WDE1QWVsYWJvS0lnMDI3ZW54b2R2Y21rZGpES2sxR2U2dWpjWUxJZF9IQ04tMkkyV0VMQjNOeVhUcFF3cm8yUHpRZ3pZVGVLWXM1R0ZuLUZtQ3Y1aW92VXRmTDRicUFheVZ1YUpBd2tQaExXOVJhVVRWc1dVajl6VG5HajdZ?oc=5>

### Novo Nordisk: Catalysts For A Breakout (NYSE:NVO)
- Summary: Highlights potential catalysts for a breakout in Novo Nordisk’s stock.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxQRzFmNjZCXzNyZ01lQ1ZBRzVPWnFwcUtLelR3NHlqbUV4dXdzNk9BbjFDM2xVTlZqM3E2d3lmNzhWMzk2Y0ZBLVVuZ3plVldRQldQRzVTVzg1MFdjczU2LXZpNlhsV1ZqSzBYenFpb0VIUWVtX0VQb0lycG16T2JkSFpBZTg?oc=5>

## RISKS

### Novo Nordisk (NVO) Stock Moves -2.18%: What You Should Know
- Summary: Shares fell 2.18%, indicating short-term downside risk.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPSmZuNkZDV2lyLVd5SWVTbVdHT0NudDZCdDFrZnZCaGQxRkRSQTF5cUlNRkc2b2sta1B0V2FWcmcwU3IwQXpFTWJISVZyOS1lVDIwRXFpaGtCaENqbi1QRUl6cm9Ya3N6QlBqaEZIblRiVEUyRllTbEQwbHJGVjNwblFCeTZzMVd4cTV3M0VOcXpBYlRHRmhsRQ?oc=5>

### Novo Nordisk Is Down 21% in 2026 Despite the “Strongest Ever GLP-1 Launch by Volume.” Time to Buy?
- Summary: Shares down 21% in 2026, raising concerns about future performance.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxOd3ZYSUlNZW1pY0RjVlJ6NEhSdUlWM1kxTkUwRG1lNjRMM1Eya0M0SV9yTzFMcXNRYmI4U09zSjRuWWVKZVd5ZnFHZFhaRzRBX3BiRzRmbENCeDB1ckJIMFpSSGVra1hza2FmQ3Z6ZmtpdHdxeVJWY3hVRkVwMlBYMmNXakt4bEJieGYtcW9uY05taHByS1gxVF9Ob1ZNM3lvbGlWakJtYkVBOHp2aWVqTGdrUDNRLXlMRDl3?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVO** | **10.03** | **5.34** | **1.45** | **5.60** | **174,400,733,184.00 USD** | **-15.06** |
| LLY | 43.20 | 29.46 | 26.46 | 38.60 | 1,185,679,540,224.00 USD | 27.02 |
| ROG.SW | N/A | N/A | N/A | N/A | N/A unknown currency | N/A |
| SAN.PA | 28.20 | 1.61 | 8.89 | 15.70 | 117,172,477,952.00 EUR | 29.33 |

Peers fetched as_of: 2026-12-16; NVO reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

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
- https://news.google.com/rss/articles/CBMijgFBVV95cUxOVVpINjRwT2hJRTg4SU9jVUJkdVNSakFBaFZxSVh0UGlpU2QyS3F4ZW1qVFl3QUlHbjlEbzdEVnVfVGJpbXZPNHJuLTd4cEl6SG1vZVk2eFFsY0Ffb2pHbjFMcDc3MHlUa0xJTWprdnUzS0FVTTdPeVNKWWVfd2NNck9uOTJUc2labHhpYXd3?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPd2JCa192WDE1QWVsYWJvS0lnMDI3ZW54b2R2Y21rZGpES2sxR2U2dWpjWUxJZF9IQ04tMkkyV0VMQjNOeVhUcFF3cm8yUHpRZ3pZVGVLWXM1R0ZuLUZtQ3Y1aW92VXRmTDRicUFheVZ1YUpBd2tQaExXOVJhVVRWc1dVajl6VG5HajdZ?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxQRzFmNjZCXzNyZ01lQ1ZBRzVPWnFwcUtLelR3NHlqbUV4dXdzNk9BbjFDM2xVTlZqM3E2d3lmNzhWMzk2Y0ZBLVVuZ3plVldRQldQRzVTVzg1MFdjczU2LXZpNlhsV1ZqSzBYenFpb0VIUWVtX0VQb0lycG16T2JkSFpBZTg?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPSmZuNkZDV2lyLVd5SWVTbVdHT0NudDZCdDFrZnZCaGQxRkRSQTF5cUlNRkc2b2sta1B0V2FWcmcwU3IwQXpFTWJISVZyOS1lVDIwRXFpaGtCaENqbi1QRUl6cm9Ya3N6QlBqaEZIblRiVEUyRllTbEQwbHJGVjNwblFCeTZzMVd4cTV3M0VOcXpBYlRHRmhsRQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxOd3ZYSUlNZW1pY0RjVlJ6NEhSdUlWM1kxTkUwRG1lNjRMM1Eya0M0SV9yTzFMcXNRYmI4U09zSjRuWWVKZVd5ZnFHZFhaRzRBX3BiRzRmbENCeDB1ckJIMFpSSGVra1hza2FmQ3Z6ZmtpdHdxeVJWY3hVRkVwMlBYMmNXakt4bEJieGYtcW9uY05taHByS1gxVF9Ob1ZNM3lvbGlWakJtYkVBOHp2aWVqTGdrUDNRLXlMRDl3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
