# ENB Intelligence Report

- ticker: **ENB**
- Report as_of: **2026-12-31**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/ENB/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ENB/key-statistics/
- AI analysis snapshot as_of: **2026-12-31**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-01T05:38:43.734922+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 17, 'rule': 2, 'ai': 9, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261231T045607Z-fd6afa06/ENB** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 17 unique headlines; 12 named publishers; 1 exact duplicates; 17 HTTPS source links; largest publisher share 11.76%; oldest publication 2026-12-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 48.6200 |
| Return 1D (%) | -1.3793 |
| Return 1W (%) | -1.3593 |
| Return 1M (%) | 2.3364 |
| Return YTD (%) | 7.2763 |
| Return 1Y (%) | 7.2763 |
| Annualized volatility (%) | 18.7883 |
| Beta vs SPY | 0.0055 |
| Max drawdown (%) | -19.8462 |
| Sharpe (rf=0) | 0.4690 |
| Downside deviation (rf=0, %) | 13.0734 |
| Sortino (rf=0) | 0.6740 |
| Historical VaR 95% (1D, %) | 1.8065 |
| Historical ES 95% (1D, %) | 2.5284 |
| Correlation vs SPY | 0.0046 |
| Tracking error vs SPY (%) | 24.5486 |
| P/E (trailing) | 23.38 |
| P/B | 2.51 |
| EV/EBITDA | 13.23 |
| Revenue growth (%) | 44.00 |
| Forward P/E (estimate) | 22.03 |
| Gross margin (%) | 30.20 |
| Operating margin (%) | 12.82 |
| Return on equity (%) | 9.85 |
| Free cash flow yield (%) | N/A |
| MA50 | 47.6199 |
| Close vs MA50 (%) | 2.1003 |
| MA200 | 50.3666 |
| Close vs MA200 (%) | -3.4679 |
| RSI (14, Wilder) | 55.0559 |
| MACD (12,26) | 0.4897 |
| MACD signal (9) | 0.3114 |
| MACD histogram | 0.1782 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ENB': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 48.6200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.3793 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.3593 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.3364 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 7.2763 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 7.2763 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 18.7883 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.0734 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6740 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.5284 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0046 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5486 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.0055 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.8462 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4690 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.0254 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 30.1950 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 12.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.8490 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.3750 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.0559 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1782 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.1003 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -3.4679 -> Slightly below the moving-average trend level.

## TAILWINDS

### Enbridge Stock Climbs 9.0% On An 8-Day Winning Streak
- Summary: Enbridge Stock Climbs 9.0% On An 8-Day Winning Streak
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPbFM0ZEJ6eTZobk5RUTNjS0R3QUdfT2xMSmJobGtMU3NpdU0yazlFa21qMWMxb3JxOGpxU2VXVTFlMG1GRGtMNTdiRm82cm93VmQ2WVhSaG5IM05FWWtCU2ozM1VnUFo1RktEbXJiVFFFZDNuSzVtYzl0aF9SbWwtZm0tV2hzMmtVMTZlaS1mTFpsd0tEbE5OZDBNNDc2SHJybHdjOXY2MVlvdThveXFPcFNR?oc=5>

### Enbridge Inc. (TSX:ENB) Stock Gains Momentum as Energy Infrastructure Expansion and Recurring Cash Flows Support Investor Confidence
- Summary: Enbridge Inc. (TSX:ENB) Stock Gains Momentum as Energy Infrastructure Expansion and Recurring Cash Flows Support Investor Confidence
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi8AFBVV95cUxQNlU4bkdvUTdKd2UyTENyRWN5dWQ5MXFhQWVUOE96bGxVZXlYOVNQcUZkb052bHV1MnUxbHZYUzBQT2NGRngwZDhLak5qWnROclBDdGNDamJySUVjRDVRV1hDT0dNRFdHc25GUTVXU1RyVGVrUzB3RzdITEluTERXSll2elpXc3hCOFNIQTJOMWl6aGFQckhWVXRMUU9uVThZb21uVDZRdnFkZnRjbGZES1h5NlROdUdDRzgtczZhSHg1ZkpfaHg4b2pKWFViVFNXTkNBVk9QUWhVOTBQWVA3MkFuaWVQSHJ5S0JfM3NBa3U?oc=5>

### Enbridge snaps eight straight sessions of gains
- Summary: Enbridge shares achieved eight consecutive gains, indicating bullish momentum.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxNQXlXSEtKMUR4LS00WUJzbHZPT2toV19ORmZvVnlSSDZwTWNuSncweDBXVW9WZkdWNU1Yam5ONlNVNVpMenJHdWxLOGNaZS1QVWNQakR3WVppZTdtRGg5VzE4eVJUY2ppdUlPaUYtSUNqM0xCQ2h5SGMtN0otYmx2SGdxazRmSW4wQXhUN3Y0T3NaTGV2TERkNU1iNGhJb19zN3dKc2dPUGlhV3A4N1lj?oc=5>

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

### Enbridge (TSX:ENB) Sets Executive Leadership Changes For January 2027
- Summary: Enbridge announces executive leadership changes effective January 2027, impacting governance and management structure.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPeWZFMzBJdUk3elVvSTFLalR6OUVnSnJUR0xiM0NsVDRneHFFSTB3eTlVUnBUcU4tdWdOTDh6UTNXZ1dDeXZmeXhyckV5WjBiM1VoalAwakZzbTE0Nnd1MGdGcXJxOHJtLXUyeGpXSjA2dDhCby1YazJieTNaaTk1eVVFaUNNRjFWVFF4UldQNjFsdw?oc=5>

### Enbridge (TSX:ENB) Sets January 2027 Leadership Changes As Growth Plan Continues
- Summary: Enbridge announces leadership changes effective Jan 2027 to support its growth strategy.
- Date: 2026-12-31 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPR0hzcVFESzlub3M2a1BqcjRibHRjY2V6djRwWnl2X3VCUHlVUVZHT1ZKbmprQjFrVC1jcTVZeHJRMXZBblJYOGhwRHE5eVZJbTlYT29xOXdMUXIybG16X0drNTJnZXhfTmV1YUhLel92VVBDY3Nudzc1ODl4c0owT2h4SU80NnpCU2llZ2FLRVdNdTBfWHdmQnJnSjRlaGRJRDlMM1hCWmpCWHVmLTF6a3NSRF92MUJlTjhyYWhsQV9nX0ZDc1VZ0gHMAUFVX3lxTE5Tc1RKaWJkcno5Qm94cUJiZDkyWnJwMFR5bHpnTDdhV0VyY2tmX3paQXlLcFhFNVplY3R4NUhBQ0daRl9JcnVuUXlidFVZV0xYQ1FXSjJKQjJzb2NyN1pGTWFERVJXeGVZLWlnc1ZheE5oM0hRdzVCbklWdTNJVTMwUlJXR0lYTktKU2kxeThMR3FSUncySTlVbXZvNlNGVWg5bzg5UnhZdUI1aDJmR1ZlVE1BbWEzZkMzcVNxeDNBQjcwdDlsUkZMWHpWaQ?oc=5>

### ATB Cormark Maintains Buy on Enbridge (ENB:CA) With C$84.00 Target
- Summary: Analyst maintains buy rating, target price C$84.00.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxNLVE3OEVlYVVZU0tiN3NpRFhlTHJZd2R6Uk1BLVZKdXpieGlSTm1PR0s0ekdicUYwUHZnWjlNQ0FfdEpnTWNfNU05Z3Y3MTlzZG9OS3h6ZUR5WlVPUVJOenpXcmQyRFd3YUNtdHJtU3N3N1JjVGdxMjF3YmwyWXd4VlBKSEdmbXFrS3hQU2xjcHJYcmVUUlJSVE41YXJUYnR0WExBN01UUWxPOUgyMG12YzExeDJjVXNrVFF5TTR0QVhPSVUzc1NHRlFQYWw0Ul9obWZkenhFdEVzVkUtdk0wYQ?oc=5>

## RISKS

### Too Late to Buy Enbridge (ENB) After 0.6% Rally?
- Summary: Questioning timing of purchase after recent rally.
- Date: 2026-12-25 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOOVNjdkhSU1NVUTE2eVVKc3M4RnVUSkNwWTBHTVZJd0JmLVlJemw0VURyY3dycUVpZEIxM0VkWTd6R0pYN3VFRWFvcThUREdFd05XdE1nWHMyTUpMWERKclJaVnZTNzlMc1RteEVCYnhtU2E0X3h3VGdzWVpuODZDQm44NV9PQUFwNkE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ENB** | **23.38** | **2.51** | **13.23** | **44.00** | **108,471,222,272.00 USD** | **7.28** |
| TRP.TO | 26.27 | 3.97 | 17.28 | 8.80 | 101,551,439,872.00 CAD | 34.06 |
| KMI | 20.22 | 2.35 | 14.07 | 9.30 | 74,338,861,056.00 USD | 25.97 |
| EPD | 12.29 | 2.67 | 10.89 | 49.30 | 81,109,909,504.00 USD | 24.54 |

Peers fetched as_of: 2026-12-31; ENB reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-06
- Next expected earnings: 2027-02-12 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-31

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
- https://news.google.com/rss/articles/CBMirwFBVV95cUxNQXlXSEtKMUR4LS00WUJzbHZPT2toV19ORmZvVnlSSDZwTWNuSncweDBXVW9WZkdWNU1Yam5ONlNVNVpMenJHdWxLOGNaZS1QVWNQakR3WVppZTdtRGg5VzE4eVJUY2ppdUlPaUYtSUNqM0xCQ2h5SGMtN0otYmx2SGdxazRmSW4wQXhUN3Y0T3NaTGV2TERkNU1iNGhJb19zN3dKc2dPUGlhV3A4N1lj?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPdFJoNjljbUFQeExwY3I2T21oLUZUMjU4TkpLMGV2QnhWclpPZFlfUkNNSzJ5dm1uS1g2LXpLU05kdVd1XzZxSmhBMmI0VEJJQnVaYzBWYldfWmx5eFNubzB1YjhfaTdsTW5FWVI5b1VyX1FhVDQtcnZ4Y2I5eXFnNTd2QUpHaWYtbnNnNWpYcw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNcUlNT1FBazJ0Qi1FT3BlQlBqM0RKWXBLZEdkWlBqS2ZIWDV2VGN3aU5PdjY1OHJEYXNubFlWQXloMDJ3blFWby1vSF9WekpfOUZpUzMwbUtCMGVnd0hUZXYtLThHUWRiV1hjM29YQkwxaUJnMXVZS2EybUhjQm9MdFNJbW9UWW1iS2J2aV95ZEpBNDVldVJfQzNnSmZBYUk4YTlOTE5Jd01yaXdI?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPajV0c0c0MHJUZXAtVlNHVkYzMzZXOTh0a1RmaW9zX1NHYUpqeWdVeDE3UW1Xd3dsZ2JPUVN5RWJrRDVTOEM1cUQ1N3ZxZFdvR0g5NDg5SnBtUkhDaTU2SDhGQjhOV3ZsQWFLLWRwdkVlcjh2RXVES09oYW5YQmd0WXp5UGMzR3RUSXBPWDh2czA5eVBNZ2YwbkNR?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQRUp5V0pUb2syY0JrV0VTaFdyc0REUlF5dURPQXhYdTZSR0lOSmtFcWlCYkVSZHk2RFQ5dFVHblFZLXpWVkZFN1ZpOGlSbTFtaktGaURtWkstRlk4ZmI2VkdSWkx3ZXdNVHpXWmlsTEpJMEdqQXlWOHlGMkFPa245NThub1c3TTI1TDU1dmQ3dW5uZVU?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPeWZFMzBJdUk3elVvSTFLalR6OUVnSnJUR0xiM0NsVDRneHFFSTB3eTlVUnBUcU4tdWdOTDh6UTNXZ1dDeXZmeXhyckV5WjBiM1VoalAwakZzbTE0Nnd1MGdGcXJxOHJtLXUyeGpXSjA2dDhCby1YazJieTNaaTk1eVVFaUNNRjFWVFF4UldQNjFsdw?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPR0hzcVFESzlub3M2a1BqcjRibHRjY2V6djRwWnl2X3VCUHlVUVZHT1ZKbmprQjFrVC1jcTVZeHJRMXZBblJYOGhwRHE5eVZJbTlYT29xOXdMUXIybG16X0drNTJnZXhfTmV1YUhLel92VVBDY3Nudzc1ODl4c0owT2h4SU80NnpCU2llZ2FLRVdNdTBfWHdmQnJnSjRlaGRJRDlMM1hCWmpCWHVmLTF6a3NSRF92MUJlTjhyYWhsQV9nX0ZDc1VZ0gHMAUFVX3lxTE5Tc1RKaWJkcno5Qm94cUJiZDkyWnJwMFR5bHpnTDdhV0VyY2tmX3paQXlLcFhFNVplY3R4NUhBQ0daRl9JcnVuUXlidFVZV0xYQ1FXSjJKQjJzb2NyN1pGTWFERVJXeGVZLWlnc1ZheE5oM0hRdzVCbklWdTNJVTMwUlJXR0lYTktKU2kxeThMR3FSUncySTlVbXZvNlNGVWg5bzg5UnhZdUI1aDJmR1ZlVE1BbWEzZkMzcVNxeDNBQjcwdDlsUkZMWHpWaQ?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxNLVE3OEVlYVVZU0tiN3NpRFhlTHJZd2R6Uk1BLVZKdXpieGlSTm1PR0s0ekdicUYwUHZnWjlNQ0FfdEpnTWNfNU05Z3Y3MTlzZG9OS3h6ZUR5WlVPUVJOenpXcmQyRFd3YUNtdHJtU3N3N1JjVGdxMjF3YmwyWXd4VlBKSEdmbXFrS3hQU2xjcHJYcmVUUlJSVE41YXJUYnR0WExBN01UUWxPOUgyMG12YzExeDJjVXNrVFF5TTR0QVhPSVUzc1NHRlFQYWw0Ul9obWZkenhFdEVzVkUtdk0wYQ?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOOVNjdkhSU1NVUTE2eVVKc3M4RnVUSkNwWTBHTVZJd0JmLVlJemw0VURyY3dycUVpZEIxM0VkWTd6R0pYN3VFRWFvcThUREdFd05XdE1nWHMyTUpMWERKclJaVnZTNzlMc1RteEVCYnhtU2E0X3h3VGdzWVpuODZDQm44NV9PQUFwNkE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
