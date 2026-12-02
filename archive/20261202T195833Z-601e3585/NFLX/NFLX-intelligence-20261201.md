# NFLX Intelligence Report

- ticker: **NFLX**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/NFLX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NFLX/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:07:40.908593+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 17, 'rule': 1, 'ai': 10, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/NFLX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 17 unique headlines; 9 named publishers; 2 exact duplicates; 17 HTTPS source links; largest publisher share 35.29%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 61.0200 |
| Return 1D (%) | -0.9094 |
| Return 1W (%) | 3.6521 |
| Return 1M (%) | -1.7075 |
| Return YTD (%) | -34.9189 |
| Return 1Y (%) | -44.0850 |
| Annualized volatility (%) | 35.8607 |
| Beta vs SPY | 0.3449 |
| Max drawdown (%) | -48.1207 |
| Sharpe (rf=0) | -1.4479 |
| Downside deviation (rf=0, %) | 26.2949 |
| Sortino (rf=0) | -1.9746 |
| Historical VaR 95% (1D, %) | 3.3880 |
| Historical ES 95% (1D, %) | 5.0633 |
| Correlation vs SPY | 0.1444 |
| Tracking error vs SPY (%) | 36.8228 |
| P/E (trailing) | 17.53 |
| P/B | 8.43 |
| EV/EBITDA | 16.29 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 15.95 |
| Gross margin (%) | 50.69 |
| Operating margin (%) | 31.30 |
| Return on equity (%) | 53.46 |
| Free cash flow yield (%) | 10.32 |
| MA50 | 65.5006 |
| Close vs MA50 (%) | -6.8405 |
| MA200 | 79.3473 |
| Close vs MA200 (%) | -23.0976 |
| RSI (14, Wilder) | 45.1486 |
| MACD (12,26) | -1.6895 |
| MACD signal (9) | -2.0861 |
| MACD histogram | 0.3967 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NFLX': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 61.0200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.9094 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.6521 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.7075 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -34.9189 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -44.0850 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.8607 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.2949 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.9746 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3880 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.0633 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1444 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.8228 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3449 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -48.1207 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -1.4479 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.9546 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 50.6850 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.2960 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 53.4630 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 10.3177 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.5306 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.1486 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3967 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.8405 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -23.0976 -> Clearly below the moving-average trend level.

## TAILWINDS

### Netflix (NFLX) Beats Stock Market Upswing: What Investors Need to Know
- Summary: Positive market sentiment as Netflix outperforms broader market, suggesting strong investor confidence.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOaEZGWnVIVjdSdUNFNjNDa29udFlOTjRZcEtKN0hWM09jajViXzVQcUphMF9FdTFiVm1Bc2lLWWVXN3JMbXJ5STRPWHVTcGd2UUp5Skg0dF9EVjBCc2VOM0E5Y3ZuOWxkcFRiVHczakVzUXc0bjdSc1M3amZOdEVVU3g0MHVjc0gzNXQ5a0RnY29KY1Y0aWI0Rm04a0M?oc=5>

### Netflix (NFLX) is Officially the #26 Stock Among Hedge Funds
- Summary: Netflix ranks 26th among hedge fund holdings, indicating strong institutional interest.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxObVNXeUlxY1dpWmNEY2ltQnhYNnU3dWxHM2VnekR6eDVaMVRzVFg3d04zUzg0SF80M2MzZ2tDTFZkNUg3T09PTENwWkR4OUpKN3Faam95cXlXRloyUFVMNUxfejNGeDIxVi1EaUc1TV9lemRYY3VzODNwUVBmV2F1QnZYeE1MRE1CenFyemlfSXZ6Yy1pWkh4VFlROU9XQQ?oc=5>

### Netflix (NFLX) Hires Pamela Abdy And Michael De Luca For New Film Label
- Summary: Netflix expands its film production with new executives, launching a dedicated label to boost original content.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPVmZ6M2FJM3pDU0h3aDkyVW8yNmNUXzA0QnN4V3E3UktjVW1xc3FYQldhekZFaFBOU0UzZ2NFNDIxdVRTUkhUNWc5czhvRlNyZG04UHBCa2tZSktfbERFZDRmZEZRdTdwbHJLMTVRVVlNZmZlV3BYdk9ZcVlZanhNME5BeW5VWmJwV3p2VGVzQ1Znd1NTdTA3NnNQYjJqUFk?oc=5>

## HEADWINDS

### Netflix Stock Is Down 36% in 2026. Can Its Disney Partnership Make It a Buy Again?
- Summary: Netflix Stock Is Down 36% in 2026. Can Its Disney Partnership Make It a Buy Again?
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPbkYwVFpLZ0tDaWRLYl84YUp2eEdtNEp2TzdudWhkc1YzOUdrT1hmbnYtSmxmalprTXlxaXlZSlBJejUxTjhfNWJOTm56bGlaRndRWHU4Vzlkc0JBVDA0dGdGU3F6TVIxSWFHeTM3cHVnR3F5aS1QTFZENzhDNFhLQ1dJYXpZMFNBSkJEZHBOTlFlNTFCUGZ1bTJsTWZZbUlxTmNWZTBMT3VIRkhUWEhLeElKRWtvNklCdmhCelk1Sno?oc=5>

### Netflix Stock Is Headed for Its First Losing Year Since 2022. History Says What Usually Comes Next.
- Summary: Stock likely to decline next year, signaling potential earnings pressure.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxOc2ZwNU1UTEtkT012TEFrY3VucW1nX25FR0FBbUNseTlMZjAtMjc4Y2V2R2pDTlFPSEN2NWloejh3TGVGN2tOUzlJRE44b0R2VTNTajJsRnFvekN6SFZQc0t3Z1VDbmpXNldBVTItMGpudXJzNTlSZGViZmNZUERRYmIzelFYM3dGNzFpMi13UXJnc05TbHlKcmNBa05jSkhHZVNwTEZUMGZxY1dIcTdsaENDeWNGX2RSOFo2SVBGRFZhRjdmLVhGbVlyVm9DOHd6VXlPOGNHbw?oc=5>

### NFLX, AMZN, DIS, SKYD Stocks In Focus: UK Could Reportedly Make Netflix And Amazon Prime Subscribers Pay BBC License Fee
- Summary: Possible new licensing fee could increase operating costs for Netflix.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOT2VIajd4VEpyMlhhNHFMaW1KZE01RWMzYmJnMHE0TFlBM081RnZfeDN4NjZDMi0wVXJQWHhVUVg1QVNQM1pxWmR4U0djSmNzZ0ZKaW1xeTBraUVMWnFXbXo4MkVBTnYzWTltUEVTOFloVWpmeE50blJKWTY1QUtGV3hmUkhXVlR0b2xtcGtoUGV3V3VxdTFaUg?oc=5>

### Netflix Stock and Higher Content Spend: Can Margins Hold Firm in 2027?
- Summary: Rising content spend may erode future margins.
- Date: 2026-11-26 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQclhQZ0xDZ2lZeHR6OWVVb29ZVzgtTFpoTTc0dnlOY1BaX2ZBOGZBenZ3ZVJKa0tJUEpwajFJWjlDaTRNT2tBUlo5cHp6cjl1ekFESVBqeTdCQlU4c3Zkc0xiMkZzRmVJakxsM3RtSV81TlRLN2d4eklBeTk5dnUyYmJIQWgwYzBmUEtJdVh3bXVuZjgzTUV5U01vUHpta0lK?oc=5>

### Netflix: Do Not Fixate On The Low ‘Engagement’ Growth (NASDAQ:NFLX)
- Summary: Netflix cautions against focusing on low engagement growth, signaling potential performance concerns.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPWUF4c1h4a2NoY1lEUmljZjZEYmlwTUJXZUYwdFFRR3JjckJoMURwZExMQU5iNTlrNW5ERHRDME5HUEJNWklPVnp5Ni1UOW05TlpYeXN2TTJ2ZzlJTHNUUHoycndJS3pISDE3V2xKR2ZaZzNMZ2hYRUZKckhVQm1BM2IybVlESkxGSW45a0xNTmdpRldFZVE?oc=5>

## CATALYSTS

### Netflix makes a big bet on films with a new label (NFLX:NASDAQ)
- Summary: Launch of new film label expands Netflix's content portfolio.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNaUYyNXBfUC1MclVVU2d4Y2pxNHBldVJZNG8tX2ZPNklZWFNZNnZobXF0LXJfNkc0UV9kVDRXcldUMGxma2dZZmVfWkNsRmF1MHlGWUVsa05MYzdaZk5Qc0c2ZkVqaHBpS1VjZnBCOVdybFV3MDdSYjFLNUlCQWJxcGpqeTh5bEhnaDAxZVMyRlo?oc=5>

### Netflix (NASDAQ:NFLX) Stock Jumps 1.1% - Should You Buy?
- Summary: Shares rise 1.1% following market activity.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOTGxiNm9kMUFxN0ZSUlVsTFFraDhxRUxvalRyNE5LNXlzSFAtM0lWY01IS1UyQjVlVFhmeXBLTzRySnJGTkR2blRGOGJ5SVVicXJGYjh4UkpLZDgzQm9PSjE2NGFNMmVCTFloS2VQUFd4Z1RNdXlzZDNtbVBEY1hGam1ieGllbDdlZF9KdF8yRFZpSzZRN3VvYW1jb2s0eGlicmdVLXlJdE9VbEI3Z1E?oc=5>

### NFLX Stock: Netflix Reportedly Recruits ‘Barbie’ And ‘Sinner’ Producers To Lead New Film Label
- Summary: Netflix hires prominent producers to head a new film label, expanding content creation.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi_gFBVV95cUxPaHhyRVdOSm5adVYwVTFGaC1xQkgxRi0zbE5HZjZQby1oUmR5VkVMQkQxVno1djJ4SU9iR013eVpRdUJwUkxibFpXTkJUdnRacmVla3BOS2xsMmxoZFJjWW9nM2xPNXBzSDR3TkNzd1Qzbk5jUF8yc0stR3hLMkE2SHZYb3VvZ0V0R3NfOUJNMTZka2YzejlzYzRBMWtFancwaFFXejZBcG5IamFLWkMzanF2Q1l0d1VsUWR3dXNiUGF6UzZSNDFRekpRSWZic2VYMXhhd19lT2RVcVZMVHF4cWJYTVhUMGZHS29tVEZmNGU4X0dhWWNpNGZHeGI3QQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NFLX** | **17.53** | **8.43** | **16.29** | **11.80** | **246,913,384,448.00 USD** | **-44.09** |
| DIS | 22.88 | 2.04 | 12.06 | 15.50 | 223,965,396,992.00 USD | 24.45 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| CMCSA | 8.05 | 0.97 | 5.07 | -6.10 | 89,526,190,080.00 USD | 7.21 |

Peers fetched as_of: 2026-12-01; NFLX reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-19 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 12,874,176,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,663,927,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1065280/000106528026000291/nflx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinAFBVV95cUxOaEZGWnVIVjdSdUNFNjNDa29udFlOTjRZcEtKN0hWM09jajViXzVQcUphMF9FdTFiVm1Bc2lLWWVXN3JMbXJ5STRPWHVTcGd2UUp5Skg0dF9EVjBCc2VOM0E5Y3ZuOWxkcFRiVHczakVzUXc0bjdSc1M3amZOdEVVU3g0MHVjc0gzNXQ5a0RnY29KY1Y0aWI0Rm04a0M?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxObVNXeUlxY1dpWmNEY2ltQnhYNnU3dWxHM2VnekR6eDVaMVRzVFg3d04zUzg0SF80M2MzZ2tDTFZkNUg3T09PTENwWkR4OUpKN3Faam95cXlXRloyUFVMNUxfejNGeDIxVi1EaUc1TV9lemRYY3VzODNwUVBmV2F1QnZYeE1MRE1CenFyemlfSXZ6Yy1pWkh4VFlROU9XQQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPVmZ6M2FJM3pDU0h3aDkyVW8yNmNUXzA0QnN4V3E3UktjVW1xc3FYQldhekZFaFBOU0UzZ2NFNDIxdVRTUkhUNWc5czhvRlNyZG04UHBCa2tZSktfbERFZDRmZEZRdTdwbHJLMTVRVVlNZmZlV3BYdk9ZcVlZanhNME5BeW5VWmJwV3p2VGVzQ1Znd1NTdTA3NnNQYjJqUFk?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPbkYwVFpLZ0tDaWRLYl84YUp2eEdtNEp2TzdudWhkc1YzOUdrT1hmbnYtSmxmalprTXlxaXlZSlBJejUxTjhfNWJOTm56bGlaRndRWHU4Vzlkc0JBVDA0dGdGU3F6TVIxSWFHeTM3cHVnR3F5aS1QTFZENzhDNFhLQ1dJYXpZMFNBSkJEZHBOTlFlNTFCUGZ1bTJsTWZZbUlxTmNWZTBMT3VIRkhUWEhLeElKRWtvNklCdmhCelk1Sno?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxOc2ZwNU1UTEtkT012TEFrY3VucW1nX25FR0FBbUNseTlMZjAtMjc4Y2V2R2pDTlFPSEN2NWloejh3TGVGN2tOUzlJRE44b0R2VTNTajJsRnFvekN6SFZQc0t3Z1VDbmpXNldBVTItMGpudXJzNTlSZGViZmNZUERRYmIzelFYM3dGNzFpMi13UXJnc05TbHlKcmNBa05jSkhHZVNwTEZUMGZxY1dIcTdsaENDeWNGX2RSOFo2SVBGRFZhRjdmLVhGbVlyVm9DOHd6VXlPOGNHbw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOT2VIajd4VEpyMlhhNHFMaW1KZE01RWMzYmJnMHE0TFlBM081RnZfeDN4NjZDMi0wVXJQWHhVUVg1QVNQM1pxWmR4U0djSmNzZ0ZKaW1xeTBraUVMWnFXbXo4MkVBTnYzWTltUEVTOFloVWpmeE50blJKWTY1QUtGV3hmUkhXVlR0b2xtcGtoUGV3V3VxdTFaUg?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQclhQZ0xDZ2lZeHR6OWVVb29ZVzgtTFpoTTc0dnlOY1BaX2ZBOGZBenZ3ZVJKa0tJUEpwajFJWjlDaTRNT2tBUlo5cHp6cjl1ekFESVBqeTdCQlU4c3Zkc0xiMkZzRmVJakxsM3RtSV81TlRLN2d4eklBeTk5dnUyYmJIQWgwYzBmUEtJdVh3bXVuZjgzTUV5U01vUHpta0lK?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPWUF4c1h4a2NoY1lEUmljZjZEYmlwTUJXZUYwdFFRR3JjckJoMURwZExMQU5iNTlrNW5ERHRDME5HUEJNWklPVnp5Ni1UOW05TlpYeXN2TTJ2ZzlJTHNUUHoycndJS3pISDE3V2xKR2ZaZzNMZ2hYRUZKckhVQm1BM2IybVlESkxGSW45a0xNTmdpRldFZVE?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNaUYyNXBfUC1MclVVU2d4Y2pxNHBldVJZNG8tX2ZPNklZWFNZNnZobXF0LXJfNkc0UV9kVDRXcldUMGxma2dZZmVfWkNsRmF1MHlGWUVsa05MYzdaZk5Qc0c2ZkVqaHBpS1VjZnBCOVdybFV3MDdSYjFLNUlCQWJxcGpqeTh5bEhnaDAxZVMyRlo?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOTGxiNm9kMUFxN0ZSUlVsTFFraDhxRUxvalRyNE5LNXlzSFAtM0lWY01IS1UyQjVlVFhmeXBLTzRySnJGTkR2blRGOGJ5SVVicXJGYjh4UkpLZDgzQm9PSjE2NGFNMmVCTFloS2VQUFd4Z1RNdXlzZDNtbVBEY1hGam1ieGllbDdlZF9KdF8yRFZpSzZRN3VvYW1jb2s0eGlicmdVLXlJdE9VbEI3Z1E?oc=5
- https://news.google.com/rss/articles/CBMi_gFBVV95cUxPaHhyRVdOSm5adVYwVTFGaC1xQkgxRi0zbE5HZjZQby1oUmR5VkVMQkQxVno1djJ4SU9iR013eVpRdUJwUkxibFpXTkJUdnRacmVla3BOS2xsMmxoZFJjWW9nM2xPNXBzSDR3TkNzd1Qzbk5jUF8yc0stR3hLMkE2SHZYb3VvZ0V0R3NfOUJNMTZka2YzejlzYzRBMWtFancwaFFXejZBcG5IamFLWkMzanF2Q1l0d1VsUWR3dXNiUGF6UzZSNDFRekpRSWZic2VYMXhhd19lT2RVcVZMVHF4cWJYTVhUMGZHS29tVEZmNGU4X0dhWWNpNGZHeGI3QQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
