# CP.TO Intelligence Report

- ticker: **CP.TO**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/CP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T05:03:07.061954+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 0, 'ai': 4, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/CP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 5 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 134.5000 |
| Return 1D (%) | 0.6736 |
| Return 1W (%) | 3.0099 |
| Return 1M (%) | 0.4556 |
| Return YTD (%) | 33.9606 |
| Return 1Y (%) | 32.5172 |
| Annualized volatility (%) | 22.3114 |
| Beta vs SPY | 0.3618 |
| Max drawdown (%) | -11.9692 |
| Sharpe (rf=0) | 1.3787 |
| Downside deviation (rf=0, %) | 14.8872 |
| Sortino (rf=0) | 2.0662 |
| Historical VaR 95% (1D, %) | 1.8884 |
| Historical ES 95% (1D, %) | 3.0271 |
| Correlation vs SPY | 0.2565 |
| Tracking error vs SPY (%) | 24.0052 |
| P/E (trailing) | 31.28 |
| P/B | 2.56 |
| EV/EBITDA | 16.98 |
| Revenue growth (%) | 15.20 |
| Forward P/E (estimate) | 22.76 |
| Gross margin (%) | 52.76 |
| Operating margin (%) | 39.78 |
| Return on equity (%) | 8.27 |
| Free cash flow yield (%) | 2.34 |
| MA50 | 130.4982 |
| Close vs MA50 (%) | 3.0666 |
| MA200 | 123.5312 |
| Close vs MA200 (%) | 8.8794 |
| RSI (14, Wilder) | 59.9874 |
| MACD (12,26) | 0.2310 |
| MACD signal (9) | -0.1404 |
| MACD histogram | 0.3714 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CP.TO': 311, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 134.5000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.6736 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.0099 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.4556 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 33.9606 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 32.5172 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.3114 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8872 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.0662 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8884 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0271 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2565 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.0052 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3618 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -11.9692 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3787 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.7625 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.7640 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 39.7760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.2680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3402 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 31.2791 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 59.9874 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3714 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.0666 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 8.8794 -> Clearly above the moving-average trend level.

## TAILWINDS

### North American freight momentum puts Canadian Pacific Kansas City Limited under the spotlight (TSX:CP)
- Summary: Freight momentum boosts CP.TO visibility.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQWHI1NzBEa1VJblR5TXNPQTFfejNuMnl2dEpfTmo4TTF6aTllUVB1VG83LTEtY1hWeE91MUlyMU1naC1waTdWaDFCSkRUTDE2VHdoMFF2ZkxUcmNXdEZJT0NPSUFOTkw1MHV1VWR0S19fWkRmZkoxSWdxMjh3aUdUVWw1UGpCSHF3aVNFc2lST0RUNkFmUkIwTkRuX3Jxa1lQNGJvOWlUN3RwbjZvMm11c01vOXRBelBjdGptU3NpYnI5bjhCeXduQzBLZG91eHph?oc=5>

### Canadian Pacific Kansas City Stock And 2 Trade Corridor Plays To Watch
- Summary: Highlights potential investment plays for CP.TO.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxOcGZ4MWtBUXFfUjNqR2ltUzB6cVk3bGxtd3NkV0xtLW9NLVNrWVNLQnZxNzA4UEJLOWpkcWl3bEVlSVF1dWZ2eWpqa3pES2pXU0MyQ09HZWlSa2o4Qm1YS1kxX2hveTZoM0N1ZkFCal9wbHRLRmdFTWpueXRBZXdSa1drLXFJN3BXcEhocUtNRHRtZ3F4Mmx5a29HeU5nSko2Z3RhZ09QMzRpVUxDOFdKYWxjNFFiWnNVZjFJTTJTRVJFbkphYnFZMWRMLVpVUW54NXg2ZnJMZ3dMcl9ValNHWkVoTzdzZ1ZKR0Q00gHwAUFVX3lxTE9xN0NoMC1XVFRoY01EWlp4NlcyQmpWTkdQOEVMbjhxRjN3UDRMaUVMT3hOSW15cWJzU2tuSFAzX1ZBSlptQkw3Tl9zbUU4VjZxUTNNQlhaVWRSRTBKbUl3VW0xLURrX0FyU1ByLTdma2JrdFl4azhka2E4MXQ4eS03YkREc0JxaEh6NkJJTjk1M0NBUUdPWWFldkF3TGNWUW5hT3dmMkVRTHMwRURFY3M2ZFBwcXhVNUdIU2lxY0MxLXQxTThCUlhwajZ6c00ybU1Ka1NSX1lEeDlIS3BuV2pBZGVhTVlNUUpCREVjaTFyMw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Canadian Pacific Kansas City stock holds steady amid consolidation near C$136.58 resistance
- Summary: Stock price remains flat near resistance level.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQQVNTTmpfSDRoNDVZemxFbFRoWTdGcWNlYmRPWFNfVFdMN3QwTDhGTzNLdml2NmR4eGZCSXlrcUFkc0gtSHNVcW5HdkFNdmNFQmlBUTVNZG1TZFJNaW1CVVFBaUFQTGZQYUFFTFFrNU5TOUFBRzZJZGNObndDeWVHaTg1bzVPUlN6aGc?oc=5>

### CPKC Sets Jan. 27, 2027 for Q4 and Full-Year 2026 Results
- Summary: CP.TO Q4 and full-year results release date.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPT09JcEN2WE03UnBfY3Rob3lmNkdlTmRQV002cmx3WGVZMk9WendBazhuRk5FMXJidWpESTlMLVRsZkV5S0tvdlRMamFvZTFvTVZNM0dac01RQUl3Z3JaSXlSQzZiU0JFbEotMzhkb3RHVVJKaUdDXzAyYjlOdjNGNnBkLXhVYjM2emxlUm9BbkRpWGt4eWZ5LTE5NWNQS2hfa1owSFF4bXVkQUZXZnJTNlk3Wm4zLU9lR3R0cHpB?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CP.TO** | **31.28** | **2.56** | **16.98** | **15.20** | **117,065,908,224.00 CAD** | **32.52** |
| CNR.TO | 22.48 | 4.90 | 13.89 | 14.60 | 107,322,310,656.00 CAD | 34.30 |
| UNP | 22.89 | 7.92 | 15.24 | 15.30 | 174,394,671,104.00 USD | 27.63 |
| NSC | 28.06 | 4.49 | 15.67 | 13.60 | 75,199,422,464.00 USD | 16.57 |

Peers fetched as_of: 2026-12-29; CP.TO reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-29
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/16875/000001687526000033/cp-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi0AFBVV95cUxQWHI1NzBEa1VJblR5TXNPQTFfejNuMnl2dEpfTmo4TTF6aTllUVB1VG83LTEtY1hWeE91MUlyMU1naC1waTdWaDFCSkRUTDE2VHdoMFF2ZkxUcmNXdEZJT0NPSUFOTkw1MHV1VWR0S19fWkRmZkoxSWdxMjh3aUdUVWw1UGpCSHF3aVNFc2lST0RUNkFmUkIwTkRuX3Jxa1lQNGJvOWlUN3RwbjZvMm11c01vOXRBelBjdGptU3NpYnI5bjhCeXduQzBLZG91eHph?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxOcGZ4MWtBUXFfUjNqR2ltUzB6cVk3bGxtd3NkV0xtLW9NLVNrWVNLQnZxNzA4UEJLOWpkcWl3bEVlSVF1dWZ2eWpqa3pES2pXU0MyQ09HZWlSa2o4Qm1YS1kxX2hveTZoM0N1ZkFCal9wbHRLRmdFTWpueXRBZXdSa1drLXFJN3BXcEhocUtNRHRtZ3F4Mmx5a29HeU5nSko2Z3RhZ09QMzRpVUxDOFdKYWxjNFFiWnNVZjFJTTJTRVJFbkphYnFZMWRMLVpVUW54NXg2ZnJMZ3dMcl9ValNHWkVoTzdzZ1ZKR0Q00gHwAUFVX3lxTE9xN0NoMC1XVFRoY01EWlp4NlcyQmpWTkdQOEVMbjhxRjN3UDRMaUVMT3hOSW15cWJzU2tuSFAzX1ZBSlptQkw3Tl9zbUU4VjZxUTNNQlhaVWRSRTBKbUl3VW0xLURrX0FyU1ByLTdma2JrdFl4azhka2E4MXQ4eS03YkREc0JxaEh6NkJJTjk1M0NBUUdPWWFldkF3TGNWUW5hT3dmMkVRTHMwRURFY3M2ZFBwcXhVNUdIU2lxY0MxLXQxTThCUlhwajZ6c00ybU1Ka1NSX1lEeDlIS3BuV2pBZGVhTVlNUUpCREVjaTFyMw?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxQQVNTTmpfSDRoNDVZemxFbFRoWTdGcWNlYmRPWFNfVFdMN3QwTDhGTzNLdml2NmR4eGZCSXlrcUFkc0gtSHNVcW5HdkFNdmNFQmlBUTVNZG1TZFJNaW1CVVFBaUFQTGZQYUFFTFFrNU5TOUFBRzZJZGNObndDeWVHaTg1bzVPUlN6aGc?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPT09JcEN2WE03UnBfY3Rob3lmNkdlTmRQV002cmx3WGVZMk9WendBazhuRk5FMXJidWpESTlMLVRsZkV5S0tvdlRMamFvZTFvTVZNM0dac01RQUl3Z3JaSXlSQzZiU0JFbEotMzhkb3RHVVJKaUdDXzAyYjlOdjNGNnBkLXhVYjM2emxlUm9BbkRpWGt4eWZ5LTE5NWNQS2hfa1owSFF4bXVkQUZXZnJTNlk3Wm4zLU9lR3R0cHpB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
