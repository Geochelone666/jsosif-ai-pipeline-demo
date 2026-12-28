# CP.TO Intelligence Report

- ticker: **CP.TO**
- Report as_of: **2026-12-27**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/CP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-27**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-28T04:42:29.222314+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 1, 'ai': 7, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261227T041147Z-f08cca7a/CP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 8 named publishers; 0 exact duplicates; 15 HTTPS source links; largest publisher share 26.67%; oldest publication 2026-12-20

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 133.6000 |
| Return 1D (%) | 0.3154 |
| Return 1W (%) | 5.2051 |
| Return 1M (%) | 0.8378 |
| Return YTD (%) | 33.0642 |
| Return 1Y (%) | 32.1986 |
| Annualized volatility (%) | 22.3067 |
| Beta vs SPY | 0.3620 |
| Max drawdown (%) | -11.9692 |
| Sharpe (rf=0) | 1.3680 |
| Downside deviation (rf=0, %) | 14.8872 |
| Sortino (rf=0) | 2.0499 |
| Historical VaR 95% (1D, %) | 1.8884 |
| Historical ES 95% (1D, %) | 3.0271 |
| Correlation vs SPY | 0.2568 |
| Tracking error vs SPY (%) | 23.9984 |
| P/E (trailing) | 30.85 |
| P/B | 2.54 |
| EV/EBITDA | 16.88 |
| Revenue growth (%) | 15.20 |
| Forward P/E (estimate) | 22.61 |
| Gross margin (%) | 52.76 |
| Operating margin (%) | 39.78 |
| Return on equity (%) | 8.27 |
| Free cash flow yield (%) | 2.36 |
| MA50 | 130.2778 |
| Close vs MA50 (%) | 2.5501 |
| MA200 | 123.4083 |
| Close vs MA200 (%) | 8.2585 |
| RSI (14, Wilder) | 57.9372 |
| MACD (12,26) | -0.0730 |
| MACD signal (9) | -0.2333 |
| MACD histogram | 0.1603 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CP.TO': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 133.6000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3154 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 5.2051 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.8378 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 33.0642 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 32.1986 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.3067 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8872 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.0499 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8884 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0271 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2568 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 23.9984 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3620 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -11.9692 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3680 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.6102 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.7640 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 39.7760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.2680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3560 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 30.8545 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.9372 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1603 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.5501 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 8.2585 -> Clearly above the moving-average trend level.

## TAILWINDS

### Canadian Pacific Kansas City price target raised to $103 from $96 at Evercore ISI
- Summary: Canadian Pacific Kansas City price target raised to $103 from $96 at Evercore ISI
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxPOUFaSWU0aVFsRXlLYUVoT0hucXZOeV81RG92YXl1bTd0S1BtZVZTYUQxYy1ha1k4dkxPSG9TYU1KMk9LNFBhYVA0SGNJSHVHVWNOVnYwOWpLLUp4a1pUOVpBUE1jRXB4LXFvbkJMWUVZbm9xblZ2WEE0VnV1d1BuMTZRcmZ2N0NSODZYOG0wd1U0U2EtZ2xoeWtjNmtOYjVTeWlFQTBqb1VST1IxSXhLMzFibVFpa2IwRkVkR1RnWEJkSHJVN1AzUQ?oc=5>

### Canadian Pacific Kansas City Stock And 2 Trade Corridor Plays To Watch
- Summary: Highlights potential investment plays for CP.TO.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxOcGZ4MWtBUXFfUjNqR2ltUzB6cVk3bGxtd3NkV0xtLW9NLVNrWVNLQnZxNzA4UEJLOWpkcWl3bEVlSVF1dWZ2eWpqa3pES2pXU0MyQ09HZWlSa2o4Qm1YS1kxX2hveTZoM0N1ZkFCal9wbHRLRmdFTWpueXRBZXdSa1drLXFJN3BXcEhocUtNRHRtZ3F4Mmx5a29HeU5nSko2Z3RhZ09QMzRpVUxDOFdKYWxjNFFiWnNVZjFJTTJTRVJFbkphYnFZMWRMLVpVUW54NXg2ZnJMZ3dMcl9ValNHWkVoTzdzZ1ZKR0Q00gHwAUFVX3lxTE9xN0NoMC1XVFRoY01EWlp4NlcyQmpWTkdQOEVMbjhxRjN3UDRMaUVMT3hOSW15cWJzU2tuSFAzX1ZBSlptQkw3Tl9zbUU4VjZxUTNNQlhaVWRSRTBKbUl3VW0xLURrX0FyU1ByLTdma2JrdFl4azhka2E4MXQ4eS03YkREc0JxaEh6NkJJTjk1M0NBUUdPWWFldkF3TGNWUW5hT3dmMkVRTHMwRURFY3M2ZFBwcXhVNUdIU2lxY0MxLXQxTThCUlhwajZ6c00ybU1Ka1NSX1lEeDlIS3BuV2pBZGVhTVlNUUpCREVjaTFyMw?oc=5>

### North American freight momentum puts Canadian Pacific Kansas City Limited under the spotlight (TSX:CP)
- Summary: Freight momentum boosts CP.TO visibility.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQWHI1NzBEa1VJblR5TXNPQTFfejNuMnl2dEpfTmo4TTF6aTllUVB1VG83LTEtY1hWeE91MUlyMU1naC1waTdWaDFCSkRUTDE2VHdoMFF2ZkxUcmNXdEZJT0NPSUFOTkw1MHV1VWR0S19fWkRmZkoxSWdxMjh3aUdUVWw1UGpCSHF3aVNFc2lST0RUNkFmUkIwTkRuX3Jxa1lQNGJvOWlUN3RwbjZvMm11c01vOXRBelBjdGptU3NpYnI5bjhCeXduQzBLZG91eHph?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Canadian Pacific Kansas City stock holds steady amid consolidation near C$136.58 resistance
- Summary: Stock price remains flat near resistance level.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQQVNTTmpfSDRoNDVZemxFbFRoWTdGcWNlYmRPWFNfVFdMN3QwTDhGTzNLdml2NmR4eGZCSXlrcUFkc0gtSHNVcW5HdkFNdmNFQmlBUTVNZG1TZFJNaW1CVVFBaUFQTGZQYUFFTFFrNU5TOUFBRzZJZGNObndDeWVHaTg1bzVPUlN6aGc?oc=5>

### CPKC to report fourth-quarter and full-year 2026 earnings results on January 27
- Summary: CP.TO earnings announcement scheduled.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQN3FGMGpyX2NzcUwyODUtQl9tN1VXNnVxalpCRjJ1aVE5aXoyUi1VZndQQ2tiU0p4VW83X0FSaFItVEEwMFBKb0JqTGd3TURCT29YWXdVeGJNdHJHck91aFRURHpYY2QyemF2XzNlRl9RQmpXc0Rab3ZFcGV0cG5IMk4wWGg1dFVDdnI2eDR2MmdNUW1welRQWmFudnc?oc=5>

### CPKC Sets Jan. 27, 2027 for Q4 and Full-Year 2026 Results
- Summary: CP.TO Q4 and full-year results release date.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPT09JcEN2WE03UnBfY3Rob3lmNkdlTmRQV002cmx3WGVZMk9WendBazhuRk5FMXJidWpESTlMLVRsZkV5S0tvdlRMamFvZTFvTVZNM0dac01RQUl3Z3JaSXlSQzZiU0JFbEotMzhkb3RHVVJKaUdDXzAyYjlOdjNGNnBkLXhVYjM2emxlUm9BbkRpWGt4eWZ5LTE5NWNQS2hfa1owSFF4bXVkQUZXZnJTNlk3Wm4zLU9lR3R0cHpB?oc=5>

### The S&P/TSX Composite’s Next Test Puts Canadian Pacific Kansas City Limited (TSX:CP) as S&P/TSX Composite Rotation Tests the Outlook
- Summary: Market move: CP.TO may be affected by TSX rotation, potentially impacting its stock price.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxNUGluNjY2UGRmdUZRaFhQa21KRllkQ3NTTldubV82Qk5PMDZCalZFTVRidjNPMUF3dFNpRnduaGNUS1F4b0JIUjZYaWRsUkw3U05UMHJaQ3dES0RfNVNYRENZSDJia2pLZEIzNUd3ZkV4ZmRBcV9sZGdFWTVySVgwaGJYSmgtM1d0Um1zVVlXLUJVQUdWY1JuVDd5ZzlVckEtR25PTndxdFJzM1h0bFEzbERHemZLQ2VtZW4zNTRnbU4xZ1VqMFFvNjhLNEtQTERMbUVqaUYtTE1aYkhpTEI4LXlJQ0NMcFVQMVZfMWNvM1ZyUQ?oc=5>

## RISKS

### Is Canadian Pacific Kansas City (TSX:CP) Already Overvalued On Cash Flow?
- Summary: Questioning CP's valuation based on cash flow metrics.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQQUdCMnZuUVRrNmFMU2hMLW0wdU5FMHc5NEJXYkxNSlJLTUpqcDNsUmlBRXI0MVVaSG8tN0lKeXhWS1llZVRrNzh5Y1J0S1NJV0gxRkktTTZnS3ZaajdWVTN1QTREbFRVWlNWaUdtaEw3NV9LYUpGQXYxX2pNeHluQVhUeE9pMHBLVFk5TmpJc2owSWdjZVVsMEQyYlgzdw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CP.TO** | **30.85** | **2.54** | **16.88** | **15.20** | **116,282,572,800.00 CAD** | **32.20** |
| CNR.TO | 22.20 | 4.84 | 13.74 | 14.60 | 105,954,983,936.00 CAD | 33.87 |
| UNP | 22.63 | 7.83 | 15.09 | 15.30 | 172,392,054,784.00 USD | 25.88 |
| NSC | 27.87 | 4.46 | 15.58 | 13.60 | 74,673,823,744.00 USD | 15.50 |

Peers fetched as_of: 2026-12-27; CP.TO reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-27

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

- https://news.google.com/rss/articles/CBMiyAFBVV95cUxPOUFaSWU0aVFsRXlLYUVoT0hucXZOeV81RG92YXl1bTd0S1BtZVZTYUQxYy1ha1k4dkxPSG9TYU1KMk9LNFBhYVA0SGNJSHVHVWNOVnYwOWpLLUp4a1pUOVpBUE1jRXB4LXFvbkJMWUVZbm9xblZ2WEE0VnV1d1BuMTZRcmZ2N0NSODZYOG0wd1U0U2EtZ2xoeWtjNmtOYjVTeWlFQTBqb1VST1IxSXhLMzFibVFpa2IwRkVkR1RnWEJkSHJVN1AzUQ?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxOcGZ4MWtBUXFfUjNqR2ltUzB6cVk3bGxtd3NkV0xtLW9NLVNrWVNLQnZxNzA4UEJLOWpkcWl3bEVlSVF1dWZ2eWpqa3pES2pXU0MyQ09HZWlSa2o4Qm1YS1kxX2hveTZoM0N1ZkFCal9wbHRLRmdFTWpueXRBZXdSa1drLXFJN3BXcEhocUtNRHRtZ3F4Mmx5a29HeU5nSko2Z3RhZ09QMzRpVUxDOFdKYWxjNFFiWnNVZjFJTTJTRVJFbkphYnFZMWRMLVpVUW54NXg2ZnJMZ3dMcl9ValNHWkVoTzdzZ1ZKR0Q00gHwAUFVX3lxTE9xN0NoMC1XVFRoY01EWlp4NlcyQmpWTkdQOEVMbjhxRjN3UDRMaUVMT3hOSW15cWJzU2tuSFAzX1ZBSlptQkw3Tl9zbUU4VjZxUTNNQlhaVWRSRTBKbUl3VW0xLURrX0FyU1ByLTdma2JrdFl4azhka2E4MXQ4eS03YkREc0JxaEh6NkJJTjk1M0NBUUdPWWFldkF3TGNWUW5hT3dmMkVRTHMwRURFY3M2ZFBwcXhVNUdIU2lxY0MxLXQxTThCUlhwajZ6c00ybU1Ka1NSX1lEeDlIS3BuV2pBZGVhTVlNUUpCREVjaTFyMw?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxQWHI1NzBEa1VJblR5TXNPQTFfejNuMnl2dEpfTmo4TTF6aTllUVB1VG83LTEtY1hWeE91MUlyMU1naC1waTdWaDFCSkRUTDE2VHdoMFF2ZkxUcmNXdEZJT0NPSUFOTkw1MHV1VWR0S19fWkRmZkoxSWdxMjh3aUdUVWw1UGpCSHF3aVNFc2lST0RUNkFmUkIwTkRuX3Jxa1lQNGJvOWlUN3RwbjZvMm11c01vOXRBelBjdGptU3NpYnI5bjhCeXduQzBLZG91eHph?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxQQVNTTmpfSDRoNDVZemxFbFRoWTdGcWNlYmRPWFNfVFdMN3QwTDhGTzNLdml2NmR4eGZCSXlrcUFkc0gtSHNVcW5HdkFNdmNFQmlBUTVNZG1TZFJNaW1CVVFBaUFQTGZQYUFFTFFrNU5TOUFBRzZJZGNObndDeWVHaTg1bzVPUlN6aGc?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQN3FGMGpyX2NzcUwyODUtQl9tN1VXNnVxalpCRjJ1aVE5aXoyUi1VZndQQ2tiU0p4VW83X0FSaFItVEEwMFBKb0JqTGd3TURCT29YWXdVeGJNdHJHck91aFRURHpYY2QyemF2XzNlRl9RQmpXc0Rab3ZFcGV0cG5IMk4wWGg1dFVDdnI2eDR2MmdNUW1welRQWmFudnc?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPT09JcEN2WE03UnBfY3Rob3lmNkdlTmRQV002cmx3WGVZMk9WendBazhuRk5FMXJidWpESTlMLVRsZkV5S0tvdlRMamFvZTFvTVZNM0dac01RQUl3Z3JaSXlSQzZiU0JFbEotMzhkb3RHVVJKaUdDXzAyYjlOdjNGNnBkLXhVYjM2emxlUm9BbkRpWGt4eWZ5LTE5NWNQS2hfa1owSFF4bXVkQUZXZnJTNlk3Wm4zLU9lR3R0cHpB?oc=5
- https://news.google.com/rss/articles/CBMi8gFBVV95cUxNUGluNjY2UGRmdUZRaFhQa21KRllkQ3NTTldubV82Qk5PMDZCalZFTVRidjNPMUF3dFNpRnduaGNUS1F4b0JIUjZYaWRsUkw3U05UMHJaQ3dES0RfNVNYRENZSDJia2pLZEIzNUd3ZkV4ZmRBcV9sZGdFWTVySVgwaGJYSmgtM1d0Um1zVVlXLUJVQUdWY1JuVDd5ZzlVckEtR25PTndxdFJzM1h0bFEzbERHemZLQ2VtZW4zNTRnbU4xZ1VqMFFvNjhLNEtQTERMbUVqaUYtTE1aYkhpTEI4LXlJQ0NMcFVQMVZfMWNvM1ZyUQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQQUdCMnZuUVRrNmFMU2hMLW0wdU5FMHc5NEJXYkxNSlJLTUpqcDNsUmlBRXI0MVVaSG8tN0lKeXhWS1llZVRrNzh5Y1J0S1NJV0gxRkktTTZnS3ZaajdWVTN1QTREbFRVWlNWaUdtaEw3NV9LYUpGQXYxX2pNeHluQVhUeE9pMHBLVFk5TmpJc2owSWdjZVVsMEQyYlgzdw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
