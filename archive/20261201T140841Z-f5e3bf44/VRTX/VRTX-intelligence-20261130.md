# VRTX Intelligence Report

- ticker: **VRTX**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/VRTX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/VRTX/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:40:04.252449+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 3, 'ai': 20, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/VRTX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 15 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 16.0%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 517.7300 |
| Return 1D (%) | -3.1502 |
| Return 1W (%) | -3.8642 |
| Return 1M (%) | -7.3629 |
| Return YTD (%) | 14.1984 |
| Return 1Y (%) | 19.3999 |
| Annualized volatility (%) | 30.8888 |
| Beta vs SPY | 0.4399 |
| Max drawdown (%) | -15.2113 |
| Sharpe (rf=0) | 0.7922 |
| Downside deviation (rf=0, %) | 19.1764 |
| Sortino (rf=0) | 1.2760 |
| Historical VaR 95% (1D, %) | 2.9474 |
| Historical ES 95% (1D, %) | 3.6624 |
| Correlation vs SPY | 0.2140 |
| Tracking error vs SPY (%) | 31.3251 |
| P/E (trailing) | 33.62 |
| P/B | 6.34 |
| EV/EBITDA | 25.77 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 26.23 |
| Gross margin (%) | 54.81 |
| Operating margin (%) | 37.79 |
| Return on equity (%) | 20.80 |
| Free cash flow yield (%) | 1.76 |
| MA50 | 525.6630 |
| Close vs MA50 (%) | -1.5091 |
| MA200 | 486.7805 |
| Close vs MA200 (%) | 6.3580 |
| RSI (14, Wilder) | 43.7817 |
| MACD (12,26) | 2.4002 |
| MACD signal (9) | 4.1606 |
| MACD histogram | -1.7604 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'VRTX': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 517.7300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -3.1502 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.8642 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.3629 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 14.1984 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 19.3999 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 30.8888 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.1764 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2760 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9474 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6624 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2140 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.3251 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4399 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.2113 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7922 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.2314 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.8090 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7920 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 20.8020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.7649 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 33.6200 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 43.7817 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.7604 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.5091 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.3580 -> Clearly above the moving-average trend level.

## TAILWINDS

### Vertex Pharmaceuticals Inc Stock (VRTX) Moved Up by 4.43% on Nov 24: Facts Behind the Movement
- Summary: Vertex Pharmaceuticals Inc Stock (VRTX) Moved Up by 4.43% on Nov 24: Facts Behind the Movement
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPMjdZYjNsbWhQU2JCdlBFdG9Mb3VmcFplcDUyUTIxNUN6UVV0YnN5VTd5M3RsZGYyWERRMl9iY3N2T3RQZkFXNHhCbE1kTHE1cUZ0S0h6d0N3S1NUdUFFOHZ4QjBPb3g3VXFXUzVOUTBLa0JVZ2VfWkJuX2VGVndHUWZPMjh3OXAzTmUw?oc=5>

### Vertex Analysis - Is VRTX Going Lower? - Vertex Pharmaceuticals (NASDAQ:VRTX)
- Summary: Analyst review questions future upside, suggesting potential downside risk.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPU04yckdPMkExWG5ZOHRrY2dDQnpibHNLZlkyc2RoV19VampLZDFHSWNwWVIwVzR4b2JyMV9pN1pHZDZCeUZZVXdEVTcyb1RTWTFKSDZjalFMVE5HRDhEaXEtY2FKSVRGNUtFb3FRTzQ0YzUycld1b0pyUGNLNl90Z190UG5iQ19Sd0NUYnFuV3l0X2NzWlFCSVc2M0dkSzU5NlNKOXU5OHFadW1MQzBlWmJwSVlDXzdDN1BCaVlR?oc=5>

### Vertex Pharmaceuticals Up 22% in 6 Months: How to Play the Stock?
- Summary: Stock surged 22% over six months, attracting investor interest.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNc3VWTGxCOU9la2dsSHZJVzk1WTlDNzhuc25YdGRSRFpFLTBnaVhtdjZnaVJzRFBiQTRlWFBGSmpKdUJkNi1hUThXdHo3alk1cmVVZG81cjBNLTRtVjBqdU5ULXhSV0hRREl5TE03eWFwdlJyUWdYVEN1cnhFVklQWEpQWUptNnktWFNRbTljXzdKenFYSGkzaTJQU0lvNld3dXVJNTFRcXpvRmszQWhlUWR0VXlEdVVNSUE?oc=5>

### Vertex Pharmaceuticals Incorporated (VRTX) CF Dominance and Pipeline Strengthen Investment Outlook
- Summary: Strong cash flow and pipeline boost outlook for the company.
- Date: 2026-11-26 | Impact: medium | Horizon: medium | Confidence: 0.88
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQZGFMeFZzY0t2YUVwN3FIdTMwQ1NEbGFzLVR3aDJqX0h0ZUYxUVFTQUZ4R1pIdEZwTlhXTHlmdnQwNzFGSWFvNVJrQlpHWE43VUFhMGRmQndDT1U0QUhOWXpJVThNOS1zbTZ1cDlmOWp6VDRUQklxcm12QXduel9mX3JBVndMOS01dnBhN2Y0aTRieVQ2empaSUZLcUJoSWdlWUFSMUY3bw?oc=5>

## HEADWINDS

### Vertex Pharmaceuticals Inc Stock (VRTX) Moved Down by 7.74% on Nov 27: What Investors Need To Know
- Summary: Vertex Pharmaceuticals Inc Stock (VRTX) Moved Down by 7.74% on Nov 27: What Investors Need To Know
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeFY0Sk9DQm94bXVMVFpCWTc5clBRdGRoQjRHUGFMQU42d3dXc1BMblBYdFhfQW84OFBlbmxRa2otcEdvQnE1a2xkX2pma0J3Wjg0YmxITkRMQ1B0UFFZMU1DVnhZazZIMG83dVk5OUpUblotd3h5WHhDUV8zcjRVbHdOQm9JMUROV3RF?oc=5>

### VRTX Stock Continues To Slide On FDA Review Delay For Kidney Drug: Canaccord Terms It ‘Incrementally Negative’
- Summary: VRTX Stock Continues To Slide On FDA Review Delay For Kidney Drug: Canaccord Terms It ‘Incrementally Negative’
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAJBVV95cUxOUHIxRDBOeF9MS1JWanhzVFoxdVY0MGFjOFRQNm9PVkZUOWxfUExHOFhKQ0tKeE1meGxJeVdiR1U1OW1pWk5UbVBFUlEtMDFoZlhKd2Z2cnFVME9GWm9obUdhb0NxcUozaU13dkt3c0RUQm9VMnNORmdKTGRrM3ZTV2Q3NUZkMmQ1TkZXckhEbldCaktlZkpVdWlQYm5QNm1fbHRFNWxCZUtFdmVBc2M0dmo4MDFocjYwMWxnUmJPYzZuMldVWWxxS0o2SW9BR1ZTOWVxbjhtQ2w5WHcyNGxoWnllNzB5MkxFZXJNT3JhZ1lYUk5iLUFBeDMwMmEyMVNY?oc=5>

### Vertex Pharmaceuticals Plunges On FDA Delay. It Could Have Been Worse.
- Summary: FDA delay pushes Vertex stock down, signaling regulatory setback.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNbzd3TU9HQ2I0NVJ0WFVyRHp1b3V2SE91SGp3QlNFWFUxWS1EWXY2UFJJUXR3R2lkTUxaejVkV09zS1RETDdyNHZvdTk5WDhfSXlhOEpCMjNaNXd3STV4Z0dQcXVESTJhck1rS0dzeG5IemxCdmNvbUhkMzR1Q1RzZ1BmNXlkWi1ibjAw?oc=5>

### What Does Vertex Pharmaceuticals (VRTX) PDUFA Extension Mean For Povetacicept In IgA Nephropathy?
- Summary: FDA extends review period for povetacicept, delaying potential approval.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQZHhlWTZ0N0ZEX2tUTjM5UHdKNmR4dVVZYVJFbDMtRmJvSkh5MVVKR1JrcTBicl9KVEF3bUNsVGJ0LS1uS0dkUFJKUzg1TnljdlN2UmdMWmZXX21NQnh5RUtRckRFb0REdmY3bW1aOTBSQnFocVBobEp5T0ZuWURKT2dTcGU0OHZpczdweHdXZGdES3FWeHFseEhzTnlTa3Ra?oc=5>

### Vertex falls on “disappointing” FDA delay on kidney drug review; Vera rises
- Summary: FDA delay on kidney drug leads Vertex shares to decline.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPM3dicmZ0cVd3UzR0a0ZJTnRoX1pEUGFCQ3RmX0JpcWtuZ2lSbGdJRjlFQ1JsTUJ6aHE0V1JJR0NNSW45LV9OZjV0STJ0RmNFWGNrR0o3X0NxS2o2SDhzdW83RHZQUzBUY1MtU2VDVVVSUDlTbG03RTN5S2lCdHE2M0lzREZVdw?oc=5>

### U.S. Stock Market Movements | FDA Extends Review Period for Kidney Disease Drug, Vertex Pharmaceuticals (VRTX.US) Opens More Than 10% Lower
- Summary: Regulatory delay for kidney drug pushes Vertex shares down 10% at open.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQZjhKcFF3MGwyWURJcUxxaW5YQmdPWDdiZUQxNnEyUXhZM3RwMXdmTkdrNGFPdlFDOGhVdncyUHcxN3h2X3MxajBYempwM2pPU0lqS1UyZHhrZEo5OE9uYU8xd1pnOUlFcTRkbjdHbG5fZWRoNG8xbmk0YmRqTXpGY3NOT0J5c1dOZ0RaNDh2UUR0THdOSmJjQ1FqMmxkbDRZS0FDRTg1UzJ2dw?oc=5>

### Vertex Stock Dips After FDA Delays PDUFA to 2027
- Summary: Vertex shares drop as FDA pushes drug review to 2027.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPd3F4bWlPOC01ZkpoT2RaamFxM2pxYmlpNlFUX0JIYmJMcWJkT1dwVUxYMG9XS1pGUEM0Tnk4Q29rZGoxc3hZMjRTcnBld1FJbDEyVG5jdEhBOXJwTm5wU3dRdDlhQ2o1VWpZSm9ITEtERmFZeE1ORHptZm4zNlc3ZWRrVzJ1dHp4c1dHdDVQWTQ3eVVwVGRnSV9GOFhNVkxIZlFqcmUzeXVKYUN6N0E?oc=5>

### Vertex Stock Drops After Hours on FDA PDUFA Delay - Vertex Pharmaceuticals (NASDAQ:VRTX)
- Summary: FDA PDUFA delay causes after-hours stock drop.
- Date: 2026-11-25 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQd19CWE90RHNQVkxkNUdRZFpaZlg5NWpucHhfS0hlSmxkY1RvYVZ0TVd0MGNXWmw2X0tZVWczdjd4Q3BJcTdaZ1FJc0FMT0k3WnRhUjBBV01PbmliQ3hTM3pvek9KSThOczY3TFpwQ1FSVGRKTFRrZHFIeWRjSERFX0dGMXRxbWxfOHN6U2xSbVk5OXVkM0xxZ3o0Nm5rY2lUUEk0bExsMnhwSXFPQ3NWSEpDYUxCVVdhVXc?oc=5>

### Vertex Pharmaceuticals (VRTX) Gets Up To Three More Months For FDA Povetacicept Review
- Summary: Additional three-month extension for povetacicept review prolongs uncertainty.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxPT1l4RTdNd3YwRjlGeXhtd1VWUkdjSW5NN0NXb1B6QVp4dkpxdmw3Y0RneXdxdVRadk1fNHN0NU9Sa2kxak1CaVFPZjhzclZydUh6VmctUTFvUnFxZ08tcEY0QU42dVRLcjNIbFVGbjgzRUNqRkdTMVhuZDA3SXZ2WDhab1BxQkt3TmNNWEhrSDA2T2UwakF1U2MybEpJcGlSZnM1d1h6b2VpNXZHWXBoWmE5R0FvaWk0aU1rVjNoWUVTeEpWajd2OU5Ja3k0UFhsQWtOajR1TkJGUkk0cDJZTGVoVFF3dnl6VWM3dtIB8gFBVV95cUxOZzZHRE9pcFM3b09yZEVGQ2dudUF6NXY2SUVCUGJTeE56bUU4cTNVS3MyU3E2UFlyQnotTUlhSGdLZml0QXl3ZXp6ZEVfelhyUGVKWmJQQXUtTGlzREMwNU1MSDJURHhPUmpvdFQtNFpxY3dSc09UZ01VdWs5UG1IQncwVjlpd0I0NnFlczhZejBTSWdFTXdDTHVGby00YkVEMlFvYm5kOTNGc1Q4dEcxdUpLcmFCNVFYX2VlcDZRbXdOanFsX1d2YTc3dldRTXR3c2F0MzAyLTZKOEhOMGljU1pZZlg0ZVRyNDdhRXIwZlVRZw?oc=5>

### Vertex Announces Extension of PDUFA Target Action Date by up to...
- Summary: Vertex extends PDUFA target action date, delaying approval.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNYzVITm1kd3RhNDc3TmtpMFhUWkdfOTVndkdhRS1Mb041NDlRR280dUp0a2s0Q3o4cGN5dWp1ZnFpQWJCbm5GMGdOejNhRWdMa2RsLTd5YWRLWG83VE9xYzBvaDFhN1FMbk5ibVdaQndVa1hiZWFsR3NWZ3VNSjY0LURZQ2JVNzVLWDFQYUtyeWpBdDZ0ZFNQVy1SZEZ4bldWYkp5bFpR?oc=5>

## CATALYSTS

### Vertex Pharmaceuticals Rises as Investors Position for Key FDA Decision
- Summary: Investors anticipate FDA decision, driving stock up.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPNTV3RlVEOEpYSUVEcUFXZE9NZXVTRjVmZFBGTjVRajdrLUZvVndpcUxldHVHM2hiaF9EZ1VDdURyVTdsa0wwS3hQUjFJd3FaeHJCTWttMFJJZ1J6UmV6cFFUM1FWVEJYb2Y3M2tEaE9aZDJiN1h0NTZ4Q21WT3pTa3JmRUlLQmVUSFRTSjVMZ0stOXAySHdFVWhWbFAxYzNrMmhhQVo4SQ?oc=5>

### On the day she exercised options, Joy Liu sold 7,044 Vertex (VRTX) shares under a trading plan.
- Summary: Joy Liu exercised options and sold 7,044 VRTX shares under a trading plan.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxONi1saTMzUEo5d3puOW5ESU1McDNyY29ZWjU3T2pFWjNVUVZmYnNPYUZPdmV1aUNFU3B6ODFZZnIzaTB2SnBnaW9jaTJHaU9Ub1VsR2JwSEdkWUhEY2JSbGV2bkcxaVdGX2lOYTVvSGNGOXFnNk1oQXQ3SUppN0xrWjBHem02OWJvemIxeGtZLS1GYVlVTHM2NF9wVVpTUmlkcUZWZV9kd1Fic3hhSXhjQzYwSXJ0OEV0a0djYlhBZi0?oc=5>

### Vertex Pharmaceuticals: Good Growth Potential, But Valuation Calls For Holding
- Summary: Analysis highlights growth prospects but cautions on valuation, suggesting a hold recommendation.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxPY3ZlWTloMG1md2V5Wm1mLTluUkRuT3FocW9tU21zNUV5bXZ3NmN4U1AyazJQVi1XQ29KZzZldXg3OFN4bjlQMTlNN3ctUEFfaHlEZHl0NW9QaXBhb3pyMTRERkVUc2FhZkp1bkNURm9Za1BfaE5oYWh4QlJrLWdjZ0N4ODdkMWFLRFdpZ1VrRzFWcHpYWDU2SUN4d3BOSHF2SHppWGFRMmFsZjgzNzdocWxQSFVYTTAx?oc=5>

### How Is Vertex Pharmaceuticals (NASDAQ:VRTX) Diversifying Beyond Cystic Fibrosis?
- Summary: Vertex explores new therapeutic areas beyond cystic fibrosis, aiming to broaden its product portfolio and revenue streams.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNT25McGtiYTBUaS1fOENTT3czYmZ1bkdONGx6LS1aT0dUNjZuV2JnX01sUUx1NlgwUUJzQjJFZmowZm10bE9KN1RSb05wOWpmUVlCMG9iZnNJeWJQYzBqdm5UMldWZTltYTgtZkMzdzdxNUUzU1VtMGdLMmN3T2kzc054a04zSUpybVJSWmlONUpNN1RFZFJIeG9QLUdIRmNvdDdnd2J1QTlCQi1ZMldzTkZ3LWVpZnlzOFc0X1hnVQ?oc=5>

## RISKS

### Vertex Faces FDA Delay for Povetacicept, Analyst Sees Likely Approval
- Summary: FDA delay on Vertex's povetacicept approval may postpone revenue, affecting short-term outlook.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxNQlBuXzlzNUZ2UFVJQTZzdXMydTA3OW8yckVMNHVzaVVkc2M4RnJzU3RXWTVWdU1qb0xfbEduUHdOQmpjUkZTXzJUVnVLWlRTaGs3akZUVXJ2VTYtaUk5RzllVWhINUlHWkhwUlg5cjN0ZHR1TmhZZ20wR19hSFRCWFFmelFieHRISDVYdkxUM0oyRE1OZ3hhNURPVG9iSnYxQThkQzREbEJoUWpVNlVLQ1NPYWV3bjlRcGc2REZMWEFFX3VkV05sT3RheUpScUtHZGo4bVEtOVdOLTlh?oc=5>

### VRTX Down as FDA Extends Review Timeline for Povetacicept BLA
- Summary: FDA review extension delays product launch, increasing risk.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNOUNqVFZuZ1ptX3NGT1NHNXctTHlaUHdVUDkzUTJqZ2VadnlLTm5ocGNrTnJ3TXJfS3Y5RTRRSXpleHI2Tlg4dUJhVi04MWZZZXhEd1ZMSXotNnRhSG5HX0l5Y3J0NmhOV3FDamw5eDNSZDEwcFBLM3hzTG1qU0JkU1UzRkdKVWl3ZWtlNEtqdFdhVXRTbk9ZMHRRZ2xjZGhNcVpMcmdRb3VJcU9kYXVpQ2JrdUdOUEEx?oc=5>

### Vertex Pharmaceuticals faces FDA review delay f...
- Summary: Partial FDA review delay for Vertex's povetacicept could delay product launch.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPb1JZZkNmcGZ3NjR1bmNrT3J1UFU1RmhKb3lYSm5mNFV0Q2RQQTU2VGFpVEVpTnFBV2VtZ29ZMnZTT1FReHUyQV81VnBsb0U2WGxHY2tUVUR3MWs0ZGtrS3FwVDBKWllIcGNMTk11RlFPNzRfcXltRDNXVDBqVjlLYzN1NnZGcHZOdDZLeW8tNWgtZk9F?oc=5>

### FDA delays decision on Vertex's povetacicept, e...
- Summary: FDA decision delay on Vertex's povetacicept may impact near-term earnings.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOTXQ2RDdYbzRZZm1NZTNxc0RyTS1KT04wSGEzOXhXOHNJamtEc1hiZkdlZ0U1NmJqazZRVm9oZzdPbmtoTzA1S3duRllCYkxCU1ROWDloNmRsZVRFMEU2WjhIZUFoUDFXYk9WLXRtNWxWSGpXY0d4dnFLQ3AxQ3hJeGdWSWVLazhLRVo0R2ZnVkF3b1Fwb1E?oc=5>

### Vertex's Next Big Drug Approval Just Got Pushed Back — Should Investors Worry?
- Summary: Vertex delays approval of a major drug, raising concerns about future revenue and market position.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQeUN1Q3JTemJHTUQxbVJxbC1lWXZaejNleXBTTGFJbFNReDZJNTk1VjJ0TFlKdjNqZGV5MzVsMlgwclZfRzBKYUg1aURXZl9mdXozNG9KVGVBYjE5RHc2RUpLTFRIbjhyUXYzeFU3a090VmdNWFZrdi1Kc3BxRms5SERFZk10NUVSeTRfdXBjaFYzNjdQSlE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **VRTX** | **33.62** | **6.34** | **25.77** | **11.80** | **132,462,034,944.00 USD** | **19.40** |
| REGN | 21.72 | 2.94 | 16.06 | 36.30 | 101,657,755,648.00 USD | 24.89 |
| BIIB | 113.19 | 2.04 | 13.65 | 10.60 | 38,649,073,664.00 USD | 43.28 |
| AMGN | 27.43 | 17.83 | 16.63 | 8.50 | 255,937,675,264.00 USD | 38.60 |

Peers fetched as_of: 2026-11-30; VRTX reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-02-11 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 640,799,000.00 USD; period 2018-01-01/2018-03-31; fiscal year/reporting period 2018/Q1
- Net income (latest available single quarter): 653,600,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/875320/000087532026000291/vrtx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPMjdZYjNsbWhQU2JCdlBFdG9Mb3VmcFplcDUyUTIxNUN6UVV0YnN5VTd5M3RsZGYyWERRMl9iY3N2T3RQZkFXNHhCbE1kTHE1cUZ0S0h6d0N3S1NUdUFFOHZ4QjBPb3g3VXFXUzVOUTBLa0JVZ2VfWkJuX2VGVndHUWZPMjh3OXAzTmUw?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPU04yckdPMkExWG5ZOHRrY2dDQnpibHNLZlkyc2RoV19VampLZDFHSWNwWVIwVzR4b2JyMV9pN1pHZDZCeUZZVXdEVTcyb1RTWTFKSDZjalFMVE5HRDhEaXEtY2FKSVRGNUtFb3FRTzQ0YzUycld1b0pyUGNLNl90Z190UG5iQ19Sd0NUYnFuV3l0X2NzWlFCSVc2M0dkSzU5NlNKOXU5OHFadW1MQzBlWmJwSVlDXzdDN1BCaVlR?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNc3VWTGxCOU9la2dsSHZJVzk1WTlDNzhuc25YdGRSRFpFLTBnaVhtdjZnaVJzRFBiQTRlWFBGSmpKdUJkNi1hUThXdHo3alk1cmVVZG81cjBNLTRtVjBqdU5ULXhSV0hRREl5TE03eWFwdlJyUWdYVEN1cnhFVklQWEpQWUptNnktWFNRbTljXzdKenFYSGkzaTJQU0lvNld3dXVJNTFRcXpvRmszQWhlUWR0VXlEdVVNSUE?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQZGFMeFZzY0t2YUVwN3FIdTMwQ1NEbGFzLVR3aDJqX0h0ZUYxUVFTQUZ4R1pIdEZwTlhXTHlmdnQwNzFGSWFvNVJrQlpHWE43VUFhMGRmQndDT1U0QUhOWXpJVThNOS1zbTZ1cDlmOWp6VDRUQklxcm12QXduel9mX3JBVndMOS01dnBhN2Y0aTRieVQ2empaSUZLcUJoSWdlWUFSMUY3bw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeFY0Sk9DQm94bXVMVFpCWTc5clBRdGRoQjRHUGFMQU42d3dXc1BMblBYdFhfQW84OFBlbmxRa2otcEdvQnE1a2xkX2pma0J3Wjg0YmxITkRMQ1B0UFFZMU1DVnhZazZIMG83dVk5OUpUblotd3h5WHhDUV8zcjRVbHdOQm9JMUROV3RF?oc=5
- https://news.google.com/rss/articles/CBMigAJBVV95cUxOUHIxRDBOeF9MS1JWanhzVFoxdVY0MGFjOFRQNm9PVkZUOWxfUExHOFhKQ0tKeE1meGxJeVdiR1U1OW1pWk5UbVBFUlEtMDFoZlhKd2Z2cnFVME9GWm9obUdhb0NxcUozaU13dkt3c0RUQm9VMnNORmdKTGRrM3ZTV2Q3NUZkMmQ1TkZXckhEbldCaktlZkpVdWlQYm5QNm1fbHRFNWxCZUtFdmVBc2M0dmo4MDFocjYwMWxnUmJPYzZuMldVWWxxS0o2SW9BR1ZTOWVxbjhtQ2w5WHcyNGxoWnllNzB5MkxFZXJNT3JhZ1lYUk5iLUFBeDMwMmEyMVNY?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNbzd3TU9HQ2I0NVJ0WFVyRHp1b3V2SE91SGp3QlNFWFUxWS1EWXY2UFJJUXR3R2lkTUxaejVkV09zS1RETDdyNHZvdTk5WDhfSXlhOEpCMjNaNXd3STV4Z0dQcXVESTJhck1rS0dzeG5IemxCdmNvbUhkMzR1Q1RzZ1BmNXlkWi1ibjAw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQZHhlWTZ0N0ZEX2tUTjM5UHdKNmR4dVVZYVJFbDMtRmJvSkh5MVVKR1JrcTBicl9KVEF3bUNsVGJ0LS1uS0dkUFJKUzg1TnljdlN2UmdMWmZXX21NQnh5RUtRckRFb0REdmY3bW1aOTBSQnFocVBobEp5T0ZuWURKT2dTcGU0OHZpczdweHdXZGdES3FWeHFseEhzTnlTa3Ra?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPM3dicmZ0cVd3UzR0a0ZJTnRoX1pEUGFCQ3RmX0JpcWtuZ2lSbGdJRjlFQ1JsTUJ6aHE0V1JJR0NNSW45LV9OZjV0STJ0RmNFWGNrR0o3X0NxS2o2SDhzdW83RHZQUzBUY1MtU2VDVVVSUDlTbG03RTN5S2lCdHE2M0lzREZVdw?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQZjhKcFF3MGwyWURJcUxxaW5YQmdPWDdiZUQxNnEyUXhZM3RwMXdmTkdrNGFPdlFDOGhVdncyUHcxN3h2X3MxajBYempwM2pPU0lqS1UyZHhrZEo5OE9uYU8xd1pnOUlFcTRkbjdHbG5fZWRoNG8xbmk0YmRqTXpGY3NOT0J5c1dOZ0RaNDh2UUR0THdOSmJjQ1FqMmxkbDRZS0FDRTg1UzJ2dw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPd3F4bWlPOC01ZkpoT2RaamFxM2pxYmlpNlFUX0JIYmJMcWJkT1dwVUxYMG9XS1pGUEM0Tnk4Q29rZGoxc3hZMjRTcnBld1FJbDEyVG5jdEhBOXJwTm5wU3dRdDlhQ2o1VWpZSm9ITEtERmFZeE1ORHptZm4zNlc3ZWRrVzJ1dHp4c1dHdDVQWTQ3eVVwVGRnSV9GOFhNVkxIZlFqcmUzeXVKYUN6N0E?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQd19CWE90RHNQVkxkNUdRZFpaZlg5NWpucHhfS0hlSmxkY1RvYVZ0TVd0MGNXWmw2X0tZVWczdjd4Q3BJcTdaZ1FJc0FMT0k3WnRhUjBBV01PbmliQ3hTM3pvek9KSThOczY3TFpwQ1FSVGRKTFRrZHFIeWRjSERFX0dGMXRxbWxfOHN6U2xSbVk5OXVkM0xxZ3o0Nm5rY2lUUEk0bExsMnhwSXFPQ3NWSEpDYUxCVVdhVXc?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxPT1l4RTdNd3YwRjlGeXhtd1VWUkdjSW5NN0NXb1B6QVp4dkpxdmw3Y0RneXdxdVRadk1fNHN0NU9Sa2kxak1CaVFPZjhzclZydUh6VmctUTFvUnFxZ08tcEY0QU42dVRLcjNIbFVGbjgzRUNqRkdTMVhuZDA3SXZ2WDhab1BxQkt3TmNNWEhrSDA2T2UwakF1U2MybEpJcGlSZnM1d1h6b2VpNXZHWXBoWmE5R0FvaWk0aU1rVjNoWUVTeEpWajd2OU5Ja3k0UFhsQWtOajR1TkJGUkk0cDJZTGVoVFF3dnl6VWM3dtIB8gFBVV95cUxOZzZHRE9pcFM3b09yZEVGQ2dudUF6NXY2SUVCUGJTeE56bUU4cTNVS3MyU3E2UFlyQnotTUlhSGdLZml0QXl3ZXp6ZEVfelhyUGVKWmJQQXUtTGlzREMwNU1MSDJURHhPUmpvdFQtNFpxY3dSc09UZ01VdWs5UG1IQncwVjlpd0I0NnFlczhZejBTSWdFTXdDTHVGby00YkVEMlFvYm5kOTNGc1Q4dEcxdUpLcmFCNVFYX2VlcDZRbXdOanFsX1d2YTc3dldRTXR3c2F0MzAyLTZKOEhOMGljU1pZZlg0ZVRyNDdhRXIwZlVRZw?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNYzVITm1kd3RhNDc3TmtpMFhUWkdfOTVndkdhRS1Mb041NDlRR280dUp0a2s0Q3o4cGN5dWp1ZnFpQWJCbm5GMGdOejNhRWdMa2RsLTd5YWRLWG83VE9xYzBvaDFhN1FMbk5ibVdaQndVa1hiZWFsR3NWZ3VNSjY0LURZQ2JVNzVLWDFQYUtyeWpBdDZ0ZFNQVy1SZEZ4bldWYkp5bFpR?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPNTV3RlVEOEpYSUVEcUFXZE9NZXVTRjVmZFBGTjVRajdrLUZvVndpcUxldHVHM2hiaF9EZ1VDdURyVTdsa0wwS3hQUjFJd3FaeHJCTWttMFJJZ1J6UmV6cFFUM1FWVEJYb2Y3M2tEaE9aZDJiN1h0NTZ4Q21WT3pTa3JmRUlLQmVUSFRTSjVMZ0stOXAySHdFVWhWbFAxYzNrMmhhQVo4SQ?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxONi1saTMzUEo5d3puOW5ESU1McDNyY29ZWjU3T2pFWjNVUVZmYnNPYUZPdmV1aUNFU3B6ODFZZnIzaTB2SnBnaW9jaTJHaU9Ub1VsR2JwSEdkWUhEY2JSbGV2bkcxaVdGX2lOYTVvSGNGOXFnNk1oQXQ3SUppN0xrWjBHem02OWJvemIxeGtZLS1GYVlVTHM2NF9wVVpTUmlkcUZWZV9kd1Fic3hhSXhjQzYwSXJ0OEV0a0djYlhBZi0?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxPY3ZlWTloMG1md2V5Wm1mLTluUkRuT3FocW9tU21zNUV5bXZ3NmN4U1AyazJQVi1XQ29KZzZldXg3OFN4bjlQMTlNN3ctUEFfaHlEZHl0NW9QaXBhb3pyMTRERkVUc2FhZkp1bkNURm9Za1BfaE5oYWh4QlJrLWdjZ0N4ODdkMWFLRFdpZ1VrRzFWcHpYWDU2SUN4d3BOSHF2SHppWGFRMmFsZjgzNzdocWxQSFVYTTAx?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNT25McGtiYTBUaS1fOENTT3czYmZ1bkdONGx6LS1aT0dUNjZuV2JnX01sUUx1NlgwUUJzQjJFZmowZm10bE9KN1RSb05wOWpmUVlCMG9iZnNJeWJQYzBqdm5UMldWZTltYTgtZkMzdzdxNUUzU1VtMGdLMmN3T2kzc054a04zSUpybVJSWmlONUpNN1RFZFJIeG9QLUdIRmNvdDdnd2J1QTlCQi1ZMldzTkZ3LWVpZnlzOFc0X1hnVQ?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxNQlBuXzlzNUZ2UFVJQTZzdXMydTA3OW8yckVMNHVzaVVkc2M4RnJzU3RXWTVWdU1qb0xfbEduUHdOQmpjUkZTXzJUVnVLWlRTaGs3akZUVXJ2VTYtaUk5RzllVWhINUlHWkhwUlg5cjN0ZHR1TmhZZ20wR19hSFRCWFFmelFieHRISDVYdkxUM0oyRE1OZ3hhNURPVG9iSnYxQThkQzREbEJoUWpVNlVLQ1NPYWV3bjlRcGc2REZMWEFFX3VkV05sT3RheUpScUtHZGo4bVEtOVdOLTlh?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNOUNqVFZuZ1ptX3NGT1NHNXctTHlaUHdVUDkzUTJqZ2VadnlLTm5ocGNrTnJ3TXJfS3Y5RTRRSXpleHI2Tlg4dUJhVi04MWZZZXhEd1ZMSXotNnRhSG5HX0l5Y3J0NmhOV3FDamw5eDNSZDEwcFBLM3hzTG1qU0JkU1UzRkdKVWl3ZWtlNEtqdFdhVXRTbk9ZMHRRZ2xjZGhNcVpMcmdRb3VJcU9kYXVpQ2JrdUdOUEEx?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPb1JZZkNmcGZ3NjR1bmNrT3J1UFU1RmhKb3lYSm5mNFV0Q2RQQTU2VGFpVEVpTnFBV2VtZ29ZMnZTT1FReHUyQV81VnBsb0U2WGxHY2tUVUR3MWs0ZGtrS3FwVDBKWllIcGNMTk11RlFPNzRfcXltRDNXVDBqVjlLYzN1NnZGcHZOdDZLeW8tNWgtZk9F?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOTXQ2RDdYbzRZZm1NZTNxc0RyTS1KT04wSGEzOXhXOHNJamtEc1hiZkdlZ0U1NmJqazZRVm9oZzdPbmtoTzA1S3duRllCYkxCU1ROWDloNmRsZVRFMEU2WjhIZUFoUDFXYk9WLXRtNWxWSGpXY0d4dnFLQ3AxQ3hJeGdWSWVLazhLRVo0R2ZnVkF3b1Fwb1E?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQeUN1Q3JTemJHTUQxbVJxbC1lWXZaejNleXBTTGFJbFNReDZJNTk1VjJ0TFlKdjNqZGV5MzVsMlgwclZfRzBKYUg1aURXZl9mdXozNG9KVGVBYjE5RHc2RUpLTFRIbjhyUXYzeFU3a090VmdNWFZrdi1Kc3BxRms5SERFZk10NUVSeTRfdXBjaFYzNjdQSlE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
