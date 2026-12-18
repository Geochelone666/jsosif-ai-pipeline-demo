# NVAX Intelligence Report

- ticker: **NVAX**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/NVAX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVAX/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:17:51.037084+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 4, 'ai': 3, 'unknown': 1, 'irrelevant': 1})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/NVAX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 7 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 22.22%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 7.5000 |
| Return 1D (%) | 8.0692 |
| Return 1W (%) | -1.4455 |
| Return 1M (%) | -5.7789 |
| Return YTD (%) | 11.6071 |
| Return 1Y (%) | 14.8545 |
| Annualized volatility (%) | 74.2278 |
| Beta vs SPY | 1.8703 |
| Max drawdown (%) | -45.8658 |
| Sharpe (rf=0) | 0.5459 |
| Downside deviation (rf=0, %) | 44.4276 |
| Sortino (rf=0) | 0.9121 |
| Historical VaR 95% (1D, %) | 6.0826 |
| Historical ES 95% (1D, %) | 8.3779 |
| Correlation vs SPY | 0.3980 |
| Tracking error vs SPY (%) | 69.4683 |
| P/E (trailing) | N/A |
| P/B | -5.71 |
| EV/EBITDA | -16.38 |
| Revenue growth (%) | -3.00 |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | 5.30 |
| Operating margin (%) | -16.98 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 0.95 |
| MA50 | 9.3570 |
| Close vs MA50 (%) | -19.8461 |
| MA200 | 9.1893 |
| Close vs MA200 (%) | -18.3838 |
| RSI (14, Wilder) | 40.0494 |
| MACD (12,26) | -0.5201 |
| MACD signal (9) | -0.5250 |
| MACD histogram | 0.0050 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVAX': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 7.5000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 8.0692 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.4455 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.7789 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 11.6071 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 14.8545 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 74.2278 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 44.4276 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.9121 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 6.0826 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 8.3779 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3980 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 69.4683 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.8703 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -45.8658 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5459 -> Modest risk-adjusted return.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 5.2970 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: -16.9770 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9499 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 40.0494 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0050 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -19.8461 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -18.3838 -> Clearly below the moving-average trend level.

## TAILWINDS

### Novavax gains as Pfizer expands licensing deal (NVAX:NASDAQ)
- Summary: Novavax gains as Pfizer expands licensing deal (NVAX:NASDAQ)
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxPRmxGSDRGbGt6OXpfRU93VXhzTFoxWFVxMUV5c0hqSGE0RFJJczZsekl5WW9IX29LYVF4bWZHU1RwQjRZZE9NZFNxcWZRR0tIWGJFY0ZreEloSlZyblFaZVIySUljZTYyVV9ZdGZrYmhseFhIejl0X1lTcTNNLVkxMlJFR3pZOHRw?oc=5>

### Novavax (NVAX) Stock Rises as Pfizer Picks a Second Matrix-M Disease Area
- Summary: Novavax (NVAX) Stock Rises as Pfizer Picks a Second Matrix-M Disease Area
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQcGUwWUxDbV9XeWNoYVZCa3BBWU01MjlBWlFBNVA2eDgyYUFzQnhUeWltZXlKS3BNLXBuWFEtb05oN1ZuUF9PN0JFVjdJcUZMWVRMeVR3U0dzbUg4Y2Zzdk9tbEVPUzB2RjdsSjZ0QkZNck1SR0NySmJoOVRkbFRUNElUdHRtaVRSZVc4cVFGLTN4djZMU0hmbXZOQzdqai12NDNReXFULTNVUXhuZnc?oc=5>

### Novavax Gains Second Pfizer Matrix-M License Field, Eligible For Up To $500M In Milestones
- Summary: Novavax secured a second Pfizer Matrix‑M license, opening up potential milestone payments up to $500M.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxPNVZPb3NmUDVXMElnR2tvVnZpbXNmRnN2dHJzWXZjZTA4WGcyZTBPYVV4SVlDcnA3ZmdjNEd4eTdOcEVOTGZzV1BVMnhfWEZNVHhjMVVQT0RacldRWGd1LTBUclNKM1lmVEJ1U1JkSVpyRG1pNzJTbnhBMzMwczNFTGpKS21RMzV0cWZXYkk5b1VCenh1b0Q5OGRmQ1hMR1hvS3NnS01waTJ2Y0VGX0NDRklraHI5Qk01OGprbG02VWxMM3NSQjdJNjVlbVd6Q1hiMnlsQ2VTcjc4ZnZsWFJUd3J6TQ?oc=5>

## HEADWINDS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## CATALYSTS

### Novavax Announces that Pfizer has Exercised its Second Field Option Under Matrix-M® Adjuvant License Agreement
- Summary: Novavax Announces that Pfizer has Exercised its Second Field Option Under Matrix-M® Adjuvant License Agreement
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxOaGt1M2ZEZVVXT1F4T3RuNlQtcXVJbXNVVlB1RWdoWUU5c3hyT2w5cTlBaVZPd2lFblNMeVBXS0NoVnZVRHJiOFY4ZTNqUzRNSGNRRFhSNzlFRllJdHB4MGN3RVZWbjNTUVpRS0pGSmtoaDNPc201R2RBT1hXQzlValVuV05JVDk1aXo4VTU5WUhHUXZwYWhwTlZ3QTlUZWhaUVhDeU5fbmlXU2UwUy1F?oc=5>

### Novavax (NVAX) general counsel Casey acquired 41,899 shares
- Summary: Novavax (NVAX) general counsel Casey acquired 41,899 shares
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQRFAyU0drc2t1YWY0eFp3QWlzcGtEdjFvekgxb2txd0ozcjZHMEtIb200bTF2aXNBc1lGMEsyWDVFb2FZT0VnRk1xdFkxVXRxN2NRWWFXakpGRG1EUjBfTVZ2eTlVbU11TklYSUFjM2l3RFM2MTN2bGlBcDE0ZjdnVGduSWEybDZ5U25yeFJvaDl0M1V2T3RMdVJTYXdsTFlnUk9nVA?oc=5>

### Novavax (NVAX) Stock Looks Pricey Against Its Current Sales Base
- Summary: Analysts note NVAX’s valuation appears high relative to current sales, suggesting potential downside pressure.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxNZWJqTDBkV09VLUJmRlJhRjNCcXpoMDQ3YjFOQ0lrT2k5Yi0yd0QwU0s1bVhxZjZNTGxDNmNteHdneE9la3ZRZnljNXB5cDNDNXd2ZFFOSVFmTGdBajBCaHRHTWFxVjZ0Yl9Wckl2ZGxwWGV0VGtBWU93bW5DdFc5YmkwbzlOQWFZVzA3U2JqRlUteXBjeEltWDBKR09QSVpua3o3R2tyRHU1WkltWWtxOGNfU0ZKZXJTbWhSb1k1eEx4bW9pZzhaSU5nT3JUZko1aDJVSlVhUFjSAd4BQVVfeXFMTjFPVVI4T0ZFSXFPUnVya01RUHBONFBJUnlWekxIdTBqVHhlWS1rdU1CbEFKaU5RR1UxV2d1Mkg5LU54cTJqOEpFTEFfb1lTQjdEUUZpY1lZWXVBV0pTZ0R4S3MyOGV5SGJaTWktbmFIR3UxMWttZk1sWllrMGMzbXc5RGJPMFhOZVBBd0NBNFNXXzZRQmtBN1ZfMnJDaUlUcXV4RGdiMGE2d3czQlFiaUJMWUNBci01VXRSSWZiVnJsbndPUFpPR0dGTDNLUkxudGdHb0lLNzVHNXVQaFZB?oc=5>

### Novavax Withholds 18,998 of Casey’s Shares for Vesting Taxes
- Summary: Novavax is withholding 18,998 shares from Casey to cover vesting taxes, a routine corporate action affecting share distribution.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPSGNraUNVb3dHWG5Uak4wUmctSUhNV1BQMDlEYlMwdHF4ZGViQkxDeFNmLXM2OWRmRjhnOVhZckxBeTBkS0FHOTRQMnNvS3Jxb09SUVZwRExIWEgyaFEwdXlycWRoMkhKNkR5cFZBcGo3TUdmRklxQjlhbFRsRGhaSVFjbUZYX2FxbkNzamhsdGVNb0EtdlBFb2V6WkZ1MlByN2lHbXhnczM?oc=5>

## RISKS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVAX** | **N/A** | **-5.71** | **-16.38** | **-3.00** | **1,237,567,616.00 USD** | **14.85** |
| MRNA | N/A | 14.30 | -54.40 | 29.20 | 97,938,505,728.00 USD | 638.81 |
| BNTX | N/A | 1.08 | -7.92 | -15.10 | 21,391,243,264.00 USD | -9.81 |
| GSK | 16.69 | 3.85 | 10.19 | 4.00 | 97,206,419,456.00 USD | 2.55 |

Peers fetched as_of: 2026-12-17; NVAX reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-05
- Next expected earnings: 2027-02-25 (yfinance; expected dates may change)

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
- Filing date: 2026-11-05
- Revenue (latest available single quarter): 68,298,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): -31,376,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1000694/000100069426000022/nvax-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiiAFBVV95cUxPRmxGSDRGbGt6OXpfRU93VXhzTFoxWFVxMUV5c0hqSGE0RFJJczZsekl5WW9IX29LYVF4bWZHU1RwQjRZZE9NZFNxcWZRR0tIWGJFY0ZreEloSlZyblFaZVIySUljZTYyVV9ZdGZrYmhseFhIejl0X1lTcTNNLVkxMlJFR3pZOHRw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxQcGUwWUxDbV9XeWNoYVZCa3BBWU01MjlBWlFBNVA2eDgyYUFzQnhUeWltZXlKS3BNLXBuWFEtb05oN1ZuUF9PN0JFVjdJcUZMWVRMeVR3U0dzbUg4Y2Zzdk9tbEVPUzB2RjdsSjZ0QkZNck1SR0NySmJoOVRkbFRUNElUdHRtaVRSZVc4cVFGLTN4djZMU0hmbXZOQzdqai12NDNReXFULTNVUXhuZnc?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxPNVZPb3NmUDVXMElnR2tvVnZpbXNmRnN2dHJzWXZjZTA4WGcyZTBPYVV4SVlDcnA3ZmdjNEd4eTdOcEVOTGZzV1BVMnhfWEZNVHhjMVVQT0RacldRWGd1LTBUclNKM1lmVEJ1U1JkSVpyRG1pNzJTbnhBMzMwczNFTGpKS21RMzV0cWZXYkk5b1VCenh1b0Q5OGRmQ1hMR1hvS3NnS01waTJ2Y0VGX0NDRklraHI5Qk01OGprbG02VWxMM3NSQjdJNjVlbVd6Q1hiMnlsQ2VTcjc4ZnZsWFJUd3J6TQ?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxOaGt1M2ZEZVVXT1F4T3RuNlQtcXVJbXNVVlB1RWdoWUU5c3hyT2w5cTlBaVZPd2lFblNMeVBXS0NoVnZVRHJiOFY4ZTNqUzRNSGNRRFhSNzlFRllJdHB4MGN3RVZWbjNTUVpRS0pGSmtoaDNPc201R2RBT1hXQzlValVuV05JVDk1aXo4VTU5WUhHUXZwYWhwTlZ3QTlUZWhaUVhDeU5fbmlXU2UwUy1F?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQRFAyU0drc2t1YWY0eFp3QWlzcGtEdjFvekgxb2txd0ozcjZHMEtIb200bTF2aXNBc1lGMEsyWDVFb2FZT0VnRk1xdFkxVXRxN2NRWWFXakpGRG1EUjBfTVZ2eTlVbU11TklYSUFjM2l3RFM2MTN2bGlBcDE0ZjdnVGduSWEybDZ5U25yeFJvaDl0M1V2T3RMdVJTYXdsTFlnUk9nVA?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxNZWJqTDBkV09VLUJmRlJhRjNCcXpoMDQ3YjFOQ0lrT2k5Yi0yd0QwU0s1bVhxZjZNTGxDNmNteHdneE9la3ZRZnljNXB5cDNDNXd2ZFFOSVFmTGdBajBCaHRHTWFxVjZ0Yl9Wckl2ZGxwWGV0VGtBWU93bW5DdFc5YmkwbzlOQWFZVzA3U2JqRlUteXBjeEltWDBKR09QSVpua3o3R2tyRHU1WkltWWtxOGNfU0ZKZXJTbWhSb1k1eEx4bW9pZzhaSU5nT3JUZko1aDJVSlVhUFjSAd4BQVVfeXFMTjFPVVI4T0ZFSXFPUnVya01RUHBONFBJUnlWekxIdTBqVHhlWS1rdU1CbEFKaU5RR1UxV2d1Mkg5LU54cTJqOEpFTEFfb1lTQjdEUUZpY1lZWXVBV0pTZ0R4S3MyOGV5SGJaTWktbmFIR3UxMWttZk1sWllrMGMzbXc5RGJPMFhOZVBBd0NBNFNXXzZRQmtBN1ZfMnJDaUlUcXV4RGdiMGE2d3czQlFiaUJMWUNBci01VXRSSWZiVnJsbndPUFpPR0dGTDNLUkxudGdHb0lLNzVHNXVQaFZB?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPSGNraUNVb3dHWG5Uak4wUmctSUhNV1BQMDlEYlMwdHF4ZGViQkxDeFNmLXM2OWRmRjhnOVhZckxBeTBkS0FHOTRQMnNvS3Jxb09SUVZwRExIWEgyaFEwdXlycWRoMkhKNkR5cFZBcGo3TUdmRklxQjlhbFRsRGhaSVFjbUZYX2FxbkNzamhsdGVNb0EtdlBFb2V6WkZ1MlByN2lHbXhnczM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
