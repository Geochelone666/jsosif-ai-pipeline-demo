# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T06:02:12.411780+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 2, 'ai': 16, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 10 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 31.82%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 484.1300 |
| Return 1D (%) | 0.6298 |
| Return 1W (%) | -4.1213 |
| Return 1M (%) | 14.0364 |
| Return YTD (%) | 126.0600 |
| Return 1Y (%) | 125.1872 |
| Annualized volatility (%) | 78.5223 |
| Beta vs SPY | 3.2575 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.4316 |
| Downside deviation (rf=0, %) | 51.5584 |
| Sortino (rf=0) | 2.1803 |
| Historical VaR 95% (1D, %) | 7.4066 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6589 |
| Tracking error vs SPY (%) | 69.0986 |
| P/E (trailing) | 103.45 |
| P/B | 11.61 |
| EV/EBITDA | 70.67 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 27.44 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 0.92 |
| MA50 | 483.8824 |
| Close vs MA50 (%) | 0.0512 |
| MA200 | 459.5099 |
| Close vs MA200 (%) | 5.3579 |
| RSI (14, Wilder) | 52.4801 |
| MACD (12,26) | 2.3640 |
| MACD signal (9) | -5.5200 |
| MACD histogram | 7.8840 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 484.1300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.6298 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.1213 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 14.0364 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 126.0600 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 125.1872 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 78.5223 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.5584 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.1803 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.4066 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6589 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 69.0986 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2575 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.4316 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 27.4440 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9182 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 103.4466 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.4801 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 7.8840 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.0512 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 5.3579 -> Clearly above the moving-average trend level.

## TAILWINDS

### Advanced Micro Devices (AMD), Why Is Fresh Attention Building Around It?
- Summary: Explores growing investor interest in AMD, highlighting factors driving renewed focus.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQVUY2SVVkWV84Z1Z1MWNDcHhqb0YtaEpUNm9KbG43WUUyc1lkZGZYZldrMjJmUGtMblFWMWZRS0VZOU5vc0gxek1seXRsdDVuZ09KU3FrMHZybURyVE12NmR3QzEzbXVkM1JQN0tTWTNGaG5XQUd1VS1nenptYnpTLTdqaFg4MF80QkJkOTJDYjlLZ2hrTVRyb1ZUSQ?oc=5>

### Advanced Micro Devices (AMD) Positioned to Benefit from Expanding GPU Opportunities
- Summary: AMD stands to gain from growing GPU demand, potentially boosting revenue and market share.
- Date: 2026-12-25 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNdmtpa2U5V3VTNmd0UWxRVEFtZVcxVHE2b2ZwdndDaVExX2JrNjNqZUVYUlFmSnhCa19JdlBsd3htYlJHdW8xS3J0OXUtWjNMS3hQQXRxOHVWVzd0Z2NpTmNTYmdxbEpzS2RQTWxNQ0VoZG9ZY1hBcF9tSExrS0hqRks0NV9EMXJyVXJmeHNuMmFJZU54YUJqNHJ0N0dhYW8?oc=5>

### AMD vs. Nvidia: 1 Metric Shows the Better Buy for 2027
- Summary: Compares AMD and Nvidia, suggesting AMD may be a better long-term investment.
- Date: 2026-12-25 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPY1A1NGN5Y0xtRWZlckt4b2RZVVcxdHdiUzNsdVRfVXRfVXZydnhDRTQ1dlFjUUJzWklwRGpxWGVUNmhnTDNJYW5ZVGZwRGF3d2NldVdPcFdSSl9OWWJDd3BiSGJVWW5OTmdDamI5ZWJpT1Y0dURGdGtPaDdSV1haeWlNXzktWk9IOW5UZDJwMkRjZEd2ZTdhX3BtQQ?oc=5>

### US markets today: Why Nvidia, AMD, Intel and other AI chip stocks will remain in focus amid AI-related cyberattacks buzz
- Summary: Highlights AMD’s prominence in AI chip market amid cyberattack concerns, suggesting sustained investor interest.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgJBVV95cUxQUHlWODBWeUdVXzZFSms2Q0RTQkNWeV9pZUs0Z0NyX3l1ZFlUVUJ1VWl5X3QtREQ1cHNPdUZtYmdjd1kxNWhIQ1loU0lmVWJDajJScGdoa1VsTC0ydmZESHcwa3lqdy1WQkFnRXlKZFJfZzljMXhyRTZoMmI2c0FHOTQtNEpfLUNRWnFPVHBweTRQRGJXZ0ZjbWpuVDFsUldac05VNWNsb3BWOHpqMnZHVFJmeTZrbEEtNVRPYWotOGdRbVV6cWdKamxzNVVpVVd3Qi1SUUlhVUFKT1o1MUtYOGI5VVMyekVieVVtZHJWT3FKcTZuTlNEN1Z6alFUNnhCSDI5VDhJZzRBWVZoS0laMXlEZWRBZ9IBmwJBVV95cUxNSWRMb2FUazZINWRFSFN1aWF5cEFiQUQ1RUJLQlFfRTViYUFBS1BQUU5uaG40TWlEeTdtTXpaRHltX0RET1FyeDAtS0VWSkRrclZtMFNBaWNpeFJjNDVhdzkyemVuS2FxSTBVQ0ZBZkhpV2NleE1JNERqUnU1TDYyeUlfRGlQZnNTdmxGemZsVmI1OE4xWUJPc0t5WVYtYkswQ242a3J1TEZvaU92LXBNd3FIXzhSbDFfUGdwSWFnT2E0YVJacHNvelY1NzQ1Q202UHNxZmpvc2xnanc5dWRBeTJVTnhON1M4VDRVSk5xTlJHS2FpWWxtZWpxVWxCSXR3cHc5a3NPWUd1dWI5azF3empqajdCZjdTQmlJ?oc=5>

### Not Micron. Not AMD. The Hottest Stock in the S&P 500 Is a COVID-19 Darling Now Up Roughly 750% This Year
- Summary: Mentions AMD among AI chip stocks, indicating its relevance in market discussions.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxQb2V0ZE9iQmJpNHp4Z2FTQVZuekV2TGRlQTZaNFpWRndrRFlieXRFLVEwMTNTM2g3aGUyRWx3NUl2TkZIbnVSODZ4blZPTlk2Wm1yMzNLZ21DQklSNU1RUFJGZGYxcVlvbWxtd1lPTEd1NTEtUnVSaEZZQUdqU0swcWVXWXdwNE4xVzZFR3I5cGhHc09LcWM1bXVvVnhUdEhQcTN2TXFpcjJZUmcxNkZoOHR6aG5TR0U5SmNyMjFmZm1rR0NhU3RQLUtMcUllQWVFbmE1bEU0MTdKNTFqdmJkN3VRRQ?oc=5>

### AMD vs. SK hynix: One Offers Explosive Growth Potential, the Other a Compelling Valuation. Which Stock Wins in 2027?
- Summary: Compares AMD to SK hynix, highlighting growth potential and valuation attractiveness.
- Date: 2026-12-28 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi9wFBVV95cUxOc0RCWVlYVkdWZUx1aEhxWWtTdFhyVlY5RVZmclVwTzhYV2tBZXBZTWdUaFN4MzkyZmVMT0FsT1RVaU01UWpfTTVEMTlXMHpRdWxmQXlUS2xBUkRHNC0zenpXN3dxWVRIM04wRldSVmxKNkpQNllKY1pzNTZEYkVjWHZ4R200V3diRXVyX0VkYXVqbkxZVWt2TXdhNVlmTEJkMEJnaEo1Zjk5XzFJRktYQklWakdOcG85T2FIWGRjNXJHSUptQW5HTHRUbEZSQTZtaExhb1FQV2twYktHMnNVYjZ6Mlo1c0RqLTNOSmZraXAybmd0XzlJ?oc=5>

### AMD’s 10-Year Return Is Extraordinary. Can AI Fuel Another Run?
- Summary: Shows AMD’s strong past performance and potential AI-driven future growth.
- Date: 2026-12-28 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPZ0hkTThoc1NhUm9YUXhLWE1WUDNRSnBzZ050RE5ibVZ6d2oxelJPaXV5UFpDUjBYLWhqNTUtenlCSzRnTk5YTUo5bUpLSmMxZC1tY3BNREpqaDVEc1U4QTRYM0lIeHNDSHdxXzczLTUtRHdBSy00Z2VnSWhaR1RHeHU4Zm4zWTdIVjdfaWttdXFCd1FWNVgtbUp1aWJOTGVtbFM0TUo4cw?oc=5>

### Advanced Micro Devices, Inc. (AMD) is Attracting Investor Attention: Here is What You Should Know
- Summary: Summarizes key points drawing investor focus to AMD.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQNmlydHNKQllPeGhaZkJvZFRqZ1duZllhRThaRUtoXy13M09KaFBfYmVyelZTeG1CWm5VTU1EcWdlZWxrTFY4Mm1UbHJKd1c3ZUx1akMtbmRUNmZuWjFtYThSbncwSXNFWFVCclE3Tkw5NklfSDNveWEzeG0taDFDdXhiT3dMRXFfVnZCQjZvTkREdDg0dElVd0Jsbw?oc=5>

## HEADWINDS

### Advanced Micro Devices (AMD) Stock Is Down 26% Heading Into 2027. Should You Buy the Dip, or Run for the Hills?
- Summary: Advanced Micro Devices (AMD) Stock Is Down 26% Heading Into 2027. Should You Buy the Dip, or Run for the Hills?
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxOQUZDT3lLTzR0NUhYcTRhbHM3OUY3RWYwUmRZR1dHUk1BSGlrTVdjbGtUZ1F5c0ZlRzlvanpUb1R5d3VEQ3hGTU0wOVk0RXVxZUZTaFkyM1BuLXNNMHZzcWtHM18zZzA1LWVjY0FSNWhYSWVCNHNReW5DOE9SdkgwWjhpMEN1OUpXbDVJSGx5NzN4bURsZEJ5dlNJZGlkc3hGanEwZDNGVzQteUxUQjF6Qm1EOVM?oc=5>

### AMD Stock And 2 AI Chip Names Facing Tariff And Supply Pressure
- Summary: AMD Stock And 2 AI Chip Names Facing Tariff And Supply Pressure
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQeHNzNGNrYVVPREVEUHF5UjNhN1dVbWxYOS0wVGtJSlI0VWhtWEZDVTBadll0WmJTRU52OWs0UGNMaGlCLTJWelQ0c25SVmxHQng1UHVuNnVEeDg4WmZjMDl5dF9FZWlVcW45aXFZNnI5OWJBelptWk5Ic1lmdTl4eWE4OHhWWVBZWjY4?oc=5>

### Advanced Micro Devices (AMD) Suffers a Larger Drop Than the General Market: Key Insights
- Summary: AMD stock dropped more than the market, indicating sector‑specific weakness.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTVcwWGZNZC1OSnhaSEdEaWxEYUMxU1ZlTFZCcHdfMHVmN2pTVWhNQzVCdG4xQkM2VDdJdGtHd2otQm80STNvTnEyNVpSSXJEVGhSRUNCYzhzQl94MTVXLVg5YnpjRzVHeTlINzZjOFloLUhjTmFfMFZ4amY0M1FJd2dMUWgtNnZ1by1N?oc=5>

### Advanced Micro Devices declines 7% as tech stocks lose ground (AMD)
- Summary: AMD shares fell 7% amid broader tech sell‑off, reflecting market volatility.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOUVgtWXp1RjFUWVpvVGhlUG1VUW9jMXF0ZnVVeWVuXzQ4Ujh0bkVUVWxnaHZxY1N3UUFuNkZwc0QxMFNsQk5XMnJ3bl9rVGRteGRXdTktZ3Nuc0RuSUZYdWhNWEM2bkRTbGxDR0dGeW5oczhaTjY4a1E4R2syU0trSGxwZlBjOEFPbUlSRGNQRUc4bXZyMWFjNW05NUx2OEE?oc=5>

### Chip Stocks SanDisk, Micron, Nvidia, and AMD Are Falling in Premarket Today. Here’s Why
- Summary: Premarket decline affecting AMD shares.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPRHZIRl9QTmg2dHVKUHpsTFdXYUFxdlBLc0hlM09xZ21qUzFxa2VyYzBpX2o5SjRFUDRiMkJfMTlPTzBxZ2g0ZG9FM2V5OVZLWTRZa1BKNWljLTVmRFkwQXJleWUxc2xOMGZMUVA1UllkY01oNUJhZmR2aEVQT3NNQmxtWnN2ZHZxMy1FajFUcDBVLVJqNGc1Q3JSWHh2VWpJZzB0bTZlTXdNalNCSlhjTk9ZTUVseVB0b1pSQXpR?oc=5>

### Why Is AMD Stock Falling Monday?
- Summary: Daily decline in AMD stock price.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQMHN2TktRbkRXYWdCNmJGdlM5WXdEekR2NzJOc2pTYTRsajdRUzJqREZMenZ5eTZoQnRBX1lEQWlOVFdNNTV1djN6dTJxcEM1RkIyVzlDWHh3RU1ReFY3NzZWeko4SFVoQnlBb1dPUU9TMjlfTnhTS3lKQXFXQXRMTkZsLUk5Sl9KcnFsVWhIWQ?oc=5>

## CATALYSTS

### “Another 100x” in AI Compute Over 4 to 5 Years, Says AMD CEO Lisa Su. Time to Buy AMD?
- Summary: AMD CEO Lisa Su projects a 100x AI compute growth over 4-5 years, signaling strong future demand for AMD products.
- Date: 2026-12-27 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOMDlEcU44MzZjWldiY184cTcwRHY1ZjR4dE8wODYyUEMzNndDdG1WRmtsREdkckstSTdvaGFMUHpvOWNQMXJObWVmbXlUSXlfZGhOaU5OY3NISnFVM3oyZXpmMUxlUzIybGxDUElzdEE1Tm0zYUNUTW92TGNQS0ZpdG1IRnNkLUZ5R2Uwb3pfa2RTMDFOTG9J?oc=5>

### What Is Going on With AMD Stock on Monday?
- Summary: Market volatility observed on Monday affecting AMD's stock price.
- Date: 2026-12-21 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPd0JRSGNFanJCcDhjSVpTM1piYzBxdC1OWFZKc1oxeU9vbGFLbWVNNVJnZF9qVWcwSmt2VUlDMkhrU3VRaDI5TUhkVVV1VnhyR3BpLWIyV2ZFcmRXcy1uWXZLVEc5ay1tVTRob0Itc29wQzRKQVpNUVJBQ3p1aGVRMUctZVlVNUpJV3hqREFTYW53VXRibzVGTkk4bmg?oc=5>

### AMD’s Data Center Opportunity Could Be Bigger Than Its CPU Business
- Summary: AMD may grow its data center segment beyond CPU sales, indicating potential revenue expansion.
- Date: 2026-12-27 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQRVlaUG8yMzhjV3ZFa3M3RmN0M3pPazE1Vi03eUtBVlBUaXdNSDdkbEJuMTRKTHdNMnJuM3ItS0gzRHhLV1BhSFRHN3RlWTVXNHhoZ3pZMnBNTGhXSFBraDhhUXh5eWUtN19FZFdkYVRzVkQyZVNvM1l4cFBTVEJaQ1BaQkFQdXUzU2dCai1kS0ZHd1p0bFBfSEFON0NpVDZ1d3VHU0sxMFcxcjRtR1ZR?oc=5>

### Dear AMD Stock Fans, Mark Your Calendars for January 1
- Summary: Upcoming event on January 1, likely earnings or guidance.
- Date: 2026-12-28 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQYWVOMlVNbXZZUUk4bXdlalJLTi03eWhMVFN4S3VZRzdDNE5vVGVHai10ZGJabldlNXVsUnU3dnEwQ2ZpdmoxeGhScDdBWmdtdHNqZmFGT3NTWXlzdXZIOXBuZlowaUJDRHM4ZlpQbUh3V0xrUWVSOUJvTFpvQ1p1azBTcGJMa1BUbzFHN1dlSnVQMHM?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **103.45** | **11.61** | **70.67** | **44.70** | **801,266,925,568.00 USD** | **125.19** |
| NVDA | 15.24 | 12.80 | 13.84 | 103.20 | 3,404,400,164,864.00 USD | -25.26 |
| INTC | N/A | 2.70 | 16.90 | 20.90 | 310,608,592,896.00 USD | 61.44 |
| AVGO | 43.41 | 17.19 | 30.71 | 96.70 | 1,933,300,596,736.00 USD | 15.61 |

Peers fetched as_of: 2026-12-28; AMD reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-28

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

- https://news.google.com/rss/articles/CBMimwFBVV95cUxQVUY2SVVkWV84Z1Z1MWNDcHhqb0YtaEpUNm9KbG43WUUyc1lkZGZYZldrMjJmUGtMblFWMWZRS0VZOU5vc0gxek1seXRsdDVuZ09KU3FrMHZybURyVE12NmR3QzEzbXVkM1JQN0tTWTNGaG5XQUd1VS1nenptYnpTLTdqaFg4MF80QkJkOTJDYjlLZ2hrTVRyb1ZUSQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNdmtpa2U5V3VTNmd0UWxRVEFtZVcxVHE2b2ZwdndDaVExX2JrNjNqZUVYUlFmSnhCa19JdlBsd3htYlJHdW8xS3J0OXUtWjNMS3hQQXRxOHVWVzd0Z2NpTmNTYmdxbEpzS2RQTWxNQ0VoZG9ZY1hBcF9tSExrS0hqRks0NV9EMXJyVXJmeHNuMmFJZU54YUJqNHJ0N0dhYW8?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPY1A1NGN5Y0xtRWZlckt4b2RZVVcxdHdiUzNsdVRfVXRfVXZydnhDRTQ1dlFjUUJzWklwRGpxWGVUNmhnTDNJYW5ZVGZwRGF3d2NldVdPcFdSSl9OWWJDd3BiSGJVWW5OTmdDamI5ZWJpT1Y0dURGdGtPaDdSV1haeWlNXzktWk9IOW5UZDJwMkRjZEd2ZTdhX3BtQQ?oc=5
- https://news.google.com/rss/articles/CBMilgJBVV95cUxQUHlWODBWeUdVXzZFSms2Q0RTQkNWeV9pZUs0Z0NyX3l1ZFlUVUJ1VWl5X3QtREQ1cHNPdUZtYmdjd1kxNWhIQ1loU0lmVWJDajJScGdoa1VsTC0ydmZESHcwa3lqdy1WQkFnRXlKZFJfZzljMXhyRTZoMmI2c0FHOTQtNEpfLUNRWnFPVHBweTRQRGJXZ0ZjbWpuVDFsUldac05VNWNsb3BWOHpqMnZHVFJmeTZrbEEtNVRPYWotOGdRbVV6cWdKamxzNVVpVVd3Qi1SUUlhVUFKT1o1MUtYOGI5VVMyekVieVVtZHJWT3FKcTZuTlNEN1Z6alFUNnhCSDI5VDhJZzRBWVZoS0laMXlEZWRBZ9IBmwJBVV95cUxNSWRMb2FUazZINWRFSFN1aWF5cEFiQUQ1RUJLQlFfRTViYUFBS1BQUU5uaG40TWlEeTdtTXpaRHltX0RET1FyeDAtS0VWSkRrclZtMFNBaWNpeFJjNDVhdzkyemVuS2FxSTBVQ0ZBZkhpV2NleE1JNERqUnU1TDYyeUlfRGlQZnNTdmxGemZsVmI1OE4xWUJPc0t5WVYtYkswQ242a3J1TEZvaU92LXBNd3FIXzhSbDFfUGdwSWFnT2E0YVJacHNvelY1NzQ1Q202UHNxZmpvc2xnanc5dWRBeTJVTnhON1M4VDRVSk5xTlJHS2FpWWxtZWpxVWxCSXR3cHc5a3NPWUd1dWI5azF3empqajdCZjdTQmlJ?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxQb2V0ZE9iQmJpNHp4Z2FTQVZuekV2TGRlQTZaNFpWRndrRFlieXRFLVEwMTNTM2g3aGUyRWx3NUl2TkZIbnVSODZ4blZPTlk2Wm1yMzNLZ21DQklSNU1RUFJGZGYxcVlvbWxtd1lPTEd1NTEtUnVSaEZZQUdqU0swcWVXWXdwNE4xVzZFR3I5cGhHc09LcWM1bXVvVnhUdEhQcTN2TXFpcjJZUmcxNkZoOHR6aG5TR0U5SmNyMjFmZm1rR0NhU3RQLUtMcUllQWVFbmE1bEU0MTdKNTFqdmJkN3VRRQ?oc=5
- https://news.google.com/rss/articles/CBMi9wFBVV95cUxOc0RCWVlYVkdWZUx1aEhxWWtTdFhyVlY5RVZmclVwTzhYV2tBZXBZTWdUaFN4MzkyZmVMT0FsT1RVaU01UWpfTTVEMTlXMHpRdWxmQXlUS2xBUkRHNC0zenpXN3dxWVRIM04wRldSVmxKNkpQNllKY1pzNTZEYkVjWHZ4R200V3diRXVyX0VkYXVqbkxZVWt2TXdhNVlmTEJkMEJnaEo1Zjk5XzFJRktYQklWakdOcG85T2FIWGRjNXJHSUptQW5HTHRUbEZSQTZtaExhb1FQV2twYktHMnNVYjZ6Mlo1c0RqLTNOSmZraXAybmd0XzlJ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPZ0hkTThoc1NhUm9YUXhLWE1WUDNRSnBzZ050RE5ibVZ6d2oxelJPaXV5UFpDUjBYLWhqNTUtenlCSzRnTk5YTUo5bUpLSmMxZC1tY3BNREpqaDVEc1U4QTRYM0lIeHNDSHdxXzczLTUtRHdBSy00Z2VnSWhaR1RHeHU4Zm4zWTdIVjdfaWttdXFCd1FWNVgtbUp1aWJOTGVtbFM0TUo4cw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQNmlydHNKQllPeGhaZkJvZFRqZ1duZllhRThaRUtoXy13M09KaFBfYmVyelZTeG1CWm5VTU1EcWdlZWxrTFY4Mm1UbHJKd1c3ZUx1akMtbmRUNmZuWjFtYThSbncwSXNFWFVCclE3Tkw5NklfSDNveWEzeG0taDFDdXhiT3dMRXFfVnZCQjZvTkREdDg0dElVd0Jsbw?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxOQUZDT3lLTzR0NUhYcTRhbHM3OUY3RWYwUmRZR1dHUk1BSGlrTVdjbGtUZ1F5c0ZlRzlvanpUb1R5d3VEQ3hGTU0wOVk0RXVxZUZTaFkyM1BuLXNNMHZzcWtHM18zZzA1LWVjY0FSNWhYSWVCNHNReW5DOE9SdkgwWjhpMEN1OUpXbDVJSGx5NzN4bURsZEJ5dlNJZGlkc3hGanEwZDNGVzQteUxUQjF6Qm1EOVM?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQY0p6aV9IT1B1aVI5Q1VsRl80bmQ3V3Bybm83Unh3WXpPOUhPdnc3MHNCNEt5QjE4cTJsdEdzcHV6a2V4MXlDclZhUU5USzJ4cVluZFJrTXVLelNVcy11RVowYzFNalY2YWlUVTk3TVFCS1BxQ2VObTdiWVZrS3VOX0ZTczRzb19mR1dpUVpLT2dHenpPVDJRRnc0WmJXREdjVzByMXBlX2JiZVhLNjhwYjI2TnJnMmRm?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQeHNzNGNrYVVPREVEUHF5UjNhN1dVbWxYOS0wVGtJSlI0VWhtWEZDVTBadll0WmJTRU52OWs0UGNMaGlCLTJWelQ0c25SVmxHQng1UHVuNnVEeDg4WmZjMDl5dF9FZWlVcW45aXFZNnI5OWJBelptWk5Ic1lmdTl4eWE4OHhWWVBZWjY4?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTVcwWGZNZC1OSnhaSEdEaWxEYUMxU1ZlTFZCcHdfMHVmN2pTVWhNQzVCdG4xQkM2VDdJdGtHd2otQm80STNvTnEyNVpSSXJEVGhSRUNCYzhzQl94MTVXLVg5YnpjRzVHeTlINzZjOFloLUhjTmFfMFZ4amY0M1FJd2dMUWgtNnZ1by1N?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOUVgtWXp1RjFUWVpvVGhlUG1VUW9jMXF0ZnVVeWVuXzQ4Ujh0bkVUVWxnaHZxY1N3UUFuNkZwc0QxMFNsQk5XMnJ3bl9rVGRteGRXdTktZ3Nuc0RuSUZYdWhNWEM2bkRTbGxDR0dGeW5oczhaTjY4a1E4R2syU0trSGxwZlBjOEFPbUlSRGNQRUc4bXZyMWFjNW05NUx2OEE?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPRHZIRl9QTmg2dHVKUHpsTFdXYUFxdlBLc0hlM09xZ21qUzFxa2VyYzBpX2o5SjRFUDRiMkJfMTlPTzBxZ2g0ZG9FM2V5OVZLWTRZa1BKNWljLTVmRFkwQXJleWUxc2xOMGZMUVA1UllkY01oNUJhZmR2aEVQT3NNQmxtWnN2ZHZxMy1FajFUcDBVLVJqNGc1Q3JSWHh2VWpJZzB0bTZlTXdNalNCSlhjTk9ZTUVseVB0b1pSQXpR?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQMHN2TktRbkRXYWdCNmJGdlM5WXdEekR2NzJOc2pTYTRsajdRUzJqREZMenZ5eTZoQnRBX1lEQWlOVFdNNTV1djN6dTJxcEM1RkIyVzlDWHh3RU1ReFY3NzZWeko4SFVoQnlBb1dPUU9TMjlfTnhTS3lKQXFXQXRMTkZsLUk5Sl9KcnFsVWhIWQ?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOb0NFak5TaTVlUkZUYTdhYXBoQm13X05SYzVybGVPX1FVa0xBWjVGMW1UUHkwNGpXWE9GcnVyejNGYWw2WjNIMVNEWEtwdTFQbzczaVBoQ1pUWEx1dXA2R09mbDZ4QWxibGJkem1lcklxYlRjTk5DR1l0VDRjWU44aEdIdXpMcllRSFN5bXlLVFc5M1Fj?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOMDlEcU44MzZjWldiY184cTcwRHY1ZjR4dE8wODYyUEMzNndDdG1WRmtsREdkckstSTdvaGFMUHpvOWNQMXJObWVmbXlUSXlfZGhOaU5OY3NISnFVM3oyZXpmMUxlUzIybGxDUElzdEE1Tm0zYUNUTW92TGNQS0ZpdG1IRnNkLUZ5R2Uwb3pfa2RTMDFOTG9J?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPd0JRSGNFanJCcDhjSVpTM1piYzBxdC1OWFZKc1oxeU9vbGFLbWVNNVJnZF9qVWcwSmt2VUlDMkhrU3VRaDI5TUhkVVV1VnhyR3BpLWIyV2ZFcmRXcy1uWXZLVEc5ay1tVTRob0Itc29wQzRKQVpNUVJBQ3p1aGVRMUctZVlVNUpJV3hqREFTYW53VXRibzVGTkk4bmg?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQRVlaUG8yMzhjV3ZFa3M3RmN0M3pPazE1Vi03eUtBVlBUaXdNSDdkbEJuMTRKTHdNMnJuM3ItS0gzRHhLV1BhSFRHN3RlWTVXNHhoZ3pZMnBNTGhXSFBraDhhUXh5eWUtN19FZFdkYVRzVkQyZVNvM1l4cFBTVEJaQ1BaQkFQdXUzU2dCai1kS0ZHd1p0bFBfSEFON0NpVDZ1d3VHU0sxMFcxcjRtR1ZR?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQYWVOMlVNbXZZUUk4bXdlalJLTi03eWhMVFN4S3VZRzdDNE5vVGVHai10ZGJabldlNXVsUnU3dnEwQ2ZpdmoxeGhScDdBWmdtdHNqZmFGT3NTWXlzdXZIOXBuZlowaUJDRHM4ZlpQbUh3V0xrUWVSOUJvTFpvQ1p1azBTcGJMa1BUbzFHN1dlSnVQMHM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
