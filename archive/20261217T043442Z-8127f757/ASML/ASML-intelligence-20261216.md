# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:55:13.978639+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 3, 'ai': 10, 'unknown': 7, 'irrelevant': 4})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/ASML** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 15 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1329.4600 |
| Return 1D (%) | 4.5181 |
| Return 1W (%) | 1.5444 |
| Return 1M (%) | -5.4969 |
| Return YTD (%) | 25.0265 |
| Return 1Y (%) | 24.3073 |
| Annualized volatility (%) | 50.6812 |
| Beta vs SPY | 2.1847 |
| Max drawdown (%) | -37.1547 |
| Sharpe (rf=0) | 0.6832 |
| Downside deviation (rf=0, %) | 34.2824 |
| Sortino (rf=0) | 1.0100 |
| Historical VaR 95% (1D, %) | 5.0034 |
| Historical ES 95% (1D, %) | 6.6569 |
| Correlation vs SPY | 0.6678 |
| Tracking error vs SPY (%) | 41.9505 |
| P/E (trailing) | 32.81 |
| P/B | 1141.54 |
| EV/EBITDA | 1748.01 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 20.77 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1481.5269 |
| Close vs MA50 (%) | -10.2642 |
| MA200 | 1587.5391 |
| Close vs MA200 (%) | -16.2566 |
| RSI (14, Wilder) | 46.1547 |
| MACD (12,26) | -51.4180 |
| MACD signal (9) | -59.6573 |
| MACD histogram | 8.2394 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1329.4600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 4.5181 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.5444 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.4969 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 25.0265 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 24.3073 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 50.6812 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.2824 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0100 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 5.0034 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.6569 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6678 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 41.9505 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.1847 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.1547 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6832 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.7682 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 32.8100 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.1547 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 8.2394 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -10.2642 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -16.2566 -> Clearly below the moving-average trend level.

## TAILWINDS

### ASML Holding NV (ASML) Stock Up 5.3% and Still Undervalued -- GF Score: 98/100
- Summary: ASML Holding NV (ASML) Stock Up 5.3% and Still Undervalued -- GF Score: 98/100
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOLWRNdUItcFgwdlU1TkoyZlBBVkxuaDdEQ09jVXREaUlHMzUzLVdTLTlzREc3YzhaeWhNU2x4a0p5Q185TDJsRmhFWnVYTUNJaU1tZ1dQajNiUTJnZU1kQk1ZeDg3bk9VSlZsUWV2SldQWTNuNnQtSVQzcENYTnpHR3RDZFcwZnpGczNXczk5cmtBcWhqWGx6cGc5ZWowMURRWUg4al9WMnduUWFW?oc=5>

### Can ASML Capitalize on Growing Demand in the Global Smartphone Market?
- Summary: Growing smartphone demand could boost ASML’s machine sales.
- Date: 2026-12-09 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQaTVuMmRCVy1QSVBCT214cEFzMHdtRmxDOEFiMFZCRkJhZWo2X1dMUndtLWs3TFlYY05HbzFURmpENEhQbkZGUVRKWk5IVG8zRGEtQWFhYWQyRFlVaXhfS1hYcDVoeW5Zd1dHSDMyXzBVVDhqcXRjQzRmTG0wcHpDOHFnZWw5R0txcXppbkFzOFQ3ZE50eWc?oc=5>

### ASML Holding N.V. : UBS remains its Buy rating
- Summary: UBS maintains a Buy rating for ASML, indicating positive analyst outlook.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNcEUyLUtLMnZWc0hTRzRTcUdOcktQa3p0NG8xc2lSVHA3ZVBVV1NmeWQ3LWE0ZUVCWjM4c2E1Y181Znh3OWw4N2tDZ1diTTAtVC1QOW9uNjJ5aEQ4WGJzSmw5M1dTSWxvb1p2ZlpTcGRaSEU1UFVYZjFGbHJzQUlidjlSSXlJdHYzcF92ZzlwYWFRcXBxOVNmZTFQQ3E?oc=5>

## HEADWINDS

### ASML and Lam Research Stock Fall as Congress Moves to Curb Chip-Equipment Sales to China
- Summary: Congress action causes ASML stock decline.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxOSFRNeDFrTG1NMnlDNWhUSnZEMWxPM2Q2Yy1RN1h3N3FOczZpT1IydDAzaVFSeS1hSVZyM1RiRWxaUjc4UjVyM0FjVVZuVkJ2OTRBZTI3bmhzczk2Q3NqTk1EajJKYWhFbzllWW1zNk1HbW5JNzgySVlUc3A2eTE4aVJCVnpwNkFXMkdNbF9hbzhvYV9oeEhQc2pDQVVmc3RqVGFGQ1VLZHpYalJpYTBCSkdLZTNScnFfUUdvNzJpQVZIdmF5cklXMXdBWHE?oc=5>

### ASML (ASML) Registers a Bigger Fall Than the Market: Important Facts to Note
- Summary: ASML shares fell more than the market, indicating a short‑term downside pressure.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQdjRmVjdvWU9UTi1vN3JULUdUTjdaN2ZVR3RPQWFGbnNYVWduTnpodGFteFVySWlUVTJVQm5sLWZyUmZSRTE0bmxtTzFMSmFfVTkwSVRmc1BOQ2VHa3VqSjZTYnp2RDFhakIyaUFGZjEyOEpsTXNwSDYtWDlFZm92cUdmemx6YjA1ak8zenk3cEFZMnRpTU9GWmtkaTI?oc=5>

### What Does ASML Holding (ENXTAM:ASML) Risk From New US Chip Curbs?
- Summary: Export‑control restrictions could limit ASML’s sales and growth.
- Date: 2026-12-11 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPV2piMnZBU3lNb2xqdzFDRjRWT05Rb3Q3LUZPS0w3cFVkaGhqSUozTzM3UnVEZkZnR1VBWE0zR2VmMVIxcWk0eF9QdVZpVGQzM2QtSHZmQnVjUktLNE1WcGU3dTg1LW1OdkdQOHFIUTlvT3ZoVXh5NGhUeW02ME5hQ2toaEkxU2dWSmVRd3I3OG5IRUdJ?oc=5>

### Why is ASML stock sliding today?
- Summary: Short‑term stock decline signals market uncertainty.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOdmNOREJBbVphYkRITHdSNzVpNWZoc3BQMEMtMmg1YUxDd0JXM0VjZzhGR21lTl8tWlJPRnVUUDQ0b1UtbFdSakdsbDFjSFhNRURuNzNiU0UybVR2dGMwZUpCbE5oeGtvaEI0RmI3QUc0RDEza3JfVDh0WlVnRnNtQXdVdHBPeHNZcEhrRTF0MzFRMUI0TXR4VA?oc=5>

## CATALYSTS

### ASML Holding (ENXTAM:ASML) Back In The Spotlight As Fair Value Debate Heats Up
- Summary: ASML Holding (ENXTAM:ASML) Back In The Spotlight As Fair Value Debate Heats Up
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPWTRGZENIaWNBQzRvWUtUUVcxcWN5WWJyUmdVTkI3RUNkMTJycGNERzRJOHQ3R0dUSUcyeHZsNGk2T3Y2d19xaU15TlVCTGpzdmo3aEFyV3llRDZJYi11ZUVOZFk4SjZkUzJhWUtXcVc5bGhyaTdpdEFYdkxIZTNKRmFZWDNraGswbUxQb3A4SXpHUHY0UW1uWFpR?oc=5>

### ASML Shares Gain as BofA Calls Memory Slump a Buying Opportunity Despite Price Target Cut
- Summary: ASML Shares Gain as BofA Calls Memory Slump a Buying Opportunity Despite Price Target Cut
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE9GVjB6eFpsTDNmQWlyYjk5Z2ptbHIyWlBIdndyZ3lrMnQ3SUFjZktqbUMxVTItamlsWFFramo5d0dWdGVPWWJITEdEcFV1ZmZ4M3NXajluajE4TkNkeUpxanpXQmtCeUx4dktoUENtS05CNHZTSVE?oc=5>

### 3 Monster Semiconductor Stocks to Buy Before the End of the Year -- Including ASML Holding
- Summary: ASML recommended as buy for year-end.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxNZ0R6S0laLXZqNWs5SFZXTlRIU0FfWVg1azNVMDU4a2ozTVFQaVRlU0ZGdmctYU5DRl9pXzFwNElpUEFpM3dxMmI3VXZDTWlaVUIyV3I1bmMtRE1nV1NhWWRvZnAzam9LS2pBNWZsN3JSeXIxRmZmTmliOFlLekJyT1hCbWIyQWtKcVhTeHZDakVkbmdFSGxKUVZmdWJhcWp2QTlQRWlXcEhRUQ?oc=5>

### ASML vs. INTC: Which Semiconductor Stock Holds More Promise?
- Summary: Comparison of ASML and Intel prospects.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOWk9kUDg1WndOMzF2SnJrLTFqVFg5ZnF6cUp5WW8zV2MwakZUNWFWdm5IR2hLQ1lUZXk2SThXa1VVYUJOaTRtX2FMMUZFZmxIeGptajNwcTZvekJiNHZFMUhvS09FTm9JMUZnZjhTbkZZa2xXTE9BTWthaVFjcFF6d1AwWXR0anE2d29NcXREbGFUb0E?oc=5>

### Top Research Reports for ASML, AbbVie & Tencent
- Summary: Research reports released for ASML.
- Date: 2026-12-09 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifEFVX3lxTE1kYW51NGxSeFh5UTRYVjVOZVhhWEl3OGFPQTZ1RlQwQ0w3YzhnOVVNOE1EZ1ZaREVKWWZ5ZTdDcjV1WWZhMjB6R2txM3BoMF9NU2k3QVY4dmZCT21aUXRnclhBQVc3a3FXS0dESzhvT05RaXREc3hLRUtXemc?oc=5>

## RISKS

### ASML: Buy But Its Biggest Threat Is Not China, It's Washington
- Summary: Regulatory pressure from Washington presents a significant risk to ASML’s operations.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNRnFPbU8yb29ENUlwOGtmX2Z2THJRTF9tSmRwWE9iODZ4SnFNOFZ6eDdyLUx2YnU1YXRkMlhnQ3oxZzVsdDFjdlhoN0NweTNMc0VkUTB2VnhMazZtV0NkTXp2QktpVmRMTWJFelExZmpEZGZEYlZLczhXV3l0THpkVUQtWDhXN0tBYU0zYU9fckpDRE1mUTFmUWc5Mm5TWnZfUmc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ASML** | **32.81** | **1,141.54** | **1,748.01** | **55.20** | **512,397,443,072.00 USD** | **24.31** |
| AMAT | 23.56 | 9.23 | 19.96 | 53.10 | 239,995,191,296.00 USD | 18.39 |
| LRCX | 27.55 | 16.60 | 22.46 | 54.40 | 230,934,233,088.00 USD | 13.75 |
| KLAC | 35.40 | 28.15 | 28.09 | 28.90 | 183,600,447,488.00 USD | 15.78 |

Peers fetched as_of: 2026-12-16; ASML reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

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

- https://news.google.com/rss/articles/CBMirAFBVV95cUxOLWRNdUItcFgwdlU1TkoyZlBBVkxuaDdEQ09jVXREaUlHMzUzLVdTLTlzREc3YzhaeWhNU2x4a0p5Q185TDJsRmhFWnVYTUNJaU1tZ1dQajNiUTJnZU1kQk1ZeDg3bk9VSlZsUWV2SldQWTNuNnQtSVQzcENYTnpHR3RDZFcwZnpGczNXczk5cmtBcWhqWGx6cGc5ZWowMURRWUg4al9WMnduUWFW?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQaTVuMmRCVy1QSVBCT214cEFzMHdtRmxDOEFiMFZCRkJhZWo2X1dMUndtLWs3TFlYY05HbzFURmpENEhQbkZGUVRKWk5IVG8zRGEtQWFhYWQyRFlVaXhfS1hYcDVoeW5Zd1dHSDMyXzBVVDhqcXRjQzRmTG0wcHpDOHFnZWw5R0txcXppbkFzOFQ3ZE50eWc?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNcEUyLUtLMnZWc0hTRzRTcUdOcktQa3p0NG8xc2lSVHA3ZVBVV1NmeWQ3LWE0ZUVCWjM4c2E1Y181Znh3OWw4N2tDZ1diTTAtVC1QOW9uNjJ5aEQ4WGJzSmw5M1dTSWxvb1p2ZlpTcGRaSEU1UFVYZjFGbHJzQUlidjlSSXlJdHYzcF92ZzlwYWFRcXBxOVNmZTFQQ3E?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxOSFRNeDFrTG1NMnlDNWhUSnZEMWxPM2Q2Yy1RN1h3N3FOczZpT1IydDAzaVFSeS1hSVZyM1RiRWxaUjc4UjVyM0FjVVZuVkJ2OTRBZTI3bmhzczk2Q3NqTk1EajJKYWhFbzllWW1zNk1HbW5JNzgySVlUc3A2eTE4aVJCVnpwNkFXMkdNbF9hbzhvYV9oeEhQc2pDQVVmc3RqVGFGQ1VLZHpYalJpYTBCSkdLZTNScnFfUUdvNzJpQVZIdmF5cklXMXdBWHE?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQdjRmVjdvWU9UTi1vN3JULUdUTjdaN2ZVR3RPQWFGbnNYVWduTnpodGFteFVySWlUVTJVQm5sLWZyUmZSRTE0bmxtTzFMSmFfVTkwSVRmc1BOQ2VHa3VqSjZTYnp2RDFhakIyaUFGZjEyOEpsTXNwSDYtWDlFZm92cUdmemx6YjA1ak8zenk3cEFZMnRpTU9GWmtkaTI?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPV2piMnZBU3lNb2xqdzFDRjRWT05Rb3Q3LUZPS0w3cFVkaGhqSUozTzM3UnVEZkZnR1VBWE0zR2VmMVIxcWk0eF9QdVZpVGQzM2QtSHZmQnVjUktLNE1WcGU3dTg1LW1OdkdQOHFIUTlvT3ZoVXh5NGhUeW02ME5hQ2toaEkxU2dWSmVRd3I3OG5IRUdJ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOdmNOREJBbVphYkRITHdSNzVpNWZoc3BQMEMtMmg1YUxDd0JXM0VjZzhGR21lTl8tWlJPRnVUUDQ0b1UtbFdSakdsbDFjSFhNRURuNzNiU0UybVR2dGMwZUpCbE5oeGtvaEI0RmI3QUc0RDEza3JfVDh0WlVnRnNtQXdVdHBPeHNZcEhrRTF0MzFRMUI0TXR4VA?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPWTRGZENIaWNBQzRvWUtUUVcxcWN5WWJyUmdVTkI3RUNkMTJycGNERzRJOHQ3R0dUSUcyeHZsNGk2T3Y2d19xaU15TlVCTGpzdmo3aEFyV3llRDZJYi11ZUVOZFk4SjZkUzJhWUtXcVc5bGhyaTdpdEFYdkxIZTNKRmFZWDNraGswbUxQb3A4SXpHUHY0UW1uWFpR?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE9GVjB6eFpsTDNmQWlyYjk5Z2ptbHIyWlBIdndyZ3lrMnQ3SUFjZktqbUMxVTItamlsWFFramo5d0dWdGVPWWJITEdEcFV1ZmZ4M3NXajluajE4TkNkeUpxanpXQmtCeUx4dktoUENtS05CNHZTSVE?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNZ0R6S0laLXZqNWs5SFZXTlRIU0FfWVg1azNVMDU4a2ozTVFQaVRlU0ZGdmctYU5DRl9pXzFwNElpUEFpM3dxMmI3VXZDTWlaVUIyV3I1bmMtRE1nV1NhWWRvZnAzam9LS2pBNWZsN3JSeXIxRmZmTmliOFlLekJyT1hCbWIyQWtKcVhTeHZDakVkbmdFSGxKUVZmdWJhcWp2QTlQRWlXcEhRUQ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOWk9kUDg1WndOMzF2SnJrLTFqVFg5ZnF6cUp5WW8zV2MwakZUNWFWdm5IR2hLQ1lUZXk2SThXa1VVYUJOaTRtX2FMMUZFZmxIeGptajNwcTZvekJiNHZFMUhvS09FTm9JMUZnZjhTbkZZa2xXTE9BTWthaVFjcFF6d1AwWXR0anE2d29NcXREbGFUb0E?oc=5
- https://news.google.com/rss/articles/CBMifEFVX3lxTE1kYW51NGxSeFh5UTRYVjVOZVhhWEl3OGFPQTZ1RlQwQ0w3YzhnOVVNOE1EZ1ZaREVKWWZ5ZTdDcjV1WWZhMjB6R2txM3BoMF9NU2k3QVY4dmZCT21aUXRnclhBQVc3a3FXS0dESzhvT05RaXREc3hLRUtXemc?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNRnFPbU8yb29ENUlwOGtmX2Z2THJRTF9tSmRwWE9iODZ4SnFNOFZ6eDdyLUx2YnU1YXRkMlhnQ3oxZzVsdDFjdlhoN0NweTNMc0VkUTB2VnhMazZtV0NkTXp2QktpVmRMTWJFelExZmpEZGZEYlZLczhXV3l0THpkVUQtWDhXN0tBYU0zYU9fckpDRE1mUTFmUWc5Mm5TWnZfUmc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
