# VRTX Intelligence Report

- ticker: **VRTX**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/VRTX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/VRTX/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:46:02.290368+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 3, 'ai': 16, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/VRTX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 13 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 28.0%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 539.8700 |
| Return 1D (%) | 3.8751 |
| Return 1W (%) | -4.2987 |
| Return 1M (%) | -2.4008 |
| Return YTD (%) | 19.0820 |
| Return 1Y (%) | 24.6381 |
| Annualized volatility (%) | 31.0147 |
| Beta vs SPY | 0.4375 |
| Max drawdown (%) | -15.2113 |
| Sharpe (rf=0) | 0.8663 |
| Downside deviation (rf=0, %) | 19.1382 |
| Sortino (rf=0) | 1.4039 |
| Historical VaR 95% (1D, %) | 2.9471 |
| Historical ES 95% (1D, %) | 3.6624 |
| Correlation vs SPY | 0.2118 |
| Tracking error vs SPY (%) | 31.4659 |
| P/E (trailing) | 34.28 |
| P/B | 6.46 |
| EV/EBITDA | 26.52 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 26.75 |
| Gross margin (%) | 54.81 |
| Operating margin (%) | 37.79 |
| Return on equity (%) | 20.80 |
| Free cash flow yield (%) | 1.73 |
| MA50 | 526.3408 |
| Close vs MA50 (%) | 2.5704 |
| MA200 | 487.2346 |
| Close vs MA200 (%) | 10.8029 |
| RSI (14, Wilder) | 51.9821 |
| MACD (12,26) | 1.1346 |
| MACD signal (9) | 3.0169 |
| MACD histogram | -1.8823 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'VRTX': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 539.8700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 3.8751 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.2987 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.4008 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 19.0820 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 24.6381 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.0147 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.1382 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.4039 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9471 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6624 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2118 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.4659 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4375 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.2113 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8663 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.7483 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.8090 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7920 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 20.8020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.7308 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.2825 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.9821 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.8823 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.5704 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 10.8029 -> Clearly above the moving-average trend level.

## TAILWINDS

### Vertex Pharmaceuticals (VRTX) Stock Looks Undervalued After A 153% Five Year Gain
- Summary: Vertex Pharmaceuticals (VRTX) Stock Looks Undervalued After A 153% Five Year Gain
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxPdVp6dlRyRlkyNjdiTE5BTVI4QWk1aUl4Y0M0RnhCaDEteGd4WFlwUldST2JpOXo1R1lYbWd1R2dyZFA2amRMQmtONmJjSmphTVRTVG5KUTVUczIzb29IZlViWm1uOS05R2tXV0MxSEhNWVJsWm5ZWEc4VlNDU0ZndUV6N1N2T2xaZDlkaFJvT3RNdURTdW1kOHpUV0dfNFBzOUJpZk9OSXp1VHVqaDRpd2lLTUd2bjJqa3lSSWxYeVlsSFg4S3FPU3Yya19rMldDWXZmbGF6ZzRJNkw1OF8wWG9ub25ZcF9uN0xz0gHwAUFVX3lxTE9qNUZTMHU2YkM5T3ZxYXVxUUVqX1VXcUdHd3lZQWRaZlJxdWVoVGlRWndUako2dGxPS2NPWFM3UEFONV94ZDNRcS1CY1VlMEtDc3d0SkJYTDdHbno1bDVoYzl3TUF6TWtJUTg4NlF0NVNpRGZ3TGVVdW16Tjc2eTdwSHl1ZEtoWmlaR3FKck5DMTVSUS1jTkdRRXB0SEhUT3VJUGJMa1NPQ3c1ZU1UTFJQd2NnUWJkeTFtbk10aXZHVlNEZDhaRVFMV1RfMTd1NDhpN1JENkFUYXRYMzEwQzFlRkw5VS1rampZd0FJeUs5SQ?oc=5>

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

### Vertex Pharmaceuticals (VRTX) Extends Drug Discovery Collaboration For Four Years
- Summary: Vertex extends a drug discovery partnership for four years, strengthening R&D pipeline.
- Date: 2026-11-25 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNSTVKNF96UXZGaHNTMDBlNzBfcEMtQnVvVXE5R1JHU09qQ245SXB1SmJVbEVkWXh6LVNoQVJZSElWTVdyNzRoRjBMUjlOczY4c3N0LUV4RU1VR29lU2hzN1EyNkkweGRuV3FZalN2ZjZJSmljR2NKWDJGb25mcGM1ajFWa1lYMXA1QWdha2F5T0kyX1J5dlNsZktpNU1vRHpad1dz?oc=5>

## HEADWINDS

### VRTX Stock Continues To Slide On FDA Review Delay For Kidney Drug: Canaccord Terms It ‘Incrementally Negative’
- Summary: VRTX Stock Continues To Slide On FDA Review Delay For Kidney Drug: Canaccord Terms It ‘Incrementally Negative’
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgJBVV95cUxQOVhtQzFOWEctSHpiZWJKMV9oMUZOcHNnRzB5TXdUcU1CdDd1SUNEemo4QlEtSFFlbzNHN095N1VTWGdhMHV3RUtkSThqd1dqRWVVYmVEcEd2N0xVLUtXTFRmTmd2dmdsMjVGTDNnWFRkc1BGY3UzN3JIbzVXTWdFVzFwTUNfcHVtNlBKXy1VaG1oRTlpZ2ZnaWw2QkNhMnFnSEpHQUFaXzhpbWtsdVdMVlJtN2VSVmtoaUpmUkc2OWloV2dzZkpFYjNuT0dEMVFqZ3h1M2xkYnZlNUFsbmo0bkJzUVZYbF9yMVRrNFBlX1pFSjhwT0tRMzgtd1BrRFNxaGtac2NFcjAyN3NpUkQwN2M4NHQ2dw?oc=5>

### Vertex Pharmaceuticals Inc Stock (VRTX) Moved Down by 7.74% on Nov 27: What Investors Need To Know
- Summary: Vertex Pharmaceuticals Inc Stock (VRTX) Moved Down by 7.74% on Nov 27: What Investors Need To Know
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeFY0Sk9DQm94bXVMVFpCWTc5clBRdGRoQjRHUGFMQU42d3dXc1BMblBYdFhfQW84OFBlbmxRa2otcEdvQnE1a2xkX2pma0J3Wjg0YmxITkRMQ1B0UFFZMU1DVnhZazZIMG83dVk5OUpUblotd3h5WHhDUV8zcjRVbHdOQm9JMUROV3RF?oc=5>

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

### Vertex Stock Dips After FDA Delays PDUFA to 2027
- Summary: Vertex shares drop as FDA pushes drug review to 2027.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPd3F4bWlPOC01ZkpoT2RaamFxM2pxYmlpNlFUX0JIYmJMcWJkT1dwVUxYMG9XS1pGUEM0Tnk4Q29rZGoxc3hZMjRTcnBld1FJbDEyVG5jdEhBOXJwTm5wU3dRdDlhQ2o1VWpZSm9ITEtERmFZeE1ORHptZm4zNlc3ZWRrVzJ1dHp4c1dHdDVQWTQ3eVVwVGRnSV9GOFhNVkxIZlFqcmUzeXVKYUN6N0E?oc=5>

### Vertex Stock Drops After Hours on FDA PDUFA Delay - Vertex Pharmaceuticals (NASDAQ:VRTX)
- Summary: FDA PDUFA delay causes after-hours stock drop.
- Date: 2026-11-25 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQd19CWE90RHNQVkxkNUdRZFpaZlg5NWpucHhfS0hlSmxkY1RvYVZ0TVd0MGNXWmw2X0tZVWczdjd4Q3BJcTdaZ1FJc0FMT0k3WnRhUjBBV01PbmliQ3hTM3pvek9KSThOczY3TFpwQ1FSVGRKTFRrZHFIeWRjSERFX0dGMXRxbWxfOHN6U2xSbVk5OXVkM0xxZ3o0Nm5rY2lUUEk0bExsMnhwSXFPQ3NWSEpDYUxCVVdhVXc?oc=5>

### U.S. Stock Market Movements | FDA Extends Review Period for Kidney Disease Drug, Vertex Pharmaceuticals (VRTX.US) Opens More Than 10% Lower
- Summary: Regulatory delay for kidney drug pushes Vertex shares down 10% at open.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQZjhKcFF3MGwyWURJcUxxaW5YQmdPWDdiZUQxNnEyUXhZM3RwMXdmTkdrNGFPdlFDOGhVdncyUHcxN3h2X3MxajBYempwM2pPU0lqS1UyZHhrZEo5OE9uYU8xd1pnOUlFcTRkbjdHbG5fZWRoNG8xbmk0YmRqTXpGY3NOT0J5c1dOZ0RaNDh2UUR0THdOSmJjQ1FqMmxkbDRZS0FDRTg1UzJ2dw?oc=5>

### Vertex Pharmaceuticals (VRTX) Gets Up To Three More Months For FDA Povetacicept Review
- Summary: Additional three-month extension for povetacicept review prolongs uncertainty.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxPT1l4RTdNd3YwRjlGeXhtd1VWUkdjSW5NN0NXb1B6QVp4dkpxdmw3Y0RneXdxdVRadk1fNHN0NU9Sa2kxak1CaVFPZjhzclZydUh6VmctUTFvUnFxZ08tcEY0QU42dVRLcjNIbFVGbjgzRUNqRkdTMVhuZDA3SXZ2WDhab1BxQkt3TmNNWEhrSDA2T2UwakF1U2MybEpJcGlSZnM1d1h6b2VpNXZHWXBoWmE5R0FvaWk0aU1rVjNoWUVTeEpWajd2OU5Ja3k0UFhsQWtOajR1TkJGUkk0cDJZTGVoVFF3dnl6VWM3dtIB8gFBVV95cUxOZzZHRE9pcFM3b09yZEVGQ2dudUF6NXY2SUVCUGJTeE56bUU4cTNVS3MyU3E2UFlyQnotTUlhSGdLZml0QXl3ZXp6ZEVfelhyUGVKWmJQQXUtTGlzREMwNU1MSDJURHhPUmpvdFQtNFpxY3dSc09UZ01VdWs5UG1IQncwVjlpd0I0NnFlczhZejBTSWdFTXdDTHVGby00YkVEMlFvYm5kOTNGc1Q4dEcxdUpLcmFCNVFYX2VlcDZRbXdOanFsX1d2YTc3dldRTXR3c2F0MzAyLTZKOEhOMGljU1pZZlg0ZVRyNDdhRXIwZlVRZw?oc=5>

### Vertex (VRTX) Down 2.1% Since Last Earnings Report: Can It Rebound?
- Summary: Stock fell 2.1% post-earnings, questioning rebound potential.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPZ0MwX1RCcjdHNzF4cVVxa1BkVDZ5V1ZXVTR5UE9ON1Fyd1dvWVNHUWU4NnJialkwWG84dUZGVnoyYTl2a0dkQmpMcGxJQ0pkRzZqUTRzeWY2RzZUTGpjYjJjN2I2VnNzNE5EcFpkWmV3RVpMdjBYcFR2Q3FrRFpDYTFnZVpFajVRUTYxS1B1cG8?oc=5>

### Vertex Pharmaceuticals (VRTX) Fell On An FDA Delay, Is It Still 12% Below Fair Value?
- Summary: FDA review delay caused stock drop, still 12% undervalued.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNeDRodnppRjZwNUVjLUk0OHkwNHBXY1hOUFdwLTdBRWU4YlhNbVh3TENCY3NDejJaVEY3R3pOVzlYZEFiSkctTzJlS3l0SkFEekhDeml4SHp4YkxnQlNoNEpiUldwcXhyUzYxR0ZvWFRnY2tsV1d4YzlvUnFsZVF1QmJIQThyNUxvYXNRd3h5endoR1pNc1gzQnc3WnFsZw?oc=5>

## CATALYSTS

### Analysts Are Bullish on Top Healthcare Stocks: Palvella Therapeutics (PVLA), Vertex Pharmaceuticals (VRTX)
- Summary: Analysts express positive outlook for Vertex, indicating potential upside.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgJBVV95cUxOSTFDcC1VOVc3S0laNU5rRnNVLVo4U1c5UnN6TjZ2VjlmRC1uZFY3M3RVanp6ekpKRTBYLTdUVUVvUFBFUk1rd0xMallPcU5WbTBNZ1lNLU4wblJULWxYTDE5bXNhdFYzdmJmZGhQTUZ0aEstdk92M3pUaEFyV1B5Si1oNUU4eG5HTGdUYVZTc01fUFZYQ2ViRVhyendvVW9RNm5sQWJYUXZid3AwYzVoS3M2XzVmTUNWb2duODFKNzZ5QVA3VWoyTUVYX0xRVDBZd2dtRUpCQXlHSzExQlE5dGFCTGp6U2MyMUZVcG8wQnZQdXJVa0oyWUhDZnBGSkRSSjdYMElEcXBpSlUzWVZpRzNPNUsxZw?oc=5>

## RISKS

### Vertex's Next Big Drug Approval Just Got Pushed Back — Should Investors Worry?
- Summary: Vertex delays approval of a major drug, raising concerns about future revenue and market position.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQeUN1Q3JTemJHTUQxbVJxbC1lWXZaejNleXBTTGFJbFNReDZJNTk1VjJ0TFlKdjNqZGV5MzVsMlgwclZfRzBKYUg1aURXZl9mdXozNG9KVGVBYjE5RHc2RUpLTFRIbjhyUXYzeFU3a090VmdNWFZrdi1Kc3BxRms5SERFZk10NUVSeTRfdXBjaFYzNjdQSlE?oc=5>

### Vertex Faces FDA Delay for Povetacicept, Analyst Sees Likely Approval
- Summary: FDA delay on Vertex's povetacicept approval may postpone revenue, affecting short-term outlook.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxNQlBuXzlzNUZ2UFVJQTZzdXMydTA3OW8yckVMNHVzaVVkc2M4RnJzU3RXWTVWdU1qb0xfbEduUHdOQmpjUkZTXzJUVnVLWlRTaGs3akZUVXJ2VTYtaUk5RzllVWhINUlHWkhwUlg5cjN0ZHR1TmhZZ20wR19hSFRCWFFmelFieHRISDVYdkxUM0oyRE1OZ3hhNURPVG9iSnYxQThkQzREbEJoUWpVNlVLQ1NPYWV3bjlRcGc2REZMWEFFX3VkV05sT3RheUpScUtHZGo4bVEtOVdOLTlh?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **VRTX** | **34.28** | **6.46** | **26.52** | **11.80** | **135,072,202,752.00 USD** | **24.64** |
| REGN | 22.13 | 3.00 | 16.58 | 36.30 | 103,589,576,704.00 USD | 35.24 |
| BIIB | 133.44 | 2.41 | 15.77 | 10.60 | 45,565,583,360.00 USD | 44.12 |
| AMGN | 27.68 | 18.00 | 17.11 | 8.50 | 258,296,053,760.00 USD | 46.33 |

Peers fetched as_of: 2026-12-02; VRTX reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-02-11 (yfinance; expected dates may change)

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
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 640,799,000.00 USD; period 2018-01-01/2018-03-31; fiscal year/reporting period 2018/Q1
- Net income (latest available single quarter): 653,600,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/875320/000087532026000291/vrtx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi6wFBVV95cUxPdVp6dlRyRlkyNjdiTE5BTVI4QWk1aUl4Y0M0RnhCaDEteGd4WFlwUldST2JpOXo1R1lYbWd1R2dyZFA2amRMQmtONmJjSmphTVRTVG5KUTVUczIzb29IZlViWm1uOS05R2tXV0MxSEhNWVJsWm5ZWEc4VlNDU0ZndUV6N1N2T2xaZDlkaFJvT3RNdURTdW1kOHpUV0dfNFBzOUJpZk9OSXp1VHVqaDRpd2lLTUd2bjJqa3lSSWxYeVlsSFg4S3FPU3Yya19rMldDWXZmbGF6ZzRJNkw1OF8wWG9ub25ZcF9uN0xz0gHwAUFVX3lxTE9qNUZTMHU2YkM5T3ZxYXVxUUVqX1VXcUdHd3lZQWRaZlJxdWVoVGlRWndUako2dGxPS2NPWFM3UEFONV94ZDNRcS1CY1VlMEtDc3d0SkJYTDdHbno1bDVoYzl3TUF6TWtJUTg4NlF0NVNpRGZ3TGVVdW16Tjc2eTdwSHl1ZEtoWmlaR3FKck5DMTVSUS1jTkdRRXB0SEhUT3VJUGJMa1NPQ3c1ZU1UTFJQd2NnUWJkeTFtbk10aXZHVlNEZDhaRVFMV1RfMTd1NDhpN1JENkFUYXRYMzEwQzFlRkw5VS1rampZd0FJeUs5SQ?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPU04yckdPMkExWG5ZOHRrY2dDQnpibHNLZlkyc2RoV19VampLZDFHSWNwWVIwVzR4b2JyMV9pN1pHZDZCeUZZVXdEVTcyb1RTWTFKSDZjalFMVE5HRDhEaXEtY2FKSVRGNUtFb3FRTzQ0YzUycld1b0pyUGNLNl90Z190UG5iQ19Sd0NUYnFuV3l0X2NzWlFCSVc2M0dkSzU5NlNKOXU5OHFadW1MQzBlWmJwSVlDXzdDN1BCaVlR?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNc3VWTGxCOU9la2dsSHZJVzk1WTlDNzhuc25YdGRSRFpFLTBnaVhtdjZnaVJzRFBiQTRlWFBGSmpKdUJkNi1hUThXdHo3alk1cmVVZG81cjBNLTRtVjBqdU5ULXhSV0hRREl5TE03eWFwdlJyUWdYVEN1cnhFVklQWEpQWUptNnktWFNRbTljXzdKenFYSGkzaTJQU0lvNld3dXVJNTFRcXpvRmszQWhlUWR0VXlEdVVNSUE?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQZGFMeFZzY0t2YUVwN3FIdTMwQ1NEbGFzLVR3aDJqX0h0ZUYxUVFTQUZ4R1pIdEZwTlhXTHlmdnQwNzFGSWFvNVJrQlpHWE43VUFhMGRmQndDT1U0QUhOWXpJVThNOS1zbTZ1cDlmOWp6VDRUQklxcm12QXduel9mX3JBVndMOS01dnBhN2Y0aTRieVQ2empaSUZLcUJoSWdlWUFSMUY3bw?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNSTVKNF96UXZGaHNTMDBlNzBfcEMtQnVvVXE5R1JHU09qQ245SXB1SmJVbEVkWXh6LVNoQVJZSElWTVdyNzRoRjBMUjlOczY4c3N0LUV4RU1VR29lU2hzN1EyNkkweGRuV3FZalN2ZjZJSmljR2NKWDJGb25mcGM1ajFWa1lYMXA1QWdha2F5T0kyX1J5dlNsZktpNU1vRHpad1dz?oc=5
- https://news.google.com/rss/articles/CBMilgJBVV95cUxQOVhtQzFOWEctSHpiZWJKMV9oMUZOcHNnRzB5TXdUcU1CdDd1SUNEemo4QlEtSFFlbzNHN095N1VTWGdhMHV3RUtkSThqd1dqRWVVYmVEcEd2N0xVLUtXTFRmTmd2dmdsMjVGTDNnWFRkc1BGY3UzN3JIbzVXTWdFVzFwTUNfcHVtNlBKXy1VaG1oRTlpZ2ZnaWw2QkNhMnFnSEpHQUFaXzhpbWtsdVdMVlJtN2VSVmtoaUpmUkc2OWloV2dzZkpFYjNuT0dEMVFqZ3h1M2xkYnZlNUFsbmo0bkJzUVZYbF9yMVRrNFBlX1pFSjhwT0tRMzgtd1BrRFNxaGtac2NFcjAyN3NpUkQwN2M4NHQ2dw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeFY0Sk9DQm94bXVMVFpCWTc5clBRdGRoQjRHUGFMQU42d3dXc1BMblBYdFhfQW84OFBlbmxRa2otcEdvQnE1a2xkX2pma0J3Wjg0YmxITkRMQ1B0UFFZMU1DVnhZazZIMG83dVk5OUpUblotd3h5WHhDUV8zcjRVbHdOQm9JMUROV3RF?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNbzd3TU9HQ2I0NVJ0WFVyRHp1b3V2SE91SGp3QlNFWFUxWS1EWXY2UFJJUXR3R2lkTUxaejVkV09zS1RETDdyNHZvdTk5WDhfSXlhOEpCMjNaNXd3STV4Z0dQcXVESTJhck1rS0dzeG5IemxCdmNvbUhkMzR1Q1RzZ1BmNXlkWi1ibjAw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQZHhlWTZ0N0ZEX2tUTjM5UHdKNmR4dVVZYVJFbDMtRmJvSkh5MVVKR1JrcTBicl9KVEF3bUNsVGJ0LS1uS0dkUFJKUzg1TnljdlN2UmdMWmZXX21NQnh5RUtRckRFb0REdmY3bW1aOTBSQnFocVBobEp5T0ZuWURKT2dTcGU0OHZpczdweHdXZGdES3FWeHFseEhzTnlTa3Ra?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPM3dicmZ0cVd3UzR0a0ZJTnRoX1pEUGFCQ3RmX0JpcWtuZ2lSbGdJRjlFQ1JsTUJ6aHE0V1JJR0NNSW45LV9OZjV0STJ0RmNFWGNrR0o3X0NxS2o2SDhzdW83RHZQUzBUY1MtU2VDVVVSUDlTbG03RTN5S2lCdHE2M0lzREZVdw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPd3F4bWlPOC01ZkpoT2RaamFxM2pxYmlpNlFUX0JIYmJMcWJkT1dwVUxYMG9XS1pGUEM0Tnk4Q29rZGoxc3hZMjRTcnBld1FJbDEyVG5jdEhBOXJwTm5wU3dRdDlhQ2o1VWpZSm9ITEtERmFZeE1ORHptZm4zNlc3ZWRrVzJ1dHp4c1dHdDVQWTQ3eVVwVGRnSV9GOFhNVkxIZlFqcmUzeXVKYUN6N0E?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQd19CWE90RHNQVkxkNUdRZFpaZlg5NWpucHhfS0hlSmxkY1RvYVZ0TVd0MGNXWmw2X0tZVWczdjd4Q3BJcTdaZ1FJc0FMT0k3WnRhUjBBV01PbmliQ3hTM3pvek9KSThOczY3TFpwQ1FSVGRKTFRrZHFIeWRjSERFX0dGMXRxbWxfOHN6U2xSbVk5OXVkM0xxZ3o0Nm5rY2lUUEk0bExsMnhwSXFPQ3NWSEpDYUxCVVdhVXc?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQZjhKcFF3MGwyWURJcUxxaW5YQmdPWDdiZUQxNnEyUXhZM3RwMXdmTkdrNGFPdlFDOGhVdncyUHcxN3h2X3MxajBYempwM2pPU0lqS1UyZHhrZEo5OE9uYU8xd1pnOUlFcTRkbjdHbG5fZWRoNG8xbmk0YmRqTXpGY3NOT0J5c1dOZ0RaNDh2UUR0THdOSmJjQ1FqMmxkbDRZS0FDRTg1UzJ2dw?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxPT1l4RTdNd3YwRjlGeXhtd1VWUkdjSW5NN0NXb1B6QVp4dkpxdmw3Y0RneXdxdVRadk1fNHN0NU9Sa2kxak1CaVFPZjhzclZydUh6VmctUTFvUnFxZ08tcEY0QU42dVRLcjNIbFVGbjgzRUNqRkdTMVhuZDA3SXZ2WDhab1BxQkt3TmNNWEhrSDA2T2UwakF1U2MybEpJcGlSZnM1d1h6b2VpNXZHWXBoWmE5R0FvaWk0aU1rVjNoWUVTeEpWajd2OU5Ja3k0UFhsQWtOajR1TkJGUkk0cDJZTGVoVFF3dnl6VWM3dtIB8gFBVV95cUxOZzZHRE9pcFM3b09yZEVGQ2dudUF6NXY2SUVCUGJTeE56bUU4cTNVS3MyU3E2UFlyQnotTUlhSGdLZml0QXl3ZXp6ZEVfelhyUGVKWmJQQXUtTGlzREMwNU1MSDJURHhPUmpvdFQtNFpxY3dSc09UZ01VdWs5UG1IQncwVjlpd0I0NnFlczhZejBTSWdFTXdDTHVGby00YkVEMlFvYm5kOTNGc1Q4dEcxdUpLcmFCNVFYX2VlcDZRbXdOanFsX1d2YTc3dldRTXR3c2F0MzAyLTZKOEhOMGljU1pZZlg0ZVRyNDdhRXIwZlVRZw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPZ0MwX1RCcjdHNzF4cVVxa1BkVDZ5V1ZXVTR5UE9ON1Fyd1dvWVNHUWU4NnJialkwWG84dUZGVnoyYTl2a0dkQmpMcGxJQ0pkRzZqUTRzeWY2RzZUTGpjYjJjN2I2VnNzNE5EcFpkWmV3RVpMdjBYcFR2Q3FrRFpDYTFnZVpFajVRUTYxS1B1cG8?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNeDRodnppRjZwNUVjLUk0OHkwNHBXY1hOUFdwLTdBRWU4YlhNbVh3TENCY3NDejJaVEY3R3pOVzlYZEFiSkctTzJlS3l0SkFEekhDeml4SHp4YkxnQlNoNEpiUldwcXhyUzYxR0ZvWFRnY2tsV1d4YzlvUnFsZVF1QmJIQThyNUxvYXNRd3h5endoR1pNc1gzQnc3WnFsZw?oc=5
- https://news.google.com/rss/articles/CBMilgJBVV95cUxOSTFDcC1VOVc3S0laNU5rRnNVLVo4U1c5UnN6TjZ2VjlmRC1uZFY3M3RVanp6ekpKRTBYLTdUVUVvUFBFUk1rd0xMallPcU5WbTBNZ1lNLU4wblJULWxYTDE5bXNhdFYzdmJmZGhQTUZ0aEstdk92M3pUaEFyV1B5Si1oNUU4eG5HTGdUYVZTc01fUFZYQ2ViRVhyendvVW9RNm5sQWJYUXZid3AwYzVoS3M2XzVmTUNWb2duODFKNzZ5QVA3VWoyTUVYX0xRVDBZd2dtRUpCQXlHSzExQlE5dGFCTGp6U2MyMUZVcG8wQnZQdXJVa0oyWUhDZnBGSkRSSjdYMElEcXBpSlUzWVZpRzNPNUsxZw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQeUN1Q3JTemJHTUQxbVJxbC1lWXZaejNleXBTTGFJbFNReDZJNTk1VjJ0TFlKdjNqZGV5MzVsMlgwclZfRzBKYUg1aURXZl9mdXozNG9KVGVBYjE5RHc2RUpLTFRIbjhyUXYzeFU3a090VmdNWFZrdi1Kc3BxRms5SERFZk10NUVSeTRfdXBjaFYzNjdQSlE?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxNQlBuXzlzNUZ2UFVJQTZzdXMydTA3OW8yckVMNHVzaVVkc2M4RnJzU3RXWTVWdU1qb0xfbEduUHdOQmpjUkZTXzJUVnVLWlRTaGs3akZUVXJ2VTYtaUk5RzllVWhINUlHWkhwUlg5cjN0ZHR1TmhZZ20wR19hSFRCWFFmelFieHRISDVYdkxUM0oyRE1OZ3hhNURPVG9iSnYxQThkQzREbEJoUWpVNlVLQ1NPYWV3bjlRcGc2REZMWEFFX3VkV05sT3RheUpScUtHZGo4bVEtOVdOLTlh?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
