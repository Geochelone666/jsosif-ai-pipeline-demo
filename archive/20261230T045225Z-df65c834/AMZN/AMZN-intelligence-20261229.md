# AMZN Intelligence Report

- ticker: **AMZN**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/AMZN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMZN/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T04:52:46.346930+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 3, 'ai': 9, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/AMZN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 11 named publishers; 0 exact duplicates; 18 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 273.9900 |
| Return 1D (%) | -0.0183 |
| Return 1W (%) | 0.4252 |
| Return 1M (%) | 7.8191 |
| Return YTD (%) | 18.7029 |
| Return 1Y (%) | 18.0635 |
| Annualized volatility (%) | 35.0124 |
| Beta vs SPY | 1.2174 |
| Max drawdown (%) | -19.6419 |
| Sharpe (rf=0) | 0.6475 |
| Downside deviation (rf=0, %) | 21.5555 |
| Sortino (rf=0) | 1.0518 |
| Historical VaR 95% (1D, %) | 3.2284 |
| Historical ES 95% (1D, %) | 4.1300 |
| Correlation vs SPY | 0.5513 |
| Tracking error vs SPY (%) | 29.4145 |
| P/E (trailing) | 22.15 |
| P/B | 4.83 |
| EV/EBITDA | 17.16 |
| Revenue growth (%) | 12.10 |
| Forward P/E (estimate) | 25.06 |
| Gross margin (%) | 51.37 |
| Operating margin (%) | 13.09 |
| Return on equity (%) | 27.42 |
| Free cash flow yield (%) | -1.17 |
| MA50 | 258.5636 |
| Close vs MA50 (%) | 5.9662 |
| MA200 | 251.5425 |
| Close vs MA200 (%) | 8.9239 |
| RSI (14, Wilder) | 63.4094 |
| MACD (12,26) | 4.5277 |
| MACD signal (9) | 2.4472 |
| MACD histogram | 2.0805 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMZN': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 273.9900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.0183 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.4252 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 7.8191 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 18.7029 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 18.0635 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.0124 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.5555 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0518 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2284 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1300 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5513 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.4145 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2174 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.6419 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6475 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.0646 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 51.3740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 13.0870 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 27.4160 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -1.1723 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.1496 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 63.4094 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.0805 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.9662 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 8.9239 -> Clearly above the moving-average trend level.

## TAILWINDS

### Amazon Stock Has Been In a Trading Range - How to Play AMZN Here
- Summary: Amazon shares remain within a trading range, offering potential entry points for investors.
- Date: 2026-12-27 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPdTlZTnR2bzJsN0JCQm0zUXZDaEJLSmxWb3NlWVVBWkc3SWxDTHlKVl94NjdFYmtBNml0SDhHYUk1emoxczRIRjA2S1RHVmZlNERRVW5JbWJYM3UwV0RNUHQxVXI0bUZNcnpnMDRYTDNyZk9VWkY5Um9EWlMxVm84N2dNZElVcV9qX08tek80WmVKUlh6SWZnOXI0MTlHb0hDYm5zRGlHSWp4UQ?oc=5>

### Why Is Amazon Stock Up? AMZN Rises 1.2% to $272.83 (Dec 22)
- Summary: Amazon shares increased 1.2% to $272.83 on Dec 22, reflecting a short‑term positive market move.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxOcFdTOWVfQ01tZ21Kc3ZRRzkzSnlOOHJsTl94aUNrVjYtUTc4elpNTC1BdHd4MHdoV2l3bnRiZGxmSDdWNU9iOHVDOUtvUEFvT2pDOEh5MTVfcF9sZnl5MVZ2ZktyZW1DZlZMSTRJZTlHSVN4RjBYVlVFVU1FSU9paw?oc=5>

### Amazon Stock (AMZN) Looks Cheap for a Cloud Business Growing This Fast
- Summary: Amazon’s cloud growth suggests undervaluation, indicating potential upside.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQd3IweENTN3k0SlZJbFU4anFoXy15cEkzeFZIdFBaRGo5cXQ4MVFZeDNiSklFV2dUSEdibl9ISEZPRE9RejNEazdLaEM1ZUpWRlZubVNZSDZ0dEVnS3JWMHFnd2lOMXBXalJLS1dFZVpVLVM0Nm15YmR2ZWpoR251WFRTcDJ6OUZwZVJ4bGFJa1ExcVBOcWExODVn?oc=5>

## HEADWINDS

### AMZN Stock Alert: What to Know as Claude Forecasts Amazon Layoffs in 2027
- Summary: AMZN Stock Alert: What to Know as Claude Forecasts Amazon Layoffs in 2027
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPek9EeTdlQmQwTTdPUmVXNGdXN0hVTTJOcmlSNkh3Wm9RaWlDZUZqcndTUTdJS1FjNnhHSGlYdTd0bl9rd3RjWGxIeTE4a0JnTEhyRXdWWndXRjE4M0pxY0RuSFAzMVN4TU1xNzVPclRyQ25IN041NEc1aEF2TFJQLWc1Vm5RallhSVY0UWVicUhzWG9mb0NhQg?oc=5>

### Amazon.com (AMZN) Shares Rose Even As Profit Fell
- Summary: Amazon.com (AMZN) Shares Rose Even As Profit Fell
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPTTZNMzVham1sYmpBNXdIRnFRTlJYZTNUbmpOUXFTWUgtMlpGMG1hemxpaDd2Q2JuYURVOE1YVUMzeDVvcWYyQkkzY0ktLWxuNzNadlU3TnpuRzFObFhwVHBhTHZwMWVhQ213RlE2eWR4VGpKa1Y4U3BudmVwUDdGckNXSDVRbVpXREw2MEJVanNaOHZWcHRR?oc=5>

### Amazon: Wall Street Wants Spending Cuts-I Don't (NASDAQ:AMZN)
- Summary: Analysts urge spending cuts, signaling potential cost pressure.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOT1hrUVFjbFpCT3pYaFNDTnZmYjZpS0hSOWk2aE5VbWY5RFI0emlDSVpaSGhiMTFHSXV1akZZal96Y3kzNi1jN2xtMzc4N0d1WmN1ZUcyXzNPZVRfTnZPRDk3RjdvamJEcW9Ic0xlelhLYlQxajloanJLZWM3NWZROXNjUUFGRDFtWVlhVkdxQQ?oc=5>

### Why Is Amazon Stock Down? AMZN Falls 0.1% to $274.04 (Dec 28)
- Summary: Recent price dip reflects short-term market volatility.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxQSzBoMTVDeWZBeC04T2tYZng2OWFkVS1FWVd1OVQtanA1Uy1sUXUyMjVXOVhuQkFTVU5WT2JkWjNCWVpkdXNRY1RuT2w5bnk5Qm81RlpqQ01tYkJoSktDTnBudXhLVG1KdWJqeFdMamIxOEszUkVzbXpXTjVhQ1JNag?oc=5>

## CATALYSTS

### Amazon struggles to catch Musk's Starlink as launch setbacks mount - report (AMZN)
- Summary: Amazon struggles to catch Musk's Starlink as launch setbacks mount - report (AMZN)
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPNTZpZjRhMHBycGVfeUxxbEdQcC1wOUVWUWs3RXZtOHljbFFhcnlVTUd3am1uaXd1MTZ6ZmJzLXN3WGdLZDN6anhBR09GcnlyUGZ2RkoxVEdGenhTSnM2bUdUZkVQUUZGWFY3OHZsTU1JSTg5eGZIcF84NGc4LUZrRDloQXh5Y09RSXUyeWN3N2Z3ZkE5TGxrdEJQNHl6bTYwMlYtWGVDQXVZbFFRc3dQVHhR?oc=5>

### Amazon's Chip Business Is Becoming a Moat of Its Own
- Summary: Amazon’s chip business is growing, potentially strengthening its competitive moat.
- Date: 2026-12-26 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxOS0xySUtvYWk2b0JRUGNvTTlrNURyQnFLcGZBVEYzTTZreU43NE13Q3hzbmpsQWg1OFZzd1hudzRheHdBY190NHJNMk9VamNwLTcyVzJqd3JrR29LUFFMcXFzLU1HSGlzRG1NNWc1RlRHNFphN215YjgtS2U2aUJTQw?oc=5>

### Amazon: Accelerating AWS Growth, Custom Silicon, Improving Retail Margins, And An Attractive Valuation
- Summary: Amazon highlights AWS growth, custom silicon, retail margin improvement, and valuation attractiveness.
- Date: 2026-12-26 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxNMTBwWXBvRVNydUFBQ1hnQ0J2RklGSEItYlBOdFJSRDRaUmpWUUNjYnduT19FaUp3bWh6R3VNMDhHQ0p5S2RSalhJclhxNHdDc2VWMjlwbFp3M1NoRmNaOGJrQmVyZU5kSDFhb0I1N0hQSUM1YTFXMkpnZkxuMXcxbGxYcWo2V0QzUVNoRC1BYm5lcW4zemRhSWR4YmVUaF9pU05PZzRSd3RvR2tWWGxQbnFOaFR0c2w0YTU3QTFmTlYwdW83R0xhanY3M1pQS0hJMzNDbHB3?oc=5>

### Amazon (AMZN) Stock Price History, Returns by Year & Splits
- Summary: Historical splits indicate shareholder value events.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTFB2THhoaWpXa1d0b3FSanBLR250Tm9UNTVfNmxpVnUwNzZ2bng4dzlFUzNObEZCRmN6U3dDRFI1ZlAwM2RIVzU4WDJPQ1BvZi1sMnUyYXBkUkc?oc=5>

### Amazon Stock Dips: What's Going On?
- Summary: Amazon shares fell, prompting analysis of potential causes.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOOVZkZDVaSDJZTFlNOEpPTmhJSTM2VnVEcFJtSzJ4bW1pREpwNFlCTG5hajR4V0NfUFIzeHFocDg5Ti05eXZrZGtZU0NfQjdyUFlTbHJwNzM0aHQ3c002NXc3dEplaF9XTzNBX3JYOFZnOFduNDZCZThLN05EaHdRNXhxWXRtZHlRWHljY1llT2NLWEhMS0xCQkk4TQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMZN** | **22.15** | **4.83** | **17.16** | **12.10** | **2,962,691,457,024.00 USD** | **18.06** |
| WMT | 45.15 | 10.07 | 23.17 | 5.20 | 986,720,567,296.00 USD | 11.66 |
| MSFT | 24.10 | 7.29 | 17.01 | 18.80 | 3,429,713,575,936.00 USD | -4.40 |
| GOOGL | 14.91 | 5.32 | 18.40 | 24.70 | 3,510,551,445,504.00 USD | -8.69 |

Peers fetched as_of: 2026-12-29; AMZN reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-30
- Revenue (latest available single quarter): 201,944,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 20,685,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1018724/000101872426000040/amzn-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPdTlZTnR2bzJsN0JCQm0zUXZDaEJLSmxWb3NlWVVBWkc3SWxDTHlKVl94NjdFYmtBNml0SDhHYUk1emoxczRIRjA2S1RHVmZlNERRVW5JbWJYM3UwV0RNUHQxVXI0bUZNcnpnMDRYTDNyZk9VWkY5Um9EWlMxVm84N2dNZElVcV9qX08tek80WmVKUlh6SWZnOXI0MTlHb0hDYm5zRGlHSWp4UQ?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxOcFdTOWVfQ01tZ21Kc3ZRRzkzSnlOOHJsTl94aUNrVjYtUTc4elpNTC1BdHd4MHdoV2l3bnRiZGxmSDdWNU9iOHVDOUtvUEFvT2pDOEh5MTVfcF9sZnl5MVZ2ZktyZW1DZlZMSTRJZTlHSVN4RjBYVlVFVU1FSU9paw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQd3IweENTN3k0SlZJbFU4anFoXy15cEkzeFZIdFBaRGo5cXQ4MVFZeDNiSklFV2dUSEdibl9ISEZPRE9RejNEazdLaEM1ZUpWRlZubVNZSDZ0dEVnS3JWMHFnd2lOMXBXalJLS1dFZVpVLVM0Nm15YmR2ZWpoR251WFRTcDJ6OUZwZVJ4bGFJa1ExcVBOcWExODVn?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPek9EeTdlQmQwTTdPUmVXNGdXN0hVTTJOcmlSNkh3Wm9RaWlDZUZqcndTUTdJS1FjNnhHSGlYdTd0bl9rd3RjWGxIeTE4a0JnTEhyRXdWWndXRjE4M0pxY0RuSFAzMVN4TU1xNzVPclRyQ25IN041NEc1aEF2TFJQLWc1Vm5RallhSVY0UWVicUhzWG9mb0NhQg?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPTTZNMzVham1sYmpBNXdIRnFRTlJYZTNUbmpOUXFTWUgtMlpGMG1hemxpaDd2Q2JuYURVOE1YVUMzeDVvcWYyQkkzY0ktLWxuNzNadlU3TnpuRzFObFhwVHBhTHZwMWVhQ213RlE2eWR4VGpKa1Y4U3BudmVwUDdGckNXSDVRbVpXREw2MEJVanNaOHZWcHRR?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOT1hrUVFjbFpCT3pYaFNDTnZmYjZpS0hSOWk2aE5VbWY5RFI0emlDSVpaSGhiMTFHSXV1akZZal96Y3kzNi1jN2xtMzc4N0d1WmN1ZUcyXzNPZVRfTnZPRDk3RjdvamJEcW9Ic0xlelhLYlQxajloanJLZWM3NWZROXNjUUFGRDFtWVlhVkdxQQ?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxQSzBoMTVDeWZBeC04T2tYZng2OWFkVS1FWVd1OVQtanA1Uy1sUXUyMjVXOVhuQkFTVU5WT2JkWjNCWVpkdXNRY1RuT2w5bnk5Qm81RlpqQ01tYkJoSktDTnBudXhLVG1KdWJqeFdMamIxOEszUkVzbXpXTjVhQ1JNag?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPNTZpZjRhMHBycGVfeUxxbEdQcC1wOUVWUWs3RXZtOHljbFFhcnlVTUd3am1uaXd1MTZ6ZmJzLXN3WGdLZDN6anhBR09GcnlyUGZ2RkoxVEdGenhTSnM2bUdUZkVQUUZGWFY3OHZsTU1JSTg5eGZIcF84NGc4LUZrRDloQXh5Y09RSXUyeWN3N2Z3ZkE5TGxrdEJQNHl6bTYwMlYtWGVDQXVZbFFRc3dQVHhR?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxOS0xySUtvYWk2b0JRUGNvTTlrNURyQnFLcGZBVEYzTTZreU43NE13Q3hzbmpsQWg1OFZzd1hudzRheHdBY190NHJNMk9VamNwLTcyVzJqd3JrR29LUFFMcXFzLU1HSGlzRG1NNWc1RlRHNFphN215YjgtS2U2aUJTQw?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxNMTBwWXBvRVNydUFBQ1hnQ0J2RklGSEItYlBOdFJSRDRaUmpWUUNjYnduT19FaUp3bWh6R3VNMDhHQ0p5S2RSalhJclhxNHdDc2VWMjlwbFp3M1NoRmNaOGJrQmVyZU5kSDFhb0I1N0hQSUM1YTFXMkpnZkxuMXcxbGxYcWo2V0QzUVNoRC1BYm5lcW4zemRhSWR4YmVUaF9pU05PZzRSd3RvR2tWWGxQbnFOaFR0c2w0YTU3QTFmTlYwdW83R0xhanY3M1pQS0hJMzNDbHB3?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTFB2THhoaWpXa1d0b3FSanBLR250Tm9UNTVfNmxpVnUwNzZ2bng4dzlFUzNObEZCRmN6U3dDRFI1ZlAwM2RIVzU4WDJPQ1BvZi1sMnUyYXBkUkc?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOOVZkZDVaSDJZTFlNOEpPTmhJSTM2VnVEcFJtSzJ4bW1pREpwNFlCTG5hajR4V0NfUFIzeHFocDg5Ti05eXZrZGtZU0NfQjdyUFlTbHJwNzM0aHQ3c002NXc3dEplaF9XTzNBX3JYOFZnOFduNDZCZThLN05EaHdRNXhxWXRtZHlRWHljY1llT2NLWEhMS0xCQkk4TQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
