# NFLX Intelligence Report

- ticker: **NFLX**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/NFLX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NFLX/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:49:11.789741+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 3, 'ai': 12, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **16** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/NFLX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **6**; {'directional_claim_without_event_type': 3, 'low_uncalibrated_model_confidence': 3}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 12 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 28.0%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 58.9800 |
| Return 1D (%) | 1.7247 |
| Return 1W (%) | -4.2222 |
| Return 1M (%) | -6.9863 |
| Return YTD (%) | -37.0947 |
| Return 1Y (%) | -41.1612 |
| Annualized volatility (%) | 35.5429 |
| Beta vs SPY | 0.3546 |
| Max drawdown (%) | -47.3699 |
| Sharpe (rf=0) | -1.2273 |
| Downside deviation (rf=0, %) | 25.6962 |
| Sortino (rf=0) | -1.6976 |
| Historical VaR 95% (1D, %) | 3.2553 |
| Historical ES 95% (1D, %) | 4.9308 |
| Correlation vs SPY | 0.1512 |
| Tracking error vs SPY (%) | 36.4695 |
| P/E (trailing) | 17.05 |
| P/B | 8.27 |
| EV/EBITDA | 15.76 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 15.66 |
| Gross margin (%) | 50.69 |
| Operating margin (%) | 31.30 |
| Return on equity (%) | 53.46 |
| Free cash flow yield (%) | 10.52 |
| MA50 | 64.5116 |
| Close vs MA50 (%) | -8.5746 |
| MA200 | 78.9787 |
| Close vs MA200 (%) | -25.3217 |
| RSI (14, Wilder) | 40.6604 |
| MACD (12,26) | -1.5727 |
| MACD signal (9) | -1.7855 |
| MACD histogram | 0.2128 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NFLX': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 58.9800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.7247 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.2222 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.9863 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -37.0947 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -41.1612 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.5429 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 25.6962 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.6976 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2553 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9308 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1512 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.4695 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3546 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.3699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -1.2273 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.6580 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 50.6850 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.2960 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 53.4630 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 10.5189 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.0462 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 40.6604 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.2128 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -8.5746 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -25.3217 -> Clearly below the moving-average trend level.

## TAILWINDS

### Netflix (NFLX) Stock May Be 32% Undervalued On New Film Label Hires
- Summary: New film label hires suggest potential upside, indicating undervaluation and growth prospects.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPQUlCTU5oYjBIb2R6Z3pBWHQ5NGpLa3hlTWhfdG5mYkFPQmRsdjdlMVJ1ZWRKQ0xfRm1aVWgyYzh6VUFqbmJybThmbXlhX3FXLVk5Ty1WdVZvTjZKb25qTEpxYllVM2JLbzBOcjhkc2FDc0hoQ1hMSjBJVnFZZ3d3LU93Tm43TUFjQXJvSUxiWGRSeTV4?oc=5>

### Can Netflix Stock Bounce Here As Growth Slows?
- Summary: Questioning whether Netflix can rebound amid slowing growth trends.
- Date: 2026-12-04 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOXzZnWGdETl8wYnF4MHVWVTZqTnIyTm5yaTQ2YVRqMjlwZkpBVU4zOERhcHA2NUZkbVpORVk1aUZ4bXFuc3REamJtYTNUaGRUMk5LNXJoalkzQzBGUGJzZ3NrLURpdk53aDlUeHVhSTBmRi1aUm5ENmZlWHNwdklTcldEUXNUaEh1a1NKQW1WYmpzdWJpN0pMVWxnVEd5OF9mbWc3VnZyS1g3QQ?oc=5>

### Is Netflix Stock Ready For Single-Digit Growth?
- Summary: Speculation on modest future growth for Netflix.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQRF9BQmpqQUZBb2FCcE9lcDFTUlN2amtNeXgtWks0anN3WV8zZEtjWmJNdlVodzJBMUEtRVo0c21yVllZMmFRb2VLSlUzSjBYVjQwVGl2SzNVYk1kd2pfclRTRFBIaFhFN0NpSjBXQXdTa0t1eU5nd0NmcDVCMjVxUWhwUVlSTk1pNXF1RWt2eVpFWUJhckx4WXU5WDNaaUgyUVpONDhmeHZJQnM?oc=5>

### Netflix Is a Once-in-a-Decade Opportunity at This Price
- Summary: Claims Netflix offers a rare investment opportunity at current valuation.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOOGlid3dPcllPZnhTdE9teXpxdFJUdzlmUEh0NFY0UnJoWXVsNzhDbkFBenV4eEZ0SFgyZ0dIakhwQ1ZaU1dtamdtMXFvTjBjTUkwaUw0VDdnYmdKTXNpTzhMb1c0VTdqZ0Q0Q0lrZ0I5em96QVZLS2NzdjRwS0dCWmtNT3Y2UksyMGJrZTBqYk90SzF0WGtCckM5bmY2OVNSZ3BfVQ?oc=5>

### Netflix (NASDAQ:NFLX) Stock Price Up 1.7% - Should You Buy?
- Summary: Netflix shares rise 1.7%, reflecting positive market sentiment and potential buying opportunity.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOelByektXSFlMT2pycHNLemhISU9Ddk9zN0NzWVJVMmJaQjlLNlZnMWxqUmZUdUxLVUtqc1o3WkItSWU1dTdDaXNwRmJqcjZhUEJHQ3hLZ3ZaS05jZTBRN0ZDdjVVVU4zMElSUGF4SUpLWjN0aUhRYkcxbGFCbVZxN3hqWlJ0RmRCS2lCaDZYTTJSWVllSXZ6MGRnalROUi10TFdaM01SYUJmNTlXcnluRU1n?oc=5>

## HEADWINDS

### Netflix Stock Is Down 45%. Is It Time to Press Play?
- Summary: Netflix Stock Is Down 45%. Is It Time to Press Play?
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPckhXbTd4MVRtNFZqR3EyZkhQQlFIVVhZYml1N3FnbnhMWHpLYkY3V3J0WDRJME9qZ1hIeGs0ZlBGXzEwakZlakw3SzEwUnF6RThtQVhhZk9YdWVOaUs4UGUxVG9KUExiYTRlNnY5eGJ2aEkzSjlyNkRwV3NJcmZCbDE1WnlpYU85bnRHQV9HUWhGQnpaWlBN?oc=5>

### Netflix (NASDAQ:NFLX) Stock Falls 1.3% - What's Next?
- Summary: Netflix (NASDAQ:NFLX) Stock Falls 1.3% - What's Next?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNVU9YeHRROHVhOHZhU0d2b0szLVJjVFMwczV4NDhLVGdNNFJseUFSZkFXSHlReF9pQXRLSmpza1FMZXdUTURZQ0lRUE9rTU1FNlhJaWtoazhJRjJJcGpmbG1zMkYtWlJaTFVUV0JpV2VIUUhTRFNPaWxCRThnczlkdTBSa3ByNXFZVkVzdEVLcS1ORXB4bllhWU5rZTkyZ0xGQy1fVjlNOFQ?oc=5>

### Netflix (NFLX) Suffers a Larger Drop Than the General Market: Key Insights
- Summary: Stock underperformed market, signaling potential weakness.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQTnhvSHVhdVp0bGx1SEgzQm12ek9mMEdOdDhBdnhMYUtHd2VKUTFPeXJ5cnpPUnh1TW41UGVVZ3hDaS1tSUJTaTVmX1dpWWpFSktxRDdyT0g0aHJBVzhDVU1hMERqN3JLbVVIbXVnMWpYLWg1eGpXRmsxXzRrbWk3S09iTlE2R0N1Q0FubU9EX0Y2bW1wY29xMkFkVC1RZw?oc=5>

### No Turnaround For Netflix
- Summary: Lack of recovery points to ongoing challenges.
- Date: 2026-12-01 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPTzhvZzdEalYyLXNXWWlFSlgxbXVpN3Y3bno2ZFNSaDl1T1JTVVd1N1dyYmdoRDRTZ3pMOVR3N0VuQ2lvS1JUV2h0c1BDSEo4MHJsaVp6T3VwU2lDeVp6VHc3RUQ1M1RTU1FkNi1XbEw3aDhjRUs1M3EwbmhJczFvVWF5UzZqQXRwWVZ5ckE1bw?oc=5>

### Netflix Stock Remains Near 52-Week Low as Shares Struggle to Recover
- Summary: Shares stuck near 52‑week low, indicating weak market sentiment.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxOMHl3N2kyOUpFRnVrZmdfWFVyQk1IQ28telRsekc4M3JjUmdXQy0wSFNPdGVBVldHY202TFIwcy1JOUwtYlNmSTNlZmRoNmtiT1RRMXJ4Wms4Z3N4S0J6WkMyVUVZRXplR2dtMlJFRzR1enZkWW0xOTBua2lGczZTOHUxR1lSV256aENCendSNW5rOVdNZWRPOFB4cjdLcG9IRHI5VzZXay1MVVJSZ1lhZkxrTUZfWi1ZdVp3LXhPRU1mUjVlMUVzeQ?oc=5>

### NFLX, AMZN, DIS, SKYD Stocks In Focus: UK Could Reportedly Make Netflix And Amazon Prime Subscribers Pay BBC License Fee
- Summary: Possible new licensing fee could increase operating costs for Netflix.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOT2VIajd4VEpyMlhhNHFMaW1KZE01RWMzYmJnMHE0TFlBM081RnZfeDN4NjZDMi0wVXJQWHhVUVg1QVNQM1pxWmR4U0djSmNzZ0ZKaW1xeTBraUVMWnFXbXo4MkVBTnYzWTltUEVTOFloVWpmeE50blJKWTY1QUtGV3hmUkhXVlR0b2xtcGtoUGV3V3VxdTFaUg?oc=5>

### Netflix: Do Not Fixate On The Low ‘Engagement’ Growth (NASDAQ:NFLX)
- Summary: Netflix cautions against focusing on low engagement growth, signaling potential performance concerns.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPWUF4c1h4a2NoY1lEUmljZjZEYmlwTUJXZUYwdFFRR3JjckJoMURwZExMQU5iNTlrNW5ERHRDME5HUEJNWklPVnp5Ni1UOW05TlpYeXN2TTJ2ZzlJTHNUUHoycndJS3pISDE3V2xKR2ZaZzNMZ2hYRUZKckhVQm1BM2IybVlESkxGSW45a0xNTmdpRldFZVE?oc=5>

## CATALYSTS

### Netflix (NASDAQ: NFLX) Stock Trades Near A Decade-Low Valuation As $4.8B Buyback Signals Management Confidence
- Summary: Netflix (NASDAQ: NFLX) Stock Trades Near A Decade-Low Valuation As $4.8B Buyback Signals Management Confidence
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxQOE9mcW81VUYtR0FGYzhjUFBPcEdlQ2pKbzRUN1FqRU93ZUxMYWNBYkFRVllMZ1JsdlZjZU0ybHRqZWF0RTc3WW1rQUxUY1BRbUx5QVRtZVRXY1B3UlB2UmxGbjRQb01YRHI3eDZ2LXR5WUdwM200Q0Q1a19TVEVWMzBoVkRfYk52dUVzdWZMaUVIZjRSdUZoakNVRE44TkNLS282NE84OUpUNzctYW9MMlpIMTU1eGdscjNwQlhRN1pkNV9qRWhJdzBfeEVCeUJlMUNUV195Q3hhY0xkd3g0OXAxazNucG9HWkdV?oc=5>

### Netflix CEO sees long runway for double-digit growth, margin expansion with streaming (NFLX:NASDAQ)
- Summary: CEO projects sustained double‑digit growth and margin expansion via streaming.
- Date: 2026-12-07 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNalVMRThsLTZmNmdOSFNUa1hrdTNIakRIWS1lXy1CWU9XVjhPY2VxZy1sNV9ZTHVJb1JaSUFoOEdnMWd3VzVLUVpSdms4aHRibkdIckpsRWpkeVoxZENwWmhvV0dyR3NpQmdTV1d0ZjJ5Y0xPbTRraVpZMmZRaXRkamlidHd2MHp6M2s5NkZYYVdPQW5mLVJLaWs3UXlCekdmM3BBMVJjaWxoRGN4VzQ4ZFIxTnhtMFZYRVdFOTU4Zw?oc=5>

### NFLX Stock: Netflix Reportedly Recruits ‘Barbie’ And ‘Sinner’ Producers To Lead New Film Label
- Summary: Netflix hires high‑profile producers to launch a new film label.
- Date: 2026-12-01 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxNWHlnU1dJZHgtWnhwQjg1ZkR4XzdValZXRDY1RFl0azc2R1N5cnpNOXowa1l5SDZ6cTA4NWJrZ09iMkFHQUQ0SHkyMklWc29Kc3ZxV25od0ROSmZKX3Z3VWxXaHRUNGVmYUV5Um1HMVpFUE95anp5ZG9pLVN2TVNMbmtta1pJc1ljdTZ4NnpQd2lTd1pfR2t3SHIyVlBXNFNhVHNGVGxHV0NsblpISnJfUHdTdmM3R0tPcE11OXZ4bm5jaVFKNHhnZHFPNGNsVGpCZFBEYzFPeDdTdjZEUWVpelZOb2s?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NFLX** | **17.05** | **8.27** | **15.76** | **11.80** | **242,191,106,048.00 USD** | **-41.16** |
| DIS | 23.61 | 2.07 | 12.21 | 15.50 | 227,065,479,168.00 USD | 28.08 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| CMCSA | 7.96 | 0.97 | 5.05 | -6.10 | 89,343,311,872.00 USD | 3.56 |

Peers fetched as_of: 2026-12-07; NFLX reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-19 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMilAFBVV95cUxPQUlCTU5oYjBIb2R6Z3pBWHQ5NGpLa3hlTWhfdG5mYkFPQmRsdjdlMVJ1ZWRKQ0xfRm1aVWgyYzh6VUFqbmJybThmbXlhX3FXLVk5Ty1WdVZvTjZKb25qTEpxYllVM2JLbzBOcjhkc2FDc0hoQ1hMSjBJVnFZZ3d3LU93Tm43TUFjQXJvSUxiWGRSeTV4?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOXzZnWGdETl8wYnF4MHVWVTZqTnIyTm5yaTQ2YVRqMjlwZkpBVU4zOERhcHA2NUZkbVpORVk1aUZ4bXFuc3REamJtYTNUaGRUMk5LNXJoalkzQzBGUGJzZ3NrLURpdk53aDlUeHVhSTBmRi1aUm5ENmZlWHNwdklTcldEUXNUaEh1a1NKQW1WYmpzdWJpN0pMVWxnVEd5OF9mbWc3VnZyS1g3QQ?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQRF9BQmpqQUZBb2FCcE9lcDFTUlN2amtNeXgtWks0anN3WV8zZEtjWmJNdlVodzJBMUEtRVo0c21yVllZMmFRb2VLSlUzSjBYVjQwVGl2SzNVYk1kd2pfclRTRFBIaFhFN0NpSjBXQXdTa0t1eU5nd0NmcDVCMjVxUWhwUVlSTk1pNXF1RWt2eVpFWUJhckx4WXU5WDNaaUgyUVpONDhmeHZJQnM?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOOGlid3dPcllPZnhTdE9teXpxdFJUdzlmUEh0NFY0UnJoWXVsNzhDbkFBenV4eEZ0SFgyZ0dIakhwQ1ZaU1dtamdtMXFvTjBjTUkwaUw0VDdnYmdKTXNpTzhMb1c0VTdqZ0Q0Q0lrZ0I5em96QVZLS2NzdjRwS0dCWmtNT3Y2UksyMGJrZTBqYk90SzF0WGtCckM5bmY2OVNSZ3BfVQ?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOelByektXSFlMT2pycHNLemhISU9Ddk9zN0NzWVJVMmJaQjlLNlZnMWxqUmZUdUxLVUtqc1o3WkItSWU1dTdDaXNwRmJqcjZhUEJHQ3hLZ3ZaS05jZTBRN0ZDdjVVVU4zMElSUGF4SUpLWjN0aUhRYkcxbGFCbVZxN3hqWlJ0RmRCS2lCaDZYTTJSWVllSXZ6MGRnalROUi10TFdaM01SYUJmNTlXcnluRU1n?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPckhXbTd4MVRtNFZqR3EyZkhQQlFIVVhZYml1N3FnbnhMWHpLYkY3V3J0WDRJME9qZ1hIeGs0ZlBGXzEwakZlakw3SzEwUnF6RThtQVhhZk9YdWVOaUs4UGUxVG9KUExiYTRlNnY5eGJ2aEkzSjlyNkRwV3NJcmZCbDE1WnlpYU85bnRHQV9HUWhGQnpaWlBN?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNVU9YeHRROHVhOHZhU0d2b0szLVJjVFMwczV4NDhLVGdNNFJseUFSZkFXSHlReF9pQXRLSmpza1FMZXdUTURZQ0lRUE9rTU1FNlhJaWtoazhJRjJJcGpmbG1zMkYtWlJaTFVUV0JpV2VIUUhTRFNPaWxCRThnczlkdTBSa3ByNXFZVkVzdEVLcS1ORXB4bllhWU5rZTkyZ0xGQy1fVjlNOFQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQTnhvSHVhdVp0bGx1SEgzQm12ek9mMEdOdDhBdnhMYUtHd2VKUTFPeXJ5cnpPUnh1TW41UGVVZ3hDaS1tSUJTaTVmX1dpWWpFSktxRDdyT0g0aHJBVzhDVU1hMERqN3JLbVVIbXVnMWpYLWg1eGpXRmsxXzRrbWk3S09iTlE2R0N1Q0FubU9EX0Y2bW1wY29xMkFkVC1RZw?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPTzhvZzdEalYyLXNXWWlFSlgxbXVpN3Y3bno2ZFNSaDl1T1JTVVd1N1dyYmdoRDRTZ3pMOVR3N0VuQ2lvS1JUV2h0c1BDSEo4MHJsaVp6T3VwU2lDeVp6VHc3RUQ1M1RTU1FkNi1XbEw3aDhjRUs1M3EwbmhJczFvVWF5UzZqQXRwWVZ5ckE1bw?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxOMHl3N2kyOUpFRnVrZmdfWFVyQk1IQ28telRsekc4M3JjUmdXQy0wSFNPdGVBVldHY202TFIwcy1JOUwtYlNmSTNlZmRoNmtiT1RRMXJ4Wms4Z3N4S0J6WkMyVUVZRXplR2dtMlJFRzR1enZkWW0xOTBua2lGczZTOHUxR1lSV256aENCendSNW5rOVdNZWRPOFB4cjdLcG9IRHI5VzZXay1MVVJSZ1lhZkxrTUZfWi1ZdVp3LXhPRU1mUjVlMUVzeQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOT2VIajd4VEpyMlhhNHFMaW1KZE01RWMzYmJnMHE0TFlBM081RnZfeDN4NjZDMi0wVXJQWHhVUVg1QVNQM1pxWmR4U0djSmNzZ0ZKaW1xeTBraUVMWnFXbXo4MkVBTnYzWTltUEVTOFloVWpmeE50blJKWTY1QUtGV3hmUkhXVlR0b2xtcGtoUGV3V3VxdTFaUg?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPWUF4c1h4a2NoY1lEUmljZjZEYmlwTUJXZUYwdFFRR3JjckJoMURwZExMQU5iNTlrNW5ERHRDME5HUEJNWklPVnp5Ni1UOW05TlpYeXN2TTJ2ZzlJTHNUUHoycndJS3pISDE3V2xKR2ZaZzNMZ2hYRUZKckhVQm1BM2IybVlESkxGSW45a0xNTmdpRldFZVE?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxQOE9mcW81VUYtR0FGYzhjUFBPcEdlQ2pKbzRUN1FqRU93ZUxMYWNBYkFRVllMZ1JsdlZjZU0ybHRqZWF0RTc3WW1rQUxUY1BRbUx5QVRtZVRXY1B3UlB2UmxGbjRQb01YRHI3eDZ2LXR5WUdwM200Q0Q1a19TVEVWMzBoVkRfYk52dUVzdWZMaUVIZjRSdUZoakNVRE44TkNLS282NE84OUpUNzctYW9MMlpIMTU1eGdscjNwQlhRN1pkNV9qRWhJdzBfeEVCeUJlMUNUV195Q3hhY0xkd3g0OXAxazNucG9HWkdV?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNalVMRThsLTZmNmdOSFNUa1hrdTNIakRIWS1lXy1CWU9XVjhPY2VxZy1sNV9ZTHVJb1JaSUFoOEdnMWd3VzVLUVpSdms4aHRibkdIckpsRWpkeVoxZENwWmhvV0dyR3NpQmdTV1d0ZjJ5Y0xPbTRraVpZMmZRaXRkamlidHd2MHp6M2s5NkZYYVdPQW5mLVJLaWs3UXlCekdmM3BBMVJjaWxoRGN4VzQ4ZFIxTnhtMFZYRVdFOTU4Zw?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxNWHlnU1dJZHgtWnhwQjg1ZkR4XzdValZXRDY1RFl0azc2R1N5cnpNOXowa1l5SDZ6cTA4NWJrZ09iMkFHQUQ0SHkyMklWc29Kc3ZxV25od0ROSmZKX3Z3VWxXaHRUNGVmYUV5Um1HMVpFUE95anp5ZG9pLVN2TVNMbmtta1pJc1ljdTZ4NnpQd2lTd1pfR2t3SHIyVlBXNFNhVHNGVGxHV0NsblpISnJfUHdTdmM3R0tPcE11OXZ4bm5jaVFKNHhnZHFPNGNsVGpCZFBEYzFPeDdTdjZEUWVpelZOb2s?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
