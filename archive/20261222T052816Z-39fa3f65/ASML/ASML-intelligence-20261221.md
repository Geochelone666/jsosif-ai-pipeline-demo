# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:51:19.960143+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 20, 'rule': 7, 'ai': 5, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/ASML** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 20 unique headlines; 11 named publishers; 1 exact duplicates; 20 HTTPS source links; largest publisher share 30.0%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1408.5601 |
| Return 1D (%) | -1.8035 |
| Return 1W (%) | 10.7733 |
| Return 1M (%) | 11.2413 |
| Return YTD (%) | 32.4654 |
| Return 1Y (%) | 34.2014 |
| Annualized volatility (%) | 50.7234 |
| Beta vs SPY | 2.1323 |
| Max drawdown (%) | -37.1547 |
| Sharpe (rf=0) | 0.8352 |
| Downside deviation (rf=0, %) | 33.9303 |
| Sortino (rf=0) | 1.2486 |
| Historical VaR 95% (1D, %) | 4.7720 |
| Historical ES 95% (1D, %) | 6.5918 |
| Correlation vs SPY | 0.6664 |
| Tracking error vs SPY (%) | 41.8628 |
| P/E (trailing) | 34.76 |
| P/B | 1209.46 |
| EV/EBITDA | 1852.05 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 22.00 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1459.3500 |
| Close vs MA50 (%) | -3.4803 |
| MA200 | 1588.5295 |
| Close vs MA200 (%) | -11.3293 |
| RSI (14, Wilder) | 53.0866 |
| MACD (12,26) | -21.7467 |
| MACD signal (9) | -44.8064 |
| MACD histogram | 23.0598 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1408.5601 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.8035 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 10.7733 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 11.2413 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 32.4654 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 34.2014 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 50.7234 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.9303 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2486 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7720 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.5918 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6664 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 41.8628 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.1323 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.1547 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8352 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.0038 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.7621 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.0866 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 23.0598 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.4803 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -11.3293 -> Clearly below the moving-average trend level.

## TAILWINDS

### ASML Stock: Taiex Jump Hits US Export Law Barrier US Export Law
- Summary: ASML Stock: Taiex Jump Hits US Export Law Barrier US Export Law
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxQWDdEZFZJdDlsWHdvVE12NFh4N0tVU2lUb0QzQTdQLXR5aGh0UDFBQVdoVy0xblhiOTgyRlRsMXZIYTJhMTNKSjFSX2d5V0FKQTJMeG1fcE5OcGdKYktmYl94V1lxcXdqV01RTkdRZEd1bDZEMEVFOTYyVzJPRC1JRm9xSnRoRTR0ekp0aw?oc=5>

### ASML Holding N. V’s (ASML) Edge Lithography Monopoly Continues to Drive Growth
- Summary: ASML’s monopoly in edge lithography fuels growth prospects.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOWm4tSEdBME9sMEhCTEw2TlY3TDVXNW9BZU90SXN1dndSck9GdGlaZWFDa1dnQjZ3T1FvQk5mM2ZkM0JvYzJ1X1FVU3U1TG9LZTVfN1FhRnNIMHQxaGxXdm1vSnY3eUxTc1BJWDAxT3FpZEVjODhxbmNjcUJYcFR3UWdqV0hUNDRxbk1Kemppcw?oc=5>

## HEADWINDS

### ASML Stock Falls 2.7% as House Weighs Curbs on Its China DUV Sales
- Summary: ASML Stock Falls 2.7% as House Weighs Curbs on Its China DUV Sales
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxOTjYyRkFfOVhhUURIVFJwazNWSHUwbmxJd2ttTTdiTVRaYTdWeFNvSWVGb05zZ3h3UllYRlNnT2dPbXpDRVZoTXBjVnVoYUF3RjdNRmZtV0VzeGVRNElMUFBjNXVObkRrcDJQWF9JeUpIWGxhVExoVktIR3oyZnRXWGJqOFhINGd5X01NcXhNUU1BWUhnbTA4LWszZnF4czlJWHpDVXJsWFJsQU56WENnczMyWklRQWJ4eG5wS3FwdE1rQkk?oc=5>

### ASML (NasdaqGS:ASML) Stock Could Be 27% Overvalued After China Sales Curbs
- Summary: Valuation concerns due to China sales restrictions.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOYzZsOTBIbFpKT2ctMHkyaUhuQWJ4VVFjOUhUWjBjc0Rha2hEcEFnVW0talVQMWlsTVM3TnoxR3ZuX3NtazlSdXlaQ3VJUy1PQW8tck9LOXBTTFZ6NXhWVkdvZmwtYVB2ZG1PT1Vnb3lxem9YdlNyZ1pPYThMZHR6aktXRjA2SmRwZ2NGNm9Zc3BRcllxWFU2Z25Paw?oc=5>

## CATALYSTS

### ASML reports transactions and completion of its current share buyback program
- Summary: ASML reports transactions and completion of its current share buyback program
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNNHFXTWVxQTNFQUVqSFhBMGhURDhPNVNtZzgwdmRZODA4UTZfa25qUXQ2NUNPWjZ5WF9SQ2VLWUlYY05nRWRnR1E4bVlFT1A1ZFpuNFBPNl9uSm9Fdk5YNHRBRzY2YkxXcEw5REFWWFEwVTUyRGZiakh2ZDFNRDhIZlg3d3pRQ0hLLU1TQ3BhMVBIOVhkNjItNEhKeVdsdExZcEJoZnNWeXR4alJod1E?oc=5>

### ASML Holding (ENXTAM:ASML) Back In The Spotlight As Fair Value Debate Heats Up
- Summary: ASML Holding (ENXTAM:ASML) Back In The Spotlight As Fair Value Debate Heats Up
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPWTRGZENIaWNBQzRvWUtUUVcxcWN5WWJyUmdVTkI3RUNkMTJycGNERzRJOHQ3R0dUSUcyeHZsNGk2T3Y2d19xaU15TlVCTGpzdmo3aEFyV3llRDZJYi11ZUVOZFk4SjZkUzJhWUtXcVc5bGhyaTdpdEFYdkxIZTNKRmFZWDNraGswbUxQb3A4SXpHUHY0UW1uWFpR?oc=5>

### ASML (ASML) Completes Share Buyback Program
- Summary: ASML (ASML) Completes Share Buyback Program
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNM3NmTmNRMjd0MHRta1JlZzNoR2N2dXJHQXc2TzlySjNPMTdtWEcteUYyaE9pU3I4cDYtaE9BNjhyWmxPNU55UVBLeExLWGdSeHl6VkZUYzE2M1p4cnVFWTloZDljMGU4WjFVTkpyRUhzLUFTNU83YzdxcXE0cGU5MU9fUHF1cFJ5S0VCeFJncFg0YlNXRzc4YlAtOS04VW9nSlhTZDh3?oc=5>

### ASML Shed 30% of Its Value Over Half a Year: These professional Analysts Expect It to Double Quickly
- Summary: ASML Shed 30% of Its Value Over Half a Year: These professional Analysts Expect It to Double Quickly
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxQRkRVQ2FXdE9XQzRnRjVrQVZWZWxqaVJnUElYcEtaUnk3eWhHLTJEcjdORE9GWE5Pb1BSaEoxS25nOGo2WkM5OS1Mbmsxdk5SYldBTDdoZUZHTG9DZ3JJRnhoRDFfcVVzN2Myb1B1NHJLamRBT1hTcENoSUNtVERSLWRTZnVZM3dOczdmVlBHemYxd2RZaHQ2Y2t2b3JSVDI0a0xhMUVrZnFTVnJoeFlianhBSEhUZDFFeVJhbHAzN2c3UGxCY0xZVTEtc1l0c1NQUVJ4UkFCZktUQQ?oc=5>

### ASML Stocks Rise 4.61% as TSMC and Samsung Unveil New Texas Fabs
- Summary: ASML Stocks Rise 4.61% as TSMC and Samsung Unveil New Texas Fabs
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQbzBKcjFRbzcxcUhTeEw4Y05kYzBNNXhxcUx0TEZydWpGUDlKUC1CbGRoTUk1Rnp5N2F4NXBuMVE4RjZfQ2xnRjNmQXVtS3JwejZfbXhNeWZHbngzckxReWx1c3JIajdac3lZNURGQUNhMGQ2WTg1ZHdyR2xNaWNrUERuS0RQYkIxUGs4Qm91Z1UtejBxZEhMczNsYkVHSjktaGhVbmV4ZG4tT0hIZVhmWUVwY0hVWG1Ha1NsQjk2TEM?oc=5>

### The Numbers Behind ASML’s Stock Price Rise Today
- Summary: ASML shares climbed today, driven by strong earnings and market optimism, reflecting investor confidence in the company's growth prospects.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNOGpyOVVnNllaMjBiaEdyV01rZVhYajlZNHhfVm9HUHFnZExSVkdkVG9ncmREVmJBWE5hZVQ2V0dWS1B2ZlpITVZYZUY3TXRWcFFFY1Fub0Nrd2IzYWxtenZsLXozYVQ2UlpBeU5IWXZxbUQ0Y01tWmdiSkRJX05lYXNFaUVZZjdRR1J6aA?oc=5>

## RISKS

### ASML shares dip as US Match Act moves closer to passage
- Summary: US Match Act regulatory pressure may limit ASML's sales to China, potentially reducing revenue.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxON2NxN19DeEM1X2pvbVRCaEpVenNTbWt4TFBnbDZiTVFCZWVKS2dJY0d5SmRQdmRJVWVkWjhzT0VKMkU1b2RTUWh2aFdYTUd6M0t5Mkt4ZWZPYkFXYW1FZXpLT0w0U1VKMGlQZTBWODcyemFYWG5ZOU1qVzFpWlJoNmgwVFgySWdnRVJGRFZ5d3g4N1BzQmliR2Z6UDRLc2NEOXJiX1lTT2xYaF94?oc=5>

### ASML falls as Washington advances tougher China chip-equipment curbs
- Summary: Stricter U.S. curbs on China chip equipment could cut ASML's market access and sales.
- Date: 2026-12-21 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxORkNkaFVpSlpDUmZRdjlEQkkwQXNENVhibUxsblRyMUdWMk50TldmT2Y0S01nd1ZMaC03WHk3WFIzdVZWd1RzcE1lYURyMVNkMlJUQzVrZUNCVmxFaC1RUUNTNWY1TEJsWlhDSHhZS2kzdmJCc09XMUhWbXFQaGc2MGY4ckFmd0hHWDhlTDZmcEZreTVIMjNveTR1bFVyWTJDb1dR?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ASML** | **34.76** | **1,209.46** | **1,852.05** | **55.20** | **542,884,003,840.00 USD** | **34.20** |
| AMAT | 25.04 | 9.62 | 20.81 | 53.10 | 250,109,771,776.00 USD | 24.55 |
| LRCX | 28.48 | 17.17 | 23.23 | 54.40 | 238,754,054,144.00 USD | 11.45 |
| KLAC | 36.94 | 29.38 | 29.31 | 28.90 | 191,587,581,952.00 USD | 18.66 |

Peers fetched as_of: 2026-12-21; ASML reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMijAFBVV95cUxQWDdEZFZJdDlsWHdvVE12NFh4N0tVU2lUb0QzQTdQLXR5aGh0UDFBQVdoVy0xblhiOTgyRlRsMXZIYTJhMTNKSjFSX2d5V0FKQTJMeG1fcE5OcGdKYktmYl94V1lxcXdqV01RTkdRZEd1bDZEMEVFOTYyVzJPRC1JRm9xSnRoRTR0ekp0aw?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOWm4tSEdBME9sMEhCTEw2TlY3TDVXNW9BZU90SXN1dndSck9GdGlaZWFDa1dnQjZ3T1FvQk5mM2ZkM0JvYzJ1X1FVU3U1TG9LZTVfN1FhRnNIMHQxaGxXdm1vSnY3eUxTc1BJWDAxT3FpZEVjODhxbmNjcUJYcFR3UWdqV0hUNDRxbk1Kemppcw?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxOTjYyRkFfOVhhUURIVFJwazNWSHUwbmxJd2ttTTdiTVRaYTdWeFNvSWVGb05zZ3h3UllYRlNnT2dPbXpDRVZoTXBjVnVoYUF3RjdNRmZtV0VzeGVRNElMUFBjNXVObkRrcDJQWF9JeUpIWGxhVExoVktIR3oyZnRXWGJqOFhINGd5X01NcXhNUU1BWUhnbTA4LWszZnF4czlJWHpDVXJsWFJsQU56WENnczMyWklRQWJ4eG5wS3FwdE1rQkk?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOYzZsOTBIbFpKT2ctMHkyaUhuQWJ4VVFjOUhUWjBjc0Rha2hEcEFnVW0talVQMWlsTVM3TnoxR3ZuX3NtazlSdXlaQ3VJUy1PQW8tck9LOXBTTFZ6NXhWVkdvZmwtYVB2ZG1PT1Vnb3lxem9YdlNyZ1pPYThMZHR6aktXRjA2SmRwZ2NGNm9Zc3BRcllxWFU2Z25Paw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNNHFXTWVxQTNFQUVqSFhBMGhURDhPNVNtZzgwdmRZODA4UTZfa25qUXQ2NUNPWjZ5WF9SQ2VLWUlYY05nRWRnR1E4bVlFT1A1ZFpuNFBPNl9uSm9Fdk5YNHRBRzY2YkxXcEw5REFWWFEwVTUyRGZiakh2ZDFNRDhIZlg3d3pRQ0hLLU1TQ3BhMVBIOVhkNjItNEhKeVdsdExZcEJoZnNWeXR4alJod1E?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPWTRGZENIaWNBQzRvWUtUUVcxcWN5WWJyUmdVTkI3RUNkMTJycGNERzRJOHQ3R0dUSUcyeHZsNGk2T3Y2d19xaU15TlVCTGpzdmo3aEFyV3llRDZJYi11ZUVOZFk4SjZkUzJhWUtXcVc5bGhyaTdpdEFYdkxIZTNKRmFZWDNraGswbUxQb3A4SXpHUHY0UW1uWFpR?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNM3NmTmNRMjd0MHRta1JlZzNoR2N2dXJHQXc2TzlySjNPMTdtWEcteUYyaE9pU3I4cDYtaE9BNjhyWmxPNU55UVBLeExLWGdSeHl6VkZUYzE2M1p4cnVFWTloZDljMGU4WjFVTkpyRUhzLUFTNU83YzdxcXE0cGU5MU9fUHF1cFJ5S0VCeFJncFg0YlNXRzc4YlAtOS04VW9nSlhTZDh3?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxQRkRVQ2FXdE9XQzRnRjVrQVZWZWxqaVJnUElYcEtaUnk3eWhHLTJEcjdORE9GWE5Pb1BSaEoxS25nOGo2WkM5OS1Mbmsxdk5SYldBTDdoZUZHTG9DZ3JJRnhoRDFfcVVzN2Myb1B1NHJLamRBT1hTcENoSUNtVERSLWRTZnVZM3dOczdmVlBHemYxd2RZaHQ2Y2t2b3JSVDI0a0xhMUVrZnFTVnJoeFlianhBSEhUZDFFeVJhbHAzN2c3UGxCY0xZVTEtc1l0c1NQUVJ4UkFCZktUQQ?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQbzBKcjFRbzcxcUhTeEw4Y05kYzBNNXhxcUx0TEZydWpGUDlKUC1CbGRoTUk1Rnp5N2F4NXBuMVE4RjZfQ2xnRjNmQXVtS3JwejZfbXhNeWZHbngzckxReWx1c3JIajdac3lZNURGQUNhMGQ2WTg1ZHdyR2xNaWNrUERuS0RQYkIxUGs4Qm91Z1UtejBxZEhMczNsYkVHSjktaGhVbmV4ZG4tT0hIZVhmWUVwY0hVWG1Ha1NsQjk2TEM?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNOGpyOVVnNllaMjBiaEdyV01rZVhYajlZNHhfVm9HUHFnZExSVkdkVG9ncmREVmJBWE5hZVQ2V0dWS1B2ZlpITVZYZUY3TXRWcFFFY1Fub0Nrd2IzYWxtenZsLXozYVQ2UlpBeU5IWXZxbUQ0Y01tWmdiSkRJX05lYXNFaUVZZjdRR1J6aA?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxON2NxN19DeEM1X2pvbVRCaEpVenNTbWt4TFBnbDZiTVFCZWVKS2dJY0d5SmRQdmRJVWVkWjhzT0VKMkU1b2RTUWh2aFdYTUd6M0t5Mkt4ZWZPYkFXYW1FZXpLT0w0U1VKMGlQZTBWODcyemFYWG5ZOU1qVzFpWlJoNmgwVFgySWdnRVJGRFZ5d3g4N1BzQmliR2Z6UDRLc2NEOXJiX1lTT2xYaF94?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxORkNkaFVpSlpDUmZRdjlEQkkwQXNENVhibUxsblRyMUdWMk50TldmT2Y0S01nd1ZMaC03WHk3WFIzdVZWd1RzcE1lYURyMVNkMlJUQzVrZUNCVmxFaC1RUUNTNWY1TEJsWlhDSHhZS2kzdmJCc09XMUhWbXFQaGc2MGY4ckFmd0hHWDhlTDZmcEZreTVIMjNveTR1bFVyWTJDb1dR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
