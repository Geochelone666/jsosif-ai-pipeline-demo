# VRTX Intelligence Report

- ticker: **VRTX**
- Report as_of: **2026-12-04**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/VRTX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/VRTX/key-statistics/
- AI analysis snapshot as_of: **2026-12-04**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-05T06:08:09.250364+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 2, 'ai': 13, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **17** exact headline/source/date matches; prior report **20261204T125203Z-1528874f/VRTX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 12 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 16.0%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 547.3400 |
| Return 1D (%) | 2.7386 |
| Return 1W (%) | 2.3888 |
| Return 1M (%) | -0.3096 |
| Return YTD (%) | 20.7297 |
| Return 1Y (%) | 19.6738 |
| Annualized volatility (%) | 30.3680 |
| Beta vs SPY | 0.4060 |
| Max drawdown (%) | -15.2113 |
| Sharpe (rf=0) | 0.7441 |
| Downside deviation (rf=0, %) | 19.1431 |
| Sortino (rf=0) | 1.1804 |
| Historical VaR 95% (1D, %) | 2.9471 |
| Historical ES 95% (1D, %) | 3.6624 |
| Correlation vs SPY | 0.2018 |
| Tracking error vs SPY (%) | 31.0654 |
| P/E (trailing) | 35.22 |
| P/B | 6.64 |
| EV/EBITDA | 27.24 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 27.48 |
| Gross margin (%) | 54.81 |
| Operating margin (%) | 37.79 |
| Return on equity (%) | 20.80 |
| Free cash flow yield (%) | 1.68 |
| MA50 | 527.1682 |
| Close vs MA50 (%) | 3.8264 |
| MA200 | 487.9371 |
| Close vs MA200 (%) | 12.1743 |
| RSI (14, Wilder) | 54.3421 |
| MACD (12,26) | 1.7278 |
| MACD signal (9) | 2.4075 |
| MACD histogram | -0.6797 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'VRTX': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 547.3400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.7386 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.3888 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.3096 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 20.7297 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 19.6738 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 30.3680 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.1431 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.1804 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9471 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6624 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2018 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.0654 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4060 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.2113 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7441 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 27.4808 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.8090 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7920 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 20.8020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.6846 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 35.2214 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.3421 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.6797 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.8264 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 12.1743 -> Clearly above the moving-average trend level.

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

## HEADWINDS

### VRTX Stock Continues To Slide On FDA Review Delay For Kidney Drug: Canaccord Terms It ‘Incrementally Negative’
- Summary: VRTX Stock Continues To Slide On FDA Review Delay For Kidney Drug: Canaccord Terms It ‘Incrementally Negative’
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgJBVV95cUxQOVhtQzFOWEctSHpiZWJKMV9oMUZOcHNnRzB5TXdUcU1CdDd1SUNEemo4QlEtSFFlbzNHN095N1VTWGdhMHV3RUtkSThqd1dqRWVVYmVEcEd2N0xVLUtXTFRmTmd2dmdsMjVGTDNnWFRkc1BGY3UzN3JIbzVXTWdFVzFwTUNfcHVtNlBKXy1VaG1oRTlpZ2ZnaWw2QkNhMnFnSEpHQUFaXzhpbWtsdVdMVlJtN2VSVmtoaUpmUkc2OWloV2dzZkpFYjNuT0dEMVFqZ3h1M2xkYnZlNUFsbmo0bkJzUVZYbF9yMVRrNFBlX1pFSjhwT0tRMzgtd1BrRFNxaGtac2NFcjAyN3NpUkQwN2M4NHQ2dw?oc=5>

### Vertex (VRTX) Down 2.1% Since Last Earnings Report: Can It Rebound?
- Summary: Stock fell 2.1% post-earnings, questioning rebound potential.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPZ0MwX1RCcjdHNzF4cVVxa1BkVDZ5V1ZXVTR5UE9ON1Fyd1dvWVNHUWU4NnJialkwWG84dUZGVnoyYTl2a0dkQmpMcGxJQ0pkRzZqUTRzeWY2RzZUTGpjYjJjN2I2VnNzNE5EcFpkWmV3RVpMdjBYcFR2Q3FrRFpDYTFnZVpFajVRUTYxS1B1cG8?oc=5>

### Vertex Pharmaceuticals (VRTX) Fell On An FDA Delay, Is It Still 12% Below Fair Value?
- Summary: FDA review delay caused stock drop, still 12% undervalued.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNeDRodnppRjZwNUVjLUk0OHkwNHBXY1hOUFdwLTdBRWU4YlhNbVh3TENCY3NDejJaVEY3R3pOVzlYZEFiSkctTzJlS3l0SkFEekhDeml4SHp4YkxnQlNoNEpiUldwcXhyUzYxR0ZvWFRnY2tsV1d4YzlvUnFsZVF1QmJIQThyNUxvYXNRd3h5endoR1pNc1gzQnc3WnFsZw?oc=5>

### Vertex falls on “disappointing” FDA delay on kidney drug review; Vera rises
- Summary: FDA delay on kidney drug leads Vertex shares to decline.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPM3dicmZ0cVd3UzR0a0ZJTnRoX1pEUGFCQ3RmX0JpcWtuZ2lSbGdJRjlFQ1JsTUJ6aHE0V1JJR0NNSW45LV9OZjV0STJ0RmNFWGNrR0o3X0NxS2o2SDhzdW83RHZQUzBUY1MtU2VDVVVSUDlTbG03RTN5S2lCdHE2M0lzREZVdw?oc=5>

### Vertex Stock Dips After FDA Delays PDUFA to 2027
- Summary: Vertex shares drop as FDA pushes drug review to 2027.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPd3F4bWlPOC01ZkpoT2RaamFxM2pxYmlpNlFUX0JIYmJMcWJkT1dwVUxYMG9XS1pGUEM0Tnk4Q29rZGoxc3hZMjRTcnBld1FJbDEyVG5jdEhBOXJwTm5wU3dRdDlhQ2o1VWpZSm9ITEtERmFZeE1ORHptZm4zNlc3ZWRrVzJ1dHp4c1dHdDVQWTQ3eVVwVGRnSV9GOFhNVkxIZlFqcmUzeXVKYUN6N0E?oc=5>

### Vertex Pharmaceuticals (VRTX) Gets Up To Three More Months For FDA Povetacicept Review
- Summary: Additional three-month extension for povetacicept review prolongs uncertainty.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxPT1l4RTdNd3YwRjlGeXhtd1VWUkdjSW5NN0NXb1B6QVp4dkpxdmw3Y0RneXdxdVRadk1fNHN0NU9Sa2kxak1CaVFPZjhzclZydUh6VmctUTFvUnFxZ08tcEY0QU42dVRLcjNIbFVGbjgzRUNqRkdTMVhuZDA3SXZ2WDhab1BxQkt3TmNNWEhrSDA2T2UwakF1U2MybEpJcGlSZnM1d1h6b2VpNXZHWXBoWmE5R0FvaWk0aU1rVjNoWUVTeEpWajd2OU5Ja3k0UFhsQWtOajR1TkJGUkk0cDJZTGVoVFF3dnl6VWM3dtIB8gFBVV95cUxOZzZHRE9pcFM3b09yZEVGQ2dudUF6NXY2SUVCUGJTeE56bUU4cTNVS3MyU3E2UFlyQnotTUlhSGdLZml0QXl3ZXp6ZEVfelhyUGVKWmJQQXUtTGlzREMwNU1MSDJURHhPUmpvdFQtNFpxY3dSc09UZ01VdWs5UG1IQncwVjlpd0I0NnFlczhZejBTSWdFTXdDTHVGby00YkVEMlFvYm5kOTNGc1Q4dEcxdUpLcmFCNVFYX2VlcDZRbXdOanFsX1d2YTc3dldRTXR3c2F0MzAyLTZKOEhOMGljU1pZZlg0ZVRyNDdhRXIwZlVRZw?oc=5>

## CATALYSTS

### Analysts Are Bullish on Top Healthcare Stocks: Palvella Therapeutics (PVLA), Vertex Pharmaceuticals (VRTX)
- Summary: Analysts express positive outlook for Vertex, indicating potential upside.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgJBVV95cUxOSTFDcC1VOVc3S0laNU5rRnNVLVo4U1c5UnN6TjZ2VjlmRC1uZFY3M3RVanp6ekpKRTBYLTdUVUVvUFBFUk1rd0xMallPcU5WbTBNZ1lNLU4wblJULWxYTDE5bXNhdFYzdmJmZGhQTUZ0aEstdk92M3pUaEFyV1B5Si1oNUU4eG5HTGdUYVZTc01fUFZYQ2ViRVhyendvVW9RNm5sQWJYUXZid3AwYzVoS3M2XzVmTUNWb2duODFKNzZ5QVA3VWoyTUVYX0xRVDBZd2dtRUpCQXlHSzExQlE5dGFCTGp6U2MyMUZVcG8wQnZQdXJVa0oyWUhDZnBGSkRSSjdYMElEcXBpSlUzWVZpRzNPNUsxZw?oc=5>

### Vertex Pharmaceuticals Inc Stock (VRTX) Moved Up by 3.23% on Dec 2: What Signal Does It Send?
- Summary: Vertex stock rose 3.23% on Dec 2, indicating potential positive market sentiment.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQbXdMYXNVX0ZZdFdxSlAzSWhPN3JKdi05emlkNnowZ3BXWHB0U0V2UnI3LVlBa3lwTU91Qk5qaWxaQU5NRGh4Qmh1V0wxVXVtVHVtVHMzbFpER2taaS0wTGJETlJ1M3dZcmV1dGgtc09UeDZLX0NWNnJRUS1XUjlhdGV0YTZ1cUFhYTNv?oc=5>

### Why Vertex Pharmaceuticals (NASDAQ:VRTX) Slipped Early on the Nasdaq-100: Health Care Lagged
- Summary: Vertex slipped early in Nasdaq-100, reflecting broader healthcare lag.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQVjltOXVueXM2d19yNFZBUU91cWt3UEszVTFpVWRBdUpQMnAxQXRWY0dWTGN4X1EtU3VPZTFTM2IzenFOT1ZYUTYtS3hSS0phSVhMMDhMdHFCcE5iS3cxQml2bFZOQS1EbnFHVzJXYnl2QVZTb1dqNmpSWTZKZFpuT1ZnMDlxSkUyV0pXM2FhZTRfekdHbGtzUnRZMGJueDRRN0s1ZkhSMllLNHRGOTZhUU03VDRHZG1sbEUyNXFld29XUQ?oc=5>

### Is Vertex Pharmaceuticals (VRTX) A Bargain Following The FDA Povetacicept Review Delay?
- Summary: FDA review delay may pose regulatory risk for Vertex.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxNOGh0a0IxVGZjTFdzS3NRMGxVeURsUW1OYkkwM0FFZmtjSEtpVlYtaF9QTXI0VWRQMk1NVWFRTTRLOTdpM2tiSzFHa2p0V2NGcXA3RnN2V2JxdHY2WUpEa19KVnE1RndzMDJYbVloVUFORmM3cGVnRl9aamp3VEs0SW51ZzlHNkVnU1FWNlVJc05vWnZlckptcTVjaE5FRTMyNms2SmREYklrXzdWV2Z0NUFDdFU0NTFGSU1pMHp0TlJrV2NmRlUxX0tWeXJhWFpBYnlubVBUMVA4eW52Z0ZfcnBMZXZMZVNmaWE3WtIB8gFBVV95cUxNcUs3Y1c1dDBKbTlqMGVneE9sSGR0M0J0ZThoeS1IRkhPZ0o2OEMwcUxfN3RfVzlxRjkwQ3RBNkZSZ2xOOTFUaUhFU19WUVd2a0tmdHNNNDVsbl9PTFhKSDFYVzlObUtCZ0kyaHk5YXg2UE9QUm5NdlBMN1gyZkZpQ245aW9RQmxxQ0hIRzNmQTF4RzBIMV9nRGlSYWZfM0RhWVBqWGt0UFkyRjYwamtvOENvYTB4UU9KakZJZHRBbnhjY1U3Z1BnX3RPZGVpOGgwTVNfdi1GSmtIYk11VmhsbVZhRUQ5RS13OVNZbnBELWZsUQ?oc=5>

### Analysts Offer Insights on Healthcare Companies: Capricor Therapeutics (CAPR) and Vertex Pharmaceuticals (VRTX)
- Summary: Analysts discuss Vertex among healthcare peers.
- Date: 2026-11-28 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilgJBVV95cUxOdGdxVzd0ZlFzZF9NLUswRkdUT1J4Q0ZJN2V3RFlaV19hVXB3cWdBb05uZFVjNHNoTVBKdE4zOEc0RG00cFJpMS1WM3RKV052Mzd1T0tHRzUzcElFaHFNNVo4RHJVV0xNaUhyU3k1aWJTSmtqbkJfcXp5RThGS3MxNzUtQ3dtYlN4Q2NrNUFVOGNLR2NaSnI5OFRCQjBOWUZYOU0wQ0VUUXJkTnFnbU9WVThCTEVnb1lZR3U4NG1RUVB3MF9WWndOSjlIRy1NV01ZazJTSzFGeXRqanZabXRwczNLaWZSNkJnMXE0WExCZkVqSDlNRTd3OEVuamdYQmlpNm5TYWJfbS1DcVRJVlBuWWlUaUZqQQ?oc=5>

### Vertex Faces FDA Delay for Povetacicept, Analyst Sees Likely Approval
- Summary: Vertex’s Povetacicept faces FDA delay, but analyst remains optimistic about eventual approval.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxNQlBuXzlzNUZ2UFVJQTZzdXMydTA3OW8yckVMNHVzaVVkc2M4RnJzU3RXWTVWdU1qb0xfbEduUHdOQmpjUkZTXzJUVnVLWlRTaGs3akZUVXJ2VTYtaUk5RzllVWhINUlHWkhwUlg5cjN0ZHR1TmhZZ20wR19hSFRCWFFmelFieHRISDVYdkxUM0oyRE1OZ3hhNURPVG9iSnYxQThkQzREbEJoUWpVNlVLQ1NPYWV3bjlRcGc2REZMWEFFX3VkV05sT3RheUpScUtHZGo4bVEtOVdOLTlh?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **VRTX** | **35.22** | **6.64** | **27.24** | **11.80** | **138,771,316,736.00 USD** | **19.67** |
| REGN | 22.52 | 3.05 | 16.94 | 36.30 | 105,396,813,824.00 USD | 41.65 |
| BIIB | 130.54 | 2.36 | 15.47 | 10.60 | 44,573,712,384.00 USD | 65.70 |
| AMGN | 27.69 | 18.29 | 17.20 | 8.50 | 262,531,399,680.00 USD | 46.44 |

Peers fetched as_of: 2026-12-04; VRTX reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-02-11 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-04

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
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
- https://news.google.com/rss/articles/CBMilgJBVV95cUxQOVhtQzFOWEctSHpiZWJKMV9oMUZOcHNnRzB5TXdUcU1CdDd1SUNEemo4QlEtSFFlbzNHN095N1VTWGdhMHV3RUtkSThqd1dqRWVVYmVEcEd2N0xVLUtXTFRmTmd2dmdsMjVGTDNnWFRkc1BGY3UzN3JIbzVXTWdFVzFwTUNfcHVtNlBKXy1VaG1oRTlpZ2ZnaWw2QkNhMnFnSEpHQUFaXzhpbWtsdVdMVlJtN2VSVmtoaUpmUkc2OWloV2dzZkpFYjNuT0dEMVFqZ3h1M2xkYnZlNUFsbmo0bkJzUVZYbF9yMVRrNFBlX1pFSjhwT0tRMzgtd1BrRFNxaGtac2NFcjAyN3NpUkQwN2M4NHQ2dw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPZ0MwX1RCcjdHNzF4cVVxa1BkVDZ5V1ZXVTR5UE9ON1Fyd1dvWVNHUWU4NnJialkwWG84dUZGVnoyYTl2a0dkQmpMcGxJQ0pkRzZqUTRzeWY2RzZUTGpjYjJjN2I2VnNzNE5EcFpkWmV3RVpMdjBYcFR2Q3FrRFpDYTFnZVpFajVRUTYxS1B1cG8?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNeDRodnppRjZwNUVjLUk0OHkwNHBXY1hOUFdwLTdBRWU4YlhNbVh3TENCY3NDejJaVEY3R3pOVzlYZEFiSkctTzJlS3l0SkFEekhDeml4SHp4YkxnQlNoNEpiUldwcXhyUzYxR0ZvWFRnY2tsV1d4YzlvUnFsZVF1QmJIQThyNUxvYXNRd3h5endoR1pNc1gzQnc3WnFsZw?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPM3dicmZ0cVd3UzR0a0ZJTnRoX1pEUGFCQ3RmX0JpcWtuZ2lSbGdJRjlFQ1JsTUJ6aHE0V1JJR0NNSW45LV9OZjV0STJ0RmNFWGNrR0o3X0NxS2o2SDhzdW83RHZQUzBUY1MtU2VDVVVSUDlTbG03RTN5S2lCdHE2M0lzREZVdw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPd3F4bWlPOC01ZkpoT2RaamFxM2pxYmlpNlFUX0JIYmJMcWJkT1dwVUxYMG9XS1pGUEM0Tnk4Q29rZGoxc3hZMjRTcnBld1FJbDEyVG5jdEhBOXJwTm5wU3dRdDlhQ2o1VWpZSm9ITEtERmFZeE1ORHptZm4zNlc3ZWRrVzJ1dHp4c1dHdDVQWTQ3eVVwVGRnSV9GOFhNVkxIZlFqcmUzeXVKYUN6N0E?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxPT1l4RTdNd3YwRjlGeXhtd1VWUkdjSW5NN0NXb1B6QVp4dkpxdmw3Y0RneXdxdVRadk1fNHN0NU9Sa2kxak1CaVFPZjhzclZydUh6VmctUTFvUnFxZ08tcEY0QU42dVRLcjNIbFVGbjgzRUNqRkdTMVhuZDA3SXZ2WDhab1BxQkt3TmNNWEhrSDA2T2UwakF1U2MybEpJcGlSZnM1d1h6b2VpNXZHWXBoWmE5R0FvaWk0aU1rVjNoWUVTeEpWajd2OU5Ja3k0UFhsQWtOajR1TkJGUkk0cDJZTGVoVFF3dnl6VWM3dtIB8gFBVV95cUxOZzZHRE9pcFM3b09yZEVGQ2dudUF6NXY2SUVCUGJTeE56bUU4cTNVS3MyU3E2UFlyQnotTUlhSGdLZml0QXl3ZXp6ZEVfelhyUGVKWmJQQXUtTGlzREMwNU1MSDJURHhPUmpvdFQtNFpxY3dSc09UZ01VdWs5UG1IQncwVjlpd0I0NnFlczhZejBTSWdFTXdDTHVGby00YkVEMlFvYm5kOTNGc1Q4dEcxdUpLcmFCNVFYX2VlcDZRbXdOanFsX1d2YTc3dldRTXR3c2F0MzAyLTZKOEhOMGljU1pZZlg0ZVRyNDdhRXIwZlVRZw?oc=5
- https://news.google.com/rss/articles/CBMilgJBVV95cUxOSTFDcC1VOVc3S0laNU5rRnNVLVo4U1c5UnN6TjZ2VjlmRC1uZFY3M3RVanp6ekpKRTBYLTdUVUVvUFBFUk1rd0xMallPcU5WbTBNZ1lNLU4wblJULWxYTDE5bXNhdFYzdmJmZGhQTUZ0aEstdk92M3pUaEFyV1B5Si1oNUU4eG5HTGdUYVZTc01fUFZYQ2ViRVhyendvVW9RNm5sQWJYUXZid3AwYzVoS3M2XzVmTUNWb2duODFKNzZ5QVA3VWoyTUVYX0xRVDBZd2dtRUpCQXlHSzExQlE5dGFCTGp6U2MyMUZVcG8wQnZQdXJVa0oyWUhDZnBGSkRSSjdYMElEcXBpSlUzWVZpRzNPNUsxZw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQbXdMYXNVX0ZZdFdxSlAzSWhPN3JKdi05emlkNnowZ3BXWHB0U0V2UnI3LVlBa3lwTU91Qk5qaWxaQU5NRGh4Qmh1V0wxVXVtVHVtVHMzbFpER2taaS0wTGJETlJ1M3dZcmV1dGgtc09UeDZLX0NWNnJRUS1XUjlhdGV0YTZ1cUFhYTNv?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQVjltOXVueXM2d19yNFZBUU91cWt3UEszVTFpVWRBdUpQMnAxQXRWY0dWTGN4X1EtU3VPZTFTM2IzenFOT1ZYUTYtS3hSS0phSVhMMDhMdHFCcE5iS3cxQml2bFZOQS1EbnFHVzJXYnl2QVZTb1dqNmpSWTZKZFpuT1ZnMDlxSkUyV0pXM2FhZTRfekdHbGtzUnRZMGJueDRRN0s1ZkhSMllLNHRGOTZhUU03VDRHZG1sbEUyNXFld29XUQ?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxNOGh0a0IxVGZjTFdzS3NRMGxVeURsUW1OYkkwM0FFZmtjSEtpVlYtaF9QTXI0VWRQMk1NVWFRTTRLOTdpM2tiSzFHa2p0V2NGcXA3RnN2V2JxdHY2WUpEa19KVnE1RndzMDJYbVloVUFORmM3cGVnRl9aamp3VEs0SW51ZzlHNkVnU1FWNlVJc05vWnZlckptcTVjaE5FRTMyNms2SmREYklrXzdWV2Z0NUFDdFU0NTFGSU1pMHp0TlJrV2NmRlUxX0tWeXJhWFpBYnlubVBUMVA4eW52Z0ZfcnBMZXZMZVNmaWE3WtIB8gFBVV95cUxNcUs3Y1c1dDBKbTlqMGVneE9sSGR0M0J0ZThoeS1IRkhPZ0o2OEMwcUxfN3RfVzlxRjkwQ3RBNkZSZ2xOOTFUaUhFU19WUVd2a0tmdHNNNDVsbl9PTFhKSDFYVzlObUtCZ0kyaHk5YXg2UE9QUm5NdlBMN1gyZkZpQ245aW9RQmxxQ0hIRzNmQTF4RzBIMV9nRGlSYWZfM0RhWVBqWGt0UFkyRjYwamtvOENvYTB4UU9KakZJZHRBbnhjY1U3Z1BnX3RPZGVpOGgwTVNfdi1GSmtIYk11VmhsbVZhRUQ5RS13OVNZbnBELWZsUQ?oc=5
- https://news.google.com/rss/articles/CBMilgJBVV95cUxOdGdxVzd0ZlFzZF9NLUswRkdUT1J4Q0ZJN2V3RFlaV19hVXB3cWdBb05uZFVjNHNoTVBKdE4zOEc0RG00cFJpMS1WM3RKV052Mzd1T0tHRzUzcElFaHFNNVo4RHJVV0xNaUhyU3k1aWJTSmtqbkJfcXp5RThGS3MxNzUtQ3dtYlN4Q2NrNUFVOGNLR2NaSnI5OFRCQjBOWUZYOU0wQ0VUUXJkTnFnbU9WVThCTEVnb1lZR3U4NG1RUVB3MF9WWndOSjlIRy1NV01ZazJTSzFGeXRqanZabXRwczNLaWZSNkJnMXE0WExCZkVqSDlNRTd3OEVuamdYQmlpNm5TYWJfbS1DcVRJVlBuWWlUaUZqQQ?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxNQlBuXzlzNUZ2UFVJQTZzdXMydTA3OW8yckVMNHVzaVVkc2M4RnJzU3RXWTVWdU1qb0xfbEduUHdOQmpjUkZTXzJUVnVLWlRTaGs3akZUVXJ2VTYtaUk5RzllVWhINUlHWkhwUlg5cjN0ZHR1TmhZZ20wR19hSFRCWFFmelFieHRISDVYdkxUM0oyRE1OZ3hhNURPVG9iSnYxQThkQzREbEJoUWpVNlVLQ1NPYWV3bjlRcGc2REZMWEFFX3VkV05sT3RheUpScUtHZGo4bVEtOVdOLTlh?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
