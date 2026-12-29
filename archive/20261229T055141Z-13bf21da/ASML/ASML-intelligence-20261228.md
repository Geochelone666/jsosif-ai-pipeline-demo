# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T06:03:29.345897+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 3, 'ai': 14, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/ASML** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 16 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1402.1100 |
| Return 1D (%) | 4.2818 |
| Return 1W (%) | -0.4579 |
| Return 1M (%) | 5.7542 |
| Return YTD (%) | 31.8588 |
| Return 1Y (%) | 31.5035 |
| Annualized volatility (%) | 51.1040 |
| Beta vs SPY | 2.1232 |
| Max drawdown (%) | -37.1547 |
| Sharpe (rf=0) | 0.8069 |
| Downside deviation (rf=0, %) | 34.2134 |
| Sortino (rf=0) | 1.2053 |
| Historical VaR 95% (1D, %) | 4.7720 |
| Historical ES 95% (1D, %) | 6.5918 |
| Correlation vs SPY | 0.6598 |
| Tracking error vs SPY (%) | 42.3409 |
| P/E (trailing) | 34.50 |
| P/B | 1203.92 |
| EV/EBITDA | 1843.57 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 21.89 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1433.2529 |
| Close vs MA50 (%) | -2.1729 |
| MA200 | 1588.5734 |
| Close vs MA200 (%) | -11.7378 |
| RSI (14, Wilder) | 52.7381 |
| MACD (12,26) | -11.9953 |
| MACD signal (9) | -27.8655 |
| MACD histogram | 15.8701 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1402.1100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 4.2818 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.4579 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.7542 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 31.8588 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 31.5035 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 51.1040 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.2134 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2053 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7720 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.5918 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6598 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 42.3409 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.1232 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.1547 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8069 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.8857 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.5007 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.7381 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 15.8701 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.1729 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -11.7378 -> Clearly below the moving-average trend level.

## TAILWINDS

### ASML Stock Edges Higher; Customers in China Took 23% of Its System Sales
- Summary: ASML Stock Edges Higher; Customers in China Took 23% of Its System Sales
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxQNGlJV0thTGFKRXVHSjhIcXJGTmEyUmdrZWRocFhCLUdtZmhDTGNjTzNaNXFzRlZSd2xjRXBVUHdWN1l1UDRWRWc3LW1lVTRNVWFBeGVyWjJFYVBFT0o4SE1LbldJTmRXN0p5dVc2OWNhVGJveHVpSVMwdmRFeERyNlFZZ1REWXZpa1Z4cnF0LXFPZC05X05iWUhqRTBBOXc0eFhWcWRYemtLcjNudWRvQjlwMlo4ckc0a0VSaEstcVZlNkhEbWpyenhB?oc=5>

### ASML Holding (ENXTAM:ASML), What Is Behind The Fresh Attention?
- Summary: Fresh attention on ASML raises investor interest and potential upside.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxQTWY3QUFlblpDX1F2NlFyWnRlRzF3dEVidVRnWmFhOXBNWGFBMEM2LXpSaENvVm5mUEN3WVlRbnhibEdRY1BUdDRJM3hjR0cyWFc3UElQcTluRzZEbFFsNlp0ZENwc0ltX0Z3SE55STQ0LUpDS05wVHRYaldvbGhNZEtGS09lMHpEQmZTc1BDQ3pXTEo4QWZpbTNjYzdyTTYxcDV3WnNCMFVTeUF0Nk01dTdPMjJGZ3lXRGFvRkMwa0tnZ0tJTkRlZFhfTzBPSmFPRGJFTm5B0gHbAUFVX3lxTE4yaG1hckJ2YmQ4M3k1UTBQVnJFbnR4Sm5JS1pmNWdZMU1uNGRXY3ZXVk1MalBOZS1tMGlWcjFYQmFwMF9BdkZZSk9aQTR6REdCS24yYU9pbXZsdXBIcnhBcVRoVTEyaE9HRDYwREFDMFI2V205c1hic0czZWtBMzNxbFhQcmtYN0h3WmVWMkhCcXp1V3dNQnZDOW5mdVdwSTNsN0w4V0owXzI3cTQ0ZVdDeV9jRTVXak10MWxINDRpdkF0V0ZNazdGQjlHeHBYUGRCVEFub2drQm94Yw?oc=5>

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

### Von der Leyen Pushes Back as Match Act Sends ASML Stock Down 4.5%
- Summary: Regulatory action caused a 4.5% drop in ASML shares.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxNbTFKeW5scXlzQWlPaVhCWDc4dWdjTzh4YVlxamk0QmwyRHF1RzA3RWlHeWd3RlBFTGFqTW1pby12SkhDSDFXZk5hM0wxSUNscVFxaGxuZ0lDSjlfa04tck1MVzlGREczQnBISnQ5YUlRazZsWm5GbmtlYWVnSUpFY0U0NnVDbUI1RE1uTVlCWQ?oc=5>

### ASML Stock Alert: Why the Match Act Could Be Bad News for ASML and Its Peers
- Summary: Regulatory Match Act may negatively impact ASML and peers.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNYTh1SFhXMENjN1JodHRyX19MeW5uRXh0VUNuZTR4blUyVjZ0R2JRWHRjcUxmckRfNUpvZVc1VEw4X3FVWkRKejhQMGZodGV6RnJLbE1mSmdzbkRjVXVaRkJKQ1g3SF9za0VSLWZXN0pCYkp0Y1FVV0dVcUY3elV2QUlZcjdTRHpmYkdqcmpWV08?oc=5>

## CATALYSTS

### ASML Holding (ASML) Sees Demand Outpacing Supply. Can Upgrades Help?
- Summary: ASML Holding (ASML) Sees Demand Outpacing Supply. Can Upgrades Help?
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNQUJjNmRLZ05Xb0lYTkMwZ2NTeHAwTDU5SkJzTjR3aS11QUJVRTJnQ0RKdnZMWF91TXJCakxWV2ZFZHVLYlRsNzhueUJka0dpaGJZT2xhUGpJSGluR25uV19zdlFwZ3dnMUFIOS1NeDQ1MGlsZ25TQmdlQWtIeE5CbXNIbkN6VHFlN1BxVDBwLUhhZDdiaDkwSXFB?oc=5>

### ASML Holding (NasdaqGS:ASML) After Congress Passed China AI Chip Export Curbs
- Summary: Export curbs may limit ASML's access to Chinese customers.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPdEdvUVlFYURIS3pXdV9DaVFEMTlOdktFODZPbEluTGhCR2dLUnRLTUlrSWU1aU1za0s1am91SmdmcHFQMElEcUltaGxLMVBhU0dpQVRnVkQtaDZBZldRNHdfblBxZnFFbC1ycU02djY2OGxzSnZad0xBYXVndTV2WVVFU0FTN3FNY3plc1BOU0tocHc5VThrNV9Vby1FeDZ1?oc=5>

### Cramer Hates the Setup, Washington Wants Rules, and I’m Still Buying ASML on Red Days
- Summary: Analyst Cramer remains bullish on ASML despite regulatory concerns.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNLWZtdUY0VTdZTVpXSVJodXAyek5EOXJ3Ym12ck5XcnVqTTdneTBEZHl1d0x3aHl4bTV6dTY1YV9JT0laMjlGZS1fckI1YXhnZGd6ODV2b0RvVXBleW0xNlk2Ynd4SE5ENEUxM1NjTVZ6aHNSOGNoRHJTc296Qy14SDhXblNHMWw5Q293VTRRYnBJcEJBRTJuMHBtb3pBM28yNWt3dmRlOWpyazVOYk1EUzBSR2FQNGd0YVRNWlVJOFUzRDB5?oc=5>

### ASML vs. Marvell Technology: Which Stock Is a Better Buy for 2027?
- Summary: Comparison of ASML and Marvell for 2027 investment prospects.
- Date: 2026-12-23 | Impact: low | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxNM2Jlc3EtMWxSRDRLZmxTTkpLRlVLZTJvQ2puV1hpYTMwV0VJTlNYa2ZOaTRWYTJsRk95VkFXU2x2aGk0UkdraDZ2bVE4SVh3OHp3WTk5ZjNqUW0tUUVqdGZqZzAxbTJvUlRzb0NVUC1zdm11RFFpSHp6MUxMMFFfLWtOQXVCUWo3bVozNE55SQ?oc=5>

### ASML Bears Have Cramer’s Ear, Yet I’m Still Buying the Pullback
- Summary: Investor remains bullish on ASML despite bearish signals.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNR1prRE5RZFQzTjdiRzl2UDI1R2lKNExlTnBjSlBPSDVzcHdnWEJ0c3Ffb2lub1I5YVJ6M2dPX29DdjVoa2hLWnlnbW51RWZkWDVCbnRvVDJjck13blc2VTVhUVRONGd3WnVyNnItRjVkMGxxcENHdFNTdjBmTk9ZUU5EUHY1d0wtNmgwdWV0Wmt2Z2Vqa210Qm9VazV0MWlzVWdDc3FLcw?oc=5>

### Why is ASML stock rallying today?
- Summary: Investors are buying ASML shares, driving the price up.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPX2QtMEE4cmJ2VmMwX1k3RnpIWmZMcDdJQVluaGdhYW5DVkRHb3k0QUZPMGh6MjJtRVkzVmJTSk9PZjN6MnpXNENvWFVvd3BPUnE3XzZNelMyZDNSaGJSQkFoSDdNaTRMRVltSlpnazFkX3FlbGUzWXN1enBxeHdwMHhaMzgyYTUxXzdmRU1ySnh3R2xKYnJqMm1n?oc=5>

### ASML Stock Price Forecast — ASML ($1,396.56) $1,590 Upside Target on Chip Law Relief and €15.2B Q4 Guide
- Summary: Analysts predict a higher price target based on new guidance and regulatory relief.
- Date: 2026-12-28 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQSzUtUm5ETGo2WFNVSzVGdnBObnRWdXA5TzBpblhTTW9taGVnN3R0U0ZwOW90UDl5NEQtamlWRUhrOGRNbW5VbVJVdmNWQWRsNEt5VFdLeEl1amk1cnRDOWZIU0E5amRNMTJaVEpVcnZmSDRKYWVZVUphOUl1dWtBYW9IUnlQclpBNDFGUU1QZnpncHpGTDcyQzZxVHpLdWs2clFRQWF2VDlYMHJQQzJxRVg1dw?oc=5>

### ASML Holding (ASML) Up 4.3% and Still Undervalued
- Summary: ASML shares rose 4.3%, suggesting undervaluation remains.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNcHRtZzBzbmptQUJzMzJDWWs2UjlYdnlEQmtYWDNUVlNCLVp4RzFQYVpJX01MMXRELUZXb3J6blAwMGcwVlpqT3gxVGpfWE5wZHJvc05lb3p6SHQtRk1POU8xSVFqbE1BT2tRcXI1RnJHYVZNdWRjRU0tUHhOMmNKbmxVcWY3QzRQbzZFSQ?oc=5>

### Why ASML Holding Stock Slumped Today
- Summary: ASML shares fell due to market concerns.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPdHRkQXRMTk53UHM0QmZSMzZ0bzBhaE5TejBLWF9yUWFtSzRUTkdpemZuRFg2cHFhaGh0UDhWRHdDLThoUFp6ZnB6czZvUGhwS1ROUVlVUHZieG1YVlJUUlV6TEtSZnVNQ0dOWUNscnFfYzlvOGZUbnVDVjZNRGZBcGtjSHZaQQ?oc=5>

### ASML rises as investors appear to look past recent export-control shock
- Summary: Despite export-control concerns, ASML shares increased.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOZ29FdkNhWlNSZHVKY3VsUnIxUjM1aXdvaEFwdkxvWGF0cnV3dmdLeHQ0a0F0cVFOanBOMEs2WXB4bENQeVpkZ0xhMk1vZjJwQ2g3dE9GVUxPdG5vLVduRm9XQnVYS1FKN2pMWUg5UjZTWkM4QmFZY0JvNFNoQnVXdVl0LUpHWVFyeGFNX3JIUkdPZlFFaDBuLXhuSjBLVTNGb2VJakNvMA?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ASML** | **34.50** | **1,203.92** | **1,843.57** | **55.20** | **540,398,059,520.00 USD** | **31.50** |
| AMAT | 24.09 | 9.20 | 19.91 | 53.10 | 239,278,899,200.00 USD | 16.66 |
| LRCX | 27.71 | 16.70 | 22.59 | 54.40 | 232,258,338,816.00 USD | 4.89 |
| KLAC | 35.18 | 28.32 | 28.26 | 28.90 | 184,707,940,352.00 USD | 11.36 |

Peers fetched as_of: 2026-12-28; ASML reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-28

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
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxQTWY3QUFlblpDX1F2NlFyWnRlRzF3dEVidVRnWmFhOXBNWGFBMEM2LXpSaENvVm5mUEN3WVlRbnhibEdRY1BUdDRJM3hjR0cyWFc3UElQcTluRzZEbFFsNlp0ZENwc0ltX0Z3SE55STQ0LUpDS05wVHRYaldvbGhNZEtGS09lMHpEQmZTc1BDQ3pXTEo4QWZpbTNjYzdyTTYxcDV3WnNCMFVTeUF0Nk01dTdPMjJGZ3lXRGFvRkMwa0tnZ0tJTkRlZFhfTzBPSmFPRGJFTm5B0gHbAUFVX3lxTE4yaG1hckJ2YmQ4M3k1UTBQVnJFbnR4Sm5JS1pmNWdZMU1uNGRXY3ZXVk1MalBOZS1tMGlWcjFYQmFwMF9BdkZZSk9aQTR6REdCS24yYU9pbXZsdXBIcnhBcVRoVTEyaE9HRDYwREFDMFI2V205c1hic0czZWtBMzNxbFhQcmtYN0h3WmVWMkhCcXp1V3dNQnZDOW5mdVdwSTNsN0w4V0owXzI3cTQ0ZVdDeV9jRTVXak10MWxINDRpdkF0V0ZNazdGQjlHeHBYUGRCVEFub2drQm94Yw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPU0xVMlNiZkwwZWk4YTRfa3phSDcyaTJCOHcwQllVa3RjRUlueVlyRkF0N2RVLUxIQWpfNjA0d0d1ZXctaUpZSFQ4R0ZmdVdLU05YdjMtUF8zS3Fsa3pabVNVQ0Z1eGpYc2QwSlN1cnh3LWRfNHRaZFpRSUtYcWQ2bTlpR2JQckw4Sm5kdUpfdTlZMklOa1E?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE1XUnpvNTZsRDZ1eVltaF9BeDlmcFlrZVdMaHpDbmlyelM0UXZZZ3pEN2d4VVBTT2k2REFBSUg1T2RhSktrdjFvZ1IxSDVLUE5OWExWTk1mUU5yclN2d2Mya1hOUHRqN3BvOGljM1pVTHFDMFo2UXfSAXtBVV95cUxQelpScFNGV00zX2xqX0pENXF5NEhmem1RNFlERDBXb1R2cHpSSEd0Y05pRGU2ZWVsWUlScUwySlRKRE5PZDRVcnN5Umt5N2FITU91a0tJdEJ0WnpXT0VwYmNTVWFyUWhlYURZMm9ZNzdpWjlReVdlQjNUazQ?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNSk9Gd1BjZjZxRnFvVWlhQjRWay1JdFpvakVXUkQ0djJ5dXZnNzNYelcwUVpXZGNOdmNJWWtZVWwyeEh4Y2pYdFlOcHowWGpOWDJpQVhBMmpuQVZFQzJULTNmREF2a1RmX3lid3pzbkI0R0JZV204cHRtd19QOWtSM3AtTkRlTm9XWVk5OG1mSk9VWHNwak9jX2N1anpQSlhuNWpMZmJSdU91eWZPWUNvcXFtS3VOTG1rQjB1UEpYUzNhNkliaml4eXZvTUNEcUJTQlA0cA?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxNbTFKeW5scXlzQWlPaVhCWDc4dWdjTzh4YVlxamk0QmwyRHF1RzA3RWlHeWd3RlBFTGFqTW1pby12SkhDSDFXZk5hM0wxSUNscVFxaGxuZ0lDSjlfa04tck1MVzlGREczQnBISnQ5YUlRazZsWm5GbmtlYWVnSUpFY0U0NnVDbUI1RE1uTVlCWQ?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNYTh1SFhXMENjN1JodHRyX19MeW5uRXh0VUNuZTR4blUyVjZ0R2JRWHRjcUxmckRfNUpvZVc1VEw4X3FVWkRKejhQMGZodGV6RnJLbE1mSmdzbkRjVXVaRkJKQ1g3SF9za0VSLWZXN0pCYkp0Y1FVV0dVcUY3elV2QUlZcjdTRHpmYkdqcmpWV08?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNQUJjNmRLZ05Xb0lYTkMwZ2NTeHAwTDU5SkJzTjR3aS11QUJVRTJnQ0RKdnZMWF91TXJCakxWV2ZFZHVLYlRsNzhueUJka0dpaGJZT2xhUGpJSGluR25uV19zdlFwZ3dnMUFIOS1NeDQ1MGlsZ25TQmdlQWtIeE5CbXNIbkN6VHFlN1BxVDBwLUhhZDdiaDkwSXFB?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPdEdvUVlFYURIS3pXdV9DaVFEMTlOdktFODZPbEluTGhCR2dLUnRLTUlrSWU1aU1za0s1am91SmdmcHFQMElEcUltaGxLMVBhU0dpQVRnVkQtaDZBZldRNHdfblBxZnFFbC1ycU02djY2OGxzSnZad0xBYXVndTV2WVVFU0FTN3FNY3plc1BOU0tocHc5VThrNV9Vby1FeDZ1?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNLWZtdUY0VTdZTVpXSVJodXAyek5EOXJ3Ym12ck5XcnVqTTdneTBEZHl1d0x3aHl4bTV6dTY1YV9JT0laMjlGZS1fckI1YXhnZGd6ODV2b0RvVXBleW0xNlk2Ynd4SE5ENEUxM1NjTVZ6aHNSOGNoRHJTc296Qy14SDhXblNHMWw5Q293VTRRYnBJcEJBRTJuMHBtb3pBM28yNWt3dmRlOWpyazVOYk1EUzBSR2FQNGd0YVRNWlVJOFUzRDB5?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxNM2Jlc3EtMWxSRDRLZmxTTkpLRlVLZTJvQ2puV1hpYTMwV0VJTlNYa2ZOaTRWYTJsRk95VkFXU2x2aGk0UkdraDZ2bVE4SVh3OHp3WTk5ZjNqUW0tUUVqdGZqZzAxbTJvUlRzb0NVUC1zdm11RFFpSHp6MUxMMFFfLWtOQXVCUWo3bVozNE55SQ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNR1prRE5RZFQzTjdiRzl2UDI1R2lKNExlTnBjSlBPSDVzcHdnWEJ0c3Ffb2lub1I5YVJ6M2dPX29DdjVoa2hLWnlnbW51RWZkWDVCbnRvVDJjck13blc2VTVhUVRONGd3WnVyNnItRjVkMGxxcENHdFNTdjBmTk9ZUU5EUHY1d0wtNmgwdWV0Wmt2Z2Vqa210Qm9VazV0MWlzVWdDc3FLcw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPX2QtMEE4cmJ2VmMwX1k3RnpIWmZMcDdJQVluaGdhYW5DVkRHb3k0QUZPMGh6MjJtRVkzVmJTSk9PZjN6MnpXNENvWFVvd3BPUnE3XzZNelMyZDNSaGJSQkFoSDdNaTRMRVltSlpnazFkX3FlbGUzWXN1enBxeHdwMHhaMzgyYTUxXzdmRU1ySnh3R2xKYnJqMm1n?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQSzUtUm5ETGo2WFNVSzVGdnBObnRWdXA5TzBpblhTTW9taGVnN3R0U0ZwOW90UDl5NEQtamlWRUhrOGRNbW5VbVJVdmNWQWRsNEt5VFdLeEl1amk1cnRDOWZIU0E5amRNMTJaVEpVcnZmSDRKYWVZVUphOUl1dWtBYW9IUnlQclpBNDFGUU1QZnpncHpGTDcyQzZxVHpLdWs2clFRQWF2VDlYMHJQQzJxRVg1dw?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNcHRtZzBzbmptQUJzMzJDWWs2UjlYdnlEQmtYWDNUVlNCLVp4RzFQYVpJX01MMXRELUZXb3J6blAwMGcwVlpqT3gxVGpfWE5wZHJvc05lb3p6SHQtRk1POU8xSVFqbE1BT2tRcXI1RnJHYVZNdWRjRU0tUHhOMmNKbmxVcWY3QzRQbzZFSQ?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPdHRkQXRMTk53UHM0QmZSMzZ0bzBhaE5TejBLWF9yUWFtSzRUTkdpemZuRFg2cHFhaGh0UDhWRHdDLThoUFp6ZnB6czZvUGhwS1ROUVlVUHZieG1YVlJUUlV6TEtSZnVNQ0dOWUNscnFfYzlvOGZUbnVDVjZNRGZBcGtjSHZaQQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPc2xkb2JoTEpOUi00ZUhYc3ZEbXM2cUdnaGp2OHFib0tvS0hJalRCOTV3TENDdXpxcFdVODhwdHI5V1pjWi1MR2FxamNhNWxKUkh0YUV3M05BZkZPMk51WU9YOTlBM1dyRkpqd19NODJmdUpMb2phNlBUQlVLeUF4SnFhMTA0Q2VzZHFWRDd5WkJmbTVBUkplVVhvUQ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOZ29FdkNhWlNSZHVKY3VsUnIxUjM1aXdvaEFwdkxvWGF0cnV3dmdLeHQ0a0F0cVFOanBOMEs2WXB4bENQeVpkZ0xhMk1vZjJwQ2g3dE9GVUxPdG5vLVduRm9XQnVYS1FKN2pMWUg5UjZTWkM4QmFZY0JvNFNoQnVXdVl0LUpHWVFyeGFNX3JIUkdPZlFFaDBuLXhuSjBLVTNGb2VJakNvMA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
