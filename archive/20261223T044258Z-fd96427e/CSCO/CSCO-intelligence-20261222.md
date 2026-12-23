# CSCO Intelligence Report

- ticker: **CSCO**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/CSCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CSCO/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T05:04:43.737583+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 1, 'ai': 15, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/CSCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 13 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 17.39%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 131.5000 |
| Return 1D (%) | 0.4047 |
| Return 1W (%) | 10.4949 |
| Return 1M (%) | 45.0794 |
| Return YTD (%) | 73.8732 |
| Return 1Y (%) | 70.7913 |
| Annualized volatility (%) | 39.9663 |
| Beta vs SPY | 1.3038 |
| Max drawdown (%) | -29.7448 |
| Sharpe (rf=0) | 1.5608 |
| Downside deviation (rf=0, %) | 26.6762 |
| Sortino (rf=0) | 2.3384 |
| Historical VaR 95% (1D, %) | 3.4828 |
| Historical ES 95% (1D, %) | 5.6537 |
| Correlation vs SPY | 0.5171 |
| Tracking error vs SPY (%) | 34.5445 |
| P/E (trailing) | 34.74 |
| P/B | 9.96 |
| EV/EBITDA | 25.63 |
| Revenue growth (%) | 24.40 |
| Forward P/E (estimate) | 21.59 |
| Gross margin (%) | 64.07 |
| Operating margin (%) | 27.17 |
| Return on equity (%) | 30.38 |
| Free cash flow yield (%) | 2.02 |
| MA50 | 106.6450 |
| Close vs MA50 (%) | 23.3063 |
| MA200 | 105.3559 |
| Close vs MA200 (%) | 24.8151 |
| RSI (14, Wilder) | 76.3936 |
| MACD (12,26) | 6.9468 |
| MACD signal (9) | 4.6604 |
| MACD histogram | 2.2864 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CSCO': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 131.5000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.4047 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 10.4949 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 45.0794 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 73.8732 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 70.7913 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 39.9663 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.6762 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.3384 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.4828 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.6537 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5171 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.5445 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3038 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -29.7448 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.5608 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.5924 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 64.0740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 27.1720 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 30.3800 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.0216 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.7394 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 76.3936 -> Overbought momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.2864 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 23.3063 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 24.8151 -> Clearly above the moving-average trend level.

## TAILWINDS

### Strength Seen in Cisco (CSCO): Can Its 4.2% Jump Turn into More Strength?
- Summary: Cisco’s shares surged 4.2%, suggesting potential continued strength in its stock performance.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOdkdPYTVlYVc4V1YxQUhZckNFQzZUNkNQMUxta2lOemVIY1c3SDV5VmQ2MjhZbU9jdVIzWi0ycWM5Ty1JMGlrMFFuZGNGcEVWbDdreGFWQnA4WjJYMmdoRExRdHF5dzFKb1RvRnVYSFBzV19acDc4WDltNDVud1ctTVNzcWtNOEF2UkVKNTFORjZ0Vmc3YlE?oc=5>

### Cisco: Priced For A Quantum Refresh Before The Orders Show Up (NASDAQ:CSCO)
- Summary: Cisco is pricing a quantum refresh ahead of order confirmations, signaling anticipated product demand and revenue growth.
- Date: 2026-12-18 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNdFo2aURSWmZEeXlIbEVBWEhVUEt0OXBGVUl1NjRWZnV6Vi1YR1BIdHFKV1dRenlTcHY2ZnRieUZpUVg0aXRvUHBEcjV6YXYycnpLWU1RMFlYMmdwcE5pc3NhWHR6cUxBSjNiOFJJM1BQdWFSS25jVEthVUhCaDhHMVRGNkJiQ3JXUmpueFExYzREcFFoV0k5OTJTVWNXV3lrNGRR?oc=5>

### Cisco Systems likely to keep benefiting from campus refresh, Morgan Stanley says (CSCO)
- Summary: Morgan Stanley predicts Cisco will continue to benefit from campus refresh initiatives, indicating sustained positive performance.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNUUhHM1RqS0VZRmJuRTNaLWl6blNlMU5oYkhNZmZTQ215NTE3aUdrMks0Nnk0VXVlbUpxLVF3QXVIZEkzaEptRGhTVDI3X1IxRGhHSDY0RlluZkJfSElTZ1pxUUFvYmVpOWlmaE5hTk5Pc0dsd0pyOHdVZ0JPMHpoNGd1WGQ0SXMzbzk0TmVCSzRiZjRGaFl6VzgtRVNfVUxLMGE2a2FtUE1odzU1MjVNc3hNcWhIeElz?oc=5>

### Jim Cramer’s Cheaper Way to Play the Cybersecurity Boom: Cisco and Arista Stock
- Summary: Analyst Jim Cramer highlights Cisco’s growth potential in cybersecurity, suggesting a positive outlook for investors.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNVDN6V2lCdkwxSXR0WlF0ZjJxMlBkQktyMy1CdmstRW9nRVZNcW1ua0tieDNDd0lXaUU4Y1dSaWJlZHg0OEZVQnFmcjV5aTRpcElEX1JnTjRuTnExczlfWlhSTTdSaERsczN1NlZWelpvcmZiSWN5Rm15NGlaSUFZcVVLbjNoUHBOQ0lKVzExZUlYdkdEVGZaV1NJVnJROEZrUFZhRlNsZTBZNnU5cm1fUkdZZVdxU05zYXdOc1J3?oc=5>

### The AI Boom Could Put Cisco Back in the Spotlight
- Summary: Highlights potential growth from AI adoption, suggesting increased demand for Cisco’s networking solutions.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQd0JGUlhLeGZzc1FzSE1FU0h0MnpwS0xmbnpfN1B4X0duUXpvR0FOYzdyQXhub3hJenUxeFlfbEZpb1NwVlZEc0thbF9Vd2pIMEQ1T25zZUJCemZMaURWUk10RWhDYlh0UVFtSXNLWUVBeWdmYTgtVllJWVJEbXpnS1Z1SWthX3BvbDNWY1VkQnB5UTJweVlNdg?oc=5>

### Cisco Systems, Inc. (CSCO) Stock forecasts
- Summary: Analyst forecasts indicate bullish outlook for Cisco’s stock performance.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPMmY5RG9QZlNLYUE3OUtiQjl5Y1Q4bjZIRVdwMzVOYUlleFRNWDl6b3BvejRvUzd6X2poa1hfQU5oUGp1dHZ0bWJmVHhSaTA4VWdSX202VjZTcGVDQ05MRWd3alFyWUdrZF92dk1qT3paMlQxaDZEbkFTYTFJX25ndGVGaURKQ2xIdmlKSDBoMDRMSUk?oc=5>

### Jim Cramer Sees More Upside In CSCO, ANET Stocks After More Than 70% Rally This Year — Why This Strategist Is Buying Cisco For 2027
- Summary: Cramer predicts long‑term upside for Cisco, recommending purchase for 2027.
- Date: 2026-12-22 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxPMXE4WkFxNlNBV1VuZmU3QVRKYXB1SS1zS1I3bTFkT1dpb2FCOWU1MnJocDNBeFpWdXg5YTR0SnpFNmRBbERsT0xHWUdrMkN1WVFzN3pnckNPcFl5N0sxRHZ2R1N3X0ZlWThTdUE0T3hjMW9YVmE2QzJCcUxsdnp6Z2RRdWpUTUZGNmZoYURaOVlMVUhCdlRkOHpQRTcwYUh3WW5GYnZsUVhMWVY1T2djWFNOT3lkQnAyOGo0RmNVQUt4Y0p2SzRXMEdFUndOREdVQTJodEdCc3N0XzRVSFdz?oc=5>

### Did AI Infrastructure Orders Just Shift Cisco (CSCO) Investment Narrative?
- Summary: Examines shift in investment focus toward AI infrastructure orders for Cisco.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNNnZBTHZlTmNmWkVWZXYwVkZ5aGJTUjdEck9sSVRRQmpXanhINDhObDNRTnN3NEMzWEUzVGRfOFN5SEk2LXJmRUZldnlVamNCQWc1cElIMm1OWXpJcThoOFk4VG0wcGxEUHVyeUxMdjFER3ZLcVMwYWpQeHBQbjZCR3VhNmNzSWFlSG1NMGFMdFB4UmJJUmFwOXZyR1A3RkIwMUV3NlV6RDZ5ZGQ3Yi1aaUlkdWstaUdkOWZ2bmdaNk1GTUoxQ2U00gHMAUFVX3lxTE9vLTZCb3YtTnJPNFNodGpOd0t6NS0tYnpkTmxyQWNjYXVOUml4UWVDUGlSWjFkeFY3MEk1eUp6NHI0Z2tRRWk0ckVIWWxUMlkyRHhIYVZkWklTVVBUR3U5a3V5YlY1MVAxQ0JuQ042Ni1hd0Y3aTNJbU5NeUhKMFlmRVBjX0xuT18wMVE3Uk81eDZKOUFhREM5cEc1YURuY25rTHo0WHVQbEIyZGctQi1nalJPNWswaXNQbXBJYjVWSzRROGRsVFRTTWFCcg?oc=5>

### Top 3 Tech Stocks That May Fall Off A Cliff This Quarter - Cisco Systems (NASDAQ:CSCO), BlackBerry (NYSE
- Summary: Lists Cisco among tech stocks potentially declining this quarter.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNTl82Q0VIWXJTQUZxbmJGaVhuNFAzSHhobktZbGJwZkZ2SWF0bzZuTWk4RDNoLUhzbmduWVlxeU1GMGE5U1djdDBpbUxGdlpVOUo5Q0F4SkdFaXBwbnVuUURDRllPYkVoQlFjTnF6WHRUd3NFOExZVW9KSmhsTDJMeDlGcUhrTS00V3hPM2h0UGZ0Y0VXSW0zd1BZcjhRdlNsT0h6cHJXN3ptcHBQTWFPY3F1ZVI3TVJpRXkwVU9zRTdTdw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Cisco Stock Is Up 70% in 2026 and Just Passed Its Average Price Target
- Summary: Cisco Stock Is Up 70% in 2026 and Just Passed Its Average Price Target
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxPYUxMUnFZWDU2d2lETFFpQldpZkozSjUwak5YbUhjdmE4TlJWLVlMa2owMXhzRnE3dE5icHdpd0NMYkd2SkNJMEJNeUdTaDhfUHVVdTc0MkhWUnI3WmFJdjJFWTdORmp2YmpzdTktbWdVd0otaWhpT0l5OHpyU0RqdDRXWFhtY3FiYjl5eVQ2bHR0dUxhYWVySjdCa0xOVjVKMV82NHEtSjUtVG9NYlN0MmRqRQ?oc=5>

### Cisco Systems (CSCO) Files Shelf Registration, Is The Stock Still Cheap?
- Summary: Cisco files a shelf registration, indicating potential future offerings and signaling confidence in its capital structure.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNaDJ0X3pCcnBlY0pkVWo1TkhpWFR6bnk2QnhyM1hPa1BFeEJTQ2YwaDVyZDZqd1o1YnhYTktuN09uVEhENHptcHNYRFRUQ0JCVWhkQzVUdGVvcHNXY0M3YW5FcEdFQWM0eDlTVTRFczFDVXZUM0dYbU4wN3JFalJrLVNnMVpaR3VCZjZQTEhVRjBuUi1KdGVuemhRSQ?oc=5>

### Cisco: Accelerating Growth Comes At A Price (NASDAQ:CSCO)
- Summary: Cisco reports growth but at higher costs, indicating potential earnings impact.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOaWdCbno5R0xfT3Frc0NtS3VCcnNLaExBZ2hOckZtZW5QVWlSNXJFNVpWaWFwdXdHaWhMNWVHR2lIMk5Oa2IxYWJBWmlraE5QbEdKQmk5Z2hTTmU2N0U3c3pVeXdmOUZjS1liNnRNU2JxcGEtOC14clJPOEZ5VkZUTEtJOGlrdlRreHhr?oc=5>

### Cisco Beat Its Dot-com Bubble High in 2026. Here's Why the Stock Is Still a Buying Opportunity.
- Summary: Cisco outperforms 2000 peak, offering continued upside potential for investors.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPbWxBeXJWX18xejEwWEtDcml6UkZtb3p1ZHk4OHJnMzJnZUVLSTdfb2VpU245enFOaDYtYjhnd2hCUTVtdzNyMkZibDJ0OHB2WEpXdHpJQ0VHQWZBTExCV3BjcWFOM0tJM2JQYzg5bWF6QUpvVlhHRzFwc2hzTGJVVVJjbXV2Skc4ZGxxdWkxRGxabzN5NmNUYTFQUS1BVlpoV2JCdTZWQXJFUXF4VFZaUWxB?oc=5>

### Cisco Stock Touched New 52-Week High Amid AI Hardware Rotations and Breaches
- Summary: Cisco shares hit a 52-week high, driven by AI hardware demand and recent security incidents.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxNYlYwLU9mdlBpOF9lZ2MyS0NrRHlpVFM5SnVJXzBUSEZlUTVXYndtZzB5TUphUU8wemhKUzkyMl9IVkFvbWRaM1FZbEI2LWF2a0QxTllINERaNWw1TW15R0V1MElzLVRVem83YlowejdHOU1weGtDSFhuQ2VuWi1yVmNmVUNhRGp6YUxyQ1l3SEhldUhYbHRCVWJSelV0M3hYeXJrbXVFVERNV3I5Sm9YUkY1SVdqNzhRSm9uSGdZZTZ6V3poMmluRkNEVUdPd1ZRTHkw?oc=5>

### “Without the Network, Your GPUs Are Useless”: Cisco Is Up 11% in a Week to a New 52-Week High
- Summary: Cisco shares surged 11% to a new 52‑week high, reflecting strong market confidence.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNU0tWa2pDZ25rYTNySGd1UHZYRFVxSHpCQU5PUTlLUjlLMXhnanB2d2V2UEd6YTg2NU5BbkppN2tZRFlnb05WWFpSQzdXZ2xRa0hwTGhkSFFxT0Z0dlp6RFF4WXFKUzNkQWsyLTR4M3llODVVOF80TFlXMU13Rlc1SE9SWjJmRGRnRFkzejRSdVVCcklsbERZRDg0NlJ1WnkwaEdsYWRaX2lIUGl2TVc4N05rS2s?oc=5>

## RISKS

### CSCO is Overvalued at 20.79X P/E: Should You Still Buy the Stock?
- Summary: Analyst flags Cisco’s valuation at 20.79X P/E as potentially overvalued, suggesting caution for investors.
- Date: 2026-12-15 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxOODlfd2FIaUZxaWpOWlk0WGo2Sl85MTVVQ0JLNHpwYnJLSFUzR3piZUM3a2w4aF92M0U4empTMk1pU1ppRGRPVUE4dENBZVVDNFUwNUdEcDdYUElsbVZPMmJhalM0eERZMHBPWHFUNFQzNWJPSmMtUDBzZGpSak9uZlJxUmhjNzBxcDRFcHhvem1QZFBocUdkNjdtQnVtT1NHdmxQdEt5c1NELVNBMFFobE5MRFlQbUVvUVdj?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CSCO** | **34.74** | **9.96** | **25.63** | **24.40** | **514,962,554,880.00 USD** | **70.79** |
| ANET | 58.93 | 17.38 | 51.20 | 58.50 | 285,907,943,424.00 USD | 75.92 |
| FFIV | 34.59 | 6.31 | 26.02 | 13.30 | 25,330,296,832.00 USD | 76.54 |
| HPE | 15.81 | 2.32 | 9.11 | 50.30 | 63,747,883,008.00 USD | 101.46 |

Peers fetched as_of: 2026-12-22; CSCO reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-17
- Revenue (latest available single quarter): 12,844,000,000.00 USD; period 2018-04-29/2018-07-28; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 4,552,000,000.00 USD; period 2026-07-26/2026-10-24; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/858877/000085887726000185/csco-20261024.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilgFBVV95cUxOdkdPYTVlYVc4V1YxQUhZckNFQzZUNkNQMUxta2lOemVIY1c3SDV5VmQ2MjhZbU9jdVIzWi0ycWM5Ty1JMGlrMFFuZGNGcEVWbDdreGFWQnA4WjJYMmdoRExRdHF5dzFKb1RvRnVYSFBzV19acDc4WDltNDVud1ctTVNzcWtNOEF2UkVKNTFORjZ0Vmc3YlE?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNdFo2aURSWmZEeXlIbEVBWEhVUEt0OXBGVUl1NjRWZnV6Vi1YR1BIdHFKV1dRenlTcHY2ZnRieUZpUVg0aXRvUHBEcjV6YXYycnpLWU1RMFlYMmdwcE5pc3NhWHR6cUxBSjNiOFJJM1BQdWFSS25jVEthVUhCaDhHMVRGNkJiQ3JXUmpueFExYzREcFFoV0k5OTJTVWNXV3lrNGRR?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNUUhHM1RqS0VZRmJuRTNaLWl6blNlMU5oYkhNZmZTQ215NTE3aUdrMks0Nnk0VXVlbUpxLVF3QXVIZEkzaEptRGhTVDI3X1IxRGhHSDY0RlluZkJfSElTZ1pxUUFvYmVpOWlmaE5hTk5Pc0dsd0pyOHdVZ0JPMHpoNGd1WGQ0SXMzbzk0TmVCSzRiZjRGaFl6VzgtRVNfVUxLMGE2a2FtUE1odzU1MjVNc3hNcWhIeElz?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNVDN6V2lCdkwxSXR0WlF0ZjJxMlBkQktyMy1CdmstRW9nRVZNcW1ua0tieDNDd0lXaUU4Y1dSaWJlZHg0OEZVQnFmcjV5aTRpcElEX1JnTjRuTnExczlfWlhSTTdSaERsczN1NlZWelpvcmZiSWN5Rm15NGlaSUFZcVVLbjNoUHBOQ0lKVzExZUlYdkdEVGZaV1NJVnJROEZrUFZhRlNsZTBZNnU5cm1fUkdZZVdxU05zYXdOc1J3?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQd0JGUlhLeGZzc1FzSE1FU0h0MnpwS0xmbnpfN1B4X0duUXpvR0FOYzdyQXhub3hJenUxeFlfbEZpb1NwVlZEc0thbF9Vd2pIMEQ1T25zZUJCemZMaURWUk10RWhDYlh0UVFtSXNLWUVBeWdmYTgtVllJWVJEbXpnS1Z1SWthX3BvbDNWY1VkQnB5UTJweVlNdg?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPMmY5RG9QZlNLYUE3OUtiQjl5Y1Q4bjZIRVdwMzVOYUlleFRNWDl6b3BvejRvUzd6X2poa1hfQU5oUGp1dHZ0bWJmVHhSaTA4VWdSX202VjZTcGVDQ05MRWd3alFyWUdrZF92dk1qT3paMlQxaDZEbkFTYTFJX25ndGVGaURKQ2xIdmlKSDBoMDRMSUk?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxPMXE4WkFxNlNBV1VuZmU3QVRKYXB1SS1zS1I3bTFkT1dpb2FCOWU1MnJocDNBeFpWdXg5YTR0SnpFNmRBbERsT0xHWUdrMkN1WVFzN3pnckNPcFl5N0sxRHZ2R1N3X0ZlWThTdUE0T3hjMW9YVmE2QzJCcUxsdnp6Z2RRdWpUTUZGNmZoYURaOVlMVUhCdlRkOHpQRTcwYUh3WW5GYnZsUVhMWVY1T2djWFNOT3lkQnAyOGo0RmNVQUt4Y0p2SzRXMEdFUndOREdVQTJodEdCc3N0XzRVSFdz?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNNnZBTHZlTmNmWkVWZXYwVkZ5aGJTUjdEck9sSVRRQmpXanhINDhObDNRTnN3NEMzWEUzVGRfOFN5SEk2LXJmRUZldnlVamNCQWc1cElIMm1OWXpJcThoOFk4VG0wcGxEUHVyeUxMdjFER3ZLcVMwYWpQeHBQbjZCR3VhNmNzSWFlSG1NMGFMdFB4UmJJUmFwOXZyR1A3RkIwMUV3NlV6RDZ5ZGQ3Yi1aaUlkdWstaUdkOWZ2bmdaNk1GTUoxQ2U00gHMAUFVX3lxTE9vLTZCb3YtTnJPNFNodGpOd0t6NS0tYnpkTmxyQWNjYXVOUml4UWVDUGlSWjFkeFY3MEk1eUp6NHI0Z2tRRWk0ckVIWWxUMlkyRHhIYVZkWklTVVBUR3U5a3V5YlY1MVAxQ0JuQ042Ni1hd0Y3aTNJbU5NeUhKMFlmRVBjX0xuT18wMVE3Uk81eDZKOUFhREM5cEc1YURuY25rTHo0WHVQbEIyZGctQi1nalJPNWswaXNQbXBJYjVWSzRROGRsVFRTTWFCcg?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNTl82Q0VIWXJTQUZxbmJGaVhuNFAzSHhobktZbGJwZkZ2SWF0bzZuTWk4RDNoLUhzbmduWVlxeU1GMGE5U1djdDBpbUxGdlpVOUo5Q0F4SkdFaXBwbnVuUURDRllPYkVoQlFjTnF6WHRUd3NFOExZVW9KSmhsTDJMeDlGcUhrTS00V3hPM2h0UGZ0Y0VXSW0zd1BZcjhRdlNsT0h6cHJXN3ptcHBQTWFPY3F1ZVI3TVJpRXkwVU9zRTdTdw?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPYUxMUnFZWDU2d2lETFFpQldpZkozSjUwak5YbUhjdmE4TlJWLVlMa2owMXhzRnE3dE5icHdpd0NMYkd2SkNJMEJNeUdTaDhfUHVVdTc0MkhWUnI3WmFJdjJFWTdORmp2YmpzdTktbWdVd0otaWhpT0l5OHpyU0RqdDRXWFhtY3FiYjl5eVQ2bHR0dUxhYWVySjdCa0xOVjVKMV82NHEtSjUtVG9NYlN0MmRqRQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNaDJ0X3pCcnBlY0pkVWo1TkhpWFR6bnk2QnhyM1hPa1BFeEJTQ2YwaDVyZDZqd1o1YnhYTktuN09uVEhENHptcHNYRFRUQ0JCVWhkQzVUdGVvcHNXY0M3YW5FcEdFQWM0eDlTVTRFczFDVXZUM0dYbU4wN3JFalJrLVNnMVpaR3VCZjZQTEhVRjBuUi1KdGVuemhRSQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOaWdCbno5R0xfT3Frc0NtS3VCcnNLaExBZ2hOckZtZW5QVWlSNXJFNVpWaWFwdXdHaWhMNWVHR2lIMk5Oa2IxYWJBWmlraE5QbEdKQmk5Z2hTTmU2N0U3c3pVeXdmOUZjS1liNnRNU2JxcGEtOC14clJPOEZ5VkZUTEtJOGlrdlRreHhr?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPbWxBeXJWX18xejEwWEtDcml6UkZtb3p1ZHk4OHJnMzJnZUVLSTdfb2VpU245enFOaDYtYjhnd2hCUTVtdzNyMkZibDJ0OHB2WEpXdHpJQ0VHQWZBTExCV3BjcWFOM0tJM2JQYzg5bWF6QUpvVlhHRzFwc2hzTGJVVVJjbXV2Skc4ZGxxdWkxRGxabzN5NmNUYTFQUS1BVlpoV2JCdTZWQXJFUXF4VFZaUWxB?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxNYlYwLU9mdlBpOF9lZ2MyS0NrRHlpVFM5SnVJXzBUSEZlUTVXYndtZzB5TUphUU8wemhKUzkyMl9IVkFvbWRaM1FZbEI2LWF2a0QxTllINERaNWw1TW15R0V1MElzLVRVem83YlowejdHOU1weGtDSFhuQ2VuWi1yVmNmVUNhRGp6YUxyQ1l3SEhldUhYbHRCVWJSelV0M3hYeXJrbXVFVERNV3I5Sm9YUkY1SVdqNzhRSm9uSGdZZTZ6V3poMmluRkNEVUdPd1ZRTHkw?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxNNzlvSDl2SjhZeW0zNU80djdHQzZZNElDeGRDbkRnakMzd3VhX1NmS2ZTbHZ5NnhNTEdvSTZINnAwT3gwMnM1M1J1ekF6RWNNd3hoY1VkNUJlUTJydHhla196UmR2aVM1ZV8wRkVqRXIyM09OVUFpVDF4bWd2NFJ3T1ZBLWpqRDk4WFBvZFRWdW9UWVpZMzA5dWJrOXJ1MlpmZHFZLTZ6UXZGLXZxOVVMOXVGQXpRWEpKQ1lZSlF6V0JpTG40RVVJSlpEUDkwN0F3?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNU0tWa2pDZ25rYTNySGd1UHZYRFVxSHpCQU5PUTlLUjlLMXhnanB2d2V2UEd6YTg2NU5BbkppN2tZRFlnb05WWFpSQzdXZ2xRa0hwTGhkSFFxT0Z0dlp6RFF4WXFKUzNkQWsyLTR4M3llODVVOF80TFlXMU13Rlc1SE9SWjJmRGRnRFkzejRSdVVCcklsbERZRDg0NlJ1WnkwaEdsYWRaX2lIUGl2TVc4N05rS2s?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxOODlfd2FIaUZxaWpOWlk0WGo2Sl85MTVVQ0JLNHpwYnJLSFUzR3piZUM3a2w4aF92M0U4empTMk1pU1ppRGRPVUE4dENBZVVDNFUwNUdEcDdYUElsbVZPMmJhalM0eERZMHBPWHFUNFQzNWJPSmMtUDBzZGpSak9uZlJxUmhjNzBxcDRFcHhvem1QZFBocUdkNjdtQnVtT1NHdmxQdEt5c1NELVNBMFFobE5MRFlQbUVvUVdj?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
