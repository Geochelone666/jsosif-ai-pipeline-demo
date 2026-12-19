# NFLX Intelligence Report

- ticker: **NFLX**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/NFLX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NFLX/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T03:49:30.308262+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 4, 'ai': 11, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/NFLX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 15 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 61.5300 |
| Return 1D (%) | 1.7361 |
| Return 1W (%) | -0.5817 |
| Return 1M (%) | 2.8586 |
| Return YTD (%) | -34.3750 |
| Return 1Y (%) | -34.5426 |
| Annualized volatility (%) | 35.6928 |
| Beta vs SPY | 0.4082 |
| Max drawdown (%) | -47.3699 |
| Sharpe (rf=0) | -1.0141 |
| Downside deviation (rf=0, %) | 25.6063 |
| Sortino (rf=0) | -1.4136 |
| Historical VaR 95% (1D, %) | 3.2526 |
| Historical ES 95% (1D, %) | 4.9209 |
| Correlation vs SPY | 0.1812 |
| Tracking error vs SPY (%) | 36.3329 |
| P/E (trailing) | 17.48 |
| P/B | 8.63 |
| EV/EBITDA | 16.42 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 16.38 |
| Gross margin (%) | 50.69 |
| Operating margin (%) | 31.30 |
| Return on equity (%) | 53.46 |
| Free cash flow yield (%) | 10.08 |
| MA50 | 62.8994 |
| Close vs MA50 (%) | -2.1771 |
| MA200 | 77.6320 |
| Close vs MA200 (%) | -20.7415 |
| RSI (14, Wilder) | 52.4047 |
| MACD (12,26) | -0.6468 |
| MACD signal (9) | -1.0505 |
| MACD histogram | 0.4037 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NFLX': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 61.5300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.7361 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.5817 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.8586 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -34.3750 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -34.5426 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.6928 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 25.6063 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.4136 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2526 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9209 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1812 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.3329 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4082 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.3699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -1.0141 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.3754 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 50.6850 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.2960 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 53.4630 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 10.0830 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.4801 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.4047 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.4037 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.1771 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -20.7415 -> Clearly below the moving-average trend level.

## TAILWINDS

### NFLX Stock Jumps 4%: Netflix Reportedly Wins Streaming Rights For FIFA World Cup For Two Years, Outbidding Fox, Amazon
- Summary: NFLX Stock Jumps 4%: Netflix Reportedly Wins Streaming Rights For FIFA World Cup For Two Years, Outbidding Fox, Amazon
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQNUFZZEpPMzJlVW9zaTBnZUl0dzN6b3BxTzFuS1MwazhNZjlyX3dOQkpUY050NldDS0RaZEhyWXhOSHo2YzBOX09hbEdkVHlDdVlwbzJGZVd4cHlKVFBvMnUtM3hCS1h2TGk1eE9yeGl5dmJBbllNZXpzX2hDZ1l4Q2dqZHBtMzJBN2U4d1NCN1dYNGV2ek1nQk53?oc=5>

### Netflix (NASDAQ:NFLX): Affordable Growth at a Reasonable Valuation
- Summary: Analyst notes Netflix offers growth at a reasonable valuation, indicating positive outlook.
- Date: 2026-12-16 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQaXQyZGFzNDBPM01WN2FHSlYwVXlPZDZraGV1Z0daYmEwTTN2V1BXb2NGc2g5VV9LSGktYVhubTlZekVZVndkaXFUQzVXNXZQUExWLU1RX0VWRXV1S0cxZVd0T1NMcUFLVzdrSm5KY3B6dm9iQnVWWEJxQ3V0eXNEWE14WkZLTUo1Mkwwbk5zLUJRYkVpZDVBd1VBWEtCdEd1V3VlZWRiamVUeGV2d2JNdUFIM2g?oc=5>

### World Cup goes to Netflix: Exclusive U.S. rights for 2030, 2034 (NFLX)
- Summary: Netflix secures exclusive U.S. rights to FIFA World Cup 2030 and 2034, expanding content library and attracting viewers.
- Date: 2026-12-18 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOMWU2SXVHTzR0R1ZNOHhIZnNQOXVZdzA5Skh1YnN1aHRJQjNnUUhrMmtEZjVsbV8tUVFiaWI0X1Y2SmZFcnRlLTZZMjBoQW1PZEQxUDhpWWxST194YVJMcjBlSEtNVFdjYThtdzhaemJ1dHpXMGNkaWFud3p6aWlXRGwwT2hZQ3VWakJ5QnFoVi1qazlaM1pQZTc2M0tYUQ?oc=5>

### Anime Was Worth 11.1% of Netflix’s 2025 Revenue; Netflix Stock (NASDAQ:NFLX) Gains
- Summary: Anime contributed 11.1% of projected 2025 revenue, indicating strong growth in this segment.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQRFB4QkFFeVFTZHU5cmowbVVZb1Q2TlVyM1RGc3BIVEJHWEEtWDlsaTlCN1hGSDRIOWFVUUpMV2FFLWI3SU5GUXFhbFhxaHpWZFNUQnVTM3BENl9xRy1QZkQzcmJpVWNTQjBLVGFqSnFOVU04akJuWkx0V2t1YlVyS0FxSUN3dWNZT2ptUXgzeEJqa0wxd3M3RzdRcXJvQ0xuTXBMS0NmTWNJUQ?oc=5>

## HEADWINDS

### Netflix Stock (NFLX) Falls 4.0% as Jefferies Revises View (Dec 14)
- Summary: Netflix Stock (NFLX) Falls 4.0% as Jefferies Revises View (Dec 14)
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxPRTBXTnNYOXBPSklJeGtuRUIyenJodE9Sckc0WGhONmdBQnlDZDdESnhWeUlTUjIzNk5rSUh0aTl4WmdoeURMRi1NSE4wRVd1UWoxcVZjOF94S1VkbTk3TlYwb1FuU0x3ZGE3c1VaNkNRZFBnU2dPWmM4eTNCTUcxejd3?oc=5>

### Why Netflix (NFLX) Stock Is Down Today
- Summary: Shares fell due to market concerns and weaker-than-expected earnings guidance.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxQeVBMcy1pVUVmTnhienlSd1FYX0czLVFhUVhNNV92d3VsVG10U3NCZnRpMERGc0dTcW11X2F5TEhQXzJMdU5TUENSbFlQSXlQeHRSTzd4a2JwVWJNRUY3a1piTUljVEc0UDk1dWlpX3BwRmNBOHUwTzZEN3RfQzRNdg?oc=5>

### Netflix Stock’s Correction Deepens as Piper Sandler Turns Neutral
- Summary: Piper Sandler’s neutral stance deepened share correction.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPdEhiYWNlVUxsZVI2MGdKT2ZacXN0QjMxa0R0a3NOOHRjTjdaMHE0YXdxXzM5MkxjYWxOOUZzMkRNUVVfWFZXTGVBTVVvR1ROZjAyYmktMG5FZ2lLQVNPYVo0cTRRYXIxYWREa0NrdlgxVTVZdUxYWEFJZV91cTdvRVFYSmNKUXFsclBZVkdFaHRQODFIZFNTZ1NKS1E0V3BZM0liblF4b3F3N2pS?oc=5>

### Stock Market Today, Dec. 14: Netflix Falls on Analyst Price Target Cut and Heavy Sports Rights Spending
- Summary: Analyst cuts and high sports spending pressured Netflix shares.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi8wFBVV95cUxPdE03Z0hHa1FHOUtJb0EyRXh3RTVNaHRqUGl1dEFCZVc1OFg1V0tUOTJPeWRWUFNJTTkxclQxTS1IbWhDOVZzQ2RtcF9GUm5uWWN2Y0NUTk96NkJmZmp6VU1kUnpfLWI1RGhkLTY5enJ0R1RpbXFTV3VNMmF3Yl9xQ0pObnV1cTRQUmhzNVl1Y2pJNTROLV8xV2hIUmFGejJmUVRRV1VJcC0yYzhqOTROU3gxYW93MV9hWk9QTzBVUUo5SEozbkoyNXFTdU5OQ1lzdzRiMkpfUVZBczI4amNvVkQyd1FFVElCa2hkd1RPNzJCVlE?oc=5>

### Netflix, Disney+ face tougher content standards under new UK rules (NFLX)
- Summary: UK rules impose stricter content standards, potentially increasing compliance costs for Netflix.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNWV9HbXQ0RHA0RXdoRmY1b2xubEhjZ3l6akhIWkFOSzAzVVBrZnc5VTBVb2ROZUI3STdtWjNTRW5EanlPYkExZnFMQzFEdm1jMVhobUQ1QWlVYUttYWV6WWNuakpDXzFoZm9qR053MEZYWERQb1dNdHNXM0V2eEMxbGJWNVhFYUNLaHU4NkluMjU4WXlDSkEzQllOSXlWNml0cnlyaQ?oc=5>

### Why Netflix Stock Got Rocked Today
- Summary: Netflix stock fell sharply today, indicating a negative market reaction.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxPSXdaem1XM3lNUVF1azJYSkQteGlsd24zNnRlMjBQWHNxVjdETXBJbTFHeDdpZm1NdlpHNXhVZjRwWmhjWjhiX21XdzBHWGpVZWp6TzdoZnpJcV9Sa0lNcWZqcjJKMWxPSXFYckpVUGlSdWtFZmJQOGtlQnRCVHVZTDExZw?oc=5>

## CATALYSTS

### Netflix stock nears a death cross as analysts slash price targets for 2027
- Summary: Netflix stock nears a death cross as analysts slash price targets for 2027
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPZHU4YThOZ0tXMjBPTTZZbGRsWURxQ3BHOGhjSEdQSFNwNXN4ZHJwdnJETmtuZnU1dVdBMlEwRUFFQ3llUFpFMzZtbDJjX0pBUVVROVI2Qzd6TkUzS25tQzA5TlpzMk9HdHdaQUJqRVlocmtDWk9wRWVkT0p0eHBTOFZUTndDOEJrZElhQm9uemdjT2wxWVp2OGVPM0xlN1BWTDM5T1puYUJHYl9OTlNR?oc=5>

### NFLX Stock Eyes Worst Day In Over A Month On Jefferies Price Target Cut: Analyst Sees Trouble For Internet Companies
- Summary: NFLX Stock Eyes Worst Day In Over A Month On Jefferies Price Target Cut: Analyst Sees Trouble For Internet Companies
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOTU9uWmg0VFNRdEZuVlhheDZFOG5JSWVBSFVaVEl1X0V3MHFEblJnZktINzZkdmctSVlMUTJuNmRybGNSVEtUWFp0OTlkcHUtbmdIaExLc2hvZ3dERjFOdnJoSEtfYXdraWRaZ0ZzNTZGQXdfU2tjZWZRWllRWVR0cXJMRnpwRUdUUUl5YXJlRDVCVmM5?oc=5>

### Netflix Stock Is Now Cheaper Than Disney — Can Its $4B World Cup Bet Help Unlock 38% Upside?
- Summary: Netflix's $4B World Cup bet could unlock significant upside.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPVVhQRHE2ZUY5eFFVZUlzRVh5b0t4cWRzRDNISWNURjBUeVp1RmJtVndTWVBCRllHRGhpOVc3Ni1DU2dmYW1xR2dDM3o0Ql9vY2Q4ZmxpT1Y5X3hJdUMyekJsZ3BWSDdtTWNmbDh0M1pzQ093aGppbWNFVklCa21uSFBSUjUwV29LLXBQZVZsVGptNWxoYURnNnl6WEdueEg4bUhr?oc=5>

### Will Netflix's Disciplined Capex Plans Keep Lifting the Stock in 2027?
- Summary: Netflix's future capital expenditure strategy may support long-term stock growth.
- Date: 2026-12-17 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxPcEZobnJVVjhNeV8tYVNmeXBtbEtSeHprT1RERmhvWE41YWpnNXF0V05sSl9JdGdEN25BYlZodW9XMHhfMjJMNXdISWlDV2NwQXJPWEJGb3BjeVVGZUVhU2JVVHplYkRfRmFQTldtTnlyblhiODJxREV6WmdRWDRKeTNIVTNrSmU0dVNHR1JBeUZFNnE1MHBCU3NfajJ3RGZYT3hJcWd4dHNiN29NdkF6WW1tWlRCTURra0RpUEY0TzdRcU0?oc=5>

## RISKS

### Why Jefferies Urges Selectivity on Netflix (NFLX)
- Summary: Jefferies advises cautious investment in Netflix, suggesting potential downside risks.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNTkc3TTV1bWVvQ3NIdTluWHhTSHhBcExXOXpibmFmZTA1QmE1Z29uTTNFeUpsZFE3a2xRaDZfd21fVVFWRTBCNFJzNlNZS0FsS0hSdnYxamxqcVNxNXJlLWxEaUR1c1k1NW1KamZacjV4MXFxakNfZ0pvUXVNUDJaRGI2enFQTUI1cTIwcmM4cjFzSHA3d0pCQmpnbXRQX3hXZEsyVHYzWQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NFLX** | **17.48** | **8.63** | **16.42** | **11.80** | **252,662,235,136.00 USD** | **-34.54** |
| DIS | 22.93 | 2.01 | 11.92 | 15.50 | 220,540,780,544.00 USD | 17.21 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| CMCSA | 8.09 | 1.02 | 5.20 | -6.10 | 94,527,791,104.00 USD | -1.14 |

Peers fetched as_of: 2026-12-18; NFLX reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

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
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 12,874,176,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,663,927,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1065280/000106528026000291/nflx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimgFBVV95cUxQNUFZZEpPMzJlVW9zaTBnZUl0dzN6b3BxTzFuS1MwazhNZjlyX3dOQkpUY050NldDS0RaZEhyWXhOSHo2YzBOX09hbEdkVHlDdVlwbzJGZVd4cHlKVFBvMnUtM3hCS1h2TGk1eE9yeGl5dmJBbllNZXpzX2hDZ1l4Q2dqZHBtMzJBN2U4d1NCN1dYNGV2ek1nQk53?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQaXQyZGFzNDBPM01WN2FHSlYwVXlPZDZraGV1Z0daYmEwTTN2V1BXb2NGc2g5VV9LSGktYVhubTlZekVZVndkaXFUQzVXNXZQUExWLU1RX0VWRXV1S0cxZVd0T1NMcUFLVzdrSm5KY3B6dm9iQnVWWEJxQ3V0eXNEWE14WkZLTUo1Mkwwbk5zLUJRYkVpZDVBd1VBWEtCdEd1V3VlZWRiamVUeGV2d2JNdUFIM2g?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOMWU2SXVHTzR0R1ZNOHhIZnNQOXVZdzA5Skh1YnN1aHRJQjNnUUhrMmtEZjVsbV8tUVFiaWI0X1Y2SmZFcnRlLTZZMjBoQW1PZEQxUDhpWWxST194YVJMcjBlSEtNVFdjYThtdzhaemJ1dHpXMGNkaWFud3p6aWlXRGwwT2hZQ3VWakJ5QnFoVi1qazlaM1pQZTc2M0tYUQ?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQRFB4QkFFeVFTZHU5cmowbVVZb1Q2TlVyM1RGc3BIVEJHWEEtWDlsaTlCN1hGSDRIOWFVUUpMV2FFLWI3SU5GUXFhbFhxaHpWZFNUQnVTM3BENl9xRy1QZkQzcmJpVWNTQjBLVGFqSnFOVU04akJuWkx0V2t1YlVyS0FxSUN3dWNZT2ptUXgzeEJqa0wxd3M3RzdRcXJvQ0xuTXBMS0NmTWNJUQ?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxPRTBXTnNYOXBPSklJeGtuRUIyenJodE9Sckc0WGhONmdBQnlDZDdESnhWeUlTUjIzNk5rSUh0aTl4WmdoeURMRi1NSE4wRVd1UWoxcVZjOF94S1VkbTk3TlYwb1FuU0x3ZGE3c1VaNkNRZFBnU2dPWmM4eTNCTUcxejd3?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxQeVBMcy1pVUVmTnhienlSd1FYX0czLVFhUVhNNV92d3VsVG10U3NCZnRpMERGc0dTcW11X2F5TEhQXzJMdU5TUENSbFlQSXlQeHRSTzd4a2JwVWJNRUY3a1piTUljVEc0UDk1dWlpX3BwRmNBOHUwTzZEN3RfQzRNdg?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPdEhiYWNlVUxsZVI2MGdKT2ZacXN0QjMxa0R0a3NOOHRjTjdaMHE0YXdxXzM5MkxjYWxOOUZzMkRNUVVfWFZXTGVBTVVvR1ROZjAyYmktMG5FZ2lLQVNPYVo0cTRRYXIxYWREa0NrdlgxVTVZdUxYWEFJZV91cTdvRVFYSmNKUXFsclBZVkdFaHRQODFIZFNTZ1NKS1E0V3BZM0liblF4b3F3N2pS?oc=5
- https://news.google.com/rss/articles/CBMi8wFBVV95cUxPdE03Z0hHa1FHOUtJb0EyRXh3RTVNaHRqUGl1dEFCZVc1OFg1V0tUOTJPeWRWUFNJTTkxclQxTS1IbWhDOVZzQ2RtcF9GUm5uWWN2Y0NUTk96NkJmZmp6VU1kUnpfLWI1RGhkLTY5enJ0R1RpbXFTV3VNMmF3Yl9xQ0pObnV1cTRQUmhzNVl1Y2pJNTROLV8xV2hIUmFGejJmUVRRV1VJcC0yYzhqOTROU3gxYW93MV9hWk9QTzBVUUo5SEozbkoyNXFTdU5OQ1lzdzRiMkpfUVZBczI4amNvVkQyd1FFVElCa2hkd1RPNzJCVlE?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNWV9HbXQ0RHA0RXdoRmY1b2xubEhjZ3l6akhIWkFOSzAzVVBrZnc5VTBVb2ROZUI3STdtWjNTRW5EanlPYkExZnFMQzFEdm1jMVhobUQ1QWlVYUttYWV6WWNuakpDXzFoZm9qR053MEZYWERQb1dNdHNXM0V2eEMxbGJWNVhFYUNLaHU4NkluMjU4WXlDSkEzQllOSXlWNml0cnlyaQ?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxPSXdaem1XM3lNUVF1azJYSkQteGlsd24zNnRlMjBQWHNxVjdETXBJbTFHeDdpZm1NdlpHNXhVZjRwWmhjWjhiX21XdzBHWGpVZWp6TzdoZnpJcV9Sa0lNcWZqcjJKMWxPSXFYckpVUGlSdWtFZmJQOGtlQnRCVHVZTDExZw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOZXNzcHdKdVVVRDk3eUF0Y2pxQ0RwNHhQSkNxOWFZaFFXVUNnTjRyeGhXX2tIaDJXaTlxbUlKN0MzLVlaa0xQT2tkQWstWU83OG0tREJPOGxURm1VRGtmQWkydlUtX2gwVGFrdmRIdVd0ems1TDIyVmd2TVdDUF80N3ZWMDZ2RkFEcUNTX0tGUFVNR0ZJcENvaQ?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPZHU4YThOZ0tXMjBPTTZZbGRsWURxQ3BHOGhjSEdQSFNwNXN4ZHJwdnJETmtuZnU1dVdBMlEwRUFFQ3llUFpFMzZtbDJjX0pBUVVROVI2Qzd6TkUzS25tQzA5TlpzMk9HdHdaQUJqRVlocmtDWk9wRWVkT0p0eHBTOFZUTndDOEJrZElhQm9uemdjT2wxWVp2OGVPM0xlN1BWTDM5T1puYUJHYl9OTlNR?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOTU9uWmg0VFNRdEZuVlhheDZFOG5JSWVBSFVaVEl1X0V3MHFEblJnZktINzZkdmctSVlMUTJuNmRybGNSVEtUWFp0OTlkcHUtbmdIaExLc2hvZ3dERjFOdnJoSEtfYXdraWRaZ0ZzNTZGQXdfU2tjZWZRWllRWVR0cXJMRnpwRUdUUUl5YXJlRDVCVmM5?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPVVhQRHE2ZUY5eFFVZUlzRVh5b0t4cWRzRDNISWNURjBUeVp1RmJtVndTWVBCRllHRGhpOVc3Ni1DU2dmYW1xR2dDM3o0Ql9vY2Q4ZmxpT1Y5X3hJdUMyekJsZ3BWSDdtTWNmbDh0M1pzQ093aGppbWNFVklCa21uSFBSUjUwV29LLXBQZVZsVGptNWxoYURnNnl6WEdueEg4bUhr?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPcEZobnJVVjhNeV8tYVNmeXBtbEtSeHprT1RERmhvWE41YWpnNXF0V05sSl9JdGdEN25BYlZodW9XMHhfMjJMNXdISWlDV2NwQXJPWEJGb3BjeVVGZUVhU2JVVHplYkRfRmFQTldtTnlyblhiODJxREV6WmdRWDRKeTNIVTNrSmU0dVNHR1JBeUZFNnE1MHBCU3NfajJ3RGZYT3hJcWd4dHNiN29NdkF6WW1tWlRCTURra0RpUEY0TzdRcU0?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNTkc3TTV1bWVvQ3NIdTluWHhTSHhBcExXOXpibmFmZTA1QmE1Z29uTTNFeUpsZFE3a2xRaDZfd21fVVFWRTBCNFJzNlNZS0FsS0hSdnYxamxqcVNxNXJlLWxEaUR1c1k1NW1KamZacjV4MXFxakNfZ0pvUXVNUDJaRGI2enFQTUI1cTIwcmM4cjFzSHA3d0pCQmpnbXRQX3hXZEsyVHYzWQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
