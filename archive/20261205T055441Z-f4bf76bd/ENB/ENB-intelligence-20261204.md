# ENB Intelligence Report

- ticker: **ENB**
- Report as_of: **2026-12-04**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/ENB/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ENB/key-statistics/
- AI analysis snapshot as_of: **2026-12-04**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-05T06:16:25.571064+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 10, 'ai': 11, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261204T125203Z-1528874f/ENB** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 10 named publishers; 0 exact duplicates; 24 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 48.7100 |
| Return 1D (%) | 0.4951 |
| Return 1W (%) | 3.5722 |
| Return 1M (%) | 1.2881 |
| Return YTD (%) | 7.4749 |
| Return 1Y (%) | 6.7828 |
| Annualized volatility (%) | 18.3195 |
| Beta vs SPY | -0.0791 |
| Max drawdown (%) | -19.8462 |
| Sharpe (rf=0) | 0.4510 |
| Downside deviation (rf=0, %) | 12.8441 |
| Sortino (rf=0) | 0.6432 |
| Historical VaR 95% (1D, %) | 1.8065 |
| Historical ES 95% (1D, %) | 2.5127 |
| Correlation vs SPY | -0.0652 |
| Tracking error vs SPY (%) | 24.4834 |
| P/E (trailing) | 23.31 |
| P/B | 2.51 |
| EV/EBITDA | 13.24 |
| Revenue growth (%) | 44.00 |
| Forward P/E (estimate) | 21.95 |
| Gross margin (%) | 30.20 |
| Operating margin (%) | 12.82 |
| Return on equity (%) | 9.85 |
| Free cash flow yield (%) | N/A |
| MA50 | 46.9535 |
| Close vs MA50 (%) | 3.7409 |
| MA200 | 50.6667 |
| Close vs MA200 (%) | -3.8619 |
| RSI (14, Wilder) | 62.4128 |
| MACD (12,26) | 0.2693 |
| MACD signal (9) | 0.0117 |
| MACD histogram | 0.2576 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ENB': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 48.7100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.4951 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.5722 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.2881 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 7.4749 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 6.7828 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 18.3195 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 12.8441 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6432 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.5127 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0652 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.4834 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0791 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.8462 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4510 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.9454 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 30.1950 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 12.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.8490 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.3062 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 62.4128 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.2576 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.7409 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -3.8619 -> Slightly below the moving-average trend level.

## TAILWINDS

### Enbridge forecasts higher 2027 core profit, reaffirms medium-term growth targets (ENB:NYSE)
- Summary: Enbridge forecasts higher 2027 core profit, reaffirms medium-term growth targets (ENB:NYSE)
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxORnpOdmgtaExxS1FtVnNhUFlDek5tYlZIV3ZWZFVaU3hYN2RIZW5JSXdBUmZjMDRUWHNkSHZsTnlBeE5DalZBelJtcE1ISF9GaWRxbGpoV3Vyczk4R0FuSHVmWTFZN2tLUXZmZ3N4Um1zZ1R6d2JOOEg0V1hwOXhIOERNMGtEOW9KYXVmRk5VejRpUnVGZExFcE9BZVZyUmEyYmNfeGtVY2p2akdCOTh1TkU2U3luMG9K?oc=5>

### Enbridge (NYSE:ENB) Stock Price Breaks Above Fifty Day Moving Average - Here's Why
- Summary: Stock surpassed 50‑day MA, indicating bullish momentum.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxNR2VoRW85eGV4ckc4eV9qWUVKUm11dWpORzVtQy1hZ2ZiM1pXTF9IUzNJZzE2NTNSZ2xxaTdQdlBkeUZreFVzanR1Z204Z1FONmxTRWVfbVZlcnVFZG1jeWlRa1VtM2Rjd1kzZ2Mzc1hIYVk1NnpJRk9VSGczYlVrWUcwQ3BrNG9raDQzZ2pYQnFEaVk5M2NaRXlnbXNOYXpMN2VxV3JOc0NURmZ6SkNvSGY3dWN0U3pONW9rWVNTWE1CdmxFMzAwYjJVYWxZWERTTm5j?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Enbridge Raised Its Dividend for the 32nd Straight Year. Here's What Its 2027 Guidance Says About the High-Yielding Payout.
- Summary: Enbridge Raised Its Dividend for the 32nd Straight Year. Here's What Its 2027 Guidance Says About the High-Yielding Payout.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxQUkJ3b00zb1VRc1BUMFJnLVh6TUhmcHAwUVJnMV8tVjZ3NzVtQU9ONm12dnd2alpEdlJ2Z3NlcVZaOGtkellEQ0FDaFNIQTMzU2JiRUJJOUlWSUdxdXJnMDBLWGpyVllXY202a2Nvd1VOaGd0bTNsRFJuTmpMYUhybUN3S19GQmtpa016SlJvaUFVME5RUVQ2SU9XekZWUG84V29acWNSWU5JWlZ1TGJmVmpOY2ZldWtZN0dvZjZfdFlXbkhILU10VDdsOTNMdnVoSzNPMFNpXzY?oc=5>

### Enbridge Raises Dividend by 3.1%, Unveils 2027 Financial Guidance
- Summary: Enbridge Raises Dividend by 3.1%, Unveils 2027 Financial Guidance
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxOMXU4ZWVoZ1dhMTcxYlNSVUZCU0FaTmhiTXg0cVZTZEtudmstaVpGMXBqNUc1S3p0ZzF0ZWlvRjIzRk5xMG9YRU0teXVfVUtiekNHTVRFUklncDRBQWRQNDByY2hIaW9Cd214bkw3akN3d2llYzg2aTdHSFBRUkJvQkVwbG5BdUdURmI1aWF4UC05aDR1RDNTV0JVU2JsT3NaU09RMXZXWkpHQ2w3STJxcVh5UlN6UzBmMldz?oc=5>

### Enbridge raises its dividend for a 32nd consecutive year
- Summary: Enbridge raises its dividend for a 32nd consecutive year
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxQV0lGcjVzckdtaFNHVGZBb1FEdlRJUEhpMzJzbkVkVHlza3ZYOUh3ZVdGOVpfQzhHMFh3dEVJbzd3RG5GSjFQaE4wZG10WUZhbHNHWUUtdzl2MWhQM29td2hVOU5YZ0FlbURJS3U2SVFUY2s4amJKS2dpR21vWDAwRERBLXJSZTlLY24wdXRISzR5UzhtU3kxWkJxTnVyUVRQdGtXeEtUYWdhaEpyRmU0UDMzVkg5bWM?oc=5>

### Enbridge Announces 2027 Guidance and Dividend Increase
- Summary: Enbridge Announces 2027 Guidance and Dividend Increase
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxOTzRXTDdUZjYyZTlHRHphOVdBdDFBTkw4a2ZiU1B1c3B6c1ZFV3NpU0hQbkEtN1llS1cwcUJxOUFUeVU1NU1RZDlraXowTHZZVE1mSmpfSmQ5OFVxdEhja3dBVzZpckREeEtGSWF5ZGRCbnlUVUFMM0Fvakd2bVdvVTdTak1QV2FtLXNuOFZTZjFCWFhvaVVWTzNkSEYyeDJuYl9kdVpaTmU4ZU5ZZW9oWDFFeVcyNjY2R3QzVWFmaTdWcnBaRlY4Y1VnVzkwbVNH?oc=5>

### Enbridge Inc. (ENB) Raises Quarterly Dividend 3.1% to $1.00 per Share
- Summary: Enbridge Inc. (ENB) Raises Quarterly Dividend 3.1% to $1.00 per Share
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOODYyWGdoN044RGIxNWVTeE81RGhJclZNWVM1ajJtTjBoQldCa2dhTklnOG5TQ2U3RjhMbkxKZ1ZUdldfeDJnQlJtMFZNcTBnRUhLX1NxNHJHQ0R1bTNHbFkyTGZudkN4akUzcnExay1UbWN3NHpZMjFLVXpiclI0by0tRHJBcTAtVlB0SG1nTFF6aGZxZlJsa1JJQ2ZnSUw5UWZTTFN3b0ROYkNOYTlwSXpwOWxjR0NfekpvUXZ2Q3g2cFZG?oc=5>

### Enbridge Inc. Announces 3% Quarterly Dividend Increase for 2027
- Summary: Enbridge Inc. Announces 3% Quarterly Dividend Increase for 2027
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPb1Jsay1iUmpRMkNQZDhkc0lxMTJNWEpNLXYzVmZsTF8zVWFSZ3c3ZV9tNER2NFBKMURKVFZ4dUR6TkpfNkZCMGpNN19hOUlzSXRFcU5DZnk2UGhrUVoyWDhrWk05ZV9SeWhPdDQ4M0lCckhETkhFa0VaUjlXM2kxOHI2Zld4ekJVQmFWVF9BMDRLTWk0aDBMcmkwa3docGxIbnc?oc=5>

### Enbridge Declares 3% Dividend Increase, Announces 2027 Financial Guidance
- Summary: Enbridge Declares 3% Dividend Increase, Announces 2027 Financial Guidance
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPN1RreUY1amFrOUFRRjlpcEFjOE9Rc01abkgxb0xGVktQNDFGYU1rZWlPVTdXa29Xb3dBTkNBRkdSVVVrcDBkaEI4ekxYMFplZllvWDNRaVAtVVc0TTJBUkdmV0kwa2RKUkNDbGRpUjhBZ3lpOVhlYVJxZ2hQb2xSakx4VGlDLXo4d2c0VU1vX0JTNjBkQ0xhLWQ2dDJBY29qOUxEbXhWOExZQTlyNzJyOWlzR1g?oc=5>

### Enbridge Inc (NYSE:ENB) Raises Dividend to C$1.00 Per Share
- Summary: Enbridge Inc (NYSE:ENB) Raises Dividend to C$1.00 Per Share
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxON2pKNFNCVTdMYWhxODEwNnc1bEdHbW1wd0hCbHh6ZE90SUFuN3RObWY0ZDRKQVNkRHc0a3RMVGRLYTBCdUI1Y2xFLW4yZWgwYmI2Nl9henQ3T2djZEFSQXJaVXUyaDV5TEtrUUxBRzl4UEJzNFUxRGlGVkxXNFlvMVROcEt5Y3pCdmJiRFRmUWlTWXI3b01wU2RIbDh6ZWRpNTBYVUlOUF8zcWYxZ3cyX3BqQ0x2MkVwVkE?oc=5>

### Enbridge (TSE:ENB) Stock Price Target Cut by TD
- Summary: Enbridge (TSE:ENB) Stock Price Target Cut by TD
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQVWxhVU9lWXp4MU93OXg1NFNkajVuUzJqOUJSTXNyUVJ5YXpLVGhrMjM2SnRxb1N2eC0zanFVZm5QRHF5SzFyb2FpUlRIVG4xbE8talRvVmJtQ3JVT2xpZ2RkZEZHN2dTWjAwWFlDU19uZkFDMlFGVnFrSDZOcXE1aWhiOXp3UVU1YkYzQ01iaW1UWnNBYlVibTRoUTgtNUdtcjQ5NWlJZjhZV0E?oc=5>

### Enbridge may participate in Canada’s Pacific Link pipeline if numbers work, CEO says (ENB:NYSE)
- Summary: Enbridge CEO indicates potential participation in Pacific Link pipeline contingent on financial feasibility.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxOaFR0UGQwdExSTEUyQ3Nfem1sNjMwZFZVdFRJTzlITzVJN19tRElXZmF2RHJFbnpTRjFkdk9hME9KWHRTZ2d2cDNia2tXMXpLWGVORGlrNmUzRDV2dUFxS09EcjFoVlpfanREVEkyYzVSLWRvUG1MUFNvSms3MEVuNktqaUNGbVRHS24yR2prc1F0eGFnaFNGNkJhWXZoUXp2TTNGTTdPTjU0a3ZvbW9MVHdYSUZKR0hrQUxhZQ?oc=5>

### From Jan. 1, Enbridge's new projects executive will help deliver more than $38 billion in projects.
- Summary: Enbridge hires new projects executive to oversee $38B of future projects.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPR2YxVEhLU1pmMElBQThaX3hrX1NSNVlpdzlVVlZjdjAzVTlCSTBWckhmbWtFM3lEbHlXbGwxUlY2dTRvOERyNTdqNlRQT1VSVUhrWm9scG1ZQm5OZzAzb1lHY3JQN0M2cFB4UzZrdjFKSkNPR2pFbUJqaWVKVDVfa3p5ZkVSa1AzR3lKbXljckQtOHRPd3BOTHliSjA2U0lzUjF3M0ZRd1ZCZTY3Rkh2UW9mUlNBeGM?oc=5>

### ENB: Enbridge Inc filed SEC Form 8-K: Leadership Update, Regulation...
- Summary: Enbridge filed a Form 8-K announcing leadership changes and regulatory updates.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOUXJjeGxLYWUtRVF3NU5oVGsxRGVYTTYwY1F0bVltYXJ5bUNOblV0U3gtXzUwcmE2QW5iaDJXY2NaZWJ2R0ZZclAya1phNWFhOEk5VUt6UkhtU1B3UVBZYmhhY0U1UUs3UWQ3akpSUW5uZkh6NGZEU0huZGR4TDNRRHJ4QzJadUNoaUU5YkdMeUI3cEVGWTBaUjhGNHJVUDFkT1RRbmhNRE1UZw?oc=5>

### A CEO agreement at Enbridge (ENB) includes up to US$20,000 for financial or career counseling.
- Summary: CEO agreement offers up to $20,000 for counseling services.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQZ3drNWJWQmhFa2RmbW1lZ2ZJR3ZyR2ZoMVdFdlVkMkhPSEo3a3RubTROZWRoOElyOTRiaVVBT3FQMHNQTG9LZTY5RU0wUVpwQkFqT1BCSkdhd0drb3RHUXppMl9jTl9GbENFanNoNmFKdVR0dllGcUN0TmFCV3AwejNjWVhaTlhuelNPMDU4d214NW5uM2hVTzRPQ001U0x2ZC0yUFdwenctT3g3?oc=5>

### Analysts Offer Insights on Energy Companies: Enbridge (ENB) and Williams Co (WMB)
- Summary: Analysts discuss Enbridge’s strategy and outlook.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi9AFBVV95cUxQR01yYVpQVUk2NmdHdll6bzNaX0k5Uk9rNVBwR210YjloMkFWZFpnX01JTU1keVhoZUxTenhKTnBwdmZ2Tlp6QUJSWEE4ZXViMG9qTV85YXZvaXIwUkF4NTd4dEY3bFhSYVdhcldHc2RzdE8zMUpJX296QVRZT01telZDZDVRb0RsdXVzM1FjRnAwbVp4Q1hQQmQ2SG5KS0txNkxPSjdqb0Q3ZUMwQlNYd0Q3QUJ5VHB6dVB2ZU92WlpKTHVXYTNabGdJTVRQOWdSRGE0T0x1LXd1aTVhUjM1ay1ZeUcyaWRyN01nclRtbUJlby1N?oc=5>

### Why Enbridge (TSX:ENB) Shares Gained After It Forecast Higher Core Profit for 2027
- Summary: Enbridge raised 2027 core profit forecast, boosting shares.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPM0ZjTFFvdVBYRUV6TXJlUjFxNVdJNWtkTU5fMWJCR3Vjcy1fcENJTG01cHNsU05ScEZWdzNSZDVnSVdteVFlSGRBMmxObGU5a3l5UFNCRlNhOTBjOWRBMFdBdjNLNDdlYmJQTEYxOUtmdkdDQ2s2T1hzZHZxbnNPRmJFaWlMN2FOMDVCOEswbXNaQXg5V0xkd056VWdzcV9ZMTJDdkl6cGZKOGtsZGhv?oc=5>

### Westcoast noteholders could swap their debt for Enbridge notes on the same terms
- Summary: Westcoast debt holders may exchange for Enbridge notes.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPM1NJcmJBMWRZMlB6X3FEQUVnekpWa0N4c3ZzMHBDdG5ybGlySm1NRmp1WjlGQURIZnNYeDFBQ0l6ZU5nNEQ1TE5fLVc3VHUtTlQ2QVBJUmIwRXl1SEhFLXFYdkZFamxjR3dPRGg3RFFsTGJfNkFhWUwxOEJVanM5aG5ZaWZLUS1ZT1JaY3ZiSDJIdzdHUktDVTFic0UwSFF6NHJhUDliVWkzODZwLVdMTXMzYjI?oc=5>

### ENB: Amendment: Enbridge Inc filed SEC Form 8-K: Leadership Update, Financial Statements and Exhibits
- Summary: Enbridge filed 8-K with leadership and financial updates.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPWkN0VzBNMXl0WV9DTUNoaVNMVklBYjVoOVVDTHdoWEd0Z0Q3RVVkb0gwMXFUcGI0aXJ0RWY0cEZGemlvWDNfVEwyVVp0bmFHeEZsY2hPVWZxbEJhdnN6MlFfZkNMTVJ0aE51bmhrU0VwcmJaSlNyazJmOTRiVWM5NUNLOU1jUzMtcXB4OTNnZnkwbG12X0FGdjZJUUFhMDlQdElnalpTenZrZFBS?oc=5>

### Enbridge stock holds steady amid buyer support and resistance near C$70.69
- Summary: Shares remain flat as buyers support price near C$70.69, with resistance levels holding.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNSzI3LVJXN0hFVU1WN3pRNXhtVDdGcHdsYWNtT1p2Z1pTTkJ6NVFhRXRvUjBNS2xqX0Vhb2J0MzBxN3FKbWppWmlGLVdTVTVlQnlZbFcyQi1aSVJCSnlTQXMwd29nZDExQkNOTmNOUmwwUkR4VkxYY0VjWnhtdTJGU2VNQTlKQmJMeDBTRlVlWmZoNEZE?oc=5>

## RISKS

### ENB: SEC Form F-X filed by Enbridge Inc
- Summary: SEC filing indicates regulatory compliance; potential impact on operations uncertain.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxQRlZhdDRBTV9XbmVjVVdYc1dIT0lGRFhPN1F3cGZUbE1JNTdnaVhuUndGOXp1ZVBmTUE0b0JjOGEyV09qVTVhS254Nmtwb1NzZmJNWkFKRTlVQk1iOXROYWRpMjdjWDh6T0RaeDhsRmo3WTU1d01VcmJDeE9KcFIyRGw0OA?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ENB** | **23.31** | **2.51** | **13.24** | **44.00** | **108,672,008,192.00 USD** | **6.78** |
| TRP.TO | 25.80 | 3.89 | 17.08 | 8.80 | 99,457,490,944.00 CAD | 30.03 |
| KMI | 20.39 | 2.34 | 14.03 | 9.30 | 74,026,983,424.00 USD | 23.86 |
| EPD | 12.34 | 2.65 | 10.82 | 49.30 | 80,355,098,624.00 USD | 21.30 |

Peers fetched as_of: 2026-12-04; ENB reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-06
- Next expected earnings: 2027-02-12 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-04

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-06
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/895728/000119312526450714/enb-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiuAFBVV95cUxORnpOdmgtaExxS1FtVnNhUFlDek5tYlZIV3ZWZFVaU3hYN2RIZW5JSXdBUmZjMDRUWHNkSHZsTnlBeE5DalZBelJtcE1ISF9GaWRxbGpoV3Vyczk4R0FuSHVmWTFZN2tLUXZmZ3N4Um1zZ1R6d2JOOEg0V1hwOXhIOERNMGtEOW9KYXVmRk5VejRpUnVGZExFcE9BZVZyUmEyYmNfeGtVY2p2akdCOTh1TkU2U3luMG9K?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxNR2VoRW85eGV4ckc4eV9qWUVKUm11dWpORzVtQy1hZ2ZiM1pXTF9IUzNJZzE2NTNSZ2xxaTdQdlBkeUZreFVzanR1Z204Z1FONmxTRWVfbVZlcnVFZG1jeWlRa1VtM2Rjd1kzZ2Mzc1hIYVk1NnpJRk9VSGczYlVrWUcwQ3BrNG9raDQzZ2pYQnFEaVk5M2NaRXlnbXNOYXpMN2VxV3JOc0NURmZ6SkNvSGY3dWN0U3pONW9rWVNTWE1CdmxFMzAwYjJVYWxZWERTTm5j?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxQUkJ3b00zb1VRc1BUMFJnLVh6TUhmcHAwUVJnMV8tVjZ3NzVtQU9ONm12dnd2alpEdlJ2Z3NlcVZaOGtkellEQ0FDaFNIQTMzU2JiRUJJOUlWSUdxdXJnMDBLWGpyVllXY202a2Nvd1VOaGd0bTNsRFJuTmpMYUhybUN3S19GQmtpa016SlJvaUFVME5RUVQ2SU9XekZWUG84V29acWNSWU5JWlZ1TGJmVmpOY2ZldWtZN0dvZjZfdFlXbkhILU10VDdsOTNMdnVoSzNPMFNpXzY?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxOMXU4ZWVoZ1dhMTcxYlNSVUZCU0FaTmhiTXg0cVZTZEtudmstaVpGMXBqNUc1S3p0ZzF0ZWlvRjIzRk5xMG9YRU0teXVfVUtiekNHTVRFUklncDRBQWRQNDByY2hIaW9Cd214bkw3akN3d2llYzg2aTdHSFBRUkJvQkVwbG5BdUdURmI1aWF4UC05aDR1RDNTV0JVU2JsT3NaU09RMXZXWkpHQ2w3STJxcVh5UlN6UzBmMldz?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxQV0lGcjVzckdtaFNHVGZBb1FEdlRJUEhpMzJzbkVkVHlza3ZYOUh3ZVdGOVpfQzhHMFh3dEVJbzd3RG5GSjFQaE4wZG10WUZhbHNHWUUtdzl2MWhQM29td2hVOU5YZ0FlbURJS3U2SVFUY2s4amJKS2dpR21vWDAwRERBLXJSZTlLY24wdXRISzR5UzhtU3kxWkJxTnVyUVRQdGtXeEtUYWdhaEpyRmU0UDMzVkg5bWM?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxOTzRXTDdUZjYyZTlHRHphOVdBdDFBTkw4a2ZiU1B1c3B6c1ZFV3NpU0hQbkEtN1llS1cwcUJxOUFUeVU1NU1RZDlraXowTHZZVE1mSmpfSmQ5OFVxdEhja3dBVzZpckREeEtGSWF5ZGRCbnlUVUFMM0Fvakd2bVdvVTdTak1QV2FtLXNuOFZTZjFCWFhvaVVWTzNkSEYyeDJuYl9kdVpaTmU4ZU5ZZW9oWDFFeVcyNjY2R3QzVWFmaTdWcnBaRlY4Y1VnVzkwbVNH?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxOODYyWGdoN044RGIxNWVTeE81RGhJclZNWVM1ajJtTjBoQldCa2dhTklnOG5TQ2U3RjhMbkxKZ1ZUdldfeDJnQlJtMFZNcTBnRUhLX1NxNHJHQ0R1bTNHbFkyTGZudkN4akUzcnExay1UbWN3NHpZMjFLVXpiclI0by0tRHJBcTAtVlB0SG1nTFF6aGZxZlJsa1JJQ2ZnSUw5UWZTTFN3b0ROYkNOYTlwSXpwOWxjR0NfekpvUXZ2Q3g2cFZG?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPb1Jsay1iUmpRMkNQZDhkc0lxMTJNWEpNLXYzVmZsTF8zVWFSZ3c3ZV9tNER2NFBKMURKVFZ4dUR6TkpfNkZCMGpNN19hOUlzSXRFcU5DZnk2UGhrUVoyWDhrWk05ZV9SeWhPdDQ4M0lCckhETkhFa0VaUjlXM2kxOHI2Zld4ekJVQmFWVF9BMDRLTWk0aDBMcmkwa3docGxIbnc?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPN1RreUY1amFrOUFRRjlpcEFjOE9Rc01abkgxb0xGVktQNDFGYU1rZWlPVTdXa29Xb3dBTkNBRkdSVVVrcDBkaEI4ekxYMFplZllvWDNRaVAtVVc0TTJBUkdmV0kwa2RKUkNDbGRpUjhBZ3lpOVhlYVJxZ2hQb2xSakx4VGlDLXo4d2c0VU1vX0JTNjBkQ0xhLWQ2dDJBY29qOUxEbXhWOExZQTlyNzJyOWlzR1g?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxON2pKNFNCVTdMYWhxODEwNnc1bEdHbW1wd0hCbHh6ZE90SUFuN3RObWY0ZDRKQVNkRHc0a3RMVGRLYTBCdUI1Y2xFLW4yZWgwYmI2Nl9henQ3T2djZEFSQXJaVXUyaDV5TEtrUUxBRzl4UEJzNFUxRGlGVkxXNFlvMVROcEt5Y3pCdmJiRFRmUWlTWXI3b01wU2RIbDh6ZWRpNTBYVUlOUF8zcWYxZ3cyX3BqQ0x2MkVwVkE?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQVWxhVU9lWXp4MU93OXg1NFNkajVuUzJqOUJSTXNyUVJ5YXpLVGhrMjM2SnRxb1N2eC0zanFVZm5QRHF5SzFyb2FpUlRIVG4xbE8talRvVmJtQ3JVT2xpZ2RkZEZHN2dTWjAwWFlDU19uZkFDMlFGVnFrSDZOcXE1aWhiOXp3UVU1YkYzQ01iaW1UWnNBYlVibTRoUTgtNUdtcjQ5NWlJZjhZV0E?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxOaFR0UGQwdExSTEUyQ3Nfem1sNjMwZFZVdFRJTzlITzVJN19tRElXZmF2RHJFbnpTRjFkdk9hME9KWHRTZ2d2cDNia2tXMXpLWGVORGlrNmUzRDV2dUFxS09EcjFoVlpfanREVEkyYzVSLWRvUG1MUFNvSms3MEVuNktqaUNGbVRHS24yR2prc1F0eGFnaFNGNkJhWXZoUXp2TTNGTTdPTjU0a3ZvbW9MVHdYSUZKR0hrQUxhZQ?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPR2YxVEhLU1pmMElBQThaX3hrX1NSNVlpdzlVVlZjdjAzVTlCSTBWckhmbWtFM3lEbHlXbGwxUlY2dTRvOERyNTdqNlRQT1VSVUhrWm9scG1ZQm5OZzAzb1lHY3JQN0M2cFB4UzZrdjFKSkNPR2pFbUJqaWVKVDVfa3p5ZkVSa1AzR3lKbXljckQtOHRPd3BOTHliSjA2U0lzUjF3M0ZRd1ZCZTY3Rkh2UW9mUlNBeGM?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOUXJjeGxLYWUtRVF3NU5oVGsxRGVYTTYwY1F0bVltYXJ5bUNOblV0U3gtXzUwcmE2QW5iaDJXY2NaZWJ2R0ZZclAya1phNWFhOEk5VUt6UkhtU1B3UVBZYmhhY0U1UUs3UWQ3akpSUW5uZkh6NGZEU0huZGR4TDNRRHJ4QzJadUNoaUU5YkdMeUI3cEVGWTBaUjhGNHJVUDFkT1RRbmhNRE1UZw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQZ3drNWJWQmhFa2RmbW1lZ2ZJR3ZyR2ZoMVdFdlVkMkhPSEo3a3RubTROZWRoOElyOTRiaVVBT3FQMHNQTG9LZTY5RU0wUVpwQkFqT1BCSkdhd0drb3RHUXppMl9jTl9GbENFanNoNmFKdVR0dllGcUN0TmFCV3AwejNjWVhaTlhuelNPMDU4d214NW5uM2hVTzRPQ001U0x2ZC0yUFdwenctT3g3?oc=5
- https://news.google.com/rss/articles/CBMi9AFBVV95cUxQR01yYVpQVUk2NmdHdll6bzNaX0k5Uk9rNVBwR210YjloMkFWZFpnX01JTU1keVhoZUxTenhKTnBwdmZ2Tlp6QUJSWEE4ZXViMG9qTV85YXZvaXIwUkF4NTd4dEY3bFhSYVdhcldHc2RzdE8zMUpJX296QVRZT01telZDZDVRb0RsdXVzM1FjRnAwbVp4Q1hQQmQ2SG5KS0txNkxPSjdqb0Q3ZUMwQlNYd0Q3QUJ5VHB6dVB2ZU92WlpKTHVXYTNabGdJTVRQOWdSRGE0T0x1LXd1aTVhUjM1ay1ZeUcyaWRyN01nclRtbUJlby1N?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPM0ZjTFFvdVBYRUV6TXJlUjFxNVdJNWtkTU5fMWJCR3Vjcy1fcENJTG01cHNsU05ScEZWdzNSZDVnSVdteVFlSGRBMmxObGU5a3l5UFNCRlNhOTBjOWRBMFdBdjNLNDdlYmJQTEYxOUtmdkdDQ2s2T1hzZHZxbnNPRmJFaWlMN2FOMDVCOEswbXNaQXg5V0xkd056VWdzcV9ZMTJDdkl6cGZKOGtsZGhv?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPM1NJcmJBMWRZMlB6X3FEQUVnekpWa0N4c3ZzMHBDdG5ybGlySm1NRmp1WjlGQURIZnNYeDFBQ0l6ZU5nNEQ1TE5fLVc3VHUtTlQ2QVBJUmIwRXl1SEhFLXFYdkZFamxjR3dPRGg3RFFsTGJfNkFhWUwxOEJVanM5aG5ZaWZLUS1ZT1JaY3ZiSDJIdzdHUktDVTFic0UwSFF6NHJhUDliVWkzODZwLVdMTXMzYjI?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPWkN0VzBNMXl0WV9DTUNoaVNMVklBYjVoOVVDTHdoWEd0Z0Q3RVVkb0gwMXFUcGI0aXJ0RWY0cEZGemlvWDNfVEwyVVp0bmFHeEZsY2hPVWZxbEJhdnN6MlFfZkNMTVJ0aE51bmhrU0VwcmJaSlNyazJmOTRiVWM5NUNLOU1jUzMtcXB4OTNnZnkwbG12X0FGdjZJUUFhMDlQdElnalpTenZrZFBS?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNSzI3LVJXN0hFVU1WN3pRNXhtVDdGcHdsYWNtT1p2Z1pTTkJ6NVFhRXRvUjBNS2xqX0Vhb2J0MzBxN3FKbWppWmlGLVdTVTVlQnlZbFcyQi1aSVJCSnlTQXMwd29nZDExQkNOTmNOUmwwUkR4VkxYY0VjWnhtdTJGU2VNQTlKQmJMeDBTRlVlWmZoNEZE?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxQRlZhdDRBTV9XbmVjVVdYc1dIT0lGRFhPN1F3cGZUbE1JNTdnaVhuUndGOXp1ZVBmTUE0b0JjOGEyV09qVTVhS254Nmtwb1NzZmJNWkFKRTlVQk1iOXROYWRpMjdjWDh6T0RaeDhsRmo3WTU1d01VcmJDeE9KcFIyRGw0OA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
