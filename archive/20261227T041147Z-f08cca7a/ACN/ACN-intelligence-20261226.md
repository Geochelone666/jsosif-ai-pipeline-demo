# ACN Intelligence Report

- ticker: **ACN**
- Report as_of: **2026-12-26**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/ACN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ACN/key-statistics/
- AI analysis snapshot as_of: **2026-12-26**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-27T04:15:21.385487+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 10, 'rule': 1, 'ai': 4, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261226T043053Z-d5633168/ACN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 10 unique headlines; 8 named publishers; 1 exact duplicates; 10 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-12-19

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 225.7600 |
| Return 1D (%) | 0.8352 |
| Return 1W (%) | 5.5052 |
| Return 1M (%) | -2.8237 |
| Return YTD (%) | -13.4325 |
| Return 1Y (%) | -13.9712 |
| Annualized volatility (%) | 51.6312 |
| Beta vs SPY | -0.0179 |
| Max drawdown (%) | -56.5068 |
| Sharpe (rf=0) | -0.0336 |
| Downside deviation (rf=0, %) | 36.3057 |
| Sortino (rf=0) | -0.0478 |
| Historical VaR 95% (1D, %) | 4.7185 |
| Historical ES 95% (1D, %) | 6.8166 |
| Correlation vs SPY | -0.0055 |
| Tracking error vs SPY (%) | 54.0937 |
| P/E (trailing) | 16.03 |
| P/B | 4.18 |
| EV/EBITDA | 10.44 |
| Revenue growth (%) | 3.70 |
| Forward P/E (estimate) | 14.42 |
| Gross margin (%) | 32.08 |
| Operating margin (%) | 16.48 |
| Return on equity (%) | 26.72 |
| Free cash flow yield (%) | 7.13 |
| MA50 | 240.3010 |
| Close vs MA50 (%) | -6.0512 |
| MA200 | 190.0296 |
| Close vs MA200 (%) | 18.8026 |
| RSI (14, Wilder) | 45.5412 |
| MACD (12,26) | -4.4127 |
| MACD signal (9) | -2.9231 |
| MACD histogram | -1.4895 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ACN': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 225.7600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.8352 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 5.5052 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.8237 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -13.4325 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -13.9712 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 51.6312 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 36.3057 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0478 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7185 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.8166 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0055 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 54.0937 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0179 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -56.5068 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0336 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.4192 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 32.0760 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.4760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 26.7200 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.1339 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.0341 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.5412 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.4895 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.0512 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 18.8026 -> Clearly above the moving-average trend level.

## TAILWINDS

### Accenture PLC (ACN)'s True Worth: Is the Stock Really Undervalued?
- Summary: Questions whether Accenture shares are undervalued by the market.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQWWxoYzVsejEtRkZCNkxScFg3SDRBalgtY1FmMjZ2Z2RseHVjQmRueWFvQTF0RHo3LUtSWVRtbW42TW9VczUxMFltTm5LNTRvNld0MnR4ZDZaNTh0dFNWV0RMZzRRQ1lYY2Y2dkVGZ1hDdXVKdmhGZ3ZCdl9fZTNCS0VWVDU5c2JlMzRTLVlKOXVFT0xCOUZEMVZvc2hhejB1c0E?oc=5>

### Accenture (ACN), What Is Behind The Fresh Attention?
- Summary: Explores reasons for recent investor interest in Accenture.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxQSHAyQzNOYnF0RThueVFNd3ViQkhFa1doaGVLNjVla04xMzBYNVBsVHVGUTBnX0NBcTV1Mk1jVjhjbVRBOFJ0Z2ZXdTc1SFpPdUNERXB5ejNFakxBb3R0Um1QdWJHSFdxQjJ6ODhCSFVsWkhHSFhaY3REYnJDd1dTTHpBZG5PTGlDLXM2YklsZlppazhBUXJuaVRZeENRMGptTVR6VVNrVk56eVQzVkd3M1loWUxuQdIBuwFBVV95cUxPTDZRNWRMb3AxYjB0Z01ETTVsbi0wY3BXSW1BUFd5RXEtdWhrYUpSYVpCVFFLcWZJNS1HeEc2U0pDWUZaX1UwVDNEbjBodWhEX0NMMnhvU09QUlNaR3F6d2xEV29ySEprY2lqRmxXdlBjc2VGNjY0dlp6S3lmVHhpS09mc3lyaG1BSGx3eDFTeVI3Z3Z0c3c2SjZrWVk2UG5zWTU0SnZjNkpIR2FEQTNqUUMzUm9kRjJwU2o0?oc=5>

## HEADWINDS

### Accenture Stock Slides After Earnings, But Cash Flow Remains a Bright Spot
- Summary: Accenture Stock Slides After Earnings, But Cash Flow Remains a Bright Spot
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQV2xCSkU2bXNUUEsxYjl1QkNudVdINDI3M1RfdGl4SFFudl9oNHpNN3BOVGQwX3kzbHhCMmlFdHY1Zlk0Qy1PV080UEdYMjRVXzhaLXBfRncweUpyZjRSWTRkYlhFa0pSRWF2TXkyNGVqOVozdFZBR01TVGliZ0N1djJJb1p6X3dVazZKSEN6dERjRDF2Qm1idVR2dVBBMXBGRzE0?oc=5>

## CATALYSTS

### Earnings Hold Firm Could Be A Game Changer For Accenture (ACN)
- Summary: Accenture’s earnings remain strong, potentially boosting investor confidence and stock performance.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPSGw4dVdfcVlXdWhkUkRNYWNSc0xjZWlucm9hQ2hFR3BmczQyUmFGTEd4UmZUY3lLekVmaXVfM2k4UmxMVWtsT2FCcHFfSGNuMDRMUjRJVXJHbXpTYUd3MU5aWVF0S25hejNMakZpZjQycS1yNTVwZjhWY0RXcGgtUjJrLWt5YklLWXQtS3hfb0V2VFY1eEZjMFFn?oc=5>

### Accenture (ACN) Reliance on International Sales: What Investors Need to Know
- Summary: Highlights Accenture’s dependence on global markets, informing investment decisions.
- Date: 2026-12-21 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxObzZBVDNaNjJqYkZVZmlHb1ZzQlVyOE5PV0ZEWUhBMmlfSmdaTDFhZnJDMjNrVkpxUHJGb3hkOElsMTBqYmVWTDhyZktiZ1o5TnhIOTFTYlA0bWtPUFBPUUt1VWdIQlliNXJBYzdqd1ViOTVkRGV1cVJfY25ubDAzdkExcWRpVGRQbjY0RUdmenQ3ZnI2VzFiYzUxenJaTnJ3SGhFOEVfQlZ3YkZEcTN6VXU2TUE3c04yVThoZEtvZ1ZnVmNVV1V0Y19RZnlEVHQtV3NLaTc1RzlhUU9GYUJaRHkyRQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ACN** | **16.03** | **4.18** | **10.44** | **3.70** | **133,150,834,688.00 USD** | **-13.97** |
| IBM | 24.28 | 7.57 | 19.58 | 4.70 | 268,915,228,672.00 USD | -4.01 |
| CTSH | 11.07 | 1.84 | 6.74 | 4.60 | 27,107,926,016.00 USD | -27.35 |
| INFY | 14.73 | 9.35 | 19.11 | 1.40 | 48,324,374,528.00 USD | -34.72 |

Peers fetched as_of: 2026-12-26; ACN reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-17
- Next expected earnings: 2027-03-18 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-26

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-17
- Revenue (latest available single quarter): 19,436,395,000.00 USD; period 2026-09-01/2026-11-30; fiscal year/reporting period 2027/Q1
- Net income (latest available single quarter): 2,439,118,000.00 USD; period 2026-09-01/2026-11-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/1467373/000146737326000057/acn-20261130.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiogFBVV95cUxQWWxoYzVsejEtRkZCNkxScFg3SDRBalgtY1FmMjZ2Z2RseHVjQmRueWFvQTF0RHo3LUtSWVRtbW42TW9VczUxMFltTm5LNTRvNld0MnR4ZDZaNTh0dFNWV0RMZzRRQ1lYY2Y2dkVGZ1hDdXVKdmhGZ3ZCdl9fZTNCS0VWVDU5c2JlMzRTLVlKOXVFT0xCOUZEMVZvc2hhejB1c0E?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxQSHAyQzNOYnF0RThueVFNd3ViQkhFa1doaGVLNjVla04xMzBYNVBsVHVGUTBnX0NBcTV1Mk1jVjhjbVRBOFJ0Z2ZXdTc1SFpPdUNERXB5ejNFakxBb3R0Um1QdWJHSFdxQjJ6ODhCSFVsWkhHSFhaY3REYnJDd1dTTHpBZG5PTGlDLXM2YklsZlppazhBUXJuaVRZeENRMGptTVR6VVNrVk56eVQzVkd3M1loWUxuQdIBuwFBVV95cUxPTDZRNWRMb3AxYjB0Z01ETTVsbi0wY3BXSW1BUFd5RXEtdWhrYUpSYVpCVFFLcWZJNS1HeEc2U0pDWUZaX1UwVDNEbjBodWhEX0NMMnhvU09QUlNaR3F6d2xEV29ySEprY2lqRmxXdlBjc2VGNjY0dlp6S3lmVHhpS09mc3lyaG1BSGx3eDFTeVI3Z3Z0c3c2SjZrWVk2UG5zWTU0SnZjNkpIR2FEQTNqUUMzUm9kRjJwU2o0?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQV2xCSkU2bXNUUEsxYjl1QkNudVdINDI3M1RfdGl4SFFudl9oNHpNN3BOVGQwX3kzbHhCMmlFdHY1Zlk0Qy1PV080UEdYMjRVXzhaLXBfRncweUpyZjRSWTRkYlhFa0pSRWF2TXkyNGVqOVozdFZBR01TVGliZ0N1djJJb1p6X3dVazZKSEN6dERjRDF2Qm1idVR2dVBBMXBGRzE0?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxOcHkwenlQc2dfODJnMHN6RWFCYlh0OXU5SUZrYVM0NVRITll5blA3MmJBWi1ERWFtcmRoLUg2UjRUdWhPQlZwMVhPYmU3RXF3V3A4TVk5a1JPX2NxdjFXS3hCZmhGOURXU0JCbzZTckRhRWh2Z2s4R0ZDMGtMUGdqOGNxT21YbFVjQWt0Ym1reGV6b1JmaDR0OFIwaTN3bHBrQWVxUlFMajVGOFAwQ3VnSUFRTzlQamp4UHY2djlGN0xwMnJNd2xObVFxbC1MbDQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPSGw4dVdfcVlXdWhkUkRNYWNSc0xjZWlucm9hQ2hFR3BmczQyUmFGTEd4UmZUY3lLekVmaXVfM2k4UmxMVWtsT2FCcHFfSGNuMDRMUjRJVXJHbXpTYUd3MU5aWVF0S25hejNMakZpZjQycS1yNTVwZjhWY0RXcGgtUjJrLWt5YklLWXQtS3hfb0V2VFY1eEZjMFFn?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxObzZBVDNaNjJqYkZVZmlHb1ZzQlVyOE5PV0ZEWUhBMmlfSmdaTDFhZnJDMjNrVkpxUHJGb3hkOElsMTBqYmVWTDhyZktiZ1o5TnhIOTFTYlA0bWtPUFBPUUt1VWdIQlliNXJBYzdqd1ViOTVkRGV1cVJfY25ubDAzdkExcWRpVGRQbjY0RUdmenQ3ZnI2VzFiYzUxenJaTnJ3SGhFOEVfQlZ3YkZEcTN6VXU2TUE3c04yVThoZEtvZ1ZnVmNVV1V0Y19RZnlEVHQtV3NLaTc1RzlhUU9GYUJaRHkyRQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
