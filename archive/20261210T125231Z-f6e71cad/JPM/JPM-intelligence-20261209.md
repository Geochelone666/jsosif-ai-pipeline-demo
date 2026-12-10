# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T13:02:39.747052+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 3, 'ai': 15, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 15 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 312.6900 |
| Return 1D (%) | 0.3724 |
| Return 1W (%) | -3.8173 |
| Return 1M (%) | -8.5916 |
| Return YTD (%) | -1.0886 |
| Return 1Y (%) | 6.0572 |
| Annualized volatility (%) | 22.5794 |
| Beta vs SPY | 0.7545 |
| Max drawdown (%) | -15.4717 |
| Sharpe (rf=0) | 0.3742 |
| Downside deviation (rf=0, %) | 16.1598 |
| Sortino (rf=0) | 0.5228 |
| Historical VaR 95% (1D, %) | 2.4357 |
| Historical ES 95% (1D, %) | 3.1948 |
| Correlation vs SPY | 0.5054 |
| Tracking error vs SPY (%) | 19.8340 |
| P/E (trailing) | 13.07 |
| P/B | 2.36 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 12.18 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 331.0075 |
| Close vs MA50 (%) | -5.5339 |
| MA200 | 323.7210 |
| Close vs MA200 (%) | -3.4076 |
| RSI (14, Wilder) | 36.5541 |
| MACD (12,26) | -5.6099 |
| MACD signal (9) | -4.8546 |
| MACD histogram | -0.7553 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 312.6900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3724 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.8173 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -8.5916 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -1.0886 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 6.0572 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.5794 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.1598 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.5228 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.4357 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.1948 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5054 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 19.8340 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7545 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.4717 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.3742 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.1825 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.0669 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 36.5541 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.7553 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -5.5339 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -3.4076 -> Slightly below the moving-average trend level.

## TAILWINDS

### JPMorgan Chase & Co. (JPM) Stock Dips While Market Gains: Key Facts
- Summary: JPMorgan Chase & Co. (JPM) Stock Dips While Market Gains: Key Facts
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPWi02RV9iVUJiMEpGdWVGM3lQRVBQTHhwSmp5dDRGWWdnWEoxckU4REk5UWRCcC1xcDJ3T0Z3dzBJV3p2RHVtcWRvaTNHakp3d29lN3hETzVuVzlmY1hwN1AweE5GMnJEVWxGQVJ4ZWllaDI1Z25UVzdEeDNZU1JDYno2UjNQRGJfRjAzZ0dWbUluV2t3MkhJ?oc=5>

### JPMorganChase Declares Common Stock Dividend
- Summary: JPMorgan announces a new common stock dividend for shareholders.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPTzJwZC0xdnIxWnFzaGdvUmd3TmdORUVpeFRncDhuNTdvaWNVVlhsZ2d1ZEt1em9zckVOdUlleE8zWGVwT0ZoTDJvR2FRU3owb3JIeEZWeEdUUG1XZHF3X2lrWTBLTWZLb0lTZWFac3JydVVOZzFYaHFkZ1d3aFVuRzR1eUxsU2JjRjRvNncwZFZZZ25CYVE2Ni1XaDVvVWFiVXZUZF9yd1YwajZzYnc?oc=5>

### A quarterly dividend is declared for JPMorganChase common shareholders.
- Summary: JPMorgan declares a quarterly dividend for its common shareholders.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNNEw5dnZmMEJKcE03Y3RDQmR1X0t2aWl2V3F1QUdseC1IdzVQeWpiemY0YXZXbk11UGNtLU4zVjhBTklMRk9EZzF6R0dHU2xkU1YxOVZjSzRLSTRSYnlmX2NhelZZV3JNYmNZLUpyQ01teEIwT2ZHWVR1UXlraGtfRU83d2ViSnprNklVLTNCZUIzMUNVVkE?oc=5>

### JPMorgan said to be in talks with AI firms for card integration into personal agents (JPM:NYSE)
- Summary: JPMorgan is exploring AI-driven card integration, potentially enhancing customer experience and revenue streams.
- Date: 2026-12-07 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPR3c3TGhwbVA4ZEdrb0pyMDZEd1RhUTFGQjFrM1pFaENpYkRBckIzMkJCMjBhX001S0RNd3JNVGptVGVvcHNYX3IzbG0xeFJqUlJvNkFIbGVnTXp5V1FDZVR4emkwVkZoakZlNTdkYk5BTVlydzZ5M09jMldMV21yNDlLU2ZxTGpuX1hlTkx2Yk9KT1JHQTBJS0Y0eGxwRWNpUlJQRU9BcmRHTEh5UURjOVFzNWY0ZEFfM282aFNLYw?oc=5>

### Former House Speaker Paul Ryan joins JPMorganChase's board
- Summary: Paul Ryan's board appointment may strengthen JPMorgan's governance and political connections.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNdExrOTdwcU5BR2psbGROMGZzQTA3TUJTQ3NqSEgxTDRSWW5DYVVHR0x1ZkwtUlNpc3A3dk5MNWwzLTlnZWd3X2loTHFGdmg4WTVHUHUyQnluY01vUWpjU1RodWZTM25wRGF4NkJMZ0VYVWRJNVF4Z3ZPY2p6elNqdUkzc3NsZHJweEUxQjhMZEFOVURkaC1RVnhkbnRRRF94N0t4bA?oc=5>

## HEADWINDS

### JPMorgan Chase Stock (JPM) Falls on Reports of Data Leak
- Summary: JPMorgan Chase Stock (JPM) Falls on Reports of Data Leak
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNQVg1U1pJajJvN2hhSnN1c1QyWFlYaW1NR0p2UlE1NWxjQkdvSldENFNmQ1hGT21NX0t1V0piTXRTTTgxbGRLbDFLNnIzMUNlZER0ZTVCWVNzN2NYYm9nUEpoWGZVZnZnUy03QWhlOEtobHBjTm1sRElicUZwZlVaWDJzOEloUDBhOTlDUg?oc=5>

### JPMorgan Stock Falls As Bank Addresses Dark-Web Data Leak Claims
- Summary: JPMorgan stock drops amid data leak claims; bank responds.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNRXdLVVdqN3BNWmN0NmtYbGxhUDJ5T3VqOGF5RkpnQTJoOW5uTFRIRmZ0UDFMeUJpSEROT21LRXY4SkZYVDBvaHpYRl9peVpCbGRINEM4OUxYN0hGcWhuc1RDcWRLRGRPSGxWc1dLOUwtU0lZWXBSSTRIbWQ1TEJraUYwRWFfRHZFRW14ZzVDeWVFZ0FFWm1qTlltUmhaTEdUZDcxRGxBdGpaQlZwMFNvUlRCb1dSRERia09aMVdtV2V5em8?oc=5>

## CATALYSTS

### JPMorgan Chase Raised Its Dividend 10% in September. Should You Buy the Stock 13% Below Its High?
- Summary: JPMorgan Chase Raised Its Dividend 10% in September. Should You Buy the Stock 13% Below Its High?
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxOend4dzVoLUx3RWpyTHc5VDBJeWJIdnEyMlNFV3BVQURMT0c3WnBXeEdwcmtfRjhQS213a3ZwMWgzX2F2OVRaZl9wSG5mZVRtMWhiYTVxZjdZTGpEdk1NQWNHWDh1UHhYZGo1UWY3U2xHeXpYc3ZBRkNBNkpyVHVfNWNkeXdnMGE3TmlKODVyYjRRQmhsRmxyYXdnODZua3ZVTEI1RUQ0U281YzBMYURydkFndjBHWDRKRVE1ZVdFcWR5X0JZQnhWYU5wNWVfQ1FLY2c?oc=5>

### JPMorgan Chase (JPM) Stock Could Trade Below Fair Value Today
- Summary: JPM stock may trade below fair value today.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxQVjRCMDlsSndjTkdlSkpCb1RHNHh5ZW9KMklURFJMNHRvZlB3U2pzSFFHTXF3bG9rZlJiYmMtTlFrZkJfOWFkZVRxNUFYenZDZmtOTFNpSFVmSXR3S1Q4MzFIZXJ4ejVrVmpqb2hfMGl1ejdvMmphcWNDS09PRkNrUW13ZzhoUFhaenJ0bEpoemctcFJGWkxtZFhlVnZJZkF1M0kwRk5kTlhXZjBTS0lRUjhSNGdINVU0eHJuOEF1Q3Nvamxv0gHKAUFVX3lxTE9sSW9FV0Nac2h3RVpWS0VmeVByMTRHUDlzS0kwNnZQYmJHbUtUT0psOUtNbUI1ekV1TWxTT2hBVm5pWlhjRnh0b3M3RGMyVnpfcVBxbU1oMl9pTkNISG5zbG1pVHhLQTV1elBtSTNuQzBuY09uQlJuX3htY19UOXNsdGtheGw3TGtBanRCcEh4UGl3TkpPSnZxelpRRndVSkUwZ053dV9uLWN3Rjh1MlRlejZlLUc1eEpHdk1JamtTV2ttOGtYZUljcnc?oc=5>

### JPMorgan (JPM) Stock Could Be A Bargain As Settlement Questions Linger
- Summary: JPM stock seen as bargain amid settlement concerns.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNbGNUUDM4dk9RM1ZkdXh1Rml6Vng0elBzNXlkOHB6XzBWTl9tVVhZcGQyNlJuSjRwSHNIdENDVzk0SEt5RkZtSVFHX0hyeVRQWDlfQVJqZ1NCOHo3RWdRWHBNNGFDYlhramM1X3czeDRNcV94REpKWWxwZ0dzME42MnUxUW9faDZLR20xZzlaMVB5eUs5eXh1NFVUTjBBUQ?oc=5>

### JPMorgan Stock Has Stalled While the Bank Keeps Winning. Buy, Sell or Hold?
- Summary: Market commentary on JPM stock stagnation.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxORGhua3BSNG5yZHNmSmJKUmh1cXFsd3Zkem1aaHpHN09udmktLW5WNHItcTY5d1Z3VWVyelgxSnJNbERBS2lGZUVCTGliUmdGaXVrelhjREhkcHV4VUJyM01BLU1vNFczNGk0YkNaUUkyZTIxMXFvb3pzcjc2SXdsVmlVTkdPVi1sM3RyVHVGV2JJdU1xczAzM2JVYlhxZDA?oc=5>

### JP Morgan Chase & Co. (JPM) Stock Forecasts
- Summary: JPM releases a stock forecast, projecting future performance.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNWVhpUzlLSVU4MUVpRmR2TlpsR3lCVWg3ekZHMmJQek1IaERmWTcxR1FQTmlBVGlsMHQtRGVDOTk3Ni1QQjZaR2czbXdGaWJKV3pPUW9RSmJIeWhQVVN1QTBVdENVaGFrTUtyOS1VdmJjYVdtUzh0NjVuREpNVy0xX1U3aEllb0tMT0hZSzNJUl9Odw?oc=5>

### JPMorgan Explores AI Shopping: Can it Fuel Growth in Card Revenues?
- Summary: JPMorgan is investigating AI-driven shopping to boost card revenue streams.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPNEI2WWtjU2F5VWtoNmwxYU9wLXhYSlpxLVdPR1djREpPZ1lvMk5Hd3ZLNGV1UHpmZEZFNnJFZWJtVXZyQzB3aHNObkxBZkJ3V0pWYXNyMW9yRnhsMEI0TzQ0OXBicHZSNUR3Y3JpNnNsdFZ3Rk1CNl9qSXhWMWJuRGQxNVlwYUUzSGtteVotc3RSZGdGUlFyYjFkOXhUQUVsVXFwSFl1WnJqS3ZBeGRpMnkxdWZReEhYeW1FR0VB?oc=5>

### JP Morgan Chase & (JPM): New insider Paul D Ryan claimed ownership of 6 shares (SEC Form 3)
- Summary: Insider Paul D Ryan reports owning 6 shares of JPM.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPYjh1bWViRG5vTU9TWThuWWNMQkViTkpTbFBmNXJrVHE2Q1J0ZDNKZ1RmWFFSMWc0UkszZTRzNFhHck50Z3MzRFVzQWtnYU1oSGs2WDB4OXNzaGlWYVV2cXZmUmdBLTNFU3NnZUFDWDJJY0FPU0Nsd0I3blhwWXZmSXFmb0R3Vk9kdlpvckJ0NTA0a2JxWlcxNWRQdDA?oc=5>

### JPMorgan, Goldman CEOs among leaders invited to attend Trump's AI taskforce roundtable - report
- Summary: JPMorgan CEO invited to AI taskforce roundtable, indicating potential collaboration and influence in AI policy.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQYkltUUhxcUF6UklWemJsaWwzWjhac3RONFVDbGFLR1JweWpRai1td3JZOGFiWGJfQk9JTHJ0a1RYbGZha3hoSW12YTltVG1iNE5tcjFCbTVmNk9aWU1wV2RIOWhueVEyQnZpMGVhZy1QVFhXRnJ3endXTm1OZnkzX3pxaEZPSnZMUXRVYldhenUtOUd3eTZXLThvZjV1Y2RJazB3ZlQwdzdYb1NFdi1UbDYtRzc2a1gwY3JFSDJwV19xc0gyY2pyb05wUQ?oc=5>

### JPMorgan Chase (JPM) Names Bregje De Best As Next CFO
- Summary: JPMorgan Chase appoints Bregje De Best as its next chief financial officer, signaling a leadership transition aimed at strengthening financial oversight.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE5taTJ3M3d4b2VNY2N6YVAxMFNsTEFyNEhVMTVTLUpGa05BMlcxYkVCZ2JVQ2JZbkNOTnlBSmlqMi1DZUJ5emtFOC1VYm5FTUZJdlZEYUttNzQ?oc=5>

### JP Morgan Chase & (JPM): JPMorgan prices $3B subordinated notes due 2037 at 6.216%
- Summary: JPMorgan issued $3 billion of subordinated notes maturing in 2037, priced at 6.216%, to raise capital for future growth and strategic initiatives.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPQTMwLUlVUjdHWUhJRlExNnhvNW1WY3FWX1kyWkVYeDlqMUpqYkRJeWdDYXB5UXl0NkF2WlNNQkE1TEtTMXdZZ3JEdzQ5b09uS1JOTFNuejRLM3YzQi1Bang4cHVBTjNwMVQ0bTE0S0ViS2d2UUs3S0FTekVGR1FMMUc1ZDV0V1RHeWZj?oc=5>

### JPM: SEC Form FWP filed by JP Morgan Chase & Co.
- Summary: JPMorgan filed a Form FWP with the SEC, providing regulatory disclosures related to its financial operations.
- Date: 2026-12-09 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPY2dpckw0MWtQN3FkbEtON2dsQkd3dVJTWUZMbEYzSktkLS1oNks1bWVuT2ppNWxDTjFjQWpMOHF0YjRwYVVqTUpELV9xUXNja25ROHJEaFZJRlZIblV3S2I4NWVYVjZhME1aSVRsRGROdEVXeUFDWERnc1JHNVVQVWtkdFVOQXlfbWVF?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **13.07** | **2.36** | **N/A** | **10.20** | **830,382,604,288.00 USD** | **6.06** |
| BAC | 11.11 | 1.18 | N/A | 3.40 | 320,445,710,336.00 USD | -11.27 |
| C | 11.05 | 0.97 | N/A | 8.00 | 186,293,272,576.00 USD | 4.98 |
| WFC | 11.13 | 1.50 | N/A | 0.40 | 238,256,865,280.00 USD | -8.70 |

Peers fetched as_of: 2026-12-09; JPM reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 24,246,000,000.00 USD; period 2014-07-01/2014-09-30; fiscal year/reporting period 2014/Q3
- Net income (latest available single quarter): 15,305,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/19617/000162828026069523/jpm-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilwFBVV95cUxPWi02RV9iVUJiMEpGdWVGM3lQRVBQTHhwSmp5dDRGWWdnWEoxckU4REk5UWRCcC1xcDJ3T0Z3dzBJV3p2RHVtcWRvaTNHakp3d29lN3hETzVuVzlmY1hwN1AweE5GMnJEVWxGQVJ4ZWllaDI1Z25UVzdEeDNZU1JDYno2UjNQRGJfRjAzZ0dWbUluV2t3MkhJ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPTzJwZC0xdnIxWnFzaGdvUmd3TmdORUVpeFRncDhuNTdvaWNVVlhsZ2d1ZEt1em9zckVOdUlleE8zWGVwT0ZoTDJvR2FRU3owb3JIeEZWeEdUUG1XZHF3X2lrWTBLTWZLb0lTZWFac3JydVVOZzFYaHFkZ1d3aFVuRzR1eUxsU2JjRjRvNncwZFZZZ25CYVE2Ni1XaDVvVWFiVXZUZF9yd1YwajZzYnc?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNNEw5dnZmMEJKcE03Y3RDQmR1X0t2aWl2V3F1QUdseC1IdzVQeWpiemY0YXZXbk11UGNtLU4zVjhBTklMRk9EZzF6R0dHU2xkU1YxOVZjSzRLSTRSYnlmX2NhelZZV3JNYmNZLUpyQ01teEIwT2ZHWVR1UXlraGtfRU83d2ViSnprNklVLTNCZUIzMUNVVkE?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPR3c3TGhwbVA4ZEdrb0pyMDZEd1RhUTFGQjFrM1pFaENpYkRBckIzMkJCMjBhX001S0RNd3JNVGptVGVvcHNYX3IzbG0xeFJqUlJvNkFIbGVnTXp5V1FDZVR4emkwVkZoakZlNTdkYk5BTVlydzZ5M09jMldMV21yNDlLU2ZxTGpuX1hlTkx2Yk9KT1JHQTBJS0Y0eGxwRWNpUlJQRU9BcmRHTEh5UURjOVFzNWY0ZEFfM282aFNLYw?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNdExrOTdwcU5BR2psbGROMGZzQTA3TUJTQ3NqSEgxTDRSWW5DYVVHR0x1ZkwtUlNpc3A3dk5MNWwzLTlnZWd3X2loTHFGdmg4WTVHUHUyQnluY01vUWpjU1RodWZTM25wRGF4NkJMZ0VYVWRJNVF4Z3ZPY2p6elNqdUkzc3NsZHJweEUxQjhMZEFOVURkaC1RVnhkbnRRRF94N0t4bA?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNQVg1U1pJajJvN2hhSnN1c1QyWFlYaW1NR0p2UlE1NWxjQkdvSldENFNmQ1hGT21NX0t1V0piTXRTTTgxbGRLbDFLNnIzMUNlZER0ZTVCWVNzN2NYYm9nUEpoWGZVZnZnUy03QWhlOEtobHBjTm1sRElicUZwZlVaWDJzOEloUDBhOTlDUg?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNRXdLVVdqN3BNWmN0NmtYbGxhUDJ5T3VqOGF5RkpnQTJoOW5uTFRIRmZ0UDFMeUJpSEROT21LRXY4SkZYVDBvaHpYRl9peVpCbGRINEM4OUxYN0hGcWhuc1RDcWRLRGRPSGxWc1dLOUwtU0lZWXBSSTRIbWQ1TEJraUYwRWFfRHZFRW14ZzVDeWVFZ0FFWm1qTlltUmhaTEdUZDcxRGxBdGpaQlZwMFNvUlRCb1dSRERia09aMVdtV2V5em8?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxOend4dzVoLUx3RWpyTHc5VDBJeWJIdnEyMlNFV3BVQURMT0c3WnBXeEdwcmtfRjhQS213a3ZwMWgzX2F2OVRaZl9wSG5mZVRtMWhiYTVxZjdZTGpEdk1NQWNHWDh1UHhYZGo1UWY3U2xHeXpYc3ZBRkNBNkpyVHVfNWNkeXdnMGE3TmlKODVyYjRRQmhsRmxyYXdnODZua3ZVTEI1RUQ0U281YzBMYURydkFndjBHWDRKRVE1ZVdFcWR5X0JZQnhWYU5wNWVfQ1FLY2c?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPdGZRX1phekpKOXZoS3ppNHYzQkpIemt0NFNrNEVMMzQ4RUYyOHlNdS1BTTdaRDB2b0ZPUk94VUNMNmMyQzN0c01CdXBTR0g0azlFZnBseWQ1ZDd1a1RmOFFqelpWX2p2eG5EYUhLbnhLOVQ0SDJERWVETTRESVlnS21WaGZKaEYtT0xkeGRsUTNDUTdJaW9BQ19oNHRxamc?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxQVjRCMDlsSndjTkdlSkpCb1RHNHh5ZW9KMklURFJMNHRvZlB3U2pzSFFHTXF3bG9rZlJiYmMtTlFrZkJfOWFkZVRxNUFYenZDZmtOTFNpSFVmSXR3S1Q4MzFIZXJ4ejVrVmpqb2hfMGl1ejdvMmphcWNDS09PRkNrUW13ZzhoUFhaenJ0bEpoemctcFJGWkxtZFhlVnZJZkF1M0kwRk5kTlhXZjBTS0lRUjhSNGdINVU0eHJuOEF1Q3Nvamxv0gHKAUFVX3lxTE9sSW9FV0Nac2h3RVpWS0VmeVByMTRHUDlzS0kwNnZQYmJHbUtUT0psOUtNbUI1ekV1TWxTT2hBVm5pWlhjRnh0b3M3RGMyVnpfcVBxbU1oMl9pTkNISG5zbG1pVHhLQTV1elBtSTNuQzBuY09uQlJuX3htY19UOXNsdGtheGw3TGtBanRCcEh4UGl3TkpPSnZxelpRRndVSkUwZ053dV9uLWN3Rjh1MlRlejZlLUc1eEpHdk1JamtTV2ttOGtYZUljcnc?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNbGNUUDM4dk9RM1ZkdXh1Rml6Vng0elBzNXlkOHB6XzBWTl9tVVhZcGQyNlJuSjRwSHNIdENDVzk0SEt5RkZtSVFHX0hyeVRQWDlfQVJqZ1NCOHo3RWdRWHBNNGFDYlhramM1X3czeDRNcV94REpKWWxwZ0dzME42MnUxUW9faDZLR20xZzlaMVB5eUs5eXh1NFVUTjBBUQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxORGhua3BSNG5yZHNmSmJKUmh1cXFsd3Zkem1aaHpHN09udmktLW5WNHItcTY5d1Z3VWVyelgxSnJNbERBS2lGZUVCTGliUmdGaXVrelhjREhkcHV4VUJyM01BLU1vNFczNGk0YkNaUUkyZTIxMXFvb3pzcjc2SXdsVmlVTkdPVi1sM3RyVHVGV2JJdU1xczAzM2JVYlhxZDA?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNWVhpUzlLSVU4MUVpRmR2TlpsR3lCVWg3ekZHMmJQek1IaERmWTcxR1FQTmlBVGlsMHQtRGVDOTk3Ni1QQjZaR2czbXdGaWJKV3pPUW9RSmJIeWhQVVN1QTBVdENVaGFrTUtyOS1VdmJjYVdtUzh0NjVuREpNVy0xX1U3aEllb0tMT0hZSzNJUl9Odw?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPNEI2WWtjU2F5VWtoNmwxYU9wLXhYSlpxLVdPR1djREpPZ1lvMk5Hd3ZLNGV1UHpmZEZFNnJFZWJtVXZyQzB3aHNObkxBZkJ3V0pWYXNyMW9yRnhsMEI0TzQ0OXBicHZSNUR3Y3JpNnNsdFZ3Rk1CNl9qSXhWMWJuRGQxNVlwYUUzSGtteVotc3RSZGdGUlFyYjFkOXhUQUVsVXFwSFl1WnJqS3ZBeGRpMnkxdWZReEhYeW1FR0VB?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPYjh1bWViRG5vTU9TWThuWWNMQkViTkpTbFBmNXJrVHE2Q1J0ZDNKZ1RmWFFSMWc0UkszZTRzNFhHck50Z3MzRFVzQWtnYU1oSGs2WDB4OXNzaGlWYVV2cXZmUmdBLTNFU3NnZUFDWDJJY0FPU0Nsd0I3blhwWXZmSXFmb0R3Vk9kdlpvckJ0NTA0a2JxWlcxNWRQdDA?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQYkltUUhxcUF6UklWemJsaWwzWjhac3RONFVDbGFLR1JweWpRai1td3JZOGFiWGJfQk9JTHJ0a1RYbGZha3hoSW12YTltVG1iNE5tcjFCbTVmNk9aWU1wV2RIOWhueVEyQnZpMGVhZy1QVFhXRnJ3endXTm1OZnkzX3pxaEZPSnZMUXRVYldhenUtOUd3eTZXLThvZjV1Y2RJazB3ZlQwdzdYb1NFdi1UbDYtRzc2a1gwY3JFSDJwV19xc0gyY2pyb05wUQ?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE5taTJ3M3d4b2VNY2N6YVAxMFNsTEFyNEhVMTVTLUpGa05BMlcxYkVCZ2JVQ2JZbkNOTnlBSmlqMi1DZUJ5emtFOC1VYm5FTUZJdlZEYUttNzQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPQTMwLUlVUjdHWUhJRlExNnhvNW1WY3FWX1kyWkVYeDlqMUpqYkRJeWdDYXB5UXl0NkF2WlNNQkE1TEtTMXdZZ3JEdzQ5b09uS1JOTFNuejRLM3YzQi1Bang4cHVBTjNwMVQ0bTE0S0ViS2d2UUs3S0FTekVGR1FMMUc1ZDV0V1RHeWZj?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPY2dpckw0MWtQN3FkbEtON2dsQkd3dVJTWUZMbEYzSktkLS1oNks1bWVuT2ppNWxDTjFjQWpMOHF0YjRwYVVqTUpELV9xUXNja25ROHJEaFZJRlZIblV3S2I4NWVYVjZhME1aSVRsRGROdEVXeUFDWERnc1JHNVVQVWtkdFVOQXlfbWVF?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
