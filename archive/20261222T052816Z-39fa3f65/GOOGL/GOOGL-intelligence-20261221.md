# GOOGL Intelligence Report

- ticker: **GOOGL**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/GOOGL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GOOGL/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:34:04.246504+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 5, 'ai': 15, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/GOOGL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 14 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 21.74%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 290.1600 |
| Return 1D (%) | 2.7151 |
| Return 1W (%) | 8.8413 |
| Return 1M (%) | 9.4590 |
| Return YTD (%) | -7.0451 |
| Return 1Y (%) | -5.2778 |
| Annualized volatility (%) | 35.0068 |
| Beta vs SPY | 1.2589 |
| Max drawdown (%) | -34.6534 |
| Sharpe (rf=0) | -0.0055 |
| Downside deviation (rf=0, %) | 24.5064 |
| Sortino (rf=0) | -0.0079 |
| Historical VaR 95% (1D, %) | 3.3092 |
| Historical ES 95% (1D, %) | 4.8678 |
| Correlation vs SPY | 0.5701 |
| Tracking error vs SPY (%) | 29.0523 |
| P/E (trailing) | N/A |
| P/B | N/A |
| EV/EBITDA | N/A |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | N/A |
| Operating margin (%) | N/A |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | N/A |
| MA50 | 296.0799 |
| Close vs MA50 (%) | -1.9994 |
| MA200 | 333.6977 |
| Close vs MA200 (%) | -13.0470 |
| RSI (14, Wilder) | 54.2413 |
| MACD (12,26) | -4.4583 |
| MACD signal (9) | -6.3184 |
| MACD histogram | 1.8601 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GOOGL': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 290.1600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.7151 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 8.8413 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 9.4590 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -7.0451 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -5.2778 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.0068 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 24.5064 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0079 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3092 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.8678 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5701 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.0523 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2589 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.6534 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0055 -> Negative risk-adjusted return.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.2413 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.8601 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.9994 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -13.0470 -> Clearly below the moving-average trend level.

## TAILWINDS

### Alphabet Stock Jumps as Google Unleashes New Gemini AI Model
- Summary: Alphabet Stock Jumps as Google Unleashes New Gemini AI Model
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxQVlJTdmpTVV8xVk10WXVYMjhkUW9yM0J2ZVRzVHlRV1p0WkxlSmpteHNrTDVVd0xZUXZERHVMaUcwa3VQOHZoYWJZYi1wT2tPSnlwd3A5Vkk3YUVnNFpvUkFXQWk0STdkQ1RvN2l6ZXNmNS1DT19RTDZ1bnJtSWdhWEdLQnFfVTQtUG9JUE0tcm1LOVpVakFnTGtEQjJVZFU3ZHlWcVBNNXZ3aTA0MHpMbm1rbjlGLUFqelhkNQ?oc=5>

### Alphabet (GOOGL) Stock Could Be Undervalued After $1 Billion FTC Settlement
- Summary: Potential undervaluation after FTC settlement may boost investor confidence.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNT0t2ZjYxUkJQZ2lSYWJNTjltTWo1LUZSSENnU25BU0xHUzdPUy0xZDdVeFFZcm9kcVpmVjBBZVFJSndfTVhrLXZNQ2xUZnFKdHdpeXRudHpvb2M0UVFnaTJyNVJfbmc2d2V3YTB1MXd4cDdCenFtT25DX3FRWXFPdThpVkFfbU9PZW53Wl95aVlYdkY2ZzhUaUU3Mm9sRnRvd0FnV2FB?oc=5>

### Alphabet (GOOGL) Rises Higher Than Market: Key Facts
- Summary: Alphabet shares climb above market average, indicating investor confidence.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNVGppckNYMGRYSmd3ZFN4SlhPc3NQMzZueE9kb2t2Qk1QUkNmWDd4cG5ya2ctanhPS2lKU3o2MUR1cHRVc0ZDcjNrQlhQXzRJZ3pYYTMtR3MzNGZ0cllpTVFZV3BmbWMzbk1NVDZfLUtWbENFU01DSWZqXzZBbkNjMmVVaDFRM3ZBOFNiLTM1cFlnTVV6ak5TbFZXR3JRNXB5?oc=5>

### Why Alphabet Stock Rallied on Monday
- Summary: Alphabet shares surged after positive market sentiment around its new Gemini Helium AI model.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOLVU1NUVFNlZOZW55R1dubXRsM0RzdTZpN0YyNjcyWTZDdmJOWjAtRVJoei01S2I1Mlpqc1ZNeUdlV0JudVVvWUNERVp6TGMzajl5LXVSSXJ0c1hDMmFvTkV4UTI1MmlqUUl5RWpJNHVlVUtkNEhRVWpqVjFBdVZTX1czZFN1Y19HdFN5d0VzdndmemY1T0lCem5DalR5SzQ?oc=5>

### Alphabet Vs Anthropic Stock: Why A Top Analyst Favours Google - TalkMarkets
- Summary: Analyst comparison highlights Alphabet's strength over Anthropic, boosting investor confidence.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiO0FVX3lxTE9GazRxWkpyaXFoeTd5Yk1kVl9mR3pLYjR2X3NudmlWV0tHUlZNVnc2amh2NTRVMUlZQm9R?oc=5>

### Alphabet is Overvalued at 18.84X P/E: Buy, Sell or Hold the Stock?
- Summary: Valuation analysis suggests Alphabet may be overvalued, prompting mixed investment advice.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxPX2VmRnYwTFRxdWdLN0JCY2lXT0hveThndWk5QkNIUkJFcERrUEx6TVl4cVlQNGdDV3ZnRTdPMG9rLXlEQmp4Q2pDdkdJbjdCalZNdUNNYk0wVWN0Vktkbm50dFU5OGtlLUwxbnBPYnlmdjg3c0NKR29va2tndVVuR2dTMUo1YThIVGp2S1V0RWZtaG8zRHc1WXFIb21uZDRhc0dBb09ENjRnT3RlWjBpQmpybDFjaFhheTh4Sm9BVUotSHRFc3RHRDNNYTlxMmpEQ09mcjNnUXBLUXpOOHNZ?oc=5>

### Why Alphabet (GOOGL) Stock Is Up Today: New Gemini Helium Model
- Summary: Alphabet shares rise due to excitement over the new Gemini Helium AI model.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNclNWb21NeXNtMW9yRlpSdWhucTZNQWJSNXdiY1FicnFOVW1iU1ZSNXNwa3hpR0pKeE1OYVdqZDlQb2VyN1hCV2pSSEtta3I3LVhaUVN3cFFJY2dlckZwOWNfM2k2bThCM3VFMnBlT3pyZWdaY1A2Y2sybW94QnFlNVZONm1FNXl2Wm04VTFZRkFtTTVIbFBfLURRN1lwUzhJ?oc=5>

### Stock Market Today, Dec. 21: Google Parent Alphabet Rises on Praise for Gemini Helium AI Model
- Summary: Alphabet's stock gains as market praises its Gemini Helium AI model.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi5wFBVV95cUxPTjJBYlUyV3JQZjBXS1A5WVNpRzkwd1NkVVBYRS1KSGJjaTF0cU5DbFFGaWVIVW1CNWpOVHhseXNfTDFkaEF0WFBLYU5fVF9OZTJJakV6a3RzVWtwYWlXSzN5UElCajR2YXh4cmlKSnV4Y2t1M1hSRXQ3WFVQbzNNSllsV3V1UU1TZkFXSmRCRUlaRFRtNmlUbldXWEtUbk8yQkNvdWlmYklZMkZQTThCN2c2X0YtUFpvcEVDaHh4N01rSm1Wd2RRUEJJUTAwVlRFb2pQaHpCRkpUb3I3SVUxYTZVRWM5b28?oc=5>

### Warren Buffett Says Alphabet (GOOGL) Can Beat 95% of Wall Street Stock Picks
- Summary: Warren Buffett endorses Alphabet, suggesting it outperforms most Wall Street picks.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiakFVX3lxTE40R1U3Z3VCQnU1TmJ2ZjI5bkNFTlgxdmFFQTdoY3F1bEhlZWxWZG9hVTlGbm5DNG5UdVh6djhRVmRqZWJrWkp3blFkUGtHaU9zamJNNEUyc21Sb0t1RXY5S0F2anFET0Q5QWc?oc=5>

### Google’s Cloud Business Could Change How Investors Value Alphabet
- Summary: Alphabet’s cloud segment may reshape investor valuation, signaling potential upside.
- Date: 2026-12-21 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQT0NzZVpySER4eG1wVGZha25uVDllQVFDamxHVG02Rnl0Ni1adWdhMTV2OUg4QXI0SC1xdnU1ZFNQdGV5dmZoYWM3OVJaV1c5cnBFZjkwTjIwdmU4YVo3c1NCYVlPQjQ3VDRDYlJrUm5ncUxhRzc4SFkzcWhBVFFIM3dDNTRIblVNUUVhNnloLUF1SE1INzFaRjJWZkc0NGhadWV1c3JuZ2EyMWRZ?oc=5>

### Google Stock Has A History Of Big Comebacks. Will AI Spoil The Party?
- Summary: Speculation on AI’s effect on Google stock, hinting at possible volatility.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxQcEhqSlFDR3JJWkxSSklhM0F0Y1J3OUlpU2s1dy1qeUNkbl94SUpBYVBqaDlwdHVyNnpuczVuUXZxLTFqY3NCSUN5UVNtWnNaMDFBTDFXaElhZUZRR0kzQ2NxS19aVzRyYkt1ZUJwMmFPaUEwQ1d2U1N4UmV5eHlZd3FfSXVhc0ZDTkRmRQ?oc=5>

### Google's Cheaper Gemini Helium Lifts Alphabet Stock as Cloud Backlog Hits $561 Billion
- Summary: Launch of Gemini Helium boosts stock; cloud backlog growth signals strong demand.
- Date: 2026-12-21 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxOYlQzNzV5c3lKa01CWER5bWNKc1NfQnpXT3JBLWV0bnh6eFhCUDVieVR3RjAySWY3Zi1SOXpFLVdlVkdwbEswY0o5dnJaVXBlbU9QSXFqbFVHZW11M1dZcGRxdWxReVNVaUhxdXhSaUFGaGdPZFVKdzU0WmV4VVp1dWJtVXNTSFRNZXZOVmxtcjdIcTFaR2czT3FXVDg4NE1jUUpNVHZQUVhyX1lrRENxREh1MHZNdS1QcGVBUXFqeVNkaF8yQlR5d0xnRFdpOXpmaTc4VDZNZFRjNGVob0E?oc=5>

## HEADWINDS

### Google Stock Suffers Worst Crash in 22 Years. What Happened?
- Summary: Google Stock Suffers Worst Crash in 22 Years. What Happened?
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTFBIdFFVS21ocVJ4OE8yV25ZdThWM18xdmNUS0U3MTZVMFVsMzNWOG52N25oRHlxenpLMFVON19ZdS1NRVZYY3I4S21zSS1VbWZOam9LM1A0RjVFN3NMcXFoeHJsVW5xY0p1RzJINkN3NTBmWmIzb1J2NGNR?oc=5>

### Alphabet Stock Breaks Down Ahead of Q3 Earnings: Could GOOGL Fall 30%?
- Summary: Alphabet stock may drop significantly before Q3 earnings release.
- Date: 2026-12-19 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMidEFVX3lxTFA5em5wVEFCX1hDblFxYXI1WVdpVzFYNHFHUTlsQWpmb0NCbmpEWVN4OEQ5UDNYTjJDTmJXN3NQRzMxLVpwUmczWWUyQVROTmhsaVFfWHJmWG5SQWxOTDBEbmtsYkduTzR2T29sd3VwUHZhajBo?oc=5>

### Alphabet Stock Has Had a Volatile Ride in 2026. Here Are 3 Takeaways Before 2027.
- Summary: Alphabet stock has shown volatility in 2026, indicating potential risk.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQdzZNWkdRaTZWdlAwZ2hlc2cwWkdkUkhDTVVsRkhKMEpyc01OZ1JBdy1HYWVYSjU2cldfVU5mLW5iWC1PMHNoU0JKOXVPRXdmbHFYTVZIMC0tb3VsbGp6Qk9aVFp6SzhRSmpjaHBFbGlqeVBUQkZXOFRDZXdkRFctMWxWN0JGTG4tc2hJc2hOUExXelBJaC1qeUNXRFl4UQ?oc=5>

## CATALYSTS

### Alphabet’s stock gets a much-needed jolt from rapid-fire AI launches
- Summary: Alphabet’s stock gets a much-needed jolt from rapid-fire AI launches
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxOV2RnZ1FyelBaWDJTNVFZaldTOElTQTIwMzJCa1h5LW43bVNrUnJrX2J4TnpPMUNtcEs4cFR6b0JPLUJWYmhueXhzSk95ekp5Rk1qbkR6MEpoSTRMM3plcnRyd3IxVlQtRHBid09hRy1rajE1VDlzcWFkaUtuT1EwblViVXBsZVpENlViaU1MQWR5eE1oZkMzZGpWT2NOWGNZcnN6VE16YXVzZFNhQUU0?oc=5>

### Alphabet's Shares Are Down 16% in 2026, but 1 Analyst Thinks the Stock Has 27% Upside. Time to Buy?
- Summary: Alphabet's Shares Are Down 16% in 2026, but 1 Analyst Thinks the Stock Has 27% Upside. Time to Buy?
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxPWmdjX1NmQmlESjdpNjloazRQOTg4ZWV3NzRpcHpzR1BWcmNlcV9lVVIzNV9TQl9obGtQSHJPWFNXaFZnSlZzVkJWY3ZEdXUwMWRQWEYyemI0bXFSOGw0VGVBMWFPTUtBS3J2YjV2WXliaUJmZ3NiQ3dxcUJzUF9fWUZsV3BRc2pxMFMzVHA3eUpoWDcwQXc1RkNoRFVlWnc4dm5abGluRnJUazVrMmRraTZ6WkZRdw?oc=5>

### Alphabet Stock Rallies as Gemini Launch Reignites AI Optimism
- Summary: Alphabet Stock Rallies as Gemini Launch Reignites AI Optimism
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPRGxfaXYwLWM2YTNvTm42RVNzYkl2eXFPeDVrcVlyZmNyVDhOdzN5anE0Ukc3dVZLQko4ZVpINERJNUdobU0wRV81Vnp4RkJXcFJQMThkc3ZDV0hPTVVWZ0xHOFJ6VlZBWUJ2MzUxSzdWYkFILVJBYVY4aUhVQ3REYWRRNktGOXc1ZzZHYUVaUXZLTl9FRkNxWDZxaWdlZm9fYTZmeDZ6ZDN1WDV6TGxPaHlOLVZMRlZnRnBWNkdoSQ?oc=5>

### Alphabet’s AI Chip Business Could Send GOOGL Stock Back Above $400
- Summary: Alphabet’s AI chip venture may lift GOOGL shares above $400, signaling growth potential.
- Date: 2026-12-16 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQeEhZYnJCOVR3Vmc0TEFpMG1GM29YaDl6U3VsdkRYWEVBMzNRb2IxelRVNmZZaXVYS3RHN2FESVVBd0luMUdjVFBLLXBMTkg4U1U1RTFVeGZveE5QQ2h2dTYwVW53ekUyTkRFWkJEUERkcGJzQ3QzaXB0OW1wQ0JLVDdXclZTT0pGTTc0YWktaXBPX29OOS12czRFOA?oc=5>

### Stock Market Midday, Dec. 21: Markets Edge Higher, Google's Gemini Helium Lifts Alphabet
- Summary: Alphabet's Gemini Helium product launch boosts Alphabet's market perception.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxNaUlPeHBucmtlSGl6UGtwZFhSVld3clJlUU5yeGVXLVRZRGYtUDhzc1YxOG9wcnNpNTFhajljYXplWVlnMGRCbjNaV19zWmpMdjZ0OWVaRmt0Y0dCZUdyTl9LRzNWVjNKRWN4d1poMmdXaU96dXhtV2ZZZ0wyMUtIaF9EOW4zdE1wX3lzRFZNY3duQWk1ZEhrcGpqeHVfMzZBei1fSkgyUTl2ODVwVWpvcUR3MXZHQQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GOOGL** | **N/A** | **N/A** | **N/A** | **N/A** | **N/A unknown currency** | **-5.28** |
| META | N/A | N/A | N/A | N/A | N/A unknown currency | 10.04 |
| MSFT | N/A | N/A | N/A | N/A | N/A unknown currency | -4.81 |
| AMZN | N/A | N/A | N/A | N/A | N/A unknown currency | 18.59 |

Peers fetched as_of: 2026-12-21; GOOGL reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-29
- Revenue (latest available single quarter): 127,577,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 26,468,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1652044/000165204426000084/goog-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMivAFBVV95cUxQVlJTdmpTVV8xVk10WXVYMjhkUW9yM0J2ZVRzVHlRV1p0WkxlSmpteHNrTDVVd0xZUXZERHVMaUcwa3VQOHZoYWJZYi1wT2tPSnlwd3A5Vkk3YUVnNFpvUkFXQWk0STdkQ1RvN2l6ZXNmNS1DT19RTDZ1bnJtSWdhWEdLQnFfVTQtUG9JUE0tcm1LOVpVakFnTGtEQjJVZFU3ZHlWcVBNNXZ3aTA0MHpMbm1rbjlGLUFqelhkNQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNT0t2ZjYxUkJQZ2lSYWJNTjltTWo1LUZSSENnU25BU0xHUzdPUy0xZDdVeFFZcm9kcVpmVjBBZVFJSndfTVhrLXZNQ2xUZnFKdHdpeXRudHpvb2M0UVFnaTJyNVJfbmc2d2V3YTB1MXd4cDdCenFtT25DX3FRWXFPdThpVkFfbU9PZW53Wl95aVlYdkY2ZzhUaUU3Mm9sRnRvd0FnV2FB?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNVGppckNYMGRYSmd3ZFN4SlhPc3NQMzZueE9kb2t2Qk1QUkNmWDd4cG5ya2ctanhPS2lKU3o2MUR1cHRVc0ZDcjNrQlhQXzRJZ3pYYTMtR3MzNGZ0cllpTVFZV3BmbWMzbk1NVDZfLUtWbENFU01DSWZqXzZBbkNjMmVVaDFRM3ZBOFNiLTM1cFlnTVV6ak5TbFZXR3JRNXB5?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOLVU1NUVFNlZOZW55R1dubXRsM0RzdTZpN0YyNjcyWTZDdmJOWjAtRVJoei01S2I1Mlpqc1ZNeUdlV0JudVVvWUNERVp6TGMzajl5LXVSSXJ0c1hDMmFvTkV4UTI1MmlqUUl5RWpJNHVlVUtkNEhRVWpqVjFBdVZTX1czZFN1Y19HdFN5d0VzdndmemY1T0lCem5DalR5SzQ?oc=5
- https://news.google.com/rss/articles/CBMiO0FVX3lxTE9GazRxWkpyaXFoeTd5Yk1kVl9mR3pLYjR2X3NudmlWV0tHUlZNVnc2amh2NTRVMUlZQm9R?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxPX2VmRnYwTFRxdWdLN0JCY2lXT0hveThndWk5QkNIUkJFcERrUEx6TVl4cVlQNGdDV3ZnRTdPMG9rLXlEQmp4Q2pDdkdJbjdCalZNdUNNYk0wVWN0Vktkbm50dFU5OGtlLUwxbnBPYnlmdjg3c0NKR29va2tndVVuR2dTMUo1YThIVGp2S1V0RWZtaG8zRHc1WXFIb21uZDRhc0dBb09ENjRnT3RlWjBpQmpybDFjaFhheTh4Sm9BVUotSHRFc3RHRDNNYTlxMmpEQ09mcjNnUXBLUXpOOHNZ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNclNWb21NeXNtMW9yRlpSdWhucTZNQWJSNXdiY1FicnFOVW1iU1ZSNXNwa3hpR0pKeE1OYVdqZDlQb2VyN1hCV2pSSEtta3I3LVhaUVN3cFFJY2dlckZwOWNfM2k2bThCM3VFMnBlT3pyZWdaY1A2Y2sybW94QnFlNVZONm1FNXl2Wm04VTFZRkFtTTVIbFBfLURRN1lwUzhJ?oc=5
- https://news.google.com/rss/articles/CBMi5wFBVV95cUxPTjJBYlUyV3JQZjBXS1A5WVNpRzkwd1NkVVBYRS1KSGJjaTF0cU5DbFFGaWVIVW1CNWpOVHhseXNfTDFkaEF0WFBLYU5fVF9OZTJJakV6a3RzVWtwYWlXSzN5UElCajR2YXh4cmlKSnV4Y2t1M1hSRXQ3WFVQbzNNSllsV3V1UU1TZkFXSmRCRUlaRFRtNmlUbldXWEtUbk8yQkNvdWlmYklZMkZQTThCN2c2X0YtUFpvcEVDaHh4N01rSm1Wd2RRUEJJUTAwVlRFb2pQaHpCRkpUb3I3SVUxYTZVRWM5b28?oc=5
- https://news.google.com/rss/articles/CBMiakFVX3lxTE40R1U3Z3VCQnU1TmJ2ZjI5bkNFTlgxdmFFQTdoY3F1bEhlZWxWZG9hVTlGbm5DNG5UdVh6djhRVmRqZWJrWkp3blFkUGtHaU9zamJNNEUyc21Sb0t1RXY5S0F2anFET0Q5QWc?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQT0NzZVpySER4eG1wVGZha25uVDllQVFDamxHVG02Rnl0Ni1adWdhMTV2OUg4QXI0SC1xdnU1ZFNQdGV5dmZoYWM3OVJaV1c5cnBFZjkwTjIwdmU4YVo3c1NCYVlPQjQ3VDRDYlJrUm5ncUxhRzc4SFkzcWhBVFFIM3dDNTRIblVNUUVhNnloLUF1SE1INzFaRjJWZkc0NGhadWV1c3JuZ2EyMWRZ?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxQcEhqSlFDR3JJWkxSSklhM0F0Y1J3OUlpU2s1dy1qeUNkbl94SUpBYVBqaDlwdHVyNnpuczVuUXZxLTFqY3NCSUN5UVNtWnNaMDFBTDFXaElhZUZRR0kzQ2NxS19aVzRyYkt1ZUJwMmFPaUEwQ1d2U1N4UmV5eHlZd3FfSXVhc0ZDTkRmRQ?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxOYlQzNzV5c3lKa01CWER5bWNKc1NfQnpXT3JBLWV0bnh6eFhCUDVieVR3RjAySWY3Zi1SOXpFLVdlVkdwbEswY0o5dnJaVXBlbU9QSXFqbFVHZW11M1dZcGRxdWxReVNVaUhxdXhSaUFGaGdPZFVKdzU0WmV4VVp1dWJtVXNTSFRNZXZOVmxtcjdIcTFaR2czT3FXVDg4NE1jUUpNVHZQUVhyX1lrRENxREh1MHZNdS1QcGVBUXFqeVNkaF8yQlR5d0xnRFdpOXpmaTc4VDZNZFRjNGVob0E?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTFBIdFFVS21ocVJ4OE8yV25ZdThWM18xdmNUS0U3MTZVMFVsMzNWOG52N25oRHlxenpLMFVON19ZdS1NRVZYY3I4S21zSS1VbWZOam9LM1A0RjVFN3NMcXFoeHJsVW5xY0p1RzJINkN3NTBmWmIzb1J2NGNR?oc=5
- https://news.google.com/rss/articles/CBMidEFVX3lxTFA5em5wVEFCX1hDblFxYXI1WVdpVzFYNHFHUTlsQWpmb0NCbmpEWVN4OEQ5UDNYTjJDTmJXN3NQRzMxLVpwUmczWWUyQVROTmhsaVFfWHJmWG5SQWxOTDBEbmtsYkduTzR2T29sd3VwUHZhajBo?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQdzZNWkdRaTZWdlAwZ2hlc2cwWkdkUkhDTVVsRkhKMEpyc01OZ1JBdy1HYWVYSjU2cldfVU5mLW5iWC1PMHNoU0JKOXVPRXdmbHFYTVZIMC0tb3VsbGp6Qk9aVFp6SzhRSmpjaHBFbGlqeVBUQkZXOFRDZXdkRFctMWxWN0JGTG4tc2hJc2hOUExXelBJaC1qeUNXRFl4UQ?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPVjByY3pSNUZERzRESTcyX2hvREhSZ2JHa2x4bGVRQ0VPczlXTjNZb0l5MkswQkZrSFlaRG1LRXNKZmI1NVdoZXNDQmY5ZmpVSVhTb0xFSmtYaXZRV1p4VUFrOG5BVmJCak9ycDBzN3ZSazYxMVVRQ1prMHpEM2lNZjJjQXBZcWRiRmtHcE5FYkFMeW01WEJZaEFoQThKR05rSG1HcVRwTWRSZw?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxOV2RnZ1FyelBaWDJTNVFZaldTOElTQTIwMzJCa1h5LW43bVNrUnJrX2J4TnpPMUNtcEs4cFR6b0JPLUJWYmhueXhzSk95ekp5Rk1qbkR6MEpoSTRMM3plcnRyd3IxVlQtRHBid09hRy1rajE1VDlzcWFkaUtuT1EwblViVXBsZVpENlViaU1MQWR5eE1oZkMzZGpWT2NOWGNZcnN6VE16YXVzZFNhQUU0?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxPWmdjX1NmQmlESjdpNjloazRQOTg4ZWV3NzRpcHpzR1BWcmNlcV9lVVIzNV9TQl9obGtQSHJPWFNXaFZnSlZzVkJWY3ZEdXUwMWRQWEYyemI0bXFSOGw0VGVBMWFPTUtBS3J2YjV2WXliaUJmZ3NiQ3dxcUJzUF9fWUZsV3BRc2pxMFMzVHA3eUpoWDcwQXc1RkNoRFVlWnc4dm5abGluRnJUazVrMmRraTZ6WkZRdw?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPRGxfaXYwLWM2YTNvTm42RVNzYkl2eXFPeDVrcVlyZmNyVDhOdzN5anE0Ukc3dVZLQko4ZVpINERJNUdobU0wRV81Vnp4RkJXcFJQMThkc3ZDV0hPTVVWZ0xHOFJ6VlZBWUJ2MzUxSzdWYkFILVJBYVY4aUhVQ3REYWRRNktGOXc1ZzZHYUVaUXZLTl9FRkNxWDZxaWdlZm9fYTZmeDZ6ZDN1WDV6TGxPaHlOLVZMRlZnRnBWNkdoSQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQeEhZYnJCOVR3Vmc0TEFpMG1GM29YaDl6U3VsdkRYWEVBMzNRb2IxelRVNmZZaXVYS3RHN2FESVVBd0luMUdjVFBLLXBMTkg4U1U1RTFVeGZveE5QQ2h2dTYwVW53ekUyTkRFWkJEUERkcGJzQ3QzaXB0OW1wQ0JLVDdXclZTT0pGTTc0YWktaXBPX29OOS12czRFOA?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxNaUlPeHBucmtlSGl6UGtwZFhSVld3clJlUU5yeGVXLVRZRGYtUDhzc1YxOG9wcnNpNTFhajljYXplWVlnMGRCbjNaV19zWmpMdjZ0OWVaRmt0Y0dCZUdyTl9LRzNWVjNKRWN4d1poMmdXaU96dXhtV2ZZZ0wyMUtIaF9EOW4zdE1wX3lzRFZNY3duQWk1ZEhrcGpqeHVfMzZBei1fSkgyUTl2ODVwVWpvcUR3MXZHQQ?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxOMEVMS0RudHhLWDRCSWhQRERydDdEV1pCNzlOYkpXQUw0ZGtXSEpPVnA0WVBWRkFCZ2dSeGprWm9aMFo3c0k2aGRJQnlPUi1CYUlwbl9ZakRMVVp4Q293Wjd2NkxZYXBUR0lzQ0pEYTlhVkFyb1lwcU9TZmpPamROUWRha2RQcGJYaFREUmszNFQ2cHdhSjhTUTdyYXJkUjR6YmdWT0dVYWZZWHFYdGdOaC1nRVVuWGo0SV93YUowUWlkVzYzeHVrNzE0NlFPYzBXOUotSHhocXZWR3RhWXc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
