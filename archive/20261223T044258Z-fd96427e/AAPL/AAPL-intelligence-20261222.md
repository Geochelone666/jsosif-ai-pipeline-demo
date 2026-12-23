# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:54:58.144015+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 13, 'rule': 2, 'ai': 10, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/AAPL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **4**; {'directional_claim_without_event_type': 2, 'low_uncalibrated_model_confidence': 1, 'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 13 unique headlines; 11 named publishers; 0 exact duplicates; 13 HTTPS source links; largest publisher share 15.38%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 342.0100 |
| Return 1D (%) | 1.2583 |
| Return 1W (%) | 2.8076 |
| Return 1M (%) | -0.1606 |
| Return YTD (%) | 26.2420 |
| Return 1Y (%) | 25.4070 |
| Annualized volatility (%) | 25.4320 |
| Beta vs SPY | 0.5817 |
| Max drawdown (%) | -12.7062 |
| Sharpe (rf=0) | 1.0641 |
| Downside deviation (rf=0, %) | 17.3873 |
| Sortino (rf=0) | 1.5565 |
| Historical VaR 95% (1D, %) | 2.1101 |
| Historical ES 95% (1D, %) | 3.5516 |
| Correlation vs SPY | 0.3626 |
| Tracking error vs SPY (%) | 24.6120 |
| P/E (trailing) | 38.03 |
| P/B | 44.28 |
| EV/EBITDA | 29.16 |
| Revenue growth (%) | 11.70 |
| Forward P/E (estimate) | 32.30 |
| Gross margin (%) | 48.79 |
| Operating margin (%) | 33.01 |
| Return on equity (%) | 142.26 |
| Free cash flow yield (%) | 2.13 |
| MA50 | 345.4795 |
| Close vs MA50 (%) | -1.0043 |
| MA200 | 310.6856 |
| Close vs MA200 (%) | 10.0824 |
| RSI (14, Wilder) | 49.4167 |
| MACD (12,26) | -3.5940 |
| MACD signal (9) | -2.3036 |
| MACD histogram | -1.2904 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AAPL': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 342.0100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.2583 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.8076 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.1606 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 26.2420 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.4070 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.4320 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.3873 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5565 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1101 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5516 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3626 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.6120 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5817 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -12.7062 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0641 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 32.3032 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 48.7860 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.0100 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 142.2570 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.1288 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 38.0334 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.4167 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.2904 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.0043 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 10.0824 -> Clearly above the moving-average trend level.

## TAILWINDS

### Why did Apple Stock Hit an All-Time High Amid US Stock Market Crash?
- Summary: Explores factors behind Apple’s record high during market downturn.
- Date: 2026-12-19 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMiZ0FVX3lxTE9sN0pTZWYzMlFkVzVyb09PZE02ZnQ4NkI3X0h1dXRNNE5LMDhJN2xhVVBpV2ZZTzFnZjBld1lwckdrV09VWUNiaDkxVmFEXzhpTHpSY3EyTXVmb1Rod1JpUXNsdEU5cjg?oc=5>

### Apple (AAPL) Stock Could Be 36% Overvalued Despite A Fresh Chip Deal
- Summary: Apple stock may be overvalued by 36% despite new chip deal, suggesting potential downside.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE5PYXY4TG1CcXR6WVU4aGpsbTB5XzVOZHVBcldrZDVrWWZVU1Y4cUd3ZUwyc1oxWEpWN0hVbTE3bjcyMGFmOG03TWphSUFyclNGZk5ZbnR6NDk4bVd4VGpoM1RCV0ItVEJFQ181YUxoWmpuMDNKNnMySDFSenZnWGM?oc=5>

### How Investors Are Reacting To Apple (AAPL) $8.5 Billion Chip Partnership
- Summary: Investors view Apple’s $8.5B Micron chip partnership positively, anticipating supply chain stability and cost advantages for upcoming devices.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNR1lhWklvWC1UdFBzcHBwUGpzMGdtZHZnVnpFbUQ1T2E1VTh1Wnk1VUplenlHZGI0dzN6SGpvWkt5cHgzQ2NuS1JTd1NJR054STV4a2JBdmJadFc3SlQ0cTZlTnphSGlGZGFCR1VqUXhtMXhGeHJCS1hxYTRTV2c2TlBkbTFza0RuTGtxVXZhZWxBbVd6cV9jOHV1bEY?oc=5>

### Stock Market Today, Dec. 18: Apple Rises on Micron Memory Chip Supply Agreement
- Summary: Apple’s stock gains after announcing a Micron memory chip supply deal, boosting supply chain confidence.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxNc1VKSkN6LTdiaERFUW03czlCTG0zS3ZGTG5kazF2TklLWkxaQ0cxTUN6U0poMWJUMDFmWGdVc2tUTU5LNko0VC1WYkhvU1hoVHlWY0hSNm5jUVlnRGRNaHk3M0dHemxQUG51ZUo5TnpVNUhIdFFpcWR6X0h0c3h3d2xIS19VY2ZGM2FGaF9fWXdxMUtwcWpZX0NJTV9zM0hWOEFfQTRNSHJQcTNXNXRRb1lXY05VZ21palVZRldvYXk1OFBETFJwUHJzTzF2eHJXZUpF?oc=5>

### Why Apple Stock Is Set to Deliver Solid Gains in 2027
- Summary: Apple expected to achieve strong gains in 2027.
- Date: 2026-12-15 | Impact: high | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPNWo0a2JkNGRIeVFOeVVLN25DYzB0eHNyME5rcmFrekVhTG8zZTVrejhHMUlCd3MyVFA2cjZxRFhITWxQR1NyVnFVQ3BWbE5feGFlaTZvcFMxR2UyNE5xT2JZMjlGZi1pdXlyOEhiS0FLOHZUM0lFSkYtdW5GY2FRTlJaSkh1Qmd4VDJReUFvLXJxSWlQb2ZQMXRXS290QQ?oc=5>

## HEADWINDS

### AAPL Stock Heads For Worst Single-Day Fall In Over A Year — Wall Street Warns Apple’s AI Supply Chain Headwinds Are Far From Over
- Summary: AAPL Stock Heads For Worst Single-Day Fall In Over A Year — Wall Street Warns Apple’s AI Supply Chain Headwinds Are Far From Over
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxQM0NVeHRMVUhYQzcxTHE1RWR4c1BlOXZLa3VxYjZSNmhYci1ZamtvNGRDalktNlhmM1kwOE5IMmZUR05hWXMtb2lEUnN3S1BZNFE4c2s5emM4NGVnMlRXaFpQWm52S3haY191RW1KSEVwUGNJVTJEVmk1cnZhQmV1eE9VM1MwLXQ2c2pqeC1wZ1YyYnFMUmg2MFZ3Ri1aU21jN3F2aTI1S0ZhYTIzOGJXVDdxNzdBZ2FBc2JTOG9zMFZUMWJRbjdlWTYyWVRDMDlnUDVsN3hIOXNyM3lKaEQ4?oc=5>

### Apple (AAPL) Is Scaling Back Vision Pro Development
- Summary: Apple reduces Vision Pro development, signaling slower growth in AR/VR segment.
- Date: 2026-12-18 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOZFZkSlNYM0NuSmVMMGM0OW5DQ3ZVRUE0Smo3dG54bm5QVjhZMnNkRHB5UlBJUlp3MXk3RjFnMi1ianEySFVRODVEb0F4eVRIckZ6TUE2TWRxZUFndk9wVFJ0X3pLcHVXQXJGUTRPdjgyTkJOaVF3NTBZMm1VblJCTVFBdmxiSU9Sa2NoRlVkU0RUQXJWeHc?oc=5>

### Apple Stock Breaks Key Support: Is AAPL Heading Toward $300?
- Summary: Apple stock breaks key support level, raising concerns about a potential decline.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNLUM3VmVtNE9lcEd6TmNkZ0htM1F6bkNTQl9WOU1HakgtbWdaZ0dkSlRUTGZfQzE2R3ZCTFgwcFNES0VoX1R6YVVOV1VycHh2MHVBRXo3eTdNRUdtN0Rqb1l3TG9xYVRVdDJFYkdTNEdJNmRlQWZiRFNkRXVUbV93bU1KMkpMLWk4NlBBUko3dDFxcXlqNERYVC1TdHVPVThIUjRjRXp1YnjSAa4BQVVfeXFMUFluend2alFQYjVKd181MEpRU29aS0JmTUlzd2I5N29KNW9Id1psOUhSUjdsZDNKMGo3UUpiakNReTFyZ0tkcFhLeWJiQWNzNE1BdjNlZGJvMlBlczJYTHkzSi1adWUzLUhnVEYwQVU1NjZldnh2aE8tR2h6TnhBUGUzN2NRd3BVY2hfaElOWnNiR3I0dlp5aTV1cXJyMGNTODJJUkNTNE53RWdBTGV3?oc=5>

## CATALYSTS

### Apple (AAPL) Stock: Analysts Warn Safe-Haven Bet Faces Hidden Risks
- Summary: Apple (AAPL) Stock: Analysts Warn Safe-Haven Bet Faces Hidden Risks
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQcFpWd21kWlVGN2xRZVZobE1DcHpBdzV6LXg0UmpuTEVmNW1TSGRGVk9BWGtxajRsZ3cyTGVxeTZBdjhlNjVHRUtZV3pLZkNRWTFjM1ZSX2VlM19kTWM2QUUxaXZOck9LRDl2VGl6Y3hIamRIUDByN0xJeTVFUWNVcEdzUFFJaFRhbTkzRnRCekVqSjhkb21NaExSN3lkSVB1TEJnOQ?oc=5>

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

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AAPL** | **38.03** | **44.28** | **29.16** | **11.70** | **4,963,321,774,080.00 USD** | **25.41** |
| MSFT | 23.95 | 7.24 | 16.91 | 18.80 | 3,407,954,837,504.00 USD | -4.81 |
| GOOGL | 15.00 | 5.40 | 18.69 | 24.70 | 3,564,276,547,584.00 USD | -5.28 |
| SONY | 19.56 | 2.85 | 0.30 | 10.30 | 153,604,489,216.00 USD | 3.27 |

Peers fetched as_of: 2026-12-22; AAPL reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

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
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5PYXY4TG1CcXR6WVU4aGpsbTB5XzVOZHVBcldrZDVrWWZVU1Y4cUd3ZUwyc1oxWEpWN0hVbTE3bjcyMGFmOG03TWphSUFyclNGZk5ZbnR6NDk4bVd4VGpoM1RCV0ItVEJFQ181YUxoWmpuMDNKNnMySDFSenZnWGM?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNR1lhWklvWC1UdFBzcHBwUGpzMGdtZHZnVnpFbUQ1T2E1VTh1Wnk1VUplenlHZGI0dzN6SGpvWkt5cHgzQ2NuS1JTd1NJR054STV4a2JBdmJadFc3SlQ0cTZlTnphSGlGZGFCR1VqUXhtMXhGeHJCS1hxYTRTV2c2TlBkbTFza0RuTGtxVXZhZWxBbVd6cV9jOHV1bEY?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxNc1VKSkN6LTdiaERFUW03czlCTG0zS3ZGTG5kazF2TklLWkxaQ0cxTUN6U0poMWJUMDFmWGdVc2tUTU5LNko0VC1WYkhvU1hoVHlWY0hSNm5jUVlnRGRNaHk3M0dHemxQUG51ZUo5TnpVNUhIdFFpcWR6X0h0c3h3d2xIS19VY2ZGM2FGaF9fWXdxMUtwcWpZX0NJTV9zM0hWOEFfQTRNSHJQcTNXNXRRb1lXY05VZ21palVZRldvYXk1OFBETFJwUHJzTzF2eHJXZUpF?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPNWo0a2JkNGRIeVFOeVVLN25DYzB0eHNyME5rcmFrekVhTG8zZTVrejhHMUlCd3MyVFA2cjZxRFhITWxQR1NyVnFVQ3BWbE5feGFlaTZvcFMxR2UyNE5xT2JZMjlGZi1pdXlyOEhiS0FLOHZUM0lFSkYtdW5GY2FRTlJaSkh1Qmd4VDJReUFvLXJxSWlQb2ZQMXRXS290QQ?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxQM0NVeHRMVUhYQzcxTHE1RWR4c1BlOXZLa3VxYjZSNmhYci1ZamtvNGRDalktNlhmM1kwOE5IMmZUR05hWXMtb2lEUnN3S1BZNFE4c2s5emM4NGVnMlRXaFpQWm52S3haY191RW1KSEVwUGNJVTJEVmk1cnZhQmV1eE9VM1MwLXQ2c2pqeC1wZ1YyYnFMUmg2MFZ3Ri1aU21jN3F2aTI1S0ZhYTIzOGJXVDdxNzdBZ2FBc2JTOG9zMFZUMWJRbjdlWTYyWVRDMDlnUDVsN3hIOXNyM3lKaEQ4?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOZFZkSlNYM0NuSmVMMGM0OW5DQ3ZVRUE0Smo3dG54bm5QVjhZMnNkRHB5UlBJUlp3MXk3RjFnMi1ianEySFVRODVEb0F4eVRIckZ6TUE2TWRxZUFndk9wVFJ0X3pLcHVXQXJGUTRPdjgyTkJOaVF3NTBZMm1VblJCTVFBdmxiSU9Sa2NoRlVkU0RUQXJWeHc?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNLUM3VmVtNE9lcEd6TmNkZ0htM1F6bkNTQl9WOU1HakgtbWdaZ0dkSlRUTGZfQzE2R3ZCTFgwcFNES0VoX1R6YVVOV1VycHh2MHVBRXo3eTdNRUdtN0Rqb1l3TG9xYVRVdDJFYkdTNEdJNmRlQWZiRFNkRXVUbV93bU1KMkpMLWk4NlBBUko3dDFxcXlqNERYVC1TdHVPVThIUjRjRXp1YnjSAa4BQVVfeXFMUFluend2alFQYjVKd181MEpRU29aS0JmTUlzd2I5N29KNW9Id1psOUhSUjdsZDNKMGo3UUpiakNReTFyZ0tkcFhLeWJiQWNzNE1BdjNlZGJvMlBlczJYTHkzSi1adWUzLUhnVEYwQVU1NjZldnh2aE8tR2h6TnhBUGUzN2NRd3BVY2hfaElOWnNiR3I0dlp5aTV1cXJyMGNTODJJUkNTNE53RWdBTGV3?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQcFpWd21kWlVGN2xRZVZobE1DcHpBdzV6LXg0UmpuTEVmNW1TSGRGVk9BWGtxajRsZ3cyTGVxeTZBdjhlNjVHRUtZV3pLZkNRWTFjM1ZSX2VlM19kTWM2QUUxaXZOck9LRDl2VGl6Y3hIamRIUDByN0xJeTVFUWNVcEdzUFFJaFRhbTkzRnRCekVqSjhkb21NaExSN3lkSVB1TEJnOQ?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPekVYb0hPSW1XMHpxZENtNlFFZEVkMXZ2X3hkT3V4TUFmSEpVUjVlWDVfd0FSbzFmamZ0c1ltLWtpWkdxZFNNN016VFhLR2FUemgxTTFLaTVxR2NPNHpOSjh6VTk2Tzd5dWpucEdDYkVvSXF6N2lxeTlSUG9VaFdJOHZZQXFvU1JTN0hpQVFMR1JqUmxGdTBwN3pnbVpSMWZXQ18tWnI1bk9DQ0ZjbnNF0gG0AUFVX3lxTE9lekFrcEVIOFBIYTZSelhEaXh6WlV4Z2s0d0RzSW1WWG00U1AyVXJLMURCTmctc0tVQVN3VUJtNFd4OFFXVnllbVJqNXkxXzhjSm5XMUtZdGRfU0JORFozenh5Q25SQUJWNUVGUEZWZlRxdjFQd25SVTBfZldXd1dsZEoxNVpET0l2aGVzYXRrWGVfZ09VY3VYYkV2YXotWTNMbWNvQkRXSE5LcDRTUWYyM0ZIMg?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPSXZlbHE2aEVoNVYxTnlBeE9hSmpZTDA3LWVMdUJFclBWM3dtbHJMTmtLbnVZRTVIVlJOYWc2NDVHS3hONEwzclBlV3dDSmVUdkhHdzVVVUhoZkNVbDFUNDktNUszbzE4NXc3S1pqOFpLTk1aTVNzSzg2bE8wVEh0aFY0Qkc4bVN4aEx5UFBvVE1VMnBBYWJocDZ2Z1V6OVRLWWFoYUZvNzNQWmRGdWpiWnQ0a0x5UWIwN1Fpb9IBwgFBVV95cUxQaEtGS0NBTXpfS1g4cks0RGR4S2E2SjJNbS03eGVTWjI5SGp1Mms5UndLWng5dTEtekZBWWh2VzdCcjZKd3NOSDZEQmxpYUFzM2FWelVjUjBkcnNHNnBteXJhVnBleDA3aVBBaVN3WHNRY1B3dnBJR2RKbGE2cjFzSF84S3pnUGx3ZGZOVUUwRE5iSEhDMkNIbHBFRnF2M09SZFZmUkpEOFZfLTdrQUhHZWNPdEhIaUlxNkZ2azdOYXVpUQ?oc=5
- https://news.google.com/rss/articles/CBMirAJBVV95cUxOWTVfdWw1M2ROdHJFWjdxYUM0cXZ4bGF3RDlHUXl5Z3BQQ0xsaUdrRGhGT0NzZ0N3T2phRDlOcnBPZWNKeWcxQ0lRRHUyMThzZGhrVjdqX0xoLVdORGtaRHY2bGo5T1dGN0FMcW1VbXdNOXYzWFgzLThIa1RlRC1mYjZwUDlzcnZtR1gwLVpEb3hmUURZVnl2T1V5N1ZvZVdoRHEzeEtBNGxETC1hbng0S0hxLXZuczVSRDZLYTZTZ3NfOU1WYmxfbXljdUg0ZGY2OUNSUV9BUGt0RHhSUzNwS18xTjlBV2doYmJYaVozeGcwdElmWVpVUlZQbnJXOWpHV3hKSkxKUEYzUGVVWmt2ajZ5UEE2N2RkV1kyTUpMRXppV0hYamRMTnJyYjXSAbICQVVfeXFMTjk3eGpXLVFkWEYwVUNXMlVxcGNwb29ZXzQ0aEVJZlBXbS1xdGJIaEllenlCZDhNVThaVUU3MmM2Vk5KVFpEWTBZWXNLd1lXX1loMnM0OUFPQnl4dnRVMWJlY2hYd1N4eHFMVThtcTZtSlkySmVOVWFzVVhwaWFDSktpZnY1eDJZbmxWaG9TX090cWhPVFBIT05GaHNGa2RFd3pKVlg4ZWZYblVOQ2kyRHBZR2hfS192amxTTVJ1MXI3c0xQTkJPSkxnU2JrcW0zTUxFNXh2M19DN2NvMHNrZUtpMjRiaUpQTVIxR1lhSTZYSUROc01HOHZyRmpadHdCbTFkLWxkUmE2MEtFV056WGIwdGJHLVhTRzFTQzdFWkh3YjZoc1NFMGdLaWZmNFhkRGZn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
