# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:18:50.834890+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 0, 'ai': 9, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 7 named publishers; 0 exact duplicates; 15 HTTPS source links; largest publisher share 40.0%; oldest publication 2026-11-28

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 573.7200 |
| Return 1D (%) | -0.0697 |
| Return 1W (%) | -0.6046 |
| Return 1M (%) | 5.7568 |
| Return YTD (%) | 14.1391 |
| Return 1Y (%) | 12.8149 |
| Annualized volatility (%) | 15.1460 |
| Beta vs SPY | 0.0705 |
| Max drawdown (%) | -8.4849 |
| Sharpe (rf=0) | 0.8750 |
| Downside deviation (rf=0, %) | 10.2558 |
| Sortino (rf=0) | 1.2922 |
| Historical VaR 95% (1D, %) | 1.4206 |
| Historical ES 95% (1D, %) | 2.0519 |
| Correlation vs SPY | 0.0699 |
| Tracking error vs SPY (%) | 20.5701 |
| P/E (trailing) | 16.16 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 25.29 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.28 |
| MA50 | 544.5648 |
| Close vs MA50 (%) | 5.3538 |
| MA200 | 504.8363 |
| Close vs MA200 (%) | 13.6448 |
| RSI (14, Wilder) | 56.2943 |
| MACD (12,26) | 8.1879 |
| MACD signal (9) | 11.0523 |
| MACD histogram | -2.8644 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 573.7200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.0697 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.6046 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.7568 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 14.1391 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 12.8149 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1460 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.2558 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2922 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4206 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0519 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0699 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.5701 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.0705 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4849 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8750 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.2882 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2807 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.1577 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.2943 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.8644 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.3538 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 13.6448 -> Clearly above the moving-average trend level.

## TAILWINDS

### Warren Buffett’s Successor, Greg Abel, Has 37% of Berkshire Hathaway’s $304 Billion Portfolio Invested in These 2 Artificial Intelligence (AI) Stocks
- Summary: Greg Abel’s AI focus signals strategic shift, potentially boosting Berkshire’s future growth.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxORl9ib3NnWGEySWJid0JPWTNobV82RjlKYWVETFY2TDhMUUR2UXdkMS1Ka2V0VmwxeVZ2NGJDZS1kdTlzX1JKaDlFVzlDWmw2bDZUQy1hdk4yeFdaQ185NjU4a3VQeFhzUTVYSXFjT3V2Z1FBTE9yYzlJV3hSZWx5UlpFQjV0cVQzUHN6NGZIQTRySXYtSXE0SWdFbm9kU0VF?oc=5>

## HEADWINDS

### Berkshire Hathaway Inc. Cl B stock underperforms Monday when compared to competitors
- Summary: Berkshire's Class B shares lag behind competitors on Monday.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi8wFBVV95cUxOdkZNLXFjRndiLVliMWZrOHlNY1E2c0cwbGdwQ2poOHRzaFhMSkNsWEU3SGFFbW42SXVXc0pCRnF6ZjVNR0xEYk4xSF83TV9vT0pzTml6TGVncG9xQkNtY0k5cC1Qdlc5clpWSEt6YV9WcW1LTk9ENXQtQkdBQ29iamxhSG9VRDc1aUJ0WEhUTHREOW90cEw5NkVTXzBBTFd5dXNGa1V2eDRRMzlYdFI5clpXMjhfMktqZTR1dUJjZDdmRDBxSWhfbnBhZGU4cDdKXzZ6VWtCS1phMHZUYWI5T01vNXh1WVBONk82Y3JvUlI1Q3c?oc=5>

### Warren Buffett Dies At 96 After Building Berkshire Into A $1.2 Trillion Giant
- Summary: Buffett’s death may create leadership uncertainty and affect investor confidence.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwJBVV95cUxQNGRoQnE1cWM2Q0tVeGt1LXN6a3FLMjd2NUtLVndWRnFQcVhBdnZLbXJ2YnNCWUEtVlgtRUx4NGQtYXBKSmpsdnN5LXQ2SDRWSi1aRXNJVm1Zd1k4UmJNbFJMMWRuNWxTenM1S2U2Y0hVUk0tX3hxN0dUS19rRmZiNmNoanFHV3g1amg1c2xJODRVNHM2RUZNbHFXQTd2RTUzS1djZExxdjZKRjRnWkNhYzRQN0lfZUxUUTBHaVhuRDVpaWNIMjEyQzJWSjJEVkN4ME5jOVlQQkF5a3JUSnJvUUE4NFN4UnZEbWhUMXMyam5HdWRKeUVZM3N0eWJNT2NTSTc3SlIzUUUwTUJ6R2QwcWJNTUM0R1FlN2Y4?oc=5>

### Warren Buffett, the billionaire sage of investing, dies at age 96
- Summary: Leadership transition could pose operational risks for Berkshire.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMidEFVX3lxTE9SQ0l5S3lRSnY4T1MtRUpkcG9sNnh2V0FTcmE5UG1EUlh6bndGWHItZHFlTnUtOEtYeW4yaGszMXBiZ0ZSeG9RN3Y1Sy14d2RnbTRPNGlvTUZybHBHa1NQV2t2TWNPQmZ6MUpoR1pROS1mWjcy0gF6QVVfeXFMUEQwWDQ4RnByWHQycE1rT3RoeTFvNzV1R1VrZTBpTVB2Q1dPdWtSUENQNjFlVTRaMGJzZ1ZQQ2dscDMtN3EwSVBZdkhZRWhmRmpua3NFdWhwR1ZJNjViaDY3LW1uS2lmTFd0OFRpRzlpZ3BaNjMzdXNrVFE?oc=5>

### Investing Legend Warren Buffett, the ‘Oracle of Omaha,’ Dies at 96
- Summary: Buffett’s passing may trigger market volatility for Berkshire shares.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOYTdCN3BlZkVmcTgtZ0RUUXFReF9yRk5RbzJYSmxsa0JYczZOcFFqQUtxRzZTcy1wYi1EbERPcFQ2Zy1WWW5sYUduaUoxUmxEbXFXOG1xTlJLbmE4R1VSckxHQWZlVjZzancwMFdZc0F1Y3NyNWJIdDZOa2xYZ2RtdEtWM3J0ZklYVVRTY1E5Wm1VQWQtUWJxTk93bk5Ibnp5WFc5Y1o5Zmw3Y3Q4VkE?oc=5>

## CATALYSTS

### Learn Why The Bull Case For Berkshire Hathaway (BRK.A) Could Change Following Operating Earnings Strength
- Summary: Analysis of potential shift in Berkshire’s bull case due to operating earnings strength.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOMzg5d1B4eS0zbXo4Y2lEdGRfUlZfV2QteEJpaUMydGhQYnFmWHpRaHVCTERybmhjLTdJb01rVkczR3JkVUdHcTFfcl8zNlBqRkVmQnNEOVREU2pfbVAwUHpGNW41dWNBRm1wTVNWQTZMUXpaTW56OUxwZXo2Q25oekFXUEVOV244RS0yd0V3bkJKOWY4bHkxYnR3?oc=5>

### $1,000 Invested in Berkshire Hathaway Stock 10 Years Ago Is Worth About $3,650. Where Will It Be in 2036?
- Summary: Historical performance of Berkshire stock and future projection.
- Date: 2026-11-28 | Impact: low | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNNHRjTjJZVVJSdmZZdm5oQXpuWU5XWVBvaEVBbUFidWMzU1djX0NUSnNQSFh2a2pGWTY4eG1EeGZvTlh4WEM0ZS1yaG9pRWxGMkVHNkhFWVVEd2x1aWhxWVROMEFoS3U0ZXRDaVNibldDb2ROZjFIc0NRWXFJR3RBOEljZjI5b3BsUHpGbVNaV0lFc1NieldR?oc=5>

### Warren Buffett Paid $1.3 Billion for Coca-Cola. Here's What It Now Pays Berkshire Hathaway in Yearly Dividends
- Summary: Berkshire Hathaway’s $1.3B Coca‑Cola purchase continues to generate substantial annual dividends, reinforcing its long‑term income stream.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxQYUZmNHdUR1ZJMnY5YURsdHRsVXFZSjRfeEszRms5N0RmbTJERHdHQVpkMVRUNXNtU3hjanVkaWQ3S0JicEJfUnFMQWh1NXJGQVVlcTFIWjBWM2RMb0daajF5VW5HWlV0Q2VLbkZnX3I5aHRaT1RNMW5kTDM0V2dpMG1YQVdXbFN4OExlOHExZHZxUnJaUUM4elpCZmJUVld5VUtOMHNwUFpndk5XYTNBUmZNdTBydnhuMFlUSERwYVgwT0hUYUhjeDNjNVpTR09uYVB2Zzhn?oc=5>

## RISKS

### Investing legend Warren Buffett dead at 96
- Summary: The death of Warren Buffett removes Berkshire’s iconic leadership, potentially affecting strategic direction and investor confidence.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPX3FMTldUYTlNYndtc0l4SjBYS2hUYmRWVllKX1RVbnVoUmlES3kyTGYya0tQRDhsS21LYWZxc1RYN0NWYnJLRGNHVjhsLTNfbjNpV0JzUE8xTUZybjZxUTZkZ0ZYR3RfalhnVm9DaExieTNQY2JvanNPQjN4U0dwbHM2WmdSZXU2RGNNU2J3?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.16** | **0.00** | **-2.04** | **11.20** | **1,225,826,631,680.00 USD** | **12.81** |
| MKL | 14.04 | 1.29 | 7.91 | -11.20 | 23,883,094,016.00 USD | -6.70 |
| FFH.TO | 10.14 | 1.47 | 8.91 | 1.90 | 57,630,793,728.00 CAD | 16.33 |
| L | 15.25 | 1.21 | 8.56 | 1.90 | 22,046,595,072.00 USD | 2.62 |

Peers fetched as_of: 2026-12-01; BRK-B reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMioAFBVV95cUxORl9ib3NnWGEySWJid0JPWTNobV82RjlKYWVETFY2TDhMUUR2UXdkMS1Ka2V0VmwxeVZ2NGJDZS1kdTlzX1JKaDlFVzlDWmw2bDZUQy1hdk4yeFdaQ185NjU4a3VQeFhzUTVYSXFjT3V2Z1FBTE9yYzlJV3hSZWx5UlpFQjV0cVQzUHN6NGZIQTRySXYtSXE0SWdFbm9kU0VF?oc=5
- https://news.google.com/rss/articles/CBMi8wFBVV95cUxOdkZNLXFjRndiLVliMWZrOHlNY1E2c0cwbGdwQ2poOHRzaFhMSkNsWEU3SGFFbW42SXVXc0pCRnF6ZjVNR0xEYk4xSF83TV9vT0pzTml6TGVncG9xQkNtY0k5cC1Qdlc5clpWSEt6YV9WcW1LTk9ENXQtQkdBQ29iamxhSG9VRDc1aUJ0WEhUTHREOW90cEw5NkVTXzBBTFd5dXNGa1V2eDRRMzlYdFI5clpXMjhfMktqZTR1dUJjZDdmRDBxSWhfbnBhZGU4cDdKXzZ6VWtCS1phMHZUYWI5T01vNXh1WVBONk82Y3JvUlI1Q3c?oc=5
- https://news.google.com/rss/articles/CBMimwJBVV95cUxQNGRoQnE1cWM2Q0tVeGt1LXN6a3FLMjd2NUtLVndWRnFQcVhBdnZLbXJ2YnNCWUEtVlgtRUx4NGQtYXBKSmpsdnN5LXQ2SDRWSi1aRXNJVm1Zd1k4UmJNbFJMMWRuNWxTenM1S2U2Y0hVUk0tX3hxN0dUS19rRmZiNmNoanFHV3g1amg1c2xJODRVNHM2RUZNbHFXQTd2RTUzS1djZExxdjZKRjRnWkNhYzRQN0lfZUxUUTBHaVhuRDVpaWNIMjEyQzJWSjJEVkN4ME5jOVlQQkF5a3JUSnJvUUE4NFN4UnZEbWhUMXMyam5HdWRKeUVZM3N0eWJNT2NTSTc3SlIzUUUwTUJ6R2QwcWJNTUM0R1FlN2Y4?oc=5
- https://news.google.com/rss/articles/CBMidEFVX3lxTE9SQ0l5S3lRSnY4T1MtRUpkcG9sNnh2V0FTcmE5UG1EUlh6bndGWHItZHFlTnUtOEtYeW4yaGszMXBiZ0ZSeG9RN3Y1Sy14d2RnbTRPNGlvTUZybHBHa1NQV2t2TWNPQmZ6MUpoR1pROS1mWjcy0gF6QVVfeXFMUEQwWDQ4RnByWHQycE1rT3RoeTFvNzV1R1VrZTBpTVB2Q1dPdWtSUENQNjFlVTRaMGJzZ1ZQQ2dscDMtN3EwSVBZdkhZRWhmRmpua3NFdWhwR1ZJNjViaDY3LW1uS2lmTFd0OFRpRzlpZ3BaNjMzdXNrVFE?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOYTdCN3BlZkVmcTgtZ0RUUXFReF9yRk5RbzJYSmxsa0JYczZOcFFqQUtxRzZTcy1wYi1EbERPcFQ2Zy1WWW5sYUduaUoxUmxEbXFXOG1xTlJLbmE4R1VSckxHQWZlVjZzancwMFdZc0F1Y3NyNWJIdDZOa2xYZ2RtdEtWM3J0ZklYVVRTY1E5Wm1VQWQtUWJxTk93bk5Ibnp5WFc5Y1o5Zmw3Y3Q4VkE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOMzg5d1B4eS0zbXo4Y2lEdGRfUlZfV2QteEJpaUMydGhQYnFmWHpRaHVCTERybmhjLTdJb01rVkczR3JkVUdHcTFfcl8zNlBqRkVmQnNEOVREU2pfbVAwUHpGNW41dWNBRm1wTVNWQTZMUXpaTW56OUxwZXo2Q25oekFXUEVOV244RS0yd0V3bkJKOWY4bHkxYnR3?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNNHRjTjJZVVJSdmZZdm5oQXpuWU5XWVBvaEVBbUFidWMzU1djX0NUSnNQSFh2a2pGWTY4eG1EeGZvTlh4WEM0ZS1yaG9pRWxGMkVHNkhFWVVEd2x1aWhxWVROMEFoS3U0ZXRDaVNibldDb2ROZjFIc0NRWXFJR3RBOEljZjI5b3BsUHpGbVNaV0lFc1NieldR?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxQYUZmNHdUR1ZJMnY5YURsdHRsVXFZSjRfeEszRms5N0RmbTJERHdHQVpkMVRUNXNtU3hjanVkaWQ3S0JicEJfUnFMQWh1NXJGQVVlcTFIWjBWM2RMb0daajF5VW5HWlV0Q2VLbkZnX3I5aHRaT1RNMW5kTDM0V2dpMG1YQVdXbFN4OExlOHExZHZxUnJaUUM4elpCZmJUVld5VUtOMHNwUFpndk5XYTNBUmZNdTBydnhuMFlUSERwYVgwT0hUYUhjeDNjNVpTR09uYVB2Zzhn?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPX3FMTldUYTlNYndtc0l4SjBYS2hUYmRWVllKX1RVbnVoUmlES3kyTGYya0tQRDhsS21LYWZxc1RYN0NWYnJLRGNHVjhsLTNfbjNpV0JzUE8xTUZybjZxUTZkZ0ZYR3RfalhnVm9DaExieTNQY2JvanNPQjN4U0dwbHM2WmdSZXU2RGNNU2J3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
