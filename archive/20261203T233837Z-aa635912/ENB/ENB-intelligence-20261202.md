# ENB Intelligence Report

- ticker: **ENB**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/ENB/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ENB/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:53:50.776022+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 6, 'ai': 13, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/ENB** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 10 named publishers; 1 exact duplicates; 21 HTTPS source links; largest publisher share 19.05%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 48.7100 |
| Return 1D (%) | 1.2471 |
| Return 1W (%) | 3.7487 |
| Return 1M (%) | 0.4235 |
| Return YTD (%) | 7.4749 |
| Return 1Y (%) | 6.8494 |
| Annualized volatility (%) | 18.3397 |
| Beta vs SPY | -0.0777 |
| Max drawdown (%) | -19.8462 |
| Sharpe (rf=0) | 0.4541 |
| Downside deviation (rf=0, %) | 12.8565 |
| Sortino (rf=0) | 0.6478 |
| Historical VaR 95% (1D, %) | 1.8065 |
| Historical ES 95% (1D, %) | 2.5127 |
| Correlation vs SPY | -0.0636 |
| Tracking error vs SPY (%) | 24.4310 |
| P/E (trailing) | 23.42 |
| P/B | 2.50 |
| EV/EBITDA | 13.24 |
| Revenue growth (%) | 44.00 |
| Forward P/E (estimate) | 21.84 |
| Gross margin (%) | 30.20 |
| Operating margin (%) | 12.82 |
| Return on equity (%) | 9.85 |
| Free cash flow yield (%) | N/A |
| MA50 | 46.8870 |
| Close vs MA50 (%) | 3.8880 |
| MA200 | 50.6728 |
| Close vs MA200 (%) | -3.8735 |
| RSI (14, Wilder) | 63.3315 |
| MACD (12,26) | 0.0945 |
| MACD signal (9) | -0.1116 |
| MACD histogram | 0.2061 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ENB': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 48.7100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.2471 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.7487 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.4235 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 7.4749 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 6.8494 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 18.3397 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 12.8565 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6478 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.5127 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0636 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.4310 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0777 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.8462 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4541 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.8372 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 30.1950 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 12.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.8490 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.4155 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 63.3315 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.2061 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.8880 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -3.8735 -> Slightly below the moving-average trend level.

## TAILWINDS

### Enbridge forecasts higher 2027 core profit, reaffirms medium-term growth targets (ENB:NYSE)
- Summary: Enbridge forecasts higher 2027 core profit, reaffirms medium-term growth targets (ENB:NYSE)
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxORnpOdmgtaExxS1FtVnNhUFlDek5tYlZIV3ZWZFVaU3hYN2RIZW5JSXdBUmZjMDRUWHNkSHZsTnlBeE5DalZBelJtcE1ISF9GaWRxbGpoV3Vyczk4R0FuSHVmWTFZN2tLUXZmZ3N4Um1zZ1R6d2JOOEg0V1hwOXhIOERNMGtEOW9KYXVmRk5VejRpUnVGZExFcE9BZVZyUmEyYmNfeGtVY2p2akdCOTh1TkU2U3luMG9K?oc=5>

### Enbridge (NYSE:ENB) Stock Price Breaks Above Fifty Day Moving Average - Here's Why
- Summary: Stock surpassed 50‑day MA, indicating bullish momentum.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxNR2VoRW85eGV4ckc4eV9qWUVKUm11dWpORzVtQy1hZ2ZiM1pXTF9IUzNJZzE2NTNSZ2xxaTdQdlBkeUZreFVzanR1Z204Z1FONmxTRWVfbVZlcnVFZG1jeWlRa1VtM2Rjd1kzZ2Mzc1hIYVk1NnpJRk9VSGczYlVrWUcwQ3BrNG9raDQzZ2pYQnFEaVk5M2NaRXlnbXNOYXpMN2VxV3JOc0NURmZ6SkNvSGY3dWN0U3pONW9rWVNTWE1CdmxFMzAwYjJVYWxZWERTTm5j?oc=5>

### Enbridge (TSX:ENB) Stock Looks About Right Following Line 3 Stake Sale Talks
- Summary: Stock remains stable after Line 3 stake sale discussions.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxORkgxcjgyekN5SzdvN1M1aGJxLTl5ZTE3aHVWZkpjU1BDdTByQlZBekl2NzFZQWFFWkFFUDNoS1locUhaMk4wd0YtdlBJXzlCVmdQQkVzTE9zVDE0MG95MlRrOHRJekpqZDdZNEU1SW1WbENVOExsWU9sWTQxaWFWS2NOOThXX1gtOUdRYkJPQ1h4c1E1ZHZuUVRQLXYzOVlyU1dlTWRoUlAxWXZEVnVMbFd3cWJ3NDA4TWNtM1lwYXo3dG4zUFRn0gHMAUFVX3lxTE9iNEU0ZkJFSnNaemRIbUFSNEJSVFNpYVVCakh1cXhtM2o4d0dfNDlpSUhINUw0aGZJWmRYSDZseTdEaGRXd2t5TzN5MGVVa0xmMkc2N0RNMU1peWdPTWRXdTl3NVJGUnhzdWdQRHdGR1gwS0tyQkpKcnlNUm9FNEhnOGJCQ0loTWdFamxSaDVkLUVLTFFDcTBVZ3dxMHpLeXhZUW9KRTIyWncwMUZkSC1mUS1xamFvNHZNWEtOU2xtX21LaFdPYnRhc0dZNg?oc=5>

### Why Enbridge (TSX:ENB) climbed on the S&P/TSX Composite: energy stocks led the index higher
- Summary: Enbridge benefited from broader energy sector rally.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.88
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxQVXFsOWg1eGxRQmNNZFpabW5fb0RlOEZqME9lbTlGN21rNk1CSllnX2FTUXlYQ0JlSFR1UUx0ZlliSXRKQnpqRlZybU1DdlRyYl9VYlR1WS1reEROeVkxNmtyMmVKRGM3NjZwUnluaUk4Uk1YdXBPVy05cTBocFlDdjYzbkJMVTlzVmdEc3N3S1ZnM3dYa0g3dWlTZmV1SGpfQXdfUWxpZklQamJtZThKZ2ZIcHc5Y1U?oc=5>

### Enbridge (NYSE:ENB) Breaks Above Key Average: What’s Driving the Move?
- Summary: Enbridge shares surpassed a key moving average, prompting analysis of potential catalysts behind the price uptick.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQS3NDQmd1ZXZRUlVCbkNjc0ZMWGFFdDlRc2xFVFVUNDNha0RQS3h0NlZxV1lEc1ptUGFMTnZhUVV5LWhPanhqMWo3bnFFUzY1Q05WTHBybTg2MUdDemFEcUNLaTZYdUZjUE9MMkZaUHUxeDBCZFJYMGN5UEMyay04aFNBOHpHWkNyZ1d4bHZLRjVGNVdxb2pUTm1LQkdLTlVHblFhakN4aUVrdw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Enbridge Raised Its Dividend for the 32nd Straight Year. Here's What Its 2027 Guidance Says About the High-Yielding Payout.
- Summary: Enbridge Raised Its Dividend for the 32nd Straight Year. Here's What Its 2027 Guidance Says About the High-Yielding Payout.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxQUkJ3b00zb1VRc1BUMFJnLVh6TUhmcHAwUVJnMV8tVjZ3NzVtQU9ONm12dnd2alpEdlJ2Z3NlcVZaOGtkellEQ0FDaFNIQTMzU2JiRUJJOUlWSUdxdXJnMDBLWGpyVllXY202a2Nvd1VOaGd0bTNsRFJuTmpMYUhybUN3S19GQmtpa016SlJvaUFVME5RUVQ2SU9XekZWUG84V29acWNSWU5JWlZ1TGJmVmpOY2ZldWtZN0dvZjZfdFlXbkhILU10VDdsOTNMdnVoSzNPMFNpXzY?oc=5>

### Enbridge Inc. (ENB) Raises Quarterly Dividend 3.1% to $1.00 per Share
- Summary: Enbridge Inc. (ENB) Raises Quarterly Dividend 3.1% to $1.00 per Share
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOODYyWGdoN044RGIxNWVTeE81RGhJclZNWVM1ajJtTjBoQldCa2dhTklnOG5TQ2U3RjhMbkxKZ1ZUdldfeDJnQlJtMFZNcTBnRUhLX1NxNHJHQ0R1bTNHbFkyTGZudkN4akUzcnExay1UbWN3NHpZMjFLVXpiclI0by0tRHJBcTAtVlB0SG1nTFF6aGZxZlJsa1JJQ2ZnSUw5UWZTTFN3b0ROYkNOYTlwSXpwOWxjR0NfekpvUXZ2Q3g2cFZG?oc=5>

### Enbridge Inc. Announces 3% Quarterly Dividend Increase for 2027
- Summary: Enbridge Inc. Announces 3% Quarterly Dividend Increase for 2027
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQbmtoTk1qSjhIVk5Qdkl2bUowNlo1aWxCN3RZZS15NmZJNnB1bkVJWHhzME5HSktibWxicjhQNEI2ZjlZc1Frc3F5N3Z5Ukp1TTdKeEhPOUh3XzNiVUVHVmlLQ29LR1VBV3BhdktFQ0xfQ1RGVzNHNkxzYWZhUkZKWS1vUXAwNmJrU1FWZlJtRmd6MWtxQngtVHNUa3lCbVAwYV9CSEwzbw?oc=5>

### Enbridge Inc (NYSE:ENB) Raises Dividend to C$1.00 Per Share
- Summary: Enbridge Inc (NYSE:ENB) Raises Dividend to C$1.00 Per Share
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxON2pKNFNCVTdMYWhxODEwNnc1bEdHbW1wd0hCbHh6ZE90SUFuN3RObWY0ZDRKQVNkRHc0a3RMVGRLYTBCdUI1Y2xFLW4yZWgwYmI2Nl9henQ3T2djZEFSQXJaVXUyaDV5TEtrUUxBRzl4UEJzNFUxRGlGVkxXNFlvMVROcEt5Y3pCdmJiRFRmUWlTWXI3b01wU2RIbDh6ZWRpNTBYVUlOUF8zcWYxZ3cyX3BqQ0x2MkVwVkE?oc=5>

### Enbridge (ENB) Lifts Quarterly Dividend 3.1% to CAD 1.00 and Outlines Long Lake Expansion
- Summary: Enbridge (ENB) Lifts Quarterly Dividend 3.1% to CAD 1.00 and Outlines Long Lake Expansion
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQT0RfRWUtTU9Udl9laWNSM09oMzJvMGxheHJtajh5TWZnZlZQa3BuOVo2YXJTR1FTMFdwdS13bzZIS3cwRjloUlBab2RwZEJPZjhmcUYxTVFzbUpZT29TaXQyUkluNWppZlhnUE5MalBMeHEyV3pIOWxPMGtmNHJGUWdiWXBTdzlmVDNkWDFoVEdhV0NLYjBQaFJZQU5sOFFFSzBmZDQxZWkwT3g0Z1Z1eGwwTHZIbVllV2FNbWlmX2s?oc=5>

### Enbridge may participate in Canada’s Pacific Link pipeline if numbers work, CEO says (ENB:NYSE)
- Summary: Enbridge CEO indicates potential participation in Pacific Link pipeline contingent on financial feasibility.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxOaFR0UGQwdExSTEUyQ3Nfem1sNjMwZFZVdFRJTzlITzVJN19tRElXZmF2RHJFbnpTRjFkdk9hME9KWHRTZ2d2cDNia2tXMXpLWGVORGlrNmUzRDV2dUFxS09EcjFoVlpfanREVEkyYzVSLWRvUG1MUFNvSms3MEVuNktqaUNGbVRHS24yR2prc1F0eGFnaFNGNkJhWXZoUXp2TTNGTTdPTjU0a3ZvbW9MVHdYSUZKR0hrQUxhZQ?oc=5>

### From Jan. 1, Enbridge's new projects executive will help deliver more than $38 billion in projects.
- Summary: Enbridge hires new projects executive to oversee $38B of future projects.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPR2YxVEhLU1pmMElBQThaX3hrX1NSNVlpdzlVVlZjdjAzVTlCSTBWckhmbWtFM3lEbHlXbGwxUlY2dTRvOERyNTdqNlRQT1VSVUhrWm9scG1ZQm5OZzAzb1lHY3JQN0M2cFB4UzZrdjFKSkNPR2pFbUJqaWVKVDVfa3p5ZkVSa1AzR3lKbXljckQtOHRPd3BOTHliSjA2U0lzUjF3M0ZRd1ZCZTY3Rkh2UW9mUlNBeGM?oc=5>

### For the 32nd straight year, Enbridge (ENB) is raising its dividend, effective March 1, 2027.
- Summary: Enbridge announces dividend increase for 32nd consecutive year.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNY09oY0Y4VGpTd1N2X0VvVFZvVkM4UnZCWUhYcEE5UnhpT01UNWRUamxXMXYtOHZZODNMWUU3UVBHUHY1VVNhRmRSelNTT09FU2NDQ3IzU3hvSm1LVzlvR1dLc0pjVkN6Zlp5Tmh3UDlxUEx3SEI2TTNhTGFxd3ZTWURjRFE1RHhVSldtT1FNV2F5cU5vQlhXM3licDB6NjBMU2c?oc=5>

### ENB: Enbridge Inc filed SEC Form 8-K: Leadership Update, Regulation...
- Summary: Enbridge filed a Form 8-K announcing leadership changes and regulatory updates.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOUXJjeGxLYWUtRVF3NU5oVGsxRGVYTTYwY1F0bVltYXJ5bUNOblV0U3gtXzUwcmE2QW5iaDJXY2NaZWJ2R0ZZclAya1phNWFhOEk5VUt6UkhtU1B3UVBZYmhhY0U1UUs3UWQ3akpSUW5uZkh6NGZEU0huZGR4TDNRRHJ4QzJadUNoaUU5YkdMeUI3cEVGWTBaUjhGNHJVUDFkT1RRbmhNRE1UZw?oc=5>

### A CEO agreement at Enbridge (ENB) includes up to US$20,000 for financial or career counseling.
- Summary: CEO agreement offers up to $20,000 for counseling services.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQZ3drNWJWQmhFa2RmbW1lZ2ZJR3ZyR2ZoMVdFdlVkMkhPSEo3a3RubTROZWRoOElyOTRiaVVBT3FQMHNQTG9LZTY5RU0wUVpwQkFqT1BCSkdhd0drb3RHUXppMl9jTl9GbENFanNoNmFKdVR0dllGcUN0TmFCV3AwejNjWVhaTlhuelNPMDU4d214NW5uM2hVTzRPQ001U0x2ZC0yUFdwenctT3g3?oc=5>

### Why Enbridge (TSX:ENB) rallied on the S&P/TSX Composite: energy shares led the index higher
- Summary: Enbridge shares rallied as energy sector lifted the TSX index.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPS0hhYUQ5VDVpa1RlZTBnNjg0T2ZuNGF6cUxnYkNjdWtHUS1KNmZNT3hkcEowY2V5eU5hV1R6VXlYeXdfbFBXNGJJUUxMbmp3cW11dW5VYzduR3VPUmNZSDM4WGNRNHVxa0tnOUEtZW9UOU96UU9tcndEWlJBcXhNNnZwOU53Q3J1TWRkbDBEcmhOeEUwamJiWXF1UXhUVE40ekU2N0ZOQlh2X3dMSFlfV1ZDOHEyalk?oc=5>

### Enbridge (TSE:ENB) Share Price Breaks Above 50-Day Moving Average - What's Next?
- Summary: Enbridge stock crossed its 50‑day moving average, signaling potential upside.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQdV8wOTllMWRqUW11bUNUSGtDcUQtckFfTEJSZTExMi1PM3dwU1pFRVNGbS03dmZENjdTd184WU1XeTNPMVdBakJDSVIyNE5mUHE0VkJIM2MzbG82UnZfY1dVckdKVnBwS1QtMUJIVWRGek9UUGVNLURGbE1vdk1ZYUFUNlB0LXR4ZWVRVEJUQm9tY1RQS2c3RWQ3TnFwUnJMb0U3NE1pak1sY0JpY0hkMzNUTVk1dHFHdjUtSHJ3WHFxRXduX0lfTjFrR2RUdDg?oc=5>

### What Changes at Enbridge (TSX:ENB) When Michele Harradence Takes Over as CEO?
- Summary: Leadership transition to Michele Harradence may alter Enbridge strategy.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPdjFrSVdKZ1hUR3ZwcTBGVC1ZYVVHa3Bmb1hwaTR5SVJLV2prYnlkZm5RcmtfMXA0ZzBHbk9YMVRseFl3NFY3VEJZMWFTRWo0Wm12VFA0Z19BaU5DaHI0cUVzYnJuTk43SFpjblpVQW13a01iVk9KX1JNdW1BQlRVX2dEYjVKT2RaU1p0YnBMNXl5bkRsNmRTWGRuWmpiTUlkdUNLV0NfVQ?oc=5>

### ENB: Amendment: Enbridge Inc filed SEC Form 8-K: Leadership Update, Financial Statements and Exhibits
- Summary: Enbridge filed an 8-K reporting leadership changes and financial statements, providing updated corporate information.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxNQ1Rmc3dVRUZtQWdVdVlRclpYTjhmdm5VSFg0WlFWUEZsczRqY0lFdWo1b0lfQllCTUwwcnBxekxhNnRmU0F2VEJFbGgtM2sxNGQtSG9PazNLOG5NWnZlMTB4Y1k0bHc3QUNEZjlRaURjQWtyZTlPUzlFS1A5NFVDbkdNZU04d0RmWnAybm5pcE03clQyUDhMVzF4NUs3bkRqaXlaQnlQWUJqZ3d0UVdWVUlB?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ENB** | **23.42** | **2.50** | **13.24** | **44.00** | **108,034,203,648.00 USD** | **6.85** |
| TRP.TO | 25.66 | 3.88 | 17.09 | 8.80 | 99,186,630,656.00 CAD | 32.40 |
| KMI | 20.44 | 2.33 | 14.11 | 9.30 | 73,759,653,888.00 USD | 29.47 |
| EPD | 12.22 | 2.62 | 10.99 | 49.30 | 79,578,726,400.00 USD | 25.44 |

Peers fetched as_of: 2026-12-02; ENB reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-06
- Next expected earnings: 2027-02-12 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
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
- https://news.google.com/rss/articles/CBMixwFBVV95cUxORkgxcjgyekN5SzdvN1M1aGJxLTl5ZTE3aHVWZkpjU1BDdTByQlZBekl2NzFZQWFFWkFFUDNoS1locUhaMk4wd0YtdlBJXzlCVmdQQkVzTE9zVDE0MG95MlRrOHRJekpqZDdZNEU1SW1WbENVOExsWU9sWTQxaWFWS2NOOThXX1gtOUdRYkJPQ1h4c1E1ZHZuUVRQLXYzOVlyU1dlTWRoUlAxWXZEVnVMbFd3cWJ3NDA4TWNtM1lwYXo3dG4zUFRn0gHMAUFVX3lxTE9iNEU0ZkJFSnNaemRIbUFSNEJSVFNpYVVCakh1cXhtM2o4d0dfNDlpSUhINUw0aGZJWmRYSDZseTdEaGRXd2t5TzN5MGVVa0xmMkc2N0RNMU1peWdPTWRXdTl3NVJGUnhzdWdQRHdGR1gwS0tyQkpKcnlNUm9FNEhnOGJCQ0loTWdFamxSaDVkLUVLTFFDcTBVZ3dxMHpLeXhZUW9KRTIyWncwMUZkSC1mUS1xamFvNHZNWEtOU2xtX21LaFdPYnRhc0dZNg?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxQVXFsOWg1eGxRQmNNZFpabW5fb0RlOEZqME9lbTlGN21rNk1CSllnX2FTUXlYQ0JlSFR1UUx0ZlliSXRKQnpqRlZybU1DdlRyYl9VYlR1WS1reEROeVkxNmtyMmVKRGM3NjZwUnluaUk4Uk1YdXBPVy05cTBocFlDdjYzbkJMVTlzVmdEc3N3S1ZnM3dYa0g3dWlTZmV1SGpfQXdfUWxpZklQamJtZThKZ2ZIcHc5Y1U?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQS3NDQmd1ZXZRUlVCbkNjc0ZMWGFFdDlRc2xFVFVUNDNha0RQS3h0NlZxV1lEc1ptUGFMTnZhUVV5LWhPanhqMWo3bnFFUzY1Q05WTHBybTg2MUdDemFEcUNLaTZYdUZjUE9MMkZaUHUxeDBCZFJYMGN5UEMyay04aFNBOHpHWkNyZ1d4bHZLRjVGNVdxb2pUTm1LQkdLTlVHblFhakN4aUVrdw?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxQUkJ3b00zb1VRc1BUMFJnLVh6TUhmcHAwUVJnMV8tVjZ3NzVtQU9ONm12dnd2alpEdlJ2Z3NlcVZaOGtkellEQ0FDaFNIQTMzU2JiRUJJOUlWSUdxdXJnMDBLWGpyVllXY202a2Nvd1VOaGd0bTNsRFJuTmpMYUhybUN3S19GQmtpa016SlJvaUFVME5RUVQ2SU9XekZWUG84V29acWNSWU5JWlZ1TGJmVmpOY2ZldWtZN0dvZjZfdFlXbkhILU10VDdsOTNMdnVoSzNPMFNpXzY?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNTWhtOFBzR2wxUzl4NXd4WG1aSDlfMHVOSnZVSDdHRndnMllVQVlTMU1zaUVMclJySzBOQkxPckI1eUNtN21OWXF4R1RpTktZamx6N25zYTVXdWhZbU1CRGtfMmUtN1VJZkliLWZ6aVhacXBWbUtDd01zZ0lZLWVra3RiYTNUbU9rTW0tOG56UnFoazV5eVlmckk4Rk5Hb2w4WlIwYWZ3?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxOODYyWGdoN044RGIxNWVTeE81RGhJclZNWVM1ajJtTjBoQldCa2dhTklnOG5TQ2U3RjhMbkxKZ1ZUdldfeDJnQlJtMFZNcTBnRUhLX1NxNHJHQ0R1bTNHbFkyTGZudkN4akUzcnExay1UbWN3NHpZMjFLVXpiclI0by0tRHJBcTAtVlB0SG1nTFF6aGZxZlJsa1JJQ2ZnSUw5UWZTTFN3b0ROYkNOYTlwSXpwOWxjR0NfekpvUXZ2Q3g2cFZG?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQbmtoTk1qSjhIVk5Qdkl2bUowNlo1aWxCN3RZZS15NmZJNnB1bkVJWHhzME5HSktibWxicjhQNEI2ZjlZc1Frc3F5N3Z5Ukp1TTdKeEhPOUh3XzNiVUVHVmlLQ29LR1VBV3BhdktFQ0xfQ1RGVzNHNkxzYWZhUkZKWS1vUXAwNmJrU1FWZlJtRmd6MWtxQngtVHNUa3lCbVAwYV9CSEwzbw?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxON2pKNFNCVTdMYWhxODEwNnc1bEdHbW1wd0hCbHh6ZE90SUFuN3RObWY0ZDRKQVNkRHc0a3RMVGRLYTBCdUI1Y2xFLW4yZWgwYmI2Nl9henQ3T2djZEFSQXJaVXUyaDV5TEtrUUxBRzl4UEJzNFUxRGlGVkxXNFlvMVROcEt5Y3pCdmJiRFRmUWlTWXI3b01wU2RIbDh6ZWRpNTBYVUlOUF8zcWYxZ3cyX3BqQ0x2MkVwVkE?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQT0RfRWUtTU9Udl9laWNSM09oMzJvMGxheHJtajh5TWZnZlZQa3BuOVo2YXJTR1FTMFdwdS13bzZIS3cwRjloUlBab2RwZEJPZjhmcUYxTVFzbUpZT29TaXQyUkluNWppZlhnUE5MalBMeHEyV3pIOWxPMGtmNHJGUWdiWXBTdzlmVDNkWDFoVEdhV0NLYjBQaFJZQU5sOFFFSzBmZDQxZWkwT3g0Z1Z1eGwwTHZIbVllV2FNbWlmX2s?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxOaFR0UGQwdExSTEUyQ3Nfem1sNjMwZFZVdFRJTzlITzVJN19tRElXZmF2RHJFbnpTRjFkdk9hME9KWHRTZ2d2cDNia2tXMXpLWGVORGlrNmUzRDV2dUFxS09EcjFoVlpfanREVEkyYzVSLWRvUG1MUFNvSms3MEVuNktqaUNGbVRHS24yR2prc1F0eGFnaFNGNkJhWXZoUXp2TTNGTTdPTjU0a3ZvbW9MVHdYSUZKR0hrQUxhZQ?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPR2YxVEhLU1pmMElBQThaX3hrX1NSNVlpdzlVVlZjdjAzVTlCSTBWckhmbWtFM3lEbHlXbGwxUlY2dTRvOERyNTdqNlRQT1VSVUhrWm9scG1ZQm5OZzAzb1lHY3JQN0M2cFB4UzZrdjFKSkNPR2pFbUJqaWVKVDVfa3p5ZkVSa1AzR3lKbXljckQtOHRPd3BOTHliSjA2U0lzUjF3M0ZRd1ZCZTY3Rkh2UW9mUlNBeGM?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNY09oY0Y4VGpTd1N2X0VvVFZvVkM4UnZCWUhYcEE5UnhpT01UNWRUamxXMXYtOHZZODNMWUU3UVBHUHY1VVNhRmRSelNTT09FU2NDQ3IzU3hvSm1LVzlvR1dLc0pjVkN6Zlp5Tmh3UDlxUEx3SEI2TTNhTGFxd3ZTWURjRFE1RHhVSldtT1FNV2F5cU5vQlhXM3licDB6NjBMU2c?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOUXJjeGxLYWUtRVF3NU5oVGsxRGVYTTYwY1F0bVltYXJ5bUNOblV0U3gtXzUwcmE2QW5iaDJXY2NaZWJ2R0ZZclAya1phNWFhOEk5VUt6UkhtU1B3UVBZYmhhY0U1UUs3UWQ3akpSUW5uZkh6NGZEU0huZGR4TDNRRHJ4QzJadUNoaUU5YkdMeUI3cEVGWTBaUjhGNHJVUDFkT1RRbmhNRE1UZw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQZ3drNWJWQmhFa2RmbW1lZ2ZJR3ZyR2ZoMVdFdlVkMkhPSEo3a3RubTROZWRoOElyOTRiaVVBT3FQMHNQTG9LZTY5RU0wUVpwQkFqT1BCSkdhd0drb3RHUXppMl9jTl9GbENFanNoNmFKdVR0dllGcUN0TmFCV3AwejNjWVhaTlhuelNPMDU4d214NW5uM2hVTzRPQ001U0x2ZC0yUFdwenctT3g3?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPS0hhYUQ5VDVpa1RlZTBnNjg0T2ZuNGF6cUxnYkNjdWtHUS1KNmZNT3hkcEowY2V5eU5hV1R6VXlYeXdfbFBXNGJJUUxMbmp3cW11dW5VYzduR3VPUmNZSDM4WGNRNHVxa0tnOUEtZW9UOU96UU9tcndEWlJBcXhNNnZwOU53Q3J1TWRkbDBEcmhOeEUwamJiWXF1UXhUVE40ekU2N0ZOQlh2X3dMSFlfV1ZDOHEyalk?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQdV8wOTllMWRqUW11bUNUSGtDcUQtckFfTEJSZTExMi1PM3dwU1pFRVNGbS03dmZENjdTd184WU1XeTNPMVdBakJDSVIyNE5mUHE0VkJIM2MzbG82UnZfY1dVckdKVnBwS1QtMUJIVWRGek9UUGVNLURGbE1vdk1ZYUFUNlB0LXR4ZWVRVEJUQm9tY1RQS2c3RWQ3TnFwUnJMb0U3NE1pak1sY0JpY0hkMzNUTVk1dHFHdjUtSHJ3WHFxRXduX0lfTjFrR2RUdDg?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPdjFrSVdKZ1hUR3ZwcTBGVC1ZYVVHa3Bmb1hwaTR5SVJLV2prYnlkZm5RcmtfMXA0ZzBHbk9YMVRseFl3NFY3VEJZMWFTRWo0Wm12VFA0Z19BaU5DaHI0cUVzYnJuTk43SFpjblpVQW13a01iVk9KX1JNdW1BQlRVX2dEYjVKT2RaU1p0YnBMNXl5bkRsNmRTWGRuWmpiTUlkdUNLV0NfVQ?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxNQ1Rmc3dVRUZtQWdVdVlRclpYTjhmdm5VSFg0WlFWUEZsczRqY0lFdWo1b0lfQllCTUwwcnBxekxhNnRmU0F2VEJFbGgtM2sxNGQtSG9PazNLOG5NWnZlMTB4Y1k0bHc3QUNEZjlRaURjQWtyZTlPUzlFS1A5NFVDbkdNZU04d0RmWnAybm5pcE03clQyUDhMVzF4NUs3bkRqaXlaQnlQWUJqZ3d0UVdWVUlB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
