# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-31**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-31**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-01T05:31:56.268017+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 0, 'ai': 16, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261231T045607Z-fd6afa06/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **3**; {'directional_claim_without_event_type': 2, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 9 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-12-29

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 587.0100 |
| Return 1D (%) | -0.7356 |
| Return 1W (%) | -0.1412 |
| Return 1M (%) | 2.2452 |
| Return YTD (%) | 16.7831 |
| Return 1Y (%) | 16.7831 |
| Annualized volatility (%) | 15.1381 |
| Beta vs SPY | 0.1251 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 1.1047 |
| Downside deviation (rf=0, %) | 10.1220 |
| Sortino (rf=0) | 1.6522 |
| Historical VaR 95% (1D, %) | 1.4020 |
| Historical ES 95% (1D, %) | 2.0253 |
| Correlation vs SPY | 0.1313 |
| Tracking error vs SPY (%) | 20.4550 |
| P/E (trailing) | 16.43 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 25.73 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.21 |
| MA50 | 571.1070 |
| Close vs MA50 (%) | 2.7846 |
| MA200 | 513.3570 |
| Close vs MA200 (%) | 14.3473 |
| RSI (14, Wilder) | 60.9065 |
| MACD (12,26) | 5.8075 |
| MACD signal (9) | 4.2004 |
| MACD histogram | 1.6071 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 587.0100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.7356 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.1412 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.2452 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 16.7831 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 16.7831 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1381 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.1220 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6522 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4020 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0253 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1313 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.4550 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1251 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1047 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.7273 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2077 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.4291 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 60.9065 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.6071 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.7846 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 14.3473 -> Clearly above the moving-average trend level.

## TAILWINDS

### Warren Buffett Called Bank of America to Invest $5 Billion. The Employee Who Answered Didn’t Believe It Was Him
- Summary: Buffett reportedly called BofA to invest $5B, indicating potential capital allocation.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOeDJYZlZzNmVMS0huNEYzR1BBU1J0MkZydEdJaTYwdlFPQzR5RmRmX2hwQzl6cmFkUWY4eXdTVFJ2WW1abVZadlZvTWhTQUN4aVZiZFVFVFdVMkIzSjQyTy1fSHZmNVpFV042enpBd3NlX1duU0ZrVXdXNFA5RDdyenk4NXJxWGZnNzhVM21EcmVNOUpENklmcHllX2ZsODha?oc=5>

### If a Bear Market Is Coming in 2027, This Was Warren Buffett's Best Investing Advice
- Summary: Buffett shares timeless advice for navigating a potential 2027 bear market, emphasizing patience and value investing.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQVmctcjdRNWh4WDlWN0NiSWlsZTc3TFoxamtxcF92blBrclR6VS1uYUZ2MEh0Tm1hT25Yb0hWbWxka0hFNWdtTVV0dWFHWXVrY3psRU1qdmtFWlJ5bXQtNnYzTW5CRTZrQWM3RWY2dW01SzRaYXJja1FDZldOZ2tfRVRNWHB4Z3NjaTBmNE1LWFhwQTBnUFhnaGRfQQ?oc=5>

### Warren Buffett's Successor, Greg Abel, Has Been Betting Big on These 3 Stocks
- Summary: Greg Abel’s stock picks signal strategic direction for Berkshire.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNN3BLX2o4clJxc3l3SmxfUzVEUXRkS0JNek5EcFpRN1FiVWNwRE1WUFJZYnh5WjFZTmI5VlJqMEE0aXFaR3BidXM2dVJOcVM0WFlLMm9JeFF1WVFmcFVaTVp0MGN4SlZBZlBJLW1PRzE5TDI1UTdYTDJVbnJTNk9TTWl0V0cweXJDSWYzODZoNW5oN0JCSnJ2X2Y2YmNzMXJuRGc?oc=5>

### 46.3% of Berkshire Hathaway's Portfolio Is Parked in 3 Stocks That Paid the Conglomerate $1.6 Billion in Dividends During 2026
- Summary: Three stocks paid $1.6B dividends, boosting Berkshire’s cash flow.
- Date: 2026-12-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxONC1PRTNIZ3UxdnF5bWlHVkd0N2tFQXdPcEdiQjFvbU94U0ltam5mVGVqdUtyUTRMbVVkTUJiWUFiRHlocVJZeTJwd25BX0NVYzB6LTljeHNfbjdERXV2UXF3dWw4V2Z4OWZBLVFmelZCRFU5YWlKY2x6QlFmMnoxdWtHMGt0TUpscU9mVmk5VDVwbmpBendpMWg0Z3lnR1VP?oc=5>

### Warren Buffett’s successor sends a 17% message in year one
- Summary: New leader signals 17% growth, indicating strong guidance.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNNktlcW1qMjQ2WFRMUWR5aktYajRjUzNmRWFxaGZ4b0lYUkEzSWJfOFRTdm1VYTNfOXh2WmpHS1VBWENGMGhRYzdJRVZlUTVxUFR6VmVydy1tV3pwWkpEb3B0RmFoSmhlblpXMmZkeC1lYUNuRE51U0pPQjVRcDhZdVJKN2JhZm9KTVRuT2RMSW11VDRBSU9J?oc=5>

## HEADWINDS

### Berkshire Sold These 5 Stocks After Warren Buffett Stepped Down as CEO. Each Beat Its 22.73% Return
- Summary: Berkshire sold five stocks post-Buffett, reflecting portfolio shift.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNY3VpaXhDaDVJYng2Zld0WFZ3dG9La2oxcXpLWTJRa2R0OVEtX1FVanh4N0JqZkJfMUJ6R29vQmZUNFVNOHZyZWZVQ25OUFUxRF9iNHdTcnc3ZlNBUWpxejlvekhKWmdlSGhYOWNDTDRjUDJDb1ZvTjRxbWVkVHdLcERzdnV5TjZHMzJuWWFPRndIVy1uZUI2SDNXcw?oc=5>

## CATALYSTS

### Berkshire Hathaway Rides Nine-Session Rally Toward Buy Point
- Summary: Shares rally, signaling potential buying opportunity.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPT1N4TnNValhFWVpnOE5wRE9KSW9qWmp3VVQ1XzFNTDNPb1hlck5wWi1VbWUyNDNMT1RROUhFZm5IenpWLVJMSTZ5VkFrTVNNTXUtRVdDYVRiX2hiNTBhVW5Ca0xwZDZIbXkxd19DX1VCb3BsN0FDS19Ya2Y0VjBLTWFDVnA0ZTNhNnRHcUg5T2NBeGFxVUp6NzU5Nm9pNGRiOTVFb01YOGxKa1U?oc=5>

### Berkshire Hathaway (BRK-B) Is Up 18% Since September. Can It Compound Without Buffett?
- Summary: Shares rose 18% since September, reflecting market optimism.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOeVI0cnF0QVhlbjFiZGJRR3pjNHhKdzNUdGJoQl8yWnFZek52bmdHZGlhUGJ5WVV3SHJndVU0QlFJbGJxZVo0MWhyZU4yM1hYbGZlckNnbGRON2VsMlpLWjlOSUU4eUFfQ3pXVTB5M2hJZkJ2Z3dtaXhGWndpZFVmdldGUy1sV0twZ2FBRG0weVYwcUR2cW5v?oc=5>

### Greg Abel Beats S&P 500 in First Year Leading Berkshire Hathaway: How Top Stock Picks Performed
- Summary: Abel’s first-year performance beats the S&P 500.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7wFBVV95cUxPTEs1RngyTnE4OXpILS1YM2pmN2VRTnFnOVQzZ21xRmUta2xRTFRzdDRPQXBzSUs1ZUdyTUpPaEZXUmNFbklsVnFtckJUaDc1ZGxueEJZTWRqeVFZbWN2RGI1RTZIcjdpUVNBdjRpSmdfajh3T2RqVGYteWlIZnI5WWN6YnZhcTRuaHd5Q092THRBN2YzOVd6T0JMMXlJMnNvd3FSbnVaZkFzOFFyMDlWZndGSlZZQVoyaWVFNENYTk1HYmRvRXFWcUdlV1JGblhXWTV3cWNGdjFVTThQWG9xcmNidkZQa2MxeFhWQTJ6WQ?oc=5>

### Berkshire Hathaway Stock Beat Its Wannabes in 2026. Don’t Bet Against It in 2027.
- Summary: Berkshire outperformed peers in 2026, suggesting continued strength.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQT1I3b2JfTW5PRlk4dkVqemJmMkF0WGM5M2xtdm9TSERBa3FQLW42aWZBcHJhTmtLOFpqbUJuNUhQSHdFYUVTSUJpUDBLS2FKTGNFQkFKWnpONWs2bWhrRHR2U1kxZUNDZEJSOHlRN3Y1a2FDNlh0MUVRTko3MnllT0Nobkc2dExkSzN5UGFHQQ?oc=5>

### Berkshire’s BNSF Could Add “Almost $600 Million a Year” Without a Single New Customer, per Kyle Grieve
- Summary: BNSF may boost annual revenue by ~$600M without new customers.
- Date: 2026-12-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxNX2luZFF2YTdrelJFWGpyR2N4cWhVeDJLQkRrdUdVNzJqMmZmdnpoOU5yS2xVaXJFeEM2VE1OZFVmbDNlclZqME04ZzBWVEVMYy1fdTY2OGFEdGpQSUxQOXdYMUVqcEpWdHI2cFo4Ylp5dnVYTUFEZ29mOFJlbFRIRlBhS1R3dHQ1Ym1lZmNwMzgxYU9tclVlU0cwcURISVd0MkhLVmFKdk5HQnY2cUdDRk5Jd0lBbG1vbG5oX3M0eE5GN3pRZWdTVmx5NXhQSVNFdUE?oc=5>

### Berkshire Hathaway (BRK.B) Added Five New Stocks In 2026
- Summary: Berkshire added five new holdings to its portfolio in 2026.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOVmp1X1JOcV91dlJmNmR1T2FFdU1RZ0dRaTE1b2ZLUzF3UEtYMU1WVG9wN3BUQzQtbXlSM1E1LW1Sc1g5UUtGNmdiWTVELUdqUHExbnpYTk1zcUVRNl9EdV9VVXVTUzlNaHhYT3JHRkE1aHU2YUVoVTZmbjlscTlGcGZsaFJWaXdaSkcyMDhscVhPMVBWb05FNHRySQ?oc=5>

### Warren Buffett's Successor, Greg Abel, Enters 2027 With 61% of Berkshire Hathaway's $352 Billion Portfolio in 5 Unstoppable Stocks
- Summary: Greg Abel leads with 61% of portfolio in five key stocks.
- Date: 2026-12-31 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxOUXNzcVdYd0FLNmE2OUNOX1MyU2ZrUDZOZ2dqd0JwMm9qR3BvMzAwMk1TT2s0VXlUaWNkTXpKUEhPV3ZfbVZTMkRoQ2ROdjMycExCY1dWN0hOWk56cl9EaGRMbFRvTnBzOGVmd3BGbmRpcndwdTJTVDRHTXVsTnQ1eFdSM3l1d2FGVUxGVE9aTmZWZmMtUEl0NnhaTlNGbWw1c0E?oc=5>

### Berkshire Is Beating the S&P 500 by 23 Points Since September
- Summary: Berkshire outperformed S&P 500 by 23 points since September.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNUjVyN2s2WVJMa2hlempXdUE4SU9BMExtWVpfVmVSczRiZGlMVzBJb0Q4WDRnQkl6X0VaczlWaDg2QUQxV2hubnd1Y2lXbUlfOHZHTHhKQWFKVzdBNHNsYXNkRnJCVzJrU2swSXpfdExka3N0eHBPN3JJNDJZVElldGZ5aHI3OFVzQU16X0tXaDhfYTJ4bnc?oc=5>

### Berkshire Hathaway Stock Is on Pace for Its 11th Straight Winning Year. Can It Win Again in 2027?
- Summary: Berkshire stock poised for 11th consecutive winning year.
- Date: 2026-12-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOTHl0MENZVWZhMVBVazQyNUxQY1BFd3d0cFlYeko1cXJBbm5zdUd5RGxtdmlfcXJQMnBQRUs3SmtfVFY5T0VaWDRJWWdRUEdNS1NsWGlNMUc2bmtZZVdOR0NwTm9BUjVkSi1zSkZ1bjdzZm1XOTNvTXBxRFlPaGw3QjFZNUVTOF9kTWhtR3ZnTjBGM2Y1QzdjUHB3Q2w5SGpl?oc=5>

## RISKS

### Warren Buffett’s final wish leaves Berkshire facing a major risk
- Summary: Buffett’s final wish introduces a significant risk to Berkshire.
- Date: 2026-12-31 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTFBmYy1PajAySnMxSTJTQ2NQa3QwSXpxbFppQmNDdEdtUXVMWGxuNTRTbHM3OHlhNENGc2dvZEcwNE90cnVRUHQ2WGk2emRidXhZdng0WG5HYjZLWGNWTDZLNnFTcXZXVkxheDdtUUFHWDVpQ18zMmdKWlVIMGdVZw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.43** | **0.00** | **-2.04** | **11.20** | **1,247,114,035,200.00 USD** | **16.78** |
| MKL | 13.33 | 1.24 | 7.64 | -11.20 | 22,906,089,472.00 USD | -12.87 |
| FFH.TO | 11.06 | 1.58 | 9.52 | 1.90 | 62,164,291,584.00 CAD | 15.48 |
| L | 14.58 | 1.17 | 8.32 | 1.90 | 21,316,562,944.00 USD | 0.32 |

Peers fetched as_of: 2026-12-31; BRK-B reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-31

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

- https://news.google.com/rss/articles/CBMioAFBVV95cUxOeDJYZlZzNmVMS0huNEYzR1BBU1J0MkZydEdJaTYwdlFPQzR5RmRmX2hwQzl6cmFkUWY4eXdTVFJ2WW1abVZadlZvTWhTQUN4aVZiZFVFVFdVMkIzSjQyTy1fSHZmNVpFV042enpBd3NlX1duU0ZrVXdXNFA5RDdyenk4NXJxWGZnNzhVM21EcmVNOUpENklmcHllX2ZsODha?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQVmctcjdRNWh4WDlWN0NiSWlsZTc3TFoxamtxcF92blBrclR6VS1uYUZ2MEh0Tm1hT25Yb0hWbWxka0hFNWdtTVV0dWFHWXVrY3psRU1qdmtFWlJ5bXQtNnYzTW5CRTZrQWM3RWY2dW01SzRaYXJja1FDZldOZ2tfRVRNWHB4Z3NjaTBmNE1LWFhwQTBnUFhnaGRfQQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNN3BLX2o4clJxc3l3SmxfUzVEUXRkS0JNek5EcFpRN1FiVWNwRE1WUFJZYnh5WjFZTmI5VlJqMEE0aXFaR3BidXM2dVJOcVM0WFlLMm9JeFF1WVFmcFVaTVp0MGN4SlZBZlBJLW1PRzE5TDI1UTdYTDJVbnJTNk9TTWl0V0cweXJDSWYzODZoNW5oN0JCSnJ2X2Y2YmNzMXJuRGc?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxONC1PRTNIZ3UxdnF5bWlHVkd0N2tFQXdPcEdiQjFvbU94U0ltam5mVGVqdUtyUTRMbVVkTUJiWUFiRHlocVJZeTJwd25BX0NVYzB6LTljeHNfbjdERXV2UXF3dWw4V2Z4OWZBLVFmelZCRFU5YWlKY2x6QlFmMnoxdWtHMGt0TUpscU9mVmk5VDVwbmpBendpMWg0Z3lnR1VP?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNNktlcW1qMjQ2WFRMUWR5aktYajRjUzNmRWFxaGZ4b0lYUkEzSWJfOFRTdm1VYTNfOXh2WmpHS1VBWENGMGhRYzdJRVZlUTVxUFR6VmVydy1tV3pwWkpEb3B0RmFoSmhlblpXMmZkeC1lYUNuRE51U0pPQjVRcDhZdVJKN2JhZm9KTVRuT2RMSW11VDRBSU9J?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNY3VpaXhDaDVJYng2Zld0WFZ3dG9La2oxcXpLWTJRa2R0OVEtX1FVanh4N0JqZkJfMUJ6R29vQmZUNFVNOHZyZWZVQ25OUFUxRF9iNHdTcnc3ZlNBUWpxejlvekhKWmdlSGhYOWNDTDRjUDJDb1ZvTjRxbWVkVHdLcERzdnV5TjZHMzJuWWFPRndIVy1uZUI2SDNXcw?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPT1N4TnNValhFWVpnOE5wRE9KSW9qWmp3VVQ1XzFNTDNPb1hlck5wWi1VbWUyNDNMT1RROUhFZm5IenpWLVJMSTZ5VkFrTVNNTXUtRVdDYVRiX2hiNTBhVW5Ca0xwZDZIbXkxd19DX1VCb3BsN0FDS19Ya2Y0VjBLTWFDVnA0ZTNhNnRHcUg5T2NBeGFxVUp6NzU5Nm9pNGRiOTVFb01YOGxKa1U?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOeVI0cnF0QVhlbjFiZGJRR3pjNHhKdzNUdGJoQl8yWnFZek52bmdHZGlhUGJ5WVV3SHJndVU0QlFJbGJxZVo0MWhyZU4yM1hYbGZlckNnbGRON2VsMlpLWjlOSUU4eUFfQ3pXVTB5M2hJZkJ2Z3dtaXhGWndpZFVmdldGUy1sV0twZ2FBRG0weVYwcUR2cW5v?oc=5
- https://news.google.com/rss/articles/CBMi7wFBVV95cUxPTEs1RngyTnE4OXpILS1YM2pmN2VRTnFnOVQzZ21xRmUta2xRTFRzdDRPQXBzSUs1ZUdyTUpPaEZXUmNFbklsVnFtckJUaDc1ZGxueEJZTWRqeVFZbWN2RGI1RTZIcjdpUVNBdjRpSmdfajh3T2RqVGYteWlIZnI5WWN6YnZhcTRuaHd5Q092THRBN2YzOVd6T0JMMXlJMnNvd3FSbnVaZkFzOFFyMDlWZndGSlZZQVoyaWVFNENYTk1HYmRvRXFWcUdlV1JGblhXWTV3cWNGdjFVTThQWG9xcmNidkZQa2MxeFhWQTJ6WQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQT1I3b2JfTW5PRlk4dkVqemJmMkF0WGM5M2xtdm9TSERBa3FQLW42aWZBcHJhTmtLOFpqbUJuNUhQSHdFYUVTSUJpUDBLS2FKTGNFQkFKWnpONWs2bWhrRHR2U1kxZUNDZEJSOHlRN3Y1a2FDNlh0MUVRTko3MnllT0Nobkc2dExkSzN5UGFHQQ?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxNX2luZFF2YTdrelJFWGpyR2N4cWhVeDJLQkRrdUdVNzJqMmZmdnpoOU5yS2xVaXJFeEM2VE1OZFVmbDNlclZqME04ZzBWVEVMYy1fdTY2OGFEdGpQSUxQOXdYMUVqcEpWdHI2cFo4Ylp5dnVYTUFEZ29mOFJlbFRIRlBhS1R3dHQ1Ym1lZmNwMzgxYU9tclVlU0cwcURISVd0MkhLVmFKdk5HQnY2cUdDRk5Jd0lBbG1vbG5oX3M0eE5GN3pRZWdTVmx5NXhQSVNFdUE?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOVmp1X1JOcV91dlJmNmR1T2FFdU1RZ0dRaTE1b2ZLUzF3UEtYMU1WVG9wN3BUQzQtbXlSM1E1LW1Sc1g5UUtGNmdiWTVELUdqUHExbnpYTk1zcUVRNl9EdV9VVXVTUzlNaHhYT3JHRkE1aHU2YUVoVTZmbjlscTlGcGZsaFJWaXdaSkcyMDhscVhPMVBWb05FNHRySQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxOUXNzcVdYd0FLNmE2OUNOX1MyU2ZrUDZOZ2dqd0JwMm9qR3BvMzAwMk1TT2s0VXlUaWNkTXpKUEhPV3ZfbVZTMkRoQ2ROdjMycExCY1dWN0hOWk56cl9EaGRMbFRvTnBzOGVmd3BGbmRpcndwdTJTVDRHTXVsTnQ1eFdSM3l1d2FGVUxGVE9aTmZWZmMtUEl0NnhaTlNGbWw1c0E?oc=5
- https://news.google.com/rss/articles/CBMi8AFBVV95cUxNckp0d3RZUWo2MkZlTFdfMUNYa3ZmcExCc1BrTW9CYVJCRloxdFI0NXJRWDdIdGRET0ZCdjN2R1BUTTI5MGF0eGQtMjVVNmVWd0tBZWJOY01iNE52dVVpMVFMMW5jeGw3Qm5ZT2l2YjFmZlZMaFNUSWVtQm02WUNaYjFnc0J4QV9id2lXbzlvSHFHUVpfQUtrbEs5Rzg1eUNKS3p0SXF2V1BGencwWkExVDEwZFh3T3JYeXI1Z1VMUTZ4MUhZaEVUMWd3YjZNLVRpYm91dzJkNGt5OFBiR2Q1U1M3MVhseG9BeGlFcGEyQmw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNUjVyN2s2WVJMa2hlempXdUE4SU9BMExtWVpfVmVSczRiZGlMVzBJb0Q4WDRnQkl6X0VaczlWaDg2QUQxV2hubnd1Y2lXbUlfOHZHTHhKQWFKVzdBNHNsYXNkRnJCVzJrU2swSXpfdExka3N0eHBPN3JJNDJZVElldGZ5aHI3OFVzQU16X0tXaDhfYTJ4bnc?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQb3FnV2FKd3MzNTVvazhSTFRRZU8wZHQyT2JnTEtXVmRjOXJNdllDX0dveDF2cVR5MGVWVkd3cEdpRHRfY1pSVTRJb01OY1N6Yi10a0dWOXB0MmdaRzlLZnlJOVpqaVRkandYYTdHM0ZHTHQxQkJTTFJNeFotakF6eE5fbjYyblFWVlh6R3gxaWFTeGNKV2IxWm4yZVhzaEF3eU1rSks0NA?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOTHl0MENZVWZhMVBVazQyNUxQY1BFd3d0cFlYeko1cXJBbm5zdUd5RGxtdmlfcXJQMnBQRUs3SmtfVFY5T0VaWDRJWWdRUEdNS1NsWGlNMUc2bmtZZVdOR0NwTm9BUjVkSi1zSkZ1bjdzZm1XOTNvTXBxRFlPaGw3QjFZNUVTOF9kTWhtR3ZnTjBGM2Y1QzdjUHB3Q2w5SGpl?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxPbFRnZjNuVjR4U3B6MkJzNlRnZjlLa3NaOGRZUmdlUlRIRHVvMUtaU3RiR1ptZ3VFekJfVG5qeW01UXp1ZkdhYnB5U2NRNktxTjhsTGtpaTNKQkhOcVA0aTlPaVVidXN4alZqWWc3Q0Z1U3ZsOVVYcGM5TW9kNnhvcGtsenlNZUd6MEI5aEV6X296R19MRS1ybDZySF9waGc1NGVnc2lDUEdicFRzRTM5eV9XYmE3el9RVWVMam83dzVPbGVCSHg1OW1yaV9yOTRNQ096SA?oc=5
- https://news.google.com/rss/articles/CBMifkFVX3lxTFBmYy1PajAySnMxSTJTQ2NQa3QwSXpxbFppQmNDdEdtUXVMWGxuNTRTbHM3OHlhNENGc2dvZEcwNE90cnVRUHQ2WGk2emRidXhZdng0WG5HYjZLWGNWTDZLNnFTcXZXVkxheDdtUUFHWDVpQ18zMmdKWlVIMGdVZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
