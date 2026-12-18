# VRTX Intelligence Report

- ticker: **VRTX**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/VRTX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/VRTX/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:10:32.583953+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 0, 'ai': 7, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/VRTX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 8 named publishers; 0 exact duplicates; 11 HTTPS source links; largest publisher share 18.18%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 528.3500 |
| Return 1D (%) | 2.2072 |
| Return 1W (%) | 0.7187 |
| Return 1M (%) | -1.0951 |
| Return YTD (%) | 16.5409 |
| Return 1Y (%) | 17.5365 |
| Annualized volatility (%) | 30.4496 |
| Beta vs SPY | 0.4266 |
| Max drawdown (%) | -15.2113 |
| Sharpe (rf=0) | 0.6834 |
| Downside deviation (rf=0, %) | 19.2203 |
| Sortino (rf=0) | 1.0827 |
| Historical VaR 95% (1D, %) | 2.9659 |
| Historical ES 95% (1D, %) | 3.6699 |
| Correlation vs SPY | 0.2213 |
| Tracking error vs SPY (%) | 31.0456 |
| P/E (trailing) | 34.38 |
| P/B | 6.41 |
| EV/EBITDA | 26.30 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 26.53 |
| Gross margin (%) | 54.81 |
| Operating margin (%) | 37.79 |
| Return on equity (%) | 20.80 |
| Free cash flow yield (%) | 1.75 |
| MA50 | 529.9962 |
| Close vs MA50 (%) | -0.3106 |
| MA200 | 490.0580 |
| Close vs MA200 (%) | 7.8138 |
| RSI (14, Wilder) | 48.4989 |
| MACD (12,26) | -2.6641 |
| MACD signal (9) | -0.6255 |
| MACD histogram | -2.0385 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'VRTX': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 528.3500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.2072 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.7187 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.0951 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 16.5409 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 17.5365 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 30.4496 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.2203 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0827 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9659 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6699 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2213 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.0456 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4266 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.2113 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6834 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.5274 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.8090 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7920 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 20.8020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.7452 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.3754 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.4989 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.0385 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.3106 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.8138 -> Clearly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### VRTX 261218 545.00P (VRTX261218P545000) Stock Options Chain | Quotes & News
- Summary: Stock options chain for Vertex shows a 545.00 strike price, indicating potential future exercise activity.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAJBVV95cUxQZkE4bldWdlh4ZDZNQWx5NTBiak5Zc3VOUkF1Tk5MaktNMV9BUjFja2xjemFrcGRrUXVGTlJHVm5Xc3ZjNzM0SW1zTXJ6MFRzSEJseE5KTlZSaUpfVWh2b19nUC10dC05WGk3UmNGR0lVZHlYajR4MTVjWTNCeGxVd3A5di1qOGdkdXdJaVRCYmxlYjVMcExxTDB6OURBeDVOQWwyM2Q0Sk5yV0RhUWlKbGlEal91UmxQTkpMM0pza0EwS2JjVjFmcDh1OHBzSTJFY09wTndZN3Q0RU1BdHFtUkdWWUFWS0l5eFhiN3BSeVdpOFZnREhFUF9XaWJ0RTVs?oc=5>

## CATALYSTS

### Vertex Pharmaceuticals (NASDAQ:VRTX) Sets Up for Breakout With Strong Technical Ratings
- Summary: Technical analysis suggests a potential breakout for VRTX, indicating bullish momentum.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxQYnlkN3U5em81MHlCX0lTaWJJZDdOMjFGbXYxeUpFRmRqb0dXVG5FMWhjSjJmR1VtZVJYWExtdjZkeHMzbmhKbVZqX1JCUUJhWU53VmdnZ2hLS2hZZnBLMEZwa0hOZXFCVmlZT29jd3djSVhkOVVLN2VXb2YxMDRsR0p0SS1GSG82cVMxck9rUnV1NDVGdkg2cWRaSGJWTDdhQnhPS0IwUm1YTms1T3Zid3NoTWZ4Z1RiQzRSQzFMdHBRMTU4S2RwMEZvMmpSd1FEdmc?oc=5>

### Vertex to Present at the J.P. Morgan 2027 Healthcare Conference on January 11
- Summary: Vertex will present at the J.P. Morgan 2027 Healthcare Conference on January 11, highlighting its latest research and strategic plans.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxNNnMybWwzenVpQVlOS0c3ckYzTjJCU0Y5aEV2NzJkQmJjM2J2dlBFcDdiLUJhanNELXZFS1lvUHczVGZHdzRhM2dQU0dqWXZac1dBb2ZBc1puOGY0bnRqTzUwTno4a2FuNTZWM1FraUpJZG1GQndLZHNOV3NmNU1KY2dwY0JJN19EQ3NoNVlMNmN3NVVpR0NLVGpibEVjM3R6OXRIdWhHN0VoUQ?oc=5>

### Vertex Pharma upgraded by Stifel with a new price target
- Summary: Stifel upgraded Vertex Pharma, raising its price target and signaling confidence in the company's growth prospects.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNZFRoRXJUS1EwTVB2MTNkdG9CSWFxalVNMkR5UEpnNU1ZWGN6Z2szUmNndGdtWDkyV2gwbjl4SXdQMXVVNVRmMkI0QUMtZlRxR1AyRHg4NFRfSE4wVFYtemZTM2FvQVFjX0gtVFBOdUhuNnQ3c2dZZzllQkhZaDBJdGdvM1ZHQ0FvSFY2TENyQ0d3NDNXb01ZSnU2ZEdIeW9Y?oc=5>

### How Casgevy Sales Growth At Vertex Pharmaceuticals (VRTX) Has Changed Its Investment Story
- Summary: Strong sales growth of Casgevy boosts VRTX’s earnings outlook.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxNR2xQSXZzNUl3cnFodXBUcjN1RWp6YUoweWNVTTlmVmdXQVgzb2ZVemdGYTNKZmpqemdpUzBRZDRRNHRCQjllX3BiQTQ3aXZGMVRrS2VXZDNLeG5XSU1XdFc1VGF5a0ZTekF5UUN4aTA0WlBEQ0JfZW40MkdpMk1oU2tsOGhaUFM3ZERnZ1RMeGZaYlVMd1lIcEpJQlpRYUhqenVZTm01Ykc1Yl9sZEZ2d1BXVDY5dkwyLUJVQ2syd3c2S0hkWGt1aFNoSjN5cWlNTF8yVnJwYU5IQ3lXRms2OUFwbzVXSTdsempV0gHwAUFVX3lxTE0xdEhYeDRDcDZQYnVIOWVUV2owbW02OF82aXdEQzdQZEJQeklOSGliZThGUDJlTzRLSUZ5NEI4NTU4M0VlLVZhQXB5N2pyY1c1akNSUWtuTzdyWkI1cjVPRTlITnlBYkVYRHBnYzM0OXZOcnFLWV9oaWJRcEpqdVpJQnoyTlB0WW42M01GOHlOMGptZ2M5bUdFay1NOE9MeVdsR3RCaUpfOU1XMEREdUttWU5pWGo5VnFCUFp3VlpieU85NU9ZWkVZRU5ZXzdMNE1HR0xBRHJxVHpIUmFzVHlTUi1RSWU3d1phTDlFN2hZdw?oc=5>

### 42 ETFs Add to Vertex Pharmaceuticals (VRTX) on Wednesday
- Summary: ETFs increased holdings in VRTX, signaling institutional support.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPZGhxT3RYOFdabE9YQ3djUVVGaExGNVhYemNsNmVnalpxRW5Zc2ZqLXJ1c0ZrTndRYUdHYVJBbHNhZ1pvYi0zb19EcHhVbERSTFp4anN3YnBxTjctQU9SWnF6WVFnSDVnRmkyNVlJa092VzNjQlZGTnA4QmQ5Y2owZXNnUzlDdUMxcmxCdjJ1cFBkcVdjdDllMmlR?oc=5>

### VRTX: Vertex Pharmaceuticals Incorporated filed SEC Form 8-K: Leadership Update, Financial Statements and Exhibits
- Summary: Vertex filed an 8‑K reporting leadership changes and financial statements, providing updated corporate governance and financial data.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNZ3ItM1gyTTFCMjNrUGM3RzdNbFotRGo4azFJcWRLeUpwZ3VEN2s1Mkt1eWtENG1hMjVxNmMzR3JaLWhaZVBLcDNUZUU0cmFkckttbGpqNVB2dzZNVlp1V1hfdGFJcHJUczE2eFl0TS1TWnpmM3RhZlJEZ25CNk9Pd2xxNjVHVFV0ZEdNQXQ0MGFQWE1LMkpSc01kcGQzVjhzSzNzZjcyUXNWczdiUTFSWTd6dlZLY3JNd3NsZ1liekx4bHc?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **VRTX** | **34.38** | **6.41** | **26.30** | **11.80** | **133,956,624,384.00 USD** | **17.54** |
| REGN | 22.09 | 3.07 | 17.02 | 36.30 | 105,901,637,632.00 USD | 37.20 |
| BIIB | 128.36 | 2.32 | 15.24 | 10.60 | 43,831,652,352.00 USD | 72.30 |
| AMGN | 27.06 | 17.79 | 16.79 | 8.50 | 255,283,183,616.00 USD | 48.58 |

Peers fetched as_of: 2026-12-17; VRTX reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-02-11 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 640,799,000.00 USD; period 2018-01-01/2018-03-31; fiscal year/reporting period 2018/Q1
- Net income (latest available single quarter): 653,600,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/875320/000087532026000291/vrtx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMigAJBVV95cUxQZkE4bldWdlh4ZDZNQWx5NTBiak5Zc3VOUkF1Tk5MaktNMV9BUjFja2xjemFrcGRrUXVGTlJHVm5Xc3ZjNzM0SW1zTXJ6MFRzSEJseE5KTlZSaUpfVWh2b19nUC10dC05WGk3UmNGR0lVZHlYajR4MTVjWTNCeGxVd3A5di1qOGdkdXdJaVRCYmxlYjVMcExxTDB6OURBeDVOQWwyM2Q0Sk5yV0RhUWlKbGlEal91UmxQTkpMM0pza0EwS2JjVjFmcDh1OHBzSTJFY09wTndZN3Q0RU1BdHFtUkdWWUFWS0l5eFhiN3BSeVdpOFZnREhFUF9XaWJ0RTVs?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxQYnlkN3U5em81MHlCX0lTaWJJZDdOMjFGbXYxeUpFRmRqb0dXVG5FMWhjSjJmR1VtZVJYWExtdjZkeHMzbmhKbVZqX1JCUUJhWU53VmdnZ2hLS2hZZnBLMEZwa0hOZXFCVmlZT29jd3djSVhkOVVLN2VXb2YxMDRsR0p0SS1GSG82cVMxck9rUnV1NDVGdkg2cWRaSGJWTDdhQnhPS0IwUm1YTms1T3Zid3NoTWZ4Z1RiQzRSQzFMdHBRMTU4S2RwMEZvMmpSd1FEdmc?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNNnMybWwzenVpQVlOS0c3ckYzTjJCU0Y5aEV2NzJkQmJjM2J2dlBFcDdiLUJhanNELXZFS1lvUHczVGZHdzRhM2dQU0dqWXZac1dBb2ZBc1puOGY0bnRqTzUwTno4a2FuNTZWM1FraUpJZG1GQndLZHNOV3NmNU1KY2dwY0JJN19EQ3NoNVlMNmN3NVVpR0NLVGpibEVjM3R6OXRIdWhHN0VoUQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNZFRoRXJUS1EwTVB2MTNkdG9CSWFxalVNMkR5UEpnNU1ZWGN6Z2szUmNndGdtWDkyV2gwbjl4SXdQMXVVNVRmMkI0QUMtZlRxR1AyRHg4NFRfSE4wVFYtemZTM2FvQVFjX0gtVFBOdUhuNnQ3c2dZZzllQkhZaDBJdGdvM1ZHQ0FvSFY2TENyQ0d3NDNXb01ZSnU2ZEdIeW9Y?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxNR2xQSXZzNUl3cnFodXBUcjN1RWp6YUoweWNVTTlmVmdXQVgzb2ZVemdGYTNKZmpqemdpUzBRZDRRNHRCQjllX3BiQTQ3aXZGMVRrS2VXZDNLeG5XSU1XdFc1VGF5a0ZTekF5UUN4aTA0WlBEQ0JfZW40MkdpMk1oU2tsOGhaUFM3ZERnZ1RMeGZaYlVMd1lIcEpJQlpRYUhqenVZTm01Ykc1Yl9sZEZ2d1BXVDY5dkwyLUJVQ2syd3c2S0hkWGt1aFNoSjN5cWlNTF8yVnJwYU5IQ3lXRms2OUFwbzVXSTdsempV0gHwAUFVX3lxTE0xdEhYeDRDcDZQYnVIOWVUV2owbW02OF82aXdEQzdQZEJQeklOSGliZThGUDJlTzRLSUZ5NEI4NTU4M0VlLVZhQXB5N2pyY1c1akNSUWtuTzdyWkI1cjVPRTlITnlBYkVYRHBnYzM0OXZOcnFLWV9oaWJRcEpqdVpJQnoyTlB0WW42M01GOHlOMGptZ2M5bUdFay1NOE9MeVdsR3RCaUpfOU1XMEREdUttWU5pWGo5VnFCUFp3VlpieU85NU9ZWkVZRU5ZXzdMNE1HR0xBRHJxVHpIUmFzVHlTUi1RSWU3d1phTDlFN2hZdw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPZGhxT3RYOFdabE9YQ3djUVVGaExGNVhYemNsNmVnalpxRW5Zc2ZqLXJ1c0ZrTndRYUdHYVJBbHNhZ1pvYi0zb19EcHhVbERSTFp4anN3YnBxTjctQU9SWnF6WVFnSDVnRmkyNVlJa092VzNjQlZGTnA4QmQ5Y2owZXNnUzlDdUMxcmxCdjJ1cFBkcVdjdDllMmlR?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNZ3ItM1gyTTFCMjNrUGM3RzdNbFotRGo4azFJcWRLeUpwZ3VEN2s1Mkt1eWtENG1hMjVxNmMzR3JaLWhaZVBLcDNUZUU0cmFkckttbGpqNVB2dzZNVlp1V1hfdGFJcHJUczE2eFl0TS1TWnpmM3RhZlJEZ25CNk9Pd2xxNjVHVFV0ZEdNQXQ0MGFQWE1LMkpSc01kcGQzVjhzSzNzZjcyUXNWczdiUTFSWTd6dlZLY3JNd3NsZ1liekx4bHc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
