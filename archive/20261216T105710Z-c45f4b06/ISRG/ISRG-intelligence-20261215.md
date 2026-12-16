# ISRG Intelligence Report

- ticker: **ISRG**
- Report as_of: **2026-12-15**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/ISRG/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ISRG/key-statistics/
- AI analysis snapshot as_of: **2026-12-15**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-16T11:06:09.959446+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 19, 'rule': 1, 'ai': 8, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **17** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/ISRG** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 2}
- RSS source audit (metadata only, not article fact-checking): 19 unique headlines; 13 named publishers; 0 exact duplicates; 19 HTTPS source links; largest publisher share 15.79%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 410.3500 |
| Return 1D (%) | 1.9073 |
| Return 1W (%) | -2.1415 |
| Return 1M (%) | -7.4934 |
| Return YTD (%) | -27.5461 |
| Return 1Y (%) | -24.3343 |
| Annualized volatility (%) | 36.3705 |
| Beta vs SPY | 0.8601 |
| Max drawdown (%) | -43.9960 |
| Sharpe (rf=0) | -0.6756 |
| Downside deviation (rf=0, %) | 27.0666 |
| Sortino (rf=0) | -0.9078 |
| Historical VaR 95% (1D, %) | 3.3751 |
| Historical ES 95% (1D, %) | 5.1883 |
| Correlation vs SPY | 0.3650 |
| Tracking error vs SPY (%) | 33.9304 |
| P/E (trailing) | 49.54 |
| P/B | 8.71 |
| EV/EBITDA | 30.28 |
| Revenue growth (%) | 21.70 |
| Forward P/E (estimate) | 32.22 |
| Gross margin (%) | 66.64 |
| Operating margin (%) | 31.70 |
| Return on equity (%) | 17.93 |
| Free cash flow yield (%) | 2.47 |
| MA50 | 430.1196 |
| Close vs MA50 (%) | -4.5963 |
| MA200 | 421.8911 |
| Close vs MA200 (%) | -2.7356 |
| RSI (14, Wilder) | 44.5928 |
| MACD (12,26) | -6.5969 |
| MACD signal (9) | -4.6728 |
| MACD histogram | -1.9241 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ISRG': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 410.3500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.9073 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.1415 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.4934 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -27.5461 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -24.3343 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 36.3705 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 27.0666 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.9078 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3751 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.1883 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3650 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 33.9304 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.8601 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.9960 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.6756 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 32.2217 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 66.6420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.7020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 17.9320 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.4661 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 49.5425 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.5928 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.9241 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -4.5963 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.7356 -> Slightly below the moving-average trend level.

## TAILWINDS

### Morgan Stanley initiated coverage on Intuitive Surgical with a new price target
- Summary: Morgan Stanley launches coverage on ISRG, setting a new price target.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPU1JWOTZ1THduX1lfWURFRE9Yc19Hc3dfRG5xWXJXeEdzZjl6N1pkcmpMRE4zTzFqOGhJdkU3azJfdU5XamY4RVl6cm5BTVJ3aHczNk1sUkVRT3hpTFhDQWNNdzA2Vy1vVW80VWhib01pMDlVRTlTMTJ0dlhSS202b1psZk16SDhpRFRDX0JNNEJWYlFMR05KN3o2bVVGSU5ybXpxclc0OWJlc1FPWEE?oc=5>

### ISRG rises as fresh Wall Street coverage adds to confidence in recent da Vinci growth
- Summary: ISRG shares climb after fresh Wall Street coverage boosts confidence in da Vinci growth.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNTEtGc2FDdEFpXzg2QU1ialBKZUotazZIRVh1NG54d2FiRDVzcVFtVUNBMU8yMENMdmhvdkQ2aTNzbWNUN2h1MFlNTTA3YnJzQ3RpVncxekRtRzEtbk45MVY5WkFYWXhEQzN3LVZoNHF0bmYyUktSSTFBMkt4aWwzUHJkNnJOUld5dEczNTZiWFRuOVE2YjJMT3VURnhDOEZpVEdDbmNKTG5zVl9qU0t2UThBRzlNQVZsVVE?oc=5>

## HEADWINDS

### Intuitive Surgical Inc Stock (ISRG) Moved Down by 3.61% on Dec 9: What Investors Need To Know
- Summary: Intuitive Surgical Inc Stock (ISRG) Moved Down by 3.61% on Dec 9: What Investors Need To Know
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOMFRSaU1UcmJ3ZHBFUEEwYmx2WmNzcEIxWUFiYV82TmxsR2x4cEd0Z3BwZkpYQVZVc0FRN0s3bXhrT1JaTHpfWVZHRVpvbE8tc3hQWDQwTXBlQ1dOR3FiRUotaW8yd01zZzdsUXlESzFfQjNWTkJhbzA1WS1uV1lPU0ZFVmtfVkljU21r?oc=5>

### Will ISRG's Cost Savings Offset Pricing Pressure and Drive Margins?
- Summary: Questioning whether ISRG's cost savings will offset pricing pressure and improve margins.
- Date: 2026-12-14 | Impact: low | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNdUxmLTBnaDdWYS15OGMtcHN3ME1IOFJ6X0ZqZjlFbEJZTXRnNndvQXlsdUJCQng1azRNd3UtOHdMa29PQy12RjhLRW1MTjNkeFBIdWNqOVkwSkVPb3FfSVF1MjcxaUd5VDRrNHZScDdBMl9Eck1JbnFrLUcyNWpRNXpKNWFkV3JIejV5OERTZ0QyZXNNRWJwZU8yRkVRb0xFZG5XYjZ6bTBVaExodFNzdnpIYVlEMkZpX3ZGUnJHZw?oc=5>

### Intuitive Surgical (ISRG) Cuts Instrument Prices, Is The Upside Still Worth The Premium?
- Summary: ISRG cuts instrument prices, potentially impacting upside premium.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxNc1J6MDZfRG5FeEZOQmM5SXh2TnNQTy1nbUVtRl9ZaERHem9NXzFXeUthR1lzeDloclU5MWVUTjF0SVltZGNOTTM5TlNZTWVNYnMyZjU5T21adjZtNTFHUWhDRVBqMnVpR2hTNGtpaTZWdU1EaXdnZ2UyX2c1RVJLYWxFNGZrUG9nWFRSbnYyUnpVNlc5NmR6Q09VTDBNWmRoVXdDU3ZQWjVGMUpYODBNeWNrTnkySjM3cjFUZjlnTmttazkxVml0Z21ZaEhaWTVUOGJsblZB0gHbAUFVX3lxTE1DbEhwbFlCOVJjenZ4RUltOTFKb09teF9UQm5iMFJ6NDhzcklxQVoybVFXQzZyQjZPbXlJWkxEZTNfOTg3Y2tCWDVKakdBaVp5b2dWXzcwMWVPWk9JQXFfUkFsLUowTlEyU25IR0toQ2ZxRE51UTgtZmxaTVlsTkF6clFMWEd6OTJOOTlmMGFhQjlXY2tfNU9hNkc5d2k4eUVBV25HcTR4RVBuUWRaRFdxSW96Zk1FNUFmMkZ6b2R1ZFFWME9GWEFLNFFHeTdKMTQyemN1cGk4U1d2MA?oc=5>

## CATALYSTS

### Intuitive Surgical (ISRG) Faces A Valuation Test After Instrument Price Cuts
- Summary: ISRG cuts instrument prices, prompting valuation scrutiny and potential revenue impact.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPMkI3RzFMbl8tOTgxTGxvUGRsbjgwcTB0bUlhVGZrV1RqRDJ5RmwyY1ZHcVpESTYtOEk5NnFPMUJuZk1tV09lZlpLSGRxTTdOYzYtcWlqQlBuc2hYdnNqZzFBMk11REJWb3d5SHR6MUpIRThiaDZaM3V0N0FEZlY2OFh6SGg3aTUyaGVMWUxlTHItSXJlQjlqWWhxd2lDUzhtRHFmZW4zSQ?oc=5>

### How Investors May Respond To Intuitive Surgical (ISRG) Instrument Price Cuts
- Summary: Investor reactions to ISRG's price cuts could influence stock performance.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOa0hBRTVrU2hCaWljSWhfNTJKSFpybkFNdkcyelZsc2wyQ3BReDZyTHJ2LXdWSzQ1YkdYeFBvbE9NUG9jUWtYMGhkTjhTU05Xd09hSUYyTG9QQlUxVkVQbjdkakd5cGZFZ0tVa1lQUW02ZWVXUlY0N0ZvOFJXaU5DMExuX1dadjJSUHFDMkVTLVVaSXlhVXZfMXRwZW9TLU1oSFIwZG9oTGQ?oc=5>

### Intuitive Surgical's Record Cash Flow Gives It an Innovation Advantage
- Summary: Strong cash flow positions ISRG for future innovation.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQTWFCbWRBRnZhVklhWFFzWDc3MEVPSV93RW5nRnM4WkU4aHlJM19ieXQxVk5OSVJ0NlRtdVctdVZrUGk1SnpBVFBEeERudVg4Vi1uTzFNT0MxXzlMOG9fUlRzTndyS2NOZ2h6VkxFbm9XZld4dTVyUDRWN0lTQjBoZFREbG44UXJ3bnBtRTZB?oc=5>

## RISKS

### What Intuitive Surgical (ISRG)'s Instrument Price Cuts Mean For Shareholders
- Summary: Price reductions may erode margins and shareholder value.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxOR3BGc1Y0d3BaaWd3NlRnZHBzWXBHN1d6cUJmMkdXenJfdTh6ei0yQ29nU2NkTS1GUUFjald3a3F5ODVodU9rbXI0dXJzNkpmOTNiUDAwSjJpZGVuUk1qNnRrMFpwbk91SEFIQnpaNWs1QjJzREV2TDV3MjJlbEc1Sy1DS0VaYmR5bzhmX1Mza3VTY3l1cjlyb3Fra1IwaXY1QUVnYk50enhxYzZCVDRVQjRtczN6WF9qeU9xWmx0YzdZN3NlZkh6WTZuTktoMUUtdHVPUE5R0gHbAUFVX3lxTE9JQWJ4enIxbXdEMGFPWFk0YTRQSS1wTmJqUnAtakJ3YkFPS1N2WTdXdDU4MGFYZVA4VExrMi1RdkFXM1htcElvRVJYMkRnb2tvNWw2OXdwTktvMFNYWk9IRFdMWXJSc0JTMnJDVGJIc3dXOXVpU1lJTTZYcnB3c0dpSXRJbzBvX3ptQUtCdFMzWUI3N1YtLVYyU0JnN3pLX1hHMkRjRFBaOE9KVnNUU3JNc3hDcGFfWnNXSzM3M2VzWFdNNzYxS2ZZYTR1cko1dUoydWJPUGpLNGdCTQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ISRG** | **49.54** | **8.71** | **30.28** | **21.70** | **139,277,975,552.00 USD** | **-24.33** |
| MDT | 23.16 | 2.40 | 13.18 | 4.50 | 115,624,558,592.00 USD | -3.42 |
| SYK | 31.26 | 4.76 | 16.50 | 7.60 | 111,729,000,448.00 USD | -16.35 |
| BSX | 19.26 | 2.58 | 13.96 | 1.40 | 66,168,459,264.00 USD | -51.22 |

Peers fetched as_of: 2026-12-15; ISRG reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-15

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 3,048,700,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 522,800,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1035267/000103526726000071/isrg-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMirgFBVV95cUxPU1JWOTZ1THduX1lfWURFRE9Yc19Hc3dfRG5xWXJXeEdzZjl6N1pkcmpMRE4zTzFqOGhJdkU3azJfdU5XamY4RVl6cm5BTVJ3aHczNk1sUkVRT3hpTFhDQWNNdzA2Vy1vVW80VWhib01pMDlVRTlTMTJ0dlhSS202b1psZk16SDhpRFRDX0JNNEJWYlFMR05KN3o2bVVGSU5ybXpxclc0OWJlc1FPWEE?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNTEtGc2FDdEFpXzg2QU1ialBKZUotazZIRVh1NG54d2FiRDVzcVFtVUNBMU8yMENMdmhvdkQ2aTNzbWNUN2h1MFlNTTA3YnJzQ3RpVncxekRtRzEtbk45MVY5WkFYWXhEQzN3LVZoNHF0bmYyUktSSTFBMkt4aWwzUHJkNnJOUld5dEczNTZiWFRuOVE2YjJMT3VURnhDOEZpVEdDbmNKTG5zVl9qU0t2UThBRzlNQVZsVVE?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOMFRSaU1UcmJ3ZHBFUEEwYmx2WmNzcEIxWUFiYV82TmxsR2x4cEd0Z3BwZkpYQVZVc0FRN0s3bXhrT1JaTHpfWVZHRVpvbE8tc3hQWDQwTXBlQ1dOR3FiRUotaW8yd01zZzdsUXlESzFfQjNWTkJhbzA1WS1uV1lPU0ZFVmtfVkljU21r?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNdUxmLTBnaDdWYS15OGMtcHN3ME1IOFJ6X0ZqZjlFbEJZTXRnNndvQXlsdUJCQng1azRNd3UtOHdMa29PQy12RjhLRW1MTjNkeFBIdWNqOVkwSkVPb3FfSVF1MjcxaUd5VDRrNHZScDdBMl9Eck1JbnFrLUcyNWpRNXpKNWFkV3JIejV5OERTZ0QyZXNNRWJwZU8yRkVRb0xFZG5XYjZ6bTBVaExodFNzdnpIYVlEMkZpX3ZGUnJHZw?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxNc1J6MDZfRG5FeEZOQmM5SXh2TnNQTy1nbUVtRl9ZaERHem9NXzFXeUthR1lzeDloclU5MWVUTjF0SVltZGNOTTM5TlNZTWVNYnMyZjU5T21adjZtNTFHUWhDRVBqMnVpR2hTNGtpaTZWdU1EaXdnZ2UyX2c1RVJLYWxFNGZrUG9nWFRSbnYyUnpVNlc5NmR6Q09VTDBNWmRoVXdDU3ZQWjVGMUpYODBNeWNrTnkySjM3cjFUZjlnTmttazkxVml0Z21ZaEhaWTVUOGJsblZB0gHbAUFVX3lxTE1DbEhwbFlCOVJjenZ4RUltOTFKb09teF9UQm5iMFJ6NDhzcklxQVoybVFXQzZyQjZPbXlJWkxEZTNfOTg3Y2tCWDVKakdBaVp5b2dWXzcwMWVPWk9JQXFfUkFsLUowTlEyU25IR0toQ2ZxRE51UTgtZmxaTVlsTkF6clFMWEd6OTJOOTlmMGFhQjlXY2tfNU9hNkc5d2k4eUVBV25HcTR4RVBuUWRaRFdxSW96Zk1FNUFmMkZ6b2R1ZFFWME9GWEFLNFFHeTdKMTQyemN1cGk4U1d2MA?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPMkI3RzFMbl8tOTgxTGxvUGRsbjgwcTB0bUlhVGZrV1RqRDJ5RmwyY1ZHcVpESTYtOEk5NnFPMUJuZk1tV09lZlpLSGRxTTdOYzYtcWlqQlBuc2hYdnNqZzFBMk11REJWb3d5SHR6MUpIRThiaDZaM3V0N0FEZlY2OFh6SGg3aTUyaGVMWUxlTHItSXJlQjlqWWhxd2lDUzhtRHFmZW4zSQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOa0hBRTVrU2hCaWljSWhfNTJKSFpybkFNdkcyelZsc2wyQ3BReDZyTHJ2LXdWSzQ1YkdYeFBvbE9NUG9jUWtYMGhkTjhTU05Xd09hSUYyTG9QQlUxVkVQbjdkakd5cGZFZ0tVa1lQUW02ZWVXUlY0N0ZvOFJXaU5DMExuX1dadjJSUHFDMkVTLVVaSXlhVXZfMXRwZW9TLU1oSFIwZG9oTGQ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQTWFCbWRBRnZhVklhWFFzWDc3MEVPSV93RW5nRnM4WkU4aHlJM19ieXQxVk5OSVJ0NlRtdVctdVZrUGk1SnpBVFBEeERudVg4Vi1uTzFNT0MxXzlMOG9fUlRzTndyS2NOZ2h6VkxFbm9XZld4dTVyUDRWN0lTQjBoZFREbG44UXJ3bnBtRTZB?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxOR3BGc1Y0d3BaaWd3NlRnZHBzWXBHN1d6cUJmMkdXenJfdTh6ei0yQ29nU2NkTS1GUUFjald3a3F5ODVodU9rbXI0dXJzNkpmOTNiUDAwSjJpZGVuUk1qNnRrMFpwbk91SEFIQnpaNWs1QjJzREV2TDV3MjJlbEc1Sy1DS0VaYmR5bzhmX1Mza3VTY3l1cjlyb3Fra1IwaXY1QUVnYk50enhxYzZCVDRVQjRtczN6WF9qeU9xWmx0YzdZN3NlZkh6WTZuTktoMUUtdHVPUE5R0gHbAUFVX3lxTE9JQWJ4enIxbXdEMGFPWFk0YTRQSS1wTmJqUnAtakJ3YkFPS1N2WTdXdDU4MGFYZVA4VExrMi1RdkFXM1htcElvRVJYMkRnb2tvNWw2OXdwTktvMFNYWk9IRFdMWXJSc0JTMnJDVGJIc3dXOXVpU1lJTTZYcnB3c0dpSXRJbzBvX3ptQUtCdFMzWUI3N1YtLVYyU0JnN3pLX1hHMkRjRFBaOE9KVnNUU3JNc3hDcGFfWnNXSzM3M2VzWFdNNzYxS2ZZYTR1cko1dUoydWJPUGpLNGdCTQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
