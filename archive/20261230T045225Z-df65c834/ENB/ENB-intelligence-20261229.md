# ENB Intelligence Report

- ticker: **ENB**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/ENB/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ENB/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T05:04:24.537872+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 1, 'ai': 6, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/ENB** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 9 named publishers; 1 exact duplicates; 11 HTTPS source links; largest publisher share 18.18%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 49.6400 |
| Return 1D (%) | 0.3842 |
| Return 1W (%) | 2.3927 |
| Return 1M (%) | 5.5497 |
| Return YTD (%) | 9.5269 |
| Return 1Y (%) | 9.7563 |
| Annualized volatility (%) | 18.7375 |
| Beta vs SPY | -0.0011 |
| Max drawdown (%) | -19.8462 |
| Sharpe (rf=0) | 0.5922 |
| Downside deviation (rf=0, %) | 12.9901 |
| Sortino (rf=0) | 0.8543 |
| Historical VaR 95% (1D, %) | 1.8065 |
| Historical ES 95% (1D, %) | 2.5284 |
| Correlation vs SPY | -0.0009 |
| Tracking error vs SPY (%) | 24.5561 |
| P/E (trailing) | 23.87 |
| P/B | 2.56 |
| EV/EBITDA | 13.36 |
| Revenue growth (%) | 44.00 |
| Forward P/E (estimate) | 22.49 |
| Gross margin (%) | 30.20 |
| Operating margin (%) | 12.82 |
| Return on equity (%) | 9.85 |
| Free cash flow yield (%) | N/A |
| MA50 | 47.5348 |
| Close vs MA50 (%) | 4.4287 |
| MA200 | 50.3984 |
| Close vs MA200 (%) | -1.5048 |
| RSI (14, Wilder) | 65.1170 |
| MACD (12,26) | 0.4800 |
| MACD signal (9) | 0.2038 |
| MACD histogram | 0.2762 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ENB': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 49.6400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3842 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.3927 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.5497 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 9.5269 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 9.7563 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 18.7375 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 12.9901 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8543 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.5284 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0009 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5561 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0011 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.8462 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5922 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.4874 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 30.1950 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 12.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.8490 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.8654 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 65.1170 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.2762 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 4.4287 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.5048 -> Slightly below the moving-average trend level.

## TAILWINDS

### Enbridge Inc. (TSX:ENB) Stock Gains Momentum as Energy Infrastructure Expansion and Recurring Cash Flows Support Investor Confidence
- Summary: Enbridge Inc. (TSX:ENB) Stock Gains Momentum as Energy Infrastructure Expansion and Recurring Cash Flows Support Investor Confidence
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi8AFBVV95cUxQNlU4bkdvUTdKd2UyTENyRWN5dWQ5MXFhQWVUOE96bGxVZXlYOVNQcUZkb052bHV1MnUxbHZYUzBQT2NGRngwZDhLak5qWnROclBDdGNDamJySUVjRDVRV1hDT0dNRFdHc25GUTVXU1RyVGVrUzB3RzdITEluTERXSll2elpXc3hCOFNIQTJOMWl6aGFQckhWVXRMUU9uVThZb21uVDZRdnFkZnRjbGZES1h5NlROdUdDRzgtczZhSHg1ZkpfaHg4b2pKWFViVFNXTkNBVk9QUWhVOTBQWVA3MkFuaWVQSHJ5S0JfM3NBa3U?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Enbridge: Now No Longer A 'Buy' (Rating Downgrade) (NYSE:ENB)
- Summary: Analyst downgrades Enbridge to neutral, citing weaker outlook.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPdFJoNjljbUFQeExwY3I2T21oLUZUMjU4TkpLMGV2QnhWclpPZFlfUkNNSzJ5dm1uS1g2LXpLU05kdVd1XzZxSmhBMmI0VEJJQnVaYzBWYldfWmx5eFNubzB1YjhfaTdsTW5FWVI5b1VyX1FhVDQtcnZ4Y2I5eXFnNTd2QUpHaWYtbnNnNWpYcw?oc=5>

### A 7-Day Winning Streak Has Enbridge Stock Up 8.6%
- Summary: Enbridge shares rose 8.6% over a week, reflecting positive market sentiment.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxNcUlNT1FBazJ0Qi1FT3BlQlBqM0RKWXBLZEdkWlBqS2ZIWDV2VGN3aU5PdjY1OHJEYXNubFlWQXloMDJ3blFWby1vSF9WekpfOUZpUzMwbUtCMGVnd0hUZXYtLThHUWRiV1hjM29YQkwxaUJnMXVZS2EybUhjQm9MdFNJbW9UWW1iS2J2aV95ZEpBNDVldVJfQzNnSmZBYUk4YTlOTE5Jd01yaXdI?oc=5>

### Enbridge (TSX:ENB) Stock Looks Reasonable Following 2027 Debt And Growth Plans
- Summary: Enbridge's debt and growth plans for 2027 deemed reasonable by analysts.
- Date: 2026-12-23 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOLUs2RGtXUHR2QzZ1bWpwMFdRM3g2RVc5VHdmNWdOVmYxaWFFa1J0WGNmS1BqRmw4RE81dWpJMFF2WUVwVmNTZ2tta05zM25XX3JUY2YzUlNVNllWXy12WFNJY2NhdUw2M25KZmhrZkUtcC1tQ0hJYXdSakw5NFlxdGhITTRWeVQ2bjlQeUlJN3hnNGN1UlF6OQ?oc=5>

### Enbridge: A Hold Until The Growth Reaches Shareholders (NYSE:ENB)
- Summary: Analyst recommends a hold on Enbridge shares, citing growth potential for shareholders.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPajV0c0c0MHJUZXAtVlNHVkYzMzZXOTh0a1RmaW9zX1NHYUpqeWdVeDE3UW1Xd3dsZ2JPUVN5RWJrRDVTOEM1cUQ1N3ZxZFdvR0g5NDg5SnBtUkhDaTU2SDhGQjhOV3ZsQWFLLWRwdkVlcjh2RXVES09oYW5YQmd0WXp5UGMzR3RUSXBPWDh2czA5eVBNZ2YwbkNR?oc=5>

### Enbridge stock trades flat while buyer support limits downside risk
- Summary: Enbridge shares remain unchanged as buyer support mitigates downside risk.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQRUp5V0pUb2syY0JrV0VTaFdyc0REUlF5dURPQXhYdTZSR0lOSmtFcWlCYkVSZHk2RFQ5dFVHblFZLXpWVkZFN1ZpOGlSbTFtaktGaURtWkstRlk4ZmI2VkdSWkx3ZXdNVHpXWmlsTEpJMEdqQXlWOHlGMkFPa245NThub1c3TTI1TDU1dmQ3dW5uZVU?oc=5>

## RISKS

### Too Late to Buy Enbridge (ENB) After 0.6% Rally?
- Summary: Questioning timing of purchase after recent rally.
- Date: 2026-12-25 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOOVNjdkhSU1NVUTE2eVVKc3M4RnVUSkNwWTBHTVZJd0JmLVlJemw0VURyY3dycUVpZEIxM0VkWTd6R0pYN3VFRWFvcThUREdFd05XdE1nWHMyTUpMWERKclJaVnZTNzlMc1RteEVCYnhtU2E0X3h3VGdzWVpuODZDQm44NV9PQUFwNkE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ENB** | **23.87** | **2.56** | **13.36** | **44.00** | **110,746,845,184.00 USD** | **9.76** |
| TRP.TO | 26.82 | 4.05 | 17.49 | 8.80 | 103,676,641,280.00 CAD | 35.55 |
| KMI | 21.05 | 2.40 | 14.28 | 9.30 | 75,965,087,744.00 USD | 29.24 |
| EPD | 12.58 | 2.73 | 11.07 | 49.30 | 82,986,156,032.00 USD | 27.98 |

Peers fetched as_of: 2026-12-29; ENB reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-06
- Next expected earnings: 2027-02-12 (yfinance; expected dates may change)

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
- Filing date: 2026-11-06
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/895728/000119312526450714/enb-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi8AFBVV95cUxQNlU4bkdvUTdKd2UyTENyRWN5dWQ5MXFhQWVUOE96bGxVZXlYOVNQcUZkb052bHV1MnUxbHZYUzBQT2NGRngwZDhLak5qWnROclBDdGNDamJySUVjRDVRV1hDT0dNRFdHc25GUTVXU1RyVGVrUzB3RzdITEluTERXSll2elpXc3hCOFNIQTJOMWl6aGFQckhWVXRMUU9uVThZb21uVDZRdnFkZnRjbGZES1h5NlROdUdDRzgtczZhSHg1ZkpfaHg4b2pKWFViVFNXTkNBVk9QUWhVOTBQWVA3MkFuaWVQSHJ5S0JfM3NBa3U?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPdFJoNjljbUFQeExwY3I2T21oLUZUMjU4TkpLMGV2QnhWclpPZFlfUkNNSzJ5dm1uS1g2LXpLU05kdVd1XzZxSmhBMmI0VEJJQnVaYzBWYldfWmx5eFNubzB1YjhfaTdsTW5FWVI5b1VyX1FhVDQtcnZ4Y2I5eXFnNTd2QUpHaWYtbnNnNWpYcw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNcUlNT1FBazJ0Qi1FT3BlQlBqM0RKWXBLZEdkWlBqS2ZIWDV2VGN3aU5PdjY1OHJEYXNubFlWQXloMDJ3blFWby1vSF9WekpfOUZpUzMwbUtCMGVnd0hUZXYtLThHUWRiV1hjM29YQkwxaUJnMXVZS2EybUhjQm9MdFNJbW9UWW1iS2J2aV95ZEpBNDVldVJfQzNnSmZBYUk4YTlOTE5Jd01yaXdI?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOLUs2RGtXUHR2QzZ1bWpwMFdRM3g2RVc5VHdmNWdOVmYxaWFFa1J0WGNmS1BqRmw4RE81dWpJMFF2WUVwVmNTZ2tta05zM25XX3JUY2YzUlNVNllWXy12WFNJY2NhdUw2M25KZmhrZkUtcC1tQ0hJYXdSakw5NFlxdGhITTRWeVQ2bjlQeUlJN3hnNGN1UlF6OQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPajV0c0c0MHJUZXAtVlNHVkYzMzZXOTh0a1RmaW9zX1NHYUpqeWdVeDE3UW1Xd3dsZ2JPUVN5RWJrRDVTOEM1cUQ1N3ZxZFdvR0g5NDg5SnBtUkhDaTU2SDhGQjhOV3ZsQWFLLWRwdkVlcjh2RXVES09oYW5YQmd0WXp5UGMzR3RUSXBPWDh2czA5eVBNZ2YwbkNR?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQRUp5V0pUb2syY0JrV0VTaFdyc0REUlF5dURPQXhYdTZSR0lOSmtFcWlCYkVSZHk2RFQ5dFVHblFZLXpWVkZFN1ZpOGlSbTFtaktGaURtWkstRlk4ZmI2VkdSWkx3ZXdNVHpXWmlsTEpJMEdqQXlWOHlGMkFPa245NThub1c3TTI1TDU1dmQ3dW5uZVU?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOOVNjdkhSU1NVUTE2eVVKc3M4RnVUSkNwWTBHTVZJd0JmLVlJemw0VURyY3dycUVpZEIxM0VkWTd6R0pYN3VFRWFvcThUREdFd05XdE1nWHMyTUpMWERKclJaVnZTNzlMc1RteEVCYnhtU2E0X3h3VGdzWVpuODZDQm44NV9PQUFwNkE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
