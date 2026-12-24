# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T04:55:34.519496+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 19, 'rule': 1, 'ai': 11, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/AAPL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **5**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 3, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 19 unique headlines; 11 named publishers; 0 exact duplicates; 19 HTTPS source links; largest publisher share 21.05%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 342.4300 |
| Return 1D (%) | 0.2606 |
| Return 1W (%) | 4.8565 |
| Return 1M (%) | -1.9050 |
| Return YTD (%) | 26.3970 |
| Return 1Y (%) | 26.1650 |
| Annualized volatility (%) | 25.3795 |
| Beta vs SPY | 0.5805 |
| Max drawdown (%) | -12.7062 |
| Sharpe (rf=0) | 1.0467 |
| Downside deviation (rf=0, %) | 17.3532 |
| Sortino (rf=0) | 1.5308 |
| Historical VaR 95% (1D, %) | 2.1065 |
| Historical ES 95% (1D, %) | 3.5516 |
| Correlation vs SPY | 0.3623 |
| Tracking error vs SPY (%) | 24.5707 |
| P/E (trailing) | 38.18 |
| P/B | 44.40 |
| EV/EBITDA | 29.24 |
| Revenue growth (%) | 11.70 |
| Forward P/E (estimate) | 32.39 |
| Gross margin (%) | 48.79 |
| Operating margin (%) | 33.01 |
| Return on equity (%) | 142.26 |
| Free cash flow yield (%) | 2.12 |
| MA50 | 345.5245 |
| Close vs MA50 (%) | -0.8956 |
| MA200 | 311.5085 |
| Close vs MA200 (%) | 9.9264 |
| RSI (14, Wilder) | 49.8760 |
| MACD (12,26) | -2.6434 |
| MACD signal (9) | -2.5023 |
| MACD histogram | -0.1411 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AAPL': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 342.4300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.2606 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.8565 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.9050 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 26.3970 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 26.1650 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.3795 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.3532 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5308 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5516 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3623 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5707 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5805 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -12.7062 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0467 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 32.3874 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 48.7860 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.0100 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 142.2570 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.1233 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 38.1750 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.8760 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1411 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.8956 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 9.9264 -> Clearly above the moving-average trend level.

## TAILWINDS

### Why did Apple Stock Hit an All-Time High Amid US Stock Market Crash?
- Summary: Explores factors behind Apple’s record high during market downturn.
- Date: 2026-12-19 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMiZ0FVX3lxTE9sN0pTZWYzMlFkVzVyb09PZE02ZnQ4NkI3X0h1dXRNNE5LMDhJN2xhVVBpV2ZZTzFnZjBld1lwckdrV09VWUNiaDkxVmFEXzhpTHpSY3EyTXVmb1Rod1JpUXNsdEU5cjg?oc=5>

### Apple in focus as Yorkville Ives reiterates Outperform rating on product cycle, Siri AI (AAPL)
- Summary: Yorkville Ives maintains an Outperform rating, highlighting Apple’s product cycle and Siri AI developments.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNTnFGUkdRQndsekx0NldZVWx5eVRlRjUydTN4OTZzREJfeHBBaUZwSE1fai1VaFBMa0hoYnN5UVBMNzUwSWFfRHdfU2JCMW1OLXBldGdyZU5YcU1yMmpUZGYwazNka0pieUM0d29CZnl3enRUcUxxQUtmSGJVeXJLLWJyckZoSUdaZmxPdDBxd01SQXhKMDRCMFNjTGxXb3NiVEYyRWR1WV9HQmFlZzFZdURwOWpBUENhRnRHQ3E3NmxCZw?oc=5>

### Apple Inc. (AAPL) is Attracting Investor Attention: Here is What You Should Know
- Summary: Apple is drawing investor interest, indicating positive market sentiment.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPc0FYRVhnRjFuQk02YUM2bWFNMGFsOGNMTnM0elBiYVpvR2p0WTA3bUQ1ZFZHa2tKVFY2Mzg0ZU5ZN1VxcTBaRnpEZlNrSDZLdnJoR0Z2TlFfbDlWZ0JtWnEwUnBmT3lwcDkxSkd5cVlhS3pZUzJ0bE9LSjdNblpxSkg2c1dxWDVidEVV?oc=5>

### Apple Is on Track to Be the Best "Magnificent Seven" Stock of 2026. History Says What the Year's Leader Usually Does Next.
- Summary: Apple is projected to be a top performer in 2026, suggesting strong future prospects.
- Date: 2026-12-23 | Impact: high | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi8wFBVV95cUxNVmhIcW5YTjRXcmRRMkZTbnFqa3l1elF2cWlWQzNIVllnTk1YTDlBRjJIeC13SGs2VnFTZTZ3Q3RmcXFabDN5LXg5dERJQVRHanV2VHZaclNIbHd2WFlvbTZ2T2k4bnRmYjhLLUN1SVN0Ti1EVG1UOWp4VVJqMDRRd0NRelpNNUdHU3dueDZQamxGNm9xa1BvNmhqYzBZRHFuNnBFVE1jbnIxd3RvMnpGUU1YRGM3d2Q1TmJiUUZwRUVmalgzRGliQkdBMXZMSXdTNG5wbHUySFJCYW5SU3psV0YzYzJocml6NEtjZHljdUdmWG8?oc=5>

## HEADWINDS

### Apple (AAPL) Is Scaling Back Vision Pro Development
- Summary: Apple reduces Vision Pro development, signaling slower growth in AR/VR segment.
- Date: 2026-12-18 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOZFZkSlNYM0NuSmVMMGM0OW5DQ3ZVRUE0Smo3dG54bm5QVjhZMnNkRHB5UlBJUlp3MXk3RjFnMi1ianEySFVRODVEb0F4eVRIckZ6TUE2TWRxZUFndk9wVFJ0X3pLcHVXQXJGUTRPdjgyTkJOaVF3NTBZMm1VblJCTVFBdmxiSU9Sa2NoRlVkU0RUQXJWeHc?oc=5>

### Apple: The Memory Crisis Is Handing It The Smartphone Market (NASDAQ:AAPL)
- Summary: A memory shortage is negatively impacting Apple’s smartphone market share.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNSGFDdFo3czRUYTFyMDJ1YnpvWXZXdU44cUFINDFMNW96MmxPcXVpNnNiTnlyYnNSa2pzcFRfUGpXcTNmVWNfMVo0Y2xKUzZMSlV6MG92aXpzZFZ2RFZtQ1BYdWkybW5HMTY0aE5zSmtUblNCVXlNZjZiQmtkYXhHYUx2c3Nod0pORHk2d2hmdWN4TDZ6MExDcjJXV2Y0ODc4Y3c?oc=5>

## CATALYSTS

### AAPL Stock: Veteran Bank Sees Apple Selling 10 Million iPhone Duos
- Summary: AAPL Stock: Veteran Bank Sees Apple Selling 10 Million iPhone Duos
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAJBVV95cUxPdExfVzFHY1hZeUlMNThqb1dvY2d5YkZvWXBySG5RZzVWZUJnby0tZ2lyb0duUVczNlotSE9nSXlpS2NlQ0toSVhPSGlvTUh5bVFpN0gzamptSFJublB6aFR3VEZjNzJVNU5hQmFhYWNwYmNvZUktcFpTdFd3QTQxRk1hUVZlU29HcXliZG53cHhhM3hHOU1JZDdKOFhhc3hRRGQ3TVNqWnJobnlwU3o4LUlJYkIxR0hIQ2daMDJLWHZDVGJKRW55ZHVCdFlibEFPZ0NzZ2hQRGhBU2F3UE1QakYzRzg1WVZ2cU9EdHBIbDNkelAtWFgtdDlIdkV5amtNYzFqc1k1Ykp2M3A5VmJxVmJyOHlKTHU0WEpYODdzUXFPNkJtR3hsajBHOVFSbGc5ZlNRQg?oc=5>

### How US Made 5G Memory Will Impact Apple (AAPL) Stock
- Summary: US-made 5G memory could influence Apple’s supply chain and product performance, potentially affecting its stock value.
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPekVYb0hPSW1XMHpxZENtNlFFZEVkMXZ2X3hkT3V4TUFmSEpVUjVlWDVfd0FSbzFmamZ0c1ltLWtpWkdxZFNNN016VFhLR2FUemgxTTFLaTVxR2NPNHpOSjh6VTk2Tzd5dWpucEdDYkVvSXF6N2lxeTlSUG9VaFdJOHZZQXFvU1JTN0hpQVFMR1JqUmxGdTBwN3pnbVpSMWZXQ18tWnI1bk9DQ0ZjbnNF0gG0AUFVX3lxTE9lekFrcEVIOFBIYTZSelhEaXh6WlV4Z2s0d0RzSW1WWG00U1AyVXJLMURCTmctc0tVQVN3VUJtNFd4OFFXVnllbVJqNXkxXzhjSm5XMUtZdGRfU0JORFozenh5Q25SQUJWNUVGUEZWZlRxdjFQd25SVTBfZldXd1dsZEoxNVpET0l2aGVzYXRrWGVfZ09VY3VYYkV2YXotWTNMbWNvQkRXSE5LcDRTUWYyM0ZIMg?oc=5>

### Apple (AAPL) Stock Trades At A Premium As Its 96% Run Stretches Cash Flow
- Summary: Apple stock trades at a premium, reflecting strong cash flow run.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPSXZlbHE2aEVoNVYxTnlBeE9hSmpZTDA3LWVMdUJFclBWM3dtbHJMTmtLbnVZRTVIVlJOYWc2NDVHS3hONEwzclBlV3dDSmVUdkhHdzVVVUhoZkNVbDFUNDktNUszbzE4NXc3S1pqOFpLTk1aTVNzSzg2bE8wVEh0aFY0Qkc4bVN4aEx5UFBvVE1VMnBBYWJocDZ2Z1V6OVRLWWFoYUZvNzNQWmRGdWpiWnQ0a0x5UWIwN1Fpb9IBwgFBVV95cUxQaEtGS0NBTXpfS1g4cks0RGR4S2E2SjJNbS03eGVTWjI5SGp1Mms5UndLWng5dTEtekZBWWh2VzdCcjZKd3NOSDZEQmxpYUFzM2FWelVjUjBkcnNHNnBteXJhVnBleDA3aVBBaVN3WHNRY1B3dnBJR2RKbGE2cjFzSF84S3pnUGx3ZGZOVUUwRE5iSEhDMkNIbHBFRnF2M09SZFZmUkpEOFZfLTdrQUhHZWNPdEhIaUlxNkZ2azdOYXVpUQ?oc=5>

### Apple pays, Micron pops, so who wins? Why Apple (AAPL) stock crashes 1.12% today as Micron (MU) jumps 6% o
- Summary: Apple shares fell 1.12% while Micron rose 6%, prompting speculation on Apple’s performance.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAJBVV95cUxOWTVfdWw1M2ROdHJFWjdxYUM0cXZ4bGF3RDlHUXl5Z3BQQ0xsaUdrRGhGT0NzZ0N3T2phRDlOcnBPZWNKeWcxQ0lRRHUyMThzZGhrVjdqX0xoLVdORGtaRHY2bGo5T1dGN0FMcW1VbXdNOXYzWFgzLThIa1RlRC1mYjZwUDlzcnZtR1gwLVpEb3hmUURZVnl2T1V5N1ZvZVdoRHEzeEtBNGxETC1hbng0S0hxLXZuczVSRDZLYTZTZ3NfOU1WYmxfbXljdUg0ZGY2OUNSUV9BUGt0RHhSUzNwS18xTjlBV2doYmJYaVozeGcwdElmWVpVUlZQbnJXOWpHV3hKSkxKUEYzUGVVWmt2ajZ5UEE2N2RkV1kyTUpMRXppV0hYamRMTnJyYjXSAbICQVVfeXFMTjk3eGpXLVFkWEYwVUNXMlVxcGNwb29ZXzQ0aEVJZlBXbS1xdGJIaEllenlCZDhNVThaVUU3MmM2Vk5KVFpEWTBZWXNLd1lXX1loMnM0OUFPQnl4dnRVMWJlY2hYd1N4eHFMVThtcTZtSlkySmVOVWFzVVhwaWFDSktpZnY1eDJZbmxWaG9TX090cWhPVFBIT05GaHNGa2RFd3pKVlg4ZWZYblVOQ2kyRHBZR2hfS192amxTTVJ1MXI3c0xQTkJPSkxnU2JrcW0zTUxFNXh2M19DN2NvMHNrZUtpMjRiaUpQTVIxR1lhSTZYSUROc01HOHZyRmpadHdCbTFkLWxkUmE2MEtFV056WGIwdGJHLVhTRzFTQzdFWkh3YjZoc1NFMGdLaWZmNFhkRGZn?oc=5>

## RISKS

### Apple (AAPL) Stock Could Be 36% Overvalued Despite A Fresh Chip Deal
- Summary: Apple’s stock may be overvalued even after a new chip partnership, indicating potential downside risk.
- Date: 2026-12-18 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQQ2JzSmZxQkI2bXFXSGlaUlZ5a3d0WEx0eENfZW5td3VxN1BqcS1GWWhGSmNMWktCTkpOX2dLNXhuV2JMMFZMZmluNDA1OEZVTHdDMUpqeE54ZXFEWURKdUNodDUyTFlSU0ZjeHQybjJtOVlqM1ZmVUZyMEo0czVjcHVKclhVQ3ZXUlFDa2dmb19yZkJO?oc=5>

### Is Apple (AAPL) Fully Valued As AI Devices And Services Lift Sentiment?
- Summary: Uncertainty about Apple’s valuation amid AI device and service growth.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPeDBLOUtWcHdLR3BoNW1hU1A5dGhDNGtFTGtLSng0djJlVWZkdkxHY1czLXZoc3FqU1FfWnY4aUZRSzZOaGp4T0RMa0FKUEFoaGVVWnZGcE13b1MySUFzN2JNTmVTT3g0T041Y3Y3YVFDU3lVdHo4RGRuc3JrWVQxTjZtc05rd0R6SnBELXpzM1IwZV9FTGc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AAPL** | **38.18** | **44.40** | **29.24** | **11.70** | **4,976,254,910,464.00 USD** | **26.16** |
| MSFT | 24.02 | 7.26 | 16.95 | 18.80 | 3,417,608,814,592.00 USD | -4.69 |
| GOOGL | 15.13 | 5.39 | 18.66 | 24.70 | 3,558,129,532,928.00 USD | -7.68 |
| SONY | 19.69 | 2.85 | 0.30 | 10.30 | 153,488,130,048.00 USD | 2.41 |

Peers fetched as_of: 2026-12-23; AAPL reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-23

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 62,900,000,000.00 USD; period 2018-07-01/2018-09-29; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 29,789,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/aapl-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiZ0FVX3lxTE9sN0pTZWYzMlFkVzVyb09PZE02ZnQ4NkI3X0h1dXRNNE5LMDhJN2xhVVBpV2ZZTzFnZjBld1lwckdrV09VWUNiaDkxVmFEXzhpTHpSY3EyTXVmb1Rod1JpUXNsdEU5cjg?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNTnFGUkdRQndsekx0NldZVWx5eVRlRjUydTN4OTZzREJfeHBBaUZwSE1fai1VaFBMa0hoYnN5UVBMNzUwSWFfRHdfU2JCMW1OLXBldGdyZU5YcU1yMmpUZGYwazNka0pieUM0d29CZnl3enRUcUxxQUtmSGJVeXJLLWJyckZoSUdaZmxPdDBxd01SQXhKMDRCMFNjTGxXb3NiVEYyRWR1WV9HQmFlZzFZdURwOWpBUENhRnRHQ3E3NmxCZw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPc0FYRVhnRjFuQk02YUM2bWFNMGFsOGNMTnM0elBiYVpvR2p0WTA3bUQ1ZFZHa2tKVFY2Mzg0ZU5ZN1VxcTBaRnpEZlNrSDZLdnJoR0Z2TlFfbDlWZ0JtWnEwUnBmT3lwcDkxSkd5cVlhS3pZUzJ0bE9LSjdNblpxSkg2c1dxWDVidEVV?oc=5
- https://news.google.com/rss/articles/CBMi8wFBVV95cUxNVmhIcW5YTjRXcmRRMkZTbnFqa3l1elF2cWlWQzNIVllnTk1YTDlBRjJIeC13SGs2VnFTZTZ3Q3RmcXFabDN5LXg5dERJQVRHanV2VHZaclNIbHd2WFlvbTZ2T2k4bnRmYjhLLUN1SVN0Ti1EVG1UOWp4VVJqMDRRd0NRelpNNUdHU3dueDZQamxGNm9xa1BvNmhqYzBZRHFuNnBFVE1jbnIxd3RvMnpGUU1YRGM3d2Q1TmJiUUZwRUVmalgzRGliQkdBMXZMSXdTNG5wbHUySFJCYW5SU3psV0YzYzJocml6NEtjZHljdUdmWG8?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOZFZkSlNYM0NuSmVMMGM0OW5DQ3ZVRUE0Smo3dG54bm5QVjhZMnNkRHB5UlBJUlp3MXk3RjFnMi1ianEySFVRODVEb0F4eVRIckZ6TUE2TWRxZUFndk9wVFJ0X3pLcHVXQXJGUTRPdjgyTkJOaVF3NTBZMm1VblJCTVFBdmxiSU9Sa2NoRlVkU0RUQXJWeHc?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNSGFDdFo3czRUYTFyMDJ1YnpvWXZXdU44cUFINDFMNW96MmxPcXVpNnNiTnlyYnNSa2pzcFRfUGpXcTNmVWNfMVo0Y2xKUzZMSlV6MG92aXpzZFZ2RFZtQ1BYdWkybW5HMTY0aE5zSmtUblNCVXlNZjZiQmtkYXhHYUx2c3Nod0pORHk2d2hmdWN4TDZ6MExDcjJXV2Y0ODc4Y3c?oc=5
- https://news.google.com/rss/articles/CBMitAJBVV95cUxPdExfVzFHY1hZeUlMNThqb1dvY2d5YkZvWXBySG5RZzVWZUJnby0tZ2lyb0duUVczNlotSE9nSXlpS2NlQ0toSVhPSGlvTUh5bVFpN0gzamptSFJublB6aFR3VEZjNzJVNU5hQmFhYWNwYmNvZUktcFpTdFd3QTQxRk1hUVZlU29HcXliZG53cHhhM3hHOU1JZDdKOFhhc3hRRGQ3TVNqWnJobnlwU3o4LUlJYkIxR0hIQ2daMDJLWHZDVGJKRW55ZHVCdFlibEFPZ0NzZ2hQRGhBU2F3UE1QakYzRzg1WVZ2cU9EdHBIbDNkelAtWFgtdDlIdkV5amtNYzFqc1k1Ykp2M3A5VmJxVmJyOHlKTHU0WEpYODdzUXFPNkJtR3hsajBHOVFSbGc5ZlNRQg?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPekVYb0hPSW1XMHpxZENtNlFFZEVkMXZ2X3hkT3V4TUFmSEpVUjVlWDVfd0FSbzFmamZ0c1ltLWtpWkdxZFNNN016VFhLR2FUemgxTTFLaTVxR2NPNHpOSjh6VTk2Tzd5dWpucEdDYkVvSXF6N2lxeTlSUG9VaFdJOHZZQXFvU1JTN0hpQVFMR1JqUmxGdTBwN3pnbVpSMWZXQ18tWnI1bk9DQ0ZjbnNF0gG0AUFVX3lxTE9lekFrcEVIOFBIYTZSelhEaXh6WlV4Z2s0d0RzSW1WWG00U1AyVXJLMURCTmctc0tVQVN3VUJtNFd4OFFXVnllbVJqNXkxXzhjSm5XMUtZdGRfU0JORFozenh5Q25SQUJWNUVGUEZWZlRxdjFQd25SVTBfZldXd1dsZEoxNVpET0l2aGVzYXRrWGVfZ09VY3VYYkV2YXotWTNMbWNvQkRXSE5LcDRTUWYyM0ZIMg?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPSXZlbHE2aEVoNVYxTnlBeE9hSmpZTDA3LWVMdUJFclBWM3dtbHJMTmtLbnVZRTVIVlJOYWc2NDVHS3hONEwzclBlV3dDSmVUdkhHdzVVVUhoZkNVbDFUNDktNUszbzE4NXc3S1pqOFpLTk1aTVNzSzg2bE8wVEh0aFY0Qkc4bVN4aEx5UFBvVE1VMnBBYWJocDZ2Z1V6OVRLWWFoYUZvNzNQWmRGdWpiWnQ0a0x5UWIwN1Fpb9IBwgFBVV95cUxQaEtGS0NBTXpfS1g4cks0RGR4S2E2SjJNbS03eGVTWjI5SGp1Mms5UndLWng5dTEtekZBWWh2VzdCcjZKd3NOSDZEQmxpYUFzM2FWelVjUjBkcnNHNnBteXJhVnBleDA3aVBBaVN3WHNRY1B3dnBJR2RKbGE2cjFzSF84S3pnUGx3ZGZOVUUwRE5iSEhDMkNIbHBFRnF2M09SZFZmUkpEOFZfLTdrQUhHZWNPdEhIaUlxNkZ2azdOYXVpUQ?oc=5
- https://news.google.com/rss/articles/CBMirAJBVV95cUxOWTVfdWw1M2ROdHJFWjdxYUM0cXZ4bGF3RDlHUXl5Z3BQQ0xsaUdrRGhGT0NzZ0N3T2phRDlOcnBPZWNKeWcxQ0lRRHUyMThzZGhrVjdqX0xoLVdORGtaRHY2bGo5T1dGN0FMcW1VbXdNOXYzWFgzLThIa1RlRC1mYjZwUDlzcnZtR1gwLVpEb3hmUURZVnl2T1V5N1ZvZVdoRHEzeEtBNGxETC1hbng0S0hxLXZuczVSRDZLYTZTZ3NfOU1WYmxfbXljdUg0ZGY2OUNSUV9BUGt0RHhSUzNwS18xTjlBV2doYmJYaVozeGcwdElmWVpVUlZQbnJXOWpHV3hKSkxKUEYzUGVVWmt2ajZ5UEE2N2RkV1kyTUpMRXppV0hYamRMTnJyYjXSAbICQVVfeXFMTjk3eGpXLVFkWEYwVUNXMlVxcGNwb29ZXzQ0aEVJZlBXbS1xdGJIaEllenlCZDhNVThaVUU3MmM2Vk5KVFpEWTBZWXNLd1lXX1loMnM0OUFPQnl4dnRVMWJlY2hYd1N4eHFMVThtcTZtSlkySmVOVWFzVVhwaWFDSktpZnY1eDJZbmxWaG9TX090cWhPVFBIT05GaHNGa2RFd3pKVlg4ZWZYblVOQ2kyRHBZR2hfS192amxTTVJ1MXI3c0xQTkJPSkxnU2JrcW0zTUxFNXh2M19DN2NvMHNrZUtpMjRiaUpQTVIxR1lhSTZYSUROc01HOHZyRmpadHdCbTFkLWxkUmE2MEtFV056WGIwdGJHLVhTRzFTQzdFWkh3YjZoc1NFMGdLaWZmNFhkRGZn?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQQ2JzSmZxQkI2bXFXSGlaUlZ5a3d0WEx0eENfZW5td3VxN1BqcS1GWWhGSmNMWktCTkpOX2dLNXhuV2JMMFZMZmluNDA1OEZVTHdDMUpqeE54ZXFEWURKdUNodDUyTFlSU0ZjeHQybjJtOVlqM1ZmVUZyMEo0czVjcHVKclhVQ3ZXUlFDa2dmb19yZkJO?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPeDBLOUtWcHdLR3BoNW1hU1A5dGhDNGtFTGtLSng0djJlVWZkdkxHY1czLXZoc3FqU1FfWnY4aUZRSzZOaGp4T0RMa0FKUEFoaGVVWnZGcE13b1MySUFzN2JNTmVTT3g0T041Y3Y3YVFDU3lVdHo4RGRuc3JrWVQxTjZtc05rd0R6SnBELXpzM1IwZV9FTGc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
