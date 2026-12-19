# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T03:51:13.316262+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 2, 'ai': 15, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **13**; {'directional_claim_without_event_type': 12, 'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 12 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 36.0%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 141.2200 |
| Return 1D (%) | 2.5042 |
| Return 1W (%) | 10.7347 |
| Return 1M (%) | -6.3025 |
| Return YTD (%) | -23.9803 |
| Return 1Y (%) | -18.5847 |
| Annualized volatility (%) | 54.9082 |
| Beta vs SPY | 2.4978 |
| Max drawdown (%) | -50.0876 |
| Sharpe (rf=0) | -0.1159 |
| Downside deviation (rf=0, %) | 33.8718 |
| Sortino (rf=0) | -0.1880 |
| Historical VaR 95% (1D, %) | 4.4086 |
| Historical ES 95% (1D, %) | 6.4509 |
| Correlation vs SPY | 0.7209 |
| Tracking error vs SPY (%) | 44.8504 |
| P/E (trailing) | 14.80 |
| P/B | 12.74 |
| EV/EBITDA | 13.78 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 8.50 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.28 |
| MA50 | 173.9158 |
| Close vs MA50 (%) | -18.7998 |
| MA200 | 198.4079 |
| Close vs MA200 (%) | -28.8234 |
| RSI (14, Wilder) | 46.1399 |
| MACD (12,26) | -12.0089 |
| MACD signal (9) | -14.2094 |
| MACD histogram | 2.2005 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 141.2200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.5042 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 10.7347 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.3025 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -23.9803 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -18.5847 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 54.9082 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.8718 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1880 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4086 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.4509 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7209 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 44.8504 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4978 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.0876 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1159 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.4957 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.2818 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 14.8029 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.1399 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.2005 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -18.7998 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -28.8234 -> Clearly below the moving-average trend level.

## TAILWINDS

### Nvidia stock jumps nearly 12% on cloud business model report as AI trade rally reignites
- Summary: Nvidia stock jumps nearly 12% on cloud business model report as AI trade rally reignites
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNZkRwcE5LRWRpRkdPYm5WaTB1eFpzbm5VTWljV0x1N29heVVTcnBxdm5leXFqbDI0eThkSkVJWnpEdnVQb1hPOGhycEtFTV9hYU5EVUJOdWhQZnRFeUlPM3VJTmFzTkw3aDJRVF9ObFhEdlhpMXJ1MXlUbFhrSFNqZHNTSEZFVXNyMENmb0h2TUgyeFloMGF4VHB1M0ZWWmE3WFpOa1cycnZqaG9PWDRtdVN0NkNTdWJkZmxJZVBpb3hxZw?oc=5>

### Nvidia shares jump as Lutnick defends China chip controls
- Summary: Nvidia shares jump as Lutnick defends China chip controls
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxONmJLemlPaE03SzVpaGVvSWNBaGZ3SDZ4MXZMa09fc2pjVW9FZ292WGl5aEZlQ3hQNHVOSTB6REdoNUl3MGIwMFNXN2diZG16eFM0WHdMV3ZMWGhMd3FydU9VWTJlR3VUTVA1SVhHSmVfOHRCYWJyRUloWHgwdE5ZSkQ1T0NhRk16RzgtZEJvNlhaZFpzYmlWM0RkcXZzOFE2N2dBb2xfSVQ?oc=5>

### Why Nvidia Stock Is Surging Today – December 17, 2026
- Summary: Nvidia shares rise sharply today, boosting investor confidence.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxNbU5oM0ZBUzI2WVJDUGZPMlVzWm55RThqeU95WHNoSGtwc2dzdlA0NU9NaVRoS2h1U1ZoS3dhTnUwZkZURXV4NkxBSDg5TFUtUEROM19TUGZJRUJDcHlmWU9wU0VwTGt4NGsyajJ0RVQ3UVBhNDhsLTZFdXFIT3hQS2NZS1NjOGM?oc=5>

### If Apple and Nvidia Traded at the Same P/E Valuation, This Is How Much Nvidia's Stock Would Be Worth
- Summary: Compares Nvidia’s valuation to Apple, estimating potential stock value if P/E ratios matched.
- Date: 2026-12-18 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxPakJJMWFuVDgzdHBSMTN2Z1Bxb2FsTHF6WmVTc0hYbkV6ekcyTXl4MEVsQVAzQU0xclR5S3JYRlJfeHNEQWFROFNoWmFaeElyRHptUEdFV3BPUVZuRi1XNU0tLVNVdFhHZHBlS0JGdkJRc25FQ1Z3R1AxeU5NWmpOVHlkVWhPSFdWc3pPdzBTbmxLYzJJMUd4eDk1ZDY1MlY0MkVOM0JkX3lOTGxhRUdxdmFGbTRlMHg1WnpCTTFybTZJd3ZKc0NlUV8tZk0?oc=5>

### What Is Going on With NVIDIA Stock on Friday?
- Summary: Questions recent market activity and performance of Nvidia shares on a specific day.
- Date: 2026-12-18 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNMW01WjRDNDVQZms5NUF0UjN4UFowWVJiV0lpeHEtVDMxNm9QTENaanV6NWd4cERXb1Y3SW9td3IzQ0trNjVoV0JCamY5TnN0MS1UU3NfSFVKbWVKWlJHOEZoZVhUTUdHdFJrSVQwRThacnlqUTctMFBMX0V1RUdwX09OQXNiNERkaFdkUU4tRHEyd3diRGVBeVRJdXgtUQ?oc=5>

### Up 12% in a Day but Still 42% Off Its High, Is Nvidia Stock a Buy?
- Summary: Analyzes a one-day gain and asks if the stock remains a good purchase.
- Date: 2026-12-18 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPM1dZOF92TTJWQ1ZmdzdDcFQ5akFNOTFIVHZOSmhyeHhzZkVsbmdrZDFmM0tEWC1XOVlvcU5rLU9Od0QtUk5NejNJVTI0TDd5MWVta2c1SjFIazRHZFZxZzFwVkRzXzM5VTZZRng3NUJEZ0ZsT0ViOTRNLWJ1dlNFOFY2ZC1uejZieV9rQmFvRFl5TmV0akR2emVFQnpBTmNvaUxIdGJXZmRLUQ?oc=5>

### NVIDIA Corporation $NVDA Stock: Calamos Wealth Management LLC Boosts Holdings
- Summary: Reports Calamos Wealth Management increasing its Nvidia position, indicating confidence in the company.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNWHM1YU85TjJVdk02cnZyQllLbjZuV2g2R05kaE56YjVVaXRwVGhtZVEwc0dDblYzQnpraTgyWEVkczBWazdQVEZ0ZTRTc2RhMzRkS0xESDhRcVc0d3FQdlZYcWUtNWpDTEhod2RvNUFEbjFfWGNvd3haa3JpQ1RfVUVoVFljcWhWZjNKTlc1M3VIN3JTbnFYS0x5TmstOXVYYzhRN3p6NUhpMUluZXI2bzhpbw?oc=5>

### Five Reasons Why Nvidia (NVDA) Stock Price is Falling?
- Summary: Lists factors contributing to a decline in Nvidia’s share price.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxQY1VTd3dxd3ZWMUNjZFNuT1I5N0NZY3NTZW0xVlRMa25wS1BGb29ydW9vWUloT0RYT2JRd2I0eDNjdVItVm9Pajg2b1dqWmstRzBZdGd0RzM5YTk3Zm9XSWE5RDRrUW8wOXZhb2FINVBVNnBRcnk0QkN2MzhtZWxYZkZsOU45d9IBiwFBVV95cUxQWFJKbTM5RGRXemxjRHdxUzFMbm55WVh1M3daSFZSZWxVREsyQThiVDZsbG82Y3J6RDZfOFFjV3lwczRzeUlJRnZkQlF6bUQtMklwVEZoSUVTdmdlWkl1V1IxU0F1QVNlWFNhSmJLOW5FaTFjVVl0RTZydHliZU5lN1ZJcHpYcjFjLXpj?oc=5>

### Here's How Much Nvidia Stock Could Be Worth by the End of 2027, According to Wall Street Analysts
- Summary: Wall Street analysts project Nvidia stock value by 2027, suggesting potential upside.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQclQwcmQ2NUdOalZ6aktxNWdFeERLMkFRanFBWHFrR1lXbVhKdU1ZQmVKUXFhOG5XYVNMVGJha3p2MFlYMzhINEpkdmdHclBuT3o3U3AzcktZZGd5M2MwOGlqV19nTDMxXzJoMENIOGtmV3ZpS3VLb21DT2oyRXBjRjYzcHh1aDNRejdCVU5fc1gyUmZsTGlXdTdVR3FpSGE1WjU3YVJIVkx6QjBBS21qQVBHZTY?oc=5>

### TSMC’s November Revenue Surged Once Again. Is This a Signal to Buy Nvidia Stock?
- Summary: TSMC revenue growth may signal positive sentiment for Nvidia stock.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPcGlUWWxwQnNXckdELXhHNHZHWUFSaFVvZUIxYUp5bS1nZUNNYjBYSnNWT0s4MFFfSTJjTFRDb1ozN0tzMnZhdzZNRjlZS2R2OFNSSEY2VWgybWs2cGtFR1hvVHNneThfTFFCNlJTMGJLNmlFTHBLSFNNdU5RT2YxZUR1V0N1ODQwdzUtMlBZckNYRW1yMDZWbXpra3JVZUVjWUEyNmRkdTV2Zkk0d3VmbzVwcmFqeDNqckNBUzNn?oc=5>

### Could Your Nvidia Investment Double by the End of 2027? Here's What Wall Street Thinks.
- Summary: Wall Street forecasts Nvidia investment could double by 2027.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxQZXVzNno1MF81MUhQNnR2VVJpQWRPNXFVbFBQdWd3Y0FibXlidXFlTWFJTFlxSmZ0TlF1TWFxZ185ZV9IazdVVGsxVGRSdm5QcEgwd1dXNGVLbXNiZGk0bGlfbXdXX0lFS05xdU1OSjFRTDFBTWhXcGxGMC11YlhNVHdwclYyTjBScnp2ZU5FN21UaWtIOC1kMy1makdTWG9xYWxQSEpRZU1UNlJ0cmE2VGlQaG1TQ05SeV9jY1lDT3Y5ZjdXYXJv?oc=5>

### Prediction: A $5,000 Investment in Nvidia Now Will Be Worth This Much by the End of 2027
- Summary: Projected value of a $5,000 Nvidia investment by 2027.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxQck1pcm5obUI5bEY4TlBLTHJwZm5MN0gwMjQ5bFBmYkFwMl91WXpsZFJGOU45dktsc3hobVc3cF9GXy1TTjhnUDR2NDJsSE5FVmg5X2x3QlQ2Vm5VNlhqaFBSUEVNYW5tZ0lpbmtQUEt5WC0wUGJMdDkzRUtwMlVsRmFuMTRrZWRuOElHenBPeWp3M0VadTFvYlV1eFRsRW1rODNnYmNnTlNMN0xGeGR5dl9Ra0R6WEJNN1RSalJuUmdZeG5HQkp3S1hPNTY?oc=5>

## HEADWINDS

### Broadcom CEO Hock Tan Just Delivered Terrible News for Nvidia Stock Investors
- Summary: Broadcom CEO’s remarks negatively impact Nvidia investor sentiment.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNOFJ4c2ViZ2RqWlZsZEZJMnNLNVI4eVdfeW93blNYN2d1X2NoWlpua2t0Z2xXeVNiUWR0N1JDT0s0X3E1ZlBjcElGTXNNQ3NMcVVIcGxQNXRnYnNwVll0V0JTQU9ob2VSX0dib2tJZXVVOWdrOVcxbWw2c2NyVGhqcGZPYlF5MEUyT1VtMV9OdXNnS3BjRUtCVHpFaks1NERsa1BkN05qaHF6MHZtMEhzWldGSTlmU2NuUkNpVQ?oc=5>

### Lutnick Swore He Never Knew Trump Was Trading Nvidia Stock as Commerce Cleared Its China Chip Sales
- Summary: Political controversy involving Nvidia stock trading raises uncertainty.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxNZTRKME1MRVUyZGpnZkY3WWJ1NV9zNllJQ05XM2luTkNESDNTdDRwQnVHeFQzUEdVd0lFNVQ3NllfTnlyYklIUkF1V3ZCOUJVeVZDcWp1ekFjRzVzRkczNmNVYmlZQnRzdG9KUHIybDRMeTNqTXlKYThObDJiaWx0azNVRmpJVVY3LVROejMzSkR1ZG9FZEZ3U1ctSFdZYUVqTlE5aEJMT0ZhYmN2QnVSMEJnYzg2UE9NVVdNWnZmXzQ1VEZqZjNteW9tVlY3S29TcTEtWjcxTHRRQVU?oc=5>

### Jim Cramer Says ‘Get Out Of Nvidia, Get Out Of Micron’ — Picks Elon Musk’s SpaceX As Stock To Own For The Next 10 Years
- Summary: Cramer’s recommendation to sell Nvidia signals negative outlook.
- Date: 2026-12-17 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihgJBVV95cUxOTTdMalltU3Y4UjBEYXVpYk42YVlVZDFRS212aEctdFJLX2laVFdlSU1FU3dlUVNEYlNVV25yTEJZNVFHd2dITGd3RFZOVW9ldzJZOEFGZUhlOWd5dDlTSVp0M1ZyYkxjaDAwV0ZiWHVjZW1uYldKTlVkN0VpUlgtWGJVTzRxSlpRNW5Ub0h0NU5xZDQ3STdxVDNscm1DeVdwRlNmQmdaZk9QTFZrdmtYb2hKaEJhUXAzQmFuYWdzdjdoeWRaNjdOcTNJNmtacDJQbUpzU3BIM0VwcTIwOXFJdGUtbnFyTmxSYXp5ODFWWjh4N05CWjR0dkdtTnBtSVFqN2JsUFN3?oc=5>

### Not Jensen Huang. Not China. This Is the Biggest Risk for Nvidia Stock in 2027.
- Summary: Identifies a major risk to Nvidia stock in 2027.
- Date: 2026-12-18 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPRTRXeGlzc2k4OTdBVGRkUTA0Q3ZNZnhCbEdWSjV5eGZlRkU1T21YcmdkQ1RVczhpZGZ3SjYzQjhlTG1mZEFYMlVVUWFxcXpDRHFQcnBNelpWakU1aWg4U2hsODdrbE51ekVlSDJUZDBybkRGVm5UbjFHOFhxdExvcnRYYVk0bURLRDlNT050bW9JMkRMamVKSlczN2Q0N0tXeU84WVA4OEFyNGl4OWt4R1VmVURndkQ2dzVR?oc=5>

## CATALYSTS

### Nvidia Finally Filed Its 10-Q. Could It Kickstart a Rally to End 2026?
- Summary: Nvidia has filed its 10-Q, potentially influencing market sentiment and rally prospects for the remainder of 2026.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQOWtRWjZSOTdTbUJKWG01eFh3LWl4RXVjU25WVkt0VkFXMFA1b3NzWlNxalVISF9HN1pXMVpnM2o0Mjk2R1pKemR2U2N4SzR2a0tHMldfTTBCeGIxQnEtR1oxOXJhMlEyVnlkcEpMNWU4V1RRT1YycUJEU3RjWGdqSkZTcHZ6bmF4empueXFxV3VhS0U5U2FreUx3MkNkNnZMQlN3WHZfMFFoTW1vcEFEQjZMQXZiZEpn?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **14.80** | **12.74** | **13.78** | **103.20** | **3,389,279,961,088.00 USD** | **-18.58** |
| AMD | 109.58 | 12.30 | 74.89 | 44.70 | 848,783,867,904.00 USD | 155.07 |
| AVGO | 41.78 | 16.61 | 29.73 | 96.70 | 1,870,773,878,784.00 USD | 19.42 |
| INTC | N/A | 2.72 | 17.00 | 20.90 | 312,521,981,952.00 USD | 62.07 |

Peers fetched as_of: 2026-12-18; NVDA reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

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
- Filing date: 2026-12-09
- Revenue (latest available single quarter): 115,844,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- Net income (latest available single quarter): 65,287,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNZkRwcE5LRWRpRkdPYm5WaTB1eFpzbm5VTWljV0x1N29heVVTcnBxdm5leXFqbDI0eThkSkVJWnpEdnVQb1hPOGhycEtFTV9hYU5EVUJOdWhQZnRFeUlPM3VJTmFzTkw3aDJRVF9ObFhEdlhpMXJ1MXlUbFhrSFNqZHNTSEZFVXNyMENmb0h2TUgyeFloMGF4VHB1M0ZWWmE3WFpOa1cycnZqaG9PWDRtdVN0NkNTdWJkZmxJZVBpb3hxZw?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxONmJLemlPaE03SzVpaGVvSWNBaGZ3SDZ4MXZMa09fc2pjVW9FZ292WGl5aEZlQ3hQNHVOSTB6REdoNUl3MGIwMFNXN2diZG16eFM0WHdMV3ZMWGhMd3FydU9VWTJlR3VUTVA1SVhHSmVfOHRCYWJyRUloWHgwdE5ZSkQ1T0NhRk16RzgtZEJvNlhaZFpzYmlWM0RkcXZzOFE2N2dBb2xfSVQ?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxNbU5oM0ZBUzI2WVJDUGZPMlVzWm55RThqeU95WHNoSGtwc2dzdlA0NU9NaVRoS2h1U1ZoS3dhTnUwZkZURXV4NkxBSDg5TFUtUEROM19TUGZJRUJDcHlmWU9wU0VwTGt4NGsyajJ0RVQ3UVBhNDhsLTZFdXFIT3hQS2NZS1NjOGM?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxPakJJMWFuVDgzdHBSMTN2Z1Bxb2FsTHF6WmVTc0hYbkV6ekcyTXl4MEVsQVAzQU0xclR5S3JYRlJfeHNEQWFROFNoWmFaeElyRHptUEdFV3BPUVZuRi1XNU0tLVNVdFhHZHBlS0JGdkJRc25FQ1Z3R1AxeU5NWmpOVHlkVWhPSFdWc3pPdzBTbmxLYzJJMUd4eDk1ZDY1MlY0MkVOM0JkX3lOTGxhRUdxdmFGbTRlMHg1WnpCTTFybTZJd3ZKc0NlUV8tZk0?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNMW01WjRDNDVQZms5NUF0UjN4UFowWVJiV0lpeHEtVDMxNm9QTENaanV6NWd4cERXb1Y3SW9td3IzQ0trNjVoV0JCamY5TnN0MS1UU3NfSFVKbWVKWlJHOEZoZVhUTUdHdFJrSVQwRThacnlqUTctMFBMX0V1RUdwX09OQXNiNERkaFdkUU4tRHEyd3diRGVBeVRJdXgtUQ?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPM1dZOF92TTJWQ1ZmdzdDcFQ5akFNOTFIVHZOSmhyeHhzZkVsbmdrZDFmM0tEWC1XOVlvcU5rLU9Od0QtUk5NejNJVTI0TDd5MWVta2c1SjFIazRHZFZxZzFwVkRzXzM5VTZZRng3NUJEZ0ZsT0ViOTRNLWJ1dlNFOFY2ZC1uejZieV9rQmFvRFl5TmV0akR2emVFQnpBTmNvaUxIdGJXZmRLUQ?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNWHM1YU85TjJVdk02cnZyQllLbjZuV2g2R05kaE56YjVVaXRwVGhtZVEwc0dDblYzQnpraTgyWEVkczBWazdQVEZ0ZTRTc2RhMzRkS0xESDhRcVc0d3FQdlZYcWUtNWpDTEhod2RvNUFEbjFfWGNvd3haa3JpQ1RfVUVoVFljcWhWZjNKTlc1M3VIN3JTbnFYS0x5TmstOXVYYzhRN3p6NUhpMUluZXI2bzhpbw?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxQY1VTd3dxd3ZWMUNjZFNuT1I5N0NZY3NTZW0xVlRMa25wS1BGb29ydW9vWUloT0RYT2JRd2I0eDNjdVItVm9Pajg2b1dqWmstRzBZdGd0RzM5YTk3Zm9XSWE5RDRrUW8wOXZhb2FINVBVNnBRcnk0QkN2MzhtZWxYZkZsOU45d9IBiwFBVV95cUxQWFJKbTM5RGRXemxjRHdxUzFMbm55WVh1M3daSFZSZWxVREsyQThiVDZsbG82Y3J6RDZfOFFjV3lwczRzeUlJRnZkQlF6bUQtMklwVEZoSUVTdmdlWkl1V1IxU0F1QVNlWFNhSmJLOW5FaTFjVVl0RTZydHliZU5lN1ZJcHpYcjFjLXpj?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQclQwcmQ2NUdOalZ6aktxNWdFeERLMkFRanFBWHFrR1lXbVhKdU1ZQmVKUXFhOG5XYVNMVGJha3p2MFlYMzhINEpkdmdHclBuT3o3U3AzcktZZGd5M2MwOGlqV19nTDMxXzJoMENIOGtmV3ZpS3VLb21DT2oyRXBjRjYzcHh1aDNRejdCVU5fc1gyUmZsTGlXdTdVR3FpSGE1WjU3YVJIVkx6QjBBS21qQVBHZTY?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPcGlUWWxwQnNXckdELXhHNHZHWUFSaFVvZUIxYUp5bS1nZUNNYjBYSnNWT0s4MFFfSTJjTFRDb1ozN0tzMnZhdzZNRjlZS2R2OFNSSEY2VWgybWs2cGtFR1hvVHNneThfTFFCNlJTMGJLNmlFTHBLSFNNdU5RT2YxZUR1V0N1ODQwdzUtMlBZckNYRW1yMDZWbXpra3JVZUVjWUEyNmRkdTV2Zkk0d3VmbzVwcmFqeDNqckNBUzNn?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxQZXVzNno1MF81MUhQNnR2VVJpQWRPNXFVbFBQdWd3Y0FibXlidXFlTWFJTFlxSmZ0TlF1TWFxZ185ZV9IazdVVGsxVGRSdm5QcEgwd1dXNGVLbXNiZGk0bGlfbXdXX0lFS05xdU1OSjFRTDFBTWhXcGxGMC11YlhNVHdwclYyTjBScnp2ZU5FN21UaWtIOC1kMy1makdTWG9xYWxQSEpRZU1UNlJ0cmE2VGlQaG1TQ05SeV9jY1lDT3Y5ZjdXYXJv?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxQck1pcm5obUI5bEY4TlBLTHJwZm5MN0gwMjQ5bFBmYkFwMl91WXpsZFJGOU45dktsc3hobVc3cF9GXy1TTjhnUDR2NDJsSE5FVmg5X2x3QlQ2Vm5VNlhqaFBSUEVNYW5tZ0lpbmtQUEt5WC0wUGJMdDkzRUtwMlVsRmFuMTRrZWRuOElHenBPeWp3M0VadTFvYlV1eFRsRW1rODNnYmNnTlNMN0xGeGR5dl9Ra0R6WEJNN1RSalJuUmdZeG5HQkp3S1hPNTY?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNOFJ4c2ViZ2RqWlZsZEZJMnNLNVI4eVdfeW93blNYN2d1X2NoWlpua2t0Z2xXeVNiUWR0N1JDT0s0X3E1ZlBjcElGTXNNQ3NMcVVIcGxQNXRnYnNwVll0V0JTQU9ob2VSX0dib2tJZXVVOWdrOVcxbWw2c2NyVGhqcGZPYlF5MEUyT1VtMV9OdXNnS3BjRUtCVHpFaks1NERsa1BkN05qaHF6MHZtMEhzWldGSTlmU2NuUkNpVQ?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxNZTRKME1MRVUyZGpnZkY3WWJ1NV9zNllJQ05XM2luTkNESDNTdDRwQnVHeFQzUEdVd0lFNVQ3NllfTnlyYklIUkF1V3ZCOUJVeVZDcWp1ekFjRzVzRkczNmNVYmlZQnRzdG9KUHIybDRMeTNqTXlKYThObDJiaWx0azNVRmpJVVY3LVROejMzSkR1ZG9FZEZ3U1ctSFdZYUVqTlE5aEJMT0ZhYmN2QnVSMEJnYzg2UE9NVVdNWnZmXzQ1VEZqZjNteW9tVlY3S29TcTEtWjcxTHRRQVU?oc=5
- https://news.google.com/rss/articles/CBMihgJBVV95cUxOTTdMalltU3Y4UjBEYXVpYk42YVlVZDFRS212aEctdFJLX2laVFdlSU1FU3dlUVNEYlNVV25yTEJZNVFHd2dITGd3RFZOVW9ldzJZOEFGZUhlOWd5dDlTSVp0M1ZyYkxjaDAwV0ZiWHVjZW1uYldKTlVkN0VpUlgtWGJVTzRxSlpRNW5Ub0h0NU5xZDQ3STdxVDNscm1DeVdwRlNmQmdaZk9QTFZrdmtYb2hKaEJhUXAzQmFuYWdzdjdoeWRaNjdOcTNJNmtacDJQbUpzU3BIM0VwcTIwOXFJdGUtbnFyTmxSYXp5ODFWWjh4N05CWjR0dkdtTnBtSVFqN2JsUFN3?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPRTRXeGlzc2k4OTdBVGRkUTA0Q3ZNZnhCbEdWSjV5eGZlRkU1T21YcmdkQ1RVczhpZGZ3SjYzQjhlTG1mZEFYMlVVUWFxcXpDRHFQcnBNelpWakU1aWg4U2hsODdrbE51ekVlSDJUZDBybkRGVm5UbjFHOFhxdExvcnRYYVk0bURLRDlNT050bW9JMkRMamVKSlczN2Q0N0tXeU84WVA4OEFyNGl4OWt4R1VmVURndkQ2dzVR?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQOWtRWjZSOTdTbUJKWG01eFh3LWl4RXVjU25WVkt0VkFXMFA1b3NzWlNxalVISF9HN1pXMVpnM2o0Mjk2R1pKemR2U2N4SzR2a0tHMldfTTBCeGIxQnEtR1oxOXJhMlEyVnlkcEpMNWU4V1RRT1YycUJEU3RjWGdqSkZTcHZ6bmF4empueXFxV3VhS0U5U2FreUx3MkNkNnZMQlN3WHZfMFFoTW1vcEFEQjZMQXZiZEpn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
