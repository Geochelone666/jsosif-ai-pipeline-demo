# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T12:55:31.782268+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 12, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **17** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/ASML** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 12 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1368.2200 |
| Return 1D (%) | 4.3288 |
| Return 1W (%) | 4.9989 |
| Return 1M (%) | -11.8494 |
| Return YTD (%) | 28.6717 |
| Return 1Y (%) | 20.6576 |
| Annualized volatility (%) | 50.0236 |
| Beta vs SPY | 2.2174 |
| Max drawdown (%) | -36.1866 |
| Sharpe (rf=0) | 0.6258 |
| Downside deviation (rf=0, %) | 33.9607 |
| Sortino (rf=0) | 0.9218 |
| Historical VaR 95% (1D, %) | 5.0034 |
| Historical ES 95% (1D, %) | 6.6569 |
| Correlation vs SPY | 0.6655 |
| Tracking error vs SPY (%) | 41.5713 |
| P/E (trailing) | 33.67 |
| P/B | 1174.82 |
| EV/EBITDA | 1798.99 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 21.37 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1571.5946 |
| Close vs MA50 (%) | -12.9407 |
| MA200 | 1594.2690 |
| Close vs MA200 (%) | -14.1789 |
| RSI (14, Wilder) | 44.1683 |
| MACD (12,26) | -68.6714 |
| MACD signal (9) | -74.1319 |
| MACD histogram | 5.4605 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1368.2200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 4.3288 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.9989 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -11.8494 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 28.6717 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 20.6576 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 50.0236 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.9607 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.9218 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 5.0034 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.6569 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6655 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 41.5713 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.2174 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -36.1866 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6258 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.3737 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 33.6668 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.1683 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 5.4605 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -12.9407 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -14.1789 -> Clearly below the moving-average trend level.

## TAILWINDS

### ASML rises as China curbs risk appears less severe and AI demand stays firm
- Summary: ASML shares climb amid easing China risk and steady AI demand.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPTndVb0FQWV9aVEVjZEIyN1g1UldKeXJhUUhYNTMwSHptVF8zYnJ5bXl0Y1VOV1hhaVY5dG1ocHRydE1DZVlpN2FQOTdYQ1VGNEJtSUdRQjVvcE1CbE5ZRmRPQVU5czg4OXdlb3cyVHdsSGpVbFZsUFotd2lmYmE2X3Z4QmkzQllGbHlaNjZTd1kxTHlfSjRuY2xZR21uV0pPS2ducXhIbUFyZzlh?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### ASML reports transactions under its current share buyback program
- Summary: ASML reports transactions under its current share buyback program
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNVXRoZy1xNzg1X2RYLUtjS3dwSkpBYVBGRzZicHBGSHVOX1dZcVpjSzMxa1BmbDc4OEhSYmt6Z2NuOWYtRlRwXzE2LTU1aXR4aTJFbWVfRDNYOThKdFFQNVNRM2NIT2N5cEJkUVphbEFSUjlaUDdPUnR4THQwcFU5eU1mT3pYckROdmNJVllmLVBhdw?oc=5>

### ASML’s 2028 Sales Face 10% Cut Under Match Act, JPMorgan Says
- Summary: JPMorgan forecasts a 10% sales cut for ASML in 2028 due to Match Act.
- Date: 2026-11-30 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQbmpSNjQ3cmpBMXZzMnZETE91cE93TmxvbzBIZ3Atb1hMTHBZOHNHUTB4LURROHItdW1uVmdsQU1CMXA2TjJuM2Vla2VUVE03aW9nSFpacFdNcXJhSzdyVy1FS2Zsd0V0NER6alI1M0NIc2R2TXJ6Qlk1M1ptS2NYZi1NXzFPT2JTWDgwLUxSSWZ0c3QwV0lud3hHdEtNN1hLTlRaMUhqNE50b0VvV2xv?oc=5>

### ASML Into 2027: A 20x P/E With Customers Lined Up For 2030 (NASDAQ:ASML)
- Summary: Valuation forecast with 20x P/E, customers lined up for 2030.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPRktWWWt3M1p5SUc4Qm5ET3BjU1hWeXY3aXZoY1JLTGZ0cmZMY04yaGpmMTJLNjEzTk1vRTFoQWoyRi1pOWh1ZmE4TkJ3aUpYZ1VMM19YbjhIYlYxYm1mWWhWOVl1UUJfQjlTT0R0aUN2eHIyekRKRkxYQWFPRkZYcXNhZnRpdHFfWjZyb25LQk92NlhySDc1ZUFmU3VVdw?oc=5>

### ASML Holding NV (0QB8): New Buy Recommendation for This Technology Giant
- Summary: Analyst issues a new buy recommendation for ASML, boosting investor sentiment.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi6gFBVV95cUxPbjhNV1llUE84UUJQbmViV3VmWjRFenFIX2Z0SU1JSnlUa1FPQTdKaFhsY1ZpdnpXSWpyMTM0TzJvam02WWIzNmFhNnhqYXFVZndPejdJMXBWWUtmSTBJRGJTclVJQThoc3NZZDg1LWtQd3FXUHRoM0tFV2Vnb083NzNzUTFJTU9RN1VVZ3ZtTy1odjlBTXI1cHpTVnpjRDF5VFFjdTZvLVlhckY4RHJwZXZmT0NxVkE1ODBiNU04X0VoMWtVWFJ4cDZyQV9iUXY5VnVsSXVRakJLeTB3bDY1XzNRQ3Rublc2cnc?oc=5>

### ASML (ASML) Sees Strong Demand Visibility Through 2028 as AI Drives Chip Investment
- Summary: Positive demand outlook through 2028 driven by AI chip investment.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNelloZ1NuVGQ3Y3dVRGloUzBUU0FfbzRQZkctcTVma2VSUnVmMnlWODd6dGJIQS01ZVVwYzR1Qng1Q2RLWGYxaHRrTXFRM0VuemdGbkxuNzZwaFc4dXNfb09ONWhkV3NiVllVTS1heERGTndLaExJUlR0ZTE1X3pUVjlQcE16TFFSTllNWlE0dzRHY0gzN3lZaw?oc=5>

### ASML's Revenue Likely to Fall Due to the MATCH Act: Reason to Worry?
- Summary: Potential revenue decline due to MATCH Act legislation.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQem9GNkFKamNTNUhWa2tpQ1RnNDl5c2dQa1JnZF9GSmlqcmpucER2TEVNRDhLQkpVODBZTkhFOVRFemJKVVRFU1I2NS00S0czQVA1QnlBaHdJMF9LVWhCWUdPbDB5YTBxdXhILWhnTFE0dFZTdDVMVUh1U3BFcGhHcjBrZ0JxNFJVMmpib2taWGFiWEV4?oc=5>

### New Buy Rating for ASML Holding NV (0QB8), the Technology Giant
- Summary: Analyst upgrades ASML to buy, indicating positive outlook.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxQSEF6VC1PUFNoV2ZENFVMMzIzazduUTdVVE8zZmlua0Y4NG8tS3lmYkdHWkpXZ2ZmeWl1S2MwbklxV0xJeGI5Z0hHc0FEd3IxSWZ6ODktUmF4TUJGNUNSTGRZS1o1MFl0RnlwaHJ0SktEYUY2LWR4Y1dFYzNpZUVvNWpmb25DV3pUVWh1ZFNYSTZiRVltOG55dzBNYzBOZjQ4d3JreG1nU0phLWlzdGV1enN2WGRpX1YtYUNxMmJNaEZqZ3N2NFh5amsxRVN1R2o0NElnLTdoMkRqQ3NXVVE?oc=5>

### ASML takes advantage of memory crunch as EUV tools remain critical: JPM
- Summary: ASML benefits from memory crunch; EUV tools remain critical.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPeUtRaFg3SGNvbEM2RFNIMkNRb1FRSFpLcjFnRVptUHhPZDlndzlMT0dLWGxJbFFJaVNHOTBfR3lkUk9acTc1bXl1ajhxU3N6V19mZFlnNm53WTVKWUtHeTdua1h0T0xHVVZueldXbkI1STJneTZIRy1ZQ3JoT3JEbjNqUGszUEVPZGY5SS1aR2RoR0hleEdwQ2F1d1VkQ2s2RzFaWXMzM2YwZy1Q?oc=5>

### JPMorgan Calls ASML Its Top European Tech Pick, Sees 76% Upside to €2,100 Target
- Summary: JPMorgan names ASML top pick, 76% upside to €2,100 target.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTFBfdU1YaFlnUXlVMHlsd2cySnVYa3RKUDMwNmE4ZW1obmpaTkttY3VUNkxfRGJZOWJVdWp3R3g1SVJZYk9ndF9BX01sc0w3Z0pNeE9HTE1rTjFjSkQ2N0EzaV9OSWhWVVBra1I4dkNLRzR2WDYwQ0E?oc=5>

### ASML Stock Price Prediction: $1,336.66 holds above pivot as JPMorgan keeps €2,100 target and Q3 sales stay strong
- Summary: JPMorgan maintains a €2,100 target; Q3 sales remain strong, supporting a bullish outlook for ASML.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPQm9VbTk4VjdJM0k2VGhrREFrV1V5QUczUDJmMFpudGhydk02enVwUFhWRDlvMDUzb3FpQ3g5NTl1S1ZHRHBPVmdlcWFkS3haOXo4VnlmZ19oVDFuRmk0aUNSQVJkcWlDVWN2LXpIRGRTZGVDWTcyNGRaUUloclJHY1dZNThYZnNDcjhLRXVyVWQ5T0NXM0ljN3hKdDN0NDZ1cGowWjRR?oc=5>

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
| **ASML** | **33.67** | **1,174.82** | **1,798.99** | **55.20** | **527,336,243,200.00 USD** | **20.66** |
| AMAT | 26.25 | 10.45 | 22.66 | 53.10 | 273,061,003,264.00 USD | 28.74 |
| LRCX | 31.44 | 18.95 | 25.68 | 54.40 | 263,500,120,064.00 USD | 32.65 |
| KLAC | 33.61 | 30.83 | 30.74 | 28.90 | 201,034,072,064.00 USD | 27.99 |

Peers fetched as_of: 2026-12-03; ASML reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMirAFBVV95cUxPTndVb0FQWV9aVEVjZEIyN1g1UldKeXJhUUhYNTMwSHptVF8zYnJ5bXl0Y1VOV1hhaVY5dG1ocHRydE1DZVlpN2FQOTdYQ1VGNEJtSUdRQjVvcE1CbE5ZRmRPQVU5czg4OXdlb3cyVHdsSGpVbFZsUFotd2lmYmE2X3Z4QmkzQllGbHlaNjZTd1kxTHlfSjRuY2xZR21uV0pPS2ducXhIbUFyZzlh?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNVXRoZy1xNzg1X2RYLUtjS3dwSkpBYVBGRzZicHBGSHVOX1dZcVpjSzMxa1BmbDc4OEhSYmt6Z2NuOWYtRlRwXzE2LTU1aXR4aTJFbWVfRDNYOThKdFFQNVNRM2NIT2N5cEJkUVphbEFSUjlaUDdPUnR4THQwcFU5eU1mT3pYckROdmNJVllmLVBhdw?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQbmpSNjQ3cmpBMXZzMnZETE91cE93TmxvbzBIZ3Atb1hMTHBZOHNHUTB4LURROHItdW1uVmdsQU1CMXA2TjJuM2Vla2VUVE03aW9nSFpacFdNcXJhSzdyVy1FS2Zsd0V0NER6alI1M0NIc2R2TXJ6Qlk1M1ptS2NYZi1NXzFPT2JTWDgwLUxSSWZ0c3QwV0lud3hHdEtNN1hLTlRaMUhqNE50b0VvV2xv?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPRktWWWt3M1p5SUc4Qm5ET3BjU1hWeXY3aXZoY1JLTGZ0cmZMY04yaGpmMTJLNjEzTk1vRTFoQWoyRi1pOWh1ZmE4TkJ3aUpYZ1VMM19YbjhIYlYxYm1mWWhWOVl1UUJfQjlTT0R0aUN2eHIyekRKRkxYQWFPRkZYcXNhZnRpdHFfWjZyb25LQk92NlhySDc1ZUFmU3VVdw?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxPbjhNV1llUE84UUJQbmViV3VmWjRFenFIX2Z0SU1JSnlUa1FPQTdKaFhsY1ZpdnpXSWpyMTM0TzJvam02WWIzNmFhNnhqYXFVZndPejdJMXBWWUtmSTBJRGJTclVJQThoc3NZZDg1LWtQd3FXUHRoM0tFV2Vnb083NzNzUTFJTU9RN1VVZ3ZtTy1odjlBTXI1cHpTVnpjRDF5VFFjdTZvLVlhckY4RHJwZXZmT0NxVkE1ODBiNU04X0VoMWtVWFJ4cDZyQV9iUXY5VnVsSXVRakJLeTB3bDY1XzNRQ3Rublc2cnc?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNelloZ1NuVGQ3Y3dVRGloUzBUU0FfbzRQZkctcTVma2VSUnVmMnlWODd6dGJIQS01ZVVwYzR1Qng1Q2RLWGYxaHRrTXFRM0VuemdGbkxuNzZwaFc4dXNfb09ONWhkV3NiVllVTS1heERGTndLaExJUlR0ZTE1X3pUVjlQcE16TFFSTllNWlE0dzRHY0gzN3lZaw?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQem9GNkFKamNTNUhWa2tpQ1RnNDl5c2dQa1JnZF9GSmlqcmpucER2TEVNRDhLQkpVODBZTkhFOVRFemJKVVRFU1I2NS00S0czQVA1QnlBaHdJMF9LVWhCWUdPbDB5YTBxdXhILWhnTFE0dFZTdDVMVUh1U3BFcGhHcjBrZ0JxNFJVMmpib2taWGFiWEV4?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQSEF6VC1PUFNoV2ZENFVMMzIzazduUTdVVE8zZmlua0Y4NG8tS3lmYkdHWkpXZ2ZmeWl1S2MwbklxV0xJeGI5Z0hHc0FEd3IxSWZ6ODktUmF4TUJGNUNSTGRZS1o1MFl0RnlwaHJ0SktEYUY2LWR4Y1dFYzNpZUVvNWpmb25DV3pUVWh1ZFNYSTZiRVltOG55dzBNYzBOZjQ4d3JreG1nU0phLWlzdGV1enN2WGRpX1YtYUNxMmJNaEZqZ3N2NFh5amsxRVN1R2o0NElnLTdoMkRqQ3NXVVE?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPeUtRaFg3SGNvbEM2RFNIMkNRb1FRSFpLcjFnRVptUHhPZDlndzlMT0dLWGxJbFFJaVNHOTBfR3lkUk9acTc1bXl1ajhxU3N6V19mZFlnNm53WTVKWUtHeTdua1h0T0xHVVZueldXbkI1STJneTZIRy1ZQ3JoT3JEbjNqUGszUEVPZGY5SS1aR2RoR0hleEdwQ2F1d1VkQ2s2RzFaWXMzM2YwZy1Q?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTFBfdU1YaFlnUXlVMHlsd2cySnVYa3RKUDMwNmE4ZW1obmpaTkttY3VUNkxfRGJZOWJVdWp3R3g1SVJZYk9ndF9BX01sc0w3Z0pNeE9HTE1rTjFjSkQ2N0EzaV9OSWhWVVBra1I4dkNLRzR2WDYwQ0E?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPQm9VbTk4VjdJM0k2VGhrREFrV1V5QUczUDJmMFpudGhydk02enVwUFhWRDlvMDUzb3FpQ3g5NTl1S1ZHRHBPVmdlcWFkS3haOXo4VnlmZ19oVDFuRmk0aUNSQVJkcWlDVWN2LXpIRGRTZGVDWTcyNGRaUUloclJHY1dZNThYZnNDcjhLRXVyVWQ5T0NXM0ljN3hKdDN0NDZ1cGowWjRR?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOaXAweHRWMjcxSUd1YThXZzlyOTYwelhTejQxM2FwelZGODhWaXZmcUVITUR5ZFpmX1NFbE4zUVc2U3BpZE1abzFIM080N0RKNTlDTVFwRXExbFhzWERwNUhaRFhOQUZDaGRRSTBnS3hIdXhjaGN3ZG9pLTZfb2pxMEdRZzlfemJHQXdNZzFWOFdlRHZWemdLQg?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQSXMwNnVpaW56cTE2bGc2LTl2U1M5MGlhRXZEc2pSYjBQMU5qSUkyNmF6RHMwQWhxRmlPTWpJZUd0d0dvMFZzRHA5RnAzdEpkUjFaN29wOUtad0E3TFRJcmdvTFRMRDV0Ni01dHR6MldHVkt5NjM4TVppMFQ4V01NTnVQclFzOHNydFRF?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
