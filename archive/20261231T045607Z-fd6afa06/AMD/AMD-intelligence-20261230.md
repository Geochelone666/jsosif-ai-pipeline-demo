# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:15:07.556438+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 2, 'ai': 17, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **11**; {'directional_claim_without_event_type': 6, 'low_uncalibrated_model_confidence': 5}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 12 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-26

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 473.0500 |
| Return 1D (%) | -0.8177 |
| Return 1W (%) | -2.9880 |
| Return 1M (%) | 10.5825 |
| Return YTD (%) | 120.8862 |
| Return 1Y (%) | 119.6759 |
| Annualized volatility (%) | 78.3970 |
| Beta vs SPY | 3.2518 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.4003 |
| Downside deviation (rf=0, %) | 51.4834 |
| Sortino (rf=0) | 2.1323 |
| Historical VaR 95% (1D, %) | 7.3972 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6587 |
| Tracking error vs SPY (%) | 68.9779 |
| P/E (trailing) | 101.08 |
| P/B | 11.34 |
| EV/EBITDA | 69.04 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 26.80 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 0.94 |
| MA50 | 481.5464 |
| Close vs MA50 (%) | -1.7644 |
| MA200 | 462.3101 |
| Close vs MA200 (%) | 2.3231 |
| RSI (14, Wilder) | 50.3208 |
| MACD (12,26) | 2.2876 |
| MACD signal (9) | -2.6734 |
| MACD histogram | 4.9610 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 473.0500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.8177 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.9880 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 10.5825 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 120.8862 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 119.6759 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 78.3970 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.4834 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.1323 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.3972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6587 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 68.9779 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2518 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.4003 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.7973 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9397 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 101.0791 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.3208 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 4.9610 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.7644 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.3231 -> Slightly above the moving-average trend level.

## TAILWINDS

### AMD: A Broader AI Opportunity Makes The Pullback Attractive (NASDAQ:AMD)
- Summary: AMD highlights expanding AI prospects, suggesting the recent price dip may be a buying opportunity for investors.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPRllvZzRfTTZVZEhWR2RwQUpJbEpuMEpETnpzc1d2Y1RzMnZTNW1UWVNDc0R5eDY4WGNOZ0xjRnRCRVhsdlc2VTRjZTBMeEFmSGdnY3c2dEMwTjRHaHlRTU1MdUZ2aHpLSmYwcXotZ3NTZVYyTGpGRm9RaG5ucXlRMXFBeUtsdnNBMHJwUmFkallsdWNtVU41RGNncDQxZC00?oc=5>

### Advanced Micro Devices (AMD), Why Is Fresh Attention Building Around It?
- Summary: Explores growing investor interest in AMD, highlighting factors driving renewed focus.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQVUY2SVVkWV84Z1Z1MWNDcHhqb0YtaEpUNm9KbG43WUUyc1lkZGZYZldrMjJmUGtMblFWMWZRS0VZOU5vc0gxek1seXRsdDVuZ09KU3FrMHZybURyVE12NmR3QzEzbXVkM1JQN0tTWTNGaG5XQUd1VS1nenptYnpTLTdqaFg4MF80QkJkOTJDYjlLZ2hrTVRyb1ZUSQ?oc=5>

### Advanced Micro Devices, Inc. (AMD) is Attracting Investor Attention: Here is What You Should Know
- Summary: Summarizes key points drawing investor focus to AMD.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQNmlydHNKQllPeGhaZkJvZFRqZ1duZllhRThaRUtoXy13M09KaFBfYmVyelZTeG1CWm5VTU1EcWdlZWxrTFY4Mm1UbHJKd1c3ZUx1akMtbmRUNmZuWjFtYThSbncwSXNFWFVCclE3Tkw5NklfSDNveWEzeG0taDFDdXhiT3dMRXFfVnZCQjZvTkREdDg0dElVd0Jsbw?oc=5>

### Nvidia vs. AMD: My Prediction Is That a $5,000 Investment in This One Will Be Worth More by Year-End 2027
- Summary: Predicts AMD stock will outperform Nvidia by year-end 2027.
- Date: 2026-12-30 | Impact: low | Horizon: long | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxOLTBmNnNkM0Fhd0hkalNYZmNfMkZSWi03X3l2RF81RHVIRlV2SW9HVG9DdFNENHJHbTdqbjZxdzNxZG11X0hSVk9obFBKcndIbHVYUTJPUnB3aHpIa0xMWk00a2dNMFRjZGhaNDhpNzVfQnJneHJVQm1uNkFETFBpX25zcFR4WWxtZWtMNVVYQzluMUJxUVhuUE55V2R0ZHZTU1F4djEzUTNDMllFMHJUd3hFUENXWTlDazBNdUZRNVQyTEpWZDdzaWp1Y3BmdjRaWGMwN2ppaExlZ1BEMUkwQ2s4Uno?oc=5>

### What's Going on With AMD Stock on Wednesday?
- Summary: Questions current AMD stock activity on a specific day.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQbnhHOUFyMEFPaUM1ajJabENQVU15U2dtQVFVNjkwUEk1c2Rrb1p3T1haWkZwSGZ2UFctVHY5UnFXTlAwbEMyX2N2a3pDenU3RlZ2MHVXUUxic2hXQTlJbmhmWHNPVXdfVFVMbGRmWkt1a3lNaWtuNm1mZUVXdXFya3QwU1JQVTZybW5hdDBvV3hXWEFVWUJDcS1oQUt0bzlTYU9CaUU2TEs?oc=5>

### Not Nvidia. Not AMD. This Is the AI Computing Stock I'm Eyeing in 2027.
- Summary: Indicates preference for another AI stock over AMD.
- Date: 2026-12-30 | Impact: low | Horizon: long | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMi5gFBVV95cUxQamNzVW1PWXFZOEI2NVB0ZkR6bS1EVTJQOFJBalJRRGxaQXROMFNfTDdPVGRxal9nTzZQOUotVjBzR3dsVjE2c3E2U2FlenVTakpsV2lwaVFZX0stQXVIWGhZUmhzckd4anVRbGYwR3Nwb01fUzV2Zlo5a21ial9yaGRVaEhMVUZYU2NyNlhmN3E4UjJ0M3lTZHhPaHQxZmh0emFDUlJqU3RDMU1SdkhQNmkyMHlMTml6dVhjaXZQbHNBT2dBNUdKenFlSmx6MU9ZaU40dTZBVVpEZW5XejlHa1Yza2c0QQ?oc=5>

### AMD (AMD) Stock Could Still Trade Below Fair Value
- Summary: Suggests AMD stock may be undervalued.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxNcHQ2RnNWNGI3RnZnZ3h0ek5SWkpOWE9mNTZkVDdWSDAwRF80RVRvajB5TUNUb2tBdXRrNTZYZzNQSTEtSXFtNjd0bWtGSWxfdFNTcWNXVkF0ckI4WDdWaTFhUmFOTjN6dnR2RHRsdVpEamViR2lBOU01a2N5VHpnbHVkUTROUm5FZzJ0ZFJYMkdwa0tVamRGU3pldnFzbzU2LXpSUEJCaWNrWE1KZWZIQ25nUGtEQm1QQTEzcU5hX2FWdV9MbTNXckNmVXBUNTDSAdQBQVVfeXFMTTk1RW4xaFpZQ25sU282WWtqSFRtZ0pPMTVoc0x3VUdSaGFLd0NtdjNzdGhBRS1rWmZIR1I4aHk0c3dZamd6WGdOMjNaNndwcHlrR3RWVzZOMXNuX3pPRlkyWms5MmUwcEwwaWlWbW9rNkNObGoyODhsLUdETndFaFZKX3FTX2xKZVFJQW5pSGNpNUZxRzdkLTR5OTVVWHFqcHU5aEdITGtUeXZkMkJUaEx3MWNhNXAwb21nY1JoUG44Z0xMQ2FfVWRrVnVJSElRTjZrVGw?oc=5>

### AMD Stock Has Beaten Nvidia Stock This Year. Can It Crush Its Rival Once Again in 2027?
- Summary: Highlights AMD's recent outperformance and asks about future rivalry.
- Date: 2026-12-30 | Impact: medium | Horizon: long | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQd2RKT0w1eW52eHFpSmtjRE5QLXJ5Z3FnQWFhaFdPbG1RSWtXQmFPRi1VRFgtbXJtbUdzcXhsQzJFbHlXNGdPeFl6cVZIWGJTV3VrZW5TTlNzdy1TUm5EcWk4UFl1dkRqVTFrUGYyM09CYU9sVU9KVEw2emduX0RlTUUwWi1EeVpncDVQSTNvbGxHczRoSjMyNm5FN2FPTGpmNm5nbEhYWWFfRlhTOVE?oc=5>

### Advanced Micro Devices (AMD) Positioned as the Most Credible Alternative at Scale in AI Computing
- Summary: Analyst highlights AMD as a leading AI computing alternative, boosting investor confidence.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNY2VlMzcwN2lCUGxpd2lOemVFVHdFcGRmU1ZZYXQzMmZaYUZFTXVvU1BHNTBBS2h6SFdVa2xhTkxhRnhfUFVuOFJPR2VZOXFEYjk2R3BCR2pOYlYwUEMzV3FCVVFDbk9nTjdmQTV3UXRCQTV6SFJEMGhWZEtFbzVIeGVic01GTWc4MVAwQWwwSmtnaW9Vb20xNVBwd0hJaXFKQVBr?oc=5>

### Is AMD Stock a Buy for 2027?
- Summary: Analyst questions AMD’s long‑term value, suggesting potential upside through 2027.
- Date: 2026-12-29 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiX0FVX3lxTFBRVGJzRGtrRVV2bDF3SW9GQXdRTGY2aFNBNGhDbUlET3NMNHpvTFRyRjBRQXNRTnN3QzM2R2ctbW1kTWJsd3NVMzRtSWZTMmdSa3BnWlF2Y2U1WTZwV3M0?oc=5>

### Prediction: A $1,000 Investment in AMD Stock Will Be Worth This Much in 5 Years
- Summary: Forecast predicts significant future gains for AMD investors over five years.
- Date: 2026-12-30 | Impact: high | Horizon: long | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPeEZJQmZpMVVoc0ZjZ3BMU0Fpem1LOE5vQzBxM1ZpNnNmZWVDRzZIVU5IeFpET29NaHdrRHBqMURuUzRTaHNhU2I3TThCSVdVMGFKbUcwLUlrbDkwS2x3TGxZRVVJQXZsVUJXUG9GcmRCMDhNbnppX1NTc01BUThUU043RmY5RFhiLTJra0JXaHpSZ1BFQ3ZKX2FVSU54emtESEthLTM5dnYwUkZvazN5cW84M1U5dHR4NzM5ckdxRW4?oc=5>

### 1 AI Stock to Buy in January Before Its Earnings Double
- Summary: Recommends AMD as a top AI stock to purchase ahead of earnings surge.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxOUXdoU3FKV3JEZzNJVlVoXzFHOVFqMW11MTNabUg3MWhVem5zTVU1RnA4VHAtQU1oRElvOXJuZ2pLTDNtaUgtcU0zUE1wUFdnUXVSU094X2dzR0NkbmxxdmstMzZYZkVvdnZNZE1QUFJKMTlTM2t4eDZMMkRiTUh4ZXhyeDlYOXdtRFBWMGtTaHA?oc=5>

### What Does Advanced Micro Devices (AMD) Need To Prove In Enterprise AI?
- Summary: Explores AMD’s requirements to succeed in enterprise AI market.
- Date: 2026-12-29 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPcXlady1HaDhzbmJ3bXNjZkU3XzVBcm1uZTQ5RlUyclZRSFdLRUdYaWx0Qlc0a3Z2Xy1YY3d1NEpEMVpsVTBBLTVCT0l2S3JnT3pWRDZ0ZEtNMHpmR3YyUzVOSDFxQTNVZFltSTMybGs3NTRoWFJFNXk5Y2hDb2lBbWM2RW9SekM4NzFNR0F4VHNRMUhwQ083N2FBbw?oc=5>

## HEADWINDS

### Advanced Micro Devices (NASDAQ:AMD) Shares Down 1.5% - Here's What Happened
- Summary: Advanced Micro Devices (NASDAQ:AMD) Shares Down 1.5% - Here's What Happened
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNc1BRNmZMSVd3bDdNTEk3TUVRd05nY1pJRFRnUXQ1aUsxblo1bzdUNU9vZ29fZFQ4OG56ckcyUm1QbVdIWWNNSktvN0NYbWE0OVBpbDRNc1pjTkR2SXB1a0RleTl1b2NzNVF3TnpSLWRLLTM5bVJ2OERYY1JBM3V1VE94cDVFdzZvaHVyS3VKQXhJVWpwUmlldUZlVXNxOFM2dGhBc054TzJDOHdxNWozM2hSN1BiRTRzN2xUUUY4dXlRMnVyQXJJ?oc=5>

### Advanced Micro Devices (AMD) Stock Is Down 26% Heading Into 2027. Should You Buy the Dip, or Run for the Hills?
- Summary: Advanced Micro Devices (AMD) Stock Is Down 26% Heading Into 2027. Should You Buy the Dip, or Run for the Hills?
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQY0p6aV9IT1B1aVI5Q1VsRl80bmQ3V3Bybm83Unh3WXpPOUhPdnc3MHNCNEt5QjE4cTJsdEdzcHV6a2V4MXlDclZhUU5USzJ4cVluZFJrTXVLelNVcy11RVowYzFNalY2YWlUVTk3TVFCS1BxQ2VObTdiWVZrS3VOX0ZTczRzb19mR1dpUVpLT2dHenpPVDJRRnc0WmJXREdjVzByMXBlX2JiZVhLNjhwYjI2TnJnMmRm?oc=5>

### Export Curbs To China Change The Bull Case For AMD Stock?
- Summary: Chinese export restrictions could weaken AMD’s growth prospects, potentially dampening the bullish outlook for the company’s shares.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNbDhIenhXY1B0VDd4YXg3Zm1JY0FiTWRGOFdwN1B5ZEkzTjM3bEluem1laF94Ym10a1hQdFFqRVlkclYxSjZFdVY4NmdqTHc0NW8zRmIzRGRCdlo5SnVEUzdLZ3RnN0pYSk5wUFZ4SWQ4SkJtTWRJSFNObXhXaEZDMHVKaE9rbjcyQUUwOHVvOEVva0FsX3VNT1p3?oc=5>

## CATALYSTS

### OpenAI Could Own $77 Billion of AMD for Almost Nothing
- Summary: OpenAI may acquire a significant stake in AMD, potentially influencing ownership structure.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOM1BKYVRTQlhLSkg4ZEZaTHc2WVJ2YTlnYnQ3UjZOVUpnYVg0VGJlMmcxN3dIbXgxS0JZZDR6MzgzcVdvcEZHeHBwcVVtV3V0T0VNSXMtZHRxYmJnUktGOGs3emZ6ZlVQdUotdDRwVTF2clFLeU42VE5qNFBmMm5CeE01SURzNjRoTGp4Q1liM0hhNENzRnJOZmRfaGtyQQ?oc=5>

### Rosen Law Firm Encourages Advanced Micro Devices, Inc. Investors to Inquire About Securities Class Action Investigation
- Summary: Potential securities class action investigation involving AMD investors.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigJBVV95cUxOcWVvRFBEYzNNV3RzZGM3M2R3WDFwZ2VKR2tUMFdMdUx4dmxaWkkycHpINVZ0Z182amk3MjZBelpLbTkyMlRvbzFrYzA0azFvMEJHSXVLd2t6ZTB2dkxrVkFCX1c0aUFYTGdPaXlJM0hFSXczSHc1VnNWM1Z3enlpM1JhOW5BclBzanJQd0loR2s5NGZVMFBDaW1Gc2FyVnVqWmhJZVQ0ZUZOWlFSejMwMGVXenVfSlVwYkltV01Sd0owVmZ1Xy1OU0MwdzlidXRzTHBkSzE4ZHh0WC0yZXpIcUFGbnBwdEZRZ2dBYngxQzNMakxEUndIRHhMMlI4MlZOSnR1bVNxc3RjZw?oc=5>

### What's Going On With AMD Stock Tuesday?
- Summary: Analysis of AMD's recent stock performance and market factors.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNRHZvU2VnSnZFQll6X2FWVktza05Kdm9Pc0lYMjdXYzZ2T3I3NVBycGxRTGx6ZmtTT1pUczdvb2c4QmJWRVRxYldMQjJJdDJvamRTb3dqa2k5dWVvYkhlaThhT1F0Z1M4Wi1xVVB2Y2JhaURaQkZVVklhTmZsVjdRRGx0UDNyUW9Uc09WM21PdFFGYmNzS3F2YTBEVzdUclBYVWpN?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **101.08** | **11.34** | **69.04** | **44.70** | **782,928,773,120.00 USD** | **119.68** |
| NVDA | 14.68 | 12.33 | 13.33 | 103.20 | 3,280,079,945,728.00 USD | -26.84 |
| INTC | N/A | 2.61 | 16.38 | 20.90 | 300,669,534,208.00 USD | 51.66 |
| AVGO | 42.29 | 16.74 | 29.93 | 96.70 | 1,883,403,714,560.00 USD | 13.36 |

Peers fetched as_of: 2026-12-30; AMD reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-30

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

- https://news.google.com/rss/articles/CBMioAFBVV95cUxPRllvZzRfTTZVZEhWR2RwQUpJbEpuMEpETnpzc1d2Y1RzMnZTNW1UWVNDc0R5eDY4WGNOZ0xjRnRCRVhsdlc2VTRjZTBMeEFmSGdnY3c2dEMwTjRHaHlRTU1MdUZ2aHpLSmYwcXotZ3NTZVYyTGpGRm9RaG5ucXlRMXFBeUtsdnNBMHJwUmFkallsdWNtVU41RGNncDQxZC00?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQVUY2SVVkWV84Z1Z1MWNDcHhqb0YtaEpUNm9KbG43WUUyc1lkZGZYZldrMjJmUGtMblFWMWZRS0VZOU5vc0gxek1seXRsdDVuZ09KU3FrMHZybURyVE12NmR3QzEzbXVkM1JQN0tTWTNGaG5XQUd1VS1nenptYnpTLTdqaFg4MF80QkJkOTJDYjlLZ2hrTVRyb1ZUSQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQNmlydHNKQllPeGhaZkJvZFRqZ1duZllhRThaRUtoXy13M09KaFBfYmVyelZTeG1CWm5VTU1EcWdlZWxrTFY4Mm1UbHJKd1c3ZUx1akMtbmRUNmZuWjFtYThSbncwSXNFWFVCclE3Tkw5NklfSDNveWEzeG0taDFDdXhiT3dMRXFfVnZCQjZvTkREdDg0dElVd0Jsbw?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxOLTBmNnNkM0Fhd0hkalNYZmNfMkZSWi03X3l2RF81RHVIRlV2SW9HVG9DdFNENHJHbTdqbjZxdzNxZG11X0hSVk9obFBKcndIbHVYUTJPUnB3aHpIa0xMWk00a2dNMFRjZGhaNDhpNzVfQnJneHJVQm1uNkFETFBpX25zcFR4WWxtZWtMNVVYQzluMUJxUVhuUE55V2R0ZHZTU1F4djEzUTNDMllFMHJUd3hFUENXWTlDazBNdUZRNVQyTEpWZDdzaWp1Y3BmdjRaWGMwN2ppaExlZ1BEMUkwQ2s4Uno?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQbnhHOUFyMEFPaUM1ajJabENQVU15U2dtQVFVNjkwUEk1c2Rrb1p3T1haWkZwSGZ2UFctVHY5UnFXTlAwbEMyX2N2a3pDenU3RlZ2MHVXUUxic2hXQTlJbmhmWHNPVXdfVFVMbGRmWkt1a3lNaWtuNm1mZUVXdXFya3QwU1JQVTZybW5hdDBvV3hXWEFVWUJDcS1oQUt0bzlTYU9CaUU2TEs?oc=5
- https://news.google.com/rss/articles/CBMi5gFBVV95cUxQamNzVW1PWXFZOEI2NVB0ZkR6bS1EVTJQOFJBalJRRGxaQXROMFNfTDdPVGRxal9nTzZQOUotVjBzR3dsVjE2c3E2U2FlenVTakpsV2lwaVFZX0stQXVIWGhZUmhzckd4anVRbGYwR3Nwb01fUzV2Zlo5a21ial9yaGRVaEhMVUZYU2NyNlhmN3E4UjJ0M3lTZHhPaHQxZmh0emFDUlJqU3RDMU1SdkhQNmkyMHlMTml6dVhjaXZQbHNBT2dBNUdKenFlSmx6MU9ZaU40dTZBVVpEZW5XejlHa1Yza2c0QQ?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxNcHQ2RnNWNGI3RnZnZ3h0ek5SWkpOWE9mNTZkVDdWSDAwRF80RVRvajB5TUNUb2tBdXRrNTZYZzNQSTEtSXFtNjd0bWtGSWxfdFNTcWNXVkF0ckI4WDdWaTFhUmFOTjN6dnR2RHRsdVpEamViR2lBOU01a2N5VHpnbHVkUTROUm5FZzJ0ZFJYMkdwa0tVamRGU3pldnFzbzU2LXpSUEJCaWNrWE1KZWZIQ25nUGtEQm1QQTEzcU5hX2FWdV9MbTNXckNmVXBUNTDSAdQBQVVfeXFMTTk1RW4xaFpZQ25sU282WWtqSFRtZ0pPMTVoc0x3VUdSaGFLd0NtdjNzdGhBRS1rWmZIR1I4aHk0c3dZamd6WGdOMjNaNndwcHlrR3RWVzZOMXNuX3pPRlkyWms5MmUwcEwwaWlWbW9rNkNObGoyODhsLUdETndFaFZKX3FTX2xKZVFJQW5pSGNpNUZxRzdkLTR5OTVVWHFqcHU5aEdITGtUeXZkMkJUaEx3MWNhNXAwb21nY1JoUG44Z0xMQ2FfVWRrVnVJSElRTjZrVGw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxQd2RKT0w1eW52eHFpSmtjRE5QLXJ5Z3FnQWFhaFdPbG1RSWtXQmFPRi1VRFgtbXJtbUdzcXhsQzJFbHlXNGdPeFl6cVZIWGJTV3VrZW5TTlNzdy1TUm5EcWk4UFl1dkRqVTFrUGYyM09CYU9sVU9KVEw2emduX0RlTUUwWi1EeVpncDVQSTNvbGxHczRoSjMyNm5FN2FPTGpmNm5nbEhYWWFfRlhTOVE?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNY2VlMzcwN2lCUGxpd2lOemVFVHdFcGRmU1ZZYXQzMmZaYUZFTXVvU1BHNTBBS2h6SFdVa2xhTkxhRnhfUFVuOFJPR2VZOXFEYjk2R3BCR2pOYlYwUEMzV3FCVVFDbk9nTjdmQTV3UXRCQTV6SFJEMGhWZEtFbzVIeGVic01GTWc4MVAwQWwwSmtnaW9Vb20xNVBwd0hJaXFKQVBr?oc=5
- https://news.google.com/rss/articles/CBMiX0FVX3lxTFBRVGJzRGtrRVV2bDF3SW9GQXdRTGY2aFNBNGhDbUlET3NMNHpvTFRyRjBRQXNRTnN3QzM2R2ctbW1kTWJsd3NVMzRtSWZTMmdSa3BnWlF2Y2U1WTZwV3M0?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxPaWtueHdaRGhjckh0aFdGOXZ1UV9UbU1RdjBoY1k0dklrZXlzQzl3TFN4eUhrc3V1aEgxVDVvWkpqLUhQbmxhNWJIU2l0VjNEaERnWEpVWHhWOGQ0Ynk2TldxXzh2anF5TnNkY2IydjZZM2dtNGZDRUc5MkZ5NTV4dTc2VlVkLVRBcjRjRGd1RlFIZEE1RVNwUF9ycXVGc2twOUlUZm5xVFFzSXdQN2FpZA?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPeEZJQmZpMVVoc0ZjZ3BMU0Fpem1LOE5vQzBxM1ZpNnNmZWVDRzZIVU5IeFpET29NaHdrRHBqMURuUzRTaHNhU2I3TThCSVdVMGFKbUcwLUlrbDkwS2x3TGxZRVVJQXZsVUJXUG9GcmRCMDhNbnppX1NTc01BUThUU043RmY5RFhiLTJra0JXaHpSZ1BFQ3ZKX2FVSU54emtESEthLTM5dnYwUkZvazN5cW84M1U5dHR4NzM5ckdxRW4?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxOUXdoU3FKV3JEZzNJVlVoXzFHOVFqMW11MTNabUg3MWhVem5zTVU1RnA4VHAtQU1oRElvOXJuZ2pLTDNtaUgtcU0zUE1wUFdnUXVSU094X2dzR0NkbmxxdmstMzZYZkVvdnZNZE1QUFJKMTlTM2t4eDZMMkRiTUh4ZXhyeDlYOXdtRFBWMGtTaHA?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNRFg5Q3FVNDBBZkJValJjUVZBUDBGOUNRVmN6alg2bDllLUY2cUxUYXFTVzdkNlQxeDFudHV0VjFrN0lacVhuTWFYNTktR1dwNDJkUHdLcmdhU2c1NkZEZVNHdjdHcGRJcktBWEsxanFrd2VPUk5qRG81RFRqajBGSVdmaWI0Z0xwWUVVOHhseDl6cWZTT1FCLTduVDQ3LUE?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPcXlady1HaDhzbmJ3bXNjZkU3XzVBcm1uZTQ5RlUyclZRSFdLRUdYaWx0Qlc0a3Z2Xy1YY3d1NEpEMVpsVTBBLTVCT0l2S3JnT3pWRDZ0ZEtNMHpmR3YyUzVOSDFxQTNVZFltSTMybGs3NTRoWFJFNXk5Y2hDb2lBbWM2RW9SekM4NzFNR0F4VHNRMUhwQ083N2FBbw?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNc1BRNmZMSVd3bDdNTEk3TUVRd05nY1pJRFRnUXQ1aUsxblo1bzdUNU9vZ29fZFQ4OG56ckcyUm1QbVdIWWNNSktvN0NYbWE0OVBpbDRNc1pjTkR2SXB1a0RleTl1b2NzNVF3TnpSLWRLLTM5bVJ2OERYY1JBM3V1VE94cDVFdzZvaHVyS3VKQXhJVWpwUmlldUZlVXNxOFM2dGhBc054TzJDOHdxNWozM2hSN1BiRTRzN2xUUUY4dXlRMnVyQXJJ?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQY0p6aV9IT1B1aVI5Q1VsRl80bmQ3V3Bybm83Unh3WXpPOUhPdnc3MHNCNEt5QjE4cTJsdEdzcHV6a2V4MXlDclZhUU5USzJ4cVluZFJrTXVLelNVcy11RVowYzFNalY2YWlUVTk3TVFCS1BxQ2VObTdiWVZrS3VOX0ZTczRzb19mR1dpUVpLT2dHenpPVDJRRnc0WmJXREdjVzByMXBlX2JiZVhLNjhwYjI2TnJnMmRm?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNbDhIenhXY1B0VDd4YXg3Zm1JY0FiTWRGOFdwN1B5ZEkzTjM3bEluem1laF94Ym10a1hQdFFqRVlkclYxSjZFdVY4NmdqTHc0NW8zRmIzRGRCdlo5SnVEUzdLZ3RnN0pYSk5wUFZ4SWQ4SkJtTWRJSFNObXhXaEZDMHVKaE9rbjcyQUUwOHVvOEVva0FsX3VNT1p3?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOM1BKYVRTQlhLSkg4ZEZaTHc2WVJ2YTlnYnQ3UjZOVUpnYVg0VGJlMmcxN3dIbXgxS0JZZDR6MzgzcVdvcEZHeHBwcVVtV3V0T0VNSXMtZHRxYmJnUktGOGs3emZ6ZlVQdUotdDRwVTF2clFLeU42VE5qNFBmMm5CeE01SURzNjRoTGp4Q1liM0hhNENzRnJOZmRfaGtyQQ?oc=5
- https://news.google.com/rss/articles/CBMiigJBVV95cUxOcWVvRFBEYzNNV3RzZGM3M2R3WDFwZ2VKR2tUMFdMdUx4dmxaWkkycHpINVZ0Z182amk3MjZBelpLbTkyMlRvbzFrYzA0azFvMEJHSXVLd2t6ZTB2dkxrVkFCX1c0aUFYTGdPaXlJM0hFSXczSHc1VnNWM1Z3enlpM1JhOW5BclBzanJQd0loR2s5NGZVMFBDaW1Gc2FyVnVqWmhJZVQ0ZUZOWlFSejMwMGVXenVfSlVwYkltV01Sd0owVmZ1Xy1OU0MwdzlidXRzTHBkSzE4ZHh0WC0yZXpIcUFGbnBwdEZRZ2dBYngxQzNMakxEUndIRHhMMlI4MlZOSnR1bVNxc3RjZw?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNRHZvU2VnSnZFQll6X2FWVktza05Kdm9Pc0lYMjdXYzZ2T3I3NVBycGxRTGx6ZmtTT1pUczdvb2c4QmJWRVRxYldMQjJJdDJvamRTb3dqa2k5dWVvYkhlaThhT1F0Z1M4Wi1xVVB2Y2JhaURaQkZVVklhTmZsVjdRRGx0UDNyUW9Uc09WM21PdFFGYmNzS3F2YTBEVzdUclBYVWpN?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
