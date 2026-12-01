# CSCO Intelligence Report

- ticker: **CSCO**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/CSCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CSCO/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:19:32.695199+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 4, 'ai': 8, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/CSCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 11 named publishers; 0 exact duplicates; 15 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-11-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 98.1300 |
| Return 1D (%) | 1.1232 |
| Return 1W (%) | 1.3740 |
| Return 1M (%) | -6.1047 |
| Return YTD (%) | 29.7504 |
| Return 1Y (%) | 29.9021 |
| Annualized volatility (%) | 38.1490 |
| Beta vs SPY | 1.3198 |
| Max drawdown (%) | -29.7448 |
| Sharpe (rf=0) | 0.9135 |
| Downside deviation (rf=0, %) | 26.5954 |
| Sortino (rf=0) | 1.3103 |
| Historical VaR 95% (1D, %) | 3.2248 |
| Historical ES 95% (1D, %) | 5.6237 |
| Correlation vs SPY | 0.5198 |
| Tracking error vs SPY (%) | 32.9422 |
| P/E (trailing) | 26.10 |
| P/B | 7.48 |
| EV/EBITDA | 19.44 |
| Revenue growth (%) | 24.40 |
| Forward P/E (estimate) | 16.20 |
| Gross margin (%) | 64.07 |
| Operating margin (%) | 27.17 |
| Return on equity (%) | 30.38 |
| Free cash flow yield (%) | 2.69 |
| MA50 | 104.8280 |
| Close vs MA50 (%) | -6.3895 |
| MA200 | 102.4361 |
| Close vs MA200 (%) | -4.2037 |
| RSI (14, Wilder) | 47.7895 |
| MACD (12,26) | -2.7749 |
| MACD signal (9) | -3.2539 |
| MACD histogram | 0.4789 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CSCO': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 98.1300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.1232 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.3740 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.1047 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 29.7504 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 29.9021 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 38.1490 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.5954 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.3103 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2248 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.6237 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5198 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 32.9422 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3198 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -29.7448 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9135 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.2015 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 64.0740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 27.1720 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 30.3800 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.6909 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 26.0984 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.7895 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.4789 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.3895 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -4.2037 -> Slightly below the moving-average trend level.

## TAILWINDS

### Cisco Systems Inc Stock (CSCO) Moved Up by 3.04% on Nov 27: What Investors Need To Know
- Summary: Cisco Systems Inc Stock (CSCO) Moved Up by 3.04% on Nov 27: What Investors Need To Know
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeVdES3JpTV9uZUx1M1Nta2hIYjNkOWc4bHgtRFJYTG1vRlg1ZEZUbS1kb1ZFOGk0cDdIbTJ0MmN2dGdZaWJ3dXhxc3JiejlBQnJXamxrc0RjWVJxTHFldmdnWDkwZWlHTV9rWUZ3OFVLSmFvM3YyUHQwcmNMVi10cElYeHBnU3RIQWxV?oc=5>

### Cisco Systems (NASDAQ:CSCO) Shares Up 1.1% - Here's Why
- Summary: Cisco Systems (NASDAQ:CSCO) Shares Up 1.1% - Here's Why
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxNUk9YVjFFWXFMZjJoTWp6U25KdnBYX3AtZEhtWjZmYThacUpnMTFGSWZlLWpZdHdNR1FYMmdMMlduWVNRdDBFYnBKdFBVaE1GY2dOWFBEenNKZ1JQWWNqaWt6ODdjSG5Zby1aYXJJTVB0aXR3U2RPV2tEYWpua3p2bFU4Yy1JYzlWXzdIbjRKYmlGNnJ5d1JlYm5WVlJsWWtwY0lJM2hfOXRzNmIw?oc=5>

### Cisco Systems (NASDAQ:CSCO) Shares Up 3.1% - Here's Why
- Summary: Cisco Systems (NASDAQ:CSCO) Shares Up 3.1% - Here's Why
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxNc18yM2ZlYVBYcEtPRTRHTE5TQ05STHR4YllRV3YzeVdOdktWeG1uNlBQYTE2dTlyb1JiTGZWWlVfUXNIUzNGZXlNckk1TDA0VnJsS2dLUTFzWGZiODJNTHZsS1VVVWVXRlA0dGwtVTNMdkwxVHlRVnpISVFDV0dZLUg1WFlrZWM2MHFjLWVLSVpCTlZXVFZlQlc2NXNSdkZ3aUFXUlI4clQ5Nk5q?oc=5>

### Cisco (CSCO) Stock May Be 29% Undervalued As AI Security News Builds
- Summary: Analysts suggest CSCO may be undervalued by 29% amid growing AI security demand.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxOYWQwYmJ5a2plUENjZmVDMFFoemhxWnRHYTd1Um5xamxIbHM1TGJfVEdXaWJycFluY1A4NUhEM2FqNVgyQnQ1YUtiVUs2VHBESkk1UHFUOWJUZU92cVUwSXc1VEN1aHF4ODFnOGxhWnhReDlxdzN1R1NyeGJ1Vk5Dd3BteDZEbzBrSlJTbWpPN0s5dw?oc=5>

### Why Did Cisco Stock Jump?
- Summary: Analysis of factors contributing to recent Cisco stock price increase.
- Date: 2026-11-24 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNblpEQURxbGlHZkNyTVVzNGpzQkhGQlJDYUpoend5OGJzY1F3M1JFeDVMQkxZYjE1VkFXbmRjUzlNOHFmZDhvSVoySFltcjZJSmlRcGdtMEtPTXZfWEFYYlNVVXRvbTNURE44dmJVNmIxU3BiQnBtVTN3c3REYTVBc3ZrNTVKcVE5RGczWmxR?oc=5>

### Cisco Gains From AI Networking Boom: Can It Outpace HPE & ANET?
- Summary: Cisco benefits from AI networking growth, potentially surpassing competitors.
- Date: 2026-11-25 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxNUVZHa2h5enhncnBlMmo2dU4wMWdudEF2NHQ5YzhLYndHVXp1MHZ6Zk5sVkltWGc2V2NKa1c0U2Zlblo1NDF2MWlLSW43cXM3d2JSQ095c0NpeXBUWnJvU0ZrOEZVSjJjVUlXZkZKalV0YkdNdGkxWGdZOTAwZmZDbHJkM3FKY0prdHZGb0x1Q3Y2ZjhyOUlKRndzeGNkZHNJY0xrRlFXTFo2M3VXNmlTTVduZFVGQQ?oc=5>

### Cisco (CSCO) Stock Still Looks Cheap Despite Its 118% Run
- Summary: Stock perceived as undervalued, suggesting potential upside.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPYjJJTmVsSVM2Y3ROQmh3REJfZDBfSGE2R2wzQjFyT0tjYVlmRkI5RWdZSktRYzhvSTE1d3BBVFBHV1I2VnZuNTZsd09lVkI3ZmNjcDIxc0VQWnlfMHktM0dORDdsNlliM3RLQS1SMW40M0x1eFBacXdWVWE5SnBOUkdtSWJwa0dtMXZhOExuZTRvMHVpbUtkdVZ4bWZTYVNxam1FdkdKSTZhbDNNR3VfWTZ3ajlUekloZC1oNmpTMNIBxAFBVV95cUxNSDVBRjFLNnEtUWpzMV9sbGJmRmRCZ0VhMTJJNEdhYnh5WFVyams1TVdBcnVsVEZfVndEcXk4RmxfZTNLbDF0SXFreWNpZTNsVlIwS1dnWVhVSWVPWEFQNEh6aXkwUkl6M3c2cWwySjRpUHBLS184OV94SG9ld1FSMDFncU81dkJNZ2o5N2l2Vm11VkMyZzBxWEhiSEdSMXFJd3dBaHVqYWU2R0ZjaEk2OEFoNXN6TkwwVWtuVUlXbk5GMk54?oc=5>

### Dow Jones Top Gainers: Amazon, Caterpillar, Cisco Lead Today's US Session
- Summary: Cisco shares rose, contributing to the Dow Jones' gains in today's session.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPYnNXdThUXzRUM1hvZGIzVDc4Vl9sWUQtV0FhX1RnSy01QmJkT1J0MEo2T0xxNjVfWDRIb1ljcm9sODEzV2JBZzNHaG5oZUJnbzF6d3d1ZWpzZTg2R3VsOEE4NGRiOEgxeU9RdU1Jc2JNZEItdXB2MGRkMHRLXzRtVkh2VjRMYTEtdkF6c3V0TFBESGx5aTFsNmF2VU1Xc3lWM3NVUVRDQVR5a2VQRnYyUXYtNVZJOGtWcWUxSHF3?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Cisco Systems, Inc. $CSCO Stock Bought by Worldquant Millennium Advisors LLC
- Summary: Cisco Systems, Inc. $CSCO Stock Bought by Worldquant Millennium Advisors LLC
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQLU5oTGk2T2ZjMVl1SmdTYnUwZGY1bWZxcDFvNjdXZ09WNU9RX1dpV21TV24wZ1kxLVprZ2VUNWdneUhQSk14U2tZa1p3SU0xemNrRmlDUUN4QVI5VWNDLXlzX3NvOHFZM3EzT3BVTjlkV21Yd3JHX3BjY1RXNGJ1d3BQdmVSZ2Z3NnRfX0llSVpibG9VSUpJNVdkclNhWnRqZnR4V0RmZHgxOEQwMFRtY2VTTzA3Rm1adEw0bE92MkFTMjB5UTdNd3pBdXlFVmM?oc=5>

### Can Cisco Stock Hit $120?
- Summary: Speculation on whether Cisco stock can reach $120.
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxQTlB1aWlkZlVUd1pFYkpGVzhlaDUtWEs1MHhyZlVQUkV4bkRjdWRLbmdLME1McGRvNDIwMFgtVkVqcUhHOGhocDZsX2l5SExvTW1iY3pGRzRNamVFcDZWZ2xuREN6aTN4Sm9tcEp2M3RDRmhfbUdlZXhBS0RFREcwZGJjVmN0Z0g1TnFRSg?oc=5>

### Cisco to Participate in December Events with the Financial Community
- Summary: Cisco will engage in December financial community events, potentially raising visibility.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxPNmtuOUl5ZWxWV19vSUg2TE9VZWYzMjFFMFhrZFhRT2xWYU9FMzExMDBhVkxCWWdaWVhJdm83cXltQWVSa3FjTnp5ck8zbTZvNndrYW1Gc3BOb1MtRnUyVmlnYXVycXBwNTV3by03OEZhSldmUExpSENoVHktdWVIaHd3WFIySlE1RTBCNjFnWG9YWXJtblExak0xZDdzaWR3bEJPTVcyTUtHRjdIdGJ6Wg?oc=5>

### Cisco and AWS's new tool lets AI agents investigate cyber threats; analysts keep decision power.
- Summary: Cisco and AWS launched a tool enabling AI agents to probe cyber threats, while analysts retain control.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPcWtVS2Jpckh1NDZ0Q01FNWpHMHhpOHVkWm5kODFXOEZubTV2MHpheFRtVjN5UkRTZG5KM1JLLTdKemhMRHNBczZKNzZvbkJuUWFQVkl0UW5OSWdYZDRhVVByVHA3WU9EdHd1NHQ4dVdHbGEtVHlSTEI2SlloZUh6ejNidXFDMUsxMzNwMFhCUDFsTE1IeVE2MWNrU01kZW51OUJ4ZTRwWWp2cnNhb1pUZjlIcnI5M2hyaVVKZW5lcGY?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CSCO** | **26.10** | **7.48** | **19.44** | **24.40** | **386,872,410,112.00 USD** | **29.90** |
| ANET | 48.83 | 13.99 | 40.67 | 58.50 | 230,103,482,368.00 USD | 39.37 |
| FFIV | 26.25 | 4.66 | 18.84 | 13.30 | 18,711,476,224.00 USD | 37.41 |
| HPE | 14.54 | 2.13 | 8.54 | 50.30 | 58,759,401,472.00 USD | 107.84 |

Peers fetched as_of: 2026-11-30; CSCO reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-17
- Revenue (latest available single quarter): 12,844,000,000.00 USD; period 2018-04-29/2018-07-28; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 4,552,000,000.00 USD; period 2026-07-26/2026-10-24; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/858877/000085887726000185/csco-20261024.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeVdES3JpTV9uZUx1M1Nta2hIYjNkOWc4bHgtRFJYTG1vRlg1ZEZUbS1kb1ZFOGk0cDdIbTJ0MmN2dGdZaWJ3dXhxc3JiejlBQnJXamxrc0RjWVJxTHFldmdnWDkwZWlHTV9rWUZ3OFVLSmFvM3YyUHQwcmNMVi10cElYeHBnU3RIQWxV?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNUk9YVjFFWXFMZjJoTWp6U25KdnBYX3AtZEhtWjZmYThacUpnMTFGSWZlLWpZdHdNR1FYMmdMMlduWVNRdDBFYnBKdFBVaE1GY2dOWFBEenNKZ1JQWWNqaWt6ODdjSG5Zby1aYXJJTVB0aXR3U2RPV2tEYWpua3p2bFU4Yy1JYzlWXzdIbjRKYmlGNnJ5d1JlYm5WVlJsWWtwY0lJM2hfOXRzNmIw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNc18yM2ZlYVBYcEtPRTRHTE5TQ05STHR4YllRV3YzeVdOdktWeG1uNlBQYTE2dTlyb1JiTGZWWlVfUXNIUzNGZXlNckk1TDA0VnJsS2dLUTFzWGZiODJNTHZsS1VVVWVXRlA0dGwtVTNMdkwxVHlRVnpISVFDV0dZLUg1WFlrZWM2MHFjLWVLSVpCTlZXVFZlQlc2NXNSdkZ3aUFXUlI4clQ5Nk5q?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxOYWQwYmJ5a2plUENjZmVDMFFoemhxWnRHYTd1Um5xamxIbHM1TGJfVEdXaWJycFluY1A4NUhEM2FqNVgyQnQ1YUtiVUs2VHBESkk1UHFUOWJUZU92cVUwSXc1VEN1aHF4ODFnOGxhWnhReDlxdzN1R1NyeGJ1Vk5Dd3BteDZEbzBrSlJTbWpPN0s5dw?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNblpEQURxbGlHZkNyTVVzNGpzQkhGQlJDYUpoend5OGJzY1F3M1JFeDVMQkxZYjE1VkFXbmRjUzlNOHFmZDhvSVoySFltcjZJSmlRcGdtMEtPTXZfWEFYYlNVVXRvbTNURE44dmJVNmIxU3BiQnBtVTN3c3REYTVBc3ZrNTVKcVE5RGczWmxR?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxNUVZHa2h5enhncnBlMmo2dU4wMWdudEF2NHQ5YzhLYndHVXp1MHZ6Zk5sVkltWGc2V2NKa1c0U2Zlblo1NDF2MWlLSW43cXM3d2JSQ095c0NpeXBUWnJvU0ZrOEZVSjJjVUlXZkZKalV0YkdNdGkxWGdZOTAwZmZDbHJkM3FKY0prdHZGb0x1Q3Y2ZjhyOUlKRndzeGNkZHNJY0xrRlFXTFo2M3VXNmlTTVduZFVGQQ?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPYjJJTmVsSVM2Y3ROQmh3REJfZDBfSGE2R2wzQjFyT0tjYVlmRkI5RWdZSktRYzhvSTE1d3BBVFBHV1I2VnZuNTZsd09lVkI3ZmNjcDIxc0VQWnlfMHktM0dORDdsNlliM3RLQS1SMW40M0x1eFBacXdWVWE5SnBOUkdtSWJwa0dtMXZhOExuZTRvMHVpbUtkdVZ4bWZTYVNxam1FdkdKSTZhbDNNR3VfWTZ3ajlUekloZC1oNmpTMNIBxAFBVV95cUxNSDVBRjFLNnEtUWpzMV9sbGJmRmRCZ0VhMTJJNEdhYnh5WFVyams1TVdBcnVsVEZfVndEcXk4RmxfZTNLbDF0SXFreWNpZTNsVlIwS1dnWVhVSWVPWEFQNEh6aXkwUkl6M3c2cWwySjRpUHBLS184OV94SG9ld1FSMDFncU81dkJNZ2o5N2l2Vm11VkMyZzBxWEhiSEdSMXFJd3dBaHVqYWU2R0ZjaEk2OEFoNXN6TkwwVWtuVUlXbk5GMk54?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPYnNXdThUXzRUM1hvZGIzVDc4Vl9sWUQtV0FhX1RnSy01QmJkT1J0MEo2T0xxNjVfWDRIb1ljcm9sODEzV2JBZzNHaG5oZUJnbzF6d3d1ZWpzZTg2R3VsOEE4NGRiOEgxeU9RdU1Jc2JNZEItdXB2MGRkMHRLXzRtVkh2VjRMYTEtdkF6c3V0TFBESGx5aTFsNmF2VU1Xc3lWM3NVUVRDQVR5a2VQRnYyUXYtNVZJOGtWcWUxSHF3?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQLU5oTGk2T2ZjMVl1SmdTYnUwZGY1bWZxcDFvNjdXZ09WNU9RX1dpV21TV24wZ1kxLVprZ2VUNWdneUhQSk14U2tZa1p3SU0xemNrRmlDUUN4QVI5VWNDLXlzX3NvOHFZM3EzT3BVTjlkV21Yd3JHX3BjY1RXNGJ1d3BQdmVSZ2Z3NnRfX0llSVpibG9VSUpJNVdkclNhWnRqZnR4V0RmZHgxOEQwMFRtY2VTTzA3Rm1adEw0bE92MkFTMjB5UTdNd3pBdXlFVmM?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxQTlB1aWlkZlVUd1pFYkpGVzhlaDUtWEs1MHhyZlVQUkV4bkRjdWRLbmdLME1McGRvNDIwMFgtVkVqcUhHOGhocDZsX2l5SExvTW1iY3pGRzRNamVFcDZWZ2xuREN6aTN4Sm9tcEp2M3RDRmhfbUdlZXhBS0RFREcwZGJjVmN0Z0g1TnFRSg?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxPNmtuOUl5ZWxWV19vSUg2TE9VZWYzMjFFMFhrZFhRT2xWYU9FMzExMDBhVkxCWWdaWVhJdm83cXltQWVSa3FjTnp5ck8zbTZvNndrYW1Gc3BOb1MtRnUyVmlnYXVycXBwNTV3by03OEZhSldmUExpSENoVHktdWVIaHd3WFIySlE1RTBCNjFnWG9YWXJtblExak0xZDdzaWR3bEJPTVcyTUtHRjdIdGJ6Wg?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPcWtVS2Jpckh1NDZ0Q01FNWpHMHhpOHVkWm5kODFXOEZubTV2MHpheFRtVjN5UkRTZG5KM1JLLTdKemhMRHNBczZKNzZvbkJuUWFQVkl0UW5OSWdYZDRhVVByVHA3WU9EdHd1NHQ4dVdHbGEtVHlSTEI2SlloZUh6ejNidXFDMUsxMzNwMFhCUDFsTE1IeVE2MWNrU01kZW51OUJ4ZTRwWWp2cnNhb1pUZjlIcnI5M2hyaVVKZW5lcGY?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
