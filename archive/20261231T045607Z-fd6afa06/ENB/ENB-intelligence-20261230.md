# ENB Intelligence Report

- ticker: **ENB**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/ENB/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ENB/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:04:18.887773+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 14, 'rule': 2, 'ai': 10, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/ENB** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **6**; {'directional_claim_without_event_type': 5, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 14 unique headlines; 11 named publishers; 1 exact duplicates; 14 HTTPS source links; largest publisher share 14.29%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 49.3000 |
| Return 1D (%) | -0.6849 |
| Return 1W (%) | 0.6328 |
| Return 1M (%) | 3.7676 |
| Return YTD (%) | 8.7767 |
| Return 1Y (%) | 8.2787 |
| Annualized volatility (%) | 18.7410 |
| Beta vs SPY | 0.0020 |
| Max drawdown (%) | -19.8462 |
| Sharpe (rf=0) | 0.5195 |
| Downside deviation (rf=0, %) | 13.0083 |
| Sortino (rf=0) | 0.7485 |
| Historical VaR 95% (1D, %) | 1.8065 |
| Historical ES 95% (1D, %) | 2.5284 |
| Correlation vs SPY | 0.0017 |
| Tracking error vs SPY (%) | 24.5443 |
| P/E (trailing) | 23.82 |
| P/B | 2.54 |
| EV/EBITDA | 13.32 |
| Revenue growth (%) | 44.00 |
| Forward P/E (estimate) | 22.33 |
| Gross margin (%) | 30.20 |
| Operating margin (%) | 12.82 |
| Return on equity (%) | 9.85 |
| Free cash flow yield (%) | N/A |
| MA50 | 47.5917 |
| Close vs MA50 (%) | 3.5894 |
| MA200 | 50.3830 |
| Close vs MA200 (%) | -2.1496 |
| RSI (14, Wilder) | 61.5506 |
| MACD (12,26) | 0.5191 |
| MACD signal (9) | 0.2669 |
| MACD histogram | 0.2522 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ENB': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 49.3000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.6849 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.6328 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.7676 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 8.7767 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 8.2787 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 18.7410 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.0083 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.7485 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.5284 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0017 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5443 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.0020 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.8462 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5195 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.3334 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 30.1950 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 12.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.8490 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.8164 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 61.5506 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.2522 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.5894 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.1496 -> Slightly below the moving-average trend level.

## TAILWINDS

### Enbridge Stock Climbs 9.0% On An 8-Day Winning Streak
- Summary: Enbridge Stock Climbs 9.0% On An 8-Day Winning Streak
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPbFM0ZEJ6eTZobk5RUTNjS0R3QUdfT2xMSmJobGtMU3NpdU0yazlFa21qMWMxb3JxOGpxU2VXVTFlMG1GRGtMNTdiRm82cm93VmQ2WVhSaG5IM05FWWtCU2ozM1VnUFo1RktEbXJiVFFFZDNuSzVtYzl0aF9SbWwtZm0tV2hzMmtVMTZlaS1mTFpsd0tEbE5OZDBNNDc2SHJybHdjOXY2MVlvdThveXFPcFNR?oc=5>

### Enbridge Inc. (TSX:ENB) Stock Gains Momentum as Energy Infrastructure Expansion and Recurring Cash Flows Support Investor Confidence
- Summary: Enbridge Inc. (TSX:ENB) Stock Gains Momentum as Energy Infrastructure Expansion and Recurring Cash Flows Support Investor Confidence
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi8AFBVV95cUxQNlU4bkdvUTdKd2UyTENyRWN5dWQ5MXFhQWVUOE96bGxVZXlYOVNQcUZkb052bHV1MnUxbHZYUzBQT2NGRngwZDhLak5qWnROclBDdGNDamJySUVjRDVRV1hDT0dNRFdHc25GUTVXU1RyVGVrUzB3RzdITEluTERXSll2elpXc3hCOFNIQTJOMWl6aGFQckhWVXRMUU9uVThZb21uVDZRdnFkZnRjbGZES1h5NlROdUdDRzgtczZhSHg1ZkpfaHg4b2pKWFViVFNXTkNBVk9QUWhVOTBQWVA3MkFuaWVQSHJ5S0JfM3NBa3U?oc=5>

### Enbridge (TSX:ENB) Stock Looks Reasonable As Its 96% Five Year Run Continues
- Summary: Enbridge’s strong five‑year performance suggests a reasonable valuation for investors.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE1zSjNmSDYzUGw4N0hjejJ3ZDJndzNhRkJsTThZdjJGNVVzbkxoODYyckV0dkNEb3d5TFlMSnU4UnlpUXo1XzJ1TUIxc2JzNllkSHg2c2lVc2I?oc=5>

### Enbridge snaps eight straight sessions of gains
- Summary: Enbridge shares achieved eight consecutive gains, indicating bullish momentum.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxNQXlXSEtKMUR4LS00WUJzbHZPT2toV19ORmZvVnlSSDZwTWNuSncweDBXVW9WZkdWNU1Yam5ONlNVNVpMenJHdWxLOGNaZS1QVWNQakR3WVppZTdtRGg5VzE4eVJUY2ppdUlPaUYtSUNqM0xCQ2h5SGMtN0otYmx2SGdxazRmSW4wQXhUN3Y0T3NaTGV2TERkNU1iNGhJb19zN3dKc2dPUGlhV3A4N1lj?oc=5>

### Enbridge (TSX:ENB) Stock Looks Reasonable Following 2027 Debt And Growth Plans
- Summary: Enbridge’s 2027 debt and growth plans support a reasonable stock valuation.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOLUs2RGtXUHR2QzZ1bWpwMFdRM3g2RVc5VHdmNWdOVmYxaWFFa1J0WGNmS1BqRmw4RE81dWpJMFF2WUVwVmNTZ2tta05zM25XX3JUY2YzUlNVNllWXy12WFNJY2NhdUw2M25KZmhrZkUtcC1tQ0hJYXdSakw5NFlxdGhITTRWeVQ2bjlQeUlJN3hnNGN1UlF6OQ?oc=5>

### How Much to Invest in Enbridge Stock for $2,000 a Year in Dividends
- Summary: Investing in Enbridge can yield $2,000 annually through dividends.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQRWc2V3BIMnZtRFc2LUF1NDFkY1VRWkkxdzZoMWMyM252TGtsZEpCQ3R4Nl9fVTFGX2RCLTliYmM5WHlPMEM4alBXLTY4eTJNZlFIemdJMUlmZG9hSUhlbUljV1NTYklid0YtVWRrVHRSd2tqNENPYktVb3RwTWNvVjMtZVVwS0xZV2ZQRjNxa0t1ajA4aFE?oc=5>

### ATB Cormark Maintains Buy on Enbridge (ENB:CA) With C$84.00 Target
- Summary: ATB Cormark recommends buying Enbridge at C$84.00 target.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxNLVE3OEVlYVVZU0tiN3NpRFhlTHJZd2R6Uk1BLVZKdXpieGlSTm1PR0s0ekdicUYwUHZnWjlNQ0FfdEpnTWNfNU05Z3Y3MTlzZG9OS3h6ZUR5WlVPUVJOenpXcmQyRFd3YUNtdHJtU3N3N1JjVGdxMjF3YmwyWXd4VlBKSEdmbXFrS3hQU2xjcHJYcmVUUlJSVE41YXJUYnR0WExBN01UUWxPOUgyMG12YzExeDJjVXNrVFF5TTR0QVhPSVUzc1NHRlFQYWw0Ul9obWZkenhFdEVzVkUtdk0wYQ?oc=5>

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
| **ENB** | **23.82** | **2.54** | **13.32** | **44.00** | **109,988,298,752.00 USD** | **8.28** |
| TRP.TO | 26.69 | 4.03 | 17.44 | 8.80 | 103,155,752,960.00 CAD | 34.06 |
| KMI | 21.01 | 2.40 | 14.26 | 9.30 | 75,831,435,264.00 USD | 28.07 |
| EPD | 12.48 | 2.71 | 11.01 | 49.30 | 82,382,307,328.00 USD | 26.29 |

Peers fetched as_of: 2026-12-30; ENB reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-06
- Next expected earnings: 2027-02-12 (yfinance; expected dates may change)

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
- Filing date: 2026-11-06
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/895728/000119312526450714/enb-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMisgFBVV95cUxPbFM0ZEJ6eTZobk5RUTNjS0R3QUdfT2xMSmJobGtMU3NpdU0yazlFa21qMWMxb3JxOGpxU2VXVTFlMG1GRGtMNTdiRm82cm93VmQ2WVhSaG5IM05FWWtCU2ozM1VnUFo1RktEbXJiVFFFZDNuSzVtYzl0aF9SbWwtZm0tV2hzMmtVMTZlaS1mTFpsd0tEbE5OZDBNNDc2SHJybHdjOXY2MVlvdThveXFPcFNR?oc=5
- https://news.google.com/rss/articles/CBMi8AFBVV95cUxQNlU4bkdvUTdKd2UyTENyRWN5dWQ5MXFhQWVUOE96bGxVZXlYOVNQcUZkb052bHV1MnUxbHZYUzBQT2NGRngwZDhLak5qWnROclBDdGNDamJySUVjRDVRV1hDT0dNRFdHc25GUTVXU1RyVGVrUzB3RzdITEluTERXSll2elpXc3hCOFNIQTJOMWl6aGFQckhWVXRMUU9uVThZb21uVDZRdnFkZnRjbGZES1h5NlROdUdDRzgtczZhSHg1ZkpfaHg4b2pKWFViVFNXTkNBVk9QUWhVOTBQWVA3MkFuaWVQSHJ5S0JfM3NBa3U?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE1zSjNmSDYzUGw4N0hjejJ3ZDJndzNhRkJsTThZdjJGNVVzbkxoODYyckV0dkNEb3d5TFlMSnU4UnlpUXo1XzJ1TUIxc2JzNllkSHg2c2lVc2I?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNNTZSaXVWMFNmSE5fSm8tSHJ6ZDFuRTdRVXJsU3dBR3ZXaWxycVdmcUZWWkZXZk9HY3JyTHVWXzZfRmN0aW9wTmI2eUZHMWEyMndRMG5Rc196VWFhZFNXRFBYblRsRXZ1M09TNEtvMW0tT0ZEU1ZGWkhBb0Fvak1PX0RNR0RuempQSlY5em5mOTdnU2xNSTgwYXBQcVo2Vi1oNV9wQkZZeDlRSXJHRm0wbGs5bjhwVTFLam9pUF85VzRkQ2ZEX2tj0gHMAUFVX3lxTE9JVUZGcGtMcnptQlZCUkNnbHRfSGxpWmFJb0tJZ2RvYVJna1lhQVRlTUNrNDBRMktzWVZpN3dYcGt4aHg4QWU0aE5Hal92YnNWS3BpbUU3cmJVS0szUTg1Q0ZBeEVQSWM5dXBPMjZVb3dwUHBKMks3SDhhcW95WnNtN1g4dkZtZzZMdkpQUEliUkVrMmhkUXhtR0Y4ckE1dXc0dG04VTNxOVRVMUlZTVJaU3piZUlJeWY0SjNiUFdfUGhfNTd6ZmtqQUxMZw?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxNQXlXSEtKMUR4LS00WUJzbHZPT2toV19ORmZvVnlSSDZwTWNuSncweDBXVW9WZkdWNU1Yam5ONlNVNVpMenJHdWxLOGNaZS1QVWNQakR3WVppZTdtRGg5VzE4eVJUY2ppdUlPaUYtSUNqM0xCQ2h5SGMtN0otYmx2SGdxazRmSW4wQXhUN3Y0T3NaTGV2TERkNU1iNGhJb19zN3dKc2dPUGlhV3A4N1lj?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOLUs2RGtXUHR2QzZ1bWpwMFdRM3g2RVc5VHdmNWdOVmYxaWFFa1J0WGNmS1BqRmw4RE81dWpJMFF2WUVwVmNTZ2tta05zM25XX3JUY2YzUlNVNllWXy12WFNJY2NhdUw2M25KZmhrZkUtcC1tQ0hJYXdSakw5NFlxdGhITTRWeVQ2bjlQeUlJN3hnNGN1UlF6OQ?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQRWc2V3BIMnZtRFc2LUF1NDFkY1VRWkkxdzZoMWMyM252TGtsZEpCQ3R4Nl9fVTFGX2RCLTliYmM5WHlPMEM4alBXLTY4eTJNZlFIemdJMUlmZG9hSUhlbUljV1NTYklid0YtVWRrVHRSd2tqNENPYktVb3RwTWNvVjMtZVVwS0xZV2ZQRjNxa0t1ajA4aFE?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxNLVE3OEVlYVVZU0tiN3NpRFhlTHJZd2R6Uk1BLVZKdXpieGlSTm1PR0s0ekdicUYwUHZnWjlNQ0FfdEpnTWNfNU05Z3Y3MTlzZG9OS3h6ZUR5WlVPUVJOenpXcmQyRFd3YUNtdHJtU3N3N1JjVGdxMjF3YmwyWXd4VlBKSEdmbXFrS3hQU2xjcHJYcmVUUlJSVE41YXJUYnR0WExBN01UUWxPOUgyMG12YzExeDJjVXNrVFF5TTR0QVhPSVUzc1NHRlFQYWw0Ul9obWZkenhFdEVzVkUtdk0wYQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPdFJoNjljbUFQeExwY3I2T21oLUZUMjU4TkpLMGV2QnhWclpPZFlfUkNNSzJ5dm1uS1g2LXpLU05kdVd1XzZxSmhBMmI0VEJJQnVaYzBWYldfWmx5eFNubzB1YjhfaTdsTW5FWVI5b1VyX1FhVDQtcnZ4Y2I5eXFnNTd2QUpHaWYtbnNnNWpYcw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNcUlNT1FBazJ0Qi1FT3BlQlBqM0RKWXBLZEdkWlBqS2ZIWDV2VGN3aU5PdjY1OHJEYXNubFlWQXloMDJ3blFWby1vSF9WekpfOUZpUzMwbUtCMGVnd0hUZXYtLThHUWRiV1hjM29YQkwxaUJnMXVZS2EybUhjQm9MdFNJbW9UWW1iS2J2aV95ZEpBNDVldVJfQzNnSmZBYUk4YTlOTE5Jd01yaXdI?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPajV0c0c0MHJUZXAtVlNHVkYzMzZXOTh0a1RmaW9zX1NHYUpqeWdVeDE3UW1Xd3dsZ2JPUVN5RWJrRDVTOEM1cUQ1N3ZxZFdvR0g5NDg5SnBtUkhDaTU2SDhGQjhOV3ZsQWFLLWRwdkVlcjh2RXVES09oYW5YQmd0WXp5UGMzR3RUSXBPWDh2czA5eVBNZ2YwbkNR?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQRUp5V0pUb2syY0JrV0VTaFdyc0REUlF5dURPQXhYdTZSR0lOSmtFcWlCYkVSZHk2RFQ5dFVHblFZLXpWVkZFN1ZpOGlSbTFtaktGaURtWkstRlk4ZmI2VkdSWkx3ZXdNVHpXWmlsTEpJMEdqQXlWOHlGMkFPa245NThub1c3TTI1TDU1dmQ3dW5uZVU?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOOVNjdkhSU1NVUTE2eVVKc3M4RnVUSkNwWTBHTVZJd0JmLVlJemw0VURyY3dycUVpZEIxM0VkWTd6R0pYN3VFRWFvcThUREdFd05XdE1nWHMyTUpMWERKclJaVnZTNzlMc1RteEVCYnhtU2E0X3h3VGdzWVpuODZDQm44NV9PQUFwNkE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
