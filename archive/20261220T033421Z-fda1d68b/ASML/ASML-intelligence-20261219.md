# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2026-12-19**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2026-12-19**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-20T03:34:43.415984+00:00**
- AI status: **Partial: 2 headlines remain unclassified and excluded from research conclusions**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 4, 'ai': 13, 'unknown': 2, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261218T035148Z-37b580cf/ASML** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 12 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 27.27%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1434.4301 |
| Return 1D (%) | 2.7382 |
| Return 1W (%) | 9.2391 |
| Return 1M (%) | 2.8066 |
| Return YTD (%) | 34.8982 |
| Return 1Y (%) | 39.2655 |
| Annualized volatility (%) | 50.6126 |
| Beta vs SPY | 2.1352 |
| Max drawdown (%) | -37.1547 |
| Sharpe (rf=0) | 0.9090 |
| Downside deviation (rf=0, %) | 33.8144 |
| Sortino (rf=0) | 1.3606 |
| Historical VaR 95% (1D, %) | 4.7703 |
| Historical ES 95% (1D, %) | 6.5918 |
| Correlation vs SPY | 0.6685 |
| Tracking error vs SPY (%) | 41.7176 |
| P/E (trailing) | 35.40 |
| P/B | 1231.67 |
| EV/EBITDA | 1886.08 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 22.41 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1466.7387 |
| Close vs MA50 (%) | -2.2028 |
| MA200 | 1587.9198 |
| Close vs MA200 (%) | -9.6661 |
| RSI (14, Wilder) | 55.7043 |
| MACD (12,26) | -29.2055 |
| MACD signal (9) | -50.5714 |
| MACD histogram | 21.3659 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1434.4301 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.7382 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 9.2391 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.8066 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 34.8982 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 39.2655 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 50.6126 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.8144 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.3606 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7703 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.5918 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6685 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 41.7176 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.1352 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.1547 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9090 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.4080 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 35.4005 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.7043 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 21.3659 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.2028 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -9.6661 -> Clearly below the moving-average trend level.

## TAILWINDS

### ASML Is at the Heart of the U.S.-China Chip War. Why the Stock Is a Winner Anyway.
- Summary: Despite geopolitical tensions, ASML remains a key player, supporting its stock as a resilient investment.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQVWdYTE5MMEZfV0JwUS1VdVltbG9UdEtnYjNORE1RREZaUVpmS3ZEZlo5YUxLcXJHZEF4NVBtQ0tHWjI3VzI1aUZCNF9rZVkzUmlBcDJtYVVuQ2UzcXJjRTZadjBkcFFkUjRPbU9IWkpVWWgzY1JTZDhlbmxvNFhZMzY2emo2bUx1dHhPMUpEMUc?oc=5>

### ASML (NasdaqGS:ASML) Stock Could Be 27% Overvalued After China Sales Curbs
- Summary: Analysts suggest ASML shares may be overvalued due to China sales restrictions, potentially prompting a price correction.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOYzZsOTBIbFpKT2ctMHkyaUhuQWJ4VVFjOUhUWjBjc0Rha2hEcEFnVW0talVQMWlsTVM3TnoxR3ZuX3NtazlSdXlaQ3VJUy1PQW8tck9LOXBTTFZ6NXhWVkdvZmwtYVB2ZG1PT1Vnb3lxem9YdlNyZ1pPYThMZHR6aktXRjA2SmRwZ2NGNm9Zc3BRcllxWFU2Z25Paw?oc=5>

### Is ASML Holding (NasdaqGS:ASML) Undervalued Or Is Its Premium Already Priced In?
- Summary: Investors debate whether ASML's premium reflects true value or is already embedded in the price.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQMXE1YmlydUctNVlaRURhTUk3Y2MzX2RzZjB6LURteWJJSXBXWUNuaTZpSXhScnFjQ3QwTzFuNHpfZUtOQ203M2ViZFhURVRqQ1I3STR4QlBvUjhTN01GT2dDQ29RUG41emFVRy1SeGJNdHpacmlUS2M4ZGpiTFhZSGN0Wm53Zy1mQWJRMUtLd3lkQ1BhVkU4TW5XTmJfdUo1VXJ2MnpB?oc=5>

### Too Late to Buy ASML Holding (ASML) After 5.0% Rally?
- Summary: Analysts question if buying ASML post-5% rally is still viable, considering recent price gains.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQY25JWHl3OXBvdkZwckZJSVdtZFRXMEYxTTFCWjA0QjdlLU5UaEcwLUg0Z3RlS2tDRGJFNG05QW9WNFExTzVjQlFkaFd1ci1nbHd1N3pPNURlcVNpbk5SZUZVU0ZnNjZMZlBOT1I4UlBweEx3OS1nY1BQbnRYRW9sb1RnVExQRVBQd0NRNkRVdUw?oc=5>

### ASML Holding N.V. : UBS remains its Buy rating
- Summary: UBS maintains a Buy rating for ASML, indicating positive analyst outlook.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNcEUyLUtLMnZWc0hTRzRTcUdOcktQa3p0NG8xc2lSVHA3ZVBVV1NmeWQ3LWE0ZUVCWjM4c2E1Y181Znh3OWw4N2tDZ1diTTAtVC1QOW9uNjJ5aEQ4WGJzSmw5M1dTSWxvb1p2ZlpTcGRaSEU1UFVYZjFGbHJzQUlidjlSSXlJdHYzcF92ZzlwYWFRcXBxOVNmZTFQQ3E?oc=5>

### ASML Holding N. V’s (ASML) Edge Lithography Monopoly Continues to Drive Growth
- Summary: ASML’s lithography monopoly fuels growth prospects.
- Date: 2026-12-17 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOWm4tSEdBME9sMEhCTEw2TlY3TDVXNW9BZU90SXN1dndSck9GdGlaZWFDa1dnQjZ3T1FvQk5mM2ZkM0JvYzJ1X1FVU3U1TG9LZTVfN1FhRnNIMHQxaGxXdm1vSnY3eUxTc1BJWDAxT3FpZEVjODhxbmNjcUJYcFR3UWdqV0hUNDRxbk1Kemppcw?oc=5>

## HEADWINDS

### ASML and Lam Research Stock Fall as Congress Moves to Curb Chip-Equipment Sales to China
- Summary: Congress action causes ASML stock decline.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxOSFRNeDFrTG1NMnlDNWhUSnZEMWxPM2Q2Yy1RN1h3N3FOczZpT1IydDAzaVFSeS1hSVZyM1RiRWxaUjc4UjVyM0FjVVZuVkJ2OTRBZTI3bmhzczk2Q3NqTk1EajJKYWhFbzllWW1zNk1HbW5JNzgySVlUc3A2eTE4aVJCVnpwNkFXMkdNbF9hbzhvYV9oeEhQc2pDQVVmc3RqVGFGQ1VLZHpYalJpYTBCSkdLZTNScnFfUUdvNzJpQVZIdmF5cklXMXdBWHE?oc=5>

## CATALYSTS

### ASML Holding (ENXTAM:ASML) Back In The Spotlight As Fair Value Debate Heats Up
- Summary: ASML Holding (ENXTAM:ASML) Back In The Spotlight As Fair Value Debate Heats Up
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPWTRGZENIaWNBQzRvWUtUUVcxcWN5WWJyUmdVTkI3RUNkMTJycGNERzRJOHQ3R0dUSUcyeHZsNGk2T3Y2d19xaU15TlVCTGpzdmo3aEFyV3llRDZJYi11ZUVOZFk4SjZkUzJhWUtXcVc5bGhyaTdpdEFYdkxIZTNKRmFZWDNraGswbUxQb3A4SXpHUHY0UW1uWFpR?oc=5>

### ASML Shed 30% of Its Value Over Half a Year: These professional Analysts Expect It to Double Quickly
- Summary: ASML Shed 30% of Its Value Over Half a Year: These professional Analysts Expect It to Double Quickly
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxQRkRVQ2FXdE9XQzRnRjVrQVZWZWxqaVJnUElYcEtaUnk3eWhHLTJEcjdORE9GWE5Pb1BSaEoxS25nOGo2WkM5OS1Mbmsxdk5SYldBTDdoZUZHTG9DZ3JJRnhoRDFfcVVzN2Myb1B1NHJLamRBT1hTcENoSUNtVERSLWRTZnVZM3dOczdmVlBHemYxd2RZaHQ2Y2t2b3JSVDI0a0xhMUVrZnFTVnJoeFlianhBSEhUZDFFeVJhbHAzN2c3UGxCY0xZVTEtc1l0c1NQUVJ4UkFCZktUQQ?oc=5>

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

### The Numbers Behind ASML’s Stock Price Rise Today
- Summary: ASML shares rose, highlighting positive market sentiment.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNOGpyOVVnNllaMjBiaEdyV01rZVhYajlZNHhfVm9HUHFnZExSVkdkVG9ncmREVmJBWE5hZVQ2V0dWS1B2ZlpITVZYZUY3TXRWcFFFY1Fub0Nrd2IzYWxtenZsLXozYVQ2UlpBeU5IWXZxbUQ0Y01tWmdiSkRJX05lYXNFaUVZZjdRR1J6aA?oc=5>

### Why ASML Holding Stock Popped Today
- Summary: ASML shares surged today.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQeTNFVDltdXJncmo2OERvU0hYajZ4cUJpdmlVUmZhVDgwSFRfSEVaYnFxcnEycHZZSXM5R3ZZZjhrdUVlem9XaVFucXlqYTJxQUxrd0RpczZJWkpyZ240dkhVV3BXRDI4dU1HNkxzZUZtbjA5cF9oRWktOFU5RzA1TFdPY1Z0QnBISnZaVTBFQVJaV3l0RFVYdmFR?oc=5>

### ASML Holding (ASML) Knows What It Will Ship in 2028. That Is Why It Does Not Need to Borrow
- Summary: ASML forecasts 2028 shipments, avoiding borrowing.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPckkzclNwYjdJSTREREJCOEg0OEViUE04OEdXTHBwRk9FVW5pU2dSQjZaalQ5cmNEWElRWlZfZUh3TnNNdEZkQW1nanRCblRhd0F1LXozUEZNSkZhZmJDeXBXSFl6RmN5aFlhYk9FaHRuVThaakFKTGY4TWhnTmZMUzh0WF9OM1RTOTB6T1hfQkE3LUR1WS1lTQ?oc=5>

### ASML Holding NV (0QB8): New Buy Recommendation for This Technology Giant
- Summary: Analyst issues new buy recommendation for ASML.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi6gFBVV95cUxOWGZWV0h0TE4xUk1ZcXhxZUdOZ0lwWmFKVFhpYTNUOUdFOUt2OE1mU2tDdGlmVkduLVJjYlFzSGxqV0NYRG00eWxkN0hJN2N2SGxYZmxOQ0tyMWl5VWlEQWpVVDJucmU5QzVwcXdvRXhYNXlCUWxIMTMxU0prYjlPZDJsRUJiVkQ4UjFkR0diQzE1YTdSaVl2azhuQUU5aGJaeDNKWktNTDA3aXVESXVFdTFLZTlWTVBtRHc5R1hlVy1WcmhpbkFQV3dZRWdxRW5iRUxKTkpidFF5NGZLNThHSEpiT2QwakQ2bXc?oc=5>

## RISKS

### Nvidia’s secret weapon, ASML, is suddenly in trouble
- Summary: ASML faces unexpected challenges.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQbl9Sdk5DenlJTFUxUU1fNXdQb2RRaDVWN3d2Z3B1YnlFRW9ZeWUtMGRPRVpGbUJkemNhaXFNVjJheW5TSUY1NVFXYk9yMzdlUTNrNEZvMlNBWnIxQVNVeGx5cEl3OGVHMlN4Y3ZkWWxqUVhZZmZOb2xsQ3lXUk4wbmhSSVZNVDB1S0JqRXR6R2ptU1JpTlJZ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ASML** | **35.40** | **1,231.67** | **1,886.08** | **55.20** | **552,854,749,184.00 USD** | **39.27** |
| AMAT | 25.87 | 9.93 | 21.51 | 53.10 | 258,382,495,744.00 USD | 30.15 |
| LRCX | 29.39 | 17.71 | 23.98 | 54.40 | 246,311,518,208.00 USD | 20.27 |
| KLAC | 37.92 | 30.53 | 30.45 | 28.90 | 199,118,733,312.00 USD | 25.67 |

Peers fetched as_of: 2026-12-19; ASML reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-19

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

- https://news.google.com/rss/articles/CBMikAFBVV95cUxQVWdYTE5MMEZfV0JwUS1VdVltbG9UdEtnYjNORE1RREZaUVpmS3ZEZlo5YUxLcXJHZEF4NVBtQ0tHWjI3VzI1aUZCNF9rZVkzUmlBcDJtYVVuQ2UzcXJjRTZadjBkcFFkUjRPbU9IWkpVWWgzY1JTZDhlbmxvNFhZMzY2emo2bUx1dHhPMUpEMUc?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOYzZsOTBIbFpKT2ctMHkyaUhuQWJ4VVFjOUhUWjBjc0Rha2hEcEFnVW0talVQMWlsTVM3TnoxR3ZuX3NtazlSdXlaQ3VJUy1PQW8tck9LOXBTTFZ6NXhWVkdvZmwtYVB2ZG1PT1Vnb3lxem9YdlNyZ1pPYThMZHR6aktXRjA2SmRwZ2NGNm9Zc3BRcllxWFU2Z25Paw?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQMXE1YmlydUctNVlaRURhTUk3Y2MzX2RzZjB6LURteWJJSXBXWUNuaTZpSXhScnFjQ3QwTzFuNHpfZUtOQ203M2ViZFhURVRqQ1I3STR4QlBvUjhTN01GT2dDQ29RUG41emFVRy1SeGJNdHpacmlUS2M4ZGpiTFhZSGN0Wm53Zy1mQWJRMUtLd3lkQ1BhVkU4TW5XTmJfdUo1VXJ2MnpB?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQY25JWHl3OXBvdkZwckZJSVdtZFRXMEYxTTFCWjA0QjdlLU5UaEcwLUg0Z3RlS2tDRGJFNG05QW9WNFExTzVjQlFkaFd1ci1nbHd1N3pPNURlcVNpbk5SZUZVU0ZnNjZMZlBOT1I4UlBweEx3OS1nY1BQbnRYRW9sb1RnVExQRVBQd0NRNkRVdUw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNcEUyLUtLMnZWc0hTRzRTcUdOcktQa3p0NG8xc2lSVHA3ZVBVV1NmeWQ3LWE0ZUVCWjM4c2E1Y181Znh3OWw4N2tDZ1diTTAtVC1QOW9uNjJ5aEQ4WGJzSmw5M1dTSWxvb1p2ZlpTcGRaSEU1UFVYZjFGbHJzQUlidjlSSXlJdHYzcF92ZzlwYWFRcXBxOVNmZTFQQ3E?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOWm4tSEdBME9sMEhCTEw2TlY3TDVXNW9BZU90SXN1dndSck9GdGlaZWFDa1dnQjZ3T1FvQk5mM2ZkM0JvYzJ1X1FVU3U1TG9LZTVfN1FhRnNIMHQxaGxXdm1vSnY3eUxTc1BJWDAxT3FpZEVjODhxbmNjcUJYcFR3UWdqV0hUNDRxbk1Kemppcw?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxOSFRNeDFrTG1NMnlDNWhUSnZEMWxPM2Q2Yy1RN1h3N3FOczZpT1IydDAzaVFSeS1hSVZyM1RiRWxaUjc4UjVyM0FjVVZuVkJ2OTRBZTI3bmhzczk2Q3NqTk1EajJKYWhFbzllWW1zNk1HbW5JNzgySVlUc3A2eTE4aVJCVnpwNkFXMkdNbF9hbzhvYV9oeEhQc2pDQVVmc3RqVGFGQ1VLZHpYalJpYTBCSkdLZTNScnFfUUdvNzJpQVZIdmF5cklXMXdBWHE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPWTRGZENIaWNBQzRvWUtUUVcxcWN5WWJyUmdVTkI3RUNkMTJycGNERzRJOHQ3R0dUSUcyeHZsNGk2T3Y2d19xaU15TlVCTGpzdmo3aEFyV3llRDZJYi11ZUVOZFk4SjZkUzJhWUtXcVc5bGhyaTdpdEFYdkxIZTNKRmFZWDNraGswbUxQb3A4SXpHUHY0UW1uWFpR?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxQRkRVQ2FXdE9XQzRnRjVrQVZWZWxqaVJnUElYcEtaUnk3eWhHLTJEcjdORE9GWE5Pb1BSaEoxS25nOGo2WkM5OS1Mbmsxdk5SYldBTDdoZUZHTG9DZ3JJRnhoRDFfcVVzN2Myb1B1NHJLamRBT1hTcENoSUNtVERSLWRTZnVZM3dOczdmVlBHemYxd2RZaHQ2Y2t2b3JSVDI0a0xhMUVrZnFTVnJoeFlianhBSEhUZDFFeVJhbHAzN2c3UGxCY0xZVTEtc1l0c1NQUVJ4UkFCZktUQQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPeDlZdGpBdmFQcnF6U0hETGcyNkp2c2sxdElfc2lsNEVxanllVmZNMEJTRkJQeVVkU04yNUJaaVRJVzRvTGNoSVNoSjNSckkzRGVYOVBfRVdrZjhKbHAzUUttaDFwYm1fWUIwN0VzUjBZS2Nja2ZjM2ZPSEdRbjdkRWtBUEJHSTNkd2xHM090d2JwS2JGZUU5OEVPRW41WlQteGNB?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE9GVjB6eFpsTDNmQWlyYjk5Z2ptbHIyWlBIdndyZ3lrMnQ3SUFjZktqbUMxVTItamlsWFFramo5d0dWdGVPWWJITEdEcFV1ZmZ4M3NXajluajE4TkNkeUpxanpXQmtCeUx4dktoUENtS05CNHZTSVE?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNZ0R6S0laLXZqNWs5SFZXTlRIU0FfWVg1azNVMDU4a2ozTVFQaVRlU0ZGdmctYU5DRl9pXzFwNElpUEFpM3dxMmI3VXZDTWlaVUIyV3I1bmMtRE1nV1NhWWRvZnAzam9LS2pBNWZsN3JSeXIxRmZmTmliOFlLekJyT1hCbWIyQWtKcVhTeHZDakVkbmdFSGxKUVZmdWJhcWp2QTlQRWlXcEhRUQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOQ3V1WE11WjcyaWNtbVI0V3ZKSTVVNFBqU2pTa0Vnc196bkZPd3RIRlV1S2Y2YjVCNTRHVnozMDJhZnFnelh3NHZXZldGYVd0b1VNM2hkTnA5SXJQWmRxLTM3U1Z0SDB3d29ZbGFKUXIycmtwbzFQWmNXbWxIcnRlSjFfWkd3eEs4MGl4MTNpbGVfOEwyRUJfVEw5aXdvNkk?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNOGpyOVVnNllaMjBiaEdyV01rZVhYajlZNHhfVm9HUHFnZExSVkdkVG9ncmREVmJBWE5hZVQ2V0dWS1B2ZlpITVZYZUY3TXRWcFFFY1Fub0Nrd2IzYWxtenZsLXozYVQ2UlpBeU5IWXZxbUQ0Y01tWmdiSkRJX05lYXNFaUVZZjdRR1J6aA?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQeTNFVDltdXJncmo2OERvU0hYajZ4cUJpdmlVUmZhVDgwSFRfSEVaYnFxcnEycHZZSXM5R3ZZZjhrdUVlem9XaVFucXlqYTJxQUxrd0RpczZJWkpyZ240dkhVV3BXRDI4dU1HNkxzZUZtbjA5cF9oRWktOFU5RzA1TFdPY1Z0QnBISnZaVTBFQVJaV3l0RFVYdmFR?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxOR2ltNFF1Y3NVZHgtZUtJLUZwak5RSk8tNVQwTy11SlpuenZxdW9LZ2pNY0tXLU5XLUJtNjhpV3Aybk92ZUhoXzhOUDhES2lUd21ucTlGZUx3Y0RKMFE2UWRFNzRpcnVsOTR5cVFSSjZ0RzZIUmwtZzU0M25XcGRPZUpVUU4?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPckkzclNwYjdJSTREREJCOEg0OEViUE04OEdXTHBwRk9FVW5pU2dSQjZaalQ5cmNEWElRWlZfZUh3TnNNdEZkQW1nanRCblRhd0F1LXozUEZNSkZhZmJDeXBXSFl6RmN5aFlhYk9FaHRuVThaakFKTGY4TWhnTmZMUzh0WF9OM1RTOTB6T1hfQkE3LUR1WS1lTQ?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxOWGZWV0h0TE4xUk1ZcXhxZUdOZ0lwWmFKVFhpYTNUOUdFOUt2OE1mU2tDdGlmVkduLVJjYlFzSGxqV0NYRG00eWxkN0hJN2N2SGxYZmxOQ0tyMWl5VWlEQWpVVDJucmU5QzVwcXdvRXhYNXlCUWxIMTMxU0prYjlPZDJsRUJiVkQ4UjFkR0diQzE1YTdSaVl2azhuQUU5aGJaeDNKWktNTDA3aXVESXVFdTFLZTlWTVBtRHc5R1hlVy1WcmhpbkFQV3dZRWdxRW5iRUxKTkpidFF5NGZLNThHSEpiT2QwakQ2bXc?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQbl9Sdk5DenlJTFUxUU1fNXdQb2RRaDVWN3d2Z3B1YnlFRW9ZeWUtMGRPRVpGbUJkemNhaXFNVjJheW5TSUY1NVFXYk9yMzdlUTNrNEZvMlNBWnIxQVNVeGx5cEl3OGVHMlN4Y3ZkWWxqUVhZZmZOb2xsQ3lXUk4wbmhSSVZNVDB1S0JqRXR6R2ptU1JpTlJZ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
