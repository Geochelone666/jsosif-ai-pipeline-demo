# AMZN Intelligence Report

- ticker: **AMZN**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/AMZN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMZN/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:16:05.267049+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 3, 'ai': 13, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/AMZN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 14 named publishers; 0 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 271.8400 |
| Return 1D (%) | -0.7847 |
| Return 1W (%) | -0.5124 |
| Return 1M (%) | 5.0630 |
| Return YTD (%) | 17.7714 |
| Return 1Y (%) | 16.9053 |
| Annualized volatility (%) | 35.0232 |
| Beta vs SPY | 1.2166 |
| Max drawdown (%) | -19.6419 |
| Sharpe (rf=0) | 0.6192 |
| Downside deviation (rf=0, %) | 21.5698 |
| Sortino (rf=0) | 1.0053 |
| Historical VaR 95% (1D, %) | 3.2284 |
| Historical ES 95% (1D, %) | 4.1300 |
| Correlation vs SPY | 0.5517 |
| Tracking error vs SPY (%) | 29.4133 |
| P/E (trailing) | 21.98 |
| P/B | 4.79 |
| EV/EBITDA | 17.04 |
| Revenue growth (%) | 12.10 |
| Forward P/E (estimate) | 24.87 |
| Gross margin (%) | 51.37 |
| Operating margin (%) | 13.09 |
| Return on equity (%) | 27.42 |
| Free cash flow yield (%) | -1.18 |
| MA50 | 258.7514 |
| Close vs MA50 (%) | 5.0584 |
| MA200 | 251.8430 |
| Close vs MA200 (%) | 7.9403 |
| RSI (14, Wilder) | 60.4161 |
| MACD (12,26) | 4.5734 |
| MACD signal (9) | 2.8724 |
| MACD histogram | 1.7010 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMZN': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 271.8400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.7847 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.5124 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.0630 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 17.7714 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 16.9053 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.0232 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.5698 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0053 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2284 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1300 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5517 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.4133 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2166 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.6419 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6192 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.8679 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 51.3740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 13.0870 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 27.4160 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -1.1816 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.9757 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 60.4161 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.7010 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.0584 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.9403 -> Clearly above the moving-average trend level.

## TAILWINDS

### Amazon Stock (AMZN) Looks Cheap for a Cloud Business Growing This Fast
- Summary: Amazon’s cloud growth suggests undervaluation, indicating potential upside.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQd3IweENTN3k0SlZJbFU4anFoXy15cEkzeFZIdFBaRGo5cXQ4MVFZeDNiSklFV2dUSEdibl9ISEZPRE9RejNEazdLaEM1ZUpWRlZubVNZSDZ0dEVnS3JWMHFnd2lOMXBXalJLS1dFZVpVLVM0Nm15YmR2ZWpoR251WFRTcDJ6OUZwZVJ4bGFJa1ExcVBOcWExODVn?oc=5>

### Amazon Stock Has Been In a Trading Range - How to Play AMZN Here
- Summary: Amazon shares remain within a trading range, offering potential entry points for investors.
- Date: 2026-12-27 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPdTlZTnR2bzJsN0JCQm0zUXZDaEJLSmxWb3NlWVVBWkc3SWxDTHlKVl94NjdFYmtBNml0SDhHYUk1emoxczRIRjA2S1RHVmZlNERRVW5JbWJYM3UwV0RNUHQxVXI0bUZNcnpnMDRYTDNyZk9VWkY5Um9EWlMxVm84N2dNZElVcV9qX08tek80WmVKUlh6SWZnOXI0MTlHb0hDYm5zRGlHSWp4UQ?oc=5>

### Why Is Amazon Stock Up? AMZN Rises 1.2% to $272.83 (Dec 22)
- Summary: Amazon shares increased 1.2% to $272.83 on Dec 22, reflecting a short‑term positive market move.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxOcFdTOWVfQ01tZ21Kc3ZRRzkzSnlOOHJsTl94aUNrVjYtUTc4elpNTC1BdHd4MHdoV2l3bnRiZGxmSDdWNU9iOHVDOUtvUEFvT2pDOEh5MTVfcF9sZnl5MVZ2ZktyZW1DZlZMSTRJZTlHSVN4RjBYVlVFVU1FSU9paw?oc=5>

### Amazon Just Locked Up 20 Years of Nuclear Power. Here's the Stock to Research Before Investing More in AMZN
- Summary: Amazon invests in 20-year nuclear power, signaling long-term energy strategy and potential cost savings.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxPWWNxZF9iNmlNdE5NMkY4YXA4MGtQLVZPdXNMcU9PYTQxWjhwaFpCdkk1elRuTWdZTGI4ajhiWk1NYUN0Z3BFeWhMNjNFLXNsbWdXQWpSWFVRaGF3YnExLWpndF9mVGRiQ0MxNkxHQnlyREF6YmNESkFmQTZjS080ZTJCYTVSMlpJNDBScDhIdHRTUjItSHVKSXcza2lxRHNzR0dLSWEyOUthbGZFSzVRbGp5SnhjSFU3ZEpNNDF6TXhnTVNwY2tSNkFwRnNRQ2drZV9oQlByY0I0YzBYVWh2NHl0dw?oc=5>

### Wall Street Sees 40% Upside in Amazon. Here’s Why.
- Summary: Analyst forecast of significant upside for Amazon shares.
- Date: 2026-12-30 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxNSFFDNzJpcU45MnE2QjNlc1pLeDExclU3QjluQTkyRHJ1cjgxakN2ZHVSOGx1NG9OX3RPeHRybThNam92bmEyOFRoYjc2WVVReE5BaDlLZ2dTYWlWTWR4OHRvakl2Y0VyTC1rcjVtX2d1ZDJscDFXOVpXaDRSb1R1cmVCdE84YkU2QTFlRmxDRnFqa3o3M1RaRk9QVW9rWkluX0dGM0JrR1p1V1dVdWE1V2ZnWWZFVXM1NkdlZDdlSUR4eUFkTkUxQUZWcw?oc=5>

### Can AWS Growth Keep Driving Amazon Stock as AI Demand Climbs?
- Summary: Analyst question on AWS growth sustaining Amazon stock.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxObk8tMG5PMkVOZlQweXRSbnp6MkNDcmNHWWxrb3FmRzhFcjVKVnVOd1BsMGJDRy1qeVBZNDZSVXBtN0pKQXBkVm56TlhFczhkbVlCWVYxZzNHdm5RbENRaVE1OTV1WHlMbEYySEVnX3ZqdVI2UjJIRERlOXFISnoteVZHZkMteTM1aVJvS21ZSzJNYnBpeE9veE1Kbmp1TkdqZ3dDYU01Qk9pVFkxcGtoVjFYSk5yRjg?oc=5>

### Microsoft, Palantir, Apple, CrowdStrike and Amazon are Dan Ives’ top tech picks for 2027 (MSFT)
- Summary: Analyst lists Amazon among top tech picks for 2027.
- Date: 2026-12-30 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxOaFdWTHpoeUdhQ0hBZDFLLWV2VXZkRnpCYTF6UG5aMTlpSjN0N3QyWDJrRUpMZlBrd3hDWkpHWXI3VzExX3RQWjJzdHZaNlhLbF9iTWlfNTR2NnhqRmZjekJLWXNPOVBQUDNxMWN2WjZRNnVwUTV1VzZFQXpaTkpub0hIQ1NLd1FkOTdVd3F2bEcwdWV2aF9CV1kzTld1TEZjRktLRUczQlJJUVE4aEM5cG9oTGtNblB6VDFMVDF3TQ?oc=5>

### Amazon (AMZN) Is One of Rosenblatt’s Top Internet Stock Picks for 2027 — Here’s Why
- Summary: Analyst ranks Amazon among top internet picks for 2027.
- Date: 2026-12-30 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPQjRrS1RDSjMzcmZvRDhoQmtRRUZPd2t1TFhaOFkySHVWaC15UmJHT1laVVMwS0xGM01TVWZzZlhSWjd6ME5OLVB6eDRXUGRRei1lZDlqSVhUSnFXclV6UDF5Mnhoc3AwMk5SWVJQWkR0V0Y3UHBOV0lOZnBOakhOYWhlZmFTSmhzRm0zQ2NKTVdPZE5pZXpoeDZLcTRDczlpdjJHMmZB?oc=5>

## HEADWINDS

### AMZN Stock Alert: What to Know as Claude Forecasts Amazon Layoffs in 2027
- Summary: AMZN Stock Alert: What to Know as Claude Forecasts Amazon Layoffs in 2027
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPek9EeTdlQmQwTTdPUmVXNGdXN0hVTTJOcmlSNkh3Wm9RaWlDZUZqcndTUTdJS1FjNnhHSGlYdTd0bl9rd3RjWGxIeTE4a0JnTEhyRXdWWndXRjE4M0pxY0RuSFAzMVN4TU1xNzVPclRyQ25IN041NEc1aEF2TFJQLWc1Vm5RallhSVY0UWVicUhzWG9mb0NhQg?oc=5>

### Amazon.com (AMZN) Shares Rose Even As Profit Fell
- Summary: Amazon.com (AMZN) Shares Rose Even As Profit Fell
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPTTZNMzVham1sYmpBNXdIRnFRTlJYZTNUbmpOUXFTWUgtMlpGMG1hemxpaDd2Q2JuYURVOE1YVUMzeDVvcWYyQkkzY0ktLWxuNzNadlU3TnpuRzFObFhwVHBhTHZwMWVhQ213RlE2eWR4VGpKa1Y4U3BudmVwUDdGckNXSDVRbVpXREw2MEJVanNaOHZWcHRR?oc=5>

### Why Is Amazon Stock Down? AMZN Falls 0.1% to $274.04 (Dec 28)
- Summary: Recent price dip reflects short-term market volatility.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxQSzBoMTVDeWZBeC04T2tYZng2OWFkVS1FWVd1OVQtanA1Uy1sUXUyMjVXOVhuQkFTVU5WT2JkWjNCWVpkdXNRY1RuT2w5bnk5Qm81RlpqQ01tYkJoSktDTnBudXhLVG1KdWJqeFdMamIxOEszUkVzbXpXTjVhQ1JNag?oc=5>

### Amazon: Wall Street Wants Spending Cuts-I Don't (NASDAQ:AMZN)
- Summary: Analysts urge spending cuts, signaling potential cost pressure.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOT1hrUVFjbFpCT3pYaFNDTnZmYjZpS0hSOWk2aE5VbWY5RFI0emlDSVpaSGhiMTFHSXV1akZZal96Y3kzNi1jN2xtMzc4N0d1WmN1ZUcyXzNPZVRfTnZPRDk3RjdvamJEcW9Ic0xlelhLYlQxajloanJLZWM3NWZROXNjUUFGRDFtWVlhVkdxQQ?oc=5>

## CATALYSTS

### Amazon struggles to catch Musk's Starlink as launch setbacks mount - report (AMZN)
- Summary: Amazon struggles to catch Musk's Starlink as launch setbacks mount - report (AMZN)
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPNTZpZjRhMHBycGVfeUxxbEdQcC1wOUVWUWs3RXZtOHljbFFhcnlVTUd3am1uaXd1MTZ6ZmJzLXN3WGdLZDN6anhBR09GcnlyUGZ2RkoxVEdGenhTSnM2bUdUZkVQUUZGWFY3OHZsTU1JSTg5eGZIcF84NGc4LUZrRDloQXh5Y09RSXUyeWN3N2Z3ZkE5TGxrdEJQNHl6bTYwMlYtWGVDQXVZbFFRc3dQVHhR?oc=5>

### Amazon Stock Dips: What's Going On?
- Summary: Amazon shares fell, prompting analysis of potential causes.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOOVZkZDVaSDJZTFlNOEpPTmhJSTM2VnVEcFJtSzJ4bW1pREpwNFlCTG5hajR4V0NfUFIzeHFocDg5Ti05eXZrZGtZU0NfQjdyUFlTbHJwNzM0aHQ3c002NXc3dEplaF9XTzNBX3JYOFZnOFduNDZCZThLN05EaHdRNXhxWXRtZHlRWHljY1llT2NLWEhMS0xCQkk4TQ?oc=5>

### Amazon: Low Execution Risk In 2027 (NASDAQ:AMZN)
- Summary: Amazon reports low execution risk for 2027, indicating stable operational outlook.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE5oLXZlc3RtcENrMlhPTHpRSHd1eWNfdnN4MXp1Z01CaDVILXJlU1huZU03WnZhcHBXRVhuUXNjSFlNV0dvSU03WGxaMWZSTldob0wwdGI3d1lXdHJHNk5JLXVDMDNRQTlXUmVEUm9SMUN2LWk4NWRxUmk0UmhmdTQ?oc=5>

### Amazon shares are doing something unusual
- Summary: Unusual activity in Amazon shares noted.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxPY2F0Yzlqd1YzcEtiVURIZ2hqbDZqNXNMSnFtOEJLRlpORjRaeDNaM2hQWHFQdnFHaEhtSEY5VkZBaGFpUmt0bVV4N3hBR2owaVNYM2wyMXM5SjY5VmMyZkJnWTdvWUpZTl9rLVFjZ09ZWlB6WHowemZxQnJ1Wk1sdWY3akPSAYoBQVVfeXFMT3dKY1FWQ0Zoc1V6bnBzdWdscFNvQnZHOGRvZjV4aXJmb213RjlyYTJrQUVtQjRfRnY2ZFNPTV9Jcm9wX0tWY1dmTlYtemxvVWtqY3FtXzE5eVJxU1pMamtjMjlyMDhLRXp3ZngxYzM3ZVdmbFI2X1R6czBnWkl2anVlMzBWRHQ5YXdB?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMZN** | **21.98** | **4.79** | **17.04** | **12.10** | **2,939,443,478,528.00 USD** | **16.91** |
| WMT | 47.06 | 9.75 | 22.94 | 5.20 | 976,347,398,144.00 USD | 11.09 |
| MSFT | 24.12 | 7.30 | 17.02 | 18.80 | 3,432,164,360,192.00 USD | -4.41 |
| GOOGL | 14.73 | 5.26 | 18.17 | 24.70 | 3,467,522,342,912.00 USD | -9.89 |

Peers fetched as_of: 2026-12-30; AMZN reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-04 (yfinance; expected dates may change)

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
- Filing date: 2026-10-30
- Revenue (latest available single quarter): 201,944,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 20,685,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1018724/000101872426000040/amzn-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimgFBVV95cUxQd3IweENTN3k0SlZJbFU4anFoXy15cEkzeFZIdFBaRGo5cXQ4MVFZeDNiSklFV2dUSEdibl9ISEZPRE9RejNEazdLaEM1ZUpWRlZubVNZSDZ0dEVnS3JWMHFnd2lOMXBXalJLS1dFZVpVLVM0Nm15YmR2ZWpoR251WFRTcDJ6OUZwZVJ4bGFJa1ExcVBOcWExODVn?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPdTlZTnR2bzJsN0JCQm0zUXZDaEJLSmxWb3NlWVVBWkc3SWxDTHlKVl94NjdFYmtBNml0SDhHYUk1emoxczRIRjA2S1RHVmZlNERRVW5JbWJYM3UwV0RNUHQxVXI0bUZNcnpnMDRYTDNyZk9VWkY5Um9EWlMxVm84N2dNZElVcV9qX08tek80WmVKUlh6SWZnOXI0MTlHb0hDYm5zRGlHSWp4UQ?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxOcFdTOWVfQ01tZ21Kc3ZRRzkzSnlOOHJsTl94aUNrVjYtUTc4elpNTC1BdHd4MHdoV2l3bnRiZGxmSDdWNU9iOHVDOUtvUEFvT2pDOEh5MTVfcF9sZnl5MVZ2ZktyZW1DZlZMSTRJZTlHSVN4RjBYVlVFVU1FSU9paw?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxPWWNxZF9iNmlNdE5NMkY4YXA4MGtQLVZPdXNMcU9PYTQxWjhwaFpCdkk1elRuTWdZTGI4ajhiWk1NYUN0Z3BFeWhMNjNFLXNsbWdXQWpSWFVRaGF3YnExLWpndF9mVGRiQ0MxNkxHQnlyREF6YmNESkFmQTZjS080ZTJCYTVSMlpJNDBScDhIdHRTUjItSHVKSXcza2lxRHNzR0dLSWEyOUthbGZFSzVRbGp5SnhjSFU3ZEpNNDF6TXhnTVNwY2tSNkFwRnNRQ2drZV9oQlByY0I0YzBYVWh2NHl0dw?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxNSFFDNzJpcU45MnE2QjNlc1pLeDExclU3QjluQTkyRHJ1cjgxakN2ZHVSOGx1NG9OX3RPeHRybThNam92bmEyOFRoYjc2WVVReE5BaDlLZ2dTYWlWTWR4OHRvakl2Y0VyTC1rcjVtX2d1ZDJscDFXOVpXaDRSb1R1cmVCdE84YkU2QTFlRmxDRnFqa3o3M1RaRk9QVW9rWkluX0dGM0JrR1p1V1dVdWE1V2ZnWWZFVXM1NkdlZDdlSUR4eUFkTkUxQUZWcw?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxObk8tMG5PMkVOZlQweXRSbnp6MkNDcmNHWWxrb3FmRzhFcjVKVnVOd1BsMGJDRy1qeVBZNDZSVXBtN0pKQXBkVm56TlhFczhkbVlCWVYxZzNHdm5RbENRaVE1OTV1WHlMbEYySEVnX3ZqdVI2UjJIRERlOXFISnoteVZHZkMteTM1aVJvS21ZSzJNYnBpeE9veE1Kbmp1TkdqZ3dDYU01Qk9pVFkxcGtoVjFYSk5yRjg?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxOaFdWTHpoeUdhQ0hBZDFLLWV2VXZkRnpCYTF6UG5aMTlpSjN0N3QyWDJrRUpMZlBrd3hDWkpHWXI3VzExX3RQWjJzdHZaNlhLbF9iTWlfNTR2NnhqRmZjekJLWXNPOVBQUDNxMWN2WjZRNnVwUTV1VzZFQXpaTkpub0hIQ1NLd1FkOTdVd3F2bEcwdWV2aF9CV1kzTld1TEZjRktLRUczQlJJUVE4aEM5cG9oTGtNblB6VDFMVDF3TQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPQjRrS1RDSjMzcmZvRDhoQmtRRUZPd2t1TFhaOFkySHVWaC15UmJHT1laVVMwS0xGM01TVWZzZlhSWjd6ME5OLVB6eDRXUGRRei1lZDlqSVhUSnFXclV6UDF5Mnhoc3AwMk5SWVJQWkR0V0Y3UHBOV0lOZnBOakhOYWhlZmFTSmhzRm0zQ2NKTVdPZE5pZXpoeDZLcTRDczlpdjJHMmZB?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPek9EeTdlQmQwTTdPUmVXNGdXN0hVTTJOcmlSNkh3Wm9RaWlDZUZqcndTUTdJS1FjNnhHSGlYdTd0bl9rd3RjWGxIeTE4a0JnTEhyRXdWWndXRjE4M0pxY0RuSFAzMVN4TU1xNzVPclRyQ25IN041NEc1aEF2TFJQLWc1Vm5RallhSVY0UWVicUhzWG9mb0NhQg?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPTTZNMzVham1sYmpBNXdIRnFRTlJYZTNUbmpOUXFTWUgtMlpGMG1hemxpaDd2Q2JuYURVOE1YVUMzeDVvcWYyQkkzY0ktLWxuNzNadlU3TnpuRzFObFhwVHBhTHZwMWVhQ213RlE2eWR4VGpKa1Y4U3BudmVwUDdGckNXSDVRbVpXREw2MEJVanNaOHZWcHRR?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxQSzBoMTVDeWZBeC04T2tYZng2OWFkVS1FWVd1OVQtanA1Uy1sUXUyMjVXOVhuQkFTVU5WT2JkWjNCWVpkdXNRY1RuT2w5bnk5Qm81RlpqQ01tYkJoSktDTnBudXhLVG1KdWJqeFdMamIxOEszUkVzbXpXTjVhQ1JNag?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOT1hrUVFjbFpCT3pYaFNDTnZmYjZpS0hSOWk2aE5VbWY5RFI0emlDSVpaSGhiMTFHSXV1akZZal96Y3kzNi1jN2xtMzc4N0d1WmN1ZUcyXzNPZVRfTnZPRDk3RjdvamJEcW9Ic0xlelhLYlQxajloanJLZWM3NWZROXNjUUFGRDFtWVlhVkdxQQ?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPNTZpZjRhMHBycGVfeUxxbEdQcC1wOUVWUWs3RXZtOHljbFFhcnlVTUd3am1uaXd1MTZ6ZmJzLXN3WGdLZDN6anhBR09GcnlyUGZ2RkoxVEdGenhTSnM2bUdUZkVQUUZGWFY3OHZsTU1JSTg5eGZIcF84NGc4LUZrRDloQXh5Y09RSXUyeWN3N2Z3ZkE5TGxrdEJQNHl6bTYwMlYtWGVDQXVZbFFRc3dQVHhR?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOOVZkZDVaSDJZTFlNOEpPTmhJSTM2VnVEcFJtSzJ4bW1pREpwNFlCTG5hajR4V0NfUFIzeHFocDg5Ti05eXZrZGtZU0NfQjdyUFlTbHJwNzM0aHQ3c002NXc3dEplaF9XTzNBX3JYOFZnOFduNDZCZThLN05EaHdRNXhxWXRtZHlRWHljY1llT2NLWEhMS0xCQkk4TQ?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5oLXZlc3RtcENrMlhPTHpRSHd1eWNfdnN4MXp1Z01CaDVILXJlU1huZU03WnZhcHBXRVhuUXNjSFlNV0dvSU03WGxaMWZSTldob0wwdGI3d1lXdHJHNk5JLXVDMDNRQTlXUmVEUm9SMUN2LWk4NWRxUmk0UmhmdTQ?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxPY2F0Yzlqd1YzcEtiVURIZ2hqbDZqNXNMSnFtOEJLRlpORjRaeDNaM2hQWHFQdnFHaEhtSEY5VkZBaGFpUmt0bVV4N3hBR2owaVNYM2wyMXM5SjY5VmMyZkJnWTdvWUpZTl9rLVFjZ09ZWlB6WHowemZxQnJ1Wk1sdWY3akPSAYoBQVVfeXFMT3dKY1FWQ0Zoc1V6bnBzdWdscFNvQnZHOGRvZjV4aXJmb213RjlyYTJrQUVtQjRfRnY2ZFNPTV9Jcm9wX0tWY1dmTlYtemxvVWtqY3FtXzE5eVJxU1pMamtjMjlyMDhLRXp3ZngxYzM3ZVdmbFI2X1R6czBnWkl2anVlMzBWRHQ5YXdB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
