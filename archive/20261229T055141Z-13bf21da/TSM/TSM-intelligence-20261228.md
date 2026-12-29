# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T05:59:42.461933+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 2, 'ai': 15, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 9 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 40.91%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 348.0300 |
| Return 1D (%) | -0.0230 |
| Return 1W (%) | -2.7958 |
| Return 1M (%) | -1.1961 |
| Return YTD (%) | 15.7850 |
| Return 1Y (%) | 16.1864 |
| Annualized volatility (%) | 47.4586 |
| Beta vs SPY | 2.2893 |
| Max drawdown (%) | -34.4589 |
| Sharpe (rf=0) | 0.5681 |
| Downside deviation (rf=0, %) | 32.3387 |
| Sortino (rf=0) | 0.8338 |
| Historical VaR 95% (1D, %) | 4.5118 |
| Historical ES 95% (1D, %) | 6.3861 |
| Correlation vs SPY | 0.7661 |
| Tracking error vs SPY (%) | 36.7375 |
| P/E (trailing) | 22.54 |
| P/B | 66.85 |
| EV/EBITDA | 3.21 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 14.86 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 373.6094 |
| Close vs MA50 (%) | -6.8466 |
| MA200 | 399.8194 |
| Close vs MA200 (%) | -12.9532 |
| RSI (14, Wilder) | 47.3922 |
| MACD (12,26) | -6.6660 |
| MACD signal (9) | -10.1311 |
| MACD histogram | 3.4651 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 348.0300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.0230 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.7958 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.1961 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 15.7850 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 16.1864 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 47.4586 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.3387 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8338 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5118 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3861 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7661 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.7375 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.2893 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.4589 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5681 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.8575 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.5408 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.3922 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.4651 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.8466 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -12.9532 -> Clearly below the moving-average trend level.

## TAILWINDS

### TSMC’s Stock Market Dominance is Getting Hard to Ignore
- Summary: TSMC's market dominance highlighted, reinforcing its leading position.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxOM0tnWGN0bWpHNEdqMWRrWXpxVldOYTZ3bnp1MkFuRkhXNkFxQ2p2SnFDU1Q4NjNQa2h3NTZMb0hzelg1QmZuLVlYU3hDal9ZTUV4ZE4tSVJLR3JNV2hGTmNyUXVySEtlYnpwZUlVeWFGcGE4c3M1V1p0T2ZMbzZ4aTZrR0lteHB5ZFZ5V2FMVG1YeVJWcEVCSl85NHFBSjd1S0E?oc=5>

### TSMC: A Strong Buy As The 2nm Ramp Defies Margin Pressure (TSM)
- Summary: Analyst endorses TSMC, citing strong 2nm ramp and margin resilience.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOcGFRVEtZYnctT2t6QURCOHRXVUhpbm52SjlQYno4WWxwdEJjQlNKSlBNX3dOc3hiNi1yT3l4OFFCTnAwNEpFeXkydG1fUm5mMzZNMjNOU0RUczMtSTZRb1ctVzFRQ01PQzgwWFpXQWg3YWQ5WGtNVkk0djkzZ2thTl9JbHhXNXphQTBKV201cHE0M2FZVFNrWjFSSnlFdw?oc=5>

### Taiwan Semiconductor (TSMC) Makes Chips for Nvidia, AMD, Apple, and Broadcom. Here's Why That's a Superpower.
- Summary: TSMC’s major client base strengthens its market position and revenue prospects.
- Date: 2026-12-26 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNWTVMRlhvMDVlLU9fSUZKQjZ0Vm15NFd3OUcwZUkxdk85Qnd2ajhkY0JIdjVKX0NmOEFwTVB4UTJabDlYYXRfMUpwa1dMeHFPeWY2dWFBMS11Wkk1TTJwalBlLVMxbGJLRlBOUWljRTE1VW1RZk1mdS0yLWdxNWg5enlCRl8wblc2cnVIVGtMMDNxN2pPemdhM0J3bGpnc3M?oc=5>

### Taiwan Semiconductor (TSM) Stock Makes a Statistical Case for a Comeback
- Summary: TSM stock shows potential rebound, indicating positive market sentiment.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPMUkxNHhZU3hfVmdNRXZTcEN6Vktsd2lTTVpUT2ZNSFRDZzgyVVJ5RU5lcnVNMUxzVlY2RHJMb1JSc0lNVFROeHhEaWliY1JCQVRPYnZnLTFFcTFYeWRKTlU0X2otck1EcGdtbUU0N0l2UzZNSUZYb1FzeUhqd0lxUmNiUjZyT1BpNnlTTG02SURzS1RQME5XZTRKb3lnZzA5c25R?oc=5>

### Cathie Wood's Flagship ARK Fund Boosted Its Taiwan Semiconductor Stake 29% in Two Weeks. The Stock Is Up 15% This Year
- Summary: Cathie Wood’s ARK Fund increased its TSM stake by 29%, reflecting confidence in the company’s growth prospects.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7wFBVV95cUxPWHVTNTVFaGVnRnhaU2VyNmtIVXkyMnhBWTNNOGcyWG90N2p3Y1JEczZYcmp3RVRJWElBRFI3RFFtT3JFVXlmQVZydnc1RG51NTVFMmEzaHo4dWV4QjJaUnBUY19MZWpEYzh5WEFPeGUtdFJNRWdjWWdrTlVYMUpkTXRFYjdHSDU3ZV85SVN3cWN2bHpSQ2YyeTNTOGlmQm92NUJ1WUROYXJ2MkdrYkJlN2ZGak1vYmJmZFdySFcxdDh2WmM0MkVsZUtwWGx4TTFxMFBJVXdRdVBocmtPM2pQdng0eXVGcl9jcGxBSEMyTQ?oc=5>

### Cathie Wood Just Bought Another $9 Million of This Red-Hot Chip Stock
- Summary: Cathie Wood purchased an additional $9 million of TSM shares, signaling strong investor support.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPcVNKYmVsNG1RNS1PV054dEpLemZOT0s0WWt2V1RZWk41ek1kdTdWTHpYYy1SSHJvZnVCOHNuMTNtV1dVWng0QXFVbTJxNE9ZLVdldmZ6SDNKbjBlT0w1RzV4cElaZnZJSWVqanVsVVN3UXFpUUQzbkpEd1dUemZQd1lLZXNITFFETHEwZjBsMFJrclhMX0VFbTNjUzdXa0FBUDVvdFFCVzNiSko4bU80N0ZqSnhJdG9KWUlpa0V1RDJLNG14NVJj?oc=5>

### TSMC Is 28% Below Its High. A Vice President and Another Executive’s Spouse Just Bought $171,000 of Stock
- Summary: TSMC shares are 28% below their peak, yet an executive’s spouse bought $171k, indicating insider confidence.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxORjlXeFFLbzJMRlFveFJxR01vRTI3Tk9vTkpuWDFOUnUtYll4TFBDTkJWM3VZd2JaRkRqUUlYa3A2NWZvQl8xUXN1MlJKdUJjVHR5MHFFeGMxTjYyQWNTQ3UtUjFwVktsZGY4bmZYdXhXaXFKdzZ4T0JVUEdrZTEyamktSlRwN180ODdVVzdKcE9Odw?oc=5>

## HEADWINDS

### Trump’s Words About Taiwan Once Cost TSMC Stock 8% In A Day. Should You Sell It Now?
- Summary: Political remarks caused a one‑day 8% drop in TSMC shares, signaling short‑term risk.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxNbG01TE9ha3pvekdiWUlfSmRNMVBsRTZkWkNLbEpEeklKTmNhX2xDZ2JSUmk3UGswLXB4RDh5SE80WmJITnF1c2RzMDdqNS1mRDRxZ2ltY0hBbUJyMWFLbFpKRVJmaHZfaWJTTmQ5bGFySTBhWFhGN2RYNGRGVlpZWW9CS1BHR29FSERpaW9lMFNIdlJHWjJlWlcxQ0VjcEg5XzZtdmYxcWs5US0yX0lLYi04aGd2LW9INEFNZjNLZXprWFdiQy1ueTByTFgyTERBcF9jM3hCRUw?oc=5>

### Trump Warns of Taiwan Invasion as He Lets China AI Chip Export Bill Become Law
- Summary: Legislation and invasion warnings heighten geopolitical risk for TSMC.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxNV2xacHhFc3VtSWhLVzQzTW8yNG9XMTFTemx3eGJxM3VNM3JwUTA0UzNvUHE3VldrQ184MVBXTnFXWFB3ektpRzBFSTRDNHczbHloTVUzVUsxVnJyOFU5Y2tSQm5BRGgyNGVwbHJVOTNLSEVWenY0eFc0UTFMYzdpSW9MejJXNDZVcUh6RVhJM1AwNEVKeTY5MUduYkROdXZRZGIxS0hieFc3M3FG?oc=5>

## CATALYSTS

### Taiwan Semiconductor Manufacturing (TSM) Stock Looks Fairly Valued Despite Its Texas Chip Campus
- Summary: Taiwan Semiconductor Manufacturing (TSM) Stock Looks Fairly Valued Despite Its Texas Chip Campus
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxObVVOOWpFMUpfQ2VsekU2YUlCbFVPc1JuQ1ZlZEd2VFJPVDJ0Q2d6UENLTTZaaUR6c3ZEN3h4QVNUQ3dMNmpLajlRc2h5OXgzMjNKcVF2ZmJ0bndpSkxydWZqYURfYU5aOVVlak56S0o2M3FaanRlOEJoZEhTNFg3UTBOc2Zyck40T1hsY05vcWxXYXhRQUh0enRLSWNUTW1vS0FMMHI1Qzdma3pfckE?oc=5>

### TSMC Stock Draws Heavy Investor Attention as Earnings Estimates Hold Steady
- Summary: TSMC Stock Draws Heavy Investor Attention as Earnings Estimates Hold Steady
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE5wV0Y4eDMxY1MyUjVaXzlRUWZmbmg4NUN5OGU4emNzV3pBVld6SWhNWV9henBILTRENU9pV1NYdzgzcmtlVFJ2UERRSVpsSlVpVHc4U0JfVWd6Y0xacWFBaGFVVnNWam5BT29GUG11c1dhUk8ybUE?oc=5>

### Cathie Wood’s Flagship ARK Fund Boosted Its Taiwan Semiconductor Stake 29% in Two Weeks. The Stock Is Up 15% This Year
- Summary: ARK Fund increased its TSMC stake by 29% in two weeks, boosting ownership.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQbW5UTVJpZkNWaXJXR29veUxUczIwYjJQRWRSdW9DSjdhTFhYMnlHZExvT29zeldXa0lnWC05UEZxbUR0Yi1JZmlMLUx6TzVsNnZQRmhPdk9SMmg5M1BrWjk4T1RmVUlYT0NvN2I1TkJQcDdRSVRtczNxQ0pJV2V0SktIR0RzSUQ2bUpJOEMyY2t0VUY4aE96eHZ3?oc=5>

### Cathie Wood's weekly trades: buys $9M in Taiwan Semiconductor, trims Shopify, Tesla (ARKK)
- Summary: ARKK added $9M of TSMC shares, indicating positive investor sentiment.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxOM21ndEEzQm5aZFZobEZ4RFlnTDZ3cklUa2d4SWVOYTZtWGdqcGxQNG0wcXNSMUJoX3FSaW9DeDVUZDJZQXFtNzdjRHk0dTU3U1l3d3c2THoxRERsQTc3QTZLRTRmVUY4c3RzcTRiakFjSjFxSldKdTNHT1VhQWpBQllDcE9qYUwxT3JYWnRsbXVBTUNac2c4R0Q5RkhsQjB6LUd1N2JZTDlrNHZjRWFTdFpPallCQUE?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) executive Yuan bought 1,000 shares for $64.5K at $64.46
- Summary: Executive purchase indicates insider confidence in company’s prospects.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOdGlucFd4eVZ6ZDRDVlYxaUR3QndRZmNSMFd5aUhrbWtKYW9WR2V2dW8zRTJucUJlUjIzRUlJajhQcUZLMXE2TE9iY3d3SFFUNng2X04wRmFhbU8yeU9TSE9VcEtTZEJkVlpUdnV1NnczLUpmcmItM09aS0FhUk12SjlOMXhCUTJkZXpjeVFCNldPUUE2c0l0eVlRUmk?oc=5>

### Cathie Wood Buys $9 Million in TSMC Stock, Trims Tesla and Nvidia
- Summary: Significant institutional purchase may support share price.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNdjd5QWpYSzdLWUZkaVZCaXNSTkpuMFBmc2dkMGhjeVI3TEcyZERra2hwa05aYTBaYWVfSzM0Y1F0X0pkeXBXN0RtcExwczJwQ1RndVFjODE3LTF1WkR5bGZXbDIwTGxzOFJhT3pKQzBMNVhHNy1CeUhXUGotNHV4X3ZyY1pKZUFxWG96R1hiUWlLa0ZPUUtnR3ByeUFqNnIyY29nbXNUZXBDMVE1QmZiYmVUeDNqOEt6N3ktaFJkTUg?oc=5>

### TSMC Needs About NT$546 Billion in December Sales to Reach Its Forecast Midpoint
- Summary: TSMC must hit sales target to meet forecast midpoint.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxPckM3YVVQYzd4OVAzd0U2VVhmbkdBME9CdDJfeHlNS1g2NjdhTVRSYlhHOThydU8tNTVvcDJPcEdhRm1ENVZOTWZhTDBtRG11LXVzcXV6c05zcmpkeUdvbmh1MXUtRU1RdWk3LTdnRFJFWGljQU5MTG5kdlJGQVZiWkN2S05vSkctejh0Nm4xc3BYUl96Um91YVR5Z2swb1VpRTJFcThQUnNDbkUxdUVENGllQnhTYVpwRGtxTWtQUDFrZEJXb0VJZ2FIWThvc2FORXdlWVBGSQ?oc=5>

## RISKS

### Taiwan Semiconductor Stock Has Done the Same Thing Every January Since 2021. History Says What to Expect in 2027.
- Summary: Historical January pattern suggests future price movement, but no direct event.
- Date: 2026-12-27 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi6gFBVV95cUxONkFqbHlRZ3lWTWRwVTU5ekpNMURFVmd2czlFOTcyRU5fcVUzUUVWX0E2akxtdHVWUlItUTViMmY2NmhESnJWTkxvczJycGxuWUtVY0FLbzRGZDg3dkR2dkVvQlJFb3F2T0gxdDRmb1lrYjVSZU1xQzFZOVpNdm9XWjJsaUdvcmluV3M5ejNUVmVVdmpscllXQ1BMWW13UVpsZFlocHdRSlNrLUMyY3E2TDl4Rm5mN1VGRll2bDFtQ1A1cS04allldWdHN2hPYW9ISlBrOW8yVUVvSV93V05iQkdhVU45empySVE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **22.54** | **66.85** | **3.21** | **50.90** | **1,805,048,217,600.00 USD** | **16.19** |
| UMC | 11.80 | 2.18 | -0.34 | 25.60 | 31,741,872,128.00 USD | 60.25 |
| GFS | 114.79 | 1.82 | 10.46 | 12.50 | 21,757,224,960.00 USD | 9.76 |
| INTC | N/A | 2.70 | 16.90 | 20.90 | 310,608,592,896.00 USD | 61.44 |

Peers fetched as_of: 2026-12-28; TSM reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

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

- https://news.google.com/rss/articles/CBMiogFBVV95cUxOM0tnWGN0bWpHNEdqMWRrWXpxVldOYTZ3bnp1MkFuRkhXNkFxQ2p2SnFDU1Q4NjNQa2h3NTZMb0hzelg1QmZuLVlYU3hDal9ZTUV4ZE4tSVJLR3JNV2hGTmNyUXVySEtlYnpwZUlVeWFGcGE4c3M1V1p0T2ZMbzZ4aTZrR0lteHB5ZFZ5V2FMVG1YeVJWcEVCSl85NHFBSjd1S0E?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOcGFRVEtZYnctT2t6QURCOHRXVUhpbm52SjlQYno4WWxwdEJjQlNKSlBNX3dOc3hiNi1yT3l4OFFCTnAwNEpFeXkydG1fUm5mMzZNMjNOU0RUczMtSTZRb1ctVzFRQ01PQzgwWFpXQWg3YWQ5WGtNVkk0djkzZ2thTl9JbHhXNXphQTBKV201cHE0M2FZVFNrWjFSSnlFdw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNWTVMRlhvMDVlLU9fSUZKQjZ0Vm15NFd3OUcwZUkxdk85Qnd2ajhkY0JIdjVKX0NmOEFwTVB4UTJabDlYYXRfMUpwa1dMeHFPeWY2dWFBMS11Wkk1TTJwalBlLVMxbGJLRlBOUWljRTE1VW1RZk1mdS0yLWdxNWg5enlCRl8wblc2cnVIVGtMMDNxN2pPemdhM0J3bGpnc3M?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQWjFjcGljTEQxR2VrV0xaakdRZG5xaVd3V2dpNUtYZEpGZF9yWHZvRmdDR1RIdm1zWjluR1p1aDBHWnowRDBjcFRZSXZYdnFFSUtWT0xXVzNmUGd6MVcxOTEyQWNJWU93b3NMVDV2WF9vWnJmN24zdlpiaGgtVE45Sm83Mno5LVZSM0RqQjc3QmwzU3daV21FeGRqemloeWprQ01kWXlqQjFHOFUwQkU0aF9waUkzZWpkU255ZWJwRmNPaG01dTZvYzk2bGZHTFdnZGNQd0FQUW04NzZJQlE?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPMUkxNHhZU3hfVmdNRXZTcEN6Vktsd2lTTVpUT2ZNSFRDZzgyVVJ5RU5lcnVNMUxzVlY2RHJMb1JSc0lNVFROeHhEaWliY1JCQVRPYnZnLTFFcTFYeWRKTlU0X2otck1EcGdtbUU0N0l2UzZNSUZYb1FzeUhqd0lxUmNiUjZyT1BpNnlTTG02SURzS1RQME5XZTRKb3lnZzA5c25R?oc=5
- https://news.google.com/rss/articles/CBMi7wFBVV95cUxPWHVTNTVFaGVnRnhaU2VyNmtIVXkyMnhBWTNNOGcyWG90N2p3Y1JEczZYcmp3RVRJWElBRFI3RFFtT3JFVXlmQVZydnc1RG51NTVFMmEzaHo4dWV4QjJaUnBUY19MZWpEYzh5WEFPeGUtdFJNRWdjWWdrTlVYMUpkTXRFYjdHSDU3ZV85SVN3cWN2bHpSQ2YyeTNTOGlmQm92NUJ1WUROYXJ2MkdrYkJlN2ZGak1vYmJmZFdySFcxdDh2WmM0MkVsZUtwWGx4TTFxMFBJVXdRdVBocmtPM2pQdng0eXVGcl9jcGxBSEMyTQ?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPcVNKYmVsNG1RNS1PV054dEpLemZOT0s0WWt2V1RZWk41ek1kdTdWTHpYYy1SSHJvZnVCOHNuMTNtV1dVWng0QXFVbTJxNE9ZLVdldmZ6SDNKbjBlT0w1RzV4cElaZnZJSWVqanVsVVN3UXFpUUQzbkpEd1dUemZQd1lLZXNITFFETHEwZjBsMFJrclhMX0VFbTNjUzdXa0FBUDVvdFFCVzNiSko4bU80N0ZqSnhJdG9KWUlpa0V1RDJLNG14NVJj?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxORjlXeFFLbzJMRlFveFJxR01vRTI3Tk9vTkpuWDFOUnUtYll4TFBDTkJWM3VZd2JaRkRqUUlYa3A2NWZvQl8xUXN1MlJKdUJjVHR5MHFFeGMxTjYyQWNTQ3UtUjFwVktsZGY4bmZYdXhXaXFKdzZ4T0JVUEdrZTEyamktSlRwN180ODdVVzdKcE9Odw?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxNbG01TE9ha3pvekdiWUlfSmRNMVBsRTZkWkNLbEpEeklKTmNhX2xDZ2JSUmk3UGswLXB4RDh5SE80WmJITnF1c2RzMDdqNS1mRDRxZ2ltY0hBbUJyMWFLbFpKRVJmaHZfaWJTTmQ5bGFySTBhWFhGN2RYNGRGVlpZWW9CS1BHR29FSERpaW9lMFNIdlJHWjJlWlcxQ0VjcEg5XzZtdmYxcWs5US0yX0lLYi04aGd2LW9INEFNZjNLZXprWFdiQy1ueTByTFgyTERBcF9jM3hCRUw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNV2xacHhFc3VtSWhLVzQzTW8yNG9XMTFTemx3eGJxM3VNM3JwUTA0UzNvUHE3VldrQ184MVBXTnFXWFB3ektpRzBFSTRDNHczbHloTVUzVUsxVnJyOFU5Y2tSQm5BRGgyNGVwbHJVOTNLSEVWenY0eFc0UTFMYzdpSW9MejJXNDZVcUh6RVhJM1AwNEVKeTY5MUduYkROdXZRZGIxS0hieFc3M3FG?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxObVVOOWpFMUpfQ2VsekU2YUlCbFVPc1JuQ1ZlZEd2VFJPVDJ0Q2d6UENLTTZaaUR6c3ZEN3h4QVNUQ3dMNmpLajlRc2h5OXgzMjNKcVF2ZmJ0bndpSkxydWZqYURfYU5aOVVlak56S0o2M3FaanRlOEJoZEhTNFg3UTBOc2Zyck40T1hsY05vcWxXYXhRQUh0enRLSWNUTW1vS0FMMHI1Qzdma3pfckE?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE5wV0Y4eDMxY1MyUjVaXzlRUWZmbmg4NUN5OGU4emNzV3pBVld6SWhNWV9henBILTRENU9pV1NYdzgzcmtlVFJ2UERRSVpsSlVpVHc4U0JfVWd6Y0xacWFBaGFVVnNWam5BT29GUG11c1dhUk8ybUE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQbW5UTVJpZkNWaXJXR29veUxUczIwYjJQRWRSdW9DSjdhTFhYMnlHZExvT29zeldXa0lnWC05UEZxbUR0Yi1JZmlMLUx6TzVsNnZQRmhPdk9SMmg5M1BrWjk4T1RmVUlYT0NvN2I1TkJQcDdRSVRtczNxQ0pJV2V0SktIR0RzSUQ2bUpJOEMyY2t0VUY4aE96eHZ3?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxOM21ndEEzQm5aZFZobEZ4RFlnTDZ3cklUa2d4SWVOYTZtWGdqcGxQNG0wcXNSMUJoX3FSaW9DeDVUZDJZQXFtNzdjRHk0dTU3U1l3d3c2THoxRERsQTc3QTZLRTRmVUY4c3RzcTRiakFjSjFxSldKdTNHT1VhQWpBQllDcE9qYUwxT3JYWnRsbXVBTUNac2c4R0Q5RkhsQjB6LUd1N2JZTDlrNHZjRWFTdFpPallCQUE?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOdGlucFd4eVZ6ZDRDVlYxaUR3QndRZmNSMFd5aUhrbWtKYW9WR2V2dW8zRTJucUJlUjIzRUlJajhQcUZLMXE2TE9iY3d3SFFUNng2X04wRmFhbU8yeU9TSE9VcEtTZEJkVlpUdnV1NnczLUpmcmItM09aS0FhUk12SjlOMXhCUTJkZXpjeVFCNldPUUE2c0l0eVlRUmk?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNdjd5QWpYSzdLWUZkaVZCaXNSTkpuMFBmc2dkMGhjeVI3TEcyZERra2hwa05aYTBaYWVfSzM0Y1F0X0pkeXBXN0RtcExwczJwQ1RndVFjODE3LTF1WkR5bGZXbDIwTGxzOFJhT3pKQzBMNVhHNy1CeUhXUGotNHV4X3ZyY1pKZUFxWG96R1hiUWlLa0ZPUUtnR3ByeUFqNnIyY29nbXNUZXBDMVE1QmZiYmVUeDNqOEt6N3ktaFJkTUg?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxPckM3YVVQYzd4OVAzd0U2VVhmbkdBME9CdDJfeHlNS1g2NjdhTVRSYlhHOThydU8tNTVvcDJPcEdhRm1ENVZOTWZhTDBtRG11LXVzcXV6c05zcmpkeUdvbmh1MXUtRU1RdWk3LTdnRFJFWGljQU5MTG5kdlJGQVZiWkN2S05vSkctejh0Nm4xc3BYUl96Um91YVR5Z2swb1VpRTJFcThQUnNDbkUxdUVENGllQnhTYVpwRGtxTWtQUDFrZEJXb0VJZ2FIWThvc2FORXdlWVBGSQ?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxONkFqbHlRZ3lWTWRwVTU5ekpNMURFVmd2czlFOTcyRU5fcVUzUUVWX0E2akxtdHVWUlItUTViMmY2NmhESnJWTkxvczJycGxuWUtVY0FLbzRGZDg3dkR2dkVvQlJFb3F2T0gxdDRmb1lrYjVSZU1xQzFZOVpNdm9XWjJsaUdvcmluV3M5ejNUVmVVdmpscllXQ1BMWW13UVpsZFlocHdRSlNrLUMyY3E2TDl4Rm5mN1VGRll2bDFtQ1A1cS04allldWdHN2hPYW9ISlBrOW8yVUVvSV93V05iQkdhVU45empySVE?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPb3VSUXpZZkVnS2Y1S0xvcUJxM2U0RGFwbi1WU0U5bmt6UDBKWTJzcnR2cXNzWVllbTBaaXQ4Y0JoOFJ4b1czVkMyMmtoc1RSMnVwWldSUmZoYXktZjZ5eWRYb055ZnQyUVpZMXdNUzFoWWhjZXFpMEk2SDFzVF9JVi1td2ZvRkJxalE0Mm9GS3o3VTBha3FaSVpPWi1UTmQyVUMyX05zMVlweFFCSFNQQ1Jhd0IxZjNlWTQ4WmhCdw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
