# ACN Intelligence Report

- ticker: **ACN**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/ACN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ACN/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:16:18.725841+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 20, 'rule': 5, 'ai': 11, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/ACN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'short_term_price_move_in_structural_risks': 2}
- RSS source audit (metadata only, not article fact-checking): 20 unique headlines; 13 named publishers; 0 exact duplicates; 20 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-11-26

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 227.6600 |
| Return 1D (%) | -4.4850 |
| Return 1W (%) | -2.0059 |
| Return 1M (%) | -11.8417 |
| Return YTD (%) | -12.7040 |
| Return 1Y (%) | -9.0179 |
| Annualized volatility (%) | 50.6180 |
| Beta vs SPY | -0.0231 |
| Max drawdown (%) | -56.5068 |
| Sharpe (rf=0) | 0.0666 |
| Downside deviation (rf=0, %) | 35.5956 |
| Sortino (rf=0) | 0.0947 |
| Historical VaR 95% (1D, %) | 4.7185 |
| Historical ES 95% (1D, %) | 6.8166 |
| Correlation vs SPY | -0.0068 |
| Tracking error vs SPY (%) | 52.8970 |
| P/E (trailing) | 18.20 |
| P/B | 4.45 |
| EV/EBITDA | 10.19 |
| Revenue growth (%) | 6.20 |
| Forward P/E (estimate) | 14.84 |
| Gross margin (%) | 32.05 |
| Operating margin (%) | 16.42 |
| Return on equity (%) | 26.02 |
| Free cash flow yield (%) | 7.67 |
| MA50 | 226.5943 |
| Close vs MA50 (%) | 0.4703 |
| MA200 | 187.3903 |
| Close vs MA200 (%) | 21.4898 |
| RSI (14, Wilder) | 44.4381 |
| MACD (12,26) | -0.4243 |
| MACD signal (9) | 1.9447 |
| MACD histogram | -2.3691 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ACN': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 227.6600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -4.4850 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.0059 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -11.8417 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -12.7040 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -9.0179 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 50.6180 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 35.5956 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0947 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7185 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.8166 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0068 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 52.8970 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0231 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -56.5068 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0666 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.8368 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 32.0500 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.4190 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 26.0250 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.6733 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 18.2015 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.4381 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.3691 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.4703 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 21.4898 -> Clearly above the moving-average trend level.

## TAILWINDS

### ACN Stock Rises 25.6% in Three Months: Here's What You Should Know
- Summary: ACN Stock Rises 25.6% in Three Months: Here's What You Should Know
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxPVzZuWTR5TnBxQzhEa0g5Zl9fblJ0T2htcmx2ZHREbDRyOGlsQWQ2UG5DR1o4WXJfVzR0R21JUHJtRFpTbXN1MlE5TFFPeGlCaU1RdDNnQjlfZmZUeU9yejA5UHBscm1BdXlrazlzZU83RW1taG12U0tvRjNkSGhoa3BLV1E3R0ZsU2dNSHZlZDZLTGF3ZmxETEprRjJ6cmtjMHpsUWF6NHp6d3BGT0Q2TE5QcEZXRkJDYUZfV1lENlRza2hja3RIR2cxV2VzcXVBVTBfeXVMQzBRUXhQYktwbA?oc=5>

### Auchan Retail, Accenture and Vusion Reinvent Everyday Store Operations with AI
- Summary: Accenture partners with Auchan Retail and Vusion to integrate AI into store operations, enhancing efficiency and customer experience.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNR2dRNWs1OGlzMmx0TjhnU3Z3M1JmZ3UySzZ6LTBMWVUtUkZCU1VPbWFicjFsTWY0NmludFlwNUpPb1FjWjZRdUl0c2hJR0NRVFJZdGlSSnp6emQyV0pMR0NxSDJnaU01Rm1adkxhblFfcXQyVUszVUszNmlxZWtvcVVDaGRLcWYyanpYbFdRY0dhWHhvRk9RWHFFMUdLOEV4U2F4SDlqTTFkLW1wQjVTMEJteXdCRlRj?oc=5>

### Accenture Joins Forces with Databricks on Lakehouse Lab
- Summary: Accenture collaborates with Databricks to develop a Lakehouse Lab, combining data engineering and analytics capabilities.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNQmtuOV9OeEhaSk8xVjlWVy1IMHEyUk4tMUNxbnF4LThZVmxtZEVlYkRMMnVMQkEzcU9OSzNfS0ZZX05pX0hQbnpXdGoxSEotZ3VQMjBuekxEZzFNY0VjVDlpM1RLM3pxQ0YtMnVtNUpFdzdVaTVBSGZxSEZmZUUtc1ZkeFVGaUZMU1FndkNR?oc=5>

## HEADWINDS

### Accenture (NYSE:ACN) Edges Lower Pre-Market Today With the IAV Acquisition and a December Earnings Date in Focus
- Summary: Accenture (NYSE:ACN) Edges Lower Pre-Market Today With the IAV Acquisition and a December Earnings Date in Focus
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxOcGZmWFREcGNKbFJTNFVFcnRscXVaLVVFeDFJTHcyNWNuYTFGc291dzJtcnZ4SUx6a1RPNU9JWV9NRVBBZDZic0x0WnJEaXRkalBLVUlULXRwdW5kb2NpY1EtUnFQNUNPNFlWLVBsaFRKc3Q0NlUtWlhoeVJhWUtkRmM3R1NWNlFsYU9CTE1OUVlTS3hrVm9qSEZBRGRLZEdlTWVVdXFQbDUtRUxDVnAxOE5oTVZxYUNIaFpGSmF6ckVGYlVKb1NEZnczc29TX1NHNl92Z2pZTUdLaTlyR25fMVhR?oc=5>

## CATALYSTS

### Accenture gets price target lift at Citi on hopes of continued momentum (ACN:NYSE)
- Summary: Accenture gets price target lift at Citi on hopes of continued momentum (ACN:NYSE)
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxONWg1QWpFekdlaUdDeEtDXzR3TVdwRjZpZUVXSjVEdnJ0NUkydjIydG9MYk1tM25lVkN2VGFDTGF1S0R2czBycXA4VGQtT25xUk1oQmNfblpkanVuN0ZFMWVlVFpKVDA4UjctaGYybDJVTVAwUm9kZmtRZThaRExtNVdXcGdBTi1lSUlUbXVTaGUyZzVJeW9GLV9tLUpJUHR0RkFuNWNiZEw4WFVmN2c?oc=5>

### Accenture to Acquire 70% of IAV in AI Engineering Push; ACN Stoc
- Summary: Accenture to Acquire 70% of IAV in AI Engineering Push; ACN Stoc
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxPbGl6THZMd1ZfOThjNkVSZ0tKbzRRSmVoNklKTWxXODhicjdkdWs1aW9BN1piMjlvUGJGMkVtczJmT0dZZHlZWW5yeHYxSUMwTmtXdDcwQ2lqYW1yU2U0UXdGTkVKaGFDa0tkNGNwQjhtcGJjWFhlWmVhQXBuS3Q5X011V05YNF94WmpUakstYnpKZ29ZX0tqdFc5clRWeGJiYlpsajdTc29zcFdCbDVhNQ?oc=5>

### Accenture plc (ACN) Stock: Launches Lakehouse Lab With Databricks to Advance Federal AI
- Summary: Accenture plc (ACN) Stock: Launches Lakehouse Lab With Databricks to Advance Federal AI
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOT3VUZUV0Z0ZPY1ZwcldVR0d3eThFZnNsUFp6cFpVaEVLLWhyZU1Day1vSU5iRFNYVXlJRzFRNkxGel9CY2VyWWlKTDdUS3Q5T2YxMDhTMmMzcF9qcHJ6X2VxSTE2bG00czRsak4xTDZkMVRwQ1d3X2VqODg0R0Rhb2otUjh3SkdHSEpGZUVkR3Z5RC1jaTBlc2U0VUo2aS1NSVl6RWhZUTQ3UzF4?oc=5>

### Accenture Bets On AI Engineering As IAV Targets New Industries
- Summary: Accenture partners with IAV to expand AI engineering into new sectors.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxOTVBsNFFnSmpSdUJ2azZaRmpMUE1LWHNyZHFPYmJyeTN5M0dOc1YxRHpnakRNajZYaW5kWmMzTFBEcUZ5dnJOWFFoa0ZrQkhrS0diUWxLSDU2MkswZFdUSHkyVWJpRno2emQxOUp2WEdqQy1IQ0JzYkxOaHlXdjJKMnB1RHBlQ2RoSzI1RzNUb3YtckFWOFQwMkJPMkpZWGEtRXFCQ3RsbEl2Zmo1aFJOR082TzhNaDR6eW02eQ?oc=5>

### Volkswagen and Accenture plan to expand IAV’s AI engineering work beyond cars.
- Summary: Accenture and Volkswagen collaborate to broaden IAV AI engineering beyond automotive.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxObWpDckZUWG4tbVJYbnNjYmtlNjRxWnpiVGtYZWoySjZyQ2duWVVyeU9HZTFVRDRRZDdtY2Fjc2hSalVjLVhvUk1kaXN1Q2JkWlJTOUpEd0dCWTFNTXM4QUlNVHhEMnlzcWFTMlBCRzhPQXlFUUEyTmMwSWdkVUN4YjY2VnVyWEM3ZFFWanM4RFR6TDVsYmE5TWExd3lfYXdQU2VfN1pIWnZwclhCWC1NaU1ZMzlNODJxU0xzbA?oc=5>

### Accenture's new federal data capability draws on more than 600 cleared engineers
- Summary: Accenture launches federal data capability leveraging 600+ cleared engineers.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxNTmU3c2I1Y3pLbUlSQ2xzRURxM2dsUS1EdmJ2VkpkV201MVYxdkVBZHN6TXBVTzFMMk1pRV9lUTU3X0dVYlpIM3pRT1VWN1JZR0JuM214cnhfSjdROUg3a3hFaVNncUo2SUtpMnYxSDhVUWxPc0pXUWVPTTU4SDZoOHJDZk5wVkFiYVVxMWkxU204aVduQVMxdU5ZT2FYMVBUeGdNVFlKbkF6LXMza2pzVDBuam1adw?oc=5>

### M&A News: Accenture Stock (ACN) Reverses Despite Buying 70% Stake in Volkswagen’s AI Engineering Firm
- Summary: Accenture’s acquisition of a 70% stake in Volkswagen’s AI firm backfires, causing stock reversal and investor concern.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNNngydzVQblVmaTFicDZmMHpLc1o2WFNfbVg0WVN2dHVXaVo0ei1uaUxxYzRmSWJEV1JLNC1jekFxa2FTTUZmbmZhSENCaTBpaVdKUkZUTlR0RUpZMWVUOFpiOERvZkQ3b3ZqZUVuZlJtQ0xjYm4yUmhrWDlUeDdOOFExT1VuZXF6SzZNNmRfRENhSUo4NGxOb1BQLTBVRzhSc0N6TXZCNG5nalNGcXZaTEIwQ1Y0ZEtqWVMtSnMxUHBFOVE?oc=5>

### Why Accenture (ACN) is Poised to Beat Earnings Estimates Again
- Summary: Accenture expects to exceed earnings forecasts, signaling strong financial performance.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPdUJhYkNLOGhLUDFiTC1jQ1pBNUNJSmltY2dlQW85Z3NKQXlMcWQ2dklnT09lZHN4T2ZrSjIzTTVjcDE3eGQ1MlBVU3U3Z3VVaEZmQlZpN2s3RDA2Z0RLbnVZUE1hc1MtN19iVnpqdkRVdVZXRmhoZnBGdmFlTmEzRWpOUXpUTWdyMU9Id2NQdTNGb0E5ZDYzTzd3?oc=5>

### Accenture (NYSE:ACN) Announces IAV Stake, Reports Fiscal 2026 Results and Issues Fiscal 2027 Outlook: Stock Draws Trading Attention
- Summary: Accenture reports FY2026 results, issues FY2027 outlook, and announces stake in IAV.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi9AFBVV95cUxQTFFvc0d3RDhiVW9lN2RSZjlMbkU3blMwOUd0eGdNVjQ4WTNUXzhkZnA0RmdMbDlCU04taDMwTlctZDl4SHhkSy1TV3VBbUhNMURRUDJkeUxjZXBtY3RNbTJ5OU1UTWJjR3R2cW1UanROOV9NODMzelVHWl80cW11MkE0UVp4a3BlTmk3WkhXNDJ5VWphNXItTmVFSDdXSmw5bUVoOGpXUUVOTGNTTy1iMUJwa2dsSnNXM2xzSkhVZjFaVUY0b0IxVGR3TmpOckFBUUNvZzVuei1YNXJsQVZjRmp0VmN1VkR2b09MUWlZTVktdWdi?oc=5>

### Will Accenture (NYSE:ACN) Make Business Resilience Its Edge This Season?
- Summary: Accenture may emphasize business resilience as a strategic focus for the upcoming season.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQempsUnZ6SEEwZTFRSmxtejZRNll4VkRFdlBrS1dWRlVvYXc1SlRtNjNERnBOOTlDaWhxMDdsZlJlUG4wNkVnR0VFTnVQYzJuNmc3Y3BpbUMxWWg5MzRMUWhoY2RSTUtoTDNLM3FuQWNpTnNiLTRKaFdkai1TM1JHSENuNHpiZUh5TG5xOXVTRnFwYlA2VVBfSHlQWVFWT2trczdyaWdhT2w2NVVZcGY2MlRR?oc=5>

## RISKS

### How Far Could Accenture Stock Fall If Its Prices Keep Slipping?
- Summary: Speculation on potential further decline in Accenture stock price.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPT00wU0w4QzlGM05ocDlpaVM3SkVUbXlKUE5lckNOTXplZVJxb21TTnRURnJYVkEwcTZrcVVxM1p4ZEIteXM4elJoYmFwYk93aGQxdm0xOG1ZRGphR1JfUkVua3Zlc2VKVV8tc2lxVHFUQjdKMVZBZEUxVVJNTHZ2d2p1OXd2UFhsclBWMlJDeUU0cE1zeGRrZjRoMDZmd0wwQU4tZFR3VVBxc0ZFeTdGMTg4MS1sMWlVcUl6aHdDVQ?oc=5>

### Accenture (ACN) Stock Declines While Market Improves: Some Information for Investors
- Summary: Accenture shares fall despite broader market gains.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQTExHcFhnUDhqaXVncTVObUltMDVhRlJYSW4wSkU4N1MwTjlwYzRGUU5tOE5zSUpiY21SbzYwOXA3MDV1TmV6cVRRUi1YLVZxako0ei1tR3pyRk1sZDJMdjBqU2VvTXl3TEs5akFyVUNOZktSd212T1dPMHhha2xfeDdjZl8zUDlvVXFOS0tmRU8wRy02MUVNYjdkYVV0V1Rl?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ACN** | **18.20** | **4.45** | **10.19** | **6.20** | **139,242,733,568.00 USD** | **-9.02** |
| IBM | 21.54 | 6.75 | 17.42 | 4.70 | 239,833,858,048.00 USD | -17.13 |
| CTSH | 11.71 | 1.95 | 6.97 | 4.60 | 28,677,003,264.00 USD | -17.13 |
| INFY | 15.90 | 10.09 | 20.70 | 1.40 | 52,152,250,368.00 USD | -24.53 |

Peers fetched as_of: 2026-12-01; ACN reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-01
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-10-16
- Revenue (latest available single quarter): 18,679,110,000.00 USD; period 2026-06-01/2026-08-31; fiscal year/reporting period 2026/FY
- Net income (latest available single quarter): 1,991,267,000.00 USD; period 2026-06-01/2026-08-31; fiscal year/reporting period 2026/FY
- SEC link: https://www.sec.gov/Archives/edgar/data/1467373/000146737326000049/acn-20260831.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi4AFBVV95cUxPVzZuWTR5TnBxQzhEa0g5Zl9fblJ0T2htcmx2ZHREbDRyOGlsQWQ2UG5DR1o4WXJfVzR0R21JUHJtRFpTbXN1MlE5TFFPeGlCaU1RdDNnQjlfZmZUeU9yejA5UHBscm1BdXlrazlzZU83RW1taG12U0tvRjNkSGhoa3BLV1E3R0ZsU2dNSHZlZDZLTGF3ZmxETEprRjJ6cmtjMHpsUWF6NHp6d3BGT0Q2TE5QcEZXRkJDYUZfV1lENlRza2hja3RIR2cxV2VzcXVBVTBfeXVMQzBRUXhQYktwbA?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNR2dRNWs1OGlzMmx0TjhnU3Z3M1JmZ3UySzZ6LTBMWVUtUkZCU1VPbWFicjFsTWY0NmludFlwNUpPb1FjWjZRdUl0c2hJR0NRVFJZdGlSSnp6emQyV0pMR0NxSDJnaU01Rm1adkxhblFfcXQyVUszVUszNmlxZWtvcVVDaGRLcWYyanpYbFdRY0dhWHhvRk9RWHFFMUdLOEV4U2F4SDlqTTFkLW1wQjVTMEJteXdCRlRj?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNQmtuOV9OeEhaSk8xVjlWVy1IMHEyUk4tMUNxbnF4LThZVmxtZEVlYkRMMnVMQkEzcU9OSzNfS0ZZX05pX0hQbnpXdGoxSEotZ3VQMjBuekxEZzFNY0VjVDlpM1RLM3pxQ0YtMnVtNUpFdzdVaTVBSGZxSEZmZUUtc1ZkeFVGaUZMU1FndkNR?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxOcGZmWFREcGNKbFJTNFVFcnRscXVaLVVFeDFJTHcyNWNuYTFGc291dzJtcnZ4SUx6a1RPNU9JWV9NRVBBZDZic0x0WnJEaXRkalBLVUlULXRwdW5kb2NpY1EtUnFQNUNPNFlWLVBsaFRKc3Q0NlUtWlhoeVJhWUtkRmM3R1NWNlFsYU9CTE1OUVlTS3hrVm9qSEZBRGRLZEdlTWVVdXFQbDUtRUxDVnAxOE5oTVZxYUNIaFpGSmF6ckVGYlVKb1NEZnczc29TX1NHNl92Z2pZTUdLaTlyR25fMVhR?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxONWg1QWpFekdlaUdDeEtDXzR3TVdwRjZpZUVXSjVEdnJ0NUkydjIydG9MYk1tM25lVkN2VGFDTGF1S0R2czBycXA4VGQtT25xUk1oQmNfblpkanVuN0ZFMWVlVFpKVDA4UjctaGYybDJVTVAwUm9kZmtRZThaRExtNVdXcGdBTi1lSUlUbXVTaGUyZzVJeW9GLV9tLUpJUHR0RkFuNWNiZEw4WFVmN2c?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxPbGl6THZMd1ZfOThjNkVSZ0tKbzRRSmVoNklKTWxXODhicjdkdWs1aW9BN1piMjlvUGJGMkVtczJmT0dZZHlZWW5yeHYxSUMwTmtXdDcwQ2lqYW1yU2U0UXdGTkVKaGFDa0tkNGNwQjhtcGJjWFhlWmVhQXBuS3Q5X011V05YNF94WmpUakstYnpKZ29ZX0tqdFc5clRWeGJiYlpsajdTc29zcFdCbDVhNQ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOT3VUZUV0Z0ZPY1ZwcldVR0d3eThFZnNsUFp6cFpVaEVLLWhyZU1Day1vSU5iRFNYVXlJRzFRNkxGel9CY2VyWWlKTDdUS3Q5T2YxMDhTMmMzcF9qcHJ6X2VxSTE2bG00czRsak4xTDZkMVRwQ1d3X2VqODg0R0Rhb2otUjh3SkdHSEpGZUVkR3Z5RC1jaTBlc2U0VUo2aS1NSVl6RWhZUTQ3UzF4?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxOTVBsNFFnSmpSdUJ2azZaRmpMUE1LWHNyZHFPYmJyeTN5M0dOc1YxRHpnakRNajZYaW5kWmMzTFBEcUZ5dnJOWFFoa0ZrQkhrS0diUWxLSDU2MkswZFdUSHkyVWJpRno2emQxOUp2WEdqQy1IQ0JzYkxOaHlXdjJKMnB1RHBlQ2RoSzI1RzNUb3YtckFWOFQwMkJPMkpZWGEtRXFCQ3RsbEl2Zmo1aFJOR082TzhNaDR6eW02eQ?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxObWpDckZUWG4tbVJYbnNjYmtlNjRxWnpiVGtYZWoySjZyQ2duWVVyeU9HZTFVRDRRZDdtY2Fjc2hSalVjLVhvUk1kaXN1Q2JkWlJTOUpEd0dCWTFNTXM4QUlNVHhEMnlzcWFTMlBCRzhPQXlFUUEyTmMwSWdkVUN4YjY2VnVyWEM3ZFFWanM4RFR6TDVsYmE5TWExd3lfYXdQU2VfN1pIWnZwclhCWC1NaU1ZMzlNODJxU0xzbA?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxNTmU3c2I1Y3pLbUlSQ2xzRURxM2dsUS1EdmJ2VkpkV201MVYxdkVBZHN6TXBVTzFMMk1pRV9lUTU3X0dVYlpIM3pRT1VWN1JZR0JuM214cnhfSjdROUg3a3hFaVNncUo2SUtpMnYxSDhVUWxPc0pXUWVPTTU4SDZoOHJDZk5wVkFiYVVxMWkxU204aVduQVMxdU5ZT2FYMVBUeGdNVFlKbkF6LXMza2pzVDBuam1adw?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNNngydzVQblVmaTFicDZmMHpLc1o2WFNfbVg0WVN2dHVXaVo0ei1uaUxxYzRmSWJEV1JLNC1jekFxa2FTTUZmbmZhSENCaTBpaVdKUkZUTlR0RUpZMWVUOFpiOERvZkQ3b3ZqZUVuZlJtQ0xjYm4yUmhrWDlUeDdOOFExT1VuZXF6SzZNNmRfRENhSUo4NGxOb1BQLTBVRzhSc0N6TXZCNG5nalNGcXZaTEIwQ1Y0ZEtqWVMtSnMxUHBFOVE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPdUJhYkNLOGhLUDFiTC1jQ1pBNUNJSmltY2dlQW85Z3NKQXlMcWQ2dklnT09lZHN4T2ZrSjIzTTVjcDE3eGQ1MlBVU3U3Z3VVaEZmQlZpN2s3RDA2Z0RLbnVZUE1hc1MtN19iVnpqdkRVdVZXRmhoZnBGdmFlTmEzRWpOUXpUTWdyMU9Id2NQdTNGb0E5ZDYzTzd3?oc=5
- https://news.google.com/rss/articles/CBMi9AFBVV95cUxQTFFvc0d3RDhiVW9lN2RSZjlMbkU3blMwOUd0eGdNVjQ4WTNUXzhkZnA0RmdMbDlCU04taDMwTlctZDl4SHhkSy1TV3VBbUhNMURRUDJkeUxjZXBtY3RNbTJ5OU1UTWJjR3R2cW1UanROOV9NODMzelVHWl80cW11MkE0UVp4a3BlTmk3WkhXNDJ5VWphNXItTmVFSDdXSmw5bUVoOGpXUUVOTGNTTy1iMUJwa2dsSnNXM2xzSkhVZjFaVUY0b0IxVGR3TmpOckFBUUNvZzVuei1YNXJsQVZjRmp0VmN1VkR2b09MUWlZTVktdWdi?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQempsUnZ6SEEwZTFRSmxtejZRNll4VkRFdlBrS1dWRlVvYXc1SlRtNjNERnBOOTlDaWhxMDdsZlJlUG4wNkVnR0VFTnVQYzJuNmc3Y3BpbUMxWWg5MzRMUWhoY2RSTUtoTDNLM3FuQWNpTnNiLTRKaFdkai1TM1JHSENuNHpiZUh5TG5xOXVTRnFwYlA2VVBfSHlQWVFWT2trczdyaWdhT2w2NVVZcGY2MlRR?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPT00wU0w4QzlGM05ocDlpaVM3SkVUbXlKUE5lckNOTXplZVJxb21TTnRURnJYVkEwcTZrcVVxM1p4ZEIteXM4elJoYmFwYk93aGQxdm0xOG1ZRGphR1JfUkVua3Zlc2VKVV8tc2lxVHFUQjdKMVZBZEUxVVJNTHZ2d2p1OXd2UFhsclBWMlJDeUU0cE1zeGRrZjRoMDZmd0wwQU4tZFR3VVBxc0ZFeTdGMTg4MS1sMWlVcUl6aHdDVQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQTExHcFhnUDhqaXVncTVObUltMDVhRlJYSW4wSkU4N1MwTjlwYzRGUU5tOE5zSUpiY21SbzYwOXA3MDV1TmV6cVRRUi1YLVZxako0ei1tR3pyRk1sZDJMdjBqU2VvTXl3TEs5akFyVUNOZktSd212T1dPMHhha2xfeDdjZl8zUDlvVXFOS0tmRU8wRy02MUVNYjdkYVV0V1Rl?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
