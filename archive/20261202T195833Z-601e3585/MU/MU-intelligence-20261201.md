# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:06:42.204063+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 0, 'ai': 18, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 10 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-11-28

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 731.5800 |
| Return 1D (%) | 5.9554 |
| Return 1W (%) | 16.1625 |
| Return 1M (%) | -17.3113 |
| Return YTD (%) | 156.5135 |
| Return 1Y (%) | 204.5874 |
| Annualized volatility (%) | 88.0483 |
| Beta vs SPY | 3.4915 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.7067 |
| Downside deviation (rf=0, %) | 54.8028 |
| Sortino (rf=0) | 2.7420 |
| Historical VaR 95% (1D, %) | 7.6794 |
| Historical ES 95% (1D, %) | 10.8711 |
| Correlation vs SPY | 0.5955 |
| Tracking error vs SPY (%) | 80.0207 |
| P/E (trailing) | 9.29 |
| P/B | 5.98 |
| EV/EBITDA | 7.25 |
| Revenue growth (%) | 379.30 |
| Forward P/E (estimate) | 3.59 |
| Gross margin (%) | 80.72 |
| Operating margin (%) | 74.59 |
| Return on equity (%) | 88.26 |
| Free cash flow yield (%) | 3.51 |
| MA50 | 876.0566 |
| Close vs MA50 (%) | -16.4917 |
| MA200 | 780.4707 |
| Close vs MA200 (%) | -6.2643 |
| RSI (14, Wilder) | 48.0790 |
| MACD (12,26) | -56.4527 |
| MACD signal (9) | -63.5578 |
| MACD histogram | 7.1051 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 731.5800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 5.9554 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 16.1625 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -17.3113 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 156.5135 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 204.5874 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 88.0483 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 54.8028 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.7420 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6794 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8711 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5955 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.0207 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.4915 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.7067 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.5874 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 80.7160 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 74.5860 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 88.2600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.5086 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 9.2915 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.0790 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 7.1051 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -16.4917 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.2643 -> Clearly below the moving-average trend level.

## TAILWINDS

### Micron Stock Is Rebounding, but a Rival Is Coming for the U.S. Memory Market
- Summary: Micron’s stock shows a rebound, indicating positive momentum despite competitor pressure.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE5NU0tIMEVIcm55UFBBQ3NGSFh5OFNCQlNlYTRXOVBxYXJObUJRaFRDbXZaUWdubEk0VHRmazlRRVFnZktQUFAxcHo5R0hiX1p5VEZ3b2xZS3A4dmJjZnFhUjcxallHcW9sN0pYRFp4TjVFTm1sY0E?oc=5>

### Billionaire-Led Hedge Funds Kept Gobbling Up Micron Stock in Q3
- Summary: Strong buying by hedge funds supports price.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNaEZ6LWNxYU4tRUdUM2tPLVdvVkFsb3lrcHM0dWdKNV9fbVdOYnlsNGYta0hXa3gwelhwaF9DcVB1clNtME9tM0tJT09IVTRzNzUyOEtTU3lkZ3pYMkZjZldNeGN0YjFLOHZsUEJ4ai01NjVobmphU2wxaHZxZDZQYTgtTlN3clVZdVFwQmRlUG1YRUpOTWx1Y21XSUtpdw?oc=5>

### Micron Technology (MU) Is Part Of New Long Term DRAM Supply Talks
- Summary: Micron joins long‑term DRAM supply negotiations, securing future demand.
- Date: 2026-11-30 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOM1pMZkIxRXl6Q3VNVmcxSDNiMzVNb3RiZW9hZUdVcEVGMGpBR3hSSlFyUjFaR2liRHBjWU5VMmhMeDNIQU5wWTJPWHNRYjFHdWc0Z2MyT3NfSjJhSVh4UXY3Sjlxak5EVm12VlA0aVJBNHNDSTl2R0tUc19Oa3BFYkFoR2FfVmh4eUJ5c3c1M3RSQ3hrTFE?oc=5>

### Nvidia Soared on Monday, but Micron Could Outperform It in 2027
- Summary: Micron projected to outperform Nvidia in 2027, indicating strong future growth.
- Date: 2026-11-30 | Impact: high | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxOYTZ1SWpJVG5nQ2pvYTRLVnN3VlNHd3Z3MmpMTGQ0czNmSmlGalhTcXRaNkV3T2d4UUgyV29LNTBQOEJmd2dTZkdEeDU4Zk4zVl9oX2tGbFpaMU5mZl92ZjM1U1BQLXZHY2VmUGVCZ0wwbHZCeXRxZFBCUzFXOFZPX0hOQkNCUEhaSF95ZE14M2VINmROSGo3N25yYV9oWnVUX1ZkU1RQMi1GQTU4bkhJVlMyMW9ZUGd6RUFlSHVwOE5HQ05TWkxQdXQ3ZFJua19ibXJNMTBWU0JMMkNnN1E?oc=5>

### Micron Technology (MU) is Officially the #10 Stock Among Hedge Funds
- Summary: Hedge funds rank MU 10th, indicating confidence in its prospects.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNZl9hcGxscE4wOHhvd0NBbG9HSExKQi1PNkpvM3V2Mkw2WkJMa3dBdFlFT0RSMnU0X01VWTZxWGsxR0xxLWRRWHczUndzaThxUG5sdTJIeEFBOUQ3Z182cmFrYlVXbWRSNnNaZWc1WUo5QWdGOU1uWHNtVXlWbFV0aFRGRVk2NXpORFlJZHM5cENBa2pmc1pxTjRybWg2MFIy?oc=5>

### Micron Stock Surges Again Tuesday: What's Going On?
- Summary: MU shares surged, reflecting positive market sentiment.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPSUZqUTd0RnVFZ2JDNkFraXVJMTZvZHdBRHR1ZzhCalVUaEJpZmpudm9vWF9QRElSdDFoSVNNS01UT0I4Rjg5Q015LTdLMDZvTG0xS3NmQVlEZ2xtak1wWkVFeUM5cEM0eHlRbjE0RDN1X0kzSDI3NlAyYXFVMHFBSXc5SmJKeEJlbDh0T2xYYWFaSWZuOXMwTEIyUlN6RUQzUWdv?oc=5>

### Micron, Sandisk, or SK Hynix? One Memory Stock Stands Out Under 4 Times Earnings
- Summary: MU stands out with earnings multiple above peers.
- Date: 2026-12-01 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxQOUp6RVhPMzJRaDR1cUtpZE84OWRFWlQ2cGVEUmlpazJmcURrbjJvWS1QaHI0eF8tYlFCYU5xWURnSm9XV1dISTUxN3hSbF9GM2NZbnpSV0pKUlpJNE5tYVFNb1hfRjVaQlpiaE9zZm9ZSnJqQWVLajhzTXIxYWpFVFA0MVNmbWNvck12MEpJYndFR2g5RGNrUVZwdFN4MHFSYUxTU0tBNGVxUzI1TzhpWFJGSHVCbndYWEFNeg?oc=5>

## HEADWINDS

### Why Micron Stock Moved on Monday
- Summary: Unspecified stock movement on Monday, likely negative or uncertain.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQekZkbTVqMkM2bG96eEFGVWI2SHVxZUxTellTVWh1dmlUaE1XSUtOVEJCM3Z1MnpiQlRhWWlsN1NlSVR5OGlGd2pORzlwcERLNTRBR2VsX1hMN0E1OGk2NmZ0LUx2V1FvQWpqSDktRTMzRjJQS0tQdVdyM0xjUFFmMzZaejlVd3JNREZfd204bFgxWkZfLVhHR1pmX3Mza3d5UGp5WkhZYVVJWTVScU82WWczRHA5dGhS?oc=5>

### China Is Claiming More of the Memory Market. What That Means for Micron Stock.
- Summary: China's market share gains threaten MU's position.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPQTE2OVctNTRHTUQzOFF6c1BycngxbTlzNGpUVFRtQmhjUVhXZWp5eHVVNWRTbUE2ODZVZ3ZjVEdIT1RqNmFVenRTQW5yS3lYS2tjdE11QmZQa3JFWjJENWRsWkFwLWJkT3o3TG5DZTZZYzF2N18yNmtoZ2w3TjhwM0NXby1MUQ?oc=5>

### This Is Bad News for Micron Technology's Stock
- Summary: Negative news impacts MU's stock performance.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQdS1UUC1aQ1hNeV9MMHNiMmhXMUFOTDVSaGtOaTBOa2Y2UlkxbE1wcWplX21hc01DWXd4VmxLQzdWVWZaOHowRTJvVzdGOGVtVHF0aldKeHBxNFc5N1d5R0pNd3ZScHo3VUFDTWlvZ1FVUTliY0F1VzBGNEFoN1h2MmRadjRlYTA5Q3pnejE0YTE0Vk0?oc=5>

## CATALYSTS

### Micron Stock Rises 4% as Chipmakers Rebound Ahead of Key December Earnings
- Summary: Micron shares up 4% amid broader chipmaker rebound, ahead of December earnings.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxONmRVM05UekM0Z3VoS2hRSm1BQWJ1WmlNM0hpV21hczFKNkt3WlAyams5MlJ0ZTkzNkk4bUtKWjlPaWFJbDZiU2d6RnJQQ08tczV2UUhhUDV4VDMzR0VJUTJ2bmJCQ2dzb08xcDk2azViWS1TQ2N4QllSemQ5a0hHa1ZPa0FEbktBVHZaM0NIbnFFMl9KdUVOWFlIUTZSUE1EcXAxMkZJR2ZwbngweUJkRHJLMjZoQy1FRHZKYTZ1c3FjcENY?oc=5>

### The Bottom Is Not Close To Being In For Micron (NASDAQ:MU)
- Summary: Micron’s price remains far from bottom, indicating potential downside.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxOWGZPbGNqbXZ6V3RfZlJCRmx3T2FDdGtaNklLdlV6YUlLcjhlUlIwV1dlUWdRbWlxQ3MxX2tMY1ZmRmtwZjJyQjVfZmJzY3BOMTk5QUpocDBfcmZycVY0eUFQdlZGRTd5OWNCdzNoZVJCckpWLXNNS190SVVWUklXbDV5ekpoMzF6ejZNSVdvc0I?oc=5>

### Memory chip stocks Micron, SK Hynix, and Sandisk extend gains ahead of Huang hearings
- Summary: Micron shares rise along with peers as market anticipates upcoming industry hearings, boosting short‑term visibility.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi6gFBVV95cUxNcGdKaDhXcENXUUVoT20yT05OZmhreVlkcTFqSFpzeFRpenI2WkFzaGIzYXZIVUw5SUptemFlOVU3ZVYxYm10eXpVbTE1ZW9Cb1hVMGh6M21tLUItVlliSnNKRThOdi16RE1tSE94RF9IWkhhc29uVjhEd0ROVnJUMEdPVElYa3hsYmxzYVhKSVpTSllQTmNlaHBUQmR5M3JsSjBFWVNjcTllcGJlQk9XSDhyLTV0eTlmZ2VSbF9XWEFCRVdwWnpNUEp3b3IxTVFzRXd6NVRhTTBNaWJWd2cwdHJEX0V2cU1GUnc?oc=5>

### Micron (NASDAQ: MU) stock rises as AI memory demand strengthens growth outlook
- Summary: Micron’s stock climbs on stronger AI demand, enhancing growth expectations and short‑term market sentiment.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQRlI0ZkJGZktkY1BKUFhlWUVHU0taZmdWU2pScko3bmVlRktfLWhzdTU5LXFOeFViOUtLSGI5dWlWMjZLQU9abVZiaVhCbmdqSWtEa0toT25QZVdWME50Q1hLSWdlVTNSYWpwVFk1T3hDcW1rZktpUFVKZVpWRDhCdEFydUVoUXA5WktJei1zMEVPamVnbHhv?oc=5>

### Nvidia and Micron Both Look Cheap. Only 1 Is.
- Summary: Analysts compare valuations, noting Micron appears undervalued relative to Nvidia, supporting a positive short‑term outlook.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQaTZXU2NvSTM0MF9ZVFprbXYxTFNES2V5UzhKUzhtZmZ6ZmNGOWV5M3U2d3ZLVjRmenh2aGJHZldjZnF6VG80WXh3emNaN29UQ3dqa2kzODJxQ01qclpFVmMyRFZnS2hQRzJNQWg5b3JLaDZlVXctcHFYa2pGeERDY0stdzJ0RlNyeUYzVHY4NA?oc=5>

### Micron at UBS tech conference: ai demand boosts visibility
- Summary: Micron’s presence at UBS conference highlights AI demand, improving short‑term visibility and investor perception.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNUTdybW9uanlvendGeDlZR25mNWh0V3NOLTB3Y05LTUQxRVY3MGEyTnRiT1p3SGZlRElzU212b1BLWHVCcnhZeHFma2dILThkcFN4ekZBbHE5bWh2ZzB3cnRnVmxSX0hqZFJwSWs3NEVILWdpR2NjT2xORHpaWUhDNHJxU2w5MzBwOGR3MlV0c2p1dUQ1aDRoOEw5RDFEeEJoUHBhQk12a3pUSzhULTV6ZGNNVQ?oc=5>

### Micron: I Called The Peak At $1,088; At $647, I'm Upgrading To Buy (NASDAQ:MU)
- Summary: Analyst upgrades Micron to buy, citing strong outlook.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNU280RW1wQmdwN012M3l5XzVPRTQ4eVp1QTYtSTc0Qk5VV2RwMU0yNWdiUWNfVXhkVEhwY0R4Q3l0M2t6SXZGUjNoemxNSXktQmhRNXB6cG5yc3BvcmhyQndDTnNicDJaUlppS0E3RGFOekR2STh2blJnZHBxLWlHYzFSYVZVeHFLcG5yM0ZfVEVIamFSRFpPeGY0azV3NUVTQUE?oc=5>

### Forget NVIDIA, Micron Could Be the AI Stock Winner in 2027
- Summary: Prediction that Micron will lead AI market by 2027.
- Date: 2026-12-01 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxPTW1aT1hPTXoxSS1rc3NJLUJVVkJQRFJ5R0JFSi15UmFHVGllSEJhRFZfb1phaDlVdExsTy1Vay1KQXN3X1dBeXdhWlFsRjNNdENEajJaejFkYXBmYXpwcjVHNzk2TFZjVU9DTFA5OGRidy1pZTBMMndONjA3ZmJaOWczTnpPSk9YVmd4aENWb2lQVTlRMktOQXVuQzkwbVJDTHhxVnVVTFQzRTBNY2QxRXREaw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **9.29** | **5.98** | **7.25** | **379.30** | **830,544,871,424.00 USD** | **204.59** |
| WDC | 11.03 | 13.15 | 19.94 | 55.50 | 123,055,022,080.00 USD | 106.59 |
| STX | 30.80 | 39.07 | 23.47 | 61.00 | 134,818,938,880.00 USD | 121.08 |
| NXPI | 20.11 | 5.56 | 14.02 | 19.30 | 67,149,438,976.00 USD | 37.87 |

Peers fetched as_of: 2026-12-01; MU reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-30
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
- Filing date: 2026-10-09
- Revenue (latest available single quarter): 8,440,000,000.00 USD; period 2018-06-01/2018-08-30; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 28,243,000,000.00 USD; period 2026-02-27/2026-05-28; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMidkFVX3lxTE5NU0tIMEVIcm55UFBBQ3NGSFh5OFNCQlNlYTRXOVBxYXJObUJRaFRDbXZaUWdubEk0VHRmazlRRVFnZktQUFAxcHo5R0hiX1p5VEZ3b2xZS3A4dmJjZnFhUjcxallHcW9sN0pYRFp4TjVFTm1sY0E?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNaEZ6LWNxYU4tRUdUM2tPLVdvVkFsb3lrcHM0dWdKNV9fbVdOYnlsNGYta0hXa3gwelhwaF9DcVB1clNtME9tM0tJT09IVTRzNzUyOEtTU3lkZ3pYMkZjZldNeGN0YjFLOHZsUEJ4ai01NjVobmphU2wxaHZxZDZQYTgtTlN3clVZdVFwQmRlUG1YRUpOTWx1Y21XSUtpdw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOM1pMZkIxRXl6Q3VNVmcxSDNiMzVNb3RiZW9hZUdVcEVGMGpBR3hSSlFyUjFaR2liRHBjWU5VMmhMeDNIQU5wWTJPWHNRYjFHdWc0Z2MyT3NfSjJhSVh4UXY3Sjlxak5EVm12VlA0aVJBNHNDSTl2R0tUc19Oa3BFYkFoR2FfVmh4eUJ5c3c1M3RSQ3hrTFE?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxOYTZ1SWpJVG5nQ2pvYTRLVnN3VlNHd3Z3MmpMTGQ0czNmSmlGalhTcXRaNkV3T2d4UUgyV29LNTBQOEJmd2dTZkdEeDU4Zk4zVl9oX2tGbFpaMU5mZl92ZjM1U1BQLXZHY2VmUGVCZ0wwbHZCeXRxZFBCUzFXOFZPX0hOQkNCUEhaSF95ZE14M2VINmROSGo3N25yYV9oWnVUX1ZkU1RQMi1GQTU4bkhJVlMyMW9ZUGd6RUFlSHVwOE5HQ05TWkxQdXQ3ZFJua19ibXJNMTBWU0JMMkNnN1E?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNZl9hcGxscE4wOHhvd0NBbG9HSExKQi1PNkpvM3V2Mkw2WkJMa3dBdFlFT0RSMnU0X01VWTZxWGsxR0xxLWRRWHczUndzaThxUG5sdTJIeEFBOUQ3Z182cmFrYlVXbWRSNnNaZWc1WUo5QWdGOU1uWHNtVXlWbFV0aFRGRVk2NXpORFlJZHM5cENBa2pmc1pxTjRybWg2MFIy?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPSUZqUTd0RnVFZ2JDNkFraXVJMTZvZHdBRHR1ZzhCalVUaEJpZmpudm9vWF9QRElSdDFoSVNNS01UT0I4Rjg5Q015LTdLMDZvTG0xS3NmQVlEZ2xtak1wWkVFeUM5cEM0eHlRbjE0RDN1X0kzSDI3NlAyYXFVMHFBSXc5SmJKeEJlbDh0T2xYYWFaSWZuOXMwTEIyUlN6RUQzUWdv?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxQOUp6RVhPMzJRaDR1cUtpZE84OWRFWlQ2cGVEUmlpazJmcURrbjJvWS1QaHI0eF8tYlFCYU5xWURnSm9XV1dISTUxN3hSbF9GM2NZbnpSV0pKUlpJNE5tYVFNb1hfRjVaQlpiaE9zZm9ZSnJqQWVLajhzTXIxYWpFVFA0MVNmbWNvck12MEpJYndFR2g5RGNrUVZwdFN4MHFSYUxTU0tBNGVxUzI1TzhpWFJGSHVCbndYWEFNeg?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQekZkbTVqMkM2bG96eEFGVWI2SHVxZUxTellTVWh1dmlUaE1XSUtOVEJCM3Z1MnpiQlRhWWlsN1NlSVR5OGlGd2pORzlwcERLNTRBR2VsX1hMN0E1OGk2NmZ0LUx2V1FvQWpqSDktRTMzRjJQS0tQdVdyM0xjUFFmMzZaejlVd3JNREZfd204bFgxWkZfLVhHR1pmX3Mza3d5UGp5WkhZYVVJWTVScU82WWczRHA5dGhS?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPQTE2OVctNTRHTUQzOFF6c1BycngxbTlzNGpUVFRtQmhjUVhXZWp5eHVVNWRTbUE2ODZVZ3ZjVEdIT1RqNmFVenRTQW5yS3lYS2tjdE11QmZQa3JFWjJENWRsWkFwLWJkT3o3TG5DZTZZYzF2N18yNmtoZ2w3TjhwM0NXby1MUQ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQdS1UUC1aQ1hNeV9MMHNiMmhXMUFOTDVSaGtOaTBOa2Y2UlkxbE1wcWplX21hc01DWXd4VmxLQzdWVWZaOHowRTJvVzdGOGVtVHF0aldKeHBxNFc5N1d5R0pNd3ZScHo3VUFDTWlvZ1FVUTliY0F1VzBGNEFoN1h2MmRadjRlYTA5Q3pnejE0YTE0Vk0?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPUzRocmFRTjJ5V0Y4Q21zeUhFa1FuZTJ2bU9jR3dGSVBiaDJfdmxIMkhzTEwzT0FyOTlzTmhQZTZqZ2pkTzc0OFFYYl9tOWNWQnk1MHg1MmZ2QnExLXRZVXVZVVJxUkdUOVMwT0ZTWHlDYTFXWUI3ZTJMbGxFYjlpUm5kb2kwaHp5RHlRRTQ4dVBTMEpiX3VmaFJPdERWaEk?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxONmRVM05UekM0Z3VoS2hRSm1BQWJ1WmlNM0hpV21hczFKNkt3WlAyams5MlJ0ZTkzNkk4bUtKWjlPaWFJbDZiU2d6RnJQQ08tczV2UUhhUDV4VDMzR0VJUTJ2bmJCQ2dzb08xcDk2azViWS1TQ2N4QllSemQ5a0hHa1ZPa0FEbktBVHZaM0NIbnFFMl9KdUVOWFlIUTZSUE1EcXAxMkZJR2ZwbngweUJkRHJLMjZoQy1FRHZKYTZ1c3FjcENY?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxOWGZPbGNqbXZ6V3RfZlJCRmx3T2FDdGtaNklLdlV6YUlLcjhlUlIwV1dlUWdRbWlxQ3MxX2tMY1ZmRmtwZjJyQjVfZmJzY3BOMTk5QUpocDBfcmZycVY0eUFQdlZGRTd5OWNCdzNoZVJCckpWLXNNS190SVVWUklXbDV5ekpoMzF6ejZNSVdvc0I?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxNcGdKaDhXcENXUUVoT20yT05OZmhreVlkcTFqSFpzeFRpenI2WkFzaGIzYXZIVUw5SUptemFlOVU3ZVYxYm10eXpVbTE1ZW9Cb1hVMGh6M21tLUItVlliSnNKRThOdi16RE1tSE94RF9IWkhhc29uVjhEd0ROVnJUMEdPVElYa3hsYmxzYVhKSVpTSllQTmNlaHBUQmR5M3JsSjBFWVNjcTllcGJlQk9XSDhyLTV0eTlmZ2VSbF9XWEFCRVdwWnpNUEp3b3IxTVFzRXd6NVRhTTBNaWJWd2cwdHJEX0V2cU1GUnc?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQRlI0ZkJGZktkY1BKUFhlWUVHU0taZmdWU2pScko3bmVlRktfLWhzdTU5LXFOeFViOUtLSGI5dWlWMjZLQU9abVZiaVhCbmdqSWtEa0toT25QZVdWME50Q1hLSWdlVTNSYWpwVFk1T3hDcW1rZktpUFVKZVpWRDhCdEFydUVoUXA5WktJei1zMEVPamVnbHhv?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQaTZXU2NvSTM0MF9ZVFprbXYxTFNES2V5UzhKUzhtZmZ6ZmNGOWV5M3U2d3ZLVjRmenh2aGJHZldjZnF6VG80WXh3emNaN29UQ3dqa2kzODJxQ01qclpFVmMyRFZnS2hQRzJNQWg5b3JLaDZlVXctcHFYa2pGeERDY0stdzJ0RlNyeUYzVHY4NA?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNUTdybW9uanlvendGeDlZR25mNWh0V3NOLTB3Y05LTUQxRVY3MGEyTnRiT1p3SGZlRElzU212b1BLWHVCcnhZeHFma2dILThkcFN4ekZBbHE5bWh2ZzB3cnRnVmxSX0hqZFJwSWs3NEVILWdpR2NjT2xORHpaWUhDNHJxU2w5MzBwOGR3MlV0c2p1dUQ1aDRoOEw5RDFEeEJoUHBhQk12a3pUSzhULTV6ZGNNVQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNU280RW1wQmdwN012M3l5XzVPRTQ4eVp1QTYtSTc0Qk5VV2RwMU0yNWdiUWNfVXhkVEhwY0R4Q3l0M2t6SXZGUjNoemxNSXktQmhRNXB6cG5yc3BvcmhyQndDTnNicDJaUlppS0E3RGFOekR2STh2blJnZHBxLWlHYzFSYVZVeHFLcG5yM0ZfVEVIamFSRFpPeGY0azV3NUVTQUE?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPTW1aT1hPTXoxSS1rc3NJLUJVVkJQRFJ5R0JFSi15UmFHVGllSEJhRFZfb1phaDlVdExsTy1Vay1KQXN3X1dBeXdhWlFsRjNNdENEajJaejFkYXBmYXpwcjVHNzk2TFZjVU9DTFA5OGRidy1pZTBMMndONjA3ZmJaOWczTnpPSk9YVmd4aENWb2lQVTlRMktOQXVuQzkwbVJDTHhxVnVVTFQzRTBNY2QxRXREaw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
