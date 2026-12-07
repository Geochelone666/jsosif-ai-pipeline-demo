# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2026-12-06**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2026-12-06**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-07T06:03:48.863246+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 1, 'ai': 16, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261206T054233Z-9efaec0f/ASML** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 9 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 42.86%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1323.3500 |
| Return 1D (%) | -3.2794 |
| Return 1W (%) | -0.1863 |
| Return 1M (%) | -11.5585 |
| Return YTD (%) | 24.4519 |
| Return 1Y (%) | 19.9428 |
| Annualized volatility (%) | 50.0597 |
| Beta vs SPY | 2.2178 |
| Max drawdown (%) | -36.1866 |
| Sharpe (rf=0) | 0.6138 |
| Downside deviation (rf=0, %) | 34.0116 |
| Sortino (rf=0) | 0.9034 |
| Historical VaR 95% (1D, %) | 5.0034 |
| Historical ES 95% (1D, %) | 6.6569 |
| Correlation vs SPY | 0.6686 |
| Tracking error vs SPY (%) | 41.5141 |
| P/E (trailing) | 32.56 |
| P/B | 1136.29 |
| EV/EBITDA | 1739.97 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 20.87 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1563.6570 |
| Close vs MA50 (%) | -15.3683 |
| MA200 | 1593.6260 |
| Close vs MA200 (%) | -16.9598 |
| RSI (14, Wilder) | 40.7820 |
| MACD (12,26) | -66.3504 |
| MACD signal (9) | -72.5756 |
| MACD histogram | 6.2252 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1323.3500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -3.2794 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.1863 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -11.5585 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 24.4519 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 19.9428 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 50.0597 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.0116 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.9034 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 5.0034 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.6569 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6686 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 41.5141 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.2178 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -36.1866 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6138 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.8733 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 32.5627 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 40.7820 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 6.2252 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -15.3683 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -16.9598 -> Clearly below the moving-average trend level.

## TAILWINDS

### Over Half of ASML’s Low-NA EUV Orders “Now Come From DRAM,” per SemiAnalysis. That Ties ASML to Memory
- Summary: Memory sector demand boosts ASML’s Low-NA EUV orders, strengthening future revenue.
- Date: 2026-12-06 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPY21pN3VpcGtBY2lBTG1rODFMY19DbEdjSEE3VG1yemlka1JPZjBvMm1TSUFtdGRlWVdSa1NMR0tKNlYyMUgtUG5xOUkyU1hYMGZNSUs4cnFlU0pHaHJqNm5FNFBSVVBORmlNcUV4Ni04ZmQ2TTR6OVRONU5ZVEhPUG1kRXlsNy1pRTZaU2tScHRzWWpuNVQ5Vm12VlhRendUUkNTZktpLW5vbVNsVUxTOFVZN3hMdklqQlpodzBMZEY?oc=5>

### ASML (ASML) vs. AMAT and LRCX: Can the EUV Monopoly Keep Compounding Through the AI Chip Boom?
- Summary: ASML’s EUV monopoly may sustain growth amid AI chip boom, enhancing competitive edge.
- Date: 2026-12-02 | Impact: high | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNUjZtdXV2bE1QOWRCWHp2aW1ReXQ2YVNGVDB4cmhkbXc3VENsdi1vWFdDRmJWbndsVFQ1S2YxQVV1dXgtSnRGeFNseWtOeGY2elZhbmRZa2FiSGZHZ21YUVlCcDBna0lYR3dWLU4xaVFiWkxTQm1nTmZoLWNpR09BbjBlb1ZZTXlvVVJBX3VnbUQ?oc=5>

### ASML (ASML) Sees Strong Demand Visibility Through 2028 as AI Drives Chip Investment
- Summary: ASML forecasts robust demand through 2028 driven by AI chip investment.
- Date: 2026-11-30 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNelloZ1NuVGQ3Y3dVRGloUzBUU0FfbzRQZkctcTVma2VSUnVmMnlWODd6dGJIQS01ZVVwYzR1Qng1Q2RLWGYxaHRrTXFRM0VuemdGbkxuNzZwaFc4dXNfb09ONWhkV3NiVllVTS1heERGTndLaExJUlR0ZTE1X3pUVjlQcE16TFFSTllNWlE0dzRHY0gzN3lZaw?oc=5>

### ASML Into 2027: A 20x P/E With Customers Lined Up For 2030 (NASDAQ:ASML)
- Summary: ASML's valuation outlook improves with strong customer pipeline to 2030, boosting investor confidence.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPRktWWWt3M1p5SUc4Qm5ET3BjU1hWeXY3aXZoY1JLTGZ0cmZMY04yaGpmMTJLNjEzTk1vRTFoQWoyRi1pOWh1ZmE4TkJ3aUpYZ1VMM19YbjhIYlYxYm1mWWhWOVl1UUJfQjlTT0R0aUN2eHIyekRKRkxYQWFPRkZYcXNhZnRpdHFfWjZyb25LQk92NlhySDc1ZUFmU3VVdw?oc=5>

## HEADWINDS

### ASML Stocks Fall 2.06% as AI Selloff Tests Its Sold-Out 2027 Outlook
- Summary: ASML Stocks Fall 2.06% as AI Selloff Tests Its Sold-Out 2027 Outlook
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxOTXU3SG1rOGlfYTVabDJlUTBWUTJSTEZybEhtSmZicGdHUFJsTXEyVEpaNjFSWUFYZUJmWHdSYUh0Rm43S0YxanVmbExxRHdMVjFjdjNLbEtxT2lGWURlY3dLZWpnSzNXX3VVTHc1TWllOFdFUXNnN2U1VHpCbTJpX0t3NTg4ME5iNHlrRE5tc29uOW1Uc3dka2xBbFlZVFV1SnNqVGxzWVFUM2M0d21iNkJqV1dydE9ZN1BNQ3F3eU5reTI2X3c?oc=5>

### ASML Holding (ENXTAM:ASML) Machine Delay Slows A Major Customer’s AI Chip Ramp
- Summary: Machine delays slow a key customer’s AI chip ramp.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOT1pEd29RV0RxNV9nQVBKNHVydWJKcUo2Mjg3b3owdUlCbnVVcjNvdW0tWUVtY2ZLM0ZBaWR0NXBXanIyQkQ4Q0lJUDd6VDZmMF9maUZ3b1Z6b3VwZEY5SVN5dkQtalB3SmNBVWp5THdiQWM2RWRnV0RtS0p0M05LYVEta09pbUM4bjJOU21VQlZIbHc5cFlaOHhmZHQ?oc=5>

### ASML Can't Build Enough Machines. Is the Stock Still Worth Holding?
- Summary: Production capacity constraints limit ASML’s machine output, raising supply concerns.
- Date: 2026-12-05 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOXzk0d2xOTThzZ3BpUzZ3OWFublJYY1doeExhSGw5eENONGZabGFMNnY3SEh6Y2FDbUpvVE1jWDgtUUNtUHozOGpYMmV6SUJGZ21oMVZZVDN1WHFSRlZXVWdGdXI0Q3BSczJ2U09KOWl1aEtZQWhWQ0sxREhpOEZBUk9LOThfcFFqNHE0ODVObUs5ejFWMmFQQktrcjJuS3lPU25VQjNlVHN6dHhz?oc=5>

### Is ASML Holding (NasdaqGS:ASML) Getting Too Rich On Cash Flow?
- Summary: Excessive cash flow may signal overvaluation or inefficient capital use.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOWC1iQTd0X2RoaTlnbFh6Qm5peTFJbmF6VTd4eDZ5V1d1N1Q1anUxRVdNc3VTMkdCNGZubkFIejE2Y3NtdEhrVkphR1RlOTRPdElMTGhRTlRFbS1HelUxSzE1U0lDMXZROXRNeS1tUjlVcHFRbUZjV1pJM0JZRVB4YlhwUkJRU0JVei03VHoxNDQwdGV6S2Z0VEhxSl9na1hD?oc=5>

## CATALYSTS

### ASML Holding (NasdaqGS:ASML) After Micron Capex Buzz And The Valuation Debate
- Summary: ASML's valuation debated amid Micron's capital spending news.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQQmIwUWZqdkEzYjBpNlJSSEJVU0RMdDh2QnFVZmIxV1NucW95T0tyYlFKSWFrMTFjWXhwaG9tMndjYXpDY3BZUkFpWnZQY2F5Wmp6MG1IMFVlME9QTS1fSUJXRXdzRndxWGtSTFA5YXJ6QnpDcHdvVkx5amN6UUczLTFLakRSSEMyelhudjh3b0JaWnljYlZhdThfWWVhbjg?oc=5>

### ASML's Revenue Likely to Fall Due to the MATCH Act: Reason to Worry?
- Summary: Potential revenue decline due to MATCH Act legislation.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQem9GNkFKamNTNUhWa2tpQ1RnNDl5c2dQa1JnZF9GSmlqcmpucER2TEVNRDhLQkpVODBZTkhFOVRFemJKVVRFU1I2NS00S0czQVA1QnlBaHdJMF9LVWhCWUdPbDB5YTBxdXhILWhnTFE0dFZTdDVMVUh1U3BFcGhHcjBrZ0JxNFJVMmpib2taWGFiWEV4?oc=5>

### Taiwan Semiconductor vs. ASML: The AI Revolution Is Big Enough for Both. Here's the Better Buy.
- Summary: Analyst compares ASML and Taiwan Semiconductor, suggesting ASML as a better investment.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxOcTJQbXh1eW5EU0xZRjl4cFNxVWplWDhvdlNmNEJWQTM0alo0aGkwcEFwWkJGaE1HTXVVeUxrRldhUEcwWkFGeC10SzVaY3pvR0ZpWXNfcElqUkJ1YmhtU25pUnNyWERxLU93VUpnR0VWb2NSYmNpQmxpQ003Q0hpdjQ0dkJxR01FTGtoWmdJUGM0ZGFpV3FzakY5Q0I5eE9JdXdPRjRFYUpMc0hXWl9ucGJ5bUtaT1oyMzVVVG12cWNNaVI0UFoyeldydE4wZw?oc=5>

### ASML’s 2028 Sales Face 10% Cut Under Match Act, JPMorgan Says
- Summary: JPMorgan forecasts a 10% sales cut for ASML in 2028 due to Match Act.
- Date: 2026-11-30 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQbmpSNjQ3cmpBMXZzMnZETE91cE93TmxvbzBIZ3Atb1hMTHBZOHNHUTB4LURROHItdW1uVmdsQU1CMXA2TjJuM2Vla2VUVE03aW9nSFpacFdNcXJhSzdyVy1FS2Zsd0V0NER6alI1M0NIc2R2TXJ6Qlk1M1ptS2NYZi1NXzFPT2JTWDgwLUxSSWZ0c3QwV0lud3hHdEtNN1hLTlRaMUhqNE50b0VvV2xv?oc=5>

### New Buy Rating for ASML Holding NV (0QB8), the Technology Giant
- Summary: Analyst upgrades ASML to buy, indicating positive outlook.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxQSEF6VC1PUFNoV2ZENFVMMzIzazduUTdVVE8zZmlua0Y4NG8tS3lmYkdHWkpXZ2ZmeWl1S2MwbklxV0xJeGI5Z0hHc0FEd3IxSWZ6ODktUmF4TUJGNUNSTGRZS1o1MFl0RnlwaHJ0SktEYUY2LWR4Y1dFYzNpZUVvNWpmb25DV3pUVWh1ZFNYSTZiRVltOG55dzBNYzBOZjQ4d3JreG1nU0phLWlzdGV1enN2WGRpX1YtYUNxMmJNaEZqZ3N2NFh5amsxRVN1R2o0NElnLTdoMkRqQ3NXVVE?oc=5>

### ASML Holding N.V. : Deutsche Bank reiterates its Buy rating
- Summary: Deutsche Bank maintains a Buy rating for ASML, supporting its stock outlook.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQMEdFNlRaengzSXlER1NJTS14ZEpGa0NnWV9XWjA5TzUtejUyTjBLSldmZnphUFFhbTR3bGNDU0JMdlV3d3Vfa1luSTZUamRfaVN4Qk5CRUFUWUxrODFLQl9xdXd6bHljRFRiZkltNzVNd0ljR3ZrSzdhZEptY2N4dE5YZ20yUzVXVS1iWjNQa1ZPaGVubWpwdzNaODNURlRTd0hrT0xRTmJMeFU1bHc?oc=5>

### ASML stock rating reiterated by JPMorgan on MATCH Act impact, AI demand
- Summary: JPMorgan reiterates positive rating for ASML, citing MATCH Act and AI demand.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxOa1FibUY5MG5ETTlWdnlwOXVsMHBVT1N5Y1dZUjVfczF2LVgwRUx0X0tvb3ktamxHM1V4Z3Q0S3FEMV9xek02SFBpckd5ell2cUxkUzN4aDg2TU9veGd2bVpQUF9YWGVkdmctT2t4ZHZMRGpsMUEtVnpDNmNZclppdTY1Q3pLNU14cUxqVVpqU096SzFpdDJPY2h4WjJmTDgtWVBScUpVR3FnTTJ1R0dlcEh4dVhTVHhaX011VEVINXh1TkxoTmx4bVVB?oc=5>

## RISKS

### ASML Could Lose 10% of Projected 2028 Revenue Under New U.S. Export Curbs, JPMorgan Warns
- Summary: JPMorgan warns ASML may lose 10% of 2028 revenue due to U.S. export curbs.
- Date: 2026-11-30 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOaXAweHRWMjcxSUd1YThXZzlyOTYwelhTejQxM2FwelZGODhWaXZmcUVITUR5ZFpmX1NFbE4zUVc2U3BpZE1abzFIM080N0RKNTlDTVFwRXExbFhzWERwNUhaRFhOQUZDaGRRSTBnS3hIdXhjaGN3ZG9pLTZfb2pxMEdRZzlfemJHQXdNZzFWOFdlRHZWemdLQg?oc=5>

### ASML: The Company's Monopoly Is Under Threat (NASDAQ:ASML)
- Summary: ASML’s monopoly faces threat, potentially impacting market dominance.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQSXMwNnVpaW56cTE2bGc2LTl2U1M5MGlhRXZEc2pSYjBQMU5qSUkyNmF6RHMwQWhxRmlPTWpJZUd0d0dvMFZzRHA5RnAzdEpkUjFaN29wOUtad0E3TFRJcmdvTFRMRDV0Ni01dHR6MldHVkt5NjM4TVppMFQ4V01NTnVQclFzOHNydFRF?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ASML** | **32.56** | **1,136.29** | **1,739.97** | **55.20** | **510,042,537,984.00 USD** | **19.94** |
| AMAT | 25.48 | 9.77 | 21.16 | 53.10 | 255,220,940,800.00 USD | 19.96 |
| LRCX | 29.28 | 17.65 | 23.90 | 54.40 | 245,462,089,728.00 USD | 25.66 |
| KLAC | 36.50 | 29.10 | 29.03 | 28.90 | 189,776,478,208.00 USD | 21.19 |

Peers fetched as_of: 2026-12-06; ASML reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-06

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

- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPY21pN3VpcGtBY2lBTG1rODFMY19DbEdjSEE3VG1yemlka1JPZjBvMm1TSUFtdGRlWVdSa1NMR0tKNlYyMUgtUG5xOUkyU1hYMGZNSUs4cnFlU0pHaHJqNm5FNFBSVVBORmlNcUV4Ni04ZmQ2TTR6OVRONU5ZVEhPUG1kRXlsNy1pRTZaU2tScHRzWWpuNVQ5Vm12VlhRendUUkNTZktpLW5vbVNsVUxTOFVZN3hMdklqQlpodzBMZEY?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNUjZtdXV2bE1QOWRCWHp2aW1ReXQ2YVNGVDB4cmhkbXc3VENsdi1vWFdDRmJWbndsVFQ1S2YxQVV1dXgtSnRGeFNseWtOeGY2elZhbmRZa2FiSGZHZ21YUVlCcDBna0lYR3dWLU4xaVFiWkxTQm1nTmZoLWNpR09BbjBlb1ZZTXlvVVJBX3VnbUQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNelloZ1NuVGQ3Y3dVRGloUzBUU0FfbzRQZkctcTVma2VSUnVmMnlWODd6dGJIQS01ZVVwYzR1Qng1Q2RLWGYxaHRrTXFRM0VuemdGbkxuNzZwaFc4dXNfb09ONWhkV3NiVllVTS1heERGTndLaExJUlR0ZTE1X3pUVjlQcE16TFFSTllNWlE0dzRHY0gzN3lZaw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPRktWWWt3M1p5SUc4Qm5ET3BjU1hWeXY3aXZoY1JLTGZ0cmZMY04yaGpmMTJLNjEzTk1vRTFoQWoyRi1pOWh1ZmE4TkJ3aUpYZ1VMM19YbjhIYlYxYm1mWWhWOVl1UUJfQjlTT0R0aUN2eHIyekRKRkxYQWFPRkZYcXNhZnRpdHFfWjZyb25LQk92NlhySDc1ZUFmU3VVdw?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxOTXU3SG1rOGlfYTVabDJlUTBWUTJSTEZybEhtSmZicGdHUFJsTXEyVEpaNjFSWUFYZUJmWHdSYUh0Rm43S0YxanVmbExxRHdMVjFjdjNLbEtxT2lGWURlY3dLZWpnSzNXX3VVTHc1TWllOFdFUXNnN2U1VHpCbTJpX0t3NTg4ME5iNHlrRE5tc29uOW1Uc3dka2xBbFlZVFV1SnNqVGxzWVFUM2M0d21iNkJqV1dydE9ZN1BNQ3F3eU5reTI2X3c?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOT1pEd29RV0RxNV9nQVBKNHVydWJKcUo2Mjg3b3owdUlCbnVVcjNvdW0tWUVtY2ZLM0ZBaWR0NXBXanIyQkQ4Q0lJUDd6VDZmMF9maUZ3b1Z6b3VwZEY5SVN5dkQtalB3SmNBVWp5THdiQWM2RWRnV0RtS0p0M05LYVEta09pbUM4bjJOU21VQlZIbHc5cFlaOHhmZHQ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOXzk0d2xOTThzZ3BpUzZ3OWFublJYY1doeExhSGw5eENONGZabGFMNnY3SEh6Y2FDbUpvVE1jWDgtUUNtUHozOGpYMmV6SUJGZ21oMVZZVDN1WHFSRlZXVWdGdXI0Q3BSczJ2U09KOWl1aEtZQWhWQ0sxREhpOEZBUk9LOThfcFFqNHE0ODVObUs5ejFWMmFQQktrcjJuS3lPU25VQjNlVHN6dHhz?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNT2hER3poa3VMbVk2cXZUSDhxLXJZUHA0ZG85bndKUkxfWmhlUE9nSWZ5XzVrOEx0UzBvV2tjc0VLMVRXaFkzVGl1SmZ3b3Q4cXJPNDhmNFpfSHF0aG9WSkJNcW94aXprOWhEM2wwT3BqYzVSYS1Rdi14NlU2a0hOSmtsUjVWOXpEWHJVRjBrZl9va0k0d3NFZ2ZTdzM?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOWC1iQTd0X2RoaTlnbFh6Qm5peTFJbmF6VTd4eDZ5V1d1N1Q1anUxRVdNc3VTMkdCNGZubkFIejE2Y3NtdEhrVkphR1RlOTRPdElMTGhRTlRFbS1HelUxSzE1U0lDMXZROXRNeS1tUjlVcHFRbUZjV1pJM0JZRVB4YlhwUkJRU0JVei03VHoxNDQwdGV6S2Z0VEhxSl9na1hD?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQQmIwUWZqdkEzYjBpNlJSSEJVU0RMdDh2QnFVZmIxV1NucW95T0tyYlFKSWFrMTFjWXhwaG9tMndjYXpDY3BZUkFpWnZQY2F5Wmp6MG1IMFVlME9QTS1fSUJXRXdzRndxWGtSTFA5YXJ6QnpDcHdvVkx5amN6UUczLTFLakRSSEMyelhudjh3b0JaWnljYlZhdThfWWVhbjg?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQem9GNkFKamNTNUhWa2tpQ1RnNDl5c2dQa1JnZF9GSmlqcmpucER2TEVNRDhLQkpVODBZTkhFOVRFemJKVVRFU1I2NS00S0czQVA1QnlBaHdJMF9LVWhCWUdPbDB5YTBxdXhILWhnTFE0dFZTdDVMVUh1U3BFcGhHcjBrZ0JxNFJVMmpib2taWGFiWEV4?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxOcTJQbXh1eW5EU0xZRjl4cFNxVWplWDhvdlNmNEJWQTM0alo0aGkwcEFwWkJGaE1HTXVVeUxrRldhUEcwWkFGeC10SzVaY3pvR0ZpWXNfcElqUkJ1YmhtU25pUnNyWERxLU93VUpnR0VWb2NSYmNpQmxpQ003Q0hpdjQ0dkJxR01FTGtoWmdJUGM0ZGFpV3FzakY5Q0I5eE9JdXdPRjRFYUpMc0hXWl9ucGJ5bUtaT1oyMzVVVG12cWNNaVI0UFoyeldydE4wZw?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQbmpSNjQ3cmpBMXZzMnZETE91cE93TmxvbzBIZ3Atb1hMTHBZOHNHUTB4LURROHItdW1uVmdsQU1CMXA2TjJuM2Vla2VUVE03aW9nSFpacFdNcXJhSzdyVy1FS2Zsd0V0NER6alI1M0NIc2R2TXJ6Qlk1M1ptS2NYZi1NXzFPT2JTWDgwLUxSSWZ0c3QwV0lud3hHdEtNN1hLTlRaMUhqNE50b0VvV2xv?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQSEF6VC1PUFNoV2ZENFVMMzIzazduUTdVVE8zZmlua0Y4NG8tS3lmYkdHWkpXZ2ZmeWl1S2MwbklxV0xJeGI5Z0hHc0FEd3IxSWZ6ODktUmF4TUJGNUNSTGRZS1o1MFl0RnlwaHJ0SktEYUY2LWR4Y1dFYzNpZUVvNWpmb25DV3pUVWh1ZFNYSTZiRVltOG55dzBNYzBOZjQ4d3JreG1nU0phLWlzdGV1enN2WGRpX1YtYUNxMmJNaEZqZ3N2NFh5amsxRVN1R2o0NElnLTdoMkRqQ3NXVVE?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxQMEdFNlRaengzSXlER1NJTS14ZEpGa0NnWV9XWjA5TzUtejUyTjBLSldmZnphUFFhbTR3bGNDU0JMdlV3d3Vfa1luSTZUamRfaVN4Qk5CRUFUWUxrODFLQl9xdXd6bHljRFRiZkltNzVNd0ljR3ZrSzdhZEptY2N4dE5YZ20yUzVXVS1iWjNQa1ZPaGVubWpwdzNaODNURlRTd0hrT0xRTmJMeFU1bHc?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxOa1FibUY5MG5ETTlWdnlwOXVsMHBVT1N5Y1dZUjVfczF2LVgwRUx0X0tvb3ktamxHM1V4Z3Q0S3FEMV9xek02SFBpckd5ell2cUxkUzN4aDg2TU9veGd2bVpQUF9YWGVkdmctT2t4ZHZMRGpsMUEtVnpDNmNZclppdTY1Q3pLNU14cUxqVVpqU096SzFpdDJPY2h4WjJmTDgtWVBScUpVR3FnTTJ1R0dlcEh4dVhTVHhaX011VEVINXh1TkxoTmx4bVVB?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOaXAweHRWMjcxSUd1YThXZzlyOTYwelhTejQxM2FwelZGODhWaXZmcUVITUR5ZFpmX1NFbE4zUVc2U3BpZE1abzFIM080N0RKNTlDTVFwRXExbFhzWERwNUhaRFhOQUZDaGRRSTBnS3hIdXhjaGN3ZG9pLTZfb2pxMEdRZzlfemJHQXdNZzFWOFdlRHZWemdLQg?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQSXMwNnVpaW56cTE2bGc2LTl2U1M5MGlhRXZEc2pSYjBQMU5qSUkyNmF6RHMwQWhxRmlPTWpJZUd0d0dvMFZzRHA5RnAzdEpkUjFaN29wOUtad0E3TFRJcmdvTFRMRDV0Ni01dHR6MldHVkt5NjM4TVppMFQ4V01NTnVQclFzOHNydFRF?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
