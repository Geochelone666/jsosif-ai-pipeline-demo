# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T04:59:02.411595+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 3, 'ai': 15, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/ASML** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **5**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1, 'negative_sentiment_in_tailwinds': 3}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 14 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 26.09%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1375.2800 |
| Return 1D (%) | -1.9135 |
| Return 1W (%) | 1.8726 |
| Return 1M (%) | 3.7305 |
| Return YTD (%) | 29.3356 |
| Return 1Y (%) | 29.8039 |
| Annualized volatility (%) | 51.0441 |
| Beta vs SPY | 2.1250 |
| Max drawdown (%) | -37.1547 |
| Sharpe (rf=0) | 0.7670 |
| Downside deviation (rf=0, %) | 34.1990 |
| Sortino (rf=0) | 1.1448 |
| Historical VaR 95% (1D, %) | 4.7703 |
| Historical ES 95% (1D, %) | 6.5918 |
| Correlation vs SPY | 0.6600 |
| Tracking error vs SPY (%) | 42.2915 |
| P/E (trailing) | 33.84 |
| P/B | 1180.88 |
| EV/EBITDA | 1808.28 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 21.47 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1427.9714 |
| Close vs MA50 (%) | -3.6899 |
| MA200 | 1588.7535 |
| Close vs MA200 (%) | -13.4365 |
| RSI (14, Wilder) | 50.0861 |
| MACD (12,26) | -9.9026 |
| MACD signal (9) | -24.2729 |
| MACD histogram | 14.3703 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1375.2800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.9135 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.8726 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.7305 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 29.3356 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 29.8039 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 51.0441 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.1990 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.1448 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7703 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.5918 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6600 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 42.2915 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.1250 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.1547 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7670 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.4669 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 33.8406 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.0861 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 14.3703 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.6899 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -13.4365 -> Clearly below the moving-average trend level.

## TAILWINDS

### ASML Stock Edges Higher; Customers in China Took 23% of Its System Sales
- Summary: ASML Stock Edges Higher; Customers in China Took 23% of Its System Sales
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxQNGlJV0thTGFKRXVHSjhIcXJGTmEyUmdrZWRocFhCLUdtZmhDTGNjTzNaNXFzRlZSd2xjRXBVUHdWN1l1UDRWRWc3LW1lVTRNVWFBeGVyWjJFYVBFT0o4SE1LbldJTmRXN0p5dVc2OWNhVGJveHVpSVMwdmRFeERyNlFZZ1REWXZpa1Z4cnF0LXFPZC05X05iWUhqRTBBOXc0eFhWcWRYemtLcjNudWRvQjlwMlo4ckc0a0VSaEstcVZlNkhEbWpyenhB?oc=5>

### Samsung Stock and ASML Shares Facing the AI Cash Crunch
- Summary: ASML shares are pressured by an AI cash crunch, indicating potential downside.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNSVlvc1hfN3o3YUtsOEh6akJTQUxBY3lDU0kxNWVKSkR5QkxldlR2N0tvTUZ6ZGpIWGt0MTJibThHNlhobkloRDVBYXRiMzNKWEw4OWFpQjhhM1dfVzBzaGNnSUZaOElIRE9SeHpJb1Y1TldIeFNEOW95ZmhjV0EzSjZTQmFuVDlhYTZ4QTV2TVhTOVFGVmlRanpLald5UQ?oc=5>

### Why ASML Holding Stock Triumphed Today
- Summary: ASML stock experienced a positive jump today.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxNd0dZWW5CUnRhVGExd3lMTkNaVDktOW83NFZWYWU1eDZLLXlhczIwWHBaNjR3R3owOWZHbS1vanFZLWV3RmZBZEppelA2eFdZU2kxeE81Rl9icmFQN0RjRkwxMEZ1V1pDdkp6R3pESV9VQjJCdllPUWNtNDk5aGpHekxiTmFsTFNq?oc=5>

### Why ASML Holding Stock Slumped Today
- Summary: ASML stock fell today, reflecting negative market sentiment.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPdHRkQXRMTk53UHM0QmZSMzZ0bzBhaE5TejBLWF9yUWFtSzRUTkdpemZuRFg2cHFhaGh0UDhWRHdDLThoUFp6ZnB6czZvUGhwS1ROUVlVUHZieG1YVlJUUlV6TEtSZnVNQ0dOWUNscnFfYzlvOGZUbnVDVjZNRGZBcGtjSHZaQQ?oc=5>

### ASML Is Down 30% From Its June High. What Will It Take to Get Back to $1,950?
- Summary: ASML shares are 30% below June high, questioning recovery path.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOcnNSLW80UU5FRkJ5cVVlZXQ3Y1Z2MVJoVV8xNVhiRjBiQzBoQjhEVFcxWkNCWWN2bzFHNWpsZjJyV1pIQl9oWVN3eHN1bndRQm4zLUZFTlRRRWhpVmVVVWJZd0VqZlVxc1NiWW92U2JXM2t5Z3BaS1dXWUZ4TG94ZXlLSVk5MXZPdkJEcGJFOG44bjdEc0FTVjdfYlh2eFk?oc=5>

### ASML Holding (ASML) Up 1.1%: GF Value $1416.77 vs $1365.01
- Summary: ASML shares rose 1.1%, improving GF value.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNUXlZaml6VndVRlBYbXF4MUk2WW90WmxSMWg1RDJPUVpqMG50blFzVUdDSkoweC14UU5NS0JzLWNuYWRBYUJ6NE91SldNMUxFWUp1eldCQkFuR2VsZ040clA4SXVfZVd6eXNPUUxuMDgzM0VlazZvTE45R1JxemptNW1Da2kxQ0JRbnJ3eGh0UTZmdw?oc=5>

## HEADWINDS

### ASML shares fall 2.25% amid Trump AI chip export bill
- Summary: ASML shares fall 2.25% amid Trump AI chip export bill
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPU0xVMlNiZkwwZWk4YTRfa3phSDcyaTJCOHcwQllVa3RjRUlueVlyRkF0N2RVLUxIQWpfNjA0d0d1ZXctaUpZSFQ4R0ZmdVdLU05YdjMtUF8zS3Fsa3pabVNVQ0Z1eGpYc2QwSlN1cnh3LWRfNHRaZFpRSUtYcWQ2bTlpR2JQckw4Sm5kdUpfdTlZMklOa1E?oc=5>

### ASML plans lobbying push against U.S. AI chip bill that targeted Nvidia
- Summary: ASML is lobbying against a U.S. AI chip bill that targeted Nvidia, potentially impacting its regulatory environment.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE1XUnpvNTZsRDZ1eVltaF9BeDlmcFlrZVdMaHpDbmlyelM0UXZZZ3pEN2d4VVBTT2k2REFBSUg1T2RhSktrdjFvZ1IxSDVLUE5OWExWTk1mUU5yclN2d2Mya1hOUHRqN3BvOGljM1pVTHFDMFo2UXfSAXtBVV95cUxQelpScFNGV00zX2xqX0pENXF5NEhmem1RNFlERDBXb1R2cHpSSEd0Y05pRGU2ZWVsWUlScUwySlRKRE5PZDRVcnN5Umt5N2FITU91a0tJdEJ0WnpXT0VwYmNTVWFyUWhlYURZMm9ZNzdpWjlReVdlQjNUazQ?oc=5>

### Why Is ASML Stock Falling Tuesday? - ASML Holding (NASDAQ:ASML)
- Summary: ASML shares decline due to market volatility and investor concerns about earnings outlook.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxNSk9Gd1BjZjZxRnFvVWlhQjRWay1JdFpvakVXUkQ0djJ5dXZnNzNYelcwUVpXZGNOdmNJWWtZVWwyeEh4Y2pYdFlOcHowWGpOWDJpQVhBMmpuQVZFQzJULTNmREF2a1RmX3lid3pzbkI0R0JZV204cHRtd19QOWtSM3AtTkRlTm9XWVk5OG1mSk9VWHNwak9jX2N1anpQSlhuNWpMZmJSdU91eWZPWUNvcXFtS3VOTG1rQjB1UEpYUzNhNkliaml4eXZvTUNEcUJTQlA0cA?oc=5>

### ASML Stock Alert: Why the Match Act Could Be Bad News for ASML and Its Peers
- Summary: Regulatory Match Act may negatively impact ASML and peers.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNYTh1SFhXMENjN1JodHRyX19MeW5uRXh0VUNuZTR4blUyVjZ0R2JRWHRjcUxmckRfNUpvZVc1VEw4X3FVWkRKejhQMGZodGV6RnJLbE1mSmdzbkRjVXVaRkJKQ1g3SF9za0VSLWZXN0pCYkp0Y1FVV0dVcUY3elV2QUlZcjdTRHpmYkdqcmpWV08?oc=5>

## CATALYSTS

### ASML Holding (ASML) Sees Demand Outpacing Supply. Can Upgrades Help?
- Summary: ASML Holding (ASML) Sees Demand Outpacing Supply. Can Upgrades Help?
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNQUJjNmRLZ05Xb0lYTkMwZ2NTeHAwTDU5SkJzTjR3aS11QUJVRTJnQ0RKdnZMWF91TXJCakxWV2ZFZHVLYlRsNzhueUJka0dpaGJZT2xhUGpJSGluR25uV19zdlFwZ3dnMUFIOS1NeDQ1MGlsZ25TQmdlQWtIeE5CbXNIbkN6VHFlN1BxVDBwLUhhZDdiaDkwSXFB?oc=5>

### Why is ASML stock rallying today?
- Summary: Investors are buying ASML shares, driving the price up.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPX2QtMEE4cmJ2VmMwX1k3RnpIWmZMcDdJQVluaGdhYW5DVkRHb3k0QUZPMGh6MjJtRVkzVmJTSk9PZjN6MnpXNENvWFVvd3BPUnE3XzZNelMyZDNSaGJSQkFoSDdNaTRMRVltSlpnazFkX3FlbGUzWXN1enBxeHdwMHhaMzgyYTUxXzdmRU1ySnh3R2xKYnJqMm1n?oc=5>

### ASML Holding (NasdaqGS:ASML) After Congress Passed China AI Chip Export Curbs
- Summary: Export curbs may limit ASML's access to Chinese customers.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPdEdvUVlFYURIS3pXdV9DaVFEMTlOdktFODZPbEluTGhCR2dLUnRLTUlrSWU1aU1za0s1am91SmdmcHFQMElEcUltaGxLMVBhU0dpQVRnVkQtaDZBZldRNHdfblBxZnFFbC1ycU02djY2OGxzSnZad0xBYXVndTV2WVVFU0FTN3FNY3plc1BOU0tocHc5VThrNV9Vby1FeDZ1?oc=5>

### ASML Stock Price Forecast — ASML ($1,396.56) $1,590 Upside Target on Chip Law Relief and €15.2B Q4 Guide
- Summary: Analysts predict a higher price target based on new guidance and regulatory relief.
- Date: 2026-12-28 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQSzUtUm5ETGo2WFNVSzVGdnBObnRWdXA5TzBpblhTTW9taGVnN3R0U0ZwOW90UDl5NEQtamlWRUhrOGRNbW5VbVJVdmNWQWRsNEt5VFdLeEl1amk1cnRDOWZIU0E5amRNMTJaVEpVcnZmSDRKYWVZVUphOUl1dWtBYW9IUnlQclpBNDFGUU1QZnpncHpGTDcyQzZxVHpLdWs2clFRQWF2VDlYMHJQQzJxRVg1dw?oc=5>

### ASML Holding (ASML) Up 4.3% and Still Undervalued
- Summary: ASML shares rose 4.3%, suggesting undervaluation remains.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNcHRtZzBzbmptQUJzMzJDWWs2UjlYdnlEQmtYWDNUVlNCLVp4RzFQYVpJX01MMXRELUZXb3J6blAwMGcwVlpqT3gxVGpfWE5wZHJvc05lb3p6SHQtRk1POU8xSVFqbE1BT2tRcXI1RnJHYVZNdWRjRU0tUHhOMmNKbmxVcWY3QzRQbzZFSQ?oc=5>

### Cramer Hates the Setup, Washington Wants Rules, and I’m Still Buying ASML on Red Days
- Summary: Analyst Cramer remains bullish on ASML despite regulatory concerns.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNLWZtdUY0VTdZTVpXSVJodXAyek5EOXJ3Ym12ck5XcnVqTTdneTBEZHl1d0x3aHl4bTV6dTY1YV9JT0laMjlGZS1fckI1YXhnZGd6ODV2b0RvVXBleW0xNlk2Ynd4SE5ENEUxM1NjTVZ6aHNSOGNoRHJTc296Qy14SDhXblNHMWw5Q293VTRRYnBJcEJBRTJuMHBtb3pBM28yNWt3dmRlOWpyazVOYk1EUzBSR2FQNGd0YVRNWlVJOFUzRDB5?oc=5>

### ASML vs. Marvell Technology: Which Stock Is a Better Buy for 2027?
- Summary: Comparison of ASML and Marvell for 2027 investment prospects.
- Date: 2026-12-23 | Impact: low | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxNM2Jlc3EtMWxSRDRLZmxTTkpLRlVLZTJvQ2puV1hpYTMwV0VJTlNYa2ZOaTRWYTJsRk95VkFXU2x2aGk0UkdraDZ2bVE4SVh3OHp3WTk5ZjNqUW0tUUVqdGZqZzAxbTJvUlRzb0NVUC1zdm11RFFpSHp6MUxMMFFfLWtOQXVCUWo3bVozNE55SQ?oc=5>

## RISKS

### China Is on Track for Record Chip-Tool Imports in 2026, per SemiAnalysis. That Could Make ASML’s 2027 Drop Steeper
- Summary: China’s record chip‑tool imports may worsen ASML’s 2027 outlook, increasing competitive pressure and potential revenue decline.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifEFVX3lxTFAzSUpkUExSMmhCOFhPSGNuN3E5Z25sS1k0UnlnLUNkeHNKNkY2NktwOEQ4YnhJNWRjazNQZnh2TGhnLWRtUGxFYUR3ekZvQ3V6STZaaW5JZmIwYkdhR01VcHdrVGFtd3pxbzZBMzhEeUQ3UUhSd3JXSXRtN0Y?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ASML** | **33.84** | **1,180.88** | **1,808.28** | **55.20** | **530,057,297,920.00 USD** | **29.80** |
| AMAT | 24.13 | 9.02 | 19.51 | 53.10 | 234,595,500,032.00 USD | 13.88 |
| LRCX | 27.01 | 16.28 | 22.01 | 54.40 | 226,374,762,496.00 USD | 3.51 |
| KLAC | 35.03 | 27.86 | 27.80 | 28.90 | 181,672,034,304.00 USD | 11.20 |

Peers fetched as_of: 2026-12-29; ASML reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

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

- https://news.google.com/rss/articles/CBMiygFBVV95cUxQNGlJV0thTGFKRXVHSjhIcXJGTmEyUmdrZWRocFhCLUdtZmhDTGNjTzNaNXFzRlZSd2xjRXBVUHdWN1l1UDRWRWc3LW1lVTRNVWFBeGVyWjJFYVBFT0o4SE1LbldJTmRXN0p5dVc2OWNhVGJveHVpSVMwdmRFeERyNlFZZ1REWXZpa1Z4cnF0LXFPZC05X05iWUhqRTBBOXc0eFhWcWRYemtLcjNudWRvQjlwMlo4ckc0a0VSaEstcVZlNkhEbWpyenhB?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNSVlvc1hfN3o3YUtsOEh6akJTQUxBY3lDU0kxNWVKSkR5QkxldlR2N0tvTUZ6ZGpIWGt0MTJibThHNlhobkloRDVBYXRiMzNKWEw4OWFpQjhhM1dfVzBzaGNnSUZaOElIRE9SeHpJb1Y1TldIeFNEOW95ZmhjV0EzSjZTQmFuVDlhYTZ4QTV2TVhTOVFGVmlRanpLald5UQ?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxNd0dZWW5CUnRhVGExd3lMTkNaVDktOW83NFZWYWU1eDZLLXlhczIwWHBaNjR3R3owOWZHbS1vanFZLWV3RmZBZEppelA2eFdZU2kxeE81Rl9icmFQN0RjRkwxMEZ1V1pDdkp6R3pESV9VQjJCdllPUWNtNDk5aGpHekxiTmFsTFNq?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPRVhGMGN0YjdhUnZIQ2EtcTQ4a1djUkhVUmpCWUc0dXpBT3VpUzJtQ1BqeG5KZzU0YXgzU1hRUmVMQ3NNbHdWSEF3WHNLSUYteExPc2t0NjIyNTJGV2o1dWxwUWpsbUw4SmNHakpabkZXUno4UjhLbUtEdjdsa213anBnRURjSmRqelB2N2lSUUd6VU8wSlRfZ1BGZ1lOREZUMnFCVlh3VUliR3BIaTVGWjZDeXlGNWdOaDhhLU5oVF9VdEk?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPdHRkQXRMTk53UHM0QmZSMzZ0bzBhaE5TejBLWF9yUWFtSzRUTkdpemZuRFg2cHFhaGh0UDhWRHdDLThoUFp6ZnB6czZvUGhwS1ROUVlVUHZieG1YVlJUUlV6TEtSZnVNQ0dOWUNscnFfYzlvOGZUbnVDVjZNRGZBcGtjSHZaQQ?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPWTZ2dGNVODNQdVBQNFVrWFpNUEhMYW5STnhIaTF6X3JnbEE4ZnB4Yk9rcVRVM1NVMndrcjdqMExaNnY2NUo0LUlOekp0LUlnQ2RWWC1YNi15NU8wakVMVllJWFZyd1A5VzgtNllDUFNNTEZvSjg1ZmFiU2VpelBTMzE0VWJRc3FLUGs5X0lTYWl0Z0ZXc0RxTnhkZF9xWklrd2NUZFU5RzJIdVllYmp6by0zQjMtaVlKWm5kbXFB?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOcnNSLW80UU5FRkJ5cVVlZXQ3Y1Z2MVJoVV8xNVhiRjBiQzBoQjhEVFcxWkNCWWN2bzFHNWpsZjJyV1pIQl9oWVN3eHN1bndRQm4zLUZFTlRRRWhpVmVVVWJZd0VqZlVxc1NiWW92U2JXM2t5Z3BaS1dXWUZ4TG94ZXlLSVk5MXZPdkJEcGJFOG44bjdEc0FTVjdfYlh2eFk?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNUXlZaml6VndVRlBYbXF4MUk2WW90WmxSMWg1RDJPUVpqMG50blFzVUdDSkoweC14UU5NS0JzLWNuYWRBYUJ6NE91SldNMUxFWUp1eldCQkFuR2VsZ040clA4SXVfZVd6eXNPUUxuMDgzM0VlazZvTE45R1JxemptNW1Da2kxQ0JRbnJ3eGh0UTZmdw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPU0xVMlNiZkwwZWk4YTRfa3phSDcyaTJCOHcwQllVa3RjRUlueVlyRkF0N2RVLUxIQWpfNjA0d0d1ZXctaUpZSFQ4R0ZmdVdLU05YdjMtUF8zS3Fsa3pabVNVQ0Z1eGpYc2QwSlN1cnh3LWRfNHRaZFpRSUtYcWQ2bTlpR2JQckw4Sm5kdUpfdTlZMklOa1E?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE1XUnpvNTZsRDZ1eVltaF9BeDlmcFlrZVdMaHpDbmlyelM0UXZZZ3pEN2d4VVBTT2k2REFBSUg1T2RhSktrdjFvZ1IxSDVLUE5OWExWTk1mUU5yclN2d2Mya1hOUHRqN3BvOGljM1pVTHFDMFo2UXfSAXtBVV95cUxQelpScFNGV00zX2xqX0pENXF5NEhmem1RNFlERDBXb1R2cHpSSEd0Y05pRGU2ZWVsWUlScUwySlRKRE5PZDRVcnN5Umt5N2FITU91a0tJdEJ0WnpXT0VwYmNTVWFyUWhlYURZMm9ZNzdpWjlReVdlQjNUazQ?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNSk9Gd1BjZjZxRnFvVWlhQjRWay1JdFpvakVXUkQ0djJ5dXZnNzNYelcwUVpXZGNOdmNJWWtZVWwyeEh4Y2pYdFlOcHowWGpOWDJpQVhBMmpuQVZFQzJULTNmREF2a1RmX3lid3pzbkI0R0JZV204cHRtd19QOWtSM3AtTkRlTm9XWVk5OG1mSk9VWHNwak9jX2N1anpQSlhuNWpMZmJSdU91eWZPWUNvcXFtS3VOTG1rQjB1UEpYUzNhNkliaml4eXZvTUNEcUJTQlA0cA?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNYTh1SFhXMENjN1JodHRyX19MeW5uRXh0VUNuZTR4blUyVjZ0R2JRWHRjcUxmckRfNUpvZVc1VEw4X3FVWkRKejhQMGZodGV6RnJLbE1mSmdzbkRjVXVaRkJKQ1g3SF9za0VSLWZXN0pCYkp0Y1FVV0dVcUY3elV2QUlZcjdTRHpmYkdqcmpWV08?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNQUJjNmRLZ05Xb0lYTkMwZ2NTeHAwTDU5SkJzTjR3aS11QUJVRTJnQ0RKdnZMWF91TXJCakxWV2ZFZHVLYlRsNzhueUJka0dpaGJZT2xhUGpJSGluR25uV19zdlFwZ3dnMUFIOS1NeDQ1MGlsZ25TQmdlQWtIeE5CbXNIbkN6VHFlN1BxVDBwLUhhZDdiaDkwSXFB?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPX2QtMEE4cmJ2VmMwX1k3RnpIWmZMcDdJQVluaGdhYW5DVkRHb3k0QUZPMGh6MjJtRVkzVmJTSk9PZjN6MnpXNENvWFVvd3BPUnE3XzZNelMyZDNSaGJSQkFoSDdNaTRMRVltSlpnazFkX3FlbGUzWXN1enBxeHdwMHhaMzgyYTUxXzdmRU1ySnh3R2xKYnJqMm1n?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPdEdvUVlFYURIS3pXdV9DaVFEMTlOdktFODZPbEluTGhCR2dLUnRLTUlrSWU1aU1za0s1am91SmdmcHFQMElEcUltaGxLMVBhU0dpQVRnVkQtaDZBZldRNHdfblBxZnFFbC1ycU02djY2OGxzSnZad0xBYXVndTV2WVVFU0FTN3FNY3plc1BOU0tocHc5VThrNV9Vby1FeDZ1?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQSzUtUm5ETGo2WFNVSzVGdnBObnRWdXA5TzBpblhTTW9taGVnN3R0U0ZwOW90UDl5NEQtamlWRUhrOGRNbW5VbVJVdmNWQWRsNEt5VFdLeEl1amk1cnRDOWZIU0E5amRNMTJaVEpVcnZmSDRKYWVZVUphOUl1dWtBYW9IUnlQclpBNDFGUU1QZnpncHpGTDcyQzZxVHpLdWs2clFRQWF2VDlYMHJQQzJxRVg1dw?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNcHRtZzBzbmptQUJzMzJDWWs2UjlYdnlEQmtYWDNUVlNCLVp4RzFQYVpJX01MMXRELUZXb3J6blAwMGcwVlpqT3gxVGpfWE5wZHJvc05lb3p6SHQtRk1POU8xSVFqbE1BT2tRcXI1RnJHYVZNdWRjRU0tUHhOMmNKbmxVcWY3QzRQbzZFSQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNLWZtdUY0VTdZTVpXSVJodXAyek5EOXJ3Ym12ck5XcnVqTTdneTBEZHl1d0x3aHl4bTV6dTY1YV9JT0laMjlGZS1fckI1YXhnZGd6ODV2b0RvVXBleW0xNlk2Ynd4SE5ENEUxM1NjTVZ6aHNSOGNoRHJTc296Qy14SDhXblNHMWw5Q293VTRRYnBJcEJBRTJuMHBtb3pBM28yNWt3dmRlOWpyazVOYk1EUzBSR2FQNGd0YVRNWlVJOFUzRDB5?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxNM2Jlc3EtMWxSRDRLZmxTTkpLRlVLZTJvQ2puV1hpYTMwV0VJTlNYa2ZOaTRWYTJsRk95VkFXU2x2aGk0UkdraDZ2bVE4SVh3OHp3WTk5ZjNqUW0tUUVqdGZqZzAxbTJvUlRzb0NVUC1zdm11RFFpSHp6MUxMMFFfLWtOQXVCUWo3bVozNE55SQ?oc=5
- https://news.google.com/rss/articles/CBMifEFVX3lxTFAzSUpkUExSMmhCOFhPSGNuN3E5Z25sS1k0UnlnLUNkeHNKNkY2NktwOEQ4YnhJNWRjazNQZnh2TGhnLWRtUGxFYUR3ekZvQ3V6STZaaW5JZmIwYkdhR01VcHdrVGFtd3pxbzZBMzhEeUQ3UUhSd3JXSXRtN0Y?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
