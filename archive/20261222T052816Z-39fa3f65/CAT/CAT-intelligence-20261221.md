# CAT Intelligence Report

- ticker: **CAT**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/CAT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CAT/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:31:06.121051+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 10, 'rule': 2, 'ai': 7, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/CAT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'positive_sentiment_in_headwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 10 unique headlines; 6 named publishers; 0 exact duplicates; 10 HTTPS source links; largest publisher share 40.0%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 581.4400 |
| Return 1D (%) | 1.8088 |
| Return 1W (%) | 9.2522 |
| Return 1M (%) | 13.9073 |
| Return YTD (%) | 2.3591 |
| Return 1Y (%) | 1.7640 |
| Annualized volatility (%) | 43.5733 |
| Beta vs SPY | 1.7708 |
| Max drawdown (%) | -51.8628 |
| Sharpe (rf=0) | 0.2332 |
| Downside deviation (rf=0, %) | 30.8869 |
| Sortino (rf=0) | 0.3289 |
| Historical VaR 95% (1D, %) | 4.4629 |
| Historical ES 95% (1D, %) | 6.1296 |
| Correlation vs SPY | 0.6442 |
| Tracking error vs SPY (%) | 35.4956 |
| P/E (trailing) | N/A |
| P/B | N/A |
| EV/EBITDA | N/A |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | N/A |
| Operating margin (%) | N/A |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | N/A |
| MA50 | 612.6923 |
| Close vs MA50 (%) | -5.1008 |
| MA200 | 782.9520 |
| Close vs MA200 (%) | -25.7375 |
| RSI (14, Wilder) | 51.7695 |
| MACD (12,26) | -13.4084 |
| MACD signal (9) | -20.3092 |
| MACD histogram | 6.9008 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CAT': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 581.4400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.8088 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 9.2522 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 13.9073 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 2.3591 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 1.7640 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.5733 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 30.8869 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3289 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4629 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.1296 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6442 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 35.4956 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.7708 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.8628 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2332 -> Modest risk-adjusted return.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.7695 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 6.9008 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -5.1008 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -25.7375 -> Clearly below the moving-average trend level.

## TAILWINDS

### Caterpillar Inc (CAT) Stock Up 3.0% but GF Value Says Overvalued -- GF Score: 94/100
- Summary: Caterpillar Inc (CAT) Stock Up 3.0% but GF Value Says Overvalued -- GF Score: 94/100
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQNXB1WmxZVTFsVHoteHFaSjUzbzcxdEx3ZGJKNG1CNGVtLVloYkxzYTJmNkdlZExIdS1ES3VnYllXOHJrX0JzckFXakQ3U0RDMlpHc3VZZlVlN3ZsTmJTdHBpRERJZ1BWMVRDOS1JSmUxY0NYbGFPdkZ6T1c5bllCaVk5Z3RJNEpZNEV5NXlyc2R3MzRFaEpUV01NYlRsWTExajY0WUhibW5kUVFTYWp2a281VnA?oc=5>

### Caterpillar (CAT) Stock Still Looks Cheap Following Its 190% Run
- Summary: Stock appears undervalued after a strong run, suggesting potential upside.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOeTRuQlM3V0lPTmlDbTlNTUFSVGNpUVA0QWFORHowRjR2VjRHS1ZXblZSSmpPMXY3b0hQWkVZWHFhM2J2OUxkRk5XVUdQeGVyak9pR3Rxcnp4UGw4WnNSb1pEM1dpejNIbnNvOG9HeTBBbmdHc3hub3hjQnFMelhSQ2J2N3g4b2F4SjBGTEJLWHFIUjNSMXRaZHBwUVNEdm8?oc=5>

### Why Is Caterpillar (CAT) Stock Up Today? Barclays Upgrade to Overweight
- Summary: Barclays raises Caterpillar to overweight, boosting investor sentiment.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOTG8wU29DSU1pQThWR2pIRnZRSS1pa1pTRHlySjBVa0oxNkZmVUFVR1Bra29kcG85WEk4cVpZTmJNaGN2SXJ2RTN6TEZpcHRJMGlZMW5fSDVfMkF1SHlGbXlXdEFYM2xtRExvRUYxVWc0S2NLRngtR0xzZXRmdnBVSjc4Q0ppODRsWU5fOEFrZl8taFR3dEttdHZFV1dmVjZHblFJemRBMjMwZjg?oc=5>

### CAT Stock Gets Barclays Upgrade: Analyst Says ‘Lagging’ ISM, Price Cost Relief Will Carry 2027 Earnings
- Summary: Barclays upgrades CAT, citing ISM lag and cost relief, projecting 2027 earnings boost.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxNMkNRN2JtNWxMY3I4S0ZpLVVwS29hSjZzNWtPX3NLc0l2bVF4TmxKR0Y5MFRiOUJ3bnZjYnRjSlFYd1BiRkw0S1V1bnVWSFp5RDNZeU5IWVo5ZHBuUm91LTZ6UFJ4bFU0bWlKcGlMRlFWSm84eUZQMEpWSktCS2NrTUhtS2pmREpWSks2M2RHeVduUHljZXlscVM1cVV3OE9xZGRXWUF2cUZPTjl3dWtOV19UOG1uN3B4RUdQWkNpTVNrd0VKTm8xajNiWEhDb1NZcEZ5c1NHQ1czemxTOG1QTS1wQTlxR2JfV3BrM2pKQnFYdw?oc=5>

## HEADWINDS

### CAT Stock Alert: Barclays Says Caterpillar’s 28% Selloff Is a Massive Buying Opportunity
- Summary: CAT Stock Alert: Barclays Says Caterpillar’s 28% Selloff Is a Massive Buying Opportunity
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPYWxXZ1ZIXzhNRE1TN3l1VGZIRV9aUmF0UDl1cEQzNV9DMHFfelMxSVBlbU42cHVCTTVYQmpPZTRkQV94NEFkazFmblhfTTNUNVB4bEEwZ25sZmR1S3VIS2s0NXA5S2RrYmc5T1RHMm9Ubi1YRTVsaWJXdG1GVVRzZS0tMmoxSVpIbjhzTEtsQk5RNHg2eDl4ZmNB?oc=5>

### Is CAT Stock’s Drop A Bargain Or A Warning?
- Summary: Recent price decline raises concerns about potential downside risk.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNWkhZWW12RmNWMEwxbmxXOWNmVzRaTEFFS3FKZ2VGTmM5Ni1qYmdzMGp2LWdsQmg1cTJKSWl0d2NQSHo2NmtKMG50WjJFUzV3VXYzMlBxZ1B5OTFqaUMzRHJyZ3pQRGJaa0FWNlFhZDJmX3l0Z3NPVEhrOHlROTRfMVlUbl80YnVuSHpkOXlOSXpmeXBBcTlRMnRJWG1LdFMwalY5cQ?oc=5>

### Why Is Caterpillar Stock Climbing Today?
- Summary: CAT shares are rising today, prompting questions about the drivers behind the upward momentum.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQb2twVG4yMU1ybloyUlk0NExmamZjcmZ4NkhCb05aVmh4MkhnUDBMenp4Z01LS1BGeUN2ODZDTUpRSXA4dDYxSFd3ZUt0YU4tck1FWWJtNEFQU1BMV2dTZHpRcmJha19LN2d0Zl9jVjY4U2hQTEZGSkEtNHA2MDhKZGVtdHZxY0xWZzhQenNITVlXUXlodFlyYUZtNHNoR19mWUI0?oc=5>

## CATALYSTS

### Caterpillar's 35% Drop Over 3 Months: Why One Wall Street Pro Predicts 67% Gains From Here
- Summary: Analyst forecasts significant upside after recent decline.
- Date: 2026-12-14 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxPMk5HNlJ2dElYRVlyNlhvVGVmb1A5TXFUUVdBaUtQMUs0ZThxU3phcXZiNnRCQjkxZ25zRzAzcGpZVHZjNXNwdVJFYWtYWG44Vy1ONGZTSEExWkEzQlM2OFN2TW1IcUE0aHQxT05HU0JIMFVTazJOcDJKQm5rbFI3WU5lMWpURWNkX0hKMVdHTExQRnlxT2xtOVdPb2haYmlZbUp1RnBCa0E2NXpLWmE2ckdIVkFzakY0OGJKcEFELWxubjFESmRBb1Z3?oc=5>

### Is CAT Stock's Drop A Bargain Or A Warning?
- Summary: Investors debate whether the recent decline in CAT shares signals a buying opportunity or a warning of underlying issues.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPTHZtWURwVU9nMGt1SHpXVnl0OGw0bW52VUNuczN0ejM4ZEk4RG1haTRtVmE5Wm5vZUJaMTNHbEpIOXJoeDA4d3dQdEd6ZUZpT3lVNGZjQ0pKWGVHUDNfZkl1OGNoSndNN0FPNk9nQzdVNEtHaGlHSE51ZnV1eFlRcXdscFdBU01VYWpncXAtX01Ub1FvdVdjenZyMEM?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CAT** | **N/A** | **N/A** | **N/A** | **N/A** | **N/A unknown currency** | **1.76** |
| DE | N/A | N/A | N/A | N/A | N/A unknown currency | 34.77 |
| CNH | N/A | N/A | N/A | N/A | N/A unknown currency | 23.66 |
| CMI | N/A | N/A | N/A | N/A | N/A unknown currency | -11.79 |

Peers fetched as_of: 2026-12-21; CAT reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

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
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOTG8wU29DSU1pQThWR2pIRnZRSS1pa1pTRHlySjBVa0oxNkZmVUFVR1Bra29kcG85WEk4cVpZTmJNaGN2SXJ2RTN6TEZpcHRJMGlZMW5fSDVfMkF1SHlGbXlXdEFYM2xtRExvRUYxVWc0S2NLRngtR0xzZXRmdnBVSjc4Q0ppODRsWU5fOEFrZl8taFR3dEttdHZFV1dmVjZHblFJemRBMjMwZjg?oc=5
- https://news.google.com/rss/articles/CBMi8gFBVV95cUxNMkNRN2JtNWxMY3I4S0ZpLVVwS29hSjZzNWtPX3NLc0l2bVF4TmxKR0Y5MFRiOUJ3bnZjYnRjSlFYd1BiRkw0S1V1bnVWSFp5RDNZeU5IWVo5ZHBuUm91LTZ6UFJ4bFU0bWlKcGlMRlFWSm84eUZQMEpWSktCS2NrTUhtS2pmREpWSks2M2RHeVduUHljZXlscVM1cVV3OE9xZGRXWUF2cUZPTjl3dWtOV19UOG1uN3B4RUdQWkNpTVNrd0VKTm8xajNiWEhDb1NZcEZ5c1NHQ1czemxTOG1QTS1wQTlxR2JfV3BrM2pKQnFYdw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPYWxXZ1ZIXzhNRE1TN3l1VGZIRV9aUmF0UDl1cEQzNV9DMHFfelMxSVBlbU42cHVCTTVYQmpPZTRkQV94NEFkazFmblhfTTNUNVB4bEEwZ25sZmR1S3VIS2s0NXA5S2RrYmc5T1RHMm9Ubi1YRTVsaWJXdG1GVVRzZS0tMmoxSVpIbjhzTEtsQk5RNHg2eDl4ZmNB?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNWkhZWW12RmNWMEwxbmxXOWNmVzRaTEFFS3FKZ2VGTmM5Ni1qYmdzMGp2LWdsQmg1cTJKSWl0d2NQSHo2NmtKMG50WjJFUzV3VXYzMlBxZ1B5OTFqaUMzRHJyZ3pQRGJaa0FWNlFhZDJmX3l0Z3NPVEhrOHlROTRfMVlUbl80YnVuSHpkOXlOSXpmeXBBcTlRMnRJWG1LdFMwalY5cQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQb2twVG4yMU1ybloyUlk0NExmamZjcmZ4NkhCb05aVmh4MkhnUDBMenp4Z01LS1BGeUN2ODZDTUpRSXA4dDYxSFd3ZUt0YU4tck1FWWJtNEFQU1BMV2dTZHpRcmJha19LN2d0Zl9jVjY4U2hQTEZGSkEtNHA2MDhKZGVtdHZxY0xWZzhQenNITVlXUXlodFlyYUZtNHNoR19mWUI0?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPMk5HNlJ2dElYRVlyNlhvVGVmb1A5TXFUUVdBaUtQMUs0ZThxU3phcXZiNnRCQjkxZ25zRzAzcGpZVHZjNXNwdVJFYWtYWG44Vy1ONGZTSEExWkEzQlM2OFN2TW1IcUE0aHQxT05HU0JIMFVTazJOcDJKQm5rbFI3WU5lMWpURWNkX0hKMVdHTExQRnlxT2xtOVdPb2haYmlZbUp1RnBCa0E2NXpLWmE2ckdIVkFzakY0OGJKcEFELWxubjFESmRBb1Z3?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPTHZtWURwVU9nMGt1SHpXVnl0OGw0bW52VUNuczN0ejM4ZEk4RG1haTRtVmE5Wm5vZUJaMTNHbEpIOXJoeDA4d3dQdEd6ZUZpT3lVNGZjQ0pKWGVHUDNfZkl1OGNoSndNN0FPNk9nQzdVNEtHaGlHSE51ZnV1eFlRcXdscFdBU01VYWpncXAtX01Ub1FvdVdjenZyMEM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
