# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T05:02:24.060078+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 20, 'rule': 6, 'ai': 9, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 20 unique headlines; 9 named publishers; 5 exact duplicates; 20 HTTPS source links; largest publisher share 55.0%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1030.5601 |
| Return 1D (%) | -1.0048 |
| Return 1W (%) | -0.5788 |
| Return 1M (%) | -3.8687 |
| Return YTD (%) | 23.5893 |
| Return 1Y (%) | 24.5599 |
| Annualized volatility (%) | 20.4109 |
| Beta vs SPY | -0.0995 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.2193 |
| Downside deviation (rf=0, %) | 13.5331 |
| Sortino (rf=0) | 1.8389 |
| Historical VaR 95% (1D, %) | 2.0429 |
| Historical ES 95% (1D, %) | 2.6503 |
| Correlation vs SPY | -0.0773 |
| Tracking error vs SPY (%) | 26.7941 |
| P/E (trailing) | 46.81 |
| P/B | 19.48 |
| EV/EBITDA | 31.23 |
| Revenue growth (%) | 12.60 |
| Forward P/E (estimate) | 41.80 |
| Gross margin (%) | 12.64 |
| Operating margin (%) | 3.75 |
| Return on equity (%) | 35.96 |
| Free cash flow yield (%) | 4.24 |
| MA50 | 1029.5607 |
| Close vs MA50 (%) | 0.0971 |
| MA200 | 959.8531 |
| Close vs MA200 (%) | 7.3664 |
| RSI (14, Wilder) | 44.3197 |
| MACD (12,26) | -3.0763 |
| MACD signal (9) | 6.4814 |
| MACD histogram | -9.5577 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1030.5601 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.0048 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.5788 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.8687 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 23.5893 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 24.5599 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.4109 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.5331 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8389 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0429 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6503 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0773 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.7941 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0995 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2193 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 41.8005 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.6370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.7480 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 35.9580 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2416 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 46.8141 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.3197 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -9.5577 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.0971 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.3664 -> Clearly above the moving-average trend level.

## TAILWINDS

### Costco Stock (COST) Gains After Tariff Refund Update
- Summary: Costco Stock (COST) Gains After Tariff Refund Update
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQdXBVcnRsUGc5RzJHSWpKOFk3RWVBcHBFc3Z0cnh2V0FhbThpQUlCT3JZZmU2TVdBb1FxWlcyakJyMktxUnI0aU5vb2ZsSEM1ZHZyTk5CUUg5QTNvclRlYTdLYmN2OE8tS1A4aTJvaHFUQ3FoQzBGcmNETVl2WEhHR0psRWNCb29XV3VCSUtyaEw2SXN2ZzdGWENKcnBibEc4UkttdGRfNE41Zw?oc=5>

### Costco's Earnings Jumped 26%. Is the Stock a Buy Before 2027?
- Summary: Costco's Earnings Jumped 26%. Is the Stock a Buy Before 2027?
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQOVk1MmVoMzNtUmctcFBZTGlVaElqZndLMXJHclh2ekZuenhYbzY3TGtvWWFxOU5JUEU1VTRxWG9wcmQwWjRZajlaenVDN2pmVk1QeXFpYzgyUnZaX0JXTmpkUUxyLTg1eEw5ZFJvXzZDb1p4MTlYeHZkdzBuSE1rSDFxck04bnJoQl9nT3RYcVJsdFM5ZTUydlRmUFFOUlNhUUE?oc=5>

### Costco: A Richly Priced 'Safety Trade'
- Summary: Costco’s pricing strategy highlighted as a safety trade, potentially affecting consumer perception.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMi9gFBVV95cUxNT05McGhMcVVvU1JqaGpzQ1k4aEtHeklwMzUtQmh4M1lBaWpJZFE5ZEQ3aXlCdGJUUjJSZlRDRjcwU3RuZkVFVHFUbTlTdktTWEl6MXkzVFBROFZhWE1QMWlPZldGY25QYkd4WVIwSXlQaDc1cG12U1BuYlEzbGhSa3B4RGxWalR0VkxoSXMzczFSc2NhREsxN3NYajFxdmJHb3JZQVRVaUZNYmUwdzdOSmswUVctc0FQdlJ0VG9HNjBlaHpJWWROV3Njd3ZNcDFNdXl6YWxtOHJ1OThqdHA2bWVWNG1nQWxfdm5hbUtmNEpJWnk2cHc?oc=5>

### Costco Tariff Refunds Pass on Lower Prices to Customers: Shoppers Save on Coffee, Beef, Christmas Trees and More
- Summary: Tariff refunds lead to lower prices for customers, benefiting Costco’s sales.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihAJBVV95cUxOazUybU81ZGYwNHVZZWt6eGdRTm9WbGxFc01DRHp1aGZuZllyUG5zakNWZmE2Y2Jna3lyVWJzX3lqXzQ0Q0ZybTZ1aU5CT3RTNkc0SHZIdmhFNlRYcElfVTNIMGh1UnBpUjl6aE1oV2h2TFlFdEg2T3VXQ2ZGUUllTFhDaFZMd2IwOFd1Nm5rOTF1YlRmU1Y4ZC1DdnJsWG5YZnF3aWFUdVdYSmRNUzRsc2lCS0J2LW5IblNKa2NVWUUzMWVQNTVMcENIc0RaSm9VbTJ1YkMtNHhYTEVhWHJneTY1aE5lVEdzN0VlcWlHNkxtWk5WbjJPbnlIN25qRldiLWRzRw?oc=5>

## HEADWINDS

### Costco Stock Cools as Jefferies Downgrades on Valuation. How to Play COST Here.
- Summary: Costco Stock Cools as Jefferies Downgrades on Valuation. How to Play COST Here.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQbG9xY0thMDJtQmRBRlVpUThrRnUxVDg3TDFYbFdoel9UdkFva2czYndOMzlwUmVNOXgtUkRTbHJxR0NWSnNLa29OZWNJaVNkb242Z19iSExIUnJZeTVJSjZVQ3B2cHJ5bUJVaEh3c3p6SFJjbXBkckhZbExlOUQwUHhYaGc4NC1DYkwyTXZvenFZQUJUdzVPVllZdmJ6dHpVR29HTXkyQQ?oc=5>

## CATALYSTS

### Costco Just Reported Earnings. Is Now a Good Time to Buy the Stock?
- Summary: Costco Just Reported Earnings. Is Now a Good Time to Buy the Stock?
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmotSE1QVzlJM3UtdktrMm41YjFXVnByazctdXlXaVhlZjJWQXZ1eGpGUC1GWDRCbWs1TWQ0d2dfRGRuOGtWS3hmNjB3QUdIZ25COHVKY19TSE1jalBTSWRxZ3UyY2owZkh0M0dHOU5aNzBwdnQ4aTFIV1RoalZGN1o4ckpReFhYV3NOTTVoN0hQdDBDSmItTmtpSmdQbTA?oc=5>

### Costco is a bad investment right now, analyst says
- Summary: Costco is a bad investment right now, analyst says
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNdmRrZWRLZVFldGpWSnJpWVVwdmE4Vk40WHgzdDVyOUNTMmhneUFOc1RyT1p1eEx2Tlc1TTlCWWRpaG50WjE2aHBjOUFVNnBaRjRnRXFMaFo0VENTQ3Y3WFBRVVBvenNWUGlVbTduMnA2UmYyaVN1dWdfQ2QydklKU3liZ21WZU5FRS1kcjI4aWd0UQ?oc=5>

### Costco Just Paid Its Biggest Special Dividend Ever. History Says What the Stock Did After the Last 3.
- Summary: Costco Just Paid Its Biggest Special Dividend Ever. History Says What the Stock Did After the Last 3.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNbm5nckg2dTZJeUJaMzFMSHhaRG9zZkxvUlgtRkItcUFDQWZ4YVhFUTN0cmFBdWQ4dUVYeVdZRVFZZVJkeXpzLVBTVFY5aDBJaWpqRlBnY0tpNXl4bTQzdjlNWmNxajBmUm5ULU5TTTdlLVA1akVVcTlPdXRtQk9Kc3EyS01xVjZLUGhOYnY4TS1xQjBRcFItNmFMaThKUQ?oc=5>

### Earnings Beat Tests The Costco Stock Case
- Summary: Costco reported earnings that exceeded expectations, prompting a positive market reaction.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNd01jOV92cXJLWlU5REVKYXZDOGdzVF9OckxLRnh5MkdvOVVPNDM1YXNmMkpFUG9tYjI3S2ppck9oT2FEQWJCZ1ZOd1NWT09OYzJJTlhZb0JfWE1aWXYwcklnQnJidEI4TUNlSG13SWNLRm1BUHFKSG05RjlhVTFTT2NxaTV3WHVEbVBvYTFZSHJ6eV9EWDBfRmthazZGQQ?oc=5>

### How Investors Should Play Costco Stock After Its Q1 Earnings Report
- Summary: Q1 earnings release provides new financial data that could influence investment decisions.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQOTNsZENHVXJkTG9pdjdYUmdMeVV3Rmg4UmdRelU4MndSZVBPRFk4eWlUdGtfMHppVEFoZnQwS0FDX3V4SlFZTU9BUmlKOHJDUUdReW9UY3dnMlo5Y1lmYWNobVU2OS1FRDhUWXJjUkRJZkVONTRzdHZqZDNkS2l2QW1vQnNmZ2N6Zm5Pb25yeGtLbDhUOXVKQlJJSW5aX3lL?oc=5>

### Costco Wholesale (COST) Cuts Prices And Expands Wellness, Is The Premium Already Priced In?
- Summary: Costco lowers prices while adding wellness products, potentially boosting sales and customer value.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPOUxZZjNGNndqTWVfWVlUV25HMHpmdmQwR01yalJNX0xlekNMMk1UcThndjRLWW12b1YtME1TMHFlZFhMMjlGTkl3YTRWVmJacE9CYW4zR0NVTjNTcFFHcU8wQ21lbjBQc2xGOGE5RmZ1M2xYakZQUll3cGZXcU5fbG1DZ2lfa3BqTHp3VXJtOFZuZERQRHZVV0tKMDFDSm8?oc=5>

### Is Costco Stock a Buy If You Missed the Special Dividend?
- Summary: Investors evaluate Costco’s special dividend potential and its impact on share value.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE4xYjZWbTAtMnZjZWU5UXZkWEpLSndxNDFIVW9SOGVBLXZDdWNEUXc2VTFIYzU3QUxBS28yeE9fenVzZ3FUUXk5N0hlVXRYMVVaTHpIa1lic2o?oc=5>

### The tariff payback: Costco plans to selectively lower prices (COST)
- Summary: Costco will use tariff refunds to lower prices on select items, aiming to attract customers and boost sales.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxQZDh6OF9GbDNpWXhKenE3UFlqRHprQnZ1QmZaWllPZ1kwY2hmOWUwd0h6bjY2em1XWE5xUXZqejlzeUI1VkstSXhBRlRVTHJwbDRFV0ZSZDJKeDluNmk5aEFJdGJOZzJIWS16MEtYRWIyZEJpbl9OaUxEREtwSEE3cDFvVTdkSElOVy1YYUk2OHpiQmZwV1FYV01GeloyU1FvOVpTTlM3TmMzZk5XTTRzMWpPWVk2eGM?oc=5>

### Costco uses tariff refunds to lower prices on ground beef, toilet paper
- Summary: Costco applies tariff refunds to reduce prices on ground beef and toilet paper, enhancing value for shoppers.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQeUs5UFlMTkxoWU5fb0NSdEpvWXRDaUJvVlYzVnJYSk5jSEZ0Z2FDeWtDdXV2NTBoZnY0LXlrSjdhSHVXVkZGU2ZlVW96WEZid2w1VG4zX09Pd2pTRl84eUszTWpmYWdaRjdxT0dkX1VkSjV1QzdwajNqQkJERXpwaktyODJIR2N5MEFRR3Vublp2emIzd3JyT1J5Mno2N0UtZHoxTXBLMFk5anhkbERpY1JlOWtvaDUtX0hwSjdpRE1PVTBYcExnVnAwZ1FKYWM?oc=5>

### Costco Stock Has One Thing Left To Prove
- Summary: The article discusses Costco's stock performance and future expectations, without a specific event.
- Date: 2026-12-18 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNSlU3MXFaZTg0cFFFbExUcVZGTjRUUWcwUWJXQ3dveUl1MFF3aHF4OGF6OTVKVndOUTJMdWJybktnSnZ0ZTBDTk94dDZaRHVrM2s4ZFVqd0RhMFFEWk5OcENHRVJFRWlKT1VnSFhRcURnbk54WGotVWcyVmZoTXF6T1lZTVJ2Qm1LYzYzM2dEVnEya1RnODVN?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **COST** | **46.81** | **19.48** | **31.23** | **12.60** | **464,941,219,840.00 USD** | **24.56** |
| WMT | 46.75 | 9.72 | 22.88 | 5.20 | 973,496,713,216.00 USD | 7.27 |
| TGT | 14.93 | 3.96 | 9.86 | 7.10 | 72,728,494,080.00 USD | 68.07 |
| BJ | 18.67 | 5.04 | 14.44 | 17.50 | 12,145,025,024.00 USD | -1.18 |

Peers fetched as_of: 2026-12-22; COST reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-10
- Next expected earnings: 2027-03-04 (yfinance; expected dates may change)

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
- Filing date: 2026-12-16
- Revenue (latest available single quarter): 69,597,000,000.00 USD; period 2025-11-24/2026-02-15; fiscal year/reporting period 2026/Q2
- Net income (latest available single quarter): 2,514,000,000.00 USD; period 2026-08-31/2026-11-22; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/909832/000090983226000185/cost-20261122.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQdXBVcnRsUGc5RzJHSWpKOFk3RWVBcHBFc3Z0cnh2V0FhbThpQUlCT3JZZmU2TVdBb1FxWlcyakJyMktxUnI0aU5vb2ZsSEM1ZHZyTk5CUUg5QTNvclRlYTdLYmN2OE8tS1A4aTJvaHFUQ3FoQzBGcmNETVl2WEhHR0psRWNCb29XV3VCSUtyaEw2SXN2ZzdGWENKcnBibEc4UkttdGRfNE41Zw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQOVk1MmVoMzNtUmctcFBZTGlVaElqZndLMXJHclh2ekZuenhYbzY3TGtvWWFxOU5JUEU1VTRxWG9wcmQwWjRZajlaenVDN2pmVk1QeXFpYzgyUnZaX0JXTmpkUUxyLTg1eEw5ZFJvXzZDb1p4MTlYeHZkdzBuSE1rSDFxck04bnJoQl9nT3RYcVJsdFM5ZTUydlRmUFFOUlNhUUE?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE82d293YnJHdmlhRFhDakxJY2V4cE9FeXFiRkhOMnJPdkwyRWpDVEZjaE9yVzJqUzFHRkNYLVJUUjB3Z2pEbVZJV2tXeld2YjhCeVpSSTlmMzk?oc=5
- https://news.google.com/rss/articles/CBMi9gFBVV95cUxNT05McGhMcVVvU1JqaGpzQ1k4aEtHeklwMzUtQmh4M1lBaWpJZFE5ZEQ3aXlCdGJUUjJSZlRDRjcwU3RuZkVFVHFUbTlTdktTWEl6MXkzVFBROFZhWE1QMWlPZldGY25QYkd4WVIwSXlQaDc1cG12U1BuYlEzbGhSa3B4RGxWalR0VkxoSXMzczFSc2NhREsxN3NYajFxdmJHb3JZQVRVaUZNYmUwdzdOSmswUVctc0FQdlJ0VG9HNjBlaHpJWWROV3Njd3ZNcDFNdXl6YWxtOHJ1OThqdHA2bWVWNG1nQWxfdm5hbUtmNEpJWnk2cHc?oc=5
- https://news.google.com/rss/articles/CBMihAJBVV95cUxOazUybU81ZGYwNHVZZWt6eGdRTm9WbGxFc01DRHp1aGZuZllyUG5zakNWZmE2Y2Jna3lyVWJzX3lqXzQ0Q0ZybTZ1aU5CT3RTNkc0SHZIdmhFNlRYcElfVTNIMGh1UnBpUjl6aE1oV2h2TFlFdEg2T3VXQ2ZGUUllTFhDaFZMd2IwOFd1Nm5rOTF1YlRmU1Y4ZC1DdnJsWG5YZnF3aWFUdVdYSmRNUzRsc2lCS0J2LW5IblNKa2NVWUUzMWVQNTVMcENIc0RaSm9VbTJ1YkMtNHhYTEVhWHJneTY1aE5lVEdzN0VlcWlHNkxtWk5WbjJPbnlIN25qRldiLWRzRw?oc=5
- https://news.google.com/rss/articles/CBMiaEFVX3lxTFB4OTFzMzFzYzVLTFZrMmluY1lZdnFzYTdjSEV2MVZyMEVhR1ppNk5ybnpMajM0VzZjT2w0QnExVlRLa2Z5cG55aHM4R1ZrNERiREFWWDVhU0QyTjhxQlNPYmJWakk5WFY5?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQbG9xY0thMDJtQmRBRlVpUThrRnUxVDg3TDFYbFdoel9UdkFva2czYndOMzlwUmVNOXgtUkRTbHJxR0NWSnNLa29OZWNJaVNkb242Z19iSExIUnJZeTVJSjZVQ3B2cHJ5bUJVaEh3c3p6SFJjbXBkckhZbExlOUQwUHhYaGc4NC1DYkwyTXZvenFZQUJUdzVPVllZdmJ6dHpVR29HTXkyQQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmotSE1QVzlJM3UtdktrMm41YjFXVnByazctdXlXaVhlZjJWQXZ1eGpGUC1GWDRCbWs1TWQ0d2dfRGRuOGtWS3hmNjB3QUdIZ25COHVKY19TSE1jalBTSWRxZ3UyY2owZkh0M0dHOU5aNzBwdnQ4aTFIV1RoalZGN1o4ckpReFhYV3NOTTVoN0hQdDBDSmItTmtpSmdQbTA?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPM25XeF9YNmZ0bHVtRk84OXBLTG04V0gyWS1ValQxRGlhU1lVOEpqTkdfR0ZRVW5hekhZeC1EdzRoS1BPTnlJSHZYdGpLUnhmbGlDbkhSVURnTW15XzMydG96RmVrU0hGWW5rbVRva19QSW9CVEVpbDFFYUsyV1VCbEI1eVRqTmlQMkJfUHA1U2tjUnRfU3NSNFFB?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNdmRrZWRLZVFldGpWSnJpWVVwdmE4Vk40WHgzdDVyOUNTMmhneUFOc1RyT1p1eEx2Tlc1TTlCWWRpaG50WjE2aHBjOUFVNnBaRjRnRXFMaFo0VENTQ3Y3WFBRVVBvenNWUGlVbTduMnA2UmYyaVN1dWdfQ2QydklKU3liZ21WZU5FRS1kcjI4aWd0UQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNbm5nckg2dTZJeUJaMzFMSHhaRG9zZkxvUlgtRkItcUFDQWZ4YVhFUTN0cmFBdWQ4dUVYeVdZRVFZZVJkeXpzLVBTVFY5aDBJaWpqRlBnY0tpNXl4bTQzdjlNWmNxajBmUm5ULU5TTTdlLVA1akVVcTlPdXRtQk9Kc3EyS01xVjZLUGhOYnY4TS1xQjBRcFItNmFMaThKUQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNd01jOV92cXJLWlU5REVKYXZDOGdzVF9OckxLRnh5MkdvOVVPNDM1YXNmMkpFUG9tYjI3S2ppck9oT2FEQWJCZ1ZOd1NWT09OYzJJTlhZb0JfWE1aWXYwcklnQnJidEI4TUNlSG13SWNLRm1BUHFKSG05RjlhVTFTT2NxaTV3WHVEbVBvYTFZSHJ6eV9EWDBfRmthazZGQQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQOTNsZENHVXJkTG9pdjdYUmdMeVV3Rmg4UmdRelU4MndSZVBPRFk4eWlUdGtfMHppVEFoZnQwS0FDX3V4SlFZTU9BUmlKOHJDUUdReW9UY3dnMlo5Y1lmYWNobVU2OS1FRDhUWXJjUkRJZkVONTRzdHZqZDNkS2l2QW1vQnNmZ2N6Zm5Pb25yeGtLbDhUOXVKQlJJSW5aX3lL?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPOUxZZjNGNndqTWVfWVlUV25HMHpmdmQwR01yalJNX0xlekNMMk1UcThndjRLWW12b1YtME1TMHFlZFhMMjlGTkl3YTRWVmJacE9CYW4zR0NVTjNTcFFHcU8wQ21lbjBQc2xGOGE5RmZ1M2xYakZQUll3cGZXcU5fbG1DZ2lfa3BqTHp3VXJtOFZuZERQRHZVV0tKMDFDSm8?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE4xYjZWbTAtMnZjZWU5UXZkWEpLSndxNDFIVW9SOGVBLXZDdWNEUXc2VTFIYzU3QUxBS28yeE9fenVzZ3FUUXk5N0hlVXRYMVVaTHpIa1lic2o?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPLUxZZXlHOTV4bVpBUVFDaEtEM3BXTlhDZ0NLcHI2R1VWWnE3UHNlYTdQanhseDFUenljS2ttZ3NMNExZUTVobHJqQnhSeHBfcDZaSU1lZ1NHZkM4QTgtM0lZNlIzTXVRUmVNNV9obVhBdDRkVWdRdTZPdGE3SzNtLXpjcEVqYlVJYUFNOWVWMVFXR1NPeFRrcVg5eGxJV1N6?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxQZDh6OF9GbDNpWXhKenE3UFlqRHprQnZ1QmZaWllPZ1kwY2hmOWUwd0h6bjY2em1XWE5xUXZqejlzeUI1VkstSXhBRlRVTHJwbDRFV0ZSZDJKeDluNmk5aEFJdGJOZzJIWS16MEtYRWIyZEJpbl9OaUxEREtwSEE3cDFvVTdkSElOVy1YYUk2OHpiQmZwV1FYV01GeloyU1FvOVpTTlM3TmMzZk5XTTRzMWpPWVk2eGM?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQeUs5UFlMTkxoWU5fb0NSdEpvWXRDaUJvVlYzVnJYSk5jSEZ0Z2FDeWtDdXV2NTBoZnY0LXlrSjdhSHVXVkZGU2ZlVW96WEZid2w1VG4zX09Pd2pTRl84eUszTWpmYWdaRjdxT0dkX1VkSjV1QzdwajNqQkJERXpwaktyODJIR2N5MEFRR3Vublp2emIzd3JyT1J5Mno2N0UtZHoxTXBLMFk5anhkbERpY1JlOWtvaDUtX0hwSjdpRE1PVTBYcExnVnAwZ1FKYWM?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNSlU3MXFaZTg0cFFFbExUcVZGTjRUUWcwUWJXQ3dveUl1MFF3aHF4OGF6OTVKVndOUTJMdWJybktnSnZ0ZTBDTk94dDZaRHVrM2s4ZFVqd0RhMFFEWk5OcENHRVJFRWlKT1VnSFhRcURnbk54WGotVWcyVmZoTXF6T1lZTVJ2Qm1LYzYzM2dEVnEya1RnODVN?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
