# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-31**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-31**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-01T05:29:25.995088+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 2, 'ai': 16, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261231T045607Z-fd6afa06/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **6**; {'directional_claim_without_event_type': 3, 'low_uncalibrated_model_confidence': 2, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 12 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 30.43%; oldest publication 2026-12-26

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 466.3700 |
| Return 1D (%) | -1.4121 |
| Return 1W (%) | -3.0617 |
| Return 1M (%) | 9.0210 |
| Return YTD (%) | 117.7671 |
| Return 1Y (%) | 117.7671 |
| Annualized volatility (%) | 78.4127 |
| Beta vs SPY | 3.2529 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.3889 |
| Downside deviation (rf=0, %) | 51.4999 |
| Sortino (rf=0) | 2.1148 |
| Historical VaR 95% (1D, %) | 7.3972 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6591 |
| Tracking error vs SPY (%) | 68.9844 |
| P/E (trailing) | 99.65 |
| P/B | 11.18 |
| EV/EBITDA | 68.05 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 26.42 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 0.95 |
| MA50 | 480.1790 |
| Close vs MA50 (%) | -2.8758 |
| MA200 | 463.6604 |
| Close vs MA200 (%) | 0.5844 |
| RSI (14, Wilder) | 48.9497 |
| MACD (12,26) | 1.5531 |
| MACD signal (9) | -1.8281 |
| MACD histogram | 3.3812 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 466.3700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.4121 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.0617 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 9.0210 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 117.7671 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 117.7671 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 78.4127 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.4999 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.1148 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.3972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6591 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 68.9844 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2529 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3889 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.4189 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9532 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 99.6517 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.9497 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.3812 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.8758 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 0.5844 -> Slightly above the moving-average trend level.

## TAILWINDS

### Nvidia vs. AMD: My Prediction Is That a $5,000 Investment in This One Will Be Worth More by Year-End 2027
- Summary: Predicts AMD stock will outperform Nvidia by year-end 2027.
- Date: 2026-12-30 | Impact: low | Horizon: long | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxOLTBmNnNkM0Fhd0hkalNYZmNfMkZSWi03X3l2RF81RHVIRlV2SW9HVG9DdFNENHJHbTdqbjZxdzNxZG11X0hSVk9obFBKcndIbHVYUTJPUnB3aHpIa0xMWk00a2dNMFRjZGhaNDhpNzVfQnJneHJVQm1uNkFETFBpX25zcFR4WWxtZWtMNVVYQzluMUJxUVhuUE55V2R0ZHZTU1F4djEzUTNDMllFMHJUd3hFUENXWTlDazBNdUZRNVQyTEpWZDdzaWp1Y3BmdjRaWGMwN2ppaExlZ1BEMUkwQ2s4Uno?oc=5>

### AMD: A Broader AI Opportunity Makes The Pullback Attractive (NASDAQ:AMD)
- Summary: AMD highlights expanding AI prospects, suggesting the recent price dip may be a buying opportunity for investors.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPRllvZzRfTTZVZEhWR2RwQUpJbEpuMEpETnpzc1d2Y1RzMnZTNW1UWVNDc0R5eDY4WGNOZ0xjRnRCRVhsdlc2VTRjZTBMeEFmSGdnY3c2dEMwTjRHaHlRTU1MdUZ2aHpLSmYwcXotZ3NTZVYyTGpGRm9RaG5ucXlRMXFBeUtsdnNBMHJwUmFkallsdWNtVU41RGNncDQxZC00?oc=5>

### Advanced Micro Devices (AMD), Why Is Fresh Attention Building Around It?
- Summary: Explores growing investor interest in AMD, highlighting factors driving renewed focus.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQVUY2SVVkWV84Z1Z1MWNDcHhqb0YtaEpUNm9KbG43WUUyc1lkZGZYZldrMjJmUGtMblFWMWZRS0VZOU5vc0gxek1seXRsdDVuZ09KU3FrMHZybURyVE12NmR3QzEzbXVkM1JQN0tTWTNGaG5XQUd1VS1nenptYnpTLTdqaFg4MF80QkJkOTJDYjlLZ2hrTVRyb1ZUSQ?oc=5>

### AMD Stock Has Beaten Nvidia Stock This Year. Can It Crush Its Rival Once Again in 2027?
- Summary: Highlights AMD's recent outperformance and asks about future rivalry.
- Date: 2026-12-30 | Impact: medium | Horizon: long | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQd2RKT0w1eW52eHFpSmtjRE5QLXJ5Z3FnQWFhaFdPbG1RSWtXQmFPRi1VRFgtbXJtbUdzcXhsQzJFbHlXNGdPeFl6cVZIWGJTV3VrZW5TTlNzdy1TUm5EcWk4UFl1dkRqVTFrUGYyM09CYU9sVU9KVEw2emduX0RlTUUwWi1EeVpncDVQSTNvbGxHczRoSjMyNm5FN2FPTGpmNm5nbEhYWWFfRlhTOVE?oc=5>

### Prediction: A $1,000 Investment in AMD Stock Will Be Worth This Much in 5 Years
- Summary: Forecast predicts significant future gains for AMD investors over five years.
- Date: 2026-12-30 | Impact: high | Horizon: long | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPeEZJQmZpMVVoc0ZjZ3BMU0Fpem1LOE5vQzBxM1ZpNnNmZWVDRzZIVU5IeFpET29NaHdrRHBqMURuUzRTaHNhU2I3TThCSVdVMGFKbUcwLUlrbDkwS2x3TGxZRVVJQXZsVUJXUG9GcmRCMDhNbnppX1NTc01BUThUU043RmY5RFhiLTJra0JXaHpSZ1BFQ3ZKX2FVSU54emtESEthLTM5dnYwUkZvazN5cW84M1U5dHR4NzM5ckdxRW4?oc=5>

### Advanced Micro Devices (AMD) Positioned as the Most Credible Alternative at Scale in AI Computing
- Summary: Analyst highlights AMD as a leading AI computing alternative, boosting investor confidence.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNY2VlMzcwN2lCUGxpd2lOemVFVHdFcGRmU1ZZYXQzMmZaYUZFTXVvU1BHNTBBS2h6SFdVa2xhTkxhRnhfUFVuOFJPR2VZOXFEYjk2R3BCR2pOYlYwUEMzV3FCVVFDbk9nTjdmQTV3UXRCQTV6SFJEMGhWZEtFbzVIeGVic01GTWc4MVAwQWwwSmtnaW9Vb20xNVBwd0hJaXFKQVBr?oc=5>

### Advanced Micro Devices, Inc. (AMD) is Attracting Investor Attention: Here is What You Should Know
- Summary: Summarizes key points drawing investor focus to AMD.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQNmlydHNKQllPeGhaZkJvZFRqZ1duZllhRThaRUtoXy13M09KaFBfYmVyelZTeG1CWm5VTU1EcWdlZWxrTFY4Mm1UbHJKd1c3ZUx1akMtbmRUNmZuWjFtYThSbncwSXNFWFVCclE3Tkw5NklfSDNveWEzeG0taDFDdXhiT3dMRXFfVnZCQjZvTkREdDg0dElVd0Jsbw?oc=5>

## HEADWINDS

### AMD Stock Down Over 25% Below Its October High: What's Going On?
- Summary: AMD Stock Down Over 25% Below Its October High: What's Going On?
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxQVGlYd3Vfdmo0aTNBLWNTaUFfNXFfa2ZlU2dTX0hOX0RDTFdVa1BpNExjQjExYWtrWmV0QUdScnJfbW5jSTI0YjV0NVlodXdPN2NzRmw1ZC10bXFSUTdHbHp1dWVKeFcta1FuMzhxSUhCdmJaQ2NLNDNLTE1kQzd0eG8weDUyOWJ6dFFZVnZ4WUdyQjFhZkVXQ2lyVXNXY0dfcS1YamQwMFpwbHNCX3dPNDNWTXZWanllY0hsRg?oc=5>

### Advanced Micro Devices (AMD) Stock Is Down 26% Heading Into 2027. Should You Buy the Dip, or Run for the Hills?
- Summary: Advanced Micro Devices (AMD) Stock Is Down 26% Heading Into 2027. Should You Buy the Dip, or Run for the Hills?
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQY0p6aV9IT1B1aVI5Q1VsRl80bmQ3V3Bybm83Unh3WXpPOUhPdnc3MHNCNEt5QjE4cTJsdEdzcHV6a2V4MXlDclZhUU5USzJ4cVluZFJrTXVLelNVcy11RVowYzFNalY2YWlUVTk3TVFCS1BxQ2VObTdiWVZrS3VOX0ZTczRzb19mR1dpUVpLT2dHenpPVDJRRnc0WmJXREdjVzByMXBlX2JiZVhLNjhwYjI2TnJnMmRm?oc=5>

### Export Curbs To China Change The Bull Case For AMD Stock?
- Summary: Chinese export restrictions could weaken AMD’s growth prospects, potentially dampening the bullish outlook for the company’s shares.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNbDhIenhXY1B0VDd4YXg3Zm1JY0FiTWRGOFdwN1B5ZEkzTjM3bEluem1laF94Ym10a1hQdFFqRVlkclYxSjZFdVY4NmdqTHc0NW8zRmIzRGRCdlo5SnVEUzdLZ3RnN0pYSk5wUFZ4SWQ4SkJtTWRJSFNObXhXaEZDMHVKaE9rbjcyQUUwOHVvOEVva0FsX3VNT1p3?oc=5>

## CATALYSTS

### AMD vs. Intel: Here’s the 1 I’d Buy Heading Into 2027
- Summary: Analyst opinion on AMD versus Intel for 2027.
- Date: 2026-12-31 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxOaUNoRWVJbDdxSTNjU1VCMHZFY01qcGdLaUNaR2o2WExZdTRHeTVMLVNJLXVOVDlTMS1yUVBBVFlRVGpjbS03VEFBbGVsUFFSbkVvUnpXQVVBWlBHRWNHZ1hSblc4T3ZiWFk1QnFQX1dDdWlwMjNTNGZQS1drODF5Rl9qOTdlanFEZENiZVNaUlVMVWMxODIwaHR0RzB3MU1vYlpza3FoZ2pGN3NrU2lLdE9QbHFjSmxmS09FaXl3bmFVN01QUVFLU1pRTXlzQQ?oc=5>

### Why Nvidia, AMD and Intel stocks are falling in premarket today
- Summary: Market commentary on AMD stock decline.
- Date: 2026-12-31 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPWnpIS3JtRDV6amlnWENPZ3RsbDRTbk9PMVNxcjNOaUFKWklPVzlRVFpqNElYb2pZekFoX20waDdVaWhRMk80VkdPX0xTZU5xWEpKVENhd0N6UWsyTkJ4STdwUlF5WFJVWUNVVkVhWHAtOVlOTEJFT1JNcGE0NUwxbUgwVm10VDRpMFZ1ZU9xU2ZWOWF6Wkh5S3VTTGxqVWs?oc=5>

### Is Advanced Micro Devices (AMD) Undervalued After AI Demand Surged?
- Summary: Analysis of AMD valuation amid AI demand.
- Date: 2026-12-31 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNNjdzSGZ3RWZ6anhNeDl2SU5RaXlwSllOSXRsUWhPcmpyenRZeVY0MkRNaFJRM0lDbWZpWEV2Ym9oQlpiWWZhajRwalJyYktrLWtXVHRFOW13UVo5MDUySUE3U2dIMkIzemh5anlvSzFhbGFIYVduOEQya1ZRRUYyTFZLaDYyVjk4azAzYk5oWmNPdGsxa1ZUSktuZlFtbE9DZUFZSzJ3?oc=5>

### Advanced Micro Devices vs. Taiwan Semiconductor Manufacturing: Which Stock Is a Better Buy for 2027?
- Summary: Comparison of AMD and TSMC for 2027.
- Date: 2026-12-31 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxQcXdFVUdWTmFvbmFyMXhidFNHYml6TFU5OXlrbkVlYVAtZ052OG5OdWJmMC1NaDFxd2dfeUNjdEZvdFhTZXgwT3hGX2R2Y1k3bE5Hd05welhzLVZnTU80UUlBRVl6NTVSajdUaGM2RjE5NVJIbnZCZ2pzcXdpNGM2Ni02QlpBNDAtajVpTHFfdHVRbk1hcU1qVDBMOHNWa2ppWHRDRk1tWjlJeWNaQV85M3pLMjliTktEbWMzbQ?oc=5>

### Is AMD Stock a Buy for 2027?
- Summary: Opinion on AMD stock suitability for 2027.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiX0FVX3lxTFBRVGJzRGtrRVV2bDF3SW9GQXdRTGY2aFNBNGhDbUlET3NMNHpvTFRyRjBRQXNRTnN3QzM2R2ctbW1kTWJsd3NVMzRtSWZTMmdSa3BnWlF2Y2U1WTZwV3M0?oc=5>

### Hedge Funds Bought AMD’s Dip While Retail Fled—Why 2027 Forces a Re-Rating
- Summary: Hedge funds increased AMD holdings amid retail sell‑off, signaling a potential re‑rating in 2027.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxOREUza0ZwSHRHSDhMREJYX09SajhWRk51dTNQVnk1NS1TQ3pYWU9yV2tnNVFoQ1B6TUcySDhDQUotdzhHSXVOSnFDN0RBazhIV3NiR0Vib3VDb1JrOG9HcHZFXzJuaDF0aDlIcHBfblBQUUpPUmRQZWdJcUdUR1lzU0NTaE8tUENBSkVBOWN2c3lUSHZRU2VmbGJPMlpRcEZheTE3YnppY3U1N1B6SVZKcnZUdVNaMVlw?oc=5>

### ‘AMD Venice Will Blow the Rest of the Market Out of the Water,’ Says SemiAnalysis’ Sagar Kumathe. AMD Is Up 118% This Year as AI Agents Lift CPU Demand
- Summary: AMD predicts strong future performance, citing AI-driven CPU demand and a significant year-to-date gain.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQTWkxWDhaSEw1T2U1YjRWc0Y1VHlNdU54ZU5mTHNfN1FwN3FaWENtOFl1OXJSWUFDeEQzR3ZtLURFTHZZM2huSjRoSk9SQ3BCRnVTdnVZWUdpM1BPb2tKcm1EelV0QS1laWRpUnpPR0FMcWJqN242NE1fX0U2NmdZemZyRkpmR09nbXpUaVVNNmFNdw?oc=5>

## RISKS

### Semiconductor Stocks Micron, Broadcom, Nvidia, and AMD Are Falling in Premarket Today. Here’s Why
- Summary: AMD shares drop in premarket trading amid broader semiconductor selloff.
- Date: 2026-12-31 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxOTzFheHVRb2FfNmZJcEZPYWdsdEpzbXVaRUhBdEtHNk94ZEZEVDZCN05sOUV2MHVscE8yMi0zemRQQzg1NFJiYVNqemlhcDVzb1JGUDVLLURCWDRnVk8yNUtxX2ZrMmtqanJuUUxXc00yU2FNLUdBYmV2YzdJb0FLSER4QXBHbDdHUHFvSnc1TUVjZEZ1MnVWSVBJZWRlb0RtdXVnak0xT1lzVzV3RkM2Szl1dmZGTG1BRHZfUy1QZw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **99.65** | **11.18** | **68.05** | **44.70** | **771,872,915,456.00 USD** | **117.77** |
| NVDA | 14.48 | 12.17 | 13.15 | 103.20 | 3,236,400,201,728.00 USD | -27.41 |
| INTC | N/A | 2.57 | 16.09 | 20.90 | 295,088,783,360.00 USD | 50.46 |
| AVGO | 41.55 | 16.45 | 29.42 | 96.70 | 1,850,681,327,616.00 USD | 12.60 |

Peers fetched as_of: 2026-12-31; AMD reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-31

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 1,584,000,000.00 USD; period 2017-07-02/2017-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 2,428,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi5AFBVV95cUxOLTBmNnNkM0Fhd0hkalNYZmNfMkZSWi03X3l2RF81RHVIRlV2SW9HVG9DdFNENHJHbTdqbjZxdzNxZG11X0hSVk9obFBKcndIbHVYUTJPUnB3aHpIa0xMWk00a2dNMFRjZGhaNDhpNzVfQnJneHJVQm1uNkFETFBpX25zcFR4WWxtZWtMNVVYQzluMUJxUVhuUE55V2R0ZHZTU1F4djEzUTNDMllFMHJUd3hFUENXWTlDazBNdUZRNVQyTEpWZDdzaWp1Y3BmdjRaWGMwN2ppaExlZ1BEMUkwQ2s4Uno?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPRllvZzRfTTZVZEhWR2RwQUpJbEpuMEpETnpzc1d2Y1RzMnZTNW1UWVNDc0R5eDY4WGNOZ0xjRnRCRVhsdlc2VTRjZTBMeEFmSGdnY3c2dEMwTjRHaHlRTU1MdUZ2aHpLSmYwcXotZ3NTZVYyTGpGRm9RaG5ucXlRMXFBeUtsdnNBMHJwUmFkallsdWNtVU41RGNncDQxZC00?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQVUY2SVVkWV84Z1Z1MWNDcHhqb0YtaEpUNm9KbG43WUUyc1lkZGZYZldrMjJmUGtMblFWMWZRS0VZOU5vc0gxek1seXRsdDVuZ09KU3FrMHZybURyVE12NmR3QzEzbXVkM1JQN0tTWTNGaG5XQUd1VS1nenptYnpTLTdqaFg4MF80QkJkOTJDYjlLZ2hrTVRyb1ZUSQ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxQd2RKT0w1eW52eHFpSmtjRE5QLXJ5Z3FnQWFhaFdPbG1RSWtXQmFPRi1VRFgtbXJtbUdzcXhsQzJFbHlXNGdPeFl6cVZIWGJTV3VrZW5TTlNzdy1TUm5EcWk4UFl1dkRqVTFrUGYyM09CYU9sVU9KVEw2emduX0RlTUUwWi1EeVpncDVQSTNvbGxHczRoSjMyNm5FN2FPTGpmNm5nbEhYWWFfRlhTOVE?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPeEZJQmZpMVVoc0ZjZ3BMU0Fpem1LOE5vQzBxM1ZpNnNmZWVDRzZIVU5IeFpET29NaHdrRHBqMURuUzRTaHNhU2I3TThCSVdVMGFKbUcwLUlrbDkwS2x3TGxZRVVJQXZsVUJXUG9GcmRCMDhNbnppX1NTc01BUThUU043RmY5RFhiLTJra0JXaHpSZ1BFQ3ZKX2FVSU54emtESEthLTM5dnYwUkZvazN5cW84M1U5dHR4NzM5ckdxRW4?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNY2VlMzcwN2lCUGxpd2lOemVFVHdFcGRmU1ZZYXQzMmZaYUZFTXVvU1BHNTBBS2h6SFdVa2xhTkxhRnhfUFVuOFJPR2VZOXFEYjk2R3BCR2pOYlYwUEMzV3FCVVFDbk9nTjdmQTV3UXRCQTV6SFJEMGhWZEtFbzVIeGVic01GTWc4MVAwQWwwSmtnaW9Vb20xNVBwd0hJaXFKQVBr?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQNmlydHNKQllPeGhaZkJvZFRqZ1duZllhRThaRUtoXy13M09KaFBfYmVyelZTeG1CWm5VTU1EcWdlZWxrTFY4Mm1UbHJKd1c3ZUx1akMtbmRUNmZuWjFtYThSbncwSXNFWFVCclE3Tkw5NklfSDNveWEzeG0taDFDdXhiT3dMRXFfVnZCQjZvTkREdDg0dElVd0Jsbw?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxQVGlYd3Vfdmo0aTNBLWNTaUFfNXFfa2ZlU2dTX0hOX0RDTFdVa1BpNExjQjExYWtrWmV0QUdScnJfbW5jSTI0YjV0NVlodXdPN2NzRmw1ZC10bXFSUTdHbHp1dWVKeFcta1FuMzhxSUhCdmJaQ2NLNDNLTE1kQzd0eG8weDUyOWJ6dFFZVnZ4WUdyQjFhZkVXQ2lyVXNXY0dfcS1YamQwMFpwbHNCX3dPNDNWTXZWanllY0hsRg?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQY0p6aV9IT1B1aVI5Q1VsRl80bmQ3V3Bybm83Unh3WXpPOUhPdnc3MHNCNEt5QjE4cTJsdEdzcHV6a2V4MXlDclZhUU5USzJ4cVluZFJrTXVLelNVcy11RVowYzFNalY2YWlUVTk3TVFCS1BxQ2VObTdiWVZrS3VOX0ZTczRzb19mR1dpUVpLT2dHenpPVDJRRnc0WmJXREdjVzByMXBlX2JiZVhLNjhwYjI2TnJnMmRm?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNbDhIenhXY1B0VDd4YXg3Zm1JY0FiTWRGOFdwN1B5ZEkzTjM3bEluem1laF94Ym10a1hQdFFqRVlkclYxSjZFdVY4NmdqTHc0NW8zRmIzRGRCdlo5SnVEUzdLZ3RnN0pYSk5wUFZ4SWQ4SkJtTWRJSFNObXhXaEZDMHVKaE9rbjcyQUUwOHVvOEVva0FsX3VNT1p3?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxOaUNoRWVJbDdxSTNjU1VCMHZFY01qcGdLaUNaR2o2WExZdTRHeTVMLVNJLXVOVDlTMS1yUVBBVFlRVGpjbS03VEFBbGVsUFFSbkVvUnpXQVVBWlBHRWNHZ1hSblc4T3ZiWFk1QnFQX1dDdWlwMjNTNGZQS1drODF5Rl9qOTdlanFEZENiZVNaUlVMVWMxODIwaHR0RzB3MU1vYlpza3FoZ2pGN3NrU2lLdE9QbHFjSmxmS09FaXl3bmFVN01QUVFLU1pRTXlzQQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOOGlrSEFSR0d4XzI3dHRYX1RpSmZrT0w2dDRHYnJqR2dzZ0pOWVlSMHgzY1ByY3kxMWEyUXdBNWtRYWk4VGFlQ3l3ZV9uOV90VFVDQUdmRzJUQlFDZDBILWlKN2lrclZJRjZRVUJ1RFJnUHh4SjZRdnYxRDZNVmpLTTlteVFwa1RZUVF5cFc3R1RTUTV0V1VsYmR3?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPWnpIS3JtRDV6amlnWENPZ3RsbDRTbk9PMVNxcjNOaUFKWklPVzlRVFpqNElYb2pZekFoX20waDdVaWhRMk80VkdPX0xTZU5xWEpKVENhd0N6UWsyTkJ4STdwUlF5WFJVWUNVVkVhWHAtOVlOTEJFT1JNcGE0NUwxbUgwVm10VDRpMFZ1ZU9xU2ZWOWF6Wkh5S3VTTGxqVWs?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNNjdzSGZ3RWZ6anhNeDl2SU5RaXlwSllOSXRsUWhPcmpyenRZeVY0MkRNaFJRM0lDbWZpWEV2Ym9oQlpiWWZhajRwalJyYktrLWtXVHRFOW13UVo5MDUySUE3U2dIMkIzemh5anlvSzFhbGFIYVduOEQya1ZRRUYyTFZLaDYyVjk4azAzYk5oWmNPdGsxa1ZUSktuZlFtbE9DZUFZSzJ3?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxQcXdFVUdWTmFvbmFyMXhidFNHYml6TFU5OXlrbkVlYVAtZ052OG5OdWJmMC1NaDFxd2dfeUNjdEZvdFhTZXgwT3hGX2R2Y1k3bE5Hd05welhzLVZnTU80UUlBRVl6NTVSajdUaGM2RjE5NVJIbnZCZ2pzcXdpNGM2Ni02QlpBNDAtajVpTHFfdHVRbk1hcU1qVDBMOHNWa2ppWHRDRk1tWjlJeWNaQV85M3pLMjliTktEbWMzbQ?oc=5
- https://news.google.com/rss/articles/CBMiX0FVX3lxTFBRVGJzRGtrRVV2bDF3SW9GQXdRTGY2aFNBNGhDbUlET3NMNHpvTFRyRjBRQXNRTnN3QzM2R2ctbW1kTWJsd3NVMzRtSWZTMmdSa3BnWlF2Y2U1WTZwV3M0?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxOREUza0ZwSHRHSDhMREJYX09SajhWRk51dTNQVnk1NS1TQ3pYWU9yV2tnNVFoQ1B6TUcySDhDQUotdzhHSXVOSnFDN0RBazhIV3NiR0Vib3VDb1JrOG9HcHZFXzJuaDF0aDlIcHBfblBQUUpPUmRQZWdJcUdUR1lzU0NTaE8tUENBSkVBOWN2c3lUSHZRU2VmbGJPMlpRcEZheTE3YnppY3U1N1B6SVZKcnZUdVNaMVlw?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQTWkxWDhaSEw1T2U1YjRWc0Y1VHlNdU54ZU5mTHNfN1FwN3FaWENtOFl1OXJSWUFDeEQzR3ZtLURFTHZZM2huSjRoSk9SQ3BCRnVTdnVZWUdpM1BPb2tKcm1EelV0QS1laWRpUnpPR0FMcWJqN242NE1fX0U2NmdZemZyRkpmR09nbXpUaVVNNmFNdw?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxOTzFheHVRb2FfNmZJcEZPYWdsdEpzbXVaRUhBdEtHNk94ZEZEVDZCN05sOUV2MHVscE8yMi0zemRQQzg1NFJiYVNqemlhcDVzb1JGUDVLLURCWDRnVk8yNUtxX2ZrMmtqanJuUUxXc00yU2FNLUdBYmV2YzdJb0FLSER4QXBHbDdHUHFvSnc1TUVjZEZ1MnVWSVBJZWRlb0RtdXVnak0xT1lzVzV3RkM2Szl1dmZGTG1BRHZfUy1QZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
