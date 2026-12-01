# NFLX Intelligence Report

- ticker: **NFLX**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/NFLX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NFLX/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:31:45.820159+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 3, 'ai': 11, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/NFLX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 2}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 11 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 22.73%; oldest publication 2026-11-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 61.5800 |
| Return 1D (%) | 1.0668 |
| Return 1W (%) | 5.9897 |
| Return 1M (%) | -0.8054 |
| Return YTD (%) | -34.3217 |
| Return 1Y (%) | -42.7589 |
| Annualized volatility (%) | 35.9256 |
| Beta vs SPY | 0.3484 |
| Max drawdown (%) | -48.1207 |
| Sharpe (rf=0) | -1.4255 |
| Downside deviation (rf=0, %) | 26.3317 |
| Sortino (rf=0) | -1.9449 |
| Historical VaR 95% (1D, %) | 3.3899 |
| Historical ES 95% (1D, %) | 5.0633 |
| Correlation vs SPY | 0.1457 |
| Tracking error vs SPY (%) | 36.8658 |
| P/E (trailing) | 17.70 |
| P/B | 8.59 |
| EV/EBITDA | 16.43 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 16.25 |
| Gross margin (%) | 50.69 |
| Operating margin (%) | 31.30 |
| Return on equity (%) | 53.46 |
| Free cash flow yield (%) | 10.13 |
| MA50 | 65.7474 |
| Close vs MA50 (%) | -6.3385 |
| MA200 | 79.4266 |
| Close vs MA200 (%) | -22.4693 |
| RSI (14, Wilder) | 46.9000 |
| MACD (12,26) | -1.8728 |
| MACD signal (9) | -2.1853 |
| MACD histogram | 0.3125 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NFLX': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 61.5800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.0668 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 5.9897 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.8054 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -34.3217 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -42.7589 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.9256 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.3317 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.9449 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3899 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.0633 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1457 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.8658 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3484 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -48.1207 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -1.4255 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.2491 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 50.6850 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.2960 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 53.4630 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 10.1307 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.6994 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.9000 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3125 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.3385 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -22.4693 -> Clearly below the moving-average trend level.

## TAILWINDS

### Netflix (NFLX) Beats Stock Market Upswing: What Investors Need to Know
- Summary: Positive market sentiment as Netflix outperforms broader market, suggesting strong investor confidence.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOaEZGWnVIVjdSdUNFNjNDa29udFlOTjRZcEtKN0hWM09jajViXzVQcUphMF9FdTFiVm1Bc2lLWWVXN3JMbXJ5STRPWHVTcGd2UUp5Skg0dF9EVjBCc2VOM0E5Y3ZuOWxkcFRiVHczakVzUXc0bjdSc1M3amZOdEVVU3g0MHVjc0gzNXQ5a0RnY29KY1Y0aWI0Rm04a0M?oc=5>

### Netflix Has 2 Growth Engines That Could Drive Its Stock Higher in 2027
- Summary: Netflix highlights two growth engines projected to boost stock by 2027.
- Date: 2026-11-25 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPSVN4SUFNQmtBLUNWLXhGMFc2NW9mWjRPOGsyaTZoVEdOZmt4V2duNUhSYWRpeFhRTWVrUktHQUx2dldzYkdiaXFOZktOdmpBNUpsSWtVU2pTcXduaHpISGxJeXJzMktHcmhGYndpMXBDVlU1RjNRcXZyeUZBbmxYTExSQlJTWWN4blBkRURzblhsZ0lMdGhsV1p2Yk5tMzdvS1REdzJvdFBtZHd5NnhzeTlzNlM?oc=5>

### The Last Time Netflix Was This Cheap, the Stock Jumped 600%. Is It a Buy Now?
- Summary: Notes past cheap valuation and potential upside.
- Date: 2026-11-24 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxONldhZWlzSXprUmo2SnVQSEFlRHpSVWpsOG5US3JESzFDVDRaMHlSUVFUcHFHenFlbVVBX0Eyd0ktai00c1ZHXzhsTXpaNzYwczdoVE84QzhTQ3cxbVB2OENPa3c1a2lMSXNVM2E4eC1RZFpfVXZlbWNrTUFfa0w0aHkxUUJDUmFDQ1BrbkJJenk2WWpreXExRWJwTDNmTktiS0EwNjY4NzRGejNmSndVV0ZwSEQ3NzA?oc=5>

### Netflix, Inc. (NFLX) Stock Forecasts
- Summary: Provides stock price forecasts for Netflix.
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxOSFVFbU9TdkRZcFRaYnFfLWlvQ25yaTFZOVVUTDRrcDJBVWlyM1IxcWozYk43WnlKWEFMUGVZVTZzT0g1eWtjX1JQRTRTUTlmNkxpWDRveUhrQ0gwN0dCb0JYMkp4SWVCVEx6ellsSWluN3ZPWUQ0UU9ITkhFTWZENy05TlRibFYzSEpwMA?oc=5>

### Netflix (NASDAQ:NFLX) Stock Jumps 2% - Time to Buy?
- Summary: Stock price rises 2%, indicating potential buying opportunity for investors.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQZ3BiVE55OHFSQ182TzFMVjRCWE5KY3N2UkZmSjJOY1ltU2YyQWMzQUFmOGtacUZKdkEwNHpOSEN4WnB1NHQtWFFObXNMSEhMNkF1OFF4cDVUTng1WThxQXp6anpFbk84TXUzMG9aNkNSZ1ZBUnhDNHpnLXd0YU5xU1BOeDJTSTdtSURYTl9QY21ZWFFhYXhRd3FyUmR6VmJfVEFhWG4zOVQ?oc=5>

## HEADWINDS

### Netflix Stock Is Down 37% in 2026, But the Business Is Still Growing. Here's Why I'd Buy It Before the End of November.
- Summary: Netflix Stock Is Down 37% in 2026, But the Business Is Still Growing. Here's Why I'd Buy It Before the End of November.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxPNjlzblZCRWc1NUFGMW9CVWluRWlqOUdGYjU4V1FoOFptQThibXRCNG1vLXhsNTZncmdNd1dDQmJ2WXlsZURyV3djbWp1OGFWSkVXMXFPMlNaZGJlSlRTbElPZV90NDNkZGhyMElZa2pVNFBIbGtPbG5xQ2pVSjVJU3U0S3YyckN4b0R4N3h2TjhFYmV0RUNybDNONXBMLUVPNURtQ0pyWXFBZ3czX3U5elNBMUNOYm9PSkFLT2RlbmhMWEFjbExWSmQyVlZjS01LT1A1YjFzakZQQkpEb25uVWQyUFc4WkNrNzFCNQ?oc=5>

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

## CATALYSTS

### Netflix (NFLX) Launches New Film Label with Former Warner Bros. Executives
- Summary: Netflix (NFLX) Launches New Film Label with Former Warner Bros. Executives
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNSzFWUTFtLWEzQ1FOb0VEQU5JZjJOY3hhSnlBWmFoWFlWdVV4RHRER2k2Si1mZmNBR2tPcXNDOGNnWS1FZndEXzM1Z0pVUnRJOEV0NDFMZ1NWekVyQ1hqNXhubTU0ZW01aHloUFlMUnJzX190V2xRY0dreFFqVlVhS3NQMUI1bUFqYXd4UjZFWnZIMUVZUXBHOVVIRE11a3EzWjdR?oc=5>

### Netflix makes a big bet on films with a new label (NFLX:NASDAQ)
- Summary: Launch of new film label expands Netflix's content portfolio.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNaUYyNXBfUC1MclVVU2d4Y2pxNHBldVJZNG8tX2ZPNklZWFNZNnZobXF0LXJfNkc0UV9kVDRXcldUMGxma2dZZmVfWkNsRmF1MHlGWUVsa05MYzdaZk5Qc0c2ZkVqaHBpS1VjZnBCOVdybFV3MDdSYjFLNUlCQWJxcGpqeTh5bEhnaDAxZVMyRlo?oc=5>

### Netflix Stock in Focus After $380 Million Radford Studio Center Purchase
- Summary: Acquisition of studio center boosts production capabilities.
- Date: 2026-11-25 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxNSXVRTHZsYk1XQ0xidGNSb0l3NlptRFVzOVJGMEJpS280TV9vbzNndDQ3VGtpTWlmSU0tUS1VUEhiaDRqYVE4emJkd0RMUzBUYlZMSHJTLTl0SnVuRGpyaVFFZ2JZMnA0a1ZYd25jOVVieFdKVjllUnN6U0JMTExtTFdZQlNmZW1HOThCdVIyWGl4dk5USFZ5dzRrT3BDTFJvRnFPZHIyR290Q1VQRFliNVAwTXFkeldBX2xPbGw5QWVZd3dsNmtxM0xWQQ?oc=5>

### Netflix (NASDAQ:NFLX) Stock Jumps 1.1% - Should You Buy?
- Summary: Shares rise 1.1% following market activity.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOTGxiNm9kMUFxN0ZSUlVsTFFraDhxRUxvalRyNE5LNXlzSFAtM0lWY01IS1UyQjVlVFhmeXBLTzRySnJGTkR2blRGOGJ5SVVicXJGYjh4UkpLZDgzQm9PSjE2NGFNMmVCTFloS2VQUFd4Z1RNdXlzZDNtbVBEY1hGam1ieGllbDdlZF9KdF8yRFZpSzZRN3VvYW1jb2s0eGlicmdVLXlJdE9VbEI3Z1E?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NFLX** | **17.70** | **8.59** | **16.43** | **11.80** | **251,471,413,248.00 USD** | **-42.76** |
| DIS | 22.54 | 2.00 | 11.88 | 15.50 | 219,490,369,536.00 USD | 24.87 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| CMCSA | 8.05 | 0.98 | 5.09 | -6.10 | 90,373,111,808.00 USD | 7.82 |

Peers fetched as_of: 2026-11-30; NFLX reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-19 (yfinance; expected dates may change)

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
- Revenue (latest available single quarter): 12,874,176,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,663,927,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1065280/000106528026000291/nflx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinAFBVV95cUxOaEZGWnVIVjdSdUNFNjNDa29udFlOTjRZcEtKN0hWM09jajViXzVQcUphMF9FdTFiVm1Bc2lLWWVXN3JMbXJ5STRPWHVTcGd2UUp5Skg0dF9EVjBCc2VOM0E5Y3ZuOWxkcFRiVHczakVzUXc0bjdSc1M3amZOdEVVU3g0MHVjc0gzNXQ5a0RnY29KY1Y0aWI0Rm04a0M?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPSVN4SUFNQmtBLUNWLXhGMFc2NW9mWjRPOGsyaTZoVEdOZmt4V2duNUhSYWRpeFhRTWVrUktHQUx2dldzYkdiaXFOZktOdmpBNUpsSWtVU2pTcXduaHpISGxJeXJzMktHcmhGYndpMXBDVlU1RjNRcXZyeUZBbmxYTExSQlJTWWN4blBkRURzblhsZ0lMdGhsV1p2Yk5tMzdvS1REdzJvdFBtZHd5NnhzeTlzNlM?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxONldhZWlzSXprUmo2SnVQSEFlRHpSVWpsOG5US3JESzFDVDRaMHlSUVFUcHFHenFlbVVBX0Eyd0ktai00c1ZHXzhsTXpaNzYwczdoVE84QzhTQ3cxbVB2OENPa3c1a2lMSXNVM2E4eC1RZFpfVXZlbWNrTUFfa0w0aHkxUUJDUmFDQ1BrbkJJenk2WWpreXExRWJwTDNmTktiS0EwNjY4NzRGejNmSndVV0ZwSEQ3NzA?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxOSFVFbU9TdkRZcFRaYnFfLWlvQ25yaTFZOVVUTDRrcDJBVWlyM1IxcWozYk43WnlKWEFMUGVZVTZzT0g1eWtjX1JQRTRTUTlmNkxpWDRveUhrQ0gwN0dCb0JYMkp4SWVCVEx6ellsSWluN3ZPWUQ0UU9ITkhFTWZENy05TlRibFYzSEpwMA?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQZ3BiVE55OHFSQ182TzFMVjRCWE5KY3N2UkZmSjJOY1ltU2YyQWMzQUFmOGtacUZKdkEwNHpOSEN4WnB1NHQtWFFObXNMSEhMNkF1OFF4cDVUTng1WThxQXp6anpFbk84TXUzMG9aNkNSZ1ZBUnhDNHpnLXd0YU5xU1BOeDJTSTdtSURYTl9QY21ZWFFhYXhRd3FyUmR6VmJfVEFhWG4zOVQ?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxPNjlzblZCRWc1NUFGMW9CVWluRWlqOUdGYjU4V1FoOFptQThibXRCNG1vLXhsNTZncmdNd1dDQmJ2WXlsZURyV3djbWp1OGFWSkVXMXFPMlNaZGJlSlRTbElPZV90NDNkZGhyMElZa2pVNFBIbGtPbG5xQ2pVSjVJU3U0S3YyckN4b0R4N3h2TjhFYmV0RUNybDNONXBMLUVPNURtQ0pyWXFBZ3czX3U5elNBMUNOYm9PSkFLT2RlbmhMWEFjbExWSmQyVlZjS01LT1A1YjFzakZQQkpEb25uVWQyUFc4WkNrNzFCNQ?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPbkYwVFpLZ0tDaWRLYl84YUp2eEdtNEp2TzdudWhkc1YzOUdrT1hmbnYtSmxmalprTXlxaXlZSlBJejUxTjhfNWJOTm56bGlaRndRWHU4Vzlkc0JBVDA0dGdGU3F6TVIxSWFHeTM3cHVnR3F5aS1QTFZENzhDNFhLQ1dJYXpZMFNBSkJEZHBOTlFlNTFCUGZ1bTJsTWZZbUlxTmNWZTBMT3VIRkhUWEhLeElKRWtvNklCdmhCelk1Sno?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxOc2ZwNU1UTEtkT012TEFrY3VucW1nX25FR0FBbUNseTlMZjAtMjc4Y2V2R2pDTlFPSEN2NWloejh3TGVGN2tOUzlJRE44b0R2VTNTajJsRnFvekN6SFZQc0t3Z1VDbmpXNldBVTItMGpudXJzNTlSZGViZmNZUERRYmIzelFYM3dGNzFpMi13UXJnc05TbHlKcmNBa05jSkhHZVNwTEZUMGZxY1dIcTdsaENDeWNGX2RSOFo2SVBGRFZhRjdmLVhGbVlyVm9DOHd6VXlPOGNHbw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOT2VIajd4VEpyMlhhNHFMaW1KZE01RWMzYmJnMHE0TFlBM081RnZfeDN4NjZDMi0wVXJQWHhVUVg1QVNQM1pxWmR4U0djSmNzZ0ZKaW1xeTBraUVMWnFXbXo4MkVBTnYzWTltUEVTOFloVWpmeE50blJKWTY1QUtGV3hmUkhXVlR0b2xtcGtoUGV3V3VxdTFaUg?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQclhQZ0xDZ2lZeHR6OWVVb29ZVzgtTFpoTTc0dnlOY1BaX2ZBOGZBenZ3ZVJKa0tJUEpwajFJWjlDaTRNT2tBUlo5cHp6cjl1ekFESVBqeTdCQlU4c3Zkc0xiMkZzRmVJakxsM3RtSV81TlRLN2d4eklBeTk5dnUyYmJIQWgwYzBmUEtJdVh3bXVuZjgzTUV5U01vUHpta0lK?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNSzFWUTFtLWEzQ1FOb0VEQU5JZjJOY3hhSnlBWmFoWFlWdVV4RHRER2k2Si1mZmNBR2tPcXNDOGNnWS1FZndEXzM1Z0pVUnRJOEV0NDFMZ1NWekVyQ1hqNXhubTU0ZW01aHloUFlMUnJzX190V2xRY0dreFFqVlVhS3NQMUI1bUFqYXd4UjZFWnZIMUVZUXBHOVVIRE11a3EzWjdR?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNaUYyNXBfUC1MclVVU2d4Y2pxNHBldVJZNG8tX2ZPNklZWFNZNnZobXF0LXJfNkc0UV9kVDRXcldUMGxma2dZZmVfWkNsRmF1MHlGWUVsa05MYzdaZk5Qc0c2ZkVqaHBpS1VjZnBCOVdybFV3MDdSYjFLNUlCQWJxcGpqeTh5bEhnaDAxZVMyRlo?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxNSXVRTHZsYk1XQ0xidGNSb0l3NlptRFVzOVJGMEJpS280TV9vbzNndDQ3VGtpTWlmSU0tUS1VUEhiaDRqYVE4emJkd0RMUzBUYlZMSHJTLTl0SnVuRGpyaVFFZ2JZMnA0a1ZYd25jOVVieFdKVjllUnN6U0JMTExtTFdZQlNmZW1HOThCdVIyWGl4dk5USFZ5dzRrT3BDTFJvRnFPZHIyR290Q1VQRFliNVAwTXFkeldBX2xPbGw5QWVZd3dsNmtxM0xWQQ?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxNMS1DTHUxeW1lMWlmcWhXejBxYUtiY3M4ZnNuSENkUHVyUTBLaTN2Ujlvdmtvd1JxYWp5SHVwcHFwVUtySnlYamY5cmFodWVzekpzdXY4VjdVSURfOVM0d2ZIUGYxYTlDM2QwX2YzckdCWVBwNnpzM2c0V2xHWHM0UlJfTi0tX2M5VDRBVXpjWHRtZFNsV1ZyZUlsdWVtU0pWVlNFcDRoMmt0YmhJRnZF?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOTGxiNm9kMUFxN0ZSUlVsTFFraDhxRUxvalRyNE5LNXlzSFAtM0lWY01IS1UyQjVlVFhmeXBLTzRySnJGTkR2blRGOGJ5SVVicXJGYjh4UkpLZDgzQm9PSjE2NGFNMmVCTFloS2VQUFd4Z1RNdXlzZDNtbVBEY1hGam1ieGllbDdlZF9KdF8yRFZpSzZRN3VvYW1jb2s0eGlicmdVLXlJdE9VbEI3Z1E?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
