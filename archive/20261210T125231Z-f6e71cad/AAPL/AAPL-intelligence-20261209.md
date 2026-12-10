# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T12:55:29.228248+00:00**
- AI status: **Partial: 1 headline remains unclassified and excluded from research conclusions**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 17, 'rule': 4, 'ai': 4, 'unknown': 1, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/AAPL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 17 unique headlines; 8 named publishers; 0 exact duplicates; 17 HTTPS source links; largest publisher share 41.18%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 352.2700 |
| Return 1D (%) | -0.5028 |
| Return 1W (%) | 0.3761 |
| Return 1M (%) | 0.5269 |
| Return YTD (%) | 30.0291 |
| Return 1Y (%) | 27.5335 |
| Annualized volatility (%) | 24.9747 |
| Beta vs SPY | 0.5583 |
| Max drawdown (%) | -12.7062 |
| Sharpe (rf=0) | 1.1030 |
| Downside deviation (rf=0, %) | 17.0224 |
| Sortino (rf=0) | 1.6182 |
| Historical VaR 95% (1D, %) | 2.0034 |
| Historical ES 95% (1D, %) | 3.4742 |
| Correlation vs SPY | 0.3381 |
| Tracking error vs SPY (%) | 24.4347 |
| P/E (trailing) | 39.45 |
| P/B | 45.67 |
| EV/EBITDA | 30.07 |
| Revenue growth (%) | 11.70 |
| Forward P/E (estimate) | 33.32 |
| Gross margin (%) | 48.79 |
| Operating margin (%) | 33.01 |
| Return on equity (%) | 142.26 |
| Free cash flow yield (%) | 2.06 |
| MA50 | 345.4744 |
| Close vs MA50 (%) | 1.9670 |
| MA200 | 307.8817 |
| Close vs MA200 (%) | 14.4173 |
| RSI (14, Wilder) | 53.4163 |
| MACD (12,26) | 1.5717 |
| MACD signal (9) | 2.0854 |
| MACD histogram | -0.5137 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AAPL': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 352.2700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.5028 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.3761 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.5269 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 30.0291 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 27.5335 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 24.9747 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.0224 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6182 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0034 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.4742 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3381 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.4347 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5583 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -12.7062 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1030 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 33.3181 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 48.7860 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.0100 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 142.2570 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.0639 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 39.4479 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.4163 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.5137 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.9670 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 14.4173 -> Clearly above the moving-average trend level.

## TAILWINDS

### Siri, Buy Me an iPhone: What Apple’s Bet on AI Commerce Means for AAPL Stock
- Summary: Apple expands Siri into AI-driven commerce, potentially boosting user engagement and revenue streams.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQWEx5aG5TVnpZR2I2ams0eF9feFVaMWZacGluVkZYOTNsRjZaQzhIcldyb0RZQkx4a09ZeUNMM05NbXIyU0o5eWZlQnItb05xd0RIYjlHcUJlUzVwOXp4QllSck1KQmliaUhjLXRzQlpfNXBWRkhEbXBIMUNGRjJVSWhXTFlST0dhdXZlWmZWdFBrYVQ3LWlTbS1Eal9neDZYSzBoczFuZjRvX3FQaFFBS1c5bUJTMHJl?oc=5>

### Apple (AAPL) Is Fast Tracking A HomeView Robot For 2027
- Summary: Apple accelerates HomeView robot development, targeting 2027 launch, boosting product pipeline.
- Date: 2026-12-09 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOcEwzSXZtOXlRS3ZZUjJUcC1rNUI0OWI4TG5LMktIcU1GaXJ0UkJMX3ZQeEM1dnRFSHc1cnBhT3p0ZXNqX2wxTjFGYW5MeGIzYllUOERfWmYxUnFwVS1Za3JzNU8wU3cyQmNKdE5FSkhyTnFZTklwWkE4eV9xbXZBb2lEd3FXeWVoZUh1ODlXc3BBeDBsVDN4RFVNZ0pYdw?oc=5>

## HEADWINDS

### Apple (AAPL) Stock Could Be 31% Overvalued Following Encryption Push
- Summary: Apple’s stock may be overvalued due to encryption push, posing a valuation risk.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQWThrTmRmeXVjczJ0RlplemJVMUpzZUxMR0FLcnFjT28zbWNNRmd4SjFoWGtvYmZaUHdzamp6bmhsOUJQV2t2R2kzQlpycmt2SThuZmt6VnU1a2FKMlE5S0t1MHBhcDBQWG9nNmY4cTVhd0NNTFBCTEhjRThuZzM3N2RvbVBCOHVMdXlUcWVBd3gzMms1?oc=5>

### Here Is Why UBS Expects Apple Stock Price to Fall in 2027
- Summary: UBS predicts a decline in Apple’s stock price by 2027, indicating potential downside risk.
- Date: 2026-12-08 | Impact: medium | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQMW93SEcxd0dOajdQOVBHbkM1NU9IdFpQS2lTcUZoWWlIWmVVMDJSN3Rhdmg4MFlfUDdZekg0ZDJsNmhORVJ5MzVBWTVhbXd2eXhmN0dhZG5ReTNHVWp4WHVIdnF4THRYSmp2TjdzSFc2NUc0bzU2M01RNWFvdjBKRWNMbDd2NnVsSWl4b0hHVW1TRXhaSGQyY25xZldvM2VJcnFsQ0RGcXBkcFYyUW04UG5HMEYxdk1E?oc=5>

## CATALYSTS

### Apple (AAPL) Faces IPhone Duo Repair Part Shortages Six Weeks After Launch
- Summary: Apple (AAPL) Faces IPhone Duo Repair Part Shortages Six Weeks After Launch
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPZ0JJYUk0eWdRNGlaYkZaeFlWNU11YkVPYVpLQVF4YmtUYW1WdUFNV3gzdGRoTF9Yb1lBaGg2b3ZVVHFOM2JVN3dwUUU2M1dUcG8zdkItZDBQNzZPTXpsbmVmUnR3Z0FnT2pjZFNBMWlGMHlqNWlzQk9PbnZtSGV4b3JoNm1pVGtMNDR0cTlBang4OGlQOVY4?oc=5>

### Apple (AAPL) Stock Sees Modest Fair Value Lift As Analysts Split On Margins
- Summary: Apple (AAPL) Stock Sees Modest Fair Value Lift As Analysts Split On Margins
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNQV9wVFdyT2VvSVF3TGs5UW9tRzdCWHJQN3p1VERqUk4yNkxvV2JDOG00WkV1TmFCZ05KYkJhQjFLdGhEYkpaR0twX2tVbURZVC1vU0wyQWg0Mm1PN2loTzc2U2FyRWlFT2MyQ0hnS0JnOUk4UzRvNkhhU2FGdF9OMU9BdzR1RFdPaUdMTUtFOUN0Rjg5dGtvSg?oc=5>

### Apple App Store saw 7% revenue growth in November, UBS says (AAPL:NASDAQ)
- Summary: Apple App Store saw 7% revenue growth in November, UBS says (AAPL:NASDAQ)
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOTE1jWmpjSFY3bTN4UktmZEFYejI0Y2JDVGx5NXVhUVJMUVpEa01hQWdIaTd1UVh3elBvaGNKYy1NazAybzFEWWEwZE5KVDlSNk5kSVJMLTdIOWlVUGNhNnZoYkpscVZ6dDNRdGZwZ2VOWEIyV2xNSUpRQ0R4d3VJcU1BVTc4RDdNS3JjM1pJb2tWSEFKTk9sS0ZNUQ?oc=5>

## RISKS

### Apple challenges $2B EU antitrust fine over App Store rules (AAPL:NASDAQ)
- Summary: Apple challenges $2B EU antitrust fine over App Store rules (AAPL:NASDAQ)
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQR0Y1bFczX0VWdUlneTFIRHNOTHdtU1Fac2MzZllHQXk2VUFxWTdremhsbFVOYkJMZldmV2I2TWhyT1JhU0ZXNndlUjVpQmlJWkdaWlFodlpDOFlTTEJGU0pUbjRBXzhMZFJTUlA1czRKRVVUbTByWUtoWTRtQ05RVG05c0kxZjJOd2hVSFZtd05sSmNiYndocUVDYVY?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AAPL** | **39.45** | **45.67** | **30.07** | **11.70** | **5,119,251,841,024.00 USD** | **27.53** |
| MSFT | 23.90 | 7.23 | 16.87 | 18.80 | 3,400,380,186,624.00 USD | -6.17 |
| GOOGL | 14.92 | 5.27 | 18.20 | 24.70 | 3,473,546,674,176.00 USD | -10.65 |
| SONY | 19.26 | 2.81 | 0.30 | 10.30 | 151,192,322,048.00 USD | -5.66 |

Peers fetched as_of: 2026-12-09; AAPL reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 62,900,000,000.00 USD; period 2018-07-01/2018-09-29; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 29,789,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/aapl-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQWEx5aG5TVnpZR2I2ams0eF9feFVaMWZacGluVkZYOTNsRjZaQzhIcldyb0RZQkx4a09ZeUNMM05NbXIyU0o5eWZlQnItb05xd0RIYjlHcUJlUzVwOXp4QllSck1KQmliaUhjLXRzQlpfNXBWRkhEbXBIMUNGRjJVSWhXTFlST0dhdXZlWmZWdFBrYVQ3LWlTbS1Eal9neDZYSzBoczFuZjRvX3FQaFFBS1c5bUJTMHJl?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOcEwzSXZtOXlRS3ZZUjJUcC1rNUI0OWI4TG5LMktIcU1GaXJ0UkJMX3ZQeEM1dnRFSHc1cnBhT3p0ZXNqX2wxTjFGYW5MeGIzYllUOERfWmYxUnFwVS1Za3JzNU8wU3cyQmNKdE5FSkhyTnFZTklwWkE4eV9xbXZBb2lEd3FXeWVoZUh1ODlXc3BBeDBsVDN4RFVNZ0pYdw?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQWThrTmRmeXVjczJ0RlplemJVMUpzZUxMR0FLcnFjT28zbWNNRmd4SjFoWGtvYmZaUHdzamp6bmhsOUJQV2t2R2kzQlpycmt2SThuZmt6VnU1a2FKMlE5S0t1MHBhcDBQWG9nNmY4cTVhd0NNTFBCTEhjRThuZzM3N2RvbVBCOHVMdXlUcWVBd3gzMms1?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQMW93SEcxd0dOajdQOVBHbkM1NU9IdFpQS2lTcUZoWWlIWmVVMDJSN3Rhdmg4MFlfUDdZekg0ZDJsNmhORVJ5MzVBWTVhbXd2eXhmN0dhZG5ReTNHVWp4WHVIdnF4THRYSmp2TjdzSFc2NUc0bzU2M01RNWFvdjBKRWNMbDd2NnVsSWl4b0hHVW1TRXhaSGQyY25xZldvM2VJcnFsQ0RGcXBkcFYyUW04UG5HMEYxdk1E?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPZ0JJYUk0eWdRNGlaYkZaeFlWNU11YkVPYVpLQVF4YmtUYW1WdUFNV3gzdGRoTF9Yb1lBaGg2b3ZVVHFOM2JVN3dwUUU2M1dUcG8zdkItZDBQNzZPTXpsbmVmUnR3Z0FnT2pjZFNBMWlGMHlqNWlzQk9PbnZtSGV4b3JoNm1pVGtMNDR0cTlBang4OGlQOVY4?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNQV9wVFdyT2VvSVF3TGs5UW9tRzdCWHJQN3p1VERqUk4yNkxvV2JDOG00WkV1TmFCZ05KYkJhQjFLdGhEYkpaR0twX2tVbURZVC1vU0wyQWg0Mm1PN2loTzc2U2FyRWlFT2MyQ0hnS0JnOUk4UzRvNkhhU2FGdF9OMU9BdzR1RFdPaUdMTUtFOUN0Rjg5dGtvSg?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOTE1jWmpjSFY3bTN4UktmZEFYejI0Y2JDVGx5NXVhUVJMUVpEa01hQWdIaTd1UVh3elBvaGNKYy1NazAybzFEWWEwZE5KVDlSNk5kSVJMLTdIOWlVUGNhNnZoYkpscVZ6dDNRdGZwZ2VOWEIyV2xNSUpRQ0R4d3VJcU1BVTc4RDdNS3JjM1pJb2tWSEFKTk9sS0ZNUQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQR0Y1bFczX0VWdUlneTFIRHNOTHdtU1Fac2MzZllHQXk2VUFxWTdremhsbFVOYkJMZldmV2I2TWhyT1JhU0ZXNndlUjVpQmlJWkdaWlFodlpDOFlTTEJGU0pUbjRBXzhMZFJTUlA1czRKRVVUbTByWUtoWTRtQ05RVG05c0kxZjJOd2hVSFZtd05sSmNiYndocUVDYVY?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
