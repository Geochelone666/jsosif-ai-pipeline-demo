# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:28:58.941389+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 0, 'ai': 15, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 8 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 690.4600 |
| Return 1D (%) | 6.7254 |
| Return 1W (%) | -2.4361 |
| Return 1M (%) | -21.9590 |
| Return YTD (%) | 142.0956 |
| Return 1Y (%) | 192.3056 |
| Annualized volatility (%) | 88.0594 |
| Beta vs SPY | 3.4822 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.6451 |
| Downside deviation (rf=0, %) | 54.9123 |
| Sortino (rf=0) | 2.6382 |
| Historical VaR 95% (1D, %) | 7.6856 |
| Historical ES 95% (1D, %) | 10.8711 |
| Correlation vs SPY | 0.5942 |
| Tracking error vs SPY (%) | 80.0491 |
| P/E (trailing) | 9.29 |
| P/B | 5.64 |
| EV/EBITDA | 6.83 |
| Revenue growth (%) | 379.30 |
| Forward P/E (estimate) | 3.38 |
| Gross margin (%) | 80.72 |
| Operating margin (%) | 74.59 |
| Return on equity (%) | 88.26 |
| Free cash flow yield (%) | 3.72 |
| MA50 | 882.3010 |
| Close vs MA50 (%) | -21.7433 |
| MA200 | 778.8696 |
| Close vs MA200 (%) | -11.3510 |
| RSI (14, Wilder) | 44.4380 |
| MACD (12,26) | -64.8216 |
| MACD signal (9) | -65.3341 |
| MACD histogram | 0.5125 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 690.4600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 6.7254 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.4361 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -21.9590 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 142.0956 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 192.3056 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 88.0594 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 54.9123 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.6382 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6856 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8711 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5942 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.0491 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.4822 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.6451 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.3847 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 80.7160 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 74.5860 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 88.2600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.7186 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 9.2891 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.4380 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.5125 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -21.7433 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -11.3510 -> Clearly below the moving-average trend level.

## TAILWINDS

### Billionaire-Led Hedge Funds Kept Gobbling Up Micron Stock in Q3
- Summary: Strong buying by hedge funds supports price.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNaEZ6LWNxYU4tRUdUM2tPLVdvVkFsb3lrcHM0dWdKNV9fbVdOYnlsNGYta0hXa3gwelhwaF9DcVB1clNtME9tM0tJT09IVTRzNzUyOEtTU3lkZ3pYMkZjZldNeGN0YjFLOHZsUEJ4ai01NjVobmphU2wxaHZxZDZQYTgtTlN3clVZdVFwQmRlUG1YRUpOTWx1Y21XSUtpdw?oc=5>

### Micron Stock Is Rebounding, but a Rival Is Coming for the U.S. Memory Market
- Summary: Micron’s stock shows a rebound, indicating positive momentum despite competitor pressure.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE5NU0tIMEVIcm55UFBBQ3NGSFh5OFNCQlNlYTRXOVBxYXJObUJRaFRDbXZaUWdubEk0VHRmazlRRVFnZktQUFAxcHo5R0hiX1p5VEZ3b2xZS3A4dmJjZnFhUjcxallHcW9sN0pYRFp4TjVFTm1sY0E?oc=5>

### Micron Technology (MU) Is Part Of New Long Term DRAM Supply Talks
- Summary: Micron joins long‑term DRAM supply negotiations, securing future demand.
- Date: 2026-11-30 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOM1pMZkIxRXl6Q3VNVmcxSDNiMzVNb3RiZW9hZUdVcEVGMGpBR3hSSlFyUjFaR2liRHBjWU5VMmhMeDNIQU5wWTJPWHNRYjFHdWc0Z2MyT3NfSjJhSVh4UXY3Sjlxak5EVm12VlA0aVJBNHNDSTl2R0tUc19Oa3BFYkFoR2FfVmh4eUJ5c3c1M3RSQ3hrTFE?oc=5>

### Nvidia Soared on Monday, but Micron Could Outperform It in 2027
- Summary: Micron projected to outperform Nvidia in 2027, indicating strong future growth.
- Date: 2026-11-30 | Impact: high | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxOYTZ1SWpJVG5nQ2pvYTRLVnN3VlNHd3Z3MmpMTGQ0czNmSmlGalhTcXRaNkV3T2d4UUgyV29LNTBQOEJmd2dTZkdEeDU4Zk4zVl9oX2tGbFpaMU5mZl92ZjM1U1BQLXZHY2VmUGVCZ0wwbHZCeXRxZFBCUzFXOFZPX0hOQkNCUEhaSF95ZE14M2VINmROSGo3N25yYV9oWnVUX1ZkU1RQMi1GQTU4bkhJVlMyMW9ZUGd6RUFlSHVwOE5HQ05TWkxQdXQ3ZFJua19ibXJNMTBWU0JMMkNnN1E?oc=5>

## HEADWINDS

### This Is Bad News for Micron Technology's Stock
- Summary: Negative news affecting Micron’s stock performance.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQdS1UUC1aQ1hNeV9MMHNiMmhXMUFOTDVSaGtOaTBOa2Y2UlkxbE1wcWplX21hc01DWXd4VmxLQzdWVWZaOHowRTJvVzdGOGVtVHF0aldKeHBxNFc5N1d5R0pNd3ZScHo3VUFDTWlvZ1FVUTliY0F1VzBGNEFoN1h2MmRadjRlYTA5Q3pnejE0YTE0Vk0?oc=5>

### Why Micron Stock Moved on Monday
- Summary: Unspecified stock movement on Monday, likely negative or uncertain.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQekZkbTVqMkM2bG96eEFGVWI2SHVxZUxTellTVWh1dmlUaE1XSUtOVEJCM3Z1MnpiQlRhWWlsN1NlSVR5OGlGd2pORzlwcERLNTRBR2VsX1hMN0E1OGk2NmZ0LUx2V1FvQWpqSDktRTMzRjJQS0tQdVdyM0xjUFFmMzZaejlVd3JNREZfd204bFgxWkZfLVhHR1pmX3Mza3d5UGp5WkhZYVVJWTVScU82WWczRHA5dGhS?oc=5>

### Micron and SK Hynix Post the Same 80% Margins. Why Is One So Much Cheaper?
- Summary: Micron faces margin pressure due to cheaper competitor SK Hynix.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQODBuc29YcDlsUkUzaHFPb3J0QlJBbndybmNQcy1ORnctTV8xVDNxbVNPeldfSDR2WTRrSFp1NzlmWi14WmxvTWV4bE1OenR4aERCQnNWOU9yOFdjWnBWY1VDMGFCaUVlOEdHa3JrWXVZNHpUZk5LcGVxbE42bDZ2OGdIOUV4S2xzZ2tIMnh1ejYwMFZPREMyVlAxN0JKQks1NVp6U3NpeGZXajU4WHVvenFidEI?oc=5>

## CATALYSTS

### Micron Technology (MU) Dropped, So What Is Drawing Attention Now?
- Summary: Micron’s recent decline prompts analysis of underlying factors affecting its market trajectory.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxONEhmZjdQYXZtRENTeXQ5QVhoTlU5QjlPTlBsTzA1eGFtWmJLQl8xSkx3YlJiVzg4THJ6VF9fWjFyTnZPVGJObUZkVEhJZzdFdzMxd1JfYkRhTWQ2S2Z3T1pUTHJjeGotQjFOc0xCZlJjUUMxZllVV3J1aDF6NENwSUZiUnBEbVdNTE5raHBmc19Gams3cmtPMUdQeEFzRXRSdFNz?oc=5>

### Micron Stock Rises 4% as Chipmakers Rebound Ahead of Key December Earnings
- Summary: Micron shares up 4% amid broader chipmaker rebound, ahead of December earnings.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxONmRVM05UekM0Z3VoS2hRSm1BQWJ1WmlNM0hpV21hczFKNkt3WlAyams5MlJ0ZTkzNkk4bUtKWjlPaWFJbDZiU2d6RnJQQ08tczV2UUhhUDV4VDMzR0VJUTJ2bmJCQ2dzb08xcDk2azViWS1TQ2N4QllSemQ5a0hHa1ZPa0FEbktBVHZaM0NIbnFFMl9KdUVOWFlIUTZSUE1EcXAxMkZJR2ZwbngweUJkRHJLMjZoQy1FRHZKYTZ1c3FjcENY?oc=5>

### Memory chip stocks Micron, SK Hynix, and Sandisk extend gains ahead of Nvidia's Huang hearings
- Summary: Micron and peers gain as market anticipates Nvidia hearings.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi6gFBVV95cUxNcGdKaDhXcENXUUVoT20yT05OZmhreVlkcTFqSFpzeFRpenI2WkFzaGIzYXZIVUw5SUptemFlOVU3ZVYxYm10eXpVbTE1ZW9Cb1hVMGh6M21tLUItVlliSnNKRThOdi16RE1tSE94RF9IWkhhc29uVjhEd0ROVnJUMEdPVElYa3hsYmxzYVhKSVpTSllQTmNlaHBUQmR5M3JsSjBFWVNjcTllcGJlQk9XSDhyLTV0eTlmZ2VSbF9XWEFCRVdwWnpNUEp3b3IxTVFzRXd6NVRhTTBNaWJWd2cwdHJEX0V2cU1GUnc?oc=5>

### Micron Stock Has Fallen About 47% Since June. Here's My Price Target for the End of 2030.
- Summary: Micron shares down 47% since June; analyst sets 2030 target.
- Date: 2026-11-29 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxNTkdNRGFfQ3o3Z2NLRGpESEV0MWo4Zml3bU1SWTNUNFBCMzJWRFhibFdYRjQwTFU0SUFzaXRZaDY5LTlieXFsZXRvRmUyYWpvamoxMlJ1cEhid3FBbHM5NVJLa2trYzdHR2R1T0d4NFdORWRXSG1vcFpKV1dBUC12OVdRT2N1MHJLcUg5VXQtaGZPT01iU3UxZl9FdTJEZnlHVFlabXZHbzM3TEF3dXdLQU5KWUY5SnZkSkdzVkFMOGJjcmhnb0ROYg?oc=5>

### The Bottom Is Not Close To Being In For Micron (NASDAQ:MU)
- Summary: Micron’s price remains far from bottom, indicating potential downside.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxOWGZPbGNqbXZ6V3RfZlJCRmx3T2FDdGtaNklLdlV6YUlLcjhlUlIwV1dlUWdRbWlxQ3MxX2tMY1ZmRmtwZjJyQjVfZmJzY3BOMTk5QUpocDBfcmZycVY0eUFQdlZGRTd5OWNCdzNoZVJCckpWLXNNS190SVVWUklXbDV5ekpoMzF6ejZNSVdvc0I?oc=5>

### Micron’s CEO Security Bill Just Jumped 2,000%. Here’s What It Really Means for MU Stock.
- Summary: CEO security stake increase may signal confidence in company prospects.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxORVh5Y0V2dkdkSjJTWDkwZExSem5KcndZWlBxTlh2NGNzN0NuZnhEYTYyUWtxUzM1M0RCRUo4cnF2UFZOOHQ2WjFzUWg0c25LelBWOVlvMUYycXJXNk9tMHRMd2otYTBnMzItOU9qdzRhS2FhNHRlcXlxM1NSREVqdkwtTGJ2VnNndnhBa1Z6VjJTODhZMWZOMg?oc=5>

### Weekly Recap: 2027–28 supply outlook and Micron shares, analyst targets
- Summary: Micron’s supply outlook and analyst targets discussed, indicating potential future performance.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxPUHJaU2ljR3ZzQnhVTmZkbXdsVVAwcTQ1ZXpJalFSZUdReDR1VVNUT1pjOXphSEYzOFRUQXhKVGRfOTRQclZwSGllb3BXM21qLVdyOXJfMnRUd2d3aVY1LTdpUXJ3MklGWHl0enIxelVjV3o4XzdxOXVKbzFmdXNZWTMteW1KaXFrNzQwZTJ6VURBUG9wR2VrWDdyMW5qMm5icm1ycHhOY2ZEUS1UbzRMSEZGT0pwa3FpSEFObGxCckU2cHpMRGZ4Mm40WQ?oc=5>

## RISKS

### Micron Stock at Risk as GF Flags 2027 DRAM Price Cuts and a Death Cross Nears
- Summary: Potential price cuts and technical signals threaten value.
- Date: 2026-11-28 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQQ3ZNQTh4bFpwcnNrVndzSHNyRWhMOUdJVmhpR3RDMzR2SThNZjBsbXMxYWhON05zaXZkR2hvYVZaaGlZWlRsd2xWUnNEX015ZWNWV1YydjExdGpLU1IwRXpJUUVJZzlEWFpkYmVoVUxObDl1c3NBNG1PU0E1UHVQTl9La0RoQ0JpS1BhMG03Y2pSeGIzME5qWjcwamNybmJSWEx5dUh0am0wZENvclEyUjNaS1B6ejdRNEx5TmdyNlJ3dTFaNGpJalQ2ZzFCQU0?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **9.29** | **5.64** | **6.83** | **379.30** | **783,626,731,520.00 USD** | **192.31** |
| WDC | 11.55 | 13.13 | 19.01 | 55.50 | 122,873,487,360.00 USD | 97.29 |
| STX | 30.19 | 38.30 | 22.29 | 61.00 | 132,178,984,960.00 USD | 104.89 |
| NXPI | 20.57 | 5.45 | 13.44 | 19.30 | 65,887,911,936.00 USD | 34.56 |

Peers fetched as_of: 2026-11-30; MU reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-30
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMingFBVV95cUxNaEZ6LWNxYU4tRUdUM2tPLVdvVkFsb3lrcHM0dWdKNV9fbVdOYnlsNGYta0hXa3gwelhwaF9DcVB1clNtME9tM0tJT09IVTRzNzUyOEtTU3lkZ3pYMkZjZldNeGN0YjFLOHZsUEJ4ai01NjVobmphU2wxaHZxZDZQYTgtTlN3clVZdVFwQmRlUG1YRUpOTWx1Y21XSUtpdw?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE5NU0tIMEVIcm55UFBBQ3NGSFh5OFNCQlNlYTRXOVBxYXJObUJRaFRDbXZaUWdubEk0VHRmazlRRVFnZktQUFAxcHo5R0hiX1p5VEZ3b2xZS3A4dmJjZnFhUjcxallHcW9sN0pYRFp4TjVFTm1sY0E?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOM1pMZkIxRXl6Q3VNVmcxSDNiMzVNb3RiZW9hZUdVcEVGMGpBR3hSSlFyUjFaR2liRHBjWU5VMmhMeDNIQU5wWTJPWHNRYjFHdWc0Z2MyT3NfSjJhSVh4UXY3Sjlxak5EVm12VlA0aVJBNHNDSTl2R0tUc19Oa3BFYkFoR2FfVmh4eUJ5c3c1M3RSQ3hrTFE?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxOYTZ1SWpJVG5nQ2pvYTRLVnN3VlNHd3Z3MmpMTGQ0czNmSmlGalhTcXRaNkV3T2d4UUgyV29LNTBQOEJmd2dTZkdEeDU4Zk4zVl9oX2tGbFpaMU5mZl92ZjM1U1BQLXZHY2VmUGVCZ0wwbHZCeXRxZFBCUzFXOFZPX0hOQkNCUEhaSF95ZE14M2VINmROSGo3N25yYV9oWnVUX1ZkU1RQMi1GQTU4bkhJVlMyMW9ZUGd6RUFlSHVwOE5HQ05TWkxQdXQ3ZFJua19ibXJNMTBWU0JMMkNnN1E?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQdS1UUC1aQ1hNeV9MMHNiMmhXMUFOTDVSaGtOaTBOa2Y2UlkxbE1wcWplX21hc01DWXd4VmxLQzdWVWZaOHowRTJvVzdGOGVtVHF0aldKeHBxNFc5N1d5R0pNd3ZScHo3VUFDTWlvZ1FVUTliY0F1VzBGNEFoN1h2MmRadjRlYTA5Q3pnejE0YTE0Vk0?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPUzRocmFRTjJ5V0Y4Q21zeUhFa1FuZTJ2bU9jR3dGSVBiaDJfdmxIMkhzTEwzT0FyOTlzTmhQZTZqZ2pkTzc0OFFYYl9tOWNWQnk1MHg1MmZ2QnExLXRZVXVZVVJxUkdUOVMwT0ZTWHlDYTFXWUI3ZTJMbGxFYjlpUm5kb2kwaHp5RHlRRTQ4dVBTMEpiX3VmaFJPdERWaEk?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQekZkbTVqMkM2bG96eEFGVWI2SHVxZUxTellTVWh1dmlUaE1XSUtOVEJCM3Z1MnpiQlRhWWlsN1NlSVR5OGlGd2pORzlwcERLNTRBR2VsX1hMN0E1OGk2NmZ0LUx2V1FvQWpqSDktRTMzRjJQS0tQdVdyM0xjUFFmMzZaejlVd3JNREZfd204bFgxWkZfLVhHR1pmX3Mza3d5UGp5WkhZYVVJWTVScU82WWczRHA5dGhS?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQODBuc29YcDlsUkUzaHFPb3J0QlJBbndybmNQcy1ORnctTV8xVDNxbVNPeldfSDR2WTRrSFp1NzlmWi14WmxvTWV4bE1OenR4aERCQnNWOU9yOFdjWnBWY1VDMGFCaUVlOEdHa3JrWXVZNHpUZk5LcGVxbE42bDZ2OGdIOUV4S2xzZ2tIMnh1ejYwMFZPREMyVlAxN0JKQks1NVp6U3NpeGZXajU4WHVvenFidEI?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxONEhmZjdQYXZtRENTeXQ5QVhoTlU5QjlPTlBsTzA1eGFtWmJLQl8xSkx3YlJiVzg4THJ6VF9fWjFyTnZPVGJObUZkVEhJZzdFdzMxd1JfYkRhTWQ2S2Z3T1pUTHJjeGotQjFOc0xCZlJjUUMxZllVV3J1aDF6NENwSUZiUnBEbVdNTE5raHBmc19Gams3cmtPMUdQeEFzRXRSdFNz?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxONmRVM05UekM0Z3VoS2hRSm1BQWJ1WmlNM0hpV21hczFKNkt3WlAyams5MlJ0ZTkzNkk4bUtKWjlPaWFJbDZiU2d6RnJQQ08tczV2UUhhUDV4VDMzR0VJUTJ2bmJCQ2dzb08xcDk2azViWS1TQ2N4QllSemQ5a0hHa1ZPa0FEbktBVHZaM0NIbnFFMl9KdUVOWFlIUTZSUE1EcXAxMkZJR2ZwbngweUJkRHJLMjZoQy1FRHZKYTZ1c3FjcENY?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxNcGdKaDhXcENXUUVoT20yT05OZmhreVlkcTFqSFpzeFRpenI2WkFzaGIzYXZIVUw5SUptemFlOVU3ZVYxYm10eXpVbTE1ZW9Cb1hVMGh6M21tLUItVlliSnNKRThOdi16RE1tSE94RF9IWkhhc29uVjhEd0ROVnJUMEdPVElYa3hsYmxzYVhKSVpTSllQTmNlaHBUQmR5M3JsSjBFWVNjcTllcGJlQk9XSDhyLTV0eTlmZ2VSbF9XWEFCRVdwWnpNUEp3b3IxTVFzRXd6NVRhTTBNaWJWd2cwdHJEX0V2cU1GUnc?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxNTkdNRGFfQ3o3Z2NLRGpESEV0MWo4Zml3bU1SWTNUNFBCMzJWRFhibFdYRjQwTFU0SUFzaXRZaDY5LTlieXFsZXRvRmUyYWpvamoxMlJ1cEhid3FBbHM5NVJLa2trYzdHR2R1T0d4NFdORWRXSG1vcFpKV1dBUC12OVdRT2N1MHJLcUg5VXQtaGZPT01iU3UxZl9FdTJEZnlHVFlabXZHbzM3TEF3dXdLQU5KWUY5SnZkSkdzVkFMOGJjcmhnb0ROYg?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxOWGZPbGNqbXZ6V3RfZlJCRmx3T2FDdGtaNklLdlV6YUlLcjhlUlIwV1dlUWdRbWlxQ3MxX2tMY1ZmRmtwZjJyQjVfZmJzY3BOMTk5QUpocDBfcmZycVY0eUFQdlZGRTd5OWNCdzNoZVJCckpWLXNNS190SVVWUklXbDV5ekpoMzF6ejZNSVdvc0I?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxORVh5Y0V2dkdkSjJTWDkwZExSem5KcndZWlBxTlh2NGNzN0NuZnhEYTYyUWtxUzM1M0RCRUo4cnF2UFZOOHQ2WjFzUWg0c25LelBWOVlvMUYycXJXNk9tMHRMd2otYTBnMzItOU9qdzRhS2FhNHRlcXlxM1NSREVqdkwtTGJ2VnNndnhBa1Z6VjJTODhZMWZOMg?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxPUHJaU2ljR3ZzQnhVTmZkbXdsVVAwcTQ1ZXpJalFSZUdReDR1VVNUT1pjOXphSEYzOFRUQXhKVGRfOTRQclZwSGllb3BXM21qLVdyOXJfMnRUd2d3aVY1LTdpUXJ3MklGWHl0enIxelVjV3o4XzdxOXVKbzFmdXNZWTMteW1KaXFrNzQwZTJ6VURBUG9wR2VrWDdyMW5qMm5icm1ycHhOY2ZEUS1UbzRMSEZGT0pwa3FpSEFObGxCckU2cHpMRGZ4Mm40WQ?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQQ3ZNQTh4bFpwcnNrVndzSHNyRWhMOUdJVmhpR3RDMzR2SThNZjBsbXMxYWhON05zaXZkR2hvYVZaaGlZWlRsd2xWUnNEX015ZWNWV1YydjExdGpLU1IwRXpJUUVJZzlEWFpkYmVoVUxObDl1c3NBNG1PU0E1UHVQTl9La0RoQ0JpS1BhMG03Y2pSeGIzME5qWjcwamNybmJSWEx5dUh0am0wZENvclEyUjNaS1B6ejdRNEx5TmdyNlJ3dTFaNGpJalQ2ZzFCQU0?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
