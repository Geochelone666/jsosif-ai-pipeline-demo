# AMTM Intelligence Report

- ticker: **AMTM**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-22**
- Quant sources: https://finance.yahoo.com/quote/AMTM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMTM/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T04:57:33.240114+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 2, 'ai': 1, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/AMTM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 5 named publishers; 0 exact duplicates; 7 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 25.3800 |
| Return 1D (%) | 1.3578 |
| Return 1W (%) | 3.5918 |
| Return 1M (%) | 24.7788 |
| Return YTD (%) | -12.4828 |
| Return 1Y (%) | -15.0318 |
| Annualized volatility (%) | 44.7184 |
| Beta vs SPY | 0.6465 |
| Max drawdown (%) | -51.7186 |
| Sharpe (rf=0) | -0.1461 |
| Downside deviation (rf=0, %) | 30.0327 |
| Sortino (rf=0) | -0.2175 |
| Historical VaR 95% (1D, %) | 3.8323 |
| Historical ES 95% (1D, %) | 5.9321 |
| Correlation vs SPY | 0.2288 |
| Tracking error vs SPY (%) | 43.8904 |
| P/E (trailing) | 17.62 |
| P/B | 1.25 |
| EV/EBITDA | 9.49 |
| Revenue growth (%) | -7.80 |
| Forward P/E (estimate) | 8.22 |
| Gross margin (%) | 10.45 |
| Operating margin (%) | 4.25 |
| Return on equity (%) | 7.07 |
| Free cash flow yield (%) | 7.30 |
| MA50 | 22.6128 |
| Close vs MA50 (%) | 12.2373 |
| MA200 | 22.7608 |
| Close vs MA200 (%) | 11.5073 |
| RSI (14, Wilder) | 61.1843 |
| MACD (12,26) | 0.7183 |
| MACD signal (9) | 0.7887 |
| MACD histogram | -0.0704 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMTM': 308, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 25.3800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.3578 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.5918 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 24.7788 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -12.4828 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -15.0318 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.7184 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 30.0327 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.2175 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.8323 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.9321 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2288 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 43.8904 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.6465 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.7186 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1461 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.2246 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 10.4520 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 4.2530 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 7.0690 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.3041 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.6241 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 61.1843 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0704 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 12.2373 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 11.5073 -> Clearly above the moving-average trend level.

## TAILWINDS

### Amentum (AMTM) Wins $630M NGA Washington Campus Contract
- Summary: Amentum (AMTM) Wins $630M NGA Washington Campus Contract
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQOFI2cGdQdjFZN2wzTW55SFphbnZtaXYyN3VHdGxUdmVPUUNEZE9NZHZlSE5LaUFVSW82SnBsNnlNSjB6MUJjc3hFMng2ZDdmdDVPLV9ERzBnemRzUXhnMmd6MENWQlpRbWxtREVWdHpGeXkzRFE3LVVRNllNUnN3RDYzQkptWEZlWGR6ZlhXX1Y5TFZ6T2xr?oc=5>

### Amentum: A $48 Billion Backlog Is Not Enough (NYSE:AMTM)
- Summary: Amentum reports a $48B backlog, indicating strong future work pipeline.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQalVOVTNFM2ZoZGdaRDRjaGtoOTZNbEt3eHYwZ21KaEFmWGVuSTFEamVzWjJ0d3EwVHFtVEw4c0tCUEhjZjVTYUtZTi1nU2RvS19meGNtcUpVdTFzTlNOckRWeVdpdEM0MzJDZF9IOGJvb05lQ1VCMHpDTmhSTlFhU18wRDRtdldBb1FpS2t2VDI?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Amentum Holdings (AMTM) Lands $630 Million NGA Deal As Undervalued Narrative Builds
- Summary: Amentum Holdings (AMTM) Lands $630 Million NGA Deal As Undervalued Narrative Builds
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQdkdJUFBBakxnVHEyVHpWVHdmU1dxdDRDa1hsQnNMYTQ1RTZmdko1a3AtaHhnLXFVNjVMTFdGTlJ3Q1V0TmYtaVpMRUUtWXozQWMzUDV6dGZCQUdCMVZRdmpJaEZBNFRiUXk2LXJ1Mm1ZZF95Zk5mOWJ5TzkyRXplaXpHNW9ZVDV0UHRGb1RvcTBFZTZDbkRYUGFtUE8?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMTM** | **17.62** | **1.25** | **9.49** | **-7.80** | **6,083,918,848.00 USD** | **-15.03** |
| LDOS | 12.07 | 3.29 | 9.54 | 3.60 | 17,010,940,928.00 USD | -24.22 |
| CACI | 28.44 | 3.42 | 16.74 | 8.20 | 15,914,780,672.00 USD | 31.58 |
| SAIC | 16.17 | 4.07 | 10.99 | 3.50 | 6,207,909,888.00 USD | 48.48 |

Peers fetched as_of: 2026-12-23; AMTM reuses existing data (market data as_of: 2026-12-22); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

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
- Filing date: 2026-11-24
- Revenue (latest available single quarter): 3,490,000,000.00 USD; period 2026-04-04/2026-07-03; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 66,000,000.00 USD; period 2026-04-04/2026-07-03; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/2011286/000162828026075740/amtm-20261002.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilwFBVV95cUxQOFI2cGdQdjFZN2wzTW55SFphbnZtaXYyN3VHdGxUdmVPUUNEZE9NZHZlSE5LaUFVSW82SnBsNnlNSjB6MUJjc3hFMng2ZDdmdDVPLV9ERzBnemRzUXhnMmd6MENWQlpRbWxtREVWdHpGeXkzRFE3LVVRNllNUnN3RDYzQkptWEZlWGR6ZlhXX1Y5TFZ6T2xr?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQalVOVTNFM2ZoZGdaRDRjaGtoOTZNbEt3eHYwZ21KaEFmWGVuSTFEamVzWjJ0d3EwVHFtVEw4c0tCUEhjZjVTYUtZTi1nU2RvS19meGNtcUpVdTFzTlNOckRWeVdpdEM0MzJDZF9IOGJvb05lQ1VCMHpDTmhSTlFhU18wRDRtdldBb1FpS2t2VDI?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQdkdJUFBBakxnVHEyVHpWVHdmU1dxdDRDa1hsQnNMYTQ1RTZmdko1a3AtaHhnLXFVNjVMTFdGTlJ3Q1V0TmYtaVpMRUUtWXozQWMzUDV6dGZCQUdCMVZRdmpJaEZBNFRiUXk2LXJ1Mm1ZZF95Zk5mOWJ5TzkyRXplaXpHNW9ZVDV0UHRGb1RvcTBFZTZDbkRYUGFtUE8?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
