# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:55:07.441454+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 5, 'ai': 12, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261210T125231Z-f6e71cad/ASML** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 14 named publishers; 1 exact duplicates; 22 HTTPS source links; largest publisher share 22.73%; oldest publication 2026-12-05

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1247.0100 |
| Return 1D (%) | -4.7531 |
| Return 1W (%) | -8.8590 |
| Return 1M (%) | -17.2988 |
| Return YTD (%) | 17.2727 |
| Return 1Y (%) | 12.0907 |
| Annualized volatility (%) | 50.2780 |
| Beta vs SPY | 2.1884 |
| Max drawdown (%) | -37.1547 |
| Sharpe (rf=0) | 0.4780 |
| Downside deviation (rf=0, %) | 34.3576 |
| Sortino (rf=0) | 0.6995 |
| Historical VaR 95% (1D, %) | 5.0034 |
| Historical ES 95% (1D, %) | 6.6569 |
| Correlation vs SPY | 0.6703 |
| Tracking error vs SPY (%) | 41.5566 |
| P/E (trailing) | 30.78 |
| P/B | 1070.74 |
| EV/EBITDA | 1639.56 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 19.48 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1525.0053 |
| Close vs MA50 (%) | -18.2291 |
| MA200 | 1589.9665 |
| Close vs MA200 (%) | -21.5700 |
| RSI (14, Wilder) | 35.1673 |
| MACD (12,26) | -61.6114 |
| MACD signal (9) | -65.5168 |
| MACD histogram | 3.9054 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1247.0100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -4.7531 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -8.8590 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -17.2988 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 17.2727 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 12.0907 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 50.2780 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.3576 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6995 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 5.0034 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.6569 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6703 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 41.5566 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.1884 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.1547 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4780 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.4802 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 30.7752 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 35.1673 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.9054 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -18.2291 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -21.5700 -> Clearly below the moving-average trend level.

## TAILWINDS

### ASML Stocks Rise 0.77% as Congress Targets Its China Servicing in the MATCH Act
- Summary: ASML Stocks Rise 0.77% as Congress Targets Its China Servicing in the MATCH Act
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxNU2daczllc2FFVnhLcDJGVGtkMnh0R1UtdFgtdXNnUmxhRW1nNGszNllhRkV6OU15NW5QZW0yQkxmUWJfalBWQVVMcHFLYnBrVGExaEtWOG9OLWd2M1ljemNjd2VOOXVVcUZ6Y0pNZGpYRUp1SjJWUkN5aC1KdlpQZVNuR3ZQUDJOaVR0Q05UUERya1F4SHFEakhRbzY3NmZvcXNObTJLOVBueHQ4aXZpY0NTdndBMlcxUFllSDNTT2VYN0dUMVo2RlpMQUV0R2pZbTRPaw?oc=5>

### Can ASML Capitalize on Growing Demand in the Global Smartphone Market?
- Summary: Growing smartphone demand could boost ASML’s machine sales.
- Date: 2026-12-09 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQaTVuMmRCVy1QSVBCT214cEFzMHdtRmxDOEFiMFZCRkJhZWo2X1dMUndtLWs3TFlYY05HbzFURmpENEhQbkZGUVRKWk5IVG8zRGEtQWFhYWQyRFlVaXhfS1hYcDVoeW5Zd1dHSDMyXzBVVDhqcXRjQzRmTG0wcHpDOHFnZWw5R0txcXppbkFzOFQ3ZE50eWc?oc=5>

## HEADWINDS

### ASML Layoffs Alert: How to Play ASML Stock as the Company Cuts Fewer Jobs Than Initially Planned
- Summary: ASML Layoffs Alert: How to Play ASML Stock as the Company Cuts Fewer Jobs Than Initially Planned
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxQcnJ1UG9SNkNpWVFrV3drZUpjcUJKRFVpdTJLNlBUZ01MZ2EybFhNekg4b3U3R3NrOUhaV0lPNFRZSUtZQ185M1ZBbGJDMkQ2SVN2dldIZDBVc3M2cXJXV2hreWtpWG1HMFcybzdMTWVjS2ZWWE5kalNvdWVVS0dFZmtPaF9uTWRWVDdUaEw5Q2Y0Q2RndF9waWMyd3Bzbm55dGQ2UFlNT3FUQzZGX2tsY09nQlFRT091WDJnSngzUkMwV0FWZkFINlpHM1B1eDJuTlY2a1Z3?oc=5>

### ASML Holding NV Stock (ASML) Moved Down by 3.62% on Dec 10: Facts Behind the Movement
- Summary: ASML Holding NV Stock (ASML) Moved Down by 3.62% on Dec 10: Facts Behind the Movement
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPa3dIX3NHTzZuY1BfU0hMWUhVckVoSnNaRGxSdGMtRm9ESlBZNDlrRERNVWJ6OXNFTE9nT3FGZE13MEJBSWsxdXhveTlJT052eUVsRjdMeW9UM2ZJLUk5ZldnTUp4eUFlbWhTYkxpYVp5UTgwcGtVaHYzOWQ2YndQRkc1T1lNcXN2N1l3?oc=5>

### ASML Stock Falls as Firm Warns of ‘Potential Unintended Consequences’ of U.S. Chip Curbs
- Summary: ASML Stock Falls as Firm Warns of ‘Potential Unintended Consequences’ of U.S. Chip Curbs
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOZVBaTHRyU2pUMV9aWExyVXljYmFQZGpVdzFmeVZYV1g4ZjN4WklBVy1aV0RyRThJUDE1ZW81aUExNUpXeS1ISmlEU0N3Wi00dDNXUVlybTROZktCUzdXSnpmeGtLQlVzcWNuRDB1MXJFbTgzWE5WalBJVDQ3VlJBQWJsbmc2VEFyR0k3UUVfVDZRYm5vWVQ2ZV8zeDFyRGJGcHpEOWt4NFVscENqSHdtMVVEQ0VoZw?oc=5>

### ASML Stock And 2 Chip Equipment Picks As US Export Rules Tighten
- Summary: Export rule tightening may affect ASML.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQX0RMVW85T25TT2htTER5VG4zN0ZHb2hscFFOaVdfYVk5dWlWMGREYm1DTUZQMUFWdEd6N0lzZnVUVFZFbnd6VndOUEFyVks0ZWVyeng4MGVQR1lEVHVCSlFjZTFHZmlWV3hzZVQ3R3puRUpOcXYzaHNfempzNFpzU2tzNjQ4TlR1UFk0RnJZX3hKUQ?oc=5>

### ASML, ASM, BE Semiconductor may be impacted by MATCH Act restrictions: BofA
- Summary: BofA warns ASML may face export restrictions under MATCH Act.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPdUVrZml2S0tUaXVXeTRJa1QtblY2VVBNN1lwM0FWOG1BUlpUX2steVBBXzN2Y2YwRGtONWNuYWNlVU5EeEFqRUdhWTJQVHN4X2RZcF9JLThfSTU2dzZrV2lSOTNPZVBydkRjWEJwLUlEYjdPeDEtVmU3VjFsOTMweklXVmp4UVRMVVFYSWtWc3E5cXhVWUZwWGMtQXlkeml3YlQ1czUtX011TWZNajE4?oc=5>

### ASML (ASML) Registers a Bigger Fall Than the Market: Important Facts to Note
- Summary: ASML shares fell more than the market, indicating a short‑term downside pressure.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQdjRmVjdvWU9UTi1vN3JULUdUTjdaN2ZVR3RPQWFGbnNYVWduTnpodGFteFVySWlUVTJVQm5sLWZyUmZSRTE0bmxtTzFMSmFfVTkwSVRmc1BOQ2VHa3VqSjZTYnp2RDFhakIyaUFGZjEyOEpsTXNwSDYtWDlFZm92cUdmemx6YjA1ak8zenk3cEFZMnRpTU9GWmtkaTI?oc=5>

### ASML Can't Build Enough Machines. Is the Stock Still Worth Holding?
- Summary: Capacity constraints threaten ASML’s ability to meet demand, posing a medium‑term risk.
- Date: 2026-12-05 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNT2hER3poa3VMbVk2cXZUSDhxLXJZUHA0ZG85bndKUkxfWmhlUE9nSWZ5XzVrOEx0UzBvV2tjc0VLMVRXaFkzVGl1SmZ3b3Q4cXJPNDhmNFpfSHF0aG9WSkJNcW94aXprOWhEM2wwT3BqYzVSYS1Rdi14NlU2a0hOSmtsUjVWOXpEWHJVRjBrZl9va0k0d3NFZ2ZTdzM?oc=5>

### ASML (ASML) Faces a Capacity Test as Chipmaking Demand Outruns Supply
- Summary: Demand outpaces supply, creating a capacity challenge for ASML in the near term.
- Date: 2026-12-07 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQeDJGdXJRUmQyN0QtN2k1XzlCcW9RTUFTbHNJQ1dkOG01NnctYzFPSWt1a0kyeU5zRGRmUml4c2JIZHFIZVNOOVNZT3hRdUc4ZXVZeWRmS0xuTlc0eTdmVkpJMndLWlFlelliMXB6d2ZhYnppTE9abWZNVGdCU0RsLUtBQy1yZXZ0ZWhiaEkxaGN5LWQ2dzdMTHNn?oc=5>

### ASML “Can’t Make the Machines Fast Enough,” Says Top Investor. Good News for the AI Trade, and Great News for Pricing Power
- Summary: ASML faces machine speed challenges, but AI demand and pricing power remain strong.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxNS0k2OGZkeHpQeFh6S0JxOVNxWVgtVDhNMWNxUXc2YXNYT21vWVZoeVRqMTgyeDktaUJFcFVTMWthWmJSaFF3OWZSdS1TRmQtdTZwVXJSZXhxRjlhM1RzU3N2dGo1Zk80X3lPVFREcmloWE9teFd0UnlXQ09tNFRwdGRTYjYzNzN2ME4wVk95ZE4xUmxySFFNQjc5RDcwek1HekZubEhkOHpjRXVLRWdSNHg5OUNtZ0hxamQxMGVZTjlGV2dudnBZYlJEVU9iT2plQ09yTGMzdk1ZQ00?oc=5>

## CATALYSTS

### ASML reports transactions under its current share buyback program
- Summary: ASML reports transactions under its current share buyback program
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxONWkxWncweXlzdnc2U3E0OXlrb1AtNnVJLTRGTldGVEJIak1GLUNDOGJhbjc3Rl9iUkRmbmdhQVl3MTc0TVBkdkJPM2lXdHJzRkdBYVdxbW8wRnEwajczNE54aGJNcGo1SWk1blVjNG5lV0xUTExzdC1BUE8xSU9LT0pZOVZNeUc3QUJELVFVNlFHTVBxWk5nanpiWndfaTZsLUhBejExNF9RMjZQ?oc=5>

### ASML Holding N.V. : Buy rating from UBS
- Summary: UBS upgrades ASML to buy, boosting investor confidence.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxONmpXLTBEbkhXWlpDaVhYOU56cy1hY2UyT1NRZWdIdGt0THhGSnlyRkRpalNULWU5MHA4Si1EM3NWMDdVSHc4ckszdnQ2THpvMXlXY0F6QWE2STVHZHUxRHZTZF94RF9FLUhUMU1mc01xU2puMWpiZmQ1M05LR3paQ3QzOHBFbjQtVkFhVG56QmFsWVU?oc=5>

## RISKS

### ASML (ENXTAM:ASML) Stock Could Be 21% Overvalued After Export Curbs Threaten China Sales
- Summary: Export curbs could reduce China sales, potentially overvaluing ASML stock by 21%.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOLVprbG5yUFVLdU1uTDNGMzd1NUdSWS1nQ1RVN1VkeUowdld0MlJsSXZaMzFkdzhxRE9qbWFyaHRDQjNDMzMxOHUwOGxXV2U3QVdBSEtoYmIyd25wSE43blJkTmYxRDljYTZjQzVTMFd4bkhad3VZbXJjZ3FvcnRMclZBbHJrTjc0bi05LU0yOElnN3N3Z0NYSA?oc=5>

### Shares of Europe's most valuable company have fallen. How might U.S. export bans affect it?
- Summary: Export bans could restrict ASML’s sales.
- Date: 2026-12-09 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxOYWQtZGY1dFRibVZuWDQzZWx3RjkwekNNeldrdVNyeXNWQnFhLVVxZ3JHUjI4RWFFOEdTX3VZem9OaHBLSjFCRVlYcUZlZ011Sy1lQ1hjaDhZSHEzMzRYN1BkVDFvaDJhV2NfYkNEQ1dqM0Q0eE1ibmhCNE1melBpVGhycXo0WjYwZjJXVDVFNGlXN0dFVHV3dWtSLWFjajRZZUU5V2pEaWRwdkRTTjhhLUNzWlVhMVFybFpBUg?oc=5>

### Dutch Trade Minister Heads to US to Oppose Bill Further Tightening ASML Export to China
- Summary: Dutch minister seeks US opposition to tighter export bill, aiming to protect ASML’s China sales.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxQM0VUakVWXzQwbERmWTdfRENqUjZORjVsRjJqMHcyc0tWWXJxOE9qblo0S21pZFZhRGp5NEFTbzFHQXlfV2FWVlNnMnlTMGFyekY3UGlFeWxFeE5NcE95OF9ldWJoOEI2RlVqSzl1TGlRVXN1dUNyNjd5a1BLaGNMdThaX3RyNm5Fb0czWHpNWjhsSTVmcDN5Nl9kRk5JaEZ5a19kd2xuS2trVGUtSEVWNDJ5Z01NbUUxS2FLYTVvLXloTWJ5aUhlZnlrb2lMVC01MmhYZ0MxYw?oc=5>

### ASML: Buy But Its Biggest Threat Is Not China, It's Washington
- Summary: Regulatory pressure from Washington presents a significant risk to ASML’s operations.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNRnFPbU8yb29ENUlwOGtmX2Z2THJRTF9tSmRwWE9iODZ4SnFNOFZ6eDdyLUx2YnU1YXRkMlhnQ3oxZzVsdDFjdlhoN0NweTNMc0VkUTB2VnhMazZtV0NkTXp2QktpVmRMTWJFelExZmpEZGZEYlZLczhXV3l0THpkVUQtWDhXN0tBYU0zYU9fckpDRE1mUTFmUWc5Mm5TWnZfUmc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ASML** | **30.78** | **1,070.74** | **1,639.56** | **55.20** | **480,619,757,568.00 USD** | **12.09** |
| AMAT | 25.08 | 9.02 | 19.52 | 53.10 | 235,619,074,048.00 USD | 8.45 |
| LRCX | 26.51 | 15.98 | 21.60 | 54.40 | 222,190,026,752.00 USD | 6.19 |
| KLAC | 34.23 | 27.22 | 27.17 | 28.90 | 177,528,635,392.00 USD | 10.55 |

Peers fetched as_of: 2026-12-10; ASML reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-10

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: N/A
- Filing date: N/A
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: N/A

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNU2daczllc2FFVnhLcDJGVGtkMnh0R1UtdFgtdXNnUmxhRW1nNGszNllhRkV6OU15NW5QZW0yQkxmUWJfalBWQVVMcHFLYnBrVGExaEtWOG9OLWd2M1ljemNjd2VOOXVVcUZ6Y0pNZGpYRUp1SjJWUkN5aC1KdlpQZVNuR3ZQUDJOaVR0Q05UUERya1F4SHFEakhRbzY3NmZvcXNObTJLOVBueHQ4aXZpY0NTdndBMlcxUFllSDNTT2VYN0dUMVo2RlpMQUV0R2pZbTRPaw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQaTVuMmRCVy1QSVBCT214cEFzMHdtRmxDOEFiMFZCRkJhZWo2X1dMUndtLWs3TFlYY05HbzFURmpENEhQbkZGUVRKWk5IVG8zRGEtQWFhYWQyRFlVaXhfS1hYcDVoeW5Zd1dHSDMyXzBVVDhqcXRjQzRmTG0wcHpDOHFnZWw5R0txcXppbkFzOFQ3ZE50eWc?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxQcnJ1UG9SNkNpWVFrV3drZUpjcUJKRFVpdTJLNlBUZ01MZ2EybFhNekg4b3U3R3NrOUhaV0lPNFRZSUtZQ185M1ZBbGJDMkQ2SVN2dldIZDBVc3M2cXJXV2hreWtpWG1HMFcybzdMTWVjS2ZWWE5kalNvdWVVS0dFZmtPaF9uTWRWVDdUaEw5Q2Y0Q2RndF9waWMyd3Bzbm55dGQ2UFlNT3FUQzZGX2tsY09nQlFRT091WDJnSngzUkMwV0FWZkFINlpHM1B1eDJuTlY2a1Z3?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPa3dIX3NHTzZuY1BfU0hMWUhVckVoSnNaRGxSdGMtRm9ESlBZNDlrRERNVWJ6OXNFTE9nT3FGZE13MEJBSWsxdXhveTlJT052eUVsRjdMeW9UM2ZJLUk5ZldnTUp4eUFlbWhTYkxpYVp5UTgwcGtVaHYzOWQ2YndQRkc1T1lNcXN2N1l3?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOZVBaTHRyU2pUMV9aWExyVXljYmFQZGpVdzFmeVZYV1g4ZjN4WklBVy1aV0RyRThJUDE1ZW81aUExNUpXeS1ISmlEU0N3Wi00dDNXUVlybTROZktCUzdXSnpmeGtLQlVzcWNuRDB1MXJFbTgzWE5WalBJVDQ3VlJBQWJsbmc2VEFyR0k3UUVfVDZRYm5vWVQ2ZV8zeDFyRGJGcHpEOWt4NFVscENqSHdtMVVEQ0VoZw?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQX0RMVW85T25TT2htTER5VG4zN0ZHb2hscFFOaVdfYVk5dWlWMGREYm1DTUZQMUFWdEd6N0lzZnVUVFZFbnd6VndOUEFyVks0ZWVyeng4MGVQR1lEVHVCSlFjZTFHZmlWV3hzZVQ3R3puRUpOcXYzaHNfempzNFpzU2tzNjQ4TlR1UFk0RnJZX3hKUQ?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPdUVrZml2S0tUaXVXeTRJa1QtblY2VVBNN1lwM0FWOG1BUlpUX2steVBBXzN2Y2YwRGtONWNuYWNlVU5EeEFqRUdhWTJQVHN4X2RZcF9JLThfSTU2dzZrV2lSOTNPZVBydkRjWEJwLUlEYjdPeDEtVmU3VjFsOTMweklXVmp4UVRMVVFYSWtWc3E5cXhVWUZwWGMtQXlkeml3YlQ1czUtX011TWZNajE4?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQdjRmVjdvWU9UTi1vN3JULUdUTjdaN2ZVR3RPQWFGbnNYVWduTnpodGFteFVySWlUVTJVQm5sLWZyUmZSRTE0bmxtTzFMSmFfVTkwSVRmc1BOQ2VHa3VqSjZTYnp2RDFhakIyaUFGZjEyOEpsTXNwSDYtWDlFZm92cUdmemx6YjA1ak8zenk3cEFZMnRpTU9GWmtkaTI?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNT2hER3poa3VMbVk2cXZUSDhxLXJZUHA0ZG85bndKUkxfWmhlUE9nSWZ5XzVrOEx0UzBvV2tjc0VLMVRXaFkzVGl1SmZ3b3Q4cXJPNDhmNFpfSHF0aG9WSkJNcW94aXprOWhEM2wwT3BqYzVSYS1Rdi14NlU2a0hOSmtsUjVWOXpEWHJVRjBrZl9va0k0d3NFZ2ZTdzM?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOamMweGVsb1cwSjJvZmxQZ1BBLWk0ZlZ4ZTZJNDBuN2ZUcEVQb2hTNnRjNWNTTWtIT3o2MFd3QVdHSy1XN0wwdHhsYzI1RmtTNC1adDhVbm5vTU5rMHpwVE5ZUGlHQy00Qy0tamJ4bUVqQ2JPcjE5RlJla1pLQ0xDT0wtUzh3dlNlbU9vOGhVeGpybDg?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQeDJGdXJRUmQyN0QtN2k1XzlCcW9RTUFTbHNJQ1dkOG01NnctYzFPSWt1a0kyeU5zRGRmUml4c2JIZHFIZVNOOVNZT3hRdUc4ZXVZeWRmS0xuTlc0eTdmVkpJMndLWlFlelliMXB6d2ZhYnppTE9abWZNVGdCU0RsLUtBQy1yZXZ0ZWhiaEkxaGN5LWQ2dzdMTHNn?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxNS0k2OGZkeHpQeFh6S0JxOVNxWVgtVDhNMWNxUXc2YXNYT21vWVZoeVRqMTgyeDktaUJFcFVTMWthWmJSaFF3OWZSdS1TRmQtdTZwVXJSZXhxRjlhM1RzU3N2dGo1Zk80X3lPVFREcmloWE9teFd0UnlXQ09tNFRwdGRTYjYzNzN2ME4wVk95ZE4xUmxySFFNQjc5RDcwek1HekZubEhkOHpjRXVLRWdSNHg5OUNtZ0hxamQxMGVZTjlGV2dudnBZYlJEVU9iT2plQ09yTGMzdk1ZQ00?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxONWkxWncweXlzdnc2U3E0OXlrb1AtNnVJLTRGTldGVEJIak1GLUNDOGJhbjc3Rl9iUkRmbmdhQVl3MTc0TVBkdkJPM2lXdHJzRkdBYVdxbW8wRnEwajczNE54aGJNcGo1SWk1blVjNG5lV0xUTExzdC1BUE8xSU9LT0pZOVZNeUc3QUJELVFVNlFHTVBxWk5nanpiWndfaTZsLUhBejExNF9RMjZQ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxONmpXLTBEbkhXWlpDaVhYOU56cy1hY2UyT1NRZWdIdGt0THhGSnlyRkRpalNULWU5MHA4Si1EM3NWMDdVSHc4ckszdnQ2THpvMXlXY0F6QWE2STVHZHUxRHZTZF94RF9FLUhUMU1mc01xU2puMWpiZmQ1M05LR3paQ3QzOHBFbjQtVkFhVG56QmFsWVU?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOLVprbG5yUFVLdU1uTDNGMzd1NUdSWS1nQ1RVN1VkeUowdld0MlJsSXZaMzFkdzhxRE9qbWFyaHRDQjNDMzMxOHUwOGxXV2U3QVdBSEtoYmIyd25wSE43blJkTmYxRDljYTZjQzVTMFd4bkhad3VZbXJjZ3FvcnRMclZBbHJrTjc0bi05LU0yOElnN3N3Z0NYSA?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxOYWQtZGY1dFRibVZuWDQzZWx3RjkwekNNeldrdVNyeXNWQnFhLVVxZ3JHUjI4RWFFOEdTX3VZem9OaHBLSjFCRVlYcUZlZ011Sy1lQ1hjaDhZSHEzMzRYN1BkVDFvaDJhV2NfYkNEQ1dqM0Q0eE1ibmhCNE1melBpVGhycXo0WjYwZjJXVDVFNGlXN0dFVHV3dWtSLWFjajRZZUU5V2pEaWRwdkRTTjhhLUNzWlVhMVFybFpBUg?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxQM0VUakVWXzQwbERmWTdfRENqUjZORjVsRjJqMHcyc0tWWXJxOE9qblo0S21pZFZhRGp5NEFTbzFHQXlfV2FWVlNnMnlTMGFyekY3UGlFeWxFeE5NcE95OF9ldWJoOEI2RlVqSzl1TGlRVXN1dUNyNjd5a1BLaGNMdThaX3RyNm5Fb0czWHpNWjhsSTVmcDN5Nl9kRk5JaEZ5a19kd2xuS2trVGUtSEVWNDJ5Z01NbUUxS2FLYTVvLXloTWJ5aUhlZnlrb2lMVC01MmhYZ0MxYw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNRnFPbU8yb29ENUlwOGtmX2Z2THJRTF9tSmRwWE9iODZ4SnFNOFZ6eDdyLUx2YnU1YXRkMlhnQ3oxZzVsdDFjdlhoN0NweTNMc0VkUTB2VnhMazZtV0NkTXp2QktpVmRMTWJFelExZmpEZGZEYlZLczhXV3l0THpkVUQtWDhXN0tBYU0zYU9fckpDRE1mUTFmUWc5Mm5TWnZfUmc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
