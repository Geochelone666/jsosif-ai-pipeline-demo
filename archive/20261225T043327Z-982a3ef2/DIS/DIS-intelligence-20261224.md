# DIS Intelligence Report

- ticker: **DIS**
- Report as_of: **2026-12-24**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/DIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/DIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-24**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-25T04:39:21.877496+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 2, 'ai': 19, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261224T044910Z-2ea5d964/DIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **9**; {'directional_claim_without_event_type': 7, 'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 13 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 136.2700 |
| Return 1D (%) | 0.9856 |
| Return 1W (%) | 7.8341 |
| Return 1M (%) | 12.0959 |
| Return YTD (%) | 21.6322 |
| Return 1Y (%) | 20.8778 |
| Annualized volatility (%) | 26.6445 |
| Beta vs SPY | 0.4948 |
| Max drawdown (%) | -20.2451 |
| Sharpe (rf=0) | 0.8473 |
| Downside deviation (rf=0, %) | 17.6278 |
| Sortino (rf=0) | 1.2807 |
| Historical VaR 95% (1D, %) | 2.3418 |
| Historical ES 95% (1D, %) | 3.3566 |
| Correlation vs SPY | 0.2944 |
| Tracking error vs SPY (%) | 26.6937 |
| P/E (trailing) | 24.20 |
| P/B | 2.12 |
| EV/EBITDA | 12.46 |
| Revenue growth (%) | 15.50 |
| Forward P/E (estimate) | 15.85 |
| Gross margin (%) | 38.02 |
| Operating margin (%) | 16.57 |
| Return on equity (%) | 9.13 |
| Free cash flow yield (%) | 3.20 |
| MA50 | 121.0163 |
| Close vs MA50 (%) | 12.6046 |
| MA200 | 105.8747 |
| Close vs MA200 (%) | 28.7088 |
| RSI (14, Wilder) | 72.1026 |
| MACD (12,26) | 3.4254 |
| MACD signal (9) | 3.4116 |
| MACD histogram | 0.0138 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'DIS': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 136.2700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.9856 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 7.8341 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 12.0959 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 21.6322 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 20.8778 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.6445 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.6278 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2807 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.3418 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3566 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2944 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.6937 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4948 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.2451 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8473 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.8486 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 38.0230 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.5650 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.1270 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.2014 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.2043 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 72.1026 -> Overbought momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0138 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 12.6046 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 28.7088 -> Clearly above the moving-average trend level.

## TAILWINDS

### Walt Disney (DIS) After Analyst Upgrades And Avengers Buzz Is It Fully Valued
- Summary: Walt Disney (DIS) After Analyst Upgrades And Avengers Buzz Is It Fully Valued
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPQ0NxMHp3VEU1U2RwZjFEOW0zek4wMmtuSmpmM0ZlTDdWekxnLUlER05OcWRidVp0ZUFxbjhaSzU2aE8zUW1hM2RFMlJmQ1FOVmVyOGNVZTJSTFRta2k1QU1jNk5DTXdNaVFEc29KTzJFVV9RSzZWeU1zYXJLWU9ROUNHV1pHaTNVZ3ItcUptTk9Rb0hRQUtpX0c0eUMxa0VKUENMdE5ZdDQzSU5CU0FTU2Q5dGQydFFmUFBaWUZCUmvSAcYBQVVfeXFMTTQ4LXVPbDEtdU5PY1FDbHVzT2dIZjRQNUFCUFl6VmlZUnI3OU1wQm1ybkNvbXFGeDcyUU9KU1owQ0FjcXI0YVBROWhmVUpGNTNlZDdMVFhNR0Qwa0ZJLXdoT09tX05OdElCVE5LSG9aZi1hTkw5NmxEZmZDWGlOcGJjbmUzQUpRT2t0YlpXX3Z5VUNyX0pCeE1wRUt6UkhkR3N1VEpfUFAzdFhIY2hNN194M21lRDFpM2w2X2JFVk0zVEs1d1hR?oc=5>

### What's Going On With Walt Disney Stock Wednesday? - Walt Disney (NYSE:DIS)
- Summary: Discussion of current Disney stock performance and market sentiment.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNbEVWWFgyUDY0ckRaYTkzbzR2LVUxOFlRaWtXZ0h6NTJ6WF93V1c3SkxXcTFsUzRuSHJ4VXp0UW5Kckl4d1BTTVhoWGdGS0wxeUJsVHZCVnhWSndTaDJHMFFGRGtrbFFNZTBwS19KV080WDljU3Jna0VYSzVOVG1hZFpmc2MtOGw2WVJOOVFyck9xUS1RN21EUjAydllsUml6b2pwd21GQUF0Zm11LS1OM3hFWnNuc3N4SnQ1ZGVXNU15SFU?oc=5>

### Disney Stock Price Brightens. This Trade Offers A Way Toward Discounted Shares.
- Summary: Stock price improvement suggests potential buying opportunity at lower valuation.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQbkxOWllXQ2JGbWZ4NWF6a3BKeEMwRHBjS2dIMHZKUzdrUW1hOVZMWkpUWEhOUy1FN0hRSnIyV1BUVkpaa2dwV2F0SEluWk12WGw2dnk2R2tOX2lHUExZckVmUXF1N1FnV2cyb1hPV2lNQXQtTGZTcmJOZE9lb2d6UWlxdDFDS0RUYTYxYUtRSnhTelBteDA5WTIyWVdMZDFL?oc=5>

### Disney is a top pick at Needham as live sports and the IP library set it apart (DIS)
- Summary: Needham names Disney a top pick citing sports and IP strengths.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxQOHYxclN1eEZlaWF4dmIwVmhaa0xJZGQ0eENvZ0xkMVhKR0k3VDNMRlZYVEJ3UkNnUUNpSG5vT3RtcWQ4QTNmZ25yTEJ6RkZES3p3TVJUemw2S3UxNDRUWTFqTUtVZUdmVlZ2eHlhWWRVM3FaRDcwUm1OYTlKUi1RRUg2dzZKNlJQdXRSdHhoMWJ1Q2NrVlY5cVlicHNNTE9jWUJPWWl3MFpmUnBqX05lVU9SY19ZdTQ?oc=5>

### Walt Disney (DIS): Irreplaceable IP Library Drives Multi-Channel Monetization Flywheel
- Summary: Disney’s IP library fuels multi‑channel revenue growth, boosting future earnings.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNMDhUTU9xMnk2YjlvVTVISG5idE84VXdTVm5KRENVdlpXT0R3SHJUeDBCcDRYdkRxSXZfQmtmbWE1b2FwN1lHd1hrVmVza0lCYXlrdWUyNnFiUmdHWTRXaDhTd1NwVHNDa3dUcy1xUUU4UXlaUjl0RF9wSjJHVHRCcmpzaDktb3hDWkpCYmJPcHMxRXNNeVpmRzBpVTh0dw?oc=5>

### Walt Disney (DIS) Crossed Above the 20-Day Moving Average: What That Means for Investors
- Summary: Technical indicator suggests bullish momentum for Disney shares.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNajdzbGJ6NklSbHVMbFJ0XzhOZVNEMHFPWWZ2MWNKcVIzb0tSaF9OWGZCeDlIeV9ZMVpHcUJTM3hFR0JuLWpQRGM2czlGSGxXUmtKMlNCTi05YUhMUUhXVzNmQ1lLcjRwYldmdzJjLVF0Y1VVLXJKb3RJQXU3QVduUmxwREY?oc=5>

### Disney (DIS) Stock Looks Reasonable Despite Fresh Character AI News
- Summary: Disney stock appears fair amid new AI-driven character initiatives, suggesting potential upside.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOZEJJMExJX0hhbHByVTZLWm9hY2pvaTNUZDJ1Vm4wOVFZbWhWWmRHeHBLUXZrVUprcWJsMFR5eGh2cGItM01NX1YwZWR2RVhSM1VjV2RBc2lIRWtIc0VOZ29JR1N0RUhITzJ1cU9FZTZIbWkzcVNUWTVIWExmS0RFN3RTUU52aGFBVllua09yeDZScmJNOXlsQVVBc1FZSW8?oc=5>

### Disney vs. Netflix: Which Streaming Stock Has a Better Edge Right Now?
- Summary: Comparison of Disney and Netflix streaming market positions.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNUmNFSEVyaUZQaExXSGVjWFk4UUZlWXBJRmpqbzRWeldRNHlZbXhNcGtIQjhyOFc0bERkbGppb1BUbkhXRWs3Zk0yWEtVQ1I1dDBjZ3p4b0tfYnV3NXZuWS1MZzBqLU4tbnFfbGI4SkU4aFZ5VVYyeGJoT055RzZPNWdLRko4VmhUMmx5bnhXendvYUpfendWYU4wOEpub3NoMlNhWEQ0cnA3dEJWMk1Fb2dHSnR5Z0R5aEthY3JhdG4?oc=5>

### Morgan Stanley Calls Disney Stock "AI-Safe" as Avengers: Doomsday Makes $1 Billion in 6 Days
- Summary: Morgan Stanley labels Disney stock AI-safe amid blockbuster earnings.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxPcTh0VXN3TjgtYkNVU0FIbC1vRHBXcFdRd0VBTExtdlN0bEFVQnc4dTN2dFVRd3RRSFFrMXNmOUhkeFRaWEpoTmpNWmJ1MkJabVk1bC02ZjRYSk9Qd2dtaDh0MFppSTBOTncwVEREME8xdFR1VGR2LWtkUjBpLVJjU25pU0lJTU0wNmUxRXdIUW1samhucWtiM0cyODRjQTBUZkE4UDNVazJoNXJ2V2RJWTBreTEwU2RVNE9fSVhDYURDcElQa2VIWlZCb0w?oc=5>

### Better Entertainment Stock for 2027: Comcast vs. Walt Disney
- Summary: Disney considered a stronger entertainment investment for 2027 compared to Comcast.
- Date: 2026-12-18 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQNmtEWDZSOC1uem84QkhPMVlnRF8wSkpQeWtpYWpSY0lmSzlEa0tQdkVjMWlPV3doMWFvTG56YnhjMTM3QXF5bUpDblJIRVR1alZONng2YzFoaENKUVpvNW5iRVNXeWdwa2M1b1FBcnZLdUFXMzQyQ0RrNXdpT1BZZGI2S3Z6LUREUHA2Y0RZeWhaYnE4MnRSX0ZCcll3Z2tudlpIb1VKWHdNaFRqUmRaWA?oc=5>

### Can Disney's Experiences Segment Keep Powering the Stock's Upside Run?
- Summary: Questioning whether Disney's experiences segment will sustain its contribution to stock growth.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNVXl4d1lvVWo0SGV4Wl9DU2V1UUFwczExWGRRTS1PV3NrR0xIWjBmSjZObHFnRXotaVpIcWEzUUtKMzRMQ0RyTjg5UzRxX1ZYeGVGMU1RNW53NEFKLWNTbnZVVGV4R0JiRmZXYTJFS3pINFFhYnlralhNQlotUzZWWVMxaDhiZ0swWFpsZHJxTG8tbDN4R1FrQ2Y2b3Z2T3FOMWxSYkNkRzQ4NFNrZ0tsVDEyOVpWNDNUVEo0TXZ1Uy1XMEE?oc=5>

### Why the Market Dipped But Walt Disney (DIS) Gained Today
- Summary: Market dip contrasted by Disney's share rise, suggesting resilience amid broader downturn.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNQnBoWlpKRElMaGh4RFN5TlRTcENFQk9pbk5TdlV1ZzB2NjE3elNWaVVsdkNTaWk4YVhhYlltMHVDeVoySU9FSmR2ZjV6TW4yVFBtZ3BCT3ZsMWtldzVoaWwxMVlxTXdKZ2lkREk4bWJONHRwZEUydnJpN1JUUTNXQUV1S2JuLXBaaXExaHladGtfQjU2dFpQd2VB?oc=5>

## HEADWINDS

### Rotten 'Avengers: Doomsday' Reviews Lash Disney Stock; Skydance Jumps
- Summary: Negative reviews of 'Avengers: Doomsday' are pressuring Disney’s stock, potentially impacting short‑term performance.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQczRmNWVJODBmeWM4QmdDSkN0amdoRVg0bXZwQTBXaWpFYzY4RTJlQUJncjBtUzgtejhFVHAyR2tyZ1JHRnBuR3JhM2NUUHUwV084cTczcHQydXpFM1lWVy1JNlVKUFY0Q1otcWhSTjNBWktfUXZlblJUSURJa3V4Nk5rSjA1Z09kQmY2b1J3REFCWmpFTUFyMlBkTTBIakpiNTl6cGFseE9kSkgxVnc?oc=5>

## CATALYSTS

### DIS Stock Surges To Over Four-Year Highs: Why These Three Analysts Have Hiked Price Targets On Disney
- Summary: DIS Stock Surges To Over Four-Year Highs: Why These Three Analysts Have Hiked Price Targets On Disney
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi9wFBVV95cUxNUW1lQ2tYcG9wS2V6U3dneDVXWFFYaldSRmREUTBXZUFTajZ6NDJtSmxVVmlCRlJkanU1VmJTUDFTbWQtM2xsVHd5ZFhPQnZCUUg4WFFTQ3JTTG1tMlhoZDJiWXBZa2c1d1VYVjBabHplMFZvMmNRS01Pb1VUZG9mdXFrVkdkMGtXZl9aWGllYkVDNVRMZm93YWNiaDJxT25yNGR2eHlPTUxlRFNqaU45aUpmNUc1dk5tT3ZGRXlBSkpFX1ZacTVsT1M1Ynh4N1JrZTVDeGJUdmxtRmlRR1pZMXNSc0ZtaF9nWFNMR0VTSXM2U2hjeEs4?oc=5>

### Should Analyst Upgrades Require Action From Disney Stock Investors?
- Summary: Analyst upgrades may prompt investor action.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPT2xPcnh4LXZYWURxMGU5UUZqUGhaZVhFTU9talhCR2MtdGhPTUNidEllY1IzS3B0OURFQjZqdXd0TUg4M29tZHV5WTBGNWRmWjNlUE5lakVnSUtUZzJIN2xiMXNReS1jT1ltVlNHTWpteGQ1dFNqTUhRRnpLOHAtNEYyNzZyanhPdEdPaGhYc2tCZXZRdGFrZE1NcTh0NVlubzBWRjdR?oc=5>

### Needham Names Disney Its Top Media Stock for 2027 -- Raises Price Target to $160
- Summary: Positive price target boost from Needham analyst.
- Date: 2026-12-23 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNTUNiOXJsa2lCMUdvcC1IOWV5MHBqR3gyLUI3UTc4SkR4anV3Vy1WRWIzcUFoSWJxUVpYWE5wYTd0VnJ0WF9ncTZMOWVQa3gtRGlUQ09DTWZBX2k1UmVYdjc3WHZMTXE3dzFEZlQwX1J2a19LaEV4QTV5V21Od2J3TmcySE8yU0FRUE1HUVlWT19OTEg1THAtTWdjYm8tYms?oc=5>

### Disney Stock Hits Its Highest Since 2022 as 3 Firms Raise Their Targets
- Summary: Three analysts increased their price targets, lifting Disney stock to its highest level since 2022.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxQSVY5Y2lzMDJrMjB2dElZYTVlVFJGaVFNamI4N2NZYVN6QnhUTUpPS0Q5Wlh4Z3I0YXhGMnRwX29aTUNTbUJSVjNCMk96emxrWjdNYURPT2Y3VjdVQVZDMVR2b1dCd2tZSXdZejdTOGk2QnFDUTVrX1Vjc01ZVTBrM2J4T3d0TkhrSkhyc1ZzMDBLM1hGdmRnMkNvc0wwdmdoM0U0NXpqazhmWFNibUY3R3NWU1dZQQ?oc=5>

### Buy Disney (DIS) Stock for Higher Highs?
- Summary: A recommendation to purchase Disney shares amid expectations of higher price peaks.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxQT1pBRmhYMldlQ3RyMnVFTURlREplOFVzTXVmRFdwUUZJM2hNOUl3c1RieDlNVzFWNnF5dk1lSThhTUhfV0NtU3RKbk5UTnZkczkteElqSzJwaUtPSl9STnowRUZrQ25fWG5Gb0VSM1YtR3lUWkduUXZsRmtHN01aLVRIdFU?oc=5>

### What Is The Biggest Threat To DIS Stock?
- Summary: An analysis of potential risks facing Disney stock, questioning its future performance.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPNE50QUJRVFZtMmZnM2Qya2p1ZnZHUW9XbENidk4xNGtHZnFjem9KR201VUplTGdJWGRwTzBic1ZwVGFMOGJoMFBfQktXWk5JZVN0WWRuWGstMlBrMjFZeFZKRTlhVE5jQWJkSnVFVjc3MW5aajR1YUpuTkRIUG1OQjlod19CeTdzcGxtMzNlUm94SzdRbXJRLVZvenNZU0d3?oc=5>

### Is The Walt Disney (DIS) Overvalued After 1.0% Rally?
- Summary: A discussion on whether Disney shares are overvalued following a modest price increase.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxOWTFpNzFBeEs4UHBQMDE1MjdjXzY0bzd3MTZUOU1IWWJpd29QRFprcENRTktnZHg3RTBiNGM3V0JCQUxFSE11S2xHdHdIYmprb0VJcV9TeGUzOVU0ZW9XYk0tcDlHTHh3SGRCdU56RDJyVmRjV0RUNWVuRzhSNmZQcUFUWnB0dHR4cHdKTk1sRXY?oc=5>

## RISKS

### Walt Disney (DIS) Uses UK Loophole To Keep Avengers Budget Private After 15 Years
- Summary: Disney's use of a UK loophole to conceal Avengers budget poses a potential risk.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNSU51TmJGVmdXWElOSkVSS1psc09uTmhRcE5ucmZlN0RiRHB2M0FoZExpN2ZLZmpiU3kzcTZVUklNUzRZSkhVQVZBZ2I3STlYYUp5QjBuQWRNM2tORzRUdVZGS0djMXp2bTVsMjJRdVMwUFN3MXFrb2owdVowZ1plZ3MtdGx1b0VvQXdrVFV0SFFvQQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **DIS** | **24.20** | **2.12** | **12.46** | **15.50** | **232,753,217,536.00 USD** | **20.88** |
| NFLX | 18.96 | 9.20 | 17.46 | 11.80 | 269,333,905,408.00 USD | -29.96 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| PSKY | N/A | 0.93 | 7.95 | 0.90 | 10,992,190,464.00 USD | N/A |

Peers fetched as_of: 2026-12-24; DIS reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-24

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-17
- Revenue (latest available single quarter): 25,248,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 2,638,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1744489/000174448926000066/dis-20261003.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPQ0NxMHp3VEU1U2RwZjFEOW0zek4wMmtuSmpmM0ZlTDdWekxnLUlER05OcWRidVp0ZUFxbjhaSzU2aE8zUW1hM2RFMlJmQ1FOVmVyOGNVZTJSTFRta2k1QU1jNk5DTXdNaVFEc29KTzJFVV9RSzZWeU1zYXJLWU9ROUNHV1pHaTNVZ3ItcUptTk9Rb0hRQUtpX0c0eUMxa0VKUENMdE5ZdDQzSU5CU0FTU2Q5dGQydFFmUFBaWUZCUmvSAcYBQVVfeXFMTTQ4LXVPbDEtdU5PY1FDbHVzT2dIZjRQNUFCUFl6VmlZUnI3OU1wQm1ybkNvbXFGeDcyUU9KU1owQ0FjcXI0YVBROWhmVUpGNTNlZDdMVFhNR0Qwa0ZJLXdoT09tX05OdElCVE5LSG9aZi1hTkw5NmxEZmZDWGlOcGJjbmUzQUpRT2t0YlpXX3Z5VUNyX0pCeE1wRUt6UkhkR3N1VEpfUFAzdFhIY2hNN194M21lRDFpM2w2X2JFVk0zVEs1d1hR?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNbEVWWFgyUDY0ckRaYTkzbzR2LVUxOFlRaWtXZ0h6NTJ6WF93V1c3SkxXcTFsUzRuSHJ4VXp0UW5Kckl4d1BTTVhoWGdGS0wxeUJsVHZCVnhWSndTaDJHMFFGRGtrbFFNZTBwS19KV080WDljU3Jna0VYSzVOVG1hZFpmc2MtOGw2WVJOOVFyck9xUS1RN21EUjAydllsUml6b2pwd21GQUF0Zm11LS1OM3hFWnNuc3N4SnQ1ZGVXNU15SFU?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQbkxOWllXQ2JGbWZ4NWF6a3BKeEMwRHBjS2dIMHZKUzdrUW1hOVZMWkpUWEhOUy1FN0hRSnIyV1BUVkpaa2dwV2F0SEluWk12WGw2dnk2R2tOX2lHUExZckVmUXF1N1FnV2cyb1hPV2lNQXQtTGZTcmJOZE9lb2d6UWlxdDFDS0RUYTYxYUtRSnhTelBteDA5WTIyWVdMZDFL?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxQOHYxclN1eEZlaWF4dmIwVmhaa0xJZGQ0eENvZ0xkMVhKR0k3VDNMRlZYVEJ3UkNnUUNpSG5vT3RtcWQ4QTNmZ25yTEJ6RkZES3p3TVJUemw2S3UxNDRUWTFqTUtVZUdmVlZ2eHlhWWRVM3FaRDcwUm1OYTlKUi1RRUg2dzZKNlJQdXRSdHhoMWJ1Q2NrVlY5cVlicHNNTE9jWUJPWWl3MFpmUnBqX05lVU9SY19ZdTQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNMDhUTU9xMnk2YjlvVTVISG5idE84VXdTVm5KRENVdlpXT0R3SHJUeDBCcDRYdkRxSXZfQmtmbWE1b2FwN1lHd1hrVmVza0lCYXlrdWUyNnFiUmdHWTRXaDhTd1NwVHNDa3dUcy1xUUU4UXlaUjl0RF9wSjJHVHRCcmpzaDktb3hDWkpCYmJPcHMxRXNNeVpmRzBpVTh0dw?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNajdzbGJ6NklSbHVMbFJ0XzhOZVNEMHFPWWZ2MWNKcVIzb0tSaF9OWGZCeDlIeV9ZMVpHcUJTM3hFR0JuLWpQRGM2czlGSGxXUmtKMlNCTi05YUhMUUhXVzNmQ1lLcjRwYldmdzJjLVF0Y1VVLXJKb3RJQXU3QVduUmxwREY?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOZEJJMExJX0hhbHByVTZLWm9hY2pvaTNUZDJ1Vm4wOVFZbWhWWmRHeHBLUXZrVUprcWJsMFR5eGh2cGItM01NX1YwZWR2RVhSM1VjV2RBc2lIRWtIc0VOZ29JR1N0RUhITzJ1cU9FZTZIbWkzcVNUWTVIWExmS0RFN3RTUU52aGFBVllua09yeDZScmJNOXlsQVVBc1FZSW8?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNUmNFSEVyaUZQaExXSGVjWFk4UUZlWXBJRmpqbzRWeldRNHlZbXhNcGtIQjhyOFc0bERkbGppb1BUbkhXRWs3Zk0yWEtVQ1I1dDBjZ3p4b0tfYnV3NXZuWS1MZzBqLU4tbnFfbGI4SkU4aFZ5VVYyeGJoT055RzZPNWdLRko4VmhUMmx5bnhXendvYUpfendWYU4wOEpub3NoMlNhWEQ0cnA3dEJWMk1Fb2dHSnR5Z0R5aEthY3JhdG4?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxPcTh0VXN3TjgtYkNVU0FIbC1vRHBXcFdRd0VBTExtdlN0bEFVQnc4dTN2dFVRd3RRSFFrMXNmOUhkeFRaWEpoTmpNWmJ1MkJabVk1bC02ZjRYSk9Qd2dtaDh0MFppSTBOTncwVEREME8xdFR1VGR2LWtkUjBpLVJjU25pU0lJTU0wNmUxRXdIUW1samhucWtiM0cyODRjQTBUZkE4UDNVazJoNXJ2V2RJWTBreTEwU2RVNE9fSVhDYURDcElQa2VIWlZCb0w?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQNmtEWDZSOC1uem84QkhPMVlnRF8wSkpQeWtpYWpSY0lmSzlEa0tQdkVjMWlPV3doMWFvTG56YnhjMTM3QXF5bUpDblJIRVR1alZONng2YzFoaENKUVpvNW5iRVNXeWdwa2M1b1FBcnZLdUFXMzQyQ0RrNXdpT1BZZGI2S3Z6LUREUHA2Y0RZeWhaYnE4MnRSX0ZCcll3Z2tudlpIb1VKWHdNaFRqUmRaWA?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNVXl4d1lvVWo0SGV4Wl9DU2V1UUFwczExWGRRTS1PV3NrR0xIWjBmSjZObHFnRXotaVpIcWEzUUtKMzRMQ0RyTjg5UzRxX1ZYeGVGMU1RNW53NEFKLWNTbnZVVGV4R0JiRmZXYTJFS3pINFFhYnlralhNQlotUzZWWVMxaDhiZ0swWFpsZHJxTG8tbDN4R1FrQ2Y2b3Z2T3FOMWxSYkNkRzQ4NFNrZ0tsVDEyOVpWNDNUVEo0TXZ1Uy1XMEE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNQnBoWlpKRElMaGh4RFN5TlRTcENFQk9pbk5TdlV1ZzB2NjE3elNWaVVsdkNTaWk4YVhhYlltMHVDeVoySU9FSmR2ZjV6TW4yVFBtZ3BCT3ZsMWtldzVoaWwxMVlxTXdKZ2lkREk4bWJONHRwZEUydnJpN1JUUTNXQUV1S2JuLXBaaXExaHladGtfQjU2dFpQd2VB?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxQczRmNWVJODBmeWM4QmdDSkN0amdoRVg0bXZwQTBXaWpFYzY4RTJlQUJncjBtUzgtejhFVHAyR2tyZ1JHRnBuR3JhM2NUUHUwV084cTczcHQydXpFM1lWVy1JNlVKUFY0Q1otcWhSTjNBWktfUXZlblJUSURJa3V4Nk5rSjA1Z09kQmY2b1J3REFCWmpFTUFyMlBkTTBIakpiNTl6cGFseE9kSkgxVnc?oc=5
- https://news.google.com/rss/articles/CBMi9wFBVV95cUxNUW1lQ2tYcG9wS2V6U3dneDVXWFFYaldSRmREUTBXZUFTajZ6NDJtSmxVVmlCRlJkanU1VmJTUDFTbWQtM2xsVHd5ZFhPQnZCUUg4WFFTQ3JTTG1tMlhoZDJiWXBZa2c1d1VYVjBabHplMFZvMmNRS01Pb1VUZG9mdXFrVkdkMGtXZl9aWGllYkVDNVRMZm93YWNiaDJxT25yNGR2eHlPTUxlRFNqaU45aUpmNUc1dk5tT3ZGRXlBSkpFX1ZacTVsT1M1Ynh4N1JrZTVDeGJUdmxtRmlRR1pZMXNSc0ZtaF9nWFNMR0VTSXM2U2hjeEs4?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPT2xPcnh4LXZYWURxMGU5UUZqUGhaZVhFTU9talhCR2MtdGhPTUNidEllY1IzS3B0OURFQjZqdXd0TUg4M29tZHV5WTBGNWRmWjNlUE5lakVnSUtUZzJIN2xiMXNReS1jT1ltVlNHTWpteGQ1dFNqTUhRRnpLOHAtNEYyNzZyanhPdEdPaGhYc2tCZXZRdGFrZE1NcTh0NVlubzBWRjdR?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNTUNiOXJsa2lCMUdvcC1IOWV5MHBqR3gyLUI3UTc4SkR4anV3Vy1WRWIzcUFoSWJxUVpYWE5wYTd0VnJ0WF9ncTZMOWVQa3gtRGlUQ09DTWZBX2k1UmVYdjc3WHZMTXE3dzFEZlQwX1J2a19LaEV4QTV5V21Od2J3TmcySE8yU0FRUE1HUVlWT19OTEg1THAtTWdjYm8tYms?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxQSVY5Y2lzMDJrMjB2dElZYTVlVFJGaVFNamI4N2NZYVN6QnhUTUpPS0Q5Wlh4Z3I0YXhGMnRwX29aTUNTbUJSVjNCMk96emxrWjdNYURPT2Y3VjdVQVZDMVR2b1dCd2tZSXdZejdTOGk2QnFDUTVrX1Vjc01ZVTBrM2J4T3d0TkhrSkhyc1ZzMDBLM1hGdmRnMkNvc0wwdmdoM0U0NXpqazhmWFNibUY3R3NWU1dZQQ?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxQT1pBRmhYMldlQ3RyMnVFTURlREplOFVzTXVmRFdwUUZJM2hNOUl3c1RieDlNVzFWNnF5dk1lSThhTUhfV0NtU3RKbk5UTnZkczkteElqSzJwaUtPSl9STnowRUZrQ25fWG5Gb0VSM1YtR3lUWkduUXZsRmtHN01aLVRIdFU?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxNd1Z6TWtIdGpWOFhIbE9xM0ZzSFlHZW9Wa2dfczJ1aDZicmxRdG5acWp0QU5aWHVIRUlTZnNxUmRJeGwzcWxxNHBLWmc3WDZNTVItd0pMV05mY2NVcC1vYWVadkdQX0EyY0ZEYkVxYV9lTTMyUFczWTJyWXVjb2NjRkN3?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPNE50QUJRVFZtMmZnM2Qya2p1ZnZHUW9XbENidk4xNGtHZnFjem9KR201VUplTGdJWGRwTzBic1ZwVGFMOGJoMFBfQktXWk5JZVN0WWRuWGstMlBrMjFZeFZKRTlhVE5jQWJkSnVFVjc3MW5aajR1YUpuTkRIUG1OQjlod19CeTdzcGxtMzNlUm94SzdRbXJRLVZvenNZU0d3?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxOWTFpNzFBeEs4UHBQMDE1MjdjXzY0bzd3MTZUOU1IWWJpd29QRFprcENRTktnZHg3RTBiNGM3V0JCQUxFSE11S2xHdHdIYmprb0VJcV9TeGUzOVU0ZW9XYk0tcDlHTHh3SGRCdU56RDJyVmRjV0RUNWVuRzhSNmZQcUFUWnB0dHR4cHdKTk1sRXY?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNSU51TmJGVmdXWElOSkVSS1psc09uTmhRcE5ucmZlN0RiRHB2M0FoZExpN2ZLZmpiU3kzcTZVUklNUzRZSkhVQVZBZ2I3STlYYUp5QjBuQWRNM2tORzRUdVZGS0djMXp2bTVsMjJRdVMwUFN3MXFrb2owdVowZ1plZ3MtdGx1b0VvQXdrVFV0SFFvQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
