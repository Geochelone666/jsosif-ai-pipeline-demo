# CP.TO Intelligence Report

- ticker: **CP.TO**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/CP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T05:03:44.779862+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 2, 'ai': 4, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/CP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 8 named publishers; 0 exact duplicates; 15 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 130.0400 |
| Return 1D (%) | 1.8484 |
| Return 1W (%) | 0.8218 |
| Return 1M (%) | 0.9862 |
| Return YTD (%) | 29.5184 |
| Return 1Y (%) | 28.0604 |
| Annualized volatility (%) | 22.2758 |
| Beta vs SPY | 0.3565 |
| Max drawdown (%) | -11.9692 |
| Sharpe (rf=0) | 1.2302 |
| Downside deviation (rf=0, %) | 14.9238 |
| Sortino (rf=0) | 1.8362 |
| Historical VaR 95% (1D, %) | 1.8907 |
| Historical ES 95% (1D, %) | 3.0271 |
| Correlation vs SPY | 0.2532 |
| Tracking error vs SPY (%) | 24.0283 |
| P/E (trailing) | 30.29 |
| P/B | 2.48 |
| EV/EBITDA | 16.57 |
| Revenue growth (%) | 15.20 |
| Forward P/E (estimate) | 22.10 |
| Gross margin (%) | 52.76 |
| Operating margin (%) | 39.78 |
| Return on equity (%) | 8.27 |
| Free cash flow yield (%) | 2.41 |
| MA50 | 129.6906 |
| Close vs MA50 (%) | 0.2694 |
| MA200 | 123.1149 |
| Close vs MA200 (%) | 5.6249 |
| RSI (14, Wilder) | 49.0466 |
| MACD (12,26) | -0.8405 |
| MACD signal (9) | -0.1379 |
| MACD histogram | -0.7026 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CP.TO': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 130.0400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.8484 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.8218 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.9862 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 29.5184 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 28.0604 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.2758 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.9238 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8362 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8907 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0271 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2532 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.0283 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3565 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -11.9692 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2302 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.0974 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.7640 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 39.7760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.2680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.4107 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 30.2947 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.0466 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.7026 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.2694 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 5.6249 -> Clearly above the moving-average trend level.

## TAILWINDS

### Canadian Pacific Kansas City Ltd. stock rises Thursday, outperforms market
- Summary: Canadian Pacific Kansas City Ltd. stock rises Thursday, outperforms market
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxOQU01M1lNS21EOHMxLWlGTzJGMlI0bWEtckxkV2VLQjI0TTBnYmhsbmotZEpMMXJwV2pramptWXJMdld5RHN6MWlVTnFMdlljUlo4X2tkRGlwa1pielZJbU9zUVNRZlZUemVpOHZUVmRjMW03ekhYczQ2VlFrLXVDcHRBZHQwd193TkctcGhRdWNpcHBKZjk2X1QwYkhSZDhYZU5uQ2tMYkdrWjFHc2xNTHJOM0FlcElWWVZXNGx4aXJIcl9LdGNqbkN0NFI?oc=5>

### CPKC Stock: RBC Raises Price Target to 150 Dollars
- Summary: RBC lifts CP.TO price target to $150, signaling bullish outlook.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxNSTdFNTVaQWNyMExYX1NKNkwxRjM1VnVwdmcyWU9SalFuQTFweUMwMU5DNGFnaGNIOFdWa2dUXzI1d2szUnU1ME5SUUg2N1U0V1ZFRGV3djAtYzMycTFTQmdnWC1iWk1uSWhNUFBBNWJ0OHVnZWNHRU5MNjRIRUpyNVd4M0ZUMlU?oc=5>

### Where Could Canadian Pacific Kansas City (TSX:CP) Go? Analysts' Price Targets Point to C$142.77
- Summary: Analysts project a target price of C$142.77 for CP.TO, indicating bullish outlook.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxONFgyS2x4MWQ0M0t2ZXJJUzZ5ajFPOFN4SW5ja2MxYVp6WGtuV3I0RGZUUDZFTzVubmZNUXRJYUpmTlp0NERhY0pCVnZVWURLX3lSX0pFT25tTlFSWEpYdkZLMWVpS1N5T1dsOHZ3WXZKd3YyNmV1SVlNLVFyTXJyWS1oR0RmX25xcXhnMWVseUdxMXJNeTl3RHptZnU3LU1nVmxrU0IxaFBJbTMyQ3FQVW5hd3p2b2xLalZjMw?oc=5>

### CPKC Stock Watch: Cross-Border Freight and Network Synergies Under the Microscope (TSX:CP)
- Summary: Analysts evaluate CP.TO's cross-border freight synergies, suggesting potential upside.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNUUpObWd6aDdHZzE1aXFldXNFSnJGNFJDVTl6MkZ3dENaWlMwbjZpZG9sakE3NUc3N09HU3hIekRTLUhmM3RSSFNxbTJsbDluSWxZaWg1YUt4cThTQ0Z5QTlFclpHTWlzenNSeThwemplV3M2MmpyTnc3S0phNTY1djZJQWdab0F1ckNlZms5T0ZNVDZyeks5N2oxcmxfcnFjd05hdWpyTGFybm80MmRYQUg4cGFFcktfTWtGNzJBNA?oc=5>

## HEADWINDS

### Canadian Pacific Kansas City Ltd. stock falls Wednesday, underperforms market
- Summary: Canadian Pacific Kansas City Ltd. stock falls Wednesday, underperforms market
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQUERLZXZhcUJ2eWVLaG5RejF3QU5BUUNVXzZIRFBTWDRnOXZjaVRSY0RwX011emNHWTRpTzFyLVJRUjNoT2J4cnl1N2lPYk8yd19ILTRmSDdKVkwtTFZYTWd2aF9jR1VDVzZxcHVpTFNkNmJTU1BpOFVNYWtEczdYRHNEaC1Dc3M1a1liazlEVHJpekdWTnBPbVZ6OUk3ZVM1S2JHM1psbmJVa21keE1XbUJWREZlMDBoYjNrVjFHWjNuMnVPdU1GVXAtSXVicnFo?oc=5>

### Why Did Canadian Pacific Kansas City (TSX:CP) Fall 1.651% on December 15, 2026?
- Summary: CP.TO shares dropped 1.65% on Dec 15, 2026, reflecting short‑term market pressure.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPd2o3bnB5UmZaYUxNb2M4d0J1WlFLTkxmUzQ3WDR1Mk91Y1ZsUXlGZ0k4WFJ2LXN5ZHJPcVNfUWlGbDNRYXJxSmVQQTdqd2J3NW9DU1dDdjBwV2RyRWtoNmsyX01kdVhSQVNDT3ZJcVVZb0FLVXdkWFh1NWYtdm00OU9iU1JiT292UTU2UklVVUpwMThYMW9RZERuVnpucmxMTnRlX0JMcE02RTc5?oc=5>

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CP.TO** | **30.29** | **2.48** | **16.57** | **15.20** | **113,645,330,432.00 CAD** | **28.06** |
| CNR.TO | 21.72 | 4.73 | 13.50 | 14.60 | 103,682,129,920.00 CAD | 30.53 |
| UNP | 22.04 | 7.69 | 14.85 | 15.30 | 169,230,630,912.00 USD | 23.08 |
| NSC | 27.18 | 4.35 | 15.26 | 13.60 | 72,829,714,432.00 USD | 12.15 |

Peers fetched as_of: 2026-12-22; CP.TO reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-29
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/16875/000001687526000033/cp-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMizAFBVV95cUxOQU01M1lNS21EOHMxLWlGTzJGMlI0bWEtckxkV2VLQjI0TTBnYmhsbmotZEpMMXJwV2pramptWXJMdld5RHN6MWlVTnFMdlljUlo4X2tkRGlwa1pielZJbU9zUVNRZlZUemVpOHZUVmRjMW03ekhYczQ2VlFrLXVDcHRBZHQwd193TkctcGhRdWNpcHBKZjk2X1QwYkhSZDhYZU5uQ2tMYkdrWjFHc2xNTHJOM0FlcElWWVZXNGx4aXJIcl9LdGNqbkN0NFI?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxNSTdFNTVaQWNyMExYX1NKNkwxRjM1VnVwdmcyWU9SalFuQTFweUMwMU5DNGFnaGNIOFdWa2dUXzI1d2szUnU1ME5SUUg2N1U0V1ZFRGV3djAtYzMycTFTQmdnWC1iWk1uSWhNUFBBNWJ0OHVnZWNHRU5MNjRIRUpyNVd4M0ZUMlU?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxONFgyS2x4MWQ0M0t2ZXJJUzZ5ajFPOFN4SW5ja2MxYVp6WGtuV3I0RGZUUDZFTzVubmZNUXRJYUpmTlp0NERhY0pCVnZVWURLX3lSX0pFT25tTlFSWEpYdkZLMWVpS1N5T1dsOHZ3WXZKd3YyNmV1SVlNLVFyTXJyWS1oR0RmX25xcXhnMWVseUdxMXJNeTl3RHptZnU3LU1nVmxrU0IxaFBJbTMyQ3FQVW5hd3p2b2xLalZjMw?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNUUpObWd6aDdHZzE1aXFldXNFSnJGNFJDVTl6MkZ3dENaWlMwbjZpZG9sakE3NUc3N09HU3hIekRTLUhmM3RSSFNxbTJsbDluSWxZaWg1YUt4cThTQ0Z5QTlFclpHTWlzenNSeThwemplV3M2MmpyTnc3S0phNTY1djZJQWdab0F1ckNlZms5T0ZNVDZyeks5N2oxcmxfcnFjd05hdWpyTGFybm80MmRYQUg4cGFFcktfTWtGNzJBNA?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxQUERLZXZhcUJ2eWVLaG5RejF3QU5BUUNVXzZIRFBTWDRnOXZjaVRSY0RwX011emNHWTRpTzFyLVJRUjNoT2J4cnl1N2lPYk8yd19ILTRmSDdKVkwtTFZYTWd2aF9jR1VDVzZxcHVpTFNkNmJTU1BpOFVNYWtEczdYRHNEaC1Dc3M1a1liazlEVHJpekdWTnBPbVZ6OUk3ZVM1S2JHM1psbmJVa21keE1XbUJWREZlMDBoYjNrVjFHWjNuMnVPdU1GVXAtSXVicnFo?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPd2o3bnB5UmZaYUxNb2M4d0J1WlFLTkxmUzQ3WDR1Mk91Y1ZsUXlGZ0k4WFJ2LXN5ZHJPcVNfUWlGbDNRYXJxSmVQQTdqd2J3NW9DU1dDdjBwV2RyRWtoNmsyX01kdVhSQVNDT3ZJcVVZb0FLVXdkWFh1NWYtdm00OU9iU1JiT292UTU2UklVVUpwMThYMW9RZERuVnpucmxMTnRlX0JMcE02RTc5?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
