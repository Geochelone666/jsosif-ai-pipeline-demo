# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:18:21.183464+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 1, 'ai': 14, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **6**; {'directional_claim_without_event_type': 5, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 7 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 56.52%; oldest publication 2026-12-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 591.3600 |
| Return 1D (%) | 0.0812 |
| Return 1W (%) | 1.0147 |
| Return 1M (%) | 3.0029 |
| Return YTD (%) | 17.6485 |
| Return 1Y (%) | 17.4009 |
| Annualized volatility (%) | 15.1192 |
| Beta vs SPY | 0.1232 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 1.1410 |
| Downside deviation (rf=0, %) | 10.0974 |
| Sortino (rf=0) | 1.7084 |
| Historical VaR 95% (1D, %) | 1.4020 |
| Historical ES 95% (1D, %) | 2.0253 |
| Correlation vs SPY | 0.1295 |
| Tracking error vs SPY (%) | 20.4609 |
| P/E (trailing) | 16.55 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 25.92 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.18 |
| MA50 | 570.1632 |
| Close vs MA50 (%) | 3.7177 |
| MA200 | 512.8848 |
| Close vs MA200 (%) | 15.3007 |
| RSI (14, Wilder) | 66.3936 |
| MACD (12,26) | 5.8174 |
| MACD signal (9) | 3.7986 |
| MACD histogram | 2.0187 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 591.3600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.0812 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.0147 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.0029 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 17.6485 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 17.4009 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1192 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.0974 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.7084 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4020 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0253 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1295 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.4609 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1232 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1410 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.9180 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.1767 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.5508 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 66.3936 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.0187 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.7177 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 15.3007 -> Clearly above the moving-average trend level.

## TAILWINDS

### Warren Buffett’s Successor Added 5 New Stocks to Berkshire Hathaway in 2026, Here’s How They Performed
- Summary: New holdings by Buffett’s successor show potential growth drivers for Berkshire.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi9wFBVV95cUxORUNGSmhSZ3BaTEZGQlY2Mjd5RHVBZ09PYWdhWUlIOGFIRWtFTk9NVzc1SV92LUtvZndETVJqVWZvYlJ5QUJiT1ROQ19OcmxlbHBPRTF0TzdueXk0QnRpcEFId2drQkF5alR0NHFfcTByLTlMaXUtQUl2ZHlCMlZQZF9yelBJMXJRNjRKdnQ1QmtnZDJFV3ppOXg5Wkt4UFZVY292bGVaVDBuLUJuWkpxU3VnVUlJUTVMTlVCSGFDa29FNERzOFB2SUo4S3g3b1F1T0I1TVh3bk4taW9HRWVTeTNTWEJTZGhXN1hyX1B0dnFDQVBLQnV3?oc=5>

### Berkshire Hathaway Is Closing Out the Year Near an All-Time High. Here’s What Could Power the Stock in 2027.
- Summary: Stock price near all‑time high, potential upside in 2027.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQSDBsaW1ORmszdXM0S3g3cWxfa2xWOWpjUkszemlUYUFocmc5T3hRZHhqVU5MQXlIUkN2OW5ILXNqQ3VGOGhoRFFpTl9RbjZOZWpjSW93VU56dGpxcDIzSnk3SnZwMTZyYU5zZ1VQMldrRW9mZEw1Nk1PVnBnd0dhXzhBYzc5N2UwdzVlUnBQTG5KcXZ1LUVSMWJOeTc4RTl2NUcw?oc=5>

### Berkshire Hathaway (BRK.B) Stock Still Looks Undervalued Following Its 96% Run
- Summary: Berkshire Hathaway remains undervalued after a 96% price increase, suggesting potential upside.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNZ3VwMnhxT2dBeFlXdjk0aTE0RXZ0UTF4dTVaSTM3dVcyUTNMNUkwUjRveXQ2c0ZLR2JCcUhmY3BNcmxQUEJSQl9uUlh4aWM5RjgtZjkxaWdXcm1rQjUzUjF4WWc3bTlHb3V6LTNYNUdYcjc2ZVRyZmctd2U1ZkROM0MtZ2JiRGlvM0ZjN0ZaNVlpSE9wRTNEd3djOA?oc=5>

### Warren Buffett Called Bank of America to Invest $5 Billion. The Employee Who Answered Didn’t Believe It Was Him
- Summary: Buffett reportedly called BofA to invest $5B, indicating potential capital allocation.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOeDJYZlZzNmVMS0huNEYzR1BBU1J0MkZydEdJaTYwdlFPQzR5RmRmX2hwQzl6cmFkUWY4eXdTVFJ2WW1abVZadlZvTWhTQUN4aVZiZFVFVFdVMkIzSjQyTy1fSHZmNVpFV042enpBd3NlX1duU0ZrVXdXNFA5RDdyenk4NXJxWGZnNzhVM21EcmVNOUpENklmcHllX2ZsODha?oc=5>

### If a Bear Market Is Coming in 2027, This Was Warren Buffett's Best Investing Advice
- Summary: Buffett shares timeless advice for navigating a potential 2027 bear market, emphasizing patience and value investing.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQVmctcjdRNWh4WDlWN0NiSWlsZTc3TFoxamtxcF92blBrclR6VS1uYUZ2MEh0Tm1hT25Yb0hWbWxka0hFNWdtTVV0dWFHWXVrY3psRU1qdmtFWlJ5bXQtNnYzTW5CRTZrQWM3RWY2dW01SzRaYXJja1FDZldOZ2tfRVRNWHB4Z3NjaTBmNE1LWFhwQTBnUFhnaGRfQQ?oc=5>

### Berkshire Hathaway Stock Is on Pace for Its 11th Straight Winning Year. Can It Win Again in 2027?
- Summary: Berkshire’s stock shows strong performance, prompting speculation on sustaining success into 2027.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxPbFRnZjNuVjR4U3B6MkJzNlRnZjlLa3NaOGRZUmdlUlRIRHVvMUtaU3RiR1ptZ3VFekJfVG5qeW01UXp1ZkdhYnB5U2NRNktxTjhsTGtpaTNKQkhOcVA0aTlPaVVidXN4alZqWWc3Q0Z1U3ZsOVVYcGM5TW9kNnhvcGtsenlNZUd6MEI5aEV6X296R19MRS1ybDZySF9waGc1NGVnc2lDUEdicFRzRTM5eV9XYmE3el9RVWVMam83dzVPbGVCSHg1OW1yaV9yOTRNQ096SA?oc=5>

### 3 Top Warren Buffett Stocks to Buy and Hold for the Long Haul
- Summary: Highlights three Buffett‑picked stocks ideal for long‑term investors.
- Date: 2026-12-29 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPWkMwNUpBYWJnMFRXMGRBMkg2RF9sV3JYS2tVNWdnMUJ1bm9tNS1tNGdraVd2LXBCWDdWR3JNamJhdVNxdndNTmFFR3NRYmFkYjJQSlNGWk4tNS1YUUZPdXFTbmx5Tk80TWZicllHUTV0UnpoUXZYUmtFc2FnNzlfWldobmh3a1NURlZMS3ZSdFhheWdOMUtz?oc=5>

### Berkshire Hathaway Is Sending a Clear Warning As 2027 Approaches: 3 Things Investors Should Do
- Summary: Buffett issues a warning for 2027, advising investors on three key actions.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOUk5hZmQtb1FuNFp5elhBeFBSY1lWRV9FRV9GVWZGOFlxQll3VHJKeWZNZlRaSmY2M25OTExKTUxkbDlTcVdYLU81Ymw1WWEwdTdMdHFmNldNaTFORkhYV1Y2VElLR2UySkhBb2tIRFlsZWpWZWFrZXQzOWZhS0kxSXZFNXcxbGsxcXhnbXkzWEs0S0JNMEFvY09wMHFXLWxJa0tQQzdBUnc?oc=5>

### Berkshire Is Up 18.3% in Abel’s First Year as CEO: Take Profits, or Buy More?
- Summary: Berkshire’s stock rose 18.3% under Abel, raising questions about profit-taking versus further investment.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNSXJMTE1xSVlNQ1BZMmhnRHdDVV9IdFVFdk1nb0lQbzZGd3J6YUtxRWlYY3lWQXllcnYtRWwtSXNuOXQ3WUtJRFBDRWZNLWZKV21uMXJRUWpIR3ItRVhDVkJmNWFtNVhIa3djM1lWNGRQU25KdFM0NlR2RlBOUnF4aktIeEF0NTNGeUFzMjZRemliM0li?oc=5>

## HEADWINDS

### Berkshire Sold These 5 Stocks After Warren Buffett Stepped Down as CEO. Each Beat Its 22.73% Return
- Summary: Berkshire sold five stocks post-Buffett, reflecting portfolio shift.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNY3VpaXhDaDVJYng2Zld0WFZ3dG9La2oxcXpLWTJRa2R0OVEtX1FVanh4N0JqZkJfMUJ6R29vQmZUNFVNOHZyZWZVQ25OUFUxRF9iNHdTcnc3ZlNBUWpxejlvekhKWmdlSGhYOWNDTDRjUDJDb1ZvTjRxbWVkVHdLcERzdnV5TjZHMzJuWWFPRndIVy1uZUI2SDNXcw?oc=5>

### Warren Buffett Sold Delta Near $24 in 2020 and Said 'the World Changed for Airlines.' This Month Greg Abel's Berkshire Paid $81 a Share for $308 Million More
- Summary: Delta sale and new share purchase show portfolio rebalancing.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwJBVV95cUxPckhlU1E3SG1VelhwMi1iR01KSGRJVk9mRXp3azhfRGZsRnMtQUc0Szc2VDdabHhrdnluLW9nRGJ1YVJoVWQyQ2xYVWdNUF82RkI5elBxNHZXeFE2NmYwR0V6YVcyaHdkRUVSaXc1TEk2YVI5Z01QcXVyUWxTTTJpaXk4ZVp5ZWh5SmVKczY4ZlhZeTZPOERxUGw1cEFfc3gwN1FVbU96MzFNVUltRTFCTmVYUTc1cDJhMVlxQ0ZqZnBfT0s1NUpmNEN6eEpJTDdJaHd5Nk9lS2JaU09Rd05Fb19IZEJxSU44U1FfQThDeWYxUE9rMjctdERmdkI0cS1iX05sNXRuRkhOQ3ozY2lYQ2tSODdTYjQ1RGx1SGZySQ?oc=5>

## CATALYSTS

### Berkshire Hathaway's 9 Core Stock Holdings Paid It $2.5 Billion in Dividends Last Year, a 10% Yield on What It Bought Them For
- Summary: Berkshire Hathaway's 9 Core Stock Holdings Paid It $2.5 Billion in Dividends Last Year, a 10% Yield on What It Bought Them For
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNUjhzY01FMVNGY2NIZjI1bWZGMXVNMEZXa0tLUzA2dVdjUHk2M3dBekRqcEo1RlRwQWxkY294d1c0UGQtSWhJMXlncy0wd2RuS0JIR3E4cmtvbnhUdTVmREUxUUQ1aEpUVkxPMndxVEJWWG1YcjdOQWhrMWozVmxLWTVkV3hHaldWSHkzbG0tN3ROcEJrUmRGWFhOdEh2dw?oc=5>

### Berkshire Hathaway Rides Nine-Session Rally Toward Buy Point
- Summary: Shares rally, signaling potential buying opportunity.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPT1N4TnNValhFWVpnOE5wRE9KSW9qWmp3VVQ1XzFNTDNPb1hlck5wWi1VbWUyNDNMT1RROUhFZm5IenpWLVJMSTZ5VkFrTVNNTXUtRVdDYVRiX2hiNTBhVW5Ca0xwZDZIbXkxd19DX1VCb3BsN0FDS19Ya2Y0VjBLTWFDVnA0ZTNhNnRHcUg5T2NBeGFxVUp6NzU5Nm9pNGRiOTVFb01YOGxKa1U?oc=5>

### Berkshire Hathaway (BRK-B) Is Up 18% Since September. Can It Compound Without Buffett?
- Summary: Shares rose 18% since September, reflecting market optimism.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOeVI0cnF0QVhlbjFiZGJRR3pjNHhKdzNUdGJoQl8yWnFZek52bmdHZGlhUGJ5WVV3SHJndVU0QlFJbGJxZVo0MWhyZU4yM1hYbGZlckNnbGRON2VsMlpLWjlOSUU4eUFfQ3pXVTB5M2hJZkJ2Z3dtaXhGWndpZFVmdldGUy1sV0twZ2FBRG0weVYwcUR2cW5v?oc=5>

### Warren Buffett's Successor, Greg Abel, Has Been Betting Big on These 3 Stocks
- Summary: Greg Abel, Buffett’s successor, has increased stakes in three stocks, signaling confidence in their growth prospects.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOdTFsa192RlVsX3JXUDFTRUQ3cmNBYnJQTExsdG5GMzBTTWcybkhhMnI1Nng2V1lsamEwVW0wcW10SS1mNUZjSXhtNFlsN3ZOQUVtWWJTN3BRbTVnYWUwdGtOZ1hDSXk5cUR4NmRYRV9vMEE1Q0ZoTmxqc2tIbTVrd2dDS183bWRBMTRTLTIwV3pyUWpJMi1MLTFwaWRiU3ZaZDRMY09hZFpPaVh5ajBuNzVHRnlmRWFOY3c?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.55** | **0.00** | **-2.04** | **11.20** | **1,256,355,659,776.00 USD** | **17.40** |
| MKL | 13.39 | 1.25 | 7.68 | -11.20 | 23,017,377,792.00 USD | -13.42 |
| FFH.TO | 11.15 | 1.59 | 9.59 | 1.90 | 62,661,586,944.00 CAD | 16.02 |
| L | 14.62 | 1.17 | 8.34 | 1.90 | 21,371,162,624.00 USD | -0.25 |

Peers fetched as_of: 2026-12-30; BRK-B reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-09
- Revenue (latest available single quarter): 105,647,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 22,112,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1067983/000119312526452412/brka-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi9wFBVV95cUxORUNGSmhSZ3BaTEZGQlY2Mjd5RHVBZ09PYWdhWUlIOGFIRWtFTk9NVzc1SV92LUtvZndETVJqVWZvYlJ5QUJiT1ROQ19OcmxlbHBPRTF0TzdueXk0QnRpcEFId2drQkF5alR0NHFfcTByLTlMaXUtQUl2ZHlCMlZQZF9yelBJMXJRNjRKdnQ1QmtnZDJFV3ppOXg5Wkt4UFZVY292bGVaVDBuLUJuWkpxU3VnVUlJUTVMTlVCSGFDa29FNERzOFB2SUo4S3g3b1F1T0I1TVh3bk4taW9HRWVTeTNTWEJTZGhXN1hyX1B0dnFDQVBLQnV3?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQSDBsaW1ORmszdXM0S3g3cWxfa2xWOWpjUkszemlUYUFocmc5T3hRZHhqVU5MQXlIUkN2OW5ILXNqQ3VGOGhoRFFpTl9RbjZOZWpjSW93VU56dGpxcDIzSnk3SnZwMTZyYU5zZ1VQMldrRW9mZEw1Nk1PVnBnd0dhXzhBYzc5N2UwdzVlUnBQTG5KcXZ1LUVSMWJOeTc4RTl2NUcw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNZ3VwMnhxT2dBeFlXdjk0aTE0RXZ0UTF4dTVaSTM3dVcyUTNMNUkwUjRveXQ2c0ZLR2JCcUhmY3BNcmxQUEJSQl9uUlh4aWM5RjgtZjkxaWdXcm1rQjUzUjF4WWc3bTlHb3V6LTNYNUdYcjc2ZVRyZmctd2U1ZkROM0MtZ2JiRGlvM0ZjN0ZaNVlpSE9wRTNEd3djOA?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOeDJYZlZzNmVMS0huNEYzR1BBU1J0MkZydEdJaTYwdlFPQzR5RmRmX2hwQzl6cmFkUWY4eXdTVFJ2WW1abVZadlZvTWhTQUN4aVZiZFVFVFdVMkIzSjQyTy1fSHZmNVpFV042enpBd3NlX1duU0ZrVXdXNFA5RDdyenk4NXJxWGZnNzhVM21EcmVNOUpENklmcHllX2ZsODha?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQVmctcjdRNWh4WDlWN0NiSWlsZTc3TFoxamtxcF92blBrclR6VS1uYUZ2MEh0Tm1hT25Yb0hWbWxka0hFNWdtTVV0dWFHWXVrY3psRU1qdmtFWlJ5bXQtNnYzTW5CRTZrQWM3RWY2dW01SzRaYXJja1FDZldOZ2tfRVRNWHB4Z3NjaTBmNE1LWFhwQTBnUFhnaGRfQQ?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxPbFRnZjNuVjR4U3B6MkJzNlRnZjlLa3NaOGRZUmdlUlRIRHVvMUtaU3RiR1ptZ3VFekJfVG5qeW01UXp1ZkdhYnB5U2NRNktxTjhsTGtpaTNKQkhOcVA0aTlPaVVidXN4alZqWWc3Q0Z1U3ZsOVVYcGM5TW9kNnhvcGtsenlNZUd6MEI5aEV6X296R19MRS1ybDZySF9waGc1NGVnc2lDUEdicFRzRTM5eV9XYmE3el9RVWVMam83dzVPbGVCSHg1OW1yaV9yOTRNQ096SA?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPWkMwNUpBYWJnMFRXMGRBMkg2RF9sV3JYS2tVNWdnMUJ1bm9tNS1tNGdraVd2LXBCWDdWR3JNamJhdVNxdndNTmFFR3NRYmFkYjJQSlNGWk4tNS1YUUZPdXFTbmx5Tk80TWZicllHUTV0UnpoUXZYUmtFc2FnNzlfWldobmh3a1NURlZMS3ZSdFhheWdOMUtz?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOUk5hZmQtb1FuNFp5elhBeFBSY1lWRV9FRV9GVWZGOFlxQll3VHJKeWZNZlRaSmY2M25OTExKTUxkbDlTcVdYLU81Ymw1WWEwdTdMdHFmNldNaTFORkhYV1Y2VElLR2UySkhBb2tIRFlsZWpWZWFrZXQzOWZhS0kxSXZFNXcxbGsxcXhnbXkzWEs0S0JNMEFvY09wMHFXLWxJa0tQQzdBUnc?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNVGtrTkdxQXp6eU0zWE8tOGlRSThlLWo0cVVZLUtDSFlCcW1xMlZoSmxuYVNZMmtsX2R3cUVPQUZVVlVwVlZrTlU0amNELTVBSW5SZUNhcG1FbHIxckF3Z1lmQ3ZkTUpkUkZEaWd4dzkybXU2akd0QWE4ZHE0c29uVzZjSWJrNHFkcTZqNllwaV9ZdU41NzZhQkpjTE1TMnczZ0JhaFFudWgtUk5wRTVoeVdFS2J4X3B4?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNSXJMTE1xSVlNQ1BZMmhnRHdDVV9IdFVFdk1nb0lQbzZGd3J6YUtxRWlYY3lWQXllcnYtRWwtSXNuOXQ3WUtJRFBDRWZNLWZKV21uMXJRUWpIR3ItRVhDVkJmNWFtNVhIa3djM1lWNGRQU25KdFM0NlR2RlBOUnF4aktIeEF0NTNGeUFzMjZRemliM0li?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNY3VpaXhDaDVJYng2Zld0WFZ3dG9La2oxcXpLWTJRa2R0OVEtX1FVanh4N0JqZkJfMUJ6R29vQmZUNFVNOHZyZWZVQ25OUFUxRF9iNHdTcnc3ZlNBUWpxejlvekhKWmdlSGhYOWNDTDRjUDJDb1ZvTjRxbWVkVHdLcERzdnV5TjZHMzJuWWFPRndIVy1uZUI2SDNXcw?oc=5
- https://news.google.com/rss/articles/CBMinwJBVV95cUxPckhlU1E3SG1VelhwMi1iR01KSGRJVk9mRXp3azhfRGZsRnMtQUc0Szc2VDdabHhrdnluLW9nRGJ1YVJoVWQyQ2xYVWdNUF82RkI5elBxNHZXeFE2NmYwR0V6YVcyaHdkRUVSaXc1TEk2YVI5Z01QcXVyUWxTTTJpaXk4ZVp5ZWh5SmVKczY4ZlhZeTZPOERxUGw1cEFfc3gwN1FVbU96MzFNVUltRTFCTmVYUTc1cDJhMVlxQ0ZqZnBfT0s1NUpmNEN6eEpJTDdJaHd5Nk9lS2JaU09Rd05Fb19IZEJxSU44U1FfQThDeWYxUE9rMjctdERmdkI0cS1iX05sNXRuRkhOQ3ozY2lYQ2tSODdTYjQ1RGx1SGZySQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNUjhzY01FMVNGY2NIZjI1bWZGMXVNMEZXa0tLUzA2dVdjUHk2M3dBekRqcEo1RlRwQWxkY294d1c0UGQtSWhJMXlncy0wd2RuS0JIR3E4cmtvbnhUdTVmREUxUUQ1aEpUVkxPMndxVEJWWG1YcjdOQWhrMWozVmxLWTVkV3hHaldWSHkzbG0tN3ROcEJrUmRGWFhOdEh2dw?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPT1N4TnNValhFWVpnOE5wRE9KSW9qWmp3VVQ1XzFNTDNPb1hlck5wWi1VbWUyNDNMT1RROUhFZm5IenpWLVJMSTZ5VkFrTVNNTXUtRVdDYVRiX2hiNTBhVW5Ca0xwZDZIbXkxd19DX1VCb3BsN0FDS19Ya2Y0VjBLTWFDVnA0ZTNhNnRHcUg5T2NBeGFxVUp6NzU5Nm9pNGRiOTVFb01YOGxKa1U?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOeVI0cnF0QVhlbjFiZGJRR3pjNHhKdzNUdGJoQl8yWnFZek52bmdHZGlhUGJ5WVV3SHJndVU0QlFJbGJxZVo0MWhyZU4yM1hYbGZlckNnbGRON2VsMlpLWjlOSUU4eUFfQ3pXVTB5M2hJZkJ2Z3dtaXhGWndpZFVmdldGUy1sV0twZ2FBRG0weVYwcUR2cW5v?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOdTFsa192RlVsX3JXUDFTRUQ3cmNBYnJQTExsdG5GMzBTTWcybkhhMnI1Nng2V1lsamEwVW0wcW10SS1mNUZjSXhtNFlsN3ZOQUVtWWJTN3BRbTVnYWUwdGtOZ1hDSXk5cUR4NmRYRV9vMEE1Q0ZoTmxqc2tIbTVrd2dDS183bWRBMTRTLTIwV3pyUWpJMi1MLTFwaWRiU3ZaZDRMY09hZFpPaVh5ajBuNzVHRnlmRWFOY3c?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNN3BLX2o4clJxc3l3SmxfUzVEUXRkS0JNek5EcFpRN1FiVWNwRE1WUFJZYnh5WjFZTmI5VlJqMEE0aXFaR3BidXM2dVJOcVM0WFlLMm9JeFF1WVFmcFVaTVp0MGN4SlZBZlBJLW1PRzE5TDI1UTdYTDJVbnJTNk9TTWl0V0cweXJDSWYzODZoNW5oN0JCSnJ2X2Y2YmNzMXJuRGc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
