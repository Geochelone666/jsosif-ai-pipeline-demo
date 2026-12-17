# SCHW Intelligence Report

- ticker: **SCHW**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/SCHW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SCHW/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:54:09.344473+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 0, 'ai': 5, 'unknown': 13, 'irrelevant': 7})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/SCHW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 10 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 60.0%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 89.5200 |
| Return 1D (%) | 0.4488 |
| Return 1W (%) | -4.1644 |
| Return 1M (%) | -3.6798 |
| Return YTD (%) | -9.1943 |
| Return 1Y (%) | -5.4958 |
| Annualized volatility (%) | 26.1495 |
| Beta vs SPY | 0.4076 |
| Max drawdown (%) | -22.5253 |
| Sharpe (rf=0) | -0.0855 |
| Downside deviation (rf=0, %) | 19.7729 |
| Sortino (rf=0) | -0.1131 |
| Historical VaR 95% (1D, %) | 2.5277 |
| Historical ES 95% (1D, %) | 3.9438 |
| Correlation vs SPY | 0.2415 |
| Tracking error vs SPY (%) | 26.9843 |
| P/E (trailing) | 15.62 |
| P/B | 3.41 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 16.90 |
| Forward P/E (estimate) | 11.53 |
| Gross margin (%) | 97.51 |
| Operating margin (%) | 51.11 |
| Return on equity (%) | 21.11 |
| Free cash flow yield (%) | N/A |
| MA50 | 91.9856 |
| Close vs MA50 (%) | -2.6805 |
| MA200 | 95.8241 |
| Close vs MA200 (%) | -6.5788 |
| RSI (14, Wilder) | 42.0478 |
| MACD (12,26) | -0.6385 |
| MACD signal (9) | -0.3624 |
| MACD histogram | -0.2762 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SCHW': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 89.5200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.4488 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.1644 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.6798 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -9.1943 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -5.4958 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.1495 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.7729 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1131 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5277 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9438 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2415 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.9843 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4076 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -22.5253 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0855 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.5305 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.5060 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 51.1070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 21.1130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.6230 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.0478 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2762 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.6805 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.5788 -> Clearly below the moving-average trend level.

## TAILWINDS

### Charles Schwab (SCHW) Stock May Be 34% Undervalued Despite Record New Assets
- Summary: Schwab’s stock may be undervalued by 34% amid record new assets, suggesting upside potential.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxNazVnNWcyd21STGpTSE4zUHFNWExLSTlmaUhBejNiQ0J5UTlCNXJuNEhiNGpzVG5vaW9IZjdUYlUzTDFic0RvaTB1eks3SU9kV240QlRvaC1la3Zzb1k3MWl6TkZRc0Q5azg2X3pYYXl3Yl83MjI0M3NGaGZYRFBwRVo1eE5BUF9sVjVFT19VVFc5VmdrWnF2MnVoc1dDTnJIcndrRVJHTEtRdGc5UDlkbU9uczJfWTJHdDJqVXRKMnRNQVVZb1k3SnZ6S0hzUER6NTEzQjIyZV9WUXd4WEHSAeMBQVVfeXFMTnF2Zk95YkN3dUZpbkVlMGRjeENXc1Rpemlxa2lMQVpKLTVEZm85X0dmTHdHcXg2T281U0ZRcXF0ZFVxWVFRaHFMSDBZcFdON3lSdWxTZ3ZwMVNtNzlKR0t1eEEySUNnTGZJaGdoaDFBM2ExWTJ4MmlGUkk2ZHFfa2Y0THdZXzlFVFBwNV9MSzdOUEM3cTI1N3pEYTBWck54VTRRNjg1XzZqQWg5TElKQUZhZ1VtNlo1TWxScU5tY2h0N25zRHpfdFU1SmZRSUFtSW9OeGVYc2xUaTQ1aWJDSGdWMms?oc=5>

## HEADWINDS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## CATALYSTS

### Charles Schwab's November results: Record $74.6B in net new assets
- Summary: Schwab reported record net new assets of $74.6B in November, indicating strong client inflows and growth.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQMjBuRVlteDA2TUZ6VjBQMkJFekdIdE9CTDBOT0wxM1dnZlF0WW41NXVFVzUyMkFkc3djX0JRVlMwX1F6bjAtZzNjVUVia0hleWxMMlZuUFlJVjg1d1d0bEhwa0x2cUlPazVwMHl5SVNRNC0yWDRNTXI2LWZVbHdWQ0Iya3R5YlpVekZWYnBEMklCVGxsdjRPSENwTi1hUW9ramc?oc=5>

### Is Charles Schwab (SCHW) Reasonably Priced After Its Q3 Update?
- Summary: Analysts assess Schwab’s valuation post-Q3 earnings release, weighing revenue growth and fee income against market expectations.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPU2ZncmMtMXpSdkd0cGlCTUlMN1BkTVVSWnpkTmdNTGkyU0t4TFpRWHhId0RRclRGT2RtRURPNTl4emdRb0JrT2N5RW02VEN6RUJ4Y2Fvc0pQOEEwSnhaY3BGYk4yaFB2YzZmM3lKMFNoZzdJUG55VjgzU1pDSkgyNy1NclR5N2ZtdkFYaFNoZTFmVkdFeUJueWg2ZWVraTVfSVV3Qg?oc=5>

### Charles Schwab’s (SCHW) Net New Assets Surged 85% to a Record High in November
- Summary: Net new assets surged 85% to record high in November, showing robust inflows.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNT2VmLWdNajY2OS1Tcnd4VkQtOVdhdXIzbGpGdkhJNDFPSlNmZFhSR3pXYTRwYlp0bTY1MU1FaUp0ZXAzcG5qNHoxd1hGWnpKeDhGZU5GVW9kejY1X0pGcF9tcWNYbE43OVNwMDFmZnR1dXExVnRuWXI5UlJfMDNmcjhvd1Q0c2xXQ3N0ZVA0M0J1dGlKaGJCNHg2dXZIZ09wU0NDWjdfdw?oc=5>

### Schwab Reports Monthly Activity Highlights
- Summary: Monthly activity report released by Schwab.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNSDFibWNKTDZXeVBJU1l4VElIcUFUSlNTRXEyZF85eHAwOHp4N2hCenhRM2MxcklhMEpmNXpsTzJ1WUpPc1dQb3c5bk91Q0E2T01yalFEWVhPSXlhMjRYSzdLOHVUekRTRnZueFNOdFlxYUc3T3hNZ2xYejY2eTNFNlM5empVeUFtVll2aXpR?oc=5>

## RISKS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SCHW** | **15.62** | **3.41** | **N/A** | **16.90** | **154,512,195,584.00 USD** | **-5.50** |
| IBKR | 30.22 | 5.55 | N/A | 13.50 | 129,747,509,248.00 USD | 21.35 |
| HOOD | 29.77 | 5.82 | N/A | 11.80 | 58,171,736,064.00 USD | -45.90 |
| LPLA | 14.07 | 3.18 | N/A | 17.80 | 18,355,920,896.00 USD | -35.69 |

Peers fetched as_of: 2026-12-16; SCHW reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-06
- Revenue (latest available single quarter): 7,171,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 2,906,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/316709/000031670926000038/schw-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi3gFBVV95cUxNazVnNWcyd21STGpTSE4zUHFNWExLSTlmaUhBejNiQ0J5UTlCNXJuNEhiNGpzVG5vaW9IZjdUYlUzTDFic0RvaTB1eks3SU9kV240QlRvaC1la3Zzb1k3MWl6TkZRc0Q5azg2X3pYYXl3Yl83MjI0M3NGaGZYRFBwRVo1eE5BUF9sVjVFT19VVFc5VmdrWnF2MnVoc1dDTnJIcndrRVJHTEtRdGc5UDlkbU9uczJfWTJHdDJqVXRKMnRNQVVZb1k3SnZ6S0hzUER6NTEzQjIyZV9WUXd4WEHSAeMBQVVfeXFMTnF2Zk95YkN3dUZpbkVlMGRjeENXc1Rpemlxa2lMQVpKLTVEZm85X0dmTHdHcXg2T281U0ZRcXF0ZFVxWVFRaHFMSDBZcFdON3lSdWxTZ3ZwMVNtNzlKR0t1eEEySUNnTGZJaGdoaDFBM2ExWTJ4MmlGUkk2ZHFfa2Y0THdZXzlFVFBwNV9MSzdOUEM3cTI1N3pEYTBWck54VTRRNjg1XzZqQWg5TElKQUZhZ1VtNlo1TWxScU5tY2h0N25zRHpfdFU1SmZRSUFtSW9OeGVYc2xUaTQ1aWJDSGdWMms?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQMjBuRVlteDA2TUZ6VjBQMkJFekdIdE9CTDBOT0wxM1dnZlF0WW41NXVFVzUyMkFkc3djX0JRVlMwX1F6bjAtZzNjVUVia0hleWxMMlZuUFlJVjg1d1d0bEhwa0x2cUlPazVwMHl5SVNRNC0yWDRNTXI2LWZVbHdWQ0Iya3R5YlpVekZWYnBEMklCVGxsdjRPSENwTi1hUW9ramc?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPU2ZncmMtMXpSdkd0cGlCTUlMN1BkTVVSWnpkTmdNTGkyU0t4TFpRWHhId0RRclRGT2RtRURPNTl4emdRb0JrT2N5RW02VEN6RUJ4Y2Fvc0pQOEEwSnhaY3BGYk4yaFB2YzZmM3lKMFNoZzdJUG55VjgzU1pDSkgyNy1NclR5N2ZtdkFYaFNoZTFmVkdFeUJueWg2ZWVraTVfSVV3Qg?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNT2VmLWdNajY2OS1Tcnd4VkQtOVdhdXIzbGpGdkhJNDFPSlNmZFhSR3pXYTRwYlp0bTY1MU1FaUp0ZXAzcG5qNHoxd1hGWnpKeDhGZU5GVW9kejY1X0pGcF9tcWNYbE43OVNwMDFmZnR1dXExVnRuWXI5UlJfMDNmcjhvd1Q0c2xXQ3N0ZVA0M0J1dGlKaGJCNHg2dXZIZ09wU0NDWjdfdw?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNSDFibWNKTDZXeVBJU1l4VElIcUFUSlNTRXEyZF85eHAwOHp4N2hCenhRM2MxcklhMEpmNXpsTzJ1WUpPc1dQb3c5bk91Q0E2T01yalFEWVhPSXlhMjRYSzdLOHVUekRTRnZueFNOdFlxYUc3T3hNZ2xYejY2eTNFNlM5empVeUFtVll2aXpR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
