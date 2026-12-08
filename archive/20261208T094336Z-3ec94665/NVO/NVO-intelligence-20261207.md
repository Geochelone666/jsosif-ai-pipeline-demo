# NVO Intelligence Report

- ticker: **NVO**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/NVO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVO/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:50:42.538616+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 1, 'ai': 7, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/NVO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 8 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 40.9100 |
| Return 1D (%) | -0.7761 |
| Return 1W (%) | -0.5591 |
| Return 1M (%) | 1.4885 |
| Return YTD (%) | -15.5812 |
| Return 1Y (%) | -10.2543 |
| Annualized volatility (%) | 44.8672 |
| Beta vs SPY | 0.8789 |
| Max drawdown (%) | -43.6699 |
| Sharpe (rf=0) | 0.0377 |
| Downside deviation (rf=0, %) | 33.5036 |
| Sortino (rf=0) | 0.0505 |
| Historical VaR 95% (1D, %) | 3.1068 |
| Historical ES 95% (1D, %) | 6.9779 |
| Correlation vs SPY | 0.2968 |
| Tracking error vs SPY (%) | 42.8850 |
| P/E (trailing) | 10.33 |
| P/B | 5.51 |
| EV/EBITDA | 1.48 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 11.65 |
| Gross margin (%) | 83.33 |
| Operating margin (%) | 50.78 |
| Return on equity (%) | 58.38 |
| Free cash flow yield (%) | N/A |
| MA50 | 39.5758 |
| Close vs MA50 (%) | 3.3713 |
| MA200 | 41.9858 |
| Close vs MA200 (%) | -2.5624 |
| RSI (14, Wilder) | 52.7990 |
| MACD (12,26) | 0.3005 |
| MACD signal (9) | 0.2094 |
| MACD histogram | 0.0911 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVO': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 40.9100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.7761 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.5591 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.4885 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -15.5812 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -10.2543 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.8672 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.5036 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0505 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1068 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.9779 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2968 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 42.8850 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.8789 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.6699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0377 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.6472 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 83.3330 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 50.7790 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 58.3840 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 10.3308 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.7990 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0911 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.3713 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.5624 -> Slightly below the moving-average trend level.

## TAILWINDS

### Novo Nordisk Stock Is 72% Below Its Record. Does the New Ozempic Pill Make It a Buy?
- Summary: Speculation that Ozempic could boost stock after record low.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxPNThNWTdNOXpmZXdhUWRJUWZYV0cyRWF6QVNLdXA3YkhPcG5Eb3c1RndLRUloWVVBOWFNaEhqemg3NURJZEhJb3VORldxb0NyOE1STDBSb3NwdjRISHhKRGlGRDd2RjhYWnhLdGdISGJKN1JsLS1DWUVvOEwzZlE2LXlCc0h4Qms2MlRjQkRMNzA4SUp1bmpwaFYzVGRnZ3ZtTHZmRVF3U2U5RFMxc0Y4aGtyNU52LWpMai03WWlfUHdFNVU?oc=5>

### Novo Nordisk A/S (NVO) is Attracting Investor Attention: Here is What You Should Know
- Summary: Positive investor sentiment and increased attention may boost stock performance.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNcTJkOEdaT0lkWHp4Q3lrTjlyTVdRSkRqV3dENHF3OV96XzhBQktzRnVKckZWcE52QVNLRVZnOUFSOHMxNUZlby1jRkZCRXg0bEJFRWJ4Vk1HLUY5Mk82YmhoOXV3cTBzR0tLR3VJZDFpU2prNE52Qzd3N2pieXhUeXkwZEx3ajc5dDQ2S0xB?oc=5>

## HEADWINDS

### Novo Nordisk Announces Fresh Job Cuts in Denmark Amid Intensifying GLP-1 Competition. How to Play NVO Stock Here.
- Summary: Job cuts in Denmark amid rising competition.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxPTm5IVm81dzZ5SDA5dl9LNGpGWFdmX0ZMYXBVZDZTWXdCb09RTThfbUl1NDJXVVIyeEhIN3FyLUJxRkVXSUlESzlzYXhVNURYM0lYNU9xQ09qY3lPZzRybGhNcFZKMHVxR0MwNVFkMklzd0ZRZlVGMGhyUkZ5QlZTU0h1eGE1YVQ4c3hIQnFGM2hPUHNrTUxBVE5kaU1sSUhQdFRYMV9Ia2dKd09DMHZfMldJdy1TLTlKU0ZuUVZwZkhGYW5xMU9iSEppR2RrY2RBdU9wQkxCejZWSWdOb2doQzVrWTFzS0I4ektJ?oc=5>

## CATALYSTS

### Novo Nordisk (NVO) Expands Boston Presence With $250 Mln Research Facility; Launches Novo Horizon
- Summary: Novo Nordisk (NVO) Expands Boston Presence With $250 Mln Research Facility; Launches Novo Horizon
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPX1dRWF9jMmJDbVQ0a1JyNmxFVERReHJDeFM4bmVRWXlMbGFiRkZhV1pRUVpiOEEzcTJHdzJjSklFRXdWS2dWVlRiOS1SZDFzeU0wcGJ6U1JSekNVS2U2eHVqclNTcHpCTnlsclBORE5vaWVWTXBoakVkQklXNlhteUl1ZWJnYVB3MHpXNGk1dThmX3VHTHl5NHFaM0VPaHRCekxiWHVNc0h4NEV3M3ZhcnZMVnJIaUJXMXRGYQ?oc=5>

### Novo Nordisk just got a major FDA win. The Ozempic pill could get even bigger
- Summary: FDA approval boosts Ozempic’s potential market, signaling growth for Novo Nordisk.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxQbzVFcTJFSnY3QnhOTWtrRVliU24yNUhXZUFTS2JXWHh4R0d3NnhUalJrZkQ5Y0l4eW1ua1IyYjV5R0FXN0dGUkVUSGdUV2NiVzR1eFlQVGkzRG1YdjcyTDJfVG8zeElGdGtfTHkzQ3c3RjdESjRnV0JSejZLWF9MRlFIZVVEdm56a0swb1plLXVpbDBkVG12THdyY3lmbGdCeGpaNHJCbV9PU2Flb01Qc0c3a3VJVm42VURTOWl2bF9sV0l0RERzakFCMDlGNFM2RVdQZDVvTQ?oc=5>

### Novo Nordisk (NVO) issues 2025 annual report and highlights global reach
- Summary: Novo Nordisk releases its 2025 annual report, detailing financial performance and global operations.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQSzlBZ3o2REVXV01DZDJKNGVodmJrOXVuQ19FLXA2cGRmLVZfOE5rNm5HTnJVV0ZmYk5aUTJCSUl2aGxpbHg4OHBvRHVaTktCRnl0SVhSdDNtQWhEU01SbWdkWlkwZ1NBSllrbVBqX0hjR0FOU3YxOE80TGNNYWUzU1U5RGlEbk9LdlBXWWg1eW1fMUc3N1Q1cjZJcm4xelUwbGhxeVRnSEZtYl9Bd2RwcA?oc=5>

### Novo Nordisk gets FDA nod for 25 mg Ozempic oral dose (NVO:NYSE)
- Summary: FDA approval of 25 mg oral Ozempic expands product line and sales prospects.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNOUVFOEx6b09KbVptWDA3Wlp5MnVnM3B2X0lWWFg4T2p4aGdVV2plNkx1RnJLLU5NdkowU0FKZUt6bExvYnJzU3Z6ZW9ZR1VkV1hmS3AwMXhWNVlKTnhGYVdGLWIwUkJMTF9GamNUZ2ZtV3BhX0Z5UC1VQTFobi0yaDc3TkdqbERqMjZKMEV2RkE4V0NhUmc?oc=5>

### Novo plans to bring a stronger Ozempic pill to pharmacies in January
- Summary: Launch of stronger Ozempic pill expected to increase prescriptions and revenue.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQTGtGQmx1Z01LR3ZNdXJUWFVGT2FLLTB5NjAwSE1vZGlOUW1uQkkzd0tWQkcyTmVrMlNTQlc1QXdVLXMyUERBOEdhVDZJN2xvTEF5N3V4bi1pRXR6VFA0bkp6NkZGVmRDdVpsWWdBTlk2NllhUy1TVlJ2ZF82WVJySHFHT241S1BpeUI0Rm42X3FtWWU3RnJSSUxCRS1Dcnc?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVO** | **10.33** | **5.51** | **1.48** | **5.60** | **180,214,546,432.00 USD** | **-10.25** |
| LLY | 46.37 | 31.61 | 28.33 | 38.60 | 1,272,464,932,864.00 USD | 42.25 |
| ROG.SW | N/A | N/A | N/A | N/A | N/A unknown currency | N/A |
| SAN.PA | 28.57 | 1.63 | 9.01 | 15.70 | 118,679,937,024.00 EUR | 23.01 |

Peers fetched as_of: 2026-12-07; NVO reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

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

- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPNThNWTdNOXpmZXdhUWRJUWZYV0cyRWF6QVNLdXA3YkhPcG5Eb3c1RndLRUloWVVBOWFNaEhqemg3NURJZEhJb3VORldxb0NyOE1STDBSb3NwdjRISHhKRGlGRDd2RjhYWnhLdGdISGJKN1JsLS1DWUVvOEwzZlE2LXlCc0h4Qms2MlRjQkRMNzA4SUp1bmpwaFYzVGRnZ3ZtTHZmRVF3U2U5RFMxc0Y4aGtyNU52LWpMai03WWlfUHdFNVU?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNcTJkOEdaT0lkWHp4Q3lrTjlyTVdRSkRqV3dENHF3OV96XzhBQktzRnVKckZWcE52QVNLRVZnOUFSOHMxNUZlby1jRkZCRXg0bEJFRWJ4Vk1HLUY5Mk82YmhoOXV3cTBzR0tLR3VJZDFpU2prNE52Qzd3N2pieXhUeXkwZEx3ajc5dDQ2S0xB?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxPTm5IVm81dzZ5SDA5dl9LNGpGWFdmX0ZMYXBVZDZTWXdCb09RTThfbUl1NDJXVVIyeEhIN3FyLUJxRkVXSUlESzlzYXhVNURYM0lYNU9xQ09qY3lPZzRybGhNcFZKMHVxR0MwNVFkMklzd0ZRZlVGMGhyUkZ5QlZTU0h1eGE1YVQ4c3hIQnFGM2hPUHNrTUxBVE5kaU1sSUhQdFRYMV9Ia2dKd09DMHZfMldJdy1TLTlKU0ZuUVZwZkhGYW5xMU9iSEppR2RrY2RBdU9wQkxCejZWSWdOb2doQzVrWTFzS0I4ektJ?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPX1dRWF9jMmJDbVQ0a1JyNmxFVERReHJDeFM4bmVRWXlMbGFiRkZhV1pRUVpiOEEzcTJHdzJjSklFRXdWS2dWVlRiOS1SZDFzeU0wcGJ6U1JSekNVS2U2eHVqclNTcHpCTnlsclBORE5vaWVWTXBoakVkQklXNlhteUl1ZWJnYVB3MHpXNGk1dThmX3VHTHl5NHFaM0VPaHRCekxiWHVNc0h4NEV3M3ZhcnZMVnJIaUJXMXRGYQ?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxQbzVFcTJFSnY3QnhOTWtrRVliU24yNUhXZUFTS2JXWHh4R0d3NnhUalJrZkQ5Y0l4eW1ua1IyYjV5R0FXN0dGUkVUSGdUV2NiVzR1eFlQVGkzRG1YdjcyTDJfVG8zeElGdGtfTHkzQ3c3RjdESjRnV0JSejZLWF9MRlFIZVVEdm56a0swb1plLXVpbDBkVG12THdyY3lmbGdCeGpaNHJCbV9PU2Flb01Qc0c3a3VJVm42VURTOWl2bF9sV0l0RERzakFCMDlGNFM2RVdQZDVvTQ?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQSzlBZ3o2REVXV01DZDJKNGVodmJrOXVuQ19FLXA2cGRmLVZfOE5rNm5HTnJVV0ZmYk5aUTJCSUl2aGxpbHg4OHBvRHVaTktCRnl0SVhSdDNtQWhEU01SbWdkWlkwZ1NBSllrbVBqX0hjR0FOU3YxOE80TGNNYWUzU1U5RGlEbk9LdlBXWWg1eW1fMUc3N1Q1cjZJcm4xelUwbGhxeVRnSEZtYl9Bd2RwcA?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNOUVFOEx6b09KbVptWDA3Wlp5MnVnM3B2X0lWWFg4T2p4aGdVV2plNkx1RnJLLU5NdkowU0FKZUt6bExvYnJzU3Z6ZW9ZR1VkV1hmS3AwMXhWNVlKTnhGYVdGLWIwUkJMTF9GamNUZ2ZtV3BhX0Z5UC1VQTFobi0yaDc3TkdqbERqMjZKMEV2RkE4V0NhUmc?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQTGtGQmx1Z01LR3ZNdXJUWFVGT2FLLTB5NjAwSE1vZGlOUW1uQkkzd0tWQkcyTmVrMlNTQlc1QXdVLXMyUERBOEdhVDZJN2xvTEF5N3V4bi1pRXR6VFA0bkp6NkZGVmRDdVpsWWdBTlk2NllhUy1TVlJ2ZF82WVJySHFHT241S1BpeUI0Rm42X3FtWWU3RnJSSUxCRS1Dcnc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
