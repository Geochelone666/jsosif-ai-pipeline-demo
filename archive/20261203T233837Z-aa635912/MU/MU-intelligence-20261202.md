# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T00:01:22.112203+00:00**
- AI status: **Partial: 5 headlines remain unclassified and excluded from research conclusions**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 13, 'unknown': 5, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 10 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 719.5100 |
| Return 1D (%) | -1.6499 |
| Return 1W (%) | 19.6690 |
| Return 1M (%) | -13.6854 |
| Return YTD (%) | 152.2814 |
| Return 1Y (%) | 200.7755 |
| Annualized volatility (%) | 88.0714 |
| Beta vs SPY | 3.4930 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.6920 |
| Downside deviation (rf=0, %) | 54.8262 |
| Sortino (rf=0) | 2.7180 |
| Historical VaR 95% (1D, %) | 7.6794 |
| Historical ES 95% (1D, %) | 10.8711 |
| Correlation vs SPY | 0.5956 |
| Tracking error vs SPY (%) | 80.0424 |
| P/E (trailing) | 10.24 |
| P/B | 6.22 |
| EV/EBITDA | 7.13 |
| Revenue growth (%) | 379.30 |
| Forward P/E (estimate) | 3.73 |
| Gross margin (%) | 80.72 |
| Operating margin (%) | 74.59 |
| Return on equity (%) | 88.26 |
| Free cash flow yield (%) | 3.37 |
| MA50 | 868.5271 |
| Close vs MA50 (%) | -17.1574 |
| MA200 | 782.0709 |
| Close vs MA200 (%) | -7.9994 |
| RSI (14, Wilder) | 47.1033 |
| MACD (12,26) | -50.2154 |
| MACD signal (9) | -60.8893 |
| MACD histogram | 10.6739 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 719.5100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.6499 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 19.6690 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -13.6854 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 152.2814 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 200.7755 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 88.0714 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 54.8262 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.7180 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6794 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8711 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5956 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.0424 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.4930 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.6920 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.7330 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 80.7160 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 74.5860 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 88.2600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.3735 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 10.2395 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.1033 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 10.6739 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -17.1574 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -7.9994 -> Clearly below the moving-average trend level.

## TAILWINDS

### Micron Technology (MU) is Officially the #10 Stock Among Hedge Funds
- Summary: Hedge funds rank MU 10th, indicating confidence in its prospects.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNZl9hcGxscE4wOHhvd0NBbG9HSExKQi1PNkpvM3V2Mkw2WkJMa3dBdFlFT0RSMnU0X01VWTZxWGsxR0xxLWRRWHczUndzaThxUG5sdTJIeEFBOUQ3Z182cmFrYlVXbWRSNnNaZWc1WUo5QWdGOU1uWHNtVXlWbFV0aFRGRVk2NXpORFlJZHM5cENBa2pmc1pxTjRybWg2MFIy?oc=5>

### Micron Stock Surges Again Tuesday: What's Going On?
- Summary: MU shares surged, reflecting positive market sentiment.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPSUZqUTd0RnVFZ2JDNkFraXVJMTZvZHdBRHR1ZzhCalVUaEJpZmpudm9vWF9QRElSdDFoSVNNS01UT0I4Rjg5Q015LTdLMDZvTG0xS3NmQVlEZ2xtak1wWkVFeUM5cEM0eHlRbjE0RDN1X0kzSDI3NlAyYXFVMHFBSXc5SmJKeEJlbDh0T2xYYWFaSWZuOXMwTEIyUlN6RUQzUWdv?oc=5>

### Micron Just Gained 16% in a Week. Will MU Stock Hit $500 or $1,000 First?
- Summary: Micron’s share price rose 16% over a week, indicating strong short‑term momentum.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxPT3pXSzBNbks0MU9YclVIcEZfXzF3YXl5NWFYRFpsRDltZElyanBvZ2dMZnZwQXJEbWl6eHg2aklXRXgxeF9xVUpqWkllVUt6cV9lNDB0MUtvQUdnNTNWNnJscDJ5bFBsY0ZfVVQ4ZndsNmJhdml1LXJXZWxZcGFhQ2ROcE9qaVJ3RlhtOGcyWWpQamFrX2s3RWxYUks2eEFmQTFocTlYTFFuTi1wWkJqbw?oc=5>

### Micron: A P/E Of 4x And Strong Guidance Make It A Strong Buy (NASDAQ:MU)
- Summary: Micron’s low P/E and strong guidance suggest attractive valuation and growth prospects.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOdDJ5Mlp5clF6X0pNUXp4cE5uOGNWc0xadVlmajA0LTdFNnZMX3lVbXE4MjdNV0JCV05wN01iNnROSEx5aXBrN0RQcnRzRkppU0Q2U3g2V1hRbWl5djM3TTY1WFkzTDFEZXBBaXVjVmQ1RGhldTN1enAzeWhJbGFhbnp5U3dVenZDMTd6U2czMlJlTDRES2pjLUdha0hRR0lE?oc=5>

### SanDisk Falls 5%, Micron Dips 2% as DOJ's NVIDIA Subpoena in China Smuggling Probes Hits AI Chip Stocks; Seagate Slides 3%
- Summary: Micron shares fell 2% amid DOJ subpoena affecting AI chip stocks.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxNdzFqTlJNU0IySnlGWkE1RXUzX2hCZnZfX2xSU25PWGwxM252aDNpTkRrNFg2M2xDb1ZiVG1lbHlPOUF4VHlwNmgycG1aU1MzMWFmWm9DR1RZaTQ3UmRTbmdTY1VFOVc4dXd6amxXNmZGeE5iUlRXQUt4Ykc3M3FRUkV0SkhpRmlmZjJXSUE0NVVBaW0xUGJENl9CM0hYWFRZQ2FDNE9LekpwQUJzSmlRMndmcTZCS0loYmRpTTREZV9KbHJFX0l0MkFuSk91MTJUREVaNG5fTlRSeUllSmJSN0ZseW1BNFRfcU44Z1NyZ3dYUQ?oc=5>

### Micron: The Memory Boom Is Worth Much More Than This Price (NASDAQ:MU)
- Summary: Micron highlights memory boom value beyond current price.
- Date: 2026-12-02 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNM1M0RnFPMktJUGxrcGZmeTZOTzl6ZWVTN3piN2NIWk1hdVo3M3QwRm1VaUx5dFI1YWo4c2tSaEktbTRUakUydnZkQ1VmeV9oU1JPX2NIMzVSSjNsNkw2VmNZTmhpZVVZZDhQbmVGMFRBMnI3TkJsRDlEbkx4aVdDVG04VWgyNzBsMERDYkxCN3VnUDQzUmZKcEJ1RDdzNnc?oc=5>

### Micron Soars 6% as CEO Sees Memory Crunch Through 2028, Calls Memory a “Strategic Asset”
- Summary: Micron shares jump 6% after CEO projects memory crunch to 2028, labeling memory a strategic asset.
- Date: 2026-12-02 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPQktheDI2SnFKWExxZV9oYkhkMk9FQzhEaFlwU2hER29wR2k4MGJ6R19sZ3d2NmRpN09ULU5EcHFJQUlMZDhNcE5NeDJ3SkYxTzJGSzAwN0FCTnFwUU1Vd3JOdGxIWGQxc3R6bERTLWtlaUhZSGlYV3VoZ21peUxlSmFMNHlteS1mdmp3V3JrbzVMMEdBNzhSSjlaYTZyTGp1WkxnZGlkbVlxZ3VxT1Q4?oc=5>

## HEADWINDS

### China Is Claiming More of the Memory Market. What That Means for Micron Stock.
- Summary: China’s increased market share poses competitive pressure on Micron’s memory business.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPQTE2OVctNTRHTUQzOFF6c1BycngxbTlzNGpUVFRtQmhjUVhXZWp5eHVVNWRTbUE2ODZVZ3ZjVEdIT1RqNmFVenRTQW5yS3lYS2tjdE11QmZQa3JFWjJENWRsWkFwLWJkT3o3TG5DZTZZYzF2N18yNmtoZ2w3TjhwM0NXby1MUQ?oc=5>

### Why I Would Not Buy Micron Right Now
- Summary: An analyst expresses negative view on current purchase timing.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQWEFqdXBZaHlTTEFYVUhQQnBqQjdOdU5UUWhHYzZZSlU1MFRxdGxjMGNWU1ZGOUhMdzRxdmxjMGVXMHdFTUlmN2ZZMF9seDVra0w1ZENfRG15cTlqdUtjLTMyOWh5bWhxQVh5bHRRMXFQOENDR2tVWlB2MVhCa0hlQkVvLWIzTEJUYmk5cnQ4aw?oc=5>

### Micron Stock Just Had Its Worst November Since 2008. Time to Buy the Dip?
- Summary: Recent poor performance indicates short-term downside risk.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxPRlJjaFNGMHhHNlgzNGJXZHMweGJUbmd0MkRQQnhxX1FIeWtuZmxETTVDaGZDQVhJeWJBZVR6RVl6eU5LWGNoZnMtVXFtRExhb2R4U2hOTWlDd3g4am1kekxzQmRuNVd4SURVQ1laVDBUMHVtaHVoaTV3ZmFrWC1RYnpVeDdZeVB6ejJ5YlgtRFBOYWxPZHQ0RllQYWF3OWhmRlNMWG5MOElvVTBndmg5UjJfdnkxUQ?oc=5>

## CATALYSTS

### Micron Technology’s $35.16 Billion Buyback Takes Effect Dec. 9: Is MU Stock Worth Buying Ahead?
- Summary: Micron Technology’s $35.16 Billion Buyback Takes Effect Dec. 9: Is MU Stock Worth Buying Ahead?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxQZ056LUZ0Z2VFQ016cXZGVjlQSVEyMWlBRjVqcTVPZ0FKd0otRGRKUEQ4OHItTTc5a1BJREpUazdpdlB4VVdMR0t5X1pQSDNHY250UVEwMVBrb0lEak5lRlBKVy0xTkNiYWVMYnlLS3dmOVMtQW16X1BlUGo5NTBfOF9WbzNQZDRIWUpMZVMwX1A0dmhpYnh0OF92dFVuU0ZwVlpfQXdGbWtGREJjQmdXZlhMZFJTaFNNdF9MUjVpcWdXdFpZMGh0N19wSTBvTHJKQmc?oc=5>

### Micron (NASDAQ: MU) stock rises as AI memory demand strengthens growth outlook
- Summary: Micron’s stock climbs on stronger AI demand, enhancing growth expectations and short‑term market sentiment.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQRlI0ZkJGZktkY1BKUFhlWUVHU0taZmdWU2pScko3bmVlRktfLWhzdTU5LXFOeFViOUtLSGI5dWlWMjZLQU9abVZiaVhCbmdqSWtEa0toT25QZVdWME50Q1hLSWdlVTNSYWpwVFk1T3hDcW1rZktpUFVKZVpWRDhCdEFydUVoUXA5WktJei1zMEVPamVnbHhv?oc=5>

## RISKS

### Micron (MU) Stock Gets Fair Value Trim As Analysts Split On AI Memory Demand
- Summary: Analyst disagreement on AI memory demand creates valuation uncertainty for Micron.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNWTN1X1gzZk5ibDVrX3BNWEtuaEpWaFBBWnNkTE5DLWpPd2pKR3k5ZjVNWjFzOWpqcm0yOGxnUTBIZklYSXdIRldnbjZZdkhFalJWSDFGWHB2WDREaW1kT2xtdERJTThxcFhXOVIyMHhiRlIwekhSSk1pOHNzX3VtcE4wYzdoUVJ2MnVpUGtYUUlucFJt?oc=5>

### Micron CEO: Memory Supply Shortage to Last Into 2028
- Summary: CEO warns of prolonged supply shortage affecting future supply.
- Date: 2026-12-02 | Impact: high | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxPcWl6dGhrZVdqZ3ZpeVY2aWhiVWxIck5DaWRHM0RwbHVvazZZMWNBVXVSWWpzODlGY29QX0FBcWNSekxHYW1IMUdHTGZGNlhrYjRJdDlzR0EwQnFmQXowd3VLR3h0blpNNXZEbGdPYm8tNGZ6aDRsQUtKRG1yLURYSUhOeGpBVFYtb1p6endtZ0ZBdmxHZFAtZDctQ05WcUttbWgtYmRlLWZXLUJqTTBheFlwSEJSaVFOZTVoT0J6WXJQcHZicjdRUFN3X2JOME0?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **10.24** | **6.22** | **7.13** | **379.30** | **863,798,427,648.00 USD** | **200.78** |
| WDC | 11.60 | 13.19 | 19.11 | 55.50 | 123,444,322,304.00 USD | 102.39 |
| STX | 30.50 | 38.70 | 23.00 | 61.00 | 133,533,401,088.00 USD | 117.63 |
| NXPI | 22.57 | 5.98 | 13.71 | 19.30 | 72,293,842,944.00 USD | 24.52 |

Peers fetched as_of: 2026-12-02; MU reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-30
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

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

- https://news.google.com/rss/articles/CBMioAFBVV95cUxNZl9hcGxscE4wOHhvd0NBbG9HSExKQi1PNkpvM3V2Mkw2WkJMa3dBdFlFT0RSMnU0X01VWTZxWGsxR0xxLWRRWHczUndzaThxUG5sdTJIeEFBOUQ3Z182cmFrYlVXbWRSNnNaZWc1WUo5QWdGOU1uWHNtVXlWbFV0aFRGRVk2NXpORFlJZHM5cENBa2pmc1pxTjRybWg2MFIy?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPSUZqUTd0RnVFZ2JDNkFraXVJMTZvZHdBRHR1ZzhCalVUaEJpZmpudm9vWF9QRElSdDFoSVNNS01UT0I4Rjg5Q015LTdLMDZvTG0xS3NmQVlEZ2xtak1wWkVFeUM5cEM0eHlRbjE0RDN1X0kzSDI3NlAyYXFVMHFBSXc5SmJKeEJlbDh0T2xYYWFaSWZuOXMwTEIyUlN6RUQzUWdv?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxPT3pXSzBNbks0MU9YclVIcEZfXzF3YXl5NWFYRFpsRDltZElyanBvZ2dMZnZwQXJEbWl6eHg2aklXRXgxeF9xVUpqWkllVUt6cV9lNDB0MUtvQUdnNTNWNnJscDJ5bFBsY0ZfVVQ4ZndsNmJhdml1LXJXZWxZcGFhQ2ROcE9qaVJ3RlhtOGcyWWpQamFrX2s3RWxYUks2eEFmQTFocTlYTFFuTi1wWkJqbw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOdDJ5Mlp5clF6X0pNUXp4cE5uOGNWc0xadVlmajA0LTdFNnZMX3lVbXE4MjdNV0JCV05wN01iNnROSEx5aXBrN0RQcnRzRkppU0Q2U3g2V1hRbWl5djM3TTY1WFkzTDFEZXBBaXVjVmQ1RGhldTN1enAzeWhJbGFhbnp5U3dVenZDMTd6U2czMlJlTDRES2pjLUdha0hRR0lE?oc=5
- https://news.google.com/rss/articles/CBMi8gFBVV95cUxNdzFqTlJNU0IySnlGWkE1RXUzX2hCZnZfX2xSU25PWGwxM252aDNpTkRrNFg2M2xDb1ZiVG1lbHlPOUF4VHlwNmgycG1aU1MzMWFmWm9DR1RZaTQ3UmRTbmdTY1VFOVc4dXd6amxXNmZGeE5iUlRXQUt4Ykc3M3FRUkV0SkhpRmlmZjJXSUE0NVVBaW0xUGJENl9CM0hYWFRZQ2FDNE9LekpwQUJzSmlRMndmcTZCS0loYmRpTTREZV9KbHJFX0l0MkFuSk91MTJUREVaNG5fTlRSeUllSmJSN0ZseW1BNFRfcU44Z1NyZ3dYUQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNM1M0RnFPMktJUGxrcGZmeTZOTzl6ZWVTN3piN2NIWk1hdVo3M3QwRm1VaUx5dFI1YWo4c2tSaEktbTRUakUydnZkQ1VmeV9oU1JPX2NIMzVSSjNsNkw2VmNZTmhpZVVZZDhQbmVGMFRBMnI3TkJsRDlEbkx4aVdDVG04VWgyNzBsMERDYkxCN3VnUDQzUmZKcEJ1RDdzNnc?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPQktheDI2SnFKWExxZV9oYkhkMk9FQzhEaFlwU2hER29wR2k4MGJ6R19sZ3d2NmRpN09ULU5EcHFJQUlMZDhNcE5NeDJ3SkYxTzJGSzAwN0FCTnFwUU1Vd3JOdGxIWGQxc3R6bERTLWtlaUhZSGlYV3VoZ21peUxlSmFMNHlteS1mdmp3V3JrbzVMMEdBNzhSSjlaYTZyTGp1WkxnZGlkbVlxZ3VxT1Q4?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPQTE2OVctNTRHTUQzOFF6c1BycngxbTlzNGpUVFRtQmhjUVhXZWp5eHVVNWRTbUE2ODZVZ3ZjVEdIT1RqNmFVenRTQW5yS3lYS2tjdE11QmZQa3JFWjJENWRsWkFwLWJkT3o3TG5DZTZZYzF2N18yNmtoZ2w3TjhwM0NXby1MUQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQWEFqdXBZaHlTTEFYVUhQQnBqQjdOdU5UUWhHYzZZSlU1MFRxdGxjMGNWU1ZGOUhMdzRxdmxjMGVXMHdFTUlmN2ZZMF9seDVra0w1ZENfRG15cTlqdUtjLTMyOWh5bWhxQVh5bHRRMXFQOENDR2tVWlB2MVhCa0hlQkVvLWIzTEJUYmk5cnQ4aw?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxPRlJjaFNGMHhHNlgzNGJXZHMweGJUbmd0MkRQQnhxX1FIeWtuZmxETTVDaGZDQVhJeWJBZVR6RVl6eU5LWGNoZnMtVXFtRExhb2R4U2hOTWlDd3g4am1kekxzQmRuNVd4SURVQ1laVDBUMHVtaHVoaTV3ZmFrWC1RYnpVeDdZeVB6ejJ5YlgtRFBOYWxPZHQ0RllQYWF3OWhmRlNMWG5MOElvVTBndmg5UjJfdnkxUQ?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxQZ056LUZ0Z2VFQ016cXZGVjlQSVEyMWlBRjVqcTVPZ0FKd0otRGRKUEQ4OHItTTc5a1BJREpUazdpdlB4VVdMR0t5X1pQSDNHY250UVEwMVBrb0lEak5lRlBKVy0xTkNiYWVMYnlLS3dmOVMtQW16X1BlUGo5NTBfOF9WbzNQZDRIWUpMZVMwX1A0dmhpYnh0OF92dFVuU0ZwVlpfQXdGbWtGREJjQmdXZlhMZFJTaFNNdF9MUjVpcWdXdFpZMGh0N19wSTBvTHJKQmc?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQRlI0ZkJGZktkY1BKUFhlWUVHU0taZmdWU2pScko3bmVlRktfLWhzdTU5LXFOeFViOUtLSGI5dWlWMjZLQU9abVZiaVhCbmdqSWtEa0toT25QZVdWME50Q1hLSWdlVTNSYWpwVFk1T3hDcW1rZktpUFVKZVpWRDhCdEFydUVoUXA5WktJei1zMEVPamVnbHhv?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNWTN1X1gzZk5ibDVrX3BNWEtuaEpWaFBBWnNkTE5DLWpPd2pKR3k5ZjVNWjFzOWpqcm0yOGxnUTBIZklYSXdIRldnbjZZdkhFalJWSDFGWHB2WDREaW1kT2xtdERJTThxcFhXOVIyMHhiRlIwekhSSk1pOHNzX3VtcE4wYzdoUVJ2MnVpUGtYUUlucFJt?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxPcWl6dGhrZVdqZ3ZpeVY2aWhiVWxIck5DaWRHM0RwbHVvazZZMWNBVXVSWWpzODlGY29QX0FBcWNSekxHYW1IMUdHTGZGNlhrYjRJdDlzR0EwQnFmQXowd3VLR3h0blpNNXZEbGdPYm8tNGZ6aDRsQUtKRG1yLURYSUhOeGpBVFYtb1p6endtZ0ZBdmxHZFAtZDctQ05WcUttbWgtYmRlLWZXLUJqTTBheFlwSEJSaVFOZTVoT0J6WXJQcHZicjdRUFN3X2JOME0?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
