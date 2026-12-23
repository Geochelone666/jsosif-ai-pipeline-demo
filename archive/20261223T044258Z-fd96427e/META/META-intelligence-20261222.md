# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:44:00.403626+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 5, 'ai': 14, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 13 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 28.0%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 722.4900 |
| Return 1D (%) | 1.4078 |
| Return 1W (%) | 9.6110 |
| Return 1M (%) | 28.9213 |
| Return YTD (%) | 9.8189 |
| Return 1Y (%) | 10.0390 |
| Annualized volatility (%) | 43.6650 |
| Beta vs SPY | 1.3373 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.4273 |
| Downside deviation (rf=0, %) | 28.6962 |
| Sortino (rf=0) | 0.6502 |
| Historical VaR 95% (1D, %) | 3.9718 |
| Historical ES 95% (1D, %) | 5.8106 |
| Correlation vs SPY | 0.4855 |
| Tracking error vs SPY (%) | 38.5459 |
| P/E (trailing) | 24.98 |
| P/B | 6.87 |
| EV/EBITDA | 16.38 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 20.59 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 0.90 |
| MA50 | 649.3434 |
| Close vs MA50 (%) | 11.2647 |
| MA200 | 627.4563 |
| Close vs MA200 (%) | 15.1459 |
| RSI (14, Wilder) | 66.6521 |
| MACD (12,26) | 18.6610 |
| MACD signal (9) | 9.3672 |
| MACD histogram | 9.2938 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 722.4900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.4078 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 9.6110 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 28.9213 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 9.8189 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 10.0390 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.6650 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.6962 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6502 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.9718 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8106 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4855 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 38.5459 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3373 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4273 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.5872 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9004 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.9758 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 66.6521 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 9.2938 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 11.2647 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 15.1459 -> Clearly above the moving-average trend level.

## TAILWINDS

### Meta Stock Has Jumped 11% in 7 Trading Days as Regulators Target Its Big AI Bet. Should You Buy Now or Wait?
- Summary: Meta Stock Has Jumped 11% in 7 Trading Days as Regulators Target Its Big AI Bet. Should You Buy Now or Wait?
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxQdXhTUWRvaHBxOHpNWTA2eUJ4eTV4TXItT0FsRjhjREwzdk1CM3hGR2JBVjh3UzE1UmhJSWNUVXRRRUZ6RUJkZkFOVHkzZU1UNndnUnhQUlEyY3RjN2tIUlR2ODRIQnp2ZjZYMFVvV255WU1xZm1wZXlVUWkzeC1BRmFUTDZXcFRNMkpfX0h3Ukd2dFcwcWRoeEhiVW1JLTVkNlhwaW1oY2M5VlV3RkpKUWpOcGtFT2tIYnZyQjNRdElVYVBEaWRMZmYtZ1FaR1hjaDRNVG5BM0tMWHdVT2pnWlJR?oc=5>

### Why the Market Dipped But Meta Platforms (META) Gained Today
- Summary: Meta’s stock rose today despite a broader market dip.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNSzNKb1UxQmVJc0g2ZnZBSTdZbVlNcG01ZjhqWmVDczNDYTRadkdaTTA1UUtoRVBQNXJVbU1Nd0RZelZjZ09QR3o1Q3A0SXEwMnd2S3NDSWdfd1VUTGVsOUYxcGtNSkgzVG1UQl80bzVYZGJkbEhiMXhqaGoybzBlWEtVMzBVT0gwT091MQ?oc=5>

### Meta Stock Leads 3 AI Infrastructure Picks Riding The Data Center Spending Boom
- Summary: Meta’s shares outperform other AI infrastructure stocks amid data center growth.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxQTVJGaGpiaW9VekxGMWNvN3k3YU5GR2dqWmtPdDJXT2VEQW9feXJGQlZnbU56SG1YeWk1b1UteTdxSUJNTEpFZmR3TVcyM2VfTGx4VUs3UHhyZldVcVZOeWljLTVoaTA1Z3JfWjh4RTFYQjlMSHB1QjA5T3ptNUh6QS1VNWxySDB6dVdIeU5VWVFNWFFlUVotM3IzcmJtbkNldkZTdi1FS05UVmRvV2NaNW9McDNBbWwycUlpMzBOcTQza2xubHFNa1hR0gHPAUFVX3lxTE82eGs4S05ET2tPQlhlMUhkVGpWNmRneng0emZiaVFyU19Xd3VIMC1jQ0VRUmM0YkdIaWNib3kyM3RjTGhRQzl4LWJILUJybHhXdGZRdndQamJ1OWFkV0JyeUpfSUtQMGd4cUJmVFlnSHlBWUtZZlFNdVJiNUIzVU9neFk5Sk1NY0x3eC1Sc2Rzb055OUxuU2RDaTlUcXNfc0d3a2owU1ppek9MbDI5ZWk1OU9PYm9zdzJBNVo2SGxHX1VNZk9ERGlVMWVmWlVsQQ?oc=5>

### Meta Is Up 18% in a Month and Has 55 Buy Ratings With Just One Sell. Here's What Wall Street Expects
- Summary: Meta’s stock gained 18% in a month, supported by strong buy ratings.
- Date: 2026-12-22 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxNWDFUbFdvcGpMbU9YY3d1VExxdVEzdDgzQWxWc1NMSTBtbVZGTlJKam9RU3hMZ2dRYXpXWnhFNnFkbm1UWXNPWmRyZnpXblRSZDY4STNUcDQzMk9fRnJDZGR6YzIxc3pPRmF4OGp3eXVoNHJkX1BtWllMd2kxR3hwOUxsb194NWh5ZDVoSU04MDBzNnlvUjgyQWs2RFd6dWRDY2xER0Y3cEgzZW12OGRNYzBHTW4tOWFtYVhoRC1lUzRCYVkwUG1yci1BUkNQS3Zsa1hSM3dsT2Q?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Meta Stock Rides Winning Streak. Why Analyst Says Rising Muse Costs Could Be Good Thing.
- Summary: Meta Stock Rides Winning Streak. Why Analyst Says Rising Muse Costs Could Be Good Thing.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxOZ1QzbXA2bURsb1BmV0tKbkYtWUhuV0ZSRWZWZkR1NTJWS0JKblJWZndtY0U5dVlSLXZ0eDFUSVZfZ01sNFA0cVR6a0otWldwaXZBU0hJdFFDU0Q3S3FsdUxhQ2ZlblpjalhDb2lFZ0RKbEZSS1pRSE5GMk1EQXQ1M0pR?oc=5>

### Meta Stock Rises Despite Price Target Cut on Muse AI Costs
- Summary: Meta Stock Rises Despite Price Target Cut on Muse AI Costs
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQb2RYZGZnMXd6M0MtMWEzMWthTGQxSFE0U2NVWi1JRjN0aTUyeDRfNkNyXy1fY2JMMExIb2hwNjNkMVY4TWFMaVpMbU9jZl9Ga2JPUTJwd2dnbEdHYm5yaVpFYThNbDgzdDhJSElWWTlid2RyNXpsTWk3dDloVjlwempZbmdBeGg4TVhBMkx4elAtdWEtYnJCYzBGbEpXR0pjTjVNeHoxQXNOeGx0TUhWMU1WRGVHNUEwaVl3?oc=5>

### Meta’s 2027 Enterprise AI Push: Big Market, But Long Road to Revenue
- Summary: Meta’s 2027 Enterprise AI Push: Big Market, But Long Road to Revenue
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQRGRMTzdLZklPQVU5S2FObW1uU3ZKWm05aXFYZ0VVc3BMXzFvVmQxWnVtYnRWcHdzSURfRkc0Q29HRnZpRk11Mnh4bGRsVUxZZUZIVVIzMWk1ZXNvd25wSko4T3EwWG0zUXVaRHdNR2VuQmQtNjVtR1d3U3RBbDJkcU5td21MMThZcS1GenV1WmJ3NGNXSWtv?oc=5>

### Why is Meta Platforms stock climbing today?
- Summary: Explains reasons behind Meta's current stock rise.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQYVVkbnRqSDVzeHRqU19EbzlNaFlMM184bHRTTlNhX1JOOXhGcjUtT2JoZkdhOFdDTVc0UFVQRVF5eU15VDBHZDhGQ1ZGOVoxUlIyVVBHX3c2eU1LdTNQYTE1WWVaWEVVaUtySkowZUVTVlJQTVljQl9qazV2MThUWm9meExWZ2kxSEVPS2dWTTlwWWMxajBwZHZzeTNUdG13eGM1RWVvMA?oc=5>

### 500 Million Reasons to Buy Meta Platforms Stock Today
- Summary: Promotes Meta stock as a buy opportunity.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxORFI0dUlhZkZ1SjV2UERiXzVlcUNPM1lLUmhNUGpDbmxCVnlOd3djMmxYWlNTdmNfbGlDcXhzYUhsbWw5SWR0cnRBd2JpOWo3WC1Nb1EzelJaQjM5c05SVW1FNzF6UDBiTXFfYk54dU44amliYW1hd0dORnhFR011bWVtX2tUdnpPSXA0M0VxT25DOVhkUVdXQw?oc=5>

### What's Going On With Meta Platforms Stock Monday?
- Summary: Discussion of Meta's stock performance on a specific day.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQOUhILUZDeDlTazV6Wm42MjhyWGlmVGZkUWFObF9OcTA1b0haWlU2cE1uc0Nqd0VfcWJDQzFpTXBmOWxyd20wdzBtVHdOdVNhbEJqQlBSY296VG1pWVlzdjJKVy1oaHhLSktyYThvRkFVcHptdnBGeDhBbDctZXFHWks4akxoclppeWtkejZNWi16RThVamZKcUJMYTQyQ3AtSDN4bA?oc=5>

### Meta (META) Stock Looks Cheap Based On Future Cash Flow
- Summary: Analysis suggesting Meta's stock is undervalued.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQR2RobllTdWZYcGtyY3dNS3ZyU1FYLUdZSlFMV25YX1JpTmhiQVM2aENyMjUyaUdXbV9HNDlaLUc2WFpKLWpmcklzdW1tdXdxOXQyS1ljcnJDYUR2aGtfYXVSVVczX2gxWEoyOURjSXhBbTZUaDI2UmNZeENucnhwcWlfcjF0d1lIUnQxUm9IM0FPQjFwQXZN?oc=5>

### Meta Platforms, Inc. (META) Is a Trending Stock: Facts to Know Before Betting on It
- Summary: Overview of Meta's current market status.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOU3g4VXpQdkV1YVI5OTN2dkhFWEh5Y0RFQnlUY2RyUjVpdHJfTmhfSHFBMFpfeUxXeHU2dXo1TTh3Qks2UHJna3g3RG1lSHJGOHlrSkpuNF9aeVdQc3l6VTJycnZiN3lLSVY2U0ZzWjFJdW82VEFlVjV2bzZQX2lpc1JpcVp2d0ZiMlJGQUVCMmU3VUJBNWpzeTJvWE12dw?oc=5>

### Meta Stock and 2 AI Infrastructure Leaders Backed by Data Center Spending
- Summary: Meta's data center investment alongside AI leaders.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPcG1rbzRQU3NqWm5TXzl2bU1lMHhpX2swNE5uWnJjZzJNYVotSlJwRG81NG9NNkNTam81eXJoaWd1SElLMmZVbE1XWURGSzRQLXU2dWdYeG5TUDQxLU5YbG9zLUR2dXZVUHBIbTkwcGNtcTkzWlltbDFIeFBiZmtQV3k1dDVWTDhqR25BME1tS3lIVW5ZdWlfcGJR?oc=5>

### Meta, Amazon Stock Buoy Poor Confidence Read
- Summary: Meta’s stock performance noted amid low confidence sentiment.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQeTFSN2t0NnF2MUF3TGk1SFdPUmJqTEdVWS15QVkwSGR0bzNYRGNFUTdwUEp0SWswV1ZjVS00M2l6SDB0UktsVHVPMmpGdUtHbmcxUm5xUFAwVHVEQ19vQ2Npa1RzWWlKcndOaGlzUExkTzB2Und0UU8xSU9yQmtUOGQ3RnNtS2pFaDR5bTJUNFM?oc=5>

### Analysts Offer Insights on Communication Services Companies: AT&T (T) and Meta Platforms (META)
- Summary: Analyst commentary on Meta’s prospects.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAJBVV95cUxOVm1BeDRyLXh3ajhQVzhzRDl5dTVKeHc5emJjclFjMUpPam1RVkxWWDQ2Yi1Lem91X2c2TzJiSmwxeXBOZTRybU9XOE1Sa2NQM0dfeWI1YTNsTzRaRlVfQnZTWFJmM1ZDa2pEbU05WVhranI3VWdlT2pVZ3NfYzBWdnJyMG1tLVcyUlRoa3lwX0t2cWpMYnFHaWtOQWt4X1hSdWR5Rm1IcHFqLVlfamJSdlRCVW11NDVTbmFMMk1GT1BVM09HNjFoSnNPOUFEQjF4MGJSUWJsdUdCcHpzTHZRNHBlS3JSalVraXJhazhaNVR2YjRpbV9scjlIa1VoeUx5?oc=5>

### Meta To $880? Here Are 10 Top Analyst Forecasts For Tuesday
- Summary: Analyst forecasts targeting Meta’s stock price.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxNZFBQUDBiNmpaNE9xZDRhdG9XeVBVVE02RzRuR3VtV3VOeVdFaXRKZGpoSk1Ta2F5NWpUVVRHUktDdFJldUg0ejQ3NEtfQUpiSVV3eWZrSXBlTkV6RmNaMm5hSy00WEJnMlR3YUZ2QjBCcEJ4akNGRml0SkZDNldfYmd3QlVKS3E4NW5lMzNBZnhuUERSQ1A4TldERHpHazR5S19XcEJKYnV5V0x0cnFDbnRObEdXMUVXSThtWnRuMmxXS19yemd0NHJibWc?oc=5>

### Billionaire Daniel Loeb's Third Point Sold All 20 Million Warner Bros. Discovery Shares and Opened a $475 Million Meta Stake
- Summary: Major stake acquisition in Meta by Third Point.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi-AFBVV95cUxPalVadVoyd2lwZDBSQ2lDWTU4STZFQ0M2YUFBZDZVWmowMW1heUMxQUFHMGxVMndxQm9IbGRlNzZOQmp6ei1UNnRiQm1kUkhfWEZRNlNtU2kyT0pCVFpGRXZMQ1hIUUNQVWRYNlhfNGx2UWpqNGtEMVJXRzgzY2dOQjIzN3BFLTZaNGVoeWpMaVpPQXk2RW1BUmtJNHVDZVk0MS0zVHoyLXBTM215V3NlVk5BbURZUEpBUk5xcGg1YXVzMXBRY0pnSmRNNHZOUUN3TmVDZ2gyWDNkVUhwbmJldVluYnRvZjBoUWVEcldxbHIzdTR0X2p2bg?oc=5>

### Meta faces competition scrutiny in India over WhatsApp AI policy (META)
- Summary: Regulatory scrutiny over Meta’s WhatsApp AI policy in India.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPbHotREszbVJJRlo4S2xSdGJWRllYQ1h4REFRbDFWb2xZNkxnVXltZldTVWRDUms0YjZud2lUZVB5TGJ1WUVBSTRwTG56bFo3aFFpYTZhXzZ5UVNqNEx0V2FtRXgta2RfZUxqMnVnZUlUeXhZNFZ4UnphUTdCUEFpSUJ6UGdKZ0NSTHNQdEp2ZlhjU3Jpa0tkYUFFZ3BlMmRTX1hwVQ?oc=5>

## RISKS

### Meta (META) Draws New India Antitrust Probe Over Rival AI Assistants
- Summary: Meta (META) Draws New India Antitrust Probe Over Rival AI Assistants
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPY3JicTRWTmNzaEJXQWg3SVc4cmoxazZZZU1KUDBrdC05RF9YenlqNlBfekZBS0xFaEtuRTB3SHFLamV6dlpHTVV5ZmozVXhzLXE4UHctbUVXSFFXU1F1cWlIQ2JsZDdHQ2szN2QxNF9pRmJXYTIxVjJoRjdWb0UxY3E3YktEaXo2X0tYY3B6MUZkY0tTSG1hSlNMdw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **24.98** | **6.87** | **16.38** | **26.10** | **1,871,270,772,736.00 USD** | **10.04** |
| GOOGL | 15.00 | 5.40 | 18.69 | 24.70 | 3,564,276,547,584.00 USD | -5.28 |
| SNAP | N/A | 4.53 | 60.76 | 14.30 | 10,152,271,872.00 USD | -23.25 |
| PINS | 86.25 | 3.82 | 39.16 | 11.90 | 11,871,612,928.00 USD | -21.55 |

Peers fetched as_of: 2026-12-22; META reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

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
- Filing date: 2026-10-22
- Revenue (latest available single quarter): 13,727,000,000.00 USD; period 2018-07-01/2018-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 9,860,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi4gFBVV95cUxQdXhTUWRvaHBxOHpNWTA2eUJ4eTV4TXItT0FsRjhjREwzdk1CM3hGR2JBVjh3UzE1UmhJSWNUVXRRRUZ6RUJkZkFOVHkzZU1UNndnUnhQUlEyY3RjN2tIUlR2ODRIQnp2ZjZYMFVvV255WU1xZm1wZXlVUWkzeC1BRmFUTDZXcFRNMkpfX0h3Ukd2dFcwcWRoeEhiVW1JLTVkNlhwaW1oY2M5VlV3RkpKUWpOcGtFT2tIYnZyQjNRdElVYVBEaWRMZmYtZ1FaR1hjaDRNVG5BM0tMWHdVT2pnWlJR?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNSzNKb1UxQmVJc0g2ZnZBSTdZbVlNcG01ZjhqWmVDczNDYTRadkdaTTA1UUtoRVBQNXJVbU1Nd0RZelZjZ09QR3o1Q3A0SXEwMnd2S3NDSWdfd1VUTGVsOUYxcGtNSkgzVG1UQl80bzVYZGJkbEhiMXhqaGoybzBlWEtVMzBVT0gwT091MQ?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxQTVJGaGpiaW9VekxGMWNvN3k3YU5GR2dqWmtPdDJXT2VEQW9feXJGQlZnbU56SG1YeWk1b1UteTdxSUJNTEpFZmR3TVcyM2VfTGx4VUs3UHhyZldVcVZOeWljLTVoaTA1Z3JfWjh4RTFYQjlMSHB1QjA5T3ptNUh6QS1VNWxySDB6dVdIeU5VWVFNWFFlUVotM3IzcmJtbkNldkZTdi1FS05UVmRvV2NaNW9McDNBbWwycUlpMzBOcTQza2xubHFNa1hR0gHPAUFVX3lxTE82eGs4S05ET2tPQlhlMUhkVGpWNmRneng0emZiaVFyU19Xd3VIMC1jQ0VRUmM0YkdIaWNib3kyM3RjTGhRQzl4LWJILUJybHhXdGZRdndQamJ1OWFkV0JyeUpfSUtQMGd4cUJmVFlnSHlBWUtZZlFNdVJiNUIzVU9neFk5Sk1NY0x3eC1Sc2Rzb055OUxuU2RDaTlUcXNfc0d3a2owU1ppek9MbDI5ZWk1OU9PYm9zdzJBNVo2SGxHX1VNZk9ERGlVMWVmWlVsQQ?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxNWDFUbFdvcGpMbU9YY3d1VExxdVEzdDgzQWxWc1NMSTBtbVZGTlJKam9RU3hMZ2dRYXpXWnhFNnFkbm1UWXNPWmRyZnpXblRSZDY4STNUcDQzMk9fRnJDZGR6YzIxc3pPRmF4OGp3eXVoNHJkX1BtWllMd2kxR3hwOUxsb194NWh5ZDVoSU04MDBzNnlvUjgyQWs2RFd6dWRDY2xER0Y3cEgzZW12OGRNYzBHTW4tOWFtYVhoRC1lUzRCYVkwUG1yci1BUkNQS3Zsa1hSM3dsT2Q?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxOZ1QzbXA2bURsb1BmV0tKbkYtWUhuV0ZSRWZWZkR1NTJWS0JKblJWZndtY0U5dVlSLXZ0eDFUSVZfZ01sNFA0cVR6a0otWldwaXZBU0hJdFFDU0Q3S3FsdUxhQ2ZlblpjalhDb2lFZ0RKbEZSS1pRSE5GMk1EQXQ1M0pR?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQb2RYZGZnMXd6M0MtMWEzMWthTGQxSFE0U2NVWi1JRjN0aTUyeDRfNkNyXy1fY2JMMExIb2hwNjNkMVY4TWFMaVpMbU9jZl9Ga2JPUTJwd2dnbEdHYm5yaVpFYThNbDgzdDhJSElWWTlid2RyNXpsTWk3dDloVjlwempZbmdBeGg4TVhBMkx4elAtdWEtYnJCYzBGbEpXR0pjTjVNeHoxQXNOeGx0TUhWMU1WRGVHNUEwaVl3?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQRGRMTzdLZklPQVU5S2FObW1uU3ZKWm05aXFYZ0VVc3BMXzFvVmQxWnVtYnRWcHdzSURfRkc0Q29HRnZpRk11Mnh4bGRsVUxZZUZIVVIzMWk1ZXNvd25wSko4T3EwWG0zUXVaRHdNR2VuQmQtNjVtR1d3U3RBbDJkcU5td21MMThZcS1GenV1WmJ3NGNXSWtv?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQYVVkbnRqSDVzeHRqU19EbzlNaFlMM184bHRTTlNhX1JOOXhGcjUtT2JoZkdhOFdDTVc0UFVQRVF5eU15VDBHZDhGQ1ZGOVoxUlIyVVBHX3c2eU1LdTNQYTE1WWVaWEVVaUtySkowZUVTVlJQTVljQl9qazV2MThUWm9meExWZ2kxSEVPS2dWTTlwWWMxajBwZHZzeTNUdG13eGM1RWVvMA?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxORFI0dUlhZkZ1SjV2UERiXzVlcUNPM1lLUmhNUGpDbmxCVnlOd3djMmxYWlNTdmNfbGlDcXhzYUhsbWw5SWR0cnRBd2JpOWo3WC1Nb1EzelJaQjM5c05SVW1FNzF6UDBiTXFfYk54dU44amliYW1hd0dORnhFR011bWVtX2tUdnpPSXA0M0VxT25DOVhkUVdXQw?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQOUhILUZDeDlTazV6Wm42MjhyWGlmVGZkUWFObF9OcTA1b0haWlU2cE1uc0Nqd0VfcWJDQzFpTXBmOWxyd20wdzBtVHdOdVNhbEJqQlBSY296VG1pWVlzdjJKVy1oaHhLSktyYThvRkFVcHptdnBGeDhBbDctZXFHWks4akxoclppeWtkejZNWi16RThVamZKcUJMYTQyQ3AtSDN4bA?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQR2RobllTdWZYcGtyY3dNS3ZyU1FYLUdZSlFMV25YX1JpTmhiQVM2aENyMjUyaUdXbV9HNDlaLUc2WFpKLWpmcklzdW1tdXdxOXQyS1ljcnJDYUR2aGtfYXVSVVczX2gxWEoyOURjSXhBbTZUaDI2UmNZeENucnhwcWlfcjF0d1lIUnQxUm9IM0FPQjFwQXZN?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOU3g4VXpQdkV1YVI5OTN2dkhFWEh5Y0RFQnlUY2RyUjVpdHJfTmhfSHFBMFpfeUxXeHU2dXo1TTh3Qks2UHJna3g3RG1lSHJGOHlrSkpuNF9aeVdQc3l6VTJycnZiN3lLSVY2U0ZzWjFJdW82VEFlVjV2bzZQX2lpc1JpcVp2d0ZiMlJGQUVCMmU3VUJBNWpzeTJvWE12dw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPcG1rbzRQU3NqWm5TXzl2bU1lMHhpX2swNE5uWnJjZzJNYVotSlJwRG81NG9NNkNTam81eXJoaWd1SElLMmZVbE1XWURGSzRQLXU2dWdYeG5TUDQxLU5YbG9zLUR2dXZVUHBIbTkwcGNtcTkzWlltbDFIeFBiZmtQV3k1dDVWTDhqR25BME1tS3lIVW5ZdWlfcGJR?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQeTFSN2t0NnF2MUF3TGk1SFdPUmJqTEdVWS15QVkwSGR0bzNYRGNFUTdwUEp0SWswV1ZjVS00M2l6SDB0UktsVHVPMmpGdUtHbmcxUm5xUFAwVHVEQ19vQ2Npa1RzWWlKcndOaGlzUExkTzB2Und0UU8xSU9yQmtUOGQ3RnNtS2pFaDR5bTJUNFM?oc=5
- https://news.google.com/rss/articles/CBMigAJBVV95cUxOVm1BeDRyLXh3ajhQVzhzRDl5dTVKeHc5emJjclFjMUpPam1RVkxWWDQ2Yi1Lem91X2c2TzJiSmwxeXBOZTRybU9XOE1Sa2NQM0dfeWI1YTNsTzRaRlVfQnZTWFJmM1ZDa2pEbU05WVhranI3VWdlT2pVZ3NfYzBWdnJyMG1tLVcyUlRoa3lwX0t2cWpMYnFHaWtOQWt4X1hSdWR5Rm1IcHFqLVlfamJSdlRCVW11NDVTbmFMMk1GT1BVM09HNjFoSnNPOUFEQjF4MGJSUWJsdUdCcHpzTHZRNHBlS3JSalVraXJhazhaNVR2YjRpbV9scjlIa1VoeUx5?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxNZFBQUDBiNmpaNE9xZDRhdG9XeVBVVE02RzRuR3VtV3VOeVdFaXRKZGpoSk1Ta2F5NWpUVVRHUktDdFJldUg0ejQ3NEtfQUpiSVV3eWZrSXBlTkV6RmNaMm5hSy00WEJnMlR3YUZ2QjBCcEJ4akNGRml0SkZDNldfYmd3QlVKS3E4NW5lMzNBZnhuUERSQ1A4TldERHpHazR5S19XcEJKYnV5V0x0cnFDbnRObEdXMUVXSThtWnRuMmxXS19yemd0NHJibWc?oc=5
- https://news.google.com/rss/articles/CBMi-AFBVV95cUxPalVadVoyd2lwZDBSQ2lDWTU4STZFQ0M2YUFBZDZVWmowMW1heUMxQUFHMGxVMndxQm9IbGRlNzZOQmp6ei1UNnRiQm1kUkhfWEZRNlNtU2kyT0pCVFpGRXZMQ1hIUUNQVWRYNlhfNGx2UWpqNGtEMVJXRzgzY2dOQjIzN3BFLTZaNGVoeWpMaVpPQXk2RW1BUmtJNHVDZVk0MS0zVHoyLXBTM215V3NlVk5BbURZUEpBUk5xcGg1YXVzMXBRY0pnSmRNNHZOUUN3TmVDZ2gyWDNkVUhwbmJldVluYnRvZjBoUWVEcldxbHIzdTR0X2p2bg?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPbHotREszbVJJRlo4S2xSdGJWRllYQ1h4REFRbDFWb2xZNkxnVXltZldTVWRDUms0YjZud2lUZVB5TGJ1WUVBSTRwTG56bFo3aFFpYTZhXzZ5UVNqNEx0V2FtRXgta2RfZUxqMnVnZUlUeXhZNFZ4UnphUTdCUEFpSUJ6UGdKZ0NSTHNQdEp2ZlhjU3Jpa0tkYUFFZ3BlMmRTX1hwVQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPY3JicTRWTmNzaEJXQWg3SVc4cmoxazZZZU1KUDBrdC05RF9YenlqNlBfekZBS0xFaEtuRTB3SHFLamV6dlpHTVV5ZmozVXhzLXE4UHctbUVXSFFXU1F1cWlIQ2JsZDdHQ2szN2QxNF9pRmJXYTIxVjJoRjdWb0UxY3E3YktEaXo2X0tYY3B6MUZkY0tTSG1hSlNMdw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
