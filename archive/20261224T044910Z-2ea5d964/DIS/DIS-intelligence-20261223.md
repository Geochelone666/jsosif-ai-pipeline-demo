# DIS Intelligence Report

- ticker: **DIS**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/DIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/DIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T05:03:37.159520+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 21, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/DIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **10**; {'directional_claim_without_event_type': 7, 'low_uncalibrated_model_confidence': 3}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 13 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 134.9400 |
| Return 1D (%) | 2.1112 |
| Return 1W (%) | 6.8916 |
| Return 1M (%) | 13.0692 |
| Return YTD (%) | 20.4451 |
| Return 1Y (%) | 21.0301 |
| Annualized volatility (%) | 26.6491 |
| Beta vs SPY | 0.4943 |
| Max drawdown (%) | -20.2451 |
| Sharpe (rf=0) | 0.8519 |
| Downside deviation (rf=0, %) | 17.6278 |
| Sortino (rf=0) | 1.2879 |
| Historical VaR 95% (1D, %) | 2.3418 |
| Historical ES 95% (1D, %) | 3.3566 |
| Correlation vs SPY | 0.2938 |
| Tracking error vs SPY (%) | 26.7028 |
| P/E (trailing) | 23.72 |
| P/B | 2.10 |
| EV/EBITDA | 12.36 |
| Revenue growth (%) | 15.50 |
| Forward P/E (estimate) | 15.69 |
| Gross margin (%) | 38.02 |
| Operating margin (%) | 16.57 |
| Return on equity (%) | 9.13 |
| Free cash flow yield (%) | 3.23 |
| MA50 | 120.4539 |
| Close vs MA50 (%) | 12.0262 |
| MA200 | 105.6901 |
| Close vs MA200 (%) | 27.6752 |
| RSI (14, Wilder) | 70.2623 |
| MACD (12,26) | 3.1749 |
| MACD signal (9) | 3.4081 |
| MACD histogram | -0.2332 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'DIS': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 134.9400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.1112 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.8916 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 13.0692 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 20.4451 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 21.0301 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.6491 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.6278 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2879 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.3418 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3566 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2938 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.7028 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4943 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.2451 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8519 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.6939 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 38.0230 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.5650 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.1270 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.2330 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.7153 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 70.2623 -> Overbought momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2332 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 12.0262 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 27.6752 -> Clearly above the moving-average trend level.

## TAILWINDS

### Walt Disney (DIS): Irreplaceable IP Library Drives Multi-Channel Monetization Flywheel
- Summary: Disney’s IP library fuels multi‑channel revenue growth, boosting future earnings.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNMDhUTU9xMnk2YjlvVTVISG5idE84VXdTVm5KRENVdlpXT0R3SHJUeDBCcDRYdkRxSXZfQmtmbWE1b2FwN1lHd1hrVmVza0lCYXlrdWUyNnFiUmdHWTRXaDhTd1NwVHNDa3dUcy1xUUU4UXlaUjl0RF9wSjJHVHRCcmpzaDktb3hDWkpCYmJPcHMxRXNNeVpmRzBpVTh0dw?oc=5>

### Disney Stock Price Brightens. This Trade Offers A Way Toward Discounted Shares.
- Summary: Stock price improvement suggests potential buying opportunity at lower valuation.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQbkxOWllXQ2JGbWZ4NWF6a3BKeEMwRHBjS2dIMHZKUzdrUW1hOVZMWkpUWEhOUy1FN0hRSnIyV1BUVkpaa2dwV2F0SEluWk12WGw2dnk2R2tOX2lHUExZckVmUXF1N1FnV2cyb1hPV2lNQXQtTGZTcmJOZE9lb2d6UWlxdDFDS0RUYTYxYUtRSnhTelBteDA5WTIyWVdMZDFL?oc=5>

### Disney (DIS) Stock Looks Reasonable Despite Fresh Character AI News
- Summary: Disney stock appears fair amid new AI-driven character initiatives, suggesting potential upside.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOZEJJMExJX0hhbHByVTZLWm9hY2pvaTNUZDJ1Vm4wOVFZbWhWWmRHeHBLUXZrVUprcWJsMFR5eGh2cGItM01NX1YwZWR2RVhSM1VjV2RBc2lIRWtIc0VOZ29JR1N0RUhITzJ1cU9FZTZIbWkzcVNUWTVIWExmS0RFN3RTUU52aGFBVllua09yeDZScmJNOXlsQVVBc1FZSW8?oc=5>

### Why the Market Dipped But Walt Disney (DIS) Gained Today
- Summary: Disney shares rose while the broader market fell, indicating a positive market move for the company.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOczQzSUF5UkZjM2puTDdvZU51ZDRvbmNnOG1nWHBLbWs0d2cydzR3eXNMQTZhT1cxTW5XRzFfbExTLTlCckQtNm1UcVIyTjVtV1Z2UlJZLTN6dThhZFlDZEl4eHlXcXI4V0ZtNFhpOVAyZEs5blM3TVFBMnJ1NnpmbTlsTUs?oc=5>

### Better Entertainment Stock for 2027: Comcast vs. Walt Disney
- Summary: Disney considered a stronger entertainment investment for 2027 compared to Comcast.
- Date: 2026-12-18 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQNmtEWDZSOC1uem84QkhPMVlnRF8wSkpQeWtpYWpSY0lmSzlEa0tQdkVjMWlPV3doMWFvTG56YnhjMTM3QXF5bUpDblJIRVR1alZONng2YzFoaENKUVpvNW5iRVNXeWdwa2M1b1FBcnZLdUFXMzQyQ0RrNXdpT1BZZGI2S3Z6LUREUHA2Y0RZeWhaYnE4MnRSX0ZCcll3Z2tudlpIb1VKWHdNaFRqUmRaWA?oc=5>

### Can Disney's Experiences Segment Keep Powering the Stock's Upside Run?
- Summary: Questioning whether Disney's experiences segment will sustain its contribution to stock growth.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNVXl4d1lvVWo0SGV4Wl9DU2V1UUFwczExWGRRTS1PV3NrR0xIWjBmSjZObHFnRXotaVpIcWEzUUtKMzRMQ0RyTjg5UzRxX1ZYeGVGMU1RNW53NEFKLWNTbnZVVGV4R0JiRmZXYTJFS3pINFFhYnlralhNQlotUzZWWVMxaDhiZ0swWFpsZHJxTG8tbDN4R1FrQ2Y2b3Z2T3FOMWxSYkNkRzQ4NFNrZ0tsVDEyOVpWNDNUVEo0TXZ1Uy1XMEE?oc=5>

### What's Going On With Walt Disney Stock Wednesday? - Walt Disney (NYSE:DIS)
- Summary: Discussion of current Disney stock performance and market sentiment.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNbEVWWFgyUDY0ckRaYTkzbzR2LVUxOFlRaWtXZ0h6NTJ6WF93V1c3SkxXcTFsUzRuSHJ4VXp0UW5Kckl4d1BTTVhoWGdGS0wxeUJsVHZCVnhWSndTaDJHMFFGRGtrbFFNZTBwS19KV080WDljU3Jna0VYSzVOVG1hZFpmc2MtOGw2WVJOOVFyck9xUS1RN21EUjAydllsUml6b2pwd21GQUF0Zm11LS1OM3hFWnNuc3N4SnQ1ZGVXNU15SFU?oc=5>

### Morgan Stanley Calls Disney Stock "AI-Safe" as Avengers: Doomsday Makes $1 Billion in 6 Days
- Summary: Morgan Stanley labels Disney stock AI-safe amid blockbuster earnings.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxPcTh0VXN3TjgtYkNVU0FIbC1vRHBXcFdRd0VBTExtdlN0bEFVQnc4dTN2dFVRd3RRSFFrMXNmOUhkeFRaWEpoTmpNWmJ1MkJabVk1bC02ZjRYSk9Qd2dtaDh0MFppSTBOTncwVEREME8xdFR1VGR2LWtkUjBpLVJjU25pU0lJTU0wNmUxRXdIUW1samhucWtiM0cyODRjQTBUZkE4UDNVazJoNXJ2V2RJWTBreTEwU2RVNE9fSVhDYURDcElQa2VIWlZCb0w?oc=5>

### Disney is a top pick at Needham as live sports and the IP library set it apart (DIS)
- Summary: Needham names Disney a top pick citing sports and IP strengths.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxQOHYxclN1eEZlaWF4dmIwVmhaa0xJZGQ0eENvZ0xkMVhKR0k3VDNMRlZYVEJ3UkNnUUNpSG5vT3RtcWQ4QTNmZ25yTEJ6RkZES3p3TVJUemw2S3UxNDRUWTFqTUtVZUdmVlZ2eHlhWWRVM3FaRDcwUm1OYTlKUi1RRUg2dzZKNlJQdXRSdHhoMWJ1Q2NrVlY5cVlicHNNTE9jWUJPWWl3MFpmUnBqX05lVU9SY19ZdTQ?oc=5>

### Disney vs. Netflix: Which Streaming Stock Has a Better Edge Right Now?
- Summary: Comparison of Disney and Netflix streaming market positions.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNUmNFSEVyaUZQaExXSGVjWFk4UUZlWXBJRmpqbzRWeldRNHlZbXhNcGtIQjhyOFc0bERkbGppb1BUbkhXRWs3Zk0yWEtVQ1I1dDBjZ3p4b0tfYnV3NXZuWS1MZzBqLU4tbnFfbGI4SkU4aFZ5VVYyeGJoT055RzZPNWdLRko4VmhUMmx5bnhXendvYUpfendWYU4wOEpub3NoMlNhWEQ0cnA3dEJWMk1Fb2dHSnR5Z0R5aEthY3JhdG4?oc=5>

### Buy Disney (DIS) Stock for Higher Highs?
- Summary: Advice to purchase Disney stock anticipating higher highs.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxQT1pBRmhYMldlQ3RyMnVFTURlREplOFVzTXVmRFdwUUZJM2hNOUl3c1RieDlNVzFWNnF5dk1lSThhTUhfV0NtU3RKbk5UTnZkczkteElqSzJwaUtPSl9STnowRUZrQ25fWG5Gb0VSM1YtR3lUWkduUXZsRmtHN01aLVRIdFU?oc=5>

### Walt Disney (DIS) Crossed Above the 20-Day Moving Average: What That Means for Investors
- Summary: Technical indicator suggests bullish momentum for Disney shares.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNajdzbGJ6NklSbHVMbFJ0XzhOZVNEMHFPWWZ2MWNKcVIzb0tSaF9OWGZCeDlIeV9ZMVpHcUJTM3hFR0JuLWpQRGM2czlGSGxXUmtKMlNCTi05YUhMUUhXVzNmQ1lLcjRwYldmdzJjLVF0Y1VVLXJKb3RJQXU3QVduUmxwREY?oc=5>

### Investors Heavily Search The Walt Disney Company (DIS): Here is What You Need to Know
- Summary: High search volume indicates growing investor interest.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNOUxCcFpRR0RLSGgwcDNfQkxYYVp0b2lEdTN5eWhlSlYxb3BfZndfZ1JMeVM4VVY5UFVITU92aVp4bzczOXNFVlZweFlycGhlWkxmZXZrVExHdE80Ri0xSEtVYjdKZlU4S0dhdGFSTGlpeG1uakZlajBIRFdXTEVrMkluc0Y5RTNCQWJVSHN3?oc=5>

## HEADWINDS

### Disney stock drops after 'Avengers: Doomsday' scores a record low on Rotten Tomatoes
- Summary: Poor film rating led to a sharp decline in Disney shares.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOSElqd2lhc1NoWWlmMWFpNkFIN3A3ZXZ3OXRWRnVYVDhRM3FvUHJVOGY1ckZOREJkblFfVFpDMzNyZEdoblF1ZEVyUURmUnk5TDhzWmtqZHJ6RjR5WXgtQXZjSTFmZ21TYTYwN2RnVmdaRjh3VWVucnhTa1hIb0Jhd1kteE9JNkNpLW9JRjZSSWRtemdSNXd6S3ZvUk9pYXhMTTQw?oc=5>

## CATALYSTS

### DIS Stock Surges To Over Four-Year Highs: Why These Three Analysts Have Hiked Price Targets On Disney
- Summary: DIS Stock Surges To Over Four-Year Highs: Why These Three Analysts Have Hiked Price Targets On Disney
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi9wFBVV95cUxNUW1lQ2tYcG9wS2V6U3dneDVXWFFYaldSRmREUTBXZUFTajZ6NDJtSmxVVmlCRlJkanU1VmJTUDFTbWQtM2xsVHd5ZFhPQnZCUUg4WFFTQ3JTTG1tMlhoZDJiWXBZa2c1d1VYVjBabHplMFZvMmNRS01Pb1VUZG9mdXFrVkdkMGtXZl9aWGllYkVDNVRMZm93YWNiaDJxT25yNGR2eHlPTUxlRFNqaU45aUpmNUc1dk5tT3ZGRXlBSkpFX1ZacTVsT1M1Ynh4N1JrZTVDeGJUdmxtRmlRR1pZMXNSc0ZtaF9nWFNMR0VTSXM2U2hjeEs4?oc=5>

### Wall Street Forgot About Disney’s $60 Billion Parks Plan. 2027 Is When It Starts to Matter.
- Summary: Disney plans a $60B parks expansion starting 2027, potentially boosting long‑term revenue.
- Date: 2026-12-19 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxObGpDU1p4QmJUQktkYkljNkFXZFBHT053b2FmYUwzVlZVQnJrZnZrc2M4aUlHMkxHY0RiZEJ4QTRwUlJXYU10TUI1Vy1Rc2FYT0E2RVlnMGtNbURnTEFYWW5TejFaT09iTnV2WnFjTllBNlJGR2dmLTgzLW1aM3FUY2g0WUp5SVVBWmVuOEtPakFXeDVlU0lYMw?oc=5>

### Disney Stock: Can Avengers: Doomsday Break the Opening Weekend Record?
- Summary: Potential record opening could drive stock higher.
- Date: 2026-12-19 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQSXd0TTBKX21rUVlJZDBLWW1JWEFDYlp3TTExdGJscVNfNEdEZVNEQk1Wd09FWVNxV3hCVURlcFFTUUo3OF9Bd1BZbzZRTFkxaFF4a3dXbTA1YjlBM3BWTUFLOUdEQTlBcTFJVHkxWERQZEY5TDNKOGZLOTgtUmk0dGI0bE9xNzA3aXNfLUxVckZuWjlxaGlLM3dxOTNMRTdBZ1VmbW40MGxZNElZdFR6ZA?oc=5>

### Should Analyst Upgrades Require Action From Disney Stock Investors?
- Summary: Analyst upgrades may prompt investor action.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPT2xPcnh4LXZYWURxMGU5UUZqUGhaZVhFTU9talhCR2MtdGhPTUNidEllY1IzS3B0OURFQjZqdXd0TUg4M29tZHV5WTBGNWRmWjNlUE5lakVnSUtUZzJIN2xiMXNReS1jT1ltVlNHTWpteGQ1dFNqTUhRRnpLOHAtNEYyNzZyanhPdEdPaGhYc2tCZXZRdGFrZE1NcTh0NVlubzBWRjdR?oc=5>

### Needham Names Disney Its Top Media Stock for 2027 -- Raises Price Target to $160
- Summary: Positive price target boost from Needham analyst.
- Date: 2026-12-23 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNTUNiOXJsa2lCMUdvcC1IOWV5MHBqR3gyLUI3UTc4SkR4anV3Vy1WRWIzcUFoSWJxUVpYWE5wYTd0VnJ0WF9ncTZMOWVQa3gtRGlUQ09DTWZBX2k1UmVYdjc3WHZMTXE3dzFEZlQwX1J2a19LaEV4QTV5V21Od2J3TmcySE8yU0FRUE1HUVlWT19OTEg1THAtTWdjYm8tYms?oc=5>

### Disney (DIS) Delivered Strong 2026 Revenue Growth. Odds Are 2027 Will Be Even Better
- Summary: Strong revenue growth signals positive outlook for 2027.
- Date: 2026-12-23 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQcjFhU04xRVRwNDlfTF9GenZqdmRUYU53UFA1TW9YcmhQZkNtS2VuWjZ1ZUR3bFdVVW1Pb1l3U0VVdzZ1RDVCQzRfMzZ3SS05dnZLRzlaWmV0ZEpmT1R3SEF0MkdROGVQZEhMcW5senBYeWdwbUFKTUpVejRPbVdMNDFzVXN1Z0hfaXh3SGVrTXlpVXVhT3VmeWtzUk1PU1BSRnNiN2FHLVo2Z095anl4aTE5UFIxcE1QaVdr?oc=5>

### Walt Disney (DIS) Withholds Avengers Doomsday Production Costs
- Summary: Disney is holding back production cost details for the Avengers Doomsday film, potentially affecting investor insight into the movie’s budget.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNdkxfQmI3bGZsOHhqMlFSRlVzbkExWFJkZ1ZzbkVHY1dEcnBqRVFDOFFQMGl5RWRpdmpTNFRjYUhBTUxnWlppZjhHbC02ZVc0bFJLdGt3TWdwTEVJTzhsUkJ0QmhZanpKZVRaN2ZfRi1SM2VvUzh3d0oxSks4bl9ERFdLQWJZNjl5RlFnUmFmaTc3TE5NWWhyZ1RMX2M5ejNyTTk3ai13ekN0eWNYVGYxWnMxSFhlZ2oydkNDeXU0Q211Zw?oc=5>

## RISKS

### Walt Disney (DIS) Uses UK Loophole To Keep Avengers Budget Private After 15 Years
- Summary: Disney's use of a UK loophole to conceal Avengers budget poses a potential risk.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNSU51TmJGVmdXWElOSkVSS1psc09uTmhRcE5ucmZlN0RiRHB2M0FoZExpN2ZLZmpiU3kzcTZVUklNUzRZSkhVQVZBZ2I3STlYYUp5QjBuQWRNM2tORzRUdVZGS0djMXp2bTVsMjJRdVMwUFN3MXFrb2owdVowZ1plZ3MtdGx1b0VvQXdrVFV0SFFvQQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **DIS** | **23.72** | **2.10** | **12.36** | **15.50** | **230,481,526,784.00 USD** | **21.03** |
| NFLX | 18.66 | 9.08 | 17.25 | 11.80 | 265,884,614,656.00 USD | -30.75 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| PSKY | N/A | 0.93 | 7.95 | 0.90 | 10,992,190,464.00 USD | N/A |

Peers fetched as_of: 2026-12-23; DIS reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-23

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

- https://news.google.com/rss/articles/CBMingFBVV95cUxNMDhUTU9xMnk2YjlvVTVISG5idE84VXdTVm5KRENVdlpXT0R3SHJUeDBCcDRYdkRxSXZfQmtmbWE1b2FwN1lHd1hrVmVza0lCYXlrdWUyNnFiUmdHWTRXaDhTd1NwVHNDa3dUcy1xUUU4UXlaUjl0RF9wSjJHVHRCcmpzaDktb3hDWkpCYmJPcHMxRXNNeVpmRzBpVTh0dw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQbkxOWllXQ2JGbWZ4NWF6a3BKeEMwRHBjS2dIMHZKUzdrUW1hOVZMWkpUWEhOUy1FN0hRSnIyV1BUVkpaa2dwV2F0SEluWk12WGw2dnk2R2tOX2lHUExZckVmUXF1N1FnV2cyb1hPV2lNQXQtTGZTcmJOZE9lb2d6UWlxdDFDS0RUYTYxYUtRSnhTelBteDA5WTIyWVdMZDFL?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOZEJJMExJX0hhbHByVTZLWm9hY2pvaTNUZDJ1Vm4wOVFZbWhWWmRHeHBLUXZrVUprcWJsMFR5eGh2cGItM01NX1YwZWR2RVhSM1VjV2RBc2lIRWtIc0VOZ29JR1N0RUhITzJ1cU9FZTZIbWkzcVNUWTVIWExmS0RFN3RTUU52aGFBVllua09yeDZScmJNOXlsQVVBc1FZSW8?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxOczQzSUF5UkZjM2puTDdvZU51ZDRvbmNnOG1nWHBLbWs0d2cydzR3eXNMQTZhT1cxTW5XRzFfbExTLTlCckQtNm1UcVIyTjVtV1Z2UlJZLTN6dThhZFlDZEl4eHlXcXI4V0ZtNFhpOVAyZEs5blM3TVFBMnJ1NnpmbTlsTUs?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQNmtEWDZSOC1uem84QkhPMVlnRF8wSkpQeWtpYWpSY0lmSzlEa0tQdkVjMWlPV3doMWFvTG56YnhjMTM3QXF5bUpDblJIRVR1alZONng2YzFoaENKUVpvNW5iRVNXeWdwa2M1b1FBcnZLdUFXMzQyQ0RrNXdpT1BZZGI2S3Z6LUREUHA2Y0RZeWhaYnE4MnRSX0ZCcll3Z2tudlpIb1VKWHdNaFRqUmRaWA?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNVXl4d1lvVWo0SGV4Wl9DU2V1UUFwczExWGRRTS1PV3NrR0xIWjBmSjZObHFnRXotaVpIcWEzUUtKMzRMQ0RyTjg5UzRxX1ZYeGVGMU1RNW53NEFKLWNTbnZVVGV4R0JiRmZXYTJFS3pINFFhYnlralhNQlotUzZWWVMxaDhiZ0swWFpsZHJxTG8tbDN4R1FrQ2Y2b3Z2T3FOMWxSYkNkRzQ4NFNrZ0tsVDEyOVpWNDNUVEo0TXZ1Uy1XMEE?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNbEVWWFgyUDY0ckRaYTkzbzR2LVUxOFlRaWtXZ0h6NTJ6WF93V1c3SkxXcTFsUzRuSHJ4VXp0UW5Kckl4d1BTTVhoWGdGS0wxeUJsVHZCVnhWSndTaDJHMFFGRGtrbFFNZTBwS19KV080WDljU3Jna0VYSzVOVG1hZFpmc2MtOGw2WVJOOVFyck9xUS1RN21EUjAydllsUml6b2pwd21GQUF0Zm11LS1OM3hFWnNuc3N4SnQ1ZGVXNU15SFU?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxPcTh0VXN3TjgtYkNVU0FIbC1vRHBXcFdRd0VBTExtdlN0bEFVQnc4dTN2dFVRd3RRSFFrMXNmOUhkeFRaWEpoTmpNWmJ1MkJabVk1bC02ZjRYSk9Qd2dtaDh0MFppSTBOTncwVEREME8xdFR1VGR2LWtkUjBpLVJjU25pU0lJTU0wNmUxRXdIUW1samhucWtiM0cyODRjQTBUZkE4UDNVazJoNXJ2V2RJWTBreTEwU2RVNE9fSVhDYURDcElQa2VIWlZCb0w?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxQOHYxclN1eEZlaWF4dmIwVmhaa0xJZGQ0eENvZ0xkMVhKR0k3VDNMRlZYVEJ3UkNnUUNpSG5vT3RtcWQ4QTNmZ25yTEJ6RkZES3p3TVJUemw2S3UxNDRUWTFqTUtVZUdmVlZ2eHlhWWRVM3FaRDcwUm1OYTlKUi1RRUg2dzZKNlJQdXRSdHhoMWJ1Q2NrVlY5cVlicHNNTE9jWUJPWWl3MFpmUnBqX05lVU9SY19ZdTQ?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNUmNFSEVyaUZQaExXSGVjWFk4UUZlWXBJRmpqbzRWeldRNHlZbXhNcGtIQjhyOFc0bERkbGppb1BUbkhXRWs3Zk0yWEtVQ1I1dDBjZ3p4b0tfYnV3NXZuWS1MZzBqLU4tbnFfbGI4SkU4aFZ5VVYyeGJoT055RzZPNWdLRko4VmhUMmx5bnhXendvYUpfendWYU4wOEpub3NoMlNhWEQ0cnA3dEJWMk1Fb2dHSnR5Z0R5aEthY3JhdG4?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxQT1pBRmhYMldlQ3RyMnVFTURlREplOFVzTXVmRFdwUUZJM2hNOUl3c1RieDlNVzFWNnF5dk1lSThhTUhfV0NtU3RKbk5UTnZkczkteElqSzJwaUtPSl9STnowRUZrQ25fWG5Gb0VSM1YtR3lUWkduUXZsRmtHN01aLVRIdFU?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxNd1Z6TWtIdGpWOFhIbE9xM0ZzSFlHZW9Wa2dfczJ1aDZicmxRdG5acWp0QU5aWHVIRUlTZnNxUmRJeGwzcWxxNHBLWmc3WDZNTVItd0pMV05mY2NVcC1vYWVadkdQX0EyY0ZEYkVxYV9lTTMyUFczWTJyWXVjb2NjRkN3?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNajdzbGJ6NklSbHVMbFJ0XzhOZVNEMHFPWWZ2MWNKcVIzb0tSaF9OWGZCeDlIeV9ZMVpHcUJTM3hFR0JuLWpQRGM2czlGSGxXUmtKMlNCTi05YUhMUUhXVzNmQ1lLcjRwYldmdzJjLVF0Y1VVLXJKb3RJQXU3QVduUmxwREY?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNOUxCcFpRR0RLSGgwcDNfQkxYYVp0b2lEdTN5eWhlSlYxb3BfZndfZ1JMeVM4VVY5UFVITU92aVp4bzczOXNFVlZweFlycGhlWkxmZXZrVExHdE80Ri0xSEtVYjdKZlU4S0dhdGFSTGlpeG1uakZlajBIRFdXTEVrMkluc0Y5RTNCQWJVSHN3?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOSElqd2lhc1NoWWlmMWFpNkFIN3A3ZXZ3OXRWRnVYVDhRM3FvUHJVOGY1ckZOREJkblFfVFpDMzNyZEdoblF1ZEVyUURmUnk5TDhzWmtqZHJ6RjR5WXgtQXZjSTFmZ21TYTYwN2RnVmdaRjh3VWVucnhTa1hIb0Jhd1kteE9JNkNpLW9JRjZSSWRtemdSNXd6S3ZvUk9pYXhMTTQw?oc=5
- https://news.google.com/rss/articles/CBMi9wFBVV95cUxNUW1lQ2tYcG9wS2V6U3dneDVXWFFYaldSRmREUTBXZUFTajZ6NDJtSmxVVmlCRlJkanU1VmJTUDFTbWQtM2xsVHd5ZFhPQnZCUUg4WFFTQ3JTTG1tMlhoZDJiWXBZa2c1d1VYVjBabHplMFZvMmNRS01Pb1VUZG9mdXFrVkdkMGtXZl9aWGllYkVDNVRMZm93YWNiaDJxT25yNGR2eHlPTUxlRFNqaU45aUpmNUc1dk5tT3ZGRXlBSkpFX1ZacTVsT1M1Ynh4N1JrZTVDeGJUdmxtRmlRR1pZMXNSc0ZtaF9nWFNMR0VTSXM2U2hjeEs4?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxObGpDU1p4QmJUQktkYkljNkFXZFBHT053b2FmYUwzVlZVQnJrZnZrc2M4aUlHMkxHY0RiZEJ4QTRwUlJXYU10TUI1Vy1Rc2FYT0E2RVlnMGtNbURnTEFYWW5TejFaT09iTnV2WnFjTllBNlJGR2dmLTgzLW1aM3FUY2g0WUp5SVVBWmVuOEtPakFXeDVlU0lYMw?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQSXd0TTBKX21rUVlJZDBLWW1JWEFDYlp3TTExdGJscVNfNEdEZVNEQk1Wd09FWVNxV3hCVURlcFFTUUo3OF9Bd1BZbzZRTFkxaFF4a3dXbTA1YjlBM3BWTUFLOUdEQTlBcTFJVHkxWERQZEY5TDNKOGZLOTgtUmk0dGI0bE9xNzA3aXNfLUxVckZuWjlxaGlLM3dxOTNMRTdBZ1VmbW40MGxZNElZdFR6ZA?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPT2xPcnh4LXZYWURxMGU5UUZqUGhaZVhFTU9talhCR2MtdGhPTUNidEllY1IzS3B0OURFQjZqdXd0TUg4M29tZHV5WTBGNWRmWjNlUE5lakVnSUtUZzJIN2xiMXNReS1jT1ltVlNHTWpteGQ1dFNqTUhRRnpLOHAtNEYyNzZyanhPdEdPaGhYc2tCZXZRdGFrZE1NcTh0NVlubzBWRjdR?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNTUNiOXJsa2lCMUdvcC1IOWV5MHBqR3gyLUI3UTc4SkR4anV3Vy1WRWIzcUFoSWJxUVpYWE5wYTd0VnJ0WF9ncTZMOWVQa3gtRGlUQ09DTWZBX2k1UmVYdjc3WHZMTXE3dzFEZlQwX1J2a19LaEV4QTV5V21Od2J3TmcySE8yU0FRUE1HUVlWT19OTEg1THAtTWdjYm8tYms?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQcjFhU04xRVRwNDlfTF9GenZqdmRUYU53UFA1TW9YcmhQZkNtS2VuWjZ1ZUR3bFdVVW1Pb1l3U0VVdzZ1RDVCQzRfMzZ3SS05dnZLRzlaWmV0ZEpmT1R3SEF0MkdROGVQZEhMcW5senBYeWdwbUFKTUpVejRPbVdMNDFzVXN1Z0hfaXh3SGVrTXlpVXVhT3VmeWtzUk1PU1BSRnNiN2FHLVo2Z095anl4aTE5UFIxcE1QaVdr?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNdkxfQmI3bGZsOHhqMlFSRlVzbkExWFJkZ1ZzbkVHY1dEcnBqRVFDOFFQMGl5RWRpdmpTNFRjYUhBTUxnWlppZjhHbC02ZVc0bFJLdGt3TWdwTEVJTzhsUkJ0QmhZanpKZVRaN2ZfRi1SM2VvUzh3d0oxSks4bl9ERFdLQWJZNjl5RlFnUmFmaTc3TE5NWWhyZ1RMX2M5ejNyTTk3ai13ekN0eWNYVGYxWnMxSFhlZ2oydkNDeXU0Q211Zw?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNSU51TmJGVmdXWElOSkVSS1psc09uTmhRcE5ucmZlN0RiRHB2M0FoZExpN2ZLZmpiU3kzcTZVUklNUzRZSkhVQVZBZ2I3STlYYUp5QjBuQWRNM2tORzRUdVZGS0djMXp2bTVsMjJRdVMwUFN3MXFrb2owdVowZ1plZ3MtdGx1b0VvQXdrVFV0SFFvQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
