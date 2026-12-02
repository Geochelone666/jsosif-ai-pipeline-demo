# VRTX Intelligence Report

- ticker: **VRTX**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/VRTX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/VRTX/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:14:09.797050+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 2, 'ai': 16, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/VRTX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 14 named publishers; 0 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 519.7300 |
| Return 1D (%) | 0.3863 |
| Return 1W (%) | -7.8362 |
| Return 1M (%) | -7.0051 |
| Return YTD (%) | 14.6396 |
| Return 1Y (%) | 22.1170 |
| Annualized volatility (%) | 30.8283 |
| Beta vs SPY | 0.4397 |
| Max drawdown (%) | -15.2113 |
| Sharpe (rf=0) | 0.8031 |
| Downside deviation (rf=0, %) | 19.1382 |
| Sortino (rf=0) | 1.2937 |
| Historical VaR 95% (1D, %) | 2.9471 |
| Historical ES 95% (1D, %) | 3.6624 |
| Correlation vs SPY | 0.2142 |
| Tracking error vs SPY (%) | 31.2665 |
| P/E (trailing) | 34.57 |
| P/B | 6.51 |
| EV/EBITDA | 25.87 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 26.97 |
| Gross margin (%) | 54.81 |
| Operating margin (%) | 37.79 |
| Return on equity (%) | 20.80 |
| Free cash flow yield (%) | 1.72 |
| MA50 | 525.8432 |
| Close vs MA50 (%) | -1.1626 |
| MA200 | 486.9218 |
| Close vs MA200 (%) | 6.7379 |
| RSI (14, Wilder) | 44.5807 |
| MACD (12,26) | 0.7948 |
| MACD signal (9) | 3.4874 |
| MACD histogram | -2.6927 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'VRTX': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 519.7300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3863 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -7.8362 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.0051 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 14.6396 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 22.1170 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 30.8283 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.1382 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2937 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9471 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6624 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2142 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.2665 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4397 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.2113 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8031 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.9697 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.8090 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7920 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 20.8020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.7166 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.5663 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.5807 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.6927 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.1626 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.7379 -> Clearly above the moving-average trend level.

## TAILWINDS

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

### Biggest stock movers Friday: SPCX, PHAR, VRTX, ALVO, and more
- Summary: Vertex shares moved among top performers on Friday, reflecting market activity.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOd1ZVU01mVmZ1RHZDZGI0ekZLcDZiYU5iNWJlSzFkd0V3QTZ5YndKeDZGT3R0enRCclpsaUdtN1FMaXhDSmtxZXFOdnR2QmM2WVB2SkFxWEhOTUFnWDNJTDUtZ2pBbEdmdmVrR0JOS2pSSzlMeV9kTHVNWUpUQ01majlXb0l6aDNVeWJVMElHRzF6aV9WUlEySWFR?oc=5>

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

### Vertex falls on “disappointing” FDA delay on kidney drug review; Vera rises
- Summary: FDA delay on kidney drug leads Vertex shares to decline.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPM3dicmZ0cVd3UzR0a0ZJTnRoX1pEUGFCQ3RmX0JpcWtuZ2lSbGdJRjlFQ1JsTUJ6aHE0V1JJR0NNSW45LV9OZjV0STJ0RmNFWGNrR0o3X0NxS2o2SDhzdW83RHZQUzBUY1MtU2VDVVVSUDlTbG03RTN5S2lCdHE2M0lzREZVdw?oc=5>

### What Does Vertex Pharmaceuticals (VRTX) PDUFA Extension Mean For Povetacicept In IgA Nephropathy?
- Summary: FDA extends review period for povetacicept, delaying potential approval.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQZHhlWTZ0N0ZEX2tUTjM5UHdKNmR4dVVZYVJFbDMtRmJvSkh5MVVKR1JrcTBicl9KVEF3bUNsVGJ0LS1uS0dkUFJKUzg1TnljdlN2UmdMWmZXX21NQnh5RUtRckRFb0REdmY3bW1aOTBSQnFocVBobEp5T0ZuWURKT2dTcGU0OHZpczdweHdXZGdES3FWeHFseEhzTnlTa3Ra?oc=5>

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

## CATALYSTS

### On the day she exercised options, Joy Liu sold 7,044 Vertex (VRTX) shares under a trading plan.
- Summary: Joy Liu exercised options and sold 7,044 VRTX shares under a trading plan.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxONi1saTMzUEo5d3puOW5ESU1McDNyY29ZWjU3T2pFWjNVUVZmYnNPYUZPdmV1aUNFU3B6ODFZZnIzaTB2SnBnaW9jaTJHaU9Ub1VsR2JwSEdkWUhEY2JSbGV2bkcxaVdGX2lOYTVvSGNGOXFnNk1oQXQ3SUppN0xrWjBHem02OWJvemIxeGtZLS1GYVlVTHM2NF9wVVpTUmlkcUZWZV9kd1Fic3hhSXhjQzYwSXJ0OEV0a0djYlhBZi0?oc=5>

## RISKS

### Vertex's Next Big Drug Approval Just Got Pushed Back — Should Investors Worry?
- Summary: Vertex delays approval of a major drug, raising concerns about future revenue and market position.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQeUN1Q3JTemJHTUQxbVJxbC1lWXZaejNleXBTTGFJbFNReDZJNTk1VjJ0TFlKdjNqZGV5MzVsMlgwclZfRzBKYUg1aURXZl9mdXozNG9KVGVBYjE5RHc2RUpLTFRIbjhyUXYzeFU3a090VmdNWFZrdi1Kc3BxRms5SERFZk10NUVSeTRfdXBjaFYzNjdQSlE?oc=5>

### Vertex Faces FDA Delay for Povetacicept, Analyst Sees Likely Approval
- Summary: FDA delay on Vertex's povetacicept approval may postpone revenue, affecting short-term outlook.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxNQlBuXzlzNUZ2UFVJQTZzdXMydTA3OW8yckVMNHVzaVVkc2M4RnJzU3RXWTVWdU1qb0xfbEduUHdOQmpjUkZTXzJUVnVLWlRTaGs3akZUVXJ2VTYtaUk5RzllVWhINUlHWkhwUlg5cjN0ZHR1TmhZZ20wR19hSFRCWFFmelFieHRISDVYdkxUM0oyRE1OZ3hhNURPVG9iSnYxQThkQzREbEJoUWpVNlVLQ1NPYWV3bjlRcGc2REZMWEFFX3VkV05sT3RheUpScUtHZGo4bVEtOVdOLTlh?oc=5>

### VRTX Down as FDA Extends Review Timeline for Povetacicept BLA
- Summary: FDA review extension delays product launch, increasing risk.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNOUNqVFZuZ1ptX3NGT1NHNXctTHlaUHdVUDkzUTJqZ2VadnlLTm5ocGNrTnJ3TXJfS3Y5RTRRSXpleHI2Tlg4dUJhVi04MWZZZXhEd1ZMSXotNnRhSG5HX0l5Y3J0NmhOV3FDamw5eDNSZDEwcFBLM3hzTG1qU0JkU1UzRkdKVWl3ZWtlNEtqdFdhVXRTbk9ZMHRRZ2xjZGhNcVpMcmdRb3VJcU9kYXVpQ2JrdUdOUEEx?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **VRTX** | **34.57** | **6.51** | **25.87** | **11.80** | **136,190,296,064.00 USD** | **22.12** |
| REGN | 21.81 | 2.99 | 16.21 | 36.30 | 103,143,718,912.00 USD | 31.00 |
| BIIB | 112.10 | 2.02 | 13.41 | 10.60 | 38,279,524,352.00 USD | 43.77 |
| AMGN | 28.05 | 18.24 | 16.63 | 8.50 | 261,738,954,752.00 USD | 41.91 |

Peers fetched as_of: 2026-12-01; VRTX reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-02-11 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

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

- https://news.google.com/rss/articles/CBMivgFBVV95cUxPU04yckdPMkExWG5ZOHRrY2dDQnpibHNLZlkyc2RoV19VampLZDFHSWNwWVIwVzR4b2JyMV9pN1pHZDZCeUZZVXdEVTcyb1RTWTFKSDZjalFMVE5HRDhEaXEtY2FKSVRGNUtFb3FRTzQ0YzUycld1b0pyUGNLNl90Z190UG5iQ19Sd0NUYnFuV3l0X2NzWlFCSVc2M0dkSzU5NlNKOXU5OHFadW1MQzBlWmJwSVlDXzdDN1BCaVlR?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNc3VWTGxCOU9la2dsSHZJVzk1WTlDNzhuc25YdGRSRFpFLTBnaVhtdjZnaVJzRFBiQTRlWFBGSmpKdUJkNi1hUThXdHo3alk1cmVVZG81cjBNLTRtVjBqdU5ULXhSV0hRREl5TE03eWFwdlJyUWdYVEN1cnhFVklQWEpQWUptNnktWFNRbTljXzdKenFYSGkzaTJQU0lvNld3dXVJNTFRcXpvRmszQWhlUWR0VXlEdVVNSUE?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQZGFMeFZzY0t2YUVwN3FIdTMwQ1NEbGFzLVR3aDJqX0h0ZUYxUVFTQUZ4R1pIdEZwTlhXTHlmdnQwNzFGSWFvNVJrQlpHWE43VUFhMGRmQndDT1U0QUhOWXpJVThNOS1zbTZ1cDlmOWp6VDRUQklxcm12QXduel9mX3JBVndMOS01dnBhN2Y0aTRieVQ2empaSUZLcUJoSWdlWUFSMUY3bw?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNSTVKNF96UXZGaHNTMDBlNzBfcEMtQnVvVXE5R1JHU09qQ245SXB1SmJVbEVkWXh6LVNoQVJZSElWTVdyNzRoRjBMUjlOczY4c3N0LUV4RU1VR29lU2hzN1EyNkkweGRuV3FZalN2ZjZJSmljR2NKWDJGb25mcGM1ajFWa1lYMXA1QWdha2F5T0kyX1J5dlNsZktpNU1vRHpad1dz?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOd1ZVU01mVmZ1RHZDZGI0ekZLcDZiYU5iNWJlSzFkd0V3QTZ5YndKeDZGT3R0enRCclpsaUdtN1FMaXhDSmtxZXFOdnR2QmM2WVB2SkFxWEhOTUFnWDNJTDUtZ2pBbEdmdmVrR0JOS2pSSzlMeV9kTHVNWUpUQ01majlXb0l6aDNVeWJVMElHRzF6aV9WUlEySWFR?oc=5
- https://news.google.com/rss/articles/CBMilgJBVV95cUxQOVhtQzFOWEctSHpiZWJKMV9oMUZOcHNnRzB5TXdUcU1CdDd1SUNEemo4QlEtSFFlbzNHN095N1VTWGdhMHV3RUtkSThqd1dqRWVVYmVEcEd2N0xVLUtXTFRmTmd2dmdsMjVGTDNnWFRkc1BGY3UzN3JIbzVXTWdFVzFwTUNfcHVtNlBKXy1VaG1oRTlpZ2ZnaWw2QkNhMnFnSEpHQUFaXzhpbWtsdVdMVlJtN2VSVmtoaUpmUkc2OWloV2dzZkpFYjNuT0dEMVFqZ3h1M2xkYnZlNUFsbmo0bkJzUVZYbF9yMVRrNFBlX1pFSjhwT0tRMzgtd1BrRFNxaGtac2NFcjAyN3NpUkQwN2M4NHQ2dw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeFY0Sk9DQm94bXVMVFpCWTc5clBRdGRoQjRHUGFMQU42d3dXc1BMblBYdFhfQW84OFBlbmxRa2otcEdvQnE1a2xkX2pma0J3Wjg0YmxITkRMQ1B0UFFZMU1DVnhZazZIMG83dVk5OUpUblotd3h5WHhDUV8zcjRVbHdOQm9JMUROV3RF?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNbzd3TU9HQ2I0NVJ0WFVyRHp1b3V2SE91SGp3QlNFWFUxWS1EWXY2UFJJUXR3R2lkTUxaejVkV09zS1RETDdyNHZvdTk5WDhfSXlhOEpCMjNaNXd3STV4Z0dQcXVESTJhck1rS0dzeG5IemxCdmNvbUhkMzR1Q1RzZ1BmNXlkWi1ibjAw?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPM3dicmZ0cVd3UzR0a0ZJTnRoX1pEUGFCQ3RmX0JpcWtuZ2lSbGdJRjlFQ1JsTUJ6aHE0V1JJR0NNSW45LV9OZjV0STJ0RmNFWGNrR0o3X0NxS2o2SDhzdW83RHZQUzBUY1MtU2VDVVVSUDlTbG03RTN5S2lCdHE2M0lzREZVdw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQZHhlWTZ0N0ZEX2tUTjM5UHdKNmR4dVVZYVJFbDMtRmJvSkh5MVVKR1JrcTBicl9KVEF3bUNsVGJ0LS1uS0dkUFJKUzg1TnljdlN2UmdMWmZXX21NQnh5RUtRckRFb0REdmY3bW1aOTBSQnFocVBobEp5T0ZuWURKT2dTcGU0OHZpczdweHdXZGdES3FWeHFseEhzTnlTa3Ra?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPd3F4bWlPOC01ZkpoT2RaamFxM2pxYmlpNlFUX0JIYmJMcWJkT1dwVUxYMG9XS1pGUEM0Tnk4Q29rZGoxc3hZMjRTcnBld1FJbDEyVG5jdEhBOXJwTm5wU3dRdDlhQ2o1VWpZSm9ITEtERmFZeE1ORHptZm4zNlc3ZWRrVzJ1dHp4c1dHdDVQWTQ3eVVwVGRnSV9GOFhNVkxIZlFqcmUzeXVKYUN6N0E?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQd19CWE90RHNQVkxkNUdRZFpaZlg5NWpucHhfS0hlSmxkY1RvYVZ0TVd0MGNXWmw2X0tZVWczdjd4Q3BJcTdaZ1FJc0FMT0k3WnRhUjBBV01PbmliQ3hTM3pvek9KSThOczY3TFpwQ1FSVGRKTFRrZHFIeWRjSERFX0dGMXRxbWxfOHN6U2xSbVk5OXVkM0xxZ3o0Nm5rY2lUUEk0bExsMnhwSXFPQ3NWSEpDYUxCVVdhVXc?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQZjhKcFF3MGwyWURJcUxxaW5YQmdPWDdiZUQxNnEyUXhZM3RwMXdmTkdrNGFPdlFDOGhVdncyUHcxN3h2X3MxajBYempwM2pPU0lqS1UyZHhrZEo5OE9uYU8xd1pnOUlFcTRkbjdHbG5fZWRoNG8xbmk0YmRqTXpGY3NOT0J5c1dOZ0RaNDh2UUR0THdOSmJjQ1FqMmxkbDRZS0FDRTg1UzJ2dw?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxPT1l4RTdNd3YwRjlGeXhtd1VWUkdjSW5NN0NXb1B6QVp4dkpxdmw3Y0RneXdxdVRadk1fNHN0NU9Sa2kxak1CaVFPZjhzclZydUh6VmctUTFvUnFxZ08tcEY0QU42dVRLcjNIbFVGbjgzRUNqRkdTMVhuZDA3SXZ2WDhab1BxQkt3TmNNWEhrSDA2T2UwakF1U2MybEpJcGlSZnM1d1h6b2VpNXZHWXBoWmE5R0FvaWk0aU1rVjNoWUVTeEpWajd2OU5Ja3k0UFhsQWtOajR1TkJGUkk0cDJZTGVoVFF3dnl6VWM3dtIB8gFBVV95cUxOZzZHRE9pcFM3b09yZEVGQ2dudUF6NXY2SUVCUGJTeE56bUU4cTNVS3MyU3E2UFlyQnotTUlhSGdLZml0QXl3ZXp6ZEVfelhyUGVKWmJQQXUtTGlzREMwNU1MSDJURHhPUmpvdFQtNFpxY3dSc09UZ01VdWs5UG1IQncwVjlpd0I0NnFlczhZejBTSWdFTXdDTHVGby00YkVEMlFvYm5kOTNGc1Q4dEcxdUpLcmFCNVFYX2VlcDZRbXdOanFsX1d2YTc3dldRTXR3c2F0MzAyLTZKOEhOMGljU1pZZlg0ZVRyNDdhRXIwZlVRZw?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxONi1saTMzUEo5d3puOW5ESU1McDNyY29ZWjU3T2pFWjNVUVZmYnNPYUZPdmV1aUNFU3B6ODFZZnIzaTB2SnBnaW9jaTJHaU9Ub1VsR2JwSEdkWUhEY2JSbGV2bkcxaVdGX2lOYTVvSGNGOXFnNk1oQXQ3SUppN0xrWjBHem02OWJvemIxeGtZLS1GYVlVTHM2NF9wVVpTUmlkcUZWZV9kd1Fic3hhSXhjQzYwSXJ0OEV0a0djYlhBZi0?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQeUN1Q3JTemJHTUQxbVJxbC1lWXZaejNleXBTTGFJbFNReDZJNTk1VjJ0TFlKdjNqZGV5MzVsMlgwclZfRzBKYUg1aURXZl9mdXozNG9KVGVBYjE5RHc2RUpLTFRIbjhyUXYzeFU3a090VmdNWFZrdi1Kc3BxRms5SERFZk10NUVSeTRfdXBjaFYzNjdQSlE?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxNQlBuXzlzNUZ2UFVJQTZzdXMydTA3OW8yckVMNHVzaVVkc2M4RnJzU3RXWTVWdU1qb0xfbEduUHdOQmpjUkZTXzJUVnVLWlRTaGs3akZUVXJ2VTYtaUk5RzllVWhINUlHWkhwUlg5cjN0ZHR1TmhZZ20wR19hSFRCWFFmelFieHRISDVYdkxUM0oyRE1OZ3hhNURPVG9iSnYxQThkQzREbEJoUWpVNlVLQ1NPYWV3bjlRcGc2REZMWEFFX3VkV05sT3RheUpScUtHZGo4bVEtOVdOLTlh?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNOUNqVFZuZ1ptX3NGT1NHNXctTHlaUHdVUDkzUTJqZ2VadnlLTm5ocGNrTnJ3TXJfS3Y5RTRRSXpleHI2Tlg4dUJhVi04MWZZZXhEd1ZMSXotNnRhSG5HX0l5Y3J0NmhOV3FDamw5eDNSZDEwcFBLM3hzTG1qU0JkU1UzRkdKVWl3ZWtlNEtqdFdhVXRTbk9ZMHRRZ2xjZGhNcVpMcmdRb3VJcU9kYXVpQ2JrdUdOUEEx?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
