# DIS Intelligence Report

- ticker: **DIS**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/DIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/DIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:57:06.878408+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 14, 'rule': 0, 'ai': 5, 'unknown': 9})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/DIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 14 unique headlines; 10 named publishers; 0 exact duplicates; 14 HTTPS source links; largest publisher share 21.43%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 126.2400 |
| Return 1D (%) | -1.9267 |
| Return 1W (%) | -4.4674 |
| Return 1M (%) | 7.1784 |
| Return YTD (%) | 12.6796 |
| Return 1Y (%) | 14.8500 |
| Annualized volatility (%) | 26.5139 |
| Beta vs SPY | 0.5051 |
| Max drawdown (%) | -20.2451 |
| Sharpe (rf=0) | 0.6563 |
| Downside deviation (rf=0, %) | 17.6592 |
| Sortino (rf=0) | 0.9854 |
| Historical VaR 95% (1D, %) | 2.3418 |
| Historical ES 95% (1D, %) | 3.3566 |
| Correlation vs SPY | 0.2951 |
| Tracking error vs SPY (%) | 26.4679 |
| P/E (trailing) | 23.46 |
| P/B | 1.96 |
| EV/EBITDA | 11.70 |
| Revenue growth (%) | 15.50 |
| Forward P/E (estimate) | 14.71 |
| Gross margin (%) | 38.02 |
| Operating margin (%) | 16.57 |
| Return on equity (%) | 9.13 |
| Free cash flow yield (%) | 3.46 |
| MA50 | 118.0428 |
| Close vs MA50 (%) | 6.9443 |
| MA200 | 104.9345 |
| Close vs MA200 (%) | 20.3036 |
| RSI (14, Wilder) | 53.6067 |
| MACD (12,26) | 3.5389 |
| MACD signal (9) | 4.2084 |
| MACD histogram | -0.6695 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'DIS': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 126.2400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.9267 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.4674 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 7.1784 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 12.6796 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 14.8500 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.5139 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.6592 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.9854 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.3418 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3566 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2951 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.4679 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5051 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.2451 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6563 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.7095 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 38.0230 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.5650 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.1270 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.4558 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.4647 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.6067 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.6695 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 6.9443 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 20.3036 -> Clearly above the moving-average trend level.

## TAILWINDS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## HEADWINDS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## CATALYSTS

### Is Walt Disney (DIS) Cheap On Its New Partnerships Push?
- Summary: Disney’s new partnership initiatives may be undervalued, suggesting potential upside for investors.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOSk5TZ1laUlh6ZU05LWdQTFV1M3FKSXBZOENZeTQzZzdpS05Yd1ppaVNmRktMdTVjX25YZzQ5UXo2TVZ5SHNIc052d2doMGN4dDNFOHUtMmRuV1dVcDZIZFROVWwxa2NiWkFyX19nT3pGZUIzTmlUb29uSXQtZDlZR2ttRS1tX1M4aE1RN2hvQmM5cTlxa0RNeWVqRWNtZnh5?oc=5>

### Disney sees more opportunities in the Fortnite ecosystem (DIS:NYSE)
- Summary: Disney identifies growth prospects within Fortnite, indicating product expansion.
- Date: 2026-12-11 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQUGJmRFJweDRQWEczTnBqMFZZT3A4ZS1lY3NUa01oOUZPZm9BVjRXd2lUWmtUUlNNMlpUUHhIMzkxYUJncjhhcHd3bUx2VlM1b2ptbWpXVUVYbGZDOEtwMS1JY21xaEdQTG9UeEl3VTk1N1J3aGIycE1MOFAxT2lURHJ5WXZiZFBVU1FhS3FpSEhvREM3Ul9xSA?oc=5>

### Disney: The Critical Netflix Lesson (Rating Upgrade)
- Summary: Analyst upgrade highlights Disney's streaming strategy, suggesting growth potential.
- Date: 2026-12-09 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNckxDd3BGNUFnYUQxSFMtTFJxWkNYcThDanE5YUJOWkFrWTQ1V1ZNMkdZQm4yZUdUcWxITHJZU2pFVGV5aTM3TmM0a3pUanRJd2Z5WjVOUV9lVFZhWjFKMVpVRl9WZ3JfVGVqSHpqUHJQVm95UU4wekZCYjRFcFpTbGUxT2p6RU50dXpFM19FYWdGZ3FZ?oc=5>

### Disney (DIS) Stock May Look Fully Valued As Streaming App Merger Lands
- Summary: Merger may boost Disney's streaming valuation, indicating potential upside.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQRzZNWU5pVlFxUlVPVGpZVHRpNzFaSTNWUHczZzlwaXFBZm4zNWxzMk5tdkg0VUtlUndiYmliSFAwWmRibWIyLW1PazIxYjdyYU1fTFdZZU5oMHk3UHF2U2VTQlhEQlJBbzVieXdPclY1RXhqZjhsYUs1SS1Cb1I2YVk1Zkg5MVdsaWRhSldZZlpEay1OSG5sSUdIR002ZjJYUUdMeHhwSHBTS1ZBYnlHYnZXd2pITmN0Uzdkb1RsWVIxd9IBxwFBVV95cUxQQmNabXZkOGFKcndscHFJbEkwaHJvX08xVW1jb2FGaURHX20yMENvSWY5dGRxQzRBbzk2a05jNFN6dWg1Wm9NV1UwVkktbFRWLVlzR0tsdUxCbnp3OVhSVldCQThHdURNTGpmQlhYbG9DM05INzVscHROVXpIa0l4SHpjR1Y3aTV0Unh2ZHBYamNHYmxyNDk4RlBLaHkzUTdHSkNhWVg0TmlwcFdRTlZnUTl2YW96R2JHWDlOM1JRLVJLTlE3M2hB?oc=5>

## RISKS

### Walt Disney (DIS) Falls More Steeply Than Broader Market: What Investors Need to Know
- Summary: Disney’s stock decline outpaces the market, indicating heightened risk for shareholders.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOUlBudk9JcWo5SnRsbDcwYTRuYmZKU3dMQ3JMU2phbHM2M0ZSN2dZLV9ZZEU5Tkh4dGJwMjQ3YzJBUnd5YlVQUEQ4ZlZ3NFNLWWJVbDVPRE1rQVlfSmpWTTBDTHIwa2gwQmdKU0V5cjl1cnF3b2VRbEJZcUs4WGVnbUNLakd5NGREeTZCU2JTSzgxdmlyY1E?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **DIS** | **23.46** | **1.96** | **11.70** | **15.50** | **215,621,664,768.00 USD** | **14.85** |
| NFLX | 17.18 | 8.36 | 15.92 | 11.80 | 244,737,032,192.00 USD | -36.98 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| PSKY | N/A | 0.93 | 7.95 | 0.90 | 10,992,190,464.00 USD | N/A |

Peers fetched as_of: 2026-12-16; DIS reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-17
- Revenue (latest available single quarter): 25,248,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 2,638,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1744489/000174448926000066/dis-20261003.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMioAFBVV95cUxOSk5TZ1laUlh6ZU05LWdQTFV1M3FKSXBZOENZeTQzZzdpS05Yd1ppaVNmRktMdTVjX25YZzQ5UXo2TVZ5SHNIc052d2doMGN4dDNFOHUtMmRuV1dVcDZIZFROVWwxa2NiWkFyX19nT3pGZUIzTmlUb29uSXQtZDlZR2ttRS1tX1M4aE1RN2hvQmM5cTlxa0RNeWVqRWNtZnh5?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQUGJmRFJweDRQWEczTnBqMFZZT3A4ZS1lY3NUa01oOUZPZm9BVjRXd2lUWmtUUlNNMlpUUHhIMzkxYUJncjhhcHd3bUx2VlM1b2ptbWpXVUVYbGZDOEtwMS1JY21xaEdQTG9UeEl3VTk1N1J3aGIycE1MOFAxT2lURHJ5WXZiZFBVU1FhS3FpSEhvREM3Ul9xSA?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNckxDd3BGNUFnYUQxSFMtTFJxWkNYcThDanE5YUJOWkFrWTQ1V1ZNMkdZQm4yZUdUcWxITHJZU2pFVGV5aTM3TmM0a3pUanRJd2Z5WjVOUV9lVFZhWjFKMVpVRl9WZ3JfVGVqSHpqUHJQVm95UU4wekZCYjRFcFpTbGUxT2p6RU50dXpFM19FYWdGZ3FZ?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQRzZNWU5pVlFxUlVPVGpZVHRpNzFaSTNWUHczZzlwaXFBZm4zNWxzMk5tdkg0VUtlUndiYmliSFAwWmRibWIyLW1PazIxYjdyYU1fTFdZZU5oMHk3UHF2U2VTQlhEQlJBbzVieXdPclY1RXhqZjhsYUs1SS1Cb1I2YVk1Zkg5MVdsaWRhSldZZlpEay1OSG5sSUdIR002ZjJYUUdMeHhwSHBTS1ZBYnlHYnZXd2pITmN0Uzdkb1RsWVIxd9IBxwFBVV95cUxQQmNabXZkOGFKcndscHFJbEkwaHJvX08xVW1jb2FGaURHX20yMENvSWY5dGRxQzRBbzk2a05jNFN6dWg1Wm9NV1UwVkktbFRWLVlzR0tsdUxCbnp3OVhSVldCQThHdURNTGpmQlhYbG9DM05INzVscHROVXpIa0l4SHpjR1Y3aTV0Unh2ZHBYamNHYmxyNDk4RlBLaHkzUTdHSkNhWVg0TmlwcFdRTlZnUTl2YW96R2JHWDlOM1JRLVJLTlE3M2hB?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOUlBudk9JcWo5SnRsbDcwYTRuYmZKU3dMQ3JMU2phbHM2M0ZSN2dZLV9ZZEU5Tkh4dGJwMjQ3YzJBUnd5YlVQUEQ4ZlZ3NFNLWWJVbDVPRE1rQVlfSmpWTTBDTHIwa2gwQmdKU0V5cjl1cnF3b2VRbEJZcUs4WGVnbUNLakd5NGREeTZCU2JTSzgxdmlyY1E?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
