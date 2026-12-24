# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T05:00:54.139149+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 5, 'ai': 8, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 12 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1046.5699 |
| Return 1D (%) | -0.1079 |
| Return 1W (%) | 3.2619 |
| Return 1M (%) | -1.9983 |
| Return YTD (%) | 25.5093 |
| Return 1Y (%) | 26.6178 |
| Annualized volatility (%) | 20.4262 |
| Beta vs SPY | -0.1033 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.2622 |
| Downside deviation (rf=0, %) | 13.5065 |
| Sortino (rf=0) | 1.9089 |
| Historical VaR 95% (1D, %) | 2.0425 |
| Historical ES 95% (1D, %) | 2.6503 |
| Correlation vs SPY | -0.0801 |
| Tracking error vs SPY (%) | 26.8314 |
| P/E (trailing) | 46.76 |
| P/B | 19.46 |
| EV/EBITDA | 31.20 |
| Revenue growth (%) | 12.60 |
| Forward P/E (estimate) | 41.76 |
| Gross margin (%) | 12.64 |
| Operating margin (%) | 3.75 |
| Return on equity (%) | 35.96 |
| Free cash flow yield (%) | 4.25 |
| MA50 | 1034.2656 |
| Close vs MA50 (%) | 1.1897 |
| MA200 | 960.6287 |
| Close vs MA200 (%) | 8.9464 |
| RSI (14, Wilder) | 49.7232 |
| MACD (12,26) | -2.3357 |
| MACD signal (9) | 3.2606 |
| MACD histogram | -5.5963 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1046.5699 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.1079 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.2619 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.9983 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 25.5093 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 26.6178 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.4262 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.5065 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.9089 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0425 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6503 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0801 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.8314 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1033 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2622 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 41.7554 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.6370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.7480 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 35.9580 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2462 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 46.7636 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.7232 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -5.5963 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.1897 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 8.9464 -> Clearly above the moving-average trend level.

## TAILWINDS

### Costco's Earnings Jumped 26%. Is the Stock a Buy Before 2027?
- Summary: Costco's Earnings Jumped 26%. Is the Stock a Buy Before 2027?
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE82d293YnJHdmlhRFhDakxJY2V4cE9FeXFiRkhOMnJPdkwyRWpDVEZjaE9yVzJqUzFHRkNYLVJUUjB3Z2pEbVZJV2tXeld2YjhCeVpSSTlmMzk?oc=5>

## HEADWINDS

### Costco Stock Cools as Jefferies Downgrades on Valuation. How to Play COST Here.
- Summary: Costco Stock Cools as Jefferies Downgrades on Valuation. How to Play COST Here.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPWW9VUjRXN0pzQXgzMTZRUFZFQ0VOWXNLMVhVMjF5NGhKZkFqc1VYeDdWc1pWLTZNNmxzRmdLdzY1amZZV2RyOFVsaGg1VHI2YnNqUUxndVZ4eUR2M3lyM0JLeEFHdTdwNjBwZ3dfOUZLQjFTWjdKWC1KaUVuNDlwODBsLUJqRl9hMDhybGwySzM4QndmWXFSQWtTdWhFUUhxNDdHRDBWYWZYWmUxUDlZV1BZQ0N6MGZxQUhKcVVR?oc=5>

## CATALYSTS

### Costco Shares Gain in Overnight Trading After Insider Sale Filing - Costco Wholesale (NASDAQ:COST)
- Summary: Costco Shares Gain in Overnight Trading After Insider Sale Filing - Costco Wholesale (NASDAQ:COST)
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxPLXhmalAxVUZsWmY2N3FwX0lSRzAzWm1GZl90Q09wTVdPbTZYdGd3dnUzOXBkdWNNanl6aFY0VXRmaWxKT2lHX0lVTFp5Vy1lclVpOEVPd3k1TUJfd2xDWE84cVJ0ZVpjTWVtRUIwdkQ2Q0EyQWlKMFVWZ1A2OXVOVjVaMnR5cjFnREM2dlpxcFNDRXM4S1ozSzNwaFEyek9sMDBnZjl4cEpRc0ZZNmQ4MktzWQ?oc=5>

### Costco Just Reported Earnings. Is Now a Good Time to Buy the Stock?
- Summary: Costco Just Reported Earnings. Is Now a Good Time to Buy the Stock?
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmotSE1QVzlJM3UtdktrMm41YjFXVnByazctdXlXaVhlZjJWQXZ1eGpGUC1GWDRCbWs1TWQ0d2dfRGRuOGtWS3hmNjB3QUdIZ25COHVKY19TSE1jalBTSWRxZ3UyY2owZkh0M0dHOU5aNzBwdnQ4aTFIV1RoalZGN1o4ckpReFhYV3NOTTVoN0hQdDBDSmItTmtpSmdQbTA?oc=5>

### Costco Just Paid Its Biggest Special Dividend Ever. History Says What the Stock Did After the Last 3.
- Summary: Costco Just Paid Its Biggest Special Dividend Ever. History Says What the Stock Did After the Last 3.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNbm5nckg2dTZJeUJaMzFMSHhaRG9zZkxvUlgtRkItcUFDQWZ4YVhFUTN0cmFBdWQ4dUVYeVdZRVFZZVJkeXpzLVBTVFY5aDBJaWpqRlBnY0tpNXl4bTQzdjlNWmNxajBmUm5ULU5TTTdlLVA1akVVcTlPdXRtQk9Kc3EyS01xVjZLUGhOYnY4TS1xQjBRcFItNmFMaThKUQ?oc=5>

### Earnings Beat Tests The Costco Stock Case
- Summary: Costco reported earnings that exceeded expectations, prompting a positive market reaction.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNd01jOV92cXJLWlU5REVKYXZDOGdzVF9OckxLRnh5MkdvOVVPNDM1YXNmMkpFUG9tYjI3S2ppck9oT2FEQWJCZ1ZOd1NWT09OYzJJTlhZb0JfWE1aWXYwcklnQnJidEI4TUNlSG13SWNLRm1BUHFKSG05RjlhVTFTT2NxaTV3WHVEbVBvYTFZSHJ6eV9EWDBfRmthazZGQQ?oc=5>

### Costco Wholesale (COST) Cuts Prices And Expands Wellness, Is The Premium Already Priced In?
- Summary: Costco lowers prices while adding wellness products, potentially boosting sales and customer value.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPOUxZZjNGNndqTWVfWVlUV25HMHpmdmQwR01yalJNX0xlekNMMk1UcThndjRLWW12b1YtME1TMHFlZFhMMjlGTkl3YTRWVmJacE9CYW4zR0NVTjNTcFFHcU8wQ21lbjBQc2xGOGE5RmZ1M2xYakZQUll3cGZXcU5fbG1DZ2lfa3BqTHp3VXJtOFZuZERQRHZVV0tKMDFDSm8?oc=5>

### How Investors Should Play Costco Stock After Its Q1 Earnings Report
- Summary: Q1 earnings release provides new financial data that could influence investment decisions.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQOTNsZENHVXJkTG9pdjdYUmdMeVV3Rmg4UmdRelU4MndSZVBPRFk4eWlUdGtfMHppVEFoZnQwS0FDX3V4SlFZTU9BUmlKOHJDUUdReW9UY3dnMlo5Y1lmYWNobVU2OS1FRDhUWXJjUkRJZkVONTRzdHZqZDNkS2l2QW1vQnNmZ2N6Zm5Pb25yeGtLbDhUOXVKQlJJSW5aX3lL?oc=5>

### Costco uses tariff refunds to lower prices on ground beef, toilet paper
- Summary: Costco applies tariff refunds to reduce prices on ground beef and toilet paper, enhancing value for shoppers.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQeUs5UFlMTkxoWU5fb0NSdEpvWXRDaUJvVlYzVnJYSk5jSEZ0Z2FDeWtDdXV2NTBoZnY0LXlrSjdhSHVXVkZGU2ZlVW96WEZid2w1VG4zX09Pd2pTRl84eUszTWpmYWdaRjdxT0dkX1VkSjV1QzdwajNqQkJERXpwaktyODJIR2N5MEFRR3Vublp2emIzd3JyT1J5Mno2N0UtZHoxTXBLMFk5anhkbERpY1JlOWtvaDUtX0hwSjdpRE1PVTBYcExnVnAwZ1FKYWM?oc=5>

### The tariff payback: Costco plans to selectively lower prices (COST)
- Summary: Costco intends to reduce prices selectively to offset tariff impacts, potentially boosting sales volume.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPM2loZHZrMHFGODhpM0hXUGZqUXRMU25hWjFLa1NVcC00NGhVOHdxT0FCQkpLRk9vNlktMFdPRWFaUG92d2FSMVhJaG5ZZkM1WGRuZU1DMVZlVjl6bEl4NWZFX3dUS3BaZllwd3llRXlXMjg5UklTWkpjclY1dHl5UXhyOTEzZ09faEtOVkFSd01QSFNTdVI2azNpVl9OUQ?oc=5>

### Costco Tariff Refunds Pass on Lower Prices to Customers: Shoppers Save on Coffee, Beef, Christmas Trees and More
- Summary: Costco passes tariff refund savings to customers, lowering prices on key items like coffee, beef, and Christmas trees.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMihAJBVV95cUxOazUybU81ZGYwNHVZZWt6eGdRTm9WbGxFc01DRHp1aGZuZllyUG5zakNWZmE2Y2Jna3lyVWJzX3lqXzQ0Q0ZybTZ1aU5CT3RTNkc0SHZIdmhFNlRYcElfVTNIMGh1UnBpUjl6aE1oV2h2TFlFdEg2T3VXQ2ZGUUllTFhDaFZMd2IwOFd1Nm5rOTF1YlRmU1Y4ZC1DdnJsWG5YZnF3aWFUdVdYSmRNUzRsc2lCS0J2LW5IblNKa2NVWUUzMWVQNTVMcENIc0RaSm9VbTJ1YkMtNHhYTEVhWHJneTY1aE5lVEdzN0VlcWlHNkxtWk5WbjJPbnlIN25qRldiLWRzRw?oc=5>

### Costco Is Giving Shoppers Most of Its $489 Million in Tariff Refunds. Charlie Munger Told Shareholders in 2011 Why That Creates ‘Ferocious Customer Loyalty’
- Summary: Costco distributes $489M tariff refunds to shoppers, boosting loyalty and reducing prices on various goods.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMi2AJBVV95cUxNT0dYYUtiZXlYaEFHNkRZbFJNbUJ1Z0dwdG1OdjliRWRiRjJHX1JYSTgzNk5Sazd2cUVsOHBUZmpFMWFoekxILU1xb2FPOWppYjdZcmdvOF9zQmlUek82X0FhQ0t5SUVpYWRhQnQ2WnVjMTVISHk3V1RiVXJPTk1RTHVUVnBHQXlzUlFrWXkyZ0xLMlMwRlVac19jRER0NllqQTluUUFQeDJpaEpHQWFEM1puejdVRTR1RzJTY2FiYzZQUldEbHI4VnZwb0xOMDBkWmM5amFDNmxhTmJ5VE5Ib3R3MzBBLVRXRk0xS2dISGtqT3VuN01sLTBWbkJnd3VkUmxUNUpnSkNLNEU4NG1GUGh5N0lnVlZtcmVqN2x2X2VTRjAybEJxNmY4NXhwdXd2enBZa1BsMk5UMGJaWjVrbjdYbjllaUxrMFZXVE1Ic2RHSTAyekh2WQ?oc=5>

## RISKS

### Costco Executive Vice President Rubanenko Sells Shares
- Summary: Executive Rubanenko sold shares, indicating potential insider activity.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOQ3FyajRNUXBZVDdjMnY1emZZTVgzcGh5WGxwdW92MmJNcU1mcndKNU9tOVFQSDktTURfTzlKRDVmQ3VtbDlXSXJRVDJ4OEVmZzBKN3p0TlhNMW5UXzNEWHQwUnZTV0NZTGJOX0hDN2dfTkpMc1pqc0ZFOU43bEVCZkxBUDJ0N0FFRkNTQTdNM29TTmRIRFVNTnlPSW15Ti1Bd1gyYjBrMEtxSUdLNWN0c1pIYU9CQQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **COST** | **46.76** | **19.46** | **31.20** | **12.60** | **464,439,738,368.00 USD** | **26.62** |
| WMT | 46.90 | 9.75 | 22.95 | 5.20 | 976,743,301,120.00 USD | 12.16 |
| TGT | 14.91 | 3.95 | 9.84 | 7.10 | 72,615,313,408.00 USD | 76.00 |
| BJ | 18.66 | 5.04 | 14.43 | 17.50 | 12,137,448,448.00 USD | 2.11 |

Peers fetched as_of: 2026-12-23; COST reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-10
- Next expected earnings: 2027-03-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-23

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

- https://news.google.com/rss/articles/CBMiWEFVX3lxTE82d293YnJHdmlhRFhDakxJY2V4cE9FeXFiRkhOMnJPdkwyRWpDVEZjaE9yVzJqUzFHRkNYLVJUUjB3Z2pEbVZJV2tXeld2YjhCeVpSSTlmMzk?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPWW9VUjRXN0pzQXgzMTZRUFZFQ0VOWXNLMVhVMjF5NGhKZkFqc1VYeDdWc1pWLTZNNmxzRmdLdzY1amZZV2RyOFVsaGg1VHI2YnNqUUxndVZ4eUR2M3lyM0JLeEFHdTdwNjBwZ3dfOUZLQjFTWjdKWC1KaUVuNDlwODBsLUJqRl9hMDhybGwySzM4QndmWXFSQWtTdWhFUUhxNDdHRDBWYWZYWmUxUDlZV1BZQ0N6MGZxQUhKcVVR?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPLXhmalAxVUZsWmY2N3FwX0lSRzAzWm1GZl90Q09wTVdPbTZYdGd3dnUzOXBkdWNNanl6aFY0VXRmaWxKT2lHX0lVTFp5Vy1lclVpOEVPd3k1TUJfd2xDWE84cVJ0ZVpjTWVtRUIwdkQ2Q0EyQWlKMFVWZ1A2OXVOVjVaMnR5cjFnREM2dlpxcFNDRXM4S1ozSzNwaFEyek9sMDBnZjl4cEpRc0ZZNmQ4MktzWQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmotSE1QVzlJM3UtdktrMm41YjFXVnByazctdXlXaVhlZjJWQXZ1eGpGUC1GWDRCbWs1TWQ0d2dfRGRuOGtWS3hmNjB3QUdIZ25COHVKY19TSE1jalBTSWRxZ3UyY2owZkh0M0dHOU5aNzBwdnQ4aTFIV1RoalZGN1o4ckpReFhYV3NOTTVoN0hQdDBDSmItTmtpSmdQbTA?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPM25XeF9YNmZ0bHVtRk84OXBLTG04V0gyWS1ValQxRGlhU1lVOEpqTkdfR0ZRVW5hekhZeC1EdzRoS1BPTnlJSHZYdGpLUnhmbGlDbkhSVURnTW15XzMydG96RmVrU0hGWW5rbVRva19QSW9CVEVpbDFFYUsyV1VCbEI1eVRqTmlQMkJfUHA1U2tjUnRfU3NSNFFB?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNbm5nckg2dTZJeUJaMzFMSHhaRG9zZkxvUlgtRkItcUFDQWZ4YVhFUTN0cmFBdWQ4dUVYeVdZRVFZZVJkeXpzLVBTVFY5aDBJaWpqRlBnY0tpNXl4bTQzdjlNWmNxajBmUm5ULU5TTTdlLVA1akVVcTlPdXRtQk9Kc3EyS01xVjZLUGhOYnY4TS1xQjBRcFItNmFMaThKUQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNd01jOV92cXJLWlU5REVKYXZDOGdzVF9OckxLRnh5MkdvOVVPNDM1YXNmMkpFUG9tYjI3S2ppck9oT2FEQWJCZ1ZOd1NWT09OYzJJTlhZb0JfWE1aWXYwcklnQnJidEI4TUNlSG13SWNLRm1BUHFKSG05RjlhVTFTT2NxaTV3WHVEbVBvYTFZSHJ6eV9EWDBfRmthazZGQQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPOUxZZjNGNndqTWVfWVlUV25HMHpmdmQwR01yalJNX0xlekNMMk1UcThndjRLWW12b1YtME1TMHFlZFhMMjlGTkl3YTRWVmJacE9CYW4zR0NVTjNTcFFHcU8wQ21lbjBQc2xGOGE5RmZ1M2xYakZQUll3cGZXcU5fbG1DZ2lfa3BqTHp3VXJtOFZuZERQRHZVV0tKMDFDSm8?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQOTNsZENHVXJkTG9pdjdYUmdMeVV3Rmg4UmdRelU4MndSZVBPRFk4eWlUdGtfMHppVEFoZnQwS0FDX3V4SlFZTU9BUmlKOHJDUUdReW9UY3dnMlo5Y1lmYWNobVU2OS1FRDhUWXJjUkRJZkVONTRzdHZqZDNkS2l2QW1vQnNmZ2N6Zm5Pb25yeGtLbDhUOXVKQlJJSW5aX3lL?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQeUs5UFlMTkxoWU5fb0NSdEpvWXRDaUJvVlYzVnJYSk5jSEZ0Z2FDeWtDdXV2NTBoZnY0LXlrSjdhSHVXVkZGU2ZlVW96WEZid2w1VG4zX09Pd2pTRl84eUszTWpmYWdaRjdxT0dkX1VkSjV1QzdwajNqQkJERXpwaktyODJIR2N5MEFRR3Vublp2emIzd3JyT1J5Mno2N0UtZHoxTXBLMFk5anhkbERpY1JlOWtvaDUtX0hwSjdpRE1PVTBYcExnVnAwZ1FKYWM?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPM2loZHZrMHFGODhpM0hXUGZqUXRMU25hWjFLa1NVcC00NGhVOHdxT0FCQkpLRk9vNlktMFdPRWFaUG92d2FSMVhJaG5ZZkM1WGRuZU1DMVZlVjl6bEl4NWZFX3dUS3BaZllwd3llRXlXMjg5UklTWkpjclY1dHl5UXhyOTEzZ09faEtOVkFSd01QSFNTdVI2azNpVl9OUQ?oc=5
- https://news.google.com/rss/articles/CBMihAJBVV95cUxOazUybU81ZGYwNHVZZWt6eGdRTm9WbGxFc01DRHp1aGZuZllyUG5zakNWZmE2Y2Jna3lyVWJzX3lqXzQ0Q0ZybTZ1aU5CT3RTNkc0SHZIdmhFNlRYcElfVTNIMGh1UnBpUjl6aE1oV2h2TFlFdEg2T3VXQ2ZGUUllTFhDaFZMd2IwOFd1Nm5rOTF1YlRmU1Y4ZC1DdnJsWG5YZnF3aWFUdVdYSmRNUzRsc2lCS0J2LW5IblNKa2NVWUUzMWVQNTVMcENIc0RaSm9VbTJ1YkMtNHhYTEVhWHJneTY1aE5lVEdzN0VlcWlHNkxtWk5WbjJPbnlIN25qRldiLWRzRw?oc=5
- https://news.google.com/rss/articles/CBMi2AJBVV95cUxNT0dYYUtiZXlYaEFHNkRZbFJNbUJ1Z0dwdG1OdjliRWRiRjJHX1JYSTgzNk5Sazd2cUVsOHBUZmpFMWFoekxILU1xb2FPOWppYjdZcmdvOF9zQmlUek82X0FhQ0t5SUVpYWRhQnQ2WnVjMTVISHk3V1RiVXJPTk1RTHVUVnBHQXlzUlFrWXkyZ0xLMlMwRlVac19jRER0NllqQTluUUFQeDJpaEpHQWFEM1puejdVRTR1RzJTY2FiYzZQUldEbHI4VnZwb0xOMDBkWmM5amFDNmxhTmJ5VE5Ib3R3MzBBLVRXRk0xS2dISGtqT3VuN01sLTBWbkJnd3VkUmxUNUpnSkNLNEU4NG1GUGh5N0lnVlZtcmVqN2x2X2VTRjAybEJxNmY4NXhwdXd2enBZa1BsMk5UMGJaWjVrbjdYbjllaUxrMFZXVE1Ic2RHSTAyekh2WQ?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOQ3FyajRNUXBZVDdjMnY1emZZTVgzcGh5WGxwdW92MmJNcU1mcndKNU9tOVFQSDktTURfTzlKRDVmQ3VtbDlXSXJRVDJ4OEVmZzBKN3p0TlhNMW5UXzNEWHQwUnZTV0NZTGJOX0hDN2dfTkpMc1pqc0ZFOU43bEVCZkxBUDJ0N0FFRkNTQTdNM29TTmRIRFVNTnlPSW15Ti1Bd1gyYjBrMEtxSUdLNWN0c1pIYU9CQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
