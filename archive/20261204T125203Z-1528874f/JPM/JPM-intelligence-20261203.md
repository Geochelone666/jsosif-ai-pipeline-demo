# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T13:04:43.545734+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 16, 'rule': 2, 'ai': 9, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 16 unique headlines; 10 named publishers; 9 exact duplicates; 16 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 320.9100 |
| Return 1D (%) | -1.2888 |
| Return 1W (%) | 1.3165 |
| Return 1M (%) | -5.0506 |
| Return YTD (%) | 1.5116 |
| Return 1Y (%) | 4.7931 |
| Annualized volatility (%) | 23.0325 |
| Beta vs SPY | 0.7590 |
| Max drawdown (%) | -15.4717 |
| Sharpe (rf=0) | 0.3191 |
| Downside deviation (rf=0, %) | 16.7382 |
| Sortino (rf=0) | 0.4391 |
| Historical VaR 95% (1D, %) | 2.4552 |
| Historical ES 95% (1D, %) | 3.3659 |
| Correlation vs SPY | 0.4948 |
| Tracking error vs SPY (%) | 20.3401 |
| P/E (trailing) | 13.64 |
| P/B | 2.43 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 12.50 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 332.7999 |
| Close vs MA50 (%) | -3.5727 |
| MA200 | 323.4180 |
| Close vs MA200 (%) | -0.7755 |
| RSI (14, Wilder) | 42.1536 |
| MACD (12,26) | -4.4953 |
| MACD signal (9) | -4.2843 |
| MACD histogram | -0.2109 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 320.9100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.2888 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.3165 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.0506 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 1.5116 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 4.7931 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 23.0325 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.7382 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.4391 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.4552 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3659 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4948 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.3401 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7590 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.4717 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.3191 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.5027 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.6383 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.1536 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2109 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.5727 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.7755 -> Slightly below the moving-average trend level.

## TAILWINDS

### JPMorgan Chase & Co. (JPM) Stock Dips While Market Gains: Key Facts
- Summary: JPMorgan Chase & Co. (JPM) Stock Dips While Market Gains: Key Facts
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPWi02RV9iVUJiMEpGdWVGM3lQRVBQTHhwSmp5dDRGWWdnWEoxckU4REk5UWRCcC1xcDJ3T0Z3dzBJV3p2RHVtcWRvaTNHakp3d29lN3hETzVuVzlmY1hwN1AweE5GMnJEVWxGQVJ4ZWllaDI1Z25UVzdEeDNZU1JDYno2UjNQRGJfRjAzZ0dWbUluV2t3MkhJ?oc=5>

### JPMorgan Chase & Co. (JPM) Outpaces Stock Market Gains: What You Should Know
- Summary: JPMorgan Chase & Co. (JPM) Outpaces Stock Market Gains: What You Should Know
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQa01VV2lJTWEyWm1WRTJGZnA4eUQzQUhrUFRLZ1ZETmQ3NnJ1RFdrTnBzQ1BoZVpSelUyZUNaM0JUblpBUHhvRG9FZ0NxYmNjYThCQjRIby10V09SQURmWFFvNmRqV0k5TUQzR0JqbHdkWHg2R0JHNW5hYVVMWnlnLUtLX1Z4MXltRjFDejRwRWFWeEdMMDhQTUVOYw?oc=5>

### JP Morgan Chase & (JPM): Fact sheet for 2-year callable notes tied to three indices
- Summary: JPM issues 2‑year callable notes linked to three indices, expanding its debt offerings.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOWWg3Ujlnbng1bE03dHVwb2RkM3UzRXhmOU1xNmFRcmVsSEM4eFZQU1RPX0s2ZUlsTWxSdzRZR0lzb3hhWjRoM3JDVjVibldHQXVsajcwQkx0Um5fSzlFLVV6RmZTbVhxRzZfeHYyak1zck9YUVZKTDhUM3lUTE1zRmF2WGlQSElKa3U4?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Is JP Morgan Chase & Company Stock Underperforming the S&P 500?
- Summary: Analysis of JPM stock performance relative to S&P 500.
- Date: 2026-11-28 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPN2hxQk1zbDBGYi1zWnJ4aDlZRmRHdWFURUQ0aC1zTnNrMHljMy1sUktWWFhfa3BCR0xvaDZveUxZVkdDRUNES0dNczg2OXZzNnphb3BIYUdVS2JCeHFqV29IUVdVN2xTZkhBdXdFZDlGdzNiVWNwUS1YMnVmeUZJTk85R0pCTTFaUkppS2UwQUdnaDM0X0JyRUtjOHZTQ0o1THlFR2VUOA?oc=5>

### JPMorgan shareholders can enroll to follow board recommendations and still cast their own votes.
- Summary: Shareholders may follow board recommendations while voting independently.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQV29KTHVJQWdmMFlGdi1hV0x3YnhidmMtRFpPQWh6UldIYmhnQ0lPYi1fXzJQRnU5NjZENlVsN056RTNmU3RYMnA1ZWpibkhnMTVjNG9ETUgzVmpwbUt0M0lKWGRRMzk4elNXdEdsU2IwODljTnhxSWNfd0VkZVZnSDk3dWg0VGlfM2NaUFl5VWhXVXJEeTBSZkJmaGxldXVZaFhPVFhPSQ?oc=5>

### JPMorgan Chase (NYSE:JPM) Stock Dips After Bank Taps Bregje de Best as Next Finance Chief
- Summary: Stock price fell following announcement of new finance chief.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOY21ZYTRaUDN6dG5Edm83am9uQTQxdmdMdlNGR3lsRDczX1JENl9oUlFfVG5lX1V0eWhwRFJPQlNsalVqamlGSHdVVjBwZ3VDbnJHcmZaQWdJM2Y4Wmh0UmVSem9kejlPeDZhWjBpM2xYZldCS1lqX1RnQ1V5c1o5ekJoRXd6SXVocXA5UW8wWF96bGxzM2tPQjF5QlpfS2gzYWJUUHQ4VmlReFdBSm1FMEhkZ1A1MDZvZWpwVG82dlV6UQ?oc=5>

### JPM: SEC Form FWP filed by JP Morgan Chase & Co.
- Summary: JPM filed a Form FWP with the SEC.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPa2J2bFZFQnVoNFdQZWpSWjVUUXRYeEpKbWNpWVBidXlBUUh3d29aQkpqZVIzSVNiQzhWX0RoQ09zNnhaSXc2ZHVWem1ma3phRnBQbHdWbmhaSDM4TjVwaVhRaUpyNmsxd3VtM1F5Y0lJcXlycTJUUmU1TFMxTHl3T1VJWnZSZE4tRE8w?oc=5>

### JP Morgan Chase & (JPM): Auto-callable notes tied to three indices, due December 2029
- Summary: JPM issued auto-callable notes linked to three indices, maturing December 2029.
- Date: 2026-12-03 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPV1pqRG9idHA2MWpuMDBaVFlyZmNZMmJZc2h2bWkwcDM4ZWxRSXBiWUZvZHRzcENwZVBQLTA3Q0pJU2JTU0FJMHZ6UUg2eEpwSUNqeWpaNnJfOEFyVWJoRnRKMExBd2RKMU8wMVVEdVpLckZBSkZhaUxsSUtGSmp2X0xaSnJZLTMtSnZB?oc=5>

### JP Morgan Chase & (JPM): Two-year S&P 500 buffered note offering, up to 24.25% capped return
- Summary: JPM offers a two‑year S&P 500 buffered note with a capped return of up to 24.25%.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQSUZtcDVtLVdmdjRXcVJ2bTVycEprdjJtbkdlUFptS0w4dDdqMzlzREw0WEdnNnlZeEc0a090MlIyd2tPejA4S0dVTi1TWnZvV0tDN1FqUTZlRmlvbkQ0NmEzQ2pCakY1OHg1VWZtbEc1a3k0bGQtMGJNWHk1WU5odEpjNlcxam5zdmVr?oc=5>

## RISKS

### Rep. William Keating Sells JPMorgan Chase & Stake, Selling Up To $50,000 Of JPM
- Summary: Rep. Keating sold up to $50,000 of JPM shares.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQYXF1OUM4YUtpNXVOYy04TDhEaFZMR3U1eV9MRlBoWlBKS2Z6ZndqZU5yZ0Etb0kwMVNKQk5rRURXQldmUjZMZ1BiTTg2cmNfNXBidk1rZzRJbEV4alpkZnBzYTlkTlo5Z1FvVk5QTmtpc1k1UHJZWm1JaEdPM3l5RE8tWEhYZjN1bUozQXpTQjI2WDJwTjloLWNkRzBPZ1B0TEh6SnpwQ3ZvdW5WYnlYUEc2MC1iRXFoUEtYRlFJY0pMQ2JWd2c?oc=5>

### How JPMorgan Chase Would Fare in a Recession, Based on Its 2026 Fed Stress Test
- Summary: Analysis predicts JPM's performance under a recession scenario using 2026 Fed stress test data.
- Date: 2026-12-03 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxQQWVkRjlrN2VaWGlzRGltX3QzMHR6bE5la1FFYTZ4WXZTY0NQLUNaYkgxQTRMckQ0MkhDeFpfelFpWm1uWkhVSThuX0FuNDVpUTlabE9uMkJoQnZCQi1wbFUtbWVsYkVDa3ltNlBabmtJSDhKQUNKZ1hVY1NJYTREY0REdGJDbUltMVZHdF9mR2Q1YklZN05YTDhKS09uSGUzcWR4dDZyZDhmLTE0cWo3YTRjdmc4MkJGWlpOV0VB?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **13.64** | **2.43** | **N/A** | **10.20** | **852,211,662,848.00 USD** | **4.79** |
| BAC | 11.58 | 1.21 | N/A | 3.40 | 327,690,944,512.00 USD | -10.33 |
| C | 11.61 | 1.02 | N/A | 8.00 | 194,685,157,376.00 USD | 12.49 |
| WFC | 11.37 | 1.53 | N/A | 0.40 | 243,329,990,656.00 USD | -7.24 |

Peers fetched as_of: 2026-12-03; JPM reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 24,246,000,000.00 USD; period 2014-07-01/2014-09-30; fiscal year/reporting period 2014/Q3
- Net income (latest available single quarter): 15,305,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/19617/000162828026069523/jpm-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilwFBVV95cUxPWi02RV9iVUJiMEpGdWVGM3lQRVBQTHhwSmp5dDRGWWdnWEoxckU4REk5UWRCcC1xcDJ3T0Z3dzBJV3p2RHVtcWRvaTNHakp3d29lN3hETzVuVzlmY1hwN1AweE5GMnJEVWxGQVJ4ZWllaDI1Z25UVzdEeDNZU1JDYno2UjNQRGJfRjAzZ0dWbUluV2t3MkhJ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQa01VV2lJTWEyWm1WRTJGZnA4eUQzQUhrUFRLZ1ZETmQ3NnJ1RFdrTnBzQ1BoZVpSelUyZUNaM0JUblpBUHhvRG9FZ0NxYmNjYThCQjRIby10V09SQURmWFFvNmRqV0k5TUQzR0JqbHdkWHg2R0JHNW5hYVVMWnlnLUtLX1Z4MXltRjFDejRwRWFWeEdMMDhQTUVOYw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOWWg3Ujlnbng1bE03dHVwb2RkM3UzRXhmOU1xNmFRcmVsSEM4eFZQU1RPX0s2ZUlsTWxSdzRZR0lzb3hhWjRoM3JDVjVibldHQXVsajcwQkx0Um5fSzlFLVV6RmZTbVhxRzZfeHYyak1zck9YUVZKTDhUM3lUTE1zRmF2WGlQSElKa3U4?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPN2hxQk1zbDBGYi1zWnJ4aDlZRmRHdWFURUQ0aC1zTnNrMHljMy1sUktWWFhfa3BCR0xvaDZveUxZVkdDRUNES0dNczg2OXZzNnphb3BIYUdVS2JCeHFqV29IUVdVN2xTZkhBdXdFZDlGdzNiVWNwUS1YMnVmeUZJTk85R0pCTTFaUkppS2UwQUdnaDM0X0JyRUtjOHZTQ0o1THlFR2VUOA?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQV29KTHVJQWdmMFlGdi1hV0x3YnhidmMtRFpPQWh6UldIYmhnQ0lPYi1fXzJQRnU5NjZENlVsN056RTNmU3RYMnA1ZWpibkhnMTVjNG9ETUgzVmpwbUt0M0lKWGRRMzk4elNXdEdsU2IwODljTnhxSWNfd0VkZVZnSDk3dWg0VGlfM2NaUFl5VWhXVXJEeTBSZkJmaGxldXVZaFhPVFhPSQ?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOY21ZYTRaUDN6dG5Edm83am9uQTQxdmdMdlNGR3lsRDczX1JENl9oUlFfVG5lX1V0eWhwRFJPQlNsalVqamlGSHdVVjBwZ3VDbnJHcmZaQWdJM2Y4Wmh0UmVSem9kejlPeDZhWjBpM2xYZldCS1lqX1RnQ1V5c1o5ekJoRXd6SXVocXA5UW8wWF96bGxzM2tPQjF5QlpfS2gzYWJUUHQ4VmlReFdBSm1FMEhkZ1A1MDZvZWpwVG82dlV6UQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPa2J2bFZFQnVoNFdQZWpSWjVUUXRYeEpKbWNpWVBidXlBUUh3d29aQkpqZVIzSVNiQzhWX0RoQ09zNnhaSXc2ZHVWem1ma3phRnBQbHdWbmhaSDM4TjVwaVhRaUpyNmsxd3VtM1F5Y0lJcXlycTJUUmU1TFMxTHl3T1VJWnZSZE4tRE8w?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNUkRtX2xOb1Z1V1VLTnFDWkttQXJva25BOVh3WVJ6RWpUX3ViaTVBZHBScERtN1BQMkJUdlFkd2xlT01VVmRObVowLVIwalRXbnFMTm9nN0U2aVppYno3TFRnY0w5SVFjVTJlbUhBN0RKdlNubWFkOHNlMkgzMkRMeEp3VE9scTl5STh3?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPV1pqRG9idHA2MWpuMDBaVFlyZmNZMmJZc2h2bWkwcDM4ZWxRSXBiWUZvZHRzcENwZVBQLTA3Q0pJU2JTU0FJMHZ6UUg2eEpwSUNqeWpaNnJfOEFyVWJoRnRKMExBd2RKMU8wMVVEdVpLckZBSkZhaUxsSUtGSmp2X0xaSnJZLTMtSnZB?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQSUZtcDVtLVdmdjRXcVJ2bTVycEprdjJtbkdlUFptS0w4dDdqMzlzREw0WEdnNnlZeEc0a090MlIyd2tPejA4S0dVTi1TWnZvV0tDN1FqUTZlRmlvbkQ0NmEzQ2pCakY1OHg1VWZtbEc1a3k0bGQtMGJNWHk1WU5odEpjNlcxam5zdmVr?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQYXF1OUM4YUtpNXVOYy04TDhEaFZMR3U1eV9MRlBoWlBKS2Z6ZndqZU5yZ0Etb0kwMVNKQk5rRURXQldmUjZMZ1BiTTg2cmNfNXBidk1rZzRJbEV4alpkZnBzYTlkTlo5Z1FvVk5QTmtpc1k1UHJZWm1JaEdPM3l5RE8tWEhYZjN1bUozQXpTQjI2WDJwTjloLWNkRzBPZ1B0TEh6SnpwQ3ZvdW5WYnlYUEc2MC1iRXFoUEtYRlFJY0pMQ2JWd2c?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxQQWVkRjlrN2VaWGlzRGltX3QzMHR6bE5la1FFYTZ4WXZTY0NQLUNaYkgxQTRMckQ0MkhDeFpfelFpWm1uWkhVSThuX0FuNDVpUTlabE9uMkJoQnZCQi1wbFUtbWVsYkVDa3ltNlBabmtJSDhKQUNKZ1hVY1NJYTREY0REdGJDbUltMVZHdF9mR2Q1YklZN05YTDhKS09uSGUzcWR4dDZyZDhmLTE0cWo3YTRjdmc4MkJGWlpOV0VB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
