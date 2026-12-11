# NVO Intelligence Report

- ticker: **NVO**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/NVO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVO/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:45:31.214861+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 2, 'ai': 3, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261210T125231Z-f6e71cad/NVO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 6 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 44.44%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 40.5700 |
| Return 1D (%) | -2.2645 |
| Return 1W (%) | -2.4291 |
| Return 1M (%) | -0.3194 |
| Return YTD (%) | -16.2828 |
| Return 1Y (%) | -13.1594 |
| Annualized volatility (%) | 44.4881 |
| Beta vs SPY | 0.8589 |
| Max drawdown (%) | -43.6699 |
| Sharpe (rf=0) | -0.0911 |
| Downside deviation (rf=0, %) | 33.5047 |
| Sortino (rf=0) | -0.1210 |
| Historical VaR 95% (1D, %) | 3.1053 |
| Historical ES 95% (1D, %) | 6.9779 |
| Correlation vs SPY | 0.2973 |
| Tracking error vs SPY (%) | 42.5318 |
| P/E (trailing) | 10.27 |
| P/B | 5.47 |
| EV/EBITDA | 1.47 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 11.55 |
| Gross margin (%) | 83.33 |
| Operating margin (%) | 50.78 |
| Return on equity (%) | 58.38 |
| Free cash flow yield (%) | N/A |
| MA50 | 39.7336 |
| Close vs MA50 (%) | 2.1050 |
| MA200 | 42.0457 |
| Close vs MA200 (%) | -3.5098 |
| RSI (14, Wilder) | 49.9506 |
| MACD (12,26) | 0.2616 |
| MACD signal (9) | 0.2443 |
| MACD histogram | 0.0173 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVO': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 40.5700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.2645 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.4291 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.3194 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -16.2828 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -13.1594 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.4881 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.5047 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1210 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1053 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.9779 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2973 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 42.5318 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.8589 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.6699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0911 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.5504 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 83.3330 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 50.7790 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 58.3840 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 10.2709 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.9506 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0173 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.1050 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -3.5098 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Novo Nordisk (NVO) After The Downgrade Is The Obesity Story Still Mispriced
- Summary: Novo Nordisk (NVO) After The Downgrade Is The Obesity Story Still Mispriced
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQczdLX0pwa1JCNjBoLW1DTkkzYVkwM1JmWnd4T0NRX1N6anllUHo3VDZiUFFkV1FSRGMzajlZTW8tc1NvaTlnY0NKcTFOb2oyM2xVenlHeV90ejZWcjd3QVlKNzFCV1B0cWtRcXppd3dUOXdHQ25kanRhQTJHRDczdEFPaFNhLTNuNWI2d2xrNmRWTlo4eWRxUnJzNA?oc=5>

## CATALYSTS

### Novo Nordisk (NVO) Expands Boston Presence With $250 Mln Research Facility; Launches Novo Horizon
- Summary: Novo Nordisk (NVO) Expands Boston Presence With $250 Mln Research Facility; Launches Novo Horizon
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPX1dRWF9jMmJDbVQ0a1JyNmxFVERReHJDeFM4bmVRWXlMbGFiRkZhV1pRUVpiOEEzcTJHdzJjSklFRXdWS2dWVlRiOS1SZDFzeU0wcGJ6U1JSekNVS2U2eHVqclNTcHpCTnlsclBORE5vaWVWTXBoakVkQklXNlhteUl1ZWJnYVB3MHpXNGk1dThmX3VHTHl5NHFaM0VPaHRCekxiWHVNc0h4NEV3M3ZhcnZMVnJIaUJXMXRGYQ?oc=5>

### Novo Nordisk (NVO) Stock Moves -2.18%: What You Should Know
- Summary: Shares fell 2.18% amid market volatility.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPSmZuNkZDV2lyLVd5SWVTbVdHT0NudDZCdDFrZnZCaGQxRkRSQTF5cUlNRkc2b2sta1B0V2FWcmcwU3IwQXpFTWJISVZyOS1lVDIwRXFpaGtCaENqbi1QRUl6cm9Ya3N6QlBqaEZIblRiVEUyRllTbEQwbHJGVjNwblFCeTZzMVd4cTV3M0VOcXpBYlRHRmhsRQ?oc=5>

### Novo, NIH join hands to study GLP-1 potential in long COVID
- Summary: Novo partners with NIH to explore GLP-1 for long COVID.
- Date: 2026-12-10 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPd2JCa192WDE1QWVsYWJvS0lnMDI3ZW54b2R2Y21rZGpES2sxR2U2dWpjWUxJZF9IQ04tMkkyV0VMQjNOeVhUcFF3cm8yUHpRZ3pZVGVLWXM1R0ZuLUZtQ3Y1aW92VXRmTDRicUFheVZ1YUpBd2tQaExXOVJhVVRWc1dVajl6VG5HajdZ?oc=5>

### Novo Nordisk (NVO) Eyes New Use for Its Weight-Loss Drug in Federal Trial
- Summary: Novo seeks new indication for weight‑loss drug in trial.
- Date: 2026-12-10 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOUVppLVJlODAzOExCS1dpQW9GZTBlMWg3aDBzbDVHMWdMN2xObGEybmEtOTJ5NzN6NHVmb3JGbl82b2RmQ3pEOFN3dS13SVBWZXREY3ljQVZoM3J1bnBOT2ZxT2V2N0NWTU9rYUtrOFV5VncxUEs3Rl9UdU4tT0VJQXBXa2dBNS12eHJRLWFSV3F0S0lpcnplcElKYTRINFpSR0VR?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVO** | **10.27** | **5.47** | **1.47** | **5.60** | **178,671,976,448.00 USD** | **-13.16** |
| LLY | 44.47 | 30.32 | 27.21 | 38.60 | 1,220,302,864,384.00 USD | 38.71 |
| ROG.SW | N/A | N/A | N/A | N/A | N/A unknown currency | N/A |
| SAN.PA | 28.16 | 1.60 | 8.87 | 15.70 | 116,963,065,856.00 EUR | 24.26 |

Peers fetched as_of: 2026-12-10; NVO reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-10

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

- https://news.google.com/rss/articles/CBMimwFBVV95cUxQczdLX0pwa1JCNjBoLW1DTkkzYVkwM1JmWnd4T0NRX1N6anllUHo3VDZiUFFkV1FSRGMzajlZTW8tc1NvaTlnY0NKcTFOb2oyM2xVenlHeV90ejZWcjd3QVlKNzFCV1B0cWtRcXppd3dUOXdHQ25kanRhQTJHRDczdEFPaFNhLTNuNWI2d2xrNmRWTlo4eWRxUnJzNA?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPX1dRWF9jMmJDbVQ0a1JyNmxFVERReHJDeFM4bmVRWXlMbGFiRkZhV1pRUVpiOEEzcTJHdzJjSklFRXdWS2dWVlRiOS1SZDFzeU0wcGJ6U1JSekNVS2U2eHVqclNTcHpCTnlsclBORE5vaWVWTXBoakVkQklXNlhteUl1ZWJnYVB3MHpXNGk1dThmX3VHTHl5NHFaM0VPaHRCekxiWHVNc0h4NEV3M3ZhcnZMVnJIaUJXMXRGYQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPSmZuNkZDV2lyLVd5SWVTbVdHT0NudDZCdDFrZnZCaGQxRkRSQTF5cUlNRkc2b2sta1B0V2FWcmcwU3IwQXpFTWJISVZyOS1lVDIwRXFpaGtCaENqbi1QRUl6cm9Ya3N6QlBqaEZIblRiVEUyRllTbEQwbHJGVjNwblFCeTZzMVd4cTV3M0VOcXpBYlRHRmhsRQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPd2JCa192WDE1QWVsYWJvS0lnMDI3ZW54b2R2Y21rZGpES2sxR2U2dWpjWUxJZF9IQ04tMkkyV0VMQjNOeVhUcFF3cm8yUHpRZ3pZVGVLWXM1R0ZuLUZtQ3Y1aW92VXRmTDRicUFheVZ1YUpBd2tQaExXOVJhVVRWc1dVajl6VG5HajdZ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOUVppLVJlODAzOExCS1dpQW9GZTBlMWg3aDBzbDVHMWdMN2xObGEybmEtOTJ5NzN6NHVmb3JGbl82b2RmQ3pEOFN3dS13SVBWZXREY3ljQVZoM3J1bnBOT2ZxT2V2N0NWTU9rYUtrOFV5VncxUEs3Rl9UdU4tT0VJQXBXa2dBNS12eHJRLWFSV3F0S0lpcnplcElKYTRINFpSR0VR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
