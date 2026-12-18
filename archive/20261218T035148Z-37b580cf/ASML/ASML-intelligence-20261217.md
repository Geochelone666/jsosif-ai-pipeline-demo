# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T03:55:21.689304+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 4, 'ai': 14, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/ASML** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 15 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1396.2000 |
| Return 1D (%) | 5.0201 |
| Return 1W (%) | 11.9638 |
| Return 1M (%) | 0.9464 |
| Return YTD (%) | 31.3030 |
| Return 1Y (%) | 38.3412 |
| Annualized volatility (%) | 50.5825 |
| Beta vs SPY | 2.1392 |
| Max drawdown (%) | -37.1547 |
| Sharpe (rf=0) | 0.8960 |
| Downside deviation (rf=0, %) | 33.8144 |
| Sortino (rf=0) | 1.3403 |
| Historical VaR 95% (1D, %) | 4.7703 |
| Historical ES 95% (1D, %) | 6.5918 |
| Correlation vs SPY | 0.6681 |
| Tracking error vs SPY (%) | 41.7187 |
| P/E (trailing) | 34.46 |
| P/B | 1198.85 |
| EV/EBITDA | 1835.80 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 21.81 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1473.3992 |
| Close vs MA50 (%) | -5.2395 |
| MA200 | 1587.5567 |
| Close vs MA200 (%) | -12.0535 |
| RSI (14, Wilder) | 52.4895 |
| MACD (12,26) | -40.9349 |
| MACD signal (9) | -55.9128 |
| MACD histogram | 14.9779 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1396.2000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 5.0201 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 11.9638 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.9464 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 31.3030 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 38.3412 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 50.5825 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.8144 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.3403 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7703 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.5918 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6681 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 41.7187 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.1392 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.1547 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8960 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.8108 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.4571 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.4895 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 14.9779 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -5.2395 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -12.0535 -> Clearly below the moving-average trend level.

## TAILWINDS

### ASML Holding N.V. : UBS remains its Buy rating
- Summary: UBS maintains a Buy rating for ASML, indicating positive analyst outlook.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNcEUyLUtLMnZWc0hTRzRTcUdOcktQa3p0NG8xc2lSVHA3ZVBVV1NmeWQ3LWE0ZUVCWjM4c2E1Y181Znh3OWw4N2tDZ1diTTAtVC1QOW9uNjJ5aEQ4WGJzSmw5M1dTSWxvb1p2ZlpTcGRaSEU1UFVYZjFGbHJzQUlidjlSSXlJdHYzcF92ZzlwYWFRcXBxOVNmZTFQQ3E?oc=5>

### ASML (NasdaqGS:ASML) Stock Could Be 27% Overvalued After China Sales Curbs
- Summary: Analysts suggest ASML shares may be overvalued due to China sales restrictions, potentially prompting a price correction.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOYzZsOTBIbFpKT2ctMHkyaUhuQWJ4VVFjOUhUWjBjc0Rha2hEcEFnVW0talVQMWlsTVM3TnoxR3ZuX3NtazlSdXlaQ3VJUy1PQW8tck9LOXBTTFZ6NXhWVkdvZmwtYVB2ZG1PT1Vnb3lxem9YdlNyZ1pPYThMZHR6aktXRjA2SmRwZ2NGNm9Zc3BRcllxWFU2Z25Paw?oc=5>

### Why ASML Holding Stock Popped Today
- Summary: ASML shares surged today, driven by positive market sentiment and strong earnings expectations.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOR2ltNFF1Y3NVZHgtZUtJLUZwak5RSk8tNVQwTy11SlpuenZxdW9LZ2pNY0tXLU5XLUJtNjhpV3Aybk92ZUhoXzhOUDhES2lUd21ucTlGZUx3Y0RKMFE2UWRFNzRpcnVsOTR5cVFSSjZ0RzZIUmwtZzU0M25XcGRPZUpVUU4?oc=5>

### ASML Is at the Heart of the U.S.-China Chip War. Why the Stock Is a Winner Anyway.
- Summary: Despite geopolitical tensions, ASML remains a key player, supporting its stock as a resilient investment.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQVWdYTE5MMEZfV0JwUS1VdVltbG9UdEtnYjNORE1RREZaUVpmS3ZEZlo5YUxLcXJHZEF4NVBtQ0tHWjI3VzI1aUZCNF9rZVkzUmlBcDJtYVVuQ2UzcXJjRTZadjBkcFFkUjRPbU9IWkpVWWgzY1JTZDhlbmxvNFhZMzY2emo2bUx1dHhPMUpEMUc?oc=5>

### Is ASML Holding (NasdaqGS:ASML) Undervalued Or Is Its Premium Already Priced In?
- Summary: Investors debate whether ASML's premium reflects true value or is already embedded in the price.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQMXE1YmlydUctNVlaRURhTUk3Y2MzX2RzZjB6LURteWJJSXBXWUNuaTZpSXhScnFjQ3QwTzFuNHpfZUtOQ203M2ViZFhURVRqQ1I3STR4QlBvUjhTN01GT2dDQ29RUG41emFVRy1SeGJNdHpacmlUS2M4ZGpiTFhZSGN0Wm53Zy1mQWJRMUtLd3lkQ1BhVkU4TW5XTmJfdUo1VXJ2MnpB?oc=5>

### Too Late to Buy ASML Holding (ASML) After 5.0% Rally?
- Summary: Analysts question if buying ASML post-5% rally is still viable, considering recent price gains.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQY25JWHl3OXBvdkZwckZJSVdtZFRXMEYxTTFCWjA0QjdlLU5UaEcwLUg0Z3RlS2tDRGJFNG05QW9WNFExTzVjQlFkaFd1ci1nbHd1N3pPNURlcVNpbk5SZUZVU0ZnNjZMZlBOT1I4UlBweEx3OS1nY1BQbnRYRW9sb1RnVExQRVBQd0NRNkRVdUw?oc=5>

## HEADWINDS

### ASML and Lam Research Stock Fall as Congress Moves to Curb Chip-Equipment Sales to China
- Summary: Congress action causes ASML stock decline.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxOSFRNeDFrTG1NMnlDNWhUSnZEMWxPM2Q2Yy1RN1h3N3FOczZpT1IydDAzaVFSeS1hSVZyM1RiRWxaUjc4UjVyM0FjVVZuVkJ2OTRBZTI3bmhzczk2Q3NqTk1EajJKYWhFbzllWW1zNk1HbW5JNzgySVlUc3A2eTE4aVJCVnpwNkFXMkdNbF9hbzhvYV9oeEhQc2pDQVVmc3RqVGFGQ1VLZHpYalJpYTBCSkdLZTNScnFfUUdvNzJpQVZIdmF5cklXMXdBWHE?oc=5>

### Why is ASML stock sliding today?
- Summary: Short‑term stock decline signals market uncertainty.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOdmNOREJBbVphYkRITHdSNzVpNWZoc3BQMEMtMmg1YUxDd0JXM0VjZzhGR21lTl8tWlJPRnVUUDQ0b1UtbFdSakdsbDFjSFhNRURuNzNiU0UybVR2dGMwZUpCbE5oeGtvaEI0RmI3QUc0RDEza3JfVDh0WlVnRnNtQXdVdHBPeHNZcEhrRTF0MzFRMUI0TXR4VA?oc=5>

## CATALYSTS

### ASML Shed 30% of Its Value Over Half a Year: These professional Analysts Expect It to Double Quickly
- Summary: ASML Shed 30% of Its Value Over Half a Year: These professional Analysts Expect It to Double Quickly
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxQRkRVQ2FXdE9XQzRnRjVrQVZWZWxqaVJnUElYcEtaUnk3eWhHLTJEcjdORE9GWE5Pb1BSaEoxS25nOGo2WkM5OS1Mbmsxdk5SYldBTDdoZUZHTG9DZ3JJRnhoRDFfcVVzN2Myb1B1NHJLamRBT1hTcENoSUNtVERSLWRTZnVZM3dOczdmVlBHemYxd2RZaHQ2Y2t2b3JSVDI0a0xhMUVrZnFTVnJoeFlianhBSEhUZDFFeVJhbHAzN2c3UGxCY0xZVTEtc1l0c1NQUVJ4UkFCZktUQQ?oc=5>

### ASML Holding (ENXTAM:ASML) Back In The Spotlight As Fair Value Debate Heats Up
- Summary: ASML Holding (ENXTAM:ASML) Back In The Spotlight As Fair Value Debate Heats Up
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPWTRGZENIaWNBQzRvWUtUUVcxcWN5WWJyUmdVTkI3RUNkMTJycGNERzRJOHQ3R0dUSUcyeHZsNGk2T3Y2d19xaU15TlVCTGpzdmo3aEFyV3llRDZJYi11ZUVOZFk4SjZkUzJhWUtXcVc5bGhyaTdpdEFYdkxIZTNKRmFZWDNraGswbUxQb3A4SXpHUHY0UW1uWFpR?oc=5>

### ASML Stocks Rise 4.61% as TSMC and Samsung Unveil New Texas Fabs
- Summary: ASML Stocks Rise 4.61% as TSMC and Samsung Unveil New Texas Fabs
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPeDlZdGpBdmFQcnF6U0hETGcyNkp2c2sxdElfc2lsNEVxanllVmZNMEJTRkJQeVVkU04yNUJaaVRJVzRvTGNoSVNoSjNSckkzRGVYOVBfRVdrZjhKbHAzUUttaDFwYm1fWUIwN0VzUjBZS2Nja2ZjM2ZPSEdRbjdkRWtBUEJHSTNkd2xHM090d2JwS2JGZUU5OEVPRW41WlQteGNB?oc=5>

### ASML Shares Gain as BofA Calls Memory Slump a Buying Opportunity Despite Price Target Cut
- Summary: ASML Shares Gain as BofA Calls Memory Slump a Buying Opportunity Despite Price Target Cut
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE9GVjB6eFpsTDNmQWlyYjk5Z2ptbHIyWlBIdndyZ3lrMnQ3SUFjZktqbUMxVTItamlsWFFramo5d0dWdGVPWWJITEdEcFV1ZmZ4M3NXajluajE4TkNkeUpxanpXQmtCeUx4dktoUENtS05CNHZTSVE?oc=5>

### 3 Monster Semiconductor Stocks to Buy Before the End of the Year -- Including ASML Holding
- Summary: ASML recommended as buy for year-end.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxNZ0R6S0laLXZqNWs5SFZXTlRIU0FfWVg1azNVMDU4a2ozTVFQaVRlU0ZGdmctYU5DRl9pXzFwNElpUEFpM3dxMmI3VXZDTWlaVUIyV3I1bmMtRE1nV1NhWWRvZnAzam9LS2pBNWZsN3JSeXIxRmZmTmliOFlLekJyT1hCbWIyQWtKcVhTeHZDakVkbmdFSGxKUVZmdWJhcWp2QTlQRWlXcEhRUQ?oc=5>

### ASML Holding N.V. (ASML) Repurchased 440,452 Shares for €528.2M
- Summary: ASML repurchased 440,452 shares, reducing shares outstanding and potentially boosting earnings per share.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNSnhib09wSTFINHh1aTdpbGt0YlZFNENzd3JTVGJUZW8wa2xWLTdJT1VUeEZBa0R3ZzZaRVR0eDZrQUpSbjRDZW9MQURXWmgtYmkyQ3ZfcGwwOUpBMk1tVkZKdUlwdlJyUDZkcGtIRG1VY1hETlVBMXR4MEM2aXMydjQ1eWhnb3VaOWpoMEdXWnBCNjJid0t0WjBTRGZYcUxUdG9KcUhyWGJKRnFtZmhONGhmYWp3REEza3hKYjNB?oc=5>

### ASML Holding N.V. (ASML) is Attracting Investor Attention: Here is What You Should Know
- Summary: Investor focus on ASML signals potential upside.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxNaVVnc1ZpSWhNQjhUMTVDbW1JOHY0MGphZmRvU2l2Sk9kV2NkOU40MmxzRlEtRFUwZTRyZUhsdlFId19IMXV4bnp3a2hHRVM4RWhzeGFtUTFNbnI0dkc1ZzNqWHFIbzN5d1Q2cHpEUUNqNFBKZVBEZ2V3RExTN1dmdG1wWWJfWXBCVFk0S29tcw?oc=5>

### The Numbers Behind ASML’s Stock Price Rise Today
- Summary: ASML shares rose, highlighting positive market sentiment.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNOGpyOVVnNllaMjBiaEdyV01rZVhYajlZNHhfVm9HUHFnZExSVkdkVG9ncmREVmJBWE5hZVQ2V0dWS1B2ZlpITVZYZUY3TXRWcFFFY1Fub0Nrd2IzYWxtenZsLXozYVQ2UlpBeU5IWXZxbUQ0Y01tWmdiSkRJX05lYXNFaUVZZjdRR1J6aA?oc=5>

## RISKS

### ASML: Buy But Its Biggest Threat Is Not China, It's Washington
- Summary: Regulatory pressure from Washington presents a significant risk to ASML’s operations.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNRnFPbU8yb29ENUlwOGtmX2Z2THJRTF9tSmRwWE9iODZ4SnFNOFZ6eDdyLUx2YnU1YXRkMlhnQ3oxZzVsdDFjdlhoN0NweTNMc0VkUTB2VnhMazZtV0NkTXp2QktpVmRMTWJFelExZmpEZGZEYlZLczhXV3l0THpkVUQtWDhXN0tBYU0zYU9fckpDRE1mUTFmUWc5Mm5TWnZfUmc?oc=5>

### Nvidia’s secret weapon, ASML, is suddenly in trouble
- Summary: ASML faces unexpected challenges.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQbl9Sdk5DenlJTFUxUU1fNXdQb2RRaDVWN3d2Z3B1YnlFRW9ZeWUtMGRPRVpGbUJkemNhaXFNVjJheW5TSUY1NVFXYk9yMzdlUTNrNEZvMlNBWnIxQVNVeGx5cEl3OGVHMlN4Y3ZkWWxqUVhZZmZOb2xsQ3lXUk4wbmhSSVZNVDB1S0JqRXR6R2ptU1JpTlJZ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ASML** | **34.46** | **1,198.85** | **1,835.80** | **55.20** | **538,120,224,768.00 USD** | **38.34** |
| AMAT | 24.15 | 9.88 | 21.40 | 53.10 | 257,052,246,016.00 USD | 32.21 |
| LRCX | 29.75 | 17.93 | 24.29 | 54.40 | 249,396,969,472.00 USD | 29.41 |
| KLAC | 38.02 | 30.23 | 30.15 | 28.90 | 197,138,219,008.00 USD | 29.77 |

Peers fetched as_of: 2026-12-17; ASML reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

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

- https://news.google.com/rss/articles/CBMinAFBVV95cUxNcEUyLUtLMnZWc0hTRzRTcUdOcktQa3p0NG8xc2lSVHA3ZVBVV1NmeWQ3LWE0ZUVCWjM4c2E1Y181Znh3OWw4N2tDZ1diTTAtVC1QOW9uNjJ5aEQ4WGJzSmw5M1dTSWxvb1p2ZlpTcGRaSEU1UFVYZjFGbHJzQUlidjlSSXlJdHYzcF92ZzlwYWFRcXBxOVNmZTFQQ3E?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOYzZsOTBIbFpKT2ctMHkyaUhuQWJ4VVFjOUhUWjBjc0Rha2hEcEFnVW0talVQMWlsTVM3TnoxR3ZuX3NtazlSdXlaQ3VJUy1PQW8tck9LOXBTTFZ6NXhWVkdvZmwtYVB2ZG1PT1Vnb3lxem9YdlNyZ1pPYThMZHR6aktXRjA2SmRwZ2NGNm9Zc3BRcllxWFU2Z25Paw?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxOR2ltNFF1Y3NVZHgtZUtJLUZwak5RSk8tNVQwTy11SlpuenZxdW9LZ2pNY0tXLU5XLUJtNjhpV3Aybk92ZUhoXzhOUDhES2lUd21ucTlGZUx3Y0RKMFE2UWRFNzRpcnVsOTR5cVFSSjZ0RzZIUmwtZzU0M25XcGRPZUpVUU4?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxQOWdRQWNoYml0TS1ld25tQjBWek1hSHFBWEVpbjBrRXpTSXlLdk04eENMSzJRX3ptS3FhN1hDbEJRcTZoLTJadkxRSUJGd2JVaHVTUkg5dGpUbXdoYl9jTHFjMXpISy16bW56ek04MHo3eGc2MVdJT2FZMTVsRDNiU3k1M01yZnpreUVQV2NnYkUxSmMza2V0RDFrSDY3UkFTSWhyNjZQa3o1WkJRZ1JtVzZyNlFPMGdrdGhtOU5Qaw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQVWdYTE5MMEZfV0JwUS1VdVltbG9UdEtnYjNORE1RREZaUVpmS3ZEZlo5YUxLcXJHZEF4NVBtQ0tHWjI3VzI1aUZCNF9rZVkzUmlBcDJtYVVuQ2UzcXJjRTZadjBkcFFkUjRPbU9IWkpVWWgzY1JTZDhlbmxvNFhZMzY2emo2bUx1dHhPMUpEMUc?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQMXE1YmlydUctNVlaRURhTUk3Y2MzX2RzZjB6LURteWJJSXBXWUNuaTZpSXhScnFjQ3QwTzFuNHpfZUtOQ203M2ViZFhURVRqQ1I3STR4QlBvUjhTN01GT2dDQ29RUG41emFVRy1SeGJNdHpacmlUS2M4ZGpiTFhZSGN0Wm53Zy1mQWJRMUtLd3lkQ1BhVkU4TW5XTmJfdUo1VXJ2MnpB?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQY25JWHl3OXBvdkZwckZJSVdtZFRXMEYxTTFCWjA0QjdlLU5UaEcwLUg0Z3RlS2tDRGJFNG05QW9WNFExTzVjQlFkaFd1ci1nbHd1N3pPNURlcVNpbk5SZUZVU0ZnNjZMZlBOT1I4UlBweEx3OS1nY1BQbnRYRW9sb1RnVExQRVBQd0NRNkRVdUw?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxOSFRNeDFrTG1NMnlDNWhUSnZEMWxPM2Q2Yy1RN1h3N3FOczZpT1IydDAzaVFSeS1hSVZyM1RiRWxaUjc4UjVyM0FjVVZuVkJ2OTRBZTI3bmhzczk2Q3NqTk1EajJKYWhFbzllWW1zNk1HbW5JNzgySVlUc3A2eTE4aVJCVnpwNkFXMkdNbF9hbzhvYV9oeEhQc2pDQVVmc3RqVGFGQ1VLZHpYalJpYTBCSkdLZTNScnFfUUdvNzJpQVZIdmF5cklXMXdBWHE?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOdmNOREJBbVphYkRITHdSNzVpNWZoc3BQMEMtMmg1YUxDd0JXM0VjZzhGR21lTl8tWlJPRnVUUDQ0b1UtbFdSakdsbDFjSFhNRURuNzNiU0UybVR2dGMwZUpCbE5oeGtvaEI0RmI3QUc0RDEza3JfVDh0WlVnRnNtQXdVdHBPeHNZcEhrRTF0MzFRMUI0TXR4VA?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxQRkRVQ2FXdE9XQzRnRjVrQVZWZWxqaVJnUElYcEtaUnk3eWhHLTJEcjdORE9GWE5Pb1BSaEoxS25nOGo2WkM5OS1Mbmsxdk5SYldBTDdoZUZHTG9DZ3JJRnhoRDFfcVVzN2Myb1B1NHJLamRBT1hTcENoSUNtVERSLWRTZnVZM3dOczdmVlBHemYxd2RZaHQ2Y2t2b3JSVDI0a0xhMUVrZnFTVnJoeFlianhBSEhUZDFFeVJhbHAzN2c3UGxCY0xZVTEtc1l0c1NQUVJ4UkFCZktUQQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPWTRGZENIaWNBQzRvWUtUUVcxcWN5WWJyUmdVTkI3RUNkMTJycGNERzRJOHQ3R0dUSUcyeHZsNGk2T3Y2d19xaU15TlVCTGpzdmo3aEFyV3llRDZJYi11ZUVOZFk4SjZkUzJhWUtXcVc5bGhyaTdpdEFYdkxIZTNKRmFZWDNraGswbUxQb3A4SXpHUHY0UW1uWFpR?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPeDlZdGpBdmFQcnF6U0hETGcyNkp2c2sxdElfc2lsNEVxanllVmZNMEJTRkJQeVVkU04yNUJaaVRJVzRvTGNoSVNoSjNSckkzRGVYOVBfRVdrZjhKbHAzUUttaDFwYm1fWUIwN0VzUjBZS2Nja2ZjM2ZPSEdRbjdkRWtBUEJHSTNkd2xHM090d2JwS2JGZUU5OEVPRW41WlQteGNB?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE9GVjB6eFpsTDNmQWlyYjk5Z2ptbHIyWlBIdndyZ3lrMnQ3SUFjZktqbUMxVTItamlsWFFramo5d0dWdGVPWWJITEdEcFV1ZmZ4M3NXajluajE4TkNkeUpxanpXQmtCeUx4dktoUENtS05CNHZTSVE?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNZ0R6S0laLXZqNWs5SFZXTlRIU0FfWVg1azNVMDU4a2ozTVFQaVRlU0ZGdmctYU5DRl9pXzFwNElpUEFpM3dxMmI3VXZDTWlaVUIyV3I1bmMtRE1nV1NhWWRvZnAzam9LS2pBNWZsN3JSeXIxRmZmTmliOFlLekJyT1hCbWIyQWtKcVhTeHZDakVkbmdFSGxKUVZmdWJhcWp2QTlQRWlXcEhRUQ?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNSnhib09wSTFINHh1aTdpbGt0YlZFNENzd3JTVGJUZW8wa2xWLTdJT1VUeEZBa0R3ZzZaRVR0eDZrQUpSbjRDZW9MQURXWmgtYmkyQ3ZfcGwwOUpBMk1tVkZKdUlwdlJyUDZkcGtIRG1VY1hETlVBMXR4MEM2aXMydjQ1eWhnb3VaOWpoMEdXWnBCNjJid0t0WjBTRGZYcUxUdG9KcUhyWGJKRnFtZmhONGhmYWp3REEza3hKYjNB?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxNaVVnc1ZpSWhNQjhUMTVDbW1JOHY0MGphZmRvU2l2Sk9kV2NkOU40MmxzRlEtRFUwZTRyZUhsdlFId19IMXV4bnp3a2hHRVM4RWhzeGFtUTFNbnI0dkc1ZzNqWHFIbzN5d1Q2cHpEUUNqNFBKZVBEZ2V3RExTN1dmdG1wWWJfWXBCVFk0S29tcw?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNOGpyOVVnNllaMjBiaEdyV01rZVhYajlZNHhfVm9HUHFnZExSVkdkVG9ncmREVmJBWE5hZVQ2V0dWS1B2ZlpITVZYZUY3TXRWcFFFY1Fub0Nrd2IzYWxtenZsLXozYVQ2UlpBeU5IWXZxbUQ0Y01tWmdiSkRJX05lYXNFaUVZZjdRR1J6aA?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNRnFPbU8yb29ENUlwOGtmX2Z2THJRTF9tSmRwWE9iODZ4SnFNOFZ6eDdyLUx2YnU1YXRkMlhnQ3oxZzVsdDFjdlhoN0NweTNMc0VkUTB2VnhMazZtV0NkTXp2QktpVmRMTWJFelExZmpEZGZEYlZLczhXV3l0THpkVUQtWDhXN0tBYU0zYU9fckpDRE1mUTFmUWc5Mm5TWnZfUmc?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQbl9Sdk5DenlJTFUxUU1fNXdQb2RRaDVWN3d2Z3B1YnlFRW9ZeWUtMGRPRVpGbUJkemNhaXFNVjJheW5TSUY1NVFXYk9yMzdlUTNrNEZvMlNBWnIxQVNVeGx5cEl3OGVHMlN4Y3ZkWWxqUVhZZmZOb2xsQ3lXUk4wbmhSSVZNVDB1S0JqRXR6R2ptU1JpTlJZ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
