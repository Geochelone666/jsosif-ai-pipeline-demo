# CAT Intelligence Report

- ticker: **CAT**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/CAT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CAT/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T05:00:26.549901+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 13, 'rule': 3, 'ai': 8, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/CAT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'positive_sentiment_in_headwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 13 unique headlines; 10 named publishers; 0 exact duplicates; 13 HTTPS source links; largest publisher share 30.77%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 586.4000 |
| Return 1D (%) | 2.1034 |
| Return 1W (%) | 7.6694 |
| Return 1M (%) | 7.1951 |
| Return YTD (%) | 3.2323 |
| Return 1Y (%) | 1.5395 |
| Annualized volatility (%) | 43.5538 |
| Beta vs SPY | 1.7752 |
| Max drawdown (%) | -51.8628 |
| Sharpe (rf=0) | 0.2526 |
| Downside deviation (rf=0, %) | 30.8497 |
| Sortino (rf=0) | 0.3566 |
| Historical VaR 95% (1D, %) | 4.4448 |
| Historical ES 95% (1D, %) | 6.1296 |
| Correlation vs SPY | 0.6456 |
| Tracking error vs SPY (%) | 35.4561 |
| P/E (trailing) | 23.30 |
| P/B | 12.49 |
| EV/EBITDA | 18.08 |
| Revenue growth (%) | 17.30 |
| Forward P/E (estimate) | 18.22 |
| Gross margin (%) | 29.54 |
| Operating margin (%) | 18.76 |
| Return on equity (%) | 56.14 |
| Free cash flow yield (%) | 1.48 |
| MA50 | 604.5383 |
| Close vs MA50 (%) | -3.0003 |
| MA200 | 781.6915 |
| Close vs MA200 (%) | -24.9832 |
| RSI (14, Wilder) | 53.1075 |
| MACD (12,26) | -8.5573 |
| MACD signal (9) | -16.5175 |
| MACD histogram | 7.9602 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CAT': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 586.4000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.1034 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 7.6694 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 7.1951 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 3.2323 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 1.5395 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.5538 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 30.8497 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3566 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4448 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.1296 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6456 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 35.4561 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.7752 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.8628 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2526 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.2169 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 29.5420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 18.7610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 56.1350 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.4807 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.2976 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.1075 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 7.9602 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.0003 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -24.9832 -> Clearly below the moving-average trend level.

## TAILWINDS

### Caterpillar Inc (CAT) Stock Up 3.0% but GF Value Says Overvalued -- GF Score: 94/100
- Summary: Caterpillar Inc (CAT) Stock Up 3.0% but GF Value Says Overvalued -- GF Score: 94/100
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQNXB1WmxZVTFsVHoteHFaSjUzbzcxdEx3ZGJKNG1CNGVtLVloYkxzYTJmNkdlZExIdS1ES3VnYllXOHJrX0JzckFXakQ3U0RDMlpHc3VZZlVlN3ZsTmJTdHBpRERJZ1BWMVRDOS1JSmUxY0NYbGFPdkZ6T1c5bllCaVk5Z3RJNEpZNEV5NXlyc2R3MzRFaEpUV01NYlRsWTExajY0WUhibW5kUVFTYWp2a281VnA?oc=5>

### Caterpillar (CAT) Stock Still Looks Cheap Following Its 190% Run
- Summary: Stock appears undervalued after a strong run, suggesting potential upside.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOeTRuQlM3V0lPTmlDbTlNTUFSVGNpUVA0QWFORHowRjR2VjRHS1ZXblZSSmpPMXY3b0hQWkVZWHFhM2J2OUxkRk5XVUdQeGVyak9pR3Rxcnp4UGw4WnNSb1pEM1dpejNIbnNvOG9HeTBBbmdHc3hub3hjQnFMelhSQ2J2N3g4b2F4SjBGTEJLWHFIUjNSMXRaZHBwUVNEdm8?oc=5>

### CAT Stock Gets Barclays Upgrade: Analyst Says ‘Lagging’ ISM, Price Cost Relief Will Carry 2027 Earnings
- Summary: Barclays upgrades CAT, citing ISM lag and cost relief, projecting 2027 earnings boost.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxNMkNRN2JtNWxMY3I4S0ZpLVVwS29hSjZzNWtPX3NLc0l2bVF4TmxKR0Y5MFRiOUJ3bnZjYnRjSlFYd1BiRkw0S1V1bnVWSFp5RDNZeU5IWVo5ZHBuUm91LTZ6UFJ4bFU0bWlKcGlMRlFWSm84eUZQMEpWSktCS2NrTUhtS2pmREpWSks2M2RHeVduUHljZXlscVM1cVV3OE9xZGRXWUF2cUZPTjl3dWtOV19UOG1uN3B4RUdQWkNpTVNrd0VKTm8xajNiWEhDb1NZcEZ5c1NHQ1czemxTOG1QTS1wQTlxR2JfV3BrM2pKQnFYdw?oc=5>

### Barclays Sees 18% Upside in Caterpillar, and the Reason Has Little to Do With Data Centers
- Summary: Barclays forecasts a 18% upside for Caterpillar, citing factors beyond data centers.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxOdXp6V0JCdlRreUF2Z1BPbS03VXpwNktMdzBYZmFaaGNjZUV5X0kxdDRjLV9Fb2dDTTJRd1lvSUVYaHYzRjBqcFROaUsyS01KOXQ1UFNIMkRSUi1iWldKTTVsMF8tckM4UmNNWU80RHg0TlBjcWF5TXc5UERMaTM2QUN3eFZ4M2F2bHgxd01hZTdSV1FrV2lhZ184Y1ltYnJjVmc?oc=5>

### Barclays upgrades Caterpillar stock rating, cuts price target to $625
- Summary: Barclays upgrades Caterpillar’s rating and lowers its price target to $625.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNSEJGN2xwdDBQS1FtaURnQlp5SHBXNDV1b2d2Z2Z3UFFsektkbDdTSlNPRWl6UjQwMlU5VGRMUzhXYkp1Q0tRTHdqaWtoV21pdGJKejZaTXNxZGRuYTM3dzhYTy1LRWNSSE5DR1dYaHpaNTF6OE5vYjVQenk2ZjdWbkZOTHVVcTZCUmd0dTZTc0NFblNRcmluM1FCdlQzQk9uR0Z1ZFRQUDdfalU3NnlCbkcxUGxTUEVhRldJSUVKU1NCNGREaUE?oc=5>

## HEADWINDS

### CAT Stock Alert: Barclays Says Caterpillar’s 28% Selloff Is a Massive Buying Opportunity
- Summary: CAT Stock Alert: Barclays Says Caterpillar’s 28% Selloff Is a Massive Buying Opportunity
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxQbXU1TFZtckFsRWJDYlhkMXNJM0h0ZDRXU2c0UDJnYXM3UXBwcUVlTXBhdjUtei1NNHlWUzJBTzg0OFd4eU5Rem9mcWRCbnc1VjQyZzNCb0VXNnBYaGRRVkJlb0pMdXhsa0J1Y2dVUEp1cE1QanVrU2JCeHBnRnhVajlFVURQeTJpT0dOQjFBU3BSVzlZTVY5MXNtUEY2SENpeTBJNFJHWGxQcWFXZnE1bWpFQzhkWTBKQ3k1cWZhUjJnWmRtREtGeg?oc=5>

### Caterpillar stock is on pace for its worst year since 2018 as AI trade cools
- Summary: Caterpillar stock is on pace for its worst year since 2018 as AI trade cools
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE1IY1I3SkVSelVXNmdGNG00bVB6c1pPMWpHc196aUpOYWtoQUMwQXBzeWRkbHpmdFBOcmRHYzVEdFNib3d4SkJHUnNIZjVQUUMwZnpDQXJnbEV6emxrNFpSZVdyZFRFOFdUTlZQTTFSOTFfT1FBUEpjTjJB?oc=5>

### Here's Why Caterpillar (CAT) Fell More Than Broader Market
- Summary: Caterpillar shares dropped more than the broader market, indicating potential weakness in the company's performance or sector sentiment.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQWmNHOEtRaDVDWDBJNHNLdUl6MkdLV2NQZWJOcHJTTDRGdERfekhyakVPellFamFzdlpMYWJJXzVFdVMtXzFDMGZWcGVEWVlmYmEwWDJNTVdyMEZiLTRfRGxhbTlOUGJzYW1zczdOWDhMVFQ0M1VnYndkSzU1OUprUDV1UGxxVWVRSWJqdmd6eFRYS21hcWk0NEhqMA?oc=5>

### Is CAT Stock’s Drop A Bargain Or A Warning?
- Summary: Recent price decline raises concerns about potential downside risk.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNWkhZWW12RmNWMEwxbmxXOWNmVzRaTEFFS3FKZ2VGTmM5Ni1qYmdzMGp2LWdsQmg1cTJKSWl0d2NQSHo2NmtKMG50WjJFUzV3VXYzMlBxZ1B5OTFqaUMzRHJyZ3pQRGJaa0FWNlFhZDJmX3l0Z3NPVEhrOHlROTRfMVlUbl80YnVuSHpkOXlOSXpmeXBBcTlRMnRJWG1LdFMwalY5cQ?oc=5>

### Why Is Caterpillar Stock Climbing Today?
- Summary: CAT shares are rising today, prompting questions about the drivers behind the upward momentum.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQb2twVG4yMU1ybloyUlk0NExmamZjcmZ4NkhCb05aVmh4MkhnUDBMenp4Z01LS1BGeUN2ODZDTUpRSXA4dDYxSFd3ZUt0YU4tck1FWWJtNEFQU1BMV2dTZHpRcmJha19LN2d0Zl9jVjY4U2hQTEZGSkEtNHA2MDhKZGVtdHZxY0xWZzhQenNITVlXUXlodFlyYUZtNHNoR19mWUI0?oc=5>

### Caterpillar Heads for Worst Year Since 2018 on AI Bust Fears
- Summary: Caterpillar may face its worst year since 2018 due to AI bust concerns.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxOMlZZLXZDQ2RjVW80UktxVkxSWDlNQVlCZzVhYS13bGplVXg2ZU9Ddk1yajJiMTk0SWtCQlVGSEUydDZYanhlY1NjUzNFdmVNUlBjNXBWR0E2ajF0YVlZMmFYak5PVkN3OWhocTQxc3N3aHUyR1gzSXkzOVFCZFVyQ2hQbU1DTm9DRFV3alRMb1lJZ0hLX0xnUnFoUk96UExlWThSNmNSbEZpaUZhS2RMTlBFOA?oc=5>

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CAT** | **23.30** | **12.49** | **18.08** | **17.30** | **268,333,236,224.00 USD** | **1.54** |
| DE | 35.02 | 6.09 | 27.62 | -2.30 | 172,036,194,304.00 USD | 38.43 |
| CNH | 57.48 | 1.92 | 36.18 | -1.00 | 19,382,566,912.00 USD | 27.55 |
| CMI | 18.69 | 4.65 | 12.49 | 13.50 | 61,963,730,944.00 USD | -11.17 |

Peers fetched as_of: 2026-12-23; CAT reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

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
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 20,682,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 1,141,000,000.00 USD; period 2011-07-01/2011-09-30; fiscal year/reporting period 2011/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/18230/000001823026000057/cat-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMitAFBVV95cUxQNXB1WmxZVTFsVHoteHFaSjUzbzcxdEx3ZGJKNG1CNGVtLVloYkxzYTJmNkdlZExIdS1ES3VnYllXOHJrX0JzckFXakQ3U0RDMlpHc3VZZlVlN3ZsTmJTdHBpRERJZ1BWMVRDOS1JSmUxY0NYbGFPdkZ6T1c5bllCaVk5Z3RJNEpZNEV5NXlyc2R3MzRFaEpUV01NYlRsWTExajY0WUhibW5kUVFTYWp2a281VnA?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOeTRuQlM3V0lPTmlDbTlNTUFSVGNpUVA0QWFORHowRjR2VjRHS1ZXblZSSmpPMXY3b0hQWkVZWHFhM2J2OUxkRk5XVUdQeGVyak9pR3Rxcnp4UGw4WnNSb1pEM1dpejNIbnNvOG9HeTBBbmdHc3hub3hjQnFMelhSQ2J2N3g4b2F4SjBGTEJLWHFIUjNSMXRaZHBwUVNEdm8?oc=5
- https://news.google.com/rss/articles/CBMi8gFBVV95cUxNMkNRN2JtNWxMY3I4S0ZpLVVwS29hSjZzNWtPX3NLc0l2bVF4TmxKR0Y5MFRiOUJ3bnZjYnRjSlFYd1BiRkw0S1V1bnVWSFp5RDNZeU5IWVo5ZHBuUm91LTZ6UFJ4bFU0bWlKcGlMRlFWSm84eUZQMEpWSktCS2NrTUhtS2pmREpWSks2M2RHeVduUHljZXlscVM1cVV3OE9xZGRXWUF2cUZPTjl3dWtOV19UOG1uN3B4RUdQWkNpTVNrd0VKTm8xajNiWEhDb1NZcEZ5c1NHQ1czemxTOG1QTS1wQTlxR2JfV3BrM2pKQnFYdw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxOdXp6V0JCdlRreUF2Z1BPbS03VXpwNktMdzBYZmFaaGNjZUV5X0kxdDRjLV9Fb2dDTTJRd1lvSUVYaHYzRjBqcFROaUsyS01KOXQ1UFNIMkRSUi1iWldKTTVsMF8tckM4UmNNWU80RHg0TlBjcWF5TXc5UERMaTM2QUN3eFZ4M2F2bHgxd01hZTdSV1FrV2lhZ184Y1ltYnJjVmc?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNSEJGN2xwdDBQS1FtaURnQlp5SHBXNDV1b2d2Z2Z3UFFsektkbDdTSlNPRWl6UjQwMlU5VGRMUzhXYkp1Q0tRTHdqaWtoV21pdGJKejZaTXNxZGRuYTM3dzhYTy1LRWNSSE5DR1dYaHpaNTF6OE5vYjVQenk2ZjdWbkZOTHVVcTZCUmd0dTZTc0NFblNRcmluM1FCdlQzQk9uR0Z1ZFRQUDdfalU3NnlCbkcxUGxTUEVhRldJSUVKU1NCNGREaUE?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxQbXU1TFZtckFsRWJDYlhkMXNJM0h0ZDRXU2c0UDJnYXM3UXBwcUVlTXBhdjUtei1NNHlWUzJBTzg0OFd4eU5Rem9mcWRCbnc1VjQyZzNCb0VXNnBYaGRRVkJlb0pMdXhsa0J1Y2dVUEp1cE1QanVrU2JCeHBnRnhVajlFVURQeTJpT0dOQjFBU3BSVzlZTVY5MXNtUEY2SENpeTBJNFJHWGxQcWFXZnE1bWpFQzhkWTBKQ3k1cWZhUjJnWmRtREtGeg?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE1IY1I3SkVSelVXNmdGNG00bVB6c1pPMWpHc196aUpOYWtoQUMwQXBzeWRkbHpmdFBOcmRHYzVEdFNib3d4SkJHUnNIZjVQUUMwZnpDQXJnbEV6emxrNFpSZVdyZFRFOFdUTlZQTTFSOTFfT1FBUEpjTjJB?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQWmNHOEtRaDVDWDBJNHNLdUl6MkdLV2NQZWJOcHJTTDRGdERfekhyakVPellFamFzdlpMYWJJXzVFdVMtXzFDMGZWcGVEWVlmYmEwWDJNTVdyMEZiLTRfRGxhbTlOUGJzYW1zczdOWDhMVFQ0M1VnYndkSzU1OUprUDV1UGxxVWVRSWJqdmd6eFRYS21hcWk0NEhqMA?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNWkhZWW12RmNWMEwxbmxXOWNmVzRaTEFFS3FKZ2VGTmM5Ni1qYmdzMGp2LWdsQmg1cTJKSWl0d2NQSHo2NmtKMG50WjJFUzV3VXYzMlBxZ1B5OTFqaUMzRHJyZ3pQRGJaa0FWNlFhZDJmX3l0Z3NPVEhrOHlROTRfMVlUbl80YnVuSHpkOXlOSXpmeXBBcTlRMnRJWG1LdFMwalY5cQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQb2twVG4yMU1ybloyUlk0NExmamZjcmZ4NkhCb05aVmh4MkhnUDBMenp4Z01LS1BGeUN2ODZDTUpRSXA4dDYxSFd3ZUt0YU4tck1FWWJtNEFQU1BMV2dTZHpRcmJha19LN2d0Zl9jVjY4U2hQTEZGSkEtNHA2MDhKZGVtdHZxY0xWZzhQenNITVlXUXlodFlyYUZtNHNoR19mWUI0?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxOMlZZLXZDQ2RjVW80UktxVkxSWDlNQVlCZzVhYS13bGplVXg2ZU9Ddk1yajJiMTk0SWtCQlVGSEUydDZYanhlY1NjUzNFdmVNUlBjNXBWR0E2ajF0YVlZMmFYak5PVkN3OWhocTQxc3N3aHUyR1gzSXkzOVFCZFVyQ2hQbU1DTm9DRFV3alRMb1lJZ0hLX0xnUnFoUk96UExlWThSNmNSbEZpaUZhS2RMTlBFOA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
