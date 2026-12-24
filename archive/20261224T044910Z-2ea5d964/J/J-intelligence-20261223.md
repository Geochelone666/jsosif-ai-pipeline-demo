# J Intelligence Report

- ticker: **J**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/J/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/J/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T05:05:36.577275+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 1, 'ai': 4, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/J** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 6 named publishers; 0 exact duplicates; 7 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-19

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 146.1100 |
| Return 1D (%) | 0.5921 |
| Return 1W (%) | 2.7352 |
| Return 1M (%) | -7.0291 |
| Return YTD (%) | 11.4758 |
| Return 1Y (%) | 8.6860 |
| Annualized volatility (%) | 33.0337 |
| Beta vs SPY | 0.7739 |
| Max drawdown (%) | -28.8516 |
| Sharpe (rf=0) | 0.4186 |
| Downside deviation (rf=0, %) | 23.6830 |
| Sortino (rf=0) | 0.5839 |
| Historical VaR 95% (1D, %) | 3.2002 |
| Historical ES 95% (1D, %) | 4.9703 |
| Correlation vs SPY | 0.3711 |
| Tracking error vs SPY (%) | 30.8836 |
| P/E (trailing) | 43.36 |
| P/B | 5.09 |
| EV/EBITDA | 13.37 |
| Revenue growth (%) | 49.40 |
| Forward P/E (estimate) | 15.54 |
| Gross margin (%) | 20.84 |
| Operating margin (%) | 7.96 |
| Return on equity (%) | 8.75 |
| Free cash flow yield (%) | 4.42 |
| MA50 | 149.9262 |
| Close vs MA50 (%) | -2.5454 |
| MA200 | 135.7445 |
| Close vs MA200 (%) | 7.6360 |
| RSI (14, Wilder) | 45.4515 |
| MACD (12,26) | -1.6490 |
| MACD signal (9) | -1.1896 |
| MACD histogram | -0.4594 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'J': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 146.1100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.5921 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.7352 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.0291 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 11.4758 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 8.6860 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 33.0337 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 23.6830 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.5839 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2002 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9703 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3711 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 30.8836 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7739 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8516 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4186 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.5394 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 20.8420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 7.9570 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.7460 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.4202 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 43.3561 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.4515 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.4594 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.5454 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.6360 -> Clearly above the moving-average trend level.

## TAILWINDS

### Jacobs Solutions (NYSE:J) Beats Earnings Expectations and Reports a Record Backlog
- Summary: Jacobs Solutions (NYSE:J) Beats Earnings Expectations and Reports a Record Backlog
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNQURaMmFoZFVZNk5VQWEzQVZpWkNLdzNnWnAxNjdfb3NzRUwzMXBZWkZnemJfZkZuMHh2NUJ6VlZUV3U0dUx6aUROWnlrYWhPa0VlVUVBS1BYQ2J3bm1QSDMwYVpJd3dydDU5UEpWVzIzcHRJSW1zcHh4NEdnS1JuR1lwWEZOTVlINEtfRmFmMnVPNUpkR2ZFSzhfcXpWdkI3WmVKVEFwa2ZyTURUeDZsMmVfUG5hSEZVbmd0blN0MUNfZ0k?oc=5>

### S&P 500 Stock in Focus: Jacobs Solutions (NYSE:J) Wins a Program Role for Orlando International Airport
- Summary: Jacobs Solutions secured a program role for Orlando International Airport, enhancing its infrastructure portfolio and potential revenue streams.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi9wFBVV95cUxQcG16am1XNDdfUGN2cDdXR190eEtqb3hmMHRoZFo1TUVmanlnZU44UzJKX0tjU3NKQ1JGa0ZpZGlLRUdCa3VRM3hJLWJNcGFEdlZvN2M2eTM2cTJ6OVRRVTlpSEk0Z2lybmpVVE43aXRScERCc3ZpVEdzSlRFMXRZMlZyZXpnT3NEU1BtUml6azR0emh1NkhqUGtqeUZGWHprRFNndFpkY3BJSy1xbVA3Q2h3UDJOc1ZDSUJQRTlXZVZ4WF9pakNxajl0ckNiQ014Qkg0UWNDLURkbnRFV2FpYVE0ckNQMkY2cmplOGxRMHFaNTRYaTdJ?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Argus Research raises Jacobs Solutions price target to $180
- Summary: Argus Research increased its price target for Jacobs Solutions to $180, signaling a bullish outlook on the company's future performance.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQLWV0YjdCUWNDVlpYOHd1UmZ2V01tUDBURmE2dTFvNTNoU3F4V3owampmWUNvaDNMSUI2T011Y2FnTUZKYWptdVdPWHVheW5oZ0ljNHhHeW5Xejh2OFdOQVFrc09MWnQ2R2tZcWQyc1RtVUlPaXI5NkxTeUo0M3FCMFVOMGdfTlBMQVg4a3VBRWlJMEo1V1ZDYzN2NWZhcEtqa2kyRGRHamJvXzR2VGtDSGVB?oc=5>

### Jacobs Solutions (J) Down 4.4% Since Last Earnings Report: Can It Rebound?
- Summary: Stock fell 4.4% post-earnings, raising concerns about performance and investor confidence.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQODF4ekRTRkZMZTNPaHRPekxkMFFqbWlFNEFKUzltdW0tQUNZc3lJVkNwdmEzRzFNSllxcF8wUTg5Z1NuSFhTSWxYdkhRWVctV3M3cWJDMGNZM25OZkozWDIySTRBSnVXLV9WSTVibzZTQ09iNGpvNnFhb1V1UkFORVpESzdRQnNGNmNSSlFmeXVMTjVW?oc=5>

### How Is Jacobs Solutions' Stock Performance Compared to Other Infrastructure Development Stocks?
- Summary: Analyst comparison of Jacobs Solutions' stock performance against peers, indicating relative valuation and growth prospects.
- Date: 2026-12-19 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE5zUVlJQmh3NzFWQUpBRWsxYTByWWZpTjRUTHQ5UFpqME9VLUl2ZDEtSllpai1KclNKSDAzZGpfckZMSWp6ZUVyZ2RYMi0wcWd1VlJaYThDQmQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **J** | **43.36** | **5.09** | **13.37** | **49.40** | **16,948,802,560.00 USD** | **8.69** |
| ACM | 28.34 | 4.56 | 13.33 | -7.10 | 10,477,409,280.00 USD | -15.42 |
| FLR | N/A | 2.61 | 11.95 | 10.50 | 6,637,380,608.00 USD | 26.60 |
| KBR | 9.85 | 2.56 | 9.87 | 5.00 | 4,519,746,048.00 USD | -8.71 |

Peers fetched as_of: 2026-12-23; J reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-23
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-23

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-23
- Revenue (latest available single quarter): 4,142,644,000.00 USD; period 2018-06-30/2018-09-28; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 136,553,000.00 USD; period 2026-03-28/2026-06-26; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/52988/000162828026075495/jec-20261002.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNQURaMmFoZFVZNk5VQWEzQVZpWkNLdzNnWnAxNjdfb3NzRUwzMXBZWkZnemJfZkZuMHh2NUJ6VlZUV3U0dUx6aUROWnlrYWhPa0VlVUVBS1BYQ2J3bm1QSDMwYVpJd3dydDU5UEpWVzIzcHRJSW1zcHh4NEdnS1JuR1lwWEZOTVlINEtfRmFmMnVPNUpkR2ZFSzhfcXpWdkI3WmVKVEFwa2ZyTURUeDZsMmVfUG5hSEZVbmd0blN0MUNfZ0k?oc=5
- https://news.google.com/rss/articles/CBMi9wFBVV95cUxQcG16am1XNDdfUGN2cDdXR190eEtqb3hmMHRoZFo1TUVmanlnZU44UzJKX0tjU3NKQ1JGa0ZpZGlLRUdCa3VRM3hJLWJNcGFEdlZvN2M2eTM2cTJ6OVRRVTlpSEk0Z2lybmpVVE43aXRScERCc3ZpVEdzSlRFMXRZMlZyZXpnT3NEU1BtUml6azR0emh1NkhqUGtqeUZGWHprRFNndFpkY3BJSy1xbVA3Q2h3UDJOc1ZDSUJQRTlXZVZ4WF9pakNxajl0ckNiQ014Qkg0UWNDLURkbnRFV2FpYVE0ckNQMkY2cmplOGxRMHFaNTRYaTdJ?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQLWV0YjdCUWNDVlpYOHd1UmZ2V01tUDBURmE2dTFvNTNoU3F4V3owampmWUNvaDNMSUI2T011Y2FnTUZKYWptdVdPWHVheW5oZ0ljNHhHeW5Xejh2OFdOQVFrc09MWnQ2R2tZcWQyc1RtVUlPaXI5NkxTeUo0M3FCMFVOMGdfTlBMQVg4a3VBRWlJMEo1V1ZDYzN2NWZhcEtqa2kyRGRHamJvXzR2VGtDSGVB?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQODF4ekRTRkZMZTNPaHRPekxkMFFqbWlFNEFKUzltdW0tQUNZc3lJVkNwdmEzRzFNSllxcF8wUTg5Z1NuSFhTSWxYdkhRWVctV3M3cWJDMGNZM25OZkozWDIySTRBSnVXLV9WSTVibzZTQ09iNGpvNnFhb1V1UkFORVpESzdRQnNGNmNSSlFmeXVMTjVW?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE5zUVlJQmh3NzFWQUpBRWsxYTByWWZpTjRUTHQ5UFpqME9VLUl2ZDEtSllpai1KclNKSDAzZGpfckZMSWp6ZUVyZ2RYMi0wcWd1VlJaYThDQmQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
