# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:28:49.815103+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 5, 'ai': 15, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261220T033421Z-fda1d68b/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 14 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 458.7600 |
| Return 1D (%) | 1.4619 |
| Return 1W (%) | 7.1394 |
| Return 1M (%) | -5.3166 |
| Return YTD (%) | -4.3542 |
| Return 1Y (%) | -4.8069 |
| Annualized volatility (%) | 35.3011 |
| Beta vs SPY | 0.9753 |
| Max drawdown (%) | -27.3798 |
| Sharpe (rf=0) | 0.0385 |
| Downside deviation (rf=0, %) | 22.8823 |
| Sortino (rf=0) | 0.0593 |
| Historical VaR 95% (1D, %) | 3.1728 |
| Historical ES 95% (1D, %) | 4.2637 |
| Correlation vs SPY | 0.4380 |
| Tracking error vs SPY (%) | 31.7380 |
| P/E (trailing) | 23.94 |
| P/B | 7.24 |
| EV/EBITDA | 16.90 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 18.94 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 499.7346 |
| Close vs MA50 (%) | -8.1993 |
| MA200 | 448.2110 |
| Close vs MA200 (%) | 2.3536 |
| RSI (14, Wilder) | 46.0894 |
| MACD (12,26) | -17.2490 |
| MACD signal (9) | -18.4062 |
| MACD histogram | 1.1573 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 458.7600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.4619 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 7.1394 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.3166 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.3542 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -4.8069 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.3011 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.8823 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0593 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1728 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2637 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4380 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.7380 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9753 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.3798 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0385 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.9353 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0879 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.9436 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.0894 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.1573 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -8.1993 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.3536 -> Slightly above the moving-average trend level.

## TAILWINDS

### Microsoft Stock Named Top Large-Cap Pick For 2027
- Summary: Microsoft Stock Named Top Large-Cap Pick For 2027
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOUzJUaXhsTXZpOFZISk50T2tELWRlZmp0UmhiRklzNUY3SzMzb3BjOW1iSnRvOWtkMUVwbndvNlpsbHlQYzRZY3JMdEw1aTVzQzVGYXdoUElyTlJ6M3lhS3hsUHlkZ01rTDZvQzJ2N2dTVXl6dnJhNjNVblJCV0FPSXAzTXdFajBMajJVd0NMQ21UbTVzOXJB?oc=5>

### Microsoft Stock (NASDAQ:MSFT) Gains amid Reports that Copilot is Handling On-Premises Systems
- Summary: Microsoft Stock (NASDAQ:MSFT) Gains amid Reports that Copilot is Handling On-Premises Systems
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxOMF9ybTNFdnUxRjFmSXlxaUJmRlZZZWplVGVaTFZxRlVKVk9tMm5MQmo3Zm9QWUJPYm5WaVl5WmhDaFc2ekRPMl83azVjQWtVd05DTlBIVDlKSW9VeE5IWW9JUWZhTkZxNllSVEhtWXRsbXN5c2Y1aHJGenA5MjJlZ3lhVk0zTWY5SU9YWUVTZzI3ZlpSR0pEbkNLSmxKcDJTak95R2kya1lWZmRKcWhVWFRHdUg2Vk4wQ3R0Mg?oc=5>

### MSFT Stock In 2027: Is A Rebound To $625 Realistic?
- Summary: Questions if MSFT can reach $625 by 2027, implying a bullish outlook.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNaUZQOUtEalZDT05RZkpVdDFycGZESzNaUWF6cTdYMUcyODZpcHJFSmxHU0tVTzU1NTJuM2pFNG1fZ2JsWGUybG5lV25MaGdkcVNTOXY1dUpsYk1GWWlIZk1kcGV5ZUxtZFdQVk5VMG13dWdiR1hDZUtteWRyU2wzdmhWQzl5MURsSERLbVdjVTZLRFloNUEyMXpUdjhSRWp4TUNlTHdjbUNySG1USmc?oc=5>

### Microsoft (MSFT) Stock Looks Reasonable After A 44% Cash Flow Gap
- Summary: Microsoft’s stock appears fair after a 44% cash flow shortfall, suggesting potential upside.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPWlNBdTE4d3Z1d1FSRi0tVjVpTTROQ1YxLVRDQzVFQTRRUjFZOEFRcC0tSU1yRnVtZjNGVG92Wi1KdXhyeG45czNzQ25FLWNOTVpFbi1GNjMxZGQ1eUJiR3liR21tR1E3TDlUdTdZQlQ3ZjE2NmZsMUFXZ01kRVVWMkI0RXVBdFQ0TjZWRVZSbGtRZzRNdW8tTm1iS3hhNHdVVUtjWA?oc=5>

### Microsoft: Buy The 24% Price Dip (NASDAQ:MSFT)
- Summary: Recommends buying MSFT shares after a 24% price decline, indicating a buying opportunity.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxQTXdhSGRrX1U2RXFrcWhFVllLRDdKVUpHY1U2cldlRWdpUlFXQzZnd2M5ZF9IWU1Eem5fX3paMmN3YmFCVlphLWdBb2VDYzlManF4RFVOblIyaUtOa0JHZjJSb2RIMmtFbkY4QXMtdlBSUzFNVmI0V3poLWVPZ3dYVVpkVktEdw?oc=5>

### Microsoft, Palantir, Apple among Yorkville Ives favorite stocks for 2027 (MSFT)
- Summary: Yorkville Ives names MSFT among 2027 favorites, indicating positive long‑term outlook.
- Date: 2026-12-21 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOTFgtUUxkengycklYakpIOU9pT0RuY0l4ZlU5aVk4al90ZUdIQlAyOFEtWEpRZEdDYVJTWHdQeWF3b0g3MWFkdS1rZVNIV25aaU1Hei0wLUlNNElfbmpsMUFNNDdqam9GWnVHMkRJaG13SnhzLTF3X0I2TnJVcmN1TmVqUmhMMERTUUoxQUtVaDR5Rm1vNGd0WThsUjJhREZESWxrSXBWQkNCdDBD?oc=5>

### Microsoft (MSFT) Stock Price Target 2026 & Analyst Forecast
- Summary: Analysts set 2026 price target for MSFT, reflecting neutral to positive expectations.
- Date: 2026-12-19 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiXkFVX3lxTE9xOS1QUGhibmlsdHNZdzlKUnVLb3MzLU5aZWVwOFltczhRcGRlWDZnMF9QS2RSLV9ZU05FTTVhUUJISU43MnBic19WTHlKV1pPR29NM0tIeTdOU0d2d1E?oc=5>

### Microsoft Tokenized Stock (Backpack Securities) Exchanges MSFT Markets | Buy & Sell & Trade
- Summary: Microsoft launches tokenized stock trading platform, expanding market access and liquidity.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQOFZOVml0cGpNU18tN1d6Um9qLS1heWhUNFR0Mnh4dzc0LXYyWW4xRk15V2RKUFlGR3V4SHJDZzUxdDZnMmlmRlNGdnpkRWZaWHN0N0IyUXE5TXlPaHY4X3VIUzZKT0RGdGgxZkFYSExQaldDbElCY2VRYVdWc1I1M1hFOUk1S09lcENJ?oc=5>

## HEADWINDS

### Microsoft Stock Has Finished Lower in Only 10 Calendar Years. With 2026 Set to Be the 11th, History Says What Usually Came Next.
- Summary: Microsoft Stock Has Finished Lower in Only 10 Calendar Years. With 2026 Set to Be the 11th, History Says What Usually Came Next.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNbDRNNXNfa09rMlpiaXZoME50RnRBQlhqZFNwQnJjNE80SXJvUzQzeE5VY3RnZzVVMjJGZlZ6RWlHa29hcTNUWWptU3NpRnJDeDYtZ1l6akFFeU14bnFhN2ZUOF95ZERhdDNWcktneHJFYlRrRVFMbXVLanlnajJDU0syMmhfZkYxb1J0YWlqQjVaUHpvT1FtYzNvcUJkQ2ZMLTBsdDZ4M3MxdTd2SVBqa0lFdXkybENjWDVn?oc=5>

### MSFT Stock Down 19%: Citi $650, OpenAI & $33B News
- Summary: MSFT Stock Down 19%: Citi $650, OpenAI & $33B News
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiZ0FVX3lxTE9CTDNBQVlRWmVTbmJqcnpZVHVrTEdMRm1Kc0FwV3g1U3JXcWZ0N1JWZk1NZGVVTVBwYnNSMG44d1VkYUd5M0pwVGN1eHpFOEhSR2lkRnliemZ5SXRhaW9vNUxyUGVkazg?oc=5>

### Microsoft Stock Hits Seven-Week Low: Is a Bigger Drop Coming?
- Summary: MSFT shares fell to a seven‑week low, raising concerns of further decline.
- Date: 2026-12-19 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMibkFVX3lxTE9MNUlzT3liQ3N6bGx5RjJsLU5mNk5LdUFCVE8tNk1HMzBCbVlZa0F3Rzg5S3VSZjF5UlVLN2xSYXFqbS1ZX0oyS3BsbUVKOVliTXEzYVRsZTk2ZFk3bFpOc1ZXNGk3ckUtTkc5RGF3?oc=5>

### How to Play MSFT Stock as Microsoft Faces a Perfect Storm
- Summary: MSFT faces multiple challenges, suggesting a negative short‑term outlook.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE1uMkl4M1NUMGFaMnhSTE1zRHlDOGE4Z3EySTRQS3hOcVFMdzdhYklGZi13NnIxVFFncTYwazdzT0FmVUVIaWRmZnRkcS1NUVlGRFIzMVlTbWE?oc=5>

### Citi Trims Its Microsoft Stock Target to $650 and Stays a Buyer
- Summary: Citi lowered MSFT target to $650 while maintaining a buyer stance, indicating a cautious view.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNMklubXJLWVAtdTF2cGhzOHVPRHR2OHFkYTFjd0FQTFhHRkYwTXdoQlZzdkJLbi1uT19MSU9pWTFlaDNKQnJmc0ZJUi1mOVYyWXMtRThhX21vWXo5R3BXVFpONUt6b1dXSlB1bjhaYkI2VkJLanhfbzg1TnBwSnl4bDRVT2JvTWFWZTd3cHc3YUM5V2RsSDlzeEd3M2tNZ0c2VlFISHZqNDNOa1ctazkyUVVrbkRYV0dyb2g3WHZXSQ?oc=5>

### Microsoft Stock Just Fell 20% From Its Record High for the 15th Time Since 1986. History Says What Came Next.
- Summary: Stock price drop reflects market volatility and investor concerns.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQc19IaE9pNkwydDc1NHF2UDBvakppVGdlYk1XZGFHa2xyazk3V3N5NlVUbmFBa0JHdUc3VGpUdVM3U0hlMzVBMEg1WnJ3dV9JeHE1cHdfRFJfczU1b3RPb1BYR2puWnNRdEJMbWlrZ0Z0X2R2R3A1RmFYeUNFRXp3eWN2V0tIRDg3c2RUZF9qWnhaS1A3MjNNOXBSWUVCaThYQ3hkMi1HODZZM3lNZnlKZy1QY1BCdlNxcXdF?oc=5>

## CATALYSTS

### Microsoft (MSFT) Stock Moves -1.30%: What You Should Know
- Summary: Microsoft shares fell 1.3% amid market volatility.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQa1ZEY1hhSXFONVJWQWNkWS1xdV9adE1uRU44b21uZXEwU2dXaGQ0WUlwNlR5d2Fmd0xpUGV5RTNNaTM1NnNudjVaODBGUC1VU0Rwa0FFeU5WS3RlV0ZKTmEzX21EZGpUQlNHaS0zVHRaS1Qyb2ZRWDhzRVNzd3Bha0tlUHQ4MmpkX1k4?oc=5>

### Microsoft: A Strong Buy With A Particularly Attractive Risk-Reward Profile (Rating Upgrade)
- Summary: Analyst upgrades Microsoft to strong buy.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQN3NyejRJMnZFWnBnWm1PdDd0dGRRN19TdTB6U1JlMHczVklmME1DcE93SUVaSm96MXJ3UUZhQm1SVDF5WjhRWVJsRmJ2eDRtMlJEMTFnZFdmTUZQeDUzRkQ5ckxEcnkyYWdsOW5IeTliTVRKRThzZFlQYndGU3h0QktvaVZJak1uVWFFSERlMUIzVEtGaHdmTGpJOVh3MDNWQlI1eDdIMHoweWFpWldkVmtFM0o?oc=5>

### Microsoft faces near-term risk on M365 growth, but well-positioned for long term: Citi
- Summary: Citi highlights near-term M365 growth risk.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxOaW1HMHZOWHhNalAyRjdvM2w5d0w2UUFuUXBlZnZpSUJvLUhHYml0My1iLUU4VG9yXzhnMUJHN1l3VFp5TFA2SlNseE5McEEweUFHbjlKNG9HZmNaNWR3cXQ1bVViblNTSkdnQmlDZ1B0Umo3RW9IR01GSnFvbkJMTks1dEJfWXlQSzk0UEplajdnTGlCWmM0eXhBMkNMdW5kMGJWdXlPVk95aUU2eHJwVF9SdDFUSmh4WFdjY1gtaw?oc=5>

## RISKS

### Microsoft (MSFT) Faces Lawsuit From Four States Over AI Safety
- Summary: Microsoft (MSFT) Faces Lawsuit From Four States Over AI Safety
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxON1V5OEFOTG43REV2TW5IaWlyZVJ6MmdoMGJJMmEtYWxBTC04T1M3WTRrRGpfOGxjM0dvaEh2b0s1ZEJpX0JqTVVyQUtUenF1Y0FYSHNEWW1ZLVZJUzZZV0ZCd29NNDBQLUpMLUcta0h5RnlqclhGS1FqeklZYjlCMk9SRjlsUHVJQzAwN1hOeTFLcGRiRk9EcDBDek41Zw?oc=5>

### Microsoft Stock Called Oversold After Service Outages
- Summary: Service outages led to oversold sentiment on MSFT stock.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPODdRWi1nd3VHMV9WM1JsckFuWVRjNkFnMjQ1N2ZVVE5nUXFpb2RqM05hWDU4TjdzT3VZaF9Hb3RLeFp3ekJITlR5MTBnQ1VSWDFHZ3lfUk5aQ25vVHdnYkJfM1gxNjl2RGFPMTQzS01iZmUtak43cENFTnQ1amlvcWo2THJObGd5NlBDdl90NkJPcmI3ZWdtcXVpSWQ?oc=5>

### Microsoft’s Nadella warns AI cyberattacks threaten to impose ‘permanent tax’ on global economy
- Summary: CEO highlights AI cyberattack risks, signaling potential regulatory and security challenges.
- Date: 2026-12-20 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxPNUxOaGtNRVVkdTExajBBajJldUlKUkl0S1Q1ckZxTlpHU0FsUG1MeENRNGV0QXFPZnBsck5zYW1xdWR4ck96bm9YTGdjd0FST2dJN2JQSzI3ZTY3SjktbUJqckJQRDZhek9Kb0hvbUgwUEYwaS1oS1VLR1VfUGs0WTAwVjEwV2l6ZU4zMzJmQXVJckFDZUdRZUJlU2Q1cEJhejFRSzVkal9ndkpjMDlGWk5zY0JxdERFV0UzbGkwMmVWR1JnMHZlakd3?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **23.94** | **7.24** | **16.90** | **18.80** | **3,406,840,987,648.00 USD** | **-4.81** |
| ORCL | 20.65 | 4.98 | 13.58 | 37.60 | 379,810,316,288.00 USD | -36.14 |
| GOOGL | 15.01 | 5.41 | 18.71 | 24.70 | 3,567,226,978,304.00 USD | -5.28 |
| AMZN | 21.80 | 4.75 | 16.91 | 12.10 | 2,915,438,166,016.00 USD | 18.59 |

Peers fetched as_of: 2026-12-21; MSFT reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 19,953,000,000.00 USD; period 2010-10-01/2010-12-31; fiscal year/reporting period 2011/Q2
- Net income (latest available single quarter): 36,629,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilwFBVV95cUxOUzJUaXhsTXZpOFZISk50T2tELWRlZmp0UmhiRklzNUY3SzMzb3BjOW1iSnRvOWtkMUVwbndvNlpsbHlQYzRZY3JMdEw1aTVzQzVGYXdoUElyTlJ6M3lhS3hsUHlkZ01rTDZvQzJ2N2dTVXl6dnJhNjNVblJCV0FPSXAzTXdFajBMajJVd0NMQ21UbTVzOXJB?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxOMF9ybTNFdnUxRjFmSXlxaUJmRlZZZWplVGVaTFZxRlVKVk9tMm5MQmo3Zm9QWUJPYm5WaVl5WmhDaFc2ekRPMl83azVjQWtVd05DTlBIVDlKSW9VeE5IWW9JUWZhTkZxNllSVEhtWXRsbXN5c2Y1aHJGenA5MjJlZ3lhVk0zTWY5SU9YWUVTZzI3ZlpSR0pEbkNLSmxKcDJTak95R2kya1lWZmRKcWhVWFRHdUg2Vk4wQ3R0Mg?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNaUZQOUtEalZDT05RZkpVdDFycGZESzNaUWF6cTdYMUcyODZpcHJFSmxHU0tVTzU1NTJuM2pFNG1fZ2JsWGUybG5lV25MaGdkcVNTOXY1dUpsYk1GWWlIZk1kcGV5ZUxtZFdQVk5VMG13dWdiR1hDZUtteWRyU2wzdmhWQzl5MURsSERLbVdjVTZLRFloNUEyMXpUdjhSRWp4TUNlTHdjbUNySG1USmc?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPWlNBdTE4d3Z1d1FSRi0tVjVpTTROQ1YxLVRDQzVFQTRRUjFZOEFRcC0tSU1yRnVtZjNGVG92Wi1KdXhyeG45czNzQ25FLWNOTVpFbi1GNjMxZGQ1eUJiR3liR21tR1E3TDlUdTdZQlQ3ZjE2NmZsMUFXZ01kRVVWMkI0RXVBdFQ0TjZWRVZSbGtRZzRNdW8tTm1iS3hhNHdVVUtjWA?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxQTXdhSGRrX1U2RXFrcWhFVllLRDdKVUpHY1U2cldlRWdpUlFXQzZnd2M5ZF9IWU1Eem5fX3paMmN3YmFCVlphLWdBb2VDYzlManF4RFVOblIyaUtOa0JHZjJSb2RIMmtFbkY4QXMtdlBSUzFNVmI0V3poLWVPZ3dYVVpkVktEdw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOTFgtUUxkengycklYakpIOU9pT0RuY0l4ZlU5aVk4al90ZUdIQlAyOFEtWEpRZEdDYVJTWHdQeWF3b0g3MWFkdS1rZVNIV25aaU1Hei0wLUlNNElfbmpsMUFNNDdqam9GWnVHMkRJaG13SnhzLTF3X0I2TnJVcmN1TmVqUmhMMERTUUoxQUtVaDR5Rm1vNGd0WThsUjJhREZESWxrSXBWQkNCdDBD?oc=5
- https://news.google.com/rss/articles/CBMiXkFVX3lxTE9xOS1QUGhibmlsdHNZdzlKUnVLb3MzLU5aZWVwOFltczhRcGRlWDZnMF9QS2RSLV9ZU05FTTVhUUJISU43MnBic19WTHlKV1pPR29NM0tIeTdOU0d2d1E?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQOFZOVml0cGpNU18tN1d6Um9qLS1heWhUNFR0Mnh4dzc0LXYyWW4xRk15V2RKUFlGR3V4SHJDZzUxdDZnMmlmRlNGdnpkRWZaWHN0N0IyUXE5TXlPaHY4X3VIUzZKT0RGdGgxZkFYSExQaldDbElCY2VRYVdWc1I1M1hFOUk1S09lcENJ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNbDRNNXNfa09rMlpiaXZoME50RnRBQlhqZFNwQnJjNE80SXJvUzQzeE5VY3RnZzVVMjJGZlZ6RWlHa29hcTNUWWptU3NpRnJDeDYtZ1l6akFFeU14bnFhN2ZUOF95ZERhdDNWcktneHJFYlRrRVFMbXVLanlnajJDU0syMmhfZkYxb1J0YWlqQjVaUHpvT1FtYzNvcUJkQ2ZMLTBsdDZ4M3MxdTd2SVBqa0lFdXkybENjWDVn?oc=5
- https://news.google.com/rss/articles/CBMiZ0FVX3lxTE9CTDNBQVlRWmVTbmJqcnpZVHVrTEdMRm1Kc0FwV3g1U3JXcWZ0N1JWZk1NZGVVTVBwYnNSMG44d1VkYUd5M0pwVGN1eHpFOEhSR2lkRnliemZ5SXRhaW9vNUxyUGVkazg?oc=5
- https://news.google.com/rss/articles/CBMibkFVX3lxTE9MNUlzT3liQ3N6bGx5RjJsLU5mNk5LdUFCVE8tNk1HMzBCbVlZa0F3Rzg5S3VSZjF5UlVLN2xSYXFqbS1ZX0oyS3BsbUVKOVliTXEzYVRsZTk2ZFk3bFpOc1ZXNGk3ckUtTkc5RGF3?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE1uMkl4M1NUMGFaMnhSTE1zRHlDOGE4Z3EySTRQS3hOcVFMdzdhYklGZi13NnIxVFFncTYwazdzT0FmVUVIaWRmZnRkcS1NUVlGRFIzMVlTbWE?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQQThTTkJkSGtSVWtSc1N2R09CTzA4RWdNQkxNTllWMEdIejF1dG1QY3BQRGNzOGtYbnRSSlVSNS1WYWZxX2JyVzNPMGN6ZEV2VEFBdlcydmdzWEJRZUhySlk5Nm8xSnlBZElZVG9UQmFFZGc3QzhWYjJnLU5fdGdmNU9HOWVnUDJnT3luWDRnUl9yUlktTkJJa2xMRHVKYm53QXY0?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNMklubXJLWVAtdTF2cGhzOHVPRHR2OHFkYTFjd0FQTFhHRkYwTXdoQlZzdkJLbi1uT19MSU9pWTFlaDNKQnJmc0ZJUi1mOVYyWXMtRThhX21vWXo5R3BXVFpONUt6b1dXSlB1bjhaYkI2VkJLanhfbzg1TnBwSnl4bDRVT2JvTWFWZTd3cHc3YUM5V2RsSDlzeEd3M2tNZ0c2VlFISHZqNDNOa1ctazkyUVVrbkRYV0dyb2g3WHZXSQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQc19IaE9pNkwydDc1NHF2UDBvakppVGdlYk1XZGFHa2xyazk3V3N5NlVUbmFBa0JHdUc3VGpUdVM3U0hlMzVBMEg1WnJ3dV9JeHE1cHdfRFJfczU1b3RPb1BYR2puWnNRdEJMbWlrZ0Z0X2R2R3A1RmFYeUNFRXp3eWN2V0tIRDg3c2RUZF9qWnhaS1A3MjNNOXBSWUVCaThYQ3hkMi1HODZZM3lNZnlKZy1QY1BCdlNxcXdF?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQa1ZEY1hhSXFONVJWQWNkWS1xdV9adE1uRU44b21uZXEwU2dXaGQ0WUlwNlR5d2Fmd0xpUGV5RTNNaTM1NnNudjVaODBGUC1VU0Rwa0FFeU5WS3RlV0ZKTmEzX21EZGpUQlNHaS0zVHRaS1Qyb2ZRWDhzRVNzd3Bha0tlUHQ4MmpkX1k4?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQN3NyejRJMnZFWnBnWm1PdDd0dGRRN19TdTB6U1JlMHczVklmME1DcE93SUVaSm96MXJ3UUZhQm1SVDF5WjhRWVJsRmJ2eDRtMlJEMTFnZFdmTUZQeDUzRkQ5ckxEcnkyYWdsOW5IeTliTVRKRThzZFlQYndGU3h0QktvaVZJak1uVWFFSERlMUIzVEtGaHdmTGpJOVh3MDNWQlI1eDdIMHoweWFpWldkVmtFM0o?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxOaW1HMHZOWHhNalAyRjdvM2w5d0w2UUFuUXBlZnZpSUJvLUhHYml0My1iLUU4VG9yXzhnMUJHN1l3VFp5TFA2SlNseE5McEEweUFHbjlKNG9HZmNaNWR3cXQ1bVViblNTSkdnQmlDZ1B0Umo3RW9IR01GSnFvbkJMTks1dEJfWXlQSzk0UEplajdnTGlCWmM0eXhBMkNMdW5kMGJWdXlPVk95aUU2eHJwVF9SdDFUSmh4WFdjY1gtaw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxON1V5OEFOTG43REV2TW5IaWlyZVJ6MmdoMGJJMmEtYWxBTC04T1M3WTRrRGpfOGxjM0dvaEh2b0s1ZEJpX0JqTVVyQUtUenF1Y0FYSHNEWW1ZLVZJUzZZV0ZCd29NNDBQLUpMLUcta0h5RnlqclhGS1FqeklZYjlCMk9SRjlsUHVJQzAwN1hOeTFLcGRiRk9EcDBDek41Zw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPODdRWi1nd3VHMV9WM1JsckFuWVRjNkFnMjQ1N2ZVVE5nUXFpb2RqM05hWDU4TjdzT3VZaF9Hb3RLeFp3ekJITlR5MTBnQ1VSWDFHZ3lfUk5aQ25vVHdnYkJfM1gxNjl2RGFPMTQzS01iZmUtak43cENFTnQ1amlvcWo2THJObGd5NlBDdl90NkJPcmI3ZWdtcXVpSWQ?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPNUxOaGtNRVVkdTExajBBajJldUlKUkl0S1Q1ckZxTlpHU0FsUG1MeENRNGV0QXFPZnBsck5zYW1xdWR4ck96bm9YTGdjd0FST2dJN2JQSzI3ZTY3SjktbUJqckJQRDZhek9Kb0hvbUgwUEYwaS1oS1VLR1VfUGs0WTAwVjEwV2l6ZU4zMzJmQXVJckFDZUdRZUJlU2Q1cEJhejFRSzVkal9ndkpjMDlGWk5zY0JxdERFV0UzbGkwMmVWR1JnMHZlakd3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
