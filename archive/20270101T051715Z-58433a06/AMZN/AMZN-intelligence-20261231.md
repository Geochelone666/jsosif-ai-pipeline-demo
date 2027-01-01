# AMZN Intelligence Report

- ticker: **AMZN**
- Report as_of: **2026-12-31**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/AMZN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMZN/key-statistics/
- AI analysis snapshot as_of: **2026-12-31**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-01T05:30:42.485371+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 3, 'ai': 17, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261231T045607Z-fd6afa06/AMZN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 12 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-12-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 270.0200 |
| Return 1D (%) | -0.6695 |
| Return 1W (%) | -1.5280 |
| Return 1M (%) | 4.3596 |
| Return YTD (%) | 16.9829 |
| Return 1Y (%) | 16.9829 |
| Annualized volatility (%) | 35.0217 |
| Beta vs SPY | 1.2158 |
| Max drawdown (%) | -19.6419 |
| Sharpe (rf=0) | 0.6211 |
| Downside deviation (rf=0, %) | 21.5677 |
| Sortino (rf=0) | 1.0085 |
| Historical VaR 95% (1D, %) | 3.2284 |
| Historical ES 95% (1D, %) | 4.1300 |
| Correlation vs SPY | 0.5516 |
| Tracking error vs SPY (%) | 29.4136 |
| P/E (trailing) | 21.83 |
| P/B | 4.76 |
| EV/EBITDA | 16.93 |
| Revenue growth (%) | 12.10 |
| Forward P/E (estimate) | 24.70 |
| Gross margin (%) | 51.37 |
| Operating margin (%) | 13.09 |
| Return on equity (%) | 27.42 |
| Free cash flow yield (%) | -1.19 |
| MA50 | 258.8992 |
| Close vs MA50 (%) | 4.2954 |
| MA200 | 252.1171 |
| Close vs MA200 (%) | 7.1010 |
| RSI (14, Wilder) | 57.9233 |
| MACD (12,26) | 4.4119 |
| MACD signal (9) | 3.1803 |
| MACD histogram | 1.2316 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMZN': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 270.0200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.6695 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.5280 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 4.3596 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 16.9829 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 16.9829 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.0217 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.5677 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0085 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2284 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1300 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5516 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.4136 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2158 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.6419 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6211 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.7014 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 51.3740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 13.0870 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 27.4160 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -1.1895 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.8286 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.9233 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.2316 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 4.2954 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.1010 -> Clearly above the moving-average trend level.

## TAILWINDS

### Amazon Stock Has Been In a Trading Range - How to Play AMZN Here
- Summary: Amazon shares remain within a trading range, offering potential entry points for investors.
- Date: 2026-12-27 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPdTlZTnR2bzJsN0JCQm0zUXZDaEJLSmxWb3NlWVVBWkc3SWxDTHlKVl94NjdFYmtBNml0SDhHYUk1emoxczRIRjA2S1RHVmZlNERRVW5JbWJYM3UwV0RNUHQxVXI0bUZNcnpnMDRYTDNyZk9VWkY5Um9EWlMxVm84N2dNZElVcV9qX08tek80WmVKUlh6SWZnOXI0MTlHb0hDYm5zRGlHSWp4UQ?oc=5>

### Amazon Stock (AMZN) Looks Cheap for a Cloud Business Growing This Fast
- Summary: Amazon’s cloud growth suggests undervaluation, indicating potential upside.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQd3IweENTN3k0SlZJbFU4anFoXy15cEkzeFZIdFBaRGo5cXQ4MVFZeDNiSklFV2dUSEdibl9ISEZPRE9RejNEazdLaEM1ZUpWRlZubVNZSDZ0dEVnS3JWMHFnd2lOMXBXalJLS1dFZVpVLVM0Nm15YmR2ZWpoR251WFRTcDJ6OUZwZVJ4bGFJa1ExcVBOcWExODVn?oc=5>

### Amazon Just Locked Up 20 Years of Nuclear Power. Here's the Stock to Research Before Investing More in AMZN
- Summary: Amazon invests in 20-year nuclear power, signaling long-term energy strategy and potential cost savings.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxPWWNxZF9iNmlNdE5NMkY4YXA4MGtQLVZPdXNMcU9PYTQxWjhwaFpCdkk1elRuTWdZTGI4ajhiWk1NYUN0Z3BFeWhMNjNFLXNsbWdXQWpSWFVRaGF3YnExLWpndF9mVGRiQ0MxNkxHQnlyREF6YmNESkFmQTZjS080ZTJCYTVSMlpJNDBScDhIdHRTUjItSHVKSXcza2lxRHNzR0dLSWEyOUthbGZFSzVRbGp5SnhjSFU3ZEpNNDF6TXhnTVNwY2tSNkFwRnNRQ2drZV9oQlByY0I0YzBYVWh2NHl0dw?oc=5>

### Can AWS Growth Keep Driving Amazon Stock as AI Demand Climbs?
- Summary: Analyst question on AWS growth sustaining Amazon stock.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxObk8tMG5PMkVOZlQweXRSbnp6MkNDcmNHWWxrb3FmRzhFcjVKVnVOd1BsMGJDRy1qeVBZNDZSVXBtN0pKQXBkVm56TlhFczhkbVlCWVYxZzNHdm5RbENRaVE1OTV1WHlMbEYySEVnX3ZqdVI2UjJIRERlOXFISnoteVZHZkMteTM1aVJvS21ZSzJNYnBpeE9veE1Kbmp1TkdqZ3dDYU01Qk9pVFkxcGtoVjFYSk5yRjg?oc=5>

### Microsoft, Palantir, Apple, CrowdStrike and Amazon are Dan Ives’ top tech picks for 2027 (MSFT)
- Summary: Analyst lists Amazon among top tech picks for 2027.
- Date: 2026-12-30 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxOaFdWTHpoeUdhQ0hBZDFLLWV2VXZkRnpCYTF6UG5aMTlpSjN0N3QyWDJrRUpMZlBrd3hDWkpHWXI3VzExX3RQWjJzdHZaNlhLbF9iTWlfNTR2NnhqRmZjekJLWXNPOVBQUDNxMWN2WjZRNnVwUTV1VzZFQXpaTkpub0hIQ1NLd1FkOTdVd3F2bEcwdWV2aF9CV1kzTld1TEZjRktLRUczQlJJUVE4aEM5cG9oTGtNblB6VDFMVDF3TQ?oc=5>

## HEADWINDS

### AMZN Stock Alert: What to Know as Claude Forecasts Amazon Layoffs in 2027
- Summary: AMZN Stock Alert: What to Know as Claude Forecasts Amazon Layoffs in 2027
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE5kemNqaF90RzdMemcwOXdTRE5BYlI2Mk1va1BkbG1GdTNzaUs5Ql96OHRSQmEtNXFwNmJMQjNyazJZOG1HQU14ZWpsaHlyd2hoVW5jdnhUR2k?oc=5>

### Amazon Stock (AMZN) Slips amid a Highlight of the E-commerce Giant’s Investments in Wyoming
- Summary: Amazon Stock (AMZN) Slips amid a Highlight of the E-commerce Giant’s Investments in Wyoming
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQTFdfYzFNQ0ZZc2w2dWtLWktWNDNEdTZPZ19fZURLeWRfMVoxSGRmdUw4QUZfeVhaZTJZakc2VFc0Z3BhMWxRcWg5S2RUbk5TTXRwV2VBT0xRN0pKYXlJeTU3ZDRsblprTGFZYVE1YXo4QXhOb1RPQllMaE00SS1FOTN2QWo4Y3BCeXRZWkdrLVdiLURYS3ZpVTYxTVBCY29oZ1dacnkzZ19yMFF1T0V2ZFc4ak1KdzVGd3c?oc=5>

### Amazon.com (AMZN) Shares Rose Even As Profit Fell
- Summary: Amazon.com (AMZN) Shares Rose Even As Profit Fell
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPTTZNMzVham1sYmpBNXdIRnFRTlJYZTNUbmpOUXFTWUgtMlpGMG1hemxpaDd2Q2JuYURVOE1YVUMzeDVvcWYyQkkzY0ktLWxuNzNadlU3TnpuRzFObFhwVHBhTHZwMWVhQ213RlE2eWR4VGpKa1Y4U3BudmVwUDdGckNXSDVRbVpXREw2MEJVanNaOHZWcHRR?oc=5>

### Amazon: Wall Street Wants Spending Cuts-I Don't (NASDAQ:AMZN)
- Summary: Analysts urge spending cuts, signaling potential cost pressure.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOT1hrUVFjbFpCT3pYaFNDTnZmYjZpS0hSOWk2aE5VbWY5RFI0emlDSVpaSGhiMTFHSXV1akZZal96Y3kzNi1jN2xtMzc4N0d1WmN1ZUcyXzNPZVRfTnZPRDk3RjdvamJEcW9Ic0xlelhLYlQxajloanJLZWM3NWZROXNjUUFGRDFtWVlhVkdxQQ?oc=5>

### Why Is Amazon Stock Down? AMZN Falls 0.1% to $274.04 (Dec 28)
- Summary: Recent price dip reflects short-term market volatility.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxQSzBoMTVDeWZBeC04T2tYZng2OWFkVS1FWVd1OVQtanA1Uy1sUXUyMjVXOVhuQkFTVU5WT2JkWjNCWVpkdXNRY1RuT2w5bnk5Qm81RlpqQ01tYkJoSktDTnBudXhLVG1KdWJqeFdMamIxOEszUkVzbXpXTjVhQ1JNag?oc=5>

## CATALYSTS

### Amazon shares are doing something unusual
- Summary: Unusual activity in Amazon shares noted.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxPY2F0Yzlqd1YzcEtiVURIZ2hqbDZqNXNMSnFtOEJLRlpORjRaeDNaM2hQWHFQdnFHaEhtSEY5VkZBaGFpUmt0bVV4N3hBR2owaVNYM2wyMXM5SjY5VmMyZkJnWTdvWUpZTl9rLVFjZ09ZWlB6WHowemZxQnJ1Wk1sdWY3akPSAYoBQVVfeXFMT3dKY1FWQ0Zoc1V6bnBzdWdscFNvQnZHOGRvZjV4aXJmb213RjlyYTJrQUVtQjRfRnY2ZFNPTV9Jcm9wX0tWY1dmTlYtemxvVWtqY3FtXzE5eVJxU1pMamtjMjlyMDhLRXp3ZngxYzM3ZVdmbFI2X1R6czBnWkl2anVlMzBWRHQ5YXdB?oc=5>

### Amazon: Low Execution Risk In 2027 (NASDAQ:AMZN)
- Summary: Amazon reports low execution risk for 2027, indicating stable operational outlook.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE5oLXZlc3RtcENrMlhPTHpRSHd1eWNfdnN4MXp1Z01CaDVILXJlU1huZU03WnZhcHBXRVhuUXNjSFlNV0dvSU03WGxaMWZSTldob0wwdGI3d1lXdHJHNk5JLXVDMDNRQTlXUmVEUm9SMUN2LWk4NWRxUmk0UmhmdTQ?oc=5>

### Amazon Stock Dips: What's Going On?
- Summary: Amazon shares fell, prompting analysis of potential causes.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOOVZkZDVaSDJZTFlNOEpPTmhJSTM2VnVEcFJtSzJ4bW1pREpwNFlCTG5hajR4V0NfUFIzeHFocDg5Ti05eXZrZGtZU0NfQjdyUFlTbHJwNzM0aHQ3c002NXc3dEplaF9XTzNBX3JYOFZnOFduNDZCZThLN05EaHdRNXhxWXRtZHlRWHljY1llT2NLWEhMS0xCQkk4TQ?oc=5>

### Amazon (AMZN) Stock Could Trade At A Discount To Cash Flow
- Summary: Amazon’s valuation may be below cash flow, indicating potential undervaluation.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNVEV2ck4tdmdtRWFfOXFJX0NuQzRvYTRaWGFieXVDQ2FCQ0laQ1plMURlcFhOSHlmdFh4R3RsOHdqRHBzdVd1dnZ1U0lqb2lWMVowMjVHU2trU0ZoS3dQRFdIRFdDWFRKRXFUVjhzVlpZRmNVS2hyR1RhT1FNTWo3MEJOMVA2Rm55VF9aT2ZVdVJuMENNX2tRSFFn?oc=5>

### Amazon(AMZN) Stock Price Today | Quotes & News
- Summary: Current trading price of Amazon shares reported.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswJBVV95cUxPVmhRVjdvU1VjOUVnU3hFbEtuZlp3RE9hQTZYZkJzazk5ZlU1dWFIbDlkR1pNRFdCZ2JLR0JUU0dhQWdBNWxDOGZGN2dndkRLdHZRdHVWdEJ1Z20zNHczOFljTlJ0ckVZSEswVzBmQU9uR3NzaTNhejlhdVZxaUlnZlA3bnNEU2lZZmRJeERyNW1XN3lSRlQ3SFo2VFdpMHFlNmswRXUzaVhwZm9lQVpNVlBWR3BpY0VUTGY3TXE2dlpUS2NIRElySjk0amVmb3ROcHVDWERteS1mWC1sTld5QlpYN1VsM2VrZEF2Z1JiVmhSOGE0RVBJS1IzSlptcXZNbGsyMXVic2E5aWdHTWFpS0I2ZVdUZFQwTUZ6LWVVOEF5STJnYnA5Z1RReGszU200V0E4?oc=5>

### Amazon: AI And Satellite Struggles Persist, Backlog And Commerce Save The Day (AMZN)
- Summary: Amazon faces AI and satellite challenges, but backlog and commerce support performance.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxNV1JhS3RuVXVJWkIyMjg4MDVDeFVLUWo5VnBfMTVJUDVqSTZxbTJhY0pCV3hCZGFtTDR5SGl2Y1FqOTdvOEZXVlBiTE4wRUlqU3AzU0VvaTM5UzJJM0NCZFFKNmlrclBwLUZUaF8tTVlUZGwwclV5Rkg2TEdyM1lVb1RENGpra2Zna3VZcEFvUU94MkFReF9OVnYySkhfVmMxMExqS1FzSnYxVC1rUlI4OHV1WWE1SGM?oc=5>

### Amazon stock crushes Microsoft, Alphabet, Meta, and Oracle in 2026 as AWS fuels its AI comeback
- Summary: Amazon’s stock outperforms peers, driven by AWS AI growth.
- Date: 2026-12-31 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxQb2Q2eTAyRWQzZWFqX1BuQ2s5S1VYT0QxQ24yUnlOcklZZDRVcDRfMmVtbEthQlpXQUR6UTVyaHVIODdTV0tickZpNVAzMlJqRWFyX0J4OV9FcjNySTl2am4yOFdtZlJ0SDdMN0c3NW5id3RWdW9VTzdPelpCbkh5eU9rN0p1WFE3NmtGZXJ0aF80bEg2QkJyc1Y3OXZYVHctUnFweXM1RVdkSTlxeW1yME9GeHRHa2xzaUItOW5YRENtLUNxU3VqRng4bUdOdGFUQ01zdHdfdWMzYlRrNlRHd2pZS1JPV252RUx4MQ?oc=5>

### Amazon Is Sitting on a $297 Billion Anthropic Jackpot
- Summary: Amazon holds significant value in Anthropic, indicating potential acquisition upside.
- Date: 2026-12-31 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQa1p6N19WRFlFeVYwbTdvd1A4cFNLZ184aFBkd0dnOFdrWDFCZmJFOTh6cWRmUVc3NHRyNVhXWVMxNzhiSG93T2hjd00zUlVZVnRoUjRiMWRhdlNjTXNOcVpOSmhveHVHNWs4YWxBMmlMbWJScUVZOWd2UGhPVHhxSnNLeU94VVRBUTU3RC1DQ1pPVzZoY1U1ajRWbnM?oc=5>

### Amazon: What I Got Wrong About AI Capex (Rating Upgrade)
- Summary: Amazon discusses AI capital expenditure and receives a rating upgrade.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNZGtack5hSTlrWTJLTGpPTzZfSXducm94azQzemt4T3NuYWZaMk5mM2ZZV3hwZXcyM3pycllraTJoN3NkVVI2ajlOb0E3Vlh6YjdEb0tWaTU3eHB3N3BiUlhuZXdTYzZJa2dhSnpCWnpHRVhveFNScEp5SFNrLUgyQ2UtcVdZSFk5UnVfZ0pNbjk2UlJxWmpWZm1n?oc=5>

## RISKS

### Claude AI Predicts 55% Chance of 10,000 Amazon Job Cuts
- Summary: AI predicts significant job cuts at Amazon.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOankzVWtBVGNvNlBZRC1Wel9nSTZ6YVY0OHpGUkoxdTNidUxNaFpsb05nd2h1WDF0ZVNESXVlMllhRkt5T0dIYWFmeUwtU1U3WTlXSl9aTnJoN2dMOGR0R2VwMmRUUExTamRzMTZrU1VTSFVYd0NmUmxsczh5dmZSZTBCRnlYcllHVTNfeWF2YTdBNldSZTJVTg?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMZN** | **21.83** | **4.76** | **16.93** | **12.10** | **2,919,763,279,872.00 USD** | **16.98** |
| WMT | 47.03 | 9.74 | 22.93 | 5.20 | 975,634,694,144.00 USD | 11.52 |
| MSFT | 23.87 | 7.22 | 16.85 | 18.80 | 3,396,072,898,560.00 USD | -4.66 |
| GOOGL | 14.69 | 5.24 | 18.12 | 24.70 | 3,457,687,486,464.00 USD | -9.90 |

Peers fetched as_of: 2026-12-31; AMZN reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-04 (yfinance; expected dates may change)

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
- Filing date: 2026-10-30
- Revenue (latest available single quarter): 201,944,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 20,685,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1018724/000101872426000040/amzn-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPdTlZTnR2bzJsN0JCQm0zUXZDaEJLSmxWb3NlWVVBWkc3SWxDTHlKVl94NjdFYmtBNml0SDhHYUk1emoxczRIRjA2S1RHVmZlNERRVW5JbWJYM3UwV0RNUHQxVXI0bUZNcnpnMDRYTDNyZk9VWkY5Um9EWlMxVm84N2dNZElVcV9qX08tek80WmVKUlh6SWZnOXI0MTlHb0hDYm5zRGlHSWp4UQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQd3IweENTN3k0SlZJbFU4anFoXy15cEkzeFZIdFBaRGo5cXQ4MVFZeDNiSklFV2dUSEdibl9ISEZPRE9RejNEazdLaEM1ZUpWRlZubVNZSDZ0dEVnS3JWMHFnd2lOMXBXalJLS1dFZVpVLVM0Nm15YmR2ZWpoR251WFRTcDJ6OUZwZVJ4bGFJa1ExcVBOcWExODVn?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxPWWNxZF9iNmlNdE5NMkY4YXA4MGtQLVZPdXNMcU9PYTQxWjhwaFpCdkk1elRuTWdZTGI4ajhiWk1NYUN0Z3BFeWhMNjNFLXNsbWdXQWpSWFVRaGF3YnExLWpndF9mVGRiQ0MxNkxHQnlyREF6YmNESkFmQTZjS080ZTJCYTVSMlpJNDBScDhIdHRTUjItSHVKSXcza2lxRHNzR0dLSWEyOUthbGZFSzVRbGp5SnhjSFU3ZEpNNDF6TXhnTVNwY2tSNkFwRnNRQ2drZV9oQlByY0I0YzBYVWh2NHl0dw?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxObk8tMG5PMkVOZlQweXRSbnp6MkNDcmNHWWxrb3FmRzhFcjVKVnVOd1BsMGJDRy1qeVBZNDZSVXBtN0pKQXBkVm56TlhFczhkbVlCWVYxZzNHdm5RbENRaVE1OTV1WHlMbEYySEVnX3ZqdVI2UjJIRERlOXFISnoteVZHZkMteTM1aVJvS21ZSzJNYnBpeE9veE1Kbmp1TkdqZ3dDYU01Qk9pVFkxcGtoVjFYSk5yRjg?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxOaFdWTHpoeUdhQ0hBZDFLLWV2VXZkRnpCYTF6UG5aMTlpSjN0N3QyWDJrRUpMZlBrd3hDWkpHWXI3VzExX3RQWjJzdHZaNlhLbF9iTWlfNTR2NnhqRmZjekJLWXNPOVBQUDNxMWN2WjZRNnVwUTV1VzZFQXpaTkpub0hIQ1NLd1FkOTdVd3F2bEcwdWV2aF9CV1kzTld1TEZjRktLRUczQlJJUVE4aEM5cG9oTGtNblB6VDFMVDF3TQ?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE5kemNqaF90RzdMemcwOXdTRE5BYlI2Mk1va1BkbG1GdTNzaUs5Ql96OHRSQmEtNXFwNmJMQjNyazJZOG1HQU14ZWpsaHlyd2hoVW5jdnhUR2k?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQTFdfYzFNQ0ZZc2w2dWtLWktWNDNEdTZPZ19fZURLeWRfMVoxSGRmdUw4QUZfeVhaZTJZakc2VFc0Z3BhMWxRcWg5S2RUbk5TTXRwV2VBT0xRN0pKYXlJeTU3ZDRsblprTGFZYVE1YXo4QXhOb1RPQllMaE00SS1FOTN2QWo4Y3BCeXRZWkdrLVdiLURYS3ZpVTYxTVBCY29oZ1dacnkzZ19yMFF1T0V2ZFc4ak1KdzVGd3c?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPTTZNMzVham1sYmpBNXdIRnFRTlJYZTNUbmpOUXFTWUgtMlpGMG1hemxpaDd2Q2JuYURVOE1YVUMzeDVvcWYyQkkzY0ktLWxuNzNadlU3TnpuRzFObFhwVHBhTHZwMWVhQ213RlE2eWR4VGpKa1Y4U3BudmVwUDdGckNXSDVRbVpXREw2MEJVanNaOHZWcHRR?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOT1hrUVFjbFpCT3pYaFNDTnZmYjZpS0hSOWk2aE5VbWY5RFI0emlDSVpaSGhiMTFHSXV1akZZal96Y3kzNi1jN2xtMzc4N0d1WmN1ZUcyXzNPZVRfTnZPRDk3RjdvamJEcW9Ic0xlelhLYlQxajloanJLZWM3NWZROXNjUUFGRDFtWVlhVkdxQQ?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxQSzBoMTVDeWZBeC04T2tYZng2OWFkVS1FWVd1OVQtanA1Uy1sUXUyMjVXOVhuQkFTVU5WT2JkWjNCWVpkdXNRY1RuT2w5bnk5Qm81RlpqQ01tYkJoSktDTnBudXhLVG1KdWJqeFdMamIxOEszUkVzbXpXTjVhQ1JNag?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxPY2F0Yzlqd1YzcEtiVURIZ2hqbDZqNXNMSnFtOEJLRlpORjRaeDNaM2hQWHFQdnFHaEhtSEY5VkZBaGFpUmt0bVV4N3hBR2owaVNYM2wyMXM5SjY5VmMyZkJnWTdvWUpZTl9rLVFjZ09ZWlB6WHowemZxQnJ1Wk1sdWY3akPSAYoBQVVfeXFMT3dKY1FWQ0Zoc1V6bnBzdWdscFNvQnZHOGRvZjV4aXJmb213RjlyYTJrQUVtQjRfRnY2ZFNPTV9Jcm9wX0tWY1dmTlYtemxvVWtqY3FtXzE5eVJxU1pMamtjMjlyMDhLRXp3ZngxYzM3ZVdmbFI2X1R6czBnWkl2anVlMzBWRHQ5YXdB?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5oLXZlc3RtcENrMlhPTHpRSHd1eWNfdnN4MXp1Z01CaDVILXJlU1huZU03WnZhcHBXRVhuUXNjSFlNV0dvSU03WGxaMWZSTldob0wwdGI3d1lXdHJHNk5JLXVDMDNRQTlXUmVEUm9SMUN2LWk4NWRxUmk0UmhmdTQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOOVZkZDVaSDJZTFlNOEpPTmhJSTM2VnVEcFJtSzJ4bW1pREpwNFlCTG5hajR4V0NfUFIzeHFocDg5Ti05eXZrZGtZU0NfQjdyUFlTbHJwNzM0aHQ3c002NXc3dEplaF9XTzNBX3JYOFZnOFduNDZCZThLN05EaHdRNXhxWXRtZHlRWHljY1llT2NLWEhMS0xCQkk4TQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNVEV2ck4tdmdtRWFfOXFJX0NuQzRvYTRaWGFieXVDQ2FCQ0laQ1plMURlcFhOSHlmdFh4R3RsOHdqRHBzdVd1dnZ1U0lqb2lWMVowMjVHU2trU0ZoS3dQRFdIRFdDWFRKRXFUVjhzVlpZRmNVS2hyR1RhT1FNTWo3MEJOMVA2Rm55VF9aT2ZVdVJuMENNX2tRSFFn?oc=5
- https://news.google.com/rss/articles/CBMiswJBVV95cUxPVmhRVjdvU1VjOUVnU3hFbEtuZlp3RE9hQTZYZkJzazk5ZlU1dWFIbDlkR1pNRFdCZ2JLR0JUU0dhQWdBNWxDOGZGN2dndkRLdHZRdHVWdEJ1Z20zNHczOFljTlJ0ckVZSEswVzBmQU9uR3NzaTNhejlhdVZxaUlnZlA3bnNEU2lZZmRJeERyNW1XN3lSRlQ3SFo2VFdpMHFlNmswRXUzaVhwZm9lQVpNVlBWR3BpY0VUTGY3TXE2dlpUS2NIRElySjk0amVmb3ROcHVDWERteS1mWC1sTld5QlpYN1VsM2VrZEF2Z1JiVmhSOGE0RVBJS1IzSlptcXZNbGsyMXVic2E5aWdHTWFpS0I2ZVdUZFQwTUZ6LWVVOEF5STJnYnA5Z1RReGszU200V0E4?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxNV1JhS3RuVXVJWkIyMjg4MDVDeFVLUWo5VnBfMTVJUDVqSTZxbTJhY0pCV3hCZGFtTDR5SGl2Y1FqOTdvOEZXVlBiTE4wRUlqU3AzU0VvaTM5UzJJM0NCZFFKNmlrclBwLUZUaF8tTVlUZGwwclV5Rkg2TEdyM1lVb1RENGpra2Zna3VZcEFvUU94MkFReF9OVnYySkhfVmMxMExqS1FzSnYxVC1rUlI4OHV1WWE1SGM?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxQb2Q2eTAyRWQzZWFqX1BuQ2s5S1VYT0QxQ24yUnlOcklZZDRVcDRfMmVtbEthQlpXQUR6UTVyaHVIODdTV0tickZpNVAzMlJqRWFyX0J4OV9FcjNySTl2am4yOFdtZlJ0SDdMN0c3NW5id3RWdW9VTzdPelpCbkh5eU9rN0p1WFE3NmtGZXJ0aF80bEg2QkJyc1Y3OXZYVHctUnFweXM1RVdkSTlxeW1yME9GeHRHa2xzaUItOW5YRENtLUNxU3VqRng4bUdOdGFUQ01zdHdfdWMzYlRrNlRHd2pZS1JPV252RUx4MQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQa1p6N19WRFlFeVYwbTdvd1A4cFNLZ184aFBkd0dnOFdrWDFCZmJFOTh6cWRmUVc3NHRyNVhXWVMxNzhiSG93T2hjd00zUlVZVnRoUjRiMWRhdlNjTXNOcVpOSmhveHVHNWs4YWxBMmlMbWJScUVZOWd2UGhPVHhxSnNLeU94VVRBUTU3RC1DQ1pPVzZoY1U1ajRWbnM?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNZGtack5hSTlrWTJLTGpPTzZfSXducm94azQzemt4T3NuYWZaMk5mM2ZZV3hwZXcyM3pycllraTJoN3NkVVI2ajlOb0E3Vlh6YjdEb0tWaTU3eHB3N3BiUlhuZXdTYzZJa2dhSnpCWnpHRVhveFNScEp5SFNrLUgyQ2UtcVdZSFk5UnVfZ0pNbjk2UlJxWmpWZm1n?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOankzVWtBVGNvNlBZRC1Wel9nSTZ6YVY0OHpGUkoxdTNidUxNaFpsb05nd2h1WDF0ZVNESXVlMllhRkt5T0dIYWFmeUwtU1U3WTlXSl9aTnJoN2dMOGR0R2VwMmRUUExTamRzMTZrU1VTSFVYd0NmUmxsczh5dmZSZTBCRnlYcllHVTNfeWF2YTdBNldSZTJVTg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
