# VRTX Intelligence Report

- ticker: **VRTX**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/VRTX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/VRTX/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T04:08:20.925910+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 0, 'ai': 5, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261218T035148Z-37b580cf/VRTX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 7 named publishers; 0 exact duplicates; 11 HTTPS source links; largest publisher share 18.18%; oldest publication 2026-12-13

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 524.9600 |
| Return 1D (%) | -0.6416 |
| Return 1W (%) | 0.6866 |
| Return 1M (%) | -2.1419 |
| Return YTD (%) | 15.7932 |
| Return 1Y (%) | 17.3410 |
| Annualized volatility (%) | 30.4531 |
| Beta vs SPY | 0.4213 |
| Max drawdown (%) | -15.2113 |
| Sharpe (rf=0) | 0.6779 |
| Downside deviation (rf=0, %) | 19.2252 |
| Sortino (rf=0) | 1.0738 |
| Historical VaR 95% (1D, %) | 2.9659 |
| Historical ES 95% (1D, %) | 3.6699 |
| Correlation vs SPY | 0.2192 |
| Tracking error vs SPY (%) | 31.0951 |
| P/E (trailing) | 34.15 |
| P/B | 6.37 |
| EV/EBITDA | 26.13 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 26.36 |
| Gross margin (%) | 54.81 |
| Operating margin (%) | 37.79 |
| Return on equity (%) | 20.80 |
| Free cash flow yield (%) | 1.76 |
| MA50 | 530.4304 |
| Close vs MA50 (%) | -1.0313 |
| MA200 | 490.3787 |
| Close vs MA200 (%) | 7.0520 |
| RSI (14, Wilder) | 47.1260 |
| MACD (12,26) | -2.8020 |
| MACD signal (9) | -1.0608 |
| MACD histogram | -1.7412 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'VRTX': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 524.9600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.6416 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.6866 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.1419 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 15.7932 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 17.3410 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 30.4531 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.2252 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0738 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9659 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6699 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2192 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.0951 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4213 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.2113 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6779 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.3572 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.8090 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7920 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 20.8020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.7565 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.1549 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.1260 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.7412 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.0313 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.0520 -> Clearly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Vertex Pharmaceuticals (NASDAQ:VRTX) Sets Up for Breakout With Strong Technical Ratings
- Summary: Technical analysis suggests a potential breakout for VRTX, indicating bullish momentum.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxQYnlkN3U5em81MHlCX0lTaWJJZDdOMjFGbXYxeUpFRmRqb0dXVG5FMWhjSjJmR1VtZVJYWExtdjZkeHMzbmhKbVZqX1JCUUJhWU53VmdnZ2hLS2hZZnBLMEZwa0hOZXFCVmlZT29jd3djSVhkOVVLN2VXb2YxMDRsR0p0SS1GSG82cVMxck9rUnV1NDVGdkg2cWRaSGJWTDdhQnhPS0IwUm1YTms1T3Zid3NoTWZ4Z1RiQzRSQzFMdHBRMTU4S2RwMEZvMmpSd1FEdmc?oc=5>

### VRTX: Vertex Pharmaceuticals Incorporated filed SEC Form 8-K: Leadership Update, Financial Statements and Exhibits
- Summary: Vertex filed an 8‑K reporting leadership changes and financial statements, providing updated corporate governance and financial data.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNZ3ItM1gyTTFCMjNrUGM3RzdNbFotRGo4azFJcWRLeUpwZ3VEN2s1Mkt1eWtENG1hMjVxNmMzR3JaLWhaZVBLcDNUZUU0cmFkckttbGpqNVB2dzZNVlp1V1hfdGFJcHJUczE2eFl0TS1TWnpmM3RhZlJEZ25CNk9Pd2xxNjVHVFV0ZEdNQXQ0MGFQWE1LMkpSc01kcGQzVjhzSzNzZjcyUXNWczdiUTFSWTd6dlZLY3JNd3NsZ1liekx4bHc?oc=5>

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

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **VRTX** | **34.15** | **6.37** | **26.13** | **11.80** | **133,097,144,320.00 USD** | **17.34** |
| REGN | 22.77 | 3.08 | 17.14 | 36.30 | 106,540,949,504.00 USD | 38.23 |
| BIIB | 129.32 | 2.33 | 15.34 | 10.60 | 44,159,811,584.00 USD | 75.82 |
| AMGN | 27.36 | 17.92 | 16.90 | 8.50 | 257,225,048,064.00 USD | 50.44 |

Peers fetched as_of: 2026-12-18; VRTX reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-02-11 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-18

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

- https://news.google.com/rss/articles/CBMi0gFBVV95cUxQYnlkN3U5em81MHlCX0lTaWJJZDdOMjFGbXYxeUpFRmRqb0dXVG5FMWhjSjJmR1VtZVJYWExtdjZkeHMzbmhKbVZqX1JCUUJhWU53VmdnZ2hLS2hZZnBLMEZwa0hOZXFCVmlZT29jd3djSVhkOVVLN2VXb2YxMDRsR0p0SS1GSG82cVMxck9rUnV1NDVGdkg2cWRaSGJWTDdhQnhPS0IwUm1YTms1T3Zid3NoTWZ4Z1RiQzRSQzFMdHBRMTU4S2RwMEZvMmpSd1FEdmc?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNZ3ItM1gyTTFCMjNrUGM3RzdNbFotRGo4azFJcWRLeUpwZ3VEN2s1Mkt1eWtENG1hMjVxNmMzR3JaLWhaZVBLcDNUZUU0cmFkckttbGpqNVB2dzZNVlp1V1hfdGFJcHJUczE2eFl0TS1TWnpmM3RhZlJEZ25CNk9Pd2xxNjVHVFV0ZEdNQXQ0MGFQWE1LMkpSc01kcGQzVjhzSzNzZjcyUXNWczdiUTFSWTd6dlZLY3JNd3NsZ1liekx4bHc?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNNnMybWwzenVpQVlOS0c3ckYzTjJCU0Y5aEV2NzJkQmJjM2J2dlBFcDdiLUJhanNELXZFS1lvUHczVGZHdzRhM2dQU0dqWXZac1dBb2ZBc1puOGY0bnRqTzUwTno4a2FuNTZWM1FraUpJZG1GQndLZHNOV3NmNU1KY2dwY0JJN19EQ3NoNVlMNmN3NVVpR0NLVGpibEVjM3R6OXRIdWhHN0VoUQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNZFRoRXJUS1EwTVB2MTNkdG9CSWFxalVNMkR5UEpnNU1ZWGN6Z2szUmNndGdtWDkyV2gwbjl4SXdQMXVVNVRmMkI0QUMtZlRxR1AyRHg4NFRfSE4wVFYtemZTM2FvQVFjX0gtVFBOdUhuNnQ3c2dZZzllQkhZaDBJdGdvM1ZHQ0FvSFY2TENyQ0d3NDNXb01ZSnU2ZEdIeW9Y?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxNR2xQSXZzNUl3cnFodXBUcjN1RWp6YUoweWNVTTlmVmdXQVgzb2ZVemdGYTNKZmpqemdpUzBRZDRRNHRCQjllX3BiQTQ3aXZGMVRrS2VXZDNLeG5XSU1XdFc1VGF5a0ZTekF5UUN4aTA0WlBEQ0JfZW40MkdpMk1oU2tsOGhaUFM3ZERnZ1RMeGZaYlVMd1lIcEpJQlpRYUhqenVZTm01Ykc1Yl9sZEZ2d1BXVDY5dkwyLUJVQ2syd3c2S0hkWGt1aFNoSjN5cWlNTF8yVnJwYU5IQ3lXRms2OUFwbzVXSTdsempV0gHwAUFVX3lxTE0xdEhYeDRDcDZQYnVIOWVUV2owbW02OF82aXdEQzdQZEJQeklOSGliZThGUDJlTzRLSUZ5NEI4NTU4M0VlLVZhQXB5N2pyY1c1akNSUWtuTzdyWkI1cjVPRTlITnlBYkVYRHBnYzM0OXZOcnFLWV9oaWJRcEpqdVpJQnoyTlB0WW42M01GOHlOMGptZ2M5bUdFay1NOE9MeVdsR3RCaUpfOU1XMEREdUttWU5pWGo5VnFCUFp3VlpieU85NU9ZWkVZRU5ZXzdMNE1HR0xBRHJxVHpIUmFzVHlTUi1RSWU3d1phTDlFN2hZdw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
