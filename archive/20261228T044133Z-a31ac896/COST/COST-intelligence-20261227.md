# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2026-12-27**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2026-12-27**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-28T04:42:15.677166+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 2, 'ai': 10, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **16** exact headline/source/date matches; prior report **20261227T041147Z-f08cca7a/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 14 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 21.74%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1051.8101 |
| Return 1D (%) | 0.5007 |
| Return 1W (%) | 3.1490 |
| Return 1M (%) | -3.6548 |
| Return YTD (%) | 26.1377 |
| Return 1Y (%) | 24.7604 |
| Annualized volatility (%) | 20.3411 |
| Beta vs SPY | -0.1043 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.1937 |
| Downside deviation (rf=0, %) | 13.5065 |
| Sortino (rf=0) | 1.7977 |
| Historical VaR 95% (1D, %) | 2.0425 |
| Historical ES 95% (1D, %) | 2.6503 |
| Correlation vs SPY | -0.0813 |
| Tracking error vs SPY (%) | 26.7866 |
| P/E (trailing) | 47.00 |
| P/B | 19.56 |
| EV/EBITDA | 31.36 |
| Revenue growth (%) | 12.60 |
| Forward P/E (estimate) | 41.96 |
| Gross margin (%) | 12.64 |
| Operating margin (%) | 3.75 |
| Return on equity (%) | 35.96 |
| Free cash flow yield (%) | 4.23 |
| MA50 | 1036.2267 |
| Close vs MA50 (%) | 1.5039 |
| MA200 | 961.0839 |
| Close vs MA200 (%) | 9.4400 |
| RSI (14, Wilder) | 51.4923 |
| MACD (12,26) | -1.6627 |
| MACD signal (9) | 2.2759 |
| MACD histogram | -3.9386 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1051.8101 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.5007 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.1490 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.6548 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 26.1377 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 24.7604 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.3411 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.5065 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.7977 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0425 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6503 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0813 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.7866 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1043 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1937 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 41.9645 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.6370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.7480 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 35.9580 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2250 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 46.9978 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.4923 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.9386 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.5039 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 9.4400 -> Clearly above the moving-average trend level.

## TAILWINDS

### Costco Wholesale (COST) Cuts Prices And Expands Wellness, Is The Premium Already Priced In?
- Summary: Costco cuts prices and expands wellness offerings.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPOUxZZjNGNndqTWVfWVlUV25HMHpmdmQwR01yalJNX0xlekNMMk1UcThndjRLWW12b1YtME1TMHFlZFhMMjlGTkl3YTRWVmJacE9CYW4zR0NVTjNTcFFHcU8wQ21lbjBQc2xGOGE5RmZ1M2xYakZQUll3cGZXcU5fbG1DZ2lfa3BqTHp3VXJtOFZuZERQRHZVV0tKMDFDSm8?oc=5>

### The tariff payback: Costco plans to selectively lower prices (COST)
- Summary: Costco to reduce prices selectively after tariff changes.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPM2loZHZrMHFGODhpM0hXUGZqUXRMU25hWjFLa1NVcC00NGhVOHdxT0FCQkpLRk9vNlktMFdPRWFaUG92d2FSMVhJaG5ZZkM1WGRuZU1DMVZlVjl6bEl4NWZFX3dUS3BaZllwd3llRXlXMjg5UklTWkpjclY1dHl5UXhyOTEzZ09faEtOVkFSd01QSFNTdVI2azNpVl9OUQ?oc=5>

### Costco Stock (COST) Is Up 22% in 2026, 5.6% Below Its High
- Summary: Costco shares rise 22% in 2026, trading slightly below peak.
- Date: 2026-12-25 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE02S1RwTDMtZk01ZkJnY21OSzRNUzhESTlfejcxcFBvcEJFY1BRYmhIU2UxYTBock5MeG1mRUdiNVpNa3hGUjI5dTNPR0trTnNsYVBsV2FoUkJjbFkwMHMyRTd5VVpoN1U3X3ktOWNpSnctQ1dOT2c?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Costco Shares Gain in Overnight Trading After Insider Sale Filing - Costco Wholesale (NASDAQ:COST)
- Summary: Costco Shares Gain in Overnight Trading After Insider Sale Filing - Costco Wholesale (NASDAQ:COST)
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxPLXhmalAxVUZsWmY2N3FwX0lSRzAzWm1GZl90Q09wTVdPbTZYdGd3dnUzOXBkdWNNanl6aFY0VXRmaWxKT2lHX0lVTFp5Vy1lclVpOEVPd3k1TUJfd2xDWE84cVJ0ZVpjTWVtRUIwdkQ2Q0EyQWlKMFVWZ1A2OXVOVjVaMnR5cjFnREM2dlpxcFNDRXM4S1ozSzNwaFEyek9sMDBnZjl4cEpRc0ZZNmQ4MktzWQ?oc=5>

### Costco Just Reported Earnings. Is Now a Good Time to Buy the Stock?
- Summary: Costco Just Reported Earnings. Is Now a Good Time to Buy the Stock?
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmotSE1QVzlJM3UtdktrMm41YjFXVnByazctdXlXaVhlZjJWQXZ1eGpGUC1GWDRCbWs1TWQ0d2dfRGRuOGtWS3hmNjB3QUdIZ25COHVKY19TSE1jalBTSWRxZ3UyY2owZkh0M0dHOU5aNzBwdnQ4aTFIV1RoalZGN1o4ckpReFhYV3NOTTVoN0hQdDBDSmItTmtpSmdQbTA?oc=5>

### Costco's Membership Fee Growth Just Slowed Sharply. Should Investors Worry?
- Summary: Membership fee growth slowdown may signal weaker revenue growth, potentially impacting future earnings.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxONVhlQnlyVnduTEVVMUlEdW44bDhMTm5SN1lqeGtlbFI3WXE4ZmxJODdfMEZ3Smo1VWpWcEs2U0JkNmlzYzAxd0NHQ1JCaEZpN2hLV19neHJ2bmxTSlVoY3N0Z2EwTm5FdURaVXRXMGVGRUNudjJkOHJDM3NSalhLN0RPbmdJOU9IRU4ya004SlhKWlFESWRNVDZBbWZnSUhQV3NidW1JcTl4TGxyRXBSOHlReDI?oc=5>

### Costco Cuts Prices After Receiving $305 Million in Tariff Refunds
- Summary: Costco reduced prices following a $305M tariff refund, potentially boosting sales volume.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNaEptc1BhYjYtZjMteTVFeXduem81eVRvbElCUzRHM0hTSVI4NlRmaVZTQm5senlRZnJSSzl6RDJMV1JPYkxkblFudnY0LS1ycmROUWtyckxBbWlJZnF0aVl6RGlZODlaUVdqUEw2ZEpwM2NDRk9LTnRpLTdyYUJZd2JRajFOMnp5QjJkeEhUZTh0WmFCUXZjUkRRYm03QQ?oc=5>

### Costco uses tariff refunds to lower prices on ground beef, toilet paper
- Summary: Costco applies tariff refunds to reduce prices on ground beef and toilet paper, enhancing value for shoppers.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQeUs5UFlMTkxoWU5fb0NSdEpvWXRDaUJvVlYzVnJYSk5jSEZ0Z2FDeWtDdXV2NTBoZnY0LXlrSjdhSHVXVkZGU2ZlVW96WEZid2w1VG4zX09Pd2pTRl84eUszTWpmYWdaRjdxT0dkX1VkSjV1QzdwajNqQkJERXpwaktyODJIR2N5MEFRR3Vublp2emIzd3JyT1J5Mno2N0UtZHoxTXBLMFk5anhkbERpY1JlOWtvaDUtX0hwSjdpRE1PVTBYcExnVnAwZ1FKYWM?oc=5>

### Costco Is Giving Shoppers Most of Its $489 Million in Tariff Refunds. Charlie Munger Told Shareholders in 2011 Why That Creates 'Ferocious Customer Loyalty'
- Summary: Costco refunds $489M in tariffs, boosting customer loyalty.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogJBVV95cUxNSjZqbUxqMXFRNGJoWjBjUnJMWEt5Rlh2SENBTGRiTzlmemhMbkdfOEx2MG9Lc3BUSjFLWEJSS3IzMVJSMk9OanZGSlY0aXRXN0tzeXNVZkVjWDU0dDFTSy1XdHY3cXZZOFZhNC1DNEpoVEVOSkVTYTBzZHlCNmEteHhKZElNSHJGOXN0Y2l6SV83bUdFbWdoalB6RjE5QjljX2YxbGp5R05VTWlVdmtKeHI1UkFyNUU0UjhwVFlXcWk2X1RKaVBldF9vS2dKYzBvRTAxdzJQWC1YVXEyby1aaW42N2FFWFhYRS1yVVhQWFdpOGc0UnBZckg1ajBVOThidzZyZWwwQ1ExemhDUk1VZ1BzeF9JcVlnT1FUdE50YURDQQ?oc=5>

### Costco Tariff Refunds Pass on Lower Prices to Customers: Shoppers Save on Coffee, Beef, Christmas Trees and More
- Summary: Costco passes tariff refund savings to customers, lowering prices on key items like coffee, beef, and Christmas trees.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMihAJBVV95cUxOazUybU81ZGYwNHVZZWt6eGdRTm9WbGxFc01DRHp1aGZuZllyUG5zakNWZmE2Y2Jna3lyVWJzX3lqXzQ0Q0ZybTZ1aU5CT3RTNkc0SHZIdmhFNlRYcElfVTNIMGh1UnBpUjl6aE1oV2h2TFlFdEg2T3VXQ2ZGUUllTFhDaFZMd2IwOFd1Nm5rOTF1YlRmU1Y4ZC1DdnJsWG5YZnF3aWFUdVdYSmRNUzRsc2lCS0J2LW5IblNKa2NVWUUzMWVQNTVMcENIc0RaSm9VbTJ1YkMtNHhYTEVhWHJneTY1aE5lVEdzN0VlcWlHNkxtWk5WbjJPbnlIN25qRldiLWRzRw?oc=5>

### COST Stock Investors — And Costco Shoppers — Get a Surprise From Tariff Refunds
- Summary: Tariff refunds provide unexpected benefit to investors and shoppers.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNN1BKR3hXckRsWDRFR3BFMTMwR1JvZU9yRVQybmFNRFNpWmdfNTdLLXRnNnBfUUMyNkVwMXdVcVBBemRObTlRTWxjbEV5dG54YUZTeHBaWWpCZlE3YS05QVVPWGhYYUppcG1VbmR1eTZlSHFwai1FWWlQaDhsejJ0VERlYnFlY3UzUzJacTBwM0VaMVhjdlZfRE5CbGVuSWYxWFZRVWpid25KX0UyMXB3LVJfR0VoeTc0N0FF?oc=5>

## RISKS

### Costco evp sells over $2.5M in company stock
- Summary: Executive sale of company stock may signal confidence shift.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQYjJHRk1JWm9tcnpOS0s5Ujg4eHdvdjhEZWt1Zk5lR1YtWGlGb0VzRUNfcGJObndjY1Z4S0pKM1ZkNVhLVFh2LUgzVm9FdDNmNEVaN21SRzhOWDRVMmJoM0dsWGtzeWNtX3hNOW1yQmJKdXBobHY4N0pISjU0RDVoLVJqWGVqU3FrbTlTWk5WU3R1cnV2LUZSR3pZVEhtZ2xacThoU25LcDR3bW8?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **COST** | **47.00** | **19.56** | **31.36** | **12.60** | **466,765,152,256.00 USD** | **24.76** |
| WMT | 47.60 | 9.86 | 23.18 | 5.20 | 987,512,373,248.00 USD | 12.67 |
| TGT | 14.68 | 3.89 | 9.72 | 7.10 | 71,510,622,208.00 USD | 69.32 |
| BJ | 18.75 | 5.06 | 14.48 | 17.50 | 12,194,277,376.00 USD | 2.20 |

Peers fetched as_of: 2026-12-27; COST reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-10
- Next expected earnings: 2027-03-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-27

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

- https://news.google.com/rss/articles/CBMinwFBVV95cUxPOUxZZjNGNndqTWVfWVlUV25HMHpmdmQwR01yalJNX0xlekNMMk1UcThndjRLWW12b1YtME1TMHFlZFhMMjlGTkl3YTRWVmJacE9CYW4zR0NVTjNTcFFHcU8wQ21lbjBQc2xGOGE5RmZ1M2xYakZQUll3cGZXcU5fbG1DZ2lfa3BqTHp3VXJtOFZuZERQRHZVV0tKMDFDSm8?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPM2loZHZrMHFGODhpM0hXUGZqUXRMU25hWjFLa1NVcC00NGhVOHdxT0FCQkpLRk9vNlktMFdPRWFaUG92d2FSMVhJaG5ZZkM1WGRuZU1DMVZlVjl6bEl4NWZFX3dUS3BaZllwd3llRXlXMjg5UklTWkpjclY1dHl5UXhyOTEzZ09faEtOVkFSd01QSFNTdVI2azNpVl9OUQ?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE02S1RwTDMtZk01ZkJnY21OSzRNUzhESTlfejcxcFBvcEJFY1BRYmhIU2UxYTBock5MeG1mRUdiNVpNa3hGUjI5dTNPR0trTnNsYVBsV2FoUkJjbFkwMHMyRTd5VVpoN1U3X3ktOWNpSnctQ1dOT2c?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPLXhmalAxVUZsWmY2N3FwX0lSRzAzWm1GZl90Q09wTVdPbTZYdGd3dnUzOXBkdWNNanl6aFY0VXRmaWxKT2lHX0lVTFp5Vy1lclVpOEVPd3k1TUJfd2xDWE84cVJ0ZVpjTWVtRUIwdkQ2Q0EyQWlKMFVWZ1A2OXVOVjVaMnR5cjFnREM2dlpxcFNDRXM4S1ozSzNwaFEyek9sMDBnZjl4cEpRc0ZZNmQ4MktzWQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmotSE1QVzlJM3UtdktrMm41YjFXVnByazctdXlXaVhlZjJWQXZ1eGpGUC1GWDRCbWs1TWQ0d2dfRGRuOGtWS3hmNjB3QUdIZ25COHVKY19TSE1jalBTSWRxZ3UyY2owZkh0M0dHOU5aNzBwdnQ4aTFIV1RoalZGN1o4ckpReFhYV3NOTTVoN0hQdDBDSmItTmtpSmdQbTA?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPM25XeF9YNmZ0bHVtRk84OXBLTG04V0gyWS1ValQxRGlhU1lVOEpqTkdfR0ZRVW5hekhZeC1EdzRoS1BPTnlJSHZYdGpLUnhmbGlDbkhSVURnTW15XzMydG96RmVrU0hGWW5rbVRva19QSW9CVEVpbDFFYUsyV1VCbEI1eVRqTmlQMkJfUHA1U2tjUnRfU3NSNFFB?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxONVhlQnlyVnduTEVVMUlEdW44bDhMTm5SN1lqeGtlbFI3WXE4ZmxJODdfMEZ3Smo1VWpWcEs2U0JkNmlzYzAxd0NHQ1JCaEZpN2hLV19neHJ2bmxTSlVoY3N0Z2EwTm5FdURaVXRXMGVGRUNudjJkOHJDM3NSalhLN0RPbmdJOU9IRU4ya004SlhKWlFESWRNVDZBbWZnSUhQV3NidW1JcTl4TGxyRXBSOHlReDI?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNaEptc1BhYjYtZjMteTVFeXduem81eVRvbElCUzRHM0hTSVI4NlRmaVZTQm5senlRZnJSSzl6RDJMV1JPYkxkblFudnY0LS1ycmROUWtyckxBbWlJZnF0aVl6RGlZODlaUVdqUEw2ZEpwM2NDRk9LTnRpLTdyYUJZd2JRajFOMnp5QjJkeEhUZTh0WmFCUXZjUkRRYm03QQ?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQeUs5UFlMTkxoWU5fb0NSdEpvWXRDaUJvVlYzVnJYSk5jSEZ0Z2FDeWtDdXV2NTBoZnY0LXlrSjdhSHVXVkZGU2ZlVW96WEZid2w1VG4zX09Pd2pTRl84eUszTWpmYWdaRjdxT0dkX1VkSjV1QzdwajNqQkJERXpwaktyODJIR2N5MEFRR3Vublp2emIzd3JyT1J5Mno2N0UtZHoxTXBLMFk5anhkbERpY1JlOWtvaDUtX0hwSjdpRE1PVTBYcExnVnAwZ1FKYWM?oc=5
- https://news.google.com/rss/articles/CBMiogJBVV95cUxNSjZqbUxqMXFRNGJoWjBjUnJMWEt5Rlh2SENBTGRiTzlmemhMbkdfOEx2MG9Lc3BUSjFLWEJSS3IzMVJSMk9OanZGSlY0aXRXN0tzeXNVZkVjWDU0dDFTSy1XdHY3cXZZOFZhNC1DNEpoVEVOSkVTYTBzZHlCNmEteHhKZElNSHJGOXN0Y2l6SV83bUdFbWdoalB6RjE5QjljX2YxbGp5R05VTWlVdmtKeHI1UkFyNUU0UjhwVFlXcWk2X1RKaVBldF9vS2dKYzBvRTAxdzJQWC1YVXEyby1aaW42N2FFWFhYRS1yVVhQWFdpOGc0UnBZckg1ajBVOThidzZyZWwwQ1ExemhDUk1VZ1BzeF9JcVlnT1FUdE50YURDQQ?oc=5
- https://news.google.com/rss/articles/CBMihAJBVV95cUxOazUybU81ZGYwNHVZZWt6eGdRTm9WbGxFc01DRHp1aGZuZllyUG5zakNWZmE2Y2Jna3lyVWJzX3lqXzQ0Q0ZybTZ1aU5CT3RTNkc0SHZIdmhFNlRYcElfVTNIMGh1UnBpUjl6aE1oV2h2TFlFdEg2T3VXQ2ZGUUllTFhDaFZMd2IwOFd1Nm5rOTF1YlRmU1Y4ZC1DdnJsWG5YZnF3aWFUdVdYSmRNUzRsc2lCS0J2LW5IblNKa2NVWUUzMWVQNTVMcENIc0RaSm9VbTJ1YkMtNHhYTEVhWHJneTY1aE5lVEdzN0VlcWlHNkxtWk5WbjJPbnlIN25qRldiLWRzRw?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNN1BKR3hXckRsWDRFR3BFMTMwR1JvZU9yRVQybmFNRFNpWmdfNTdLLXRnNnBfUUMyNkVwMXdVcVBBemRObTlRTWxjbEV5dG54YUZTeHBaWWpCZlE3YS05QVVPWGhYYUppcG1VbmR1eTZlSHFwai1FWWlQaDhsejJ0VERlYnFlY3UzUzJacTBwM0VaMVhjdlZfRE5CbGVuSWYxWFZRVWpid25KX0UyMXB3LVJfR0VoeTc0N0FF?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQYjJHRk1JWm9tcnpOS0s5Ujg4eHdvdjhEZWt1Zk5lR1YtWGlGb0VzRUNfcGJObndjY1Z4S0pKM1ZkNVhLVFh2LUgzVm9FdDNmNEVaN21SRzhOWDRVMmJoM0dsWGtzeWNtX3hNOW1yQmJKdXBobHY4N0pISjU0RDVoLVJqWGVqU3FrbTlTWk5WU3R1cnV2LUZSR3pZVEhtZ2xacThoU25LcDR3bW8?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
