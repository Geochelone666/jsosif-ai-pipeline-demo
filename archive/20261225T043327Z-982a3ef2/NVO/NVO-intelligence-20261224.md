# NVO Intelligence Report

- ticker: **NVO**
- Report as_of: **2026-12-24**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/NVO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVO/key-statistics/
- AI analysis snapshot as_of: **2026-12-24**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-25T04:47:32.315052+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 3, 'ai': 8, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261224T044910Z-2ea5d964/NVO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 13 named publishers; 1 exact duplicates; 18 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 39.6100 |
| Return 1D (%) | 0.8401 |
| Return 1W (%) | -1.4922 |
| Return 1M (%) | -1.7365 |
| Return YTD (%) | -18.2637 |
| Return 1Y (%) | -20.8763 |
| Annualized volatility (%) | 44.0033 |
| Beta vs SPY | 0.7787 |
| Max drawdown (%) | -43.6699 |
| Sharpe (rf=0) | -0.3089 |
| Downside deviation (rf=0, %) | 33.7116 |
| Sortino (rf=0) | -0.4032 |
| Historical VaR 95% (1D, %) | 3.1211 |
| Historical ES 95% (1D, %) | 7.0669 |
| Correlation vs SPY | 0.2805 |
| Tracking error vs SPY (%) | 42.3816 |
| P/E (trailing) | 10.03 |
| P/B | 5.34 |
| EV/EBITDA | 1.45 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 11.28 |
| Gross margin (%) | 83.33 |
| Operating margin (%) | 50.78 |
| Return on equity (%) | 58.38 |
| Free cash flow yield (%) | N/A |
| MA50 | 40.0246 |
| Close vs MA50 (%) | -1.0359 |
| MA200 | 42.1928 |
| Close vs MA200 (%) | -6.1214 |
| RSI (14, Wilder) | 47.9390 |
| MACD (12,26) | -0.3491 |
| MACD signal (9) | -0.1961 |
| MACD histogram | -0.1530 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVO': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 39.6100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.8401 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.4922 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.7365 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -18.2637 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -20.8763 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.0033 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.7116 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.4032 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1211 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 7.0669 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2805 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 42.3816 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7787 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.6699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.3089 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.2771 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 83.3330 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 50.7790 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 58.3840 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 10.0278 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.9390 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1530 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.0359 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.1214 -> Clearly below the moving-average trend level.

## TAILWINDS

### Novo Snatches An Obesity Win. So Why Is The Stock Losing?
- Summary: Novo Nordisk secures a win in obesity treatment, boosting product prospects.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNX3pyS1VJWGNfXzlYWEU1QmpyOWtLSWJOT3ozLUk1N3hLLWk3eGFGUUd5TU5TQW1pNmhyUElmcUhULThOeWljRzlTbnFmdG9ab0VKd0o0a0RMXzFhV2VpQVFmLU12am9XSmptaTFOZ19jQlprcGVMSXZDWGJoNjljX0RkLTNteVpxZzJ5T2tJaWNrSnRTbUlLMnV5Wkw?oc=5>

## HEADWINDS

### Novo Nordisk (NVO) Advances But Underperforms Market: Key Facts
- Summary: Despite progress, performance lags market expectations, signaling a potential underperformance risk.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNdXZUN0Fza3IyZ3pmaHR2eU9xeHpXck5rdGhFaVdfTWYwMFl6cnlWM2JxLUNTSmdkU2dHN0g5aC1lSy1lNTNwc1RrNWQxU2xfZEtYMjl0ZzNTa0xFeU4xbGU2d250azh2VlJjaWdtMFVlNG4zQlA4dXBxN2FyZ1F1VlpBaVdoX0J4WjY2SGdxaERIdw?oc=5>

### Novo Nordisk (NVO) Faces A Valuation Test, Is It Still 48% Below Fair Value?
- Summary: Company faces valuation scrutiny, questioning its discount relative to fair value.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQN1JETWlpNmZUZnhXdlJrUm9pMmdzcDFYYUs4RlZWTDVtRDJiaU9fOGdVT1BZUjdxandlMHYwbV9ucHlUUWhhaEEtSEViQk8yaFZQT21fS0ZDc3Bra2w4Z3NRUGJzS1VYR1lfTDloNlNTTzJIVnJCMFlicTlCY000UTFCZTJpdVhJR3kzV3hMQ1RFbTluWGotS1hJenNpQQ?oc=5>

## CATALYSTS

### Novo Nordisk Stock at 11 Times Earnings vs. Eli Lilly at 43: Which Is the Better Buy?
- Summary: Novo Nordisk Stock at 11 Times Earnings vs. Eli Lilly at 43: Which Is the Better Buy?
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNRWRVeHpvdlhQRlI5aWdSbWVmWXdDaGlGZFBMN1RYVXpodXZTUnRRRUlPUWZvZVMyYmppRUVHcHNTcks1NzFfYVBCSG1WenB3MXM2X2hOcFYyNWh3c0ZBSmFFS0pCRG1yT09rb2p4eHlIRmNVVFAwQUdkdzl4b09oc0c0bjJnUjlTWTBZTzRaeFVja2dlTTJ1Z1B6Ukl2ajhROVVjUDEyZkdMUkRzTnlldV9DSmVIWnZkQl9sZ2pLRjJlR21N?oc=5>

### Novo Nordisk Repurchases 34.91M B Shares Under Programme | NVO SEC Filing - Form 6-K
- Summary: Novo Nordisk Repurchases 34.91M B Shares Under Programme | NVO SEC Filing - Form 6-K
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQTHFQci04ZmFwQUEwLXRUWms5aGJIb21EMmlfWkcwNWdWenctQlE0OW1xR3ZMRmdpZkRnWnZ5am1hakNwY0pHX1FpVlhrTDZBREdteDdrTWM4eGw5S2tmNTM3RjJIS1FCTy1KUnpOQzdmM1ZmWUhCNGJqWGYwdWthbkpjZG1sWXBLTTBiY3daZXhUaG9kRWtUZUJXSTZ4THRCQjhmMWlINGgtbENmYkM1Qg?oc=5>

### Novo Nordisk Reports DKK 9,970,669,222 in Share Repurchases Through December 22
- Summary: Novo Nordisk Reports DKK 9,970,669,222 in Share Repurchases Through December 22
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxQampOTzNFODRROUhpSEdBYkVydER5ZE5kWEMwMDNoaHNPbkFrd3Y4R2VEdndKTS13N2tka1dnT1YwbXJRQmNpZ0tmeHBnenp3TlBubURzTF9fM1lhbnZYTnBRS1VqTVVqbTBBN0pQUmhTc0VTNzJYSi1PSmwyN1RtLXpjZzJYRVBwTmFwb2Q3dFRxeWNQVklaSDR5NDM5bkZxelV3c2NIYzN3dzZ2UkdsSkRORkVSSHI5NnFmSkJCZlgwMkRtdmd3?oc=5>

### Novo Nordisk: Structural Deep Value Uncorrelated To AI Credit Risk (NYSE:NVO)
- Summary: Valuation analysis shows NVO’s deep value is independent of AI credit risk.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQbHBvMC1iTk9ZNnY4OFZ1UGxPTjc5cFVjR19sYm5ZcDVfb0Z6b2hFRlZUNjRiN2ZKdFJPcC05LVRtRkd2MWMzZ0dzRVAwYl9ZVWIwWnNzXzR2OXZrclQtdUpWVGowenZ0cWxiWWFhNG93WlhleFVacGJJeGxRQ2pxazVjM2E5UnQ0MjZSOHJ6YXBVM1JUUlFRSWNqSTBoTUhVX2NBdGJPc3NmZw?oc=5>

### Why Is Novo Nordisk Stock Down? NVO Falls 4.3% After FDA Nod (Dec 18)
- Summary: Stock dropped 4.3% despite FDA approval, indicating investor caution.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxNdmh3S2F1MVNESWZyMUtxemdfX1pzTmM4cU5BYlIwX0RqQTZIb09kSjFfV1ZEbi14YWFrejE0SWdEQTJlYnlzUW1Pc0V4aE5xVk53cUNLZWE5dHpDemN4bGtxOUVjYnZxVEo1Z0ZYMVllTEdMWkpDNHZjdGk4bXZiUFpzUmdaTzA?oc=5>

### Novo Nordisk: Christmas Comes Early With Glemway Approval - What You Should Know (NVO)
- Summary: Novo Nordisk received approval for its Glemway product, marking a significant regulatory milestone that could enhance its product portfolio and market presence.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNdEk0U1JITzNid0pDaVR4THVVUm9PbmZHdHdBRklVN1hEMFBKYjUyQlhfZlpRY25BRDVSQU1NV1dUMzBDLWhBNzFReWN0bDdJNVhpNl9zaWtyc19DOXBnbmltaWxyOVVwUUt4cEx3Q3RpRkI1UzVvSloyMUZUY29PR0dYaG14Si1WRG4zU3poaWhQM0U4SzlYY2hONVR5ajdGcUx2WU55V3paXzJGSC1HWS1nWGxPeFh4Y0E?oc=5>

### NVO Stock Advances After-Hours On Glemway FDA Nod, Intensifying Obesity Market Share Fight With Lilly
- Summary: FDA approval for Glemway boosts Novo Nordisk’s obesity portfolio, strengthening market position.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOb2ZIUVdaZm5hRm84Uk83OUVidTRpLVNQSWRnbDBNdWdIalVJakFnVG50M0s0ZGFVb1dPQ2hKY0V3VHp6TmJjdXU4aWlzSnFtazdlQTRxd0thVWE1ZTRQWVFnOTlySWVYR1pVcXNqV0pfLUNkODBMaUlqU2oxTWJ6Z3E5MjhrRGVFdzlyX3owQmdTZldELVpjNQ?oc=5>

### Novo Nordisk's New Weight Loss Drug Is Here. Is the Stock Finally a Buy?
- Summary: Novo Nordisk launches a new weight‑loss medication, potentially expanding its product portfolio and revenue streams.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQY0FXUzJhRlZ3VDdqN1VXMmtWb0ZCM3U4Q0xMN2E3dzFaQU1YQk1UYmVybVJQbWhnWHFrYTlRdlJUYzlOQ3gwX1ZhQ0RwQkRORGlWQWY5bXQ1R3FEdjBURnl3Z2tiN3RjYXJxLUltOGlDQ0syQUlCR284VXRNSll3TmlydkZ1Z2hGbl9HaldWc3RCcmtoMEdVSkRqeDhyMEMzcUN5aVlQR01iWDhBU2tiOUhncw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVO** | **10.03** | **5.34** | **1.45** | **5.60** | **174,400,733,184.00 USD** | **-20.88** |
| LLY | 43.81 | 29.87 | 26.82 | 38.60 | 1,202,336,563,200.00 USD | 26.09 |
| ROG.SW | N/A | N/A | N/A | N/A | N/A unknown currency | N/A |
| SAN.PA | 29.30 | 1.66 | 9.15 | 15.70 | 121,039,003,648.00 EUR | 29.27 |

Peers fetched as_of: 2026-12-24; NVO reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-24

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: N/A
- Filing date: N/A
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: N/A

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinAFBVV95cUxNX3pyS1VJWGNfXzlYWEU1QmpyOWtLSWJOT3ozLUk1N3hLLWk3eGFGUUd5TU5TQW1pNmhyUElmcUhULThOeWljRzlTbnFmdG9ab0VKd0o0a0RMXzFhV2VpQVFmLU12am9XSmptaTFOZ19jQlprcGVMSXZDWGJoNjljX0RkLTNteVpxZzJ5T2tJaWNrSnRTbUlLMnV5Wkw?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNdXZUN0Fza3IyZ3pmaHR2eU9xeHpXck5rdGhFaVdfTWYwMFl6cnlWM2JxLUNTSmdkU2dHN0g5aC1lSy1lNTNwc1RrNWQxU2xfZEtYMjl0ZzNTa0xFeU4xbGU2d250azh2VlJjaWdtMFVlNG4zQlA4dXBxN2FyZ1F1VlpBaVdoX0J4WjY2SGdxaERIdw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQN1JETWlpNmZUZnhXdlJrUm9pMmdzcDFYYUs4RlZWTDVtRDJiaU9fOGdVT1BZUjdxandlMHYwbV9ucHlUUWhhaEEtSEViQk8yaFZQT21fS0ZDc3Bra2w4Z3NRUGJzS1VYR1lfTDloNlNTTzJIVnJCMFlicTlCY000UTFCZTJpdVhJR3kzV3hMQ1RFbTluWGotS1hJenNpQQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNRWRVeHpvdlhQRlI5aWdSbWVmWXdDaGlGZFBMN1RYVXpodXZTUnRRRUlPUWZvZVMyYmppRUVHcHNTcks1NzFfYVBCSG1WenB3MXM2X2hOcFYyNWh3c0ZBSmFFS0pCRG1yT09rb2p4eHlIRmNVVFAwQUdkdzl4b09oc0c0bjJnUjlTWTBZTzRaeFVja2dlTTJ1Z1B6Ukl2ajhROVVjUDEyZkdMUkRzTnlldV9DSmVIWnZkQl9sZ2pLRjJlR21N?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQTHFQci04ZmFwQUEwLXRUWms5aGJIb21EMmlfWkcwNWdWenctQlE0OW1xR3ZMRmdpZkRnWnZ5am1hakNwY0pHX1FpVlhrTDZBREdteDdrTWM4eGw5S2tmNTM3RjJIS1FCTy1KUnpOQzdmM1ZmWUhCNGJqWGYwdWthbkpjZG1sWXBLTTBiY3daZXhUaG9kRWtUZUJXSTZ4THRCQjhmMWlINGgtbENmYkM1Qg?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxQampOTzNFODRROUhpSEdBYkVydER5ZE5kWEMwMDNoaHNPbkFrd3Y4R2VEdndKTS13N2tka1dnT1YwbXJRQmNpZ0tmeHBnenp3TlBubURzTF9fM1lhbnZYTnBRS1VqTVVqbTBBN0pQUmhTc0VTNzJYSi1PSmwyN1RtLXpjZzJYRVBwTmFwb2Q3dFRxeWNQVklaSDR5NDM5bkZxelV3c2NIYzN3dzZ2UkdsSkRORkVSSHI5NnFmSkJCZlgwMkRtdmd3?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQbHBvMC1iTk9ZNnY4OFZ1UGxPTjc5cFVjR19sYm5ZcDVfb0Z6b2hFRlZUNjRiN2ZKdFJPcC05LVRtRkd2MWMzZ0dzRVAwYl9ZVWIwWnNzXzR2OXZrclQtdUpWVGowenZ0cWxiWWFhNG93WlhleFVacGJJeGxRQ2pxazVjM2E5UnQ0MjZSOHJ6YXBVM1JUUlFRSWNqSTBoTUhVX2NBdGJPc3NmZw?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxNdmh3S2F1MVNESWZyMUtxemdfX1pzTmM4cU5BYlIwX0RqQTZIb09kSjFfV1ZEbi14YWFrejE0SWdEQTJlYnlzUW1Pc0V4aE5xVk53cUNLZWE5dHpDemN4bGtxOUVjYnZxVEo1Z0ZYMVllTEdMWkpDNHZjdGk4bXZiUFpzUmdaTzA?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNdEk0U1JITzNid0pDaVR4THVVUm9PbmZHdHdBRklVN1hEMFBKYjUyQlhfZlpRY25BRDVSQU1NV1dUMzBDLWhBNzFReWN0bDdJNVhpNl9zaWtyc19DOXBnbmltaWxyOVVwUUt4cEx3Q3RpRkI1UzVvSloyMUZUY29PR0dYaG14Si1WRG4zU3poaWhQM0U4SzlYY2hONVR5ajdGcUx2WU55V3paXzJGSC1HWS1nWGxPeFh4Y0E?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOb2ZIUVdaZm5hRm84Uk83OUVidTRpLVNQSWRnbDBNdWdIalVJakFnVG50M0s0ZGFVb1dPQ2hKY0V3VHp6TmJjdXU4aWlzSnFtazdlQTRxd0thVWE1ZTRQWVFnOTlySWVYR1pVcXNqV0pfLUNkODBMaUlqU2oxTWJ6Z3E5MjhrRGVFdzlyX3owQmdTZldELVpjNQ?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQY0FXUzJhRlZ3VDdqN1VXMmtWb0ZCM3U4Q0xMN2E3dzFaQU1YQk1UYmVybVJQbWhnWHFrYTlRdlJUYzlOQ3gwX1ZhQ0RwQkRORGlWQWY5bXQ1R3FEdjBURnl3Z2tiN3RjYXJxLUltOGlDQ0syQUlCR284VXRNSll3TmlydkZ1Z2hGbl9HaldWc3RCcmtoMEdVSkRqeDhyMEMzcUN5aVlQR01iWDhBU2tiOUhncw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
