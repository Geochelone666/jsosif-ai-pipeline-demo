# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:15:48.849181+00:00**
- AI status: **Partial: 5 headlines remain unclassified and excluded from research conclusions**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 13, 'unknown': 5, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/ASML** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 15 named publishers; 0 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-11-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1316.1300 |
| Return 1D (%) | -0.7309 |
| Return 1W (%) | -4.8888 |
| Return 1M (%) | -15.9506 |
| Return YTD (%) | 23.7730 |
| Return 1Y (%) | 24.9243 |
| Annualized volatility (%) | 50.0133 |
| Beta vs SPY | 2.2230 |
| Max drawdown (%) | -36.1866 |
| Sharpe (rf=0) | 0.6449 |
| Downside deviation (rf=0, %) | 33.9916 |
| Sortino (rf=0) | 0.9489 |
| Historical VaR 95% (1D, %) | 5.0250 |
| Historical ES 95% (1D, %) | 6.6569 |
| Correlation vs SPY | 0.6679 |
| Tracking error vs SPY (%) | 41.5128 |
| P/E (trailing) | 31.83 |
| P/B | 1130.09 |
| EV/EBITDA | 1730.48 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 20.57 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1595.2907 |
| Close vs MA50 (%) | -17.4990 |
| MA200 | 1595.5810 |
| Close vs MA200 (%) | -17.5141 |
| RSI (14, Wilder) | 37.8730 |
| MACD (12,26) | -79.5627 |
| MACD signal (9) | -75.2963 |
| MACD histogram | -4.2664 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1316.1300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.7309 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.8888 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -15.9506 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 23.7730 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 24.9243 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 50.0133 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.9916 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.9489 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 5.0250 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.6569 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6679 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 41.5128 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.2230 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -36.1866 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6449 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.5732 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 31.8290 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 37.8730 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -4.2664 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -17.4990 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -17.5141 -> Clearly below the moving-average trend level.

## TAILWINDS

### ASML Holding N.V. : Buy rating from Bernstein
- Summary: Bernstein’s buy rating indicates favorable analyst sentiment for ASML.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPSndXRFRWbGgtU29kVUZjVG41WGNQUm9NUUFvaWQxdmxJUjR4VjJvelBrUUh3eVZaalR6X2V1R3dJakhvRGRDd1h0QnJSclZnSk14Ym1NdHI5bWNHaWR6ZUpBaGIxdWpjUGlLeVBJR1BrUzlQZjNYaGFrWC1lYzA2MTdZU1lDM1FrMjhNVkU4Y2xleWVEVTJwNGN1Yw?oc=5>

### ASML (ASML) Sees Strong Demand Visibility Through 2028 as AI Drives Chip Investment
- Summary: Strong demand outlook through 2028 driven by AI chip investment.
- Date: 2026-11-30 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNelloZ1NuVGQ3Y3dVRGloUzBUU0FfbzRQZkctcTVma2VSUnVmMnlWODd6dGJIQS01ZVVwYzR1Qng1Q2RLWGYxaHRrTXFRM0VuemdGbkxuNzZwaFc4dXNfb09ONWhkV3NiVllVTS1heERGTndLaExJUlR0ZTE1X3pUVjlQcE16TFFSTllNWlE0dzRHY0gzN3lZaw?oc=5>

### JPMorgan Calls ASML Its Top European Tech Pick, Sees 76% Upside to €2,100 Target
- Summary: JPMorgan names ASML top pick with 76% upside.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTFBfdU1YaFlnUXlVMHlsd2cySnVYa3RKUDMwNmE4ZW1obmpaTkttY3VUNkxfRGJZOWJVdWp3R3g1SVJZYk9ndF9BX01sc0w3Z0pNeE9HTE1rTjFjSkQ2N0EzaV9OSWhWVVBra1I4dkNLRzR2WDYwQ0E?oc=5>

### ASML Into 2027: A 20x P/E With Customers Lined Up For 2030 (NASDAQ:ASML)
- Summary: Valuation outlook 20x P/E, customers lined up for 2030.
- Date: 2026-11-30 | Impact: high | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPRktWWWt3M1p5SUc4Qm5ET3BjU1hWeXY3aXZoY1JLTGZ0cmZMY04yaGpmMTJLNjEzTk1vRTFoQWoyRi1pOWh1ZmE4TkJ3aUpYZ1VMM19YbjhIYlYxYm1mWWhWOVl1UUJfQjlTT0R0aUN2eHIyekRKRkxYQWFPRkZYcXNhZnRpdHFfWjZyb25LQk92NlhySDc1ZUFmU3VVdw?oc=5>

## HEADWINDS

### ASML Stock Fell 25% In The AI Selloff, But Its Outlook Hasn’t Budged (NASDAQ:ASML)
- Summary: ASML Stock Fell 25% In The AI Selloff, But Its Outlook Hasn’t Budged (NASDAQ:ASML)
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNS0xMdThabnAwMURidkl0a3A3alJKVzN2bnJTdThoMUZFQWdaZEEyNGh6OXJmQWQzSXlKM0Y4ZTN0bmNUdmVxRDY2MUlXWmVnNVNuU1VYZEhUMHdKcXlQbHZzMDBER2hlTHhfd0NWVmRkQnA5cHhBb25FTHUwTkpnU3JhQzF5dlNKZ3ZPd1RSR09lZXZkZERYc1FORkhCSlZERlBQM2xPQkg5ai1YMHF1MGFGeV8?oc=5>

### ASML Caught in US-China Chip Battle as Netherlands Vows to Resist Trump’s Proposed Export Curbs: ‘We Will
- Summary: Export curbs threaten ASML’s supply chain, creating a headwind for the company.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwJBVV95cUxNbnY5aGU0UGIzS0U0LS1HSnlsRGFxZ2thb1JBN3BSa0tMM1VuMVhIcWtwMUZZSG8wVk5DOVlmOFA4UHRBbU1pbFNCTXlJU21Ua3hpbjM1by1jTEFfdEljZVNjb2hRRzRIZG5ZUjZMNnZDRVh4SHF5YXJnODRmTFNsdXh4cEpNamkzTWw5STdrQWE4MjlmckhVZzJzRmc1SUpPeFgyaFJHR3ljQ0RCQ0tVVVJZd1liUEpsajUyNEJhOElPRjNJa0NXa3B5ZXFELVBLVHFtV3RnT1FPbG9iZDRlSjk4QWx3SzAza0U3U0lwTGwxd3drNmNFZ3o0c1RkWlR4X0dBSUgxc1Utd2pLbmdQemZSUQ?oc=5>

### ASML’s 2028 Sales Face 10% Cut Under Match Act, JPMorgan Says
- Summary: Projected 10% sales cut in 2028 under Match Act.
- Date: 2026-11-30 | Impact: high | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQbmpSNjQ3cmpBMXZzMnZETE91cE93TmxvbzBIZ3Atb1hMTHBZOHNHUTB4LURROHItdW1uVmdsQU1CMXA2TjJuM2Vla2VUVE03aW9nSFpacFdNcXJhSzdyVy1FS2Zsd0V0NER6alI1M0NIc2R2TXJ6Qlk1M1ptS2NYZi1NXzFPT2JTWDgwLUxSSWZ0c3QwV0lud3hHdEtNN1hLTlRaMUhqNE50b0VvV2xv?oc=5>

### ASML Stock What Changed After Nvidia CEO Return
- Summary: ASML stock price shift following Nvidia CEO return.
- Date: 2026-11-24 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNRm85TU5OUl9IRzNkM1VaV3hyLU9RVm15LWtLcVZzQXRvRnBNZkM5a0Mxdjg4Vm9pcW9xT1JKLXA1MWtzc0tfRlpJTVhjQ0plLWRfODhlc1J3N1oyX2ZoVzR2eDYtZFphc3MxT1BVTnVVNDNyMTlaUnFBbVA4Z01xd05yc1o4M0RkbFREWm02YzVNX2pRWWZ2TkJn?oc=5>

### JPMorgan: ASML's revenue could fall by 10% in 2028 due to U.S. restrictions on China
- Summary: JPM forecasts a 10% revenue drop in 2028 due to U.S. China restrictions.
- Date: 2026-11-30 | Impact: medium | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQZE4zb1JuSmQydWY2OFVvYlRKTDRxQkhhdTlVREUwOEhKSTRiUldmYURybkROeWxkYWNGZnVKREplQVRBRThjeGdZal9vNlBuQTd5YlFOMTY1T01GQVVPdFN2R1drZ3NrblFjaVlIdkFnMlk5c0t5YmVjVHZVUHNIZFBwakVGNWxjRmV0WVhGZW54LUpoZWJBQ2cxN1FoOGtfSW9Nc3BiWQ?oc=5>

### JPMorgan: ASML's 2028 Sales Could Fall 10% If MATCH Act Becomes Law
- Summary: JPM predicts 10% sales decline in 2028 if MATCH Act passes.
- Date: 2026-11-30 | Impact: medium | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE1iSGl4WGt2d1paMVJ2cEpGcEZQYkdIam9rRy12eVpBWW5lQXUwQW5SWHlVZk9mMV9QTHhueUljbmVyekJqaUtmSlN2WGx6TWw0QlpTQVF4d3RKVVF6WjdiMHlfV3dFbmdHWW0wMW1NWkJ0TWpZdUE?oc=5>

## CATALYSTS

### ASML takes advantage of memory crunch as EUV tools remain critical: JPM
- Summary: ASML benefits from memory crunch; EUV tools remain critical.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPeUtRaFg3SGNvbEM2RFNIMkNRb1FRSFpLcjFnRVptUHhPZDlndzlMT0dLWGxJbFFJaVNHOTBfR3lkUk9acTc1bXl1ajhxU3N6V19mZFlnNm53WTVKWUtHeTdua1h0T0xHVVZueldXbkI1STJneTZIRy1ZQ3JoT3JEbjNqUGszUEVPZGY5SS1aR2RoR0hleEdwQ2F1d1VkQ2s2RzFaWXMzM2YwZy1Q?oc=5>

### ASML Holding NV (0QB8): New Buy Recommendation for This Technology Giant
- Summary: JPM recommends buying ASML shares.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi6gFBVV95cUxQRjRCczdWZ0dtdTllMzQ0YmRoRm5obWpCY1ZvRHdtN3ZjN3lPQXJCS1I3Z25KeTZyWTFScHZncWZqUHFiVUdzT1FKQUtpbHd4VnlzYTJiejJEczhkeVR1Rkg1bkhBcjdpc2dVNHg1MExhVjA0UEg4RXczRVZ4bV9Yekk5dml1ekJxdU11bktoYkFqZ3c3OXdxOTdoVGxXU2VuaDlhaExJdkZpZ2JPSVRiOHJZcHlkaXZrMHY4ZDRYU05JNF81UUs1ODQ3YXppTng1NFp1M1o2bnFPOTRqWkRPWGc0bW9sZlBzeWc?oc=5>

### ASML stock rating reiterated by JPMorgan on MATCH Act impact, AI demand
- Summary: JPM reiterates ASML rating, noting MATCH Act impact and AI demand.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxNMDRoSlA4NlVuNVVzZ2ZZS0tsSHZPSTdqYTZaeExBQnd2YkxtcEdvZjkyb19DN2s5Y3BRMHVIVm1NYWp5QW5UR1dCOEFKdFk2eFQ0UTVsc2RoVHRQdDRfa1dlUzQxTFNHZEJMdHI0SHozRHJQNzdacDRDYnNTUThzeHRZd0Z5Y2lxSFM0aWZxMWlNbkRuamZ4VEdNeDdxLUFLOGVDaHlEaWF6QjZGREFLbTE1UjVRVnU3Mi1sbE1fVE80UHFUQWp1MGZ6dw?oc=5>

## RISKS

### ASML: The Company's Monopoly Is Under Threat (NASDAQ:ASML)
- Summary: ASML faces potential monopoly threat.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQSXMwNnVpaW56cTE2bGc2LTl2U1M5MGlhRXZEc2pSYjBQMU5qSUkyNmF6RHMwQWhxRmlPTWpJZUd0d0dvMFZzRHA5RnAzdEpkUjFaN29wOUtad0E3TFRJcmdvTFRMRDV0Ni01dHR6MldHVkt5NjM4TVppMFQ4V01NTnVQclFzOHNydFRF?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ASML** | **31.83** | **1,130.09** | **1,730.48** | **55.20** | **507,259,846,656.00 USD** | **24.92** |
| AMAT | 26.28 | 10.07 | 21.83 | 53.10 | 263,180,730,368.00 USD | 32.14 |
| LRCX | 29.52 | 17.79 | 24.09 | 54.40 | 247,435,788,288.00 USD | 27.56 |
| KLAC | 31.80 | 29.16 | 29.10 | 28.90 | 190,193,434,624.00 USD | 24.83 |

Peers fetched as_of: 2026-11-30; ASML reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMimwFBVV95cUxPSndXRFRWbGgtU29kVUZjVG41WGNQUm9NUUFvaWQxdmxJUjR4VjJvelBrUUh3eVZaalR6X2V1R3dJakhvRGRDd1h0QnJSclZnSk14Ym1NdHI5bWNHaWR6ZUpBaGIxdWpjUGlLeVBJR1BrUzlQZjNYaGFrWC1lYzA2MTdZU1lDM1FrMjhNVkU4Y2xleWVEVTJwNGN1Yw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNelloZ1NuVGQ3Y3dVRGloUzBUU0FfbzRQZkctcTVma2VSUnVmMnlWODd6dGJIQS01ZVVwYzR1Qng1Q2RLWGYxaHRrTXFRM0VuemdGbkxuNzZwaFc4dXNfb09ONWhkV3NiVllVTS1heERGTndLaExJUlR0ZTE1X3pUVjlQcE16TFFSTllNWlE0dzRHY0gzN3lZaw?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTFBfdU1YaFlnUXlVMHlsd2cySnVYa3RKUDMwNmE4ZW1obmpaTkttY3VUNkxfRGJZOWJVdWp3R3g1SVJZYk9ndF9BX01sc0w3Z0pNeE9HTE1rTjFjSkQ2N0EzaV9OSWhWVVBra1I4dkNLRzR2WDYwQ0E?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPRktWWWt3M1p5SUc4Qm5ET3BjU1hWeXY3aXZoY1JLTGZ0cmZMY04yaGpmMTJLNjEzTk1vRTFoQWoyRi1pOWh1ZmE4TkJ3aUpYZ1VMM19YbjhIYlYxYm1mWWhWOVl1UUJfQjlTT0R0aUN2eHIyekRKRkxYQWFPRkZYcXNhZnRpdHFfWjZyb25LQk92NlhySDc1ZUFmU3VVdw?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNS0xMdThabnAwMURidkl0a3A3alJKVzN2bnJTdThoMUZFQWdaZEEyNGh6OXJmQWQzSXlKM0Y4ZTN0bmNUdmVxRDY2MUlXWmVnNVNuU1VYZEhUMHdKcXlQbHZzMDBER2hlTHhfd0NWVmRkQnA5cHhBb25FTHUwTkpnU3JhQzF5dlNKZ3ZPd1RSR09lZXZkZERYc1FORkhCSlZERlBQM2xPQkg5ai1YMHF1MGFGeV8?oc=5
- https://news.google.com/rss/articles/CBMikwJBVV95cUxNbnY5aGU0UGIzS0U0LS1HSnlsRGFxZ2thb1JBN3BSa0tMM1VuMVhIcWtwMUZZSG8wVk5DOVlmOFA4UHRBbU1pbFNCTXlJU21Ua3hpbjM1by1jTEFfdEljZVNjb2hRRzRIZG5ZUjZMNnZDRVh4SHF5YXJnODRmTFNsdXh4cEpNamkzTWw5STdrQWE4MjlmckhVZzJzRmc1SUpPeFgyaFJHR3ljQ0RCQ0tVVVJZd1liUEpsajUyNEJhOElPRjNJa0NXa3B5ZXFELVBLVHFtV3RnT1FPbG9iZDRlSjk4QWx3SzAza0U3U0lwTGwxd3drNmNFZ3o0c1RkWlR4X0dBSUgxc1Utd2pLbmdQemZSUQ?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQbmpSNjQ3cmpBMXZzMnZETE91cE93TmxvbzBIZ3Atb1hMTHBZOHNHUTB4LURROHItdW1uVmdsQU1CMXA2TjJuM2Vla2VUVE03aW9nSFpacFdNcXJhSzdyVy1FS2Zsd0V0NER6alI1M0NIc2R2TXJ6Qlk1M1ptS2NYZi1NXzFPT2JTWDgwLUxSSWZ0c3QwV0lud3hHdEtNN1hLTlRaMUhqNE50b0VvV2xv?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNRm85TU5OUl9IRzNkM1VaV3hyLU9RVm15LWtLcVZzQXRvRnBNZkM5a0Mxdjg4Vm9pcW9xT1JKLXA1MWtzc0tfRlpJTVhjQ0plLWRfODhlc1J3N1oyX2ZoVzR2eDYtZFphc3MxT1BVTnVVNDNyMTlaUnFBbVA4Z01xd05yc1o4M0RkbFREWm02YzVNX2pRWWZ2TkJn?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQZE4zb1JuSmQydWY2OFVvYlRKTDRxQkhhdTlVREUwOEhKSTRiUldmYURybkROeWxkYWNGZnVKREplQVRBRThjeGdZal9vNlBuQTd5YlFOMTY1T01GQVVPdFN2R1drZ3NrblFjaVlIdkFnMlk5c0t5YmVjVHZVUHNIZFBwakVGNWxjRmV0WVhGZW54LUpoZWJBQ2cxN1FoOGtfSW9Nc3BiWQ?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE1iSGl4WGt2d1paMVJ2cEpGcEZQYkdIam9rRy12eVpBWW5lQXUwQW5SWHlVZk9mMV9QTHhueUljbmVyekJqaUtmSlN2WGx6TWw0QlpTQVF4d3RKVVF6WjdiMHlfV3dFbmdHWW0wMW1NWkJ0TWpZdUE?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPeUtRaFg3SGNvbEM2RFNIMkNRb1FRSFpLcjFnRVptUHhPZDlndzlMT0dLWGxJbFFJaVNHOTBfR3lkUk9acTc1bXl1ajhxU3N6V19mZFlnNm53WTVKWUtHeTdua1h0T0xHVVZueldXbkI1STJneTZIRy1ZQ3JoT3JEbjNqUGszUEVPZGY5SS1aR2RoR0hleEdwQ2F1d1VkQ2s2RzFaWXMzM2YwZy1Q?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxQRjRCczdWZ0dtdTllMzQ0YmRoRm5obWpCY1ZvRHdtN3ZjN3lPQXJCS1I3Z25KeTZyWTFScHZncWZqUHFiVUdzT1FKQUtpbHd4VnlzYTJiejJEczhkeVR1Rkg1bkhBcjdpc2dVNHg1MExhVjA0UEg4RXczRVZ4bV9Yekk5dml1ekJxdU11bktoYkFqZ3c3OXdxOTdoVGxXU2VuaDlhaExJdkZpZ2JPSVRiOHJZcHlkaXZrMHY4ZDRYU05JNF81UUs1ODQ3YXppTng1NFp1M1o2bnFPOTRqWkRPWGc0bW9sZlBzeWc?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxNMDRoSlA4NlVuNVVzZ2ZZS0tsSHZPSTdqYTZaeExBQnd2YkxtcEdvZjkyb19DN2s5Y3BRMHVIVm1NYWp5QW5UR1dCOEFKdFk2eFQ0UTVsc2RoVHRQdDRfa1dlUzQxTFNHZEJMdHI0SHozRHJQNzdacDRDYnNTUThzeHRZd0Z5Y2lxSFM0aWZxMWlNbkRuamZ4VEdNeDdxLUFLOGVDaHlEaWF6QjZGREFLbTE1UjVRVnU3Mi1sbE1fVE80UHFUQWp1MGZ6dw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQSXMwNnVpaW56cTE2bGc2LTl2U1M5MGlhRXZEc2pSYjBQMU5qSUkyNmF6RHMwQWhxRmlPTWpJZUd0d0dvMFZzRHA5RnAzdEpkUjFaN29wOUtad0E3TFRJcmdvTFRMRDV0Ni01dHR6MldHVkt5NjM4TVppMFQ4V01NTnVQclFzOHNydFRF?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
