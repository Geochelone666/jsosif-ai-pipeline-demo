# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:24:12.188137+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 3, 'ai': 13, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 10 named publishers; 0 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 322.3100 |
| Return 1D (%) | -0.2013 |
| Return 1W (%) | 1.7842 |
| Return 1M (%) | -4.3704 |
| Return YTD (%) | 1.9544 |
| Return 1Y (%) | 4.9309 |
| Annualized volatility (%) | 23.0756 |
| Beta vs SPY | 0.7607 |
| Max drawdown (%) | -15.4717 |
| Sharpe (rf=0) | 0.3840 |
| Downside deviation (rf=0, %) | 16.7251 |
| Sortino (rf=0) | 0.5298 |
| Historical VaR 95% (1D, %) | 2.4568 |
| Historical ES 95% (1D, %) | 3.3659 |
| Correlation vs SPY | 0.4953 |
| Tracking error vs SPY (%) | 20.3662 |
| P/E (trailing) | 13.52 |
| P/B | 2.44 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 12.55 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 333.8867 |
| Close vs MA50 (%) | -3.4673 |
| MA200 | 323.0932 |
| Close vs MA200 (%) | -0.2424 |
| RSI (14, Wilder) | 42.8712 |
| MACD (12,26) | -5.3297 |
| MACD signal (9) | -3.9510 |
| MACD histogram | -1.3787 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 322.3100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2013 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.7842 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.3704 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 1.9544 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 4.9309 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 23.0756 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.7251 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.5298 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.4568 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3659 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4953 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.3662 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7607 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.4717 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.3840 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.5508 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.5197 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.8712 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.3787 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.4673 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.2424 -> Slightly below the moving-average trend level.

## TAILWINDS

### JPMorgan Chase & Co. (JPM) Outpaces Stock Market Gains: What You Should Know
- Summary: JPMorgan Chase & Co. (JPM) Outpaces Stock Market Gains: What You Should Know
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQa01VV2lJTWEyWm1WRTJGZnA4eUQzQUhrUFRLZ1ZETmQ3NnJ1RFdrTnBzQ1BoZVpSelUyZUNaM0JUblpBUHhvRG9FZ0NxYmNjYThCQjRIby10V09SQURmWFFvNmRqV0k5TUQzR0JqbHdkWHg2R0JHNW5hYVVMWnlnLUtLX1Z4MXltRjFDejRwRWFWeEdMMDhQTUVOYw?oc=5>

### JPMorgan Chase (JPM) Stock Still Looks Like A Bargain On Its 122% Run
- Summary: Stock appears undervalued, suggesting potential upside.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPQzVkNFFCMi1sUzRfQkxuRzdhLWRjaGw2N3N6ZEY3OU9EX0JLLUNRQktEekxYM1JmUlc3TWFGaXZFY0ZlbjNtdHoyVTc4WTdyaDl1eVFkVUlacXFSMHYwNWxNYjlVUTM3WHBjbVBiUnFRRlJoTWlWamF1UlROZVkzbGpwMTlLLUh6V0hJa1dZVlNqdVdER2xFOS1Xbw?oc=5>

### JP Morgan Chase & (JPM): Structured note tied to S&P 500 with 24.5-month term
- Summary: JPM offers a structured note linked to the S&P 500 with a 24.5‑month maturity.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOaGNpaVF1VXJKY09Cc1Y5cUMzUkwyY2s1VjdaSmJyTHZ2dTRzLVVTN0hiRFJZWVV4OFQzdkI2c1k1am1fZVlOMVFlVmxrV3FaRW8tM0N0MHVISGRKNGRKdXNCbFFOU0JsRk8zNFMzdnpFb2V2cE5Zc3FqU3JWSmptZTRXcklhYW1ieGJB?oc=5>

### JPMorgan Chase & Co. (JPM) is Officially the #15 Stock Among Hedge Funds
- Summary: JPM ranks 15th among hedge fund holdings, indicating strong investor confidence.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPaC1vakNmTGU1RHM4SFFqUFpkd0pfNXdhRHp2QWNBbWMtMmo4X0tONVhkbWMzRkIzWFF0MXRZbnRUdEs4NnZpNDR0UGVWenYxb24tV3RSLXhEZnBTdUEyeTFOQ2x1aFNuR2pVQ1lQYjV3dUd1bXQzWF8yZnBJa0Ywcm13NTE5OXNXeXN3OExoV3luM0xJZ2NKXzA4VlExQQ?oc=5>

### JPMorgan And HSBC Complete First Digital Gold Trade
- Summary: JPM and HSBC jointly execute a digital gold transaction, expanding their digital asset offerings.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPX3B5eHBMTHN2ZmZadjE1NnZTUzJmdDBzaE9nZWxQVHpJMENCN0paUjBxZmRFdElEN3NpUjV3dU8yTmY0eTlwUDViWWEwZjg4RzdPTDJpYUh1Wi1VWkdtMGMzY3dHX2R4ZlVSTEJRQmU3LW1FeGdPdmdoM1JKMHVtMElIcnN3dUUwTGl5dTRab2V2MDVkcnlDdWNxY0N0bm96WmlBbkk1ZnBBZw?oc=5>

## HEADWINDS

### JPMorgan Chase & Co. $JPM Stock Position Lowered by Worldquant Millennium Advisors LLC
- Summary: JPMorgan Chase & Co. $JPM Stock Position Lowered by Worldquant Millennium Advisors LLC
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxOZzJac3VIbGtIRXptTF94b3JiZ0FBYUx3UXpHZnRQY1BGMGxucHNWYUEwbko4aVpmWU9fbWU1dDUzWi01aG5TNEFuTkt6STNkSlV2Y3Z6UU14YkthZDY5WnZnaDhmaUJrTEgzYUxTS2txU1Ita0ducjl2X054SGZ0ZkprMWNFc1h4dkRHNWZjcVE3bU05S29Lc2x3MTZCTnk1cUlHTzlhNFVjUTBVYUs3d0pjZ2Z2RkFrdGlHeExNQ2tBLVFRSms0b1R6cUdfbWZMcGxzM2ZRY05teUk?oc=5>

### 83,776 JPMorgan Chase & Co. $JPM Shares Sold by Caprock Group LLC
- Summary: Caprock Group LLC sold a large block of JPM shares, indicating potential market pressure.
- Date: 2026-11-29 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxQLU9aUkFVeEsxTUhIM0ZkQnp5bnRQRG5IcmRObFNCWWMtUEFwSEVvRmhXekdtNl9XYVRvbVlkYWo3VDFZUWNyRWdKTGMwdGttdkp1YTNvdmh0dHdfRWEtMTJOSnVOTXNQYzE0a3BDOF81UFBaQkJibW5ieDVXVW11Q3B3c2VwQlFEaVE1ekwybnQyNTFPdzhaYm5PTjZpbDYtU09aSjBpWmdaRnh2Y29kRC1yTUtFd1hISExUcE5R?oc=5>

### 83,070 Shares of JPMorgan Chase & Co. $JPM Acquired by Cavanaugh Group Inc.
- Summary: Cavanaugh Group Inc. acquired a significant block of JPM shares, reflecting investor activity.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxPZVZydE1BM3k3RnBJNS13bUlXMTdCU0tkUmc1TV9SczgtOG9hUXRROHJHWHN3Z2M2b1c0aWxmUC1CVWZwbmxGdDJacVZtam02dmRpalBaTm1DeFhkRlF6aWJBVFhrbGl4OWNvMEdDR1RWcE1mdjRRaTF4T1NBQm1wZFFGTkxTRGxWWUJNZzBDbmdVZDNuaC0yWVIxY0lIY1c2SDhJUnlpUUxRc0VENUt6TVNZcjgyMjRWMW5iendOY0xiX0hIdDUxNmpn?oc=5>

## CATALYSTS

### JPMorgan Chase & Co. $JPM Stock: Healthcare of Ontario Pension Plan Trust Fund Cuts Holdings
- Summary: JPMorgan Chase & Co. $JPM Stock: Healthcare of Ontario Pension Plan Trust Fund Cuts Holdings
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxOaXV0eDZRMHNLQ0dKXzFNTExCc0wwc0RqQl93cjcwNThrYThGbi05eHhpQU91Q1NTQmx3eVpUSHNVRVpLZEhfaWVYUFpNVzYtdHhpc0ZIb0k3TU5QcGJRSGVRV20tZDVtTmgwTERvb3V6M25oX2d4Y3pPbk1yWGNkUVIxdTV5RUw1REVWMDF1TmVYcUh1WTJWZTloNnEzZjMtal9ZNDRxSWpqVGhfUGR1YjF2UUZ2cllicEFYbHo3UmJmVktfUURCU2xjUHZsTXJUdm1ubDJ5Q2RGZkZlV0RqV25n?oc=5>

### Is JP Morgan Chase & Company Stock Underperforming the S&P 500?
- Summary: Analysis of JPM stock performance relative to S&P 500.
- Date: 2026-11-28 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPN2hxQk1zbDBGYi1zWnJ4aDlZRmRHdWFURUQ0aC1zTnNrMHljMy1sUktWWFhfa3BCR0xvaDZveUxZVkdDRUNES0dNczg2OXZzNnphb3BIYUdVS2JCeHFqV29IUVdVN2xTZkhBdXdFZDlGdzNiVWNwUS1YMnVmeUZJTk85R0pCTTFaUkppS2UwQUdnaDM0X0JyRUtjOHZTQ0o1THlFR2VUOA?oc=5>

### JPMorgan: A Sector Sell-Off Left It Priced At The Floor (NYSE:JPM)
- Summary: Sector downturn has pushed JPM to lowest price levels.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQVXBIdEQwcjBQOTdSVHFCTGoxWGNXbGlaN2hpcmlQcEo0WGlIRTJqZnM2dGlVT0NaT0lkem9Zc0d0N3dFX2ttdXFSOUhjMENCTlNUQ19XZVBFV25vNUh2M2Fab1pBcTAxQVhnbHlXVXNTZERheE5wY21fTjhHN2I2QXdmOGZIYm5CR1ZqYmdmY0RaZzVxZ1o0MDJuOA?oc=5>

### JPMorgan Chase (JPM) Issues Fresh Bonds, Is The Stock Still Undervalued?
- Summary: JPM issued new bonds, raising capital and potentially affecting valuation.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQMWxyb2k4QmNJakNGQ0RWVTBwb0F2azRSeS1MaHNZX2ZKV2Jzd1hfVE9GTHdoLVpBeTNPUFdHQmtnLTMtZWZELTBBUnFMTkVkU1FmZWJhUWIzel8yVTBkdDkzUHVkWExtTXczU2ZMdnV0bXVvbmJaendsNEU1OVhqU2NkeUhyVjJ2TlRoWGZBYmE3NDRESEtXaVZyRmg?oc=5>

### JPMorgan Chase (JPM) After Its Bond Sale, Is The Undervalued Story Still Intact?
- Summary: Post-bond sale, market questions if JPM remains undervalued.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxPYzg1MFZlV3dSWFBxd2FNNllVeVM1NkRITVpiNnFKY0tTRFZrbkQtR1E1YVpnMXVSQWRWSTNlbmNnN2gwVDJITFRDQ2xHcThQLXVYQnNKZGlvZXhaZnRnNzBGQ09jTlhnUlNrWkV0aExobzA1UlNlR0g1ZUxYT3lYd2Z0TThVaTZUMVJ1YlZQdl9odGVrUGh1dDNPdkM4elI1Y2lmWDMydmphemRtWnpiYjNMWllTVFIxVlUzLVdXcDlaWUpHbUHSAcsBQVVfeXFMTV9zNWNuMDQ5cXJZaDg3UVRiY1BxV0Z6VndMUDBqU1Q3cWl6bFVmWjJ2SHBvOE1nRVUxTGJyNHNoeG5RYmlIZ1VWZWw5MXdzU3cweWVkWmhKT2xiVTBOYkFhSGUtek01bExwbmg1MUJCYk5XcjlzQmdxR2tFR2dSWmFtU2QwNGc4SUxhU3pKNlJxRU1zRmk5YThPcFhZMEVKR3dsMXpqREJaeVlWRGpabjE2THBiQncySGlQT3U5TkJIblFROGJHZF96S28?oc=5>

### Citigroup, JPMorgan Reportedly Shop AI Loans as Risk Shifts - JPMorgan Chase (NYSE:JPM)
- Summary: JPM explores AI-driven loan products amid shifting risk landscapes.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxPMG1yQWdEVVdqYWxkQ2FsWm9EbHpjdmF5RDQ5aXNxR2gwUWVFN25nVnZ2QTJFNHFnU0ZrREQyYlpfWUdicE9lSEY5ZGd4TzM4Tjg0SFlTRENYX3lIOWd1R0lHQnZ1dVBfeThUSW9LQURFSGJ6NklJZ2pvcnhJMXprNEYwYjFnV2JRdW5QVjlrU3VOUFdMMmRYVktPS1dMcDNESTJsQzVMS2hWNWtROGlSNnNOV011bjRxVW5saFhVQ2hURjB6N2xub0dQaWg?oc=5>

### JPMorgan, HSBC, StoneX complete first digital gold trade in London (JPM:NYSE)
- Summary: JPMorgan partners with HSBC and StoneX to launch a digital gold trade platform in London, expanding its crypto asset offerings.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQWnZJeTlaTFFpSS0xZXlZSENJVTM5Z3Q0Wm52NF9ia2RfZ3c1YTViNzBQSE1TUWs2amFWVXl3VjFFVmRmWk8tS0hIVFRWTG02a2hSTmJTSmVjZHU5STZJSHhmNFM1VnV4enBoTUlKajdMdGNsRUhUVWpuZFFzUi0zS3otSEdVeEVCUEZQU0VWNXlTSFhwcm9ueTJfMVpZTnQ4Tng2cg?oc=5>

## RISKS

### JPM: SEC Form FWP filed by JP Morgan Chase & Co.
- Summary: JPM filed a Form FWP with the SEC, potentially indicating regulatory concerns.
- Date: 2026-11-27 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNU25ZcElvREZ0N0k0VzNVMlZtYTBZekFNVDgtdjd0cGlNSEtpVTE0bU9Tc0hUeHNmNWNLazRuZnE2RmNLZEV6NUttNTM1MjNCejByVUdtMmdUWjRxUmVjVlZ6U1pqVzhOSnZkamFkTzN2amo5TENhX3h0X0k5OGhWSmRyd29fYVNMall3?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **13.52** | **2.44** | **N/A** | **10.20** | **855,929,520,128.00 USD** | **4.93** |
| BAC | 11.47 | 1.24 | N/A | 3.40 | 335,626,174,464.00 USD | -7.41 |
| C | 11.20 | 1.01 | N/A | 8.00 | 193,857,552,384.00 USD | 15.39 |
| WFC | 11.29 | 1.54 | N/A | 0.40 | 244,320,600,064.00 USD | -3.06 |

Peers fetched as_of: 2026-11-30; JPM reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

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
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 24,246,000,000.00 USD; period 2014-07-01/2014-09-30; fiscal year/reporting period 2014/Q3
- Net income (latest available single quarter): 15,305,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/19617/000162828026069523/jpm-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimwFBVV95cUxQa01VV2lJTWEyWm1WRTJGZnA4eUQzQUhrUFRLZ1ZETmQ3NnJ1RFdrTnBzQ1BoZVpSelUyZUNaM0JUblpBUHhvRG9FZ0NxYmNjYThCQjRIby10V09SQURmWFFvNmRqV0k5TUQzR0JqbHdkWHg2R0JHNW5hYVVMWnlnLUtLX1Z4MXltRjFDejRwRWFWeEdMMDhQTUVOYw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPQzVkNFFCMi1sUzRfQkxuRzdhLWRjaGw2N3N6ZEY3OU9EX0JLLUNRQktEekxYM1JmUlc3TWFGaXZFY0ZlbjNtdHoyVTc4WTdyaDl1eVFkVUlacXFSMHYwNWxNYjlVUTM3WHBjbVBiUnFRRlJoTWlWamF1UlROZVkzbGpwMTlLLUh6V0hJa1dZVlNqdVdER2xFOS1Xbw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOaGNpaVF1VXJKY09Cc1Y5cUMzUkwyY2s1VjdaSmJyTHZ2dTRzLVVTN0hiRFJZWVV4OFQzdkI2c1k1am1fZVlOMVFlVmxrV3FaRW8tM0N0MHVISGRKNGRKdXNCbFFOU0JsRk8zNFMzdnpFb2V2cE5Zc3FqU3JWSmptZTRXcklhYW1ieGJB?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPaC1vakNmTGU1RHM4SFFqUFpkd0pfNXdhRHp2QWNBbWMtMmo4X0tONVhkbWMzRkIzWFF0MXRZbnRUdEs4NnZpNDR0UGVWenYxb24tV3RSLXhEZnBTdUEyeTFOQ2x1aFNuR2pVQ1lQYjV3dUd1bXQzWF8yZnBJa0Ywcm13NTE5OXNXeXN3OExoV3luM0xJZ2NKXzA4VlExQQ?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPX3B5eHBMTHN2ZmZadjE1NnZTUzJmdDBzaE9nZWxQVHpJMENCN0paUjBxZmRFdElEN3NpUjV3dU8yTmY0eTlwUDViWWEwZjg4RzdPTDJpYUh1Wi1VWkdtMGMzY3dHX2R4ZlVSTEJRQmU3LW1FeGdPdmdoM1JKMHVtMElIcnN3dUUwTGl5dTRab2V2MDVkcnlDdWNxY0N0bm96WmlBbkk1ZnBBZw?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxOZzJac3VIbGtIRXptTF94b3JiZ0FBYUx3UXpHZnRQY1BGMGxucHNWYUEwbko4aVpmWU9fbWU1dDUzWi01aG5TNEFuTkt6STNkSlV2Y3Z6UU14YkthZDY5WnZnaDhmaUJrTEgzYUxTS2txU1Ita0ducjl2X054SGZ0ZkprMWNFc1h4dkRHNWZjcVE3bU05S29Lc2x3MTZCTnk1cUlHTzlhNFVjUTBVYUs3d0pjZ2Z2RkFrdGlHeExNQ2tBLVFRSms0b1R6cUdfbWZMcGxzM2ZRY05teUk?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxQLU9aUkFVeEsxTUhIM0ZkQnp5bnRQRG5IcmRObFNCWWMtUEFwSEVvRmhXekdtNl9XYVRvbVlkYWo3VDFZUWNyRWdKTGMwdGttdkp1YTNvdmh0dHdfRWEtMTJOSnVOTXNQYzE0a3BDOF81UFBaQkJibW5ieDVXVW11Q3B3c2VwQlFEaVE1ekwybnQyNTFPdzhaYm5PTjZpbDYtU09aSjBpWmdaRnh2Y29kRC1yTUtFd1hISExUcE5R?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPZVZydE1BM3k3RnBJNS13bUlXMTdCU0tkUmc1TV9SczgtOG9hUXRROHJHWHN3Z2M2b1c0aWxmUC1CVWZwbmxGdDJacVZtam02dmRpalBaTm1DeFhkRlF6aWJBVFhrbGl4OWNvMEdDR1RWcE1mdjRRaTF4T1NBQm1wZFFGTkxTRGxWWUJNZzBDbmdVZDNuaC0yWVIxY0lIY1c2SDhJUnlpUUxRc0VENUt6TVNZcjgyMjRWMW5iendOY0xiX0hIdDUxNmpn?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxOaXV0eDZRMHNLQ0dKXzFNTExCc0wwc0RqQl93cjcwNThrYThGbi05eHhpQU91Q1NTQmx3eVpUSHNVRVpLZEhfaWVYUFpNVzYtdHhpc0ZIb0k3TU5QcGJRSGVRV20tZDVtTmgwTERvb3V6M25oX2d4Y3pPbk1yWGNkUVIxdTV5RUw1REVWMDF1TmVYcUh1WTJWZTloNnEzZjMtal9ZNDRxSWpqVGhfUGR1YjF2UUZ2cllicEFYbHo3UmJmVktfUURCU2xjUHZsTXJUdm1ubDJ5Q2RGZkZlV0RqV25n?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPN2hxQk1zbDBGYi1zWnJ4aDlZRmRHdWFURUQ0aC1zTnNrMHljMy1sUktWWFhfa3BCR0xvaDZveUxZVkdDRUNES0dNczg2OXZzNnphb3BIYUdVS2JCeHFqV29IUVdVN2xTZkhBdXdFZDlGdzNiVWNwUS1YMnVmeUZJTk85R0pCTTFaUkppS2UwQUdnaDM0X0JyRUtjOHZTQ0o1THlFR2VUOA?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQVXBIdEQwcjBQOTdSVHFCTGoxWGNXbGlaN2hpcmlQcEo0WGlIRTJqZnM2dGlVT0NaT0lkem9Zc0d0N3dFX2ttdXFSOUhjMENCTlNUQ19XZVBFV25vNUh2M2Fab1pBcTAxQVhnbHlXVXNTZERheE5wY21fTjhHN2I2QXdmOGZIYm5CR1ZqYmdmY0RaZzVxZ1o0MDJuOA?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQMWxyb2k4QmNJakNGQ0RWVTBwb0F2azRSeS1MaHNZX2ZKV2Jzd1hfVE9GTHdoLVpBeTNPUFdHQmtnLTMtZWZELTBBUnFMTkVkU1FmZWJhUWIzel8yVTBkdDkzUHVkWExtTXczU2ZMdnV0bXVvbmJaendsNEU1OVhqU2NkeUhyVjJ2TlRoWGZBYmE3NDRESEtXaVZyRmg?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxPYzg1MFZlV3dSWFBxd2FNNllVeVM1NkRITVpiNnFKY0tTRFZrbkQtR1E1YVpnMXVSQWRWSTNlbmNnN2gwVDJITFRDQ2xHcThQLXVYQnNKZGlvZXhaZnRnNzBGQ09jTlhnUlNrWkV0aExobzA1UlNlR0g1ZUxYT3lYd2Z0TThVaTZUMVJ1YlZQdl9odGVrUGh1dDNPdkM4elI1Y2lmWDMydmphemRtWnpiYjNMWllTVFIxVlUzLVdXcDlaWUpHbUHSAcsBQVVfeXFMTV9zNWNuMDQ5cXJZaDg3UVRiY1BxV0Z6VndMUDBqU1Q3cWl6bFVmWjJ2SHBvOE1nRVUxTGJyNHNoeG5RYmlIZ1VWZWw5MXdzU3cweWVkWmhKT2xiVTBOYkFhSGUtek01bExwbmg1MUJCYk5XcjlzQmdxR2tFR2dSWmFtU2QwNGc4SUxhU3pKNlJxRU1zRmk5YThPcFhZMEVKR3dsMXpqREJaeVlWRGpabjE2THBiQncySGlQT3U5TkJIblFROGJHZF96S28?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxPMG1yQWdEVVdqYWxkQ2FsWm9EbHpjdmF5RDQ5aXNxR2gwUWVFN25nVnZ2QTJFNHFnU0ZrREQyYlpfWUdicE9lSEY5ZGd4TzM4Tjg0SFlTRENYX3lIOWd1R0lHQnZ1dVBfeThUSW9LQURFSGJ6NklJZ2pvcnhJMXprNEYwYjFnV2JRdW5QVjlrU3VOUFdMMmRYVktPS1dMcDNESTJsQzVMS2hWNWtROGlSNnNOV011bjRxVW5saFhVQ2hURjB6N2xub0dQaWg?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQWnZJeTlaTFFpSS0xZXlZSENJVTM5Z3Q0Wm52NF9ia2RfZ3c1YTViNzBQSE1TUWs2amFWVXl3VjFFVmRmWk8tS0hIVFRWTG02a2hSTmJTSmVjZHU5STZJSHhmNFM1VnV4enBoTUlKajdMdGNsRUhUVWpuZFFzUi0zS3otSEdVeEVCUEZQU0VWNXlTSFhwcm9ueTJfMVpZTnQ4Tng2cg?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNU25ZcElvREZ0N0k0VzNVMlZtYTBZekFNVDgtdjd0cGlNSEtpVTE0bU9Tc0hUeHNmNWNLazRuZnE2RmNLZEV6NUttNTM1MjNCejByVUdtMmdUWjRxUmVjVlZ6U1pqVzhOSnZkamFkTzN2amo5TENhX3h0X0k5OGhWSmRyd29fYVNMall3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
