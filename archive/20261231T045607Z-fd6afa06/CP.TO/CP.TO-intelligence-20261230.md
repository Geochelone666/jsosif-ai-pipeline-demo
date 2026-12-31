# CP.TO Intelligence Report

- ticker: **CP.TO**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/CP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:02:17.731642+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 10, 'rule': 0, 'ai': 5, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/CP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 10 unique headlines; 5 named publishers; 0 exact duplicates; 10 HTTPS source links; largest publisher share 30.0%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 133.6900 |
| Return 1D (%) | -0.6022 |
| Return 1W (%) | 0.3829 |
| Return 1M (%) | 0.1798 |
| Return YTD (%) | 33.1538 |
| Return 1Y (%) | 32.5087 |
| Annualized volatility (%) | 22.3116 |
| Beta vs SPY | 0.3628 |
| Max drawdown (%) | -11.9692 |
| Sharpe (rf=0) | 1.3783 |
| Downside deviation (rf=0, %) | 14.8875 |
| Sortino (rf=0) | 2.0657 |
| Historical VaR 95% (1D, %) | 1.8884 |
| Historical ES 95% (1D, %) | 3.0271 |
| Correlation vs SPY | 0.2577 |
| Tracking error vs SPY (%) | 23.9995 |
| P/E (trailing) | 30.66 |
| P/B | 2.54 |
| EV/EBITDA | 16.89 |
| Revenue growth (%) | 15.20 |
| Forward P/E (estimate) | 22.63 |
| Gross margin (%) | 52.76 |
| Operating margin (%) | 39.78 |
| Return on equity (%) | 8.27 |
| Free cash flow yield (%) | 2.35 |
| MA50 | 130.7272 |
| Close vs MA50 (%) | 2.2664 |
| MA200 | 123.6445 |
| Close vs MA200 (%) | 8.1245 |
| RSI (14, Wilder) | 57.2814 |
| MACD (12,26) | 0.4018 |
| MACD signal (9) | -0.0320 |
| MACD histogram | 0.4338 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CP.TO': 312, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 133.6900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.6022 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.3829 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.1798 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 33.1538 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 32.5087 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.3116 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8875 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.0657 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8884 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0271 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2577 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 23.9995 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3628 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -11.9692 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3783 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.6255 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.7640 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 39.7760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.2680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3544 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 30.6628 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.2814 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.4338 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.2664 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 8.1245 -> Clearly above the moving-average trend level.

## TAILWINDS

### North American freight momentum puts Canadian Pacific Kansas City Limited under the spotlight (TSX:CP)
- Summary: Freight momentum boosts CP.TO visibility.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQWHI1NzBEa1VJblR5TXNPQTFfejNuMnl2dEpfTmo4TTF6aTllUVB1VG83LTEtY1hWeE91MUlyMU1naC1waTdWaDFCSkRUTDE2VHdoMFF2ZkxUcmNXdEZJT0NPSUFOTkw1MHV1VWR0S19fWkRmZkoxSWdxMjh3aUdUVWw1UGpCSHF3aVNFc2lST0RUNkFmUkIwTkRuX3Jxa1lQNGJvOWlUN3RwbjZvMm11c01vOXRBelBjdGptU3NpYnI5bjhCeXduQzBLZG91eHph?oc=5>

### CPKC Holiday Train Raises $1.96 Million for Food Banks
- Summary: CPKC’s holiday train event raised $1.96M for food banks, boosting community goodwill.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxObU1yWU5nM21UOHZQOE0wanR4UXMzNDI1WU84N3hZazUwYVNvSnRxSnlLeUh1dWJ5S1RJRVdVdlh2OEFZcnhMdXc5bEdVLUpETXMzRGFib0N3RHV2ZUw2dmVvTkdUVWVjQzlYa1ZlQjQweURtcTk3Z1A3WUZ0RS14bUJWNnJGOHZETlRaQVE3LUtLQU0tNnNUWGppN25LeTdGWmhrcVUxNTlTTGtMTjlGZ0RZRk1TaFN1UVE?oc=5>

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

### CPKC to report fourth-quarter and full-year 2026 earnings results on January 27
- Summary: CPKC will announce Q4 and full-year 2026 earnings on Jan 27, potentially impacting stock price.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxObW96ZzBFb2gtTFdieS1EeFJ1WE9mSnl6RHhfeVdUU3VYX0dmU05ieXRQZ3hVRlB5VC1OdG1TX1JuRmdjbFJGUno3RWZQc3M4MVZhajBtNXl4MHQ3Nm9FbHMzQ24xNmRjU2x6VmNzQ3pUbENvc3BIZDlQYmFfcDhTa2FhUWtMMC12T1ZDTGs2ZTdKLTJvdWxHbUYwS3I?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CP.TO** | **30.66** | **2.54** | **16.89** | **15.20** | **116,360,904,704.00 CAD** | **32.51** |
| CNR.TO | 22.44 | 4.89 | 13.86 | 14.60 | 107,100,413,952.00 CAD | 34.18 |
| UNP | 22.71 | 7.86 | 15.14 | 15.30 | 173,033,832,448.00 USD | 27.43 |
| NSC | 27.78 | 4.45 | 15.54 | 13.60 | 74,440,220,672.00 USD | 16.17 |

Peers fetched as_of: 2026-12-30; CP.TO reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-30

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
- https://news.google.com/rss/articles/CBMiugFBVV95cUxObU1yWU5nM21UOHZQOE0wanR4UXMzNDI1WU84N3hZazUwYVNvSnRxSnlLeUh1dWJ5S1RJRVdVdlh2OEFZcnhMdXc5bEdVLUpETXMzRGFib0N3RHV2ZUw2dmVvTkdUVWVjQzlYa1ZlQjQweURtcTk3Z1A3WUZ0RS14bUJWNnJGOHZETlRaQVE3LUtLQU0tNnNUWGppN25LeTdGWmhrcVUxNTlTTGtMTjlGZ0RZRk1TaFN1UVE?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxQQVNTTmpfSDRoNDVZemxFbFRoWTdGcWNlYmRPWFNfVFdMN3QwTDhGTzNLdml2NmR4eGZCSXlrcUFkc0gtSHNVcW5HdkFNdmNFQmlBUTVNZG1TZFJNaW1CVVFBaUFQTGZQYUFFTFFrNU5TOUFBRzZJZGNObndDeWVHaTg1bzVPUlN6aGc?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPT09JcEN2WE03UnBfY3Rob3lmNkdlTmRQV002cmx3WGVZMk9WendBazhuRk5FMXJidWpESTlMLVRsZkV5S0tvdlRMamFvZTFvTVZNM0dac01RQUl3Z3JaSXlSQzZiU0JFbEotMzhkb3RHVVJKaUdDXzAyYjlOdjNGNnBkLXhVYjM2emxlUm9BbkRpWGt4eWZ5LTE5NWNQS2hfa1owSFF4bXVkQUZXZnJTNlk3Wm4zLU9lR3R0cHpB?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxObW96ZzBFb2gtTFdieS1EeFJ1WE9mSnl6RHhfeVdUU3VYX0dmU05ieXRQZ3hVRlB5VC1OdG1TX1JuRmdjbFJGUno3RWZQc3M4MVZhajBtNXl4MHQ3Nm9FbHMzQ24xNmRjU2x6VmNzQ3pUbENvc3BIZDlQYmFfcDhTa2FhUWtMMC12T1ZDTGs2ZTdKLTJvdWxHbUYwS3I?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
