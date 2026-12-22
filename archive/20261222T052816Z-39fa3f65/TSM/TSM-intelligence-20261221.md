# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:47:53.767913+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 3, 'ai': 12, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 9 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 43.48%; oldest publication 2026-12-15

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
| Downside deviation (rf=0, %) | 32.1951 |
| Sortino (rf=0) | 1.0058 |
| Historical VaR 95% (1D, %) | 4.5118 |
| Historical ES 95% (1D, %) | 6.3861 |
| Correlation vs SPY | 0.7681 |
| Tracking error vs SPY (%) | 36.6384 |
| P/E (trailing) | 23.20 |
| P/B | 68.77 |
| EV/EBITDA | 3.32 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 15.28 |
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
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.1951 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0058 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5118 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3861 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7681 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.6384 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.2958 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.4589 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6834 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.2848 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.2041 -> Moderate trailing earnings multiple under the research bands.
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

### TSMC Stocks Rise 4.72% After $22.6 Billion Texas 2-Nanometer Fab Plan
- Summary: TSMC Stocks Rise 4.72% After $22.6 Billion Texas 2-Nanometer Fab Plan
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPSkZxcDhCZ1IwZzNDcVBmM2kwdC1fRHhOSnRxa3hkeS0xa05UOU5ubk8zQXZzczZKQUdUdndDYlNpRG1OUGlCX2hrTWxXQkljTzR1SXIxVDdZRllyVGxfYzNEdTdkWEJ6NDd5X1Rxb1ZsSjMzTDladm9SLV9EdFgxZHNVdURIQ1NHT1BOTVRnaw?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) Plans $23 Billion Texas Chip Campus With State Grants
- Summary: TSM announces a $23B Texas chip campus, boosting manufacturing capacity and strengthening U.S. presence.
- Date: 2026-12-18 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNRjNta3ZqbTdEREhhQm9pWjV2MVRPUUZSVUhXUnNqTW9KN0dCdHdaZVRreTV1ZmtwZDg5NVgxRGpmMGtBdGFLeHZoWDR6SWcxeFpHNTVzZ291cWZTNTZVdGVrSmRsazNBem9OaVdLemZRb21ia1Bsa2ZFdXJGN0pSSjdGcElUN1ZtclBGektLSVk4UTktOUtrcE5KV2Z3djh6ZmpTMUhoZzU?oc=5>

### Is Taiwan Semiconductor Manufacturing (TSM) Undervalued After Record November Revenue?
- Summary: Record November revenue suggests strong earnings, potentially undervaluation.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxNclJ6cWxXcTgtVTFYeENzd0JQemZRcXBqTkFxRmlNZ1h1dENWUkxCOXpCTnJRTnEwSzl1YzBsLUVQRnZOU0xpbUw3VGdLQWZIM2dqTVVkcmg4bi1GUmJhUi1hWF9FUGRYNWRYaGVOZUMxaVh0aUJUN0NJbnY1ZnhwT1h2TWlSd3FNeXRGbS1zcFo0VG9jV0lKbGxaVVgtaXR1cnlQQVJLMFBNX3lDclY4TXF2Rk8tdw?oc=5>

### Cathie Wood's ARK Grew Its TSMC Position 21% This Week. Today, TSM Stock Is Climbing 6% as Chip Stocks Rally on U.S.-China Hopes
- Summary: Cathie Wood’s ARK increased its TSMC stake, boosting TSM stock by 6% amid chip rally hopes.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi-gFBVV95cUxNYXBtUi1hLUVSLWRORGVTR29IczZFMDlhT1ljSnM0VVNFcFpQUlBMXzA4TXBUaVNzMkxQYm04cFhEX1dMUXpqSGNmRllzQjFLVC1HTjk4dkNkWFBZeHhweWNfUlhUSF9SekJiUU0tak9nck96UGE3VzA1cF9iQlp0bGNyb0QxZ1JPRGVQTklhYWw3OGlPSXB4TVVBOHpNZjdRMzhKZzFoY3Z1bmxsbFIwYW9peWdmUlJMNUk4ajBuTnFaOHc2blRqVENQaTE3eVFRSWJlQnhqc2Y0cFFUT1dLZFNvMXBqZzdSMDlVNktCUlpZdVZvT0xwV0Rn?oc=5>

### Taiwan Semiconductor (TSM) Posted a Record November. Here’s the Catch.
- Summary: Record November earnings indicate strong financial performance.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQa3hQSUowcHlERm9yaE5nNXc2MzNUd3pyQ00yb0lpRzVQWG5iSTQ4WDlyMGJ6dWVGV3lZTUxubzBZMWZjRC02QUhObnpWckJ6MkRvSTBaTzFhWGxMQXZlRDJzYnBRVUZ3QnQyNU5mV0ZNb0NXQlNDa2ttcW9hRm1JRUhra3p6aFlmdk9jTTlSV1pVMGd1M1dlWGtGSE5KUjMzSnZkY3B3?oc=5>

### Investors Heavily Search Taiwan Semiconductor Manufacturing Company Ltd. (TSM): Here is What You Need to Know
- Summary: High search volume indicates growing investor interest in TSM.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgJBVV95cUxQRWFVNDU4SlNzZGEzOWRpQlhyaDVFSm82Zi12eHpFVXlKU2xMZTE3bVJXc1pGdTllc3kxUG1OYXZEOUd2VUNhbGVac0VPZElDTmJwLTZ6enJRVjV6YmM3VEVLdlFkREx0dEhuQzMtVlluVmNKN3gwaXhHcHdGVUZSVkxnaE9UbWcyeGlWQzM2ZlNmN05Rbm1sWWI5N0dSaWdySGJWYUcwYTVrYWIyZUxQZ3JpSVFGT1I1LTRHQlZoOHRWNWl1U2NVRWZuNmlUZWlZQnJ2QzZERGFqbWlJYmFaV0gxN3FCZ3FrYnhhbC1Tb3RTcDNMd2pIUXhMTHZ6MXBfcVFkQ2xtYlkyQnR3UHc?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### TSMC's $22.6 Billion Texas Bet Could Reshape America's Chipmaking Landscape
- Summary: The $22.6B Texas investment could significantly alter U.S. chip manufacturing dynamics.
- Date: 2026-12-20 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQOUxWczNLQWRhUzJURDlJTGlpT2Z6VHdRelRsWXN0d3ZLSzFYZGFFUE92WmVHUDA1WTZKX0dsNzllRDF4MGY4dV9JZkt5bnhHRG9hMXJXNVlfdy1IVFpEVW5RTG9uVERXN01rSlg3V2NhNGF6MEg0YlRNbDBxb1hSd1M3U0ZadXJ6ajdscnF3?oc=5>

### TSMC makes another massive US investment with $22.6 billion move
- Summary: TSMC invests $22.6B in U.S. facilities, expanding its manufacturing footprint and strengthening its global supply chain.
- Date: 2026-12-19 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQcy00N0x4Y1ZDMkN0dDR4MmN3dFdHQl84aUt6OHg1RnBFYXdWSkh3UUd1VTd0b1JyS3FNVlBfY0g5RV9rd0dhNWdTdnAwRWRqWmxYcU1OZk80YlZUcy01NG1WNllNeW5QRm8xTlpEeldPSUxYNUgtdHhlLWZhVmlBYXlxOWxSaFVaQUE?oc=5>

### What Stands Out in TSMC’s (TSM) 63.5% Sales Jump
- Summary: TSM reports a 63.5% sales increase, indicating strong demand and revenue growth.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQQzhHRGc1MHo3YmswMy1DZ29TRWVkY1RqbDVaeXNBWlpqT1dxVUpaX29jRFA3UWFsYy1fTEFXT1ZaMzQwVGpjMDltRjRQYzRlal9QU0FjVjlyZHRUeS1oYzBFWUNnVU8wcUtFeWYzSmtENTU2NnRmbzM2cGRQeGl4RXZDR3I3MkJjakxGeUxn?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) Hits Record 74% Foundry Share On AI Demand
- Summary: TSM achieved a record 74% share of foundry business driven by AI demand, boosting revenue prospects.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNRW9CMjZXN3RlamM4TzNZbnVlanlhd3NSd2VVdThtLTZZZDc5Y2NIclpMenl6STZpdmdiSnRmaEJRaXNWcFBHRk5EUTdiOWRFa0ozQXhNWkJOMmp5bmVSOTNkQllfb0pDS0kyU0c5dDU2RGpuT09haTQtMTZ5OE43S3JFNEdJSHFrelZaQ0NYbWtVVWt0Q1ZmeUl4eVRVa1NZYzFGcUFLRQ?oc=5>

### Is Taiwan Semiconductor Stock a Buy After It Picked Texas for a New Chip Plant?
- Summary: TSM announced a new chip plant in Texas, expanding its manufacturing footprint.
- Date: 2026-12-19 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxQcFl3QzRrUF9ZTHVvY0VIYTRVYmQtT0JuTmc3WHhmTFVoU2J4Q1NGOXRZSzlkLTZNQnpTSmFhYXZnT2ZMdzJIbHVDdXlvV3g4X1A1VTVuMTBxQmVDUUNvRURVRFdRTXA5S2JGZU9WMWxDSW5NQlpMTEktMWZPc3h0eUVCWUtOaEY5OGdaaWRzaC05UmJlazNJLWhyTGkyaUtWSXZfZ1ZMbkVkT3F3M1hlMVZRaGRNZWd2d3luRXJn?oc=5>

### This Underappreciated Growth Stock Has a Potentially Massive Runway Through 2030
- Summary: TSM projected to grow significantly through 2030.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNMWpKcW14cWJVeW9WaFJmcm53QnN3VG11dEpiNnJBYi1VcUh3R2NPSmRjMmhiQUpfdkJRX05XTUpyNDFsMmpiOGx6c0JGMEdEY0pFVG9qM0FRbTFUNzA0enhteFhxNk9NVUYxblhobTU3Ny11Z2hJNXJmVVZRUWIyV2dnV2pidk8zN2cxYXdaeGJCdEpfM2VjdUNLT3hBQzluQU9mcFdreVRYSGNvbTBMLU5IQ3djYmFwRlpNcm1ndnNpQQ?oc=5>

## RISKS

### Trump Calls TSMC’s Taiwan Chips “Made in China”
- Summary: U.S. political statement labeling TSMC chips as Chinese, raising geopolitical risk.
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQclRoaEkyNVRnNHhUMWJpSkRWQ1B4MnhQSUh6cjVybEdzUHhYQmRRdFBCMmRNZ3Q1TS1aSFZBOXFqbDNZYWpIRExlNjE1OGs1NEh3VVVNOVpYMWQ2b0hpY01wQnhoQ1BBaXlCakJnTEZ6aV8tWGw0VW9Hc2pPN2VIUVh1UzBLemJzNEJmTFJsMmt0QQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **23.20** | **68.77** | **3.32** | **50.90** | **1,856,964,788,224.00 USD** | **25.27** |
| UMC | 12.39 | 2.29 | -0.33 | 25.60 | 33,325,197,312.00 USD | 66.58 |
| GFS | 112.86 | 1.85 | 10.59 | 12.50 | 22,019,225,600.00 USD | 8.26 |
| INTC | N/A | 2.74 | 17.11 | 20.90 | 314,648,002,560.00 USD | 60.78 |

Peers fetched as_of: 2026-12-21; TSM reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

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

- https://news.google.com/rss/articles/CBMivgFBVV95cUxPcGlUWWxwQnNXckdELXhHNHZHWUFSaFVvZUIxYUp5bS1nZUNNYjBYSnNWT0s4MFFfSTJjTFRDb1ozN0tzMnZhdzZNRjlZS2R2OFNSSEY2VWgybWs2cGtFR1hvVHNneThfTFFCNlJTMGJLNmlFTHBLSFNNdU5RT2YxZUR1V0N1ODQwdzUtMlBZckNYRW1yMDZWbXpra3JVZUVjWUEyNmRkdTV2Zkk0d3VmbzVwcmFqeDNqckNBUzNn?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOUkRxbXFTNG4yTnlBbUFMTFpNeWNaSmhRS1V3R2NlOVRRSGw4QWVmQmg2WTFsT2ozc01uTjBFZ1RIUXFGYzhNYjYxWTJIbkNwS1lkM3NlUlFNOFB1emhGZlNJMmN5NjQydmIxYUE3dUJxTE9CQ0loRzZXVjZ3SDI4VW80dTh2R2VjNi1Bd0ZWUUktenFOaUZ1X3QzZW4?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPSkZxcDhCZ1IwZzNDcVBmM2kwdC1fRHhOSnRxa3hkeS0xa05UOU5ubk8zQXZzczZKQUdUdndDYlNpRG1OUGlCX2hrTWxXQkljTzR1SXIxVDdZRllyVGxfYzNEdTdkWEJ6NDd5X1Rxb1ZsSjMzTDladm9SLV9EdFgxZHNVdURIQ1NHT1BOTVRnaw?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNRjNta3ZqbTdEREhhQm9pWjV2MVRPUUZSVUhXUnNqTW9KN0dCdHdaZVRreTV1ZmtwZDg5NVgxRGpmMGtBdGFLeHZoWDR6SWcxeFpHNTVzZ291cWZTNTZVdGVrSmRsazNBem9OaVdLemZRb21ia1Bsa2ZFdXJGN0pSSjdGcElUN1ZtclBGektLSVk4UTktOUtrcE5KV2Z3djh6ZmpTMUhoZzU?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxNclJ6cWxXcTgtVTFYeENzd0JQemZRcXBqTkFxRmlNZ1h1dENWUkxCOXpCTnJRTnEwSzl1YzBsLUVQRnZOU0xpbUw3VGdLQWZIM2dqTVVkcmg4bi1GUmJhUi1hWF9FUGRYNWRYaGVOZUMxaVh0aUJUN0NJbnY1ZnhwT1h2TWlSd3FNeXRGbS1zcFo0VG9jV0lKbGxaVVgtaXR1cnlQQVJLMFBNX3lDclY4TXF2Rk8tdw?oc=5
- https://news.google.com/rss/articles/CBMi-gFBVV95cUxNYXBtUi1hLUVSLWRORGVTR29IczZFMDlhT1ljSnM0VVNFcFpQUlBMXzA4TXBUaVNzMkxQYm04cFhEX1dMUXpqSGNmRllzQjFLVC1HTjk4dkNkWFBZeHhweWNfUlhUSF9SekJiUU0tak9nck96UGE3VzA1cF9iQlp0bGNyb0QxZ1JPRGVQTklhYWw3OGlPSXB4TVVBOHpNZjdRMzhKZzFoY3Z1bmxsbFIwYW9peWdmUlJMNUk4ajBuTnFaOHc2blRqVENQaTE3eVFRSWJlQnhqc2Y0cFFUT1dLZFNvMXBqZzdSMDlVNktCUlpZdVZvT0xwV0Rn?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQa3hQSUowcHlERm9yaE5nNXc2MzNUd3pyQ00yb0lpRzVQWG5iSTQ4WDlyMGJ6dWVGV3lZTUxubzBZMWZjRC02QUhObnpWckJ6MkRvSTBaTzFhWGxMQXZlRDJzYnBRVUZ3QnQyNU5mV0ZNb0NXQlNDa2ttcW9hRm1JRUhra3p6aFlmdk9jTTlSV1pVMGd1M1dlWGtGSE5KUjMzSnZkY3B3?oc=5
- https://news.google.com/rss/articles/CBMijgJBVV95cUxQRWFVNDU4SlNzZGEzOWRpQlhyaDVFSm82Zi12eHpFVXlKU2xMZTE3bVJXc1pGdTllc3kxUG1OYXZEOUd2VUNhbGVac0VPZElDTmJwLTZ6enJRVjV6YmM3VEVLdlFkREx0dEhuQzMtVlluVmNKN3gwaXhHcHdGVUZSVkxnaE9UbWcyeGlWQzM2ZlNmN05Rbm1sWWI5N0dSaWdySGJWYUcwYTVrYWIyZUxQZ3JpSVFGT1I1LTRHQlZoOHRWNWl1U2NVRWZuNmlUZWlZQnJ2QzZERGFqbWlJYmFaV0gxN3FCZ3FrYnhhbC1Tb3RTcDNMd2pIUXhMTHZ6MXBfcVFkQ2xtYlkyQnR3UHc?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQOUxWczNLQWRhUzJURDlJTGlpT2Z6VHdRelRsWXN0d3ZLSzFYZGFFUE92WmVHUDA1WTZKX0dsNzllRDF4MGY4dV9JZkt5bnhHRG9hMXJXNVlfdy1IVFpEVW5RTG9uVERXN01rSlg3V2NhNGF6MEg0YlRNbDBxb1hSd1M3U0ZadXJ6ajdscnF3?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxQcy00N0x4Y1ZDMkN0dDR4MmN3dFdHQl84aUt6OHg1RnBFYXdWSkh3UUd1VTd0b1JyS3FNVlBfY0g5RV9rd0dhNWdTdnAwRWRqWmxYcU1OZk80YlZUcy01NG1WNllNeW5QRm8xTlpEeldPSUxYNUgtdHhlLWZhVmlBYXlxOWxSaFVaQUE?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQQzhHRGc1MHo3YmswMy1DZ29TRWVkY1RqbDVaeXNBWlpqT1dxVUpaX29jRFA3UWFsYy1fTEFXT1ZaMzQwVGpjMDltRjRQYzRlal9QU0FjVjlyZHRUeS1oYzBFWUNnVU8wcUtFeWYzSmtENTU2NnRmbzM2cGRQeGl4RXZDR3I3MkJjakxGeUxn?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNRW9CMjZXN3RlamM4TzNZbnVlanlhd3NSd2VVdThtLTZZZDc5Y2NIclpMenl6STZpdmdiSnRmaEJRaXNWcFBHRk5EUTdiOWRFa0ozQXhNWkJOMmp5bmVSOTNkQllfb0pDS0kyU0c5dDU2RGpuT09haTQtMTZ5OE43S3JFNEdJSHFrelZaQ0NYbWtVVWt0Q1ZmeUl4eVRVa1NZYzFGcUFLRQ?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxQcFl3QzRrUF9ZTHVvY0VIYTRVYmQtT0JuTmc3WHhmTFVoU2J4Q1NGOXRZSzlkLTZNQnpTSmFhYXZnT2ZMdzJIbHVDdXlvV3g4X1A1VTVuMTBxQmVDUUNvRURVRFdRTXA5S2JGZU9WMWxDSW5NQlpMTEktMWZPc3h0eUVCWUtOaEY5OGdaaWRzaC05UmJlazNJLWhyTGkyaUtWSXZfZ1ZMbkVkT3F3M1hlMVZRaGRNZWd2d3luRXJn?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOcFNQMU5BNkhBcFBubnVjODNQTWZZQ2F4el9Bc01UdllVem5pRmI2Wno4eUwyUzNnQ2dDUEgwMGZhRzJfMFA0RHNNWkw2eWZsQUJ1Q09Bb19HSFdqTkZXX0x0cGl6WFpDd1VEeEFBUTB6ZXZfSmc3QnpOZzd0c29Dd2dXMG9FdUVCV0ozNDdGdllfYjJLbHNfMkd1YjdwY2oxTE5QUg?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNMWpKcW14cWJVeW9WaFJmcm53QnN3VG11dEpiNnJBYi1VcUh3R2NPSmRjMmhiQUpfdkJRX05XTUpyNDFsMmpiOGx6c0JGMEdEY0pFVG9qM0FRbTFUNzA0enhteFhxNk9NVUYxblhobTU3Ny11Z2hJNXJmVVZRUWIyV2dnV2pidk8zN2cxYXdaeGJCdEpfM2VjdUNLT3hBQzluQU9mcFdreVRYSGNvbTBMLU5IQ3djYmFwRlpNcm1ndnNpQQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQclRoaEkyNVRnNHhUMWJpSkRWQ1B4MnhQSUh6cjVybEdzUHhYQmRRdFBCMmRNZ3Q1TS1aSFZBOXFqbDNZYWpIRExlNjE1OGs1NEh3VVVNOVpYMWQ2b0hpY01wQnhoQ1BBaXlCakJnTEZ6aV8tWGw0VW9Hc2pPN2VIUVh1UzBLemJzNEJmTFJsMmt0QQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
