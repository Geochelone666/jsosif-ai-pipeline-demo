# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:59:40.936940+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 20, 'rule': 0, 'ai': 11, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 20 unique headlines; 7 named publishers; 5 exact duplicates; 20 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 577.7400 |
| Return 1D (%) | 0.2725 |
| Return 1W (%) | 2.9142 |
| Return 1M (%) | 1.3579 |
| Return YTD (%) | 14.9388 |
| Return 1Y (%) | 16.8261 |
| Annualized volatility (%) | 15.1362 |
| Beta vs SPY | 0.1242 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 1.0388 |
| Downside deviation (rf=0, %) | 10.1358 |
| Sortino (rf=0) | 1.5512 |
| Historical VaR 95% (1D, %) | 1.4033 |
| Historical ES 95% (1D, %) | 2.0253 |
| Correlation vs SPY | 0.1301 |
| Tracking error vs SPY (%) | 20.4440 |
| P/E (trailing) | 16.17 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 25.60 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.23 |
| MA50 | 562.6754 |
| Close vs MA50 (%) | 2.6773 |
| MA200 | 510.0357 |
| Close vs MA200 (%) | 13.2744 |
| RSI (14, Wilder) | 57.8708 |
| MACD (12,26) | 0.8884 |
| MACD signal (9) | 1.6387 |
| MACD histogram | -0.7503 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 577.7400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.2725 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.9142 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.3579 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 14.9388 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 16.8261 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1362 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.1358 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5512 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4033 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0253 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1301 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.4440 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1242 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0388 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.6028 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2281 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.1686 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.8708 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.7503 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.6773 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 13.2744 -> Clearly above the moving-average trend level.

## TAILWINDS

### Berkshire Hathaway Vs. The S&P 500: Five Years Later (NYSE:BRK.B)
- Summary: Comparison of Berkshire’s performance versus S&P 500 over five years, highlighting relative returns.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPdjhXR1hEUF94TUNNX1FQZjV0bEVNMWtIMkxrNWVpZS1aMU9XM0t6bkw4LXBxZDd0ZVV0VkZ6RzFCcERFVnpBSlZMSFNxQ3VlUVVlTG1LcmoxWS1IbHVsdThFLS1RYmNqaE1fS0dJRFcyaGVMWFItb0ZkY1FlYUhZMzlVenpRZWROclN2TXo1OA?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Berkshire boosts stake in Delta Air Lines to 10.6% (BRK.B)
- Summary: Berkshire boosts stake in Delta Air Lines to 10.6%.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxONzh0OXVxMHZUYjdDdFNnZmlqajhTUG9KRkxjU3d1SERUWThTX1hxM3hkOVpjRjd0SjhLZkxTSmlrWHRiWjhiTTQzczVfNFROb1ppTUEzVzNDY0o5WC1FMUJwVEJPS2ZTcWZMaGpGVEZBbURRckFOMExTbi1jV1AzVUhsZVZEdw?oc=5>

### Berkshire Hathaway now owns 10% of Delta Air Lines
- Summary: Berkshire now owns 10% of Delta Air Lines.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNZktzeTk2VG5ELVpDcm9fbi1WWUd3cC1PLW9QcHF5Mm9uVFB0TXZnNTdRaVQ5dFNDbFFVLVd5YjFfZm5jS2FCVHlKSFNHdnkxUFlfVWNWemk3Qjd5SE0wb0x2THNqeGlHT2JGZlhad3JQd3MtVkpscXk5bVNrNG9sMDNZZjNfUEplajluNU40Ym5ZbGRBOEtsZVN5NTlNam5hOWdrekVwaEM5VGJFVkNtYURFcw?oc=5>

### Berkshire Hathaway Owns Alphabet. Here's Why Warren Buffett's Successor Might Buy More.
- Summary: Potential future acquisition of Alphabet shares.
- Date: 2026-12-20 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNWjBwRFFEQzlTQ2t2bkdZZUxxNmwtS3JRR2IybHRqbU5xUHRCYWVxM2NSSmQwek5YZkhRajgyQ2xsTW1hUGtlbHpMR3NFQVM4bFdUeHMzT0NpdGdGci1ZN1ZISTlnVVM4eDJmNTNIaTZDbFhpTTNfSlYydmtiVEcyeGF4MWsxWUU1bUVHaVJjeVNtejhHZUdfZnJjUFB6VlprTWV1ZkpR?oc=5>

### Warren Buffett Is Gone and Berkshire Hathaway Is Crushing the S&P 500 — These 4 Dividend Stocks Are Must-Own Gems for 2027
- Summary: Berkshire’s performance surpasses S&P 500, highlighting dividend stocks for 2027.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxOSWNpY0llVlZfN3cxYmxHQy1NTDVMOVBJMVJxRl9YeWRhZ1o2ZXRwRVI4NFFNTThISWtjZlJkM0dBXzNoYk1VcXdvNFdKY0hIRFNlbVNZZml1Qzg1Q0o2VUk0Rjl6VVRuelhLM0hNYXpSWGdvSHBsbUZKcXE5OVNSbG0wOXctTU1OS0djUlFjUnZIZXlnNTRBSklhcFp0RU1KdkJ3ak13?oc=5>

### Buffett Gave Berkshire Shares, Not Cash. Should You?
- Summary: Buffett transferred shares to Berkshire instead of cash.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQUU9QUDVoakhjZ3o4RkxVX0lkODQyQS1WMGU3QmF5UGYxMU9iUmRaMGwwRHR3NVNjcEJKcUtiTHlGRF8wV2dWaUZmVm5xdVFLbmZ4eVJwZW5tYXJBVG5KZDhfVF9Rb09HN1NlbENYZEhadXlsTlpOd0V1S2F1d2lfeF9HanQ5ZzJ0Q2V5MHdYZzdhUlFWSE5lOHk5Y3lXcnZYQUJJQmMyWUJJMkdBYTZxbQ?oc=5>

### Warren Buffett Bought Mastercard 15 Years Ago and Sold It All This Year. $5,000 Invested Then Is Now Worth This
- Summary: Buffett sold all Mastercard shares this year.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxNVlFNaFhBS2lIRUkyZFctaEh3eXhVQU95UExWZm1nWkVXQzBzNVhMVzY4UTBfQUhkUXZMMHBlZnQ2R01iTlBzQXJkcjM0WUgza2VWUW1KRkZ5bzFCZVcwaWdvNWp2VDNnbVFLSnpWWkdVQ0RuWVQtaEF5SlR6QjhZNzZ2MWFoeGFORWRuMkhheGQwZ3hYNGd2NHZHMVA3SnQtNnNOYThfU1Y2MVpIMEY5Ry1MTElBRmUza0VuV040SjVWVkpJSzdoR1BvSTZkYmc3cmNDMzJQTXpyR3JtcmVFbDgyemFqLXlrSjgw?oc=5>

### The Lesser-Known Berkshire Hathaway Dividend Stocks Most Investors Overlook
- Summary: Highlights overlooked Berkshire dividend stocks.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOTUJ6SWxnbVFOTE90VHdmRUdoeW54d1BDdEFfUDlBMldxaEdCVXNKc0tEVThhQXQ3OHI2ODJCQ05IV1YxN0lyeXpETFZvSFFkUFQwY0RUOWJFcEtCNnBkTEhYbWJLQlZ5YnNaUTJua1BGQ3pqVjFzdFc0ZGZXam9UY3FRVWlnMWFPZ0ZzUFRMZjQtcjUyNjgyN3ZDeVlyVnZfVk5meFFIUEs?oc=5>

### Berkshire Hathaway Stock Leads Large Caps With Strong Interest Coverage
- Summary: Berkshire Hathaway’s stock outperforms large caps, showing robust interest coverage.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQcHB0TF9lamhMTXoxd0hOTk0zVEsyY0xMNVc1OF9lSnU1ZXM2eFM5d2xHQ1pJOHlMQnZiajZyVTB5blZIU1RkbURna1BSb3lfSk42QkZ0MXRnb21BRHRJMmJrLWYxRmlmQXdJZXM4U3B6Z1lONjFXWlJhN08ySDV5eVVsZ0U3OVgybDdKZlhIUHhUa3hQRDFKbGt3aXQtcW5HQWw4?oc=5>

### Berkshire Hathaway Stock Hasn’t Had a Losing Year Since 2015
- Summary: Berkshire Hathaway’s stock has maintained positive returns for over a decade.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxOcjJHM2JSMkRJeEstSHIycWZub3luTHJEV0wxZ0pvN2YzSnBTNFQxallPeG9ET1VDRDhHZjc3SlNHSlp1MWE3aFlCQXVNc2hiY0UwOHc0RmdOLUhSbG9IQXFaQzhsUXF3MXI4QlBicDNReG5IaV93azVtTE50RGJTcHlvZWpmSFhCMVl3MDBUTWxpR183VlBiZGFULVpYQVhsbThtN2xR?oc=5>

### Berkshire Buys More Delta Shares: What Makes the Airline Stand Out?
- Summary: Berkshire Hathaway increased its stake in Delta Air Lines, signaling confidence in the airline’s performance and potential for future growth.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQYk92R0J3QUdiT0lNWndwMGlQRFB4V3J4VDlGbm9sT01BZ0FVMXBPVUxsZzlaaXl4b2hUbHJSZUNUOThyRkxtVEd2NVBZZUFYNzlPT0lqaVVOWi04N3ZZNDVyQklPdzcwX0swT3VDMmd6RkREQXF4SlNGMVRyNWZ2anJWX3BHWlNMRXBOeFEydmV5U2phdW9ONzloQTVCUQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.17** | **0.00** | **-2.04** | **11.20** | **1,241,080,397,824.00 USD** | **16.83** |
| MKL | 13.09 | 1.23 | 7.57 | -11.20 | 22,723,260,416.00 USD | -15.13 |
| FFH.TO | 11.10 | 1.54 | 9.30 | 1.90 | 60,448,772,096.00 CAD | 16.25 |
| L | 14.38 | 1.16 | 8.30 | 1.90 | 21,253,871,616.00 USD | -2.27 |

Peers fetched as_of: 2026-12-22; BRK-B reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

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

- https://news.google.com/rss/articles/CBMijwFBVV95cUxPdjhXR1hEUF94TUNNX1FQZjV0bEVNMWtIMkxrNWVpZS1aMU9XM0t6bkw4LXBxZDd0ZVV0VkZ6RzFCcERFVnpBSlZMSFNxQ3VlUVVlTG1LcmoxWS1IbHVsdThFLS1RYmNqaE1fS0dJRFcyaGVMWFItb0ZkY1FlYUhZMzlVenpRZWROclN2TXo1OA?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxONzh0OXVxMHZUYjdDdFNnZmlqajhTUG9KRkxjU3d1SERUWThTX1hxM3hkOVpjRjd0SjhLZkxTSmlrWHRiWjhiTTQzczVfNFROb1ppTUEzVzNDY0o5WC1FMUJwVEJPS2ZTcWZMaGpGVEZBbURRckFOMExTbi1jV1AzVUhsZVZEdw?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNZktzeTk2VG5ELVpDcm9fbi1WWUd3cC1PLW9QcHF5Mm9uVFB0TXZnNTdRaVQ5dFNDbFFVLVd5YjFfZm5jS2FCVHlKSFNHdnkxUFlfVWNWemk3Qjd5SE0wb0x2THNqeGlHT2JGZlhad3JQd3MtVkpscXk5bVNrNG9sMDNZZjNfUEplajluNU40Ym5ZbGRBOEtsZVN5NTlNam5hOWdrekVwaEM5VGJFVkNtYURFcw?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNWjBwRFFEQzlTQ2t2bkdZZUxxNmwtS3JRR2IybHRqbU5xUHRCYWVxM2NSSmQwek5YZkhRajgyQ2xsTW1hUGtlbHpMR3NFQVM4bFdUeHMzT0NpdGdGci1ZN1ZISTlnVVM4eDJmNTNIaTZDbFhpTTNfSlYydmtiVEcyeGF4MWsxWUU1bUVHaVJjeVNtejhHZUdfZnJjUFB6VlprTWV1ZkpR?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOSWNpY0llVlZfN3cxYmxHQy1NTDVMOVBJMVJxRl9YeWRhZ1o2ZXRwRVI4NFFNTThISWtjZlJkM0dBXzNoYk1VcXdvNFdKY0hIRFNlbVNZZml1Qzg1Q0o2VUk0Rjl6VVRuelhLM0hNYXpSWGdvSHBsbUZKcXE5OVNSbG0wOXctTU1OS0djUlFjUnZIZXlnNTRBSklhcFp0RU1KdkJ3ak13?oc=5
- https://news.google.com/rss/articles/CBMi9gFBVV95cUxPSWtRaHVuQzFpSVlkejdjcHJJellYWHJzZEtPVExfeG1oX0hzRVdDMnplc1VxTjFBUHV6RVo3aXRSMVdWUlFLQ256akJzaExpeUtEWnEwMHFXWGRUZkx0aHhWalc0UXFOa0VzWTlpeGYyWHRKbXhGZUZia3Y4bmZiNV9jcWFxZUcwVXdPcFEwd2lTSmI2dUtZRk51amUxaXpfRGFJZnY3bTNJdV9VNDd0a0RjVE4weFBWOS1CaU1FbFcwaExaM0hyUnFPV2V2b3poQ2V0UGVzalNRQ0RsbVgtMVpBRmNKRXBwY183NjI1QXlTVEtUR1E?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQUU9QUDVoakhjZ3o4RkxVX0lkODQyQS1WMGU3QmF5UGYxMU9iUmRaMGwwRHR3NVNjcEJKcUtiTHlGRF8wV2dWaUZmVm5xdVFLbmZ4eVJwZW5tYXJBVG5KZDhfVF9Rb09HN1NlbENYZEhadXlsTlpOd0V1S2F1d2lfeF9HanQ5ZzJ0Q2V5MHdYZzdhUlFWSE5lOHk5Y3lXcnZYQUJJQmMyWUJJMkdBYTZxbQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQa0pFWTJtWlkwTTdiX1Z6akJ0RDcyVk1DV1o2dXM5U1hyVVd4VHFlN3BFUjhuYkR6X2M1VFdfOW0yY3JjZzd6RHZsWnZsSWtYWlBtUC1CNm5ObS16RFFZYkpqdXc3VjJUdDNvbzI3RzNoUDVmbjV1SGxRWVR5MjgwWjR4ekdBNmU3cnlHNHo2ZkVSa3dZUU1GcDV3SXJ0M0E?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxNVlFNaFhBS2lIRUkyZFctaEh3eXhVQU95UExWZm1nWkVXQzBzNVhMVzY4UTBfQUhkUXZMMHBlZnQ2R01iTlBzQXJkcjM0WUgza2VWUW1KRkZ5bzFCZVcwaWdvNWp2VDNnbVFLSnpWWkdVQ0RuWVQtaEF5SlR6QjhZNzZ2MWFoeGFORWRuMkhheGQwZ3hYNGd2NHZHMVA3SnQtNnNOYThfU1Y2MVpIMEY5Ry1MTElBRmUza0VuV040SjVWVkpJSzdoR1BvSTZkYmc3cmNDMzJQTXpyR3JtcmVFbDgyemFqLXlrSjgw?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOTUJ6SWxnbVFOTE90VHdmRUdoeW54d1BDdEFfUDlBMldxaEdCVXNKc0tEVThhQXQ3OHI2ODJCQ05IV1YxN0lyeXpETFZvSFFkUFQwY0RUOWJFcEtCNnBkTEhYbWJLQlZ5YnNaUTJua1BGQ3pqVjFzdFc0ZGZXam9UY3FRVWlnMWFPZ0ZzUFRMZjQtcjUyNjgyN3ZDeVlyVnZfVk5meFFIUEs?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNUlFLZHdkcXpuTDMybzB1c1RqY0hPNWk3Y1RBMEZlSVFDeXBLNXY0LUh5Tno4b2t3WHRyV0w4VUdFZkdIei1ZSkhlX05nbHdkYV84d1NlXzNTWmsxSERxVHJHaXVKYllZLU1tQlpLR0JYX0VDa29fVVRmWGtHUkpycC10Qm9BS3hBYU5mU3dnaWU0amVVaWFoS2hBS1pIdk1DY1BkSVRQeWJ0WktLTnUzMEtnRGR6YXFBZE9n?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQcHB0TF9lamhMTXoxd0hOTk0zVEsyY0xMNVc1OF9lSnU1ZXM2eFM5d2xHQ1pJOHlMQnZiajZyVTB5blZIU1RkbURna1BSb3lfSk42QkZ0MXRnb21BRHRJMmJrLWYxRmlmQXdJZXM4U3B6Z1lONjFXWlJhN08ySDV5eVVsZ0U3OVgybDdKZlhIUHhUa3hQRDFKbGt3aXQtcW5HQWw4?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOcjJHM2JSMkRJeEstSHIycWZub3luTHJEV0wxZ0pvN2YzSnBTNFQxallPeG9ET1VDRDhHZjc3SlNHSlp1MWE3aFlCQXVNc2hiY0UwOHc0RmdOLUhSbG9IQXFaQzhsUXF3MXI4QlBicDNReG5IaV93azVtTE50RGJTcHlvZWpmSFhCMVl3MDBUTWxpR183VlBiZGFULVpYQVhsbThtN2xR?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOUnl3OVcyZ2JTelRYc0RuMjFkS0FmSHFPNU9aQmo0aFhnaF9LaG4zSDFWTXdSV2pUYWF6eDFfUXhRT0JJY082UHlxY1lGOWlEVnRURmN6UWUxRjNkcXVzZG85QUtnbE5RY05Ha2tydG9veDFSN1Bqcjl6ODBfVGZUeXV1NUVTR2pnQ29MVC1MVE9icXZneUdkMWhNay0?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQYk92R0J3QUdiT0lNWndwMGlQRFB4V3J4VDlGbm9sT01BZ0FVMXBPVUxsZzlaaXl4b2hUbHJSZUNUOThyRkxtVEd2NVBZZUFYNzlPT0lqaVVOWi04N3ZZNDVyQklPdzcwX0swT3VDMmd6RkREQXF4SlNGMVRyNWZ2anJWX3BHWlNMRXBOeFEydmV5U2phdW9ONzloQTVCUQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
