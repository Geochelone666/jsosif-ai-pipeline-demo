# GOOGL Intelligence Report

- ticker: **GOOGL**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/GOOGL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GOOGL/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T04:56:28.349895+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 3, 'ai': 12, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/GOOGL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 15 named publishers; 0 exact duplicates; 22 HTTPS source links; largest publisher share 13.64%; oldest publication 2026-12-26

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 282.0500 |
| Return 1D (%) | -1.2257 |
| Return 1W (%) | -2.5465 |
| Return 1M (%) | -4.3679 |
| Return YTD (%) | -9.6432 |
| Return 1Y (%) | -9.8880 |
| Annualized volatility (%) | 34.9958 |
| Beta vs SPY | 1.2580 |
| Max drawdown (%) | -34.6534 |
| Sharpe (rf=0) | -0.1237 |
| Downside deviation (rf=0, %) | 24.5580 |
| Sortino (rf=0) | -0.1762 |
| Historical VaR 95% (1D, %) | 3.2946 |
| Historical ES 95% (1D, %) | 4.8678 |
| Correlation vs SPY | 0.5709 |
| Tracking error vs SPY (%) | 29.0233 |
| P/E (trailing) | 14.73 |
| P/B | 5.26 |
| EV/EBITDA | 18.17 |
| Revenue growth (%) | 24.70 |
| Forward P/E (estimate) | 18.24 |
| Gross margin (%) | 60.86 |
| Operating margin (%) | 33.32 |
| Return on equity (%) | 44.29 |
| Free cash flow yield (%) | -0.03 |
| MA50 | 288.9497 |
| Close vs MA50 (%) | -2.3879 |
| MA200 | 333.1987 |
| Close vs MA200 (%) | -15.3508 |
| RSI (14, Wilder) | 47.3609 |
| MACD (12,26) | -0.6890 |
| MACD signal (9) | -2.4854 |
| MACD histogram | 1.7964 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GOOGL': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 282.0500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.2257 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.5465 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.3679 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -9.6432 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -9.8880 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.9958 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 24.5580 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1762 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2946 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.8678 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5709 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.0233 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2580 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.6534 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1237 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.2363 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 60.8570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.3210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 44.2860 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -0.0335 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 14.7285 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.3609 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.7964 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.3879 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -15.3508 -> Clearly below the moving-average trend level.

## TAILWINDS

### Alphabet (GOOGL) CFO Ashkenazi exercised or converted 10,163 Class C Google Stock Units
- Summary: CFO exercised stock units, indicating confidence in company value.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxQSTNLSlZTRGxNYnl5OGI2LUlUYU1pZmVpQ01kM0RWOTBUYnlvaWg5Qnc1cXdoSElEZ1JHREJDZkdlX3lxTjdQV0hmeF9pM3RORndfSkdPRFhWY2VnZjVJSVp0OGVjTU9WRWR1QUgzMmJPOVU4QXZiQVZwY3RzaXZQNjJ2NVI3eHU5SmN6eVdCTERaTmcyYVBRRWhfYm96a1R5N0J1NzZHeFlTS1UtNG1LMkN1cnJIalI4LVg3VQ?oc=5>

### Alphabet (GOOGL) executive Porat exercised or converted 10,640 Class C Google Stock Units
- Summary: Executive exercised stock units, reflecting confidence in Alphabet's prospects.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQRmh6djk3Sk5JNk1sT0JEQkgybUJpUlhia0ZQcGZ5M3RldnBXTnExZ3k1dGNVM0c1TnYyVlJGd2NYc3VlekVrcVRhZ255M2hwalRRdzkzV01KbjRfamZOaEEwbW02Ukc1M3c2VkRGTW5aNG16YXFwT1RsUGd2R1gxQU5tNWxOYlJXckdwd2tBazh2YkZPd3h0U1BRR1BORnQ1UEpUdHdwYlRrdEh3cTZoLWhn?oc=5>

## HEADWINDS

### Google Stock Falls 1.6% After Alphabet Discloses Gemini 4 Code Theft in an 8-K
- Summary: Google Stock Falls 1.6% After Alphabet Discloses Gemini 4 Code Theft in an 8-K
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMie0FVX3lxTE1taVBvSXA2VDBoTzBpcmdBSVVOSUx3SXlmSEhJUU92VWdGRjBybW0tMllsRzVNLTdNdUF5TDFBbGVBVmpFMjIwanhXc2o5eHc3ZTU1UXBNX1g2VlNWdWVJMURBWFBwLU80YmtwTm5HT0lnVGQ0ZmhWdjFHcw?oc=5>

### Alphabet (NASDAQ:GOOGL) Stock Edges Lower Today After Disclosing Cyber Intrusion at a Gemini Test Environment
- Summary: Alphabet (NASDAQ:GOOGL) Stock Edges Lower Today After Disclosing Cyber Intrusion at a Gemini Test Environment
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxOLXhaUC1vbWh2NzI3SktZRG9McXJZaXVlM0NGUTktRy1Nb0VFUjJ6bW1fd28tSG80X0c2aDdYWGdEU3ZfQl82VnRGTHFodkloTVJfaE9mUWk0bmtIRnFHdnhZOEh4eHdSWmJmcU11UzZCYldmS04xS2Z0QlItU1UtM1hUcElTdnJRUVQ5RmoxRjBmZ3VGOEstM29sNEtmYlROWG9OZ196azRRLTdzclk4OWNvYjhvaHQyRDliRnhLb1pGd1NzcS1mbHc1QXNTYTVXSGRNS05xVHlXdw?oc=5>

### Alphabet Stock Slips After Cybersecurity Incident: What to Know
- Summary: Alphabet Stock Slips After Cybersecurity Incident: What to Know
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxOVTZTMWNSazA1dk9uYi1CSGMxMWdnakJteUFRek16cEY0NFp5WFZvaHJkZ3FlZnRoUk5GanZxRlV1Q3N6MkZzTFV6YlNsN1dhQ1lRS2J5UUZfX2w2VHFvaVVIRHd3VENyckRubFQwOGFYVWwwdW1PSUh3TE5pNWExMmZGNnpQYWl5VTFUd1NtTHlQNGhDaFVuUmp0RHFiY0ZkZTNFRnU5bDRCVUF4YTNHUGIxNXJKcm9SNVNaUXBNamQ?oc=5>

### Alphabet (GOOGL) Registers a Bigger Fall Than the Market: Important Facts to Note
- Summary: Alphabet’s share price fell more than the market, indicating a short‑term downside risk for investors.
- Date: 2026-12-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOWnR1QTNuQzNrY1ZyN2V4RFh1YmZyeW5JZHBIQ3l5SGdjcDVaLV9sLUplQ1RGTGNfdUpWdUZfS0hXVElBV2pjM2lEMGIyMkl3RDdoUUlkQk9VdUxhT0pZWGtONGFldGlwUExpZE1RaE9fbE1FMlNadE11TGtmZGpOek83ZmpTLU56QWRDcTdQaDVNc1h5enFFMzk5aGVycGJucU1B?oc=5>

### Alphabet: The December Rally Does Not Fix The Per-Share Math (Downgrade To Hold)
- Summary: Analyst downgrade to hold signals weaker outlook for Alphabet.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNSXpIUzJKd3AybTlZSHE3WDlfX19ORXViX3dkdkFnV2RJVkpxdE5Pbm9Xa1Y2QUN6UHpCUGYwdWw0eXctRks3UktVSDh6b1BmaHlsSEdSamQxWXBhTXpsbVJoZll2d1JtY1dJR1d1aVFDSy1ENFhaNUlFd3hxdjBRN0xIa0RMczNKTWpLMnJGMThEbjM0YnBJUk1WOTVsVWpJNUlkM0tIYW5lek1Nek5oellFbGpkUDk2T2c?oc=5>

### GOOGL: Alphabet Stock Sheds 1.6% After Hacker Steals Gemini AI Code
- Summary: Security breach caused stock decline, raising concerns about data protection.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxOSmpDNjN3TFJrUmJfVmpiVUtTWVRFWU1IT2NpUmJxNDI1TzZsUHh0WFBHeWpSei0zVnRlOTl4WkpVWUR1WEg3QzhnQ0w0aVk2dk5QeEZpUkotTUhhc1FuS290b0ZKejJfTVRhWk9qOUkzcW1SeUtVZ3plZ09ncWVPUmZTRmVsVzhEbV9RMjJEd3gwSl9UejhGZ0Z6SHhBWUNRUl8wcWs2RkdJVW45VW9nNjFaZ2hjWVVlOXozT1hTMXp1cVlQeGc?oc=5>

## CATALYSTS

### Alphabet Stock Is Headed for a Losing Year. History Says What Happens to "Magnificent Seven" Stocks After One.
- Summary: Predicting Alphabet may lose in upcoming year based on past patterns.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxOZVhCa1AyRF9rYUJoRTUzTDdHWWxhWVROMjFZWWRMT1N0VDZuRndnZk9HOE8wOUdlMlFHbkZmZGxOcDBtVmgwdDZQeUNTRE5hbE8zcmtVWVZWWE5USHkxRlVZOGR4alNiTnNPTGRUTjlwM0dCejNMN3U2RWs3ZWtUUndSQXUweXRyLTBYZW9JOXlxZUJraF95emVFUmZCSEY4NThsLWp6cGptdV82d3NZR1ZfQ3BUcG1uRmVSejBISlNaMDhCMkpMdXZBaE4xRmRSWTlkTXRGNTJCOTFFc1B4SkYxbw?oc=5>

### Alphabet (GOOGL) Down 0.9% but Still Overvalued
- Summary: Alphabet shares fell 0.9%, yet remain overvalued per analysts.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPSHJ3UWJkYXpSelhhR0tjUzRKR3lUUVl3U1Y3Q01MZF9aRldXYW5ablNXUWNhYVZCVVd3anFLQmlOOUJ1Ykd3a3I5ZUY3SFc5RDhYQW9VcXBadGszc25SLUlIZmNoM2lYUjhjRTlYdUx1a2xmYTI0VWJDMEx4d0VmYUU4azJSWHZIaGc?oc=5>

## RISKS

### Google Says Attacker Stole Code From Two Gemini AI Models In Christmas Cyberattack
- Summary: A cyberattack compromised code from two Gemini AI models, posing a significant security risk.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxNSVhOcVVxSlBndTFCSjBCSE01bjNMTzJ4MDNMdDdxcUpRR0pxcFpiWl9KRGdlcDlzaDREYzNrZFJHaENLQTdIa2I5MlpMeE90RmN1NW1ZUms4U2dnVWV3WGdoT2N6OF90N3NGUS1JZDktdVJXUWNaVnI4RXR6WVhuU1BFaEZoMmIxbjFYMDgyQQ?oc=5>

### Alphabet Could End 2026 in Red. Here’s What GOOGL Stock Investors Can Expect in 2027.
- Summary: Projected net losses for 2026 suggest a negative outlook for Alphabet’s 2027 performance.
- Date: 2026-12-27 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE9WVlc1UWNvZ3hUTEsyYW5PeHhYX2Zvd09nV19YcDJtaTF1d25fSHRINC15NEZmWXRyNEdyeU4tUmF4VDR3a3ZmU1JwSVhjQnFHV0ZRRHZFMG0?oc=5>

### Alphabet (GOOGL) CDS Costs Hit Record Highs
- Summary: Record high CDS costs indicate increased credit risk perception.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNMlZJVU84M1dmTTNaaUJBWUwyNFlobUhXN09oVGt5RU1rc0J5TDZleDlkY0NkZ01jd19ZbHp0WG1PaUloSi1fMi1KV0hObmFzV1N6ekt6UURlU1dXOXN4WVY2M25MOXdwTE16SlM3V1BzQUhYZW91d1NQenA5UEQxVmNlQ05SMHp1UWRjWUhHdlpjQ3Q3Q0ZCaA?oc=5>

### GOOGL Stock Alert: What to Know After a Hacker Stole Code from Gemini AI Models
- Summary: Security breach involving Gemini AI code theft.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNaGR4NGFNU18xcmh3WTRVVnlSRU5DLUJxaHlJNDlOSXk0NFpNM3B6eTRMNDRKd2lyVTR5YmFIaktyQmF5M0o2NmRxd1RxUFdjR3ZEZ0xQcEs1a3B5SHRHamhYQVN0S1JfZmxqTHZRSURncVlLTWdsbzdOb2dCaFV5cnUybDBGdWFGaGdCdDNjZ3pJTWp4TWNQTDJHZFBzTDNsMDhtMVJUS1ZlRjJDcl81YjU1N1E0U29uZzVHWVRoVQ?oc=5>

### Can Alphabet's Free Cash Flow Stay Healthy as AI Capex Climbs?
- Summary: Questioning Alphabet's cash flow amid rising AI capital expenditures.
- Date: 2026-12-29 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNWE1SRDJfb2xTRzhwQzNqenhpXzFzSVFIOVlub1hxX2ZMMmltelpDUTZ5NDZhV2t3RC1VekhiNkJjR2pFZ3ViMjNVeTR1ZzFNUUd0YzhUU3dkOXRVTjdoT0plU3ppTjI2YUxEeVdqWUxsSDJuRHo2bGxKNm1PX3B4QW1hNDg2REkwTTlTMmxDanIzQnAyUmJ5Vld5UFZ2dm1mUi16SHlSWGl2U04tRUMzRFh3NWJqd2tP?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GOOGL** | **14.73** | **5.26** | **18.17** | **24.70** | **3,467,522,342,912.00 USD** | **-9.89** |
| META | 24.06 | 6.62 | 15.79 | 26.10 | 1,802,635,706,368.00 USD | 6.25 |
| MSFT | 24.12 | 7.30 | 17.02 | 18.80 | 3,432,164,360,192.00 USD | -4.41 |
| AMZN | 21.98 | 4.79 | 17.04 | 12.10 | 2,939,443,478,528.00 USD | 16.91 |

Peers fetched as_of: 2026-12-30; GOOGL reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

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
- Filing date: 2026-10-29
- Revenue (latest available single quarter): 127,577,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 26,468,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1652044/000165204426000084/goog-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMivAFBVV95cUxQSTNLSlZTRGxNYnl5OGI2LUlUYU1pZmVpQ01kM0RWOTBUYnlvaWg5Qnc1cXdoSElEZ1JHREJDZkdlX3lxTjdQV0hmeF9pM3RORndfSkdPRFhWY2VnZjVJSVp0OGVjTU9WRWR1QUgzMmJPOVU4QXZiQVZwY3RzaXZQNjJ2NVI3eHU5SmN6eVdCTERaTmcyYVBRRWhfYm96a1R5N0J1NzZHeFlTS1UtNG1LMkN1cnJIalI4LVg3VQ?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQRmh6djk3Sk5JNk1sT0JEQkgybUJpUlhia0ZQcGZ5M3RldnBXTnExZ3k1dGNVM0c1TnYyVlJGd2NYc3VlekVrcVRhZ255M2hwalRRdzkzV01KbjRfamZOaEEwbW02Ukc1M3c2VkRGTW5aNG16YXFwT1RsUGd2R1gxQU5tNWxOYlJXckdwd2tBazh2YkZPd3h0U1BRR1BORnQ1UEpUdHdwYlRrdEh3cTZoLWhn?oc=5
- https://news.google.com/rss/articles/CBMie0FVX3lxTE1taVBvSXA2VDBoTzBpcmdBSVVOSUx3SXlmSEhJUU92VWdGRjBybW0tMllsRzVNLTdNdUF5TDFBbGVBVmpFMjIwanhXc2o5eHc3ZTU1UXBNX1g2VlNWdWVJMURBWFBwLU80YmtwTm5HT0lnVGQ0ZmhWdjFHcw?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxOLXhaUC1vbWh2NzI3SktZRG9McXJZaXVlM0NGUTktRy1Nb0VFUjJ6bW1fd28tSG80X0c2aDdYWGdEU3ZfQl82VnRGTHFodkloTVJfaE9mUWk0bmtIRnFHdnhZOEh4eHdSWmJmcU11UzZCYldmS04xS2Z0QlItU1UtM1hUcElTdnJRUVQ5RmoxRjBmZ3VGOEstM29sNEtmYlROWG9OZ196azRRLTdzclk4OWNvYjhvaHQyRDliRnhLb1pGd1NzcS1mbHc1QXNTYTVXSGRNS05xVHlXdw?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxOVTZTMWNSazA1dk9uYi1CSGMxMWdnakJteUFRek16cEY0NFp5WFZvaHJkZ3FlZnRoUk5GanZxRlV1Q3N6MkZzTFV6YlNsN1dhQ1lRS2J5UUZfX2w2VHFvaVVIRHd3VENyckRubFQwOGFYVWwwdW1PSUh3TE5pNWExMmZGNnpQYWl5VTFUd1NtTHlQNGhDaFVuUmp0RHFiY0ZkZTNFRnU5bDRCVUF4YTNHUGIxNXJKcm9SNVNaUXBNamQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOWnR1QTNuQzNrY1ZyN2V4RFh1YmZyeW5JZHBIQ3l5SGdjcDVaLV9sLUplQ1RGTGNfdUpWdUZfS0hXVElBV2pjM2lEMGIyMkl3RDdoUUlkQk9VdUxhT0pZWGtONGFldGlwUExpZE1RaE9fbE1FMlNadE11TGtmZGpOek83ZmpTLU56QWRDcTdQaDVNc1h5enFFMzk5aGVycGJucU1B?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNSXpIUzJKd3AybTlZSHE3WDlfX19ORXViX3dkdkFnV2RJVkpxdE5Pbm9Xa1Y2QUN6UHpCUGYwdWw0eXctRks3UktVSDh6b1BmaHlsSEdSamQxWXBhTXpsbVJoZll2d1JtY1dJR1d1aVFDSy1ENFhaNUlFd3hxdjBRN0xIa0RMczNKTWpLMnJGMThEbjM0YnBJUk1WOTVsVWpJNUlkM0tIYW5lek1Nek5oellFbGpkUDk2T2c?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxOSmpDNjN3TFJrUmJfVmpiVUtTWVRFWU1IT2NpUmJxNDI1TzZsUHh0WFBHeWpSei0zVnRlOTl4WkpVWUR1WEg3QzhnQ0w0aVk2dk5QeEZpUkotTUhhc1FuS290b0ZKejJfTVRhWk9qOUkzcW1SeUtVZ3plZ09ncWVPUmZTRmVsVzhEbV9RMjJEd3gwSl9UejhGZ0Z6SHhBWUNRUl8wcWs2RkdJVW45VW9nNjFaZ2hjWVVlOXozT1hTMXp1cVlQeGc?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxOZVhCa1AyRF9rYUJoRTUzTDdHWWxhWVROMjFZWWRMT1N0VDZuRndnZk9HOE8wOUdlMlFHbkZmZGxOcDBtVmgwdDZQeUNTRE5hbE8zcmtVWVZWWE5USHkxRlVZOGR4alNiTnNPTGRUTjlwM0dCejNMN3U2RWs3ZWtUUndSQXUweXRyLTBYZW9JOXlxZUJraF95emVFUmZCSEY4NThsLWp6cGptdV82d3NZR1ZfQ3BUcG1uRmVSejBISlNaMDhCMkpMdXZBaE4xRmRSWTlkTXRGNTJCOTFFc1B4SkYxbw?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPSHJ3UWJkYXpSelhhR0tjUzRKR3lUUVl3U1Y3Q01MZF9aRldXYW5ablNXUWNhYVZCVVd3anFLQmlOOUJ1Ykd3a3I5ZUY3SFc5RDhYQW9VcXBadGszc25SLUlIZmNoM2lYUjhjRTlYdUx1a2xmYTI0VWJDMEx4d0VmYUU4azJSWHZIaGc?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxNSVhOcVVxSlBndTFCSjBCSE01bjNMTzJ4MDNMdDdxcUpRR0pxcFpiWl9KRGdlcDlzaDREYzNrZFJHaENLQTdIa2I5MlpMeE90RmN1NW1ZUms4U2dnVWV3WGdoT2N6OF90N3NGUS1JZDktdVJXUWNaVnI4RXR6WVhuU1BFaEZoMmIxbjFYMDgyQQ?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE9WVlc1UWNvZ3hUTEsyYW5PeHhYX2Zvd09nV19YcDJtaTF1d25fSHRINC15NEZmWXRyNEdyeU4tUmF4VDR3a3ZmU1JwSVhjQnFHV0ZRRHZFMG0?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNMlZJVU84M1dmTTNaaUJBWUwyNFlobUhXN09oVGt5RU1rc0J5TDZleDlkY0NkZ01jd19ZbHp0WG1PaUloSi1fMi1KV0hObmFzV1N6ekt6UURlU1dXOXN4WVY2M25MOXdwTE16SlM3V1BzQUhYZW91d1NQenA5UEQxVmNlQ05SMHp1UWRjWUhHdlpjQ3Q3Q0ZCaA?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNaGR4NGFNU18xcmh3WTRVVnlSRU5DLUJxaHlJNDlOSXk0NFpNM3B6eTRMNDRKd2lyVTR5YmFIaktyQmF5M0o2NmRxd1RxUFdjR3ZEZ0xQcEs1a3B5SHRHamhYQVN0S1JfZmxqTHZRSURncVlLTWdsbzdOb2dCaFV5cnUybDBGdWFGaGdCdDNjZ3pJTWp4TWNQTDJHZFBzTDNsMDhtMVJUS1ZlRjJDcl81YjU1N1E0U29uZzVHWVRoVQ?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNWE1SRDJfb2xTRzhwQzNqenhpXzFzSVFIOVlub1hxX2ZMMmltelpDUTZ5NDZhV2t3RC1VekhiNkJjR2pFZ3ViMjNVeTR1ZzFNUUd0YzhUU3dkOXRVTjdoT0plU3ppTjI2YUxEeVdqWUxsSDJuRHo2bGxKNm1PX3B4QW1hNDg2REkwTTlTMmxDanIzQnAyUmJ5Vld5UFZ2dm1mUi16SHlSWGl2U04tRUMzRFh3NWJqd2tP?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
