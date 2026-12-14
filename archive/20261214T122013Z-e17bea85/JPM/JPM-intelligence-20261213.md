# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-13**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-13**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-14T12:21:17.578126+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 3, 'ai': 15, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261213T113407Z-96ab3a02/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 15 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 16.0%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 302.9000 |
| Return 1D (%) | -0.0924 |
| Return 1W (%) | -4.7035 |
| Return 1M (%) | -11.7913 |
| Return YTD (%) | -4.1854 |
| Return 1Y (%) | -2.7243 |
| Annualized volatility (%) | 22.4415 |
| Beta vs SPY | 0.7554 |
| Max drawdown (%) | -16.6408 |
| Sharpe (rf=0) | -0.0115 |
| Downside deviation (rf=0, %) | 16.4449 |
| Sortino (rf=0) | -0.0157 |
| Historical VaR 95% (1D, %) | 2.4552 |
| Historical ES 95% (1D, %) | 3.2411 |
| Correlation vs SPY | 0.5184 |
| Tracking error vs SPY (%) | 19.5569 |
| P/E (trailing) | 12.71 |
| P/B | 2.29 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 11.80 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 329.9148 |
| Close vs MA50 (%) | -8.1884 |
| MA200 | 323.7483 |
| Close vs MA200 (%) | -6.4397 |
| RSI (14, Wilder) | 30.0814 |
| MACD (12,26) | -7.0731 |
| MACD signal (9) | -5.5550 |
| MACD histogram | -1.5181 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 302.9000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.0924 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.7035 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -11.7913 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.1854 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -2.7243 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.4415 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.4449 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0157 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.4552 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.2411 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5184 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 19.5569 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7554 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -16.6408 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0115 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.7985 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.7055 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 30.0814 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.5181 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -8.1884 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.4397 -> Clearly below the moving-average trend level.

## TAILWINDS

### JPMorgan Chase: Preferred Yields Now Rival Common Stock Earnings Yields
- Summary: Preferred yields match common stock earnings, boosting investor appeal.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxOMkFLMXRxMVVub1lZQTRteVA2LTVUbTZFbHVEN05udU1vWXpkZG9feFJXSEdUdGlCaWNiZnhKbGFJZlhTRU5YR1Q4R2d0eHBpZ1AxSzRQN3N0am5rQzlyTzdUTDF3WFNJSGVPeDhtdlNKWEVoSHhhMHVScXhvQUJONS1NOXpvcTJZUDVJNHIwQXpUNkMwamFnZkpJNVZIbU1sZHZlM0R6WDNEcVNwcENtbA?oc=5>

### JPMorgan said to be in talks with AI firms for card integration into personal agents (JPM:NYSE)
- Summary: JPM is exploring AI partnerships to integrate card services into personal agents, potentially enhancing customer experience.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPR3c3TGhwbVA4ZEdrb0pyMDZEd1RhUTFGQjFrM1pFaENpYkRBckIzMkJCMjBhX001S0RNd3JNVGptVGVvcHNYX3IzbG0xeFJqUlJvNkFIbGVnTXp5V1FDZVR4emkwVkZoakZlNTdkYk5BTVlydzZ5M09jMldMV21yNDlLU2ZxTGpuX1hlTkx2Yk9KT1JHQTBJS0Y0eGxwRWNpUlJQRU9BcmRHTEh5UURjOVFzNWY0ZEFfM282aFNLYw?oc=5>

### JPMorganChase Declares Common Stock Dividend
- Summary: JPM announces a dividend on its common stock, signaling shareholder value return.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPSU90cXYxODQxdE1qa3VvOEh3WGluOFdqSVpMZU9ZcUwwa3lBdEo3bHpfcTU2QmhkU0Q1Q3R3RFlGWUdzQVBfM2NMd1g1Nkg0OWdKX0d5N0ZUamZUSnliNWVWV1hwOWk3SUcyLVctY1hDTWhxZ3hSRnZheGV5NDQtVWp0cG1Ed0NJRlRocUsyZzd3bXhFd0Q4S01ucDY5cHNvaGpN?oc=5>

## HEADWINDS

### JPMorgan Chase Stock (JPM) Falls on Reports of Data Leak
- Summary: JPMorgan Chase Stock (JPM) Falls on Reports of Data Leak
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNQVg1U1pJajJvN2hhSnN1c1QyWFlYaW1NR0p2UlE1NWxjQkdvSldENFNmQ1hGT21NX0t1V0piTXRTTTgxbGRLbDFLNnIzMUNlZER0ZTVCWVNzN2NYYm9nUEpoWGZVZnZnUy03QWhlOEtobHBjTm1sRElicUZwZlVaWDJzOEloUDBhOTlDUg?oc=5>

### JPMorgan Short Interest Rises After Third-Quarter Earnings
- Summary: Short interest increase signals negative market sentiment post earnings.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOSld4UGR5d05QWVFOMWhpek9SNHZPTS13V3lsX1VQY0w4N2hnUHpFZXBRbEVUY04xcmRNTFJtRHNFd2pRUHpMLThURm04ZzBuVktJZHJGWlZXVDN1LXhKQUFEVFFJbjJpN2xrZzFtQW9wdnY4QUlkLWV5akRwZGhKRER1emFlWnN0MVZTXy1OWERJWkEyaDUwUlMwbFV5NTRXM0wza0NJQk1YRHo1Mm9CRjA0OHVPSHN4TmVhbVgxdWx2Zw?oc=5>

### JPMorgan Chase & Co. (JPM) Falls More Steeply Than Broader Market: What Investors Need to Know
- Summary: JPM stock declined more sharply than the broader market, raising concerns among investors.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPSWpHc1BSWFJEcjE0dmxLQzc1N25rYm9FRlVpVGFXeDJ3aVRHblROR281WnBnRUt2dEhVM2E3ZnFPcjdWZU1GZlhjVmRCT09MQ01jOC1yQVB1Rks1TUhTSkE2U01JWlhyM3poZ3ZWR3BUSURoSV9kOTdKWFV6cGQ2eVp1aWp4STlZUi1pMkEtSzBjUlo5WWJJ?oc=5>

### ETFs Are Net Sellers of JPMorgan Chase (JPM) on Dec. 9
- Summary: ETFs are selling JPM shares, indicating potential short-term selling pressure.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOenQzZ3pzeFlXbnFHeGJfZXVMcm82VmMtQ21ROWs1THFPVmV5MGhLNFI4aVVmMklmU1FEQWtVYVdhTFZhVEF0dWlSeE1kT2F3aXpNS19LeDJWU0NTa0N1TkU1aE9VTEF2d0Y3a2lBcXNuRWpOMGxWQXM0M18yb3RvZjdteVJsQVQtcm45d1VtTlByVjd1?oc=5>

## CATALYSTS

### JPMorgan Chase Raised Its Dividend 10% in September. Should You Buy the Stock 13% Below Its High?
- Summary: JPMorgan Chase Raised Its Dividend 10% in September. Should You Buy the Stock 13% Below Its High?
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxOend4dzVoLUx3RWpyTHc5VDBJeWJIdnEyMlNFV3BVQURMT0c3WnBXeEdwcmtfRjhQS213a3ZwMWgzX2F2OVRaZl9wSG5mZVRtMWhiYTVxZjdZTGpEdk1NQWNHWDh1UHhYZGo1UWY3U2xHeXpYc3ZBRkNBNkpyVHVfNWNkeXdnMGE3TmlKODVyYjRRQmhsRmxyYXdnODZua3ZVTEI1RUQ0U281YzBMYURydkFndjBHWDRKRVE1ZVdFcWR5X0JZQnhWYU5wNWVfQ1FLY2c?oc=5>

### JPMorgan Chase & Co. (NYSE:JPM) Shares Purchased by Rep. David Taylor
- Summary: JPMorgan Chase & Co. (NYSE:JPM) Shares Purchased by Rep. David Taylor
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxONDlaUW90czVzcHFMeGNYYWhVUVFtTG8wU1JaVGNxNHl2Qkw2dTFrTmtydU44eFh3aHFfMEc3Rko3NTRheUoySnhnZ0c0dXN5czd0ay1QU3Q4c2xYSnlxVnhPVU5aZDVMRjVlUmRUWGJZLVpQalFmbi1zUzR4bDY3TGoteG1hZFlhRFJuSVBKekNJTEpqeUI1LUZKclZGUlRqNVdMUDhhcHQtUGpxSXJxenExUDBrYkU3MGFtLWV6M0tIeHdh?oc=5>

### JPMorgan Stock Has Stalled While the Bank Keeps Winning. Buy, Sell or Hold?
- Summary: Market commentary on JPM stock stagnation.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxORGhua3BSNG5yZHNmSmJKUmh1cXFsd3Zkem1aaHpHN09udmktLW5WNHItcTY5d1Z3VWVyelgxSnJNbERBS2lGZUVCTGliUmdGaXVrelhjREhkcHV4VUJyM01BLU1vNFczNGk0YkNaUUkyZTIxMXFvb3pzcjc2SXdsVmlVTkdPVi1sM3RyVHVGV2JJdU1xczAzM2JVYlhxZDA?oc=5>

### JPMorgan (JPM) Stock Could Be A Bargain As Settlement Questions Linger
- Summary: JPM stock seen as bargain amid settlement concerns.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNbGNUUDM4dk9RM1ZkdXh1Rml6Vng0elBzNXlkOHB6XzBWTl9tVVhZcGQyNlJuSjRwSHNIdENDVzk0SEt5RkZtSVFHX0hyeVRQWDlfQVJqZ1NCOHo3RWdRWHBNNGFDYlhramM1X3czeDRNcV94REpKWWxwZ0dzME42MnUxUW9faDZLR20xZzlaMVB5eUs5eXh1NFVUTjBBUQ?oc=5>

### JPMorgan Chase (JPM) Stock Could Trade Below Fair Value Today
- Summary: JPM stock may trade below fair value today.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxQVjRCMDlsSndjTkdlSkpCb1RHNHh5ZW9KMklURFJMNHRvZlB3U2pzSFFHTXF3bG9rZlJiYmMtTlFrZkJfOWFkZVRxNUFYenZDZmtOTFNpSFVmSXR3S1Q4MzFIZXJ4ejVrVmpqb2hfMGl1ejdvMmphcWNDS09PRkNrUW13ZzhoUFhaenJ0bEpoemctcFJGWkxtZFhlVnZJZkF1M0kwRk5kTlhXZjBTS0lRUjhSNGdINVU0eHJuOEF1Q3Nvamxv0gHKAUFVX3lxTE9sSW9FV0Nac2h3RVpWS0VmeVByMTRHUDlzS0kwNnZQYmJHbUtUT0psOUtNbUI1ekV1TWxTT2hBVm5pWlhjRnh0b3M3RGMyVnpfcVBxbU1oMl9pTkNISG5zbG1pVHhLQTV1elBtSTNuQzBuY09uQlJuX3htY19UOXNsdGtheGw3TGtBanRCcEh4UGl3TkpPSnZxelpRRndVSkUwZ053dV9uLWN3Rjh1MlRlejZlLUc1eEpHdk1JamtTV2ttOGtYZUljcnc?oc=5>

### Former House Speaker Paul Ryan joins JPMorganChase's board
- Summary: Paul Ryan joins JPMorgan Chase’s board, adding political experience to the firm’s leadership.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNdExrOTdwcU5BR2psbGROMGZzQTA3TUJTQ3NqSEgxTDRSWW5DYVVHR0x1ZkwtUlNpc3A3dk5MNWwzLTlnZWd3X2loTHFGdmg4WTVHUHUyQnluY01vUWpjU1RodWZTM25wRGF4NkJMZ0VYVWRJNVF4Z3ZPY2p6elNqdUkzc3NsZHJweEUxQjhMZEFOVURkaC1RVnhkbnRRRF94N0t4bA?oc=5>

### How much JPMorganChase stock does CEO Jamie Dimon actually own?
- Summary: CEO Jamie Dimon's ownership stake in JPM is disclosed, affecting governance perception.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQdWtMRTBzSlMxWHoyeGxWampWdjZjeS1mQ1dXRW5wWktYV2RJanRYYjQzOUR2Z2JOOTNfbE5CY1kwNTliR1lMUE90MkFFbHM4NlZhSi1zWVdydEhRLU9iRDZhVEJSNVR3Q0paNkVEa0ZMN0hLclI1QTdnb25OUmYtOXNRbktPZ0JVRWRTd3J0cW1GSUczWWpJUg?oc=5>

### JPMorgan, Goldman CEOs among leaders invited to attend Trump's AI taskforce roundtable - report
- Summary: JPMorgan CEO invited to AI taskforce roundtable, potentially boosting visibility and collaboration.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQYkltUUhxcUF6UklWemJsaWwzWjhac3RONFVDbGFLR1JweWpRai1td3JZOGFiWGJfQk9JTHJ0a1RYbGZha3hoSW12YTltVG1iNE5tcjFCbTVmNk9aWU1wV2RIOWhueVEyQnZpMGVhZy1QVFhXRnJ3endXTm1OZnkzX3pxaEZPSnZMUXRVYldhenUtOUd3eTZXLThvZjV1Y2RJazB3ZlQwdzdYb1NFdi1UbDYtRzc2a1gwY3JFSDJwV19xc0gyY2pyb05wUQ?oc=5>

## RISKS

### JPMorgan Chase (JPM) Says Fed Likely to Hike Rates Only Once in 2027
- Summary: Fed rate hike forecast may influence long-term strategy.
- Date: 2026-12-11 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPajRDZVdydmhtUDdCaEZ3NDd0QnY1Q2JTTWhTTVZkMG5ISDZVd08xOXEzV0x4RlhreUMwZGtzWHJMX284TXR6dkNhRy02X3hJd3c3b3BIeWdiNEpUNHlUN21QdFJFY3h3NXplMWVRR2t2VXBhamxXLVNYN0hTZFZzZV9oOXhPSHdwTVhuazM1U1NfYmdVeEpYV2kyNko?oc=5>

### Jamie Dimon: JPMorgan Has “Walked Away From a Lot of Data Center Deals.” Its Bank-Stock Slump Looks Misplaced
- Summary: Dimon comments on missed data center deals, hinting at strategic missteps.
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxPcFRvN3BKV0ZBOEFleE12NlpSM1IwVGpkOU9FcWRIZkpVYVdscnE0cmd2ZndZdWIwYl9TODVhWXZvQWsyMjc3MmEzblVhQTB6ZVhsZFU1Zi1ES0g0Z09UV2tVSDNXcGFnallqaE12SGZuZXlmdHRzcnZrUE5BRlV3Mlo1WUl1RTF2TkRIYm02d3YwN1Z5YmN6S1N0WGJNNzVXX0hqekxfTzlPU3Viam1HdVJzVkowblhmZ0haeC1WdmlIM2NEOVREdVlRbw?oc=5>

### JPMorgan Chase (JPM) Could Be 16% Below Fair Value On Fortress Balance Sheet View
- Summary: Valuation analysis suggests JPM may be undervalued by 16%, indicating potential upside risk.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPSzh1MTRsX0h2SnhOZ2xpYVUybS1kTGRaTlRWYnEyekxaSjZqdnBYcVQ3dGljNjNKYzc4Y3A2ZV8wdDhmQi1iNnZGaVNyRE9RM1RILUxYeFFrakdRZzh2dlJwX0lBaFlKRENMQmhpVnF3Z3kwSDZ2UlZtbGg4Yy1Pc2k0cHNJd1VLcTl5V05tUjRueXBZOGtGRktZeEJQbUFKZmRuTTJRWkt3QUxIbnBWRTlrcWpkel9OMkhmRGUyRWcxWW1j0gHKAUFVX3lxTE9wUWxLRkFYZ0FKWGoxdUFSZFVxd0lQZ0I2dHhYWDVUZERocXdYVGg3MVlRT0VLdzVpSU13QUZoOWJTa1NJWFhnTkdOLVlabGRQQk5YeGI3OWRqR1pQRVI5MjNvak1MUm50VFgwZXpmNnlzcFlTcDNLaTFRVnVKMUw5aksxZXZ5VzlCNjZlUkJrbHJPVzFnblJNNlhvbWNJWHVtLTh6RDBUVlZXTUg5TDVNRWUxNVBQUjZBQkh0S0ZLbjJoYlB4ZXJZUFE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **12.71** | **2.29** | **N/A** | **10.20** | **804,384,145,408.00 USD** | **-2.72** |
| BAC | 10.82 | 1.15 | N/A | 3.40 | 312,786,485,248.00 USD | -15.01 |
| C | 10.50 | 0.93 | N/A | 8.00 | 178,232,426,496.00 USD | -1.64 |
| WFC | 10.60 | 1.43 | N/A | 0.40 | 226,969,911,296.00 USD | -16.50 |

Peers fetched as_of: 2026-12-13; JPM reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-13

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMisAFBVV95cUxOMkFLMXRxMVVub1lZQTRteVA2LTVUbTZFbHVEN05udU1vWXpkZG9feFJXSEdUdGlCaWNiZnhKbGFJZlhTRU5YR1Q4R2d0eHBpZ1AxSzRQN3N0am5rQzlyTzdUTDF3WFNJSGVPeDhtdlNKWEVoSHhhMHVScXhvQUJONS1NOXpvcTJZUDVJNHIwQXpUNkMwamFnZkpJNVZIbU1sZHZlM0R6WDNEcVNwcENtbA?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPR3c3TGhwbVA4ZEdrb0pyMDZEd1RhUTFGQjFrM1pFaENpYkRBckIzMkJCMjBhX001S0RNd3JNVGptVGVvcHNYX3IzbG0xeFJqUlJvNkFIbGVnTXp5V1FDZVR4emkwVkZoakZlNTdkYk5BTVlydzZ5M09jMldMV21yNDlLU2ZxTGpuX1hlTkx2Yk9KT1JHQTBJS0Y0eGxwRWNpUlJQRU9BcmRHTEh5UURjOVFzNWY0ZEFfM282aFNLYw?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPSU90cXYxODQxdE1qa3VvOEh3WGluOFdqSVpMZU9ZcUwwa3lBdEo3bHpfcTU2QmhkU0Q1Q3R3RFlGWUdzQVBfM2NMd1g1Nkg0OWdKX0d5N0ZUamZUSnliNWVWV1hwOWk3SUcyLVctY1hDTWhxZ3hSRnZheGV5NDQtVWp0cG1Ed0NJRlRocUsyZzd3bXhFd0Q4S01ucDY5cHNvaGpN?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNQVg1U1pJajJvN2hhSnN1c1QyWFlYaW1NR0p2UlE1NWxjQkdvSldENFNmQ1hGT21NX0t1V0piTXRTTTgxbGRLbDFLNnIzMUNlZER0ZTVCWVNzN2NYYm9nUEpoWGZVZnZnUy03QWhlOEtobHBjTm1sRElicUZwZlVaWDJzOEloUDBhOTlDUg?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOSld4UGR5d05QWVFOMWhpek9SNHZPTS13V3lsX1VQY0w4N2hnUHpFZXBRbEVUY04xcmRNTFJtRHNFd2pRUHpMLThURm04ZzBuVktJZHJGWlZXVDN1LXhKQUFEVFFJbjJpN2xrZzFtQW9wdnY4QUlkLWV5akRwZGhKRER1emFlWnN0MVZTXy1OWERJWkEyaDUwUlMwbFV5NTRXM0wza0NJQk1YRHo1Mm9CRjA0OHVPSHN4TmVhbVgxdWx2Zw?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPSWpHc1BSWFJEcjE0dmxLQzc1N25rYm9FRlVpVGFXeDJ3aVRHblROR281WnBnRUt2dEhVM2E3ZnFPcjdWZU1GZlhjVmRCT09MQ01jOC1yQVB1Rks1TUhTSkE2U01JWlhyM3poZ3ZWR3BUSURoSV9kOTdKWFV6cGQ2eVp1aWp4STlZUi1pMkEtSzBjUlo5WWJJ?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOenQzZ3pzeFlXbnFHeGJfZXVMcm82VmMtQ21ROWs1THFPVmV5MGhLNFI4aVVmMklmU1FEQWtVYVdhTFZhVEF0dWlSeE1kT2F3aXpNS19LeDJWU0NTa0N1TkU1aE9VTEF2d0Y3a2lBcXNuRWpOMGxWQXM0M18yb3RvZjdteVJsQVQtcm45d1VtTlByVjd1?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxOend4dzVoLUx3RWpyTHc5VDBJeWJIdnEyMlNFV3BVQURMT0c3WnBXeEdwcmtfRjhQS213a3ZwMWgzX2F2OVRaZl9wSG5mZVRtMWhiYTVxZjdZTGpEdk1NQWNHWDh1UHhYZGo1UWY3U2xHeXpYc3ZBRkNBNkpyVHVfNWNkeXdnMGE3TmlKODVyYjRRQmhsRmxyYXdnODZua3ZVTEI1RUQ0U281YzBMYURydkFndjBHWDRKRVE1ZVdFcWR5X0JZQnhWYU5wNWVfQ1FLY2c?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxONDlaUW90czVzcHFMeGNYYWhVUVFtTG8wU1JaVGNxNHl2Qkw2dTFrTmtydU44eFh3aHFfMEc3Rko3NTRheUoySnhnZ0c0dXN5czd0ay1QU3Q4c2xYSnlxVnhPVU5aZDVMRjVlUmRUWGJZLVpQalFmbi1zUzR4bDY3TGoteG1hZFlhRFJuSVBKekNJTEpqeUI1LUZKclZGUlRqNVdMUDhhcHQtUGpxSXJxenExUDBrYkU3MGFtLWV6M0tIeHdh?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxORGhua3BSNG5yZHNmSmJKUmh1cXFsd3Zkem1aaHpHN09udmktLW5WNHItcTY5d1Z3VWVyelgxSnJNbERBS2lGZUVCTGliUmdGaXVrelhjREhkcHV4VUJyM01BLU1vNFczNGk0YkNaUUkyZTIxMXFvb3pzcjc2SXdsVmlVTkdPVi1sM3RyVHVGV2JJdU1xczAzM2JVYlhxZDA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNbGNUUDM4dk9RM1ZkdXh1Rml6Vng0elBzNXlkOHB6XzBWTl9tVVhZcGQyNlJuSjRwSHNIdENDVzk0SEt5RkZtSVFHX0hyeVRQWDlfQVJqZ1NCOHo3RWdRWHBNNGFDYlhramM1X3czeDRNcV94REpKWWxwZ0dzME42MnUxUW9faDZLR20xZzlaMVB5eUs5eXh1NFVUTjBBUQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxQVjRCMDlsSndjTkdlSkpCb1RHNHh5ZW9KMklURFJMNHRvZlB3U2pzSFFHTXF3bG9rZlJiYmMtTlFrZkJfOWFkZVRxNUFYenZDZmtOTFNpSFVmSXR3S1Q4MzFIZXJ4ejVrVmpqb2hfMGl1ejdvMmphcWNDS09PRkNrUW13ZzhoUFhaenJ0bEpoemctcFJGWkxtZFhlVnZJZkF1M0kwRk5kTlhXZjBTS0lRUjhSNGdINVU0eHJuOEF1Q3Nvamxv0gHKAUFVX3lxTE9sSW9FV0Nac2h3RVpWS0VmeVByMTRHUDlzS0kwNnZQYmJHbUtUT0psOUtNbUI1ekV1TWxTT2hBVm5pWlhjRnh0b3M3RGMyVnpfcVBxbU1oMl9pTkNISG5zbG1pVHhLQTV1elBtSTNuQzBuY09uQlJuX3htY19UOXNsdGtheGw3TGtBanRCcEh4UGl3TkpPSnZxelpRRndVSkUwZ053dV9uLWN3Rjh1MlRlejZlLUc1eEpHdk1JamtTV2ttOGtYZUljcnc?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNdExrOTdwcU5BR2psbGROMGZzQTA3TUJTQ3NqSEgxTDRSWW5DYVVHR0x1ZkwtUlNpc3A3dk5MNWwzLTlnZWd3X2loTHFGdmg4WTVHUHUyQnluY01vUWpjU1RodWZTM25wRGF4NkJMZ0VYVWRJNVF4Z3ZPY2p6elNqdUkzc3NsZHJweEUxQjhMZEFOVURkaC1RVnhkbnRRRF94N0t4bA?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQdWtMRTBzSlMxWHoyeGxWampWdjZjeS1mQ1dXRW5wWktYV2RJanRYYjQzOUR2Z2JOOTNfbE5CY1kwNTliR1lMUE90MkFFbHM4NlZhSi1zWVdydEhRLU9iRDZhVEJSNVR3Q0paNkVEa0ZMN0hLclI1QTdnb25OUmYtOXNRbktPZ0JVRWRTd3J0cW1GSUczWWpJUg?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQYkltUUhxcUF6UklWemJsaWwzWjhac3RONFVDbGFLR1JweWpRai1td3JZOGFiWGJfQk9JTHJ0a1RYbGZha3hoSW12YTltVG1iNE5tcjFCbTVmNk9aWU1wV2RIOWhueVEyQnZpMGVhZy1QVFhXRnJ3endXTm1OZnkzX3pxaEZPSnZMUXRVYldhenUtOUd3eTZXLThvZjV1Y2RJazB3ZlQwdzdYb1NFdi1UbDYtRzc2a1gwY3JFSDJwV19xc0gyY2pyb05wUQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPajRDZVdydmhtUDdCaEZ3NDd0QnY1Q2JTTWhTTVZkMG5ISDZVd08xOXEzV0x4RlhreUMwZGtzWHJMX284TXR6dkNhRy02X3hJd3c3b3BIeWdiNEpUNHlUN21QdFJFY3h3NXplMWVRR2t2VXBhamxXLVNYN0hTZFZzZV9oOXhPSHdwTVhuazM1U1NfYmdVeEpYV2kyNko?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxPcFRvN3BKV0ZBOEFleE12NlpSM1IwVGpkOU9FcWRIZkpVYVdscnE0cmd2ZndZdWIwYl9TODVhWXZvQWsyMjc3MmEzblVhQTB6ZVhsZFU1Zi1ES0g0Z09UV2tVSDNXcGFnallqaE12SGZuZXlmdHRzcnZrUE5BRlV3Mlo1WUl1RTF2TkRIYm02d3YwN1Z5YmN6S1N0WGJNNzVXX0hqekxfTzlPU3Viam1HdVJzVkowblhmZ0haeC1WdmlIM2NEOVREdVlRbw?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPSzh1MTRsX0h2SnhOZ2xpYVUybS1kTGRaTlRWYnEyekxaSjZqdnBYcVQ3dGljNjNKYzc4Y3A2ZV8wdDhmQi1iNnZGaVNyRE9RM1RILUxYeFFrakdRZzh2dlJwX0lBaFlKRENMQmhpVnF3Z3kwSDZ2UlZtbGg4Yy1Pc2k0cHNJd1VLcTl5V05tUjRueXBZOGtGRktZeEJQbUFKZmRuTTJRWkt3QUxIbnBWRTlrcWpkel9OMkhmRGUyRWcxWW1j0gHKAUFVX3lxTE9wUWxLRkFYZ0FKWGoxdUFSZFVxd0lQZ0I2dHhYWDVUZERocXdYVGg3MVlRT0VLdzVpSU13QUZoOWJTa1NJWFhnTkdOLVlabGRQQk5YeGI3OWRqR1pQRVI5MjNvak1MUm50VFgwZXpmNnlzcFlTcDNLaTFRVnVKMUw5aksxZXZ5VzlCNjZlUkJrbHJPVzFnblJNNlhvbWNJWHVtLTh6RDBUVlZXTUg5TDVNRWUxNVBQUjZBQkh0S0ZLbjJoYlB4ZXJZUFE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
