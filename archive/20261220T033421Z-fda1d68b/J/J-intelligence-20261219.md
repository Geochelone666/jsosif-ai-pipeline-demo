# J Intelligence Report

- ticker: **J**
- Report as_of: **2026-12-19**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/J/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/J/key-statistics/
- AI analysis snapshot as_of: **2026-12-19**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-20T03:57:52.289676+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 2, 'ai': 4, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261219T034735Z-e959ac0c/J** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 7 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 22.22%; oldest publication 2026-12-13

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 145.8500 |
| Return 1D (%) | 0.9972 |
| Return 1W (%) | -2.6043 |
| Return 1M (%) | -7.0234 |
| Return YTD (%) | 11.2774 |
| Return 1Y (%) | 11.0846 |
| Annualized volatility (%) | 33.0618 |
| Beta vs SPY | 0.7777 |
| Max drawdown (%) | -28.8516 |
| Sharpe (rf=0) | 0.4848 |
| Downside deviation (rf=0, %) | 23.6812 |
| Sortino (rf=0) | 0.6769 |
| Historical VaR 95% (1D, %) | 3.2002 |
| Historical ES 95% (1D, %) | 4.9703 |
| Correlation vs SPY | 0.3728 |
| Tracking error vs SPY (%) | 30.8803 |
| P/E (trailing) | 43.28 |
| P/B | 5.08 |
| EV/EBITDA | 13.35 |
| Revenue growth (%) | 49.40 |
| Forward P/E (estimate) | 15.51 |
| Gross margin (%) | 20.84 |
| Operating margin (%) | 7.96 |
| Return on equity (%) | 8.75 |
| Free cash flow yield (%) | 4.43 |
| MA50 | 149.5828 |
| Close vs MA50 (%) | -2.4955 |
| MA200 | 135.5603 |
| Close vs MA200 (%) | 7.5905 |
| RSI (14, Wilder) | 44.6087 |
| MACD (12,26) | -1.6541 |
| MACD signal (9) | -0.7232 |
| MACD histogram | -0.9309 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'J': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 145.8500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.9972 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.6043 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.0234 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 11.2774 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 11.0846 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 33.0618 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 23.6812 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6769 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2002 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9703 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3728 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 30.8803 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7777 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8516 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4848 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.5117 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 20.8420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 7.9570 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.7460 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.4281 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 43.2789 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.6087 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.9309 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.4955 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.5905 -> Clearly above the moving-average trend level.

## TAILWINDS

### Jacobs selected for major capacity expansion at Orlando International Airport
- Summary: Jacobs wins a major airport expansion project, boosting future revenue.
- Date: 2026-12-16 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPb2tPSTdPeHBFSExwUGpzaDlBLUZYNEIxSlNGQ0VXY3lYZjZZWHB4ejZjak9kRVdHSDZPWE4yLTdqZndVZ3V6TmhWRHVsSkEwUDhQa1pXUGg0S3RtTXZpU1FFWHVqVnRTRW5mbWdUNkViT01KZ1NkbWxIU1h4bU1LdlgxblRJSWhlVXFtQXd1aHNwa2NHbG1VejZVRzJGLUowakJ1SDFzRmlfaV9rbUF1anVWcGQwQ3dOZzlmWg?oc=5>

## HEADWINDS

### Jacobs Solutions stock falls amid weak momentum and ongoing seller pressure
- Summary: Jacobs Solutions stock falls amid weak momentum and ongoing seller pressure
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNdXpoR3QzRkpLdVV0Z2ZXUE1vTF9HV2tod3EwUGw3WDlfcDczaDBIanctMmI0OEowc0NCSjdLMXRsbHQ4MlNPbS1YdWt4VmdmWXBvLXUybWJIV1dGREdBVzZoNDZuT3hrSTNsZi04Z0V1VllMb1d5QlhIeDhDX25nV21RY2ZGR3N0YkVTVHNrM3pVckk?oc=5>

### Jacobs Solutions (NYSE:J) Stock Gets Downgrade from Wall Street Zen
- Summary: Jacobs Solutions (NYSE:J) Stock Gets Downgrade from Wall Street Zen
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxPdXZ2b3hZNGFkOUtLR2w0N2pPdkdWdkJRXzVIeU1WU1pFWks3cWNmVWNoRWZqT0xmMmNqZzhYdlNrV2szVzFhTFRucGlFRm9US1ZVNGExQzVIVkl4WDZhMzNXSUJmLXMtTlp5dFVuTC1hZjM2c3djNmxlTXpPWEI4d2dPRk1JVm5zbzVyRld0cXQ3OTFFb3NqVlAzUWdKQ2NfcDNGZExNMlhka2RiZWF1V1U0blZNWTVtbjQwc0pscmluLXRyVFE?oc=5>

## CATALYSTS

### Jacobs Solutions Inc (J) Stock Down 3.5% -- Now Undervalued? GF Score: 83/100
- Summary: Stock fell 3.5%, raising concerns about valuation.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPb3VBajJjTmV1SHVzVV95YmlkMXVtcDIycW84dEs0cVdxeU01cm5CRmVnd3Y4T2M4WFVDV0hzY3hqLTgxSXhWdFNNVmx2THF5NWxGejZ4SmRXc3R1dHBoQ3ZFUGpRaHJZRjdYS2NadnlCS3gxa0gyYkFDUGxkbnBtT1lwZXFjWW5uNXQ4R2NpZnNCbEo3dFJJc0x6WC1DMmJqcFI4R2Q1bk9GZw?oc=5>

### Jacobs Solutions (NYSE:J) Stock Forecast & Analyst Predictions
- Summary: Analyst predictions for Jacobs Solutions stock are discussed.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOMV83SkRuTDR6MWxud1dTSUcwUzZvUVo0LVN5RW5uYjZvR1dyUUpVc0tleVVUQjNmZFl3XzlkaFdvTlRxaEJOSjd1azVySGh5UXpyX0xPRlFYRkdrQmRaU0NsdkV2UTYzNDJ6S3MzdnpfVFVqMjlVcS02NUNfU0NJZFpUTjFlVFNIenc?oc=5>

### Argus Research raises Jacobs Solutions price target to $180
- Summary: Argus Research increased its price target for Jacobs Solutions to $180, signaling a bullish outlook on the company's future performance.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQLWV0YjdCUWNDVlpYOHd1UmZ2V01tUDBURmE2dTFvNTNoU3F4V3owampmWUNvaDNMSUI2T011Y2FnTUZKYWptdVdPWHVheW5oZ0ljNHhHeW5Xejh2OFdOQVFrc09MWnQ2R2tZcWQyc1RtVUlPaXI5NkxTeUo0M3FCMFVOMGdfTlBMQVg4a3VBRWlJMEo1V1ZDYzN2NWZhcEtqa2kyRGRHamJvXzR2VGtDSGVB?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **J** | **43.28** | **5.08** | **13.35** | **49.40** | **16,918,642,688.00 USD** | **11.08** |
| ACM | 29.66 | 4.62 | 13.48 | -7.10 | 10,621,677,568.00 USD | -13.85 |
| FLR | N/A | 2.59 | 11.85 | 10.50 | 6,596,361,728.00 USD | 24.60 |
| KBR | 10.14 | 2.56 | 9.86 | 5.00 | 4,512,179,200.00 USD | -14.87 |

Peers fetched as_of: 2026-12-19; J reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-23
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-19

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

- https://news.google.com/rss/articles/CBMivAFBVV95cUxPb2tPSTdPeHBFSExwUGpzaDlBLUZYNEIxSlNGQ0VXY3lYZjZZWHB4ejZjak9kRVdHSDZPWE4yLTdqZndVZ3V6TmhWRHVsSkEwUDhQa1pXUGg0S3RtTXZpU1FFWHVqVnRTRW5mbWdUNkViT01KZ1NkbWxIU1h4bU1LdlgxblRJSWhlVXFtQXd1aHNwa2NHbG1VejZVRzJGLUowakJ1SDFzRmlfaV9rbUF1anVWcGQwQ3dOZzlmWg?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNdXpoR3QzRkpLdVV0Z2ZXUE1vTF9HV2tod3EwUGw3WDlfcDczaDBIanctMmI0OEowc0NCSjdLMXRsbHQ4MlNPbS1YdWt4VmdmWXBvLXUybWJIV1dGREdBVzZoNDZuT3hrSTNsZi04Z0V1VllMb1d5QlhIeDhDX25nV21RY2ZGR3N0YkVTVHNrM3pVckk?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxPdXZ2b3hZNGFkOUtLR2w0N2pPdkdWdkJRXzVIeU1WU1pFWks3cWNmVWNoRWZqT0xmMmNqZzhYdlNrV2szVzFhTFRucGlFRm9US1ZVNGExQzVIVkl4WDZhMzNXSUJmLXMtTlp5dFVuTC1hZjM2c3djNmxlTXpPWEI4d2dPRk1JVm5zbzVyRld0cXQ3OTFFb3NqVlAzUWdKQ2NfcDNGZExNMlhka2RiZWF1V1U0blZNWTVtbjQwc0pscmluLXRyVFE?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPb3VBajJjTmV1SHVzVV95YmlkMXVtcDIycW84dEs0cVdxeU01cm5CRmVnd3Y4T2M4WFVDV0hzY3hqLTgxSXhWdFNNVmx2THF5NWxGejZ4SmRXc3R1dHBoQ3ZFUGpRaHJZRjdYS2NadnlCS3gxa0gyYkFDUGxkbnBtT1lwZXFjWW5uNXQ4R2NpZnNCbEo3dFJJc0x6WC1DMmJqcFI4R2Q1bk9GZw?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOMV83SkRuTDR6MWxud1dTSUcwUzZvUVo0LVN5RW5uYjZvR1dyUUpVc0tleVVUQjNmZFl3XzlkaFdvTlRxaEJOSjd1azVySGh5UXpyX0xPRlFYRkdrQmRaU0NsdkV2UTYzNDJ6S3MzdnpfVFVqMjlVcS02NUNfU0NJZFpUTjFlVFNIenc?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQLWV0YjdCUWNDVlpYOHd1UmZ2V01tUDBURmE2dTFvNTNoU3F4V3owampmWUNvaDNMSUI2T011Y2FnTUZKYWptdVdPWHVheW5oZ0ljNHhHeW5Xejh2OFdOQVFrc09MWnQ2R2tZcWQyc1RtVUlPaXI5NkxTeUo0M3FCMFVOMGdfTlBMQVg4a3VBRWlJMEo1V1ZDYzN2NWZhcEtqa2kyRGRHamJvXzR2VGtDSGVB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
