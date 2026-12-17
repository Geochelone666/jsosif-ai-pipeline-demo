# J Intelligence Report

- ticker: **J**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/J/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/J/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:58:17.759001+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 8, 'rule': 2, 'ai': 1, 'unknown': 4, 'irrelevant': 1})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/J** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 8 unique headlines; 7 named publishers; 0 exact duplicates; 8 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 142.2200 |
| Return 1D (%) | -0.2525 |
| Return 1W (%) | -6.4957 |
| Return 1M (%) | -10.8010 |
| Return YTD (%) | 8.5079 |
| Return 1Y (%) | 7.3009 |
| Annualized volatility (%) | 33.0383 |
| Beta vs SPY | 0.7940 |
| Max drawdown (%) | -28.8516 |
| Sharpe (rf=0) | 0.3796 |
| Downside deviation (rf=0, %) | 23.7103 |
| Sortino (rf=0) | 0.5289 |
| Historical VaR 95% (1D, %) | 3.2002 |
| Historical ES 95% (1D, %) | 4.9703 |
| Correlation vs SPY | 0.3723 |
| Tracking error vs SPY (%) | 30.8288 |
| P/E (trailing) | 42.33 |
| P/B | 4.95 |
| EV/EBITDA | 13.06 |
| Revenue growth (%) | 49.40 |
| Forward P/E (estimate) | 15.09 |
| Gross margin (%) | 20.84 |
| Operating margin (%) | 7.96 |
| Return on equity (%) | 8.75 |
| Free cash flow yield (%) | 4.54 |
| MA50 | 149.2634 |
| Close vs MA50 (%) | -4.7188 |
| MA200 | 135.4693 |
| Close vs MA200 (%) | 4.9832 |
| RSI (14, Wilder) | 38.1258 |
| MACD (12,26) | -1.4060 |
| MACD signal (9) | -0.2082 |
| MACD histogram | -1.1978 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'J': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 142.2200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2525 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -6.4957 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -10.8010 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 8.5079 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 7.3009 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 33.0383 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 23.7103 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.5289 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2002 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9703 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3723 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 30.8288 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7940 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8516 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.3796 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.0908 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 20.8420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 7.9570 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.7460 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.5352 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 42.3274 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 38.1258 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.1978 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -4.7188 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 4.9832 -> Slightly above the moving-average trend level.

## TAILWINDS

### Can Jacobs' Oregon Wastewater Win Bolster Its Long-Term Growth?
- Summary: Jacobs' Oregon Wastewater project could enhance long-term growth prospects.
- Date: 2026-12-10 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxPbjZqMDhqUHJTZ2tHam05XzItT1JteHBkN21JVU51RTg3cHlSWVB5TnAwTkowcnJ6akVHYVdsYmdDeENoOUxWQVhKNF91RmU1WnJrMlhkblRJMWJaVURvZ3hRdThybGJPczVRYWtTRGFLXzdPTzNXemNXOHNvVGRKcHBINzBzLWduaHFOWEFXLTV3bWdFbTR3Q2pNU1EyVUI2cXlHRVFJOWVLelZrVVBQdHBzdnFqamEw?oc=5>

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

N/A: AI unavailable: Groq retry deferred by server or application pacing

## RISKS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **J** | **42.33** | **4.95** | **13.06** | **49.40** | **16,519,101,440.00 USD** | **7.30** |
| ACM | 28.89 | 4.60 | 13.43 | -7.10 | 10,570,152,960.00 USD | -15.18 |
| FLR | N/A | 2.44 | 10.84 | 10.50 | 6,195,145,216.00 USD | 12.76 |
| KBR | 10.57 | 2.52 | 9.77 | 5.00 | 4,451,646,976.00 USD | -15.60 |

Peers fetched as_of: 2026-12-16; J reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-23
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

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

- https://news.google.com/rss/articles/CBMiuAFBVV95cUxPbjZqMDhqUHJTZ2tHam05XzItT1JteHBkN21JVU51RTg3cHlSWVB5TnAwTkowcnJ6akVHYVdsYmdDeENoOUxWQVhKNF91RmU1WnJrMlhkblRJMWJaVURvZ3hRdThybGJPczVRYWtTRGFLXzdPTzNXemNXOHNvVGRKcHBINzBzLWduaHFOWEFXLTV3bWdFbTR3Q2pNU1EyVUI2cXlHRVFJOWVLelZrVVBQdHBzdnFqamEw?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNdXpoR3QzRkpLdVV0Z2ZXUE1vTF9HV2tod3EwUGw3WDlfcDczaDBIanctMmI0OEowc0NCSjdLMXRsbHQ4MlNPbS1YdWt4VmdmWXBvLXUybWJIV1dGREdBVzZoNDZuT3hrSTNsZi04Z0V1VllMb1d5QlhIeDhDX25nV21RY2ZGR3N0YkVTVHNrM3pVckk?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxPdXZ2b3hZNGFkOUtLR2w0N2pPdkdWdkJRXzVIeU1WU1pFWks3cWNmVWNoRWZqT0xmMmNqZzhYdlNrV2szVzFhTFRucGlFRm9US1ZVNGExQzVIVkl4WDZhMzNXSUJmLXMtTlp5dFVuTC1hZjM2c3djNmxlTXpPWEI4d2dPRk1JVm5zbzVyRld0cXQ3OTFFb3NqVlAzUWdKQ2NfcDNGZExNMlhka2RiZWF1V1U0blZNWTVtbjQwc0pscmluLXRyVFE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
