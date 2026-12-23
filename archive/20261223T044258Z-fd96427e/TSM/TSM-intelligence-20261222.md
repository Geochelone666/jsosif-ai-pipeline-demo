# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:53:25.551579+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 2, 'ai': 9, 'unknown': 0, 'irrelevant': 13})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 11 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 358.0400 |
| Return 1D (%) | 0.8393 |
| Return 1W (%) | 10.7797 |
| Return 1M (%) | 12.6902 |
| Return YTD (%) | 19.1151 |
| Return 1Y (%) | 25.2739 |
| Annualized volatility (%) | 47.3805 |
| Beta vs SPY | 2.2958 |
| Max drawdown (%) | -34.4589 |
| Sharpe (rf=0) | 0.6834 |
| Downside deviation (rf=0, %) | 32.1950 |
| Sortino (rf=0) | 1.0058 |
| Historical VaR 95% (1D, %) | 4.5118 |
| Historical ES 95% (1D, %) | 6.3861 |
| Correlation vs SPY | 0.7681 |
| Tracking error vs SPY (%) | 36.6384 |
| P/E (trailing) | 23.20 |
| P/B | 66.67 |
| EV/EBITDA | 3.19 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 14.82 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 380.4740 |
| Close vs MA50 (%) | -5.8963 |
| MA200 | 399.7138 |
| Close vs MA200 (%) | -10.4259 |
| RSI (14, Wilder) | 50.5613 |
| MACD (12,26) | -9.8565 |
| MACD signal (9) | -13.8606 |
| MACD histogram | 4.0041 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 358.0400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.8393 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 10.7797 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 12.6902 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 19.1151 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.2739 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 47.3805 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.1950 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0058 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5118 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3861 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7681 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.6384 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.2958 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.4589 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6834 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.8174 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.2012 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.5613 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 4.0041 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -5.8963 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -10.4259 -> Clearly below the moving-average trend level.

## TAILWINDS

### TSMC’s November Revenue Surged Once Again. Is This a Signal to Buy Nvidia Stock?
- Summary: TSMC’s November Revenue Surged Once Again. Is This a Signal to Buy Nvidia Stock?
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPcGlUWWxwQnNXckdELXhHNHZHWUFSaFVvZUIxYUp5bS1nZUNNYjBYSnNWT0s4MFFfSTJjTFRDb1ozN0tzMnZhdzZNRjlZS2R2OFNSSEY2VWgybWs2cGtFR1hvVHNneThfTFFCNlJTMGJLNmlFTHBLSFNNdU5RT2YxZUR1V0N1ODQwdzUtMlBZckNYRW1yMDZWbXpra3JVZUVjWUEyNmRkdTV2Zkk0d3VmbzVwcmFqeDNqckNBUzNn?oc=5>

### TSMC Stock Gains as Goldman Raises Price Target to $700
- Summary: TSMC Stock Gains as Goldman Raises Price Target to $700
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOUkRxbXFTNG4yTnlBbUFMTFpNeWNaSmhRS1V3R2NlOVRRSGw4QWVmQmg2WTFsT2ozc01uTjBFZ1RIUXFGYzhNYjYxWTJIbkNwS1lkM3NlUlFNOFB1emhGZlNJMmN5NjQydmIxYUE3dUJxTE9CQ0loRzZXVjZ3SDI4VW80dTh2R2VjNi1Bd0ZWUUktenFOaUZ1X3QzZW4?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) Plans $23 Billion Texas Chip Campus With State Grants
- Summary: TSM announces a $23B Texas chip campus, boosting manufacturing capacity and strengthening U.S. presence.
- Date: 2026-12-18 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNRjNta3ZqbTdEREhhQm9pWjV2MVRPUUZSVUhXUnNqTW9KN0dCdHdaZVRreTV1ZmtwZDg5NVgxRGpmMGtBdGFLeHZoWDR6SWcxeFpHNTVzZ291cWZTNTZVdGVrSmRsazNBem9OaVdLemZRb21ia1Bsa2ZFdXJGN0pSSjdGcElUN1ZtclBGektLSVk4UTktOUtrcE5KV2Z3djh6ZmpTMUhoZzU?oc=5>

### Cathie Wood's ARK Grew Its TSMC Position 21% This Week. Today, TSM Stock Is Climbing 6% as Chip Stocks Rally on U.S.-China Hopes
- Summary: Cathie Wood’s ARK increased its TSMC stake, boosting TSM stock by 6% amid chip rally hopes.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi-gFBVV95cUxNYXBtUi1hLUVSLWRORGVTR29IczZFMDlhT1ljSnM0VVNFcFpQUlBMXzA4TXBUaVNzMkxQYm04cFhEX1dMUXpqSGNmRllzQjFLVC1HTjk4dkNkWFBZeHhweWNfUlhUSF9SekJiUU0tak9nck96UGE3VzA1cF9iQlp0bGNyb0QxZ1JPRGVQTklhYWw3OGlPSXB4TVVBOHpNZjdRMzhKZzFoY3Z1bmxsbFIwYW9peWdmUlJMNUk4ajBuTnFaOHc2blRqVENQaTE3eVFRSWJlQnhqc2Y0cFFUT1dLZFNvMXBqZzdSMDlVNktCUlpZdVZvT0xwV0Rn?oc=5>

### Investors Heavily Search Taiwan Semiconductor Manufacturing Company Ltd. (TSM): Here is What You Need to Know
- Summary: High search volume indicates growing investor interest in TSM.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgJBVV95cUxQRWFVNDU4SlNzZGEzOWRpQlhyaDVFSm82Zi12eHpFVXlKU2xMZTE3bVJXc1pGdTllc3kxUG1OYXZEOUd2VUNhbGVac0VPZElDTmJwLTZ6enJRVjV6YmM3VEVLdlFkREx0dEhuQzMtVlluVmNKN3gwaXhHcHdGVUZSVkxnaE9UbWcyeGlWQzM2ZlNmN05Rbm1sWWI5N0dSaWdySGJWYUcwYTVrYWIyZUxQZ3JpSVFGT1I1LTRHQlZoOHRWNWl1U2NVRWZuNmlUZWlZQnJ2QzZERGFqbWlJYmFaV0gxN3FCZ3FrYnhhbC1Tb3RTcDNMd2pIUXhMTHZ6MXBfcVFkQ2xtYlkyQnR3UHc?oc=5>

## HEADWINDS

### Taiwan Semiconductor (TSM) Down 3.1%, Now Undervalued?
- Summary: TSM shares fell 3.1%, raising questions about undervaluation.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxOZ2NJTnV2OG0ybDNKWERqQm5ORFVhd2lpYWFZZXk2RGNoSG5aSHlIYnlENUQxWU1mSVlfSVViUll3MmQza3pKSnJiV3NEdnp0S3ByQUJrMl9EVXl4b2VTb1pzbDNjcUZGNlA2TjNIX2VQa1U1TXd4bU9MMHJtUi13SUxBSFVuUnBRX1JYVUlydXk?oc=5>

## CATALYSTS

### TSMC's $22.6 Billion Texas Bet Could Reshape America's Chipmaking Landscape
- Summary: The $22.6B Texas investment could significantly alter U.S. chip manufacturing dynamics.
- Date: 2026-12-20 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQOUxWczNLQWRhUzJURDlJTGlpT2Z6VHdRelRsWXN0d3ZLSzFYZGFFUE92WmVHUDA1WTZKX0dsNzllRDF4MGY4dV9JZkt5bnhHRG9hMXJXNVlfdy1IVFpEVW5RTG9uVERXN01rSlg3V2NhNGF6MEg0YlRNbDBxb1hSd1M3U0ZadXJ6ajdscnF3?oc=5>

### What Stands Out in TSMC’s (TSM) 63.5% Sales Jump
- Summary: TSM reports a 63.5% sales increase, indicating strong demand and revenue growth.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQQzhHRGc1MHo3YmswMy1DZ29TRWVkY1RqbDVaeXNBWlpqT1dxVUpaX29jRFA3UWFsYy1fTEFXT1ZaMzQwVGpjMDltRjRQYzRlal9QU0FjVjlyZHRUeS1oYzBFWUNnVU8wcUtFeWYzSmtENTU2NnRmbzM2cGRQeGl4RXZDR3I3MkJjakxGeUxn?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) Hits Record 74% Foundry Share On AI Demand
- Summary: TSM achieved a record 74% share of foundry business driven by AI demand, boosting revenue prospects.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNRW9CMjZXN3RlamM4TzNZbnVlanlhd3NSd2VVdThtLTZZZDc5Y2NIclpMenl6STZpdmdiSnRmaEJRaXNWcFBHRk5EUTdiOWRFa0ozQXhNWkJOMmp5bmVSOTNkQllfb0pDS0kyU0c5dDU2RGpuT09haTQtMTZ5OE43S3JFNEdJSHFrelZaQ0NYbWtVVWt0Q1ZmeUl4eVRVa1NZYzFGcUFLRQ?oc=5>

### Is Taiwan Semiconductor Stock a Buy After It Picked Texas for a New Chip Plant?
- Summary: TSM announced a new chip plant in Texas, potentially boosting future production capacity.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxQcFl3QzRrUF9ZTHVvY0VIYTRVYmQtT0JuTmc3WHhmTFVoU2J4Q1NGOXRZSzlkLTZNQnpTSmFhYXZnT2ZMdzJIbHVDdXlvV3g4X1A1VTVuMTBxQmVDUUNvRURVRFdRTXA5S2JGZU9WMWxDSW5NQlpMTEktMWZPc3h0eUVCWUtOaEY5OGdaaWRzaC05UmJlazNJLWhyTGkyaUtWSXZfZ1ZMbkVkT3F3M1hlMVZRaGRNZWd2d3luRXJn?oc=5>

### SK Hynix, Samsung and TSMC Stocks Slide as Congress Sends Trump the China Chip Bill
- Summary: TSMC shares fell after Congress passed a bill affecting China chip policy, causing market uncertainty.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNVnBMNDNpbVZJLTlXdTBmOFRDdUFmX0toZGJBcGhSYmVabjVVdDdTNUpWM25MRkdBVVY3R0FtTHhpQUEtLTZLOG9pRzRQaENrVUU2aHpGbUtBa0JEX2RJMzBZNTRyeWtiYUdUNmJ4RUhVSk01VDRuQWlpTHBaWkQ2MXZHR3ZvV2ZhdFdfaVR5VVE1TXVkajFnRTFRSS1qaGxrNUozbDVULVVWQmVFX3RpNXd2cDJxMTB3Mm9oWVNzLW41MF94?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **23.20** | **66.67** | **3.19** | **50.90** | **1,800,172,863,488.00 USD** | **25.27** |
| UMC | 11.93 | 2.20 | -0.34 | 25.60 | 32,068,591,616.00 USD | 66.58 |
| GFS | 114.30 | 1.76 | 10.11 | 12.50 | 21,026,967,552.00 USD | 8.26 |
| INTC | N/A | 2.63 | 16.46 | 20.90 | 302,264,025,088.00 USD | 60.78 |

Peers fetched as_of: 2026-12-22; TSM reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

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

- https://news.google.com/rss/articles/CBMivgFBVV95cUxPcGlUWWxwQnNXckdELXhHNHZHWUFSaFVvZUIxYUp5bS1nZUNNYjBYSnNWT0s4MFFfSTJjTFRDb1ozN0tzMnZhdzZNRjlZS2R2OFNSSEY2VWgybWs2cGtFR1hvVHNneThfTFFCNlJTMGJLNmlFTHBLSFNNdU5RT2YxZUR1V0N1ODQwdzUtMlBZckNYRW1yMDZWbXpra3JVZUVjWUEyNmRkdTV2Zkk0d3VmbzVwcmFqeDNqckNBUzNn?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOUkRxbXFTNG4yTnlBbUFMTFpNeWNaSmhRS1V3R2NlOVRRSGw4QWVmQmg2WTFsT2ozc01uTjBFZ1RIUXFGYzhNYjYxWTJIbkNwS1lkM3NlUlFNOFB1emhGZlNJMmN5NjQydmIxYUE3dUJxTE9CQ0loRzZXVjZ3SDI4VW80dTh2R2VjNi1Bd0ZWUUktenFOaUZ1X3QzZW4?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNRjNta3ZqbTdEREhhQm9pWjV2MVRPUUZSVUhXUnNqTW9KN0dCdHdaZVRreTV1ZmtwZDg5NVgxRGpmMGtBdGFLeHZoWDR6SWcxeFpHNTVzZ291cWZTNTZVdGVrSmRsazNBem9OaVdLemZRb21ia1Bsa2ZFdXJGN0pSSjdGcElUN1ZtclBGektLSVk4UTktOUtrcE5KV2Z3djh6ZmpTMUhoZzU?oc=5
- https://news.google.com/rss/articles/CBMi-gFBVV95cUxNYXBtUi1hLUVSLWRORGVTR29IczZFMDlhT1ljSnM0VVNFcFpQUlBMXzA4TXBUaVNzMkxQYm04cFhEX1dMUXpqSGNmRllzQjFLVC1HTjk4dkNkWFBZeHhweWNfUlhUSF9SekJiUU0tak9nck96UGE3VzA1cF9iQlp0bGNyb0QxZ1JPRGVQTklhYWw3OGlPSXB4TVVBOHpNZjdRMzhKZzFoY3Z1bmxsbFIwYW9peWdmUlJMNUk4ajBuTnFaOHc2blRqVENQaTE3eVFRSWJlQnhqc2Y0cFFUT1dLZFNvMXBqZzdSMDlVNktCUlpZdVZvT0xwV0Rn?oc=5
- https://news.google.com/rss/articles/CBMijgJBVV95cUxQRWFVNDU4SlNzZGEzOWRpQlhyaDVFSm82Zi12eHpFVXlKU2xMZTE3bVJXc1pGdTllc3kxUG1OYXZEOUd2VUNhbGVac0VPZElDTmJwLTZ6enJRVjV6YmM3VEVLdlFkREx0dEhuQzMtVlluVmNKN3gwaXhHcHdGVUZSVkxnaE9UbWcyeGlWQzM2ZlNmN05Rbm1sWWI5N0dSaWdySGJWYUcwYTVrYWIyZUxQZ3JpSVFGT1I1LTRHQlZoOHRWNWl1U2NVRWZuNmlUZWlZQnJ2QzZERGFqbWlJYmFaV0gxN3FCZ3FrYnhhbC1Tb3RTcDNMd2pIUXhMTHZ6MXBfcVFkQ2xtYlkyQnR3UHc?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxOZ2NJTnV2OG0ybDNKWERqQm5ORFVhd2lpYWFZZXk2RGNoSG5aSHlIYnlENUQxWU1mSVlfSVViUll3MmQza3pKSnJiV3NEdnp0S3ByQUJrMl9EVXl4b2VTb1pzbDNjcUZGNlA2TjNIX2VQa1U1TXd4bU9MMHJtUi13SUxBSFVuUnBRX1JYVUlydXk?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQOUxWczNLQWRhUzJURDlJTGlpT2Z6VHdRelRsWXN0d3ZLSzFYZGFFUE92WmVHUDA1WTZKX0dsNzllRDF4MGY4dV9JZkt5bnhHRG9hMXJXNVlfdy1IVFpEVW5RTG9uVERXN01rSlg3V2NhNGF6MEg0YlRNbDBxb1hSd1M3U0ZadXJ6ajdscnF3?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQQzhHRGc1MHo3YmswMy1DZ29TRWVkY1RqbDVaeXNBWlpqT1dxVUpaX29jRFA3UWFsYy1fTEFXT1ZaMzQwVGpjMDltRjRQYzRlal9QU0FjVjlyZHRUeS1oYzBFWUNnVU8wcUtFeWYzSmtENTU2NnRmbzM2cGRQeGl4RXZDR3I3MkJjakxGeUxn?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNRW9CMjZXN3RlamM4TzNZbnVlanlhd3NSd2VVdThtLTZZZDc5Y2NIclpMenl6STZpdmdiSnRmaEJRaXNWcFBHRk5EUTdiOWRFa0ozQXhNWkJOMmp5bmVSOTNkQllfb0pDS0kyU0c5dDU2RGpuT09haTQtMTZ5OE43S3JFNEdJSHFrelZaQ0NYbWtVVWt0Q1ZmeUl4eVRVa1NZYzFGcUFLRQ?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxQcFl3QzRrUF9ZTHVvY0VIYTRVYmQtT0JuTmc3WHhmTFVoU2J4Q1NGOXRZSzlkLTZNQnpTSmFhYXZnT2ZMdzJIbHVDdXlvV3g4X1A1VTVuMTBxQmVDUUNvRURVRFdRTXA5S2JGZU9WMWxDSW5NQlpMTEktMWZPc3h0eUVCWUtOaEY5OGdaaWRzaC05UmJlazNJLWhyTGkyaUtWSXZfZ1ZMbkVkT3F3M1hlMVZRaGRNZWd2d3luRXJn?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNVnBMNDNpbVZJLTlXdTBmOFRDdUFmX0toZGJBcGhSYmVabjVVdDdTNUpWM25MRkdBVVY3R0FtTHhpQUEtLTZLOG9pRzRQaENrVUU2aHpGbUtBa0JEX2RJMzBZNTRyeWtiYUdUNmJ4RUhVSk01VDRuQWlpTHBaWkQ2MXZHR3ZvV2ZhdFdfaVR5VVE1TXVkajFnRTFRSS1qaGxrNUozbDVULVVWQmVFX3RpNXd2cDJxMTB3Mm9oWVNzLW41MF94?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
