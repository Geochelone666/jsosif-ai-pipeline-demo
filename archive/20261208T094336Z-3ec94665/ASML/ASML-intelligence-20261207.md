# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:59:06.546455+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 3, 'ai': 11, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/ASML** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 9 named publishers; 2 exact duplicates; 18 HTTPS source links; largest publisher share 27.78%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1333.5699 |
| Return 1D (%) | 0.7723 |
| Return 1W (%) | 1.3251 |
| Return 1M (%) | -6.3997 |
| Return YTD (%) | 25.4131 |
| Return 1Y (%) | 22.0355 |
| Annualized volatility (%) | 50.1229 |
| Beta vs SPY | 2.2101 |
| Max drawdown (%) | -36.1866 |
| Sharpe (rf=0) | 0.6132 |
| Downside deviation (rf=0, %) | 34.0661 |
| Sortino (rf=0) | 0.9023 |
| Historical VaR 95% (1D, %) | 5.0250 |
| Historical ES 95% (1D, %) | 6.6569 |
| Correlation vs SPY | 0.6680 |
| Tracking error vs SPY (%) | 41.5602 |
| P/E (trailing) | 32.81 |
| P/B | 1145.07 |
| EV/EBITDA | 1753.42 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 20.83 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1555.4955 |
| Close vs MA50 (%) | -14.2672 |
| MA200 | 1592.9810 |
| Close vs MA200 (%) | -16.2846 |
| RSI (14, Wilder) | 41.8751 |
| MACD (12,26) | -62.9606 |
| MACD signal (9) | -70.6526 |
| MACD histogram | 7.6920 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1333.5699 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.7723 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.3251 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.3997 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 25.4131 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 22.0355 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 50.1229 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.0661 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.9023 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 5.0250 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.6569 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6680 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 41.5602 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.2101 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -36.1866 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6132 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.8324 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 32.8142 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.8751 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 7.6920 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -14.2672 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -16.2846 -> Clearly below the moving-average trend level.

## TAILWINDS

### ASML upgraded by New Street
- Summary: ASML upgraded by New Street
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE1CQkYydlRaNDF1aDlFVV8zeHJraVdnUFVsUmJYbHVabGhENEFGQ2VucC1UdHczMG01VVVxcG8zUVJBN2h5R25GaXotRjhsQUdPMEtvODd5STBqX1NTSFRDcUhQMEVEX1p2aHpGTEVCTkR6dlg1M0RkcWpn?oc=5>

### Over Half of ASML’s Low-NA EUV Orders “Now Come From DRAM,” per SemiAnalysis. That Ties ASML to Memory
- Summary: Memory sector demand boosts ASML’s Low-NA EUV orders, strengthening future revenue.
- Date: 2026-12-06 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPY21pN3VpcGtBY2lBTG1rODFMY19DbEdjSEE3VG1yemlka1JPZjBvMm1TSUFtdGRlWVdSa1NMR0tKNlYyMUgtUG5xOUkyU1hYMGZNSUs4cnFlU0pHaHJqNm5FNFBSVVBORmlNcUV4Ni04ZmQ2TTR6OVRONU5ZVEhPUG1kRXlsNy1pRTZaU2tScHRzWWpuNVQ5Vm12VlhRendUUkNTZktpLW5vbVNsVUxTOFVZN3hMdklqQlpodzBMZEY?oc=5>

### ASML (ASML) vs. AMAT and LRCX: Can the EUV Monopoly Keep Compounding Through the AI Chip Boom?
- Summary: ASML’s EUV monopoly may sustain growth amid AI chip boom, enhancing competitive edge.
- Date: 2026-12-02 | Impact: high | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNUjZtdXV2bE1QOWRCWHp2aW1ReXQ2YVNGVDB4cmhkbXc3VENsdi1vWFdDRmJWbndsVFQ1S2YxQVV1dXgtSnRGeFNseWtOeGY2elZhbmRZa2FiSGZHZ21YUVlCcDBna0lYR3dWLU4xaVFiWkxTQm1nTmZoLWNpR09BbjBlb1ZZTXlvVVJBX3VnbUQ?oc=5>

## HEADWINDS

### ASML Stocks Fall 2.06% as AI Selloff Tests Its Sold-Out 2027 Outlook
- Summary: ASML Stocks Fall 2.06% as AI Selloff Tests Its Sold-Out 2027 Outlook
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxOTXU3SG1rOGlfYTVabDJlUTBWUTJSTEZybEhtSmZicGdHUFJsTXEyVEpaNjFSWUFYZUJmWHdSYUh0Rm43S0YxanVmbExxRHdMVjFjdjNLbEtxT2lGWURlY3dLZWpnSzNXX3VVTHc1TWllOFdFUXNnN2U1VHpCbTJpX0t3NTg4ME5iNHlrRE5tc29uOW1Uc3dka2xBbFlZVFV1SnNqVGxzWVFUM2M0d21iNkJqV1dydE9ZN1BNQ3F3eU5reTI2X3c?oc=5>

### Is ASML Holding (NasdaqGS:ASML) Getting Too Rich On Cash Flow?
- Summary: Excessive cash flow may signal overvaluation or inefficient capital use.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOWC1iQTd0X2RoaTlnbFh6Qm5peTFJbmF6VTd4eDZ5V1d1N1Q1anUxRVdNc3VTMkdCNGZubkFIejE2Y3NtdEhrVkphR1RlOTRPdElMTGhRTlRFbS1HelUxSzE1U0lDMXZROXRNeS1tUjlVcHFRbUZjV1pJM0JZRVB4YlhwUkJRU0JVei03VHoxNDQwdGV6S2Z0VEhxSl9na1hD?oc=5>

## CATALYSTS

### ASML reports transactions under its current share buyback program
- Summary: ASML reports transactions under its current share buyback program
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQdnZPcGJZOUxKUTVmbFdsUDM3aHpsX2Rrek5QU09WR2cxSkJrWmN3by1xMHJNNDhqOUNuVEg1REw5OV9qU3FmSzQ4U1o4c2p0MFFaT1Z5b19YMnVYeEpHVktYcm5hZ3ZnWWFyQXU0VzNBRGhYU1RKS0NrTGE1dVR0cy1NcFl5cnAxYkNIZXNsQUY3dw?oc=5>

### Taiwan Semiconductor vs. ASML: The AI Revolution Is Big Enough for Both. Here's the Better Buy.
- Summary: Analyst compares ASML and Taiwan Semiconductor, suggesting ASML as a better investment.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxOcTJQbXh1eW5EU0xZRjl4cFNxVWplWDhvdlNmNEJWQTM0alo0aGkwcEFwWkJGaE1HTXVVeUxrRldhUEcwWkFGeC10SzVaY3pvR0ZpWXNfcElqUkJ1YmhtU25pUnNyWERxLU93VUpnR0VWb2NSYmNpQmxpQ003Q0hpdjQ0dkJxR01FTGtoWmdJUGM0ZGFpV3FzakY5Q0I5eE9JdXdPRjRFYUpMc0hXWl9ucGJ5bUtaT1oyMzVVVG12cWNNaVI0UFoyeldydE4wZw?oc=5>

### Weekly Recap: ASML Q3 results and China sales limits advance
- Summary: ASML reports Q3 earnings; China sales limits progress, indicating potential revenue growth.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxOQWw3UUgwUmxCRTI5eEhZMmVvNDNTM2FLZDJ4RjRPQWc2SDR1UEpjQV9oTEFOazBObVNsZktJQ0RfWWZESVlMTHVVQkhsNVlrejFObU5FT2RBYmI4SDMxdWtxc3F2WmJ3Nm54YXQzNWNXNnBBejRlRHlwZFNBMUI0Z3RFMmFrLURpX0phRVBmbTVWMVQzY2dQMUwzQlFNSGh3a0xOVHRtQnpiNjdHMTNlc3hqc29nRWlRMlZ4QUV3?oc=5>

## RISKS

### ASML: The Company's Monopoly Is Under Threat (NASDAQ:ASML)
- Summary: ASML’s monopoly faces threat, potentially impacting market dominance.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQSXMwNnVpaW56cTE2bGc2LTl2U1M5MGlhRXZEc2pSYjBQMU5qSUkyNmF6RHMwQWhxRmlPTWpJZUd0d0dvMFZzRHA5RnAzdEpkUjFaN29wOUtad0E3TFRJcmdvTFRMRDV0Ni01dHR6MldHVkt5NjM4TVppMFQ4V01NTnVQclFzOHNydFRF?oc=5>

### ASML Can't Build Enough Machines. Is the Stock Still Worth Holding?
- Summary: ASML faces production bottlenecks, limiting machine output and potentially affecting revenue.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNT2hER3poa3VMbVk2cXZUSDhxLXJZUHA0ZG85bndKUkxfWmhlUE9nSWZ5XzVrOEx0UzBvV2tjc0VLMVRXaFkzVGl1SmZ3b3Q4cXJPNDhmNFpfSHF0aG9WSkJNcW94aXprOWhEM2wwT3BqYzVSYS1Rdi14NlU2a0hOSmtsUjVWOXpEWHJVRjBrZl9va0k0d3NFZ2ZTdzM?oc=5>

### ASML (ASML) Sees a More Significant Dip Than Broader Market: Some Facts to Know
- Summary: ASML’s share price is underperforming the broader market, indicating potential valuation concerns.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOdDBKQm9DMFFOLTJ2b2lyTlR4M3JlekMyNGYyZE1JUmgwTHd0eXgzRzRBUjlNOVRkT2ZjTkJjWU5IWVBCUjFtOWFtR1hCODNFdEpnTHI1U1Rtak9McWpkTHRqb21rUmlKeW84Qk5oZEpSb2p4ODBlSFlpM1JiYm9yOE11WlU5UVc1dV9kMHlELXhYVUVNR0lhV2tjYlI?oc=5>

### ASML's Revenue Likely to Fall Due to the MATCH Act: Reason to Worry?
- Summary: The MATCH Act could reduce ASML’s revenue by limiting certain sales or operations.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxORnFqR0ROV2l1ZEMwRENHZEhvRTQtX1duYnJqVlVBZld4eENtWGNSMklfY1VXRExad3ZNU3hhb3pfRkFKVXJ5T3VWTlc2YmNwa1RFNXRqcTJQeWsyZG1mLWpaa2gtUmxqeUtKX3JQQzJkclJnOFhOMDJwWWcxTHdIc2RKZE9WR2xsb1kwSQ?oc=5>

### ASML Holding (ENXTAM:ASML) Machine Delay Slows A Major Customer’s AI Chip Ramp
- Summary: Delays in ASML machines are slowing a key customer’s AI chip production ramp.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOT1pEd29RV0RxNV9nQVBKNHVydWJKcUo2Mjg3b3owdUlCbnVVcjNvdW0tWUVtY2ZLM0ZBaWR0NXBXanIyQkQ4Q0lJUDd6VDZmMF9maUZ3b1Z6b3VwZEY5SVN5dkQtalB3SmNBVWp5THdiQWM2RWRnV0RtS0p0M05LYVEta09pbUM4bjJOU21VQlZIbHc5cFlaOHhmZHQ?oc=5>

### The Bet ASML Holders Made
- Summary: Shares of ASML holders are positioned for potential gains or losses based on market speculation.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPb3JrcElydVdMMkVfRHRWMlVacjZhbEVfZTFvUndaR0U1MXkzb3Q0NmtrV2JfY3BtZnlJMHlkSHRDdVhMeVozVmVQR2dNdDhzTDh4Ymd2X01CWE8xdVUwbGxaZXF2SnNDRjA0LVlwbU5BTFBmZmhKWmFBNEtsWFM2ellTeXhoRjFqZUFCMHJjdU9OWDM4THAwaWdkcGJtb2pKcmdKQ3JBWVc1UQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ASML** | **32.81** | **1,145.07** | **1,753.42** | **55.20** | **513,981,513,728.00 USD** | **22.04** |
| AMAT | 24.73 | 9.48 | 20.53 | 53.10 | 247,650,009,088.00 USD | 17.03 |
| LRCX | 28.38 | 17.10 | 23.15 | 54.40 | 237,867,122,688.00 USD | 20.54 |
| KLAC | 30.54 | 28.01 | 27.95 | 28.90 | 182,649,257,984.00 USD | 16.03 |

Peers fetched as_of: 2026-12-07; ASML reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: N/A
- Filing date: N/A
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: N/A

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiekFVX3lxTE1CQkYydlRaNDF1aDlFVV8zeHJraVdnUFVsUmJYbHVabGhENEFGQ2VucC1UdHczMG01VVVxcG8zUVJBN2h5R25GaXotRjhsQUdPMEtvODd5STBqX1NTSFRDcUhQMEVEX1p2aHpGTEVCTkR6dlg1M0RkcWpn?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPY21pN3VpcGtBY2lBTG1rODFMY19DbEdjSEE3VG1yemlka1JPZjBvMm1TSUFtdGRlWVdSa1NMR0tKNlYyMUgtUG5xOUkyU1hYMGZNSUs4cnFlU0pHaHJqNm5FNFBSVVBORmlNcUV4Ni04ZmQ2TTR6OVRONU5ZVEhPUG1kRXlsNy1pRTZaU2tScHRzWWpuNVQ5Vm12VlhRendUUkNTZktpLW5vbVNsVUxTOFVZN3hMdklqQlpodzBMZEY?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNUjZtdXV2bE1QOWRCWHp2aW1ReXQ2YVNGVDB4cmhkbXc3VENsdi1vWFdDRmJWbndsVFQ1S2YxQVV1dXgtSnRGeFNseWtOeGY2elZhbmRZa2FiSGZHZ21YUVlCcDBna0lYR3dWLU4xaVFiWkxTQm1nTmZoLWNpR09BbjBlb1ZZTXlvVVJBX3VnbUQ?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxOTXU3SG1rOGlfYTVabDJlUTBWUTJSTEZybEhtSmZicGdHUFJsTXEyVEpaNjFSWUFYZUJmWHdSYUh0Rm43S0YxanVmbExxRHdMVjFjdjNLbEtxT2lGWURlY3dLZWpnSzNXX3VVTHc1TWllOFdFUXNnN2U1VHpCbTJpX0t3NTg4ME5iNHlrRE5tc29uOW1Uc3dka2xBbFlZVFV1SnNqVGxzWVFUM2M0d21iNkJqV1dydE9ZN1BNQ3F3eU5reTI2X3c?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOWC1iQTd0X2RoaTlnbFh6Qm5peTFJbmF6VTd4eDZ5V1d1N1Q1anUxRVdNc3VTMkdCNGZubkFIejE2Y3NtdEhrVkphR1RlOTRPdElMTGhRTlRFbS1HelUxSzE1U0lDMXZROXRNeS1tUjlVcHFRbUZjV1pJM0JZRVB4YlhwUkJRU0JVei03VHoxNDQwdGV6S2Z0VEhxSl9na1hD?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQdnZPcGJZOUxKUTVmbFdsUDM3aHpsX2Rrek5QU09WR2cxSkJrWmN3by1xMHJNNDhqOUNuVEg1REw5OV9qU3FmSzQ4U1o4c2p0MFFaT1Z5b19YMnVYeEpHVktYcm5hZ3ZnWWFyQXU0VzNBRGhYU1RKS0NrTGE1dVR0cy1NcFl5cnAxYkNIZXNsQUY3dw?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxOcTJQbXh1eW5EU0xZRjl4cFNxVWplWDhvdlNmNEJWQTM0alo0aGkwcEFwWkJGaE1HTXVVeUxrRldhUEcwWkFGeC10SzVaY3pvR0ZpWXNfcElqUkJ1YmhtU25pUnNyWERxLU93VUpnR0VWb2NSYmNpQmxpQ003Q0hpdjQ0dkJxR01FTGtoWmdJUGM0ZGFpV3FzakY5Q0I5eE9JdXdPRjRFYUpMc0hXWl9ucGJ5bUtaT1oyMzVVVG12cWNNaVI0UFoyeldydE4wZw?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxOQWw3UUgwUmxCRTI5eEhZMmVvNDNTM2FLZDJ4RjRPQWc2SDR1UEpjQV9oTEFOazBObVNsZktJQ0RfWWZESVlMTHVVQkhsNVlrejFObU5FT2RBYmI4SDMxdWtxc3F2WmJ3Nm54YXQzNWNXNnBBejRlRHlwZFNBMUI0Z3RFMmFrLURpX0phRVBmbTVWMVQzY2dQMUwzQlFNSGh3a0xOVHRtQnpiNjdHMTNlc3hqc29nRWlRMlZ4QUV3?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQSXMwNnVpaW56cTE2bGc2LTl2U1M5MGlhRXZEc2pSYjBQMU5qSUkyNmF6RHMwQWhxRmlPTWpJZUd0d0dvMFZzRHA5RnAzdEpkUjFaN29wOUtad0E3TFRJcmdvTFRMRDV0Ni01dHR6MldHVkt5NjM4TVppMFQ4V01NTnVQclFzOHNydFRF?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNT2hER3poa3VMbVk2cXZUSDhxLXJZUHA0ZG85bndKUkxfWmhlUE9nSWZ5XzVrOEx0UzBvV2tjc0VLMVRXaFkzVGl1SmZ3b3Q4cXJPNDhmNFpfSHF0aG9WSkJNcW94aXprOWhEM2wwT3BqYzVSYS1Rdi14NlU2a0hOSmtsUjVWOXpEWHJVRjBrZl9va0k0d3NFZ2ZTdzM?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxPVm1IQy1VTmYtbzJJVFBlbTVWeTR2cG1pdHZxY0JQc1B6d3I3eXM4QUJjb01GYk5lOGoxaXRrOXBRVXFuUDNvVk41NzBvNlNZWTBra1Eyemk5RTVwd0hCNHpjVXFMUjZUUHVNb1ViamppVVVrN2lDdnprYmpxZm9OWWtWMFdjNmJWR1d5TFVmTzJWbmZKazQwTVdmYmRxNXJ2b0VWR3lmSmduWldCS1E1eEZEVm5BU3ZKYU44Z0NVSy1YcGpXY3NFM0pZTDI1d0tqNTZHYjJ5bXJVdVFIQlhiZmNHSQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOdDBKQm9DMFFOLTJ2b2lyTlR4M3JlekMyNGYyZE1JUmgwTHd0eXgzRzRBUjlNOVRkT2ZjTkJjWU5IWVBCUjFtOWFtR1hCODNFdEpnTHI1U1Rtak9McWpkTHRqb21rUmlKeW84Qk5oZEpSb2p4ODBlSFlpM1JiYm9yOE11WlU5UVc1dV9kMHlELXhYVUVNR0lhV2tjYlI?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxORnFqR0ROV2l1ZEMwRENHZEhvRTQtX1duYnJqVlVBZld4eENtWGNSMklfY1VXRExad3ZNU3hhb3pfRkFKVXJ5T3VWTlc2YmNwa1RFNXRqcTJQeWsyZG1mLWpaa2gtUmxqeUtKX3JQQzJkclJnOFhOMDJwWWcxTHdIc2RKZE9WR2xsb1kwSQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOT1pEd29RV0RxNV9nQVBKNHVydWJKcUo2Mjg3b3owdUlCbnVVcjNvdW0tWUVtY2ZLM0ZBaWR0NXBXanIyQkQ4Q0lJUDd6VDZmMF9maUZ3b1Z6b3VwZEY5SVN5dkQtalB3SmNBVWp5THdiQWM2RWRnV0RtS0p0M05LYVEta09pbUM4bjJOU21VQlZIbHc5cFlaOHhmZHQ?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPb3JrcElydVdMMkVfRHRWMlVacjZhbEVfZTFvUndaR0U1MXkzb3Q0NmtrV2JfY3BtZnlJMHlkSHRDdVhMeVozVmVQR2dNdDhzTDh4Ymd2X01CWE8xdVUwbGxaZXF2SnNDRjA0LVlwbU5BTFBmZmhKWmFBNEtsWFM2ellTeXhoRjFqZUFCMHJjdU9OWDM4THAwaWdkcGJtb2pKcmdKQ3JBWVc1UQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
