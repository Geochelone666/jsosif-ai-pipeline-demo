# PFE Intelligence Report

- ticker: **PFE**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/PFE/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PFE/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:50:18.028052+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 3, 'ai': 15, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/PFE** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 14 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 18.18%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 26.1100 |
| Return 1D (%) | 1.2408 |
| Return 1W (%) | -6.6166 |
| Return 1M (%) | -4.7080 |
| Return YTD (%) | 11.8818 |
| Return 1Y (%) | 10.5938 |
| Annualized volatility (%) | 21.7039 |
| Beta vs SPY | 0.1933 |
| Max drawdown (%) | -15.9717 |
| Sharpe (rf=0) | 0.5722 |
| Downside deviation (rf=0, %) | 14.8088 |
| Sortino (rf=0) | 0.8386 |
| Historical VaR 95% (1D, %) | 2.1033 |
| Historical ES 95% (1D, %) | 2.8763 |
| Correlation vs SPY | 0.1412 |
| Tracking error vs SPY (%) | 25.0042 |
| P/E (trailing) | 37.53 |
| P/B | 1.68 |
| EV/EBITDA | 7.99 |
| Revenue growth (%) | -0.40 |
| Forward P/E (estimate) | 9.12 |
| Gross margin (%) | 74.90 |
| Operating margin (%) | 29.07 |
| Return on equity (%) | 4.47 |
| Free cash flow yield (%) | 8.69 |
| MA50 | 28.5676 |
| Close vs MA50 (%) | -8.6027 |
| MA200 | 26.4586 |
| Close vs MA200 (%) | -1.3177 |
| RSI (14, Wilder) | 34.5305 |
| MACD (12,26) | -0.6845 |
| MACD signal (9) | -0.4209 |
| MACD histogram | -0.2637 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PFE': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 26.1100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.2408 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -6.6166 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.7080 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 11.8818 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 10.5938 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 21.7039 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8088 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8386 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1033 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.8763 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1412 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.0042 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1933 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.9717 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5722 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.1238 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.8980 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 29.0660 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 4.4680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 8.6867 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 37.5286 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 34.5305 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2637 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -8.6027 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.3177 -> Slightly below the moving-average trend level.

## TAILWINDS

### Pfizer Shares Edge Higher Overnight - Pfizer (NYSE:PFE)
- Summary: Pfizer Shares Edge Higher Overnight - Pfizer (NYSE:PFE)
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQbWdVQ3Y5blpUZExnS0xrRnVMQU9fS0EwdnQtNG9jMEV0NnJMSl9sV1ZqWHc2eXl5Mm1WcG92Y3k2bHJ2Mm1kOE9zVm1SdGJiaE5Hc1Itb01ETTZJMTNPekd6dkxqbm9MdmY2eEgxd3pwZV9vQzV6TUxLbFhCU2NPWGNKUzFCd1JGMjFrNDNYcm02cXNjSS1QV0dqSk9zVUN2S0hxbjF0Q2lfMDhwaHl5RUtFVDVEc3c2?oc=5>

### Pfizer wins broader EU label for Talzenna plus Xtandi in prostate cancer
- Summary: Pfizer secured EU label extension for Talzenna and Xtandi, expanding prostate cancer treatment options.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNUmVmUHRrelhVRC1yT3ZOYXc2bEdNXzdHaFJZSHRYalB3S1JONnVEcWhhT2gzbzhOenAtX1NmZ29WNmlnMjdDd2VVQ0p3akdKTnB4WWN5NkR1aUxqTlNWcDNQajE1T0F4QTZhSW5nTGlpZDVLeWNLYWRoODcwSjRVRE02Mzg3Nk9icmlHQ2dGdHE?oc=5>

### Pfizer Reaffirms 2026 Guidance, Issues 2027 Outlook
- Summary: Pfizer confirms 2026 guidance and releases 2027 outlook, signaling confidence in future performance.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQUEg1V1N6ZHRqNHI4SVRRekstTXFJOWtQRXNmSWV0eHU5YUJwNFdfNldPcEhjVWV3eFZXQm03b1pySW90Nl9QQlhQOEoxby1fRTVzMzZyQ3RHNDFORi1ZYWE3WHlZcGp3ODNUNllSNmZSZE04Y0dGUklmU0VwcmJPeGVVbjNJMGI4VFNQaUlWS0VlcWRlNHNwalY2cThFdzJTcWdGLVE3TDRwRTVDdjl5cnlPa1NpZHNBVTJUVXRVNDBaNTNPZmo0ajFSUQ?oc=5>

### Citi Remains a Hold on Pfizer (PFE)
- Summary: Citi maintains a Hold rating on Pfizer, indicating a neutral outlook for the stock.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQUzRuS2R2YnFLeHN1djZPQ3k4b3pPaHFnVTdZamZWVk1PbGw2YXhMdmplSXF6ZVBGaFM1b21pNV8xWEdsMW5nT3BqcTFhWUp3X1BnNTk1V1NaTXZ5dE1zYzRycmNZaWowUDQ0X19tQWRZNnZXRmtmTEsyYng2S3owMFJPRXJFQU16NC1qYzdRUEhsSlozRFluR2xlOFNDREZ1U1VzUDlHbTNJV1ZhbDJ6VTBScEZLZUxL?oc=5>

### Pfizer, Inc. (PFE) Stock Forecasts
- Summary: Analysts provide updated stock price targets for Pfizer, reflecting expectations of future performance.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxOZHNtbzRHWWk3anVxVTZUQ0xnZDktWXllRHh3c3NyRXI5MFpsV2FkSzU0ZjFsLTFFSkpSTHFDYVhOVnVTMWd2bTRWNnNkS3NnSkxIOHNEQlN6SVYzQTVBdEFLQ2RmTm5nNURKOEhMNlNTU3JqYW5MNFBRVzNTd2ItUlFyOUNXcFpYZTBvTA?oc=5>

## HEADWINDS

### Pfizer stock drops nearly 5% on 2027 warning, dragging healthcare sector down
- Summary: Pfizer stock drops nearly 5% on 2027 warning, dragging healthcare sector down
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxNU3ZucDNtcEltQXdWZzc3b3g4OHc1TzZRblgxNmN2dHBqaUtNR3hVMS1taVUwV25ObEpWTk5xOHllSDRUYjdkVnFfSV81VE10Uzlob0txZzNnc2doNjF4eE5BZE5KYzNpdVdrM2htSWhUNnNKSTRrWDYyNUo1WUM5c3Q2QzVTS2Y5OTVqa2NrLW1TSWdzOEl4MEJlRWkzUHJWdUdmV0dCWWU5bkVmNnl3Slh0cWF1QWROS0M2VFBsVE45WXlNRFZJbktxMDhRZ2YxQkdJOS13?oc=5>

### Why Pfizer Stock Keeps Dropping
- Summary: Stock decline noted without specific catalyst, indicating market uncertainty.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMicEFVX3lxTE1pX0ZiMHR2UWtUU0pacmo3OHc1N2pJLUpCRlY1UDRIc2xFZi1KNHBCRFUybE5lR3h5M2F2QUNfY1o5dXVpOUc0c0FLZUFyYkdhZGQyNWdMSV9ETGlqWDJEdzZyaHRhTkpjZU9qalRNYWw?oc=5>

## CATALYSTS

### Pfizer (PFE) Stock Retains Dividend Appeal for 2027
- Summary: Pfizer (PFE) Stock Retains Dividend Appeal for 2027
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNMVNITGxybWF2MExvNzdVT2ZXdzF2RjJ1dzA2bVJJaEloWmxhN3I0X2ktU1lFWTVLYlVKNkxlYnJaS2lIaDlSQ1VfZzFxTF9mVmdYOUp0YXRkeDUzNUJXRjlwbHVWNFBjeGVWd2RHd0VJcmJjQzloN25jczZabXo3WGJPZGlONExNQjkya0dVTXg?oc=5>

### Pfizer Inc. (PFE) is Attracting Investor Attention: Here is What You Should Know
- Summary: Pfizer is drawing investor interest, suggesting a short-term positive market outlook.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPQmF4aXFGOF9TZDVVVFdWX3pWV2VpSWMxR1AzbEJuZENSaUdYaXc5dUVMU1lQUzNUekhxYlpTQU13U3BqaHNyVmtSdmdIc2RqaTloWDdzTmNuU2tsY2ZNblM4RFpKSVdwbHdLZ3UzRnRLOWM4X1FvWHVTM2JkNDk5cWJ4aVhXZnNWa2hzTm5TcVhmNVJpZ2U2YVlybnlPcXM1?oc=5>

### Pfizer's $5 Billion Patent Cliff Bites As 2027 Guidance Disappoints (NYSE:PFE)
- Summary: Pfizer’s 2027 earnings guidance falls short, driven by a $5B patent cliff, raising doubts about revenue growth.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQdERSdEpoTnUtQTgwYmlSc1FGcTUwbEw0a3E1cDJqcVF2akRyOTdGSDBEQ0ZCQmJNemRrSE9icHZCQkw1cUlmb2tTOTRJaHk5ZE52VWxpNWlva1hLYTh1a25WYlN1ckM5RzJxY1U5YjBORk12WWJKeGpqRUV1WVdFZ2ppa3lraTJxS3dWRkZ6OHFDTVg5N2NEZGpUd2tKSnFuWHZGdzJzSTQ?oc=5>

### Pfizer 2027 earnings outlook trails consensus (PFE:NYSE)
- Summary: 2027 earnings forecast below consensus, raising concerns about future profitability.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeFdFcEJOVjF2Vnl6TzhkdnEzMmlRNVkyVmVQdkV0ZjlTVS12SVlHUlFlazlXNlZFNkVZSEpLZ1hndkxnSDNIWEFtdjh5Q09XaHRxNFdTUy0xQjJKRlczT2tQak9iSWxhUEs1cU1keUFGOFdEU1hSbmh1b2xpLUlrc3QwUlpVa0NxcTJR?oc=5>

### Pfizer Inc. (PFE) ELREXFIO: Phase III Trials and Expansion Opportunities in Multiple Myeloma - Slideshow
- Summary: Pfizer presented Phase III trial data for ELREXFIO, highlighting expansion prospects in multiple myeloma.
- Date: 2026-12-16 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxQaEFzNlVpMWI4cjRfXy05MDNoSXREOUpGckU1NmJoanhIM0Z2YWJCV2FTMzdJeUVnU3FTLWNNQVpENHNDYXNWd1lEdnhKT3RFM25KRl84VFVfSGs0YnlWVDB4SEVaQS1YR3BPMUhlTTJpTEVPZFl2WWgwSHFSNW5ub3BVdzRRMzhQQk9NSXNacWViSDg5T1N6SW5rZnJvdngwNmh2cWh3cHdOM0s2N0tfaHlYejJJZ0RaMXdIR2hkTkR4Rk9kUmYtbw?oc=5>

### Pfizer (PFE) Stock Looks About Right After Fresh Cancer Trial Data
- Summary: New cancer trial data suggests product performance aligns with expectations.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE9kOWRPb2FEZFcxZGFZV2dBb0E2WDcxZWJtczdoY0pHM0hzRXdtUC00bGY4ZDFTbmxydWQ4NjhmVTdXNkZWYlI4QWxmbi1obTVGbmJidkZJQnY?oc=5>

## RISKS

### Pfizer Just Announced Terrible News. Here's Why I'm Still Bullish on the Stock
- Summary: Pfizer releases unfavorable news, yet bullish stance maintained.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxQUm1jeXdfSkhzckI4MkY1bDcxVGgxazVYWWZDazhxS3VWazUyb0xmckJnb2pBbnhYTXJJMkk5ZHNFSlJibm5VcmhyMEp1eE01VjI1VEZzMkVsVGtfWkp3NnhEY2praUxyWUN5b0FTSUQxTmR1bnpQN1Fod2EyYXFUcHFUa1g0cVNONEVCLWdpTWVnUHN1dnpsOHZoZ2VEMDA5VVZBS0kxZ284MGszaDN6cEVRS2FpaUFva3FLeQ?oc=5>

### Why Pfizer (PFE) Stock Is Down Today: Analysts Cut Price Targets
- Summary: Analysts lowered price targets, dampening investor sentiment.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQb0ozZlUxWGFrT1FBMFFjWVJBRngtaDVXT09xeXdXcXJNNkV0QTlFOE5McVJVbzg5dkdyOHJXOXc5aEZsaG9GUTJMQjE2LS14WmowUHJkaW1XcGxTc1p5dXJjZGRxcmJvM2NWQUxvaWtTc0xOX2dYR1pwcWg4TVkxR1hNd3NWV2t0Tk1JMnBvRjJDRmxtTWMyQnprTG02V0pJSmc?oc=5>

### PFE Down 5% on Soft 2027 Outlook, Expects $5B Hit From Patent Losses
- Summary: Pfizer shares fell 5% after issuing a weak 2027 outlook and warning of a $5B patent loss hit.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxOS3JpWWVFRWRQQm1QNGdQMGZXU1RVdnJ4X1EtdHZYSTlkSmtydXdtOW9NaEw1MVg1Z1BaakQxbnBsR2JDY2lDZzhKRlQwamJJaUZSZjVYRW5EY0tKLXU1VGFmMmVDaVl4RHI1cmNnTy1YZDdGNXJtSndkM2dKekFMUVFZeVBCY0ZvanBEX3BYNWtLOGxsRWZhRklSeFdlMG9xWlY3b1dRM0l4ZDVFdlNOdTNIcWhUQTVZbDFSdQ?oc=5>

### Pfizer Down 9% After Issuing Dull 2027 Outlook: How to Play the Stock
- Summary: Pfizer shares plunged 9% following a weak 2027 outlook and expected patent loss impact.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxOUUllUUtwRHFZWm9YbXI2TmVZbW9xZ2U2OEtDRzZJcEs4NGtXRi1jOVdDWVB0SWJvMmFoSnpFUjZHaFJPRWVpVm91dVVtTVp6MW0zTXRVNHYwQkNxYXBKV0pnd3pPc1VPeUJZQnlTYTBjZVYzaGYxR0VVeXExcDJFR21BV3h2eEZLcEFiZElIQXNnblVBS2o2aVpWNDhEOVNiZWJNWkI0R2p0OXhCc1dhTGFEWmZlUE5qRzdsUWNacjY?oc=5>

### Why Pfizer (PFE) Stock Is Down Today
- Summary: The stock dropped today due to a disappointing 2027 outlook and anticipated patent losses.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTE85VW4xLWh5MHFpYkRXXzdhTm5rYk5PTVd0SEEwQVl4dnFNeHVyNGZraGl4VEZrNDk1UG9STjhYOGs4c3VObDk0Z0pZc0dPRFBJcWRVTDc4TEExYjBHT25tOWZYUDYtcHBOSVhvdFNBNkhUR0pRN2Y3dE5tODVldw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PFE** | **37.53** | **1.68** | **7.99** | **-0.40** | **149,735,161,856.00 USD** | **10.59** |
| MRK | 137.57 | 7.48 | 12.89 | 4.70 | 335,741,812,736.00 USD | 38.27 |
| JNJ | 38.61 | 7.51 | 18.55 | 5.90 | 612,467,867,648.00 USD | 25.90 |
| LLY | 42.66 | 29.25 | 26.28 | 38.60 | 1,177,315,442,688.00 USD | 23.42 |

Peers fetched as_of: 2026-12-22; PFE reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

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
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 16,583,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,242,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/78003/000007800326000127/pfe-20260927.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQbWdVQ3Y5blpUZExnS0xrRnVMQU9fS0EwdnQtNG9jMEV0NnJMSl9sV1ZqWHc2eXl5Mm1WcG92Y3k2bHJ2Mm1kOE9zVm1SdGJiaE5Hc1Itb01ETTZJMTNPekd6dkxqbm9MdmY2eEgxd3pwZV9vQzV6TUxLbFhCU2NPWGNKUzFCd1JGMjFrNDNYcm02cXNjSS1QV0dqSk9zVUN2S0hxbjF0Q2lfMDhwaHl5RUtFVDVEc3c2?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNUmVmUHRrelhVRC1yT3ZOYXc2bEdNXzdHaFJZSHRYalB3S1JONnVEcWhhT2gzbzhOenAtX1NmZ29WNmlnMjdDd2VVQ0p3akdKTnB4WWN5NkR1aUxqTlNWcDNQajE1T0F4QTZhSW5nTGlpZDVLeWNLYWRoODcwSjRVRE02Mzg3Nk9icmlHQ2dGdHE?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQUEg1V1N6ZHRqNHI4SVRRekstTXFJOWtQRXNmSWV0eHU5YUJwNFdfNldPcEhjVWV3eFZXQm03b1pySW90Nl9QQlhQOEoxby1fRTVzMzZyQ3RHNDFORi1ZYWE3WHlZcGp3ODNUNllSNmZSZE04Y0dGUklmU0VwcmJPeGVVbjNJMGI4VFNQaUlWS0VlcWRlNHNwalY2cThFdzJTcWdGLVE3TDRwRTVDdjl5cnlPa1NpZHNBVTJUVXRVNDBaNTNPZmo0ajFSUQ?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQUzRuS2R2YnFLeHN1djZPQ3k4b3pPaHFnVTdZamZWVk1PbGw2YXhMdmplSXF6ZVBGaFM1b21pNV8xWEdsMW5nT3BqcTFhWUp3X1BnNTk1V1NaTXZ5dE1zYzRycmNZaWowUDQ0X19tQWRZNnZXRmtmTEsyYng2S3owMFJPRXJFQU16NC1qYzdRUEhsSlozRFluR2xlOFNDREZ1U1VzUDlHbTNJV1ZhbDJ6VTBScEZLZUxL?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxOZHNtbzRHWWk3anVxVTZUQ0xnZDktWXllRHh3c3NyRXI5MFpsV2FkSzU0ZjFsLTFFSkpSTHFDYVhOVnVTMWd2bTRWNnNkS3NnSkxIOHNEQlN6SVYzQTVBdEFLQ2RmTm5nNURKOEhMNlNTU3JqYW5MNFBRVzNTd2ItUlFyOUNXcFpYZTBvTA?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQN3Y3WkpYcjNySHU1dEl1SUNrZzA1cGhKX3hjTDItSWwwWl9PVHVER2pRRkI3VU9Td3FmdkdLbk90MW9LZUdfb2JCeHEtLWhQSVF2MmZxdTBCY29JS0ZJLVNjYjE5WW9CNXU5VVU4WFZXdHFoM2FMdjFjNnFtN1JrUURHWXRMeFBzRHMxdmdsd0ViUQ?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxNU3ZucDNtcEltQXdWZzc3b3g4OHc1TzZRblgxNmN2dHBqaUtNR3hVMS1taVUwV25ObEpWTk5xOHllSDRUYjdkVnFfSV81VE10Uzlob0txZzNnc2doNjF4eE5BZE5KYzNpdVdrM2htSWhUNnNKSTRrWDYyNUo1WUM5c3Q2QzVTS2Y5OTVqa2NrLW1TSWdzOEl4MEJlRWkzUHJWdUdmV0dCWWU5bkVmNnl3Slh0cWF1QWROS0M2VFBsVE45WXlNRFZJbktxMDhRZ2YxQkdJOS13?oc=5
- https://news.google.com/rss/articles/CBMicEFVX3lxTE1pX0ZiMHR2UWtUU0pacmo3OHc1N2pJLUpCRlY1UDRIc2xFZi1KNHBCRFUybE5lR3h5M2F2QUNfY1o5dXVpOUc0c0FLZUFyYkdhZGQyNWdMSV9ETGlqWDJEdzZyaHRhTkpjZU9qalRNYWw?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE9TcGtwWmxLakxXUk5PRE1QZ2h4eXh5RWhfWUlIb0Q4d3FXME1OVUptYk9iakUwWkc0ak1SNThuX3hqUE4zZzUwVEJtRC1PVHNmT29USjNCRmRPa2d4SG0yTHFacXV6bklpNmtRdFI0U2twdzJoTEl6RXBNNXh1ZFU?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNMVNITGxybWF2MExvNzdVT2ZXdzF2RjJ1dzA2bVJJaEloWmxhN3I0X2ktU1lFWTVLYlVKNkxlYnJaS2lIaDlSQ1VfZzFxTF9mVmdYOUp0YXRkeDUzNUJXRjlwbHVWNFBjeGVWd2RHd0VJcmJjQzloN25jczZabXo3WGJPZGlONExNQjkya0dVTXg?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPQmF4aXFGOF9TZDVVVFdWX3pWV2VpSWMxR1AzbEJuZENSaUdYaXc5dUVMU1lQUzNUekhxYlpTQU13U3BqaHNyVmtSdmdIc2RqaTloWDdzTmNuU2tsY2ZNblM4RFpKSVdwbHdLZ3UzRnRLOWM4X1FvWHVTM2JkNDk5cWJ4aVhXZnNWa2hzTm5TcVhmNVJpZ2U2YVlybnlPcXM1?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQdERSdEpoTnUtQTgwYmlSc1FGcTUwbEw0a3E1cDJqcVF2akRyOTdGSDBEQ0ZCQmJNemRrSE9icHZCQkw1cUlmb2tTOTRJaHk5ZE52VWxpNWlva1hLYTh1a25WYlN1ckM5RzJxY1U5YjBORk12WWJKeGpqRUV1WVdFZ2ppa3lraTJxS3dWRkZ6OHFDTVg5N2NEZGpUd2tKSnFuWHZGdzJzSTQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeFdFcEJOVjF2Vnl6TzhkdnEzMmlRNVkyVmVQdkV0ZjlTVS12SVlHUlFlazlXNlZFNkVZSEpLZ1hndkxnSDNIWEFtdjh5Q09XaHRxNFdTUy0xQjJKRlczT2tQak9iSWxhUEs1cU1keUFGOFdEU1hSbmh1b2xpLUlrc3QwUlpVa0NxcTJR?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxQaEFzNlVpMWI4cjRfXy05MDNoSXREOUpGckU1NmJoanhIM0Z2YWJCV2FTMzdJeUVnU3FTLWNNQVpENHNDYXNWd1lEdnhKT3RFM25KRl84VFVfSGs0YnlWVDB4SEVaQS1YR3BPMUhlTTJpTEVPZFl2WWgwSHFSNW5ub3BVdzRRMzhQQk9NSXNacWViSDg5T1N6SW5rZnJvdngwNmh2cWh3cHdOM0s2N0tfaHlYejJJZ0RaMXdIR2hkTkR4Rk9kUmYtbw?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE9kOWRPb2FEZFcxZGFZV2dBb0E2WDcxZWJtczdoY0pHM0hzRXdtUC00bGY4ZDFTbmxydWQ4NjhmVTdXNkZWYlI4QWxmbi1obTVGbmJidkZJQnY?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxQUm1jeXdfSkhzckI4MkY1bDcxVGgxazVYWWZDazhxS3VWazUyb0xmckJnb2pBbnhYTXJJMkk5ZHNFSlJibm5VcmhyMEp1eE01VjI1VEZzMkVsVGtfWkp3NnhEY2praUxyWUN5b0FTSUQxTmR1bnpQN1Fod2EyYXFUcHFUa1g0cVNONEVCLWdpTWVnUHN1dnpsOHZoZ2VEMDA5VVZBS0kxZ284MGszaDN6cEVRS2FpaUFva3FLeQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQb0ozZlUxWGFrT1FBMFFjWVJBRngtaDVXT09xeXdXcXJNNkV0QTlFOE5McVJVbzg5dkdyOHJXOXc5aEZsaG9GUTJMQjE2LS14WmowUHJkaW1XcGxTc1p5dXJjZGRxcmJvM2NWQUxvaWtTc0xOX2dYR1pwcWg4TVkxR1hNd3NWV2t0Tk1JMnBvRjJDRmxtTWMyQnprTG02V0pJSmc?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxOS3JpWWVFRWRQQm1QNGdQMGZXU1RVdnJ4X1EtdHZYSTlkSmtydXdtOW9NaEw1MVg1Z1BaakQxbnBsR2JDY2lDZzhKRlQwamJJaUZSZjVYRW5EY0tKLXU1VGFmMmVDaVl4RHI1cmNnTy1YZDdGNXJtSndkM2dKekFMUVFZeVBCY0ZvanBEX3BYNWtLOGxsRWZhRklSeFdlMG9xWlY3b1dRM0l4ZDVFdlNOdTNIcWhUQTVZbDFSdQ?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxOUUllUUtwRHFZWm9YbXI2TmVZbW9xZ2U2OEtDRzZJcEs4NGtXRi1jOVdDWVB0SWJvMmFoSnpFUjZHaFJPRWVpVm91dVVtTVp6MW0zTXRVNHYwQkNxYXBKV0pnd3pPc1VPeUJZQnlTYTBjZVYzaGYxR0VVeXExcDJFR21BV3h2eEZLcEFiZElIQXNnblVBS2o2aVpWNDhEOVNiZWJNWkI0R2p0OXhCc1dhTGFEWmZlUE5qRzdsUWNacjY?oc=5
- https://news.google.com/rss/articles/CBMifkFVX3lxTE85VW4xLWh5MHFpYkRXXzdhTm5rYk5PTVd0SEEwQVl4dnFNeHVyNGZraGl4VEZrNDk1UG9STjhYOGs4c3VObDk0Z0pZc0dPRFBJcWRVTDc4TEExYjBHT25tOWZYUDYtcHBOSVhvdFNBNkhUR0pRN2Y3dE5tODVldw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
