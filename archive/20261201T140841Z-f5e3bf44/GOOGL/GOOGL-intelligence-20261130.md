# GOOGL Intelligence Report

- ticker: **GOOGL**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/GOOGL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GOOGL/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:22:13.974441+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 3, 'ai': 14, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/GOOGL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 15 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 295.1600 |
| Return 1D (%) | 7.3465 |
| Return 1W (%) | 4.6296 |
| Return 1M (%) | 5.4746 |
| Return YTD (%) | -5.5162 |
| Return 1Y (%) | -7.5746 |
| Annualized volatility (%) | 34.4516 |
| Beta vs SPY | 1.2719 |
| Max drawdown (%) | -34.0273 |
| Sharpe (rf=0) | -0.0093 |
| Downside deviation (rf=0, %) | 24.3167 |
| Sortino (rf=0) | -0.0132 |
| Historical VaR 95% (1D, %) | 3.1840 |
| Historical ES 95% (1D, %) | 4.8274 |
| Correlation vs SPY | 0.5547 |
| Tracking error vs SPY (%) | 28.9547 |
| P/E (trailing) | 15.41 |
| P/B | 5.50 |
| EV/EBITDA | 19.04 |
| Revenue growth (%) | 24.70 |
| Forward P/E (estimate) | 19.29 |
| Gross margin (%) | 60.86 |
| Operating margin (%) | 33.32 |
| Return on equity (%) | 44.29 |
| Free cash flow yield (%) | -0.03 |
| MA50 | 315.7058 |
| Close vs MA50 (%) | -6.5079 |
| MA200 | 335.8180 |
| Close vs MA200 (%) | -12.1072 |
| RSI (14, Wilder) | 51.1014 |
| MACD (12,26) | -9.6630 |
| MACD signal (9) | -11.9174 |
| MACD histogram | 2.2544 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GOOGL': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 295.1600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 7.3465 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.6296 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.4746 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -5.5162 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -7.5746 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.4516 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 24.3167 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0132 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1840 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.8274 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5547 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.9547 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2719 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.0273 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0093 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.2948 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 60.8570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.3210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 44.2860 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -0.0320 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.4131 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.1014 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.2544 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.5079 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -12.1072 -> Clearly below the moving-average trend level.

## TAILWINDS

### Google stock jumps amid plan to make Search a 'personal knowledge agent'
- Summary: Google stock jumps amid plan to make Search a 'personal knowledge agent'
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxOdW5xcUZvSTh6OXJjX0V5VEU0RWxRNUI0bG1JcXM0YlVJckpESy1JU0VEd1VzTm44TmtsUEp3ckM3UGJ3VXNuNjFQbE9aX01ZOElreWNOUDByUUVjRHFlN1UwQUlWOUhwZE9ZUzJCUDJONENiczdDLUNhbGU1aTlSVEFTNHNEMlJSSjk2eFdIbHJsNE95OHc3TmxSVlA1czNLOFZVWGRvSlJCd09BSUFnTnJGTG0tQW9Xdjl6ZDZrZzhPa3ljaVNGLXhB?oc=5>

### Alphabet Stock Rallies 6%: What's Driving the Gains?
- Summary: Alphabet Stock Rallies 6%: What's Driving the Gains?
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNYTVYSUFuS0FyNHhVd3RtMUJoMEFLUl84dE5VT09WUXBWLWg2RU94bGdzS21qR2d0bFlRY3pwODVVM0tHVVJSRnhpSk9OdjFXa29ubEFMRE1yMTZJRlFmbzRxc1lNMjRRNEFKYmZ5MHhYOVdXbm5IVEx1c3ZOLXVGWXp0Ui1LQkZYTXgxOWpYZF9PcjZPM3NsRWJjcm1BeTlKLVVya2tPS1huaG56MHc?oc=5>

### Alphabet Inc Class C Stock (GOOG) Moved Up by 3.35% on Nov 30: What Investors Need To Know
- Summary: Alphabet Inc Class C Stock (GOOG) Moved Up by 3.35% on Nov 30: What Investors Need To Know
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPRTJlNnQ2dHFQVlpuMVlQbVd6d1RXVTJmaWJObDViRnhRenJ6SlZqczVMU1B2WXV6TWxMVUd5Y0JtSzJUU0hzS0RhR2dIdkVqREVWdm5xVk5LNnRDVFg0cFNtWUNIckpUSHRPV3U4WnNpWV9zSU5HYi1mS09FaFU4azQ1b3dfMjBCeUxJ?oc=5>

### Why Alphabet Stock Popped Today (And Why It Could Win Out in an AI-Related Shakeout)
- Summary: Alphabet shares surged due to AI-related optimism, boosting investor confidence.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNSGRsdmVSWHNrckExVEkzNV81Wml5V3BoeDJLVFJQazh5aTV3eTRIQ3loUnIzWV81VUR2THdxSG5OWVc1aDFPSVZhQ2NQWUtPemxhOGZHNEJ0T3IxLW9Va25VRU9qQ0N6MHowNTRfYTdmTHJWTG8wZ1BWcncxeG9qTWV5V3UyMms2YXdtRGkyT2VpOVFMMUMzOFVZRmRBcGN6VUdLMENWN2tBRlJ6ZkVnR3d5TWZUU3VwWVNCbTVFQ21DUFU?oc=5>

### Why Is Google Stock Up Today? Alphabet Jumps 5.4% as Musk Says Google Wants More SpaceX Compute
- Summary: Alphabet's stock rose 5.4% after Musk hinted at increased SpaceX compute use.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQMS1Cc0ZqRHAzOUhabjZ6QkpXNmloZ3JvT25zTVJpOVFQcVhETnFPX1RMZlREYkxVY3FFa3kyZXdBai1YdnpiaFpwcGxwWlpKSjE5dnlnSGNjV0ZDeFF2bFdoX1F5TEVPdnpYMy1HNFY2X21LczdLNlo3Z3o0VDJVVTF5ckQtcUNQMENaZWlHaVdlbGxLUkxiakRVRU9EeGFnck9RMTR5OWlGNHE4N1ltX2oxSQ?oc=5>

### Why is Alphabet stock surging today?
- Summary: Alphabet shares surged amid positive market sentiment and AI buzz.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxObUNuOV9QZV9SN0xpMkxLblBMSkxxRlFDSk9fNDNKOXJwSktma3EyRk03UWpsdmNkTmlNOVBNM2t2Q0hscE5vRV9uMkpOb1VhRzZLaDluNTFLbm8xMU1WdDM4eWRWRjdTZnNNUVJvRHM2c0hVQjJVTkFtaVd0SWlRaVE3eG1KZkxRdkZvQjJ5VEpMYVVMUU5NNGxMVUVOUQ?oc=5>

### U.S. Stock Market Moves | Google (GOOGL.US) Rises Over 4% as Gemini Nano Model User Engagement Poised to Hit Record High
- Summary: Google shares climbed 4% as Gemini Nano model engagement expectations rise.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQMGNrNnV4Nm1XOG9CUjZncktQRWx2NnlxWXRlZXBiX0JRSmtPN1VGblVWWGpYS2Zqd0NSTDJ6ejU5V3JxUVJXQWk3cnE5ak1BbjFNaThjWWpaRGo5V1dBMFI4ekViTXAyTVdEVUcwYy1NcXJRc0Y1VVQ3RTJpV0FVRHl1dDhWZVBLZmZDcEZhZDNIQnZRRF9GZ2J1b2c?oc=5>

### Google stock forecast: Break above $300 could put $325 within reach
- Summary: Analysts suggest a $300+ break could target $325 for Google shares.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNSnVZRzV2eFV3R3JVX2gwaUpRN28xQWtWbGVZRE1YaXRNa2RFNC1maF9PdTlkZ3YxSHRXaHJVc3NoUXFlX0c4X2x3NU9RVFNwVEJMTVdDOFpEVWhpV0dwcWFBM0lYazhMXzNLWGQ5T2h2S09kcmhhWUY2d0pLZVNtU0pBY2V3eEVzdlo4Y19GamF5QQ?oc=5>

### Anthropic Rallies 12%, Alphabet Jumps 6% as AI Rebound Rolls On: Stock Market Today
- Summary: Alphabet shares rise 6% amid AI market rebound, reflecting investor optimism.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPcUlyM2VYTGRFaUdyeXVWNDltb19JSG9wVjg5bGxPamVQRmoxWWpFeFRrU0E4cE1PUmZUT0gxeXhNR0NzWXlITTI2dW9WbEJZNEV1UWFnVDhyV2l5NU9zMlRXVFRJaTNRSmtuQWxfRndWa1lSV2JKM0psd0s5ZkF3a2p5bVpjaTVMQm5KZzVRRC1kSjlQamMwUEVhYWlSX3VjY1VxUmI3MmpaeUJ4NmlGS2E0TnlSU3AwMDdv?oc=5>

### Is Now the Perfect Time to Buy Alphabet Stock? Here’s What History Says
- Summary: Analysis suggests favorable buying conditions for Alphabet based on historical performance.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQSFVtZUFIVWptRUpCZlFRc2RYME9KbG4xUWpaejBRVkVQRlpHOS1xaG5JV3VIakJ0RVZMd2RKRC1kbEk0OTFfcXBwYnJkTThFdlBQdjFHVHlxS3ZxQmE1VVJFX1U2Z25iRWxNeHVYZ2dfRndnU25ZeTFwYV9ULW9qdmx0SkFWYjhsYXg2UkdKZFFob051T2tVcmw3bmY3NmF5eExB?oc=5>

### Alphabet: The Market Is Pricing A Search Company, Not A Full AI Stack (NASDAQ:GOOG)
- Summary: Market views Alphabet primarily as a search firm, not an AI integrator.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOdUswdUg4eDZBTHJOT2xxd1lNdEpOMDR4a0pEWWRoN1I4b3lvLVJ4em9EbWoyTFVhZlNHbVk1N2VjV1dUcDhwMHFIbThVOHF2aHVDZ0pzYloyRjlMTVlkc3JQRzNVU2xTQVVRNHl6bHo2RmRfNWZyMUl5dGtUai1vR2NOelhsMGJ0YnpHM2pjSGwtbEM3b1lsQXpCYWpsZw?oc=5>

### Does Alphabet's $561B Cloud Backlog Give the Stock Revenue Visibility?
- Summary: Examines how Alphabet's cloud backlog may influence revenue forecasts.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5wFBVV95cUxNcF9qQWVvYkRoemJQZXlvU0JGdmVLd2xXSWpSTGhtcGlPRjlBbUdQV3BpZUpOZVBlOGQ3d1NGZG1YYkRCUVJveUQyT1FvSm12S1o2S0wtbFNVNWhvVlZXTThYSm1jMDFmbjB4VUZmakZzbjhUTnNsUDlKWEdmZmE2RFV4Z3JQbUQ4RmpNYWMwZDF2Qjk1cnUwcHlUZEU2SUppdlItb0xLYVJheTJQdkJleHozZWtia0lYSk1pLVZScjVmcm5WR056ZXU0MGZ6T1k4MS1wUnp1X2w1V1l2UU9NcGdPdklwUEU?oc=5>

### Why Alphabet (GOOGL) Stock Is Up Today
- Summary: Explains factors driving Alphabet's recent stock price increase.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxQUWFRT0FjS0JiSlpzZVB4Tk9hb3gwQm9nLUg5U1o0YmxtQXBYcnpEMlFrV3pxUnNna3FQeXlCVmFxY0pSZThMTGNMUS1xREtXVjB6XzdmeDhnZi1MWGJFWXpjMnpMLXZXXzBRRnlfOGZhTXlVb1Aza3BwVjhXeUZIbw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Stock Market Today, Nov. 30: Alphabet Jumps 7.35% as Investors Rotate Back Into AI-Linked Mega-Caps
- Summary: Alphabet shares surged 7.35% amid AI‑linked mega‑cap rotation.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxNZ0trWnN5SHFXYTZ3dmV1WXVzNHIxeVNGNTVUb2RCcnVPVk42czF0TDlENXV5WDctVzM0REUtWTNQR1I0RlQ4ajVvRm15ZkZQTE9mU0t3aERNbERxWXh2SnZHbVBHMk1jc2JYbENiYk04NGp5U09PVHNSWDcyRHFsa1A0NmVkeXNvdVk1ZmZzMnU2aHIybW5SUHJrYWxtNm1qeFVGdU11VHI0RmhwdHRfZV9Kb2F3dUlhdVlTZkh1NUlISTUxdmtvTHp4TW94NlhIXzc2bTNNSUlCYTd5OElpNVVqNmI5emVueTNNdQ?oc=5>

## RISKS

### What Does Alphabet (GOOGL) Need To Prove After The Air Force Cloud Breach?
- Summary: Alphabet faces scrutiny over a recent Air Force cloud breach, raising concerns about data security and compliance.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPbDAxWkxlMzZsOW5RVmxldklXYkJvUldtSUFxS2UzQ2xoQXhpa0FpTzg3Yjc0NldfV3RUMDkzVzBMVXFIdnduWG5hVTI5ZXo0Q3lDT1ZqM0gwQWhVTEkzbnd3by1yN0lBOTdNTDh6dE8tSjJnRFUwWE10OVNMZlAzUERMNnMxMkl0NXZDNWVSZVJVVzlraEFmcWVR?oc=5>

### Alphabet (GOOGL) Faces Questions After US Air Force Cloud One Security Breach
- Summary: Security breach involving US Air Force Cloud One raises concerns for Alphabet.
- Date: 2026-11-28 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNSWtHeWU5cnpYVTRZSEpyN092LXRKbGgyeVhBakJSY0tsTEhxUnVnX3kwaWpDeV95b0plTlAxcEFTNUljWjluZWNrWThyX2tpTUM3Wkc5OGJsck52QzRYLURnS1lqbVhNMXZWTE1wZFhUZ1h5Qm5KTFVRdzYzMHlsbVNrRjh0VlFTSWl4SjlyMllCeENEWHluN3QycUw4VWtQMW5GYkpuTy1oYjl4WWtYa2dZenZyT0VGWWgtQzgtMTQ4Z9IBxwFBVV95cUxPa19FR0lzVTA2Ykc3c25EZGxhaVZlbXZsOWV1YkpmcV9ZQ3FYMGdYU05LVW1kZ2p3ajV1Z21jQVJXRjdBeVF1Y0MwLVgwaHNYdHFGTFdnbzFPVTJOZTBqUkhwazNseW5lX21WZmdTLXZrcGFRdzBqM0NJX3RkR3pmNExuT2hmS2FhVkRfY2pVUXpCTEVuY2U2SUJYNVZGUTg0R1d6aEl1Qk5YRmxubVA5cmJ6TVpQYm90OE1SemdfVUtxYml2M3o4?oc=5>

### Tech Stock Sell-Off: Down 32%, Is Alphabet a Buy Now?
- Summary: Alphabet shares fell 32% in a broader tech sell‑off.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNUzdWZVJHVU55cVBlLW1TUmFIc3AwamFLUG9kdVpPRlZQWHRmNmtWSUwyVHo4MmlUbzRqSGhBOFJrbFVLb21yRTNyYzNMYTZPN0FMMThQRHBPSmozV0pid2hJMm8tUVJYZVJDdkVrWE9uRXF3ZG1fVk1DQ2FqRVZvaEd4UFlpdDdMWFNDX25VaVlRN2M?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GOOGL** | **15.41** | **5.50** | **19.04** | **24.70** | **3,628,696,862,720.00 USD** | **-7.57** |
| META | 20.90 | 5.94 | 14.21 | 26.10 | 1,619,302,023,168.00 USD | -1.90 |
| MSFT | 25.43 | 7.69 | 17.93 | 18.80 | 3,618,042,019,840.00 USD | -0.16 |
| AMZN | 20.92 | 4.56 | 16.27 | 12.10 | 2,797,791,084,544.00 USD | 10.94 |

Peers fetched as_of: 2026-11-30; GOOGL reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMiygFBVV95cUxOdW5xcUZvSTh6OXJjX0V5VEU0RWxRNUI0bG1JcXM0YlVJckpESy1JU0VEd1VzTm44TmtsUEp3ckM3UGJ3VXNuNjFQbE9aX01ZOElreWNOUDByUUVjRHFlN1UwQUlWOUhwZE9ZUzJCUDJONENiczdDLUNhbGU1aTlSVEFTNHNEMlJSSjk2eFdIbHJsNE95OHc3TmxSVlA1czNLOFZVWGRvSlJCd09BSUFnTnJGTG0tQW9Xdjl6ZDZrZzhPa3ljaVNGLXhB?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNYTVYSUFuS0FyNHhVd3RtMUJoMEFLUl84dE5VT09WUXBWLWg2RU94bGdzS21qR2d0bFlRY3pwODVVM0tHVVJSRnhpSk9OdjFXa29ubEFMRE1yMTZJRlFmbzRxc1lNMjRRNEFKYmZ5MHhYOVdXbm5IVEx1c3ZOLXVGWXp0Ui1LQkZYTXgxOWpYZF9PcjZPM3NsRWJjcm1BeTlKLVVya2tPS1huaG56MHc?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPRTJlNnQ2dHFQVlpuMVlQbVd6d1RXVTJmaWJObDViRnhRenJ6SlZqczVMU1B2WXV6TWxMVUd5Y0JtSzJUU0hzS0RhR2dIdkVqREVWdm5xVk5LNnRDVFg0cFNtWUNIckpUSHRPV3U4WnNpWV9zSU5HYi1mS09FaFU4azQ1b3dfMjBCeUxJ?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNSGRsdmVSWHNrckExVEkzNV81Wml5V3BoeDJLVFJQazh5aTV3eTRIQ3loUnIzWV81VUR2THdxSG5OWVc1aDFPSVZhQ2NQWUtPemxhOGZHNEJ0T3IxLW9Va25VRU9qQ0N6MHowNTRfYTdmTHJWTG8wZ1BWcncxeG9qTWV5V3UyMms2YXdtRGkyT2VpOVFMMUMzOFVZRmRBcGN6VUdLMENWN2tBRlJ6ZkVnR3d5TWZUU3VwWVNCbTVFQ21DUFU?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQbFJHb3J4X19fdTVmZndMdVJ2Y2ZzSnVqSVhyS3psdjNtbVV5XzhLdFNSZFpEa09mOWk4enpLZVctMUU4RVJjYi1TNTl1R0VhbWg5VXNWZ2RZWUxpNEFxWlBxbzJ3VDBJRXV4VXREMUtpekU0Yi1ubWlYYXhUX3VTVFJueURvek9jek8tMDh5T2dkSVhoMTJWRy1GaFQ?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQMS1Cc0ZqRHAzOUhabjZ6QkpXNmloZ3JvT25zTVJpOVFQcVhETnFPX1RMZlREYkxVY3FFa3kyZXdBai1YdnpiaFpwcGxwWlpKSjE5dnlnSGNjV0ZDeFF2bFdoX1F5TEVPdnpYMy1HNFY2X21LczdLNlo3Z3o0VDJVVTF5ckQtcUNQMENaZWlHaVdlbGxLUkxiakRVRU9EeGFnck9RMTR5OWlGNHE4N1ltX2oxSQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxObUNuOV9QZV9SN0xpMkxLblBMSkxxRlFDSk9fNDNKOXJwSktma3EyRk03UWpsdmNkTmlNOVBNM2t2Q0hscE5vRV9uMkpOb1VhRzZLaDluNTFLbm8xMU1WdDM4eWRWRjdTZnNNUVJvRHM2c0hVQjJVTkFtaVd0SWlRaVE3eG1KZkxRdkZvQjJ5VEpMYVVMUU5NNGxMVUVOUQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQMGNrNnV4Nm1XOG9CUjZncktQRWx2NnlxWXRlZXBiX0JRSmtPN1VGblVWWGpYS2Zqd0NSTDJ6ejU5V3JxUVJXQWk3cnE5ak1BbjFNaThjWWpaRGo5V1dBMFI4ekViTXAyTVdEVUcwYy1NcXJRc0Y1VVQ3RTJpV0FVRHl1dDhWZVBLZmZDcEZhZDNIQnZRRF9GZ2J1b2c?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNSnVZRzV2eFV3R3JVX2gwaUpRN28xQWtWbGVZRE1YaXRNa2RFNC1maF9PdTlkZ3YxSHRXaHJVc3NoUXFlX0c4X2x3NU9RVFNwVEJMTVdDOFpEVWhpV0dwcWFBM0lYazhMXzNLWGQ5T2h2S09kcmhhWUY2d0pLZVNtU0pBY2V3eEVzdlo4Y19GamF5QQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPcUlyM2VYTGRFaUdyeXVWNDltb19JSG9wVjg5bGxPamVQRmoxWWpFeFRrU0E4cE1PUmZUT0gxeXhNR0NzWXlITTI2dW9WbEJZNEV1UWFnVDhyV2l5NU9zMlRXVFRJaTNRSmtuQWxfRndWa1lSV2JKM0psd0s5ZkF3a2p5bVpjaTVMQm5KZzVRRC1kSjlQamMwUEVhYWlSX3VjY1VxUmI3MmpaeUJ4NmlGS2E0TnlSU3AwMDdv?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQSFVtZUFIVWptRUpCZlFRc2RYME9KbG4xUWpaejBRVkVQRlpHOS1xaG5JV3VIakJ0RVZMd2RKRC1kbEk0OTFfcXBwYnJkTThFdlBQdjFHVHlxS3ZxQmE1VVJFX1U2Z25iRWxNeHVYZ2dfRndnU25ZeTFwYV9ULW9qdmx0SkFWYjhsYXg2UkdKZFFob051T2tVcmw3bmY3NmF5eExB?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOdUswdUg4eDZBTHJOT2xxd1lNdEpOMDR4a0pEWWRoN1I4b3lvLVJ4em9EbWoyTFVhZlNHbVk1N2VjV1dUcDhwMHFIbThVOHF2aHVDZ0pzYloyRjlMTVlkc3JQRzNVU2xTQVVRNHl6bHo2RmRfNWZyMUl5dGtUai1vR2NOelhsMGJ0YnpHM2pjSGwtbEM3b1lsQXpCYWpsZw?oc=5
- https://news.google.com/rss/articles/CBMi5wFBVV95cUxNcF9qQWVvYkRoemJQZXlvU0JGdmVLd2xXSWpSTGhtcGlPRjlBbUdQV3BpZUpOZVBlOGQ3d1NGZG1YYkRCUVJveUQyT1FvSm12S1o2S0wtbFNVNWhvVlZXTThYSm1jMDFmbjB4VUZmakZzbjhUTnNsUDlKWEdmZmE2RFV4Z3JQbUQ4RmpNYWMwZDF2Qjk1cnUwcHlUZEU2SUppdlItb0xLYVJheTJQdkJleHozZWtia0lYSk1pLVZScjVmcm5WR056ZXU0MGZ6T1k4MS1wUnp1X2w1V1l2UU9NcGdPdklwUEU?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxQUWFRT0FjS0JiSlpzZVB4Tk9hb3gwQm9nLUg5U1o0YmxtQXBYcnpEMlFrV3pxUnNna3FQeXlCVmFxY0pSZThMTGNMUS1xREtXVjB6XzdmeDhnZi1MWGJFWXpjMnpMLXZXXzBRRnlfOGZhTXlVb1Aza3BwVjhXeUZIbw?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxNZ0trWnN5SHFXYTZ3dmV1WXVzNHIxeVNGNTVUb2RCcnVPVk42czF0TDlENXV5WDctVzM0REUtWTNQR1I0RlQ4ajVvRm15ZkZQTE9mU0t3aERNbERxWXh2SnZHbVBHMk1jc2JYbENiYk04NGp5U09PVHNSWDcyRHFsa1A0NmVkeXNvdVk1ZmZzMnU2aHIybW5SUHJrYWxtNm1qeFVGdU11VHI0RmhwdHRfZV9Kb2F3dUlhdVlTZkh1NUlISTUxdmtvTHp4TW94NlhIXzc2bTNNSUlCYTd5OElpNVVqNmI5emVueTNNdQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPbDAxWkxlMzZsOW5RVmxldklXYkJvUldtSUFxS2UzQ2xoQXhpa0FpTzg3Yjc0NldfV3RUMDkzVzBMVXFIdnduWG5hVTI5ZXo0Q3lDT1ZqM0gwQWhVTEkzbnd3by1yN0lBOTdNTDh6dE8tSjJnRFUwWE10OVNMZlAzUERMNnMxMkl0NXZDNWVSZVJVVzlraEFmcWVR?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNSWtHeWU5cnpYVTRZSEpyN092LXRKbGgyeVhBakJSY0tsTEhxUnVnX3kwaWpDeV95b0plTlAxcEFTNUljWjluZWNrWThyX2tpTUM3Wkc5OGJsck52QzRYLURnS1lqbVhNMXZWTE1wZFhUZ1h5Qm5KTFVRdzYzMHlsbVNrRjh0VlFTSWl4SjlyMllCeENEWHluN3QycUw4VWtQMW5GYkpuTy1oYjl4WWtYa2dZenZyT0VGWWgtQzgtMTQ4Z9IBxwFBVV95cUxPa19FR0lzVTA2Ykc3c25EZGxhaVZlbXZsOWV1YkpmcV9ZQ3FYMGdYU05LVW1kZ2p3ajV1Z21jQVJXRjdBeVF1Y0MwLVgwaHNYdHFGTFdnbzFPVTJOZTBqUkhwazNseW5lX21WZmdTLXZrcGFRdzBqM0NJX3RkR3pmNExuT2hmS2FhVkRfY2pVUXpCTEVuY2U2SUJYNVZGUTg0R1d6aEl1Qk5YRmxubVA5cmJ6TVpQYm90OE1SemdfVUtxYml2M3o4?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNUzdWZVJHVU55cVBlLW1TUmFIc3AwamFLUG9kdVpPRlZQWHRmNmtWSUwyVHo4MmlUbzRqSGhBOFJrbFVLb21yRTNyYzNMYTZPN0FMMThQRHBPSmozV0pid2hJMm8tUVJYZVJDdkVrWE9uRXF3ZG1fVk1DQ2FqRVZvaEd4UFlpdDdMWFNDX25VaVlRN2M?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
