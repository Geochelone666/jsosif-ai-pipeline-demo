# NVAX Intelligence Report

- ticker: **NVAX**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/NVAX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVAX/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T03:50:31.940437+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 10, 'rule': 4, 'ai': 3, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/NVAX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 10 unique headlines; 7 named publishers; 0 exact duplicates; 10 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 7.1900 |
| Return 1D (%) | -4.1333 |
| Return 1W (%) | -3.4899 |
| Return 1M (%) | -9.6734 |
| Return YTD (%) | 6.9941 |
| Return 1Y (%) | 7.6347 |
| Annualized volatility (%) | 74.3208 |
| Beta vs SPY | 1.8277 |
| Max drawdown (%) | -45.8658 |
| Sharpe (rf=0) | 0.4584 |
| Downside deviation (rf=0, %) | 44.6202 |
| Sortino (rf=0) | 0.7635 |
| Historical VaR 95% (1D, %) | 6.0826 |
| Historical ES 95% (1D, %) | 8.3779 |
| Correlation vs SPY | 0.3897 |
| Tracking error vs SPY (%) | 69.6904 |
| P/E (trailing) | N/A |
| P/B | -5.47 |
| EV/EBITDA | -15.46 |
| Revenue growth (%) | -3.00 |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | 5.30 |
| Operating margin (%) | -16.98 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 0.99 |
| MA50 | 9.2806 |
| Close vs MA50 (%) | -22.5266 |
| MA200 | 9.1753 |
| Close vs MA200 (%) | -21.6379 |
| RSI (14, Wilder) | 36.6656 |
| MACD (12,26) | -0.5154 |
| MACD signal (9) | -0.5231 |
| MACD histogram | 0.0077 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVAX': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 7.1900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -4.1333 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.4899 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -9.6734 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 6.9941 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 7.6347 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 74.3208 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 44.6202 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.7635 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 6.0826 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 8.3779 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3897 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 69.6904 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.8277 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -45.8658 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4584 -> Modest risk-adjusted return.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 5.2970 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: -16.9770 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9909 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 36.6656 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0077 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -22.5266 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -21.6379 -> Clearly below the moving-average trend level.

## TAILWINDS

### Novavax gains as Pfizer expands licensing deal (NVAX:NASDAQ)
- Summary: Novavax gains as Pfizer expands licensing deal (NVAX:NASDAQ)
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxPRmxGSDRGbGt6OXpfRU93VXhzTFoxWFVxMUV5c0hqSGE0RFJJczZsekl5WW9IX29LYVF4bWZHU1RwQjRZZE9NZFNxcWZRR0tIWGJFY0ZreEloSlZyblFaZVIySUljZTYyVV9ZdGZrYmhseFhIejl0X1lTcTNNLVkxMlJFR3pZOHRw?oc=5>

### Novavax (NVAX) Stock Rises as Pfizer Picks a Second Matrix-M Disease Area
- Summary: Novavax (NVAX) Stock Rises as Pfizer Picks a Second Matrix-M Disease Area
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQcGUwWUxDbV9XeWNoYVZCa3BBWU01MjlBWlFBNVA2eDgyYUFzQnhUeWltZXlKS3BNLXBuWFEtb05oN1ZuUF9PN0JFVjdJcUZMWVRMeVR3U0dzbUg4Y2Zzdk9tbEVPUzB2RjdsSjZ0QkZNck1SR0NySmJoOVRkbFRUNElUdHRtaVRSZVc4cVFGLTN4djZMU0hmbXZOQzdqai12NDNReXFULTNVUXhuZnc?oc=5>

## HEADWINDS

No items in this run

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

### Novavax Stock Has The Bull Case Changed After Pfizer Expanded Matrix M License
- Summary: Novavax’s bull case improves as Pfizer expands its Matrix M license, signaling stronger partnership prospects.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNTFMtNkdRNlZrVmdoZll2OG1yS2xKSXpXUnJLZVRJMkdyZVdlZm1ETFQySWNEQ1V0RGh2YmZrRXI2OUVXWmdnR1FlNHhJbWQ0enRIZElSRVZfdEZKdThpVHF0UHZqcmt5S3Z6T05CVXgwb3JfQUxCVWVzakRRS2drcktpVUFJWkZmUmV6VUFaQnloTGZ1S3MxOGNqdUI?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVAX** | **N/A** | **-5.47** | **-15.46** | **-3.00** | **1,186,414,720.00 USD** | **7.63** |
| MRNA | N/A | 14.23 | -54.11 | 29.20 | 97,416,536,064.00 USD | 677.90 |
| BNTX | N/A | 1.06 | -7.61 | -15.10 | 21,073,895,424.00 USD | -7.06 |
| GSK | 16.68 | 3.82 | 10.13 | 4.00 | 96,480,854,016.00 USD | 2.67 |

Peers fetched as_of: 2026-12-18; NVAX reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-05
- Next expected earnings: 2027-02-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-18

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
- https://news.google.com/rss/articles/CBMirwFBVV95cUxOaGt1M2ZEZVVXT1F4T3RuNlQtcXVJbXNVVlB1RWdoWUU5c3hyT2w5cTlBaVZPd2lFblNMeVBXS0NoVnZVRHJiOFY4ZTNqUzRNSGNRRFhSNzlFRllJdHB4MGN3RVZWbjNTUVpRS0pGSmtoaDNPc201R2RBT1hXQzlValVuV05JVDk1aXo4VTU5WUhHUXZwYWhwTlZ3QTlUZWhaUVhDeU5fbmlXU2UwUy1F?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQRFAyU0drc2t1YWY0eFp3QWlzcGtEdjFvekgxb2txd0ozcjZHMEtIb200bTF2aXNBc1lGMEsyWDVFb2FZT0VnRk1xdFkxVXRxN2NRWWFXakpGRG1EUjBfTVZ2eTlVbU11TklYSUFjM2l3RFM2MTN2bGlBcDE0ZjdnVGduSWEybDZ5U25yeFJvaDl0M1V2T3RMdVJTYXdsTFlnUk9nVA?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxNZWJqTDBkV09VLUJmRlJhRjNCcXpoMDQ3YjFOQ0lrT2k5Yi0yd0QwU0s1bVhxZjZNTGxDNmNteHdneE9la3ZRZnljNXB5cDNDNXd2ZFFOSVFmTGdBajBCaHRHTWFxVjZ0Yl9Wckl2ZGxwWGV0VGtBWU93bW5DdFc5YmkwbzlOQWFZVzA3U2JqRlUteXBjeEltWDBKR09QSVpua3o3R2tyRHU1WkltWWtxOGNfU0ZKZXJTbWhSb1k1eEx4bW9pZzhaSU5nT3JUZko1aDJVSlVhUFjSAd4BQVVfeXFMTjFPVVI4T0ZFSXFPUnVya01RUHBONFBJUnlWekxIdTBqVHhlWS1rdU1CbEFKaU5RR1UxV2d1Mkg5LU54cTJqOEpFTEFfb1lTQjdEUUZpY1lZWXVBV0pTZ0R4S3MyOGV5SGJaTWktbmFIR3UxMWttZk1sWllrMGMzbXc5RGJPMFhOZVBBd0NBNFNXXzZRQmtBN1ZfMnJDaUlUcXV4RGdiMGE2d3czQlFiaUJMWUNBci01VXRSSWZiVnJsbndPUFpPR0dGTDNLUkxudGdHb0lLNzVHNXVQaFZB?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPSGNraUNVb3dHWG5Uak4wUmctSUhNV1BQMDlEYlMwdHF4ZGViQkxDeFNmLXM2OWRmRjhnOVhZckxBeTBkS0FHOTRQMnNvS3Jxb09SUVZwRExIWEgyaFEwdXlycWRoMkhKNkR5cFZBcGo3TUdmRklxQjlhbFRsRGhaSVFjbUZYX2FxbkNzamhsdGVNb0EtdlBFb2V6WkZ1MlByN2lHbXhnczM?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNTFMtNkdRNlZrVmdoZll2OG1yS2xKSXpXUnJLZVRJMkdyZVdlZm1ETFQySWNEQ1V0RGh2YmZrRXI2OUVXWmdnR1FlNHhJbWQ0enRIZElSRVZfdEZKdThpVHF0UHZqcmt5S3Z6T05CVXgwb3JfQUxCVWVzakRRS2drcktpVUFJWkZmUmV6VUFaQnloTGZ1S3MxOGNqdUI?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
